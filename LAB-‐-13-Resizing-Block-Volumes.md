## Why do we need to resize block volumes ❓ 

**1. Growing Data or Application Needs**

Over time, applications generate more data (logs, databases, user files).
* Initial volume size may become insufficient
* Resizing allows you to **expand storage without recreating the volume**

✅ Avoids service disruption

✅ No need to migrate data to a new volume

**2. Cost Optimization**

Instead of over‑provisioning upfront:
* Start with a smaller volume
* Resize only when required

This supports a pay‑for‑what‑you‑use model.

✅ Lower initial costs

✅ Avoid unused storage
 
**3. No Downtime or Reattachment Required**

OCI allows online resize:
* Volume can stay attached to the compute instance
* Instance continues running
* Only OS-level filesystem expansion is needed after resize

This is critical for:
* Production systems
* 24×7 services
* Databases

**4. Supports Changing Workloads**

Workloads evolve:
* Test → Production
* Seasonal spikes
* Business growth

Resizing gives **flexibility** without redesigning infrastructure.

**5. Avoid Data Migration Risks**

Without resizing, you would have to:
* Create a new volume
* Copy Data
* Update mount points
* Risk data loss or downtime

Resizing **eliminates these risks**.

### **Key Notes** 

* ✅ You can **only increase** block volume size (not shrink)
* ✅ After resizing in OCI Console/CLI, you must:
   * Extend partition
   * Grow the filesystem (Linux/Windows)
* ✅ Boot volumes can also be resized

> In Simple Words

> We resize block volumes in OCI to handle data growth, improve performance, save costs, and keep applications running smoothly—without downtime or data migration.

## ⚠️ Steps to Resize Block Volumes

### 🔧 Resize block volume via console

Step 1- Navigate to burger menu Go to Storage → Block Volumes

<img width="1902" height="797" alt="image" src="https://github.com/user-attachments/assets/f6e42406-223c-4bdd-920a-111b1371eb76" />

Step 2- Select the newly created block volume and edit it.

<img width="1569" height="788" alt="image" src="https://github.com/user-attachments/assets/2274aec1-5fb9-4168-b2b7-be505e194bda" />

Step 3- Under the edit option give the required size

<img width="1469" height="716" alt="image" src="https://github.com/user-attachments/assets/659f6287-4a8e-46e9-9461-498be522f572" />

Ste 4- Under the backup policy, select the policy as gold.
<img width="1562" height="790" alt="image" src="https://github.com/user-attachments/assets/4090351d-3415-4d9b-9367-44bb696112c2" />
<img width="760" height="448" alt="image" src="https://github.com/user-attachments/assets/628b3afb-f0bb-49e9-aed6-523a0c349f06" />

### 📈 To resize the size of block volume via Putty

**To check the size of block volume**

```
lsblk
```
<img width="593" height="278" alt="image" src="https://github.com/user-attachments/assets/82350c6c-3f33-476a-bead-ac274d1b8072" />

**To check the current size of the specific disk we want to resize**

```
lsblk -ap /dev/sdb | head -2
```
<img width="803" height="106" alt="image" src="https://github.com/user-attachments/assets/6c2b6847-e886-42a8-a7da-b20f85ded108" />

Now, **Edit the copied rescan command based on the disk that needs to be upgraded**

```
sudo dd iflag=direct if=/dev/sdb of=/dev/null count=1
```
```
echo "1" | sudo tee /sys/class/block/sdb/device/rescan
```
<img width="933" height="172" alt="image" src="https://github.com/user-attachments/assets/c5d8c182-e3ff-4784-9a0d-6a5425e938c8" />

**After that, run the lsblk command to verify that the disk size has been increased or not**

```
lsblk
```
<img width="604" height="257" alt="image" src="https://github.com/user-attachments/assets/6043f2e7-d3b2-4d75-bbb9-7a55dbaa7145" />

```
lsblk -ap /dev/sdb | head -2
```
<img width="758" height="84" alt="image" src="https://github.com/user-attachments/assets/33faa4df-e956-4090-b759-9da43a0398f0" />

**Verify whether the partition exists**

```
sudo parted /dev/sdb print
```
<img width="755" height="283" alt="image" src="https://github.com/user-attachments/assets/13092608-c2ff-4c9c-a023-090059f4f705" />

**Increase the partition to new size**

```
sudo growpart /dev/sdb 1
```
<img width="1042" height="67" alt="image" src="https://github.com/user-attachments/assets/a7044cf7-1755-4193-91ee-5a106fd6249c" />

**Again run the partition command and check the size of partition**

```
sudo parted /dev/sdb print
```
**Now size of the partition is increased**

<img width="669" height="199" alt="image" src="https://github.com/user-attachments/assets/b1278292-352c-40d1-b60a-a9b1f816f8bb" />

**Run lsblk command and check size of disk and partition**

```
lsblk
```
**As we can see, the size has increased**

<img width="672" height="245" alt="image" src="https://github.com/user-attachments/assets/70985b9e-be8b-4f4f-b5b7-56c6f95ef31e" />

**Now, run the command to display detailed information about a specific logical volume (lv_u01) in a volume group (vg_u01)**

```
lvdisplay -am /dev/mapper/vg_u01-lv_u01
```
**The logical volume is still the same as before; it has not increased yet**

<img width="765" height="487" alt="image" src="https://github.com/user-attachments/assets/f34b1101-e07b-40a2-97ee-b1d598cdc3b3" />

**next, we can resize the Physical Volume**

```
pvresize /dev/sdb1
```
```
pvdisplay /dev/sdb1
```
**Physical volume still display the old volume in allocated PE**

<img width="848" height="331" alt="image" src="https://github.com/user-attachments/assets/0089281d-ec03-4167-a42f-9bc009e5f837" />

**we can check volume group allocated PE also**

```
vgdisplay vg_u01
```
<img width="772" height="471" alt="image" src="https://github.com/user-attachments/assets/e344d9d9-a205-46a8-b9bb-7317cfbeeeea" />

**As we can see below, Logical volume is still not increased**

```
df -h
```
<img width="819" height="284" alt="image" src="https://github.com/user-attachments/assets/399adc30-f8dd-435a-a8b1-d2b5a4b76a49" />

```
lsblk
```
<img width="751" height="239" alt="image" src="https://github.com/user-attachments/assets/b89df124-51b3-40a0-8351-872cb4ebf989" />

**Now, we Extend the Logical volume**

```
lvextend -l +100%FREE /dev/mapper/vg_u01-lv_u01
```
<img width="1111" height="69" alt="image" src="https://github.com/user-attachments/assets/1726a45f-a3f1-45f4-8ac3-9958756578f0" />

**As we can see, the Logical volume is increased now**

```
lsblk
```
<img width="747" height="242" alt="image" src="https://github.com/user-attachments/assets/84e0dcb8-2609-4c22-a489-7a4fc35e6bce" />

**But df –h still shows the old value**

```
df -h
```
<img width="854" height="289" alt="image" src="https://github.com/user-attachments/assets/6a9b6c83-9b2e-4c6c-8508-85f9383cb3ec" />

**The last step is to resize the file system to extended 10 gb with right file format**

```
resize2fs /dev/mapper/vg_u01-lv_u01
```
<img width="914" height="119" alt="image" src="https://github.com/user-attachments/assets/c1e31446-e1d3-40d1-9902-b68d9153a7b8" />

**Finally, as shown in the screen below, running df -h confirms that the logical volume has been extended to the required size**

<img width="796" height="292" alt="image" src="https://github.com/user-attachments/assets/7d4cc11b-4179-42a9-b87f-620d869a7000" />






