## Why should we assign custom managed key before creating instance?

By default, Oracle Cloud Infrastructure (OCI) encrypts all boot and block volumes at rest using Oracle-managed keys. To retain full control over your key rotation policies, compliance audits, and lifecycles, you can switch to **Customer-Managed Keys (CMK)** hosted inside an OCI Vault.

### ⚠️ Critical Rule: Assign Keys *Before* Creation

You must assign your CMK **during the initial provisioning phase**. OCI block and boot volumes do not support **in-place re-keying**. 

### The Technical Reason
Encryption happens at the storage block layer the exact millisecond data is written to disk. Once OCI structures the volume using an Oracle-Managed Key at birth, that "root of trust" is locked to that disk.

```text
[CORRECT WORKFLOW]
Create Vault/Key ──> Launch Instance with CMK ──> Block Zero Encrypted Securely (Zero Downtime)

[INCORRECT WORKFLOW]
Launch Instance (Default) ──> Stop Instance ──> Backup Volume ──> Restore with CMK ──> Swap Disks (High Downtime)
```

## Step-by-Step Implementation

Step 1- Navigate to compute inside that go to instance option, and select our existing instance and inside that select storage option within that select our boot volume

<img width="955" height="485" alt="image" src="https://github.com/user-attachments/assets/ed881e8d-2a16-4d85-8b37-d47c1cb813a1" />

Step 2- Select the option assign and then Select the existing vault & vault key 

<img width="764" height="428" alt="image" src="https://github.com/user-attachments/assets/6ada5f43-05d2-47fc-a83a-b4902b1bb3f5" />

we got the below error because we don't have policy to Assign master encryption key, so let's create the policy first then assign the keys.

<img width="748" height="59" alt="image" src="https://github.com/user-attachments/assets/68082f35-3713-46e7-800a-0d0bea931214" />

we'll add the below mentioned policy
```
allow service blockstorage to use keys in compartment hub-compute-and-storage-compartment
```
<img width="944" height="470" alt="image" src="https://github.com/user-attachments/assets/02ec5dc7-1775-4cb2-9f22-42cfec2baee8" />

Step 3- Now let's try to Assign master encryption key

<img width="763" height="423" alt="image" src="https://github.com/user-attachments/assets/c6e3d4ed-6883-4dca-b8eb-e514b151dddf" />
<img width="958" height="482" alt="image" src="https://github.com/user-attachments/assets/cf54f902-1e0d-435b-8733-47910230b57c" />
