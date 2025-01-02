# Login through console connection

If we are unable to login to an instance if SSH has issues like (Public/Private) keys are lost, password authentication is not set or SSHD config file have some issue. 

There are 2 solutions to address the instance login issue:

If the problematic instance (Instance 1) is in the same subnet (part of same VCN) as another healthy instance (Instance 2), then we can use the healthy instance to reach the problematic instance.

If problematic instance is not connected to any other instance, we need to use the Cloud Shell feature.

Note: The recommended solution is to use the Cloud Shell feature.

**Note: If both instances are in the same subnet, we can use healthy Instance to access problematic Instance**.

## Access the problematic instance using a healthy instance.

# 11_1: Identify unhealthy and healthy instance.

We have 2 test instances here. Instance1 (test 9) is unhealthy and Instance2 (test 8) is healthy instance.

![image](https://github.com/user-attachments/assets/711b230c-c1ed-47f6-b279-6ddb8620626f)
![image](https://github.com/user-attachments/assets/0222bdac-09ea-410f-a432-f1281acd3393)

# 11_2: Login to healthy instance through putty.

Here Test8 is a healthy instance, we will login through putty and try to recover access to unhealthy instance from this.

![image](https://github.com/user-attachments/assets/dfc10482-a970-4708-9bc8-f49d5e540c4f)
![image](https://github.com/user-attachments/assets/f2eaffb7-e8c3-43bb-ac46-91656de2b363)

# 11_3: Generating ssh key.

We will go to ssh folder and look for any key saved in the authorized keys in .ssh folder. 

Check the loaction.
```
pwd
```
List all the files and folders.
```
ls -ltrha
```
Go to .ssh folder.
```
cd .ssh
```
List again files and folders.
```
ls -ltrh
```
Read the authorized key folder.
```
cat authorized_keys
```
![image](https://github.com/user-attachments/assets/055556eb-994f-4e65-a225-b3617bf7ac8d)

If not present, then we will create public and private key using command ssh-keygen.
```
ssh-keygen
```
```
ls -ltrh
```
Now we can see 2 files- public and private key are generated. 
id_rsa.pub is the public key.
id_rsa is the private key.

![image](https://github.com/user-attachments/assets/bf061812-a83c-444d-9b7b-f3f99e28b9e7)

After that we will copy the public key using cat command.
```
cat id_rsa.pub
```
![image](https://github.com/user-attachments/assets/4a9058ff-46f2-423b-b41c-168740700fa7)

# 11_4: Creating local connection

And then, open the **Problematic instance** (Test9) in the console.

Scroll down, select Console Connection, and then choose the Create Local Connection option

![image](https://github.com/user-attachments/assets/242b6e7a-fc94-4d95-8424-e9d01180715e)
![image](https://github.com/user-attachments/assets/dfc0ccf2-66af-4a78-8d8b-7e105e1eac2f)

Now, choose the Paste Public Key option and paste the public key that we generated in the **Healthy instance(Test8)** using the ssh-keygen command.

![image](https://github.com/user-attachments/assets/9b1749d9-2ec6-4060-a7c9-76ac0ad5ac84)

console connection is created and active.
![image](https://github.com/user-attachments/assets/1a188a15-4a9b-4912-95d5-9a39d213290f)

click in three dot in right corner of created console connection and select copy serial console connectuon for linux/mac
![image](https://github.com/user-attachments/assets/d338d4d3-17f2-4912-8e06-e1c202584802)












