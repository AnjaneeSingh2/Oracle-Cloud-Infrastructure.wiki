## 🚨 Disaster Recovery (DR) in Cloud Infrastructure

**Disaster Recovery (DR)** is the set of policies, tools, and procedures used to restore IT infrastructure, applications, and data after a major outage or disaster. The overarching objective is simple: **minimize downtime, eliminate catastrophic data loss, and maintain uninterrupted business continuity**. 🌐💼
If a primary production environment goes down due to hardware failures, data corruption, ransomware, or regional outages, traffic is failed over to the DR environment to keep operations running.

### 📋 1. Core Requirements of Disaster Recovery

Before building a DR strategy, both business and technical prerequisites must be mapped out:

* 🔍 **Identify Critical Applications**: Classify workloads based on priority. In a banking system, transaction-processing engines take priority over internal reporting tools.

* ⏱️ **Define RTO & RPO**:

   * **RTO (Recovery Time Objective)**: Maximum acceptable duration of downtime. (e.g., RTO = 2 Hours means systems must be live within 2 hours of an outage).
   * **RPO (Recovery Point Objective)**: Maximum acceptable amount of data loss measured in time. (e.g., RPO = 30 Minutes means you can lose at most 30 minutes of transactions).

* 💾 **Backup & Replication**: Establish real-time or interval-based synchronization mechanisms:

   * 📦 Block Volume & Boot Volume Snapshots
   * 🗄️ Object Storage Buckets (e.g., Cross-Region Replication)
   * 🛢️ Database Replication (Data Guard, Read Replicas, Automated Backups)

* 🏗️ **Recovery Infrastructure**: Stand up secondary target infrastructure (Compute, VCN, Subnets, Storage, Load Balancers, DNS routing).

* 🔒 **Network & Security Alignment**: Replicate security policies to ensure instant cross-component communication upon failover:

  * 🌐 Route Tables & Gateways
  * 🛡️ Security Lists & Network Security Groups (NSGs)
  * 🔑 IAM Policies & Secret Management

### 🎯 2. Benefits of Disaster Recovery

```
                     +---------------------------+
                     |  Primary Production Site  |
                     +-------------+-------------+
                                   |
                         [ Real-Time / Sync ]
                         [   Replication    ]
                                   |
                                   v
                     +---------------------------+
                     |  Secondary DR Environment |
                     +---------------------------+
```

<img width="610" height="382" alt="image" src="https://github.com/user-attachments/assets/901dd5ff-0a65-408c-b79e-15b101c4a57e" />

### 💡 3. Important Design Considerations

When architecting a DR topology, balance cost against business risk:

1. ⏱️ **RTO/RPO Alignment**: Lower RTO/RPO requirements demand expensive architectures (e.g., Active-Active across regions).

2. 💰 **Cost Management**: Full multi-region mirror environments double running costs. 

Pick an appropriate strategy:

          * **Cold Standby (Pilot Light)**: Minimal core services running; scale up on failure. (Low Cost)
          * **Warm Standby**: Scaled-down shadow environment running constantly. (Medium Cost)
          * **Hot Standby (Active-Active)**: Full capacity live across two regions simultaneously. (High Cost)

3. 📍 **Recovery Location**: Geographically isolate primary and DR sites (e.g., separate Availability Domains or distinct Cloud Regions).
4. 🔄 **Replication Frequency**: Synchronous for zero-RPO mission-critical databases; Asynchronous for standard file storage.
5. 🧪 **Mandatory DR Testing**: Regularly execute mock failovers to ensure automation scripts, DNS failovers, and security policies function properly.
6. 📖 **Documentation & Runbooks**: Maintain updated, step-by-step playbooks detailing roles, execution steps, and verification checks.

### 🗣️ Interview Cheat Sheet

| **Question**: What are the key requirements, benefits, and considerations when designing a Disaster Recovery architecture?

Disaster Recovery (DR) is the process of restoring systems, data, and applications after a major system failure or regional outage to preserve business continuity.

• **Requirements**:
  1. Identify critical workloads and define target RTO (downtime limit) and RPO (data loss limit).
  2. Provision backup/replication channels (snapshots, database cross-region sync).
  3. Prepare target cloud infrastructure (Compute, VCN, Storage, DB, DNS, IAM, and Security Lists).

• **Benefits**:
  Downtime mitigation, minimal data loss, continuous business availability, structured incident management, and regulatory compliance.

• **Key Design Considerations**:
  Trade-offs between cost and performance (Hot vs. Warm vs. Cold DR), geographic isolation, replication frequency, automated DR testing, and well-maintained runbooks.
