## Key Rotation in OCI Vault

Rotating a Master Encryption Key (MEK) is a critical security best practice that limits the amount of data encrypted under a single key version. This reduces the cryptographic blast radius if a key is ever compromised.

### How Key Rotation Works (Envelope Encryption)

OCI Vault utilizes **Envelope Encryption**. When you rotate a key, OCI Vault does **not** re-encrypt all your existing historical data (like thousands of backup files or massive database blocks) with the new key. Doing so would cause massive performance degradation and downtime.

Instead, the process follows these lifecycle mechanics:
1. **New Key Version:** Rotating a key creates a new **Key Version**.
2. **The "Active" Version:** The newly generated key version immediately becomes the active version used for all **new** encryption requests.
3. **Historical Decryption:** Historical data remains encrypted with the older Data Encryption Keys (DEKs). When that data needs to be read, OCI Vault uses the specific historical Key Version that wrapped that DEK to decrypt it.
4. **No Data Downtime:** Because old key versions are retained inside the vault, reading older data remains entirely seamless.

## OCI Services Native Integration with Rotated Keys

When a Master Encryption Key (MEK) is rotated (manually or via automated schedule), OCI Vault creates a new key version. Thanks to **Envelope Encryption**, OCI services handle this transition seamlessly without downtime. 

The active version is instantly targeted for **new write operations**, while older versions are maintained transparently to handle **reads on historical blocks**.

### 1. Oracle Databases (Base DB, ExaCS, & Autonomous DB)
Oracle databases utilize OCI Vault to manage **Transparent Data Encryption (TDE)** master keys. 

*   **Rotation Impact:** When you rotate the master key, the database generates a new TDE master key. It uses this new key to re-encrypt the underlying Tablespace Encryption Keys (TEKs).
*   **Performance:** This operation is strictly a metadata update on the security headers. Because the actual data blocks within the tablespaces are *not* decrypted and re-encrypted, the rotation occurs instantly with **zero database downtime**.
*   **Behavior Change Note (Autonomous DB):** For certain Autonomous Database Serverless configurations, spinning up a completely new key resource within the Vault and updating the DB configuration reference is preferred over hitting "Rotate" on the existing key version stack to enforce strict cryptographic separation.

### 2. OCI Block Volumes & Boot Volumes
Block and boot volumes use symmetric AES-256 keys to protect virtual disk sectors at rest.

*   **New Writes:** As soon as a key is rotated, any newly written blocks or updated disk sectors are automatically wrapped by Data Encryption Keys (DEKs) associated with the **newest active key version**.
*   **Historical Reads:** Existing historical sectors remain wrapped by older DEK instances. The Block Volume service automatically references the correct historic key version via structural metadata to execute fluid read paths.
*   **Backups & Clones:** Any new manual or policy-driven volume backups/clones generated *after* the rotation date inherit the newly active key version.

### 3. OCI Object Storage
Object Storage buckets can be assigned a Customer-Managed Key to protect unstructured data payloads.

*   **Object-Level Versioning:** Object Storage applies keys per object transaction.
*   **Uploads (PUT):** All new files uploaded to the bucket after key rotation are encrypted using the fresh key version.
*   **Downloads (GET):** Older objects residing in the bucket maintain their original encryption wrapping. When a user requests a download, Object Storage communicates with OCI Vault to fetch the precise historical key version required to decrypt that file.
*   **Re-encryption Option:** If compliance requires historical objects to be protected by the new key material immediately, you must explicitly rewrite or copy the object over itself to trigger a brand new encryption lifecycle.

---

### 4. Oracle Container Engine for Kubernetes (OKE)
OKE utilizes OCI Vault secrets to secure cluster operational configurations, primary cluster secrets, and application parameters.

*   **Secrets Caching:** Kubernetes worker nodes frequently cache container parameters and secret values locally in memory (`etcd`). 
*   **Application Synchronization:** When a secret or key version changes inside OCI Vault, application pods running on OKE will *not* automatically see the rotated value if they have already initialized. The application deployment manifest must be designed to fetch secrets dynamically at runtime, or the pods must be restarted (e.g., via a rolling update) to pick up the updated secret payload.

### 5. OCI Streaming & File Storage (FSS)
High-throughput services handle rotation dynamically based on stream or mount point metadata boundaries.

*   **File Storage (FSS):** Operates closely to Block Volumes. Files edited or created post-rotation adopt the new key structure seamlessly at the file-system layer.
*   **Streaming:** Active stream partitions accept data wrapped under the newest key version without breaking existing consumer offsets reading older parts of the data stream.

### Summary Summary: Read/Write Key Alignment

| OCI Integrated Service | Write Operation (New Data) | Read Operation (Old Data) | Downtime Incurred? |
| :--- | :--- | :--- | :---: |
| **Oracle Databases** | Uses New Key Version | Uses New Key Version (via re-wrapped TEK) | **None** |
| **Block / Boot Volumes** | Uses New Key Version | Tracks & Uses Historical Key Version | **None** |
| **Object Storage** | Uses New Key Version | Tracks & Uses Historical Key Version | **None** |
| **Kubernetes (OKE)** | Requires Pod Refresh/Pull | N/A (Cached until Pod Restarts) | Dependent on App Architecture |

## Key Rotation Scheduling & Compliance Strategy

Determining *when* to rotate a Master Encryption Key (MEK) depends on a combination of regulatory compliance frameworks, corporate risk tolerance, and unexpected security lifecycle events. 

Key rotation triggers fall into two distinct operational categories: **Scheduled Rotation (Time-Based)** and **Event-Driven Rotation (Ad-Hoc)**.

### 1. Scheduled Rotation (Time-Based)

Establishing a predictable baseline rotation schedule limits the total volume of data encrypted under a single key version. If a key version is ever compromised, only data written within that specific timeframe is exposed.

*   **90 Days (Quarterly):** The baseline standard for high-security, high-transaction data environments. Strongly recommended for keys protecting active production databases or core transactional systems.
*   **1 Year (Annually):** The corporate enterprise standard for standard storage tiers. Typically applied to keys protecting infrastructure boot/block volumes, standard object storage buckets, and long-term application configurations.
*   **3 to 7 Years (Archival):** Applied to dedicated compliance and cold storage vaults where data is written once and rarely accessed. 

#### Compliance Framework Standards
Many regulatory frameworks strictly dictate minimum rotation frequencies:
*   **PCI-DSS 4.0 (Payment Card Industry):** Mandates that cryptographic keys used to protect cardholder data must be rotated at least **annually**, and immediately upon a suspected compromise.
*   **HIPAA (Healthcare):** Does not explicitly define a day count but requires a documented "periodic" key rotation policy as part of data-at-rest encryption governance.
*   **SOC 2 Type II:** Requires organizations to demonstrate that they define and adhere to a consistent, systematic key management and rotation lifecycle.

### 2. Event-Driven Rotation (Ad-Hoc/Reactive)

Event-driven rotations are unscheduled and executed immediately in response to operational changes or security anomalies to preserve data integrity.

*   **Personnel Changes:** Execute an immediate rotation if a security administrator, database administrator (DBA), or DevSecOps engineer with direct IAM administrative access to the OCI Vault leaves the organization or changes roles.
*   **Suspected Compromise:** If an intrusion detection system flags unauthorized access to a compute instance, or if there is an anomalous spike in OCI Audit log retrieval patterns for a specific key API, the key must be rotated instantly.
*   **Algorithm Depreciation:** Rotate data onto new keys if corporate security policies upgrade cryptographic baselines (e.g., migrating legacy systems from `RSA-2048` to `RSA-4096` or `AES-256`).
*   **Cryptographic Wear-out:** For extremely high-throughput data streams (such as OCI Streaming partitions processing petabytes of data), keys should be rotated after encrypting a specific volume of messages, independent of how much time has passed.

### Operational Decision Framework

Use the matrix below to establish your internal organizational policies for OCI Vault key management:

| Environment Tier | Target Resource Type | Recommended Rotation Trigger | Automation Strategy |
| :--- | :--- | :--- | :--- |
| **Tier 1: Production Core** | Customer Databases, Payment Gateways, ERP Systems | **Every 90 Days** OR upon staff offboarding | Enable OCI Vault Scheduled Auto-Rotation |
| **Tier 2: Production Storage** | Infrastructure Block/Boot Volumes, App File Storage | **Every 12 Months (Annually)** | Enable OCI Vault Scheduled Auto-Rotation |
| **Tier 3: Backup & Archive** | Object Storage Archive Buckets, Historical Database Clones | **Every 1 to 2 Years** | Manual or Scripted lifecycle tasks |
| **Tier 4: Non-Production** | Dev, Test, Sandbox Environments | **Ad-hoc only** (Upon environment re-provisioning) | Manual execution via OCI CLI or Console |

### Implementation Best Practice

> [!IMPORTANT]
> **Leverage OCI Native Automation:** 
> For Tier 1 and Tier 2 assets, do not rely on manual calendar reminders. Use the OCI Vault **Automated Rotation Schedule** feature. This shifting of overhead to the cloud provider ensures compliance targets are hit deterministically without missing deadlines.

> [!CAUTION]
> **Upstream Dependency Verification:**
> Before setting up a 90-day rotation on an application secret or asymmetric key, ensure the underlying application code is designed to re-fetch or re-evaluate the key material dynamically. If an application caches keys permanently at startup, a rotation event will result in a localized application outage.

## Steps to rotate key

Step 1- Open the key that we have created in our vault by selecting the right compartment 

<img width="914" height="356" alt="image" src="https://github.com/user-attachments/assets/bed8b841-86ef-4317-aeab-ff14cd37b827" />

Step 2- Inside the key select the option Rotate Key

<img width="918" height="395" alt="image" src="https://github.com/user-attachments/assets/0fa836ea-42b3-44e2-8e2f-a2ed7e96935c" />
<img width="764" height="434" alt="image" src="https://github.com/user-attachments/assets/8e096aed-1c76-471f-b95e-9f3026a2b711" />
<img width="446" height="164" alt="image" src="https://github.com/user-attachments/assets/f1938be6-3818-4ec7-aa0e-1a7bcc75eda2" />
<img width="958" height="481" alt="image" src="https://github.com/user-attachments/assets/e5f3f491-9b67-40a9-a134-1d5eb77ae931" />

## What Happens Behind the Scenes During Key Rotation?

Understanding the internal mechanics of key rotation within OCI Vault is critical for maintaining robust security governance without risking data accessibility. Because OCI Vault utilizes a multi-tiered **Envelope Encryption** architecture, rotating a key is a seamless metadata operation rather than a destructive rewrite of your data storage layers.

### 1. The Step-by-Step Internal Lifecycle

When you trigger a key rotation—either manually via the Console/CLI or through an automated OCI policy schedule—the following cryptographic sequence occurs instantly behind the scenes:

- **Generation of a New Key Version:** The OCI Vault service signals the physical Hardware Security Module (HSM). The HSM generates a completely new, mathematically independent cryptographic key string inside its FIPS 140-2 Level 3 secure boundary.
- **Promotion to "Active" Status:** This newly generated key version is designated as the **Active (Current)** version for the Master Encryption Key (MEK) resource.
- **Redirection of the Write Path:** From that exact millisecond onward, any integrated OCI service (such as Block Volumes, Object Storage, or OKE) requesting a data encryption operation receives a new **Data Encryption Key (DEK)** that is wrapped (encrypted) exclusively by this *new* active key version.
- **Preservation of the Read Path:** The previous key version is not overwritten or erased. Its lifecycle status shifts to **Enabled (Historical)**. It remains securely inside the Vault HSM strictly to decrypt older, historical data blocks when they are called by the system.

### 2. Comprehensive Service Impact Analysis

📦 Storage and Long-Term Backups
*   **Historical Backups:** Any volume backups, object storage files, or database archive logs created *before* the rotation remain permanently tied to the historical key version. OCI Vault maintains those old versions indefinitely so you can safely restore legacy snapshots without friction.
*   **New Backups:** Any new manual or policy-driven backups taken *after* the rotation date will automatically be encrypted using the newly active key version.

🔒 Security Governance & Blast Radius
*   **Minimized Exposure Window:** If an adversary compromises an isolated, older key version, they can only decrypt data written *during the precise timeframe that specific version was active*. They cannot access data written after the rotation event.
*   **Audit Readiness:** Your tenancy instantly registers the cryptographic update in OCI Audit, fulfilling compliance verification criteria for frameworks like PCI-DSS, SOC 2, and HIPAA.

### 3. Operational Guardrails

> [!CAUTION]
> **The Golden Rule of OCI Vault Lifecycle Management:**
> Because OCI relies on envelope encryption, **never delete old key versions.** Deleting an old, historical key version will instantly and permanently destroy access to any historical database files, object storage objects, or block volume sectors that were written while that version was active. 
> 
> To revoke access to old data safely, **Disable** the old version instead of deleting it.

> [!IMPORTANT]
> **Application Layer Caching Warning:**
> If you are rotating asymmetric keys or secrets used by custom applications running on OCI Compute or OKE, verify that the application code queries the Vault API dynamically. If an application caches cryptographic tokens or secrets permanently at startup, a vault rotation event will result in a localized application connection failure until the application pods/services are restarted.