# OCI Spoke Network Architecture Planning Document

> **Document Information**
> * **Status:** Approved / Architecture Design
> * **Target Platform:** Oracle Cloud Infrastructure (OCI)
> * **Scope:** Spoke Application Network Architecture
> * **Last Updated:** July 2026

## 📋 Executive Summary & Objectives

This document defines the structured, scalable, and future-proof **Network Architecture** for the Application Environment within Oracle Cloud Infrastructure (OCI). Designed as a **Spoke VCN**, this architecture integrates seamlessly with the existing Hub VCN without IP overlapping, ensuring clean network boundaries, predictable IP allocation, and a controlled security posture.

### Key Objectives

- [x] **Scalable Topography:** Establish an OCI Virtual Cloud Network (VCN) with dedicated subnets sized precisely for workload requirements.
- [x] **Conflict-Free Addressing:** Allocate contiguous CIDR blocks that eliminate overlapping with the existing Hub environment (`10.0.0.0/24`).
- [x] **Deterministic Resource Allocation:** Reserve IP capacity upfront for future expansion tiers without requiring re-IP or CIDR migration.
- [x] **Granular Security Control:** Restrict administrative access to explicit Hub jump hosts and enable internal VCN micro-segmentation.
- [x] **Standardized Governance:** Implement predictable enterprise naming conventions across all network primitives.

## 💡 Quick Navigation
* [[1. Business Requirements|#2-business--capacity-requirements]]
* [[2. Existing Network Context|#3-existing-network-context]]
* [[3. Subnet Architecture|#4-ip-addressing--subnet-architecture]]
* [[4. Resource Naming|#5-resource-naming-convention]]
* [[5. Routing & Security|#6-route-table-specification-app_spoke_rt]]

## 2. Business & Capacity Requirements

The Application Environment requires private compute capacity supported by underlying core networking constructs:

| Resource | Requirement / Capacity | Strategy / Lifecycle |
| :--- | :--- | :--- |
| **Spoke VCN** | 256 Total IP Addresses (`/24`) | `Create` |
| **Application Subnet** | Support for ≥ 60 Compute Instances | `Create` (Private Subnet) |
| **Route Table** | 1 Custom Route Table (Initially empty) | `Create` |
| **Security List** | 1 Custom Security List (Restricted Ingress) | `Create` |
| **Reserve Subnet 1** | Target capacity: 30 IPs | `Planning / Reserved` |
| **Reserve Subnet 2** | Target capacity: 15–20 IPs | `Planning / Reserved` |

## 3. Existing Network Context

To guarantee Hub-and-Spoke interoperability via Dynamic Routing Gateway (DRG) or Local Peering Gateway (LPG) in future phases, all Spoke allocations are strictly bound outside the active Hub range.

| Network Domain | CIDR Block | Total IPs | Usable IPs | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Hub VCN** | `10.0.0.0/24` | 256 | 251 | Active Environment |
| **App Spoke VCN** | `10.0.1.0/24` | 256 | 251 | **New Allocation** |

## 4. IP Addressing & Subnet Architecture

> [!NOTE]
> **OCI IP Reservation Rule:** In every OCI subnet, **3 IP addresses are reserved** by the platform (First available IP for Network Gateway, second for DNS, and last for Network Broadcast).

### IP Allocation Hierarchy

```
10.0.1.0/24 - App Spoke VCN (256 Total IPs)
 ├── 10.0.1.0/25   [128 IPs] ──> Active: Application Subnet (125 usable)
 ├── 10.0.1.128/26 [ 64 IPs] ──> Reserved: Reserve Subnet-1 (61 usable)
 ├── 10.0.1.192/27 [ 32 IPs] ──> Reserved: Reserve Subnet-2 (29 usable)
 └── 10.0.1.224/27 [ 32 IPs] ──> Unallocated: Expansion Buffer
```

### Complete Subnet Breakdown

| Resource Domain | CIDR Block | Total IPs | Usable IPs | IP Range | Lifecycle Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **App Spoke VCN** | `10.0.1.0/24` | 256 | 251 | `10.0.1.0` - `10.0.1.255` | **Create** |
| **Application Subnet** | `10.0.1.0/25` | 128 | **125** | `10.0.1.0` - `10.0.1.127` | **Create** (Private) |
| **Reserve Subnet 1** | `10.0.1.128/26` | 64 | **61** | `10.0.1.128` - `10.0.1.191` | **Planning** |
| **Reserve Subnet 2** | `10.0.1.192/27` | 32 | **29** | `10.0.1.192` - `10.0.1.223` | **Planning** |
| **Future Buffer** | `10.0.1.224/27` | 32 | **29** | `10.0.1.224` - `10.0.1.255` | **Unallocated** |

## 5. Resource Naming Convention

A uniform prefix-based naming structure is applied across all OCI network primitives to ensure consistent resource tagging and management across environments.

| Primitive Type | Planned Name | Target Environment | Scope |
| :--- | :--- | :--- | :--- |
| **VCN** | `app_spoke_vcn` *(or `amazon_vcn`)* | Application Layer | Regional |
| **Private Subnet** | `app_private_subnet` | Application Compute | Regional |
| **Route Table** | `app_spoke_route_table` | Custom Route Table | Regional |
| **Security List** | `app_spoke_security_list` | Stateful Ruleset | Regional |

### Current Phase (Isolated Baseline)

To enforce strict isolation during initial provisioning, the Route Table is created **without active route rules**.

* **Internet Gateway (IGW):** None
* **NAT Gateway (NAT GW):** None
* **Dynamic Routing Gateway (DRG):** None

> [!TIP]
> * **Outbound Internet:** Route `0.0.0.0/0` via **NAT Gateway** for secure OS patch downloads without exposing public IP addresses.
> * **Hub / On-Premises Interconnect:** Route target ranges (e.g., `10.0.0.0/24`) via **DRG** or **LPG** to establish private inter-VCN peering.

## 7. Security Rules Design (`app_spoke_sl`)

The Security List acts as a stateful virtual firewall attached directly to `app_pvt_subnet`.

### 📥 Ingress Rules (Incoming Traffic)

| Source CIDR | Protocol | Port Range | Stateful | Purpose / Operational Context |
| :--- | :--- | :--- | :--- | :--- |
| `10.0.0.0/24` | **TCP** | `22` | Stateful | **Bastion Access:** Admin SSH entry point strictly from Hub Jump Servers. |
| `10.0.1.0/24` | **ALL** | All Ports | Stateful | **Intra-VCN Traffic:** Unrestricted internal communication across application tiers. |

### 📤 Egress Rules (Outgoing Traffic)

| Destination CIDR | Protocol | Port Range | Stateful | Purpose / Operational Context |
| :--- | :--- | :--- | :--- | :--- |
| `0.0.0.0/0` | **ALL** | All Ports | Stateful | **Outbound Egress:** Permits outgoing connections for software updates (requires active NAT Gateway path). |


## 8. Scalability & Operational Strategy

> [!IMPORTANT]
> - **Zero Overlap Guarantee:** The allocated range (`10.0.1.0/24`) sits clean alongside `10.0.0.0/24`. Peering between Hub and Spoke can be established on-demand with zero routing conflicts.
> - **Reserved Capacity Readiness:** Reserved subnets (`/26` and `/27`) are pre-calculated to ensure future database tiers, microservices, or integration platforms can be spun up without disrupting live IP space.
> - **Modular Security Posture:** The initial security profile enforces absolute ingress isolation while preparing the environment for zero-downtime integration into the enterprise WAN.

## Create and Configure the Terraform Network and Root Modules

Step 1- Click on Create Virtual Cloud Network and click on save as stack to get template.

<img width="959" height="434" alt="image" src="https://github.com/user-attachments/assets/b54dc1ab-361c-4f96-8be5-7a08ace86a41" />
<img width="755" height="434" alt="image" src="https://github.com/user-attachments/assets/806bb876-7a77-426c-92fa-54c2f2b0be51" />

Step 2- The terraform_network_template directory currently contains:

```
├── terraform_network_template/
│   ├── network.tf
│   ├── privkey.pem
│   ├── route_table.tf
│   ├── security_list.tf
│   ├── subnet.tf
│   └── variable.tf
```
network.tf – Configure the OCI VCN resource and replace all hardcoded values with input variables.

```
resource "oci_core_vcn" "generated_oci_core_vcn" {
  cidr_blocks    = [var.vcn_cidr]
  compartment_id = var.compartment_ocid
  display_name   = var.vcn_name
  dns_label      = var.dns_label["main"]
  is_ipv6enabled = var.is_ipv6enabled
}
```
variable.tf – Declare all required input variables for the VCN module.
```
variable "compartment_ocid" {
  description = "OCI Compartment OCID"
  type        = string
}

variable "vcn_name" {
  description = "VCN Display Name"
  type        = string
}

variable "vcn_cidr" {
  description = "VCN CIDR Block"
  type        = string
}

variable "is_ipv6enabled" {
  description = "Enable IPv6"
  type        = bool
}

variable "dns_label" {
  description = "DNS Label"
  type        = map(string)
}

variable "security_list_name" {
  description = "Security List Name"
  type        = string
}

variable "route_table_name" {
  description = "Route Table Name"
  type        = string
}

variable "ssh_source_1" {
  description = "First SSH Source CIDR"
  type        = string
}

variable "ssh_source_2" {
  description = "Second SSH Source CIDR"
  type        = string
}

variable "subnets" {
  description = "Subnet Configuration"
}
```
privkey.pem – Store the OCI API private key required for authentication.

security_list.tf – Configure the OCI Security List resource.

```
resource "oci_core_security_list" "amazon_security_list" {

  compartment_id = var.compartment_ocid

  vcn_id = oci_core_vcn.generated_oci_core_vcn.id

  display_name = var.security_list_name


  # ----------------------------------------------------------
  # Ingress Rule - SSH from Hub VCN
  # ----------------------------------------------------------

  ingress_security_rules {

    protocol = "6"

    source = var.ssh_source_1

    source_type = "CIDR_BLOCK"

    tcp_options {

      min = 22
    
      max = 22

    }

  }

  # ----------------------------------------------------------
  # Ingress Rule - Allow Internal VCN Communication
  # ----------------------------------------------------------

  ingress_security_rules {

    protocol = "6"

  source = var.ssh_source_2

  source_type = "CIDR_BLOCK"

  tcp_options {
    min = 22
    max = 22
  }

}
  # ----------------------------------------------------------
  # Egress Rule - Allow All Outbound Traffic
  # ----------------------------------------------------------

  egress_security_rules {

    protocol = "all"

    destination = "0.0.0.0/0"

    destination_type = "CIDR_BLOCK"

  }

}
```

route_table.tf – Configure the OCI Route Table resource.

```
resource "oci_core_route_table" "amazon_route_table" {

  compartment_id = var.compartment_ocid

  vcn_id = oci_core_vcn.generated_oci_core_vcn.id

  display_name = var.route_table_name

}
```

subnet.tf – Configure the OCI Private Subnet resource.
```
resource "oci_core_subnet" "amazon_private_subnet" {

  for_each                  = var.subnets

  compartment_id            = var.compartment_ocid

  vcn_id                     = oci_core_vcn.generated_oci_core_vcn.id

  display_name               = each.value.display_name

  cidr_block                 = each.value.cidr_block

  dns_label                  = each.value.dns_label

  prohibit_public_ip_on_vnic = each.value.prohibit_public_ip_on_vnic

  route_table_id             = oci_core_route_table.amazon_route_table.id

  security_list_ids          = [
                 oci_core_security_list.amazon_security_list.id
  ]


}
```
Step 3- Create the Root Module Folder and Configure the Files

VCN Folder Currently Contains

```
├── amazon_network.tf
├── provider.tf
├── variable.tf
└── terraform.tfvars
```
amazon_network.tf – Call the reusable terraform_network_template module and pass the required variables.

```
module "terraform_network" {
  source           = "/home/www_anjane/terraform_network_template"
  compartment_ocid   = var.compartment_ocid
  vcn_name           = var.vcn_name
  vcn_cidr           = var.vcn_cidr
  dns_label          = var.dns_label
  is_ipv6enabled     = var.is_ipv6enabled
  security_list_name = var.security_list_name
  route_table_name   = var.route_table_name
  ssh_source_1       = var.ssh_source_1
  ssh_source_2       = var.ssh_source_2
  subnets            = var.subnets
}
```
variable.tf – Declare all variables used by the root module.

```
variable "compartment_ocid" {
  description = "OCI Compartment OCID"
  type        = string
}

variable "vcn_name" {
  description = "VCN Display Name"
  type        = string
}

variable "vcn_cidr" {
  description = "VCN CIDR Block"
  type        = string
}

variable "is_ipv6enabled" {
  description = "Enable IPv6"
  type        = bool
}

variable "dns_label" {
  description = "DNS Label"
  type        = map(string)
}

variable "security_list_name" {
  description = "Security List Name"
  type        = string
}

variable "route_table_name" {
  description = "Route Table Name"
  type        = string
}

variable "ssh_source_1" {
  description = "First SSH Source CIDR"
  type        = string
}

variable "ssh_source_2" {
  description = "Second SSH Source CIDR"
  type        = string
}

variable "subnets" {
  description = "Subnet Configuration"
}
```
terraform.tfvars – Provide the values for all declared variables.

```
compartment_ocid = "ocid1.compartment.oc1..aaaaaaaaun26deael5vk6j6lz2wovda56x7hepw56j66oqkpj5mzoud55gwq"
vcn_name         = "amazon_vcn"
vcn_cidr         = "10.0.1.0/24"
is_ipv6enabled   = false

dns_label = {
  main = "amazonvcn"
}

security_list_name = "amazon_sl"

route_table_name = "amazon_rt"

ssh_source_1 = "10.0.0.0/24"

ssh_source_2 = "10.0.1.0/24"

subnets = {
  app = {
    display_name               = "amazon_pvt_subnet"
    cidr_block                 = "10.0.1.0/25"
    dns_label                  = "amazonpvt"
    prohibit_public_ip_on_vnic = true
  }
}
```

Step 3- Verify the Project Structure

After completing the configuration, the project structure should look like this:

```
.
├── terraform_network_template/
│   ├── network.tf
│   ├── privkey.pem
│   ├── route_table.tf
│   ├── security_list.tf
│   ├── subnet.tf
│   └── variable.tf
│
└── VCN/
    ├── amazon_network.tf
    ├── provider.tf
    ├── terraform.tfvars
    └── variable.tf
```

<img width="140" height="251" alt="image" src="https://github.com/user-attachments/assets/4a678f22-b580-4d5b-b878-8ae55eb95be7" />

Step 4- Open Integrated Terminal

To execute the Terraform deployment, open a shell session targeted directly at the root module directory.

Navigate to your project file explorer.

Right-click the network/ folder.

Select Open in Integrated Terminal 

Step 5- Initialize Terraform

```
terraform init
```
[!NOTE]
Re-running terraform init is required whenever you introduce new child modules or update provider dependencies in your working directory.

Step 6- Generate & Review Execution Plan

Execute a plan dry-run to preview the infrastructure changes before applying them to your OCI compartment:
```
terraform plan
```
[!CAUTION]
Safety Check: If terraform plan indicates that oci_core_vcn will be destroyed or recreated, STOP immediately and inspect your state file (terraform.tfstate) and variable bindings.

Step 7- Apply Infrastructure Provisioning

Deploy the remaining network primitives to Oracle Cloud Infrastructure
```
terraform apply
```
Step 8- Verify Resources in OCI Console

<img width="890" height="395" alt="image" src="https://github.com/user-attachments/assets/17ed43ca-d0b5-4ab9-81ec-291ca4871a29" />
<img width="884" height="373" alt="image" src="https://github.com/user-attachments/assets/f1c8967b-9f0f-4f9b-bea7-1c3b94b595cb" />
<img width="956" height="388" alt="image" src="https://github.com/user-attachments/assets/d4d72d28-1cef-4ac2-97ec-8a88c8685d59" />
<img width="911" height="287" alt="image" src="https://github.com/user-attachments/assets/9cb8653a-95f7-44a0-ad5a-837bf26e729c" />
