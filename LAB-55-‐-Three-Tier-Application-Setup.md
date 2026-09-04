## Multi-Tier Application Architectures: Evolution, Design, and Cyber Security

Application architecture has evolved continuously over the decades, driven by increasing demands for scalability, maintainability, high availability, and multi-layered security. Understanding the historical progression from monolithic single-tier systems to modern, isolated multi-tier cloud environments highlights why modern network security practices and architectural boundaries exist today.

## Evolution of Tiered Application Architecture

### 1st Tier Architecture (Monolithic Single-System Architecture)

In a **1st Tier Architecture**, all core software components—**the Presentation (User Interface)**, **Business Logic (Processing)**, and **Database Layer (Data Persistence)**—reside on the exact same physical or virtual machine.

```
┌───────────────────────────────────────────────────────────┐
│                 Single Machine / Host                     │
│  ┌──────────────────┐ ┌────────────────┐ ┌─────────────┐  │
│  │ User Interface   │ │ Business Logic │ │ Database    │  │
│  └──────────────────┘ └────────────────┘ └─────────────┘  │
└───────────────────────────────────────────────────────────┘
```
* **How It Works**: The user interacts directly with a single local or server application that executes business functions and reads/writes to a local database file or local engine. Early mainframe applications, desktop tools like Microsoft Access, and single-executable terminal software are classic examples.

* **Advantages**: Extremely fast execution time for local operations due to zero network latency between layers; minimal network setup or infrastructure complexity.

* **Disadvantages**: Highly monolithic, near-zero horizontal scalability, single point of failure (if the hardware or operating system crashes, the whole system fails), and poor security isolation. Compromising the local host yields unrestricted direct access to raw database files.

### 2nd Tier Architecture (Client-Server Architecture)

Introduced during the late 1980s and 1990s, the **2nd Tier Architecture** explicitly split the application environment into two distinct hardware layers over a **local area network (LAN)**: a **Client Machine and a Database Server**.

```
┌───────────────────────────┐                ┌───────────────────────────┐
│       Client Machine      │                │      Database Server      │
│  ┌─────────────────────┐  │  DB Connection │  ┌─────────────────────┐  │
│  │ UI + App Logic      │  │ ─────────────> │  │ Database Layer      │  │
│  └─────────────────────┘  │  (Port 3306/1521) │  └─────────────────────┘  │
└───────────────────────────┘                └───────────────────────────┘
```

* **How It Works**: Applications were divided into two main deployment models:
  *  **Fat Client (Heavy Client)**: The client workstation hosted both the user interface and the business logic execution engine. The client application opened a direct network session (e.g., via ODBC/JDBC) to query a centralized database server.
  * **Thin Client**: The client workstation rendered only basic input/output screens, pushing business calculations onto the database server using stored procedures, triggers, and SQL functions.
* **Advantages**: Centralized data storage across multiple simultaneous user workstations; improved data integrity and easier database backup routines compared to 1st Tier systems.
* **Disadvantages**: Significant security vulnerabilities caused by clients establishing direct database connections; scaling issues as hundreds of direct DB connection sockets overwhelmed database memory; high maintenance costs requiring application updates to be manually installed on every client machine.

### 3rd Tier Architecture (Decoupled Web-Based Architecture)

Emerging in the late 1990s alongside the growth of internet technology, the **3rd Tier Architectur**e inserted an explicit, dedicated **Application Tier** between the presentation interface and the database layer.

```
┌──────────────────┐        ┌──────────────────┐        ┌──────────────────┐
│ Presentation Tier│        │ Application Tier │        │  Database Layer  │
│ (User Interface) │ ─────> │ (Business Logic) │ ─────> │ (Data Persistence│
└──────────────────┘        └──────────────────┘        └──────────────────┘
```
* **How It Works**: The user interface is completely decoupled from the data persistence layer. The Presentation Tier accepts incoming user inputs and passes requests to the Application Tier over HTTP/REST APIs. The Application Tier processes rules, authenticates operations, runs calculations, and securely executes isolated queries against the Database Layer.
* **Advantages**: Superior physical and logical separation of concerns; granular horizontal scaling (each tier can be scaled independently using load balancers); enhanced security perimeter (the Database Layer is hidden in private networks and never exposed to public internet endpoints).
* **Disadvantages**: Increased design complexity; potential network latency between inter-tier network hops; requires robust network routing, firewall policies, and distributed system management.

### Detailed 3-Tier Cloud Architecture Reference Design

In modern public and private cloud environments (AWS, Azure, GCP, OCI), 3-tier architecture is instantiated through explicit Virtual Private Clouds (VPC) / Virtual Cloud Networks (VCN), segmented subnets, and fine-grained security rule groups.

```
[ User Requests / Internet ]
                                          │
                                          ▼ (Port 80/443)
┌──────────────────────────────────────────────────────────────────────────────────┐
│ PRESENTATION TIER (Web/Public Layer)                                             │
│  ├── Subnet Type: Public Subnet (Internet Gateway Route)                         │
│  ├── Ingress Control: Public Load Balancer (ALB / NLB)                           │
│  └── Edge Hosts: Web Servers (Nginx, Apache), CDN Edge Nodes                     │
└─────────────────────────────────────────┬────────────────────────────────────────┘
                                          │
                                          ▼ (Restricted Inter-Subnet Traffic)
┌──────────────────────────────────────────────────────────────────────────────────┐
│ APPLICATION TIER (Logic/Private Layer)                                           │
│  ├── Subnet Type: Private Subnet (NAT Gateway Egress Only)                       │
│  ├── Service Routing: Internal Load Balancer / Kubernetes Ingress Controllers    │
│  └── Compute Runtime: Virtual Machines, Container Pods, Serverless Functions     │
└─────────────────────────────────────────┬────────────────────────────────────────┘
                                          │
                                          ▼ (Strict Database Protocol Traffic)
┌──────────────────────────────────────────────────────────────────────────────────┐
│ DATABASE LAYER (Persistence/Isolated Layer)                                      │
│  ├── Subnet Type: Fully Isolated Private Subnet (No Direct Egress/Ingress Route) │
│  ├── Core Systems: Managed Relational Databases (RDS, Oracle), NoSQL Clusters    │
│  └── Cache Systems: In-Memory Redis, Memcached Clusters                          │
└──────────────────────────────────────────────────────────────────────────────────┘
```

### Layer Deep-Dive Breakdown

**1. Presentation Tier (Web/Public Layer)**

The Presentation Tier acts as the single point of entry ("front door") for all public inbound client traffic. Its primary responsibility is accepting external client connections, rendering static visual resources, terminating SSL/TLS encryption, and forwarding application calls downstream.

* **Networking Components**:
  * **Public Subnet**: A network segment mapped with an active route table targeting an Internet Gateway (IGW).
  * **Internet Gateway (IGW)**: Provides bidirectionally addressable routing between public internet IP addresses and the cloud network.
  * **Public Load Balancer**: Receives all external user traffic. It serves as the single public-facing endpoint, masking all internal application backend IP addresses.
* **Infrastructure Components**: Web servers (Nginx, Apache HTTP Server), Content Delivery Network (CDN) edge locations, and Web Application Firewalls (WAF).

* Security & Firewall Rules:
  * Inbound: Accept traffic strictly on **Port 80 (HTTP)** and **Port 443 (HTTPS)** from `0.0.0.0/0` (any IP).
  * Outbound: Forward requests strictly to the Application Tier's Internal Load Balancer or compute security group.

**2. Application Tier (Logic/Private Layer)**

The Application Tier serves as the engine room of the system. It encapsulates all operational rules, processes application workflows, handles authentication/authorization, executes computational logic, and orchestrates data interactions.

* **Networking Components**:
   * **Private Subnet**: Network segments configured with no direct routes to an Internet Gateway.
   * **NAT Gateway (Network Address Translation)**: Allows private app instances to send outbound requests (e.g., operating system patches, software updates) without allowing incoming connections from the open internet.
   * **Service Gateway / Endpoints**: Cloud-native endpoints enabling private communication to object storage or key management services over the cloud network backbone without traversing the internet.
* **Infrastructure Components**: Compute instances (AWS EC2, Compute VMs), Kubernetes container nodes (EKS, GKE), Serverless functions (AWS Lambda), and Internal Load Balancers.
* Security & Firewall Rules:
   * Inbound: Strictly limited to traffic coming only from the Presentation Tier’s explicit subnet CIDR block or designated Load Balancer Security Group.
   * Outbound: Allowed to send requests to the Database Layer on specific database port bindings.

**3. Database Layer (Data Persistence Layer)**

The Database Layer is the innermost tier dedicated exclusively to long-term data management, state persistence, relational indexing, and operational querying.

* **Networking Components**:
  * **Isolated Database Subnet**: The most restricted network zone in the entire infrastructure. It lacks any route to Internet Gateways, NAT Gateways, or external networks.
  * **Private Database Endpoints**: Non-routable internal IP addresses or private DNS names (e.g., db.internal.vpc) that cannot be resolved outside the VPC boundary.
* **Infrastructure Components**: Managed relational database services (Amazon RDS, Oracle Autonomous DB, PostgreSQL clusters), NoSQL engines (MongoDB, Cassandra), and distributed caches (Redis, Memcached).
* **Security & Firewall Rules**:
  * Inbound: Highly restrictive access permitted exclusively from the Application Tier's security group on explicit database service ports (e.g., **Port 3306 for MySQL, Port 5432 for PostgreSQL, Port 1521 for Oracle)**.
  * Outbound: Denied by default; no internet or broad VPC access permitted.

## Architectural Requirements for Cloud Implementation

To reliably implement a modern 3-tier cloud application, the infrastructure must meet the following baseline operational requirements:

**1. VPC Network Segmentation**: A main virtual network with a wide CIDR allocation (e.g., 10.0.0.0/16) divided into subnets across at least two Availability Zones (AZs) for high availability and redundancy.

**2. Stateless Logic Tier Design**: Application Tier instances should remain stateless, storing session information in centralized memory caches (e.g., Redis) or within the Database Layer. This allows auto-scaling groups to destroy or instantiate servers dynamically based on demand.

**3. IAM Least-Privilege Policies**: Micro-level Identity and Access Management (IAM) role assignments ensuring application runtime environments hold minimal permissions necessary to perform their exact tasks.

**4. Strict Network Access Control Lists (NACLs) & Security Groups**: Statefully enforced firewall rules operating as isolation parameters between each distinct tier.

## Famous cyber attack on 1st Tier and 2nd Tier Applications

**1. Named Attacks & Malware Targeting 1st Tier Architectures (Single-Host Systems)**

* In 1st-tier architectures, the entire system (UI, logic, and database) sits on one machine. Attacks focus on taking over the local operating system or encrypting/exfiltrating local database files directly.

* **CryptoLocker (and WannaCry) Ransomware**: Ransomware campaigns directly target single-host environments. Once executed, the malware scans the local host's disk drives and instantly encrypts core database files (such as .mdf, .db, .sqlite) alongside system files, locking the entire application.
* **Stuxnet Worm (2010)**: Stuxnet specifically targeted 1st-tier industrial control systems (Siemens SCADA software and local databases running on a single local host). It breached the single host via USB, modified the local program logic, and manipulated physical centrifuges without crossing any network boundary.  
* **Dirty COW (CVE-2016-5195) / Local Privilege Escalation Exploits**: Kernel-level exploits used on single-tier hosts. A low-privilege local user uses this bug to gain root/administrator access over the host OS, giving them instant full read/write access to local application logic and raw database engines.

**2. Named Attacks & Malware Targeting 2nd Tier Architectures (Client-Server Models)**

* In 2nd-tier "fat client" architectures, client workstations directly query exposed database servers over local networks, exposing connection protocols and credentials.
* **SQL Slammer Worm (2003)**: One of the most famous attacks on a 2nd-tier database layer. It exploited a buffer overflow vulnerability directly on Microsoft SQL Server (listening publicly on UDP port 1434). Because the database was directly exposed to client network traffic, Slammer infected 75,000 database servers worldwide in under 10 minutes.
* **Zeus Trojan / Man-in-the-Browser (2007–Present)**: Zeus targets 2nd-tier client software. It infects user client machines and injects memory-scrapers or keyloggers to extract stored database connection strings, passwords, and API tokens compiled directly inside desktop client applications.
* **Night Dragon Attacks (2011)**: A targeted campaign against global energy companies where attackers compromised client workstations, extracted unencrypted database credentials embedded in client applications, and established direct SQL connections to backend database servers to steal proprietary field data.  
* **Direct SQL Injection (SQLi) Exploits (e.g., Automated tools like SQLmap against Client-Server APIs)**: In legacy 2nd-tier setups, client-side applications pass raw SQL strings to the server. Attackers use tools like SQLmap to exploit unvalidated parameters directly on database listeners, altering database tables or dumping complete data stores.

### How 3-Tier Architecture Prevents & Mitigates These Attacks

A 3-tier model prevents mass security failures through Defense-in-Depth—it stops a failure at one tier from immediately bringing down the entire system:

* **Contains the Blast Radius**: If a hacker breaches a web server in the Presentation Tier via an XSS or web shell attack, they are trapped in a public subnet. Firewall rules prevent them from opening direct database connections or reading raw database files.
* **Enforces Centralized Sanitization**: Because all database queries must pass through the Application Tier, developers can enforce parameterized queries, ORMs, and strict input-validation rules in one place to neutralize **SQL Injection** before it hits the database.
* **Hides Database Endpoints**: The Database Layer runs on a private subnet with no public IP address, blocking external brute-force, port-scanning, and automated exploit scanners from discovering database ports like `3306` (MySQL) or `5432` (PostgreSQL).
* **Restricts Privileges via IAM**: In cloud environments, the Presentation Tier is granted zero access permissions to data storage. Only the Application Tier holds restricted roles to interact with specific database tables.

### Web Application Firewall (WAF)

A Web Application Firewall (WAF) is a security barrier designed specifically to protect web applications and APIs from malicious internet traffic.

Unlike standard firewalls that filter general network traffic (ip addresses and ports), a WAF inspects Layer 7 (Application Layer) traffic—analyzing HTTP and HTTPS web requests before they reach your web servers.

**Core Responsibilities**

* **Blocks Common Attacks**: Filters out malicious requests, including SQL Injection (database tampering), Cross-Site Scripting (XSS) (script hijacking), and CSRF.
* **Covers OWASP Top 10**: Delivers a baseline defense against the web's most critical security risks.
* **Stop Malicious Bots**: Blocks credential stuffing, scrapers, and automated botnets.
* **Layer 7 DDoS Protection**: Shields app servers from high-volume HTTP floods intended to crash the application.

**Where It Fits in the Architecture**

A WAF sits directly at the outer edge of your infrastructure as a reverse proxy, filtering incoming requests before they reach your Load Balancer or Application Servers:

<img width="580" height="64" alt="image" src="https://github.com/user-attachments/assets/7ce000a7-24a0-41f3-8c39-f847150d57e3" />

By intercepting attacks early, the WAF prevents malicious traffic from consuming application resources or exploiting code vulnerabilities.

### OCI Application Traffic Flow

```
[ Client / User ]
        │
        │ https://myapplication.com (DNS -> Public IP)
        ▼
 ┌──────────────┐
 │   OCI WAF    │  ◄── Layer 7 Inspection (SQLi, XSS, Bot filtering)
 └──────┬───────┘
        │ (Valid Traffic)
        ▼
 ┌──────────────┐
 │ Public Load  │  ◄── SSL Termination & Health Checks
 │   Balancer   │      (Port 80 / 443 Listener)
 └──────┬───────┘
        │
   [ Internet Gateway / Public Subnet ]
 ═══════╪═════════════════════════════════════════════════ Boundary
   [ VCN / Private Subnets ]
        │
        ├───────────────────────────┐
        ▼                           ▼
 ┌──────────────┐            ┌──────────────┐
 │ App Server 1 │            │ App Server 2 │  (Private App Subnet)
 └──────┬───────┘            └──────┬───────┘
        │                           │
        └─────────────┬─────────────┘
                      │ Security List / NSG Rules
                      │ (Port 1521 / 3306 / 5432)
                      ▼
             ┌─────────────────┐
             │ Database Server │  (Private DB Subnet)
             └─────────────────┘
```

## Create first Application on Bastion server(ITSM Application)

Step 1 -Lets install the application first

```
yum install httpd
```
<img width="959" height="314" alt="image" src="https://github.com/user-attachments/assets/5157e898-4670-4151-b52f-075d09cd13a7" />

Step 2- Verify if apache httpd is running, Stopped or failed.

```
systemctl status httpd
```
<img width="558" height="71" alt="image" src="https://github.com/user-attachments/assets/76b35b7a-4dbe-490e-8dbf-6f117de48c50" />

Step 3- As Apache app is down let's start it.

```
systemctl start httpd
```
<img width="943" height="258" alt="image" src="https://github.com/user-attachments/assets/bdef91d1-2bb8-4883-adbb-73fbf32c954f" />

Step 4- Now let's anable the apache server

```
systemctl enable httpd
```
<img width="926" height="40" alt="image" src="https://github.com/user-attachments/assets/d2ef5574-253e-4018-931e-228b8f434bd3" />

### Steps to Install ITSM App  

1. Login to the web server( Here we are using jump server as web server).
2. Go to html using below command

```
cd /var/www/html
```
<img width="423" height="53" alt="image" src="https://github.com/user-attachments/assets/41d7bd0d-df94-471a-90c7-ea868d3a8ba5" />

3. Create index file and paste python script

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Local ITSM Tool</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, sans-serif;
            background: #f4f4f4;
            color: #333;
        }

        .header {
            background: #2c3e50;
            color: white;
            padding: 1rem 2rem;
            box-shadow: 0 2px 4px rgba(0,0,0,0.1);
        }

        .header h1 {
            font-size: 1.5rem;
            font-weight: 500;
        }

        .nav {
            background: #34495e;
            padding: 0.5rem 2rem;
            display: flex;
            gap: 1rem;
            box-shadow: 0 2px 4px rgba(0,0,0,0.1);
        }

        .nav button {
            background: transparent;
            color: white;
            border: none;
            padding: 0.75rem 1.5rem;
            cursor: pointer;
            font-size: 0.95rem;
            border-radius: 4px;
            transition: background 0.3s;
        }

        .nav button:hover {
            background: rgba(255,255,255,0.1);
        }

        .nav button.active {
            background: #3498db;
        }

        .container {
            max-width: 1400px;
            margin: 2rem auto;
            padding: 0 2rem;
        }

        .actions {
            display: flex;
            gap: 1rem;
            margin-bottom: 1.5rem;
        }

        .btn {
            padding: 0.75rem 1.5rem;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            font-size: 0.95rem;
            transition: all 0.3s;
            font-weight: 500;
        }

        .btn-primary {
            background: #3498db;
            color: white;
        }

        .btn-primary:hover {
            background: #2980b9;
        }

        .btn-secondary {
            background: #95a5a6;
            color: white;
        }

        .btn-secondary:hover {
            background: #7f8c8d;
        }

        .btn-success {
            background: #27ae60;
            color: white;
        }

        .btn-success:hover {
            background: #229954;
        }

        .card {
            background: white;
            border-radius: 8px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
            overflow: hidden;
        }

        .card-header {
            background: #ecf0f1;
            padding: 1rem 1.5rem;
            border-bottom: 1px solid #ddd;
            font-weight: 600;
            font-size: 1.1rem;
        }

        .card-body {
            padding: 1.5rem;
        }

        table {
            width: 100%;
            border-collapse: collapse;
        }

        th {
            background: #ecf0f1;
            padding: 0.75rem;
            text-align: left;
            font-weight: 600;
            border-bottom: 2px solid #bdc3c7;
        }

        td {
            padding: 0.75rem;
            border-bottom: 1px solid #ecf0f1;
        }

        tr:hover {
            background: #f8f9fa;
        }

        .badge {
            padding: 0.25rem 0.75rem;
            border-radius: 12px;
            font-size: 0.85rem;
            font-weight: 500;
            display: inline-block;
        }

        .badge-new { background: #3498db; color: white; }
        .badge-inprogress { background: #f39c12; color: white; }
        .badge-resolved { background: #27ae60; color: white; }
        .badge-closed { background: #95a5a6; color: white; }
        .badge-pending { background: #e67e22; color: white; }
        .badge-approved { background: #27ae60; color: white; }
        .badge-rejected { background: #e74c3c; color: white; }
        .badge-draft { background: #95a5a6; color: white; }
        .badge-scheduled { background: #9b59b6; color: white; }
        .badge-implemented { background: #16a085; color: white; }

        .priority-critical { color: #e74c3c; font-weight: 600; }
        .priority-high { color: #e67e22; font-weight: 600; }
        .priority-medium { color: #f39c12; font-weight: 600; }
        .priority-low { color: #27ae60; font-weight: 600; }

        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.5);
            z-index: 1000;
            overflow-y: auto;
        }

        .modal.active {
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 2rem;
        }

        .modal-content {
            background: white;
            border-radius: 8px;
            width: 100%;
            max-width: 800px;
            max-height: 90vh;
            overflow-y: auto;
        }

        .modal-header {
            padding: 1.5rem;
            border-bottom: 1px solid #ecf0f1;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .modal-header h2 {
            font-size: 1.5rem;
            font-weight: 600;
        }

        .modal-body {
            padding: 1.5rem;
        }

        .modal-footer {
            padding: 1.5rem;
            border-top: 1px solid #ecf0f1;
            display: flex;
            justify-content: flex-end;
            gap: 1rem;
        }

        .close-btn {
            background: none;
            border: none;
            font-size: 1.5rem;
            cursor: pointer;
            color: #7f8c8d;
        }

        .close-btn:hover {
            color: #2c3e50;
        }

        .form-group {
            margin-bottom: 1.5rem;
        }

        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            font-weight: 500;
            color: #2c3e50;
        }

        .form-group input,
        .form-group select,
        .form-group textarea {
            width: 100%;
            padding: 0.75rem;
            border: 1px solid #ddd;
            border-radius: 4px;
            font-size: 0.95rem;
            font-family: inherit;
        }

        .form-group textarea {
            min-height: 100px;
            resize: vertical;
        }

        .form-group input:focus,
        .form-group select:focus,
        .form-group textarea:focus {
            outline: none;
            border-color: #3498db;
            box-shadow: 0 0 0 3px rgba(52, 152, 219, 0.1);
        }

        .form-row {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 1rem;
        }

        .section-hidden {
            display: none;
        }

        .record-link {
            color: #3498db;
            text-decoration: none;
            cursor: pointer;
        }

        .record-link:hover {
            text-decoration: underline;
        }

        .stats {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 1rem;
            margin-bottom: 2rem;
        }

        .stat-card {
            background: white;
            padding: 1.5rem;
            border-radius: 8px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
        }

        .stat-card h3 {
            font-size: 2rem;
            color: #3498db;
            margin-bottom: 0.5rem;
        }

        .stat-card p {
            color: #7f8c8d;
            font-size: 0.9rem;
        }

        .empty-state {
            text-align: center;
            padding: 3rem;
            color: #7f8c8d;
        }

        .empty-state-icon {
            font-size: 3rem;
            margin-bottom: 1rem;
        }

        .search-filter {
            margin-bottom: 1.5rem;
        }

        .search-filter input {
            width: 100%;
            padding: 0.75rem;
            border: 1px solid #ddd;
            border-radius: 4px;
            font-size: 0.95rem;
        }

        .action-buttons {
            display: flex;
            gap: 0.5rem;
        }

        .action-btn {
            padding: 0.25rem 0.75rem;
            font-size: 0.85rem;
            border-radius: 4px;
            border: none;
            cursor: pointer;
            transition: all 0.3s;
        }

        .action-btn-view {
            background: #3498db;
            color: white;
        }

        .action-btn-view:hover {
            background: #2980b9;
        }

        .action-btn-edit {
            background: #f39c12;
            color: white;
        }

        .action-btn-edit:hover {
            background: #e67e22;
        }

        .btn-danger {
            background: #e74c3c;
            color: white;
        }

        .btn-danger:hover {
            background: #c0392b;
        }

        .detail-view {
            display: grid;
            gap: 1rem;
        }

        .detail-row {
            display: grid;
            grid-template-columns: 200px 1fr;
            padding: 0.75rem 0;
            border-bottom: 1px solid #ecf0f1;
        }

        .detail-label {
            font-weight: 600;
            color: #2c3e50;
        }

        .detail-value {
            color: #555;
        }

        @media (max-width: 768px) {
            .form-row {
                grid-template-columns: 1fr;
            }

            .detail-row {
                grid-template-columns: 1fr;
                gap: 0.25rem;
            }

            .container {
                padding: 0 1rem;
            }

            .nav {
                overflow-x: auto;
            }
        }
    </style>
</head>
<body>
    <div class="header">
        <h1>🔧 Local ITSM Tool</h1>
    </div>

    <div class="nav">
        <button class="active" onclick="switchSection('incidents')">Incidents</button>
        <button onclick="switchSection('ritm')">Request Items (RITM)</button>
        <button onclick="switchSection('changes')">Change Management</button>
        <button onclick="switchSection('dashboard')">Dashboard</button>
    </div>

    <div class="container">
        <!-- Dashboard Section -->
        <div id="dashboard-section" class="section-hidden">
            <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 1.5rem;">
                <h2 style="margin: 0; color: #2c3e50;">Dashboard Overview</h2>
                <button class="btn btn-danger" onclick="clearAllData()">🗑️ Clear All Data</button>
            </div>
            <div class="stats">
                <div class="stat-card">
                    <h3 id="stat-incidents">0</h3>
                    <p>Total Incidents</p>
                </div>
                <div class="stat-card">
                    <h3 id="stat-ritm">0</h3>
                    <p>Request Items</p>
                </div>
                <div class="stat-card">
                    <h3 id="stat-changes">0</h3>
                    <p>Changes</p>
                </div>
                <div class="stat-card">
                    <h3 id="stat-open">0</h3>
                    <p>Open Items</p>
                </div>
            </div>
        </div>

        <!-- Incidents Section -->
        <div id="incidents-section">
            <div class="actions">
                <button class="btn btn-primary" onclick="openCreateModal('incident')">+ Create New Incident</button>
                <button class="btn btn-secondary" onclick="exportData('incidents')">Export to JSON</button>
                <button class="btn btn-danger" onclick="clearAllRecords('incidents')">Clear All Records</button>
            </div>

            <div class="search-filter">
                <input type="text" placeholder="Search incidents..." oninput="filterTable('incidents', this.value)">
            </div>

            <div class="card">
                <div class="card-header">Incident List</div>
                <div class="card-body">
                    <table id="incidents-table">
                        <thead>
                            <tr>
                                <th>Number</th>
                                <th>Short Description</th>
                                <th>Priority</th>
                                <th>Status</th>
                                <th>Assigned To</th>
                                <th>Created</th>
                                <th>Actions</th>
                            </tr>
                        </thead>
                        <tbody id="incidents-tbody">
                            <tr>
                                <td colspan="7" class="empty-state">
                                    <div class="empty-state-icon">📋</div>
                                    <p>No incidents found. Create your first incident to get started.</p>
                                </td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>
        </div>

        <!-- RITM Section -->
        <div id="ritm-section" class="section-hidden">
            <div class="actions">
                <button class="btn btn-primary" onclick="openCreateModal('ritm')">+ Create New Request Item</button>
                <button class="btn btn-secondary" onclick="exportData('ritm')">Export to JSON</button>
                <button class="btn btn-danger" onclick="clearAllRecords('ritm')">Clear All Records</button>
            </div>

            <div class="search-filter">
                <input type="text" placeholder="Search request items..." oninput="filterTable('ritm', this.value)">
            </div>

            <div class="card">
                <div class="card-header">Request Items (RITM) List</div>
                <div class="card-body">
                    <table id="ritm-table">
                        <thead>
                            <tr>
                                <th>Number</th>
                                <th>Short Description</th>
                                <th>Category</th>
                                <th>Status</th>
                                <th>Requested By</th>
                                <th>Created</th>
                                <th>Actions</th>
                            </tr>
                        </thead>
                        <tbody id="ritm-tbody">
                            <tr>
                                <td colspan="7" class="empty-state">
                                    <div class="empty-state-icon">📦</div>
                                    <p>No request items found. Create your first RITM to get started.</p>
                                </td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>
        </div>

        <!-- Changes Section -->
        <div id="changes-section" class="section-hidden">
            <div class="actions">
                <button class="btn btn-primary" onclick="openCreateModal('change')">+ Create New Change</button>
                <button class="btn btn-secondary" onclick="exportData('changes')">Export to JSON</button>
                <button class="btn btn-danger" onclick="clearAllRecords('changes')">Clear All Records</button>
            </div>

            <div class="search-filter">
                <input type="text" placeholder="Search changes..." oninput="filterTable('changes', this.value)">
            </div>

            <div class="card">
                <div class="card-header">Change Management List</div>
                <div class="card-body">
                    <table id="changes-table">
                        <thead>
                            <tr>
                                <th>Number</th>
                                <th>Short Description</th>
                                <th>Type</th>
                                <th>Risk</th>
                                <th>Status</th>
                                <th>Scheduled Date</th>
                                <th>Actions</th>
                            </tr>
                        </thead>
                        <tbody id="changes-tbody">
                            <tr>
                                <td colspan="7" class="empty-state">
                                    <div class="empty-state-icon">🔄</div>
                                    <p>No changes found. Create your first change request to get started.</p>
                                </td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>
        </div>
    </div>

    <!-- Create/Edit Modal -->
    <div id="modal" class="modal">
        <div class="modal-content">
            <div class="modal-header">
                <h2 id="modal-title">Create New Incident</h2>
                <button class="close-btn" onclick="closeModal()">&times;</button>
            </div>
            <div class="modal-body" id="modal-body">
                <!-- Form will be dynamically inserted here -->
            </div>
            <div class="modal-footer">
                <button class="btn btn-secondary" onclick="closeModal()">Cancel</button>
                <button class="btn btn-success" id="save-btn" onclick="saveRecord()">Save</button>
            </div>
        </div>
    </div>

    <!-- View Modal -->
    <div id="view-modal" class="modal">
        <div class="modal-content">
            <div class="modal-header">
                <h2 id="view-modal-title">View Record</h2>
                <button class="close-btn" onclick="closeViewModal()">&times;</button>
            </div>
            <div class="modal-body" id="view-modal-body">
                <!-- Details will be dynamically inserted here -->
            </div>
            <div class="modal-footer">
                <button class="btn btn-secondary" onclick="closeViewModal()">Close</button>
                <button class="btn btn-primary" id="edit-from-view-btn" onclick="editFromView()">Edit</button>
            </div>
        </div>
    </div>

    <script>
        // Data Storage
        let incidents = JSON.parse(localStorage.getItem('itsm_incidents') || '[]');
        let ritms = JSON.parse(localStorage.getItem('itsm_ritms') || '[]');
        let changes = JSON.parse(localStorage.getItem('itsm_changes') || '[]');
        
        let currentSection = 'incidents';
        let currentRecordType = null;
        let currentRecordId = null;
        let viewingRecord = null;

        // Counter for IDs
        let incidentCounter = parseInt(localStorage.getItem('incident_counter') || '1000');
        let ritmCounter = parseInt(localStorage.getItem('ritm_counter') || '2000');
        let changeCounter = parseInt(localStorage.getItem('change_counter') || '3000');

        // Initialize the app
        function init() {
            renderIncidents();
            renderRITMs();
            renderChanges();
            updateDashboard();
        }

        // Switch between sections
        function switchSection(section) {
            // Hide all sections
            document.getElementById('dashboard-section').classList.add('section-hidden');
            document.getElementById('incidents-section').classList.add('section-hidden');
            document.getElementById('ritm-section').classList.add('section-hidden');
            document.getElementById('changes-section').classList.add('section-hidden');

            // Show selected section
            if (section === 'dashboard') {
                document.getElementById('dashboard-section').classList.remove('section-hidden');
                updateDashboard();
            } else if (section === 'incidents') {
                document.getElementById('incidents-section').classList.remove('section-hidden');
            } else if (section === 'ritm') {
                document.getElementById('ritm-section').classList.remove('section-hidden');
            } else if (section === 'changes') {
                document.getElementById('changes-section').classList.remove('section-hidden');
            }

            // Update nav active state
            document.querySelectorAll('.nav button').forEach(btn => {
                btn.classList.remove('active');
            });
            event.target.classList.add('active');
            
            currentSection = section;
        }

        // Update Dashboard
        function updateDashboard() {
            document.getElementById('stat-incidents').textContent = incidents.length;
            document.getElementById('stat-ritm').textContent = ritms.length;
            document.getElementById('stat-changes').textContent = changes.length;
            
            const openIncidents = incidents.filter(i => i.status !== 'Closed').length;
            const openRitms = ritms.filter(r => r.status !== 'Closed').length;
            const openChanges = changes.filter(c => c.status !== 'Implemented' && c.status !== 'Closed').length;
            
            document.getElementById('stat-open').textContent = openIncidents + openRitms + openChanges;
        }

        // Open Create/Edit Modal
        function openCreateModal(type, recordId = null) {
            currentRecordType = type;
            currentRecordId = recordId;
            
            const modal = document.getElementById('modal');
            const modalTitle = document.getElementById('modal-title');
            const modalBody = document.getElementById('modal-body');
            
            let title = '';
            let formHTML = '';
            
            if (type === 'incident') {
                title = recordId ? 'Edit Incident' : 'Create New Incident';
                formHTML = getIncidentForm(recordId);
            } else if (type === 'ritm') {
                title = recordId ? 'Edit Request Item' : 'Create New Request Item';
                formHTML = getRITMForm(recordId);
            } else if (type === 'change') {
                title = recordId ? 'Edit Change' : 'Create New Change';
                formHTML = getChangeForm(recordId);
            }
            
            modalTitle.textContent = title;
            modalBody.innerHTML = formHTML;
            modal.classList.add('active');
        }

        // Close Modal
        function closeModal() {
            document.getElementById('modal').classList.remove('active');
            currentRecordType = null;
            currentRecordId = null;
        }

        // Incident Form
        function getIncidentForm(id) {
            let record = id ? incidents.find(i => i.id === id) : {};
            
            return `
                <div class="form-row">
                    <div class="form-group">
                        <label>Short Description *</label>
                        <input type="text" id="short_description" value="${record.short_description || ''}" required>
                    </div>
                    <div class="form-group">
                        <label>Priority *</label>
                        <select id="priority">
                            <option value="Critical" ${record.priority === 'Critical' ? 'selected' : ''}>Critical</option>
                            <option value="High" ${record.priority === 'High' ? 'selected' : ''}>High</option>
                            <option value="Medium" ${record.priority === 'Medium' || !record.priority ? 'selected' : ''}>Medium</option>
                            <option value="Low" ${record.priority === 'Low' ? 'selected' : ''}>Low</option>
                        </select>
                    </div>
                </div>
                <div class="form-row">
                    <div class="form-group">
                        <label>Status *</label>
                        <select id="status">
                            <option value="New" ${record.status === 'New' || !record.status ? 'selected' : ''}>New</option>
                            <option value="In Progress" ${record.status === 'In Progress' ? 'selected' : ''}>In Progress</option>
                            <option value="Resolved" ${record.status === 'Resolved' ? 'selected' : ''}>Resolved</option>
                            <option value="Closed" ${record.status === 'Closed' ? 'selected' : ''}>Closed</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label>Assigned To</label>
                        <input type="text" id="assigned_to" value="${record.assigned_to || ''}">
                    </div>
                </div>
                <div class="form-row">
                    <div class="form-group">
                        <label>Category</label>
                        <select id="category">
                            <option value="">-- Select --</option>
                            <option value="Hardware" ${record.category === 'Hardware' ? 'selected' : ''}>Hardware</option>
                            <option value="Software" ${record.category === 'Software' ? 'selected' : ''}>Software</option>
                            <option value="Network" ${record.category === 'Network' ? 'selected' : ''}>Network</option>
                            <option value="Database" ${record.category === 'Database' ? 'selected' : ''}>Database</option>
                            <option value="Security" ${record.category === 'Security' ? 'selected' : ''}>Security</option>
                            <option value="Other" ${record.category === 'Other' ? 'selected' : ''}>Other</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label>Caller</label>
                        <input type="text" id="caller" value="${record.caller || ''}">
                    </div>
                </div>
                <div class="form-group">
                    <label>Description</label>
                    <textarea id="description">${record.description || ''}</textarea>
                </div>
                <div class="form-group">
                    <label>Resolution Notes</label>
                    <textarea id="resolution_notes">${record.resolution_notes || ''}</textarea>
                </div>
            `;
        }

        // RITM Form
        function getRITMForm(id) {
            let record = id ? ritms.find(r => r.id === id) : {};
            
            return `
                <div class="form-row">
                    <div class="form-group">
                        <label>Short Description *</label>
                        <input type="text" id="short_description" value="${record.short_description || ''}" required>
                    </div>
                    <div class="form-group">
                        <label>Category *</label>
                        <select id="category">
                            <option value="Hardware Request" ${record.category === 'Hardware Request' || !record.category ? 'selected' : ''}>Hardware Request</option>
                            <option value="Software Request" ${record.category === 'Software Request' ? 'selected' : ''}>Software Request</option>
                            <option value="Access Request" ${record.category === 'Access Request' ? 'selected' : ''}>Access Request</option>
                            <option value="Service Request" ${record.category === 'Service Request' ? 'selected' : ''}>Service Request</option>
                            <option value="Other" ${record.category === 'Other' ? 'selected' : ''}>Other</option>
                        </select>
                    </div>
                </div>
                <div class="form-row">
                    <div class="form-group">
                        <label>Status *</label>
                        <select id="status">
                            <option value="Pending Approval" ${record.status === 'Pending Approval' || !record.status ? 'selected' : ''}>Pending Approval</option>
                            <option value="Approved" ${record.status === 'Approved' ? 'selected' : ''}>Approved</option>
                            <option value="Rejected" ${record.status === 'Rejected' ? 'selected' : ''}>Rejected</option>
                            <option value="In Progress" ${record.status === 'In Progress' ? 'selected' : ''}>In Progress</option>
                            <option value="Completed" ${record.status === 'Completed' ? 'selected' : ''}>Completed</option>
                            <option value="Closed" ${record.status === 'Closed' ? 'selected' : ''}>Closed</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label>Requested By</label>
                        <input type="text" id="requested_by" value="${record.requested_by || ''}">
                    </div>
                </div>
                <div class="form-row">
                    <div class="form-group">
                        <label>Assigned To</label>
                        <input type="text" id="assigned_to" value="${record.assigned_to || ''}">
                    </div>
                    <div class="form-group">
                        <label>Due Date</label>
                        <input type="date" id="due_date" value="${record.due_date || ''}">
                    </div>
                </div>
                <div class="form-group">
                    <label>Description</label>
                    <textarea id="description">${record.description || ''}</textarea>
                </div>
                <div class="form-group">
                    <label>Fulfillment Notes</label>
                    <textarea id="fulfillment_notes">${record.fulfillment_notes || ''}</textarea>
                </div>
            `;
        }

        // Change Form
        function getChangeForm(id) {
            let record = id ? changes.find(c => c.id === id) : {};
            
            return `
                <div class="form-row">
                    <div class="form-group">
                        <label>Short Description *</label>
                        <input type="text" id="short_description" value="${record.short_description || ''}" required>
                    </div>
                    <div class="form-group">
                        <label>Type *</label>
                        <select id="type">
                            <option value="Standard" ${record.type === 'Standard' || !record.type ? 'selected' : ''}>Standard</option>
                            <option value="Normal" ${record.type === 'Normal' ? 'selected' : ''}>Normal</option>
                            <option value="Emergency" ${record.type === 'Emergency' ? 'selected' : ''}>Emergency</option>
                        </select>
                    </div>
                </div>
                <div class="form-row">
                    <div class="form-group">
                        <label>Risk *</label>
                        <select id="risk">
                            <option value="Low" ${record.risk === 'Low' || !record.risk ? 'selected' : ''}>Low</option>
                            <option value="Medium" ${record.risk === 'Medium' ? 'selected' : ''}>Medium</option>
                            <option value="High" ${record.risk === 'High' ? 'selected' : ''}>High</option>
                            <option value="Critical" ${record.risk === 'Critical' ? 'selected' : ''}>Critical</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label>Status *</label>
                        <select id="status">
                            <option value="Draft" ${record.status === 'Draft' || !record.status ? 'selected' : ''}>Draft</option>
                            <option value="Pending Approval" ${record.status === 'Pending Approval' ? 'selected' : ''}>Pending Approval</option>
                            <option value="Approved" ${record.status === 'Approved' ? 'selected' : ''}>Approved</option>
                            <option value="Scheduled" ${record.status === 'Scheduled' ? 'selected' : ''}>Scheduled</option>
                            <option value="In Progress" ${record.status === 'In Progress' ? 'selected' : ''}>In Progress</option>
                            <option value="Implemented" ${record.status === 'Implemented' ? 'selected' : ''}>Implemented</option>
                            <option value="Closed" ${record.status === 'Closed' ? 'selected' : ''}>Closed</option>
                        </select>
                    </div>
                </div>
                <div class="form-row">
                    <div class="form-group">
                        <label>Requested By</label>
                        <input type="text" id="requested_by" value="${record.requested_by || ''}">
                    </div>
                    <div class="form-group">
                        <label>Assigned To</label>
                        <input type="text" id="assigned_to" value="${record.assigned_to || ''}">
                    </div>
                </div>
                <div class="form-row">
                    <div class="form-group">
                        <label>Scheduled Start Date</label>
                        <input type="datetime-local" id="scheduled_start" value="${record.scheduled_start || ''}">
                    </div>
                    <div class="form-group">
                        <label>Scheduled End Date</label>
                        <input type="datetime-local" id="scheduled_end" value="${record.scheduled_end || ''}">
                    </div>
                </div>
                <div class="form-group">
                    <label>Description</label>
                    <textarea id="description">${record.description || ''}</textarea>
                </div>
                <div class="form-group">
                    <label>Implementation Plan</label>
                    <textarea id="implementation_plan">${record.implementation_plan || ''}</textarea>
                </div>
                <div class="form-group">
                    <label>Backout Plan</label>
                    <textarea id="backout_plan">${record.backout_plan || ''}</textarea>
                </div>
                <div class="form-group">
                    <label>Test Plan</label>
                    <textarea id="test_plan">${record.test_plan || ''}</textarea>
                </div>
            `;
        }

        // Save Record
        function saveRecord() {
            const short_description = document.getElementById('short_description').value.trim();
            
            if (!short_description) {
                alert('Please fill in the required fields');
                return;
            }
            
            if (currentRecordType === 'incident') {
                saveIncident();
            } else if (currentRecordType === 'ritm') {
                saveRITM();
            } else if (currentRecordType === 'change') {
                saveChange();
            }
            
            closeModal();
        }

        // Save Incident
        function saveIncident() {
            const record = {
                id: currentRecordId || `INC${incidentCounter++}`,
                number: currentRecordId || `INC${incidentCounter - 1}`,
                short_description: document.getElementById('short_description').value,
                priority: document.getElementById('priority').value,
                status: document.getElementById('status').value,
                assigned_to: document.getElementById('assigned_to').value,
                category: document.getElementById('category').value,
                caller: document.getElementById('caller').value,
                description: document.getElementById('description').value,
                resolution_notes: document.getElementById('resolution_notes').value,
                created: currentRecordId ? incidents.find(i => i.id === currentRecordId).created : new Date().toISOString(),
                updated: new Date().toISOString()
            };
            
            if (currentRecordId) {
                const index = incidents.findIndex(i => i.id === currentRecordId);
                incidents[index] = record;
            } else {
                incidents.push(record);
                localStorage.setItem('incident_counter', incidentCounter);
            }
            
            localStorage.setItem('itsm_incidents', JSON.stringify(incidents));
            renderIncidents();
            updateDashboard();
        }

        // Save RITM
        function saveRITM() {
            const record = {
                id: currentRecordId || `RITM${ritmCounter++}`,
                number: currentRecordId || `RITM${ritmCounter - 1}`,
                short_description: document.getElementById('short_description').value,
                category: document.getElementById('category').value,
                status: document.getElementById('status').value,
                requested_by: document.getElementById('requested_by').value,
                assigned_to: document.getElementById('assigned_to').value,
                due_date: document.getElementById('due_date').value,
                description: document.getElementById('description').value,
                fulfillment_notes: document.getElementById('fulfillment_notes').value,
                created: currentRecordId ? ritms.find(r => r.id === currentRecordId).created : new Date().toISOString(),
                updated: new Date().toISOString()
            };
            
            if (currentRecordId) {
                const index = ritms.findIndex(r => r.id === currentRecordId);
                ritms[index] = record;
            } else {
                ritms.push(record);
                localStorage.setItem('ritm_counter', ritmCounter);
            }
            
            localStorage.setItem('itsm_ritms', JSON.stringify(ritms));
            renderRITMs();
            updateDashboard();
        }

        // Save Change
        function saveChange() {
            const record = {
                id: currentRecordId || `CHG${changeCounter++}`,
                number: currentRecordId || `CHG${changeCounter - 1}`,
                short_description: document.getElementById('short_description').value,
                type: document.getElementById('type').value,
                risk: document.getElementById('risk').value,
                status: document.getElementById('status').value,
                requested_by: document.getElementById('requested_by').value,
                assigned_to: document.getElementById('assigned_to').value,
                scheduled_start: document.getElementById('scheduled_start').value,
                scheduled_end: document.getElementById('scheduled_end').value,
                description: document.getElementById('description').value,
                implementation_plan: document.getElementById('implementation_plan').value,
                backout_plan: document.getElementById('backout_plan').value,
                test_plan: document.getElementById('test_plan').value,
                created: currentRecordId ? changes.find(c => c.id === currentRecordId).created : new Date().toISOString(),
                updated: new Date().toISOString()
            };
            
            if (currentRecordId) {
                const index = changes.findIndex(c => c.id === currentRecordId);
                changes[index] = record;
            } else {
                changes.push(record);
                localStorage.setItem('change_counter', changeCounter);
            }
            
            localStorage.setItem('itsm_changes', JSON.stringify(changes));
            renderChanges();
            updateDashboard();
        }

        // Render Incidents
        function renderIncidents() {
            const tbody = document.getElementById('incidents-tbody');
            
            if (incidents.length === 0) {
                tbody.innerHTML = `
                    <tr>
                        <td colspan="7" class="empty-state">
                            <div class="empty-state-icon">📋</div>
                            <p>No incidents found. Create your first incident to get started.</p>
                        </td>
                    </tr>
                `;
                return;
            }
            
            tbody.innerHTML = incidents.map(inc => `
                <tr>
                    <td><a class="record-link" onclick="viewRecord('incident', '${inc.id}')">${inc.number}</a></td>
                    <td>${inc.short_description}</td>
                    <td><span class="priority-${inc.priority.toLowerCase()}">${inc.priority}</span></td>
                    <td><span class="badge badge-${inc.status.toLowerCase().replace(' ', '')}">${inc.status}</span></td>
                    <td>${inc.assigned_to || '-'}</td>
                    <td>${formatDate(inc.created)}</td>
                    <td>
                        <div class="action-buttons">
                            <button class="action-btn action-btn-view" onclick="viewRecord('incident', '${inc.id}')">View</button>
                            <button class="action-btn action-btn-edit" onclick="openCreateModal('incident', '${inc.id}')">Edit</button>
                        </div>
                    </td>
                </tr>
            `).join('');
        }

        // Render RITMs
        function renderRITMs() {
            const tbody = document.getElementById('ritm-tbody');
            
            if (ritms.length === 0) {
                tbody.innerHTML = `
                    <tr>
                        <td colspan="7" class="empty-state">
                            <div class="empty-state-icon">📦</div>
                            <p>No request items found. Create your first RITM to get started.</p>
                        </td>
                    </tr>
                `;
                return;
            }
            
            tbody.innerHTML = ritms.map(ritm => `
                <tr>
                    <td><a class="record-link" onclick="viewRecord('ritm', '${ritm.id}')">${ritm.number}</a></td>
                    <td>${ritm.short_description}</td>
                    <td>${ritm.category}</td>
                    <td><span class="badge badge-${ritm.status.toLowerCase().replace(' ', '')}">${ritm.status}</span></td>
                    <td>${ritm.requested_by || '-'}</td>
                    <td>${formatDate(ritm.created)}</td>
                    <td>
                        <div class="action-buttons">
                            <button class="action-btn action-btn-view" onclick="viewRecord('ritm', '${ritm.id}')">View</button>
                            <button class="action-btn action-btn-edit" onclick="openCreateModal('ritm', '${ritm.id}')">Edit</button>
                        </div>
                    </td>
                </tr>
            `).join('');
        }

        // Render Changes
        function renderChanges() {
            const tbody = document.getElementById('changes-tbody');
            
            if (changes.length === 0) {
                tbody.innerHTML = `
                    <tr>
                        <td colspan="7" class="empty-state">
                            <div class="empty-state-icon">🔄</div>
                            <p>No changes found. Create your first change request to get started.</p>
                        </td>
                    </tr>
                `;
                return;
            }
            
            tbody.innerHTML = changes.map(chg => `
                <tr>
                    <td><a class="record-link" onclick="viewRecord('change', '${chg.id}')">${chg.number}</a></td>
                    <td>${chg.short_description}</td>
                    <td>${chg.type}</td>
                    <td><span class="priority-${chg.risk.toLowerCase()}">${chg.risk}</span></td>
                    <td><span class="badge badge-${chg.status.toLowerCase().replace(' ', '')}">${chg.status}</span></td>
                    <td>${chg.scheduled_start ? formatDate(chg.scheduled_start) : '-'}</td>
                    <td>
                        <div class="action-buttons">
                            <button class="action-btn action-btn-view" onclick="viewRecord('change', '${chg.id}')">View</button>
                            <button class="action-btn action-btn-edit" onclick="openCreateModal('change', '${chg.id}')">Edit</button>
                        </div>
                    </td>
                </tr>
            `).join('');
        }

        // View Record
        function viewRecord(type, id) {
            viewingRecord = { type, id };
            const modal = document.getElementById('view-modal');
            const modalTitle = document.getElementById('view-modal-title');
            const modalBody = document.getElementById('view-modal-body');
            
            let record, detailsHTML;
            
            if (type === 'incident') {
                record = incidents.find(i => i.id === id);
                modalTitle.textContent = `Incident: ${record.number}`;
                detailsHTML = `
                    <div class="detail-view">
                        <div class="detail-row">
                            <div class="detail-label">Number</div>
                            <div class="detail-value">${record.number}</div>
                        </div>
                        <div class="detail-row">
                            <div class="detail-label">Short Description</div>
                            <div class="detail-value">${record.short_description}</div>
                        </div>
                        <div class="detail-row">
                            <div class="detail-label">Priority</div>
                            <div class="detail-value"><span class="priority-${record.priority.toLowerCase()}">${record.priority}</span></div>
                        </div>
                        <div class="detail-row">
                            <div class="detail-label">Status</div>
                            <div class="detail-value"><span class="badge badge-${record.status.toLowerCase().replace(' ', '')}">${record.status}</span></div>
                        </div>
                        <div class="detail-row">
                            <div class="detail-label">Category</div>
                            <div class="detail-value">${record.category || '-'}</div>
                        </div>
                        <div class="detail-row">
                            <div class="detail-label">Assigned To</div>
                            <div class="detail-value">${record.assigned_to || '-'}</div>
                        </div>
                        <div class="detail-row">
                            <div class="detail-label">Caller</div>
                            <div class="detail-value">${record.caller || '-'}</div>
                        </div>
                        <div class="detail-row">
                            <div class="detail-label">Description</div>
                            <div class="detail-value">${record.description || '-'}</div>
                        </div>
                        <div class="detail-row">
                            <div class="detail-label">Resolution Notes</div>
                            <div class="detail-value">${record.resolution_notes || '-'}</div>
                        </div>
                        <div class="detail-row">
                            <div class="detail-label">Created</div>
                            <div class="detail-value">${formatDate(record.created)}</div>
                        </div>
                        <div class="detail-row">
                            <div class="detail-label">Last Updated</div>
                            <div class="detail-value">${formatDate(record.updated)}</div>
                        </div>
                    </div>
                `;
            } else if (type === 'ritm') {
                record = ritms.find(r => r.id === id);
                modalTitle.textContent = `Request Item: ${record.number}`;
                detailsHTML = `
                    <div class="detail-view">
                        <div class="detail-row">
                            <div class="detail-label">Number</div>
                            <div class="detail-value">${record.number}</div>
                        </div>
                        <div class="detail-row">
                            <div class="detail-label">Short Description</div>
                            <div class="detail-value">${record.short_description}</div>
                        </div>
                        <div class="detail-row">
                            <div class="detail-label">Category</div>
                            <div class="detail-value">${record.category}</div>
                        </div>
                        <div class="detail-row">
                            <div class="detail-label">Status</div>
                            <div class="detail-value"><span class="badge badge-${record.status.toLowerCase().replace(' ', '')}">${record.status}</span></div>
                        </div>
                        <div class="detail-row">
                            <div class="detail-label">Requested By</div>
                            <div class="detail-value">${record.requested_by || '-'}</div>
                        </div>
                        <div class="detail-row">
                            <div class="detail-label">Assigned To</div>
                            <div class="detail-value">${record.assigned_to || '-'}</div>
                        </div>
                        <div class="detail-row">
                            <div class="detail-label">Due Date</div>
                            <div class="detail-value">${record.due_date ? formatDate(record.due_date) : '-'}</div>
                        </div>
                        <div class="detail-row">
                            <div class="detail-label">Description</div>
                            <div class="detail-value">${record.description || '-'}</div>
                        </div>
                        <div class="detail-row">
                            <div class="detail-label">Fulfillment Notes</div>
                            <div class="detail-value">${record.fulfillment_notes || '-'}</div>
                        </div>
                        <div class="detail-row">
                            <div class="detail-label">Created</div>
                            <div class="detail-value">${formatDate(record.created)}</div>
                        </div>
                        <div class="detail-row">
                            <div class="detail-label">Last Updated</div>
                            <div class="detail-value">${formatDate(record.updated)}</div>
                        </div>
                    </div>
                `;
            } else if (type === 'change') {
                record = changes.find(c => c.id === id);
                modalTitle.textContent = `Change: ${record.number}`;
                detailsHTML = `
                    <div class="detail-view">
                        <div class="detail-row">
                            <div class="detail-label">Number</div>
                            <div class="detail-value">${record.number}</div>
                        </div>
                        <div class="detail-row">
                            <div class="detail-label">Short Description</div>
                            <div class="detail-value">${record.short_description}</div>
                        </div>
                        <div class="detail-row">
                            <div class="detail-label">Type</div>
                            <div class="detail-value">${record.type}</div>
                        </div>
                        <div class="detail-row">
                            <div class="detail-label">Risk</div>
                            <div class="detail-value"><span class="priority-${record.risk.toLowerCase()}">${record.risk}</span></div>
                        </div>
                        <div class="detail-row">
                            <div class="detail-label">Status</div>
                            <div class="detail-value"><span class="badge badge-${record.status.toLowerCase().replace(' ', '')}">${record.status}</span></div>
                        </div>
                        <div class="detail-row">
                            <div class="detail-label">Requested By</div>
                            <div class="detail-value">${record.requested_by || '-'}</div>
                        </div>
                        <div class="detail-row">
                            <div class="detail-label">Assigned To</div>
                            <div class="detail-value">${record.assigned_to || '-'}</div>
                        </div>
                        <div class="detail-row">
                            <div class="detail-label">Scheduled Start</div>
                            <div class="detail-value">${record.scheduled_start ? formatDate(record.scheduled_start) : '-'}</div>
                        </div>
                        <div class="detail-row">
                            <div class="detail-label">Scheduled End</div>
                            <div class="detail-value">${record.scheduled_end ? formatDate(record.scheduled_end) : '-'}</div>
                        </div>
                        <div class="detail-row">
                            <div class="detail-label">Description</div>
                            <div class="detail-value">${record.description || '-'}</div>
                        </div>
                        <div class="detail-row">
                            <div class="detail-label">Implementation Plan</div>
                            <div class="detail-value">${record.implementation_plan || '-'}</div>
                        </div>
                        <div class="detail-row">
                            <div class="detail-label">Backout Plan</div>
                            <div class="detail-value">${record.backout_plan || '-'}</div>
                        </div>
                        <div class="detail-row">
                            <div class="detail-label">Test Plan</div>
                            <div class="detail-value">${record.test_plan || '-'}</div>
                        </div>
                        <div class="detail-row">
                            <div class="detail-label">Created</div>
                            <div class="detail-value">${formatDate(record.created)}</div>
                        </div>
                        <div class="detail-row">
                            <div class="detail-label">Last Updated</div>
                            <div class="detail-value">${formatDate(record.updated)}</div>
                        </div>
                    </div>
                `;
            }
            
            modalBody.innerHTML = detailsHTML;
            modal.classList.add('active');
        }

        // Close View Modal
        function closeViewModal() {
            document.getElementById('view-modal').classList.remove('active');
            viewingRecord = null;
        }

        // Edit from View
        function editFromView() {
            if (viewingRecord) {
                closeViewModal();
                openCreateModal(viewingRecord.type, viewingRecord.id);
            }
        }

        // Filter Table
        function filterTable(type, searchTerm) {
            const term = searchTerm.toLowerCase();
            let data;
            
            if (type === 'incidents') {
                data = incidents;
            } else if (type === 'ritm') {
                data = ritms;
            } else if (type === 'changes') {
                data = changes;
            }
            
            const filtered = data.filter(record => {
                return record.short_description.toLowerCase().includes(term) ||
                       record.number.toLowerCase().includes(term) ||
                       (record.status && record.status.toLowerCase().includes(term));
            });
            
            // Re-render with filtered data
            const originalData = type === 'incidents' ? incidents : type === 'ritm' ? ritms : changes;
            if (type === 'incidents') {
                incidents = filtered;
                renderIncidents();
                incidents = originalData;
            } else if (type === 'ritm') {
                ritms = filtered;
                renderRITMs();
                ritms = originalData;
            } else if (type === 'changes') {
                changes = filtered;
                renderChanges();
                changes = originalData;
            }
        }

        // Export Data
        function exportData(type) {
            let data, filename;
            
            if (type === 'incidents') {
                data = incidents;
                filename = 'incidents.json';
            } else if (type === 'ritm') {
                data = ritms;
                filename = 'ritms.json';
            } else if (type === 'changes') {
                data = changes;
                filename = 'changes.json';
            }
            
            const dataStr = JSON.stringify(data, null, 2);
            const dataBlob = new Blob([dataStr], { type: 'application/json' });
            const url = URL.createObjectURL(dataBlob);
            const link = document.createElement('a');
            link.href = url;
            link.download = filename;
            link.click();
        }

        // Clear All Records
        function clearAllRecords(type) {
            let typeName, count;
            
            if (type === 'incidents') {
                typeName = 'Incidents';
                count = incidents.length;
            } else if (type === 'ritm') {
                typeName = 'Request Items';
                count = ritms.length;
            } else if (type === 'changes') {
                typeName = 'Changes';
                count = changes.length;
            }
            
            if (count === 0) {
                alert('There are no records to delete.');
                return;
            }
            
            const confirmed = confirm(
                `⚠️ WARNING: This will permanently delete all ${count} ${typeName}.\n\n` +
                `This action cannot be undone!\n\n` +
                `Click OK to proceed with deletion, or Cancel to keep your records.`
            );
            
            if (confirmed) {
                // Double confirmation for safety
                const doubleConfirm = confirm(
                    `Are you absolutely sure?\n\n` +
                    `This is your last chance to cancel before deleting ${count} ${typeName}.`
                );
                
                if (doubleConfirm) {
                    if (type === 'incidents') {
                        incidents = [];
                        localStorage.setItem('itsm_incidents', JSON.stringify(incidents));
                        renderIncidents();
                    } else if (type === 'ritm') {
                        ritms = [];
                        localStorage.setItem('itsm_ritms', JSON.stringify(ritms));
                        renderRITMs();
                    } else if (type === 'changes') {
                        changes = [];
                        localStorage.setItem('itsm_changes', JSON.stringify(changes));
                        renderChanges();
                    }
                    
                    updateDashboard();
                    alert(`✓ Successfully deleted all ${typeName}.`);
                }
            }
        }

        // Clear All Data (Everything)
        function clearAllData() {
            const totalRecords = incidents.length + ritms.length + changes.length;
            
            if (totalRecords === 0) {
                alert('There are no records to delete.');
                return;
            }
            
            const confirmed = confirm(
                `⚠️ DANGER: This will permanently delete ALL data:\n\n` +
                `• ${incidents.length} Incidents\n` +
                `• ${ritms.length} Request Items\n` +
                `• ${changes.length} Changes\n\n` +
                `Total: ${totalRecords} records\n\n` +
                `This action CANNOT be undone!\n\n` +
                `Click OK to proceed with deletion, or Cancel to keep your data.`
            );
            
            if (confirmed) {
                // Triple confirmation for clearing everything
                const doubleConfirm = confirm(
                    `🚨 FINAL WARNING 🚨\n\n` +
                    `You are about to DELETE EVERYTHING (${totalRecords} records).\n\n` +
                    `This is your LAST CHANCE to cancel!\n\n` +
                    `Type anything in the prompt that appears next to confirm.`
                );
                
                if (doubleConfirm) {
                    const finalConfirm = prompt(
                        `To confirm deletion of ALL ${totalRecords} records, type: DELETE`
                    );
                    
                    if (finalConfirm === 'DELETE') {
                        // Clear all data
                        incidents = [];
                        ritms = [];
                        changes = [];
                        
                        // Clear localStorage
                        localStorage.setItem('itsm_incidents', JSON.stringify(incidents));
                        localStorage.setItem('itsm_ritms', JSON.stringify(ritms));
                        localStorage.setItem('itsm_changes', JSON.stringify(changes));
                        
                        // Re-render all sections
                        renderIncidents();
                        renderRITMs();
                        renderChanges();
                        updateDashboard();
                        
                        alert('✓ All data has been permanently deleted.');
                    } else {
                        alert('Deletion cancelled. You did not type DELETE correctly.');
                    }
                }
            }
        }

        // Format Date
        function formatDate(dateString) {
            const date = new Date(dateString);
            return date.toLocaleString('en-US', {
                year: 'numeric',
                month: 'short',
                day: 'numeric',
                hour: '2-digit',
                minute: '2-digit'
            });
        }

        // Initialize on load
        window.onload = init;
    </script>
</body>
</html>
```
<img width="725" height="300" alt="image" src="https://github.com/user-attachments/assets/2d2a9be3-906c-4a41-9b66-989feaa037a1" />

Open the application in browser, using our instance public IP

<img width="941" height="506" alt="image" src="https://github.com/user-attachments/assets/2a885762-ec7d-4aa6-8c0e-2b1bb6b3071d" />

### Provisioning Multi-Tier Subnets, Route Tables, and Custom Security Lists

* Created three separate subnets for the three-tier architecture:

<img width="788" height="335" alt="image" src="https://github.com/user-attachments/assets/eee81779-da70-4f97-a1fe-859574390623" />

* Created a dedicated route table and custom security list for each subnet and attached them to their respective subnets.

<img width="800" height="296" alt="image" src="https://github.com/user-attachments/assets/09872456-8479-4453-8467-bfeca342d412" />
<img width="803" height="279" alt="image" src="https://github.com/user-attachments/assets/c28dedd9-d5dc-4ae8-9538-6a12325b2f15" />

### Provisioning the Public Load Balancer

Created a public load balancer in the [Web_Subnet] to distribute incoming client traffic across the web tier instances.

<img width="955" height="408" alt="image" src="https://github.com/user-attachments/assets/8c3c3562-b9bc-4f8f-96e1-1b1f84dc432f" />
<img width="935" height="480" alt="image" src="https://github.com/user-attachments/assets/4efd632d-3fb2-4bb6-83a5-2d2add9f2b83" />
<img width="956" height="438" alt="image" src="https://github.com/user-attachments/assets/87bac2d2-9f58-410c-8762-eb86d2900d19" />
<img width="958" height="356" alt="image" src="https://github.com/user-attachments/assets/55fd5bc9-b752-4650-bc35-93229b9f3e41" />
<img width="953" height="389" alt="image" src="https://github.com/user-attachments/assets/fdead3cf-a376-4c2a-8182-8219f3c7b80d" />
<img width="772" height="455" alt="image" src="https://github.com/user-attachments/assets/b32a4e22-27bb-4f65-8f9f-1a3c2762e111" />
<img width="764" height="445" alt="image" src="https://github.com/user-attachments/assets/c59d9573-9c5f-4ee0-9429-d20c45e5013b" />
<img width="957" height="299" alt="image" src="https://github.com/user-attachments/assets/0139414a-ae9d-4973-a6e9-9e121c91ec18" />
<img width="956" height="348" alt="image" src="https://github.com/user-attachments/assets/83a2c744-c169-4b7b-abab-38da20238709" />
<img width="954" height="404" alt="image" src="https://github.com/user-attachments/assets/2c402a9c-db70-4bdd-b4b3-ad8cd216b758" />
Log retention period for non-prod one month and for prod three month
<img width="935" height="407" alt="image" src="https://github.com/user-attachments/assets/7b2e93ae-8b40-4b6e-ac5e-6fbe88e71a1b" />
<img width="954" height="296" alt="image" src="https://github.com/user-attachments/assets/78c61fff-f9ab-404f-8374-417171451061" />
<img width="956" height="484" alt="image" src="https://github.com/user-attachments/assets/a807bc3c-d4e9-4ae8-a5ed-e87a091d01f8" />

load balancer is now created and showing the backend server health as critical

<img width="799" height="467" alt="image" src="https://github.com/user-attachments/assets/07da190f-bc89-4bfe-a177-ccf5ecd1642b" />

now when I am am opening the public ip of load balancer on browser it is giving an error mentioned below

<img width="959" height="534" alt="image" src="https://github.com/user-attachments/assets/3eb782ad-57af-418d-896c-03b06d5feb50" />

Let's Troubleshoot to fix our load balancer

first we will check in that VCN(hub_network) internet gateway is there or not if not create it

<img width="791" height="260" alt="image" src="https://github.com/user-attachments/assets/eba4a5ee-637b-464e-907d-971b13d10330" />

now attach internet gateway to route rule of web subnet custom route table [web_route_table]

<img width="799" height="445" alt="image" src="https://github.com/user-attachments/assets/a863b89d-bc28-40b1-b838-1eae362bb962" />

now again check the url and its still showing the same error

<img width="959" height="533" alt="image" src="https://github.com/user-attachments/assets/89877c7c-4192-4757-b94a-a8ddf14a1402" />

Lets validate, whether my web subnet custom security list is listening ingress on port 80 or not

<img width="952" height="495" alt="image" src="https://github.com/user-attachments/assets/fa7501e7-b057-4773-84db-43bcd9fee844" />
<img width="798" height="379" alt="image" src="https://github.com/user-attachments/assets/a82b2427-c6d7-4b6b-8957-a6b40f301b8c" />

now again checked the url and found that its still not running but the error is changed now its showing 502 bad gateway

<img width="959" height="539" alt="image" src="https://github.com/user-attachments/assets/ad2e6fac-8e26-4b6a-a8d5-94746eeb424e" />

Let's check server level firewall now,

<img width="635" height="173" alt="image" src="https://github.com/user-attachments/assets/5503b77c-5a3a-4a9f-8e86-23c775f4057b" />

As we can see it's running so lets stop it.

<img width="629" height="182" alt="image" src="https://github.com/user-attachments/assets/60f95b9d-8e8d-42d3-a65d-894e7103ee93" />

Now, we can see load balancer health is good

<img width="956" height="455" alt="image" src="https://github.com/user-attachments/assets/ab7b6f84-09c6-4ba4-a7ff-b5cf48908313" />

Now let's validate by running load balancer IP in google and see if it works ?

<img width="959" height="529" alt="image" src="https://github.com/user-attachments/assets/ef3cad90-2cf3-4104-8cb1-8a13a618b6d3" />

We can see our application is accessible, let's try to create an incident.

<img width="941" height="506" alt="image" src="https://github.com/user-attachments/assets/2a885762-ec7d-4aa6-8c0e-2b1bb6b3071d" />
<img width="959" height="534" alt="image" src="https://github.com/user-attachments/assets/06df59a5-8b22-4087-b03a-be4f60c1b390" />











