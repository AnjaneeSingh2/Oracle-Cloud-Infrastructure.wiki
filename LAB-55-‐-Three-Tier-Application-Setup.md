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

## Create first Application on Bastion server(ITSM Application)