# Dynamic Routing Gateway (DRG) Overview

> [!NOTE]
> This documentation outlines the core concepts, routing mechanics, and architectural topology for using Dynamic Routing Gateways (DRG) within Oracle Cloud Infrastructure (OCI).

## 🌐 Executive Overview

A **Dynamic Routing Gateway (DRG)** serves as a managed, virtual transit router inside Oracle Cloud Infrastructure (OCI). It acts as a single hub to interconnect:

* **Virtual Cloud Networks (VCNs)** across the same or different tenancies/regions.
* **On-premises networks** via OCI FastConnect or IPSec VPN.
* **Cross-region networks** via Remote Peering Connections (RPC).

In a **Hub-and-Spoke topology**, the DRG operates as the central transit point handling all cross-network communication.

## 📖 Overview & Core Concepts

The **Dynamic Routing Gateway (DRG)** is a fully managed, highly available, and redundant **virtual transit router** inside Oracle Cloud Infrastructure (OCI). 

It acts as the single logical backbone connection point to seamlessly route traffic between disparate network environments without exposing traffic to the public internet.

```
                     ┌───────────────────────────────────┐
                     │   Oracle Cloud Infrastructure     │
                     │  ┌─────────────────────────────┐  │
┌─────────────────┐  │  │        OCI Backbone         │  │  ┌─────────────────┐
│ On-Premises Data│  │  │                             │  │  │ Remote Region   │
│ Center / Office ├──┼──┼─► [ Dedicated Network Path ]┼──┼──┤ OCI Tenancy     │
└─────────────────┘  │  │              │              │  │  └─────────────────┘
                     │  │              ▼              │  │
                     │  │   ┌─────────────────────┐   │  │
                     │  │   │ Dynamic Routing     │   │  │
                     │  │   │ Gateway (DRG)       │   │  │
                     │  │   └──────────┬──────────┘   │  │
                     │  │              │              │  │
                     │  └──────────────┼──────────────┘  │
                     │                 ▼                 │
                     │        [ Private VCNs ]           │
                     └───────────────────────────────────┘
```

## 🎯 Primary Capabilities

* 🌉 **Cross-VCN Communication**: Route traffic between multiple Virtual Cloud Networks within the same or different tenancies.
* 🔌 **Hybrid Cloud Connectivity**: Connect OCI resources securely to on-premises enterprise networks via OCI FastConnect or IPSec VPN.
* 🌐 **Cross-Region Peering**: Interconnect VCNs across geographical OCI regions via Remote Peering Connections (RPC).

### 🏛️ Architectural Topology: Hub-and-Spoke

```
                  +--------------------------+
                  |  🛠️ Hub VCN (Shared/Sec)  |
                  +------------+-------------+
                               |
                   +-----------v-----------+
                   |  🔀 Central DRG v2    |
                   +----+-------------+----+
                        |             |
        +---------------+             +---------------+
        |                                             |
+-------v------------------+               +----------v---------------+
| 🎯 Spoke VCN A (Workload)|               | 🎯 Spoke VCN B (Workload)|
+--------------------------+               +--------------------------+
```

### 🔑 How It Operates:

* **The Hub VCN** 🛠️: Typically houses centralized services such as Next-Generation Firewalls (NGFWs), domain controllers, management jump hosts, and shared logging tools.
* **The DRG** 🔀: Acts as the transit point that connects all Spokes to the Hub and to each other.
* **Spoke VCNs** 🎯: Isolated environments hosting workload application tiers (e.g., Development, Staging, Production). Spokes do not talk directly to each other unless explicitly routed through the DRG.

### 🔌 Deep Dive: DRG Attachments

A DRG Attachment is the bridge or network interface connecting a specific network resource to a DRG.

> [!IMPORTANT]
> 1:1 Mapping Rule: Every VCN or external link requires its own distinct attachment to communicate via the DRG.

📌 Supported Attachment Types:

* 🏢 **VCN Attachment**: Connects an entire VCN to the DRG.
* 🔒 **IPSec VPN Attachment**: Connects an encrypted VPN tunnel from an on-premises network.
* ⚡ **Virtual Circuit Attachment**: Connects a dedicated OCI FastConnect link.
* 🌍 **Remote Peering Connection (RPC)**: Connects a DRG in one region to a DRG in another region.
* 🛡️ **Loopback Attachment**: Used for advanced routing scenarios such as traffic inspection and firewall insertion.

## 🚦 Dual-Layer Routing Architecture

```
┌────────────────────────────────────────────────────────┐
│ 📍 LAYER 1: VCN Route Table                           │
│ "Should this packet leave the subnet and go to DRG?"   │
└───────────────────────────┬────────────────────────────┘
                            │
                            ▼
┌────────────────────────────────────────────────────────┐
│ 📍 LAYER 2: DRG Route Table                           │
│ "Which attachment should this packet be sent out of?"  │
└────────────────────────────────────────────────────────┘
```
**1. Subnet / VCN Level Routing** 📍

* **Where it lives**: Assigned to individual Subnets or Ingress Routing Gateways inside the VCN.
* **Role**: Acts as the egress rule. It evaluates traffic leaving a virtual virtual machine (VNIC) and directs target CIDRs (e.g., 10.2.0.0/16) to the DRG target.

**2. DRG Internal Routing** 📍

* **Where it lives**: Inside the DRG itself. Each DRG Attachment is assigned a specific DRG Route Table.
* **Role**: Evaluates packets arriving at the DRG and determines the target attachment destination.

> [!TIP]
> 🧠 Static vs. Dynamic Routing:
> * Static Routes: Manually defined routes entered into the DRG Route Table.
> * Dynamic Routes: Automatically learned routes using Dynamic Route Distributions (DRD) via protocols like BGP (Border Gateway Protocol) over FastConnect/VPN.


## 🛡️ Security & Asymmetric Routing Considerations

> [!WARNING]
> ⚠️ **Communication is Bidirectional!**
> Successfully delivering a packet to a destination is only half the battle. Return packets must also have valid routes and security clearance to travel back to the source.

```
Forward Path:  VCN A ➡️ Subnet RT ➡️ DRG ➡️ DRG RT ➡️ VCN B
Return Path:   VCN B ➡️ Subnet RT ➡️ DRG ➡️ DRG RT ➡️ VCN A
```
### Mandatory Requirements for Successful Communication:

* 📑 **Matching Return Routes**: Both VCN B's subnet route table and DRG Attachment B's route table must know how to route return traffic back to VCN A (`10.1.0.0/16`).
* 🛡️ **Security Rules (NSGs / Security Lists)**:
  * **Source VCN A**: Stateful Egress rule allowing outbound traffic to VCN B.
  * **Destination VCN B**: Stateful Ingress rule allowing inbound traffic from VCN A.

### 🌟 Key Architectural Benefits

<img width="537" height="281" alt="image" src="https://github.com/user-attachments/assets/0aec7dc3-4d7f-428f-b499-b39e2367d07b" />

### 💡 Operational Best Practices

* 📐 **Avoid IP Overlap**: Plan CIDR allocations carefully across VCNs and on-premises networks to prevent route conflicts inside DRG route tables.
* 🏷️ **Use Route Distributions**: Leverage DRG Dynamic Route Distributions (DRD) for hybrid connections to automatically learn dynamic BGP routes without manual intervention.
* 🛡️ **Isolate Environments**: Use separate DRG Route Tables for Production and Non-Production attachments to enforce strict segment isolation.
* 📊 **Monitor with Metrics**: Set up OCI Monitoring alarms on DRGBytesIngress and DRGBytesEgress to track bandwidth utilization across attachments.

## 🛠️ Steps to Create DRG

