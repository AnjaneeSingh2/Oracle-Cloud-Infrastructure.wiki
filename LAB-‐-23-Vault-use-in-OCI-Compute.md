Oracle Cloud Infrastructure (OCI) Vault is a service designed to securely manage cryptographic keys and secrets. When working with OCI Compute, Vault allows you to protect sensitive information and manage encryption keys used for volumes, applications, or data stored or processed on compute instances.

## Key Use Cases of OCI Vault in Compute

1. **Storing Secrets:**
* You can store sensitive data such as database credentials, API keys, or passwords in Vault.
* OCI Compute instances can retrieve these secrets at runtime using the OCI SDK or CLI, minimizing hardcoding sensitive data.

2. **Encrypting Boot and Block Volumes:**
* OCI Vault can manage Customer-Managed Keys (CMKs) for encrypting volumes.
* You can create a master encryption key in Vault and associate it with compute block volumes for additional security beyond default encryption.

3. **Protecting Application Secrets:**
* Compute applications that require secrets can fetch them securely from Vault at runtime.
* The OCI Instance Principal authentication allows a compute instance to authenticate with Vault without embedding credentials.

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






## Steps to create Vault

Step 1- Click on the Burger Menu in left side, select Identity & Security than go to the Key Management & Secret Management 

