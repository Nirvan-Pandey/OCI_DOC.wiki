# Steps to enable login for root user through pasword 

## Step1: Open the Putty software

Paste the public IP of OCI server. 
 
![image](https://github.com/user-attachments/assets/da5ddee8-24c3-459b-8b6f-5bdc7ff3a7f6)

## Step2:Put the private ssh key into location(Connection-->SSH-->Auth)

![image](https://github.com/user-attachments/assets/ef5dbd77-0235-41e9-bdf8-879a750e622d)

## Step3:Login as opc user and switch to root user.
Firstly we will login putty through key(public and private) based as opc(Oracle instance user) and then we switch to root user.

```
sudo su - root
```
![image](https://github.com/user-attachments/assets/952a051c-b50a-4cae-94d9-51729ce38f76)

## Step4: Runn passwd root and give and confirm new password.
```
passwd root
```
![image](https://github.com/user-attachments/assets/56d9a7a4-5b3c-4373-9356-2bd4a22f19fe)

## Step5: Go to ssh folder, list all files and take a copy of ssd.config file.
```
cd /etc/ssh

ls -ltrh

cp sshd_config sshd_config_bkp
```
![image](https://github.com/user-attachments/assets/e120f002-cc73-4a7d-a071-5052a518e436)

## Step6: After taking backup, we can view the sshd_config file and edit it by pressing i.
```
vi sshd_config
```
![image](https://github.com/user-attachments/assets/ebfd1933-ba1d-47da-befd-eb611181db03)

## Step7: Edit ssh config and allow root user and change password authentication.

After entering the sshd config file in Insert mode(By pressing i)
![image](https://github.com/user-attachments/assets/a00ad7bd-9411-4f37-9f6c-3636a448e2d0)

Search for password authentication and set it from no to yes.
![image](https://github.com/user-attachments/assets/6a989d76-0418-40df-b16d-50ee4ea61614)

Write allowusers root and esc and write :wq to save the file.
![image](https://github.com/user-attachments/assets/62624cd2-c71e-43b2-a962-05015337e38b)

## Step8: Compare the differences between sshd_config and sshd_config_backup.
```
diff sshd_config sshd_config_bkp
```
![image](https://github.com/user-attachments/assets/750b1814-dde7-4230-b8b5-2a891afec530)

## Step9: Checking the status of the server.
```
systemctl status sshd
```
## Step10: Finally Reboot the server.
```
systemctl reboot sshd
```
![image](https://github.com/user-attachments/assets/107c882c-8ae4-4e23-b7d0-960c142cbda5)

## Step11: Before logging out of the current session, keep it open and log in from a new session using password.

![image](https://github.com/user-attachments/assets/a9eecf3a-c10b-42b3-b250-9f432085aeee)








