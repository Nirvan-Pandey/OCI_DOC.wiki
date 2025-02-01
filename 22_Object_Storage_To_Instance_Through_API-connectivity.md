# 22_1: Overview

The purpose of API connectivity between Object Storage and a Compute instance in Oracle Cloud Infrastructure (OCI) is to demonstrate how to securely and efficiently interact with Object Storage from a Compute instance using APIs. This typically covers:

Key Objectives:

* Understanding API Connectivity: Learn how to set up and use API keys for secure authentication and authorization.

* Installing and Configuring OCI CLI: Install the OCI CLI on a Compute instance and configure it with the necessary credentials.

* Interacting with Object Storage: Use the OCI CLI or SDKs to perform operations such as uploading, downloading, and managing objects in Object Storage.

* Automating Tasks: Automate common tasks like data backup, retrieval, and management using scripts and API calls.

* Example Use Cases:
1. Data Backup: Automate the process of backing up data from a Compute instance to Object Storage.
2. Data Retrieval: Retrieve and process data stored in Object Storage from a Compute instance.
3. Integration: Integrate Object Storage with applications running on Compute instances for scalable storage solutions.

# 22_2: Prerequisites for Operations

* Create a New User and Group:

Avoid using the root user for regular operations. Creating a new user and group follows the principle of least privilege, reducing the risk of accidental or malicious changes.

This allows you to grant specific permissions and manage access more effectively.

Separating duties between users and groups helps maintain a secure and organized environment.

Please note as of now, we are using the tenancy user.

* OCI CLI Installation:

Install the OCI CLI on your Compute instance.

# 22_2: Create a New User and Group

Step1: Navigation

Navigate to BurgerMenu-->Identity & Security-->Domains-->Default Domains-->Groups-->Click Create

![image](https://github.com/user-attachments/assets/ef7f54bf-8599-4637-837d-83c4dcc4c720)
![image](https://github.com/user-attachments/assets/73b10f16-4b00-410f-a994-c8b27eff884d)
![image](https://github.com/user-attachments/assets/314d8dc3-cd17-410b-a5fd-48341fe5013a)

Step2: Create a group.

![image](https://github.com/user-attachments/assets/b6086b3f-2b92-4b12-8814-53ff8f7c2bd2)
![image](https://github.com/user-attachments/assets/66c5b6e9-a04f-43a1-b3ec-7e8a861903ac)

Step3: Assign the user to this group.
User is added to this group.

![image](https://github.com/user-attachments/assets/cfef4672-e492-454b-9020-cc103e8e8c7a)
![image](https://github.com/user-attachments/assets/72224871-4daf-4e5b-961a-12b87daebae8)

# 22_3: OCI CLI Installation

The Oracle Cloud Infrastructure (OCI) Command Line Interface (CLI) is a tool that allows you to interact with OCI services from the command line, enabling automation and efficient management of cloud resources.

Step1: Login to the instance

Step2: Execute command
```
sudo dnf install python36-oci-cli
```
![image](https://github.com/user-attachments/assets/8e019a12-4a90-4e05-80e4-7f93c22cd810)

Step3: Write y to begin the installation.

![image](https://github.com/user-attachments/assets/42eca04a-6563-40fb-9d08-b8d63386c3f4)

Step4: The OCI cli package has been successfully downloaded.

![image](https://github.com/user-attachments/assets/018b03fb-4354-481b-b22b-116a00bed787)

Step5: Run below command to check version of installed OCI cli package.
```
oci cli -v
```
![image](https://github.com/user-attachments/assets/1d8418fb-0603-4694-ab08-836d008a0ecd)

# 22_4: Setting up data

The Oracle Cloud Infrastructure (OCI) Command Line Interface (CLI) allows you to automate the process of pushing data to OCI services. By scripting OCI CLI commands, you can set up workflows that automatically handle tasks such as uploading data to Object Storage or provisioning resources. We will push data through the CLI, and the CLI will automatically guide the steps to complete the tasks.

Step1: Creating a test file. 

We will create a test file in /tmp folder and will upload this file to OCI.
```
cd /tmp
```
```
touch sample.txt
```
```
ls -lrth
```
![image](https://github.com/user-attachments/assets/474e3cad-9e73-4cf0-ae8e-cbab36cde6dd)

Step2: Executing the upload command

Generic Command
```
oci os object put -bn bucket_name --file file_name
```
Edited Command
```
oci os object put -bn Test_Bucket --file sample.txt
```
Step3: Write y to continue.

It failed to find config file,so asking to create new.

![image](https://github.com/user-attachments/assets/0bd0ffb3-14f2-431f-9d35-5c124e8123c3)
![image](https://github.com/user-attachments/assets/9467765a-761b-49cd-a0f8-3ab86b9392ad)

Step4: Say no to creating through browser.

We will create through CLI.

![image](https://github.com/user-attachments/assets/868d98e3-be76-4d52-93a6-c4088d0c91e9)

Step5: Keep the location intact.

It is asking a location for config file. We will not fill this as standard practice is to keep the file at default location i.e. /root/.oci/config

![image](https://github.com/user-attachments/assets/16b839a1-d12b-423e-b59c-764d20f19119)

Step6: Fill the OCI ID.

![image](https://github.com/user-attachments/assets/82c29090-4db6-48cd-98f0-7044f66126be)

We will copy the OCI ID of the Backup User and paste here.

![image](https://github.com/user-attachments/assets/7428b8ab-1e05-4dac-aef5-8c1efd73da79)

Step7: Fill the tenancy id.

The tenancy id of the user created.

![image](https://github.com/user-attachments/assets/383aaf9a-72e1-4500-8dd9-e18d770ad0a7)
![image](https://github.com/user-attachments/assets/4b1747ed-7bd4-457d-ba74-2a5f1a40727a)

Step8: Enter the region.

![image](https://github.com/user-attachments/assets/e6b6b59a-74db-4570-954e-53fc62ac83e4)

Step9: Fingerprint is gerenated

I choose passphrase N/A. 

![image](https://github.com/user-attachments/assets/8e0ba125-f463-47a1-8fa3-96b8dcb71ccf)

Step10: Use the cat command to view the API public key and copy it into Notepad for later use.
```
cat /root/.oci/config
```
![image](https://github.com/user-attachments/assets/e38b0e53-46cc-420a-8d83-31b8abc82a2f)

Step11: Again we will try to upload.
```
oci os object put -bn Test_Bucket --file sample.txt
```
Error occurred.

![image](https://github.com/user-attachments/assets/0dc2106c-0e3b-4554-af8b-f88ecb4a2292)

Error: Unable to retrieve namespace internally. Please provide the namespace using the option "--['namespace']".

Step12: Troubleshooting the Error.

Reason Suspected: API Key not attached to the user.

We will upload the API key by pasting the public key which we copied.

Navigate to the user

Identity->Domains-->DefaultDomain-->User-->API Key-->Add ApI Key

![image](https://github.com/user-attachments/assets/e85221dd-9fb1-405a-afb6-09ba57aadcc0)
![image](https://github.com/user-attachments/assets/b3155dc1-33ec-4f77-b447-86f9eea8999a)
![image](https://github.com/user-attachments/assets/5a3e05dc-30eb-461b-80f1-3d13c78ed5dc)

The bucket is now successfully linked to the instance, allowing us to transfer the backup from the instance to the bucket.
Run below command again to transfer file to bucket
```
oci os object put -bn Test_Bucket --file sample.txt
```
![image](https://github.com/user-attachments/assets/24f55f57-cbca-4c24-ad22-0de7480a2c30)
Error: Unable to retrieve namespace internally. Please provide the namespace using the option "--['namespace']".

Step13: Troubleshooting the Error Again.

Reason Suspected: Policy not assigned.


![image](https://github.com/user-attachments/assets/1314e330-254b-4a58-91f7-82ce16fe76f9)
![image](https://github.com/user-attachments/assets/50780584-b152-4271-acb6-482f82b55d8c)

Step14: Fresh error occurred,

![image](https://github.com/user-attachments/assets/03cca742-1f30-42a7-bd3f-db209305b922)

Troubleshoot the policy again and edit the policy

![image](https://github.com/user-attachments/assets/feeb2d57-967e-4faa-bcf9-9d5cda7f17ba)

Since my user was administrator, thats why policy and instances were not able to communicate.
Allowing the administrator group to manage object in Compute in the policy.
```
Allow group Administrators to manage object-family in compartment NP_Compute
```

![image](https://github.com/user-attachments/assets/99f66007-16e9-4a04-9700-8d6ca342b52c)

Again pushed the command to the object and it was successful.

![image](https://github.com/user-attachments/assets/f139bfec-5cd5-4667-b646-6d3371850b81)
![image](https://github.com/user-attachments/assets/36d642a0-0531-4168-b9fe-4e624355fc57)

























