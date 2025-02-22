# 55_1: Overview

In this lab, we will install and configure an HTTP web server (HTTPD) on an application server located in a private network within Oracle Cloud Infrastructure (OCI). Since the server resides in a private subnet, it cannot be accessed directly from the internet. To enable external access, we will configure a private Load Balancer that will route traffic to the application server securely.

# 55_2: Architecture





# 55_3: Key Objectives:

* Provision an Application Server in a Private Subnet

* Install and Configure HTTPD on the Application Server

* Set Up Security Rules to Allow Internal Communication

* Create and Configure a Private Load Balancer

* Validate Connectivity and Test Access via Load Balancer

By the end of this lab, we will have a working setup where external users can access the web application through the Load Balancer, ensuring security and controlled traffic flow in the private network.

# 55_4: Install HTTPD on the Application Server (Private Network)

1. Login to Bastion Server(public)

![image](https://github.com/user-attachments/assets/99b11ddb-3c0c-4705-91df-23739957d74c)
![image](https://github.com/user-attachments/assets/1525bb14-5348-414d-b8ab-2b4605a30a61)

2. Use SSH to access the Application Server (Private Network)
```
ssh -i /root/keys/privkey.pem opc@10.0.1.235
```
![image](https://github.com/user-attachments/assets/cf897343-a4e7-48ff-a8ae-a008651ca68c)

3. Switch to root user.
```
sudo su - root
```
![image](https://github.com/user-attachments/assets/b56e423e-49b5-4dcf-8359-5849e561124a)

4. Check the status of httpd application. If not installed, please install.
```
yum install httpd
```
```
systemctl status httpd
```
![image](https://github.com/user-attachments/assets/05fc4f7f-8768-4dd0-b5a8-2c838a9131b7)

Start the httpd application.
```
systemctl start httpd
```
![image](https://github.com/user-attachments/assets/d8f41661-67e1-4021-8228-9dce0ff6adf9)

5. Navigate to the web directory
```
cd /var/www/html/
```
![image](https://github.com/user-attachments/assets/0a02c2d5-9c2e-45bb-a0b1-02514a003e82)

6. Create and edit an index.html file
```
vi index.html
```
Add the following content inside the file:
```
<html>
<head>
    <title>Application Server</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            text-align: center;
            margin-top: 50px;
        }
        h1 {
            color: #2c3e50;
        }
        p {
            font-size: 18px;
            color: #34495e;
        }
    </style>
</head>
<body>
    <h1>Welcome to the Application Server!</h1>
    <p><strong>VCN:</strong> NP_Test_VCN (Spoke VCN)</p>
    <p><strong>Private IP:</strong> 10.0.1.235</p>
    <p>Server is up and running. Enjoy secure access!</p>
</body>
</html>
```
![image](https://github.com/user-attachments/assets/08f8b83c-65d5-49ac-b4bc-13661bed486c)

7. Verify the content of the index.html file:
```
cat index.html
```
![image](https://github.com/user-attachments/assets/950a3759-019a-42d0-8d3d-e1b9c0d441ac)

# 55_5: Understanding the Theory

After successfully installing HTTPD in a private network and access it via a browser, you need two key components in OCI.

1️⃣ Web Subnet (Private Subnet for Application Server)

* This subnet hosts the Application Server where HTTPD is installed.
* Security lists or Network Security Groups (NSGs) must allow inbound HTTP (port 80) traffic from the Load Balancer.
* No public IP is assigned to this server (it remains private).

2️⃣ Private Load Balancer

* Placed in the same VCN as the Application Server but in a different subnet (Web Subnet).
* Routes external requests to the backend application server in the private subnet.
* Health checks ensure backend availability.
* Requires proper routing and security rules to allow traffic flow.

## How it Works?

* User requests access to the website using the Load Balancer’s private IP (accessed from within the VCN).
* Load Balancer forwards traffic to the Application Server in the private subnet.
* The Application Server responds with the web page (index.html)

                     +-----------------------------+
                     |       OCI Load Balancer     |  
                     | (Private, Handling Traffic) |
                     +-------------+---------------+
                                   |
            ------------------------------------------------
            |                                              |
  +-----------------------+                      +-----------------------+
  |  Web Subnet (Private) |                      |  App Subnet (Private) |
  |  - Load Balancer      |                      |  - Application Server |
  |                       |                      |  - HTTPD Installed    |
  +-----------------------+                      +-----------------------+
                                   |
                    +--------------------------------+
                    |      Network Security Group    |
                    |  - Allow HTTP (port 80)       |
                    |  - Allow LB to Backend        |
                    +--------------------------------+

# 55_6: Create Web Subnet/ Web Layer

1. Navigate to the Private VCN 

Here the private VCN is NP_Test_VCN (Spoke VCN). 

![image](https://github.com/user-attachments/assets/076ec055-1502-4b8b-b545-1ed5b0453b57)

2. Create Web subnet

![image](https://github.com/user-attachments/assets/efd01526-5eb3-4d34-9792-609e16364f23)
![image](https://github.com/user-attachments/assets/c9d3b02b-035d-4cae-90e9-cb1fe9f43127)
![image](https://github.com/user-attachments/assets/69b99b05-bc2b-46b9-8583-c13791330b0d)

Choosing Public subnet and default route table for creating this subnet.

![image](https://github.com/user-attachments/assets/90f550d9-d313-4cb9-964d-d5c38d360404)

3. Create New Route table for this Web Subnet

![image](https://github.com/user-attachments/assets/29579bc7-463f-4ec5-bf2a-26bdf33cba8e)
![image](https://github.com/user-attachments/assets/560c1866-e663-4acc-883b-7656aa2a3281)
![image](https://github.com/user-attachments/assets/80eff59a-f29b-4a98-854d-1c23bbd84c3c)

4. Creating a security list for this Web Subnet

![image](https://github.com/user-attachments/assets/1cbe6853-f003-4393-a83d-67181ec26c9d)

In the ingress rule, we permit traffic flow from the Internet through Internet Gateway to the application subnet by specifying the CIDR 0.0.0.0/0 as the source and using TCP protocol on port 80.

![image](https://github.com/user-attachments/assets/eb34238d-e301-4ba0-81b5-a88e61c35243)
![image](https://github.com/user-attachments/assets/84e2fb8e-2d78-461e-8f20-b74f44818977)

5. Replacing the New Route Table with Default Route Table for this Web Subnet

![image](https://github.com/user-attachments/assets/162d0ccb-333a-4a7b-97a7-a0442674f7a8))
![image](https://github.com/user-attachments/assets/0cc11be6-ecb3-4a16-a415-b834b8ca2d6a)
![image](https://github.com/user-attachments/assets/830d3d0e-25b3-42cb-831a-45c9defc9fcd)
![image](https://github.com/user-attachments/assets/ffd89d5d-2858-4e8e-8809-ce5ed121b68e)

6. Similarly, replacing the New Security List with Default Security List for this Web SUbnet

![image](https://github.com/user-attachments/assets/b71f90ee-a1f2-4d02-a76e-6b68283d2556)
![image](https://github.com/user-attachments/assets/6d3de5f0-7399-4a02-8b4a-58ee73cfd72f)
![image](https://github.com/user-attachments/assets/1e5cc9eb-5aa5-4d2e-9a46-573841520ceb)
![image](https://github.com/user-attachments/assets/8a30f7f5-97a7-43a1-8150-49695c81d290)

Remove default security list from Web_subnet.

![image](https://github.com/user-attachments/assets/d94554c6-5be1-4e51-b41c-9179de058432)

Finally the Web Subnet has its on Web Routetable and Web SecurityList.

![image](https://github.com/user-attachments/assets/b31216f9-e81f-4644-8546-b1fc43b513a1)


# 55_7: Create Load Balancer

1. Navigate to Networking > Load Balancer

![image](https://github.com/user-attachments/assets/d9eadd3d-e36f-4981-9c86-8d21d4e1d9f1)

Create it.

![image](https://github.com/user-attachments/assets/11d7d237-0aff-4583-97c1-3693b7d265a2)


2. Creating a Load Balancer

A. Add Details

![image](https://github.com/user-attachments/assets/4262a60f-d386-4499-b880-4a7500eff20d)
![image](https://github.com/user-attachments/assets/0f9a1830-022a-460d-9b57-919f186c229a)
![image](https://github.com/user-attachments/assets/5078419c-2663-4417-b791-3fa819d4968c)

B. Choose Backends

![image](https://github.com/user-attachments/assets/9a5e44b2-a068-4656-af6d-d11964a9dd6e)
![image](https://github.com/user-attachments/assets/061f9d2f-c676-4964-8d01-42191eecf3d6)
![image](https://github.com/user-attachments/assets/9a6471fe-53e2-4b9b-ba02-b97d8a51c63d)
![image](https://github.com/user-attachments/assets/f260f776-7d73-48e8-8c98-8c009640c259)
![image](https://github.com/user-attachments/assets/40efc08a-750e-4068-a754-57c800db1b89)


C. Configure Listener

![image](https://github.com/user-attachments/assets/9cda1fca-0f88-4af0-929a-527217b84e7e)

D. Manage Logging

![image](https://github.com/user-attachments/assets/a8f81194-056d-435c-b61e-70b87e87bc6a)
![image](https://github.com/user-attachments/assets/edd0e762-d826-4029-9f9c-1cbc8b997f2e)
![image](https://github.com/user-attachments/assets/972d7786-8fed-44c7-8803-bc4d30a246e9)

E. Review and Create

![image](https://github.com/user-attachments/assets/2cbcceff-71f1-4510-b727-87b0333fe7de)
![image](https://github.com/user-attachments/assets/f5196b90-4939-4a87-9b1e-7723432bca8a)

Load Balancer is created but with Overall health critical. 

![image](https://github.com/user-attachments/assets/ee189e29-628f-4f1a-8067-fe09a39e1fb4)

# 55_8: Resolving health issues of Load Balancer

In a 3-tier architecture, the Web Layer is the top layer, followed by the Application Layer, and the Database Layer at the bottom.

Traffic Flow Explanation:

## Ingress to Web Layer:

The end user accesses the application via a web browser, sending requests to the Web Layer.
To allow this traffic, an ingress rule should be configured on the Web Layer’s security list or security group, allowing HTTP (port 80) traffic from anywhere (0.0.0.0/0).

![image](https://github.com/user-attachments/assets/e1047dc1-76b1-41af-98eb-d4ad2906ad37)


## Egress from Web Layer to Application Layer:

The Web Layer forwards requests to the Application Layer, which resides in a private subnet.
To ensure security, an egress rule on the Web Layer should only allow traffic to the Application Layer subnet (10.0.1.0/24) on the necessary ports (e.g., port 8080 for web applications or other relevant application ports).

![image](https://github.com/user-attachments/assets/cad50950-4497-480e-ab76-0e18f2902068)

No rule is found here, hence we need to create Egress rule for Web Subnet to go to application server. 

![image](https://github.com/user-attachments/assets/9216b676-3afd-4a99-9a85-3c6dadc64264)
![image](https://github.com/user-attachments/assets/daf9dfc8-7d21-480c-b23c-1578ab8cd27b)











