## Steps to create compartment using modular approach

Step 1- Create a new folder named compartment_template that contains the reusable Terraform configuration for creating OCI compartments.

<img width="320" height="193" alt="image" src="https://github.com/user-attachments/assets/3195271d-0ef8-47f3-b7e6-93472e5e88a7" />

Step 2- Create the provider.tf file inside the compartment_template folder with the OCI provider configuration:

<img width="911" height="379" alt="image" src="https://github.com/user-attachments/assets/21489ae1-7e83-40d9-9e57-471c2e465462" />

Step 3- Create a private key inside our compartment template

<img width="856" height="379" alt="image" src="https://github.com/user-attachments/assets/4bf8aacc-ee25-4c2a-b850-ec98d6fd4cbc" />

Step 4- Create the variable.tf File

<img width="440" height="295" alt="image" src="https://github.com/user-attachments/assets/9381a133-7a4e-45e3-b669-39fd051cb021" />

Step 6- Create the main.tf File

<img width="427" height="219" alt="image" src="https://github.com/user-attachments/assets/0b8e5744-bb6a-4874-ae14-b9c90901198f" />

As our template is ready lets create a compartment called Flipkart

Step 1 – Create the Compartment Folder

<img width="329" height="344" alt="image" src="https://github.com/user-attachments/assets/3943af60-48fe-4be4-a9e7-b51255c05189" />

Step 2 – Create the provider.tf File

<img width="550" height="229" alt="image" src="https://github.com/user-attachments/assets/b9484127-12c0-4e5d-97f5-73e13d73c7bd" />

Step 3 – Create the flipkart.tf File

The module configuration includes the following parameters:

* The module source path that references the reusable Terraform module.
* The Parent Compartment OCID where the new compartment will be created.
* The compartment name.
* The compartment description.
* The enable delete option, which determines whether the compartment can be deleted.

<img width="564" height="206" alt="image" src="https://github.com/user-attachments/assets/5d1b114f-af4a-4aad-90eb-f41493c6f9a2" />

Step 4 – Initialize the Terraform Working Directory

```
terraform init
```
<img width="541" height="208" alt="image" src="https://github.com/user-attachments/assets/521264a8-d72e-42a1-8f69-f883e77b37bb" />

Step 5 – Review the Execution Plan

```
terraform plan
```
<img width="578" height="163" alt="image" src="https://github.com/user-attachments/assets/566a2aa2-7c43-45b7-b76d-c6b047ee6aa9" />

Step 6 – Create the Flipkart Compartment

```
terraform apply
```
<img width="599" height="139" alt="image" src="https://github.com/user-attachments/assets/3f9ba5e8-2760-4854-9cc5-d8077ea4dc9d" />
<img width="583" height="116" alt="image" src="https://github.com/user-attachments/assets/6d0ba1d0-4398-42e3-8e94-ded1afe3c851" />

Step 7 – Lets verify the Flipkart Compartment

<img width="755" height="152" alt="image" src="https://github.com/user-attachments/assets/3b0183a9-0816-4dc4-93c9-1fa81401b8ea" />
<img width="761" height="383" alt="image" src="https://github.com/user-attachments/assets/2b8ccb58-99da-49e6-b8f0-716c5ca2150c" />

Step 8 – View the Terraform State

```
terraform state list
```
<img width="419" height="54" alt="image" src="https://github.com/user-attachments/assets/57fc9389-c30d-4630-9802-6592b5bc7646" />

Step 9 – Let's Destroy our Flipkart Compartment

Run the following command:

```
terraform destroy -target=<resource_address>
```
```
terraform destroy -target=module.parent_compartment.oci_identity_compartment.compartment
```
<img width="598" height="134" alt="image" src="https://github.com/user-attachments/assets/f5a7a64c-79bd-4259-ba6b-dbe7fc3be8d4" />
<img width="458" height="79" alt="image" src="https://github.com/user-attachments/assets/414ae07d-d167-4d8f-80e0-7f648be671bf" />
<img width="571" height="97" alt="image" src="https://github.com/user-attachments/assets/6166818c-e347-4808-81a8-4a75ec1677bc" />

Step 10 – Verify the compartment Deletion

<img width="727" height="157" alt="image" src="https://github.com/user-attachments/assets/98d8ecfa-5897-4452-8d70-b9dc24579eea" />

### Create Child Compartments Using the Same Module

<img width="265" height="161" alt="image" src="https://github.com/user-attachments/assets/c9ebfda2-9e5d-403d-a185-55cca08ae03e" />
<img width="604" height="322" alt="image" src="https://github.com/user-attachments/assets/5add0fc4-0bbc-4060-9e6e-031cd51af59b" />
<img width="596" height="323" alt="image" src="https://github.com/user-attachments/assets/9f50253c-1b59-444a-aa84-9171e6226c64" />
<img width="761" height="380" alt="image" src="https://github.com/user-attachments/assets/351d1d4d-2e2c-45e9-b490-ca959cadbba7" />
<img width="745" height="287" alt="image" src="https://github.com/user-attachments/assets/c847e7b7-3e78-437b-80a7-a2a885d98394" />







