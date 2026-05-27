## What do you mean by Tags in OCI

**Tags in OCI** are metadata labels applied to cloud resources such as virtual machines, databases, storage buckets, and networks. Each tag consists of **a tag namespace, a key, and a value,** allowing you to group and classify resources according to your organization's needs.

* **Tag Namespace**: A container for a set of tags ensuring name uniqueness across OCI. For example, Operations or Finance.
* **Tag Key**: The attribute name you want to assign to a resource, like Environment or Project.
* **Tag Value**: The specific value associated with the key, such as Production,Staging,Dev and Test.

## Types of Tags in OCI

* **Free-form Tags**: Simple key-value pairs without strict governance, used for flexible labeling.
* **Defined Tags**: Predefined key-value pairs within a tag namespace, often enforced by policies or standards to maintain consistency across your organization.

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


Feature | Free-Form Tags | Defined Tags
-- | -- | --
Creation | Any user can create | Admins define namespaces, keys, and allowed values
Flexibility | High, no restrictions | Restricted to pre-approved keys and values
Consistency | Potentially inconsistent | Enforced consistency across tenancy
Use Case | Quick, ad hoc labeling | Cost tracking, compliance, governance
Governance | Minimal | High, centralized control



</body>

</html>

## Best Practices

* Use **defined tags** for structured reporting, billing, and governance.
* Apply **free-form tags** for ad hoc or temporary categorization needs.
* Consistently use naming conventions for tag keys and values to avoid duplication and confusion.
* Integrate tags with identity policies for fine-grained access control.
By effectively using tags, OCI users can streamline resource management, control costs, and maintain governance over their cloud environment.

## Purpose and Benefits of Tags

* **Resource Organization**: Tags allow you to categorize resources according to business units, projects, cost centers, or environment types, making it easier to locate and manage resources.
* **Cost Management**: By tagging resources with project or department identifiers, OCI can generate cost reports and usage tracking for specific tags, which helps in budgeting and chargebacks.
* **Access Control**: Tags can be integrated with OCI IAM (Identity and Access Management) policies to restrict access or perform actions on only those resources that have specific tags.
* **Automation and Governance**: Tags facilitate automation scripts, resource orchestration, and compliance checks by enabling tools to identify resources based on their tags.

## Steps to Tag Namespaces

Step 1- Navigate to Governance & Administration and select the option [Tag Namespaces]

<img width="953" height="504" alt="image" src="https://github.com/user-attachments/assets/091a8f09-b995-410f-9316-1eee7513b0d5" />

Step 2- Select the option **Create Tag Namespace**
We'll create the tags in root level as it's the highest level of services and from here we can assign tags to any child compartments.

<img width="955" height="479" alt="image" src="https://github.com/user-attachments/assets/f1f9e4b6-cb0a-4324-aafd-007b2e10771c" />

Step 3- Fill in details and select the option create

* Name:
* Description:

* Compartment:
   * Usually root compartment (tenancy)
   * Best practice: create namespaces at tenancy level

The name of the tag namespace is almost equivalent to name of the organization
<img width="958" height="478" alt="image" src="https://github.com/user-attachments/assets/f8c05d16-4ef9-47af-bde1-a0be0ceb9d3d" />
<img width="959" height="484" alt="image" src="https://github.com/user-attachments/assets/d37e1690-7b04-4d74-968a-27cd36590c49" />

### Difference Between Tag Namespace and Tags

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


Feature | Tag Namespace | Tag
-- | -- | --
What it is | Container for tags | Label applied to resource
Purpose | Organize tags | Identify/describe resources
Level | Created at tenancy | Created inside namespace
Usage | Not applied directly | Applied to resources
Analogy | Folder | File inside folder



</body>

</html>

🔸 Example:
```
Namespace: Environment
   ├── Tag Key: Env
   │       Value: Prod / Dev / Test
   ├── Tag Key: Owner
           Value: Anjanee
```

## Steps to Create Tags

Step 1- Go inside the Tag Namespace and select the option create Tag Key Definition

<img width="957" height="482" alt="image" src="https://github.com/user-attachments/assets/1e014891-c587-4cd1-bab9-2530c4efda9e" />

Step 2- Fill the required details:

* Name (Tag Key)
* Description
    *Enable the cost tracking option

**Tag Value Type**

🔹 1. **Static Value**

✅ Definition:
A **Static Value** means the tag has a **fixed value**, which is **automatically assigned** and **cannot be changed by users**.

🔸 Key Points:

* Value is **predefined and locked**
* Users **don’t enter anything**
* Ensures **strict standardization**
* Useful for **governance and automation**

🔹 2. **A List of Values** 

✅ Definition:
A **List of Values** allows users to **select one value from a predefined list.**

🔸 Key Points:

* Controlled but flexible
* Users choose from **allowed options only**
* Prevents typos & inconsistencies
* Most commonly used option

📊 Static vs List of Values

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


Feature | Static Value | List of Values
-- | -- | --
User Input Required | ❌ No | ✅ Yes (choose from list)
Flexibility | ❌ Fixed | ✅ Controlled flexibility
Standardization | ✅ Very high | ✅ High
Best For | Fixed attributes | Categorization fields



</body>

</html>

🧠 Simple Analogy
```
Static Value → Like a stamp

|
| Always same value
|

List of Values → Like a dropdown menu

|
| Pick one option
|
```
✅ Which One Should You Use?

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


Scenario | Recommended Type
-- | --
You want strict control | Static Value
You want controlled flexibility | List of Values
Cost tracking | List of Values
Automation flags | Static Value



</body>

</html>

<img width="956" height="485" alt="image" src="https://github.com/user-attachments/assets/90bb9926-8c49-4ed7-ae19-498bcc7599ef" />

Step 3- Let's create one more tag

<img width="956" height="478" alt="image" src="https://github.com/user-attachments/assets/c79f01da-7668-457e-9458-f7402a04313a" />

Step 4- Now let's try to attach tag to our services

<img width="865" height="185" alt="image" src="https://github.com/user-attachments/assets/fb23c027-b751-4d37-9c16-ea8432c8f363" />
<img width="862" height="277" alt="image" src="https://github.com/user-attachments/assets/b1b5b6d8-1f38-42c2-96b9-acba30d00740" />






























