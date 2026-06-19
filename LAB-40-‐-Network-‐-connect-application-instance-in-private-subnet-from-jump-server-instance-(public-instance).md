## 🧪 Configuring Network Connectivity for Two-Way Communication

### 🎯 Objective

The aim of this lab is to configure **two-way (bi-directional) network communication** between:
* A **Jump Server (jump-server)** in a Public Subnet
* An **Application Server (app-server)** in a Private Subnet within the same OCI Virtual Cloud Network (VCN)

### 🏗️ Architecture Summary

In a secure cloud setup, sensitive workloads (like applications or databases) are placed inside a **Private Subnet** to prevent direct exposure to the internet.
To safely access these internal systems, a **Jump Server** is deployed in a **Public Subnet**.

### 🔑 Access Flow:
* Connect to Jump Server using its Public IP
* From the Jump Server, connect to the Private Server using its Private IP

This ensures that the private resources remain protected while still accessible for administration.

## 📘 Core Concept: Jump Server
A Jump Server is a **secure, internet-facing VM** that acts as a bridge to access private resources.

✅ Purpose
* Serves as the **only entry point** to internal servers

✅ Functionality
* Users first login to the Jump Server
* Then connect internally to the Application Server

✅ Security Advantage
* Reduces exposure by keeping private systems off the internet
* We need to open security ports (like Port 22 for SSH) for one public instance rather than all your internal servers.

### ✅ Prerequisites
Before proceeding, ensure:
* OCI account is active
* A VCN with:
  * Public Subnet
  * Private Subnet
* Internet Gateway configured
* SSH Key pair available

## Steps to access application instance in private subnet from jump server instance

Step 1- Login to jump server via public key

<img width="825" height="243" alt="image" src="https://github.com/user-attachments/assets/b6949e84-a247-49e2-b664-c9e59fcc1348" />

Step 2- Add ingress and Egress security rule of public subnet
<img width="1440" height="220" alt="image" src="https://github.com/user-attachments/assets/2898e8b5-13c4-4582-84cd-56124e3a3dd7" />
<img width="1469" height="52" alt="image" src="https://github.com/user-attachments/assets/88edf3b5-08cb-409e-9bce-793e3b1bfff6" />

Step 3- In Ingress rule we have given the IPv4 CIDR Block of public subnet with the protocol ICMP
Note-(Here if we don't define anything in egress rule still ping will work)

<img width="1063" height="116" alt="image" src="https://github.com/user-attachments/assets/84f5855c-d21e-43da-9017-bcb108bacd7b" />
<img width="1265" height="617" alt="image" src="https://github.com/user-attachments/assets/1877d6c7-f7fd-498f-b922-e139286ccd0f" />
<img width="1603" height="621" alt="image" src="https://github.com/user-attachments/assets/6d765179-0ee9-48bd-a100-70101fbe42fa" />

Egress- 
<img width="1330" height="55" alt="image" src="https://github.com/user-attachments/assets/4df46849-3f6f-47cc-b3dd-77c2139c619d" />

Step 4- Now, let's attempt to ping the application server from the jump server using the command ping
<img width="669" height="311" alt="image" src="https://github.com/user-attachments/assets/0a1ee331-d104-42bf-85fb-906839deb3e7" />

Step 5- Now for telnet to connect on port 22 we need to add just one Ingress rule in private subnet,here we have given the source CIDR as IPv4 CIDR Block of public subnet with the protocol TCP and destination port 22

Ingress Rule
<img width="1455" height="77" alt="image" src="https://github.com/user-attachments/assets/b3b5713c-1d6d-41e4-bcfa-ba730f5fbcf2" />

Step 6- We can see telnet on port 22 is working now means connection is established to app server

<img width="724" height="124" alt="image" src="https://github.com/user-attachments/assets/76f6153b-fb82-4740-b769-338d0f4e498d" />


Step 7 - To configure the private instance first generate private key on jump server

Now create a directory named Keys

<img width="456" height="105" alt="image" src="https://github.com/user-attachments/assets/3e76f414-f3d4-4fb8-8f63-46450ab41509" />

Step 8 - Now let's create a file named private key in pem format (like privatekey.pem) and paste the key in edit format inside the file

<img width="559" height="81" alt="image" src="https://github.com/user-attachments/assets/b2b540df-de8d-4bf8-a005-0b67e546ede5" />
<img width="710" height="1018" alt="image" src="https://github.com/user-attachments/assets/544e89a3-7f97-4e09-bf6e-98243bdb143b" />
<img width="661" height="87" alt="image" src="https://github.com/user-attachments/assets/c698355b-2fa0-4f16-a337-a01b77378ba7" />

Step 9 - To check location of our private key and grant it read and write access give

```
pwd
```

```
chmod 600 privatekey.pem
```
<img width="675" height="254" alt="image" src="https://github.com/user-attachments/assets/cbad2a32-4417-44e8-b437-5c2d8dd6db90" />

Step 10 - Now, try to access the private application server(app-server) by executing the following command.

```
ssh -i /root/keys/privatekey.pem opc@10.0.1.87
```

<img width="761" height="180" alt="image" src="https://github.com/user-attachments/assets/6a5b660b-43cf-4540-a4f0-bc0f2b2f5b3a" />
 








