# Compartment
## What is a Compartment?
_A compartment is a logical partition inside our OCI tenancy where we can place cloud resources (compute instances, databases, storage, networking, etc.)._
## Key components
🗂️ Organize Resources
- Act like folders to group related resources (compute, storage, networking, databases).
- Makes it easier to manage large-scale environments and keep projects structured.

🔐 Control Access
- Identity and Access Management (IAM) policies are applied at the compartment level.
- Enables fine-grained permissions so teams only access the resources they need.

📊 Governance & Cost Management
- Supports charge-back models by tracking costs per compartment.
- Allows budgets and quotas to be enforced, ensuring resource usage stays under control.

## Compartment Hierarchy 
🌳 Tenancy Level (Root Compartment)

- Automatically created when you set up your OCI tenancy.
- It’s the top-level container for everything in your cloud account.
- Best practice: Don’t put resources directly here — use child compartments instead.

📂 Child Compartment (Application Compartment)
- Created under the root compartment.
- Typically represents a business application or a major project.
- Example: An “E-Commerce-App” compartment that contains all resources for your online store.

🔧 Sub-Child Compartment (Service Compartment)
- Created under the application compartment.
- Used to separate services or environments within the application.
- Example: Inside “E-Commerce-App”, you might have:
  Frontend-Service → web servers, load balancers
  Backend-Service → APIs, microservices
  Database-Service → databases, backups

## Steps to create Compartment
Step 1- Login to the OCI Console

Step 2 - Select burger menu
<img width="1909" height="826" alt="image" src="https://github.com/user-attachments/assets/90edef62-df65-48d3-ad3f-94905bc02866" />

Step 3- Select Identity & Security, and then under that, click Compartments.
<img width="1909" height="843" alt="image" src="https://github.com/user-attachments/assets/340fd628-a5ca-4fad-9b66-562eaaf6d55f" />

_`ociconnect(root) is root or tenancy compartment in which we'll create a compartment which is known as child compartment`._

Step 4- To create child app compartment go to root compartment inside that click on create compartment
<img width="1920" height="881" alt="image" src="https://github.com/user-attachments/assets/acd8ddac-b480-4348-91e5-28f7e329f2aa" />

Step 5- To Create compartment, we have to provide the following details:
- Name: Enter a unique name for the new compartment. This name must be unique within its parent compartment and can contain letters, numbers, periods, hyphens, and underscores.
- Description: Enter a friendly description for the compartment.
- Parent Compartment: Choose where this compartment will reside (often the root compartment for new applications).
- Click Create Compartment to finalize the creation.
<img width="1898" height="890" alt="image" src="https://github.com/user-attachments/assets/cd737cb4-f3c8-47e9-9255-5ff9068a0ea6" />


_`Next, we'll create 2 service compartments in our Amazon compartment to segregate the services`_

Step 6- To create service compartment, we have to be inside our app compartment





