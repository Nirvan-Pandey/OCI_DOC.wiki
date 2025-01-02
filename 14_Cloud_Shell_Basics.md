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





