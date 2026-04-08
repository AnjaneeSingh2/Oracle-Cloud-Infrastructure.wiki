# IAM Policy
## What do we understand from the term IAM Policy?
_An IAM Policy is a statement of permissions. It defines the relationship between identities (users/groups) and resources, ensuring that only the right people have the right level of access._
### The Four Levels of IAM Policy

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
.xl63
	{border:.5pt solid windowtext;}
-->
</head>

<body link=blue vlink=purple>


Verb | Access Scope | Examples of   Allowed Actions | Notes
-- | -- | -- | --
inspect | View metadata only | List resources   (names, OCIDs, basic info) | Cannot see resource   contents or configurations. Useful for auditors.
read | View full details | Get resource   configurations, see contents of networking objects, read instance details | Does not allow   creation, update, or deletion.
use | Operate existing   resources | Start/stop instances,   attach volumes, connect to DBs, use load balancers | Cannot create or   delete resources. Grants operational usage rights.
manage | Full administrative   control | Create, update,   delete resources, manage configurations | Superset of all   verbs. Equivalent to full ownership rights.



</body>

</html>

## How to create a policy

Step 1- Click on burger menu

Step 2- Navigate to Identity & Security and select the option Policies
<img width="1888" height="807" alt="image" src="https://github.com/user-attachments/assets/b4e9fb7c-aa98-4ce0-8c7e-9d91a1c19d38" />

Step 3- Select the compartment inside which we want to create policy, after that click on create policy
<img width="1914" height="759" alt="image" src="https://github.com/user-attachments/assets/49d6fcb0-7a3d-4f3e-9ad1-f29a37dfb45b" />
<img width="1894" height="881" alt="image" src="https://github.com/user-attachments/assets/8bc7ee0c-d518-4f97-9b1a-bdadf7fdbc82" />
<img width="1909" height="727" alt="image" src="https://github.com/user-attachments/assets/a8cfe07e-34be-4511-8dc0-382f9e570afa" />

## Policy Syntax and Structure

```
Allow group <group-name> to <verb> <resource-type> in compartment <compartment-name> where <condition>
```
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


Element | Value in   Example | Meaning
-- | -- | --
Allow | Allow | Grants permission.
Subject | group   developers-group | The group receiving   access.
Verb | inspect | Lowest level of   access — can list resources but not view details or operate them.
Resource-type | instance-family | Applies to all   instance-related resources (instances, images, boot volumes, etc.).
Location | in compartment   amazon-compute-storage-compartment | Scope is limited to   this specific compartment.
Where | (not used here) | No fine-grained   filter applied.



</body>

</html>

## Policy Limitations

_OCI enforces a 500-statement limit per compartment to ensure IAM policies remain efficient and governable. To scale, design policies with compartment hierarchy, resource families, and filters rather than writing hundreds of granular rules._

### What the Limit Means
- Per Compartment: Each compartment can have a maximum of 500 individual policy statements attached to it.
- Policy Statement: A single line beginning with Allow (or Deny in some advanced cases) counts as one statement.
- Scope: The limit applies regardless of how many policy documents you create — OCI counts the total number of statements across all policies in that compartment.

### Why the Limit Exists
- Performance: Evaluating IAM permissions at runtime requires scanning policy statements. A cap prevents excessive evaluation overhead.
- Governance: Keeps policies concise and reduces risk of sprawling, unmanageable access rules.
- Scalability: Encourages use of compartments, groups, and resource families to structure access instead of writing hundreds of granular statements.




