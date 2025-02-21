# 48_1: Introduction



# 48_2: Accessing Private Instance 

In OCI, instances in a private subnet do not have public IPs, so you cannot directly SSH into them from the internet. However, you can first SSH into a public instance (bastion/jump host) and then SSH into the private instance using SSH key authentication.

## Step1: Login to public instance(Bastion_Server1)

![image](https://github.com/user-attachments/assets/40eea6e1-7cdd-41e5-b079-a2604c91dd37)

## Step2: Check connectivity.

Ping and telnet the private IP(Application Server) to check connectivity. It is successful.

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

Paste the corresponding private key used in creation of the Private Instance(Application Server)


