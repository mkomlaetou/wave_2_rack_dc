---

## Host Network Scripts (Netplan + LACP)

Scripts are in `scripts/`. They generate `/etc/netplan/99-k8s-net.yaml` per host.

### Before Running
- **Edit interface names** in each script:
  - `BOND_MEMBERS=("eno1" "eno2")` → update to match your NICs  
  - (DB only) `ISCSI_A_NIC`, `ISCSI_B_NIC` → NICs for 25GbE iSCSI fabrics  

Then run:
```bash
sudo bash scripts/net-app-01.sh
```

### Scripts

- Masters:
  - `scripts/net-master-01.sh` → 10.120.0.10/23  
  - `scripts/net-master-02.sh` → 10.120.0.11/23  
- etcd VM:
  - `scripts/net-etcd-vm.sh` → 10.120.0.250/23  
- App workers:
  - `scripts/net-app-01.sh` → 10.120.0.21/23  
  - `scripts/net-app-02.sh` → 10.120.0.22/23  
- DB workers (with iSCSI jumbo MTU):
  - `scripts/net-db-01.sh` → 10.120.0.23/23, iSCSI A 172.20.200.10/24, B 172.20.201.10/24  
  - `scripts/net-db-02.sh` → 10.120.0.24/23, iSCSI A 172.20.200.11/24, B 172.20.201.11/24  

---

## Notes

- All playbooks are **idempotent** — safe to rerun.  
- Requires: `ansible>=2.13`, `community.general` collection.  
  ```bash
  ansible-galaxy collection install community.general
  ```  
- Ensure ToR switch ports:  
  - **Bond members**: 802.3ad LACP, VLANs **120 (required)**, **130/140 (optional)** tagged  
  - **DB iSCSI NICs**: access ports on VLAN **200** and **201**, MTU 9000  



# Kubernetes HA Cluster with Ansible

This repo contains **Ansible playbooks** and **host network scripts** to deploy a highly-available Kubernetes cluster (2 masters, 4 workers) plus an optional external etcd VM for quorum.

---

## Inventory

Edit `inventories/hosts.ini` to match your environment:

```ini
[k8s_masters]
master1 ansible_host=10.120.0.10 ansible_user=ubuntu node_hostname=k8s-master-01
master2 ansible_host=10.120.0.11 ansible_user=ubuntu node_hostname=k8s-master-02

[k8s_workers]
k8s-node-app-01 ansible_host=10.120.0.21 ansible_user=ubuntu node_hostname=k8s-node-app-01
k8s-node-app-02 ansible_host=10.120.0.22 ansible_user=ubuntu node_hostname=k8s-node-app-02
k8s-node-db-01  ansible_host=10.120.0.23 ansible_user=ubuntu node_hostname=k8s-node-db-01
k8s-node-db-02  ansible_host=10.120.0.24 ansible_user=ubuntu node_hostname=k8s-node-db-02

[etcd_vm]
etcd-vm ansible_host=10.120.0.250 ansible_user=ubuntu etcd_name=etcd-vm etcd_ip=10.120.0.250 etcd_version=v3.5.15
```

> Replace `ansible_user=ubuntu` with your SSH user.

---

## Bootstrapping the Cluster

### 1. Initialize Masters (HA Control Plane)

```bash
ansible-playbook -i inventories/hosts.ini k8s-master-init-ha.yml
```

- Configures both masters  
- Initializes cluster on **master1**  
- Uploads certs and joins **master2**  
- Installs **Calico CNI**  
- Control-plane endpoint: `10.120.0.254:6443`

---

### 2. Join Workers

```bash
ansible-playbook -i inventories/hosts.ini k8s-workers-join.yml
```

- Fetches join token/CA hash from **master1**  
- Bootstraps workers with containerd + kube tools  
- Joins all app/db nodes to the cluster  

---

### 3. Deploy External etcd VM (Optional)

```bash
ansible-playbook -i inventories/hosts.ini etcd-vm-bootstrap.yml
```

- On master1: generates cert/key for VM, adds it to etcd cluster  
- On etcd-vm: installs etcd, pushes certs, creates systemd unit, starts service  
- Firewall locked: only masters can reach ports **2379/2380**  

Verify from VM:

```bash
ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379   --cacert=/etc/etcd/pki/ca.crt   --cert=/etc/etcd/pki/server.crt   --key=/etc/etcd/pki/server.key   endpoint status --write-out=table
```

