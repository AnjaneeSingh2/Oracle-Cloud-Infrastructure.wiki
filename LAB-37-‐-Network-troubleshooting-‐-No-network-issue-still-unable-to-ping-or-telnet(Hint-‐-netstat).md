## Overview

The environment consists of two instances:

* prod_app_server – Hosts the application
* user_app_server – Used to access the application

### Issue Description
The user is unable to establish a connection to the application server using its IP address over port 80.

### Troubleshooting Step
As part of the initial connectivity validation, the OCI Administrator we must request the results of a Telnet test targeting the application server’s IP address on port 80.

### Purpose
This test is used to confirm whether the specified port is accessible from the source server. The outcome helps in identifying potential issues related to network connectivity, firewall configurations, or security list/rule restrictions within OCI.

```                                                        |                             
Application Instance                                       |                              User-App Instance
```           
                                                                          
<img width="1635" height="520" alt="image" src="https://github.com/user-attachments/assets/56ba6577-1ab4-4be5-8f94-cf224260a2c3" />

<img width="604" height="89" alt="image" src="https://github.com/user-attachments/assets/a2118aba-effc-4406-845e-1c0dee7e7a8a" />

**Step 1: Verify Application Status and Port Listening**

**Objective**

Ensure that the application service is running and actively listening on port 80.

**Procedure**

1. Check whether the application is listening on port 80:

```
netstat -plan | grep -i 80
```
<img width="829" height="444" alt="image" src="https://github.com/user-attachments/assets/e98c0857-2cd1-465e-ade4-4a0e45eed49f" />

As, we can see no output returned, it indicates that there is no application running on port 80

2. Verify the application status 

```
systemctl status httpd
```
<img width="921" height="137" alt="image" src="https://github.com/user-attachments/assets/295d72c7-0352-4f6f-b944-d3cc8df50571" />

3. If the service is inactive or stopped, start the application

```
systemctl start httpd
```
```
systemctl enable httpd
```
```
systemctl status httpd
```
<img width="1031" height="464" alt="image" src="https://github.com/user-attachments/assets/ba71d069-7335-4306-8e4d-f0988c88a23b" />

4. Reconfirm that the application is listening to port 80:
```
netstat -plan | grep -i 80
```
<img width="1089" height="293" alt="image" src="https://github.com/user-attachments/assets/4453a6fd-6481-448a-8524-c2b2be2a5137" />

**Expected Result**

The application should be in an active state and listening on port 80.

**Validation Step**

Request the user to test connectivity using:

```
telnet 10.0.0.163 80
```

<img width="523" height="50" alt="image" src="https://github.com/user-attachments/assets/22193d01-c1e6-425b-8468-02933188b69b" />

* If successful → Proceed to confirmation
* If unsuccessful → Move to Step 2

**Step 2: Validate OCI Network Security Rules**

**Objective**

Verify that network-level access to port 80 is permitted.

**Procedure**

1. Ensure the following rules are configured:

 * Ingress Rule (Destination Subnet):

Allow TCP port 80 from the source subnet CIDR

<img width="713" height="299" alt="image" src="https://github.com/user-attachments/assets/74a5b986-3325-49b8-a385-0ba9c31cad94" />

 * Egress Rule (Source Subnet):

Allow outbound TCP traffic to destination subnet on port 80

<img width="745" height="246" alt="image" src="https://github.com/user-attachments/assets/d76656aa-df6d-44ad-85ec-645d16765863" />

**Validation Step**

```
telnet 10.0.0.163 80
```
<img width="602" height="84" alt="image" src="https://github.com/user-attachments/assets/911c25da-6c8b-4dfb-bed3-70a487cc1b0b" />

* If successful → Proceed to confirmation
* If unsuccessful → Move to Step 3

**Step 3: Check server level firewall configuration**

**Objective**

Ensure that the operating system firewall allows traffic on port 80

1. Check currently allowed ports

```
firewall-cmd --list-ports
```
<img width="580" height="65" alt="image" src="https://github.com/user-attachments/assets/9c38cfaf-e79f-40d1-9802-158d53bed9c1" />

2. If port 80 is not listed, add it

```
firewall-cmd --permanent --zone=public --add-port=80/tcp
```
<img width="832" height="75" alt="image" src="https://github.com/user-attachments/assets/f4c18fae-7183-4205-820e-136385352748" />

3. Reload the firewall configuration

```
firewall-cmd --reload
```
<img width="503" height="74" alt="image" src="https://github.com/user-attachments/assets/defe54e5-3ee7-4b8f-a141-5b218572b610" />

4. Verify the port is successfully added.

```
firewall-cmd --list-ports
```
<img width="537" height="67" alt="image" src="https://github.com/user-attachments/assets/564bbd26-06db-4e4d-8d5f-293c86ce35ee" />

**Final Validation**

Request the user to check connectivity again 

```
telnet 10.0.0.163 80
```
<img width="511" height="84" alt="image" src="https://github.com/user-attachments/assets/5462b814-604d-4eb5-aead-f10a5e99421e" />

### Conclusion

This troubleshooting approach validates the issue across three layers:

1. **Application Layer** – Service status and port binding
2. **Network Layer** – OCI security rules (Ingress/Egress)
3. **Host Layer** – OS firewall configuration

### Troubleshooting Flowchart

<img width="399" height="2268" alt="image" src="https://github.com/user-attachments/assets/e878c5d6-d473-44ff-8e91-db75fdd28422" />

