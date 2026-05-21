## To Encrypt Object storage with Custom managed Keys

Navigate to storage and then select the option bucket

### ✅ Case A: Assigned at Creation (Preferred)

To assign Custom managed Keys before creating Object storage

<img width="679" height="232" alt="image" src="https://github.com/user-attachments/assets/7e2a6093-132d-4cab-8145-50634b2df322" />
<img width="950" height="356" alt="image" src="https://github.com/user-attachments/assets/1bc427c4-ab15-4b51-881c-330e4a715c75" />

we got the below error because we don't have policy assigned, so let's create the policy first

<img width="748" height="59" alt="image" src="https://github.com/user-attachments/assets/68082f35-3713-46e7-800a-0d0bea931214" />

```
allow service objectstorage-us-ashburn-1 to use keys in compartment hub-compute-and-storage-compartment
```
<img width="953" height="426" alt="image" src="https://github.com/user-attachments/assets/8e657520-8386-4a7b-b9c9-230bef0ff4e7" />

Now, let's try to assign Custom managed Keys

<img width="949" height="274" alt="image" src="https://github.com/user-attachments/assets/19de7beb-6f7d-4816-b82a-761119b95fe9" />
<img width="914" height="195" alt="image" src="https://github.com/user-attachments/assets/6ed7d13b-c277-4371-91a0-b926cb2fb8b3" />
<img width="917" height="363" alt="image" src="https://github.com/user-attachments/assets/a77d8faa-d3d1-48d5-a84d-c7c0a0831edb" />

### 🚫 Case B: Assigned Post-Creation (Avoid)

To assign Custom managed Keys to existing object storage

Click on the option Assign 

<img width="912" height="383" alt="image" src="https://github.com/user-attachments/assets/b5d5b5fa-07fb-4e84-ab98-03ff3f9fb8c3" />

Now, assign vault key existing bucket

<img width="767" height="431" alt="image" src="https://github.com/user-attachments/assets/a0c7db67-8b5a-458f-b9bb-29c278342ec6" />
<img width="917" height="363" alt="image" src="https://github.com/user-attachments/assets/805cc976-cb3e-44c7-b330-e1b99439ea5f" />

## Architectural Choice: Case A vs. Case B

| Security & Operational Vectors | Case A: Assigned at Creation (Preferred) | Case B: Assigned Post-Creation (Avoid) |
| :--- | :--- | :--- |
| **Encryption Coverage** | 100% of objects covered from byte zero. | Only new objects covered; existing data remains un-rotated. |
| **Compliance & Audit Trail** | Immutable, seamless lineage of corporate key use. | Requires verification gaps to prove no data leaked pre-assignment. |
| **Security Guardrails** | Fails-fast if IAM permissions to the Vault key are missing. | Bucket is created anyway, failing silent-to-policy compliance. |
| **Operational Effort** | Zero remediation overhead. | High; requires manual object copying to force re-encryption. |

## ⚖️ Detailed Justification

### 1. The Retroactive Encryption Trap (Zero Object Remediation)
The most critical technical reason to avoid Case B is how OCI handles key assignment updates. 
* When you assign a CMK to an existing bucket (**Case B**), **OCI does not retroactively encrypt existing data**. 
* The old objects remain encrypted under standard, Oracle-Managed Keys. To achieve compliance for those files, an engineering team must manually download/copy/overwrite every pre-existing object to force OCI to apply the new CMK context. 
* **Case A** completely eliminates this operational risk.

### 2. Eliminating the "Window of Vulnerability"
If a bucket is created without a CMK, it defaults to Oracle-Managed Keys. Even if an automated script applies the CMK 30 seconds after creation, that 30-second window is a gap in strict data sovereignty enforcement. Automated ingestion pipelines running concurrently could dump unapproved or highly sensitive data into the bucket during this lapse.

### 3. Clean Compliance Auditing
Regulators and automated security compliance tools (like OCI Cloud Guard or third-party posture managers) look for immutable security states.
* **Case A** generates a continuous ledger proving that data was never, even for a millisecond, exposed to infrastructure provider keys.
* **Case B** flags compliance exceptions, forcing teams to perform log analysis to prove no data transfers occurred prior to the configuration change.

### 4. Enforcing Separation of Duties (Fail-Fast IAM)
By binding the Vault Key to the bucket generation logic, you validate IAM security context upfront. If the entity (user, pipeline, or instance principal) lacks the `use` permission on the specific OCI Vault Key, **the bucket creation immediately fails**. This prevents broken or misconfigured shadow IT infrastructure from deploying silently without proper encryption.