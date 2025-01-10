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










