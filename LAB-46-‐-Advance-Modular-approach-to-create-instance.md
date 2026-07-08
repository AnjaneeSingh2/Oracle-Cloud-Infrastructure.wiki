## Steps to Create an Advanced Modular Approach for Instance Creation

Step 1- Create a new folder to store the Terraform configuration files. Within the template folder, create the necessary Terraform files for provisioning an OCI Compute Instance.

<img width="317" height="278" alt="image" src="https://github.com/user-attachments/assets/8842ded6-0a7b-4d35-8cfc-f64d80184d7a" />

Step 2- Create the provider.tf File

Configures the OCI Terraform provider by defining the authentication credentials and target region required to establish a connection with Oracle Cloud Infrastructure (OCI). The following parameters must be specified:

* Tenancy OCID
* User OCID
* Fingerprint
* Private Key Path
* Region

<img width="583" height="215" alt="image" src="https://github.com/user-attachments/assets/afbe6e59-726d-4ef6-a3d5-4e15f7d0be36" />

```
provider "oci" {
  auth             = "APIKey"
  tenancy_ocid     = "ocid1.tenancy.oc1..aaaaaaaabu6k373dxjtdouaasv5gsg2ra2eqgftnmy52sf7ozj2wytiwjdyq"
  user_ocid        = "ocid1.user.oc1..aaaaaaaab3cjca5d6p2trgbuxq4aytdxlnh6yjk2nb66h3pa3j4clkafq5qq"
  fingerprint      = "10:f2:2c:e1:3f:0a:b6:10:c6:f3:14:bd:d8:6c:b2:a5"
  private_key_path = "/home/kumaranime/instance-template/privkey.pem"   # Strict localized context
  region           = "us-ashburn-1"
}
```
Step 3– Add the privkey.pem File

<img width="862" height="381" alt="image" src="https://github.com/user-attachments/assets/d5bdae41-f997-4266-9f3f-b463e3c8fd9a" />

Step 4– Create the variable.tf File

<img width="542" height="307" alt="image" src="https://github.com/user-attachments/assets/089ed518-3558-4c0c-bce6-8345f856c265" />

```
# The display name assigned to the compute instance

variable "env_display_name" {
  type        = string
}

# The amount of memory (in GB) allocated to the compute instance.

variable "env_memory_in_gbs" {
  type        = string
}

# The number of OCPUs allocated to the compute instance.

variable "env_ocpus" {
  type        = string
}
```

Step 5– Create the main.tf File and Configure the OCI Compute Instance Resource

* Define the oci_core_instance resource in the main.tf file.
* Reference the variables declared in variables.tf using the var.<variable_name> syntax.
* This approach enables the compute instance configuration to dynamically use input values provided through variables, improving the reusability and*         flexibility of the Terraform module.
* Configure the required instance attributes, such as the display name, OCPU count, memory allocation, shape, networking, and other compute settings, by referencing the appropriate variables.

<img width="567" height="323" alt="image" src="https://github.com/user-attachments/assets/f4d9f51f-ea44-46c5-af17-d4937275cc59" />

Step 6- Create instance environment folder

<img width="323" height="380" alt="image" src="https://github.com/user-attachments/assets/6492a097-bd25-4365-b5f8-3697c4f2b09d" />

Step 7- Create the provider.tf File

Note: This provider configuration is included as part of the template module. However, when implementing the Advanced Modular Approach using for_each, count, or depends on, the provider configuration must be defined in the root module (for example, the prod folder).

<img width="617" height="258" alt="image" src="https://github.com/user-attachments/assets/3688da1a-7553-466b-9c82-e74f2237ffdf" />

In such scenarios:

* Move the provider configuration from the template module to the root module.
* Remove the provider.tf file from the instance_template folder.
* Ensure that the root module manages and passes the provider configuration to the child modules.
* After making these changes, run the Terraform commands to initialize and deploy the infrastructure.

This approach follows Terraform best practices and ensures proper module reuse and compatibility when using advanced module features such as for_each, count, and depends_on.

Step 8– Create the instance.tf File

Create the instance.tf file inside the prod folder. Use a module block to reference the reusable Terraform module located in the instance_template folder and pass the required input values for the Dev environment.
The module configuration should include:

* The module source path (instance_template)
* The compute instance display name
* The number of OCPUs
* The amount of memory (in GB)

This approach promotes code reusability and consistency by allowing the same Terraform module to be used across multiple environments while supplying different configuration values for each environment.

```
module "prod_instance" {
        source            = "/home/kumaranime/instance-template/instance-template"
        for_each          = var.inst_var
        env_display_name  = each.value.prod_display_name
        env_memory_in_gbs = each.value.prod_memory_in_gbs
        env_ocpus         = each.value.prod_ocpus
}
```

```
for_each          = var.inst_var    #Reads each instance configuration from the terraform.tfvars file 
                                     		#and creates a compute instance for each entry
```

<img width="469" height="169" alt="image" src="https://github.com/user-attachments/assets/9f0eb6ba-fc3a-41fa-84d4-793b4c11598a" />

Step 9– Create the terraform.tfvars File

Create the terraform.tfvars file inside the prod folder. This file is used to define values for Terraform input variables, allowing environment-specific configurations to be managed separately from the Terraform code.

Why do we use terraform.tfvars?

* Stores environment-specific values separately from the Terraform configuration files.
* Eliminates the need to hardcode configuration values within the Terraform code.
* Enables the same Terraform module to be reused across multiple environments, such as Dev, Test, UAT, and Prod.
* Simplifies configuration management by allowing variable values to be updated without modifying the module code.
* Improves maintainability and promotes a clear separation between infrastructure logic and environment-specific settings.

Define the values required for the Dev environment in the terraform.tfvars file, such as:

Instance name
Compute shape
Number of OCPUs
Memory allocation (GB)
Subnet OCID
Compartment OCID
Image OCID
Availability Domain
SSH public key
Any additional environment-specific configuration values required for the deployment

By using terraform.tfvars, you can easily customize deployments for different environments while maintaining a single, reusable Terraform module.

<img width="317" height="374" alt="image" src="https://github.com/user-attachments/assets/7dd2a40a-c8d8-41f7-99f4-b2546ff91e03" />

```
inst_var = {
        instance1 = {
            prod_display_name  = "prod_instance"
            prod_memory_in_gbs = "12"
            prod_ocpus         = "1"
                    }

        instance2 = {
            prod_display_name  = "prod2_instance"
            prod_memory_in_gbs = "24"
            prod_ocpus         = "2"
                    }
}
```

<img width="558" height="227" alt="image" src="https://github.com/user-attachments/assets/701962ec-1589-4e01-a396-573d4fdfd21d" />

```
type = map(object({		#Defines the structure of each compute instance.
map is a Terraform collection type that stores data as key-value pairs.
```

Step 10- Create the variables.tf File

Create the variables.tf file inside the prod folder.
Declare all the variables referenced in the terraform.tfvars file and use them to pass values to the reusable Terraform module.

<img width="737" height="386" alt="image" src="https://github.com/user-attachments/assets/d7296e9f-d5c4-4977-9461-1cc1da3b844f" />

```
variable "inst_var" {
        type = map(object({
            prod_display_name  = string
            prod_memory_in_gbs = string
            prod_ocpus         = string
   })
  )
}
```

Step 11 – Remove the provider.tf File from the instance-template Module

<img width="236" height="146" alt="image" src="https://github.com/user-attachments/assets/ef664ecc-b6dd-4fbb-aee1-d0c61160dfc7" />

<img width="312" height="91" alt="image" src="https://github.com/user-attachments/assets/33420782-f915-4d35-b38a-742242d5db40" />

<img width="257" height="86" alt="image" src="https://github.com/user-attachments/assets/2bd9473d-aec2-4fdf-b6b2-ec68c3bf3ace" />

The OCI provider configuration should exist only in the root module (prod environment). Keeping a provider.tf file inside the reusable module instance_template causes Terraform to treat it as a legacy module, which prevents the use of features such as for_each, count, and depends_on.

This ensures that the reusable module remains compatible with the Advanced Modular Approach.

Note:

Keep the provider.tf file only inside the env folder. Remove it from the instance_template folder before running Terraform commands.

Step 12- Initialize the Terraform Working Directory

```
terraform init
```
<img width="521" height="140" alt="image" src="https://github.com/user-attachments/assets/690a6e49-a20e-4b7e-9d8e-f1fecdebfc03" />
<img width="530" height="107" alt="image" src="https://github.com/user-attachments/assets/c89b97ea-b708-4744-b8eb-03c5c26ef2f6" />

Step 13- Review the Execution Plan

```
terraform plan
```
<img width="480" height="152" alt="image" src="https://github.com/user-attachments/assets/c4938cfc-a53c-4c79-b98a-738cd3cfdbc5" />
<img width="581" height="93" alt="image" src="https://github.com/user-attachments/assets/d108b109-cfa2-48dc-aa76-5855ff0c4883" />

Step 14- Provision the Instance

```
terraform apply
```
<img width="593" height="206" alt="image" src="https://github.com/user-attachments/assets/536e8762-9158-48fb-a1f8-95ea8a3ab1b6" />
<img width="595" height="188" alt="image" src="https://github.com/user-attachments/assets/2a08e91f-7aec-4693-afc2-9e4b7000cf3d" />
<img width="602" height="121" alt="image" src="https://github.com/user-attachments/assets/ad1bc5f3-7a1c-4056-a0a6-1c94f200dc4c" />

Step 15- Verify the instance from console

<img width="757" height="332" alt="image" src="https://github.com/user-attachments/assets/c4ddd9c8-0f5d-4287-b251-05b6cafb800c" />

Step 16- Destroy the instance

```
terraform destroy
```

<img width="596" height="155" alt="image" src="https://github.com/user-attachments/assets/99f784c4-c871-42db-b89b-9b5892155323" />
<img width="585" height="103" alt="image" src="https://github.com/user-attachments/assets/d064cf29-acd2-4053-9ec9-703763cc1ad4" />
<img width="590" height="116" alt="image" src="https://github.com/user-attachments/assets/73499b5e-bd4f-4b51-a7c5-0f2b209a67ba" />

Step 17- Verify the instance Deletion

<img width="761" height="376" alt="image" src="https://github.com/user-attachments/assets/cc0ad28d-537a-4b8a-a7fe-c1a473ee459c" />

