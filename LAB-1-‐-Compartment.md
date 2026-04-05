# Compartment
## What is a Compartment?
_A compartment is a logical partition inside our OCI tenancy where we can place cloud resources (compute instances, databases, storage, networking, etc.)._
## Purpose of Compartments
🗂️ Organize Resources
- Act like folders to group related resources (compute, storage, networking, databases).
- Makes it easier to manage large-scale environments and keep projects structured.

🔐 Control Access
- Identity and Access Management (IAM) policies are applied at the compartment level.
- Enables fine-grained permissions so teams only access the resources they need.

📊 Governance & Cost Management
- Supports charge-back models by tracking costs per compartment.
- Allows budgets and quotas to be enforced, ensuring resource usage stays under control.
## Steps to create Compartment
Step 1- Login to the OCI Console

Step 2 - Select burger menu
<img width="1909" height="826" alt="image" src="https://github.com/user-attachments/assets/90edef62-df65-48d3-ad3f-94905bc02866" />

Step 3- Select Identity & Security, and then under that, click Compartments.
<img width="1909" height="843" alt="image" src="https://github.com/user-attachments/assets/340fd628-a5ca-4fad-9b66-562eaaf6d55f" />

_`ociconnect(root) is root or tenancy compartment in which we'll create a compartment which is known as child compartment`._

Step 4- To create child app compartment go to root compartment






