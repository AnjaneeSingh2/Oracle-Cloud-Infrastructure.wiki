## Network Troubleshooting Scenario 

* **Server A** and **Server B** are located within the same subnet.
* **Ping connectivity is successful** between both servers.
* **OCI Security List / NSG rules** are already correctly configured.
* Despite this, access to specific ports **(e.g., 80, 8080, 22, 443)** is not working.
* The issue may be caused by the **Linux firewall (firewalld)** on the target server.

**Troubleshooting Steps**

**1. Verify Basic Connectivity**

```
ping 129.153.141.18
```

We can see the ping works, which means our host ip is reachable

<img width="806" height="511" alt="image" src="https://github.com/user-attachments/assets/3d25f728-2562-4517-a84f-22c37c48ae37" />

**2. Verify Port Connectivity**

From source IP

```
telnet 129.153.141.18 22
```
<img width="638" height="103" alt="image" src="https://github.com/user-attachments/assets/2ea2065d-7136-49d9-a608-c4d1f9b410ba" />

**3. To check firewalld status**

To check status of firewalld
```
systemctl status firewalld
```

<img width="1008" height="315" alt="image" src="https://github.com/user-attachments/assets/cb43d371-fcf3-4a68-bc75-283ade49c8e7" />

To enable firewalld
```
systemctl enable firewalld
```
To start firewalld
```
Systemctl enable firewalld
```
To disable firewalld
```
systemctl disable firewalld
```
To stop firewalld
```
systemctl stop firewalld
```

**4. To check which ports are allowed**

```
firewall-cmd --list-ports
```
If the port is not listed, it is either blocked by the firewall or not added into it

<img width="708" height="74" alt="image" src="https://github.com/user-attachments/assets/26a1ed60-2f97-46fb-a4f3-9d2a33a69cb2" />

**5. To add port**

example-
```
firewall-cmd --permanent --zone=public --add-port=80/tcp
```

<img width="926" height="92" alt="image" src="https://github.com/user-attachments/assets/8405d1c3-5861-4dbd-b54c-44e9b777c5b6" />

Reload the firewalld
```
firewall-cmd --reload
```

<img width="692" height="107" alt="image" src="https://github.com/user-attachments/assets/45f7121e-36b3-430b-b5b1-c6e8cac07cdf" />

We can see our port is added in firewalld

**6. Let's check port reachability again**

```
telnet 129.153.141.18 80
```
<img width="717" height="90" alt="image" src="https://github.com/user-attachments/assets/04142ddc-9e8a-486f-b33a-37307786f2da" />

As, we can see the port connectivity is not working, let's try to troubleshoot further.

Pre-checks- We have verified that port 80 was added in ingress rule of our security list, and the port has been added to our firewall as well.

A **"Connection refused"** error indicates - 

✅ Network is reachable

❌ No service is listening on the destination port (port 80 here)

Verification Command Used

```
ss -tulnp | grep :80
```
<img width="552" height="83" alt="image" src="https://github.com/user-attachments/assets/79b9008d-060e-4b1c-979c-b20b0fcba057" />

As the command returns nothing, it confirms:

* No process is listening on port 80
* This is the exact reason for the Connection refused error


✅ Solution Steps

1️⃣ Install Apache Web Server (httpd)

```
sudo yum install httpd -y
```
<img width="1776" height="791" alt="image" src="https://github.com/user-attachments/assets/b183494e-adc9-4e64-b16a-c28f44aa391d" />

* Downloads and installs the Apache HTTP Server
* Provides a service that can listen on port 80

2️⃣ Start Apache Service

```
sudo systemctl start httpd
```
<img width="973" height="544" alt="image" src="https://github.com/user-attachments/assets/f6db8b31-31db-4563-a425-bec5a22866a9" />

* Starts the web server
* Begins listening on port 80

3️⃣ Enable Service at Boot 

```
sudo systemctl enable httpd
```
<img width="1171" height="442" alt="image" src="https://github.com/user-attachments/assets/2ee0fb4c-5c49-47f9-adc9-02a74d6323b0" />

* Ensures Apache starts automatically after reboot

✅ Verification Steps

```
systemctl status httpd

```
🔍 Verify Port 80 is Listening

```
ss -tulnp | grep :80
```
<img width="1733" height="65" alt="image" src="https://github.com/user-attachments/assets/a69951ab-d73e-49e1-b21b-ebcc8cdf2a2c" />

✔ Confirms:

* Apache is successfully bound to port 80
* The server is ready to accept HTTP connections

After starting Apache:

```
telnet 129.213.176.52 80
```
<img width="525" height="82" alt="image" src="https://github.com/user-attachments/assets/4d774efb-460c-41d6-a433-2212ca5c4b65" />

✔ This confirms:

* The service is reachable
* Port 80 is open and actively listening

### Scenario Analysis

🔹 **Scenario A: Port 22 (SSH) – Works by Default**

* Cloud instances are pre-configured with **SSH enabled**
* An SSH service (**sshd**) is **already installed and running**
* Both conditions are satisfied:
  * ✅ Network allows traffic (OCI ingress rules)
  * ✅ Service is actively listening on port 22

✅ Result:

> `Connection succeeds because:`

> `A client request reaches the server and there is an active process ready to respond.`

🔹 **Scenario B: Port 80 (HTTP) – Fails Initially**

* Even though:
  * ✅ OCI ingress rules allow port 80
  * ✅ OS firewall (firewalld) allows port 80

* The critical issue:
  * ❌ No HTTP service (Apache/Nginx) is running
  * ❌ No process is bound to port 80

🎯 Core Concept

Think of ports like **service endpoints:**

* Opening a port in OCI + firewall = **making the endpoint reachable**
* Running a service = **activating the endpoint**

👉 In Scenario B:

* The endpoint (port 80) was reachable
* But it was **inactive (no service attached)**









