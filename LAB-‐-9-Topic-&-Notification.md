## 📌 What is a Topic?
- _Topic: A logical resource in OCI’s Notifications service._
- _Purpose: Enables publish-subscribe messaging — applications or services publish events to a topic, and subscribers automatically receive notifications._
- _Use Cases:_

  _Alerting admins via email/SMS when resources change._

  _Triggering functions or workflows when events occur._

  _Broadcasting messages to multiple endpoints simultaneously._

## 🔑 Key Characteristics
- Publish-subscribe model → One-to-many communication.
- Subscribers → Can be email addresses, SMS numbers, HTTPS endpoints, or OCI Functions.
- Integration → Works with services like Monitoring, Events, and Functions.
- Scalability → Handles large volumes of messages across distributed systems.
- Security → Access controlled via IAM policies.

### 📊 Example Workflow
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
-->
</head>

<body link=blue vlink=purple>


Step | Action | OCI Service Involved
-- | -- | --
Create Topic | Admin defines a topic in Notifications. | OCI Notifications
Add Subscribers | Register email, SMS, or function endpoints. | Notifications
Publish Message | Application or service sends event data. | Monitoring / Events
Deliver Notification | Subscribers receive the message. | Email, SMS, Functions



</body>

</html>

## How to create Topic




