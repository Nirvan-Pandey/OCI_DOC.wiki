# 48_1: Introduction

In Oracle Cloud Infrastructure (OCI), secure and efficient access to Object Storage from an instance within a private subnet is crucial. By default, instances in a Virtual Cloud Network (VCN) access Object Storage over the public internet, requiring a Public IP and an Internet Gateway. However, for enhanced security and private connectivity, a Service Gateway is needed.

This guide walks through setting up Object Storage (Bucket) in a Spoke VCN, accessing a private instance, and configuring a Service Gateway for seamless communication between your instance and Object Storage. 

# 48_2: Accessing Private Instance 

In OCI, instances in a private subnet do not have public IPs, so they cannot be directly accessed via SSH from the internet. The common approach is to first SSH into a public instance (Bastion/Jump Host) and then access the private instance using SSH key authentication.

## Step1: Login to public instance(Bastion_Server1)

![image](https://github.com/user-attachments/assets/40eea6e1-7cdd-41e5-b079-a2604c91dd37)

## Step2: Check connectivity.

Ping and telnet the private IP (Application Server) to verify connectivity.

![image](https://github.com/user-attachments/assets/8c7bf85d-033c-454d-a271-39ff55958720)

## Step3: Creation of keys
```
mkdir keys
```
```
cd keys
```
```
vi privkey.pem
```
![image](https://github.com/user-attachments/assets/c486bd68-3d8b-4c0f-a6bc-3673a508a8c9)

Paste the corresponding private key used in creation of the Private Instance(Application Server).

![image](https://github.com/user-attachments/assets/bfa8f935-97ce-4864-8d14-79c4ff8dcffd)

Save and exit using Esc + :wq.

![image](https://github.com/user-attachments/assets/cd6c01b0-231d-45fd-b767-a89ea8353190)

List the file.
```
ls-lrth
```
![image](https://github.com/user-attachments/assets/7eb7dce4-c5fb-4b15-9472-f4a8e3ba40fb)

Ensure correct permissions for the private key.
```
chmod 600 privkey.pem
```

![image](https://github.com/user-attachments/assets/6aa579af-a589-4a17-96ae-db27ff530e03)

## Step4: Accessing the private instance
```
ssh -i /root/keys/privkey.pem opc@10.0.1.200
```
```
hostname -i
```
![image](https://github.com/user-attachments/assets/6d680c58-7b29-4872-b2c2-75f050065469)


# 48_3: Object Storage To Instance Through_API connectivity

For a detailed guide on API-based connectivity, refer to my GitHub wiki: https://github.com/NirvanPandey/OCI_DOC/wiki/22_Object_Storage_To_Instance_Through_API-connectivity
 
# 48_4:Uploading a File to Object Storage

## Step1: Creating a test file

We will create a test file in /tmp folder and will upload this file to OCI.
```
cd /tmp
```
```
touch trial2.txt
```
![image](https://github.com/user-attachments/assets/bddc87f7-f868-4e0b-80c3-047a352494be)

## Step2: Executing the upload command

```
oci os object put -bn Test_Bucket --file trial2.txt
```

![image](https://github.com/user-attachments/assets/479019ed-71e8-4754-88cb-b7b49899f16e)

The upload is stuck due to a missing Service Gateway.

# 48_5: Need for a Service Gateway

To enable private connectivity between a VCN and Object Storage without using the public internet, a Service Gateway is required. It ensures:

✔ Secure communication via OCI’s private network.
✔ No Public IP required for private instances.
✔ Faster and cost-effective access to OCI services.

# How Service Gateway Works

1. A Service Gateway acts as a private connection between your VCN and Oracle services like Object Storage, Autonomous Database, etc..
2. Your compute instances communicate privately with Object Storage using the OCI Service Network instead of the internet.
3. Traffic to Object Storage is routed through the Service Gateway instead of the Internet Gateway.

# 48_6: Steps to Create a Service Gateway

## Step1: Navigate to Private VCN

![image](https://github.com/user-attachments/assets/67790ef2-f494-401e-a97a-16fc8be2865c)

## Step2: Create a Service Gateway

![image](https://github.com/user-attachments/assets/31e3f583-f89a-414d-94bf-6ef0ba45cb96)
![image](https://github.com/user-attachments/assets/94ed3fe4-7b3a-4360-9e33-6900264f6099)
![image](https://github.com/user-attachments/assets/de6a1b3b-dc8c-45e6-94a7-556feada90a3)

Service Gateway is successfully created.

# 48_7: Adding Route to Service Gateway

After creating the Service Gateway, it needs a route from the subnet.

![image](https://github.com/user-attachments/assets/30615b03-4e26-47b1-a084-c8e8eb200b16)
![image](https://github.com/user-attachments/assets/145431c4-1cc2-48a2-aa26-71dbac0e632c)

Navigate to route table.

![image](https://github.com/user-attachments/assets/bf40c4ff-a2ed-4da3-bac6-5571b914b4c4)

Add the necessary route rules.

![image](https://github.com/user-attachments/assets/fff78184-878a-4104-95cc-aee54d75e7e0)

![image](https://github.com/user-attachments/assets/919367d2-7cd1-40e8-bb45-8d93505a723c)

Route rules has been created.

![image](https://github.com/user-attachments/assets/a30b7a8e-97d1-4857-8118-62221c05c514)

# 48_8: Uploading the Object Again (Successful)

![image](https://github.com/user-attachments/assets/5d090a40-b74d-4206-8bcf-0da3bf4a880a)
![image](https://github.com/user-attachments/assets/f904a4ae-c4c8-452e-b096-dbecca9e119f)

# 48_9: Conclusion:

By implementing a Service Gateway, we successfully established a secure and private connection between our VCN and OCI Object Storage. This ensures that instances in a private subnet can access Object Storage without requiring a Public IP or Internet Gateway.

🔹 Key Takeaways:

* Private instances can access OCI services securely via a Service Gateway.

* Route tables must be updated for proper routing.

* The upload issue was resolved after configuring the gateway correctly.

This setup ensures a more secure, faster, and cost-effective way to interact with OCI services





