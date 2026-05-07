## Object Storage in OCI

_**Object Storage** in **Oracle Cloud Infrastructure** (OCI) is a scalable and secure service used to store **large volumes of unstructured data**, such as files, images, videos, backups, and log files._
_Data is stored as **objects within buckets**, instead of using a traditional file system structure. This makes Object Storage highly flexible, durable, and easy to manage for a wide range of use cases._

## Key Features of OCI Object Storage

📦 Stores Unstructured Data

* Files, images, videos
* Application logs
* Backups and archives
* Media and static content

♾️ Highly Scalable

* Automatically scales as data grows
* No need to manage storage size manually

🔐 Secure and Durable

* Data is encrypted at rest and in transit
* Designed for **high durability and availability**
* Supports access control using IAM policies

🌍 Accessible from Anywhere

* Access data using:

(a) OCI Console

(b) APIs
* Suitable for global applications

## Types of Object Storage in OCI

1. Standard Object Storage

* Used for frequently accessed data
* Low latency and high performance

2. Archive Storage

* Used for infrequently accessed data
* Lower cost than standard storage
* Ideal for long-term backups and compliance data

### Common Use Cases

✅ Backup and recovery
✅ Storing application data
✅ Hosting static websites
✅ Media and content storage
✅ Log and audit data storage

## Benefits of Using Object Storage

* Cost‑effective storage solution
* No infrastructure management
* High availability and durability
* Easy integration with other OCI services

## Steps to create object storage configuration

Step 1- Navigate to burger menu, and select the option storage and then click on object storage & archive storage

<img width="959" height="437" alt="image" src="https://github.com/user-attachments/assets/9520a723-5946-4bc5-91a7-120458448b3b" />

> **In Oracle Cloud Infrastructure (OCI) Object Storage, a bucket is a logical container used to store and organize objects (files, data, backups, etc.).**

Step 2- To create bucket 

<img width="959" height="488" alt="image" src="https://github.com/user-attachments/assets/6d9f8d5e-068a-4fb4-8b6e-e00366ee5b17" />
<img width="954" height="485" alt="image" src="https://github.com/user-attachments/assets/6a5f3028-1c9b-41ae-b9c4-84a73eb537db" />

Step -3 To upload objects in bucket

<img width="959" height="488" alt="image" src="https://github.com/user-attachments/assets/b6d306e2-a02c-47e6-a882-ac01a0f69f4a" />
<img width="955" height="479" alt="image" src="https://github.com/user-attachments/assets/c55be9fa-62a6-4751-9a68-beafff1e074f" />
<img width="959" height="253" alt="image" src="https://github.com/user-attachments/assets/d6225299-cc9c-448d-b5ce-25c7964d61e3" />
<img width="958" height="478" alt="image" src="https://github.com/user-attachments/assets/dd8596ae-395c-405f-9824-32e03e4212db" />
<img width="956" height="479" alt="image" src="https://github.com/user-attachments/assets/3850ddba-ce2f-41f8-be25-08539010546f" />
<img width="958" height="488" alt="image" src="https://github.com/user-attachments/assets/884d0560-00ad-4485-8b59-9323a1a7be97" />

Step 4- To Create Pre-Authenticated request

> **A PAR allows anyone who has the link to perform specific actions on an object or bucket, even if they don’t have an OCI account and are not logged in.**
> **Think of it like a secure, temporary, permission‑scoped share link.**

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/728fd73b-2043-4685-97a7-aac57b4053ac" />
<img width="958" height="482" alt="image" src="https://github.com/user-attachments/assets/1c2a0fe9-da75-447b-8e0f-7e52622c9ae4" />
<img width="763" height="435" alt="image" src="https://github.com/user-attachments/assets/3618ebab-2827-49c6-be47-4d77d47e2ee7" />

If we paste the copied link in browser, it'll show the uploaded picture
<img width="959" height="536" alt="image" src="https://github.com/user-attachments/assets/cf7fd429-57f2-43f9-85a3-07263359a214" />

Step 5- To create Lifecycle policy rules

> **Lifecycle Policy Rules are used to automatically manage objects over time—for example, deleting old data or moving it to lower‑cost storage—without manual intervention.**

> * Move to archive (for long-term, cheaper storage)
> * Delete (to free up space)
> * Move to infrequent access (if you don’t use the file often)

<img width="959" height="475" alt="image" src="https://github.com/user-attachments/assets/902611b8-12e4-4965-854d-ccd70498a1c0" />
<img width="956" height="420" alt="image" src="https://github.com/user-attachments/assets/9e274438-c3b2-42f0-abd8-4312218e4b8b" />

As shown in the screen below, we do not have the required permissions, so we must update the bucket policy first.

<img width="930" height="272" alt="image" src="https://github.com/user-attachments/assets/ebfe3a5d-7562-4dcf-81da-c3a680162905" />
<img width="958" height="475" alt="image" src="https://github.com/user-attachments/assets/15042932-6a74-4205-90b9-7beb328aa28e" />
<img width="957" height="481" alt="image" src="https://github.com/user-attachments/assets/0c7c1358-d28d-4d0d-b2f1-21cd9232e407" />
<img width="939" height="158" alt="image" src="https://github.com/user-attachments/assets/4ac9058a-beb0-4249-945a-0b505f4064c5" />
<img width="916" height="460" alt="image" src="https://github.com/user-attachments/assets/f82c3fe7-5f0c-4db8-9ed8-134fc2f6145d" />

Step 6- To Create Retention rule

> A retention rule in an OCI bucket is like putting a **“do not delete or modify”** sticker on your files for a specified period of time.

> During this period, **no one can delete or modify the files — not even administrators**.

> You can choose between:
> * Time‑bound rules (for example, retain files for 90 days)
> * Indefinite rules (retain files permanently until the rule is removed)

> If you **lock** the retention rule, it becomes permanent — even Oracle Support cannot undo it. Because of this, retention rules are very powerful and must be used with great care.

<img width="958" height="373" alt="image" src="https://github.com/user-attachments/assets/4ac81459-047b-469d-b683-f7c18c240174" />
<img width="958" height="469" alt="image" src="https://github.com/user-attachments/assets/f2645222-e88c-4d1c-87be-dcdc4d4531e8" />
<img width="920" height="371" alt="image" src="https://github.com/user-attachments/assets/7c61fe2d-303b-4ab7-bf72-c3a673974779" />







