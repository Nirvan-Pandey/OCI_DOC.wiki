# **Steps to create a Block Volume & attach to a Compute Instance**

 ## 6.1_**Steps to create a Block Volume**
 
   Step1: Navigate to Burger Menu --> Storage --> Block Volumes --> Create Block Volume

![image](https://github.com/user-attachments/assets/7515aaa8-a2b5-49f6-9656-60c522d03ed5)

![image](https://github.com/user-attachments/assets/0e661b5e-6527-4e8f-976c-99c5cb14dd51)

 Step2: Fill in the details - Block Volume Name, Compartment Name, Availability zone etc and click on "Create Block Volume". 

Note: _Please ensure to create the Block volume in the same Compartment and Availability zone as the compute instance, so that it can be added to it._

![image](https://github.com/user-attachments/assets/75763f34-59b5-4e15-9654-8bcd903723c8)

![image](https://github.com/user-attachments/assets/18eeded0-ed00-492c-a229-396e7307b3b5)
![image](https://github.com/user-attachments/assets/1de2af85-4e8d-4861-b210-9eab1b87c12d)
![image](https://github.com/user-attachments/assets/cb87a63a-8e69-4477-b12a-0991e7887f77)

  Step3: New block volume has been created and you can view and find it available.

![image](https://github.com/user-attachments/assets/87d52345-6065-45cf-abab-3bddb21fbfad)

 ## 6.2_**Attaching a Block Volume to a Compute Instance**

Step1: Navigate Storage-->Block Volumes-->Select the newly created Block Volume-->Click on the Attached Instances(Left hand side)-->Attach to a instance-->

![image](https://github.com/user-attachments/assets/b8cd49e5-5632-44eb-bbf6-955043448b7a)
![image](https://github.com/user-attachments/assets/017fe17d-0f5c-489e-a3b8-9a2005a3bf90)
![image](https://github.com/user-attachments/assets/56fd7df1-c459-4f6c-99a9-db7c0d230599)

Step2: Choose Attachment and Access type and select instance name and the path. Click Attach.

![image](https://github.com/user-attachments/assets/c81c0f7c-5808-4bc3-9fb5-de2eb6f316f3)
![image](https://github.com/user-attachments/assets/a0c1b4c7-afe3-4983-9ffe-c4f24220b882)
![image](https://github.com/user-attachments/assets/1c20120d-ca72-4255-b38a-b37869ce3797)

Step3: Reconfirm the instance has attached volume.
Navigate to Burger Menu --> Compute --> Instances --> Click on the Instance where the Block Volume was attached --> Go to "Attached Block Volumes" --> 

The added Block volume can be seen
![image](https://github.com/user-attachments/assets/d15d1a5e-54ad-411d-8603-ab049a29c35a)

## 6.3_**Reflecting the Block Volume in server**

Step1: After the Block Volume had been attached, Login to the server through Putty, in order to update the new volume in the server.

Step2: You will login through opc user which is the instance user. For performing to root user, we need to use the sudo command.
```
sudo su - root
```
![image](https://github.com/user-attachments/assets/e72cf488-4233-4170-b68e-366f4ac54982)

Step3: Run lsblk command to check the existing volumes in the server. 

```
lsblk
``` 
![image](https://github.com/user-attachments/assets/067563be-bc75-4d00-8a90-db59d44a2d47)

Step4: Go to the attached block volumes and then click on the 3 dots at the end.
   
![image](https://github.com/user-attachments/assets/0f826884-e6c0-435f-84b2-5dcd6e146f0a)

Step5: Click ISCSI commands and information

![image](https://github.com/user-attachments/assets/d252f5ec-a9c7-4812-a543-90c580c6f916)

Step6: Copy the connect command 

![image](https://github.com/user-attachments/assets/5273c743-77b5-419f-8438-1bdfe705ec24)

Step7: Paste in the putty server.

![image](https://github.com/user-attachments/assets/8e23241c-8529-473e-a4c3-d17651067d9d)

Step8: Run again lsblk to check the BV and one new volume is created.
```
lsblk
```

![image](https://github.com/user-attachments/assets/d5b2a290-87b3-4791-ac9c-6d16d6fd90e5)

Step9: Run df –h command to check if this volume is showing or not.
```
df -h
```

![image](https://github.com/user-attachments/assets/0e0d45b7-40e1-49c4-bd69-1b6694b04b71)

**As the volume is still not showing, we need to mount this volume to be ready to be used.**

## 6.4_**Create a New Partition**

Step1: Format the disk and type m for help.

```
fdisk /dev/sdb
```

![image](https://github.com/user-attachments/assets/896b92a8-3083-47e5-ac4a-0b00aa63998f)
![image](https://github.com/user-attachments/assets/6d99b7c2-f85e-4ae9-86ec-57cd37d509a3)

Step2: Type “n” to create a new partition. Select default.

![image](https://github.com/user-attachments/assets/900fb341-98a4-4dcf-9615-695ef81794fd)

Step3: Type w in help to write the partition and then run lsblk to check the partition.

![image](https://github.com/user-attachments/assets/ce3dfac3-3cfc-4ad4-8fbf-4c26f3caae52)
![image](https://github.com/user-attachments/assets/a72ef442-1e0c-46c3-af3d-ace3c2ad22d4)

## 6.5_**Create a Physical Volume**

Step1:Run pvcreate command to create physical volume.
```
pvcreate /dev/sdb1
```
![image](https://github.com/user-attachments/assets/704f8f90-a7c4-44a6-bcf9-8ad70bdfa78f)

Step2: Run pvdisplay to see the volume.

![image](https://github.com/user-attachments/assets/34e59e6f-6709-4500-9add-79a3941099c2)
```
pvdisplay /dev/sdb1
```
## 6.5_**Create a Volume Group**

Step1: Create a volume group by running vgcreate.

```
vgcreate vg_u01 /dev/sdb1
```
![image](https://github.com/user-attachments/assets/da80b88e-0b38-4b37-8ccb-ad0a3a19c4ec)
```
vgdisplay vg_u01
```
Run “vgdisplay vg_u01” to display the volume group created and to see the Number of Physical Extent.

## 6.6_**Create a logical volume by lvcreate and map it to our volume group**
Step1: Creating Logical Volume & Mapping it Volume group
```
lvcreate -l 12799 -n lv_u01 vg_u01

ls -l /dev/mapper/vg_u01-lv_u01
```
![image](https://github.com/user-attachments/assets/40ef187a-fe16-4867-a99f-83ada6155948)

Logical volume is created inside our volume group .

## 6.7_**Formatting this logical volume using a file system**

Step1: Running the command mkfs using ext4 file system.
```
mkfs.ext4 /dev/mapper/vg_u01-lv_u01
```
![image](https://github.com/user-attachments/assets/90271edd-dd89-4e70-9162-ef34a31839b7)

## 6.8_**Creating a Directory to mount the logical volume**

Step1: Making directory and mounting it.
```
mkdir /u01

mount -t ext4  /dev/mapper/vg_u01-lv_u01  /u01
```
Step2: After mounting run df -h to see that the logical volume is mounted.

![image](https://github.com/user-attachments/assets/b2973da9-1e2f-4d2e-aeb3-fcd822c1e2fc)

## 6.9_**Mount the volume permanently in /etc/fstab or else it will get removed after the server reboots.**

Step1: Go to etc folder
```
cd /etc
```
Step2: Edit the fstab file and add the line below in it.
```
vi fstab
```
```
/dev/mapper/vg_u01-lv_u01  /u01  ext4  defaults,_netdev,nofail 0 2
```
Step3: After adding this line in /etc/fstab, we have to run mount –a command.
```
mount -a
```
Step4: Run the command "systemctl daemon-reload" to mount this volume premanently.
```
systemctl daemon-reload
```
Step5: See Again to confirm by using df -h

![image](https://github.com/user-attachments/assets/0f92da72-6d5d-4dc5-ad76-7e4d8208e0a2)



























