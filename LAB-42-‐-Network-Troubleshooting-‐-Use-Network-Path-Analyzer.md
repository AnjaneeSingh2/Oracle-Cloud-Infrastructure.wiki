## 📌 Overview

**Oracle Cloud Infrastructure (OCI) Network Path Analyzer (NPA)** is a diagnostic tool that helps you **troubleshoot and validate network connectivity** by analyzing routing and security configurations—**without sending actual traffic** 🚫📡.

It simulates how traffic would flow between endpoints (OCI, on-premises, or internet) and identifies any **misconfigurations that could block connectivity** ❌.

## 🔑 Key Features of OCI Network Path Analyzer

⚙️ Configuration-Based Analysis

* Analyzes:
 * 🔀 Route Tables
 * 🔐 Security Lists
 * 🛡️ Network Security Groups (NSGs)
 * 🔒 Zero Trust Packet Routing (ZPR) policies
* Determines whether traffic is **allowed** ✅ or **denied** ❌

### **🚫 No Live Traffic Required**

* Uses **configuration snapshots** instead of real packets
* No impact on production traffic
* Safe for testing and validation

### 🌐 Supported Connectivity Scenarios

Network Path Analyzer supports analysis for:

* 🔁 **OCI ↔ OCI**
* 🏢 **OCI ↔ On-Premises**
* 🔄 **On-Premises ↔ OCI**
* 🌍 **OCI ↔ Internet**

**🔌 Protocol & Port Validation**

* Supports multiple protocols:
 * TCP
 * UDP
 * ICMP

* Allows
 * Custom port definitions
 * 🔄 Bidirectional testing
 * ➡️ Unidirectional traffic simulation

### 🧭 Visibility into Network Hops

* Shows the **complete hop-by-hop path traffic** would take
* Highlights:
 * Routing decisions 🔀
 * Security rule evaluations 🔐
 * Allowed/blocked points ✅❌

## Network Visualizer 🆚 Path Analyzer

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


Feature | 🌐 Network Visualizer | 🔍 Path Analyzer
-- | -- | --
Purpose | Topology visualization | Connectivity validation
Traffic Simulation | ❌ No | ✅ Yes
Packet-Level Analysis | ❌ No | ✅ Simulated
Best For | Architecture view | Troubleshooting
Output | Graphical topology | Path + decision flow



</body>

</html>

## 🪜 When to Use Path Analyzer

Use Network Path Analyzer when:

* ❌ Connectivity is failing but cause is unclear
* 🔍 Need to verify if traffic is allowed
* 🔐 Debugging security rule issues
* 🔀 Validating route configurations
* 🌐 Testing OCI ↔ On-Prem / Internet paths
<img width="829" height="181" alt="image" src="https://github.com/user-attachments/assets/1d6d8ddd-6a3f-4494-804c-4a8e52588200" />

## 🪜 Steps to Use Network Path Analyzer 

Step 1- Navigate to Network Path Analyzer via Networking → Network Command Center → Network Path Analyzer

<img width="958" height="448" alt="image" src="https://github.com/user-attachments/assets/0e8a7afd-94ce-425e-80e6-1d1ca607e819" />

Step 2- Set up Network Path Analyzer policies and select Root Compartment before Setup the policy for Path Analyzer

<img width="759" height="398" alt="image" src="https://github.com/user-attachments/assets/95084968-8c19-4d91-846d-f7954d047757" />
<img width="948" height="476" alt="image" src="https://github.com/user-attachments/assets/d6f9786b-ed0f-4748-a714-4efe8a7e4b71" />
<img width="953" height="476" alt="image" src="https://github.com/user-attachments/assets/d999b78d-3e77-45f0-9021-744a6c9853d5" />

Step 3- Click on Create Path Analysis

<img width="721" height="188" alt="image" src="https://github.com/user-attachments/assets/1cfaeb15-f5c3-4ac7-b0dd-fd7264db9dd8" />
<img width="953" height="423" alt="image" src="https://github.com/user-attachments/assets/80f57d6b-5330-4dfc-95bf-674eee3ee80e" />

Step 4- Give Source Ip (jump-server) private IP

<img width="700" height="380" alt="image" src="https://github.com/user-attachments/assets/62994511-df41-4712-aa5b-38cb951e32c2" />

Step 5- Give Destination IP (app-server) Private IP

<img width="763" height="386" alt="image" src="https://github.com/user-attachments/assets/8e1895a2-090c-4896-be27-609bc8f8fcd1" />

Step 6 - Select the option bi-directional and then run the analysis.

<img width="927" height="295" alt="image" src="https://github.com/user-attachments/assets/fa78875d-1dc4-4071-b2e2-713c61b627b1" />
<img width="906" height="442" alt="image" src="https://github.com/user-attachments/assets/df6dafbd-3dd6-4fd3-909c-9851fa6a0682" />
<img width="922" height="281" alt="image" src="https://github.com/user-attachments/assets/ab4f1926-a7f0-4ada-aee7-8570b0d08204" />
<img width="948" height="238" alt="image" src="https://github.com/user-attachments/assets/4d016d8e-3ff8-4cea-8e09-626fca782ba4" />
<img width="932" height="275" alt="image" src="https://github.com/user-attachments/assets/223f8794-b0a7-490b-9df0-9da89ca9c6ac" />



