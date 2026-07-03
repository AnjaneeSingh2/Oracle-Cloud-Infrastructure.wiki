## 🏗️ IaC Documentation | OCI Multi-Environment Setup

The OCI infrastructure is implemented using a modular and isolated Terraform architecture.

To support continuous integration, streamlined deployments, and environment-specific validation, the infrastructure is divided into four independent environments. Each environment corresponds to a specific stage of the Software Development Lifecycle (SDLC), enabling workload isolation, configuration consistency, and controlled promotion of changes across environments.

### 🌐 Environment Architecture : Lifecycle Segmentation

Each environment is logically isolated, allowing tailored resource allocation (OCPU, Memory, and Storage) depending on the workload requirements:

* 🛠️ **Development** (dev): Fast-paced environment dedicated to initial feature implementation, prototyping, and active coding.
* 🧪 **Testing** (test): Controlled environment for automated regression scripts, integration testing, and quality assurance (QA) validation.
* 📈 **Staging/UAT** (uat): A near-replica of the production environment used for final user acceptance testing, client approvals, and performance benchmarking.
* 🚀 **Production** (prod): High-availability, highly secure live environment optimized for real-time end-users.

### ⚙️ Execution Logic :: Core Module vs. Root Environments

* 📦 **The Reusable Component** (instance_module/)

The instance_module acts as a blueprint. It does not hardcode values; instead, it defines how an OCI compute instance should be constructed based on incoming variables.

* 🗺️ **The Environment Root** (dev/, test/, etc.)

Each environment folder acts as a standalone Terraform root directory. When executing commands, you navigate into the specific environment folder. The instance.tf file references the shared module locally:

```
module "compute_instance" {
  source        = "../instance_module"
  ocpu_count    = var.env_ocpu           # Scaled per environment
  memory_in_gbs = var.env_memory         # Scaled per environment
  display_name  = "oci-app-${var.env_name}"
}
```
### 🔄 Operational Workflow :: Step-by-Step Deployment

To deploy or update any specific environment, follow these structural steps:

<img width="547" height="280" alt="image" src="https://github.com/user-attachments/assets/f915565a-8c7e-49ba-84bc-5b3c238ad862" />

## 🧠 Architectural Deep Dive | The Mechanics of Isolated Environments

When designing Infrastructure as Code (IaC) with Terraform, a common point of confusion is the apparent duplication of files like provider.tf, instance.tf, and privkey.pem across directories. This document breaks down the engineering rationale behind this architectural pattern and details exactly how Terraform executes across these boundaries.

### 1.🛡️ Architectural Intent :: The Principle of Hard Isolation

The presence of identical file names across directories is not redundant code; it is a deliberate security boundary known as Blast Radius Reduction.

1.1 🧬 **Decoupling the Resource Lifecycle**

By keeping directories fully self-contained, we ensure that an action in one environment cannot physically leak into another.

* **Independent Provider Context**: Each environment can target different OCI regions, compartments, or tenancies entirely.
* **State File Segregation (.tfstate)**: A catastrophic state corruption or an accidental terraform destroy in dev has zero technical path to impact prod.
* **Zero Cross-References**: Hard-coding paths relative to the environment root ensures that running a command inside test/ will never accidentally read variables from uat/.

### 2. 🔑 Directory Context :: The Rationale Behind Local Keys

A common question arises regarding the replication of authentication keys, such as privkey.pem:

```
provider "oci" {
  auth             = "APIKey"
  tenancy_ocid     = "var.tenancy_ocid"
  user_ocid        = "var.user_ocid"
  fingerprint      = "var.fingerprint"
  private_key_path = "./privkey.pem"   # Strict localized context
  region           = "var.region"
}
```

** 2.1 🚀 The Power of ./ (Relative Portability)**

Even if every single environment uses the exact same OCI API key configuration, storing the key locally within each root directory serves two critical purposes:

* **Portable Execution Units**: Each folder becomes a completely self-contained deployment artifact. You can copy the folder, pass it to an automation runner, or run it locally without altering file paths.

* **Immutability of the Provider Block**: The provider.tf file can remain 100% identical across all environments. The environment-specific variations are handled implicitly by the directory context it sits in.

### 3. ⚙️ Execution Mechanics :: How Terraform Traverses Module Boundaries

There is a common misconception that Terraform only looks at files within the active working directory. In reality, Terraform treats the active directory as the **Root Module** and dynamically builds an execution graph.

**3.1 🏗️ The Compilation Phase**

When you execute commands from an environment directory, Terraform compiles code using a multi-step traversal approach:

For example :  This is my module.

```
  module "stage_instance" {
  source = "/home/kumaranime/instance_template_module"

  env_display_name = "stage_instance"
  env_memory_in_gbs = 12
  env_ocpus = 1
}
```

and directory structure is:

```
dev/
├── provider.tf
├── instance.tf

instance_template_module/
├── main.tf
├── variables.tf
```

Step 1: Root Initialization

When you run:
```
terraform init
terraform plan
```
from the dev directory, Terraform first loads all .tf files in that directory.

```

dev/
├── provider.tf
└── instance.tf
```
Terraform logically combines them into a single configuration.

It does not treat files separately.

You can think of it as:

```

provider.tf
   +
instance.tf
   =
Root Module
```
The root module is simply the directory where you execute Terraform.

Step 2: Module Pointer Resolution

Terraform encounters : 
```
module "stage_instance" {
  source = "/home/kumaranime/instance_template_module"
}
```

The source argument tells Terraform:

> "Go to this directory and load another Terraform module."

At this point Terraform does not create any resources yet.

```
Module Name: stage_instance
Location: /home/kumaranime/instance_template_module
```

Think of it as a pointer:

```
Root Module
     |
     +----> instance_template_module
```
Step 3: Graph Expansion

Terraform now enters:
It only discovers:

```
/home/kumaranime/instance_template_module
```
and loads 

```
main.tf
variables.tf
```
into the module.

Internally Terraform expands it almost like:

```
resource "oci_core_instance" "server" {
  display_name = "stage_instance"
}
```

What Terraform Builds Internally?

```

Root Module
│
└── module.stage_instance
       │
       ├── variable.env_display_name
       ├── variable.env_memory_in_gbs
       └── resource.oci_core_instance.server
```

Notice the module name becomes part of the resource address.

Terraform state will contain something like:

```
module.stage_instance.oci_core_instance.server
```

For Stage Environment : 

<img width="817" height="313" alt="image" src="https://github.com/user-attachments/assets/a944cc35-4af8-4325-b018-cf791a219427" />

```
provider "oci" {
  auth             = "APIKey"  
  tenancy_ocid     = "ocid1.tenancy.oc1..aaaaaaaabu6k373dxjtdouaasv5gsg2ra2eqgftnmy52sf7ozj2wytiwjdyq"
  user_ocid        = "ocid1.user.oc1..aaaaaaaab3cjca5d6p2trgbuxq4aytdxlnh6yjk2nb66h3pa3j4clkafq5qq"
  fingerprint      = "02:7b:84:0d:c9:65:33:88:4b:7e:6d:85:c0:a1:e1:92"
  private_key_path = "/home/kumaranime/privatekey.pem"
  region           = "us-ashburn-1"
}
```
<img width="893" height="368" alt="image" src="https://github.com/user-attachments/assets/ec005565-183e-439f-97e8-be6ca0872ff0" />

```
# Terraform module name
module "stage_instance" {
# Path of our template
source = "/home/kumaranime/instance_template_module"
# Variable passed to the module
    env_display_name = "stage_app_server"
# Memory and OCPU allocation
    env_memory_in_gbs = "12"
	env_ocpus = "1"
}
```
<img width="914" height="383" alt="image" src="https://github.com/user-attachments/assets/11b0aae0-7493-4345-8c30-c87cdb61b3a6" />

<img width="698" height="319" alt="image" src="https://github.com/user-attachments/assets/e3a054bb-f3c2-4353-9003-61534d7e7e5a" />

```
variable "env_display_name" {
type = string 
description = "This variable defines instance name"
}

variable "env_memory_in_gbs" {
type = string
description ="This variable defines memory size"
}

variable "env_ocpus" {
type = string
description = "This variable defines ocpu count"
}
```
For the PROD and STAGE environments, we only need to update the values in the instance.tf file according to the specific requirements of each environment.

For Stage:

<img width="856" height="338" alt="image" src="https://github.com/user-attachments/assets/6eee0ad1-9014-401a-ac97-81a59292ebe8" />

For Prod: 

<img width="748" height="382" alt="image" src="https://github.com/user-attachments/assets/381cc3f8-bfa7-46d8-b23a-bc0657a18518" />

### ⚙️ Execution Pipeline :: The Ingestion vs. Materialization Paradigm

A critical mental model to maintain is that instance.tf does not contain resources; it contains instructions. It acts as a bridge, while the module acts as the factory.

Here is the exact mechanical breakdown of how Terraform moves from code invocation to live OCI infrastructure:

```
[ Root Module Context ]                  [ Shared Core Module ]
 ┌───────────────────────┐               ┌────────────────────────┐
 │   Target: dev/        │               │ instance_module/       │
 │                       │               │                        │
 │  ┌─────────────────┐  │               │  ┌──────────────────┐  │
 │  │   instance.tf   │  │               │  │     main.tf      │  │
 │  │ ─────────────── │  │               │  │ ──────────────── │  │
 │  │ calls module ───┼──┼───(Loads)────►│  │ Evaluates OCI    │  │
 │  └─────────────────┘  │               │  │ resource schema  │  │
 │                       │               │  └────────┬─────────┘  │
 │  ┌─────────────────┐  │               │           │            │
 │  │  variables.tf   │  │               │           ▼            │
 │  │ ─────────────── │  │               │  ┌──────────────────┐  │
 │  │ Injects dynamic │  │               │  │   variables.tf   │  │
 │  │ data inputs ────┼──┼──(Processes)─►│  │ Enforces strict  │  │
 │  └─────────────────┘  │               │  │ type validation  │  │
 └───────────────────────┘               └───────────┬────────────┘
                                                     │
                                                     ▼
                                         ┌────────────────────────┐
                                         │  OCI Compute Instance  │
                                         │  (Materialized State)  │
                                         └────────────────────────┘
```
**The Operational Chain of Command**

* **The Invocation (instance.tf)**: Points to the module path (../instance_module) and passes down environment-specific arguments (e.g., ocpu_count = 2).
* **The Blueprint Ingestion (instance_module/variables.tf)**: Validates that the inputs passed by the root environment match the required data types and structural constraints.
* **The Resource Evaluation (instance_module/main.tf)**: Interpolates those validated inputs into actual OCI resource schemas (e.g., oci_core_instance).
* **The Deployment**: Terraform calculates the target delta state and executes API calls directly against Oracle Cloud.

## 🚀 Operational Protocol | Multi-Environment Execution Workflow

To deploy, modify, or tear down infrastructure within this architecture, execution must always occur inside an isolated environment subdirectory. This practice strictly fences off the terraform.tfstate logic, eliminating the risk of cross-environment configurations impacting one another.

```
[ Target Environment Folder ]
┌─────────────────┐            ┌───────────────────────────────┐
│ cd compute_service/ ──(1)───►│  stage/  │ prod/              │
└─────────────────┘            └───────────────┬───────────────┘
                                               │
                                       (2) terraform init
                                               │
                                               ▼
                                       (3) terraform plan
                                               │
                                               ▼
                                       (4) terraform apply
```

Step 1- Core Directory Initialization

Before running execution plans, you must establish context and fetch required dependencies. Navigating into the target environment folder triggers Terraform to establish a local working directory bound only to that specific environment's state.
```
terraform init
```
<img width="875" height="369" alt="image" src="https://github.com/user-attachments/assets/27ec0e08-930d-415e-9e32-d09bad62bd0e" />

Step 2- Speculative Execution Modeling

Never execute an infrastructure change blindly. This step generates a deterministic execution plan, validating how your environment's unique variable inputs (such as specific OCPU counts or Memory shapes) map against the core module's blueprints.
# Generate and review the structural execution plan
```
terraform plan
```
<img width="919" height="383" alt="image" src="https://github.com/user-attachments/assets/01c7c22f-b0be-48d6-be78-11e32b9906ac" />

Step 3- Infrastructure Materialization

Once the speculative execution plan is verified by an engineer, the changes are safely applied to Oracle Cloud Infrastructure.
# Apply configuration and provision live OCI compute resources
```
terraform apply
```
<img width="916" height="345" alt="image" src="https://github.com/user-attachments/assets/64a23519-0d47-48ac-9b48-c58cb3b4f64b" />

Now, you we can see that the resource address is displayed with the module path instead of the direct resource name. This indicates that the compute instance is being managed through the Terraform module.

## 🔍 Verification & Artifacts :: Post-Deployment Validation
Once the three-phase pipeline completes, Terraform outputs the materialization results and locks the architecture into a secure state tracking mechanism. Verification happens across two primary planes: the local machine files and the cloud provider's console.

📸 OCI Console Dashboards :: Cloud Footprint Verification

To verify that the deployment successfully passed from your local CLI terminal into your cloud tenancy, log in to the OCI Console. The modular parameters passed into your root configurations manifest visually inside the cloud dashboard:

<img width="760" height="334" alt="image" src="https://github.com/user-attachments/assets/cbd6a6c2-0ae6-4db4-824e-6f1b9c7a4718" />

## 🎯 Target-Specific Actions :: Selective Resource Destruction

While the directory-based separation ensures that running terraform destroy within a folder only impacts that specific environment, there are times when you need to teardown a specific resource or module sub-component within that environment without destroying the surrounding setup (such as networks, storage volumes, or data bases).

For these scenarios, Terraform provides the -target option. This flags an explicit resource address to isolate it from the rest of the execution plan.

Note - The -target option allows Terraform to destroy only the specified module and its associated resources, leaving all other resources unchanged.

🛑 **Step-by-Step Individual Target Destruction**

When you pass the -target flag, Terraform ignores changes to any other resource in that directory and focuses its lifecycle actions exclusively on the address provided.

```
[ CLI Input: terraform destroy -target="..." ]
                                      │
                                      ▼
               ┌──────────────────────────────────────────────┐
               │         State Discovery Engine               │
               │  • Isolates targeted module address          │
               │  • Skips evaluation of surrounding resources │
               └──────────────────────┬───────────────────────┘
                                      │
                                      ▼
               ┌──────────────────────────────────────────────┐
               │       Targeted OCI Core API Payload          │
               │  • Issues Terminate call to specific OCID    │
               │  • Retains network, storage & state locks    │
               └──────────────────────────────────────────────┘
```

To destroy only the instance generated by the core module blueprint within your active workspace, apply the absolute address path:

```
terraform destroy -target="module.prod_instance"
```

<img width="750" height="200" alt="image" src="https://github.com/user-attachments/assets/b88d0dc0-67dd-4571-8972-9be3c807a8b6" />
