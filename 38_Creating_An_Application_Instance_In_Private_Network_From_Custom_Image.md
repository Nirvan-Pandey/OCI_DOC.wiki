# 38_Creating_An_Application_Instance_In_Private_Network_From_Custom_Image

This document outlines the steps to create a new instance named **Application_Server1** from a custom image called **hardened_image** in Oracle Cloud Infrastructure (OCI). The instance will be deployed in a private network.

## 38_1: Preparing the Base Instance for Custom Image

1. Navigate to **Compute** → **Instances**.
2. Locate the instance you want to use as the source for the custom image.
3. Ensure the instance is in a **Stopped** state:
   - Select the instance.
   - Click **Stop** from the instance details page.
4. Verify the instance has all necessary configurations and software installed.

![image](https://github.com/user-attachments/assets/af69e595-8caa-4783-b041-7a9f8c7aab8a)


## 38_2: Creating the Custom Image

1. Click **More Actions** → **Create Custom Image**.

![image](https://github.com/user-attachments/assets/1aa27c0c-738f-4376-888f-aff1943cb8ad)

2. Enter the custom image name as `hardened_image`and choose compute compartment.

3. Click **Create Custom Image**.

![image](https://github.com/user-attachments/assets/a524a709-8efe-410a-83d6-ee286dd9b3a3)

4. Monitor the progress under **Compute** → **Custom Images**.

![image](https://github.com/user-attachments/assets/2eb718ab-8390-4dee-bd86-7f3a05250172)
![image](https://github.com/user-attachments/assets/a813aa4f-bb14-419a-8844-761a1170b3ed)

5. Once the custom image creation is complete, verify that `hardened_image` appears in the list.

![image](https://github.com/user-attachments/assets/d9110a78-cb91-4df7-ad94-0cbfdc733eb4)


## 38_3: Creating the Application Instance

1. Navigate to **Compute** → **Instances**.
2. Click **Create Instance**.
3. Fill in the following details:
   - **Instance Name**: `Application_Server1`.
   - **Placement**:
     - Select the appropriate **compartment**.
     - Choose the **availability domain**.

![image](https://github.com/user-attachments/assets/49146b6b-6076-4c0b-a8b6-fe6dab057006)

   - **Image**:
     - Click on **Change Image**.

![image](https://github.com/user-attachments/assets/0b7416a5-1f37-4b5e-9ef8-3dbc6da917aa)

     Select 'Custom Images' → Choose 'hardened-image'.

![image](https://github.com/user-attachments/assets/39ea4db5-f442-4b5c-9b3c-64e2688d696a)

   - **Shape**:
     Choose the shape based on your requirements.
   - **Networking**:
     - Choose the private subnet in your VCN.

![image](https://github.com/user-attachments/assets/9e981536-e13a-4abb-8b96-609c8614ef21)

![image](https://github.com/user-attachments/assets/0943c0b7-e55a-4cb1-9202-5d4ff3212f43)

   - **SSH Keys**:
 
![image](https://github.com/user-attachments/assets/67761ee9-b6ca-4c35-87b7-e3511ab9cc01)


4. Click **Create**.

![image](https://github.com/user-attachments/assets/351b2bb7-0aa2-49f6-bfe4-856eb2579c5c)

## 38_4: Verifying the Instance

1. After the instance is created, navigate to **Compute** → **Instances**.
2. Locate `Application_Server1` and confirm its status is **Running**.

 
![image](https://github.com/user-attachments/assets/ee1751f9-4326-4fcf-9a8c-6a6fbc6a68cb)

![image](https://github.com/user-attachments/assets/79581cb6-acfc-4232-bd85-31d76bf07c83)

## 38_5: Conclusion

You have successfully created a new instance named Application_Server1 using the custom image hardened_image in a private network.



