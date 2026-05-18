## Asymmetric Key VS Symmetric Key

OCI Vault supports both symmetric and asymmetric keys, where symmetric keys encrypt/decrypt data efficiently but require secure key distribution, while asymmetric keys enable secure key exchange and digital signatures without sharing private keys.

### Symmetric Keys

**Definition and Use** 

Symmetric keys use a single key for both encryption and decryption. In OCI Vault, these are often used for **encryption of data at rest, object storage encryption, and service-level encryption.**

**Advantages:**
- **Performance**: Symmetric encryption algorithms like AES are computationally fast, suitable for encrypting large datasets.
- **Integration**: OCI services often natively support symmetric key encryption, making it convenient for standard data-encryption workflows.
- **Simple key management**: Only one key needs to be stored securely in Vault, and rotation is possible without altering the encryption mechanism.

**Limitations:**
- **Key distribution risk**: All parties needing access to encrypted data require the same key, which can pose a security risk if the key is improperly shared.
- **No digital signature capability**: Symmetric keys cannot be used for signing to verify authenticity since the same key is used for encryption and decryption.

### Asymmetric Keys

**Definition and Use** 
Asymmetric keys consist of a **public/private key pair**. The public key encrypts data or verifies signatures, while the private key decrypts data or creates digital signatures. OCI Vault supports asymmetric keys for **encryption of small secrets, certificate management, and digital signatures.**

**Advantages:**
- **Secure communication**: Private keys never need to leave Vault, ensuring sensitive material remains protected.
- **Digital signatures and authentication**: Asymmetric keys allow signature creation and verification, enabling OAuth flows, certificates, and key-based authentication.
- **Simplified key distribution**: Public keys can be shared without compromising security; only private keys need strong protection.

**Limitations:**
- **Performance**: Asymmetric encryption is slower than symmetric, making it unsuitable for encrypting large datasets directly. Typically, asymmetric keys are used to encrypt symmetric keys, which then encrypt the bulk data.
- **Complex lifecycle management**: Key rotation, revocation, and management of large key pairs are more involved compared to symmetric keys.

### Practical OCI Vault Considerations
- For **large-scale data encryption**, symmetric keys are preferred due to speed and efficiency.
- For **secure exchange of secrets** or **digital signatures**, asymmetric keys are necessary.
- OCI Vault allows combining both approaches: **using asymmetric keys to encrypt symmetric keys** (envelope encryption), providing both **scalability and secure key distribution.**
- **Key rotation policies** and **audit logging** in OCI Vault apply to both key types but may have different operational considerations.

## Best Practice: Hybrid Encryption

**Why Hybrid?**  
- Asymmetric encryption is secure but slow.
- Symmetric encryption is fast but needs secure key sharing.

**Approach:**
1. Generate a symmetric AES key.
2. Encrypt the AES key with an RSA public key (stored in OCI Vault).
3. Send the encrypted AES key to the recipient.
4. Recipient decrypts it with the RSA private key.
5. Both parties use the AES key for fast encryption/decryption.

### Summary Table

| Feature                        | Symmetric Key (AES)                 | Asymmetric Key (RSA)                   | 
|--------------------------------|------------------------------------|---------------------------------------|
| Key Usage                       | Single shared secret key            | Key pair: public and private keys     | 
| Speed                           | Fast                                | Slower (computationally heavy)        | 
| Security                        | Secure with strong key management   | Very secure for key distribution      | 
| Key Size                         | 128, 192, 256 bits                  | 1024, 2048, 4096 bits                 | 
| Encryption Type                  | Block cipher                        | Public key encryption                  | 
| Typical Use Cases                | File encryption, database encryption| Digital signatures, secure key exchange| 
| Vulnerability to Key Exposure    | High (if key leaked, data compromised) | Low (private key remains secret)    | 
| Implementation Complexity        | Relatively simple                    | More complex                           | 
| Example Algorithms               | AES-128, AES-256                     | RSA-2048, RSA-4096                      | 

## Steps to create Vault

Step 1- Click on the Burger Menu in left side, select Identity & Security than go to the Key Management & Secret Management 

