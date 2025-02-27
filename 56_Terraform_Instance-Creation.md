# 56_1: Introduction:

This Terraform script clones an existing OCI instance by referencing its configuration, such as shape, image, and network settings.

# 56_2: Terraform Configuration

## 56_2_1: Create Terraform Directory

Open the code editor in OCI and create a folder named 'terraform'.

![image](https://github.com/user-attachments/assets/9fe7f959-17f5-416d-81ad-fdc74d50ddb4)

## 56_2_2: Create Terraform File

Create a new file named Import.tf in this folder. .tf is the extension of terrraform file.

![image](https://github.com/user-attachments/assets/9da6921f-72fa-49e5-a526-e5e53250e04f)
![image](https://github.com/user-attachments/assets/cd8b12bd-7d9a-4b34-95d4-aeddd10e3906)

## 56_2_3: Import the Instance into Terraform State

Put the below command in this Import.tf file and will replace with OCI ID of Existing Instance.

```
import {
id = "ocid.virtual_circuit.oc1.phx.example"
to = oci_core_virtual_circuit.test_virtual_circuit
}
```
Explanation:
id = "ocid1.instance.oc1.phx.example" → This is the OCID of the existing instance you are copying.

to = oci_core_instance.new_instance → This is the Terraform resource that will manage the copied instance.

![image](https://github.com/user-attachments/assets/fe609096-0885-49b7-afa1-e0f597746ef0)

Copy the OCI ID of the existing Instance and replace it in this command in the value for id= .

![image](https://github.com/user-attachments/assets/b6d26fc8-a025-45c8-94f5-5aef4b14733c)

Put the oci_core_instance.test_instance in the value for to= . 

```
import {
id = "ocid1.instance.oc1.iad.anuwcljtl6qj5oyczl2zxp4igbiuexaciprf3bhyn5eniybjzvrkw747lq7a"
to = oci_core_instance.test_instance
}
```
## 56_2_4: Open Integrated Terminal

Now, Right click on import.tf file and select open in integrated terminal.

![image](https://github.com/user-attachments/assets/64c964d7-d392-4366-af3d-262c99c14f24)

## 56_2_5. Initialize Terraform.

```
terraform init
```
![image](https://github.com/user-attachments/assets/03085409-6007-4904-8350-c29110358ec5)

![image](https://github.com/user-attachments/assets/4538dc66-8bc5-4744-a789-917dde99ae19)

Terraform is initialized now.

## 56_2_6. Generate Terraform Configuration

```
terraform plan --generate-config-out=generated.tf
```
This will create a **generated.tf file** with the current configuration of the imported instance.

![image](https://github.com/user-attachments/assets/87210fb8-0bf3-44eb-ad4b-159d050fbe98)

![image](https://github.com/user-attachments/assets/2be19d00-e675-4ed4-8818-f258a7edbac6)

![image](https://github.com/user-attachments/assets/f51d2993-5b73-410a-890e-48d22630ae68)

A new file named generated.tf is created with execution plan.

## 56_2_7: Comment Out Import File

By placing a # before the import.tf command in the code editor, it is converted into a comment. This prevents the command from being executed, effectively hiding it from the execution process.

![image](https://github.com/user-attachments/assets/f3568b8a-5fd8-49b7-9af1-5027de1723c0)

## 56_2_8: Create New Terraform File

Now we will create a New File in the Terraform for the new instance and name it.

Create a new Terraform file for the new instance and name it Application_Server.tf.

![image](https://github.com/user-attachments/assets/c8229570-3c35-49b9-a4ef-533945cb30ca)

![image](https://github.com/user-attachments/assets/0da62677-8daf-4871-948e-626269d92021)

![image](https://github.com/user-attachments/assets/0e9d2339-48b3-4fae-86a7-10282e97cf4e)

# 56_2_9: Copy Configuration to New File. 

Copy all from generated.tf

![image](https://github.com/user-attachments/assets/3bafa880-251b-4b65-a06d-35cdcca951c9)

Paste into Application_Server.tf

Place # into generated.tf to make it inactive and will be treated as comment. 
In another way, multi-line comments are enclosed within /* ... */ to make it inactive and to be treated as comment.

![image](https://github.com/user-attachments/assets/b20f049c-a1e8-40f8-ac54-542afe643238)

Now, generated.tf is comment only and will not be executed. 

## 56_2_10: Run Terraform Plan

Run the Terraform plan command to preview the changes
```
terraform plan 
```
![image](https://github.com/user-attachments/assets/e413717b-30ec-4880-bc45-3b4806b3f1cb)

## 56_2_11: Apply Terraform Configuration

Review all details and apply the Terraform plan

```
terraform apply
```
Now, enter Yes to confirm and apply the plan.

![image](https://github.com/user-attachments/assets/6cf73ad4-fbff-4306-91d9-8d1234591a53)

## 56_2_12: Troubleshoot Errors

![image](https://github.com/user-attachments/assets/d6360b22-1091-421a-9be2-9443ca17a029)

Error Correction

Error 1: 400-InvalidParameter, Invalid Nvmes: 1

Solution: Comment out nvmes = 1 in shape_config as VM.Standard.E3.Flex does not support NVMe storage.

Error 2: 400-InvalidParameter, Hostname Application_Server is provided when AssignPrivateDnsRecord is false.

Solution: Remove or comment out hostname_label since private DNS is disabled.

Error 3: 400-InvalidParameter, Requested volume size 47GB is not in the allowed range.

Solution: Update boot_volume_size_in_gbs to at least 50GB

![image](https://github.com/user-attachments/assets/65e59c30-227e-42d1-bea4-d9da3b0bacb2)

## 56_2_13: Instance Creation

Now Creating.

![image](https://github.com/user-attachments/assets/630db415-9b42-4207-854f-1f6ee2726998)

Instance is created now.

![image](https://github.com/user-attachments/assets/856191da-1e1e-4d2f-9ed5-ea8aa52f1d64)
![image](https://github.com/user-attachments/assets/e3382a8c-b6d0-4d0d-b4b9-3ea742ecd816)

## 56_2_14: Terminate the Instance.

```
terraform destroy
```
![image](https://github.com/user-attachments/assets/108dad3c-1770-4ab6-b206-9d40a15c9fd0)
![image](https://github.com/user-attachments/assets/8c835b78-c0b8-4494-99ed-5deacc4f3415)
![image](https://github.com/user-attachments/assets/6c9761b8-de23-4c5a-a7e0-bda5299d3b8b)
![image](https://github.com/user-attachments/assets/b2419508-53d3-4333-b215-ced9548da31b)

Instance has been destroyed.



# 56_3: Conclusion

This guide provides a step-by-step approach to cloning an OCI instance using Terraform. It covers Terraform initialization, importing an instance, troubleshooting errors, and deploying an instance. Following these steps ensures a smooth replication of an existing instance with the necessary configurations.


