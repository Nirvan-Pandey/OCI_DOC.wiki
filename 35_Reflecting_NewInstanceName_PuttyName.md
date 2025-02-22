# 35_1: Overview

This document provides detailed instructions on how to rename the hostname of a Linux instance, which affects the name displayed in PuTTY sessions. If you have renamed your instance in OCI but the old hostname is still shown, follow these steps to resolve the issue.

# 35_2: Check the Current Hostname

* OCI Instance has been renamed as **Application_Server**. 

![image](https://github.com/user-attachments/assets/e8eda01e-ab05-4128-a540-073af62d414a)


* Open your terminal or PuTTY session and run:
```
hostname
```
![image](https://github.com/user-attachments/assets/5cf2c4d4-ab0d-4500-a964-73b30b7950ea)

This will display the current hostname of the system.

# 35_3: Update the Hostname

You can change the hostname temporarily or permanently.

## 35_3_1: Temporary Change

To change the hostname temporarily (until the next reboot):
```
sudo hostnamectl set-hostname <new-hostname>
```
```
sudo hostnamectl set-hostname Application_Server
```

Replace <new-hostname> with your desired hostname.

![image](https://github.com/user-attachments/assets/3f13ead1-a52d-4d6a-9bdd-a308350c9c6e)


## 35_3_2: Permanent Change

To make the hostname change permanent:

Edit /etc/hostname:

```
sudo nano /etc/hostname
```
![image](https://github.com/user-attachments/assets/1fa4d889-8963-4846-b890-f850a2dc0ec4)

Replace the existing hostname with your desired new hostname. For example:

Edit
old-hostname

Change to:
new-hostname

![image](https://github.com/user-attachments/assets/c51e77c8-667d-49be-b5da-568868c63959)


Edit /etc/hosts: Open the /etc/hosts file:

```
sudo nano /etc/hosts
```
![image](https://github.com/user-attachments/assets/7ce639b8-b98e-430c-b017-15d5bdb2a8b5)

Find the line:

IP Address    old-hostname

![image](https://github.com/user-attachments/assets/dc772947-0f22-4d53-b7e2-2b7b33771f7e)

Replace old-hostname with the new hostname:

IP Address    new-hostname

![image](https://github.com/user-attachments/assets/9cdde244-a268-4202-b69f-524fbfa5048c)

ControlKey + O to write and enter
ControlKey + x to exit

Save and exit both files.

# 35_4: Apply the Changes

To apply the changes without rebooting the system:

```
sudo hostnamectl set-hostname new-hostname
```

![image](https://github.com/user-attachments/assets/f450645a-1d9c-4ee2-ae20-40e03135e3d2)
![image](https://github.com/user-attachments/assets/f059dd62-9e72-4f5a-812b-dc8ab180bf32)


Verify that the hostname has been updated:
```
hostname
```

![image](https://github.com/user-attachments/assets/8aea23ff-c367-46d0-91ae-9bced2e1ce28)

Alternatively, reboot the system to ensure all services recognize the new hostname:
```
sudo reboot
```

# 35_5: Verify in PuTTY

Disconnect your current PuTTY session.

Reconnect to your instance using PuTTY.

The new hostname should now appear in the terminal prompt.

![image](https://github.com/user-attachments/assets/f568247d-b3a7-481f-8fba-153e7d15cfc5)



# 35_6: Troubleshooting

Ensure you have administrative (sudo) privileges to modify system files.

Double-check that the hostnamectl command does not throw any errors.

If changes don’t persist after a reboot, confirm the edits in /etc/hostname and /etc/hosts are correctly saved.