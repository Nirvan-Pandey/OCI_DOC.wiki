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




