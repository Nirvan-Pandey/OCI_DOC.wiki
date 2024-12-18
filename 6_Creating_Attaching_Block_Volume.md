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

Step3: New block volume has been create and you can view and find it available.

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
Navigate to Burger Menu --> Compute --> Instances --> Click on the Instance where the Block Volume was attached --> Go to "Attached Block Volumes" --> The added Block volume can be seen
![image](https://github.com/user-attachments/assets/d15d1a5e-54ad-411d-8603-ab049a29c35a)

## 6.3_**Reflecting the Block Volume in server**













