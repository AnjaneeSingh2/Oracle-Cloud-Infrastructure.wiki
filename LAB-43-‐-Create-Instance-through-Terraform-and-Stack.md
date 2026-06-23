## ⚙️ What is Terraform?

Terraform is an **open-source automation tool** created by HashiCorp that:

* Defines infrastructure using .tf files
* Uses providers (like OCI) to communicate with cloud APIs
* Builds and manages resources automatically


### 🎯 Why do we use Terraform?

Using Terraform provides several advantages:

* 🔁 Repeatable deployments across dev, test, and prod
* ⚡ Faster provisioning of infrastructure
* 🧩 Modular and reusable configurations
* 🔒 Reduced chances of manual errors
* 📁 Integration with version control systems (Git)

## 🆚 Manual Setup vs Automation

**Manual Approach (OCI Console)**

Creating a VM manually requires:

* Logging into OCI
* Selecting configurations step-by-step
* Repeating the process for each environment

👎 **Problem: Time-consuming and inconsistent**

**Terraform Approach**

Define once:
```
resource "oci_core_instance" "demo" {
  display_name = "prod-instance"
  shape        = "VM.Standard.E4.Flex"

  create_vnic_details {
    subnet_id = var.subnet_id
  }
}
```

Run:
```
1. terraform init
2. terraform plan
3. terraform apply
```

👍 **Terraform provisions everything automatically**


### 🔁 Terraform Execution Flow

Terraform follows a lifecycle model:
```
Code → Initialize → Plan → Apply → Manage → Destroy
```
**Step Breakdown**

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


Step | Command | Purpose
-- | -- | --
Initialize | terraform init | Prepare environment
Plan | terraform plan | Preview changes
Apply | terraform apply | Create/update resources
Destroy | terraform destroy | Remove resources



</body>

</html>


### 🏗 Internal Working of Terraform

Terraform operates using the following layers:
```
User Config (.tf)
        ↓
Terraform Engine
        ↓
OCI Provider Plugin
        ↓
OCI Cloud APIs
```

### Component Overview

* **Configuration Files** → Describe infrastructure
* **Core Engine** → Executes logic
* **Provider** → Talks to OCI
* **Cloud Resources** → Actual infrastructure

📂 **Terraform State Management**

Terraform tracks infrastructure using a **state file**:

```
terraform.tfstate
```

**Why this file matters**

* Keeps record of all created resources
* Helps detect changes
* Prevents duplicate deployments

⚠️ **Best Practice:**

* Do not commit state files to public repositories

### 🧪 Common Commands 

```
1. terraform init      # Setup Terraform
2. terraform validate  # Check correctness
3. terraform fmt       # Format code
4. terraform plan      # Preview changes
5. terraform apply     # Deploy resources
6. terraform destroy   # Cleanup resources
```

## Steps to Create Instance via Terraform & Stack

Step 1- Create Instance via OCI console and the last page select the option "Save as stack"






















