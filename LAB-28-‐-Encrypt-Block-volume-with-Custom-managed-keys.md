## To Encrypt Block volume with Custom managed keys

## 🟢 Case-A: Assigning Keys at Provisioning (The Standard)

While creating boot volume we can assign Custom managed keys

<img width="955" height="270" alt="image" src="https://github.com/user-attachments/assets/23eac4d7-2a21-4679-b48c-40ff0230960b" />
<img width="749" height="185" alt="image" src="https://github.com/user-attachments/assets/fa682f77-8531-4cf0-97a7-2f3d394036cd" />
<img width="938" height="176" alt="image" src="https://github.com/user-attachments/assets/8ba3e2e2-e3e9-4808-90f6-16d60997a0ed" />
<img width="950" height="320" alt="image" src="https://github.com/user-attachments/assets/ed285efe-21f1-4381-b968-b9cce263e73b" />
<img width="785" height="389" alt="image" src="https://github.com/user-attachments/assets/2b29fe2d-6b4c-41bd-8efa-a9e6fae2c306" />

## ⚠️ Case-B: Replacing Oracle-Managed Keys via Vault (The Fix)

To Replace oracle managed keys with vault(custom) keys

Navigate to volume details page and click on the option Assign

<img width="920" height="410" alt="image" src="https://github.com/user-attachments/assets/c426e8b6-abfa-411c-8190-f413930aea91" />
<img width="764" height="434" alt="image" src="https://github.com/user-attachments/assets/5353d3ef-c1e8-4731-8afa-1a392b3439a0" />

Now, vault key has assigned to block volume.
<img width="898" height="409" alt="image" src="https://github.com/user-attachments/assets/07856e20-734c-423c-91fd-ec24a381c1b5" />

## Architectural Choice: Case-A vs Case-B

When deploying secure boot volumes, you face two potential operational workflows. **Case-A is the ideal, production-grade standard.** Case-B should be reserved strictly as a remediation or disaster recovery workflow.

### Comparison Matrix

| Metric | Case-A (At Creation) | Case-B (Post-Creation Replacement) |
| :--- | :--- | :--- |
| **Operational State** | 🟢 **Ideal Best Practice** | ⚠️ **Remediation Only** |
| **Downtime** | **Zero.** Built natively during initial boot. | **High.** Requires instance shutdown and volume detach. |
| **Complexity** | **Single Step.** Checked via UI or a single Terraform line. | **Multi-Step.** Backup $\rightarrow$ Restore $\rightarrow$ Re-Key $\rightarrow$ Swap. |
| **Storage Cost** | **Baseline.** Pay only for the active boot volume. | **Temporary Double Cost.** Accumulates costs for original disk, backup, and new disk. |
| **Compliance Audit** | **100% Clean.** Secured from block zero. | **Flagged.** Data existed under non-custom keys prior to migration. |

### Detailed Case Analysis

#### 🟢 Case-A: Assigning Keys at Provisioning (The Standard)
In this scenario, the Customer-Managed Key (CMK) is passed to the OCI storage controller *before* the operating system is laid down. 

* **Why it is ideal:** The encryption engine wraps the volume's master key immediately. There is no configuration drift, zero manual disk switching, and zero service interruption. 
* **Automation Friendly:** This maps cleanly to Infrastructure as Code (IaC). In Terraform, it is handled seamlessly inside the `source_details` block of the `oci_core_instance` resource.

#### ⚠️ Case-B: Replacing Oracle-Managed Keys via Vault (The Fix)
Because OCI block storage does not support **live, in-place re-keying**, you cannot simply update an active boot volume's encryption settings. 

* **Why it is problematic:** To execute Case-B, you must clone or back up the entire existing disk, trigger a new volume restoration to inject the CMK, shut down the application server, detach the old block storage, and attach the newly encrypted drive.
* **Risk Factor:** For production database instances or core application clusters, this introduces unnecessary maintenance windows, configuration risk during the disk swap, and temporary storage cost bloat.
