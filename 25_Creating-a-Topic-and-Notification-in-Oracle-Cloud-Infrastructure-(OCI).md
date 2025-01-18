# 25_1: Overview
In Oracle Cloud Infrastructure (OCI), a topic is a communication channel used to send notifications to multiple subscribers. Notifications are messages sent to alert users about important events or changes in the cloud environment. Topics and notifications are essential for ensuring timely awareness and response to critical events, enhancing the overall management and security of your cloud resources.

# 25_2: Step-by-Step Guide

## Step 1: Create a Topic

* Navigate to the OCI Console:
 
  Menu-->Developer Services-->Notifications-->Topics

![image](https://github.com/user-attachments/assets/03f539f3-cc84-4b79-8e53-20d0012f0b11)

* Create a New Topic:

**Note: Always create a Topic in the Root compartment, so that it can be used for services in any compartment**.

![image](https://github.com/user-attachments/assets/3af98858-738c-4770-ae1d-bf25b8240ef7)

 The name should be the name of the team who is going to get the alarm. Click create.

![image](https://github.com/user-attachments/assets/49c71546-bf8d-422b-b750-18a1202e7e40)

 Topic has been created in the root compartment.

![image](https://github.com/user-attachments/assets/406bf795-54bd-4b16-9dfb-0bf72124c9e6)

## Step 2: Create a Subscription
 
 * Click on the topic you just created.

  * Click on the Create Subscription.

![image](https://github.com/user-attachments/assets/356465b3-e904-4924-9d65-5b27fc794e52)

* Select the email protocol (e.g., Email, HTTPS).

* Enter the email address endpoint (e.g., email address or URL).

* Click "Create" to add the subscription.

![image](https://github.com/user-attachments/assets/1926123a-a5cd-44f5-ac66-2494bb5dac69)


 * Confirm the Subscription:

 The subscription has been created. However, it needs to be confirmed.

![image](https://github.com/user-attachments/assets/5ec35f3e-8fd3-415f-a8b7-a3990307d6ae)

 Go to the email and confirm it.

![image](https://github.com/user-attachments/assets/839d948c-fcf1-4c14-a80c-a02fb2fee4e8)

 Subscription hase been confirmed.

![image](https://github.com/user-attachments/assets/9adc7177-7269-4b2e-a2d0-5ef51ed1eb22)

 Subscription is active now.

![image](https://github.com/user-attachments/assets/c2484710-6f93-4dd5-ad7a-01b8ec88b55a)


* Notifiction on phone via sms.
 
 If anybody needs notification sms, you can choose sms and put the details.

![image](https://github.com/user-attachments/assets/5fa6526d-570e-4f3d-ad06-bac42c38295c)





