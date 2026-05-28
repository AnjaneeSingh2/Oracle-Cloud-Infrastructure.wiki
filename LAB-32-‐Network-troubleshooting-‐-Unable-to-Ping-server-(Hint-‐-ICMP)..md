## ✅ Why We Avoid Default Security List in OCI

🔴 **1. Default Security List is Overly Permissive**

* By default, OCI often allows:
  * All **egress traffic (0.0.0.0/0)**
  * Common inbound rules
* This violates the principle of least privilege

👉 Risk:

* Unnecessary exposure to the internet
* Potential security vulnerabilities

🔴 2. Shared Across Entire Subnet

* Default security list is attached to the whole subnet

👉 Problem:

* Any change affects **all instances**
* Hard to manage different access needs

✅ Example:

* Web server needs port 80/443
* DB server needs port 3306 only

🔴 3. Not Application-Specific

* Different workloads require different rules

→ Default list cannot separate these cleanly

👉 Default SL:

* ❌ Cannot isolate traffic per application
* ❌ Leads to broad rules instead of precise control

🔴 4. Hard to Audit & Maintain

* Over time, rules get added for different needs

👉 Result:

* Messy rule set
* Difficult to track “why a rule exists”
* Increased risk of misconfiguration

🔴 5. Security Best Practice Violation

OCI and cloud security best practices recommend:

* ✅ **Segmentation**
* ✅ **Fine-grained access control**
* ✅ **Minimal exposure**

Default SL:

* ❌ Opposite of these principles

## ✅ Why We Create Custom Security Lists

🟢 1. Fine-Grained Control

* Define rules per application or tier

Example:

* Web Tier → Allow HTTP/HTTPS
* App Tier → Allow only internal traffic
* DB Tier → Allow only DB port from app tier 

🟢 2. Better Security (Least Privilege)

* Only required ports & IPs are allowed

✅ Reduces attack surface significantly

🟢 3. Easier Troubleshooting

* Clear separation of rules

👉 If something fails:

* Quickly identify which security list is responsible

🟢 4. Environment Separation

* Dev / Test / Prod can have different rules

🟢 5. Aligns with NSG-Based Design

* Modern OCI design prefers:
  * **NSG (Network Security Groups) + Custom SL**

### ✅ Real OCI Example

❌ Using Default Security List

```
Subnet: Public-Subnet

Rules:
- Allow TCP 22 from 0.0.0.0/0
- Allow TCP 80 from 0.0.0.0/0
- Allow TCP 3306 from 0.0.0.0/0
```
👉 Problem:

* DB exposed to internet ❌

✅ Using Custom Security Lists

```
Web-SL:
- Allow 80/443 from Internet

App-SL:
- Allow traffic from Web subnet only

DB-SL:
- Allow 3306 from App subnet only
```
👉 Result:

* Secure layered architecture ✅

## Steps to create security list

Step 1- Navigate to security list under hub network to create a new security list

<img width="959" height="481" alt="image" src="https://github.com/user-attachments/assets/5258813b-950c-43a7-9c54-0db071779cd6" />
<img width="959" height="479" alt="image" src="https://github.com/user-attachments/assets/a7f07dde-d23a-4e38-b697-b2f42d8e93f8" />

Step 2- Under Hub Network go to subnet tab and select the option Public Subnet Hub-Network

<img width="952" height="484" alt="image" src="https://github.com/user-attachments/assets/b2922c93-909b-446b-a57e-30d47e591950" />

Step 3- Under Public Subnet Hub-Network select the option add security list

<img width="956" height="479" alt="image" src="https://github.com/user-attachments/assets/acb00f4a-cee3-4c0b-822f-529f6468e3e0" />

Step 4- Add the newly created security list from hub-network to here in Public Subnet Hub-Network's security list

<img width="959" height="470" alt="image" src="https://github.com/user-attachments/assets/c014b748-0796-47f6-a797-b4fc91be3520" />

Step 5- Let's delete the default Security list for Public Subnet Hub-Network

<img width="957" height="481" alt="image" src="https://github.com/user-attachments/assets/e3ecd86b-145c-4416-9b7c-a4e08e0153c0" />
<img width="445" height="162" alt="image" src="https://github.com/user-attachments/assets/69be9081-e7a4-4632-9d44-45c381a1b1c9" />

Step 6- Let's try to perform putty connectivity

As we can see the connectivity is not working because we have deleted default Security list for Public Subnet Hub-Network and the newly added security list doesn't have any rules present.

<img width="805" height="518" alt="image" src="https://github.com/user-attachments/assets/6b3f9de8-8682-4bb0-b767-254fe78f7d9c" />

Step 7- To make the connectivity work, let's go inside the newly added security list 

<img width="957" height="434" alt="image" src="https://github.com/user-attachments/assets/a35c8b18-09c3-48e1-8b09-7731ef78374c" />

Step 8- Navigate to security rules and click on add Ingress rule 

<img width="956" height="478" alt="image" src="https://github.com/user-attachments/assets/d6a95f34-26f7-4db3-982f-a247e43fc470" />

Step 9- Provide the Source CIDR which will be the IP address of network from which we need to allow login to server and select TCP protocol as Port 22 which we'll be using to form SSH connection

<img width="959" height="478" alt="image" src="https://github.com/user-attachments/assets/bc2b612d-d22b-40aa-95f0-a7c2f7fc9eba" />

Step 10- Now let's try to reconnect using putty and we can see the connectivity works

<img width="808" height="517" alt="image" src="https://github.com/user-attachments/assets/9c20c68b-b9a3-409b-a3d4-6f64f9593c7a" />

Step 11- Let's try to ping google and we can see it's not working because we have only allowed incoming traffic not outgoing traffic

<img width="814" height="513" alt="image" src="https://github.com/user-attachments/assets/4da72bf9-0a5d-4b2e-a959-0cc9c68ca7f5" />

Step 12- So, let's add egress rule to provide outgoing traffic

Provide the destination CIDR 0.0.0.0/0 to all IP's and select ICMP protocol, to allow all ports

<img width="959" height="443" alt="image" src="https://github.com/user-attachments/assets/5ec85e9f-8a4a-444b-9172-8890c1dc0b9b" />

Step 13- Now let's try ping google, and the connectivity is working but we can see packet loss because the network was interrupted because no outgoing traffic was present.

<img width="861" height="446" alt="image" src="https://github.com/user-attachments/assets/bb7d4884-c4e0-444c-b2f1-aff10b381b99" />

Step 14- Now let's try to ping again and we can see no packet loss, because the outgoing traffic was already allowed, so there was no interruption in network

<img width="828" height="445" alt="image" src="https://github.com/user-attachments/assets/76b8e18c-8291-4fb0-bda5-11afc4a955d3" />

## 🔒 To perform private connectivity from [prod_app_server] to [dev_app_server]

Step 1- Let's try to ping target IP, and we can see the connectivity doesn't work because there is no ingress rule present to allow the target ip to connect on the source server

<img width="709" height="144" alt="image" src="https://github.com/user-attachments/assets/6a59f286-1924-4d98-a5fd-b161decd0335" />

Step 2- Let's add ingress rule to allow traffic and select the source CIDR as my {source ip) and protocol as ICMP 

<img width="953" height="472" alt="image" src="https://github.com/user-attachments/assets/948ec80b-8923-4317-b17a-d94f6fed304f" />

Step 3- Let's try to ping target ip again and we can see it's not working because we have not added egress rule for outgoing traffic

<img width="709" height="144" alt="image" src="https://github.com/user-attachments/assets/ea216469-0782-4633-85ed-9832e7b6809b" />

Step 4- Let's add egress rule and give destination CIDR as {my target ip} and protocol as ICMP

<img width="958" height="481" alt="image" src="https://github.com/user-attachments/assets/7e59088c-880c-4bf5-9ef3-012704ed3544" />

Step 5- Let's try to ping our target IP and we can see the connectivity is allowed

<img width="913" height="371" alt="image" src="https://github.com/user-attachments/assets/8b911aa3-2a88-4ed0-8f96-37b264a9e66f" />
