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
<img width="638" height="103" alt="image" src="https://github.com/user-attachments/assets/2ea2065d-7136-49d9-a608-c4d1f9b410ba" />

> **`Note: This troubleshooting scenario highlights that even when network-level configurations (such as OCI Security Lists and NSGs) are correctly set and basic connectivity (ping) is successful, port access issues can still occur due to host-level firewalls like firewalld.`
> `It is important to verify and manage firewall rules on the target server, as blocked or missing ports in firewalld can prevent application access. Ensuring the required ports are added and the firewall is properly configured resolves the issue and restores connectivity.`**

