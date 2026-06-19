## 📌 Overview
**Network Visualizer** is an Oracle Cloud Infrastructure (OCI) networking tool that enables administrators to **graphically view, analyze, and troubleshoot** network topology.
It provides a visual representation of how OCI networking components are connected, helping engineers quickly understand traffic flow and identify issues.

## 🧭 What Network Visualizer Displays
Network Visualizer provides insights into the following OCI components:
* Virtual Cloud Networks (VCNs)
* Subnets
* Route Tables
* Security Lists & Network Security Groups (NSGs)
* Internet Gateway (IGW)
* VPN & FastConnect connections
* Compute instances and related resources

### 🎯 Use Cases

**1. Visualize Complete Network Architecture**
* Provides a **centralized graphical view** of the entire OCI network.
* Helps understand complex environments with multiple VCNs and hybrid connectivity.

**2. Verify Connectivity Between Resources**
* Enables validation of connectivity between resources such as:
  * VM → VM
  * VM → On-Premise
  * Cross-VCN communication
* Confirms if routing and security rules allow communication.

**3. Identify Routing Issues**
Helps detect misconfigurations such as:

* Missing route rules
* Incorrect route table entries
* Improper gateway configurations

**4. Troubleshoot Network Communication Problems**

Useful for diagnosing issues related to:

* Security Lists and NSGs blocking traffic
* Incorrect route tables
* Gateway misconfigurations
 
Provides a visual approach to isolate the root cause quickly.

### ✅ Benefits

* Faster troubleshooting and root cause analysis
* Improved visibility of network topology
* Reduced configuration errors
* Simplifies auditing and review processes
* Helpful for onboarding new team members

## 🛠️ When to Use Network Visualizer
Use Network Visualizer in scenarios such as:

* Connectivity failures between resources
* Hybrid cloud network debugging
* Post-deployment architecture validation
* Security rule verification
* Routing path analysis

<img width="666" height="491" alt="image" src="https://github.com/user-attachments/assets/8c1e1598-dbf1-4606-9c83-4eb5599a6224" />

## 🪜 Step-by-Step Usage Guide

Step 1- Navigate to Network Visualizer via Networking → Network Command Center → Network Visualizer

<img width="946" height="440" alt="image" src="https://github.com/user-attachments/assets/b54402ac-bd59-43de-b769-32c68e11b444" />

Step 2- Choose the compartment where your resources are located

<img width="922" height="465" alt="image" src="https://github.com/user-attachments/assets/55f45118-a4f0-4753-b79a-693acd8d735a" />

Step 3- Now, a visual representation of your network topology will be presented.

<img width="667" height="430" alt="image" src="https://github.com/user-attachments/assets/16c25547-442c-41f9-b79c-1bc58d076d2a" />
<img width="616" height="445" alt="image" src="https://github.com/user-attachments/assets/0f2b6194-ca3a-475a-a652-725821e81a25" />

### ⚠️ Limitation

Network Visualizer provides a **graphical view** of network topology and component relationships; however, it does not perform **packet-level path validation** ❌.

For detailed **reachability testing and path analysis** 🔍, OCI offers a separate tool called **Path Analyzer** ✅.


