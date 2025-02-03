# Configure Bidirectional Traffic Connectivity Between Instances in Private and Public Networks

39_1: Overview

This document provides detailed steps to set up bidirectional traffic connectivity between instances located in a public subnet (with internet access) and instances located in a private subnet within a Virtual Cloud Network (VCN). The architecture diagram and configuration instructions are provided below.

**VCN (NP_Test_VCN):**

CIDR Block: 10.0.0.0/16

Components:

**Jump Server (Public Subnet)**

Public Subnet CIDR: 10.0.0.0/24

Public IP: 150.136.240.28

Private IP: 10.0.0.168

Purpose: Acts as a bastion host for accessing private instances.

**Application Server (Private Subnet)**

Private Subnet CIDR: 10.0.1.0/24

Private IP: 10.0.1.106

Purpose: Application server located in a private subnet without public internet access.

**Connectivity:**

Bidirectional traffic is allowed between the Jump Server and the Application Server.

![image](https://github.com/user-attachments/assets/d382ae12-d9bd-4007-a8e4-1f0615c88454)

# 39_2: Step-by-Step Configuration

## Step1: Instances overview

![image](https://github.com/user-attachments/assets/b21e9b6c-233e-472b-8573-6d2ff280a990)

![image](https://github.com/user-attachments/assets/be885311-496d-410a-849f-e56b9dfd43e8)


## Step2: Configure Security Lists

Now we are trying to reach from Instance in Private N/W from Instance in Public N/W. 

Therefore we need to configure security list in Private N/W. Here we need to allow Public Cider on port 22 for telnet(TCP protocal) operations and for

all ping(ICMP) protocal.

![image](https://github.com/user-attachments/assets/fea08be9-423a-4511-b68c-fc3da5638ded)

![image](https://github.com/user-attachments/assets/edfac906-f262-4889-8c0a-e4af4e1d430c)

![image](https://github.com/user-attachments/assets/95c26928-1c9d-403a-bb56-760eaffb69d0)

Now From Jumpserver (public subnet) we are able to reach to Application_Server1(private subnet). Ping and telnet operations are working.

![image](https://github.com/user-attachments/assets/d0ce3e42-b9ed-420f-aaef-9b7e50d530db)


## Step3: Accessing via keys

Now we are in instance in public subnet(Jump_Server) and established a connection to the instance in private subnet(Application-Server1).

We will make folder named keys, go to that folder and will create a key file in pem format and paste the private key into it.

```
mkdir keys
```
```
ls -lrth
```
```
cd keys/
```

![image](https://github.com/user-attachments/assets/f1e80425-093a-4232-84c5-5978a6871750)

```
vi privkey.pem
```
![image](https://github.com/user-attachments/assets/14c152cc-ab25-44f4-a191-40e61d75acf0)

Esc 
Shift key + : 
write wq to write and quit the editor.

![image](https://github.com/user-attachments/assets/75ff0fb3-de56-40ca-9c67-49b1234aff57)


Give the rights to the key file .

```
chmod 600 privkey.pem
```
Use the private key corresponding to the public key you provided during the instance setup

General format:
```
ssh -i <private_key_file> opc@<instance_ip>
```
Customized format

```
ssh -i /root/keys/privkey.pem opc@10.0.1.106
```
![image](https://github.com/user-attachments/assets/4169b0e9-7b3f-4a49-9dd5-3c05281387c9)











