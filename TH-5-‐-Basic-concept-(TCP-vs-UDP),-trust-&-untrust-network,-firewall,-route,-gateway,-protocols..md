# Overview of OCI Networking

## Trust and Untrust Network

A **Trusted Network** and an **Untrusted Network** represent different security zones based on the level of control, verification, and risk associated with the traffic and devices within them. Understanding this distinction is fundamental to network and cloud security.

### Trusted Network

A **Trusted Network** is an internal or secured network where users, devices, and traffic are known and controlled.

Characteristics
* Managed and monitored by the organization
* Strong access controls (authentication, authorization)
* Lower risk of malicious activity
* Usually located behind firewalls

Examples
* Corporate internal network
* Private subnets in cloud environments (OCI VCN private subnets)
* Data center LANs
* Employee VPN networks

### Untrusted Network

An **Untrusted Network** is any network that is external, public, or not controlled by the organization.

Characteristics
* Open or public access
* Higher risk of cyber threats
* No assumption of user or device identity
* Requires strict security controls before allowing access

Examples
* The Internet
* Public Wi‑Fi (cafes, airports)
* External partner networks
* Public cloud endpoints

### Key Differences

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

## TCP vs UDP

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

### Key Differences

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











