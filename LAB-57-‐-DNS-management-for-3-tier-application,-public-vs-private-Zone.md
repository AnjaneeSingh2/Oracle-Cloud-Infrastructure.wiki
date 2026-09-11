## 📌 What is DNS?

**DNS (Domain Name System)** is the phonebook of the internet. It translates human-readable domain names into machine-readable IP addresses.

`anjanee.itsm.tool.co.in` ──▶ `129.80.174.37`

### 💡 Why is DNS Important in Cloud Architecture?

* 🧠 **No Need to Memorize IPs**: Users access applications via friendly domain names instead of numeric IP addresses.

* 🛡️ **3-Tier Isolation**: In enterprise cloud deployments, DNS maps public hostnames to an OCI **Public Load Balancer**, while the underlying Web/Application and Database tiers remain completely private.

🗂️ **2. What is a DNS Zone?**

A **DNS Zone** is a specific portion of the DNS namespace managed by an administrative entity or DNS service.

🗺️ **Example Namespace**: `anjanee.co.in`

A single zone contains several individual DNS records:

* 🌐 anjanee.itsm.tool.co.in
* 🖥️ www.anjanee.co.in
* 📧 mail.anjanee.co.in

🔐 **3. Public vs. Private DNS Zones**

DNS serves two distinct traffic domains: public internet clients and isolated internal workloads.

### 🌐 **3.1 Public DNS Zone**

A **Public DNS Zone** stores records resolvable from anywhere across the internet.

`User on Internet` ──▶ `anjanee.itsm.tool.co.in` ──▶ `[ A Record ]` ──▶ `129.80.174.37 (OCI Public Load Balancer)`

🎯 Typical Use Cases:

* 💻 Public Websites
* 🔌 Public-facing APIs
* ⚖️ Internet-facing Load Balancers

🧪 Lab Configuration Example:

* **DNS Provider**: `GoDaddy`
* **Cloud Infrastructure Provider**: `Oracle Cloud Infrastructure (OCI)`

🔑 **Key Takeaway**: The DNS Provider (e.g., GoDaddy, Route 53) and Cloud Provider (OCI) can be separate entities. If hosting public DNS directly on OCI, delegate the domain’s NS (Nameserver) records to OCI DNS.

### 🔒 3.2 Private DNS Zone

A **Private DNS Zone** stores records accessible only within a private network (e.g., an OCI Virtual Cloud Network / VCN).

`db.internal.anjanee.co.in` ──▶ `10.0.1.22 (Private Database Server IP)`

✨ Benefits of Private DNS:

* 🚫 **Eliminates Hardcoded IPs**: Prevents broken code when IP addresses change.
* 🏷️ **Human-Readable Hostnames**: Simplifies internal service discovery `(Web ➔ App ➔ Database)`.
* 🔒 **Enhanced Security**: Keeps internal topology and naming conventions invisible to the public internet.
* 🛠️ **Frictionless Maintenance**: Updating a server IP only requires modifying one private DNS record.

### ⚔️ 4. Quick Comparison: Public vs. Private DNS

<img width="676" height="296" alt="image" src="https://github.com/user-attachments/assets/e0b4692f-c0a3-46c1-ade0-b1ec77b94b44" />

📋 5. **DNS Record Types Overview**

<img width="678" height="380" alt="image" src="https://github.com/user-attachments/assets/9d2a620e-d150-4e32-9307-da88c9565943" />

### 📍 **6. Deep Dive: A Records vs. CNAME Records**

🎯 A Record (Direct IP Mapping)

Maps a hostname directly to an IPv4 address.

`tickettool.anjanee.co.in` ──▶`[ A Record ]`──▶ `129.80.174.37`

🚀 Traffic Flow:

`Client Browser` ──▶ `tickettool.anjanee.co.in` ──▶ `A Record (129.80.174.37)` ──▶ `OCI Public Load Balancer` ──▶ `Private Web/App`

🔗 CNAME Record (Alias Mapping)

`ticketingtool.example.com` ──[ CNAME ]──▶ `tickettool.anjanee.co.in` ──[ A Record ]──▶ `129.80.174.37`

### 🛠️ 7. OCI Native DNS Capabilities

**OCI DNS** is Oracle’s fully managed, highly available DNS service.

```
                              ┌── 🌐 Public DNS Zones
                              │
       OCI DNS Infrastructure ┼── 🔒 Private DNS Zones & Views
                              │
                              └── 🔀 Traffic Steering & Resolvers
```

🧰 Core Features:

* 🌐 **Public & Private DNS Zones**
* 👁️ **Private Views**: Logical containers used to group and organize private DNS zones.
* 🔄 **DNS Resolvers**: Internal VCN engines that handle query lookups and forwarding.
* 🔀 **Traffic Management Steering**: Intelligent DNS routing policies.
* 🔀 **HTTP Redirects**: Automatic URL forwarding at the DNS level.
* 🔑 **TSIG Keys**: Secure authentication for DNS zone transfers.

### 🧠 8. OCI Private DNS Resolver & Resolution Mechanics

The **OCI Private DNS Resolver** manages DNS requests originating from instances inside a VCN.

```
                                  ┌── 🟢 Internal Resolution ──▶ Private DNS Zone ──▶ 10.0.1.22
                                  │
OCI Private DNS Resolver (VCN) ───┼
                                  │
                                  └── 🔵 External Resolution ──▶ External DNS ──▶ Public IP
```

🟢 8.1 Internal DNS Resolution

Used when a VCN resource needs to locate another private service inside the cloud network.

`App Instance` ──`(Query: db.internal.anjanee.co.in)`──▶ `OCI DNS Resolver` ──▶ `Private Zone` ──▶ `Returns 10.0.1.22`

🔵 8.2 External DNS Resolution

Used when an internal instance needs to resolve a public endpoint on the internet (e.g., third-party API or OS update mirror).

`App Instance` ──`(Query: api.github.com)`──▶ `OCI DNS Resolver` ──▶ `Outbound Forwarder` ──▶ `Public DNS` ──▶ `Returns Public IP`

### 🏗️ 9. End-to-End Architecture: 3-Tier Application DNS Flow

Here is the complete traffic and DNS pattern for a secure 3-tier cloud application:

```
                                 🌐 INTERNET
                                       │
                                       ▼
                       📌 tickettool.anjanee.co.in
                                       │
                                       ▼
                          🌐 Public DNS (A Record)
                                       │
                                       ▼
                       ⚖️ OCI Public Load Balancer (129.80.174.37)
                                       │
                                       ▼
                    🔒 Private Subnet: Web/App Tier
                                       │
                           ❓ DNS Query: db.internal.example.com
                                       │
                                       ▼
                         🧠 OCI Private DNS Resolver
                                       │
                                       ▼
                          🔒 Private DNS Zone
                                       │
                                       ▼
                       🟢 Target IP: 10.0.1.22
                                       │
                                       ▼
                    🔒 Private Subnet: Database Tier
```
### 🔀 10. Advanced Features: Traffic Steering, Redirects & TSIG

🎯 **Traffic Management Steering Policies**

Dynamically adjusts DNS responses based on real-time health and policy rules:

* ⚖️ **Load Balancing**: Distribute requests across multiple server pools.
* 🚨** Failover & DR**: Automatically reroute users to a secondary region if primary fails.
* 🌍 **Geolocation Routing**: Direct users to the nearest geographical data center.

```
app.example.com
                               │
                               ▼
                   🔀 OCI Steering Policy
                      /                 \
            (Primary) /                   \ (Failover)
                     ▼                     ▼
             📍 Region 1 Endpoint   📍 Region 2 Endpoint
```

<img width="629" height="242" alt="image" src="https://github.com/user-attachments/assets/0e34f9c9-625e-4f5c-aa03-965aee71000a" />

## 🎙️ 11. Quick Interview Revision Cheat Sheet

<img width="680" height="404" alt="image" src="https://github.com/user-attachments/assets/e5e97b3b-4262-40de-953b-af0fcafb86b9" />
<img width="643" height="182" alt="image" src="https://github.com/user-attachments/assets/3521734a-65a7-492a-9bab-a033fd8262ad" />

## 🌐 OCI Public Load Balancer Verification & Base Infrastructure Setup

1. 🛠️ Step-by-Step Instructions

* Sign in to your OCI Console.
* Open the Navigation Menu (≡) in the top-left corner.
* Navigate to: Networking ➔ Load Balancers ➔ Load Balancers.
* Click on the name of your existing Public Load Balancer to open its details page.

<img width="958" height="453" alt="image" src="https://github.com/user-attachments/assets/951c8e78-d691-457d-a8e9-7298c247ddf6" />

2. 🧪 Validate Load Balancer Connectivity & Application Traffic Path

Confirm that traffic flows end-to-end from your public entry point down to your private compute tier before attaching custom domain names.

🌐 Test Website Accessibility via Public IP

* Open your preferred web browser (e.g., Chrome, Edge, Firefox).
* Enter the Load Balancer's public IP address in the address bar:

```
http://129.80.174.37
```
<img width="959" height="533" alt="image" src="https://github.com/user-attachments/assets/2fafeb0c-acb3-466c-b5f6-b24628fa6abb" />

✅ Expected Result & Flow Verification

* 🟢 **Success**: The home page or web dashboard of your application renders successfully without timeout or protocol errors.
* 🎯 **Architecture Confirmation**:

    `Client Browser` ──▶ `Public Load Balancer (129.80.174.37)` ──▶ `Private Web/App Instance`

### 🌐 Configure Public DNS A Record in GoDaddy

Map your purchased custom domain to your verified OCI Public Load Balancer IP address using the GoDaddy DNS Management console.

🛠️ **Step-by-Step Instructions**

* Log in to your [GoDaddy Account]`(https://account.godaddy.com/)`

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/e11ed349-a2f8-48d3-bd81-b1b74d70d2ae" />

* Under My Products, locate your domain and click DNS (or navigate to `Domain` ➔`DNS` ➔ `DNS Records`).

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/b47cc132-a76e-4961-9e1d-19d1dcedbca2" />
<img width="960" height="512" alt="image" src="https://github.com/user-attachments/assets/16774482-8ef8-4c67-98d5-19444f111a6b" />

* Click the Add New Record button.

Fill in the record fields as specified below:

<img width="755" height="257" alt="image" src="https://github.com/user-attachments/assets/94ab631f-c6d7-4846-b088-ca47450f9fa1" />

The complete hostname is:

`itsmtool.anjaneesinghpro.website`

<img width="727" height="190" alt="image" src="https://github.com/user-attachments/assets/023b7e6c-0182-4c10-b363-1fc15f3256ea" />

### 🔍 Verify & Test Public DNS Resolution

Confirm that your custom GoDaddy domain name `(itsmtool.anjaneesinghpro.website)` correctly resolves to your OCI Public Load Balancer IP address `(129.80.174.37)` using terminal utilities.

🛠️ Step-by-Step Instructions

* Open Command Prompt / Terminal on your local computer (or SSH into your Bastion / Compute instance).
* Execute the nslookup command to query global DNS servers:

```
nslookup itsmtool.anjaneesinghpro.website
```
<img width="542" height="228" alt="image" src="https://github.com/user-attachments/assets/98058ba0-3fb5-4c11-9c7f-b1bc2a8d58c8" />

Let's validate on private instance too

<img width="540" height="175" alt="image" src="https://github.com/user-attachments/assets/456f5c26-8d7c-4a76-9f5e-4a9fad9ea0b9" />

### 🌐 Test Website Access Using the Custom Domain

Open your web browser and navigate to your application using your fully qualified domain name (FQDN):

```
http://itsmtool.anjaneesinghpro.website
```
Verify that the website loads the application homepage successfully.

<img width="959" height="529" alt="image" src="https://github.com/user-attachments/assets/9d01cf95-69e8-487e-aeeb-f1a73af5e7eb" />

🗺️ End-to-End Request Flow Architecture

```
💻 Client / User Browser
           │
           │ 1. HTTP Request (http://itsmtool.anjaneesinghpro.website)
           ▼
 🌐 GoDaddy Public DNS (A Record Query)
           │
           │ 2. Resolves domain to 129.80.174.37
           ▼
 ⚖️ OCI Public Load Balancer 129.80.174.37
           │
           │ 3. Listener forwards request to Backend Set
           ▼
 🔒 OCI Private Subnet (Web / App Tier Instance)
           │
           │ 4. Web server renders page & returns HTTP 200 OK
           ▼
 ✅ Web Page Displayed in User's Browser
```

### 🔗 Create a CNAME Record in GoDaddy

Create a canonical alias record (CNAME) in GoDaddy to point an alternate subdomain (ticketingtool) to your primary domain target (itsmtool.anjaneesinghpro.website).  

🛠️ Step-by-Step Instructions

1. Log in to your [GoDaddy Domain Portfolio](https://www.godaddy.com/).
2. Select your domain name (`anjaneesinghpro.website`) and navigate to DNS ➔ DNS Records.
3. Click Add New Record and enter the following values:     

<img width="697" height="277" alt="image" src="https://github.com/user-attachments/assets/fa88b842-644b-4f57-80a2-6b609d0a6da3" />
<img width="734" height="201" alt="image" src="https://github.com/user-attachments/assets/f40c8f4d-d289-4f16-95db-6f527cdef925" />

### 🔍 Verify the CNAME Record Configuration

Run 

```
nslookup -type=CNAME itsmtool.anjaneesinghpro.website
```
Verify that:

```
snowtool.anjaneesinghpro.website -> itsmtool.anjaneesinghpro.website
```
You can also run:

```
nslookup snowtool.anjaneesinghpro.website
```
<img width="539" height="245" alt="image" src="https://github.com/user-attachments/assets/6c3b01b6-af7b-4c70-84f4-bc8585c3566e" />
<img width="730" height="205" alt="image" src="https://github.com/user-attachments/assets/9859ae38-3848-4f17-9c7c-4e21bef97316" />

The hostname should ultimately resolve to: `129.80.174.37`

### 🌐 Validate Application Access via CNAME Alias

Test your CNAME alias in a web browser to confirm that domain redirection resolves down to your primary OCI Public Load Balancer and successfully loads your application.

🛠️ Step-by-Step Instructions

1. Open a new tab or incognito window in your browser.
2. Enter the CNAME alias URL:

```
http://snowtool.anjaneesinghpro.website
```
<img width="959" height="535" alt="image" src="https://github.com/user-attachments/assets/72f9a14e-1746-4b50-adf5-b2c7a60c6208" />


