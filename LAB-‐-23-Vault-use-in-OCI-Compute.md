Oracle Cloud Infrastructure (OCI) Vault is a service designed to securely manage cryptographic keys and secrets. When working with OCI Compute, Vault allows you to protect sensitive information and manage encryption keys used for volumes, applications, or data stored or processed on compute instances.

## OCI Vault - Main Components

1. **Vault**
* A logical container used to store and manage **encryption keys and secrets.**
* Managed within **OCI compartments** and controlled via **IAM policies.**
* Acts as the central entity to enforce access controls and organize keys and secrets

2. **Master Encryption Key (MEK)**
* A key used to **encrypt and decrypt data** within the vault.
* Supports **AES-256 (symmetric)** for general encryption and **RSA / ECDSA (asymmetric)** for digital signing and encryption tasks.
* Can be **internally generated** or imported from external sources

3. **Secrets**
* Textual sensitive data like **passwords, API keys, OAuth tokens, certificates, or SSH keys.**
* Stored securely in Vault and encrypted with an MEK.
* Supports versioning, rotation, and metadata management for lifecycle operations 

4. **Vault Types**
* **Default Vault (Virtual Vault)**: Uses a multitenant HSM, cost-effective, suitable for general workloads.
* **Dedicated Vault (Virtual Private Vault)**: Customer-isolated HSM, compliant with high-security or regulatory requirements 

5. **Key Types**
* **Symmetric Keys**: One key for both encryption and decryption, ideal for large data encryption.
* **Asymmetric Keys**: Key pairs (public/private) for digital signing or secure key sharing 

6. **Encryption Framework**
* Data is encrypted using **Data Encryption Keys (DEKs)**, which are in turn encrypted by the MEK.
* Simplifies key management, limits exposure if a key is compromised, and prevents full data re-encryption if rotated 

7. **Access Control & IAM Policies**
* Define who can **create, read, update, or delete keys and secrets**
* Supports **Role-Based Access Control (RBAC)**, dynamic groups, and resource principal permissions to enhance security 

8. **Lifecycle Management**
* Supports key and secret versioning, rotation, and scheduled deletion.
* MEK and secrets management include **soft delete** with configurable recovery periods for added safety 

### OCI Vault Flow Chart

```
Application
     ↓
OCI Vault
     ↓
Secrets / Encryption Keys
     ↓
Secure Access via IAM Policies
```

## OCI Vault Use Cases 

1. **Secrets Management for Applications & Pipelines**
Instead of embedding plaintext configuration data into application repositories, container definitions, or CI/CD pipelines, OCI Vault provides a secure, policy-driven storage mechanism.

*   **Database Password Governance:** Applications running on OCI Compute or Oracle Container Engine for Kubernetes (OKE) dynamically retrieve database credentials (such as Oracle DB or Autonomous Database passwords) via API endpoints at runtime, enforcing strict access boundaries via IAM policies.
*   **Third-Party API Integrations:** Securely storing authentication tokens (e.g., Stripe, Twilio), dynamic OAuth client secrets, or legacy configuration strings.
*   **Decoupled Secret Rotation:** Updating application passwords or tokens directly within the Vault without requiring code redeployments, configuration file modifications, or container restarts.

2. **Customer-Managed Encryption Keys (CMEK / BYOK)**
While OCI manages data encryption at rest by default, regulatory frameworks often dictate that organizations maintain full cryptographic lifecycle control. OCI Vault natively integrates with core services to facilitate this:

| Integrated OCI Service | Architecture Use Case |
| :--- | :--- |
| **Block Volumes & Object Storage** | Encrypts infrastructure boot/block volumes and object storage buckets using a Master Encryption Key (MEK) controlled entirely by the tenant. |
| **Oracle Databases (ExaCS / Base DB)** | Manages Transparent Data Encryption (TDE) master keys for Oracle Databases, giving administrators sole control over key creation, destruction, and manual/automated rotation. |
| **Streaming & File Storage** | Handles real-time encryption and decryption of high-throughput data streams or file systems natively via integrated key references. |

3. **Digital Code Signing and Data Integrity**
Beyond symmetric encryption (AES), OCI Vault supports asymmetric key pairs (such as RSA and ECDSA) to guarantee non-repudiation and verify digital identity.

*   **Artifact & Image Signing:** Signing custom container images or software packages before they are pushed to the Oracle Cloud Infrastructure Registry (OCIR) or deployed onto Kubernetes clusters.
*   **Payload Verification:** Signing outbound payloads or verifying digital signatures on incoming documents (e.g., automated document generation systems signing PDFs downstream) to ensure data has not been tampered with in transit.

4. **Multi-Cloud & External Key Management (HYOK)**
For complex multi-cloud topologies or enterprise deployments with strict data-sovereignty mandates, OCI Vault accommodates advanced compliance architectures:

*   **Bring Your Own Key (BYOK):** Importing existing cryptographic material generated on-premises directly into OCI HSMs.
*   **External Key Management (HYOK - "Hold Your Own Key"):** Keeping master encryption keys completely outside of the cloud tenancy on a third-party key provider hosted on-premises. OCI references these keys securely for cryptographic tasks, ensuring that actual key material never resides in the cloud.

5. **Automated Audit Trails & Compliance**
Every transaction involving a key or secret—whether it is a database server fetching a connection string or an administrator rotating an encryption key—is logged deterministically.

> [!NOTE]
> **Security & Compliance Tip:** 
> OCI Vault logs are immutable and feed directly into OCI Audit, making it trivial to pass compliance audits (such as PCI DSS, HIPAA, and SOC).

*   **Automated Event Handling:** Integrating with the **OCI Events Service** to trigger serverless functions (OCI Functions) or Slack/Email alerts whenever a key is rotated, disabled, or if anomalous spikes in secret retrieval occur.

## OCI Vault: Pros & Cons

When evaluating OCI Vault for encryption and credential governance, it is essential to weigh its structural benefits against its operational limits.

### Advantages (Pros)

| Feature | Description |
| :--- | :--- |
| **Deep OCI Integration** | Native, frictionless integration with core services like OCI Block Volumes, Object Storage, OKE, and Oracle Databases (TDE). Requiring zero complex agent setups. |
| **High Security Compliance** | Hardware Security Modules (HSMs) are certified to **FIPS 140-2 Level 3** standards, guaranteeing that Master Encryption Keys (MEKs) never leave the physical module. |
| **Granular IAM Policies** | Exceptional separation of duties. You can strictly isolate permissions so that one engineer can *administer* a key, but only a specific compute instance can *use* it to decrypt data. |
| **Decoupled Architecture** | Applications dynamically request secrets at runtime via REST APIs, eliminating hardcoded environment variables and allowing zero-downtime secret rotations. |
| **Flexible Key Ingestion** | Supports native OCI key creation, **BYOK** (Bring Your Own Key) for importing on-premise keys, and **HYOK** (Hold Your Own Key) for complex external sovereignty. |
| **Immutable Audit Trails** | Every cryptographic operation or secret access is deterministically logged to OCI Audit, simplifying PCI DSS, HIPAA, and SOC compliance verification. |

### Limitations & Challenges (Cons)

*   **Cross-Cloud Friction:** While ideal for OCI-native architectures, querying OCI Vault from external clouds (like AWS or Azure) introduces API latency, credential-bootstrapping challenges, and increased data egress complexities.
*   **Pricing Complexity (Virtual vs. Private Vaults):** 
    *   *Virtual Vaults* are multi-tenant and cost-effective but share HSM resources. 
    *   *Private Vaults* offer dedicated single-tenant HSM partitions for extreme compliance but carry a significant, fixed hourly baseline cost regardless of usage.
*   **Strict Rotation Coordination:** While Vault manages secret versioning seamlessly, the upstream applications must be explicitly architected to handle rotation. If an application caches a database password indefinitely without a retry/refresh mechanism, updating the secret in Vault will break the application.
*   **Soft-Delete Latency:** To prevent accidental catastrophic data loss, deleting a vault or key forces a mandatory minimum retention wait period (typically 7 to 30 days). This can stall rapid development/teardown pipelines if infrastructure-as-code scripts recreation commands too quickly.

## Oracle-Managed Keys (OMK) vs. Customer-Managed Keys (CMK)

By default, all data at rest within Oracle Cloud Infrastructure (OCI) is encrypted. However, organizations can choose who owns and manages the lifecycle of the underlying cryptographic keys.

### Conceptual Overview

*   **Oracle-Managed Keys (OMK):** This is the "set-it-and-forget-it" model. Oracle automatically provisions, rotates, and secures the encryption keys used to protect your block volumes, object storage, and databases. The keys are completely transparent to the user.
*   **Customer-Managed Keys (CMK):** This is the "bring/control-your-own-security" model. You create your own Master Encryption Keys (MEKs) inside an OCI Vault. You maintain absolute control over key rotation, access policies, enablement, and destruction.

### Architectural Decision Guide

> [!TIP]
> **When to use Oracle-Managed Keys (OMK):**
> *   For Development, Testing, or Sandbox environments where strict compliance audits are not required.
> *   When your organization does not have a dedicated security/cryptography team to manage key lifecycles.
> *   When minimizing infrastructure operational costs is a primary goal.

> [!WARNING]
> **When to use Customer-Managed Keys (CMK):**
> *   **Regulatory Compliance:** Your industry demands strict separation of duties, where the cloud provider cannot have access to the keys protecting your data.
> *   **Data Sovereignty:** You need to implement **BYOK** (Bring Your Own Key) to import keys generated from an on-premises HSM.
> *   **Kill-Switch Requirement:** You require the ability to instantly lock down or "shred" access to a database or storage volume by disabling its master key during a security incident.

### ✅ Key Lifecycle Diagram

```
┌──────────────┐
│ 1. CREATE    │
│    NEW KEY   │
└──────────────┘
       │
       │ New key generated
       ↓
┌──────────────┐
│ 2. ENABLE    │
│    & USE     │
└──────────────┘
       │
       │ Key active, applications use it
       ├── Encrypt data
       ├── Sign messages
       └── Secure communications
       ↓
┌──────────────┐
│ 3. ROTATE    │
│    KEYS      │
└──────────────┘
       │
       │ Create new version
       ├── Old key still decrypts old data
       ├── New key encrypts new data
       └── Gradual transition
       ↓
┌──────────────┐
│ 4. DISABLE   │
│    OLD KEY   │
└──────────────┘
       │
       │ Prevent new operations
       ├── Old data still decryptable
       ├── No new encryption with it
       └── Security best practice
       ↓
┌──────────────┐
│ 5. DELETE    │
│ (Scheduled)  │
└──────────────┘
       │
       │ 7-30 day waiting period
       ├── Can cancel deletion
       ├── Audit trail recorded
       └── Permanent removal option
       ↓
┌──────────────┐
│ 6. DELETED   │
└──────────────┘
```

## Steps to create Vault

Step 1- Click on the Burger Menu in left side, select Identity & Security than go to the Key Management and select the option vault.

<img width="956" height="451" alt="image" src="https://github.com/user-attachments/assets/2f0c884a-a57d-4eb1-bb37-f6cbd26e63c5" />

Step 2- Select the option create vault and provide requested information

<img width="959" height="454" alt="image" src="https://github.com/user-attachments/assets/dd1e6cf8-6ec2-4858-bf30-433d96b471fb" />
<img width="959" height="433" alt="image" src="https://github.com/user-attachments/assets/df639713-68b1-46dd-af05-931d5dfdb46c" />
<img width="890" height="147" alt="image" src="https://github.com/user-attachments/assets/45cac98e-d91f-4375-a6c5-2fda3a36adc2" />

Step 3- Click Master Encryption Keys, then select Create Key. Enter a name, choose the protection type, and click Create.
  
<img width="908" height="392" alt="image" src="https://github.com/user-attachments/assets/8dc9cae8-7e6b-4065-b78f-5444546cdcb5" />
<img width="959" height="477" alt="image" src="https://github.com/user-attachments/assets/ca078807-c9e7-4789-86cf-6561499f1448" />
<img width="914" height="356" alt="image" src="https://github.com/user-attachments/assets/5147bace-4749-4b9a-8615-a5411528d548" />


## Key Protection Modes: HSM vs Software

****HSM (Hardware Security Module) Protected Keys****
HSM-protected keys are generated and processed entirely within dedicated, physical hardware security appliances. 

*   **Physical Isolation:** The key material is stored inside a physical tampering-evident hardware device. The keys can never be exported or viewed in plaintext, even by Oracle administrators.
*   **Cryptographic Operations:** All encryption, decryption, and signing operations take place directly *inside* the hardware boundary.
*   **Compliance:** Meets **FIPS 140-2 Level 3** security standards, which requires physical tampering resistance and identity-based authentication.

****Software Protected Keys****
Software-protected keys are generated and processed using a server-side cryptographic software library.

*   **Logical Isolation:** The key material is stored securely on disk and processed in the memory of the host server running the vault service.
*   **Cryptographic Operations:** Operations are executed via software algorithms running on multi-tenant cloud infrastructure.
*   **Compliance:** Meets basic security standards but lacks the dedicated physical hardware boundaries required by stringent regulatory frameworks.

### Comparison Matrix

| Feature | HSM-Protected Keys | Software-Protected Keys |
| :--- | :--- | :--- |
| **Storage Medium** | Physical HSM Hardware | Cloud Compute Server/Disk (Software) |
| **FIPS Certification** | **FIPS 140-2 Level 3** | Underpins FIPS-approved software algorithms, but lacks hardware cert |
| **Key Extraction** | Non-exportable (Physically constrained) | Exportable (Encrypted/Wrapped via API) |
| **Performance** | Bound to HSM hardware processing limits | Scales dynamically with cloud compute capacity |
| **Cost** | **Paid.** Billed per active key version per month (or flat-rate for Private Vaults) | **Free.** Generally available at no extra cost within standard limits |
| **Primary Use Case** | Production databases, high-compliance environments, financial transactions | Dev/Test environments, low-risk configurations, non-sensitive applications |

## OCI Key Shape Algorithms

When configuring a Master Encryption Key (MEK) in OCI Vault, defining the **Key Shape** is mandatory. The Key Shape determines the cryptographic algorithm and the specific length or elliptic curve parameters assigned to that key. 

OCI Vault supports three primary algorithms, each engineered for distinct cryptographic operations:

### 1. AES (Advanced Encryption Standard)
*   **Cryptographic Type:** Symmetric Key
*   **Supported Operations:** **Encrypt and Decrypt**
*   **Functional Mechanics:** Uses the exact same secret key to both lock (encrypt) and unlock (decrypt) information. It is the industry standard for high-velocity, bulk data protection across cloud tenancies.

*   **Supported Lengths:** 
    *   `128 bits`
    *   `192 bits`
    *   `256 bits` *(Recommended baseline for enterprise compliance)*
*   **Primary Infrastructure Use Cases:**
    *   **OCI Block Volumes & Boot Volumes:** Transparent, line-rate encryption of raw host volumes.
    *   **Object Storage:** Securing buckets, objects, and archive volumes at rest.
    *   **Oracle Database TDE:** Serving as the master encryption key for Transparent Data Encryption across Base Database Services, Exadata Cloud Services, and Autonomous Databases.

### 2. RSA (Rivest-Shamir-Adleman)
*   **Cryptographic Type:** Asymmetric Key Pair
*   **Supported Operations:** **Encrypt, Decrypt, Sign, and Verify**
*   **Functional Mechanics:** Utilizes a mathematically linked public and private key pair. Data encrypted with the public key can only be decrypted by the private key. Conversely, data signed by the private key can be publicly verified to guarantee identity and non-repudiation.

*   **Supported Lengths:**
    *   `2048 bits`
    *   `3072 bits`
    *   `4096 bits` *(Strongest cryptographic overhead)*
*   **Primary Infrastructure Use Cases:**
    *   **Data-in-Transit Encryption:** Encrypting targeted structural payloads or wrapping smaller data encryption keys (DEKs) for safe transmission.
    *   **Digital Code Signing:** Signing custom compute or container artifacts during deployment pipelines.
    *   **Secure API/Payload Verification:** Verifying system identity between external enterprise architectures and OCI infrastructure.

### 3. ECDSA (Elliptic Curve Digital Signature Algorithm)
*   **Cryptographic Type:** Asymmetric Key Pair
*   **Supported Operations:** **Sign and Verify only**
*   **Functional Mechanics:** This algorithm is strictly engineered for digital signatures and identity validation—it cannot be used for data encryption or decryption. By using elliptic curve mathematics, it achieves the same security strength as RSA but with much smaller key sizes, resulting in significantly faster processing speeds.

*   **Supported Elliptic Curve IDs (NIST Curves):**
    *   `NIST_P256` *(Equivalent to RSA 3072-bit strength)*
    *   `NIST_P384`
    *   `NIST_P521` *(Equivalent to RSA 15360-bit strength)*
*   **Primary Infrastructure Use Cases:**
    *   **Message and Payload Signing:** Generating ultra-fast digital signatures for rapid transaction processing streams.
    *   **Artifact Integrity Attestation:** Verifying individual container layers or pipeline builds within OCI Kubernetes Engine (OKE) or Oracle Cloud Infrastructure Registry (OCIR) without sacrificing runtime efficiency.

### Architectural Selection Matrix

| Algorithm | Key Type | Supported Cryptographic Functions | Best Used For |
| :--- | :--- | :--- | :--- |
| **AES** | Symmetric | **Encrypt / Decrypt** | Automated storage and database encryption at rest. |
| **RSA** | Asymmetric | **Encrypt / Decrypt / Sign / Verify** | Asymmetric encryption, data-in-transit wrapping, and legacy signing. |
| **ECDSA** | Asymmetric | **Sign / Verify** | High-performance digital signing and message integrity verification where computational overhead must be minimized. |

> [!CAUTION]
> **Algorithm Immutability:** 
> A key's **Algorithm and Length** cannot be changed after creation. For example, you cannot upgrade an active `AES-128` key to `AES-256` in-place, nor can you alter an `ECDSA` key to support decryption. Upgrading cryptographic standards requires generating a new key version chain or a brand-new key and updating your downstream resource bindings.