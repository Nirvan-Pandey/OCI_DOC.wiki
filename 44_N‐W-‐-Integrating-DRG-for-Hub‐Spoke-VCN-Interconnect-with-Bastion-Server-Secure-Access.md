# 44_1: Introduction

In this lab, we will set up a Hub-Spoke VCN architecture with a Bastion Server to securely access an application server in a private subnet of the Spoke VCN (NP_Test_VCN). The Hub VCN will host the Bastion Server, while the Spoke VCN will contain the application server. We will achieve secure access by integrating a Dynamic Routing Gateway (DRG) and configuring proper interconnectivity between the subnets.

# 44_2: Architecture

## Proposed

![image](https://github.com/user-attachments/assets/058403af-5893-4b3e-bb82-bca5456cf486)

# 44_2: Creation of DRG 

## Navigation

Networking-->Customer Connectivity-->Dynamic Routing Gateway

![image](https://github.com/user-attachments/assets/0381a04a-95de-4755-b83b-4fbf2bb85da5)

## Create a DRG in network

![image](https://github.com/user-attachments/assets/bc9e1653-9f49-4579-b67f-fda6ea443ccb)

![image](https://github.com/user-attachments/assets/082e3af8-977a-4877-958e-fe1875fdce52)

##  Hub_Spoke DRG is created.

![image](https://github.com/user-attachments/assets/ab36778c-f8c0-424f-9333-4ecbbd26de59)

![image](https://github.com/user-attachments/assets/37f6b1e8-f36a-4ae5-b433-99dfc8218e49)

![image](https://github.com/user-attachments/assets/b62ea22e-b6f5-45cf-90b0-4f93823c066d)

# 44_3: Attaching DRG to Hub and Spoke VCN

## Attach to Hub VCN

![image](https://github.com/user-attachments/assets/aea6759f-3a71-4faf-8fff-6cae31b4a23f)

![image](https://github.com/user-attachments/assets/76005841-f6cf-4bdd-9035-085441b10edf)

## Attach to Spoke(NP_Test) VCN

![image](https://github.com/user-attachments/assets/77275d2f-866d-43cb-90e6-dbfea5a9d3c3)

## DRG is attached to Hub & Spoke VCN

![image](https://github.com/user-attachments/assets/37e57272-2bb0-4871-a6e5-fd568e4fa300)

![image](https://github.com/user-attachments/assets/15c11495-ca1c-4557-8ebe-c51b2f3a7f20)

Please note tht DRG is connected at VCN level only. 

# 44_4: Configuring Route Tables for Public and Private Subnets Using DRG

## Route table for Hub_VCN_Public_Subnet

* Navigate

![image](https://github.com/user-attachments/assets/f0e5aac1-05ab-4e2c-bf83-47a3336e633b)
 
* Create Route rules

![image](https://github.com/user-attachments/assets/67dfb36b-35c8-493a-a497-5c8a741f1f26)

* Choose DRG

![image](https://github.com/user-attachments/assets/b1e7c49d-490f-4c50-b1a0-fe20b583eeee)

* Choose Cider range of the destination(application server private subnet)

![image](https://github.com/user-attachments/assets/1df779a2-bf20-4a19-8ddc-3dff3e542467)

![image](https://github.com/user-attachments/assets/51a00999-4071-4d99-909c-4878da44c2ad)

![image](https://github.com/user-attachments/assets/69d2b75e-fa8e-459b-a6f0-e8e1c71f2531)

## Route table for Spoke_VCN (NP_Test) Private Subnet

![image](https://github.com/user-attachments/assets/d642fe50-ce89-4b38-aa9f-ae86f8f43ef6)

![image](https://github.com/user-attachments/assets/08b8120b-a78e-4cd8-9960-a3c3cb8963f2)

![image](https://github.com/user-attachments/assets/1f63f906-1074-466d-b16c-12872a5bc80e)

* Choose destination cider of Bastion(public subnet).

![image](https://github.com/user-attachments/assets/7526cff9-53e3-4167-964f-4d8cc3011492)

![image](https://github.com/user-attachments/assets/b2e668a1-4b41-443d-925e-5b9794bebbf0)

![image](https://github.com/user-attachments/assets/397aa625-8870-455e-84b8-3075b74b99d8)

# 44_5: Configuring Security Lists 

## Update the Ingress rules in the Private Subnet and add the incoming traffic for Hub Public Subnet - 172.0.0.0/24

![image](https://github.com/user-attachments/assets/1a9f16d9-964c-4882-9fc8-4c53b238c3df)

![image](https://github.com/user-attachments/assets/a4a5584b-d715-49d8-b165-1767111fd98d)

![image](https://github.com/user-attachments/assets/8ee2b9fe-aa19-4f1d-96f0-dad797f0a03e)

![image](https://github.com/user-attachments/assets/f956e815-21e2-44d8-97d4-adecc762d402)

## Update the Egress rules in the Public Subnet and ensure that Egress file for the Hub Public Subnet has outgoing traffic enabled.

![image](https://github.com/user-attachments/assets/720571f6-12f6-4dd2-8918-0660e7a7e5be)

# 44_6: Testing

![image](https://github.com/user-attachments/assets/c812e47e-a4a5-45ce-90ee-300cce07404d)

The Spoke Private Subnet Instance is now accessible from Hub Public Subnet.

![image](https://github.com/user-attachments/assets/058403af-5893-4b3e-bb82-bca5456cf486)

# 44_7: Conclusion

In this repository, we have successfully configured Hub-Spoke VCN Interconnect with Bastion Server Secure Access using Dynamic Routing Gateway (DRG). The key achievements of this setup include:

✅ Created and attached a DRG to enable secure communication between the Hub VCN and Spoke VCN.

✅ Configured route tables and security lists to allow controlled traffic flow between the public subnet (Hub VCN) and private subnet (Spoke VCN).

✅ Verified connectivity from the Bastion Server (Hub VCN, Public Subnet) to the Application Server (Spoke VCN, Private Subnet) using nc -zv, ensuring a successful and secure interconnection.











