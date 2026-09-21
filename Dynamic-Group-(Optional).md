# 🔑 OCI Dynamic Group + Vault Access Lab

## 📖 What Is a Dynamic Group?

An **OCI Dynamic Group** is an IAM feature that lets OCI **resources** (not humans) be treated as IAM principals, based on predefined matching rules. 🤖

For example, Compute Instances can be automatically included in a Dynamic Group based on attributes like their compartment.

This lets resources **securely access OCI services without using a human user's credentials or API keys.** 🔒

---

## 🤔 Why Do We Need Dynamic Groups?

Suppose a Compute Instance needs to access an OCI service such as:

- 🔐 OCI Vault
- 🪣 Object Storage
- 📊 Monitoring
- 🗄️ Autonomous Database
- ⚙️ Other OCI resources

We should **never** store a user's OCI API key on a Compute Instance. ❌🔑

Instead:

Compute Resource
↓
Instance Principal
↓
Dynamic Group
↓
IAM Policy
↓
OCI Resource


This gives a much more secure and manageable authentication/authorization model. ✅

---

## ⚙️ How Does a Dynamic Group Work?

A Dynamic Group relies on two IAM concepts:

| Concept | Role |
|---|---|
| 🧩 **Matching Rule** | Defines which resources belong to the Dynamic Group |
| 📜 **IAM Policy** | Defines what those resources are allowed to do |

```
Matching Rule
↓
Dynamic Group Membership
↓
IAM Policy
↓
Permission
```
## 🧮 Dynamic Group Matching Rules

When creating a Dynamic Group, you choose how multiple rules are evaluated:

### 1️⃣ Match Any Rules Defined Below (OR logic) 🔀

If **at least one** rule matches, the resource becomes a member.

```text
instance.compartment.id = '<COMPARTMENT_A_OCID>'
   OR
instance.compartment.id = '<COMPARTMENT_B_OCID>'
```

| Instance Location | Member? |
|---|---|
| Compartment A | ✅ Yes |
| Compartment B | ✅ Yes |
| Compartment C | ❌ No |

> 💡 **Formula:** `ANY = OR` — one matching rule is enough.

### 2️⃣ Match All Rules Defined Below (AND logic) 🔗

**Every** rule must match for membership.

```text
instance.compartment.id = '<COMPARTMENT_OCID>'
   AND
instance.id = '<INSTANCE_OCID>'
```

* Correct Compartment + Correct Instance → ✅ Member
* Correct Compartment + Wrong Instance → ❌ Not a member

> 💡 **Formula:** `ALL = AND` — every rule must match.

> ⚠️ **Important:** The matching rule determines **membership**, not **permissions**. Permissions always come from the IAM Policy. 📜

## 👥 Dynamic Group Membership

Membership is **dynamic and rule-based** — resources aren't manually added like users are added to a user group. 🔄

```
Resource
↓
Does it satisfy the matching rule?
│
├── Yes → ✅ Member of Dynamic Group
│
└── No → ❌ Not a member
```

New resources that satisfy the rule can become members **automatically**. ⚡

## 🪪 Instance Principal

**Instance Principal** lets a Compute Instance authenticate to OCI services using **its own identity** — no API key required on the box. 🚫🔑

```
Compute Instance
↓
Instance Principal
↓
OCI IAM
↓
Dynamic Group
↓
IAM Policy
↓
OCI Service
```
## 🆚 Authentication vs. Authorization

| | Question | Provided By |
|---|---|---|
| 🪪 **Authentication** | "Who are you?" | Instance Principal |
| ✅ **Authorization** | "What are you allowed to do?" | IAM Policy |
| 🧩 **Grouping** | "Which resources belong here?" | Dynamic Group |

---

## 🔍 Dynamic Group vs. User Group

| User Group 👤 | Dynamic Group 🖥️ |
|---|---|
| Contains IAM users | Represents OCI resources |
| Membership is user-based | Membership is rule-based |
| Used for user access | Used for resource/workload access |
| Example: Cloud Admin users | Example: Compute Instances |

> 🧠 **Remember it as:** User Group = *who are the users?* Dynamic Group = *which resources match the rule?*

## 🚀 Common Use Cases

**Compute → Vault** 🔐

`Compute` → `Dynamic Group` → `IAM Policy` → `Vault`

* Application retrieves secrets from OCI Vault.

**Compute → Object Storage** 🪣

`Compute` → `Dynamic Group` → `IAM Policy` → `Object Storage`

* Application uploads/downloads objects.

**Compute → Monitoring** 📊

`Compute` → `Dynamic Group` → `IAM Policy` → `Monitoring`

Application or instance performs permitted monitoring operations.

## 🛡️ Principle of Least Privilege

Always combine Dynamic Groups with **least-privilege** IAM policies — don't grant more access than required. 🎯

* ❌ Bad: Dynamic Group → All Vault Secrets
* ✅ Better: Dynamic Group → Required Secret Only

```text
Allow dynamic-group VaultAccessDG to read secret-bundles in compartment SECURITY-COMPARTMENT where target.secret.id = '<SECRET_OCID>'
```

This reduces blast radius if a resource or application is ever compromised. 💥➡️🛡️

## ✅ Benefits of Dynamic Groups

- 🚫 No need to store OCI user API keys on Compute Instances
- 🪪 Access based on the resource's own OCI identity
- 📜 Permissions centrally managed via IAM Policies
- 🔄 Membership automatically determined by rules
- 🤖 Supports automation & scalable workloads
- 🎯 Works well with least-privilege principles
- 👤 Reduces dependency on individual human users

## 🔁 What Happens When a Resource Changes?

Since membership is rule-based, changes to a resource can change its group membership:

* Resource → Matches Rule → ✅ Dynamic Group Member
* Resource → Doesn't Match Rule → ❌ Not a Dynamic Group Member


Think of Dynamic Group membership as **attribute/rule-based**, not manually maintained. 📌

## 📘 Key Terms Glossary

| Term | Definition |
|---|---|
| 🧩 **Dynamic Group** | A logical IAM grouping of OCI resources based on matching rules |
| 🎯 **Matching Rule** | Defines which resources qualify for membership |
| 🪪 **Instance Principal** | Lets a Compute Instance authenticate using its own OCI resource identity |
| 📜 **IAM Policy** | Defines what Dynamic Group members can access or do |
| 🔗 **Resource Principal** | Broader concept where any OCI resource uses its own identity to make authorized API calls |

### 🧭 The Core Concept

* **Matching Rule** → Determines WHO is a member
* **Instance Principal** → Provides resource authentication
* **IAM Policy** → Determines WHAT the resource can access


**Full flow:**

```
OCI Resource
↓
Instance/Resource Principal
↓
Dynamic Group
↓
IAM Policy
↓
OCI Service
```
## 🧪 Hands-On Lab: Compute → Vault Access

### 🎯 Lab Objective

Allow Compute Instances in a specific compartment to access an OCI Vault **Secret** using a **Dynamic Group** + **Instance Principal** authentication — **no OCI user API keys** stored on the instance. 🚫🔑

### 📦 Existing Resources

- 🗂️ Compartment: `amazon_compute_and_storage_compartment`
- 💻 Compute Instance: `amazon-app-server`

### 🏗️ Lab Architecture

```
Compute Instance
|
| Instance Principal
v
Dynamic Group: <Group_name>
|
| IAM Policy
v
OCI Vault: <Vault_name>
|
v
Secret: DB_PASSWORD
```
### 🪜 Step-by-Step Guide

#### Step 1️⃣ — Create the Vault 🔐

📍 Navigate to: **Identity & Security → Key Management → Vaults**

- Select compartment: `amazon_compute_and_storage_compartment`
- Click **Create Vault**
- Vault Name: `DG-Test-Vault`
- Keep remaining settings at defaults

> ℹ️ The Vault is created in the same compartment as the Compute Instance for this lab.

#### Step 2️⃣ — Create the Master Encryption Key 🔑

📍 Navigate to: **DG-Test-Vault → Master Encryption Keys → Create Key**

| Setting | Value |
|---|---|
| Key Name | `DG-Test-Encryption-Key` |
| Protection Mode | Software |
| Algorithm | AES |
| Length | 256 bits |

> 🎯 **Purpose:** Encrypts the Secret stored in the Vault.

#### Step 3️⃣ — Create the Secret 🤫

📍 Navigate to: **DG-Test-Vault → Secrets → Create Secret**

| Setting | Value |
|---|---|
| Secret Name | `DB_PASSWORD` |
| Vault | `DG-Test-Vault` |
| Encryption Key | `DG-Test-Encryption-Key` |
| Secret Generation | Manual |
| Secret Value | `TestPassword@123` |
| Cross-Region Replication | OFF |
| Auto Rotation | OFF (for this lab) |

> 📋 **Save the Secret OCID** — you'll need it for testing! ✍️

#### Step 4️⃣ — Create the Dynamic Group 🧩

📍 Navigate to: **Identity & Security → Dynamic Groups → Create Dynamic Group**

| Setting | Value |
|---|---|
| Name | `VaultAccessDG` |
| Description | Dynamic group for compute instances to access Vault secrets |

**Matching Rule:**
```text
instance.compartment.id = '<COMPARTMENT_OCID>'
```

> 🔁 Replace `<COMPARTMENT_OCID>` with the OCID of `amazon_compute_and_storage_compartment`. This makes Compute Instances in that compartment members of the Dynamic Group.

#### Step 5️⃣ — Create the IAM Policy 📜

📍 Navigate to: **Identity & Security → Policies → Create Policy**

| Setting | Value |
|---|---|
| Policy Compartment | `amazon_compute_and_storage_compartment` |
| Policy Name | `DG-Vault-Access-Policy` |
| Description | Allow Dynamic Group to read Vault secrets |

**Policy Statement:**
```text
Allow dynamic-group VaultAccessDG to read secret-family in compartment amazon_compute_and_storage_compartment
```

> ✅ This grants the Dynamic Group permission to read secrets in the specified compartment.

#### Step 6️⃣ — Connect to the Compute Instance 🖥️

```bash
ssh opc@<PUBLIC_IP>
```

Verify the OCI CLI is installed:

```bash
oci --version
```

#### Step 7️⃣ — Test Vault Access Using Instance Principal 🧪

No user API key needed — authentication happens via **Instance Principal**:

```bash
oci secrets secret-bundle get --secret-id "<SECRET_OCID>" --auth instance_principal
```

> 🔁 Replace `<SECRET_OCID>` with the OCID of the `DB_PASSWORD` Secret.

#### Step 8️⃣ — Successful Test Result 🎉

The command returns a JSON response containing the secret bundle:

```json
"secret-bundle-content": {
  "content": "VGVzdFBhc3N3b3JkQDEyMw==",
  "content-type": "BASE64"
}
```

The content is Base64 encoded — decode it to verify:

```bash
echo 'VGVzdFBhc3N3b3JkQDEyMw==' | base64 --decode
```

**Expected result:** ✅

`TestPassword@123`

### 🏆 What We Successfully Validated

- ✅ The Compute Instance authenticated using **Instance Principal**
- ✅ The Compute Instance matched the **Dynamic Group** based on compartment OCID
- ✅ The **IAM Policy** granted the Dynamic Group permission to read the Secret
- ✅ The Compute Instance successfully retrieved the **Secret Bundle** from OCI Vault
- ✅ The Secret content was successfully **decoded and verified**

## 🧩 Role of Each Component

| Component | Purpose |
|---|---|
| 💻 Compute Instance | Requests access to the Vault Secret |
| 🪪 Instance Principal | Provides the Compute Instance with an OCI resource identity for authentication |
| 🧩 Dynamic Group | Identifies Compute Instances that match the configured rule |
| 🎯 Matching Rule | Defines which Compute Instances become members of the Dynamic Group |
| 📜 IAM Policy | Defines what the Dynamic Group is allowed to access |
| 🔐 Vault | Securely stores the Secret |
| 🔑 Master Encryption Key | Encrypts the Secret stored in the Vault |
| 🤫 Secret | Stores the sensitive value, such as a database password |
