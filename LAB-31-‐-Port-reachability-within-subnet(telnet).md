## Port reachability within subnet(telnet)

****> URL uses the protocol STTPS and it runs on a default port 443****

Step 1- Let's try to telnet on ip 103.218.237.109 for checking port connectivity, as we can see it doen't work because we have don't have telnet software installed

<img width="642" height="75" alt="image" src="https://github.com/user-attachments/assets/ebf7581c-a80f-4f64-832c-7ac868957d1b" />

```
yum install telnet
```
Step 2- As we can see we're not able to download package because we don't have TCP protocol in egress rule, so let's add it.

<img width="995" height="598" alt="image" src="https://github.com/user-attachments/assets/63d74fa8-137b-4a94-9ea1-540243bb06c1" />

Step 3- Click on add egress rule and add the CIDR as 0.0.0.0/0 and protocol as TCP, to allow ports

<img width="765" height="419" alt="image" src="https://github.com/user-attachments/assets/459e83d0-9c24-475b-99e2-53843baa2395" />

Step 4- Now we can see we're able to download the software

<img width="1149" height="864" alt="image" src="https://github.com/user-attachments/assets/2b7ef02b-d0f6-44d6-9d2a-7a561ebf1a13" />

Step 5- Now let's try to run the telnet command again for port connectivity and it works

<img width="704" height="111" alt="image" src="https://github.com/user-attachments/assets/797d5d6d-33bb-4d60-80d5-f7f02b021a3e" />

Step 6- Let's try to make it little restrictive, so let's add egress rule and give CIDR as 0.0.0.0/0 and just allow port 443

<img width="762" height="432" alt="image" src="https://github.com/user-attachments/assets/a203a9ec-3666-4c1c-b2a8-6acdd1e6af5f" />
<img width="643" height="83" alt="image" src="https://github.com/user-attachments/assets/eae0f2f9-4f9f-409a-8d81-fc3e2decd028" />

## To perform private connectivity from [prod_app_server] to [dev_app_server] via telnet

Step 1- Let's try to telnet {our target server ip} for checking port connectivity, and we can see it doesn't work because we don't have the ingress rule added

<img width="633" height="75" alt="image" src="https://github.com/user-attachments/assets/3bab8c78-6ce7-4cc0-bde6-e7d34b2b5df4" />

Step 2- Let's add ingress rule and provide source CIDR(our source server IP) and allow protocol TCP on destination port 22

<img width="958" height="470" alt="image" src="https://github.com/user-attachments/assets/640a7838-c4c1-4493-a77a-ff177b3ca8d9" />

Step 3- We can see still doen't work because we have not added target IP to our Egress rule, so let's add it

<img width="633" height="75" alt="image" src="https://github.com/user-attachments/assets/4661e14c-a9bb-4183-867d-1bbef4b0387e" />

Step 4- click on add egress rule and give destination CIDR as {our targer server ip} and allow protocol TCP on destination port 22

<img width="959" height="470" alt="image" src="https://github.com/user-attachments/assets/42687b16-e7f7-47e3-9e29-7124319ebbbf" />

Step 5- Now we can see the telnet command works via target IP, to validate our IP and Port

<img width="503" height="145" alt="image" src="https://github.com/user-attachments/assets/cb998d67-4e7b-4604-a478-4e22fb3d7f6e" />

