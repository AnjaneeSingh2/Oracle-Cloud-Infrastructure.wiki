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






 


