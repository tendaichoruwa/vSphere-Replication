# 🧩 vSphere Replication — Real-Time Disaster Recovery Across Data Centers

![VMware vSphere](https://img.shields.io/badge/VMware-vSphere-blue)
![Veeam Backup](https://img.shields.io/badge/Veeam-Integration-green)
![Windows Server](https://img.shields.io/badge/Windows%20Server-2019-lightgrey)
![Business Continuity](https://img.shields.io/badge/Recovery%20Time-<45m-success)

> **Objective:** Ensure business continuity through real-time vSphere replication between two data centers, achieving zero data loss and full recovery in under 45 minutes.

---

## 📑 Table of Contents
1. [Overview](#overview)
2. [Problem](#problem)
3. [Solution Design](#solution-design)
4. [Implementation Highlights](#implementation-highlights)
5. [Results](#results)
6. [Technical Stack](#technical-stack)
7. [Testing & Validation](#testing--validation)
8. [Lessons Learned](#lessons-learned)
9. [Next Steps](#next-steps)
10. [Author](#author)

---

## 🧭 Overview

Disaster recovery (DR) planning was a critical business requirement due to the company’s reliance on virtualized infrastructure for production systems.  
The challenge was to maintain continuous protection and near-instant recovery capability between **two geographically separated data centers** — without over-engineering or overspending on licenses.

Using **VMware vSphere Replication**, **Veeam Backup & Replication**, and **PowerCLI automation**, a robust DR framework was implemented that guarantees **zero data loss** and **recovery under 45 minutes**.

---

## ⚠️ Problem

- **Single-site dependency:** Production workloads were hosted solely at one data center.  
- **Manual DR procedures:** Recovery relied on exports, snapshots, and manual VM restores.  
- **Undefined RTO/RPO:** No documented metrics for recovery or acceptable data loss.  
- **Operational downtime:** Restores could take 3–5 hours during incidents.  
- **Compliance pressure:** Audit findings highlighted lack of a validated DR plan.  

The goal was clear — establish automated, measurable, and testable disaster recovery aligned with business SLAs.

---

## 🧩 Solution Design

The DR architecture was designed around **real-time vSphere replication** with **automated failover**, using both built-in VMware replication tools and **Veeam orchestration**.

**Core principles:**
1. Asynchronous replication between primary and DR sites (5-minute RPO).  
2. PowerCLI automation for DR testing, documentation, and verification.  
3. Segregated networks with secure connectivity via **FortiGate VPN/IPsec**.  
4. Integration with **Veeam** for off-site backup and recovery snapshots.  
5. Documented DR workflows with defined **RTO/RPO metrics**.

---

## ⚙️ Implementation Highlights

### 🧠 1. vSphere Replication Configuration
- Configured **VMware vSphere Replication Appliances (VRAs)** at both data centers.  
- Selected critical production VMs and applied a **5-minute replication interval**.  
- Validated traffic flow across **FortiGate IPsec VPN tunnels** to ensure encrypted data transfer.  
- Implemented **Storage vMotion** for hot migration of replicated disks during maintenance.  

**Result:** Continuous replication with minimal performance impact.

---

### 💾 2. Veeam Backup Integration
- Layered **Veeam Backup & Replication** on top of VMware’s native replication for added resilience.  
- Scheduled **off-site backups** to HPE 3PAR storage and **Synology NAS** archive tiers.  
- Created **automated restore points** for long-term retention and verification testing.  

**Result:** Hybrid protection combining near-zero RPO replication and daily Veeam recovery points.

---

### ⚙️ 3. PowerCLI-Driven Automation
- Automated DR test plans and recovery verification using **PowerCLI scripts**.  
- Scripts validated replication state, target site health, and VM startup order.  
- Generated HTML reports summarizing replication status, latency, and success/failure.  
- Scheduled tests quarterly to validate **RTO/RPO compliance**.

**Result:** 100% successful DR tests with repeatable, auditable results.

---

### 📘 4. Documentation & Governance
- Created full **Disaster Recovery Runbook** outlining failover and fallback procedures.  
- Documented validation steps, data flow diagrams, and system dependencies.  
- Integrated results into IT governance dashboards for management visibility.

**Result:** Passed audit with clear evidence of DR readiness and policy compliance.

---

## 📊 Results

| Metric | Before | After |
|--------|---------|-------|
| Recovery Time (RTO) | 3–5 hours | **<45 minutes** |
| Data Loss (RPO) | Undefined | **<5 minutes** |
| Replication Interval | Manual backups | **Automated 5-minute sync** |
| DR Test Frequency | None | **Quarterly automated** |
| Downtime Tickets | Frequent | **Zero unplanned outages** |

**Business Impact:**  
- Guaranteed data integrity during site failover  
- Reduced IT recovery cost and response time  
- Improved confidence in DR posture for compliance audits

---

## 🧰 Technical Stack

`VMware vSphere Replication` • `Veeam Backup & Replication` • `Windows Server 2022`  
`PowerCLI Automation` • `FortiGate VPN/IPsec` • `HPE 3PAR Storage` • `Synology NAS`

---

## 🔬 Testing & Validation

**Disaster Recovery Simulation Steps:**
1. Trigger controlled failover via PowerCLI.  
2. Verify replicated VM registration and network re-mapping.  
3. Validate service availability via ping and web endpoint checks.  
4. Execute automated test reports summarizing duration and status.  

**RTO Achieved:** 42 minutes  
**RPO Achieved:** Under 5 minutes  
**Data Loss:** 0 bytes

---

## 💡 Lessons Learned

- **Plan for bandwidth and latency.** Replication efficiency depends on sustained throughput and link stability.  
- **Automate everything.** PowerCLI reduces manual dependency and ensures repeatability.  
- **Documentation is part of DR.** A successful failover is only valuable if it can be audited and reproduced.  
- **Testing builds trust.** Quarterly simulations gave management confidence and uncovered tuning opportunities early.

---

## 🔭 Next Steps

- Introduce **VMware SRM (Site Recovery Manager)** for policy-based failover.  
- Integrate **Azure Site Recovery (ASR)** for hybrid workloads.  
- Expand **PowerShell reporting** into Power BI dashboards.  
- Include **automated failback scripts** for seamless return to primary sites.

---

## 👤 Author

**Tendai Choruwa**  
Senior Infrastructure & Cloud Architect  
🔗 [linkedin.com/in/tendaichoruwa](https://www.linkedin.com/in/tendaichoruwa)  
💻 [github.com/tendaichoruwa](https://github.com/tendaichoruwa)

---

## 🏁 Repository Details

This documentation belongs to the  
👉 [**tendaichoruwa/vSphere-Replication**](https://github.com/tendaichoruwa/vSphere-Replication)  
project — showcasing enterprise-grade disaster recovery automation using VMware, Veeam, and PowerCLI for real-time protection and compliance readiness.
