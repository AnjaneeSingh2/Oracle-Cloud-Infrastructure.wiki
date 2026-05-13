## To Troubleshoot firewall issue

Step 1- Navigate to Networking and select the option Virtual Cloud Networks

<img width="959" height="449" alt="image" src="https://github.com/user-attachments/assets/8f9c2d33-db18-4663-906b-a8013fd0c47e" />

Step 2- Navigate to the compartment where our network is created

<img width="959" height="428" alt="image" src="https://github.com/user-attachments/assets/d2a89fe3-fe21-42ea-aa1e-c110e3c62723" />

Step 3- Under Amazon-Network go to subnet tab and click on [public subnet-Amazon-Network], as our instance is hosted on it.

<img width="959" height="461" alt="image" src="https://github.com/user-attachments/assets/d91e573c-e877-4052-b88e-eb8a5c7c0727" />

Step 4- Inside public subnet-Amazon-Network go to security tab which is equivalent to firewall and select the option [Default Security List for Amazon-Network]

<img width="953" height="468" alt="image" src="https://github.com/user-attachments/assets/3ba896b2-ad0e-46ee-a214-6b5e64124dd4" />

Step 5- Under Default Security List for Amazon-Network select the tab security rules

<img width="956" height="483" alt="image" src="https://github.com/user-attachments/assets/758ce825-a37e-4dbe-aa5a-57d37f2fe1f5" />
<img width="915" height="236" alt="image" src="https://github.com/user-attachments/assets/85664aff-a7bd-4ebd-add4-6400e20d6ef3" />

✅ **Ingress Rules (Incoming Traffic)**

* Control **incoming traffic** to a network/resource.
* Define **what traffic is allowed** into the network.
* Typically **more restrictive** because they protect your system.

✅ **Egress Rules (Outgoing Traffic)**

* Control **outgoing traffic** from a network/resource.
* Define **what traffic is allowed** out of the network.
* Often more **permissive by default**, but **not inherently lenient**—this depends on configuration and security policies.

Step 6- To form a connectivity via putty this rule is mandatory 

<img width="900" height="291" alt="image" src="https://github.com/user-attachments/assets/db0db29f-8678-498e-8c7c-4fad0b18212e" />

Step 7- As we can see "TCP traffic for ports: 22 SSH Remote Login Protocol" rule is there hence we can login.

<img width="804" height="518" alt="image" src="https://github.com/user-attachments/assets/d23b1b33-6e99-43d3-8058-2aff98c8a114" />

Step 8- What if we delete the rule "TCP traffic for ports: 22 SSH Remote Login Protocol" ?

<img width="909" height="337" alt="image" src="https://github.com/user-attachments/assets/56c60313-8ce9-4946-87d3-93492838b67e" />

We'll not be able to login

<img width="803" height="512" alt="image" src="https://github.com/user-attachments/assets/2ff359c1-b60c-4756-8de6-2f82b2cc6183" />

Step 9- To fix the issue lets add back the rule "TCP traffic for ports: 22 SSH Remote Login Protocol"

<img width="943" height="427" alt="image" src="https://github.com/user-attachments/assets/d42bb4b5-a511-4418-b8de-420ce1ae62b2" />

Now, let's try to login again

<img width="809" height="517" alt="image" src="https://github.com/user-attachments/assets/1893c287-cb3a-4bfe-a344-5033ffe68f50" />

## 🔧 Troubleshooting Routes and Gateways

Step 1- Inside public subnet-Amazon-Network, we'll see the route table

<img width="677" height="427" alt="image" src="https://github.com/user-attachments/assets/2b1e2694-89bb-4119-9adc-f2ef8bcc50e5" />
<img width="917" height="427" alt="image" src="https://github.com/user-attachments/assets/74728c0d-2e62-4eb5-9e10-bd3371a391cd" />

If we delete the route rule, we'll not be able to connect to internet

<img width="896" height="256" alt="image" src="https://github.com/user-attachments/assets/9b50741f-07c9-436d-b41b-213ac662fa06" />
<img width="811" height="518" alt="image" src="https://github.com/user-attachments/assets/67a9cff1-d75f-4f0c-8cf1-451115bc6a6b" />


