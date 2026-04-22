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

## How to create Topic and Subscriptions

Step -1 Select burger menu

Step -2 Navigate to Developer Services and click on "Notifications"
<img width="959" height="450" alt="image" src="https://github.com/user-attachments/assets/bf0a5571-bf34-41ff-9972-74b8b8d34626" />

Step -3 Always create the "Topic" in root compartment because of below mentioned reasons
- Topic is used by multiple services or teams
- It’s for global / tenancy-wide notifications
<img width="956" height="482" alt="image" src="https://github.com/user-attachments/assets/b35e085b-bfd3-4dca-bb8e-053f3270a451" />
<img width="956" height="478" alt="image" src="https://github.com/user-attachments/assets/36e2f206-a5a2-4ec8-bd32-966b51f3525e" />

Step -4 To create the subscription, "click on subscription"
<img width="959" height="502" alt="image" src="https://github.com/user-attachments/assets/7d2b33d1-6078-4b86-8bef-91e79316ec09" />
<img width="953" height="500" alt="image" src="https://github.com/user-attachments/assets/0105b95d-bbad-4b88-a06e-94335d536b45" />

Step -5 In configure subscription, inside protocol select SMS from drop down and provide the valid email to get the notification
<img width="958" height="472" alt="image" src="https://github.com/user-attachments/assets/9b527349-3e16-4ae3-8d8d-e1245380ec15" />
<img width="764" height="422" alt="image" src="https://github.com/user-attachments/assets/5fc4ede1-4684-45bf-b655-f6d33e2f85fb" />
<img width="481" height="505" alt="image" src="https://github.com/user-attachments/assets/df169bc2-36b7-435c-acfd-fdad3ee603f0" />
<img width="947" height="476" alt="image" src="https://github.com/user-attachments/assets/ed258867-8f91-41d4-a055-2114c9dd5f52" />









