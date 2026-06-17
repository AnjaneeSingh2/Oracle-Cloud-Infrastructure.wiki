## Key Concept

In **OCI**, a subnet is **either**:

* **Availability Domain (AD)–specific**, or
* **Regional**

👉 We cannot directly convert or move an existing subnet from AD‑specific to regional (or vice‑versa).

> Migration always means:

> Create a new subnet → move workloads → decommission old subnet

### AD-Specific vs Regional Subnets (Quick Comparison)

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


Feature | AD-Specific Subnet | Regional Subnet
-- | -- | --
Scope | One Availability Domain | All ADs in the region
HA Design | Limited | High availability
Required for | Older architectures | Modern OCI best practice
Load Balancer | AD-bound | Regional LB
Migration | ❌ No in-place | ✅ New subnet only



</body>

</html>

✅ Oracle strongly recommends Regional Subnets for new designs.

## Common Migration Scenarios
### Scenario A: AD-Specific → Regional Subnet 

Used when modernizing for:

* High availability
* Regional Load Balancers
* Auto Scaling

### Scenario B: Regional → AD-Specific

Rare; usually only for legacy or specialized workloads.

## High-Level Migration Approach (Safe & Recommended)

Step 1 - Create a New Regional Subnet

* Same VCN
* Non-overlapping CIDR
* Same route tables, security lists / NSGs (or improved ones)

Examples:

```

Old AD subnet: 10.0.1.0/24 (AD-1)
New Regional subnet: 10.0.10.0/24 (Regional)
```

Step 2 - Prepare Networking Parity

Ensure the new subnet has:
* ✅ Route tables (IGW/NAT/DRG as needed)
* ✅ NSGs / Security Lists
* ✅ DHCP options (DNS, domain)

Step 3 - Migrate Workloads (Method Depends on Resource Type)

Compute Instances:

Options:

1. Create new instance in regional subnet (recommended)
2. Use custom image or boot volume
3. Reassign private IP after recreation (if required)

⚠️ **You cannot change subnet of a running instance.**

### Common Pitfalls to Avoid

❌ Overlapping CIDR blocks

❌ Forgetting route tables or NSGs

❌ Hardcoded IPs in applications

❌ Assuming subnet can be edited in-place

### Quick Decision Guide

Do you need multi-AD HA or regional LB?

✅ Yes → Migrate to regional subnet

❌ No → AD subnet may still work (not recommended long-term)











