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

