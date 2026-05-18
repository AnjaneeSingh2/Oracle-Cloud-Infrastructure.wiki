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

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/ANJANE~1/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/ANJANE~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
-->
</head>

<body link="#467886" vlink="#96607D">


Feature | Symmetric Key (AES) | Asymmetric Key (RSA)
-- | -- | --
Type of Cryptography | Symmetric (same key for encryption and decryption) | Asymmetric (public/private key pair)
Key Usage | Single secret key shared between sender and receiver | Public key for encryption, private key for decryption
Algorithm Type | Block cipher (AES works on fixed-size blocks of 128 bits) | Public-key algorithm based on number theory (factorization problem)
Encryption/Decryption Speed | Fast; suitable for encrypting large amounts of data | Slower; computationally intensive, suitable for key exchange or small data
Key Management | Key must be securely shared and kept secret between parties | Public key can be shared openly, private key is kept secret
Security Basis | Relies on the secrecy and complexity of the key and algorithm | Relies on mathematical difficulty (e.g., factoring large integers)
Common Uses | Bulk data encryption, disk encryption, VPNs, secure channels | Digital signatures, secure key exchange, email encryption (e.g., PGP), SSL/TLS session key exchange
Scalability | Less scalable for large networks due to the need for a unique key per pair | More scalable in large networks, no need to share secret keys with each participant
Examples | AES-128, AES-192, AES-256 | RSA-1024, RSA-2048, RSA-4096



</body>

</html>
