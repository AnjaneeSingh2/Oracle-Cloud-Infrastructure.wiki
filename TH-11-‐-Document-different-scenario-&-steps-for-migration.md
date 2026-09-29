<div align="center">

# ☁️ Document different scenario & steps for migration

### Cloud Migration Approach, Scenarios & Execution Plan

![Platform](https://img.shields.io/badge/Platform-Oracle%20Cloud%20(OCI)-C74634?style=for-the-badge&logo=oracle&logoColor=white)
![Target](https://img.shields.io/badge/Multi--Cloud-Microsoft%20Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Scenarios](https://img.shields.io/badge/Scenarios-4-2E7D32?style=for-the-badge)
![Phases](https://img.shields.io/badge/Phases-6-6A1B9A?style=for-the-badge)

</div>

---

## 📌 Executive Summary

This document explains **how we move your applications and data to the cloud safely**, with **minimal downtime** and **no surprises**.

It covers:

| | |
|---|---|
| 🗺️ **Four migration scenarios** | Which type of move fits your business need |
| 🛤️ **A proven 6-phase approach** | From discovery to go-live and support |
| 🧪 **Four environments** | Every change is tested in Dev → QA → UAT before Production |
| 🎯 **A controlled go-live** | Clear Go / No-Go checks and a ready rollback plan |

> 💡 **In one line:** We plan carefully, build a secure foundation, test in stages, and switch over only when everyone signs off — with a safe way back at every step.

---

## 🗺️ Migration Scenarios at a Glance

```mermaid
flowchart TB
    M(["Cloud Migration"]):::root
    M --> S1["1. Region to Region<br/>Same cloud, same account"]:::s1
    M --> S2["2. Tenancy to Tenancy<br/>Same cloud, different account"]:::s2
    M --> S3["3. Cloud to Cloud<br/>OCI to Azure"]:::s3
    M --> S4["4. On-Premises to Cloud<br/>Data center to OCI"]:::s4
    S1 --> C1["Remote Peering<br/>Connection"]
    S2 --> C2["Remote Peering<br/>+ Cross-account approval"]
    S3 --> C3["FastConnect +<br/>ExpressRoute"]
    S4 --> C4["FastConnect or<br/>Site-to-Site VPN"]
    classDef root fill:#1F3A5F,color:#fff,stroke:#1F3A5F
    classDef s1 fill:#E3F2FD,stroke:#1565C0,color:#0D47A1
    classDef s2 fill:#F3E5F5,stroke:#6A1B9A,color:#4A148C
    classDef s3 fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20
    classDef s4 fill:#FFF3E0,stroke:#EF6C00,color:#E65100
```

| # | Scenario | Example | Business Driver | Connectivity |
|:-:|---|---|---|---|
| 1 | 🌍 **Region to Region** | OCI Ashburn ➜ OCI Phoenix | Users experience slow response (latency) | Remote Peering Connection |
| 2 | 🏢 **Tenancy to Tenancy** | Hero-Honda OCI ➜ Hero OCI / Honda OCI | Company split or change of ownership | Remote Peering Connection + approvals from both parties |
| 3 | ☁️ **Cloud to Cloud** | OCI ➜ Azure | Avoid dependency on a single provider | OCI FastConnect ↔ Azure ExpressRoute |
| 4 | 🏭 **On-Premises to Cloud** | Company data center ➜ OCI | Ageing hardware, application upgrades, AI/GPU capacity | FastConnect or Site-to-Site VPN |

> ℹ️ **Note:** A network connection lets two environments communicate. Applications and data are copied separately using approved migration tools.

---

## 🛤️ Our Migration Approach

We follow **six phases**. Each phase ends with a review, so issues are caught early.

```mermaid
flowchart LR
    A["🔍 1. Discover<br/>& Assess"] --> B["💰 2. Cost &<br/>Approval"]
    B --> C["📐 3. Design<br/>HLD / LLD"]
    C --> D["🏗️ 4. Build<br/>Landing Zone"]
    D --> E["🧪 5. Migrate<br/>& Test"]
    E --> F["🚀 6. Go-Live<br/>& Support"]
    style A fill:#E3F2FD,stroke:#1565C0,color:#1a1a1a
    style B fill:#E8EAF6,stroke:#283593,color:#1a1a1a
    style C fill:#F3E5F5,stroke:#6A1B9A,color:#1a1a1a
    style D fill:#FFF3E0,stroke:#EF6C00,color:#1a1a1a
    style E fill:#E0F7FA,stroke:#00838F,color:#1a1a1a
    style F fill:#E8F5E9,stroke:#2E7D32,color:#1a1a1a
```

| Phase | What we do | What you receive |
|---|---|---|
| 🔍 **1. Discover & Assess** | List all servers, applications, databases, users, and dependencies. Run a small proof of concept. | Inventory report, POC results |
| 💰 **2. Cost & Approval** | Estimate the yearly cost of the new setup, including running both environments during the move, data-transfer (egress) charges, software licences (e.g., bring-your-own-licence), and support. | Cost sheet, budget for sign-off |
| 📐 **3. Design** | Prepare the architecture, network plan, security model, and recovery targets (RTO / RPO). | HLD & LLD documents |
| 🏗️ **4. Build** | Set up the secure cloud foundation (landing zone) and private connectivity. *Typically 1–2 months.* | Ready, secured cloud environment |
| 🧪 **5. Migrate & Test** | Copy applications and data, then test in Dev, QA, and UAT. Security team performs penetration testing. | Test reports, UAT acceptance letter |
| 🚀 **6. Go-Live & Support** | Switch users to the new system on an agreed date, monitor closely for 48 hours, then hand over. | Live system, handover report |

---

## 🧩 Strategy per Application (6 R's)

Not every application moves the same way. During Discovery each one is assigned a strategy:

```mermaid
flowchart LR
    APP(["Each<br/>Application"]) --> Q{"Still needed?"}
    Q -- "No" --> RET["🗑️ Retire"]
    Q -- "Yes" --> Q2{"Ready for<br/>cloud?"}
    Q2 -- "Not yet" --> KEEP["🏠 Retain"]
    Q2 -- "Yes" --> Q3{"How much<br/>change?"}
    Q3 -- "None" --> RH["📦 Rehost"]
    Q3 -- "Small" --> RP["🔧 Replatform"]
    Q3 -- "Redesign" --> RF["🏗️ Refactor"]
    Q3 -- "Replace" --> RB["🛒 Repurchase"]
    style RET fill:#ECEFF1,stroke:#607D8B,color:#1a1a1a
    style KEEP fill:#FFF8E1,stroke:#F9A825,color:#1a1a1a
    style RH fill:#E3F2FD,stroke:#1565C0,color:#1a1a1a
    style RP fill:#E8F5E9,stroke:#2E7D32,color:#1a1a1a
    style RF fill:#F3E5F5,stroke:#6A1B9A,color:#1a1a1a
    style RB fill:#FFF3E0,stroke:#EF6C00,color:#1a1a1a
```

| Strategy | Meaning | Typical use |
|---|---|---|
| 📦 **Rehost** | Move as-is ("lift & shift") | Quick moves, tight deadlines |
| 🔧 **Replatform** | Small improvements (e.g., managed database) | Reduce maintenance effort |
| 🏗️ **Refactor** | Redesign for the cloud | Scalability, modernisation |
| 🛒 **Repurchase** | Replace with a ready-made (SaaS) product | Standard business tools |
| 🏠 **Retain** | Keep where it is for now | Not ready or not worth moving yet |
| 🗑️ **Retire** | Switch off | No longer used |

---

## 🔗 Dependency Mapping & Migration Waves

Applications that talk to each other must move together. We map these links and group systems into **waves**, starting with the lowest risk.

```mermaid
flowchart LR
    W0["🧪 Wave 0<br/>Pilot<br/>Low-risk app"] --> W1["🌊 Wave 1<br/>Internal tools<br/>& non-critical apps"]
    W1 --> W2["🌊 Wave 2<br/>Business apps<br/>& their databases"]
    W2 --> W3["⭐ Wave 3<br/>Business-critical<br/>systems"]
    style W0 fill:#E8F5E9,stroke:#2E7D32,color:#1a1a1a
    style W1 fill:#E3F2FD,stroke:#1565C0,color:#1a1a1a
    style W2 fill:#FFF3E0,stroke:#EF6C00,color:#1a1a1a
    style W3 fill:#FDECEA,stroke:#C62828,color:#1a1a1a
```

**What we capture for each application**
- 🔌 Which systems it connects to (other apps, databases, file shares)
- 🌐 Third-party / partner connections and firewall allow-lists
- 🔑 Sign-in method (Active Directory, single sign-on)
- 📜 SSL certificates, domain names (DNS), and scheduled jobs
- ⏰ Busy periods and blackout dates (month-end, sales events)
- 🕒 Latency-sensitive links that must stay close together

---

## 📐 Design Documents: HLD & LLD

```mermaid
flowchart LR
    R["Business<br/>Requirements"] --> H["HLD<br/>High-Level Design<br/><i>What & Why</i>"]
    H --> L["LLD<br/>Low-Level Design<br/><i>How exactly</i>"]
    L --> B["Build &<br/>Deploy"]
    style H fill:#1565C0,color:#fff,stroke:#0D47A1
    style L fill:#2E7D32,color:#fff,stroke:#1B5E20
```

| | 🖼️ HLD — High-Level Design | 🔧 LLD — Low-Level Design |
|---|---|---|
| **Purpose** | The overall plan and direction | Detailed build instructions |
| **Answers** | *What* are we building and *why*? | *How* exactly will it be built? |
| **Prepared by** | Cloud / Solution Architects | Cloud, Network & DevOps Engineers |
| **Audience** | Leadership, project managers, architects | Technical teams |
| **Contents** | Target architecture, network layout, access model, service mapping | IP ranges, firewall rules, server sizes, access policies, step-by-step runbooks |
| **Format** | Diagrams and roadmap | Configuration files, scripts, runbooks |

> ✅ The HLD is approved first; the LLD follows and must stay consistent with it.

---

## 🔐 Security, Compliance & Governance

```mermaid
flowchart TB
    subgraph SEC["Security Layers"]
        direction LR
        I["👤 Identity<br/>MFA · Least privilege"] --> N["🌐 Network<br/>Firewalls · Private links"]
        N --> D["🔒 Data<br/>Encryption · Key vault"]
        D --> M["👁️ Monitoring<br/>Audit logs · Alerts"]
    end
    style SEC fill:#F5F7FA,stroke:#1F3A5F,color:#1a1a1a
```

| Area | What we put in place |
|---|---|
| 👤 **Identity & Access** | Named user accounts, multi-factor authentication (MFA), least-privilege roles, groups per team |
| 🔒 **Encryption** | Data encrypted at rest and in transit; keys stored in a key vault (OCI Vault / Azure Key Vault) |
| 🌐 **Network Security** | Private subnets, firewalls, security rules allowing only required ports, no unnecessary public IPs |
| 📜 **Compliance** | Meet applicable standards and laws (e.g., ISO 27001, PCI-DSS, GDPR, India DPDP Act); confirm **data residency** (data stays in the approved country / region) |
| 🏷️ **Governance** | Resource tagging (owner, cost centre, environment), naming standards, budgets and cost alerts, policies that block non-compliant setups |
| 📝 **Audit** | Audit logging enabled and retained as per policy |

---

## 🌍 Scenario 1 — Region to Region

**Example:** OCI Ashburn (US East) ➜ OCI Phoenix (US West)
**Why:** Move closer to users to reduce slowness.

```mermaid
flowchart LR
    subgraph R1["OCI — Ashburn (Source)"]
        V1["App Network<br/>VCN"] --- G1["Gateway<br/>DRG"]
    end
    subgraph R2["OCI — Phoenix (Target)"]
        G2["Gateway<br/>DRG"] --- V2["App Network<br/>VCN"]
    end
    G1 <== "Private Remote Peering" ==> G2
    style R1 fill:#FFF3E0,stroke:#EF6C00,color:#1a1a1a
    style R2 fill:#E8F5E9,stroke:#2E7D32,color:#1a1a1a
```

**Steps**
1. Measure current response times and decide what needs to move.
2. Confirm the target region has the required services and capacity.
3. Build the target network, servers, database, security, backup, and monitoring.
4. Set up private peering between regions (only if required) and test it.
5. Copy data, keep it in sync, and test the application in the new region.
6. On go-live: pause changes, send final updates, verify, and switch users.
7. If any check fails, users return to the original region.

---

## 🏢 Scenario 2 — Tenancy to Tenancy

**Example:** Hero-Honda OCI ➜ Hero OCI and Honda OCI
**Why:** Business split or change of ownership — each party needs its own account.

```mermaid
flowchart LR
    subgraph T1["Source Tenancy — Hero-Honda"]
        A1["Applications<br/>& Data"] --- D1["Gateway<br/>DRG"]
    end
    subgraph T2["Target Tenancy — Hero / Honda"]
        D2["Gateway<br/>DRG"] --- A2["Applications<br/>& Data"]
    end
    D1 <== "Private Peering<br/>(approved by both owners)" ==> D2
    style T1 fill:#F3E5F5,stroke:#6A1B9A,color:#1a1a1a
    style T2 fill:#E3F2FD,stroke:#1565C0,color:#1a1a1a
```

**Steps**
1. Identify source and target accounts, owners, regions, and applications.
2. Obtain written approval from **both** account owners.
3. Prepare the target account: network, servers, database, encryption keys, backup, monitoring.
4. Configure cross-account access permissions and private peering.
5. Confirm only approved systems can communicate.
6. Copy and validate data.
7. Both owners join the Go / No-Go decision on go-live day.
8. Remove temporary access after acceptance.

---

## ☁️ Scenario 3 — OCI to Azure

> **In short:** Move applications, databases, and files from **Oracle Cloud (OCI)** to **Microsoft Azure** in a planned, tested, and reversible way — keeping business disruption to a minimum.

| | |
|---|---|
| 📍 **Source** | Oracle Cloud Infrastructure (OCI) |
| 🎯 **Target** | Microsoft Azure |
| 🔌 **Connectivity** | OCI FastConnect ↔ Azure ExpressRoute (OCI Interconnect for Azure) — or VPN as fallback |
| ↩️ **Rollback location** | OCI (kept running until Azure is formally accepted) |
| ⏱️ **Typical duration** | 3–6 months, depending on number of applications |

### 3.1 🎯 Why Move from OCI to Azure?

| Business reason | What it means for you |
|---|---|
| 🔓 **Avoid vendor lock-in** | Not dependent on a single provider for pricing, features, or support |
| 🏢 **Align with Microsoft ecosystem** | Closer integration with Microsoft 365, Teams, Entra ID (single sign-on), Power BI |
| 🌍 **Multi-cloud resilience** | Critical services can run across two providers |
| 🧰 **Access to specific services** | Use Azure-specific AI, analytics, or developer tools |
| 🤝 **Company policy / merger** | Standardise on one cloud across the group |

### 3.2 🗺️ Service Mapping — OCI to Azure

Every OCI service has an Azure equivalent. This table is the starting point of the design.

| Category | OCI (Source) | Azure (Target) |
|---|---|---|
| 🖥️ **Compute** | Compute Instances (VM) | Azure Virtual Machines |
| ☸️ **Containers** | OKE (Kubernetes) | AKS (Azure Kubernetes Service) |
| ⚡ **Serverless** | OCI Functions | Azure Functions |
| 💾 **Block storage** | Block Volume | Azure Managed Disks |
| 🪣 **Object storage** | Object Storage | Azure Blob Storage |
| 📁 **File storage** | File Storage Service | Azure Files / Azure NetApp Files |
| 🗄️ **Oracle Database** | Base DB / Exadata / Autonomous DB | Oracle Database@Azure, Oracle on Azure VMs, or re-platform to Azure SQL / PostgreSQL |
| 🌐 **Private network** | VCN | Virtual Network (VNet) |
| 🧱 **Firewall rules** | Security Lists / NSGs | Network Security Groups (NSG) / Azure Firewall |
| 🚪 **Network gateway** | DRG | Virtual Network Gateway / Virtual WAN hub |
| 🛣️ **Private connectivity** | FastConnect | ExpressRoute |
| 🔒 **VPN** | Site-to-Site VPN | Azure VPN Gateway |
| ⚖️ **Load balancing** | Load Balancer | Azure Load Balancer / Application Gateway |
| 🛡️ **Web protection** | OCI WAF | Azure WAF / Front Door |
| 🌍 **DNS** | OCI DNS | Azure DNS |
| 👤 **Identity** | OCI IAM (users, groups, policies) | Microsoft Entra ID + Azure RBAC |
| 📂 **Resource organisation** | Tenancy → Compartments | Management Groups → Subscriptions → Resource Groups |
| 🔑 **Key management** | OCI Vault | Azure Key Vault |
| 🛟 **Security posture** | Cloud Guard | Microsoft Defender for Cloud |
| 📊 **Monitoring & logs** | Monitoring / Logging | Azure Monitor / Log Analytics |
| 🔔 **Notifications** | Notifications | Azure Monitor Action Groups |
| 🧑‍💻 **Secure admin access** | OCI Bastion | Azure Bastion |
| 💰 **Cost control** | Budgets / Cost Analysis | Azure Cost Management + Budgets |
| 🏗️ **Infrastructure as code** | Resource Manager (Terraform) | Terraform / Bicep |

### 3.3 🏛️ Target Architecture

```mermaid
flowchart LR
    subgraph OCI["🟥 Oracle Cloud — Source"]
        direction TB
        OVCN["VCN<br/>10.10.0.0/16"]
        OAPP["App Servers"]
        ODB[("Oracle DB")]
        OOS[("Object Storage")]
        ODRG["DRG"]
        OVCN --- OAPP
        OAPP --- ODB
        OVCN --- ODRG
    end
    subgraph LINK["🔌 Private Interconnect"]
        FC["FastConnect"] <==> ER["ExpressRoute"]
    end
    subgraph AZ["🟦 Microsoft Azure — Target"]
        direction TB
        subgraph HUB["Hub VNet · 10.20.0.0/16"]
            GW["ExpressRoute<br/>Gateway"]
            FW["Azure Firewall"]
            BAS["Bastion"]
            DNS["DNS"]
        end
        subgraph SPK1["Spoke · Dev/Test · 10.21.0.0/16"]
            D1["VMs"]
        end
        subgraph SPK2["Spoke · UAT · 10.22.0.0/16"]
            U1["VMs"]
        end
        subgraph SPK3["Spoke · Production · 10.23.0.0/16"]
            AG["App Gateway<br/>+ WAF"] --> P1["App VMs"]
            P1 --> PDB[("Database")]
        end
        GW --- FW
        FW --- SPK1
        FW --- SPK2
        FW --- SPK3
    end
    ODRG --- FC
    ER --- GW
    style OCI fill:#FDECEA,stroke:#C74634,color:#1a1a1a
    style AZ fill:#E3F2FD,stroke:#0078D4,color:#1a1a1a
    style HUB fill:#BBDEFB,stroke:#0078D4,color:#1a1a1a
    style LINK fill:#F5F5F5,stroke:#616161,color:#1a1a1a
```

**Key design principles**
- 🧭 **Hub-and-spoke:** shared services (firewall, gateway, DNS, Bastion) in the hub; each environment isolated in its own spoke
- 🔢 **No overlapping IP ranges** between OCI and Azure (e.g., OCI 10.10.0.0/16, Azure 10.20–10.23.0.0/16)
- 🔒 **No direct internet exposure** of servers — admin access only through Bastion
- 🛡️ **All traffic between OCI and Azure** flows over the private interconnect and through the firewall
- 🏷️ **Tagging** on every resource: owner, application, environment, cost centre

### 3.4 🔌 Connectivity Options

| Option | How it works | Best for | Consideration |
|---|---|---|---|
| 🥇 **OCI Interconnect for Azure** | OCI FastConnect linked directly to Azure ExpressRoute | Production, large data transfer, databases | Only in supported region pairs — confirm availability |
| 🥈 **Partner network provider** | FastConnect and ExpressRoute via a telecom / exchange provider | Regions without direct interconnect | Extra provider contract and lead time |
| 🥉 **Site-to-Site VPN** | Encrypted tunnel over the internet between OCI and Azure VPN gateways | Dev/test, small data volumes, backup path | Lower, variable bandwidth |

**Connectivity tests before migration:** routing both ways · DNS resolution · required ports open · bandwidth and latency measured · failover to backup path tested.

### 3.5 📦 How Each Component Moves

```mermaid
flowchart LR
    subgraph SRC["OCI"]
        A1["🖥️ VMs"]
        A2[("🗄️ Oracle DB")]
        A3[("🪣 Object Storage")]
        A4["📁 File Storage"]
        A5["☸️ OKE"]
    end
    subgraph TOOLS["Migration Method"]
        T1["Azure Migrate<br/>(server replication)"]
        T2["Data Pump / RMAN<br/>+ GoldenGate for sync"]
        T3["AzCopy / rclone"]
        T4["rsync / Robocopy"]
        T5["Redeploy via<br/>CI/CD pipelines"]
    end
    subgraph TGT["Azure"]
        B1["🖥️ Azure VMs"]
        B2[("🗄️ Oracle DB@Azure<br/>or Azure DB")]
        B3[("🪣 Blob Storage")]
        B4["📁 Azure Files"]
        B5["☸️ AKS"]
    end
    A1 --> T1 --> B1
    A2 --> T2 --> B2
    A3 --> T3 --> B3
    A4 --> T4 --> B4
    A5 --> T5 --> B5
    style SRC fill:#FDECEA,stroke:#C74634,color:#1a1a1a
    style TOOLS fill:#FFF8E1,stroke:#F9A825,color:#1a1a1a
    style TGT fill:#E3F2FD,stroke:#0078D4,color:#1a1a1a
```

| Component | Recommended approach | Downtime impact |
|---|---|---|
| 🖥️ **Application servers** | Azure Migrate replication (continuous copy), or rebuild with Terraform and redeploy the app | Minutes (final sync + switch) |
| 🗄️ **Oracle databases** | Initial load with Data Pump / RMAN, then continuous sync with Oracle GoldenGate until cutover | Near-zero with GoldenGate |
| 🔄 **Database re-platform** (e.g., to PostgreSQL / Azure SQL) | Schema conversion + Azure Database Migration Service; application code changes and full regression testing | Planned window |
| 🪣 **Object storage** | AzCopy or rclone bulk copy, then delta copy before cutover | None / minimal |
| 📁 **File shares** | rsync / Robocopy with a final delta sync | Short freeze |
| ☸️ **Containers (OKE)** | Push images to Azure Container Registry, redeploy manifests / Helm charts to AKS | Minimal (blue-green) |
| 🔑 **Secrets & certificates** | Re-create in Azure Key Vault; re-issue SSL certificates if required | None |
| 👤 **Users & access** | Map OCI groups to Entra ID groups and Azure RBAC roles | None |

> 🔐 **Licensing note:** Review Oracle licence terms for Azure (including Oracle Database@Azure and bring-your-own-licence rules) during the cost phase.

### 3.6 🛤️ Detailed Phase Plan

```mermaid
flowchart LR
    P1["1️⃣ Discover<br/>& Cost"] --> P2["2️⃣ Design"] --> P3["3️⃣ Build &<br/>Connect"] --> P4["4️⃣ Dev"] --> P5["5️⃣ QA"] --> P6["6️⃣ UAT"] --> P7["7️⃣ Prod<br/>Ready"] --> P8["8️⃣ Cutover"] --> P9["9️⃣ Hypercare"] --> P10["🔟 Close"]
    style P8 fill:#2E7D32,color:#fff
```

#### 1️⃣ Discovery & Cost
| | |
|---|---|
| **Activities** | Export OCI inventory (compute, storage, DB, network, IAM); map dependencies; measure data size and daily change rate; collect performance baseline; map each service to Azure; estimate Azure cost (compute, storage, egress from OCI, licences, interconnect, dual-running period) |
| **Owner** | Architect + Cloud team + Finance |
| **Deliverables** | Inventory, dependency map, service mapping, cost sheet, migration wave plan |
| **Exit criteria** | ✅ Budget and scope signed off |

#### 2️⃣ Design
| | |
|---|---|
| **Activities** | Azure landing zone (management groups, subscriptions, policies); hub-and-spoke network and IP plan; Entra ID and RBAC design; security (firewall, Key Vault, Defender); backup & DR; monitoring; RTO / RPO per application |
| **Owner** | Architect |
| **Deliverables** | HLD, LLD, security design, runbook draft |
| **Exit criteria** | ✅ Design approved by Security and client |

#### 3️⃣ Build & Connect
| | |
|---|---|
| **Activities** | Deploy landing zone with Terraform / Bicep; build hub and spokes; configure FastConnect ↔ ExpressRoute; firewall rules; private DNS between clouds; test connectivity and failover |
| **Owner** | Cloud & Network team |
| **Deliverables** | Working Azure environment, connectivity test report |
| **Exit criteria** | ✅ OCI ↔ Azure traffic flows privately and securely |

#### 4️⃣ Dev
| | |
|---|---|
| **Activities** | Replicate / deploy app servers; load masked database copy; configure app connection strings and DNS; developer smoke tests |
| **Owner** | App team + DBA |
| **Exit criteria** | ✅ Application starts and core functions work |

#### 5️⃣ QA
| | |
|---|---|
| **Activities** | Functional, integration, regression, performance (vs. baseline), and failover tests; defect fixing and retesting |
| **Owner** | QA team |
| **Exit criteria** | ✅ No open critical / high defects; QA sign-off |

#### 6️⃣ UAT
| | |
|---|---|
| **Activities** | Business users run real scenarios and reports; penetration test by Security; fix findings |
| **Owner** | Business owner + Security |
| **Exit criteria** | ✅ Signed UAT acceptance letter; pen-test passed |

#### 7️⃣ Production Readiness
| | |
|---|---|
| **Activities** | Build production; start continuous replication (Azure Migrate / GoldenGate); verify OCI backups; configure Azure backup, DR, monitoring and alerts; full dress rehearsal of cutover and rollback |
| **Owner** | All teams |
| **Exit criteria** | ✅ Replication healthy, rehearsal completed within the agreed window |

#### 8️⃣ Cutover → 9️⃣ Hypercare → 🔟 Close
See the runbook below.

### 3.7 🎯 Cutover Runbook (Example — Saturday Night Window)

```mermaid
gantt
    title Cutover Window (example)
    dateFormat HH:mm
    axisFormat %H:%M
    section Prepare
    Go/No-Go call                   :a1, 20:00, 30m
    Announce downtime               :a2, after a1, 15m
    section Freeze & Sync
    Stop app on OCI                 :b1, after a2, 15m
    Final DB & file sync            :b2, after b1, 60m
    Data validation                 :b3, after b2, 45m
    section Switch
    Start app in Azure              :c1, after b3, 30m
    Smoke tests                     :c2, after c1, 45m
    Business approval               :milestone, c3, after c2, 0m
    DNS switch to Azure             :c4, after c2, 15m
    section Monitor
    Hypercare begins                :d1, after c4, 120m
```

| Time | Step | Owner | ✅ Check |
|---|---|---|---|
| T-0:00 | Go / No-Go call — all owners present, replication lag near zero | Change Lead | All green |
| T+0:30 | Notify users; enable maintenance page | Change Lead | Message sent |
| T+0:45 | Stop application on OCI; block new writes | App team | No active sessions |
| T+1:00 | Final GoldenGate / replication sync; final file delta copy | DBA / Cloud | Lag = 0 |
| T+2:00 | Validate data: record counts, checksums, key records | DBA | Match 100% |
| T+2:45 | Start application in Azure | App team | Services healthy |
| T+3:15 | Smoke tests: login, key transactions, reports, integrations | App + QA | All pass |
| T+4:00 | Business owner approval | Business owner | **GO** |
| T+4:00 | Switch DNS / traffic to Azure | Network team | Users land on Azure |
| T+4:15 | Remove maintenance page; start hypercare monitoring | All | Error rate normal |

### 3.8 ↩️ Rollback Plan (Return to OCI)

```mermaid
flowchart TD
    A{"Critical issue<br/>in Azure?"} -- "No" --> B["✅ Continue hypercare"]
    A -- "Yes" --> C{"Before DNS<br/>switch?"}
    C -- "Yes" --> D["Restart app on OCI<br/>(no data changed)"]
    C -- "No" --> E["Stop writes in Azure"]
    E --> F["Sync new Azure data<br/>back to OCI"]
    F --> G["Point DNS back to OCI"]
    G --> H["Validate & reopen OCI"]
    style B fill:#2E7D32,color:#fff
    style D fill:#EF6C00,color:#fff
    style H fill:#EF6C00,color:#fff
```

**Rollback triggers (agreed in advance)**
- ❌ Data validation mismatch that cannot be fixed within the window
- ❌ Critical business function not working
- ❌ Performance significantly below baseline
- ❌ Cutover exceeding the agreed downtime (RTO)

> 🛡️ **Golden rule:** Never allow OCI and Azure to accept changes at the same time. OCI stays intact (read-only) until Azure is formally accepted.

### 3.9 👀 Hypercare & Closure

| Stage | Activities |
|---|---|
| 👀 **Hypercare (48 hrs – 2 weeks)** | 24×7 monitoring, daily check-ins with business, rapid fix of issues |
| 📈 **Optimise** | Right-size VMs, apply reserved pricing, review Azure Advisor recommendations |
| 📚 **Handover** | As-built documents, runbooks, training for support team |
| 🧹 **Close OCI** | Stop replication; remove interconnect and temporary rules; final OCI backup archived; delete OCI resources after retention period and written approval |

### 3.10 ⚠️ Scenario-Specific Risks

| Risk | Mitigation |
|---|---|
| Interconnect not available in chosen regions | Confirm region pairs early; use partner provider or VPN |
| High data-transfer (egress) charges from OCI | Estimate in cost phase; compress data; transfer over interconnect |
| Oracle licensing on Azure | Licence review before design sign-off |
| Oracle features not supported after re-platform | Prefer Oracle Database@Azure / Oracle on VM, or thorough compatibility testing |
| Latency between app and DB during split migration | Move app and its database in the same wave |
| Team unfamiliar with Azure | Training and Azure-experienced support during hypercare |

### 3.11 ✅ OCI → Azure Readiness Checklist

- [ ] Service mapping and Azure cost approved
- [ ] Landing zone, hub-and-spoke, and IP plan built
- [ ] FastConnect ↔ ExpressRoute tested (plus backup path)
- [ ] Entra ID groups and RBAC roles mapped from OCI IAM
- [ ] Key Vault secrets and SSL certificates in place
- [ ] Replication (Azure Migrate / GoldenGate) healthy
- [ ] Dev, QA, UAT signed off; pen-test passed
- [ ] Azure backup, DR, monitoring, alerts active
- [ ] Cutover and rollback rehearsed
- [ ] OCI kept intact until acceptance

---

## 🏭 Scenario 4 — On-Premises to Cloud

**Example:** Company data center ➜ OCI
**Why:** Hardware out of warranty · Application upgrades · Need for AI / GPU capacity

```mermaid
flowchart LR
    subgraph DC["🏭 Company Data Center"]
        S1["Servers"] --- S2[("Databases")]
    end
    subgraph OCI["☁️ Oracle Cloud"]
        LZ["Landing Zone<br/>Network · Security · Access"] --- APP["Applications<br/>& Databases"]
    end
    DC == "FastConnect<br/>(Primary — private)" ==> OCI
    DC -. "Site-to-Site VPN<br/>(Backup — encrypted internet)" .-> OCI
    style DC fill:#ECEFF1,stroke:#455A64,color:#1a1a1a
    style OCI fill:#FDECEA,stroke:#C74634,color:#1a1a1a
```

| Connection | Best for |
|---|---|
| 🛣️ **FastConnect** | Production — private, dedicated, consistent speed |
| 🔒 **Site-to-Site VPN** | Smaller or test workloads, or as a backup path |

**Steps**
1. Record every server: age, usage, storage, operating system, and dependencies.
2. Decide for each application: move as-is, upgrade, rebuild, replace, or retire.
3. For AI workloads, confirm GPU availability and capacity in the chosen region.
4. Build the cloud foundation, network, security, backup, and disaster recovery.
5. Set up FastConnect / VPN, with a backup path for critical systems.
6. Migrate a low-risk system first, then move the rest in planned waves.
7. Go-live, verify, and keep the old servers available until sign-off.

---

## 🧪 Environment Promotion

Every application is tested in stages before real users see it.

```mermaid
flowchart LR
    DEV["🧑‍💻 Dev<br/>Developers verify<br/>basic functions"] --> QA["🧪 QA<br/>Testers find<br/>& fix defects"]
    QA --> UAT["👔 UAT<br/>Business users approve<br/>+ Security test"]
    UAT --> PROD["🚀 Production<br/>Live for<br/>all users"]
    style DEV fill:#E3F2FD,stroke:#1565C0,color:#1a1a1a
    style QA fill:#FFF8E1,stroke:#F9A825,color:#1a1a1a
    style UAT fill:#F3E5F5,stroke:#6A1B9A,color:#1a1a1a
    style PROD fill:#E8F5E9,stroke:#2E7D32,color:#1a1a1a
```

| Environment | Data used | Sign-off |
|---|---|---|
| 🧑‍💻 **Dev** | Test / masked data | Development team |
| 🧪 **QA** | Masked data | QA team |
| 👔 **UAT** | Business-approved data | Business owner (acceptance letter) + Security |
| 🚀 **Production** | Live data | Go / No-Go decision |

---

## ✔️ Data Validation

Before any sign-off we prove the data arrived **complete and correct**.

| Check | How |
|---|---|
| 🔢 **Record counts** | Number of rows / files matches between source and target |
| 🧮 **Checksums** | Digital fingerprints of files and tables match |
| 🔍 **Sample checks** | Key records (customers, orders, balances) compared field by field |
| 📊 **Report comparison** | Same business reports produce the same totals on both sides |
| 🔁 **Sync lag** | Replication delay is near zero before cutover |

---

## 💾 Backup, DR & Monitoring

The new environment must be **protected and watched from day one**.

```mermaid
flowchart LR
    P["🏭 Primary Region<br/>Production"] -- "Replication" --> DR["🛟 DR Region<br/>Standby copy"]
    P -- "Scheduled backups" --> B[("💾 Backup<br/>Storage")]
    P -- "Metrics & logs" --> MON["📊 Monitoring<br/>& Alerts"]
    MON --> OPS["👩‍💻 Support Team<br/>On-call"]
    style P fill:#E8F5E9,stroke:#2E7D32,color:#1a1a1a
    style DR fill:#FFF3E0,stroke:#EF6C00,color:#1a1a1a
    style MON fill:#E3F2FD,stroke:#1565C0,color:#1a1a1a
```

- 💾 **Backups:** scheduled, encrypted, and **restore-tested** (a backup is only useful if it restores)
- 🛟 **Disaster Recovery:** standby copy in a second region, meeting the agreed RTO / RPO; DR drill performed
- 📊 **Monitoring:** CPU, memory, disk, application errors, response time, database health
- 🔔 **Alerts:** routed to the support team with clear escalation paths
- 📏 **Performance baseline:** measured on the old system first, so the new one can be compared fairly

---

## 📅 Indicative Timeline

> ⏱️ Durations are indicative and are finalised after the Discovery phase.

```mermaid
gantt
    title Indicative Migration Timeline
    dateFormat  YYYY-MM-DD
    axisFormat  Wk %W
    section Plan
    Discovery & Assessment     :a1, 2026-01-05, 14d
    Cost & Approval            :a2, after a1, 7d
    Design (HLD / LLD)         :a3, after a2, 14d
    section Build
    Landing Zone Setup         :b1, after a3, 45d
    Connectivity               :b2, after a3, 14d
    section Migrate & Test
    Dev                        :c1, after b1, 14d
    QA                         :c2, after c1, 14d
    UAT & Security Test        :c3, after c2, 14d
    section Go-Live
    Production Readiness       :d1, after c3, 7d
    Go-Live                    :milestone, d2, after d1, 1d
    Hypercare (48 hrs)         :d3, after d2, 2d
```

---

## 🎯 Go-Live (Cutover) Plan

### Before Go-Live Day

| When | Action |
|---|---|
| 📅 **2 weeks before** | Announce the go-live date and downtime window to all users |
| 📅 **1 week before** | Full rehearsal (dry run) of cutover **and** rollback; timings recorded |
| 📅 **3 days before** | Change freeze — no new releases on the source system |
| 📅 **48 hours before** | Lower DNS TTL (so the address switch takes effect quickly) |
| 📅 **1 day before** | Confirm SSL certificates, licences, and third-party allow-lists for new IP addresses; verify backups |

### Sequence of Events

```mermaid
sequenceDiagram
    autonumber
    participant CL as Change Lead
    participant SRC as Source System
    participant DBA as Database Team
    participant TGT as Target System
    participant BIZ as Business Owner
    CL->>CL: Go / No-Go review
    CL->>SRC: Stop application (freeze changes)
    SRC->>TGT: Send final data
    DBA->>TGT: Verify data
    CL->>TGT: Run smoke tests
    TGT-->>BIZ: Results
    BIZ->>CL: Approval to go live
    CL->>TGT: Switch users to new system
    Note over CL,TGT: 48-hour close monitoring
```

### Go / No-Go Decision

```mermaid
flowchart TD
    A["All checks complete"] --> B{"Every check<br/>passed?"}
    B -- "✅ Yes" --> C["🟢 GO<br/>Switch users to new system"]
    C --> D["48-hour monitoring"]
    D --> E["Handover & close"]
    B -- "❌ No" --> F["🔴 NO-GO<br/>Stay on / return to source"]
    F --> G["Fix issues &<br/>reschedule"]
    style C fill:#2E7D32,color:#fff
    style F fill:#C62828,color:#fff
```

> 🛡️ **Safety rule:** Only one system accepts changes at any time. The original system stays available until the new one is formally accepted.

---

## 🔧 Post-Migration: Optimise, Hand Over & Decommission

```mermaid
flowchart LR
    A["🚀 Go-Live"] --> B["👀 Hypercare<br/>48 hrs – 2 wks"]
    B --> C["📈 Optimise<br/>Right-size & cost"]
    C --> D["📚 Handover<br/>Docs & training"]
    D --> E["🗑️ Decommission<br/>Old system"]
    style A fill:#2E7D32,color:#fff
    style E fill:#607D8B,color:#fff
```

| Activity | Details |
|---|---|
| 📈 **Right-sizing** | Adjust server sizes based on real usage after 2–4 weeks |
| 💰 **Cost optimisation** | Auto-shutdown for non-production, reserved / committed pricing, remove unused resources |
| 📚 **Documentation** | Updated architecture diagrams, runbooks, and an as-built document |
| 🎓 **Knowledge transfer** | Training for support and operations teams; support model and SLAs agreed |
| 🗑️ **Decommissioning** | After sign-off and retention period: final backup, secure data wipe, certificate of destruction, cancel old contracts and licences |
| 📝 **Lessons learned** | Review what went well and what to improve for the next wave |

---

## ⚠️ Risk Register

| Risk | Impact | Mitigation |
|---|:-:|---|
| Hidden application dependency discovered late | 🔴 High | Dependency mapping, pilot wave, extended testing |
| Data loss or corruption during transfer | 🔴 High | Verified backups, checksums, record-count validation |
| Downtime longer than agreed | 🟠 Medium | Rehearsed cutover with timings, rollback trigger time |
| Performance worse than before | 🟠 Medium | Performance baseline and load testing in QA |
| Cost overrun | 🟠 Medium | Budgets, cost alerts, tagging, right-sizing |
| Security gap in new setup | 🔴 High | Security review, penetration test, least-privilege access |
| Licence non-compliance | 🟠 Medium | Licence review in cost phase (BYOL / new licences) |
| Key staff unavailable on go-live | 🟢 Low | Named backups for every role |

---

## 📣 Communication Plan

| Audience | What | When | Channel |
|---|---|---|---|
| 💼 Leadership | Progress, risks, decisions | Weekly | Status report / meeting |
| 👥 End users | Go-live date, downtime, what changes | 2 weeks & 1 day before, go-live day | Email / intranet |
| 🛠️ Project teams | Tasks, blockers | Daily | Stand-up call |
| 🤝 Third parties / vendors | New IPs, allow-list changes, go-live window | 2 weeks before | Email |
| 🆘 Support desk | Known issues, escalation contacts | Before go-live | Briefing + runbook |

---

## 📈 Success Criteria

The migration is complete when:

- ✅ All in-scope applications run in the target with **no critical defects**
- ✅ Downtime and data loss stayed **within the agreed RTO / RPO**
- ✅ Performance is **equal to or better** than the pre-migration baseline
- ✅ Security review and penetration test **passed**
- ✅ Monthly cost is **within the approved budget**
- ✅ Backups, DR, and monitoring are **live and tested**
- ✅ Business owner has **signed the acceptance** and the old system is decommissioned

---

## 👥 Roles & Responsibilities (RACI)

> **R** = Responsible (does the work) · **A** = Accountable (final approval) · **C** = Consulted · **I** = Informed

| Activity | Change Lead | Architect | Cloud / Network | App Team | DBA | Security | QA | Business Owner |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Discovery & cost | C | **A** | R | C | C | C | I | C |
| Design (HLD / LLD) | I | **A** | R | C | C | C | I | I |
| Landing zone & network | I | **A** | R | I | I | C | I | I |
| Data migration | C | C | C | C | **R/A** | I | I | I |
| Testing (QA / UAT) | I | I | C | R | C | C | R | **A** |
| Security testing | I | C | C | C | I | **R/A** | I | I |
| Go / No-Go & cutover | **R** | C | R | R | R | C | C | **A** |
| Decommissioning | R | C | R | C | C | C | I | **A** |

| Role | Responsibility |
|---|---|
| 🎬 **Change Lead** | Coordinates go-live and records the Go / No-Go decision |
| 📐 **Architect** | Owns the design and technical decisions |
| 👨‍💻 **Application Team** | Deploys and verifies the application |
| 🗄️ **Database Team (DBA)** | Migrates and validates data |
| 🌐 **Cloud & Network Team** | Builds the cloud foundation and connectivity |
| 🔐 **Security Team** | Approves access and encryption; performs penetration testing |
| 🧪 **QA Team** | Tests functions, performance, and stability |
| 💼 **Business Owner** | Approves UAT and gives the final Go decision |

---

## ✅ Readiness Checklists

<table>
<tr>
<td valign="top" width="50%">

### 🗃️ Inventory (what we collect)
- 🖥️ Servers — size, CPU, memory, usage
- 💾 Storage — disks and file storage
- 🗄️ Databases — type, version, size
- 🌐 Network — IP ranges, sub-networks
- 🔐 Access — users, groups, permissions
- ⚖️ Load balancers
- 🔢 Private and public IP addresses
- 📍 Primary and disaster-recovery regions
- 🔌 Application dependencies & integrations
- 📜 SSL certificates & domain names
- 🔑 Software licences
- ⏰ Scheduled jobs & batch processes
- 📏 Current performance baseline

</td>
<td valign="top" width="50%">

### 🚦 Go-Live Readiness
- [ ] Budget and design approved
- [ ] Target environment tested
- [ ] Dev, QA, and UAT signed off
- [ ] Security findings resolved
- [ ] Backups verified
- [ ] Data copy healthy
- [ ] All owners available
- [ ] Rollback plan rehearsed
- [ ] DNS TTL lowered
- [ ] SSL certificates & licences in place
- [ ] Third-party allow-lists updated
- [ ] Monitoring, alerts & DR active
- [ ] Users & support desk notified
- [ ] Business owner says **GO**

</td>
</tr>
</table>

---

## 📖 Glossary

| Term | Meaning |
|---|---|
| **OCI** | Oracle Cloud Infrastructure — Oracle's cloud platform |
| **Azure** | Microsoft's cloud platform |
| **Region** | A geographic location with cloud data centers (e.g., Ashburn, Phoenix) |
| **Tenancy** | An organisation's own secure account in the cloud |
| **VCN / VNet** | A private network in the cloud (Oracle / Microsoft) |
| **DRG** | A gateway that connects a cloud network to other networks |
| **Remote Peering** | A private link between networks in different regions or accounts |
| **FastConnect / ExpressRoute** | Dedicated private connections into Oracle / Microsoft clouds |
| **Site-to-Site VPN** | An encrypted connection over the internet |
| **Landing Zone** | The secure, pre-configured foundation of a cloud environment |
| **RTO** | Recovery Time Objective — maximum acceptable downtime |
| **RPO** | Recovery Point Objective — maximum acceptable data loss |
| **UAT** | User Acceptance Testing — business users confirm the system works |
| **Cutover / Go-Live** | The moment users switch to the new system |
| **Rollback** | Returning to the original system if a problem occurs |
| **Hypercare** | A period of close monitoring right after go-live |
| **DR** | Disaster Recovery — a standby copy in another region |
| **DNS TTL** | How long computers remember an address before re-checking it |
| **Egress** | Charges for data leaving a cloud |
| **BYOL** | Bring Your Own Licence — reuse existing software licences in the cloud |
| **Wave** | A group of applications migrated together |
| **RACI** | Responsible, Accountable, Consulted, Informed — who does what |
| **Data residency** | Keeping data inside an approved country or region |

---

## ❓ Frequently Asked Questions

<details>
<summary><b>What is cloud migration?</b></summary>
<br>
Moving applications, data, and services from one location — a company data center or another cloud — to a cloud platform, with minimal disruption to the business.
</details>

<details>
<summary><b>Will there be downtime?</b></summary>
<br>
A short, planned window is usually needed on go-live day to send the final data and switch users. The acceptable downtime (<b>RTO</b>) and data loss (<b>RPO</b>) are agreed with you in the Design phase.
</details>

<details>
<summary><b>What are RTO and RPO?</b></summary>
<br>
<b>RTO</b> is how long the system may be unavailable. <b>RPO</b> is how much recent data could be lost. Example: RTO 4 hours, RPO 15 minutes.
</details>

<details>
<summary><b>What is the difference between HLD and LLD?</b></summary>
<br>
The <b>HLD</b> is the overall plan — what we build and why. The <b>LLD</b> is the detailed build guide — exact settings and steps.
</details>

<details>
<summary><b>What is a landing zone?</b></summary>
<br>
A secure, ready-made cloud foundation — networks, access controls, security, logging, and monitoring — set up before any application moves in.
</details>

<details>
<summary><b>How is the connection between environments secured?</b></summary>
<br>
Using private connections (Remote Peering, FastConnect, ExpressRoute) or encrypted VPNs. Only approved systems and ports are allowed to communicate.
</details>

<details>
<summary><b>FastConnect or VPN — which is better?</b></summary>
<br>
<b>FastConnect</b> is private and consistent, best for production. <b>VPN</b> runs securely over the internet; it is cheaper and suits test systems or as a backup path.
</details>

<details>
<summary><b>Why must IP ranges not overlap?</b></summary>
<br>
If two networks use the same addresses, traffic cannot be routed correctly — like two streets with identical house numbers.
</details>

<details>
<summary><b>How is data copied?</b></summary>
<br>
Depending on the type: secure file copy (<code>scp</code> / <code>rsync</code>), cloud object storage for large volumes, and specialised database tools (e.g., Data Pump, GoldenGate, Zero Downtime Migration) for databases.
</details>

<details>
<summary><b>What is UAT and why does it matter?</b></summary>
<br>
User Acceptance Testing — your business users test their day-to-day tasks on the new system. Go-live only happens after their written approval.
</details>

<details>
<summary><b>Why is penetration testing done?</b></summary>
<br>
Security experts try to break into the new system in a controlled way, so any weaknesses are fixed before going live.
</details>

<details>
<summary><b>What if something goes wrong on go-live day?</b></summary>
<br>
We follow the <b>No-Go</b> path: users stay on or return to the original system, issues are fixed, and go-live is rescheduled. The original system is kept until the new one is formally accepted.
</details>

<details>
<summary><b>How do you make sure nothing is missed?</b></summary>
<br>
Through a detailed inventory, dependency mapping, a pilot wave, and data validation (record counts, checksums, report comparisons) before sign-off.
</details>

<details>
<summary><b>What happens to the old servers?</b></summary>
<br>
They stay available until the new system is formally accepted. Then data is securely wiped, a certificate of destruction is issued, and old contracts and licences are closed.
</details>

<details>
<summary><b>How are cloud costs kept under control after migration?</b></summary>
<br>
Right-sizing after go-live, budgets and cost alerts, resource tagging, switching off non-production systems out of hours, and committed-use pricing.
</details>

<details>
<summary><b>What migration strategies are available for each application?</b></summary>
<br>
<b>Rehost</b> (move as-is), <b>Replatform</b> (small improvements), <b>Refactor</b> (redesign), <b>Repurchase</b> (switch to a ready-made service), <b>Retain</b> (keep), or <b>Retire</b> (switch off).
</details>

---

## 📝 Items to Confirm with Client

- [ ] Direction of migration (OCI ➜ Azure or Azure ➜ OCI) and rollback location
- [ ] Source and target regions
- [ ] Availability of private interconnect in chosen regions
- [ ] IP address ranges on both sides
- [ ] Application and database types
- [ ] Go-live window, acceptable downtime (RTO), and data loss (RPO)
- [ ] Compliance requirements and data-residency rules
- [ ] Existing licences (BYOL eligibility)
- [ ] Blackout dates (month-end, peak business periods)
- [ ] Third-party / partner systems that need new IP allow-listing
- [ ] Support model after go-live (who supports what, SLAs)

---

<div align="center">

**☁️ Plan carefully · Test thoroughly · Go live confidently**

</div>
