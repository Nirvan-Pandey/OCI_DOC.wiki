# Basics of Cloud shell Feature

## 14_1: Using Cloud Shell in Oracle Cloud Infrastructure (OCI)
This document provides an overview of how to use the Cloud Shell feature in Oracle Cloud Infrastructure (OCI) and demonstrates some basic commands to get us started. Cloud Shell is a web-based terminal accessible directly from the OCI Console, providing a pre-configured environment with necessary tools for managing your OCI resources.

Overview
Cloud Shell is a convenient and secure way to manage our OCI resources without needing to set up a local development environment. It includes a variety of tools and utilities pre-installed, such as the OCI CLI, Git, and Kubernetes tools. 

## 14_2: Accessing Cloud Shell
 Step1: Log in to the OCI Console:
 Open your web browser and log in to the [OCI Console].

 Step2: Open Cloud Shell:
 Click on the Cloud Shell icon located in the top-right corner of the OCI Console. The icon looks like a terminal window.

 Step3: Initialize Cloud Shell
 The Cloud Shell terminal will open at the bottom of the OCI Console. It may take a few moments to initialize.

![image](https://github.com/user-attachments/assets/a44cdd93-b87c-46bd-ab9c-85b9f294e2ed)
![image](https://github.com/user-attachments/assets/c425f970-ebc1-415c-a269-653812bfb70c)

You can maximize the window by clicking the maximize sign.

![image](https://github.com/user-attachments/assets/8e84a440-28a9-4567-9e55-d1ff72010f6b)
![image](https://github.com/user-attachments/assets/78c7350d-c731-4fdb-92f3-59d38ac6c0a9)

## 14_3: Running Basic Commands
Once Cloud Shell is initialized, we can run various commands to manage your OCI resources. Here are some basic commands to get us started:

 1. Check OCI CLI Version:
```
oci --version
```
![image](https://github.com/user-attachments/assets/62c307f6-9222-4b73-8043-3ba8f78a9957)

 2. List All Compartments:
```
oci iam compartment list --all
```
![image](https://github.com/user-attachments/assets/5111d316-29da-478d-82d4-257e984d60b4)

 3. Get Details of a Specific Instance:
```
oci compute instance get --instance-id <instance-ocid>
```
```
oci compute instance get --instance-id ocid1.instance.oc1.ap-mumbai-1.anrg6ljrugo2acacb5khczo4cuk72mkktltrftzxubgzuxh6gmtblh6jl6xa
```
![image](https://github.com/user-attachments/assets/9b43474d-dc8a-46a7-9221-4decb15f98ba)
![image](https://github.com/user-attachments/assets/62450a01-ab8d-4b7c-806a-d5b8ca162672)

 4. List All Compute Instances in a Compartment:
```
oci compute instance list --compartment-id <compartment-ocid>
```
```
oci compute instance list --compartment-id ocid1.compartment.oc1..aaaaaaaaj7cezlvk6iaqiksvy3w4mdwvyo4nvn4q3gyrctgru64vles3hdta
```
![image](https://github.com/user-attachments/assets/b9b21671-05f9-4429-ba85-44ebe1ecda78)
![image](https://github.com/user-attachments/assets/5bea9c9a-0e47-49e5-89f7-60618deca393)

 5. Check disk usuage.
```
df -h
```
![image](https://github.com/user-attachments/assets/7ce62efc-c007-4fd3-a4de-8e6324e91f84)

 6. Lists information about all available or specified block devices. 

```
lsblk
```
![image](https://github.com/user-attachments/assets/daa2ccbe-3eff-4ac1-bc25-6373d7a3ce66)

## 14_4: Private Network Definition List

In an organization where access to the public network is restricted, we need to create a private network definition list. 
Follow these steps to create it:

 Step 1: Access Network in Cloud Shell
   Open your Cloud Shell.
   Click on the Network option.

 Step 2: Choose Private Network Definition List
 In the Network section, select Private Network Definition List.

![image](https://github.com/user-attachments/assets/35d608f7-7361-4ada-a9d1-54c33bd78818)

 Step 3: Configure Parameters and Create.

  Choose the necessary parameters for your private network.
  Ensure to select the existing VPN and the compartment where you want to access the network.
  You can choose any name for the network definition list.

![image](https://github.com/user-attachments/assets/b82ea916-220b-46dd-ab45-233a15f4f40c)
 
 Step4: Click Create to finalize the setup.

By following these steps, you will successfully create a private network definition list in your Cloud Shell environment.

## 14_5: Downloading files form cloudshell.
   Step1: Create a sample file.
```
touch new.txt
```
   Step2: Check the list.
```
ls -lrth
```
  Step3: Redirect statement into the file.
```
echo 'This is test' >> new.txt
```
  Step4: Reverify the content by reading,
```
cat new.txt
```
  Step5: Download the file.

 We can download the file by click on settings icon on the upper right hand of editor.

 Enter the file name and download it.

**Note: Please note that the files can be downloaded from home directory only. If the intended download file is not at the home directory, please mention the path of the file**.

![image](https://github.com/user-attachments/assets/f5ac796f-5d45-4226-8f17-6bb2f9d0ca3a)
![image](https://github.com/user-attachments/assets/1278cbe3-0b28-4d18-b29c-6e81b2dad88d)
![image](https://github.com/user-attachments/assets/15231662-4297-4226-80d3-abb9d311dffa)
![image](https://github.com/user-attachments/assets/c9209f3f-d175-4d3f-a16e-9be4f79dc0c4)






 





