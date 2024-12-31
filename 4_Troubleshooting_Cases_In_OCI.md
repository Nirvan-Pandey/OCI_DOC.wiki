# Case 1: Error occurring during VCN
 ## VCN_Count Limit exceeded.
 The following service limits were exceeded: vcn-count. Request a service limit increase from the service limits page in the console.

 ![image](https://github.com/user-attachments/assets/d1a435dc-1b08-417f-aa50-46799e8cf77a)

## Root Cause: VCN Count Limit exceeded.

## Solution1 : Either increase the service imit.

## Solution2: Delete the unused or unwanted VCNs.(This method was adopted)

 ![image](https://github.com/user-attachments/assets/332d6a70-4745-4d32-9282-10e551e39eb2)

 ![image](https://github.com/user-attachments/assets/fc4278fe-37d7-4b04-ab6b-9b5699ad42ba)

## Deletion of Unused VCN
 Deleted successfully. Now no VCN is available in that selected compartment.

 ![image](https://github.com/user-attachments/assets/a9a4670d-ce2f-4c00-a04b-a430b82e23ff)

# Case 2: "Target is busy" error while Unmounting mounted volume

The "Target is busy" error occurs when you attempt to unmount a mounted volume or file system.
 
![image](https://github.com/user-attachments/assets/6df2b68e-3fb7-4d1c-ab3a-ad618b374934)
![image](https://github.com/user-attachments/assets/073536ff-daa9-404d-a520-b8ee0b59cade)

## Root Cause: This happens because the operating system prevents unmounting volume that is still in use by a process or application. In our case,process id was attached to the mounted volume, which was preventing it from getting unmounted.

## Solution: The process id needs to be deleted after confirmation from the application team. Once deleted, the mount volume can be unmounted.
![image](https://github.com/user-attachments/assets/37a75095-17b8-4368-a1c6-81c7ec898da2)

# Case 3: Root login failed post Boot volume attachment to New Instance
 After attaching the Boot volume to the New Instance, was unable to login to Root user with password.

## Root Cause: In /etc/ssh/sshd_config file, PasswordAuthentication parameter was set to No
## Solution: In /etc/ssh/sshd_config file, set "PasswordAuthentication yes". After that, login to Root user with password is successful.
![image](https://github.com/user-attachments/assets/46c152d3-d385-4b01-966e-340a93153b32)


