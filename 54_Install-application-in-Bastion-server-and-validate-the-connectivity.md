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
<body>
<h1>Welcome to the Bastion Server!</h1>
</body>
</html>
```
Save and exit the file.

9. Verify the content of the index.html file:
```
cat index.html
```
54_3: Validation

Check if the Apache server is running and accessible:

curl http://localhost

This should return the content of index.html.

Retrieve the public IP of the Bastion server:

curl ifconfig.me

Access the application from a web browser:
Open a browser and navigate to:

http://<public-ip>

You should see the message: "Welcome to the Bastion Server!"

54_5: Conclusion

This lab successfully installed the HTTPD application on a Bastion server, configured a basic web page, and validated its accessibility over the public internet.