## Overview

A **Service Gateway (SGW)** provides private connectivity from a Virtual Cloud Network (VCN) to supported Oracle Cloud Infrastructure (OCI) services (such as Object Storage, Autonomous Database, and Streaming) in the **Oracle Services Network (OSN)**.

Because traffic routed through an SGW stays within the OCI backbone infrastructure, instances in private subnets can communicate with OCI services using private IP pathways—without requiring a public IP, NAT Gateway, or Internet Gateway exposure.

## Technical Concept Map
```
OCI REGION (Network Boundary)
 ┌─────────────────────────────────────────────────────────────────────────┐
 │                                                                         │
 │  VCN (10.0.0.0/16)                                                      │
 │  ┌─────────────────────────────────────────┐                            │
 │  │ Private Subnet (10.0.2.0/24)            │                            │
 │  │                                         │                            │
 │  │  ┌───────────────────────────────────┐  │                            │
 │  │  │ Compute Instance                  │  │                            │
 │  │  │ Private IP: 10.0.2.15              │  │                            │
 │  │  └─────────────────┬─────────────────┘  │                            │
 │  └────────────────────┼────────────────────┘                            │
 │                       │                                                 │
 │                       │ 1. Route Table Lookup                           │
 │                       │    Destination: All <region> Services in OSN    │
 │                       v                                                 │
 │            ┌──────────────────────┐                                     │
 │            │   Service Gateway    │                                     │
 │            └──────────┬───────────┘                                     │
 └───────────────────────┼─────────────────────────────────────────────────┘
                         │
                         │ 2. OCI Private Backbone (No Public Internet)
                         v
 ┌─────────────────────────────────────────────────────────────────────────┐
 │ Oracle Services Network (OSN)                                           │
 │                                                                         │
 │  ┌───────────────────────────┐         ┌─────────────────────────────┐  │
 │  │ OCI Object Storage        │         │ Autonomous Database (ADB)   │  │
 │  └───────────────────────────┘         └─────────────────────────────┘  │
 └─────────────────────────────────────────────────────────────────────────┘
```
### Traffic Path Verification Checklist

When traffic originates from a private compute instance heading toward an OCI service via Service Gateway, three core network components must be aligned:
* **VCN Service Gateway**: Created and attached to the target VCN with the service label enabled (e.g., All <region> Services in Oracle Services Network or OCI <region> Object Storage).
* **Subnet Route Table**: Contains an explicit route rule directing traffic aimed at the service CIDR label to the Service Gateway as the target.
* **Security Rules (Security Lists / NSGs)**: Egress security rules explicitly allow outbound traffic (typically TCP Port 443 HTTPS) targeting the destination service's CIDR or service label.

### Service Gateway vs. NAT Gateway vs. Internet Gateway

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/ANJANE~1/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/ANJANE~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
-->
</head>

<body link="#467886" vlink="#96607D">


Gateway Type | Target Destination | Requires Public IP? | Traffic Route Path | Primary Use Cases
-- | -- | -- | -- | --
Service Gateway | Oracle Services Network (OSN) | No | OCI Private Backbone | Object Storage backups, DB backups to OSN, OCI API access
NAT Gateway | Outbound Public Internet | No | Outbound-only Internet | OS patching (yum/apt), external API calls, package installs
Internet Gateway | Inbound & Outbound Internet | Yes (Public IP on Instance) | Bidirectional Public Internet | Web servers, public endpoints, public bastions



</body>

</html>

### Why do we use Service Gateway?

A **Service Gateway** allows private OCI resources, such as instances without public IP addresses, to securely access supported Oracle Cloud Infrastructure services without routing traffic over the internet.

**Common use cases include:**

* Uploading files to Object Storage
* Downloading data from Object Storage
* Privately accessing OCI services
* Ensuring traffic remains within the Oracle Cloud network for enhanced security and performance

By using a Service Gateway, communication between your VCN and OCI services stays on Oracle’s private backbone, eliminating the need for internet access while maintaining secure connectivity.

### How does SGW Works?

A Service Gateway (SGW) enables resources in a private subnet to securely access supported OCI services, such as Object Storage, without requiring a public IP address or internet connectivity.

**Example Scenario**

Suppose a private instance needs to access an Object Storage bucket. The traffic follows this path:

```
Private Instance
│
▼
Private Subnet
│
│ Route to OCI Services
▼
Service Gateway
│
▼
Object Storage
```
The key point is that traffic **does not traverse the public internet**. Instead, it stays within Oracle Cloud Infrastructure's private network, providing a more secure and efficient connection.

### Does the Private Instance Need a Public IP?

No. A private instance can access supported OCI services through a Service Gateway using only a private IP address.
```
Private Instance
(Private IP Only)
│
▼
Service Gateway
│
▼
Object Storage
```
### Key Benefit of a Service Gateway

The primary advantage of using a Service Gateway is that it allows private resources to communicate with OCI services while:

* Eliminating the need for public IP addresses
* Avoiding exposure to the internet
* Keeping traffic entirely within the Oracle Cloud network
* Enhancing security and simplifying network design

This makes Service Gateway an ideal solution when private instances need secure access to services such as Object Storage without requiring internet connectivity.

### What Route Is Required for a Service Gateway?

To enable resources in a **private subnet** to access OCI services through a **Service Gateway**, you must configure a route in the subnet's **Route Table**.

The route should direct traffic destined for Oracle services to the Service Gateway.

**Example Route Rule:**

* **Destination**: All <region> Services in Oracle Services Network
* **Target**: Service Gateway

The exact service label varies by OCI region, but it generally represents all supported Oracle services available through the Oracle Services Network.

### Why Is This Route Important?

This route ensures that requests to OCI services are:

* Sent through the **Service Gateway**
* Kept within the **Oracle Cloud network**
* Not routed through the **public internet**
* Accessible from instances that have only private IP addresses

As a result, private instances can securely access services such as **Object Storage** without requiring a public IP or an Internet Gateway.

## What Is the Oracle Services Network (OSN)?

The **Oracle Services Network (OSN)** is Oracle's private network that hosts and delivers access to many OCI-managed services. It allows resources in your Virtual Cloud Network (VCN) to privately communicate with supported OCI services without using the public internet.

Examples of services accessible through the OSN include:

* **Object Storage**
* OCI-managed services supported by Service Gateway
* Other regional Oracle cloud services

A **Service Gateway** acts as the bridge between your VCN and the **Oracle Services Network**, enabling secure and private connectivity.

Connectivity Flow

```
Private Instance
       │
       ▼
     VCN
       │
       ▼
Service Gateway
       │
       ▼
Oracle Services Network (OSN)
       │
       ▼
Object Storage / OCI Services
```
**Key Benefit**: Traffic remains on Oracle's private backbone network, improving security and eliminating the need for internet access.

## Security List / NSG: Controls Access

Security Lists and NSGs determine whether the traffic is permitted to leave or enter the resource.

For example, the instance must have appropriate egress rules that allow traffic to the required OCI service.

```
Private Instance
      │
      ├── Route Table
      │      OCI Services → Service Gateway
      │
      └── Security List / NSG
             Egress Rule → Allow Traffic
```
### Service Gateway Troubleshooting Checklist

If a private instance cannot access Object Storage or another OCI service through a Service Gateway, verify the following:

* ✅ **Service Gateway exists and is configured correctly**

* ✅ **Route Table contains a route to the Service Gateway**

* ✅ **Security List or NSG allows the required outbound traffic**

* ✅ **The subnet is associated with the correct Route Table**

* ✅ **The OCI service being accessed is supported through the Oracle Services Network**

```
Private Instance
       │
       ▼
Security List / NSG
       │
       ▼
Route Table
       │
       ▼
Service Gateway
       │
       ▼
Oracle Services Network (OSN)
       │
       ▼
Object Storage
```
In summary, **the Route Table decides where traffic goes, the Security List/NSG decides whether traffic is allowed, and the Service Gateway provides the private connection to the Oracle Services Network (OSN).**

## Step-by-step guide

Step 1 – Login to the Private Instance through the Jump Server.

From the Jump Server, connect to the Private Instance:

```
ssh -i <private-key> opc@<private-instance-private-ip>
```
Step 2- After logging in to the Private Instance, verify the existing backup files.

Expected Result:

The existing backup files should be displayed with their file name, size, and timestamp.

<img width="830" height="136" alt="image" src="https://github.com/user-attachments/assets/dd93bc58-d572-47cd-8014-0f36e48cb21e" />

Step 3- Push the Backup Files to the Bucket

Upload the backup file from the Private Instance to the Object Storage bucket using the OCI CLI.

```
oci os object put -bn <bucket_name> --file <file_path>
```
<img width="917" height="101" alt="image" src="https://github.com/user-attachments/assets/809a8a31-5962-4ad4-954a-f7c9ba81a1b6" />

Step 4- Check the Route Table associated with the Private Subnet to verify whether a route to the Oracle Services Network through the Service Gateway is configured.

``
In OCI Console: VCN → Private Subnet → Route Table → Route Rules
```
Look for a route similar to:

```
Destination: All <Region> Services in Oracle Services Network

Target: Service Gateway
```
<img width="806" height="470" alt="image" src="https://github.com/user-attachments/assets/446314d2-c3ff-4b50-a6dc-3319d36da59e" />

We can see the required Service Gateway route is not present in the Route Table.

Step 5- Create a Service Gateway in the VCN.
```
In OCI Console: VCN → Resources → Service Gateways → Create Service Gateway
```
<img width="800" height="267" alt="image" src="https://github.com/user-attachments/assets/537b2a37-7174-4a64-b18a-f80f55bbb043" />
<img width="959" height="476" alt="image" src="https://github.com/user-attachments/assets/4aab860c-1125-49ab-9c3a-4c93d7bfae5a" />
<img width="802" height="253" alt="image" src="https://github.com/user-attachments/assets/20badd78-9644-4833-a3f1-75f0daa8879f" />

The Service Gateway is created successfully and its status shows Available.

Step 6 - Configure the Route Table associated with the Private Subnet to use the Service Gateway.

In OCI Console: VCN → Private Subnet → Route Table → Route Rules → Add Route Rules

<img width="956" height="478" alt="image" src="https://github.com/user-attachments/assets/f8ce3bd1-f828-4bf9-abe5-babf1541fecf" />
<img width="804" height="452" alt="image" src="https://github.com/user-attachments/assets/9d0be1a0-e9f3-45ea-9a94-215193713741" />

Step 7- After configuring the Service Gateway and adding the required route to the Route Table, upload the backup file from the Private Instance to the Object Storage bucket using the OCI CLI.
```
oci os object put -bn <bucket_name> --file <file_path>
```
<img width="494" height="128" alt="image" src="https://github.com/user-attachments/assets/ebd96e7b-08b8-4fb7-9e69-866dd1416cf6" />
<img width="830" height="130" alt="image" src="https://github.com/user-attachments/assets/79e3158b-793b-49c6-8f1c-9d9a01526a89" />

After configuring the Service Gateway and the required Route Table rule, the Private Instance successfully accessed Object Storage and the backup file was uploaded successfully.

Step 8- erify that the backup file has been successfully uploaded to the Object Storage bucket.

```
In OCI Console: Object Storage → Buckets → Select the Bucket → Objects
```
Check whether the uploaded backup file is present in the bucket.

<img width="956" height="481" alt="image" src="https://github.com/user-attachments/assets/f8b3d232-d3da-4a20-8139-b8bd59ddfe06" />








