<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Overview</h1>
<p><code>oci_compute_storage_to_csv.py</code> builds a point-in-time inventory of Oracle Cloud Infrastructure (OCI) resources and delivers it as a CSV file in Object Storage — useful for capacity reporting, audits, or feeding a BI/dashboard tool.</p>
<h2>What it collects</h2>

Resource type | Source API | Notes
-- | -- | --
Compute instances | ComputeClient.list_instances | shape, OCPUs, memory, state, AD, image, created time
Block volumes | BlockstorageClient.list_volumes | size, state, AD
Boot volumes | BlockstorageClient.list_boot_volumes | size, state, AD (listed per-AD, since the API requires it)


<h2>Scope</h2>
<p>By default the script scans the <strong>entire tenancy</strong>: it enumerates every ACTIVE compartment (including nested ones) under the tenancy root and pulls data from each one. This can be narrowed to a single compartment with <code>--scope single</code>.</p>
<h2>Output</h2>
<ul>
<li>A local CSV file (default: <code>oci_inventory.csv</code>)</li>
<li>The same file uploaded to a named Object Storage bucket, with a timestamped object name (e.g. <code>oci_inventory_20260918T120000Z.csv</code>) unless you override it with <code>--object-name</code></li>
</ul>
<h2>Why CSV + Object Storage</h2>
<p>CSV keeps the output portable (Excel, BI tools, <code>pandas</code>, etc.), and pushing it to Object Storage means the inventory can be picked up by a scheduled job (e.g. OCI Functions, a cron job, a data pipeline) without needing to keep the script's output on local disk.</p></body></html><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Setup</h1>
<h2>Prerequisites</h2>
<ul>
<li>Python 3.8+</li>
<li>The OCI Python SDK:
<pre><code class="language-bash">pip install oci --break-system-packages
</code></pre></li>
<li>An identity with read access to Compute, Block Storage, Identity (compartments), and Object Storage (see <a href="https://claude.ai/chat/IAM-Policies">IAM Policies</a>)</li>
</ul>
<h2>Authentication</h2>
<p>The script supports two auth modes via <code>--auth</code>:</p>

Mode | When to use | Notes
-- | -- | --
config (default) | Local machine, laptop, or OCI Cloud Shell | Reads ~/.oci/config. Cloud Shell auto-populates this with a delegation token tied to your user — no manual setup needed there.
instance_principal | Running directly on an OCI Compute instance | Uses the VM's own identity via InstancePrincipalsSecurityTokenSigner; no config file needed.


<blockquote>
<p>Note: <code>--compartment-id</code> is still used for two things even in tenancy scope: it's the fallback target for <code>--scope single</code>, and it's the compartment the script checks first when resolving a bucket name from <code>--bucket-ocid</code> (only relevant if you don't pass <code>--bucket-name</code> directly).</p>
</blockquote>
<h2>Installing the script</h2>
<p>Copy <code>oci_compute_storage_to_csv.py</code> into your working directory (Cloud Shell home, a VM, or a CI runner) and run it directly with <code>python3</code>.</p></body></html><!--EndFragment-->
</body>
</html># Setup

## Prerequisites

- Python 3.8+
- The OCI Python SDK:
  ```bash
  pip install oci --break-system-packages
  ```
- An identity with read access to Compute, Block Storage, Identity (compartments), and Object Storage (see [[IAM Policies](https://claude.ai/chat/IAM-Policies)](IAM-Policies))

# IAM Policies

The identity running this script (a user via `~/.oci/config`, or a Compute instance via Instance Principal) needs read access across the tenancy, since the default scan visits every compartment.

## Minimum policy set (tenancy-wide scan)

```
Allow group <your-group> to inspect compartments in tenancy
Allow group <your-group> to read instance-family in tenancy
Allow group <your-group> to read volume-family in tenancy
Allow group <your-group> to manage objects in compartment <bucket-compartment> where target.bucket.name='capacity-metrics-prod'
```

If you'd rather not grant `manage objects`, the narrower verb for just writing is:
```
Allow group <your-group> to use objects in compartment <bucket-compartment> where target.bucket.name='capacity-metrics-prod'
```
(`use` covers `PUT`/`GET` on existing objects; `manage` is needed only if you also want the script's identity to create/delete buckets.)

## Instance Principal variant

If running with `--auth instance_principal`, target the instance (or a dynamic group containing it) instead of a user group:

```
Allow dynamic-group <your-dynamic-group> to inspect compartments in tenancy
Allow dynamic-group <your-dynamic-group> to read instance-family in tenancy
Allow dynamic-group <your-dynamic-group> to read volume-family in tenancy
Allow dynamic-group <your-dynamic-group> to use objects in compartment <bucket-compartment> where target.bucket.name='capacity-metrics-prod'
```

## Single-compartment scope

If you only ever run with `--scope single`, you can scope all of the above to one compartment instead of `tenancy`:

```
Allow group <your-group> to read instance-family in compartment <compartment-name>
Allow group <your-group> to read volume-family in compartment <compartment-name>
```
## Authentication

The script supports two auth modes via `--auth`:

| Mode | When to use | Notes |
|---|---|---|
| `config` (default) | Local machine, laptop, or **OCI Cloud Shell** | Reads `~/.oci/config`. Cloud Shell auto-populates this with a delegation token tied to your user — no manual setup needed there. |
| `instance_principal` | Running directly on an OCI Compute instance | Uses the VM's own identity via `InstancePrincipalsSecurityTokenSigner`; no config file needed. |

## Defaults baked into the script

These match this tenancy's environment, so most runs need no flags at all:

| Flag | Default value |
|---|---|
| `--tenancy-id` | `ocid1.tenancy.oc1..aaaaaaaabu6k373dxjtdouaasv5gsg2ra2eqgftnmy52sf7ozj2wytiwjdyq` |
| `--compartment-id` | `ocid1.compartment.oc1..aaaaaaaamcz6yw4hx3ld5tg26amea6gr2lacarkp2jqresgoke6kw5b6ex5q` |
| `--namespace` | `idsna7fjvtua` |
| `--bucket-ocid` | `ocid1.bucket.oc1.iad.aaaaaaaavpbbldkt4go6fy2tnb4vum5v6p3ncdljjru25fmfzjykvqesjijq` |
| `--bucket-name` | `capacity-metrics-prod` |
| `--scope` | `tenancy` |
| `--auth` | `config` |
| `--output-file` | `oci_inventory.csv` |

> Note: `--compartment-id` is still used for two things even in tenancy scope: it's the fallback target for `--scope single`, and it's the compartment the script checks first when resolving a bucket name from `--bucket-ocid` (only relevant if you don't pass `--bucket-name` directly).

## Installing the script

Copy `oci_compute_storage_to_csv.py` into your working directory (Cloud Shell home, a VM, or a CI runner) and run it directly with `python3`.

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Usage</h1>
<h2>Basic run (all defaults)</h2>
<p>Scans the whole tenancy and uploads to <code>capacity-metrics-prod</code>:</p>
<pre><code class="language-bash">python3 oci_compute_storage_to_csv.py
</code></pre>
<h2>Full flag reference</h2>

Flag | Default | Description
-- | -- | --
--tenancy-id | (this tenancy) | Tenancy OCID, used for reference/logging and as the root for tenancy-wide scans.
--compartment-id | (set) | Compartment OCID used when --scope single, and for bucket-name resolution.
--scope | tenancy | tenancy scans the root + every nested ACTIVE compartment. single scans only --compartment-id.
--namespace | idsna7fjvtua | Object Storage namespace.
--bucket-ocid | (set) | Bucket OCID, used to resolve a bucket name if --bucket-name isn't given.
--bucket-name | capacity-metrics-prod | Target bucket name. Skips OCID resolution when set.
--region | (from config/instance) | Override the OCI region, e.g. us-ashburn-1.
--auth | config | config or instance_principal. See Setup.
--profile | DEFAULT | Profile name in ~/.oci/config (ignored for instance_principal).
--output-file | oci_inventory.csv | Local CSV filename.
--object-name | (timestamped) | Object name in the bucket. Defaults to oci_inventory_<UTC timestamp>.csv.


<h2>Examples</h2>
<p>Scan only one compartment instead of the whole tenancy:</p>
<pre><code class="language-bash">python3 oci_compute_storage_to_csv.py --scope single --compartment-id ocid1.compartment.oc1..xxxx
</code></pre>
<p>Run from a Compute instance using its own identity:</p>
<pre><code class="language-bash">python3 oci_compute_storage_to_csv.py --auth instance_principal
</code></pre>
<p>Use a specific object name instead of the timestamped default:</p>
<pre><code class="language-bash">python3 oci_compute_storage_to_csv.py --object-name inventory/2026-09-18.csv
</code></pre>
<p>Target a different bucket by name (skips OCID lookup entirely):</p>
<pre><code class="language-bash">python3 oci_compute_storage_to_csv.py --bucket-name my-other-bucket
</code></pre></body></html><!--EndFragment-->
</body>
</html># Usage

## Basic run (all defaults)

Scans the whole tenancy and uploads to `capacity-metrics-prod`:

```bash
python3 oci_compute_storage_to_csv.py
```

## Full flag reference

| Flag | Default | Description |
|---|---|---|
| `--tenancy-id` | (this tenancy) | Tenancy OCID, used for reference/logging and as the root for tenancy-wide scans. |
| `--compartment-id` | (set) | Compartment OCID used when `--scope single`, and for bucket-name resolution. |
| `--scope` | `tenancy` | `tenancy` scans the root + every nested ACTIVE compartment. `single` scans only `--compartment-id`. |
| `--namespace` | `idsna7fjvtua` | Object Storage namespace. |
| `--bucket-ocid` | (set) | Bucket OCID, used to resolve a bucket name if `--bucket-name` isn't given. |
| `--bucket-name` | `capacity-metrics-prod` | Target bucket name. Skips OCID resolution when set. |
| `--region` | (from config/instance) | Override the OCI region, e.g. `us-ashburn-1`. |
| `--auth` | `config` | `config` or `instance_principal`. See [[Setup](https://claude.ai/chat/Setup)](Setup). |
| `--profile` | `DEFAULT` | Profile name in `~/.oci/config` (ignored for `instance_principal`). |
| `--output-file` | `oci_inventory.csv` | Local CSV filename. |
| `--object-name` | (timestamped) | Object name in the bucket. Defaults to `oci_inventory_<UTC timestamp>.csv`. |

## Examples

Scan only one compartment instead of the whole tenancy:
```bash
python3 oci_compute_storage_to_csv.py --scope single --compartment-id ocid1.compartment.oc1..xxxx
```

Run from a Compute instance using its own identity:
```bash
python3 oci_compute_storage_to_csv.py --auth instance_principal
```

Use a specific object name instead of the timestamped default:
```bash
python3 oci_compute_storage_to_csv.py --object-name inventory/2026-09-18.csv
```

Target a different bucket by name (skips OCID lookup entirely):
```bash
python3 oci_compute_storage_to_csv.py --bucket-name my-other-bucket
```

<img width="886" height="235" alt="image" src="https://github.com/user-attachments/assets/7eab8ca4-382f-4e4f-9c1c-f8f4eca61160" />
<img width="777" height="83" alt="image" src="https://github.com/user-attachments/assets/8baa6c6a-27b1-4451-b7a9-c240f3f9c776" />
<img width="760" height="38" alt="image" src="https://github.com/user-attachments/assets/4a28a220-e636-4cc8-900f-6f1f52c4fee2" />

<img width="959" height="478" alt="image" src="https://github.com/user-attachments/assets/e8ecb6ad-3c1e-4a81-a7ce-b3a94c0b0662" />
<img width="947" height="338" alt="image" src="https://github.com/user-attachments/assets/b8745e07-bf41-4177-82fc-7d8e5d522746" />
<img width="931" height="140" alt="image" src="https://github.com/user-attachments/assets/480707f7-895e-4322-a9db-546768ce115a" />

What we did ?

# Changelog

## v3 — Tenancy-wide scan
- Added `get_all_compartments()` to recursively enumerate every ACTIVE compartment under the tenancy root.
- Added `--scope` flag (`tenancy` default, `single` for the old one-compartment behavior).
- Added `compartment_id` and `compartment_name` columns to every CSV row.
- Per-compartment fetch loop now catches `oci.exceptions.ServiceError` and skips inaccessible compartments with a warning instead of crashing.
- Availability domains are now fetched once against the tenancy (ADs are region-wide, not compartment-scoped) and reused across all compartments.

## v2 — Bucket name resolution fix
- Fixed `AttributeError: 'BucketSummary' object has no attribute 'id'` by resolving bucket OCID → name through `get_bucket` per bucket, since `list_buckets` doesn't return OCIDs.
- Set `--bucket-name` default to `capacity-metrics-prod` so the resolution step can be skipped entirely on this tenancy.

## v1 — Initial script
- Fetches Compute instances (shape, OCPUs, memory, state, AD, image, created time).
- Fetches Block Volumes and Boot Volumes (size, state, AD).
- Writes combined results to a local CSV.
- Uploads the CSV to an Object Storage bucket with a timestamped object name.
- Supports `config` and `instance_principal` auth modes.
- Defaults pre-filled for this tenancy: tenancy OCID, compartment OCID, namespace, bucket OCID.

**Note : For python script refer to codes section and the file is named as oci_compute_storage_to_csv.py**
