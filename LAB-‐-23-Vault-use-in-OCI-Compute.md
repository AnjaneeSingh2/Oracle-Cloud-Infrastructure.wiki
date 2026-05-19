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



## Steps to create Vault

Step 1- Click on the Burger Menu in left side, select Identity & Security than go to the Key Management & Secret Management 

