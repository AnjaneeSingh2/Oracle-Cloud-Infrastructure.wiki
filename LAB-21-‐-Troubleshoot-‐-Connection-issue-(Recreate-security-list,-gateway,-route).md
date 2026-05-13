## To Troubleshoot firewall issue

Step 1- Navigate to Networking and select the option Virtual Cloud Networks

<img width="959" height="449" alt="image" src="https://github.com/user-attachments/assets/8f9c2d33-db18-4663-906b-a8013fd0c47e" />

Step 2- Navigate to the compartment where our network is created

<img width="959" height="428" alt="image" src="https://github.com/user-attachments/assets/d2a89fe3-fe21-42ea-aa1e-c110e3c62723" />

Step 3- Under Amazon-Network go to subnet tab and click on [public subnet-Amazon-Network], as our instance is hosted on it.

<img width="959" height="461" alt="image" src="https://github.com/user-attachments/assets/d91e573c-e877-4052-b88e-eb8a5c7c0727" />

Step 4- Inside public subnet-Amazon-Network go to security tab which is equivalent to firewall and select the option [Default Security List for Amazon-Network]

<img width="953" height="468" alt="image" src="https://github.com/user-attachments/assets/3ba896b2-ad0e-46ee-a214-6b5e64124dd4" />

Step 5- Under Default Security List for Amazon-Network select the tab security rules

<img width="956" height="483" alt="image" src="https://github.com/user-attachments/assets/758ce825-a37e-4dbe-aa5a-57d37f2fe1f5" />
<img width="915" height="236" alt="image" src="https://github.com/user-attachments/assets/85664aff-a7bd-4ebd-add4-6400e20d6ef3" />

✅ **Ingress Rules (Incoming Traffic)**

* Control **incoming traffic** to a network/resource.
* Define **what traffic is allowed** into the network.
* Typically **more restrictive** because they protect your system.

✅ **Egress Rules (Outgoing Traffic)**

* Control **outgoing traffic** from a network/resource.
* Define **what traffic is allowed** out of the network.
* Often more **permissive by default**, but **not inherently lenient**—this depends on configuration and security policies.

Step 6- To form a connectivity via putty this rule is mandatory 

<img width="900" height="291" alt="image" src="https://github.com/user-attachments/assets/db0db29f-8678-498e-8c7c-4fad0b18212e" />

Step 7- As we can see "TCP traffic for ports: 22 SSH Remote Login Protocol" rule is there hence we can login.

<img width="804" height="518" alt="image" src="https://github.com/user-attachments/assets/d23b1b33-6e99-43d3-8058-2aff98c8a114" />

Step 8- What if we delete the rule "TCP traffic for ports: 22 SSH Remote Login Protocol" ?

<img width="909" height="337" alt="image" src="https://github.com/user-attachments/assets/56c60313-8ce9-4946-87d3-93492838b67e" />

We'll not be able to login

<img width="803" height="512" alt="image" src="https://github.com/user-attachments/assets/2ff359c1-b60c-4756-8de6-2f82b2cc6183" />

Step 9- To fix the issue lets add back the rule "TCP traffic for ports: 22 SSH Remote Login Protocol"

<img width="943" height="427" alt="image" src="https://github.com/user-attachments/assets/d42bb4b5-a511-4418-b8de-420ce1ae62b2" />

Now, let's try to login again

<img width="809" height="517" alt="image" src="https://github.com/user-attachments/assets/1893c287-cb3a-4bfe-a344-5033ffe68f50" />

## 🔧 Troubleshooting Routes and Gateways

Step 1- Inside public subnet-Amazon-Network, we'll see the route table

<img width="677" height="427" alt="image" src="https://github.com/user-attachments/assets/2b1e2694-89bb-4119-9adc-f2ef8bcc50e5" />
<img width="917" height="427" alt="image" src="https://github.com/user-attachments/assets/74728c0d-2e62-4eb5-9e10-bd3371a391cd" />

If we delete the route rule, we'll not be able to connect to internet

<img width="896" height="256" alt="image" src="https://github.com/user-attachments/assets/9b50741f-07c9-436d-b41b-213ac662fa06" />
<img width="811" height="518" alt="image" src="https://github.com/user-attachments/assets/67a9cff1-d75f-4f0c-8cf1-451115bc6a6b" />

Step 2- Navigate to Amazon-Network and select the gateway tab

<img width="958" height="384" alt="image" src="https://github.com/user-attachments/assets/a707a3d4-30af-42d9-a414-205372b7fd10" />

lets terminate the internet gateway

<img width="450" height="166" alt="image" src="https://github.com/user-attachments/assets/641b698e-f62d-4d52-b22e-f7411b19330e" />

Now, we cannot login to putty

<img width="803" height="512" alt="image" src="https://github.com/user-attachments/assets/2ff359c1-b60c-4756-8de6-2f82b2cc6183" />

Step 3- Let's create the route table back

<img width="901" height="415" alt="image" src="https://github.com/user-attachments/assets/803de87b-fbee-470b-afd5-c08d4c5ea824" />
<img width="943" height="466" alt="image" src="https://github.com/user-attachments/assets/407d297a-8ea2-4e53-8d51-41f1802f50ab" />

As there is no gateway, we can't create route table.

Step 4- As we know to land traffic, we need internet gateway, so let's create it

<img width="911" height="266" alt="image" src="https://github.com/user-attachments/assets/b68c9867-d747-4db4-96e1-5228382349fb" />
<img width="938" height="443" alt="image" src="https://github.com/user-attachments/assets/0630d962-2ac1-4a61-b5df-f5c731b9840b" />

Step 5- As we have internet gateway, let's create route

<img width="761" height="395" alt="image" src="https://github.com/user-attachments/assets/deec4ca4-35e2-4187-a136-84109a6ff23a" />
<img width="958" height="472" alt="image" src="https://github.com/user-attachments/assets/2c0cdfe0-dae4-4d23-b84b-d3298b248214" />
<img width="940" height="414" alt="image" src="https://github.com/user-attachments/assets/d76fba76-62b4-4252-b51f-c8c1e4f37f79" />

Step 6- Now let's try to reconnect via putty

<img width="804" height="518" alt="image" src="https://github.com/user-attachments/assets/d23b1b33-6e99-43d3-8058-2aff98c8a114" />

### ✅ Static vs Dynamic Routes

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


Aspect | Static Routes ✅ | Dynamic Routes ✅
-- | -- | --
Configuration | Simple to configure manually | Automatically configured using protocols
Maintenance | ❌ Requires manual updates | ✅ Updates automatically when network changes
Scalability | ❌ Not suitable for large networks | ✅ Highly scalable for large networks
Performance | ✅ No extra CPU or bandwidth usage | ❌ Uses CPU, memory, and bandwidth
Reliability | ❌ No automatic failover | ✅ Automatically reroutes if a path fails
Control | ✅ Full control over routes | ❌ Less direct control (decision depends on protocol)
Complexity | ✅ Easy to understand | ❌ More complex to set up and manage
Use Case | Small, stable networks | Large, dynamic networks



</body>

</html>

🔑 Quick Takeaway

* **Static route**s → Simple, controlled, but not flexible
* **Dynamic routes** → Smart, scalable, but complex



