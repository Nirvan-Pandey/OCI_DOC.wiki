# 43_1: Overview:

In this lab, we will create a new customized Hub VCN with a public subnet, set up an Internet Gateway, and deploy a Jump Server for secure remote access.

This setup will allow external connectivity while maintaining security and controlled access.

# 43_2: Steps to Implement:

1️⃣ Create a New Hub VCN (Customized)

2️⃣ Configure a Public Subnet with a Security List (Manually)

3️⃣ Set Up an Internet Gateway and Attach It to the Public Subnet (Using a Custom Route Table)

4️⃣ Deploy an Instance in the Hub VCN Public Subnet (Jump Server)

5️⃣ Establish Connectivity Using the Internet Gateway

This Jump Server will serve as a secure access point for managing resources in private subnets while ensuring controlled internet access.

# 43_3 : Architechture

Current:

![image](https://github.com/user-attachments/assets/d01ce2dd-8609-482b-b39c-fee908f9c101)

Proposed:

![image](https://github.com/user-attachments/assets/f4209acf-71c4-473c-bf54-f5c0a81b05b5)

# 43_4: Create a New Hub VCN (Customized)

* Navigation

![image](https://github.com/user-attachments/assets/fb5da05e-591d-4ccb-8ed6-b2d8f78bfdf8)

* Existing VCN, click create vcn

![image](https://github.com/user-attachments/assets/cf357a52-0257-452c-86b7-690eaae53d4a)

* Hub_VCN is created.

![image](https://github.com/user-attachments/assets/bf3f5136-a21f-4022-8708-2e5cbaa36566)

![image](https://github.com/user-attachments/assets/e89c6790-8ec9-4567-872f-c4291525d887)

* After a VCN is created, it has a default Route table & Default Security List.

![image](https://github.com/user-attachments/assets/0359119c-bac2-4ca1-bccd-1d34076740cb)

# 43_5: Configure a Public Subnet

* Create subnet

![image](https://github.com/user-attachments/assets/e4c93067-bc7a-4fdb-8eff-5248134f36fb)

* Fill the name, choose regional for subnet type.

![image](https://github.com/user-attachments/assets/b3fb77c5-1869-480d-b570-b729ef7bea0e)

* Use Mtoolbox to calculate the Subnet CIDR

![image](https://github.com/user-attachments/assets/65562fa1-64d1-420a-9d95-aae0c92dacbb)

* Fill the cider range

![image](https://github.com/user-attachments/assets/9bee817a-5b55-441a-8319-09fece14a313)

* Let it be the default route and public subnet is chosen, create subnet.

![image](https://github.com/user-attachments/assets/c4379705-5057-4ff8-bf76-b0c5c5ffaee4)

![image](https://github.com/user-attachments/assets/ff824803-9826-4505-b202-92265ab720e6)

* Hub_VCN_Public_Subnet is created.

![image](https://github.com/user-attachments/assets/26403742-0728-409d-b9ec-01570302845c)

# 43_6: Configure a Manual Security List 

* Once a subnet is created, it has default security list. 

![image](https://github.com/user-attachments/assets/035f9fe8-4c7d-4af4-a9ee-1d66aa86099d)

![image](https://github.com/user-attachments/assets/68276741-db8b-4957-abc8-cf31077a872e)

* Will create a new security list.

![image](https://github.com/user-attachments/assets/623e8369-ce8a-4c43-9ee4-015dbb8736d2)

* Name it. (Subnet name _ security list)

![image](https://github.com/user-attachments/assets/75ba845b-4ffb-4afb-b3b8-cfa086b3d32c)

* Add ingress rules.

![image](https://github.com/user-attachments/assets/498b0e32-f270-4199-8534-2bb1dfc67c48)

![image](https://github.com/user-attachments/assets/52039803-df1c-4d37-98f5-e60785da81b0)

![image](https://github.com/user-attachments/assets/3d1ba6dd-0811-4d60-b437-73e6494590df)

* Add egress rules.

![image](https://github.com/user-attachments/assets/5bd3d867-a448-4548-8154-2e84b46a6d01)

* Create security list. List is created.

![image](https://github.com/user-attachments/assets/a5219a73-a538-43b9-a481-e5e7434f15fe)

![image](https://github.com/user-attachments/assets/d2f3dd7e-1102-4599-a9cc-9b1912ca6d09)

# 43_7: Attaching Manual Security List to Public Subnet

* Go to Public subnet and add the custom security list.

![image](https://github.com/user-attachments/assets/20ca8a04-8482-4165-a0f7-409b97ebc406)

![image](https://github.com/user-attachments/assets/ff7146a7-2585-4639-91df-d9574c9e1c57)

* Custom security list is added to the Public subnet.

![image](https://github.com/user-attachments/assets/6b592f17-c9a8-45c4-afa6-f14c8860f57c)

* Remove the default security list from the public subnet.

![image](https://github.com/user-attachments/assets/f7566c61-e644-465c-8d32-a8a84cd08371)

* Now custom VCN with custom subnet and custom security list is attached to it.

![image](https://github.com/user-attachments/assets/f8439308-979e-4e68-bc86-04fd0104839d)

# 43_8: Creating an instance in this VCN

* Name it as Bastion Server

![image](https://github.com/user-attachments/assets/203599a5-cfbb-4301-9f28-50216d1de6b9)

* Follow the normal process of creating instance and choose custom vcn(Hub_VCN)

![image](https://github.com/user-attachments/assets/75355d54-4081-4b1b-801c-a7bd15392a1f)













