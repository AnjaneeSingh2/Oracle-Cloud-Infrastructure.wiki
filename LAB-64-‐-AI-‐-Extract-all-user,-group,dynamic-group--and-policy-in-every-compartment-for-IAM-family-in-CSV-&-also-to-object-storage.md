## Overview

OCI's IAM resources aren't all scoped the same way:

- **Users**, **Groups**, and **Dynamic Groups** are *tenancy-wide* — they don't
  belong to a specific compartment, only to the tenancy (root) itself.
- **Policies** are *compartment-scoped* — a policy lives in whatever
  compartment it was written in, and you must query each compartment
  separately to find all of them.

This script handles both cases: it fetches the tenancy-wide resources once,
walks every compartment under a target compartment to collect policies, and
merges everything into a single CSV, which it then pushes to an Object
Storage bucket for archival/audit purposes.

---

## Prerequisites

1. **Python 3.8+**
2. **OCI Python SDK**
   ```bash
   pip install oci
   ```
3. **Authentication** — one of:
   - A configured `~/.oci/config` file (default profile), *or*
   - Instance Principal auth if running from an OCI compute instance
     (set `USE_INSTANCE_PRINCIPAL = True` in the script)
4. **IAM permissions** — see [[Required IAM Permissions](https://claude.ai/chat/f739fc83-906f-4f49-a919-09960c079611#required-iam-permissions)](#required-iam-permissions) below.

---

## Configuration

All configuration lives at the top of `oci_iam_extract.py`:

```python
TENANCY_OCID = "ocid1.tenancy.oc1..xxxxxxxx"
ROOT_COMPARTMENT_OCID = "ocid1.compartment.oc1..xxxxxxxx"

OBJECT_STORAGE_NAMESPACE = "your_namespace"
BUCKET_OCID = "ocid1.bucket.oc1.iad.xxxxxxxx"

KNOWN_BUCKET_NAME = None   # set this to skip the OCID -> name lookup
USE_INSTANCE_PRINCIPAL = False
OUTPUT_DIR = "./oci_iam_export"
```

| Variable | Purpose |
|---|---|
| `TENANCY_OCID` | Your tenancy's root OCID. Required because tenancy-wide compartment listing and user/group/dynamic-group listing must be called against the tenancy, not a sub-compartment. |
| `ROOT_COMPARTMENT_OCID` | The compartment to start the policy sweep from. Set equal to `TENANCY_OCID` to cover the entire tenancy, or point it at a sub-compartment to scope the run. |
| `OBJECT_STORAGE_NAMESPACE` | Your tenancy's Object Storage namespace. |
| `BUCKET_OCID` | OCID of the destination bucket. The script resolves this to a bucket **name** via Resource Search, since the Object Storage upload API needs a name, not an OCID. |
| `KNOWN_BUCKET_NAME` | Optional shortcut — set the bucket name directly to skip the Resource Search lookup. |
| `USE_INSTANCE_PRINCIPAL` | Set `True` when running from an OCI compute instance instead of a local config file. |

---

## How It Works

```mermaid
flowchart TD
    A[Start] --> B[List all compartments under tenancy]
    B --> C[Filter to target compartment + descendants]
    C --> D[Fetch Users - tenancy-wide]
    C --> E[Fetch Groups - tenancy-wide]
    C --> F[Fetch Dynamic Groups - tenancy-wide]
    C --> G[Fetch Policies - per compartment]
    D --> H[Write CSVs]
    E --> H
    F --> H
    G --> H
    H --> I[Resolve bucket name from OCID]
    I --> J[Upload combined CSV to Object Storage]
    J --> K[Done]
```

**Key implementation detail:** the OCI API's `list_compartments` call only
allows `compartment_id_in_subtree=True` when the `compartment_id` argument
*is the tenancy OCID*. You cannot request the subtree of an arbitrary
sub-compartment directly. To work around this, the script:

1. Fetches the **entire** tenancy-wide compartment list in one call.
2. Builds a parent → children map from each compartment's `compartment_id`
   field.
3. Runs a breadth-first search starting at `ROOT_COMPARTMENT_OCID` to collect
   just that compartment and everything nested beneath it.

---

## Usage

```bash
python3 oci_iam_extract.py
```

Example output:

```
Listing all compartments under the tenancy...
  -> found 14 compartments (including root).
Fetching users (tenancy-wide resource)...
  -> wrote 42 rows to ./oci_iam_export/users.csv
Fetching groups (tenancy-wide resource)...
  -> wrote 18 rows to ./oci_iam_export/groups.csv
Fetching dynamic groups (tenancy-wide resource)...
  -> wrote 6 rows to ./oci_iam_export/dynamic_groups.csv
Fetching policies for every compartment (this may take a while)...
  -> wrote 31 rows to ./oci_iam_export/policies.csv
  -> wrote 97 rows to ./oci_iam_export/all_iam_resources.csv
Resolving bucket name from bucket OCID via Resource Search...
  -> resolved bucket name: my-iam-export-bucket
Uploading ./oci_iam_export/all_iam_resources.csv to bucket 'my-iam-export-bucket' as 'iam_export/all_iam_resources_20260918_132430.csv'...
  -> upload complete.

Done.
Summary: 42 users, 18 groups, 6 dynamic groups, 31 policies across 14 compartments.
```

---

## Output Files

All written to `OUTPUT_DIR` (default `./oci_iam_export/`):

| File | Contents |
|---|---|
| `users.csv` | All tenancy users |
| `groups.csv` | All tenancy groups |
| `dynamic_groups.csv` | All dynamic groups, including their matching rule |
| `policies.csv` | All policies across the compartment subtree, including statements |
| `all_iam_resources.csv` | Combined file — this is the one uploaded to Object Storage |

**Common CSV columns:**

| Column | Description |
|---|---|
| `resource_type` | `User`, `Group`, `DynamicGroup`, or `Policy` |
| `compartment_id` / `compartment_name` | Where the resource lives (tenancy for Users/Groups/Dynamic Groups) |
| `id` | OCID of the resource |
| `name` | Display name |
| `description` | Description field, if set |
| `lifecycle_state` | e.g. `ACTIVE` |
| `time_created` | Creation timestamp |
| `email` | User email (Users only) |
| `extra` | Matching rule (Dynamic Groups) or policy statements (Policies) |

---

## Required IAM Permissions

The identity running this script needs, at minimum:

```
Allow group <YourGroup> to inspect compartments in tenancy
Allow group <YourGroup> to read users in tenancy
Allow group <YourGroup> to read groups in tenancy
Allow group <YourGroup> to read dynamic-groups in tenancy
Allow group <YourGroup> to read policies in tenancy
Allow group <YourGroup> to use resource-search in tenancy
Allow group <YourGroup> to manage objects in compartment <bucket-compartment> where target.bucket.name = '<bucket-name>'
```

Adjust the last statement to your actual bucket's compartment/name, or scope
it more tightly with a bucket-name condition.

<img width="835" height="235" alt="image" src="https://github.com/user-attachments/assets/84e87ce7-f21c-4603-aff3-f46d048d898c" />
<img width="959" height="451" alt="image" src="https://github.com/user-attachments/assets/60c0ca05-8786-4e81-8b22-4bc1536df276" />
<img width="941" height="337" alt="image" src="https://github.com/user-attachments/assets/b2365b70-67bd-492d-a0e5-c388e28c0173" />

**Note : For python script refer to codes section and the file is named as oci_iam_extract.py**

