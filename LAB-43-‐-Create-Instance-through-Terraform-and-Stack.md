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

<img width="953" height="482" alt="image" src="https://github.com/user-attachments/assets/a97c730d-bf96-408f-bdaa-c57827e6cb31" />

Step 2- In this step, we have to configure the stack before creation. All fields are pre-filled with default values, so no changes are needed. Simply review the details and proceed.

Key points to verify:

* Stack Name: vintage-instance
* Compartment: Hub_compute_and_storage_compartment
* Terraform Version: 1.5.x (latest available version)

<img width="953" height="482" alt="image" src="https://github.com/user-attachments/assets/a4a5008f-a8b7-4ce3-81eb-a7a6fdf1ae6c" />

Once confirmed, click Next to continue.

<img width="951" height="474" alt="image" src="https://github.com/user-attachments/assets/f0c4b79a-452b-4369-b96d-9e190e5c95c4" />

Step 3- In this step, review all stack details carefully. Make sure the Run Apply option is unchecked, as selecting it would automatically execute the Terraform configuration and create resources.
Since the goal is only to create the stack and review the Terraform scripts, leave it unchecked and click Create.

<img width="956" height="488" alt="image" src="https://github.com/user-attachments/assets/0e6b40aa-b792-48ae-842d-e25d6c7678a0" />

Step 4-  In this step, download the Terraform configuration file to your local system.
This file contains all the Terraform scripts generated by the stack and can be used for review, modification, or future deployment.

<img width="959" height="491" alt="image" src="https://github.com/user-attachments/assets/99cf5d48-3165-4afd-a904-e622a2544f02" />
<img width="939" height="166" alt="image" src="https://github.com/user-attachments/assets/2cf0849d-2648-499b-acd9-71ab960282ee" />

Step 5- Open code editor in OCI

<img width="292" height="160" alt="image" src="https://github.com/user-attachments/assets/99de4110-9580-408f-809d-1d19226c9236" />
<img width="959" height="475" alt="image" src="https://github.com/user-attachments/assets/066a8bf1-867d-4ecf-9441-dacbf569d6cf" />
<img width="956" height="474" alt="image" src="https://github.com/user-attachments/assets/ec9ed758-cb2b-4b29-8cc2-c9a87f5b310a" />

Step 6- Press ctrl+s, give the name instance.tf and click on save to save the file
<img width="959" height="425" alt="image" src="https://github.com/user-attachments/assets/3632c9c9-dcf0-4f9d-854b-6fff5a47c84b" />

Step 7- Now copy the entire content of main.tf and paste it here in the code editor

<img width="938" height="181" alt="image" src="https://github.com/user-attachments/assets/8681963b-09c5-430b-a935-cf467b503444" />
<img width="952" height="518" alt="image" src="https://github.com/user-attachments/assets/9b026016-a5a4-4c50-8485-4df779ba3831" />
<img width="956" height="430" alt="image" src="https://github.com/user-attachments/assets/ceac1ef6-0903-45e3-8ed5-fa1dda8f4909" />

Step 8- Right click on the file name (vintage_instance.tf here) and then click on open in integrated terminal

<img width="936" height="455" alt="image" src="https://github.com/user-attachments/assets/77e2c058-acd0-4ef4-9987-5f212daa53be" />

Step 9- Now in terminal type 
```
terraform init
```
<img width="954" height="458" alt="image" src="https://github.com/user-attachments/assets/f901a0a0-0ce8-4750-91b0-c288204a2579" />
<img width="730" height="94" alt="image" src="https://github.com/user-attachments/assets/7144ae4a-e3fc-4d9f-8d43-b201a676201f" />

Step 9- Now in terminal type 

```
terraform plan
```

<img width="626" height="131" alt="image" src="https://github.com/user-attachments/assets/58bb97e3-0218-41f1-b84d-51b3f476d4f3" />

The error is 

<img width="626" height="131" alt="image" src="https://github.com/user-attachments/assets/98e2d2bc-8d00-4b3c-a54f-830de40c16d4" />

remove this line, save the file and run again terraform plan

<img width="754" height="161" alt="image" src="https://github.com/user-attachments/assets/54c44c1f-f104-4556-9a6c-1382716abaf9" />

again throwing an error

<img width="616" height="146" alt="image" src="https://github.com/user-attachments/assets/0aebdab7-1f9b-488c-b262-5dedece117a1" />

add this provider block

<img width="518" height="167" alt="image" src="https://github.com/user-attachments/assets/14962000-e0ce-4819-bee3-ae584d16b18a" />

Step 10- In this step, download the private key (.pem) from the provided provider details. Copy its full content and create a new file named privkey.pem in your code editor, then paste and save it.
Next, update your Terraform provider block to include the path to this private key file. This allows Terraform to authenticate securely with OCI.

<img width="215" height="296" alt="image" src="https://github.com/user-attachments/assets/ffdfbc72-49c3-4f30-b325-32e8ff3a423c" />
<img width="760" height="332" alt="image" src="https://github.com/user-attachments/assets/32f60864-9254-4d53-85d6-e9bc9a4a83c8" />
<img width="1537" height="806" alt="image" src="https://github.com/user-attachments/assets/1360c08d-7e60-4958-aa93-2fed0796db97" />
<img width="761" height="440" alt="image" src="https://github.com/user-attachments/assets/1d505243-8d42-43dd-8afd-866e1ef3f2c9" />

again terraform plan command will stuck

Now add this line

<img width="1524" height="261" alt="image" src="https://github.com/user-attachments/assets/6e57be66-3661-4559-a80c-643b72dca344" />

Step 11- create a new file in code editor with name privatekey.pem and add the pv key

<img width="1172" height="543" alt="image" src="https://github.com/user-attachments/assets/ee025232-c6b5-42c9-a1a7-78e3a906dab2" />

Step 12- Execute terraform apply, review the plan, and type yes to confirm. This will successfully provision your OCI resources using the API key authentication method.
**Earlier it was not working because didn't had setting auth = "APIKey" in the OCI provider configuration resolved the issue and Terraform was able to generate the execution plan successfully.**

<img width="1524" height="261" alt="image" src="https://github.com/user-attachments/assets/6e57be66-3661-4559-a80c-643b72dca344" />
<img width="785" height="172" alt="image" src="https://github.com/user-attachments/assets/d6d87369-bf79-4be2-ba13-5b1f88848611" />
<img width="1484" height="138" alt="image" src="https://github.com/user-attachments/assets/5b18b197-c38a-43c2-82cd-82f678b86b6e" />
<img width="1485" height="262" alt="image" src="https://github.com/user-attachments/assets/35812034-883d-4eac-860e-8994b351eb81" />

Step 13- Our instance has been successfully created let's validate via console

<img width="739" height="140" alt="image" src="https://github.com/user-attachments/assets/51958168-2333-493c-83e8-86634d71ca2b" />

Step 14- Modify your existing Terraform script to deploy a database server in a private subnet by ensuring the instance is created without a public IP, using a private subnet configuration. Update the VNIC settings (assign_public_ip = false), verify the subnet is private, and reuse the existing script structure to provision the new instance entirely through Terraform without relying on the OCI Console.

<img width="764" height="396" alt="image" src="https://github.com/user-attachments/assets/fb387835-da95-440e-be2b-602674278dd1" />
<img width="777" height="323" alt="image" src="https://github.com/user-attachments/assets/b36b6a06-93d6-4803-97e4-ed2ed12dde1a" />

Step 15- Remove the duplicate provider "oci" block from this file because Terraform treats all .tf files in the same directory as a single configuration, and only one default provider definition is allowed. Keeping multiple provider blocks will cause a Duplicate Provider Configuration error.
Also, assign a unique Terraform resource name for the instance (used internally in code, not the OCI Console display name), and save the updated file.

<img width="481" height="126" alt="image" src="https://github.com/user-attachments/assets/3ff542ee-6fc1-4654-8c73-80cc55bc8e91" />
<img width="734" height="71" alt="image" src="https://github.com/user-attachments/assets/d70658f0-5638-459c-8c75-19569dbc5522" />
<img width="720" height="106" alt="image" src="https://github.com/user-attachments/assets/d347eeee-790e-4555-82e5-9d069496b4e7" />

Terraform Apply

<img width="728" height="160" alt="image" src="https://github.com/user-attachments/assets/e0c7887f-e1a0-4cc7-90ed-71cbb0835eaf" />
<img width="916" height="323" alt="image" src="https://github.com/user-attachments/assets/be654594-75c2-40c2-9034-15156bf5e46a" />

Step 16 - Instance has been created successfully let's validate from console

<img width="760" height="133" alt="image" src="https://github.com/user-attachments/assets/2397f933-e58e-4d12-95eb-fd20156d2388" />

## ✅ Destroying a Specific Resource

Before running terraform destroy, always preview what will be deleted using:

```
terraform plan -destroy
```
This command shows all resources Terraform plans to remove based on the current state file (terraform.tfstate).

✅ Why This Is Important

* Terraform tracks all resources in a single state file
* Running terraform destroy will delete everything in that state
* Example: If your setup has both:
          * Terraform Server
          * Database Server

👉 **Then terraform destroy will remove both instances**

Preview deletion:

```
terraform plan -destroy
```

<img width="730" height="149" alt="image" src="https://github.com/user-attachments/assets/f27c1b2c-90bf-47ba-be02-47684f9776b4" />

Then execute:
```
terraform destroy
```

<img width="734" height="143" alt="image" src="https://github.com/user-attachments/assets/84eb5961-fa08-48c4-921a-1b8f4bb12fbb" />
<img width="672" height="58" alt="image" src="https://github.com/user-attachments/assets/55df097f-3651-42f2-a485-014e9227d2e6" />
<img width="735" height="67" alt="image" src="https://github.com/user-attachments/assets/d6a33324-c9c2-4d3e-8622-d35c6811559a" />

If you need to delete only one resource during lab practice, use the -target option:

```
terraform destroy -target=oci_core_instance.database_server
```
👉 **This command will destroy only the database_server instance, keeping all other resources unchanged.**

✅ Another Example

```
terraform destroy -target=oci_core_instance.terraform_server
```
👉 **Only the terraform_server instance will be removed**.

### ✅ Why This Is Important

* Review what will be deleted before execution
* Avoid deleting unintended resources
* Helps practice safe Terraform usage










