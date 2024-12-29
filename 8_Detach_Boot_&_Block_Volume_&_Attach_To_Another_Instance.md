# 8_1: Detach Block Volume
Before detaching the Block volume, Please use the steps below to confirm the no of files and size of block volume data on the new instance.

 Step1: List block and find u01 folder.
```
lsblk
```
 Step2: Go to u01 folder.
```
cd /u01
```
 Step3: Long list the folder.
```
ls- l
```
 Step4: Add a test file.
```
echo "This is a test file for validation" > test_file.txt
``` 
 Step5: Do long list again to check the no of files.
```
ls -l
```
 Step6: Display the total size of the current directory 
```
du -sh
```
![image](https://github.com/user-attachments/assets/78b5e62f-247f-4c91-a282-b9bbc6149033)
 
 Step7: Run lsblk and df -h commands before unmounting block volume.
```
lsblk
```
```
df -h
```
![image](https://github.com/user-attachments/assets/2b74da36-91a5-4b95-832e-8a72009b787a)
 
 Step8: Now unmount block volume which is currently mounted at the /u01 directory.
```
umount /u01
```
![image](https://github.com/user-attachments/assets/88a66a15-0aae-4dc5-8347-08fc5ebb75e2)

 Step9: Again execute below commands to verify volume is unmounted or not?
```
lsblk
```
```
df -h
```
![image](https://github.com/user-attachments/assets/309c2b89-3492-4a24-9ac7-361ef7f09a5b)

 Step10: Executing iSCSI disconnect command.

 Since the mounted folder is not visible, but the volume is still present, we will execute the iSCSI detach command in PuTTY.
 
 Navigate to Burger Menu-->Compute-->Instance-->Click on Instance-->Attached Block Volumes-->Click on Attached Volume-->Click on three dots at the
 right end corner.

![image](https://github.com/user-attachments/assets/02f17e21-ac0b-44eb-a230-7560b075afe0)

 Select iSCSI commands & information and copy disconnect command.

![image](https://github.com/user-attachments/assets/0830bbc5-53ad-43d1-822a-2083f4effccc)
  
 Run the iSCSI detach command in putty.
![image](https://github.com/user-attachments/assets/5be275ff-5b6e-4836-959a-a16e01a565d8)

 And again run lsblk command to verify.
![image](https://github.com/user-attachments/assets/3621bd5b-db04-4307-a13f-6cfebb24f060)
 
  So, now block volume is not visible.
 
 Step11: Editing the etc/fstab file.
  
 Before detaching the volume in OCI, we will remove the last line from the fstab file that was added during mounting.
   
 /dev/mapper/vg_u01-lv_u01  /u01  ext4  defaults,_netdev,nofail 0 2

 Go to etc/fstab
```
cd /etc
```
![image](https://github.com/user-attachments/assets/6cb090c5-e0a3-422b-a98d-b2b3ee6145a2)

```
ls -l fstab
```
```
vi fstab
```
![image](https://github.com/user-attachments/assets/581c3154-b678-4145-97ec-24ef73fbaffe)

 Remove the volume from the instance's etc/fstab

![image](https://github.com/user-attachments/assets/26638ebf-93ea-4414-b6f4-5159d3e8d4a8)
 
 Save and quit the file.

![image](https://github.com/user-attachments/assets/d8ffc9bf-0b0a-485c-b273-0d8e4af5391a)

 Step12: Detach block volume in OCI.

![image](https://github.com/user-attachments/assets/54d95980-c850-416f-a74f-42a5ed0e6b99)

![image](https://github.com/user-attachments/assets/0a441cf7-2c0a-4a57-a8ac-bbef3fec6af3)
 
 Block Volume is detached now.
 
![image](https://github.com/user-attachments/assets/c8b3bad8-0d6e-4fec-bc6c-c6de379a65e1)

# 8_2: Detach Boot Volume
 
  We will detach boot volume and terminate the instance. 

![image](https://github.com/user-attachments/assets/067c8677-77c8-416e-8abe-26bba2a92df2)
  
 Navigate to BurgerMenu-->Compute-->Instance-->Click on Instance-->Terminate
 
 Deselect the Permanently delete the attached boot volume. 
 
 Please note this boot volume will be reused.
 
![image](https://github.com/user-attachments/assets/54c371a1-75c2-46df-aef8-007d75c90589)

# 8_3: Creating New Instance
  
 Navigate to https://github.com/Nirvan-Pandey/OCI_DOC/wiki/5_Compute_Instance_Creation

![image](https://github.com/user-attachments/assets/c1dd7bb3-b9f7-4840-9cb6-d4a96387c268)

# 8_4: Replace Boot Volume
 
 We will swap the new instance's boot volume with the one we want to use.

 Step1: Stop the instance.

![image](https://github.com/user-attachments/assets/df202254-8ed5-4551-a314-811769814ca4)
![image](https://github.com/user-attachments/assets/16647ee3-ca7a-4da1-a052-49bd55e0a5ea)

 Step2: Replacing the Boot Volume in the new instance.

![image](https://github.com/user-attachments/assets/4ccf75c8-73c5-440d-a006-a6978de98fc6)
![image](https://github.com/user-attachments/assets/c9f6d858-37e9-47e6-b670-230b4a4a5977)

Old boot volume is successfully incorporated into new Instance.

![image](https://github.com/user-attachments/assets/c9ad80cf-41d4-483e-8272-a9842943e827)

 Step3: Reboot and start the instance.

![image](https://github.com/user-attachments/assets/3bbeba2e-5d23-4f9a-9ac8-eaf0ba627ea2)
 
# 8_4: Attach existing Block Volume to a new instance.

 Navigate to BurgerMenu-->Storage-->BlockVolume--> Select the Block Volume to be attached --> Select "Attached Instance" option On the left side --> 
 Click on "Attach to Instance" --> Select New Instance Name and click "Attach" --> Block volume is now attached to the Instance.

![image](https://github.com/user-attachments/assets/66137afd-2503-47b1-9840-ade2ddc85810)
![image](https://github.com/user-attachments/assets/2c122000-4834-4a58-b2d3-9971a7e5d046)
![image](https://github.com/user-attachments/assets/bbfa1e45-6c1a-4e3c-90bb-df625e378d8e)

# 8_5: Reflecting Block Volume on server
 Navigate to 6_3 https://github.com/Nirvan-Pandey/OCI_DOC/wiki/6_Creating_Attaching_Block_Volume
 
 Step1: Attach the block volume in OCI

 Step2: Login to putty and make changes from opc to root user.

 Step3: Copy the iSCSI commands from OCi and execute in putty.

 Step4: Run lsblk and df -h to check the status.

![image](https://github.com/user-attachments/assets/b8a5b622-47b9-4c80-88bc-bfc5b91b355d)

 Step5: Make a directory u01/ and mount it.
```
mkdir /u01
```
```
mount -t ext4  /dev/mapper/vg_u01-lv_u01  /u01
```
```
lsblk
```
```
df-h
```
 
![image](https://github.com/user-attachments/assets/62e0a0e8-ed11-42d7-bc76-389798169726)

 Now the block volume is preserved and the logical volume is mounted.

 Step5: Mount the volume permanently in /etc/fstab.
 Go to etc folder
```
cd /etc
```
Edit the fstab file and add below line in the last of the file.
```
vi fstab
```
```
/dev/mapper/vg_u01-lv_u01  /u01  ext4  defaults,_netdev,nofail 0 2
```
![image](https://github.com/user-attachments/assets/2925f61e-ac79-469f-ad8e-9568676b2a6a)

 Save the file
![image](https://github.com/user-attachments/assets/9d48c01e-d1ec-48f4-87fb-e9a0fea3217a)
```
mount -a
```
![image](https://github.com/user-attachments/assets/ef5194ae-ac33-4e78-b5cb-47bc23bcd9a3)
 
 Step6: Reboot the server.

![image](https://github.com/user-attachments/assets/43ab97e0-7f67-4076-a66c-9fe83bdcdbf2)
```
systemctl daemon-reload
```
 Step7: Compare the no of files and the size of the directory.
```
ls -ltrh
```
```
du -sh
```
![image](https://github.com/user-attachments/assets/16c5cb92-558f-47f7-b510-321ae65b6beb)

## This completes the Replacing of existing boot and block volume and reattaching to a new instance.


























