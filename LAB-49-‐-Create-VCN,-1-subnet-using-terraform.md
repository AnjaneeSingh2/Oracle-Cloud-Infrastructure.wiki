## Steps to create VCN using terraform

Step 1- Click on Create Virtual Cloud Network and click on save as stack to get template.

<img width="959" height="434" alt="image" src="https://github.com/user-attachments/assets/b54dc1ab-361c-4f96-8be5-7a08ace86a41" />
<img width="755" height="434" alt="image" src="https://github.com/user-attachments/assets/806bb876-7a77-426c-92fa-54c2f2b0be51" />

Step 2- Create template Directory terraform_network_template

<img width="141" height="184" alt="image" src="https://github.com/user-attachments/assets/964409b6-0904-4a0c-9997-bbb53f122e0a" />

Step 3- Create Network/main.tf file

<img width="407" height="221" alt="image" src="https://github.com/user-attachments/assets/f215c5ba-bcdf-4974-8525-1d900a5a829c" />

```
resource "oci_core_vcn" "vcn" {
  compartment_id = var.vcn_cmp_id
  cidr_blocks    = var.vcn_cidr_blocks
  display_name   = var.vcn_display_name
}
```
Step 4- Create Network/variable.tf

<img width="363" height="278" alt="image" src="https://github.com/user-attachments/assets/8953b732-4c12-4761-9b4d-3d435c6fb613" />

```
variable "vcn_cidr_blocks" {
  type = list(string)
}

variable "vcn_cmp_id" {
  type = string
}

variable "vcn_display_name" {
  type = string
}
```
Step 5- Create directory for keeping VCN in which we'll do modular approach

<img width="141" height="184" alt="image" src="https://github.com/user-attachments/assets/f45709cc-ae22-4f88-9102-40f74514fd89" />

Step 6- Create Provider Configuration (Provider.tf)

<img width="675" height="224" alt="image" src="https://github.com/user-attachments/assets/48795f21-aee2-4fa5-9d58-1899fedfdda1" />

```
provider "oci" {
  auth             = "APIKey"
  tenancy_ocid     = "ocid1.tenancy.oc1..aaaaaaaabu6k373dxjtdouaasv5gsg2ra2eqgftnmy52sf7ozj2wytiwjdyq"
  user_ocid        = "ocid1.user.oc1..aaaaaaaazzq35j3nxcncpmcl4upyj5etuzqor7qso2yemuptdgraf3qjpo6q"
  fingerprint      = "02:7b:84:0d:c9:65:33:88:4b:7e:6d:85:c0:a1:e1:92"
  private_key_path = "/home/www_anjane/Network/privkey.pem"   # Strict localized context
  region           = "us-ashburn-1"
}
```
Step 7- Declare Variables (Variables.tf)

<img width="347" height="188" alt="image" src="https://github.com/user-attachments/assets/1c63e102-58fe-4fcb-a7f8-02c7d6d842f3" />


```
variable "vcns" {
  type = map(object({
    cidr_blocks  = list(string)
    cmp_key      = string
    display_name = string
  }))
}
```
Step 8- Create Locals (locals.tf)

<img width="654" height="155" alt="image" src="https://github.com/user-attachments/assets/1b6ddff0-4e07-4c11-9e3c-daaa44ff5412" />


```
locals {
  compartment_ids = {
    network = "ocid1.compartment.oc1..aaaaaaaaun26deael5vk6j6lz2wovda56x7hepw56j66oqkpj5mzoud55gwq"
  }
}
```
Step 9- Call the Module (VCN.tf)

<img width="497" height="198" alt="image" src="https://github.com/user-attachments/assets/62432b1a-75ca-4810-a2ab-d124b2a95714" />

```
module "vcn" {
  source = "/home/www_anjane/Network"

  for_each = var.vcns

  vcn_cidr_blocks  = each.value.cidr_blocks
  vcn_cmp_id       = local.compartment_ids[each.value.cmp_key]
  vcn_display_name = each.value.display_name
}
```

Step 10- Define VCN Values (terraform.tfvars)

<img width="399" height="189" alt="image" src="https://github.com/user-attachments/assets/0323e377-7e6d-4487-add3-8d38f35e19d1" />

```
vcns = {
  vcn1 = {
    cidr_blocks  = ["10.0.0.0/16"]
    cmp_key      = "network"
    display_name = "Terraform_VCN"
  }
}
```

Step 11- Initialize Terraform

<img width="502" height="202" alt="image" src="https://github.com/user-attachments/assets/1d4b9d6b-5719-41a5-81a4-3588a163d5c9" />

```
terraform init
```

Step 12- Validate Configuration

<img width="384" height="38" alt="image" src="https://github.com/user-attachments/assets/40be3990-818d-4c04-acd3-9a425d68dbf1" />

```
terraform validate
```
Step 13- Generate Execution Plan

<img width="727" height="182" alt="image" src="https://github.com/user-attachments/assets/a7ae87aa-a267-4a58-af20-f755b086435f" />
<img width="509" height="197" alt="image" src="https://github.com/user-attachments/assets/ab14ca95-ad82-4b35-8af6-b6bf2aee0b8b" />

```
terraform plan
```

Step 14- Create the VCN

<img width="735" height="185" alt="image" src="https://github.com/user-attachments/assets/b9575137-9af7-417d-8c03-1d276470bc52" />
<img width="727" height="110" alt="image" src="https://github.com/user-attachments/assets/8f7df125-07f1-4f7c-9da9-f33113528c95" />

```
terraform apply
```

Step 15 - Let's verify from console if our Terraform_VCN is created

<img width="884" height="158" alt="image" src="https://github.com/user-attachments/assets/89c68be1-1997-4297-9ff3-6cca8c700763" />
