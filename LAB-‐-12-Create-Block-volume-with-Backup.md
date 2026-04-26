```
┌──────────────────────┐
│      Raw Disk        │
│  /dev/sdb, /dev/xvdb │
│  (Unformatted disk)  │
└───────────┬──────────┘
            │  pvcreate
            ▼
┌──────────────────────┐
│  Physical Volume     │
│        (PV)          │
│  /dev/sdb            │
│  LVM metadata added  │
└───────────┬──────────┘
            │  vgcreate
            ▼
┌──────────────────────────────┐
│        Volume Group          │
│            (VG)              │
│        vg_data               │
│  Pool of storage from PV(s)  │
└───────────┬──────────────────┘
            │  lvcreate
            ▼
┌──────────────────────────────┐
│       Logical Volume         │
│            (LV)              │
│   /dev/vg_data/lv_app        │
│   Virtual block device       │
└───────────┬──────────────────┘
            │  mkfs (ext4/xfs)
            ▼
┌──────────────────────────────┐
│         Filesystem           │
│     ext4 / xfs / btrfs       │
│  Organizes data as files     │
└───────────┬──────────────────┘
            │  mount
            ▼
┌──────────────────────────────┐
│        Mounted Path          │
│           /data              │
│  Usable storage for apps     │
└──────────────────────────────┘
```


## Steps to create Block volume with Backup
