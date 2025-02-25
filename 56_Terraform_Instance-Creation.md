# 56_1: Introduction:

This guide provides step-by-step instructions to create an OCI Compute instance using Terraform. It includes setting up the required Terraform files and executing the deployment.

# 56_2: 

1. Open the code editor in OCI and create a folder named 'terraform'.

![image](https://github.com/user-attachments/assets/9fe7f959-17f5-416d-81ad-fdc74d50ddb4)

2. Create a new file named Import.tf in this folder. .tf is the extension of terrraform file.

![image](https://github.com/user-attachments/assets/9da6921f-72fa-49e5-a526-e5e53250e04f)
![image](https://github.com/user-attachments/assets/cd8b12bd-7d9a-4b34-95d4-aeddd10e3906)

3. Put the below command in this Import.tf file.

```
import {
id = "ocid.virtual_circuit.oc1.phx.example"
to = oci_core_virtual_circuit.test_virtual_circuit
}
```
![image](https://github.com/user-attachments/assets/fe609096-0885-49b7-afa1-e0f597746ef0)

4. 
