# Resolving SSH issues through serial console connection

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

Console connection is created and active.

![image](https://github.com/user-attachments/assets/1a188a15-4a9b-4912-95d5-9a39d213290f)

Click on three dot in the right corner of created console connection and select copy serial console connectuon for linux/mac

![image](https://github.com/user-attachments/assets/d338d4d3-17f2-4912-8e06-e1c202584802)

Execute this copied command in putty.

(Note: Before executing this command, ensure it is executed where the public and private keys were created i.e healthy instance)

![image](https://github.com/user-attachments/assets/c8353836-3098-4748-93c1-7b7fec6192cd)

Now go to the problematic instance and Force Reboot in console
![image](https://github.com/user-attachments/assets/2b3fabc8-5bd8-4a2e-b0ef-7fbf55efc1d3)

And then immediately switch to putty and keep pressing esc (escape key) till we get the below screen.
Use arrow key to reach Boot Manager menu and hit enter

![image](https://github.com/user-attachments/assets/021e5a74-35a9-4481-8779-fe1666e99ec6)

Choose Oracle Linux and hit enter

![image](https://github.com/user-attachments/assets/b3dff810-a79d-4513-8568-5dd05ec30254)

Choose Oracle linux version 8. Press enter And then immediately press esc
![image](https://github.com/user-attachments/assets/71c541d7-e9d6-45f8-b3eb-1e333ec244a9)

Press e for edit.

![image](https://github.com/user-attachments/assets/ae19b562-9137-4bc5-966c-be36df6e1462)

Use right arrow to reach end of line And press space bar and then add init=/bin/bash
Press ctrl+x to start.

![image](https://github.com/user-attachments/assets/0bd09956-8130-4a90-b1b7-cbe61c993118)

Now we reached to the root of problematic instance(Instance9)

![image](https://github.com/user-attachments/assets/05cb8644-927e-4da6-91a7-3ed2da9d8d5d)

As we can see, now we are in local host of problematic instance(Instance9) from there we can fix the issue in sshd file

But, as we can see in below screen we have Read only permission for sshd_config file

so, first we have to change the permission using /bin/mount -o remount, rw / command
```
/bin/mount -o remount, rw /
```
Then, run the copy command to overwrite the original file (sshd_config) with the backup file (sshd_config_bkp)
```
cp sshd_config_bkp sshd_config
```
![image](https://github.com/user-attachments/assets/80d90af5-19b5-4255-bdff-eb3872b86112)

Compare both files by diff command and there are no differences.
```
diff sshd_config sshd_config_bkp
```
![image](https://github.com/user-attachments/assets/0cc4eb03-ef2b-4db2-b1cf-b5b23d9b47cd)

Now, switch to the console and delete the created local connection

![image](https://github.com/user-attachments/assets/5215a12a-4009-446c-ac2b-0733a3a895f4)
![image](https://github.com/user-attachments/assets/e8d2eea3-6245-4b9f-a11b-fd1204962f22)
![image](https://github.com/user-attachments/assets/7ec1ae4f-f187-47b1-9fe3-6c30bb06d1c4)

Then Force reboot the problematic instance (Test9)
![image](https://github.com/user-attachments/assets/665fe3d0-1085-47d8-8428-57ddc795a663)

We can see in putty that we are now out of local host of problematic instance (Test9) and automatically switched to healthy instance (Test8)

![image](https://github.com/user-attachments/assets/ee9efba0-1b56-4fa4-87a8-a5cd20b9c0cf)

Finally, log in to problematic instance with OPC user and reset the password log in for the same

![image](https://github.com/user-attachments/assets/61b8a30d-1d1b-4899-9ac1-6319c559b2d9)

For changing password, please refer to 
https://github.com/Nirvan-Pandey/OCI_DOC/wiki/7_Enabling_Password_Based_Access_For_User_Root















