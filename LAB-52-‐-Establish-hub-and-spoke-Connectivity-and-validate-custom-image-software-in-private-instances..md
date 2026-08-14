# Dynamic Routing Gateway (DRG) Overview

> [!NOTE]
> This document demonstrates the implementation of a Hub-and-Spoke network architecture using Oracle Cloud Infrastructure (OCI) Dynamic Routing Gateway (DRG). The objective is to establish secure private connectivity between two Virtual Cloud Networks (VCNs) located in different compartments, enabling communication between resources without traversing the public internet.

In this setup:

* **MANUAL_VCN** acts as the **Hub VCN**, hosted in the HUB_NETWORK_COMPARTMENT.
* **AMAZON_VCN** acts as the **Spoke VCN**, hosted in the AMAZON_NETWORK_COMPARTMENT.
* A **Dynamic Routing Gateway (DRG)** serves as the central routing component, providing transit connectivity between the Hub and Spoke networks.
* A **Bastion Server** in the Hub VCN is used to validate connectivity to a private instance located in the Spoke VCN.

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

! Hub is acting as HUB_NETWORK_COMPARTMENT(MANUAL_VCN) AND SPOKE is acting as AMAZON_NETWORK_COMPARTMENT(AMAZON_VCN)

## 🛠️ Steps to Create DRG

Step 1- To create DRG go to customer connectivity tab

<img width="953" height="497" alt="image" src="https://github.com/user-attachments/assets/9126e157-36f5-4620-975b-9c6ef808ba1d" />

Step 2- Click on Dynamic Routing Gateway and then click on create Dynamic Routing Gateway

<img width="956" height="491" alt="image" src="https://github.com/user-attachments/assets/c40a3423-507a-452f-ba4d-44e473c05609" />
<img width="959" height="488" alt="image" src="https://github.com/user-attachments/assets/51ac7a9d-a6bf-4e20-bfcb-ee06af978a5e" />

Step 3- DRG has been created

<img width="958" height="497" alt="image" src="https://github.com/user-attachments/assets/a690857f-ae2e-4f3e-9d32-a4bd659833ba" />

Step 4- Go back to our vcn and click on create DRG attachment

<img width="959" height="386" alt="image" src="https://github.com/user-attachments/assets/137c8e88-ae7d-4b14-9538-93d1d2e2dd9e" />
<img width="947" height="478" alt="image" src="https://github.com/user-attachments/assets/f02559c0-ae85-4a33-b7a7-e146970e1435" />
<img width="793" height="392" alt="image" src="https://github.com/user-attachments/assets/101809cd-7aea-4bad-9003-c161b6ba1497" />

Step 5- Let's attach DRG to our vcn which is created in other compartment.

<img width="794" height="356" alt="image" src="https://github.com/user-attachments/assets/d93a1205-5ad7-4bf1-bf16-43447a617990" />
<img width="938" height="481" alt="image" src="https://github.com/user-attachments/assets/ee3a52d9-a7b0-4601-b0d2-0ae47980b24a" />
<img width="772" height="364" alt="image" src="https://github.com/user-attachments/assets/268115e7-5b92-41c8-bd53-9283fc80b6dd" />

Step 6- Let's Verify Hub and Spoke Connectivity Using Network Visualizer

<img width="697" height="437" alt="image" src="https://github.com/user-attachments/assets/1515ceb8-363e-4b17-bfb9-b08c87423124" />

Step 7- Configure our hub (Manual_Security_list of Manual_VCN)

Navigate to the Security List associated with the Manual Public Subnet.

> Add an Egress Rule:
> Protocol: ICMP
> Destination CIDR: 10.0.0.0/24

<img width="941" height="442" alt="image" src="https://github.com/user-attachments/assets/c04ecc61-ec04-4f33-8c24-4584c3359d7b" />

Step 8- Configure the hub route table (Manual Route Table)

Navigate to the Route Table associated with the Manual Public Subnet.

Add:

Destination CIDR: 10.0.0.0/24
Target Type: Dynamic Routing Gateway
Target: hub_drg

<img width="798" height="437" alt="image" src="https://github.com/user-attachments/assets/7b3ba69e-fba1-4584-b4e3-70a944e6aebf" />
<img width="956" height="445" alt="image" src="https://github.com/user-attachments/assets/1590f5ae-884a-483c-8670-9128870f2b30" />

Step 9- Configure the SPOKE Security List (which is amazon Security List)

Navigate to the Security List associated with the amazon_pvt_subnet

Add an Ingress Rule:
Protocol: ICMP
Source CIDR: 10.0.1.0/25

<img width="947" height="482" alt="image" src="https://github.com/user-attachments/assets/8cf9fdbf-7740-401d-bf83-4b11d2182962" />

Step 10- Configure the Spoke Route Table (amazon-rt)

Navigate to the Route Table associated with the Spoke Private Subnet.*

Add:

Destination CIDR: 10.0.1.0/25
Target Type: Dynamic Routing Gateway
Target: hub_drg

This provides the return path from the Spoke private subnet to the Hub subnet.

<img width="947" height="437" alt="image" src="https://github.com/user-attachments/assets/b868f4b7-215d-4c2f-954f-a88e9c9bb839" />

## Validate Hub-to-Spoke Connectivity

Log in to the Bastion Server located in the Hub Public Subnet.

```
ping <private_server_ip_add>
```
<img width="407" height="104" alt="image" src="https://github.com/user-attachments/assets/e03578ac-c613-4566-a6c1-9e1a74f99f33" />

## SSH Connectivity and Custom Image Validation

Step 1 - While creating the private instance, add the required SSH public key under the SSH Keys, Verify that the instance is created with the required public key.

Step 2- Configure SSH Key on the Bastion Server

Store the key under:

```
vi ~/.ssh/pvtkey.pem
```
Validate it

```
cat vi ~/.ssh/pvtkey.pem
```
<img width="458" height="332" alt="image" src="https://github.com/user-attachments/assets/945e4146-3378-4f03-9568-8815e9be7f0b" />

Set the permissions
```
chmod 600  ~/.ssh/pvtkey.pem
```
Verify that the key exists:

```
ls -l ~/.ssh/pvtkey.pem
```
<img width="416" height="49" alt="image" src="https://github.com/user-attachments/assets/a00d1511-bcad-49b7-9ac2-8ea1cf49ece7" />

Step 3- Configure SSH Security Rules

In the Spoke Security List, add an SSH ingress rule:

Protocol: TCP
Source CIDR: 10.0.0.0/25
Destination Port: 22
Ensure that the required outbound SSH traffic is allowed from the Hub side.

Step 4- SSH from Bastion Server to the Private Instance

```
ssh -i ~/.ssh/pvtkey.pem opc@10.0.0.117
```
<img width="761" height="180" alt="image" src="https://github.com/user-attachments/assets/97aa9ded-c4da-4ca3-bff6-48fb207a452b" />

Step 5 - Validate the Custom Image Software

After launching a new instance using the Custom Image, log in to the system and verify that all required software packages and configurations are correctly applied.

To verify installation

```
 yum list installed unzip curl
```
<img width="944" height="79" alt="image" src="https://github.com/user-attachments/assets/affd1a6a-daee-47df-a5f0-3755debca1f0" />
