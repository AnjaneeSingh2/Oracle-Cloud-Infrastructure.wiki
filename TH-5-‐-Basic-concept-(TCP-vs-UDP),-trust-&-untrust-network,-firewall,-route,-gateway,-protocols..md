# Overview of OCI Networking

## Trust and Untrust Network

A **Trusted Network** and an **Untrusted Network** represent different security zones based on the level of control, verification, and risk associated with the traffic and devices within them. Understanding this distinction is fundamental to network and cloud security.

### 🟢🔐 Trusted Network

A **Trusted Network** is an internal or secured network where users, devices, and traffic are known and controlled.

✅ Characteristics
* Managed and monitored by the organization
* Strong access controls (authentication, authorization)
* Lower risk of malicious activity
* Usually located behind firewalls

Examples
* Corporate internal network
* Private subnets in cloud environments (OCI VCN private subnets)
* Data center LANs
* Employee VPN networks

### 🔴⚠️ Untrusted Network

An **Untrusted Network** is any network that is external, public, or not controlled by the organization.

✅ Characteristics
* Open or public access
* Higher risk of cyber threats
* No assumption of user or device identity
* Requires strict security controls before allowing access

Examples
* The Internet
* Public Wi‑Fi (cafes, airports)
* External partner networks
* Public cloud endpoints

### 🔑 Key Differences

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/ANJANE~1/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/ANJANE~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
-->
</head>

<body link="#467886" vlink="#96607D">

<div style='line-height:20px'>


Aspect | Trusted Network | Untrusted Network
-- | -- | --
Control | High | Low
Risk Level | Lower | Higher
Access | Restricted | Open/Public
Security Rules | Less restrictive | Highly restrictive
Example | Internal VCN subnet | Internet



</body>

</html>

### Cloud Security Context (OCI Example)

* **Private Subnets** → Trusted Network
* **Public Subnets & Internet Gateway** → Untrusted Network
* Traffic moving between them must pass through:
  * Route tables
  * Firewalls 
  * Gateways 

## 🔄 TCP vs UDP

**TCP (Transmission Control Protocol)** and **UDP (User Datagram Protocol)** are the two main transport‑layer protocols used for data communication over IP networks. They differ mainly in reliability, speed, and use cases.

### TCP (Transmission Control Protocol)

* **Connection‑oriented**: A connection is established before data transfer (3‑way handshake).
* **Reliable**: Guarantees delivery, correct order, and error checking.
* **Flow & congestion control**: Adjusts transmission rate based on network conditions.
* **Slower than UDP** due to overhead.

### Common use cases

* Web browsing (HTTP/HTTPS)
* Email (SMTP, POP3, IMAP)
* File transfer (FTP, SFTP)
* Database connections

### UDP (User Datagram Protocol)

* **Connectionless**: No prior connection setup.
* **Unreliable**: No guarantee of delivery, order, or duplication.
* **No congestion control**: Minimal overhead, faster transmission.
* **Low latency**: Ideal for real‑time communication.

### Common use cases

* Video streaming
* Online gaming
* DNS queries
* VoIP (voice/video calls)

### 🔑 Key Differences

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/ANJANE~1/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/ANJANE~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
-->
</head>

<body link="#467886" vlink="#96607D">

<div style='line-height:20px'>


Feature | TCP | UDP
-- | -- | --
Connection | Connection‑oriented | Connectionless
Reliability | Reliable | Unreliable
Ordering | Maintains packet order | No ordering guarantee
Speed | Slower | Faster
Error Handling | Yes | No
Overhead | High | Low



</body>

</html>


> In Simple Terms

> * TCP is a connection-oriented protocol that ensures reliable communication between devices.
> * UDP is a connectionless protocol that sends data without verifying delivery.

## 🔥 Firewall

A **firewall** is a security system that monitors and controls **incoming and outgoing network traffic** based on predefined **security rules**. It acts as a barrier between **trusted** and **untrusted networks**, helping protect servers and applications from unauthorized access and cyber threats.

### 🔍 Purpose of a Firewall

* **Protect servers from attacks** such as hacking attempts and malware
* **Allow only required ports and protocols**
* **Block unwanted or suspicious traffic**
* **Improve overall system and network security**
* **Enforce security policies** at the network or host level

### How a Firewall Works ⁉️

* Inspects traffic based on:
  * Source and destination IP address
  * Port number
  * Protocol (TCP/UDP)
* Allows or denies traffic according to defined rules
* Can be **stateful** (tracks active connections) or **stateless** (checks packets individually)

### ✅ Common Allowed Ports

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/ANJANE~1/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/ANJANE~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
-->
</head>

<body link="#467886" vlink="#96607D">

<div style='line-height:20px'>


Port | Protocol | Purpose
-- | -- | --
22 | SSH | Remote server access
80 | HTTP | Website traffic
443 | HTTPS | Secure website traffic



</body>

</html>

### 🛣️ Route

A **route** defines **where network traffic should go** based on its destination.

In cloud and enterprise networks, routes are managed using a **Route Table**, which contains rules that direct traffic to the appropriate gateway or network device.

### 🌐 Route Table Components

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/ANJANE~1/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/ANJANE~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
-->
</head>

<body link="#467886" vlink="#96607D">

<div style='line-height:20px'>


Component | Description
-- | --
Destination CIDR | The target network range for the traffic
Target | The gateway or endpoint used to forward traffic



</body>

</html>

Example-
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/ANJANE~1/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/ANJANE~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
-->
</head>

<body link="#467886" vlink="#96607D">

<div style='line-height:20px'>


Destination CIDR | Target
-- | --
0.0.0.0/0 | Internet Gateway



</body>

</html>

* 0.0.0.0/0 represents **all IPv4 addresses**
* Any traffic that does not match a more specific route is treated as **internet traffic**
* The **Internet Gateway** is used to send this traffic outside the network

## 🔗 Gateway

A **gateway** is a networking component that connects one network to another network.
In **Oracle Cloud Infrastructure (OCI)**, gateways enable communication between a **VCN** and external or internal networks such as the internet, OCI services, or on‑premises environments.

OCI provides multiple types of gateways, each designed for a specific connectivity purpose.

### 🌐 Types of Gateways in OCI

1. Internet Gateway (IGW)

An **Internet Gateway** allows direct communication between an OCI **VCN** and the **public internet**.

**Used For**
* Public subnets
* Public-facing websites
* Internet access for compute instances

2. NAT Gateway

A **NAT (Network Address Translation) Gateway** allows **private instances** to access the internet **without being exposed** to inbound internet traffic.

**Used For**
* OS Updates
* Software and package installation
* Secure outbound internet access

3. Service Gateway

A **Service Gateway** provides **private access** from a VCN to **OCI services** without using the public internet.

**Used for**

* Accessing **Object Storage** privately
* Secure communication with OCI services

4. Dynamic Routing Gateway (DRG)

A **Dynamic Routing Gateway** connects an OCI VCN with external private networks.

**Connects To**
* On‑premises networks
* Other cloud networks
* Multiple VCNs

### ➡️ Summary Table

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/ANJANE~1/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/ANJANE~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
-->
</head>

<body link="#467886" vlink="#96607D">

<div style='line-height:20px'>


Gateway Type | Purpose
-- | --
Internet Gateway | Public internet access
NAT Gateway | Secure outbound internet for private instances
Service Gateway | Private access to OCI services
DRG | Connectivity to on‑premises or other networks



</body>

</html>

### Best Practice
* Use **Internet Gateway** only for public subnets
* Prefer **NAT Gateway** for private workloads
* Use **Service Gateway** to avoid internet exposure
* Secure inter‑network connectivity using **DRG**, VPN, or Fast Connect

## Protocols

A **protocol** is a defined set of **rules and standards** that governs how devices communicate with each other over a network. Protocols ensure that data is sent, received, and understood correctly between systems.

### Common Networking Protocols

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/ANJANE~1/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/ANJANE~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
-->
</head>

<body link="#467886" vlink="#96607D">

<div style='line-height:20px'>


Protocol | Port | Purpose
-- | -- | --
HTTP | 80 | Web traffic
HTTPS | 443 | Secure web traffic
SSH | 22 | Remote login to servers
FTP | 21 | File transfer
DNS | 53 | Domain name resolution
SMTP | 25 | Sending emails
RDP | 3389 | Remote desktop connection



</body>

</html>

### 📡 Best Practices

* Allow only **required protocols and ports** through firewalls
* Prefer **secure versions** (HTTPS, SSH, SFTP)
* Disable unused or insecure protocols
* Monitor protocol usage for suspicious activity

## OCI Basic Networking Layout

1. **Complete OCI Network Flow**

```
User Request
      │
      ▼
Internet
      │
      ▼
Internet Gateway
      │
      ▼
Route Table
      │
      ▼
Security List / NSG
      │
┌─────┴────────┐
│              │
▼              ▼
Public Subnet  Private Subnet
│              │
▼              ▼
Web Server     Database Server
```
**Explanation**
* User traffic enters OCI via **Internet Gateway**
* **Route Table** decides traffic direction
* **Security List / NSG** checks firewall rules
* Web Server is public; Database is private

2. **Public vs Private Subnet**

```
OCI VCN
┌──────────────────────────────┐
│ Public Subnet               │
│  Web Server                 │
│  Public IP Available        │
│        │                    │
│  Internet Access            │
│-----------------------------│
│ Private Subnet              │
│  Database Server            │
│  No Public IP               │
│  No Internet Access         │
└──────────────────────────────┘
```
**Explanation**
* Public subnet = Internet Gateway route
* Private subnet = No IGW route
* Private subnet accessed internally only

3. **Firewall Traffic Control**

```
Incoming Traffic
      │
      ▼
  Firewall (NSG / Security List)
      │
 ┌────┴────┐
 ▼         ▼
Allow      Block
Port 22    Unknown
(SSH)      Traffic
      │
      ▼
OCI Instance
```
**Explanation**
* Firewalls control **WHO can talk**
* Least privilege principle
* Allow only required ports

4. **Internet Gateway vs NAT Gateway**

```
Internet
   │
┌──┴─────────────┐
│                │
▼                ▼
Internet GW     NAT GW
│                │
Public Subnet   Private Subnet
│                │
Public Server   Private Server
(Inbound+Out)   (Outbound only)
```
**Very Important**
* IGW → IN + OUT
* NAT → OUT only
* NAT = security for private instances

5. **Service Gateway Architecture**

```
Private Subnet
      │
      ▼
Service Gateway
      │
      ▼
OCI Object Storage
```
**Example**
* No Internet Gateway required
* Traffic stays on 
* Used for Object Storage, Autonomous DB

6. **DRG (Dynamic Routing Gateway)**

```
On‑Premises Data Center
          │
          ▼
         DRG
          │
          ▼
        OCI VCN
      ┌────┴────┐
      ▼         ▼
 App Server   Database Server
```

**Keywords**
* Hybrid cloud
* VPN / Fast Connect
* Private IP communication

7. **TCP Handshake Diagram**

```
Client               Server
  │ ---- SYN ------> │
  │ <--- SYN‑ACK --- │
  │ ---- ACK ------> │

Connection Established
```

**Key Points**
* Reliable
* Ordered
* Used by HTTPS, SSH

8. **UDP Communication Diagram**

```
Client               Server
  │ ---- Data -----> │
```

**Explanation**
* No handshake
* No acknowledgement
* Fast (DNS, streaming)

9. **OCI Security Layer Flow**

```
Internet
   │
Internet Gateway
   │
Route Table
   │
Security List / NSG
   │
OCI Instance
   │
Application
```
**Explanation**
* Route Table = where traffic goes
* NSG/Security List = whether traffic is allowed

10. **Simple OCI Architecture (High Availability)**

```
Internet
   │
Load Balancer
   │
┌───┴────────┐
▼            ▼
Web Server1  Web Server2
     │
     ▼
Database Server
(Private Subnet)
```
**It means**
* Load balancer improves availability
* Database in private subnet
* Web tier scales horizontally











































































