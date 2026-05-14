## ☁️ OCI Cloud Shell

OCI Cloud Shell = a ready-to-use cloud terminal inside your browser for managing OCI resources. 

### ✅ Key Features

* 🖥️ pre-configured environment
Comes with tools like:
  * OCI CLI
  * Git
  * Terraform

* 🌐 Accessible from browser

No installation required—just open it from the OCI Console.

* 🔐 Secure access

Automatically authenticated with your OCI account.

* 💾 Persistent storage

Includes a small amount of storage to save files between sessions.

### ✅ Why it’s useful

* Quickly manage OCI resources without setup
* Run CLI commands directly from the cloud
* Easy for troubleshooting and automation

## 🧑‍💻 How to work on OCI Cloud Shell

Step 1- Go to developer option and select cloud shell

<img width="955" height="484" alt="image" src="https://github.com/user-attachments/assets/8894947d-8566-44ce-8bdb-d194eb7de86f" />

By default, we can see that we are connected to a public network where we can run basic Linux commands.

<img width="943" height="261" alt="image" src="https://github.com/user-attachments/assets/6e90560b-78b0-40b2-a127-fcbe56a636cc" />
<img width="641" height="104" alt="image" src="https://github.com/user-attachments/assets/73d22803-eb27-4f84-a2ef-9fbae19f0af5" />

### 🔐 To connect cloud shell via private network

Step 1- To connect via private network, switch the network from public to "Private network definition list"

<img width="590" height="295" alt="image" src="https://github.com/user-attachments/assets/f1ad879c-3231-4e89-8f6b-1d6cbe391695" />

In above screenshot we can see, multiple networks, let's try to understand what it means?

* Public Network - It connects our cloud shell to internet
* OCI Service Network - OCI Service Network is Oracle’s internal network infrastructure used to host and deliver public cloud services, including Cloud Shell
* Private network definition list - This option allows us to use predefined private network configurations. OCI administrators can create reusable private network definitions.
* Ephemeral Private Network Setup - It is a temporary private network created for short-term communication and automatically removed after use.

Step 2- Now, select Create private network definition option and select the compartment (where you have created the VCN), enter a name for the private network definition, select ‘Use as active network,’ and then click on ‘Create.’”

<img width="632" height="446" alt="image" src="https://github.com/user-attachments/assets/cc479d30-dc1b-4969-b369-a70046d0f3d9" />
<img width="632" height="300" alt="image" src="https://github.com/user-attachments/assets/88a88f36-3f9e-4baa-9dc1-2cefcd6ead83" />

Step 3- After creating if we want to use this private network we need to click on Use as Active Network

<img width="632" height="433" alt="image" src="https://github.com/user-attachments/assets/82ef1c8e-b570-4b81-bff6-033b079a9d28" />

<img width="959" height="481" alt="image" src="https://github.com/user-attachments/assets/c4a1379c-8286-4e4e-b547-0d978a5b204c" />

## 📥 How to download files from cloud shell?

We can only download the files from home directory

Step 1- Let's create a directory and inside that directory we create a file which we will download from OCI cloud shell to our laptop.

<img width="332" height="179" alt="image" src="https://github.com/user-attachments/assets/009e8929-4da7-44eb-a4fe-22e229d3e773" />

Step 2- To download the file, click on setting option and select the option download

<img width="233" height="177" alt="image" src="https://github.com/user-attachments/assets/816f3d64-4c33-447f-8440-80a3f979d6f3" />

Step 3- Give path of file only, as it'll take home path by default

<img width="458" height="182" alt="image" src="https://github.com/user-attachments/assets/bec0ebd0-a833-42e0-86f8-edd4080d8ded" />
<img width="355" height="247" alt="image" src="https://github.com/user-attachments/assets/afef4be0-2b5f-49c2-b48c-587d46a93cc3" />
<img width="595" height="42" alt="image" src="https://github.com/user-attachments/assets/32598b9e-8c5f-44b4-a767-3b6915c60cb5" />

<img width="959" height="91" alt="image" src="https://github.com/user-attachments/assets/2b4160f4-467f-403f-9243-c1310717484a" />


  