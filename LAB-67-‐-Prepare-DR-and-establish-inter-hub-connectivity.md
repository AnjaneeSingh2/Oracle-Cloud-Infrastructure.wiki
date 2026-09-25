# 🌐 Prepare DR & Establish Inter-Region Hub Connectivity Using DRG and RPC

> [!NOTE]
> 📝 **Lab Note:** For this lab, **Ashburn** was used as the **Primary** region and **Phoenix** as the **DR (Phoenix)** region, because **Phoenix** is closest to our **Ashburn** region
>
> 🏢 In a **production** environment, the DR region should be chosen based on business requirements, compliance, latency, disaster recovery strategy, and regulatory considerations.

## 🎯 Objective

The goal of this lab is to:

1. 🏗️ **Prepare** a Disaster Recovery (DR) environment in a secondary OCI region (**Phoenix**)
2. 🔗 **Establish** private connectivity between the primary region (**Ashburn**) and the DR region using **DRG** and **Remote Peering Connection (RPC)**
3. ✅ **Validate** connectivity using private IP communication

## 🏗️ Architecture

### 🇺🇸 Primary Region (Ashburn)

| Resource | CIDR |
|---|---|
| 🌐 Hub_Network | `10.0.0.0/24` |
| 🌍 Public_Subnet | `10.0.0.0/25` |
| 🔒 Private_Subnet | `10.0.0.128/25` |
| 🖥️ Bastion_Server | `10.0.0.x` |

### 🇺🇸 DR Region (Phoenix)

| Resource | CIDR |
|---|---|
| 🌐 Hub_Network | `10.0.2.0/24` |
| 🌍 Public Subnet | `10.0.2.0/25` |
| 🔒 Private Subnet | `10.0.2.128/25` |
| 🖥️ Test VM | `10.0.2.x` |

### 🗺️ High-Level Architecture

```mermaid
flowchart TB
    subgraph ASH["🇺🇸 Ashburn Region (Primary)"]
        AVCN["🌐 Hub VCN<br/>10.0.0.0/24"] --- ADRG["🔀 DRG"]
        ADRG --- ARPC["🔗 RPC<br/>ash-to-phx-rpc"]
    end

    ARPC <== "🛤️ OCI Backbone Network<br/>(Private)" ==> PRPC

    subgraph PHX["🇺🇸 Phoenix Region (DR)"]
        PRPC["🔗 RPC<br/>phx-to-ash-rpc"] --- PDRG["🔀 DRG<br/>phx-drg"]
        PDRG --- PVCN["🌐 Hub VCN<br/>10.0.2.0/24"]
    end
```

<details>
<summary>📄 Text version of the diagram</summary>

```text
Ashburn Region (Primary)
------------------------------------------------
Hub VCN (10.0.0.0/24)
      |
     DRG
      |
     RPC
================ OCI Backbone Network ================
     RPC
      |
     DRG
      |
Hub VCN (10.0.2.0/24)
------------------------------------------------
Phoenix Region (DR)
```

</details>

---

<a id="steps"></a>
## 🛠️ Implementation Steps

> [!IMPORTANT]
> 📌 This lab assumes the **Ashburn Hub VCN, DRG, and Bastion VM** already exist in the primary region.

### 🏗️ Phase 1 – Build the DR Network

#### 1️⃣ Subscribe to DR Region

📍 **Navigate to:** `Identity & Security` → `Regions`

- 🌏 Subscribe to: **`us-phoenix-1`**
- ⏳ Wait until the region becomes **active**

#### 2️⃣ Create DR Hub VCN

📍 **Navigate to:** `Networking` → `Virtual Cloud Networks` → `Create VCN`

| Parameter | Value |
|---|---|
| VCN Name | `phx-hub-vcn` |
| CIDR Block | `10.0.2.0/24` |

#### 3️⃣ Create Public Subnet

📍 **Navigate to:** `VCN` → `Create Subnet`

| Parameter | Value |
|---|---|
| Name | `phx-hub-public-subnet` |
| CIDR | `10.0.2.0/25` |
| Type | 🌍 Public |

#### 4️⃣ Create Private Subnet

📍 **Navigate to:** `VCN` → `Create Subnet`

| Parameter | Value |
|---|---|
| Name | `phx-hub-private-subnet` |
| CIDR | `10.0.2.128/25` |
| Type | 🔒 Private |

### 🔌 Phase 2 – DRG & RPC Setup

#### 5️⃣ Create DRG in Phoenix

📍 **Navigate to:** `Networking` → `Dynamic Routing Gateways` → `Create DRG`

```text
phx-drg
```

#### 6️⃣ Attach Hub VCN to DRG

📍 **Navigate to:** `DRG` → `Create Attachment`

| Parameter | Value |
|---|---|
| Attachment Type | VCN |
| VCN | `phx-hub-vcn` |

✅ Verify attachment status: **`Attached`**

#### 7️⃣ Create RPC in Phoenix

📍 **Navigate to:** `DRG` → `Remote Peering Connections` → `Create RPC`

```text
phx-to-ash-rpc
```

💾 Save the RPC.

#### 8️⃣ Create RPC in Ashburn

📍 **Navigate to:** `Ashburn Region` → `DRG` → `Remote Peering Connections` → `Create RPC`

```text
ash-to-phx-rpc
```

#### 9️⃣ Establish RPC Peering

1. 📋 Copy the **Phoenix RPC OCID**
2. 🔁 Go to the **Ashburn RPC**
3. ⚙️ Click `Actions` → `Establish Connection`

| Parameter | Value |
|---|---|
| Region | `us-phoenix-1` |
| Remote RPC OCID | Phoenix RPC OCID |

4. 🖱️ Click **Establish Connection**

> [!TIP]
> 💡 Peering only needs to be initiated from **one side**. The other RPC updates automatically.

#### 🔟 Verify RPC Status

📍 **Navigate to:** `DRG` → `Remote Peering Connections`

✅ Verify: **`Peer Status = PEERED`**

```text
Ashburn RPC     → PEERED ✅
Phoenix RPC     → PEERED ✅
```

---

<a id="phase3"></a>
### 🛣️ Phase 3 – Routing & Security

#### 1️⃣1️⃣ Configure Route Table (Ashburn)

📍 **Navigate to:** `Hub Public Subnet` → `Route Table`

| Destination | Target |
|---|---|
| `10.0.2.0/24` | 🔀 DRG |

#### 1️⃣2️⃣ Configure Route Table (Phoenix)

📍 **Navigate to:** `Hub Public Subnet` → `Route Table`

| Destination | Target |
|---|---|
| `10.0.0.0/24` | 🔀 DRG |

#### 1️⃣3️⃣ Configure Security Rules (Ashburn)

📍 **Navigate to:** `Security List` → `Ingress Rules`

| Source CIDR | Protocol |
|---|---|
| `10.0.2.0/24` | 📶 ICMP |

#### 1️⃣4️⃣ Configure Security Rules (Phoenix)

📍 **Navigate to:** `Security List` → `Ingress Rules`

| Source CIDR | Protocol |
|---|---|
| `10.0.0.0/24` | 📶 ICMP |

### ✅ Phase 4 – Test & Validate

#### 1️⃣5️⃣ Launch Test VM in Phoenix Hub VCN

📍 **Navigate to:** `Compute` → `Create Instance`

| Parameter | Value |
|---|---|
| VCN | `phx-hub-vcn` |
| Subnet | `phx-hub-public-subnet` |
| Public IP | ✅ Yes |

```text
phx-test-vm
```

#### 1️⃣6️⃣ Connectivity Validation

🔐 Log in to the **Ashburn Bastion Server**:

```bash
ssh opc@<Ashburn-Public-IP>
```

📡 Ping the Phoenix VM using its **Private IP**:

```bash
ping 10.0.2.x
```

🎉 **Expected Result:**

```text
64 bytes from 10.0.2.x: icmp_seq=1 ttl=61 time=xx ms
```

#### 1️⃣7️⃣ Security Validation

🛡️ To confirm security controls are enforced:

| # | Action | Expected Result |
|:-:|---|---|
| 1 | ❌ Remove ICMP ingress rule from Phoenix Security List | — |
| 2 | 📡 Retry ping | 🔴 `100% packet loss` |
| 3 | ➕ Re-add ICMP rule | — |
| 4 | 📡 Retry ping | 🟢 Ping successful |

> ✅ This confirms **Security List enforcement** is working correctly.

## 🔧 Troubleshooting Performed

| | Details |
|---|---|
| 🐞 **Issue** | Ping failed after successful RPC peering |
| 🔍 **Root Cause** | Test VM was deployed in the Phoenix **Spoke VCN** instead of the Phoenix **Hub VCN** |
| 🛠️ **Resolution** | Recreated the VM in `phx-hub-vcn` and configured the Route Table, Security List, and DRG Route |
| ✅ **Outcome** | Connectivity was restored successfully |

> [!WARNING]
> ⚠️ **Lesson learned:** Always confirm which **VCN and subnet** a VM is launched in. RPC peering being `PEERED` does **not** guarantee end-to-end connectivity; routing and security must also match the correct VCN.

## 📋 Validation Checklist

- [x] 🌏 Phoenix Region Subscribed
- [x] 🌐 DR Hub VCN Created
- [x] 🌍 Public Subnet Created
- [x] 🔒 Private Subnet Created
- [x] 🔀 DRG Created
- [x] 🔗 DRG Attached to VCN
- [x] 🇺🇸 RPC Created in Ashburn
- [x] 🇺🇸 RPC Created in Phoenix
- [x] 🤝 RPC Peering Established
- [x] 🛣️ Route Tables Configured
- [x] 🛡️ Security Lists Configured
- [x] 🖥️ Test VM Created
- [x] 📡 Private IP Connectivity Verified
- [x] 🔐 Security Validation Performed

## 🏆 Result

🎉 Successfully prepared a **Disaster Recovery environment** in the Phoenix region and established **private inter-region connectivity** between Ashburn and Phoenix using **DRG** and **Remote Peering Connection (RPC)**.

📡 Connectivity was validated using **private IP communication** over the **OCI backbone network**.

## 🎤 Interview Questions

<details>
<summary>❓ <b>What is RPC?</b></summary>

<br>

🔗 **RPC (Remote Peering Connection)** enables private communication between VCNs located in **different OCI regions** using Oracle's backbone network.

</details>

<details>
<summary>❓ <b>Why use RPC instead of the Public Internet?</b></summary>

<br>

🔒 RPC provides **secure, private, and low-latency** connectivity without exposing traffic to the public internet.

</details>

<details>
<summary>❓ <b>What is the purpose of DRG?</b></summary>

<br>

🔀 **DRG (Dynamic Routing Gateway)** acts as a **virtual router** that connects VCNs to remote networks, on-premises environments, and other OCI regions.

</details>

<details>
<summary>❓ <b>How did you validate inter-region connectivity?</b></summary>

<br>

✅ I configured DRG route rules, established RPC peering, configured security rules, and verified communication using a **private IP ping** between VMs in the Ashburn and Phoenix regions.

</details>

<details>
<summary>❓ <b>What troubleshooting did you perform?</b></summary>

<br>

🔧 Initially, the test VM was deployed in the Phoenix **Spoke VCN**. After identifying the issue, I deployed the VM in the Phoenix **Hub VCN**, verified routing and security configurations, and successfully established connectivity.

</details>