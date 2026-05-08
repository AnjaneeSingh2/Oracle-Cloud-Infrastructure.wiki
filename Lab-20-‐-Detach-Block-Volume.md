## Steps to Detach Block Volume

Before detaching the Block volume, Please use the steps below to confirm the block volume data on the new instance.

* Add a test file in the mounted folder /u01
* Display the total size of the current directory 

<img width="508" height="121" alt="image" src="https://github.com/user-attachments/assets/a1478028-6e5b-466f-821f-50712be9c5fc" />

Run below commands before unmounting block volume

```
lsblk
```
```
df -h
```
<img width="837" height="512" alt="image" src="https://github.com/user-attachments/assets/1b1e66fb-12fe-40bb-bfbe-08d77ece5f04" />

Now unmount block volume that is currently mounted at the /u01 directory

```
umount /u01
```
<img width="557" height="76" alt="image" src="https://github.com/user-attachments/assets/9d302211-d4a9-42f1-aa61-54e3c27f4917" />

Again, run the below mentioned commands to check volume is unmounted or not?

```
lsblk
```
<img width="675" height="254" alt="image" src="https://github.com/user-attachments/assets/508347d9-1c25-466a-9fcc-e3ae87c4f957" />

```
df -h
```
<img width="979" height="277" alt="image" src="https://github.com/user-attachments/assets/8e9461e1-4d16-404a-ba3f-d6b69739b561" />

Since the mounted folder is not visible, but the volume is still present, we will execute the iSCSI detach command in PuTTY.

Open that particular attached BV in OCI Go to three dots,

Select iSCSI commands & information and copy the disconnect command.

<img width="1484" height="638" alt="image" src="https://github.com/user-attachments/assets/d137f7c0-9956-4b40-b549-79111014f4c2" />

Run the iSCSI detach command in putty

<img width="1538" height="112" alt="image" src="https://github.com/user-attachments/assets/637da28d-062e-4541-bb38-6f62ac340565" />

And again run lsblk command to check

```
lsblk
```
<img width="735" height="184" alt="image" src="https://github.com/user-attachments/assets/495bc030-fe7f-4ac9-8c23-34c8f7935e44" />

So, now the block volume is not showing.

Before detaching the volume in OCI, we'll remove the last line from the fstab file that was added during mounting.

```
vi /




