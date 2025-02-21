# 54_1: Overview

The purpose of this lab is to install an application on the Bastion server (public subnet) and validate its connectivity. This document outlines the steps required to complete the installation and verification process.


# 54_2: Installation Steps

1. Login to Bastion Server
![image](https://github.com/user-attachments/assets/e94ed6df-2726-4921-8506-71904f876d79)

2. Switch to root user:

```
sudo su - root
```
![image](https://github.com/user-attachments/assets/d6c4f7c5-60ef-48d4-939b-ac3a3a537f45)

3. Install the HTTPD package:

```
yum install httpd -y
```
![image](https://github.com/user-attachments/assets/fa9a362d-9401-4742-a70b-60ba29c75a44)
![image](https://github.com/user-attachments/assets/3568a2ad-6cca-4da0-a2c5-3aadd9d7b33f)

4. Start the HTTPD service and check its status:
```
systemctl start httpd
```
```
systemctl status httpd
```

![image](https://github.com/user-attachments/assets/a0cec51a-b042-4988-82c0-fbbee97b832c)

5. Verify that the service is listening on port 80:
```
netstat -plan | grep -i 80
```
![image](https://github.com/user-attachments/assets/a0bdb57c-d256-4ad0-855c-5a5733d4733a)

6. Navigate to the web directory:
```
cd /var/www/html/
```
7. List files in the directory to confirm location:
```
ls -lrth
```
![image](https://github.com/user-attachments/assets/4bf05e43-e957-4744-9287-21b92f5786f2)

8. Create and edit an index.html file:

```
vi index.html
```
Add the following content inside the file:
```
<html>
<head>
    <title>Bastion Server</title>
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
    <h1>Welcome to the Bastion Server!</h1>
    <p><strong>VCN:</strong> Hub_VCN_Public_Subnet</p>
    <p><strong>Private IP:</strong> 172.0.0.246</p>
    <p>Server is up and running. Enjoy secure access!</p>
</body>
</html>
```

Save and exit the file.

![image](https://github.com/user-attachments/assets/de2cd125-530c-47a4-9e9b-040176c31258)
![image](https://github.com/user-attachments/assets/040f1899-c58d-495b-8b1c-0c189b650e34)

9. Verify the content of the index.html file:
```
cat index.html
```
![image](https://github.com/user-attachments/assets/12ddd31c-8d55-43c8-8eac-d6d83cd66539)

# 54_3: Validation

1. Check the public IP of the Bastion Server1.

![image](https://github.com/user-attachments/assets/7b1b464b-e000-414b-9be3-ba348072c34d)

2. Access the application from a web browser:

Open a browser and navigate to:

http:129.159.118.103

![image](https://github.com/user-attachments/assets/6daeb00f-474d-4840-aca1-97dc1c4b2ce3)

Bastion server's web page is not loading, let's troubleshoot the issue step by step.

# 54_4: Troubleshooting

1. Go to Hub VCN of the Bastion server1.

![image](https://github.com/user-attachments/assets/f4347c4d-954d-4d66-bc47-1687274828ab)
![image](https://github.com/user-attachments/assets/48da7cd8-db31-404b-844d-e183d36df72e)

2. Navigate to Hub VCN subnet

![image](https://github.com/user-attachments/assets/afd7aa00-38c5-4e4e-859f-1c9e206fc271)

3. Verify Security List Rules

![image](https://github.com/user-attachments/assets/251721e5-ac38-42f1-ae40-478bba762b21)
![image](https://github.com/user-attachments/assets/180fd3aa-0d72-4677-beda-86bc82c3081a)

4. HTTP works on port 80 and there is no rule defined in ingress rule. 

![image](https://github.com/user-attachments/assets/ba5d535b-35ca-4d9e-953d-447d5605157a)
![image](https://github.com/user-attachments/assets/fef8f3eb-c437-4e4c-b691-9f3201b166c8)
![image](https://github.com/user-attachments/assets/3399575f-63e5-48be-9987-6aa10983de7f)

5. Validating the URL again in the browser(Unsuccessful)

![image](https://github.com/user-attachments/assets/0f11bf62-d746-41f5-8d38-5baba33d7578)

6. Checking the status of firewalld.
```
 systemctl status firewalld
```
![image](https://github.com/user-attachments/assets/173e4616-1999-4f3f-9562-1f3d15ea287c)

Its active.

7. Disabling the firewall.

```
systemctl stop firewalld
```
![image](https://github.com/user-attachments/assets/e1062508-8779-4614-ac97-3f63e99ad2ef)

8. Validating in the browser. (Successful)

![image](https://github.com/user-attachments/assets/8c7a1cac-1409-47ce-8955-60cd26603f36)


# 54_5: Conclusion

This lab successfully installed the HTTPD application on a Bastion server, configured a basic web page, and validated its accessibility over the public internet.