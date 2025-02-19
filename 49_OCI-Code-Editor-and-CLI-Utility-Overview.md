# 49_1: Overview
The OCI Code Editor is a browser-based integrated development environment (IDE) that allows users to edit and manage code directly within the Oracle Cloud Infrastructure (OCI) Console. It provides a seamless development experience without requiring additional local setups.

The OCI CLI (Command Line Interface) Utility enables developers and administrators to automate tasks, manage cloud resources, and interact with OCI services efficiently.

This document covers:

✅ Navigating to Code Editor

✅ Using CLI Utility within OCI

✅ Running basic CLI commands

# 49_2: Navigating to OCI Code Editor

Follow these steps to access the OCI Code Editor:

## Step 1: Open the OCI Console
Log in to your [OCI Console](https://cloud.oracle.com/) using your credentials.

## Step 2: Open Code Editor
  1. Click on the Cloud Shell icon located in the top-right corner of the OCI Console.
  2. From the dropdown menu, select Code Editor

![image](https://github.com/user-attachments/assets/96951aba-5e8e-4905-b204-b912a2ce7f6a)

## Step 3: Launch Code Editor

Once inside, you will see an IDE-like interface with a file explorer, terminal, and code editor.

![image](https://github.com/user-attachments/assets/084253a5-3132-4db9-b792-fdb7892c72fd)

# 49_3: Creating a New Folder & Running a Shell Script in OCI Code Editor

In OCI Code Editor, you can organize your files by creating folders and adding scripts. Follow the steps below to create a new folder, add a shell script, and execute it.

## Step 1: Create a New Folder
 1. Click on the Explorer icon on the left sidebar.
 2. Right-click inside the file explorer and select "New Folder".
 3. Name the folder "OCI" and press Enter.

![image](https://github.com/user-attachments/assets/cb6e95b3-2c9d-4843-8274-951dcdb4997a)
![image](https://github.com/user-attachments/assets/15365c72-2629-44d3-8f23-dde6b4bff3cf)
![image](https://github.com/user-attachments/assets/e431d8c7-ad4f-4ae5-8a05-f0be4c64e256)

## Step 2: Create a Shell Script
1. Inside the OCI folder, right-click and select "New File".
2. Name the file "OCIScript.sh".
3. Open the newly created OCIScript.sh file and add the following script:

![image](https://github.com/user-attachments/assets/a304f8f8-0833-41c0-8a5c-211df4ee9a6c)
![image](https://github.com/user-attachments/assets/92ec03c2-374d-4309-b582-36fb10a83714)
![image](https://github.com/user-attachments/assets/00f8672f-ee6e-4284-9918-766298e31871)
![image](https://github.com/user-attachments/assets/b872526f-d39c-4a7e-b000-be43cb1429fa)
![image](https://github.com/user-attachments/assets/f134a1fa-ec5b-409e-a9e9-52ad5a055a6c)

```
#!/bin/bash
echo "Welcome to OCI Code Editor!"
echo "Listing all compartments:"
oci iam compartment list --all
echo "Script execution completed."
```
4. Save the file (Ctrl + S or Click on the File menu in the top-left corner and Select Save or Save All to save changes).
  However OCI Code Editor supports auto-save, meaning changes are saved automatically as you type.

## Step 3: Run the Shell Script
   1. Right-click on OCIScript.sh and select "Open in Integrated Terminal".

![image](https://github.com/user-attachments/assets/fe0d4104-cb35-461a-a959-f3de120fdfea)

   2. Provide execute permissions to the script:
```
chmod 755 OCIScript.sh
```
   3. Run the script:
```
./OCIScript.sh
```
![image](https://github.com/user-attachments/assets/03b25118-b888-4d83-95e7-cf2676d36e38)
![image](https://github.com/user-attachments/assets/746b1cd7-6bbe-41be-81a4-cc2fff5f21fd)

By following these steps, you have successfully created a folder, written a shell script, and executed it in OCI Code Editor.

# 49_4: Running CLI Commands in OCI Code Editor

The OCI CLI Utility is pre-installed within the OCI Code Editor, allowing you to run commands directly.

Step 1: Check OCI CLI Version
```
oci --version
```
![image](https://github.com/user-attachments/assets/c9af4448-3fbd-4336-b008-bf4c25bbaeeb)

Step 2: List All Available Compartments
```
oci iam compartment list --all
```
![image](https://github.com/user-attachments/assets/e9e7044a-f1b9-43ee-a53a-65fc1a5718aa)

Step 3: Get Details of a Specific Compute Instance
```
oci compute instance get --instance-id <instance-ocid>
```
![image](https://github.com/user-attachments/assets/b9a32144-4f14-4332-a5a6-b817aa98840e)

Step 4: List All Compute Instances in a Compartment
```
oci compute instance list --compartment-id <compartment-ocid>
```
![image](https://github.com/user-attachments/assets/ae8444d3-3338-443c-83af-3b0e07c59611)

Step 5: Check Disk Usage
```
df -h
```
![image](https://github.com/user-attachments/assets/cf9108e2-d57e-4111-a42c-a96bdf01f8d3)

Step 6: List Block Devices
```
lsblk
```
![image](https://github.com/user-attachments/assets/b08712f6-1bce-41a5-bc23-78fb3576d42e)


