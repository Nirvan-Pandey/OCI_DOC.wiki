# 17_1: Concept of Vault

Oracle Cloud Infrastructure (OCI) Vault is a service that securely stores and manages sensitive information like passwords, API keys, and encryption keys. It helps you keep this information safe by using strong encryption and strict access controls. With OCI Vault, you can easily manage who has access to your secrets, ensuring your applications and data remain secure and compliant.

You can assign vault and keys to both block volumes and boot volumes in the same way. The primary advantage of assigning vault and keys to block volumes is to protect user and application data. While you can also assign vault and keys to boot volumes, which contain the operating system, it may not provide as much benefit since the primary concern is usually the security of user and application data.

# 17_2: Using Custom Encryption Keys with OCI Vault

By default, block volumes in Oracle Cloud Infrastructure are encrypted using Oracle-managed keys. However, if client need to use your own encryption keys to protect user and application data residing on these volumes, OCI Vault provides a solution. OCI Vault allows you to create and manage your own encryption keys, giving you greater control over the security of your data.

![image](https://github.com/user-attachments/assets/a4a49a22-7a87-4350-9500-e1db8cfdeb12)

# 17_3: Vault Creation

Below are the steps to create a Vault.

 Step1: Navigate to Identity & Security -->Key Management & Secret Management-->Vault

![image](https://github.com/user-attachments/assets/07c6f231-298a-4116-9e30-e479add7a0a1)

 Step2: Click on Create Vault.

![image](https://github.com/user-attachments/assets/5e2822b3-aed8-4b68-b991-00d827041b6a)

 Step3: Choose the compartment and name for the vault and click create.

![image](https://github.com/user-attachments/assets/69537688-9e52-496e-b664-84b1c57583ff)

 Step4: Vault is created.

![image](https://github.com/user-attachments/assets/3089b1c2-d930-4a1c-ae01-9eb6b9fc11b1)

# 17_4: Creating a Key.

Now once the vault is created then we have to create a key.

 Step1: Click on the Create Key.

![image](https://github.com/user-attachments/assets/bbda31af-65da-46cd-9be7-1546e0cde349)

 Step2: Choose the desired variables and create key.

  When creating a key in OCI Vault, you have two options for the protection mode:

  HSM (Hardware Security Module): Keys are stored and processed in a dedicated hardware security module, providing the highest level of security.

  Software: Keys are stored and processed in software, offering flexibility and ease of use.

![image](https://github.com/user-attachments/assets/34921d0d-ece3-47a7-b5f7-1eac3c7d49f1)

 Additionally, you have three options for the key shape, but the most commonly used is AES (Advanced Encryption Standard)

![image](https://github.com/user-attachments/assets/9c2e2282-f7ad-4e4e-9fe6-73c27e1695c2)

 Step3: Key is generated.

![image](https://github.com/user-attachments/assets/16e87924-8c76-419e-9aa0-15d28d99a6b6)

# 17_5: Rotate the keys.

Rotate keys every quarter or every 6 months. This allows the New data to get encrypted with the new version of the keys. so the data will get more security and reliant.

 Step1: Navigate to the vault.
 Go to the vault and key and click on three dots at the right end of the keys. Here  click on the option to rotate keys.

![image](https://github.com/user-attachments/assets/aa269049-b927-4601-8bc3-cbdac41ede1d)

 Step2: Click on rotate.

![image](https://github.com/user-attachments/assets/d4232aa0-796a-4528-a2bf-6a08dd5d81ca)
 
 Step3: Keys have been rotated successfully.

![image](https://github.com/user-attachments/assets/8ffb8a3c-50eb-434b-b4bd-0039f1beacac)
 
 Step4: View the key deatils.

![image](https://github.com/user-attachments/assets/fcf3d59c-c9fc-42b8-9e5f-773daf4bb3cc)
 
 Step5: The old and new keys are displayed.

![image](https://github.com/user-attachments/assets/83482307-46f1-4ccc-8463-3fc81aefec3a)

# 17_6: Assign the Key to a Block Volume.

 Now we have to attach the new key created by us to the block volume.
 
 Step1: Go to our existing block volume and click on assign.

![image](https://github.com/user-attachments/assets/27161fab-58bf-4778-a48c-70c345a4c7ac)

 Step2: Now select the vault which we created and the key and assign it.

![image](https://github.com/user-attachments/assets/93358945-57bd-4f2d-829e-672d3490df9b)

 Step3: Error received.

We have got an error which clearly states that either we do not find kms key or lacks permission. But we have chosen the key which is created by us.
This suggests that we are missing permission. To achieve this, we need to create a policy.

![image](https://github.com/user-attachments/assets/363c48c3-0e15-471b-9be6-7079cbbdd6de)

# 17_7: Creating a Policy for Permission to attach the key to Block Volume.

 Step1: Navigate to policy.

Now we have to go to Identity and Security --> Policy --> Create Policy.

![image](https://github.com/user-attachments/assets/2931eeeb-77f9-4f7f-b953-5cebebb3b3f9)

 Step2: Create the policy.

![image](https://github.com/user-attachments/assets/b2791f9b-7a0e-4d87-8bab-e5491b4e3537)

 Step3: Fill the desired and we will manully create policy builder.

![image](https://github.com/user-attachments/assets/a3ae39db-18aa-46aa-b672-9aaab4031be5)

Oracle Generic Policy
```
Allow service blockstorage, objectstorage-<region_name>, oke, streaming to use keys in compartment ABC where target.key.id = '<key_OCID>'
```

Our Edited Policy
```
Allow service blockstorage to use keys in compartment NP_Compute_Compartment
```
![image](https://github.com/user-attachments/assets/de39dcb7-82ae-4b06-a548-16a80a53be9c)

 Step4: Policy has been successfully created.

![image](https://github.com/user-attachments/assets/48482eb3-d457-4fea-b501-53068dbf984d)
 
 Step5: Once the policy is created, now we have to try to assign the key to the block volume.

![image](https://github.com/user-attachments/assets/02f33399-e9f6-4431-a23b-4b507fe7ddfe)

 Step6: Keys have been successfully assigned to Block Volume.

![image](https://github.com/user-attachments/assets/09647af8-efa5-4da1-b7ce-f024526c829b)















