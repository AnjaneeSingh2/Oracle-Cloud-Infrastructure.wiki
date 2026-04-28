## 📦 What is Block Volume?
* _**Block Volume** → A network-based storage service in OCI that provides persistent, durable, and scalable storage for compute instances._
* _**Use Cases** → Databases, application data, logs, and high-performance workloads._
* _**Persistence**→ Data remains available even if the compute instance is deleted._
* _**Flexibility** → Volumes can be detached and reattached to different instances without data loss._

<img width="783" height="447" alt="image" src="https://github.com/user-attachments/assets/73fabc7a-b256-4a8e-9a50-9dbbe523422e" />

## ✨ Storage hierarchy
<img width="761" height="177" alt="image" src="https://github.com/user-attachments/assets/69c9d46e-fe93-4fcc-b51b-af17e1045543" />

🧩 **Flow Breakdown**
1. **Raw Disk** → Physical device like ``/dev/sda`` or ``/dev/nvme0n1``
2. **Physical Volume (PV)** → Disk initialized with ``pvcreate``
3. **Volume Group (VG)** → Pool of storage created with ``vgcreate``
4. **Logical Volume (LV)** → Virtual partition carved out using ``lvcreate``
5. **Filesystem** → Formatted with Ext4, XFS, or another FS type
6. **Mount Point** → Directory where the filesystem is mounted (e.g., ``/data``)

**_``This hierarchy — Raw Disk → PV → VG → LV → Filesystem → Mount Point — enables flexible resizing, snapshotting, and efficient storage management.``_**

## 💾 Steps to create block volume with Backup via console

Step 1- Navigate to the Burger Menu, select Storage, then go to Block Volumes.

<img width="1885" height="790" alt="image" src="https://github.com/user-attachments/assets/ddd6b159-500d-4890-9fe0-6a2ea09de50c" />

Step 2- Click on Create Block Volume and fill in all the required fields to create a block volume:
* Enter the **Block Volume name**
* Select the **Compartment**
* Select the **Availability Domain** (AD must be the same as the instance)
* Enter the **Volume Size**

<img width="1892" height="801" alt="image" src="https://github.com/user-attachments/assets/b2fb249f-e8bb-4315-816b-c53601d6ab6d" />
<img width="1555" height="620" alt="image" src="https://github.com/user-attachments/assets/1b6ea145-14be-416c-a266-295f8cf40619" />

Step 3- Select backup policy as gold

<img width="1724" height="612" alt="image" src="https://github.com/user-attachments/assets/06ee2d3c-20fb-4578-b079-dfdb0464255f" />

Step 4- select volume encryption and click on create block volume

<img width="1878" height="625" alt="image" src="https://github.com/user-attachments/assets/82336a61-750b-4636-8809-a673d7e9f386" />
<img width="1609" height="819" alt="image" src="https://github.com/user-attachments/assets/30d6c09c-6a61-4e48-b750-056a8d73a3a5" />
<img width="1618" height="741" alt="image" src="https://github.com/user-attachments/assets/01514df5-f130-4f71-9f7b-8e0d60fa5d83" />

Step 5- Once the block volume is created, go to the Block Volume details page. On the right side, click Attached Instances, then click Attach to Instance.

<img width="1887" height="798" alt="image" src="https://github.com/user-attachments/assets/21ecd546-2d73-425a-a3bf-d432edfc5cec" />

Step 6- Select the Attachment Type as iSCSI and the Access Type as Read/Write.

<img width="1478" height="675" alt="image" src="https://github.com/user-attachments/assets/60fb9c18-99d1-49e9-82bf-894f98b1fad3" />

Step 7- Select the instance from the specific compartment where you want to attach the block volume.Then, click Attach.
<img width="1641" height="731" alt="image" src="https://github.com/user-attachments/assets/a1ce0da3-7ec8-472e-b7a6-80fdd80a10f9" />
<img width="1611" height="833" alt="image" src="https://github.com/user-attachments/assets/199095d3-049f-4e92-9016-677d169e1afb" />

## ⚡ Block Volume Attachment via PuTTY

<img width="832" height="622" alt="image" src="https://github.com/user-attachments/assets/1f0ac7e4-a3c4-439e-8c7f-da91aee803a2" />

Step 1- Run the lsblk command to verify the existing volumes on the server.
```
lsblk
```
<img width="811" height="521" alt="image" src="https://github.com/user-attachments/assets/c0b37b00-0dd4-42c8-8345-e2419e826c12" />

Step 2- To attach a new volume, open the specific attached Block Volume (BV) in the OCI Console.Click on the three‑dot menu and select iSCSI Commands & Information.

<img width="1891" height="770" alt="image" src="https://github.com/user-attachments/assets/d8ec25d8-05a2-4235-aaf5-a7273b080823" />

Step 3- Copy the Attach Command and execute it on the server.

<img width="1497" height="788" alt="image" src="https://github.com/user-attachments/assets/b26a5446-9b1e-4dea-abad-cbb502c168da" />
<img width="1601" height="146" alt="image" src="https://github.com/user-attachments/assets/9c900899-8a71-4815-a63a-0c57f5a93538" />

Step 4- After completing this step, run the lsblk command again to verify that the new volume is created.
```
lsblk
```
<img width="811" height="516" alt="image" src="https://github.com/user-attachments/assets/d8913350-82e5-4cfc-adc6-5d433d0f7b0f" />

_**Run the df -h command to verify whether the volume is visible.**_
```
df -h
```

## 💽 Mounting Block Volumes on the Server

Step 1- To Create a New Partition and Format the Disk

**Run fdisk /dev/sdb command , and type m for help**

**Type n to create a new partition, select the default options, and type w to save the changes.**

**and run the lsblk command to verify if new partition is added**

```
fdisk /dev/sdb
```
```
lsblk
```
<img width="898" height="749" alt="image" src="https://github.com/user-attachments/assets/e48379e7-2357-422b-9e79-f5446a320dc2" />

Step 2- To Create a Physical Volume
```
pvcreate /dev/sdb1
```

<img width="585" height="62" alt="image" src="https://github.com/user-attachments/assets/e6ce65d7-1047-4d2f-af82-b902cb28becc" />

**To display the physical volume created**
```
pvdisplay /dev/sdb1
```
<img width="691" height="263" alt="image" src="https://github.com/user-attachments/assets/335c04ff-03c8-4f3b-bcbc-58506ac239bf" />

Step 3- To create a Volume Group
```
vgcreate vg_u01 /dev/sdb1
```
<img width="604" height="85" alt="image" src="https://github.com/user-attachments/assets/0e6b7a70-8bdb-4807-8334-b5de3acaa580" />

**Run “vgdisplay vg_u01” to display the volume group created and to see the Number of Physical Extent**
```
vgdisplay vg_u01
```
<img width="744" height="473" alt="image" src="https://github.com/user-attachments/assets/687fc3a9-f281-4091-a4a7-fc5c03df823c" />

``The number 12799 represents the extent size in the volume group vg_u01. Each extent is typically 4MB, so this would create a logical volume of approximately 51.2GB (12799 extents * 4MB per extent).``

Step 4- To create a logical volume and map it to our volume group
```
lvcreate -l 12799 -n lv_u01 vg_u01
```
<img width="787" height="300" alt="image" src="https://github.com/user-attachments/assets/febf1103-c69e-4011-a000-a4dbc4c7ca26" />

**To verify if Logical volume is created inside our volume group.**
```
ls -l /dev/mapper/vg_u01-lv_u01
```
<img width="808" height="51" alt="image" src="https://github.com/user-attachments/assets/1c06207d-1ee5-40f7-87fc-353e4856a888" />

Step -5 To Format the logical volume using a file system

``` 
mkfs.ext4 /dev/mapper/vg_u01-lv_u01 
```
<img width="853" height="281" alt="image" src="https://github.com/user-attachments/assets/1a00c381-1955-47d9-bce8-5e284ee092ae" />

**Create a Directory and mount the logical volume “mkdir /u01” and mount ext4 file system**

```
mkdir /u01
```
<img width="486" height="32" alt="image" src="https://github.com/user-attachments/assets/d9c551d1-5a66-4b7b-98c7-f0cd44ea9296" />
<img width="728" height="514" alt="image" src="https://github.com/user-attachments/assets/fed11976-f9e3-41ee-95cd-8fa5b799f2b7" />

```
mount -t ext4 /dev/mapper/vg_u01-lv_u01 /u01
```
<img width="803" height="330" alt="image" src="https://github.com/user-attachments/assets/97274e71-375e-45b7-8d9c-96f925851fa2" />
<img width="732" height="258" alt="image" src="https://github.com/user-attachments/assets/576b1156-760d-42ee-9f4e-ceec2e84851f" />

Step 6- To mount this volume permanently in /etc/fstab or else after server reboot this volume will be removed.

```
vi /etc/fstab
```
**add in last line of fstab file “/dev/mapper/vg_u01-lv_u01 /u01 ext4 defaults,_netdev,nofail 0 2”**
```
/dev/mapper/vg_u01-lv_u01  /u01  ext4  defaults,_netdev,nofail 0 2
```
<img width="948" height="682" alt="image" src="https://github.com/user-attachments/assets/b2435cea-cde4-4333-b583-dc914b6ae833" />

**run mount –a command**
```
mount -a
```
<img width="442" height="45" alt="image" src="https://github.com/user-attachments/assets/0cbbc50c-0bfe-4cce-9a1d-efb7eb081e52" />

**run df -h**
```
df -h
```
<img width="798" height="290" alt="image" src="https://github.com/user-attachments/assets/3dd4288b-4480-4472-806e-1ed4e274eb0d" />

## 🔌Steps to reboot server
Step 1-  Choose the compartment where the instance is located.

Step 2- Click on the instance name you want to reboot. In the left corner, select the Actions option, and from the drop‑down menu, choose Reboot.

<img width="1577" height="790" alt="image" src="https://github.com/user-attachments/assets/654b070e-5fe1-4ad4-bc49-810dbb31df27" />

Step 3- Under reboot instance check the box "Force reboot the instance by immediately powering off then power back on" which means that **the instance will be forcibly restarted without performing a graceful operating system shutdown.**

<img width="1525" height="802" alt="image" src="https://github.com/user-attachments/assets/4397e0cb-95bf-4892-9072-c19b5a23dfad" />

**If you uncheck the box “Force reboot the instance by immediately powering off, then power back on”, the instance will perform a normal (soft) reboot.**

<img width="1531" height="803" alt="image" src="https://github.com/user-attachments/assets/8a2a02cc-4782-46d3-9b87-bb36a08680bd" />

### Comparison between Clean Reboot and Force Reboot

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


Feature | Clean Reboot | Force Reboot
-- | -- | --
Shutdown Type | Graceful | Forced
OS Involvement | Yes | No
Data Safety | High | Risky
System Response Required | Yes | No
Recommended Usage | Normal operations | Emergency only



</body>

</html>

Once the reboot is completed run the command df -h and check.
```
df -h
```
<img width="696" height="246" alt="image" src="https://github.com/user-attachments/assets/c9e434b7-a90d-4d9a-bc4f-27695b682727" />
<img width="798" height="290" alt="image" src="https://github.com/user-attachments/assets/3dd4288b-4480-4472-806e-1ed4e274eb0d" />













 


