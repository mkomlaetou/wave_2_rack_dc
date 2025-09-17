
# 1. Introduction & Design Principles
   

This document details a deployment plan for a Kubernetes-based system to support a microservice backend written in Python called "wavemobi" along with a PostgreSQL database expected to grow from a few gigabytes to more than 12 terabytes. The deployment occurs in the AIX Data Centres (in Ghana) where every design decision is taking into account the instabilities in power, the reliability of networks, and the ability to operate remotely.

### Key design drivers :
- Target  uptime of 99.99%: Single component or total rack failure must not cause the service to be unavailable.
- Growth and performance of the database: PostgreSQL should steadily grow toward the multi-TB mark. Storage should also enable low latency, high IOPS, and seamless expansion.
- Operational fact: Remote teams should have as much manual and automated scripted processes as possible for predicted failover workflows.
- Operational business continuity: No data loss (RPO = 0) and prompt recovery (RTO ≤ 30 minutes).



---
# 2. Hardware Deployment
   
   
## 2.1 Rack Layout & Redundancy
- Rack A: Primary control plane, app workers, DB worker, PowerSwitch S5212F-ON-A, ToR Switch -A, PowerStore-A (active), Firewall/Router A.
- Rack B: Secondary control plane, app workers, DB worker, PowerSwitch S5212F-ON-B, ToR Switch-B, PowerStore-B (passive), Firewall/Router A.

### Decision rationale: 
Both racks host full control plane capacity and at least one Application and one  DB worker. This ensures the loss of one rack leaves enough quorum and compute resources to run the application.
[View attach Rack design]

## 2.2 Server Classes
- 2 K8S Control plane nodes: PowerEdge R650, CPU 2x8 Cores / 32 GB RAM, 2x500GB NVMe, 2x10GB NIC
- 1 Cloud VM for K8S Control plane node witness: 2x8 vCPU / 16GB RAM, 1x500GB NVMe for ETCD only
- 2 K8S App workers: PowerEdge R7625, CPU 2x16 Cores / 256 GB RAM, 3x1TB NVMe, 2x10GB NIC.
- 2 K8S DB workers: PowerEdge R7625, CPU 2x48 Cores / 500 GB RAM, 2x500 NVMe, 2x10GB NIC, 2x25GB Iscsi
- 2 Storage arrays: PowerStore 5000T, 13x7.68TB NVMe SSD, 2x25GB Iscsi - enterprise NVMe-backed controllers designed for synchronous replication.

## 2.3 Switches and Routers
- 2 Dell EMC N4032: 24 x 10GbE, L2&3, 40GbE uplink, MLAG support
- 2 Dell PowerSwitch S5212F-ON 12 x 25GbE SFP28, 3x100GbE uplink
- 2 FortiGate 100F Firewall: 2x 10GbE SFP-SFP+
  


---
# 3. Power and Cooling
   

## 3.1 Power
- Each Rack has dual PDUs (main + diverse) of 208V, 30A, and each PDU is connected to different power feeds.
- Cross Rack Power Configuration: In Rack A, devices use PDU A and PDU B (from Rack B). In Rack B, devices use PDU B and PDU A (from Rack A).
- Each server, storage, switch is equipped with dual PSUs across PDUs such that no single PSU failure can take down a device.
- PowerStore 5000T sizing is about 2kW, PowerSwitch S5212F-ON  around 300W, and servers between 400-700W. Rack loads are targeted to around and between 6-8kW.
  
## 3.2 Cooling
- Intake temperature have a target range of 18-24˚C (setpoint: 21˚C). Humidity: 40-60%.
- N+1 redundant CRAC/CRAH units with hot/cold aisle containment.
- Each rack with temperature/humidity sensors monitored and controlled via Prometheus/Grafana.
- Alerts for intake > 27 ˚C, humidity, and unit failure.
- Facility cooling is under the responsibility of the Colo provider and our team monitors rack level cooling.

### Decision rationale: 
Sub-Saharan DCs face untold risks in power reliability. Dual diverse feeds with per-device PSU redundancy across racks support uninterrupted operation even if one utility feed, a generator, or PDU fails. Cross-rack power wiring provides rack-level fault tolerance. N+1 CRAC units and rack-level monitoring cooling within 18-24 °C ensure no hardware thermal throttling or failure, high performance consistency, and system longevity.



---
# 4. Network Deployment
   
   
## 4.1 iSCSI Fabrics
- Dell PowerSwitch S5212F-ON A runs VLAN 200 (Fabric A); S5212F-ON-B runs VLAN 201 (Fabric B).
- DB nodes connect one NIC into each fabric (dual-homed).
- Jumbo MTU (9000) to minimize CPU overhead on large I/O.

### Decision rationale: 
Two physically isolated fabrics eliminate switch failure as a SPOF. ALUA multipathing ensures traffic automatically fails over.

## 4.2 Application/Public Network
- Dual ToRs per rack for pod/service traffic.
- Provider uplinks with BGP; two ISPs reduce dependency on one carrier.
  
### Design rationale: 
Regional markets often see ISP fiber cuts; dual BGP peering ensures traffic continues even if one provider is unavailable.



---
# 5. Storage Deployment (Active-Passive with Replication)
   
## 5.1 Array Roles
- PowerStore-A (Rack A): Active serving PGDATA + WAL volumes.
- PowerStore-B (Rack B): Passive, replicating all writes synchronously.
- RPO: 0 (synchronous replication ensures no committed transaction is lost).

### Why synchronous replication, not async:
PostgreSQL is mission-critical; async replication would risk seconds of data loss which breaks the 99.99% SLO.

## 5.2 Volume Layout
- PGDATA volume: 100 TiB (XFS).
- WAL volume: 1 TiB (XFS).
- Grouped into a replication consistency group for write-order fidelity.

### Why split WAL: 
WAL I/O is sequential and latency-sensitive; isolating it improves checkpoint efficiency and recovery time.

## 5.3 Kubernetes Storage Integration
- Dell CSI PowerStore driver for dynamic PVC provisioning.
- Dell CSM Replication operator to bind the two StorageClasses (powerstore-a, powerstore-b) into one replication group.
- Replication policy CRDs outline which PVCs are promoted/demoted during the failover and failback processes.
  
### Design rationale:  
This eliminates the need for manual volume promotion during the failover incident, which K8s operators are able to start the workflows themselves.



---
# 6. Database Deployment (Postgres at 100 TB)

- Operator: CrunchyData PGO with Patroni.
- Cluster: 1 primary (on Rack-A DB node), 2 replicas (spread across the racks).
- Synchronous commit between racks to at least one replica → protects against rack loss.
- Failover path: If Rack-A fails, CSM promotes PowerStore-B, PVCs re-bind, Patroni elects Rack-B node as primary.

### Backup & PITR strategy:
- pgBackRest → S3 Object Store  (offsite) with PITR (logical corruption coverage).
- CSI snapshots for crash-consistent fast restore of volumes.

### Why Kubernetes Postgres Operator: 
It automates replica management, failover, and rolling upgrades. Manual statefulset deployments are fragile at this DB scale.


---
# 7. Observability & Monitoring 

- For hardware health, along with health of DB and replication, Prometheus + Grafana with dashboards.
- High severity alerts:
	- Replication sync is lost (PowerStore A→B out of sync).
	- WAL utilization goes over 80%.
	- DB replica lag exceeds 10 seconds.
	- A failed Node within a rack.
- Environmental sensors: integrated with PDUs.

### Design rationale: 
In Sub-Saharan colos, ambient temperature and power swings are higher risk; local monitoring ensures proactive response.


---
# 8. Security & Compliance

- CIS hardening baseline; no root SSH; MFA jump host.
- Network isolation: iSCSI VLANs restricted to DB workers + arrays.
- PowerStore encryption enabled (protects in case a rack is lost or decommissioned).
- K8s: PodSecurity, RBAC, NetworkPolicies.

### Design rationale: 
Physical access in regional colos is sometimes less controlled → encryption and strict RBAC reduce data exposure risks.

---
# 9. Network Segmentation Plan


| **Segment**        | **Purpose**                                        | **VLAN** | **Subnet (CIDR)**  | **Gateway / VIP**           | **MTU** | **Notes**                                                                 |
|---------------------|----------------------------------------------------|----------|---------------------|-----------------------------|---------|----------------------------------------------------------------------------|
| OOB Management      | iDRAC/iLO, switch & firewall mgmt (no user/app traffic) | 110      | 10.110.10.0/24      | 10.110.10.254 (FW mgmt VRF) | 1500    | Keep isolated; reachable only via VPN.                                     |
| In-band Node / Ops  | Node primary IPs, SSH/Ansible, kubelet             | 120      | 10.120.0.0/23       | 10.120.0.254 (N4032 VRRP)   | 1500    | L3 SVI on the MLAG N4032 pair; no storage here.                          |
| Ingress / DMZ       | K8s Ingress / LoadBalancer VIPs to firewalls       | 130      | 10.130.0.0/24       | 10.130.0.254 (N4032 VRRP)   | 1500    | Firewalls advertise/translate these northbound.                            |
| Storage Mgmt        | PowerStore management (not iSCSI data)             | 140      | 10.140.0.0/24       | 10.140.0.254 (N4032 VRRP)   | 1500    | Keep separate from iSCSI fabrics.                                          |
| iSCSI Fabric-A      | PowerStore + DB workers (path A)                   | 200      | 172.20.200.0/24     | No L3 GW (L2 only)          | 9000    | Dedicated, isolated, jumbo frames; one NIC per DB host here.               |
| iSCSI Fabric-B      | PowerStore + DB workers (path B)                   | 201      | 172.20.201.0/24     | No L3 GW (L2 only)          | 9000    | Independent fabric, ALUA + multipath; second NIC per DB host.              |


### Kubernetes IPs (overlay, not VLAN-routed)

- Pod CIDR (cluster-wide): 10.244.0.0/16 
- Per-node PodCIDR: e.g., /24 slices auto-assigned by the CNI.
- Service CIDR: 10.96.0.0/12 (default; change only if overlapping).
- CNI MTU: set to match underlying network if using Calico VXLAN, set Calico MTU slightly below host interface.


---
# 10. Vendor Interaction Model (with PAIX & IPMC Ghana)
    

## 10.1. Roles and Responsibilities

- PAIX (Colocation Provider) - Responsible for the physical infrastructure of the Accra facility (1.2 MW capacity, rack space, power, cooling, carrier-neutral connected, and multiple interconnections, ISO-27001/ISO-22301 certified)
- IPMC Ghana (Dell & Fortinet Reseller) - Supplies local parts and services for the servers and firewall and provides customization and configuration help, along with hardware and firmware.
- Internal Infrastructure Lead - Coordinates PAIX with IPMC and provides tier-2 support for the delivery and installation.
- Vendor Account Manager (IPMC) - Accountable for the warranty service of the Dell/Fortinet equipment and for managing SLAs and RMA requests.
- Procurement/Contracts - Manages the PAIX (colocation) and IPMC (hardware service) contracts covering support agreements and renewal terms.
- Project Sponsor / Exec - Handles major unsolved problems with facility and vendor underperformance.

## 10.2. Engagement Cadence
- Weekly - IPMC Tech Support ↔ Internal team: Firmware updates and hardware FoD.
- Monthly - PAIX point-of-contact + Internal lead: Access logs and power summary with incidents, crewed incident overview, facility performance.
- Quarterly - Procurement + Sponsor + Leadership IPMC: Capacity projection, roadmap integration, SLA active-passive.
- Incident Escalation:
- Level 1: Contact IPMC or PAIX.
- Level 2: Use formal method to escalate to the account manager.
- Level 3: SLA breaches or unavailability for days results in executive escalation.



## 10.3  Service Metrics and Targets

| **Metric**                           | **Target**                 |
|--------------------------------------|-----------------------------|
| Rack power/cooling issue resolution  | 1 - 2 hours                  |
| Remote-hands tasks (e.g., failover)  | 1 hour response            |
| Hardware maintenance / RMA           | Next business day service  |
| Kit delivery and configuration (IPMC)| Within 30 days             |
| Overall infrastructure uptime        | ≥ 99.99% annually          |


## 10.4. Governance & Documentation

- Maintained cross-function tracking of tickets related to hardware debugging, facility issues, and access logs.
- Updated with IPMC/PAIX contributions, versioned IPMC runbooks for firmware recovery, deployment, and upgrades.
- Monthly reports on facility uptime and sponsor responsiveness.


## 10.5. Risk & Compliance

- Ensure procedures are established for data export, as well as rack decommissioning.
- Scheduled compliance audits for IPMC and PAIX with ISO certifications and contractual obligations.

## 10.6. Continuous Improvement
- Regular meetings with IPMC for lifecycle planning.
- Schedule plans for collocated systems growth in power and space to Kubernetes infrastructure scaling.
- Review sessions on equipment refresh and changes in clustering, and expansion per quarter.


