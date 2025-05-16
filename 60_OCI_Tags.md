# 60_1: Introduction to OCI Tags

Tags in Oracle Cloud Infrastructure (OCI) help organize, manage, and track resources for operational, billing, and security purposes. Tagging supports:

* Cost tracking

* Access control

* Automation

* Resource management

There are two main types of tags:

* Free-form tags (simple key-value pairs)

* Defined tags (predefined keys with specific values in a tag namespace)

# 60_2: Tag Namespaces

Namespaces act as containers for defined tags. You can create multiple keys and values within each namespace.

Tip: Use logical names like Billing, Environment, or Department.

# 60_3: Creating a Tag Namespace

Steps:

* Go to Governance & Administration → Tag Namespaces.

![image](https://github.com/user-attachments/assets/ceaa5724-d41a-4a95-bcb4-c344ac4f880c)

* Click Create Tag Namespace

![image](https://github.com/user-attachments/assets/3a9e96ff-0434-4d42-8e54-9a98770e5a83)

* Fill in the name and description

![image](https://github.com/user-attachments/assets/bc38edc2-449e-4aed-97bc-2928ae0c0557)

![image](https://github.com/user-attachments/assets/b915d036-e9a9-4e61-8858-3188e8718f51)

# 60_4: Creating Defined Tags

Once a namespace is created:

Click Create Tag Key 

![image](https://github.com/user-attachments/assets/1feb381b-4335-4d00-bbec-082a60bee9f9)

🎯 When defining a tag key inside a Tag Namespace, you can choose how values for that tag key are allowed:

## ✅ 1. List of Values (Enumerated)

You predefine a list of acceptable values.

When someone applies this tag, they must select from the list.

Prevents typos and enforces consistency.

Example:
Tag Namespace: Env (environment)
Key: Type
Allowed Values: Dev, Test, Prod
At the time of tagging, the user must choose from: Dev, Test, or Prod.

✔️ Best for: Cost tracking, policy enforcement, reporting.

![image](https://github.com/user-attachments/assets/7e6f0587-d9a6-43e8-add6-03a0e7a2b755)

![image](https://github.com/user-attachments/assets/2eb47485-9078-4c5e-953c-badd4d98bd92)

![image](https://github.com/user-attachments/assets/33e0c8a7-6fff-4706-a985-40d32bd2091e)

💡 Note: Prefer "List of values" wherever possible. For static values, use underscores (e.g., prod_environment).

## ✅ 2. Static (Free Entry / Any Text)
You define a tag key, but users can enter any value manually.

No validation — flexible but error-prone.

Example:
Tag Namespace: backup_solution
Key: Name
At tagging time, someone might type Finance, another finance, another Fin.

⚠️ Risk: Inconsistent values hurt filtering/reporting.

![image](https://github.com/user-attachments/assets/e5b4a96f-8324-4221-81fe-45768fd9ce24)

![image](https://github.com/user-attachments/assets/d89b50e4-24b7-4dd8-a76d-995a8b09acb8)

# 60_5: Applying Tags to Resources

While creating or editing a resource (VM, storage, etc. Example: Test_Bucket1 in this case), scroll to the Tagging section.

![image](https://github.com/user-attachments/assets/a1465d6c-93af-4cae-9739-b73c95d43f72)

There are exisiting Oracle tags, we will add tags now.

![image](https://github.com/user-attachments/assets/9fddbaa2-d879-4f75-a819-430bce88e8bb)

Add Defined tag: Choose from dropdown (namespace > key > value)

![image](https://github.com/user-attachments/assets/cf2daab1-2c4a-4334-9229-a6e0abda4bbe)

![image](https://github.com/user-attachments/assets/554deb2c-318b-4421-8fa5-17fa5eda130e)

![image](https://github.com/user-attachments/assets/94c89b60-a9b6-4077-a49c-964b7df0f869)

![image](https://github.com/user-attachments/assets/c3e9144e-ba8e-41f1-ac43-c2ca3f6a3a02)

Add Defined tag: Backup_Solution > Values

![image](https://github.com/user-attachments/assets/3d37d4f9-c08e-440a-b794-c3718057bb98)

![image](https://github.com/user-attachments/assets/9c042e4b-9c37-4027-b033-a674e2605912)

Note :- When creating tags, always go with list of values as much as you can. For Static Values, use underscore between words.

# 60_6: Viewing Tagged Resources

Navigate to Cost Analysis or Resource Explorer to filter by tags(we are using Oracle Tags for example. We can see our just created tagsapce Amazon after some time).

![image](https://github.com/user-attachments/assets/6efb7b90-5ad2-46b8-a27f-4756f2c6c295)

![image](https://github.com/user-attachments/assets/58236e4f-f3eb-4be2-ae2a-f20aec0f5dd9)

Tags can be used in reports for:

* Cost allocation

* Usage filtering

# 60_7: Best Practices

* Use defined tags for standardization.

* Stick to list of values to avoid inconsistent input.

* Enforce tag policies using IAM and compartments.

# 60_8: Common Use Cases

* Billing departments by tags

* Automating backups based on backup:true tags

* Controlling resource creation via tag conditions


# 60_9: Deleting/Retiring Tags

OCI allows tag retirement, not hard deletion. Once retired, they cannot be used again.

![image](https://github.com/user-attachments/assets/439612ed-1588-4235-88fd-bd29b07eabc2)

![image](https://github.com/user-attachments/assets/49730882-0626-4000-9342-62e227fff9ff)

![image](https://github.com/user-attachments/assets/0301a1a1-1bed-4148-93a1-6ca026905bd3)

![image](https://github.com/user-attachments/assets/b69189ec-3fac-485b-b22f-8a45d4e683a6)

![image](https://github.com/user-attachments/assets/dbdaf04d-7603-4022-a054-0d0f5857441a)

# 60_10: Summary

OCI Tags offer flexibility and control. By following a tagging strategy and using defined lists, organizations can improve governance, reduce errors, and optimize cloud resource management.

