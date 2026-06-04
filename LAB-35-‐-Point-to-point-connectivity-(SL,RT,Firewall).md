# Subject: Unable to Access OCI Instance – Urgent Health Check Report Pending

**Description:**
Until yesterday, I was able to connect to the OCI server instance without any issues. Today, the server is unreachable, and login attempts are failing. This is critical, as a monthly health check report must be sent to clients within the next 30 minutes.
An incident has already been created and required assistance to restore access to the instance so that the health check report can be completed and delivered on time.

As an OCI Engineer I'll follow the below mentioned troubleshooting steps-

# Troubleshooting Guide: Instance Connectivity Issues

This guide outlines the standard operating procedure (SOP) for diagnosing and resolving connection issues to compute instances. Follow these steps sequentially to isolate the root cause.

## Phase 1: Initial Triage & Information Gathering

### 1. Identify Scope & Timeline
* **Action:** Validate the exact duration of the issue with the requestor.
* **Details:** Determine if this is a new deployment issue or a sudden drop in connectivity for an existing instance.

### 2. Gather Network Details
* **Action:** Request the **Source IP** (requestor's public IP) and the **Destination IP** (target instance IP).
* **Action:** Confirm whether the user is attempting to connect via the **Public IP** or **Private IP** (e.g., via VPN/Bastion).

### 3. Check Instance & Region Status
* Verify the instance status in the console. Ensure it is in a `RUNNING` state.
* Check the Cloud Provider Health Dashboard for any active service outages in the target region.

## Phase 2: Network & Port Connectivity Validation

### 4. Basic Network Connectivity (ICMP)

Verify layer 3 connectivity from both the end-user's local machine and the internal network.
```
ping <instance-ip>
```

> ⚠️ Note: If ping fails, ICMP might be blocked by local or cloud firewalls. Proceed to port verification.

### 5. Port Accessibility (Layer 4)

Test if the specific application or management port ``(e.g., 22 for SSH, 1521 for Oracle, 443 for HTTPS)`` is open and listening.

```
telnet <instance-ip> <port>
```

## Phase 3: Cloud Architecture & Policy Verification

### 6. Security Lists (SL) & Network Security Groups (NSG)

* Review the ingress and egress rules attached to the instance's VNIC/Subnet.
* Ensure there is an explicit **Ingress Rule** allowing the **Source IP** on the required **Destination Port**.

### 7. Route Tables

* Inspect the Route Table associated with the instance's subnet.
* Ensure appropriate routing is configured (e.g., an entry pointing `0.0.0.0/0` to the Internet Gateway for public access)

## Phase 4: OS-Level & Credential Verification

### 8. OS-Level Firewall
If cloud-level network checks pass but connection is still refused, check the internal OS firewall (e.g., firewalld for Linux, Windows Advanced Firewall).

Check firewalld status (Linux)

```
systemctl status firewalld
```

Check active allowed ports
```
firewall-cmd --list-all
```
## Phase 5: Communicating Client-Side Issues 

When diagnostics prove the issue lies within the requestor's local environment (PC firewall, local ISP, or corporate endpoint security), use the following guidelines to handle the ticket:

### 1. Provide Evidence (The "Proof of Sanity")

Provide the outputs of the checks we did in Phase 2 and 3:
* Show them the successful internal `ping` or `telnet` results from the instance.
* Confirm that the OCI Region Health dashboard is completely green.

### 2. Use the "Outbound vs. Inbound" Explanation
Explain to the user that their corporate laptop has **Outbound Rules** that restrict what servers they can talk to. 
* *Analogy:* "Our OCI security rules are configured to let you in (Inbound), but your laptop's firewall is blocking your application from reaching out (Outbound)."