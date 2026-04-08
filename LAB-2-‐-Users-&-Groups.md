# Users & Groups
## Define Users & Groups
_Users represent individual identities (people or services) that need access to resources, while Groups are collections of users used to simplify permission management. Together, they form the foundation of OCI’s Identity and Access Management (IAM) system._

## Key Differences Between Users & Groups
<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 12">
<link id=Main-File rel=Main-File
href="file:///C:\Users\LENOVO\AppData\Local\Temp\msohtmlclip1\01\clip.htm">
<link rel=File-List
href="file:///C:\Users\LENOVO\AppData\Local\Temp\msohtmlclip1\01\clip_filelist.xml">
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
	font-family:Calibri, sans-serif;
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
.xl65
	{border:.5pt solid windowtext;}
-->
</head>

<meta charset=utf-8>

<body link=blue vlink=purple>


Feature | Users | Groups
-- | -- | --
Represents | Individual identity   (person/service) | Collection of users
Lifecycle | Created, activated,   deactivated, deleted | Exists as long as   needed
Permissions | Assigned directly   (rare) | Assigned via policies   (recommended)
Best Use Case | Unique credentials   & identity | Simplified access   control for many users



</body>

</html>

## Steps to create users and groups

Step 1- Select burger menu
<img width="1909" height="826" alt="image" src="https://github.com/user-attachments/assets/90edef62-df65-48d3-ad3f-94905bc02866" />

Step 2- Navigate to Identity & Security and select the option Domain.
<img width="1899" height="830" alt="image" src="https://github.com/user-attachments/assets/5c62e34a-8db1-4c95-a9be-2aac29df07f3" />

Step 3- Switch to root compartment, once we switch to root compartment we'll get the option Default Domain
<img width="1895" height="577" alt="image" src="https://github.com/user-attachments/assets/d62a11e9-4f8f-493e-9dbf-a305eb888c8e" />

Step 4- Click on Default Domain under that go to User management, there we'll get the option to create user
<img width="1891" height="806" alt="image" src="https://github.com/user-attachments/assets/563adc2c-8376-4f8c-9346-8eb332c6757a" />

Step 5- To create user provide the following details:
- Name: A unique identifier for the user (cannot be changed later).
- Description: Optional, can be updated later.
- Email: Optional, used for notifications and password resets.
After that click on create 
<img width="1895" height="879" alt="image" src="https://github.com/user-attachments/assets/8bf16e21-642b-46cc-ae1d-ff2b6a63bc74" />
<img width="1906" height="877" alt="image" src="https://github.com/user-attachments/assets/f2dcc81f-5d09-428d-8a8c-812ba7b6c1c1" />

Step 6- Scroll down under User management we'll get an option to create group
<img width="1909" height="883" alt="image" src="https://github.com/user-attachments/assets/b5984dd0-f2a9-4438-a157-2ce58f2594a4" />

Step 6- To create group fill in the required details:
- Name: A unique identifier (cannot be changed later).
- Description: A short explanation of the group’s purpose (e.g., Group of developers managing compute and storage resources).
- Below that we can also select the list of users we want to add in a newly created group.
<img width="1915" height="886" alt="image" src="https://github.com/user-attachments/assets/28cb7471-14c6-4ef1-94f9-bde46c7bdef6" />
<img width="1550" height="540" alt="image" src="https://github.com/user-attachments/assets/fbd2f248-b878-423e-a03a-af893c1af79e" />

Step 7- If we have a existing group, then we have to go to the User management and inside that go to user and click on option group, there we can get a option Assign user to group
<img width="1898" height="885" alt="image" src="https://github.com/user-attachments/assets/aec47701-69d8-460c-aae2-942665310450" />
<img width="1899" height="772" alt="image" src="https://github.com/user-attachments/assets/39b33b0d-1a41-4dbf-b444-663b1201dba0" />
<img width="1895" height="884" alt="image" src="https://github.com/user-attachments/assets/e1893970-8b36-43d8-8f7a-8aa7f743d10f" />






