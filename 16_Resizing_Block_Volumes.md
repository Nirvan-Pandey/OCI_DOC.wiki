# Steps to Resize Block Volumes

## 16_1: Increase the size in OCI console.

 Step1: Initially, we will resize the block volume in OCI. Please note the current size is 50 GB.

 Step2: Select the Edit option on the Block Volume page.

![image](https://github.com/user-attachments/assets/5ede300b-94c9-4c0e-84f1-7308cbb2b2b4)

 Step3: Enter the desired new size of the volume and save changes.

![image](https://github.com/user-attachments/assets/74cef8e2-69c6-48b5-b22a-62afeba11e8a)

## 16_2: Increase the disk size.

 Step1: After saving the changes, we get the "Resize Block Volume" box containing the volume rescan commands, as shown below. 
   
These commands need to be copied and run in the Linux server(via Putty) to increase the size of the block volume.

![image](https://github.com/user-attachments/assets/af0188c5-8307-46e1-a6e1-5c6cf64c4c39)

 Step2: Before executing this command, check the size by lsblk.
```
lsblk
```
![image](https://github.com/user-attachments/assets/b83562f4-6bf0-425e-a7f6-3425f746eede)

 Step3: We also need to check the current size of the specific disk, which we want to increase.
```
lsblk -ap /dev/sdb | head -2
```
![image](https://github.com/user-attachments/assets/54d489d2-df40-48a2-9be8-4a25c51de3d8)

 Step4: Execute the volume recan commands.

  **Please be careful while executing this command.**

**We need to Edit the copied rescan commands according to the actual disk name in the Linux we want to upgrade.**

**Copied rescan commands**
```
sudo dd iflag=direct if=/dev/oracleoci/oraclevd<paste device suffix here> of=/dev/null count=1
```
```
echo "1" | sudo tee /sys/class/block/`readlink /dev/oracleoci/oraclevd<paste device suffix here> | cut -d'/' -f 2`/device/rescan
```
**Edited recan commands**
```
sudo dd iflag=direct if=/dev/sdb of=/dev/null count=1
```
```
echo "1" | sudo tee /sys/class/block/sdb/device/rescan
```
 Step5: Check the size.
```
lsblk
```
```
lsblk -ap /dev/sdb | head -2
```
![image](https://github.com/user-attachments/assets/fa24d64f-a748-450d-9b77-6682dc1abf9d)

**We can see that the disk size is increased. However, logical volume & partition size is still not increased.**

 Step6: Verify whether the partition exists.

Run the command "sudo parted /dev/sdb print" to check the Disk and the partition size.

```
sudo parted /dev/sdb print
```

In the output shown below, we can see that the disk size has increased, but the partition size remains the same as before.

![image](https://github.com/user-attachments/assets/7a2450f4-0e81-4c2b-9763-2424125d99e7)

## 16_3: Grow the partition to new size.

  Step1: Now grow the partition.
```
sudo growpart /dev/sdb 1
```
 Step2: We are able to see both the old and new size of partition.

![image](https://github.com/user-attachments/assets/45948749-a280-4a80-bee7-45a9f6f41dc2)

 Step3: Again run the partition command and check the size of part. The size of the partition is now increased.
   
   Now size of the partition is increased.

```
sudo parted /dev/sdb print
```
![image](https://github.com/user-attachments/assets/e610f302-41e9-40da-8d7a-34c117279150)

 Step4: Run lsblk command and check size of disk and partition.

  The size has been increased but the logical volume is the same as before.

```
lsblk
```
![image](https://github.com/user-attachments/assets/2b927b56-931f-4b02-935b-f3ce9432c104)

 Step5: Run the command to display detailed information about a specific logical volume (lv_u01) in a volume group (vg_u01).

```
lvdisplay -am /dev/mapper/vg_u01-lv_u01
```
![image](https://github.com/user-attachments/assets/773ea8f4-ce5c-4d4b-b5db-6b687aa19360)

## 16_4: Resize the Physical Volume.

 Step1: Display the physical volume.

```
pvresize /dev/sdb1
```
```
pvdisplay /dev/sdb1
```
![image](https://github.com/user-attachments/assets/8c34a96e-7717-408f-9534-5c7eb9d4c367)

Physical volume still display the old volume in allocated PE.

 Step2: We can check volume group allocated PE also.

```
vgdisplay vg_u01
```
![image](https://github.com/user-attachments/assets/4a7f4eb6-2cab-493f-acae-b8969442a2a2)

 Step3: Display the volume size.

 Logical volume size is still not increased.

```
df -h
```
```
lsblk
```
![image](https://github.com/user-attachments/assets/c7074f37-50d6-4e31-ac4c-38ce8b472220)

 Step4: Extend the Logical volume size.

To increase the Logical volume size, we need to Extend the Logical volume size using the command below.

```
lvextend -l +100%FREE /dev/mapper/vg_u01-lv_u01
```
![image](https://github.com/user-attachments/assets/8c9c43c8-a860-47ff-a475-e2693032e4df)

 Step5: Logical volume is increased now. However "df -h" still shows the old value.

![image](https://github.com/user-attachments/assets/cc18f2ef-c461-4a03-aa2d-2a0dd2eeaa3b)

 Step6: Resize the file system.

The last step is to resize the file system to extended 10 gb with right file format.

```
resize2fs /dev/mapper/vg_u01-lv_u01
```
![image](https://github.com/user-attachments/assets/5d6366ec-5251-493c-a6d9-8e383c53a003)

 Step7: Verify the disk.
```
lsblk
```
```
df -h
```

![image](https://github.com/user-attachments/assets/55f7adce-8ca8-4b4a-8754-3e924b4c105e)




















