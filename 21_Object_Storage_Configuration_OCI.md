# 21_1: Summary

Object storage is a type of storage in Oracle Cloud Infrastructure (OCI) primarily used for backups. It is cost-effective and suitable for storing large amounts of data. However, object storage is a public service, meaning it is not dedicated to any single client. Instead, it utilizes shared cloud storage systems.

Despite being a shared service, object storage is safe due to encryption. You can encrypt the storage, and the encryption keys are exclusively with you, similar to block storage.

Now, we will create an object storage bucket and see how it communicates with our instances.

# 21_2: Block Storage vs Object Storage

Block Storage is structured and ideal for high-performance applications like databases and VMs, while Object Storage is unstructured, allowing you to store any type of data in buckets, such as backups, media files, and logs.

# 21_3: Creation of Object storage

 Step1: Navigation

Navigate to BurgerMenu-->Storage-->Object Storage & Archive Storage

![image](https://github.com/user-attachments/assets/2b7e73d9-b391-40fa-90bd-5c80dede4808)

 Step2: Create Bucket

A bucket is a logical container for storing objects (data files)

![image](https://github.com/user-attachments/assets/04e39bfd-8c27-4465-8180-a7e4dfa13144)

 Step3: Fill the desired parameters.

* Name: Choose any name.
* Default Storage Tier: 

  Standard Storage Tier: For frequently accessed data with low-latency and high-throughput access; more expensive.

  Archive Storage Tier: For infrequently accessed data with lower cost and higher retrieval times; less expensive.

* Enable Auto-Tiering: Automatically move infrequently accessed objects from the Standard tier to less expensive storage.

* Enable Object Versioning: Create an object version when a new object is uploaded, an existing object is overwritten, or when an object is deleted.

* Emit Object Events: Create automation based on object state changes using the Events Service.

* Uncommitted Multipart Uploads Cleanup: Create a lifecycle rule to automatically delete uncommitted multipart uploads older than 7 days.

![image](https://github.com/user-attachments/assets/6c82cf5f-bff2-4789-82ed-95bb043ed888)

 Step4: Bucket is created.

![image](https://github.com/user-attachments/assets/9dd6d20d-63da-462b-a020-54199c22250b)
![image](https://github.com/user-attachments/assets/a05407c3-7bad-4843-a3a0-4fbf53d78144)

# 21_4: Upload objects in bucket.

 Step1: Navigate to the bucket.
 
 Navigate to Buckets-->Click on Bucket-->Resources-->Objects-->Click Upload

![image](https://github.com/user-attachments/assets/3c6a9691-dce9-4aae-b31d-f859a44d082e)

 Step2: Select file to upload and upload.

![image](https://github.com/user-attachments/assets/2e1c66c4-2477-46aa-be52-0f63e1534ab1)

 Step3: Object has been uploaded to bucket.

![image](https://github.com/user-attachments/assets/39fb49fd-28c5-4130-b91f-64b685cf6b47)

# 21_5: Some Scenarios

I have uploaded same text file 'Test_document' twice. And now it is showing both the files are uploaded due to Enable Object Versioning was checked on.
However you can see the IDs and timing of both files are different for segregration.

![image](https://github.com/user-attachments/assets/4a79598b-0d86-478a-a27d-14ce3b440c6b)

# 21_6: Creating Pre-Authenticated request

Making an Object Storage bucket public in OCI exposes your data to anyone on the internet, increasing the risk of data breaches, unauthorized modifications, and compliance violations. Instead, use secure methods like Pre-Authenticated Requests (PARs) and IAM policies to control access. This ensures your data remains protected and compliant with regulations.

Even Oracle does not suggest to make it public.

![image](https://github.com/user-attachments/assets/3f5b3477-65b0-4222-a133-0c7447ea243c)

 Step1: Navigation.

Navigate to "Resources" on the left side of the bucket --> Select "Pre-Authenticated request" --> Click on "Create Pre-Authenticated Request"

![image](https://github.com/user-attachments/assets/3a426b00-7a53-409e-9538-5fa11d21ce28)

 Step2: Select Request Target as "Object" and fill all the required details. After that click on Create Pre-Authenticated request.

We can share the object already present in our bucket and we are sharing it to another user for that file only. Other user can access as per given access type.

![image](https://github.com/user-attachments/assets/d67ed829-9248-44d3-971c-b686b5eec946)

 Step3: After clicking, you need to copy and save that URL because it will not be shown again. 

 Share it to the desired receipent.

![image](https://github.com/user-attachments/assets/62e86e16-8348-4c0c-8cb5-3d31f97e3b11)

 Step4: Open the URL in any browser.

![image](https://github.com/user-attachments/assets/1552385b-5867-4b41-9ac3-41389c7c0161)

# 21_7: Creating Lifecycle Rule

* Lifecycle rules for buckets in OCI are created to automate the management of objects, such as transitioning them to different storage tiers or deleting them after a specified period. This helps optimize storage costs and maintain data hygiene by automatically archiving or removing outdated or unused data.

* If auto-tiering is enabled in Oracle Cloud Infrastructure (OCI), you cannot manually move objects to the Infrequent Access tier because auto-tiering automatically manages the movement of objects between storage tiers based on their access patterns. Auto-tiering optimizes storage costs by dynamically adjusting the storage tier of objects without manual intervention. As we have disabled it, we can create Lifecycle rule for this.

![image](https://github.com/user-attachments/assets/ea51ae05-ab5d-4023-a60e-8fe131bf9f22)
![image](https://github.com/user-attachments/assets/79107d43-ab56-4679-be2e-786842de5da6)

* Navigate to Bucket-->Resources-->Lifecycle Policy Rules-->Create rule

![image](https://github.com/user-attachments/assets/445222e0-308b-4159-ac61-28712152d51d)

* You can choose target, lifecycle actions and number of days per your requirement.

![image](https://github.com/user-attachments/assets/0c6be2a4-7ddb-46ec-8e6f-e8b3fe8d2dae)

![image](https://github.com/user-attachments/assets/56cc6984-8f7e-4826-8ad4-0fd41f7a3127)

* Error Occurred due to insufficient permissions.

![image](https://github.com/user-attachments/assets/54da567c-4808-411b-95ed-95e74aa7f752)

* Need to create a policy for buckets.

Burger Menu --> Identity & Security --> Select Policies --> Click on "Create Policy"

![image](https://github.com/user-attachments/assets/06dcf65e-3e5b-4075-ac38-58a216bdddfd)
![image](https://github.com/user-attachments/assets/24d885eb-771d-4355-a459-e0ec77dafb96)


Paste the statement in manual policy builder & edit the region and compartment. 

![image](https://github.com/user-attachments/assets/fc89759f-04c1-4fe3-a906-91f4a8acc3d9)

```
Allow service objectstorage-us-ashburn-1 to manage object-family in compartment NP_Compute
```

![image](https://github.com/user-attachments/assets/044f80bd-29a0-4de6-b90e-62af6c6dc2ef)


* Create lifecycle rule again.

![image](https://github.com/user-attachments/assets/bcecc18c-8b42-4769-93ec-faf0ac9fda2a)

* Lifecycle rule has been created.

![image](https://github.com/user-attachments/assets/7f84b565-70ac-46f1-8e23-599272613ca8)

# 21_8: Creating Retention Rule

Retention rules for buckets in Oracle Cloud Infrastructure (OCI) prevent objects from being deleted or modified for a specified period, ensuring data protection and compliance with regulatory requirements. These rules make objects immutable during the retention period, safeguarding data integrity.

* Navigate and create rule.

Bucket-->Resources-->Retention Rule-->Create Rule

![image](https://github.com/user-attachments/assets/c2f3f914-85d3-441a-9b82-0d2728cfc9a3)

* Please note that the Rule will not be created if object versioning is enabled.

**Retention rules** and **object versioning** in Oracle Cloud Infrastructure (OCI) are mutually exclusive because they serve different purposes. Retention rules enforce immutability and prevent deletion or modification of objects for a specified period, while object versioning allows multiple versions of an object to exist, enabling updates and deletions. Enabling both simultaneously would create conflicting behaviors, so OCI does not allow retention rules to be created if object versioning is enabled.

![image](https://github.com/user-attachments/assets/6f3bb99d-cd49-4369-a77e-306cd510bd1f)

























