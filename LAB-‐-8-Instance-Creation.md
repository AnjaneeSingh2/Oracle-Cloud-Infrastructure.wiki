## ☁️ Definition of a Cloud Instance
_A cloud instance is a virtual server running on a cloud provider’s infrastructure with its own CPU, memory (RAM), storage, and operating system, which can be created, managed, and deleted on demand._
## ⚖️ Instance vs Physical Server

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

<div style='line-height:20px'>


Feature | Cloud Instance | Physical Server
-- | -- | --
Definition | A virtual server created in the cloud | A real, dedicated hardware machine
Location | Runs on cloud provider’s data center | Runs on on‑premises or owned data center
Hardware Ownership | Owned and managed by cloud provider | Owned and managed by the organization
Setup Time | Created in minutes | Takes days or weeks
Scalability | Easily scalable (upsize/downsize anytime) | Limited, requires hardware upgrades
Cost Model | Pay‑as‑you‑go | High upfront capital cost
Maintenance | Managed by cloud provider | Managed by organization
Availability | High availability with backups and redundancy | Depends on local setup
Flexibility | Very flexible and customizable | Less flexible
Failure Recovery | Easy to restore or recreate | Recovery can take a long time



</body>

</html>

## ⚙️ Capacity Types
<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 12">
<link id=Main-File rel=Main-File
href="file:///C:\Users\LENOVO\AppData\Local\Temp\msohtmlclip1\01\clip.htm">
<link rel=File-List
href="file:///C:\Users\LENOVO\AppData\Local\Temp\msohtmlclip1\01\clip_filelist.xml">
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
	font-family:Calibri, sans-serif;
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

<body link=blue vlink=purple>


Capacity Type | Description | Best Use Case
-- | -- | --
On-Demand Capacity | Standard provisioning. Instances are launched immediately if resources   are available. Pay-as-you-go pricing. | Development, testing, unpredictable workloads.
Preemptible Capacity | Low-cost instances that can be terminated by OCI when resources are   needed elsewhere. | Batch jobs, fault-tolerant workloads, big data processing.
Capacity Reservation | Reserve compute resources in advance within an availability domain.   Guarantees capacity when launching instances. | Mission-critical apps, predictable demand, production workloads.
Dedicated Host | Physical server dedicated to a single tenant. Provides hardware isolation   and compliance benefits. | Regulatory workloads, licensing-sensitive apps, high-security   environments.
Compute Cluster | Group of dedicated hosts forming a cluster. Enables HPC (High Performance   Computing) with low-latency interconnects. | Scientific simulations, financial modeling, AI/ML training.



</body>

</html>

## 📊 OCPU vs vCPU
OCPU (Oracle CPU)
- _Oracle Cloud Infrastructure’s compute unit._
- _Represents the full performance of one physical CPU core, including two hardware execution threads._

Key Points
- _1 OCPU = 1 physical core_
- _1 OCPU = 2 vCPUs (threads)_
- _Higher compute per unit compared to vCPU-based billing_

vCPU (Virtual CPU)
- _Used by AWS, OCI, GCP, and other cloud providers._
- _Represents one hardware thread of a physical CPU core._

Key Points
- _2 vCPUs = 1 physical core_
- _1 vCPU = 1 hardware thread_
- _Lower compute per unit compared to OCPU_

## 🆚 Comparison: Oracle Linux vs. Oracle Autonomous Linux 
<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 12">
<link id=Main-File rel=Main-File
href="file:///C:\Users\LENOVO\AppData\Local\Temp\msohtmlclip1\01\clip.htm">
<link rel=File-List
href="file:///C:\Users\LENOVO\AppData\Local\Temp\msohtmlclip1\01\clip_filelist.xml">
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
	font-family:Calibri, sans-serif;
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

<body link=blue vlink=purple>


Aspect | Oracle Linux | Oracle Autonomous Linux
-- | -- | --
Definition | Enterprise Linux distribution, based on Red Hat Enterprise Linux (RHEL)   source code, maintained by Oracle. | First autonomous operating environment, runs only on Oracle Cloud   Infrastructure (OCI).
Management | Requires manual patching, updates, and configuration by administrators. | Self‑patching, self‑updating, and self‑tuning using automation.
Updates | Uses RPM/DNF package manager; admins schedule and apply updates. | Uses Ksplice for zero‑downtime kernel and library patching — no reboot   needed.
Security | Security depends on admin diligence and patch cycles. | Automatically applies security patches daily, reducing risk of unpatched   systems.
Availability | Runs on-premises or in cloud (OCI or other). | Runs only on OCI, tightly integrated with Oracle Cloud services.
Target Users | Enterprises needing a stable, RHEL-compatible Linux distribution. | Cloud-native workloads needing maximum uptime, compliance, and reduced   admin overhead.



</body>

</html>

## ⚖️ Vendor Lock‑in
_Vendor lock‑in happens when a business becomes so tied to one cloud provider’s ecosystem that moving to another provider is impractical or too costly. This dependency often arises because of exclusive tools, proprietary APIs, or tightly integrated services that don’t easily transfer elsewhere._

For Example- _If we go with Red Hat OS on the Oracle Cloud platform and tomorrow our VM has an issue, our platform team will raise a ticket with Oracle Cloud Support. Oracle may respond that it’s not their issue and that the problem is with the Red Hat OS. Then we will have to raise a separate ticket with Red Hat Support. Red Hat, in turn, may say that the OS is fine and the issue lies with Oracle Cloud. This puts us in a situation where both vendors pass responsibility to each other._

### 🔑 Key Points
- Dependency trap → Applications and data rely on features unique to one provider.
- Switching pain → Migration requires significant re‑engineering, retraining, or downtime.
- Performance trade‑off → Native services deliver excellent speed, integration, and features, but increase reliance on that provider.
- Strategic risk → The vendor can change pricing or policies, knowing customers are “locked in.”

## 👕 T‑Shirt Sizing in Cloud Shapes
_Instead of focusing on raw specs, cloud providers use T‑shirt sizing as a simplified abstraction to help customers quickly pick instance types. It’s less about exact GHz or RAM numbers, and more about relative workload capacity._

### 🔑 How It Works
+ XS / S → Entry‑level compute. Ideal for testing, small apps, or lightweight services.
+ M → Balanced option. Good for general business apps, APIs, or mid‑tier workloads.
+ L / XL → High‑capacity instances. Suitable for enterprise databases, analytics, or compute‑intensive tasks.
+ XXL → Specialized heavy workloads like HPC, AI/ML training, or large‑scale batch processing.

## 🚀 Steps to Create an Instance
Step 1- Navigate to Burger Menu, select the Compute option, and then click on Instances.
<img width="956" height="419" alt="image" src="https://github.com/user-attachments/assets/1d147ed6-c6ab-4cf0-9c52-e05adb36c7e3" />

Step 2- Click on create instance → parent compartment should be "**Hub_Compute_and_Storage_Compartment**"
<img width="956" height="443" alt="image" src="https://github.com/user-attachments/assets/87e09d86-337c-4de8-babc-61ea35c3499b" />
<img width="959" height="317" alt="image" src="https://github.com/user-attachments/assets/f46a40d3-16ac-44c5-973b-beaab941de5c" />
<img width="959" height="304" alt="image" src="https://github.com/user-attachments/assets/7a75c266-72b0-47d7-a83a-3930371510e7" />


Step 3- In the Image section, click Change Image. Select Oracle Linux as the image (it is free in OCI; if there is any specific OS requirement, select the desired image from the list). 

<img width="957" height="431" alt="image" src="https://github.com/user-attachments/assets/25ed6c55-59f5-4d32-b335-091ac8e303ee" />
<img width="956" height="428" alt="image" src="https://github.com/user-attachments/assets/e7675979-0104-4ac0-a588-4f95e661c482" />

Step -4 Click on Change Shape, then select Virtual Machine. Choose the required Shape Series based on your workload. Click on the shape name to customize the configuration by selecting the appropriate number of OCPUs and Memory as per your requirement. Once the desired configuration is selected, click on Select Shape to proceed.

<img width="956" height="419" alt="image" src="https://github.com/user-attachments/assets/c11b7922-3d3a-4384-a320-ae626c8126f6" />
<img width="955" height="427" alt="image" src="https://github.com/user-attachments/assets/23c363ff-8d39-4d38-afc5-e67cd56af598" />

Step -5 Click on Next. Now page moves to Networking. In Primary Network, Select "select existing virtual cloud network". (Always select public subnet in the VCN).
<img width="959" height="440" alt="image" src="https://github.com/user-attachments/assets/160231ad-e1dd-4ede-9204-0ecc9571d0ad" />

Step -6 In "Private IPv4 assignments, select automatically assign private IPv4 address. In Public IPv4 address assignments, enable "Automatically assign public IPv4 address"

<img width="956" height="308" alt="image" src="https://github.com/user-attachments/assets/00aee4a9-9d30-425e-aca3-13957fb49255" />
<img width="959" height="194" alt="image" src="https://github.com/user-attachments/assets/499ed4e6-3468-460b-a22f-8add24d09f61" />

Step -7 Select “Generate a key pair for me” in the Add SSH Key section, then download and securely store both the private and public keys, ensuring the private key is not lost.

<img width="950" height="385" alt="image" src="https://github.com/user-attachments/assets/ff940338-3e38-49d1-8900-95cf38e32b9a" />

Step -8 Enable "Specify a custom boot volume size and performance setting" (In real time, select custom Boot and select 100 GB minimum to upgrades)
<img width="956" height="413" alt="image" src="https://github.com/user-attachments/assets/8df5a3c5-4d59-47d9-891b-3d30de14357b" />

Step -9 To see Estimated Cost and review all the details
<img width="955" height="413" alt="image" src="https://github.com/user-attachments/assets/97420c84-ceed-4aac-82c7-7dc216f4553d" />
<img width="959" height="362" alt="image" src="https://github.com/user-attachments/assets/3c9cd5ff-1db3-497a-a886-0a3c5c6a940f" />
<img width="942" height="290" alt="image" src="https://github.com/user-attachments/assets/77071b9e-88ce-402d-817b-e66a8575e486" />
<img width="954" height="349" alt="image" src="https://github.com/user-attachments/assets/0d73874a-897c-40f3-8ded-8a4ed6490af4" />
<img width="1910" height="685" alt="image" src="https://github.com/user-attachments/assets/32fd5f1e-9b0f-479f-a3d3-b898f2bb1aa0" />

Step 10- Overview

<img width="1584" height="924" alt="image" src="https://github.com/user-attachments/assets/30960ee3-3451-4af7-b512-11369b8138e7" />
<img width="1588" height="797" alt="image" src="https://github.com/user-attachments/assets/e3ba9383-7795-4803-bc93-a97eeda46aa9" />

Step 11- To connect via putty using public ip

<img width="802" height="571" alt="image" src="https://github.com/user-attachments/assets/bdd645d8-bfc6-4b40-ad53-04f0564ebd14" />
<img width="603" height="545" alt="image" src="https://github.com/user-attachments/assets/a424c455-27d7-4c05-847b-d8c29793db81" />
<img width="599" height="543" alt="image" src="https://github.com/user-attachments/assets/2111d0c7-1cd1-4894-967d-31c558181de2" />
<img width="825" height="523" alt="image" src="https://github.com/user-attachments/assets/23e0fd98-f776-4ca7-9daf-69d249f29682" />



























