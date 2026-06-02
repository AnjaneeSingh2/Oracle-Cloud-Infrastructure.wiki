## OCI Custom Route Tables: Architecture & Configuration
In Oracle Cloud Infrastructure (OCI), a **Route Table** belongs to a Virtual Cloud Network (VCN) and contains a set of rules that route egress traffic from subnets to destinations outside the VCN (e.g., the internet, an on-premises network, or a peered VCN).

While every VCN comes with a **Default Route Table** that has no initial rules, creating **Custom Route Tables** is a best practice for enforcing the principle of least privilege and isolating network traffic.

**1. Key Concepts & Architecture**

* **Subnet Association**: A route table is applied at the subnet level. Every subnet in a VCN belongs to exactly one route table.
* **Destination CIDR vs Target**: Each rule specifies a destination CIDR block (where the traffic is headed) and a target (the next-hop gateway).
* **Longest Prefix Match**: If multiple rules overlap, OCI uses the longest prefix match (the most specific CIDR block) to route the traffic.

**Common Route Targets**

* **Internet Gateway (IGW)**: For public subnets requiring direct internet access.
* **NAT Gateway (NATGW)**: For private subnets requiring outbound internet access (e.g., for patches) without allowing inbound connections.
* **Service Gateway (SGW)**: For private access to OCI Public Services (like Object Storage or Autonomous Database) without traversing the internet.
* **Dynamic Routing Gateway (DRG)**: For traffic heading to on-premises networks (via VPN/FastConnect) or peered VCNs.
* **Private IP**: To route traffic through a specific instance (e.g., a third-party firewall appliance).

**2. Standard Topology Architecture**

Below is a standard multi-tier VCN routing architecture utilizing custom route tables to separate public web traffic from private database workloads.

```text
                  +-------------------------------------------------+
                  |               OCI VCN (10.0.0.0/16)             |
                  |                                                 |
                  |  +-------------------------------------------+  |
                  |  | Public Subnet (10.0.1.0/24)               |  |
                  |  | -> Associated with: Custom RT (Public)    |  |
                  |  |                                           |  |
                  |  |   [ Web Server ]                          |  |
                  |  +---------+---------------------------------+  |
                  |            |                                    |
                  |            v (Route: 0.0.0.0/0 -> IGW)          |
                  |    [ Internet Gateway (IGW) ] =======> Internet (Inbound/Outbound)
                  |                                                 |
                  |  +-------------------------------------------+  |
                  |  | Private Subnet (10.0.2.0/24)              |  |
                  |  | -> Associated with: Custom RT (Private)   |  |
                  |  |                                           |  |
                  |  |   [ Database Server ]                     |  |
                  |  +---------+---------------------------------+  |
                  |            |                                    |
                  |            v (Route: 0.0.0.0/0 -> NAT)          |
                  |    [ NAT Gateway (NAT) ] ==============> Internet (Outbound Only)
                  |                                                 |
                  +-------------------------------------------------+

```

## Steps to Create a Custom Route Table

Step 1- Open the navigation menu, then click Networking > Virtual Cloud Networks. Select the VCN, go to Routing

<img width="956" height="468" alt="image" src="https://github.com/user-attachments/assets/6085b4a2-9903-4bce-8333-cc0569219899" />

Step 2- Click Create Route Table.

* Name: Provide a descriptive name 
* Compartment: Select the appropriate compartment.

<img width="959" height="476" alt="image" src="https://github.com/user-attachments/assets/50968624-4fe0-4c5d-9be6-a222b5f688f4" />

Step 3- To add a rule to the route table, click on the newly created custom route table.

<img width="749" height="235" alt="image" src="https://github.com/user-attachments/assets/bf94b10d-3de6-42f2-9c2b-ceae2bc3505e" />

Step 4- Go to Route Rules and add a new rule with these settings:

• **Destination CIDR Block**: 0.0.0.0/0

• **Target Type**: NAT Gateway

• **Target**: Select the appropriate Internet Gateway compartment

<img width="956" height="473" alt="image" src="https://github.com/user-attachments/assets/89db6744-6887-407d-840e-47210624819c" />
<img width="746" height="256" alt="image" src="https://github.com/user-attachments/assets/85de916e-262b-4598-8b91-b68f2ff54159" />

Step 5- To attach the route table, go to the public subnet and select the newly created custom route table.

<img width="956" height="481" alt="image" src="https://github.com/user-attachments/assets/794bc959-aa32-4538-92a9-b2a5f60d1698" />

Step 6- Click on Edit and Select Custom Route Table and Click Save Changes

<img width="759" height="436" alt="image" src="https://github.com/user-attachments/assets/67814ee7-98eb-4fb0-9d41-260a25a90d94" />
<img width="766" height="426" alt="image" src="https://github.com/user-attachments/assets/4c0aadeb-c5ad-4b40-bdcc-4bd8bbcbea66" />

Step 7- As we can see our Custom Route Table successfully attached to public subnet

<img width="959" height="471" alt="image" src="https://github.com/user-attachments/assets/18b72adc-9e33-4db1-8372-167fdc3df8bb" />

