## To Encrypt Object storage with Custom managed Keys

Navigate to storage and then select the option bucket

### Case -A 

To assign Custom managed Keys before creating Object storage

<img width="679" height="232" alt="image" src="https://github.com/user-attachments/assets/7e2a6093-132d-4cab-8145-50634b2df322" />
<img width="950" height="356" alt="image" src="https://github.com/user-attachments/assets/1bc427c4-ab15-4b51-881c-330e4a715c75" />

we got the below error because we don't have policy assigned, so let's create the policy first
```
allow service objectstorage-us-ashburn-1 to use keys in compartment hub-compute-and-storage-compartment
```
<img width="953" height="426" alt="image" src="https://github.com/user-attachments/assets/8e657520-8386-4a7b-b9c9-230bef0ff4e7" />

Now, let's try to assign Custom managed Keys

<img width="949" height="274" alt="image" src="https://github.com/user-attachments/assets/19de7beb-6f7d-4816-b82a-761119b95fe9" />
<img width="914" height="195" alt="image" src="https://github.com/user-attachments/assets/6ed7d13b-c277-4371-91a0-b926cb2fb8b3" />
<img width="917" height="363" alt="image" src="https://github.com/user-attachments/assets/a77d8faa-d3d1-48d5-a84d-c7c0a0831edb" />

### Case -B

To assign Custom managed Keys to existing object storage

Click on the option Assign 

<img width="912" height="383" alt="image" src="https://github.com/user-attachments/assets/b5d5b5fa-07fb-4e84-ab98-03ff3f9fb8c3" />

Now, assign vault key existing bucket

<img width="767" height="431" alt="image" src="https://github.com/user-attachments/assets/a0c7db67-8b5a-458f-b9bb-29c278342ec6" />
<img width="917" height="363" alt="image" src="https://github.com/user-attachments/assets/805cc976-cb3e-44c7-b330-e1b99439ea5f" />

## Architectural Choice: Case A vs. Case B

| Metric | Case A (At Creation) | Case B (Post-Creation / Existing) |
| :--- | :--- | :--- |
| **Operational State** | 🟢 **Ideal Best Practice** | 🟢 **Fully Supported (Zero Downtime)** |
| **Downtime** | **Zero.** Built natively during bucket creation. | **Zero.** Live-updates the encryption pointer. |
| **Complexity** | **Single Step.** Passed during the initial API/UI call. | **Single Step.** Assigned via the bucket's details page. |
| **Data Impact** | Applies to all newly uploaded objects. | Applies to all **newly uploaded objects** post-assignment. Existing objects retain their original encryption unless re-encrypted. |

> ### 🧠 Key Architectural Difference: Object vs. Block Storage
> While a Block/Boot volume requires instance shutdown, manual backup, and volume swapping to switch to a CMK (Case B), an Object Storage bucket can be upgraded to a CMK instantly while remaining active and online.
