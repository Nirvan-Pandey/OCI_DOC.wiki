# 48_1: Introduction

We want Object Storage(Bucket) in spoke vcn. 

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

![image](https://github.com/user-attachments/assets/bfa8f935-97ce-4864-8d14-79c4ff8dcffd)

Press Esc + : and then wq to write and quit the file.
![image](https://github.com/user-attachments/assets/cd6c01b0-231d-45fd-b767-a89ea8353190)

List the file.
```
ls-lrth
```
![image](https://github.com/user-attachments/assets/7eb7dce4-c5fb-4b15-9472-f4a8e3ba40fb)

Ensure the private key has correct permissions.
![image](https://github.com/user-attachments/assets/6aa579af-a589-4a17-96ae-db27ff530e03)

## Step4: Accessing the private instance

```
ssh -i /root/keys/privkey.pem opc@10.0.1.200
```
```
hostname -i
```
![image](https://github.com/user-attachments/assets/6d680c58-7b29-4872-b2c2-75f050065469)


# 48_3: 
 
## Step1: Bucket & File Creation 

![image](https://github.com/user-attachments/assets/78dea6c2-df36-4a19-b733-1548864d6026)
![image](https://github.com/user-attachments/assets/5eff1ba4-760d-4ef7-a2e3-2d02d0c8b675)

## Step2: Pushing the object
```
oci os object put -bn Test_Bucket --file sample.txt
```
![image](https://github.com/user-attachments/assets/1a9852f5-e937-4d94-8d9b-e084a453b0bf)

## Step3: Installing CLI
```
bash -c "$(curl -L https://raw.githubusercontent.com/oracle/oci-cli/master/scripts/install/install.sh)"
```

![image](https://github.com/user-attachments/assets/6e2592de-9436-4c47-a27a-3f124d192575)
![image](https://github.com/user-attachments/assets/87fbb2e1-4bb0-4cce-af0b-caa5facd2e43)
![image](https://github.com/user-attachments/assets/364c342f-7f47-4c7f-82b1-bf6c33f868bb)

Checking Version
```
oci --version
```
![image](https://github.com/user-attachments/assets/f6dd4d26-700f-45d6-9b17-df45be1d1ab8)

## Step4: Creating a test file

We will create a test file in /tmp folder and will upload this file to OCI.
```
cd /tmp
```
```
touch trial.txt
```
```
ls -lrth
```
![image](https://github.com/user-attachments/assets/8f069a7c-0def-4cf9-816e-79845111def8)

## Step5: Executing the upload command
```
oci os object put -bn Test_Bucket --file trial.txt

## Step6: Write y to continue.
It failed to find config file,so asking to create new

## Step7: Say no to creating through browser
We will create through CLI.
![image](https://github.com/user-attachments/assets/15f57e78-a692-4a94-b0c6-9d7626dfb95f)

## Step8: Keep the location intact.

It is asking a location for config file. We will not fill this as standard practice is to keep the file at default location i.e. /root/.oci/config




