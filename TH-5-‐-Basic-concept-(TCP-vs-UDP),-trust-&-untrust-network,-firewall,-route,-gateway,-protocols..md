# Overview of OCI Networking

## TCP vs UDP

**TCP (Transmission Control Protocol)** and **UDP (User Datagram Protocol)** are the two main transport‑layer protocols used for data communication over IP networks. They differ mainly in reliability, speed, and use cases.

## TCP (Transmission Control Protocol)

* **Connection‑oriented**: A connection is established before data transfer (3‑way handshake).
* **Reliable**: Guarantees delivery, correct order, and error checking.
* **Flow & congestion control**: Adjusts transmission rate based on network conditions.
* **Slower than UDP** due to overhead.

### Common use cases

* Web browsing (HTTP/HTTPS)
* Email (SMTP, POP3, IMAP)
* File transfer (FTP, SFTP)
* Database connections

## UDP (User Datagram Protocol)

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











