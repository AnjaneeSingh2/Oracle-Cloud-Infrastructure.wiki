# Steps to connect Object storage with compute

Step 1- Login to your instance via remote connectivity.

after that create a directory
```
mkdir scripts
```
<img width="823" height="296" alt="image" src="https://github.com/user-attachments/assets/55717144-e711-491b-b713-29998f294a28" />

go inside the directory
```
cd scripts/
```
to create file
```
touch object_storage.txt
```
<img width="816" height="210" alt="image" src="https://github.com/user-attachments/assets/14b8a5c4-6fda-41c6-94fb-249ece4b7639" />

Step 2- To convert file in zip format

```
 tar -cvf scripts06052026.tar scripts
```
<img width="744" height="262" alt="image" src="https://github.com/user-attachments/assets/f3bb2015-d275-4407-ac40-301ccff0a7d7" />

create multiple tar files

<img width="905" height="707" alt="image" src="https://github.com/user-attachments/assets/ec5911a5-ff75-4114-80f8-f8281c9a8fa2" />

Upload the file to the bucket using this command

```
oci os object put -bn test-bucket --file scripts06052026.tar
```
However, an error appears indicating that the OCI command was not found.

<img width="887" height="78" alt="image" src="https://github.com/user-attachments/assets/b3b41392-853b-41e8-bf4a-6bca32c5f552" />

Step 3- Download and install the OCI CLI package.

* Install Python 3 if not already installed
```
sudo dnf install python3
```
<img width="1897" height="1030" alt="image" src="https://github.com/user-attachments/assets/74661130-dc45-459a-87cf-0138e69716cc" />

* Install pip (Python package installer)
```
sudo dnf install python3-pip
```
<img width="1903" height="704" alt="image" src="https://github.com/user-attachments/assets/3c66ce85-5448-4b2a-925a-c6bbc216a31a" />

* Install OCI CLI using pip
```
python3 -m pip install oci-cli --upgrade
```
<img width="1911" height="903" alt="image" src="https://github.com/user-attachments/assets/376ee4d4-09ae-4084-925f-3d08c47c7171" />

* To verify the installation
```
oci --version
```
<img width="449" height="75" alt="image" src="https://github.com/user-attachments/assets/8aa3162c-dec6-41ec-adf8-bbf2f5f2ad05" />

* Run the following command to upload the file to the bucket.
```
oci os object put -bn test-bucket --file scripts06052026.tar
```
<img width="889" height="462" alt="image" src="https://github.com/user-attachments/assets/1b43bbe2-49cc-41f1-94b6-ba3c29d8db4d" />

Enter a user OCID:

<img width="1500" height="785" alt="image" src="https://github.com/user-attachments/assets/8c5e1ab6-b425-42e4-8d4f-0f97d390c766" />
<img width="999" height="26" alt="image" src="https://github.com/user-attachments/assets/3a6bbdca-d723-4c1f-ac15-e28cbaa184d3" />

Enter a tenancy OCID:
<img width="1473" height="734" alt="image" src="https://github.com/user-attachments/assets/b133be00-a0ac-4fee-a826-754a25541287" />
<img width="1062" height="31" alt="image" src="https://github.com/user-attachments/assets/85b8d2f8-5ff2-4a81-a046-870113d2376d" />

Enter a region by index or name
<img width="1027" height="369" alt="image" src="https://github.com/user-attachments/assets/8a074abe-6b90-4063-99de-3848f10c9b63" />
<img width="1432" height="428" alt="image" src="https://github.com/user-attachments/assets/c766366d-9bab-4e45-8723-5f4350c43cdb" />

Location of oci config file
```
cd /root/.oci
```
<img width="698" height="146" alt="image" src="https://github.com/user-attachments/assets/efdcb13c-a306-4aab-8627-21ba0cacfa32" />

Use the cat command to view the config file
```
cat config
```
<img width="947" height="149" alt="image" src="https://github.com/user-attachments/assets/2d02cec6-782b-486c-b952-bde66d1f9a89" />

Use the cat command to view the API public key and copy it into Notepad for later use.

<img width="719" height="235" alt="image" src="https://github.com/user-attachments/assets/f6e649cf-f6e5-4401-882e-ac8afc98ba1f" />

Step 4- Setting Up API Key for OCI User

Navigate to Identity & Security and Select Domains

<img width="1863" height="547" alt="image" src="https://github.com/user-attachments/assets/38e9775e-4743-472f-8b2d-d439ca08af73" />
<img width="1550" height="745" alt="image" src="https://github.com/user-attachments/assets/6d4055c4-ea1e-40c5-a21b-b5440f472148" />
<img width="1388" height="710" alt="image" src="https://github.com/user-attachments/assets/192f7511-b5b6-469d-8866-ad0949512dc6" />

Paste the public key that we previously saved in Notepad, and click on Add

<img width="1490" height="792" alt="image" src="https://github.com/user-attachments/assets/2d4a9538-c88a-4278-86f9-c3cc90c036f3" />
<img width="1516" height="801" alt="image" src="https://github.com/user-attachments/assets/0491ce8d-7861-4bda-a316-6ef4249a980f" />

The bucket is now successfully linked to the instance, allowing us to transfer the backup from the instance to the bucket.
Run below command to transfer file to bucket
```
oci os object put -bn test-bucket --file scripts0605202
```
<img width="886" height="215" alt="image" src="https://github.com/user-attachments/assets/ca6acb1c-0590-4388-9295-14dd92bff476" />

As the user was an administrator, I had already created a policy to manage all resources in the tenancy.

However, if you encounter an error while uploading a file, it might be due to a lack of permissions. To address this, we created a policy that allows the user/group to manage objects in Compartment.

```
allow service objectstorage-us-ashburn-1 to manage object-family in compartment hub-compute-and-storage-compartment where target.bucket.name = 'test-bucket'
```
As we can see, file is transferred in bucket successfully.

<img width="1550" height="705" alt="image" src="https://github.com/user-attachments/assets/5e6af087-4828-49a8-9758-8ee11938051e" />






