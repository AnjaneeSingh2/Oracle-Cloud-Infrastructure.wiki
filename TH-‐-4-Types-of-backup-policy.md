A backup policy defines:
* **When** backups are taken (schedule/frequency)
* **How long** backups are retained
* **Whether** backups are automatically copied to another region (for DR)

> You assign one backup policy per volume or volume group. Once assigned, backups happen automatically. 

## 🏷️ Oracle‑Defined Backup Policies

Predefined policies with fixed schedules and retention. These **cannot be modified**. 

### 🥉 Bronze Policy
* Monthly incremental backup → retained **12 months**
* Yearly full backup (Jan 1) → retained **5 years**

### 🥈 Silver Policy
* Weekly incremental backup → retained **4 weeks**
* Monthly incremental backup → retained **12 months**
* Yearly full backup → retained **5 years**

### 🥇 Gold Policy
* Daily incremental backup → retained **7 days**
* Weekly incremental backup → retained **4 weeks**
* Monthly incremental backup → retained **12 months**
* Yearly full backup → retained **5 years**

### 🛡️ Quick Decision Guide

> * Compliance & archival data → Bronze
> * Standard business workloads → Silver
> * Production / critical systems → Gold

## ⏱️ Key Characteristics of OCI Block Volume Backups

* Backups are **incremental** after the first full backup
* Stored securely in **OCI Object Storage**
* Encrypted (Oracle‑managed or customer‑managed keys)
* Can restore to:

  (a) A **new volume**

  (b) A different **availability domain**

  (c) Another **region**(if copied)
