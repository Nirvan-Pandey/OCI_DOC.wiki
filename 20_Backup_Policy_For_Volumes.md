# 20_1: Introduction
This document outlines the backup policies for volumes (both block and boot volumes) in Oracle Cloud Infrastructure (OCI). There are three predefined backup policies: Gold, Silver, and Bronze. These policies can be attached to volumes as per the requirements.

# 20_2: Backup Policies

## Gold Policy
* Frequency: Daily
* Retention: 30 days
* Use Case: Critical data that requires frequent backups and longer retention periods.

## Silver Policy
* Frequency: Weekly
* Retention: 4 weeks
* Use Case: Important data that requires regular backups but with less frequency and retention compared to the Gold policy.

## Bronze Policy
* Frequency: Monthly
* Retention: 12 months
* Use Case: Data that is less critical and can be backed up less frequently with longer retention periods.

# 20_3: Attaching Backup Policies

## 20_3_1: Steps to Attach a Backup Policy to a Block Volume

  Step1: Navigation
  Navigate to BurgerMenu-->Storage-->BlockVolume

  Step2: Select the volume.

We can see that there is no backup policy attached to this volume.

![image](https://github.com/user-attachments/assets/8922e659-2071-482c-8adb-4ecfd6677d92)
 
 Step3: Edit the volume and assign policy.

Click on edit volume and select backuppolicy as per requirement. Save the changes.

![image](https://github.com/user-attachments/assets/dd4cb4cd-e29d-44f1-9128-f36c4d42439c)

 Step4: Policy has been assigned.

We can see the gold backup policy has been assigned to block volume.

![image](https://github.com/user-attachments/assets/00bf9065-99ab-4651-a5ec-891e2a054a93)


## 20_3_2: Steps to Attach a Backup Policy to a Boot Volume

Step1: Navigation

  Navigate to BurgerMenu-->Storage-->BlockVolume-->Boot volume

![image](https://github.com/user-attachments/assets/cf621844-1e6b-47ab-af47-83e647205354)


  Step2: Select the boot volume.

We can see that there is no backup policy attached to this volume.

![image](https://github.com/user-attachments/assets/551d0a94-4e63-46ec-b718-d73b88e778d7)

 Step3: Edit the volume and assign policy.

Click on edit volume and select backuppolicy as per requirement. Save the changes.

![image](https://github.com/user-attachments/assets/9ca5d563-ae71-450d-93b1-61cbf0480833)

 Step4: Policy has been assigned.

We can see the gold backup policy has been assigned to boot volume.

![image](https://github.com/user-attachments/assets/a88e3abb-b06a-47df-a470-7204b37ae07c)



# 20_4: Backup Policies & Timings
 
 Available Policies:

![image](https://github.com/user-attachments/assets/f214f0f4-ae3d-4707-8260-fb4b95d2aedb)

* Gold

![image](https://github.com/user-attachments/assets/e4bb3d56-34d4-4cc9-a642-e511102e0d10)

* Silver

![image](https://github.com/user-attachments/assets/02385164-4102-48af-88f0-97d2d02b0669)

* Bronze

![image](https://github.com/user-attachments/assets/cdc6217e-805b-40c5-a9bb-de00d8c5aea4)

# 20_5: Conclusion

By following the above steps, we can easily attach the predefined backup policies to your block and boot volumes in OCI. Choose the appropriate policy based on the criticality and retention requirements of your data.

