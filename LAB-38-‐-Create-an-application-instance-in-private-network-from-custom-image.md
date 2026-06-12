# 🔐 Custom Image Management and Server Hardening

## 🔹 1. Image Types in Cloud

### 🖥️ Default Image (Vendor-Provided)

When creating a Virtual Machine (VM) in cloud platforms like **OCI**, the starting point is typically a default image.

**Characteristics:**
- Basic OS installation (Oracle Linux, Ubuntu, Windows Server)
- Includes only essential system components
- No organization-specific configurations
- No pre-installed enterprise tools or software
- Requires manual setup before production use

> ✅ Summary: A default image is a **baseline system**, not ready for enterprise deployment.

### 🧩 Custom Image (Golden Image)

A Custom Image is created from a VM that has already been configured and validated.

**Characteristics:**

- Contains pre-installed applications and tools (`httpd`, `unzip`, etc.)
- Includes security configurations and patches
- Acts as a reusable template (Golden Image)
- Ensures identical setup across all new VMs

> ✅ Summary: A custom image is a **pre-configured, production-ready template**.

## 🔐 2. Security Hardening

### 🛡️ What is Security Hardening?

Security Hardening is the process of reducing system vulnerabilities by limiting unnecessary exposure.

**Includes:**
- Disabling unused services, ports, and daemons  
- Applying OS and security updates  
- Installing enterprise tools and firewall configurations  
- Enforcing access control policies (SSH, password rules)  

> 🎯 Goal: Reduce the attack surface and improve system security.

### 🔒 Hardened Server / Hardened Image

A Hardened Server is a system where all security measures are applied and verified.

**Workflow:**
1. Launch VM using default image  
2. Apply security configurations and install required software  
3. Perform validation checks  
4. Capture the system as a Custom Hardened Image  

> ✅ Result: Future VMs inherit a secure and standardized configuration.

## 🎯 3. Purpose of Custom Images

Configuring every server manually is inefficient and error-prone. Custom images solve this problem.

### ✅ A. One-Time Setup & Validation

- Configure a single master VM  
- Install required tools and apply security policies  
- Validate system compliance  
- Create image after successful validation  

> 👉 Eliminates repeated configuration and validation tasks

### ⚡ B. Scalability & Reusability

- Use the same image to deploy multiple servers  
- Maintain identical configurations across environments  
- Reduce human errors and inconsistencies  

> 👉 Ensures uniform infrastructure at scale

## 💰 4. Billable Size (Image Storage)

Custom Images consume storage in the cloud environment.

**Key Points:**
- Default images → Typically free ✅  
- Custom images → Charged based on storage usage 💾  
- Installing additional software increases image size  

**Example:**
- "8 GB Billable" = Image occupies 8 GB storage  

> 📌 Larger images result in higher storage costs

## 📊 5. Comparison: Default vs Custom Image

### 🔍 Overview

#### 🖥️ Default Image
- Provided by cloud vendor  
- Minimal OS setup  
- No hardening applied  
- Requires manual configuration  
- Slower deployment process  

#### 🧩 Custom (Hardened) Image
- Created by organization  
- Fully configured and secured  
- Includes required tools and software  
- Ready for immediate deployment  
- Faster and consistent  

## ✅ Key Takeaways

- 🔐 Custom images ensure secure deployments  
- ⚡ Reduce provisioning time significantly  
- 🔄 Maintain consistency across infrastructure  
- 📋 Simplify auditing and compliance  

<img width="2500" height="2268" alt="image" src="https://github.com/user-attachments/assets/b20e9a33-f238-4854-98ec-89f26218facf" />

## 🧩 Steps to create custom image

Step 1- Install a security software on our instance.

```
 yum install unzip
```
<img width="798" height="274" alt="image" src="https://github.com/user-attachments/assets/5907f179-c2bf-4bd8-92b5-36dff86bffa9" />

```
yum install curl
```
<img width="801" height="159" alt="image" src="https://github.com/user-attachments/assets/deba0050-6cd9-4d38-b25b-524cd5c64157" />

```
yum install telnet
```
<img width="851" height="684" alt="image" src="https://github.com/user-attachments/assets/59c20218-1784-4e25-aadc-f64b1c1ad8f7" />

```
yum install httpd
```
<img width="969" height="559" alt="image" src="https://github.com/user-attachments/assets/996f9db3-5fae-48eb-a055-0168db39b50f" />
<img width="953" height="901" alt="image" src="https://github.com/user-attachments/assets/05604f07-5fcc-4d2d-b7a7-c1f36a81337b" />
<img width="934" height="194" alt="image" src="https://github.com/user-attachments/assets/bd0b7ccd-5e87-4a21-bff5-e5ff157d7651" />

To verify installation
```
yum list installed unzip curl telnet httpd
```
<img width="761" height="143" alt="image" src="https://github.com/user-attachments/assets/224431d9-a8c0-4ea9-a6cc-75bb7fa4d0fb" />

📦 Briefing of Installed Packages

📂 unzip

**Overview:**  
`unzip` is a utility used to extract files from compressed `.zip` archives.

**Use Cases:**
- Extract application packages  
- Restore backups  
- Manage compressed files  

🌐 curl

**Overview:**  
`curl` is a command-line tool used for transferring data to and from servers using multiple protocols.

**Use Cases:**
* API interaction (HTTP/HTTPS)
* Download/upload files
* Test service endpoints

🔌 telnet

**Overview:**  
`Telnet` is a network diagnostic utility used to test TCP connectivity between systems.

**Use Cases:**
* Verify if a port is reachable
* Check service availability
* Troubleshoot connectivity issues

🌍 httpd (Apache HTTP Server)

**Overview:**  
`httpd` is the Apache HTTP Server package used to serve web applications and content over HTTP/HTTPS.

**Use Cases:**
* Host websites
* Serve static and dynamic content
* Configure web server environments

Step 2- Create the Custom Image via OCI Console

Once all required applications and configurations have been successfully implemented on the source instance, a **Custom Image** can be created using the OCI Console.

<img width="755" height="388" alt="image" src="https://github.com/user-attachments/assets/2fdeda7f-4eaa-4468-ab33-60ed5861e4df" />
<img width="947" height="472" alt="image" src="https://github.com/user-attachments/assets/64150b3a-4369-4cf1-9bd6-33ca0ec5ce43" />
<img width="959" height="392" alt="image" src="https://github.com/user-attachments/assets/b8ab01ce-b557-4df4-8851-aa91543d02f2" />

Step 3- Let's create a New Instance using Custom Image

<img width="740" height="383" alt="image" src="https://github.com/user-attachments/assets/78027eba-b948-4775-97cd-614551746581" />
<img width="744" height="389" alt="image" src="https://github.com/user-attachments/assets/ca66116b-2ada-4402-8e9c-59cc11aa01e2" />
<img width="843" height="201" alt="image" src="https://github.com/user-attachments/assets/42919f70-9ef2-48a6-83bd-371353294446" />

Step 4- Validate the Custom Image Configuration

After launching a new instance using the Custom Image, log in to the system and verify that all required software packages and configurations are correctly applied.

To verify installation
```
yum list installed unzip curl telnet httpd
```
<img width="831" height="169" alt="image" src="https://github.com/user-attachments/assets/5d2ccf94-5f38-4873-a1cf-1b24c013dc94" />
