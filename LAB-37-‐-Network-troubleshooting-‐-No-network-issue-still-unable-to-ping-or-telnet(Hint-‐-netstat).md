## Steps to Troubleshoot an Application Outage

The setup includes two servers: one acting as the application server and the other as the user-facing server.

The application instance is referred to as **prod_app_server**, while the user-facing instance is called **user_app_server**.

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



