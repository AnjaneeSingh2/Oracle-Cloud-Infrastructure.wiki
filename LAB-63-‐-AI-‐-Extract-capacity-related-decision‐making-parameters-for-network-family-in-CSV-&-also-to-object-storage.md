<html>
<body>
<!--StartFragment--><html><head></head><body><h1>OCI Network Inventory Script</h1>
<p>Tenancy-wide inventory of OCI networking resources (VCNs and everything attached to them), exported to CSV and uploaded to Object Storage — plus automatic detection of duplicate/overlapping CIDR blocks.</p>
<h2>What it does</h2>
<p>Run from <strong>OCI Cloud Shell</strong>, this script:</p>
<ol>
<li>Enumerates every compartment in the tenancy (or a single compartment subtree, if configured that way).</li>
<li>Scans every subscribed region (or just the home region, if configured that way).</li>
<li>Collects all networking resources in each compartment/region.</li>
<li>Writes the results to a CSV.</li>
<li>Analyzes VCN and Subnet CIDR blocks for exact duplicates or overlaps across different VCNs.</li>
<li>Writes a second CSV listing any overlap issues found.</li>
<li>Uploads both CSVs to a specified Object Storage bucket.</li>
</ol>
<h2>Resources collected</h2>

Category | Resource types
-- | --
Core VCN | VCN, Subnet, Route Table, Security List, Network Security Group, DHCP Options
Gateways | Internet Gateway, NAT Gateway, Service Gateway, Local Peering Gateway, Remote Peering Connection
Connectivity | DRG, DRG Attachment, CPE, IPSec Connection, FastConnect Virtual Circuit
Addressing | Public IP, BYOIP Range, VLAN
Load balancing | Load Balancer, Network Load Balancer


<p><strong>Note:</strong> Subnets within the <em>same</em> VCN are never flagged — OCI itself prevents overlapping subnets inside one VCN. This check only flags conflicts <em>between different VCNs</em>, which matters for VCN peering, DRG-based transit routing, and on-prem connectivity.</p>
<h2>Troubleshooting</h2>
<ul>
<li><strong>Bucket name can't be resolved automatically</strong> — set <code>BUCKET_NAME</code> explicitly and rerun.</li>
<li><strong><code>[warn] list_xxx failed: ...</code> messages</strong> — usually a missing IAM policy for that resource type/compartment, or a service not available in that region. The script logs a warning and continues rather than failing the whole run.</li>
<li><strong>Script takes a long time</strong> — expected for large tenancies with many compartments/regions; each resource type is a separate paginated API call per compartment per region.</li>
</ul>
<h2>Maintenance</h2>
<ul>
<li>Uses the OCI Python SDK, pre-installed in Cloud Shell.</li>
<li>If Oracle adds new networking resource types you want tracked, add a <code>safe_list(...)</code> call and a corresponding <code>row(...)</code> append in <code>collect_region_resources()</code>.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>

<img width="770" height="273" alt="image" src="https://github.com/user-attachments/assets/92837d90-663e-4481-938d-cd5c480cb84f" />
<img width="631" height="205" alt="image" src="https://github.com/user-attachments/assets/93ff26be-28e0-45c4-b795-8c3382e8f50e" />
<img width="959" height="488" alt="image" src="https://github.com/user-attachments/assets/0ca2fc54-7b45-4b8c-8202-e7e9ab13e84b" />
<img width="950" height="208" alt="image" src="https://github.com/user-attachments/assets/9d334ce4-1340-4437-8e5a-8e25944cc106" />
<img width="950" height="208" alt="image" src="https://github.com/user-attachments/assets/fc4553c1-f1b7-4e92-b817-b1756978a4cf" />

**Note : For python script refer to codes section and the file is named as oci_vcn_inventory.py**