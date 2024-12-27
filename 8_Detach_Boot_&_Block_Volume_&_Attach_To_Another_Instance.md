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














