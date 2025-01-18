# How to Encrypt Object storage with Custom Keys

## Step1: Navigation

Navigate to Menu-->Storage-->Object storage & Archive storage

![image](https://github.com/user-attachments/assets/a141b304-4a1a-407f-aeb8-71bfb4a52700)

## Step2: Click Bucket

Go to Buckets and choose the specific Bucket where you want to change the key.

![image](https://github.com/user-attachments/assets/c56662e7-9903-4169-940e-abb9ac470642)

## Step3: Click Assign

This bucket is managed by Oracle assigned key. We will change this key. Click on Assign & Choose the vault and keys.

![image](https://github.com/user-attachments/assets/758b1a21-074c-49f7-a05d-47056468e785)

For creation of vault and keys, please refer to my https://github.com/Nirvan-Pandey/OCI_DOC/wiki/17_Vault_Concept_In_OCI.

![image](https://github.com/user-attachments/assets/2e31120c-a1ae-4903-bc81-8269a67e357e)

## Step4: Error Occurrred.

![image](https://github.com/user-attachments/assets/214a91a2-5a3c-46d8-8c07-799d79f90ae8)


## Step5: Policy creation.

Create a policy to resolve this error.
Navigate to Identity&Security-->Identity-->Policies-->Create Policy

![image](https://github.com/user-attachments/assets/0f6a44ed-d619-4910-bba6-de4593ab1513)

![image](https://github.com/user-attachments/assets/7270c419-90e9-47ed-ae96-eb6f3098e7f6)
```
allow service objectstorage-us-ashburn-1 to use keys in compartment NP_Compute
```

Policy is created.

![image](https://github.com/user-attachments/assets/f22bd297-1146-4605-8463-82fbf5aad703)

## Step6: Attempt to reassign key.

Now, Default encryption key have ben replaced with custom managed keys

![image](https://github.com/user-attachments/assets/8124120b-43f7-4d32-89d6-3e338bd5ef62)








