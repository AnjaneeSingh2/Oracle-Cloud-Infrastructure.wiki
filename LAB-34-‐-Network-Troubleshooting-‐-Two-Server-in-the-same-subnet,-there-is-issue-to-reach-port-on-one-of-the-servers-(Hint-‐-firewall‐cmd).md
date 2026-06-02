## Network Troubleshooting Scenario 

* **Server A** and **Server B** are located within the same subnet.
* **Ping connectivity is successful** between both servers.
* **OCI Security List / NSG rules** are already correctly configured.
* Despite this, access to specific ports **(e.g., 80, 8080, 22, 443)** is not working.
* The issue may be caused by the **Linux firewall (firewalld)** on the target server.

**Troubleshooting Steps**

**1. Verify Basic Connectivity**

From Server A, check connectivity to Server B:

```
ping 