<div align="center">

# 🐶🔗☁️ Integrate Datadog with OCI

**Stream OCI metrics, logs, events & resource data into Datadog using the QuickStart (Resource Manager stack) integration.**

![OCI](https://img.shields.io/badge/Oracle%20Cloud-Infrastructure-F80000?style=for-the-badge&logo=oracle&logoColor=white)
![Datadog](https://img.shields.io/badge/Datadog-Observability-632CA6?style=for-the-badge&logo=datadog&logoColor=white)
![Terraform](https://img.shields.io/badge/Resource%20Manager-Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![Level](https://img.shields.io/badge/Level-Intermediate-orange?style=for-the-badge)
![Time](https://img.shields.io/badge/Time-~45%20min-blue?style=for-the-badge)

</div>

---

## 🌟 Overview

**Datadog** 🐶 is a cloud-based **observability and monitoring platform** that brings metrics, logs, events, traces and dashboards from many systems into one place. **Oracle Cloud Infrastructure (OCI)** ☁️ has its own Monitoring, Logging and Events services, but many teams already use Datadog across AWS, Azure, GCP and on-prem, so they want OCI data there too.

In this lab we connect an OCI tenancy to Datadog using Datadog's **QuickStart integration**:

- 🧩 In **Datadog**, we pick Oracle Cloud as the cloud provider and supply an **API key** and an **Application key**.
- 🛠️ Datadog sends us to the **OCI Console**, where an **Oracle Resource Manager (Terraform) stack** builds everything needed: a VCN, **Functions** (metrics and logs forwarders), **Connector Hubs**, a **Vault** for the API key, and the **IAM** user, groups and policies.
- 📡 After the stack is applied, OCI **metrics, logs, events and resource data** flow into Datadog automatically. We can then explore them with **Cloudcraft maps, Log Explorer, Live Tail, Monitors and Dashboards**.

| 💡 Why integrate? | What you get |
|---|---|
| 🖥️ **Single pane of glass** | Monitor OCI alongside other clouds and apps in one tool |
| 🚨 **Alerting** | Use Datadog monitors on OCI CPU, memory, disk, network and more |
| 📜 **Centralised logs** | Search, filter and live-tail OCI logs |
| 🗺️ **Visual inventory** | See compartments, VCNs and subnets on an auto-drawn map |
| ⚡ **Fast setup** | One ORM stack, no manual Function or Connector Hub setup |

> 🧪 **Lab environment:** Datadog free trial (US1 site) · OCI tenancy in **US East (Ashburn)** · resources deployed into `Hub_Compartment` · stack name `OCI_Datadog_Monitor`.

---

## 🏗️ Architecture

```mermaid
flowchart LR
    subgraph OCI["☁️ OCI Tenancy (per region)"]
        MON[📈 OCI Monitoring<br/>metrics]
        LOG[📜 OCI Logging<br/>logs]
        EVT[⚡ Events / Audit]
        SCH[🔀 Connector Hub]
        FN1[λ dd-metrics-forwarder]
        FN2[λ dd-logs-forwarder]
        VAULT[🔐 datadog-vault<br/>API key secret]
        NAT[🌐 dd-vcn<br/>NAT + Service GW]
        MON --> SCH
        LOG --> SCH
        EVT --> SCH
        SCH --> FN1
        SCH --> FN2
        VAULT -.reads key.-> FN1
        VAULT -.reads key.-> FN2
        FN1 --> NAT
        FN2 --> NAT
    end
    NAT -->|HTTPS| DD[(🐶 Datadog<br/>Dashboards · Monitors · Logs)]
    DD -->|dd-svc user<br/>read-only API calls| OCI
```

### 🔄 Setup flow at a glance

```mermaid
sequenceDiagram
    autonumber
    actor You as 🧑‍💻 You
    participant DD as 🐶 Datadog
    participant ORM as 🛠️ OCI Resource Manager
    participant OCI as ☁️ OCI Tenancy
    You->>DD: Sign up ➜ Add your Cloud Provider ➜ Oracle Cloud
    You->>DD: Select API key + create Application key
    You->>DD: Click "Create OCI Stack"
    DD->>ORM: Redirect straight to OCI Console (stack pre-filled)
    You->>ORM: Accept terms ➜ Configure variables ➜ Review ➜ Create
    ORM->>OCI: Terraform Apply: VCN, Functions, Connector Hubs, Vault, IAM
    OCI-->>You: 📧 Email from Oracle (dd-svc user created)
    You->>DD: Back on Datadog ➜ click "Ready"
    OCI->>DD: Metrics / logs / events / resources flow in 📊
```

---

## ✅ Prerequisites

| | Requirement |
|---|---|
| 👤 | OCI user with **Identity Domain Administrator** rights (create users, groups, dynamic groups) |
| 📜 | Permission to create **policies in the root compartment** |
| 🏠 | Logged in to OCI with your **Home Region** selected (top-right) |
| 📁 | A compartment for the Datadog resources (this lab used `Hub_Compartment`) |
| 📧 | An email address for the Datadog trial (no credit card needed) |
| 📈 | *(Recommended)* Service-limit increase for **Connector Hubs** ≈ `number of compartments ÷ 5` |

> ⚠️ **Deploy the stack only once per tenancy** — running it twice creates duplicate resources.

---

## 🐶 Step 1 — Sign up for a Datadog free trial

1. Open **datadoghq.com** and click **FREE TRIAL** / **GET STARTED FREE**.

<p align="center"><img width="850" alt="Datadog home page — click FREE TRIAL" src="https://github.com/user-attachments/assets/d792f96f-c5cf-4cb9-a7d6-b10824f44753" /><br/><sub>📸 Datadog home page — click FREE TRIAL</sub></p>

2. Fill in the trial form:
   - 🌎 **Region** — e.g. **United States (US1-East)** ⚠️ *cannot be changed later*
   - 📧 Business email, 👤 Full name, 🏢 Company, 🔒 Password
3. Click **Sign Up** — you get **14 days free**, no credit card required. 🎉

<p align="center"><img width="850" alt="Start your free Datadog trial — choose the region carefully" src="https://github.com/user-attachments/assets/ce497325-084a-49c6-bb87-43bfa36a734d" /><br/><sub>📸 Start your free Datadog trial — choose the region carefully</sub></p>

---

## 🧭 Step 2 — Choose Oracle Cloud as the cloud provider

1. On the welcome screen (*"Hi Anjanee, let's connect your data"*) click **Choose What to Monitor ➜**.

<p align="center"><img width="850" alt="Datadog welcome page — Choose What to Monitor" src="https://github.com/user-attachments/assets/478e4130-1e9e-49d1-a146-52786bc107bd" /><br/><sub>📸 Datadog welcome page — Choose What to Monitor</sub></p>

2. Select **Infrastructure & backend applications**.

<p align="center"><img width="850" alt="What would you like to monitor first? ➜ Infrastructure & backend applications" src="https://github.com/user-attachments/assets/d59d1bb4-cfb5-4e01-b90e-d3c02020724b" /><br/><sub>📸 What would you like to monitor first? ➜ Infrastructure & backend applications</sub></p>

3. Choose **Add your Cloud Provider** (instead of installing the agent).

<p align="center"><img width="850" alt="Add your Cloud Provider — AWS, Azure, GCP or Oracle Cloud" src="https://github.com/user-attachments/assets/139c0f32-2681-4c80-9745-bead24f1527c" /><br/><sub>📸 Add your Cloud Provider — AWS, Azure, GCP or Oracle Cloud</sub></p>

4. Pick **Oracle Cloud** 🔴.

<p align="center"><img width="850" alt="Select Oracle Cloud as the provider" src="https://github.com/user-attachments/assets/56203e69-b3c3-4370-81d7-42f9ba4a2e65" /><br/><sub>📸 Select Oracle Cloud as the provider</sub></p>

---

## 🔑 Step 3 — API key, Application key & collection toggles

1. **Add Datadog API Key** ➜ click **Select API Key** ➜ choose the key ➜ **Use API Key**.

<p align="center"><img width="850" alt="Select an existing Datadog API key" src="https://github.com/user-attachments/assets/e987cc7d-a5d4-420b-bfde-ddd013c74c1e" /><br/><sub>📸 Select an existing Datadog API key</sub></p>

2. **Create Datadog Application Key** ➜ click **Create**.
   > 🛑 You **won't see this key again** — click **Copy** and store it safely.
3. **Configure Log Collection** ➜ keep **Enable Log Collection** ✅ ON.
4. **Configure Events Collection** ➜ keep **Enable Event Collection** ✅ ON.
5. **Create OCI Data Collection Stack** ➜ OCI Cloud Realm = **Commercial** ➜ click **Create OCI Stack ↗**.

<p align="center"><img width="850" alt="API key, Application key, log/event toggles and the Create OCI Stack button" src="https://github.com/user-attachments/assets/39b7dfe9-bb3d-4a9e-a461-40be09b88d12" /><br/><sub>📸 API key, Application key, log/event toggles and the Create OCI Stack button</sub></p>

> 🚀 Clicking **Create OCI Stack** takes you **directly to your OCI Console**.

---

## 🛠️ Step 4 — Create the stack in OCI Resource Manager

### 4.1 📋 Stack information

1. You land on **Developer Services ➜ Resource Manager ➜ Create stack** with the **Datadog Forwarding Infrastructure** package already loaded.
2. ☑️ Tick **I have reviewed and accept the Oracle Terms of Use**.
3. Working directory: **Use Terraform configuration files in the root folder**.
4. Leave **Use custom Terraform providers** ❌ unchecked.

<p align="center"><img width="850" alt="Create stack — accept Oracle Terms of Use" src="https://github.com/user-attachments/assets/0c3fed95-2aaf-49a1-b92f-4b9bd2a948f5" /><br/><sub>📸 Create stack — accept Oracle Terms of Use</sub></p>

5. Fill in:

| Field | Value used in this lab |
|---|---|
| 🏷️ Name | `OCI_Datadog_Monitor` |
| 📝 Description | Setting up infrastructure for sending OCI metrics and logs to Datadog |
| 📁 Compartment | `Hub_Compartment` |
| 🧱 Terraform version | `1.5.x` |

6. Click **Next**.

<p align="center"><img width="850" alt="Stack name, description, compartment and Terraform version" src="https://github.com/user-attachments/assets/8c50c941-d87f-4b36-9c6a-910a249ec8b1" /><br/><sub>📸 Stack name, description, compartment and Terraform version</sub></p>

### 4.2 ⚙️ Configure variables

The **Datadog Environment** section is pre-filled from Datadog:

| Variable | Value |
|---|---|
| 🔑 Datadog Application Key | *(pre-filled)* |
| 🔑 Datadog API Key | *(pre-filled)* |
| 🌐 Datadog Site | `datadoghq.com` (matches US1) |
| 📜 Logs Enabled | `true` |
| ⚡ Event Collection Enabled | `true` |

Further down you can keep the defaults (✅ recommended):

- 🌐 **Network** — leave subnet blank ➜ a new `dd-vcn` is created in each region
- 👥 **User & Group** — let the stack create `dd-svc` user & `dd-svc-admin` group
- 🔐 **Vault** — keep **per-region vaults** enabled

<p align="center"><img width="850" alt="Configure variables — Datadog environment pre-filled" src="https://github.com/user-attachments/assets/ce0a75f7-a5ea-4226-9b26-a3c7ec8f80eb" /><br/><sub>📸 Configure variables — Datadog environment pre-filled</sub></p>

### 4.3 👀 Review & Create

1. Verify the stack info and Datadog variables.
2. Make sure **Run apply** is ☑️ checked, then click **Create**.

<p align="center"><img width="850" alt="Review page — click Create" src="https://github.com/user-attachments/assets/c98ca52e-1753-4b20-9777-cc675c5757a0" /><br/><sub>📸 Review page — click Create</sub></p>

---

## ⏳ Step 5 — Watch the Apply job & Oracle email

1. An ORM job (e.g. `ormjob20261003091758`) starts with state **🟠 In Progress** — job type **APPLY**.

<p align="center"><img width="850" alt="ORM Apply job in progress" src="https://github.com/user-attachments/assets/6571026a-7d88-4cca-84bc-113885ca93be" /><br/><sub>📸 ORM Apply job in progress</sub></p>

2. 📧 Meanwhile you **get an email from Oracle** — *"Activate your profile in account"* — for username **`dd-svc`**. This confirms the stack created the Datadog service user in your identity domain. The integration authenticates this user with an API signing key, so you don't need to sign in as it.

<p align="center"><img width="850" alt="Email from Oracle — dd-svc profile created" src="https://github.com/user-attachments/assets/28defe56-a202-43cf-8af4-c822fd9335c5" /><br/><sub>📸 Email from Oracle — dd-svc profile created</sub></p>

3. Wait until the job shows **🟢 Succeeded** (took ~5 minutes here; can take up to 30).

<p align="center"><img width="850" alt="ORM Apply job Succeeded" src="https://github.com/user-attachments/assets/b92cd5f0-b166-40ab-836a-c6984226971e" /><br/><sub>📸 ORM Apply job Succeeded</sub></p>

---

## 🏁 Step 6 — Back to Datadog ➜ click Ready

1. Go back to the **Datadog site** — it shows *"OCI Tenancy Integration via Resource Manager Stack Pending Completion"*.
2. Click **Ready** ✅. It may take a few minutes for metrics to appear.

<p align="center"><img width="850" alt="Datadog — Resource Manager stack pending completion, click Ready" src="https://github.com/user-attachments/assets/91d7b771-dd4d-410c-835f-b5fb147fa8af" /><br/><sub>📸 Datadog — Resource Manager stack pending completion, click Ready</sub></p>

3. 🎉 You'll see **"Hi Anjanee, your OCI account is connected"**. Resources show up after a few minutes.

<p align="center"><img width="850" alt="OCI account connected in Datadog" src="https://github.com/user-attachments/assets/88d6d897-d14e-4e47-9a29-3513427d1497" /><br/><sub>📸 OCI account connected in Datadog</sub></p>

---

## 📊 Step 7 — Explore your OCI data in Datadog

### 🗺️ Infrastructure map (Cloudcraft)

**Infrastructure ➜ Cloudcraft ➜ OCI** draws your tenancy grouped by Tenancy ➜ Compartment ➜ Region ➜ VCN ➜ Subnet.

<p align="center"><img width="850" alt="Cloudcraft view of OCI compartments" src="https://github.com/user-attachments/assets/246e6c69-000b-4e71-9404-7438c87e8aee" /><br/><sub>📸 Cloudcraft view of OCI compartments</sub></p>

### 📜 Logs

**Logs ➜ Log Explorer** — filter `service:oci` to see OCI logs (e.g. connector hub / function events).

<p align="center"><img width="850" alt="Log Explorer showing OCI logs" src="https://github.com/user-attachments/assets/a1c42057-5c69-4c39-b783-db08f7403388" /><br/><sub>📸 Log Explorer showing OCI logs</sub></p>

**Logs ➜ Live Tail** — watch logs stream in real time ⚡.

<p align="center"><img width="850" alt="Live Tail timeseries of ingested logs" src="https://github.com/user-attachments/assets/9a5e78e7-90f0-44ad-834b-ffabb18682cc" /><br/><sub>📸 Live Tail timeseries of ingested logs</sub></p>

### 🚨 Monitors

**Monitoring ➜ Monitors** — Datadog auto-added **7 host monitors** (CPU, disk, memory, network, system load…).

<p align="center"><img width="850" alt="Out-of-the-box host monitors" src="https://github.com/user-attachments/assets/dc8ce42f-b9b0-4447-8a59-89bf0447ab75" /><br/><sub>📸 Out-of-the-box host monitors</sub></p>

### 📈 Dashboards

**Dashboards ➜ New Dashboard** — add widgets such as `avg:system.cpu.user{*}` or search `oci.` metrics in **Metrics ➜ Explorer**.

<p align="center"><img width="850" alt="Custom dashboard with CPU and memory widgets" src="https://github.com/user-attachments/assets/1977f8ec-8614-41cc-b9a5-3bace11644bf" /><br/><sub>📸 Custom dashboard with CPU and memory widgets</sub></p>

| ✅ Check | Where | Expected |
|---|---|---|
| 📈 Metrics | Metrics ➜ Explorer, search `oci.` | `oci.*` metrics listed |
| 📜 Logs | Logs ➜ Explorer, `service:oci` | OCI logs arriving |
| 🗺️ Resources | Infrastructure ➜ Cloudcraft ➜ OCI | Compartments visible |
| 🚨 Monitors | Monitoring ➜ Monitors | Default monitors created |

---

## 📦 Resources created in OCI

| Scope | Resource | Name |
|---|---|---|
| 🌍 Per region | Function application | `dd-function-app` |
| 🌍 Per region | Metrics forwarder function | `dd-metrics-forwarder` |
| 🌍 Per region | Logs forwarder function | `dd-logs-forwarder` |
| 🌍 Per region | VCN + private subnet | `dd-vcn`, `dd-vcn-private-subnet` |
| 🌍 Per region | NAT / Service Gateway | `dd-vcn-natgateway`, `dd-vcn-servicegateway` |
| 🌍 Per region | Connector Hubs | metrics & logs ➜ functions |
| 🏢 Tenancy | Vault (stores Datadog API key) | `datadog-vault` |
| 👥 IAM | Service user + group | `dd-svc`, `dd-svc-admin` |
| 👥 IAM | Dynamic groups | `dd-dynamic-group-connectorhubs`, `dd-dynamic-group-function` |
| 👥 IAM | Policies + RSA key pair | read access & forwarding |

> 🏷️ Everything is tagged **`ownedby = "datadog"`** — easy to find with **Search** or tag filters.

---

## ⚙️ Optional post-setup tuning

In Datadog ➜ **Integrations ➜ Oracle Cloud Infrastructure** tile:

- 🌍 **General** — choose which OCI regions to monitor (new region subscribed later? **re-apply the ORM stack**)
- 🏷️ **Account tags** — `key:value` tags added to all data from this tenancy
- 🎚️ **Metric / Log collection** — enable/disable per service, filter by compartment or resource tags
- 🗂️ **Resource Collection** — show OCI resources in the Datadog **Resource Catalog**

---

## 🧰 Troubleshooting

| ❗ Problem | 🔧 Fix |
|---|---|
| ORM Apply job timed out / failed | Re-run **Apply** on the same stack without changing config; check job **Logs** tab |
| Service limit error (Connector Hub) | Request a limit increase (≈ compartments ÷ 5) and re-apply |
| User / policy creation failed | Be **Identity Domain Administrator** and work from the **Home Region** |
| Warnings in Datadog tile | Wait up to **15 min** after clicking Ready |
| "Nothing to display" right after connecting | Normal — resources appear after a few minutes |
| No metrics after 30 min | Check function logs in OCI, confirm the region is enabled in the tile, verify API key in `datadog-vault` |
| Wrong Datadog site | Datadog Site variable must match your sign-up region (US1 = `datadoghq.com`) |

---

## 🧹 Cleanup

1. 🐶 Datadog ➜ OCI integration tile ➜ remove the tenancy.
2. ☁️ OCI ➜ **Resource Manager ➜ Stacks ➜ OCI_Datadog_Monitor** ➜ **Destroy** 💥 ➜ then **Delete stack**.
3. 🔍 Search for resources tagged `ownedby = "datadog"` to confirm nothing is left.
4. 🔑 Revoke the Datadog **Application key** / **API key** used for the lab.

---

## 🎓 Key takeaways

- 🧩 Datadog's OCI QuickStart is **one click in Datadog ➜ one ORM stack in OCI**.
- 🏗️ The stack (Terraform) builds everything: **VCN, Functions, Connector Hubs, Vault, IAM**.
- 📧 The Oracle email for **`dd-svc`** is expected — it's the integration's service user.
- 🔁 Deploy **once per tenancy**; re-apply the same stack for updates or new regions.

---

<div align="center">