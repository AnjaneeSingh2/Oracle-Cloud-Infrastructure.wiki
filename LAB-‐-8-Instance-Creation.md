## ☁️ Definition of a Cloud Instance
_A cloud instance is a virtual server running on a cloud provider’s infrastructure with its own CPU, memory (RAM), storage, and operating system, which can be created, managed, and deleted on demand._
## ⚖️ Instance vs Physical Server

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


Feature | Cloud Instance | Physical Server
-- | -- | --
Definition | A virtual server created in the cloud | A real, dedicated hardware machine
Location | Runs on cloud provider’s data center | Runs on on‑premises or owned data center
Hardware Ownership | Owned and managed by cloud provider | Owned and managed by the organization
Setup Time | Created in minutes | Takes days or weeks
Scalability | Easily scalable (upsize/downsize anytime) | Limited, requires hardware upgrades
Cost Model | Pay‑as‑you‑go | High upfront capital cost
Maintenance | Managed by cloud provider | Managed by organization
Availability | High availability with backups and redundancy | Depends on local setup
Flexibility | Very flexible and customizable | Less flexible
Failure Recovery | Easy to restore or recreate | Recovery can take a long time



</body>

</html>

## 🚀 Steps to Create an Instance
Step 1- Navigate to Burger Menu, select the Compute option, and then click on Instances.
<img width="956" height="419" alt="image" src="https://github.com/user-attachments/assets/1d147ed6-c6ab-4cf0-9c52-e05adb36c7e3" />

Step 2- Click on create instance → parent compartment should be "**Hub_Compute_and_Storage_Compartment**"
<img width="956" height="443" alt="image" src="https://github.com/user-attachments/assets/87e09d86-337c-4de8-babc-61ea35c3499b" />
<img width="959" height="317" alt="image" src="https://github.com/user-attachments/assets/f46a40d3-16ac-44c5-973b-beaab941de5c" />
<img width="959" height="304" alt="image" src="https://github.com/user-attachments/assets/7a75c266-72b0-47d7-a83a-3930371510e7" />

Step 3- In the Image section, click Change Image. Select Oracle Linux as the image (it is free in OCI; if there is any specific OS requirement, select the desired image from the list). 

<img width="957" height="431" alt="image" src="https://github.com/user-attachments/assets/25ed6c55-59f5-4d32-b335-091ac8e303ee" />
<img width="956" height="428" alt="image" src="https://github.com/user-attachments/assets/e7675979-0104-4ac0-a588-4f95e661c482" />

Step -4 Click on Change Shape, then select Virtual Machine. Choose the required Shape Series based on your workload. Click on the shape name to customize the configuration by selecting the appropriate number of OCPUs and Memory as per your requirement. Once the desired configuration is selected, click on Select Shape to proceed.
<img width="956" height="419" alt="image" src="https://github.com/user-attachments/assets/c11b7922-3d3a-4384-a320-ae626c8126f6" />






















