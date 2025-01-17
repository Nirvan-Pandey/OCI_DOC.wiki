# 24_1: Overview

To restrict access to your instance in Oracle Cloud Infrastructure (OCI) to only your network, replace 0.0.0.0/0 with your public IP address in the security list rules. This ensures that only devices from your specified IP address can access the instance, enhancing security by preventing unauthorized access from other networks.

# 24_2: Go to Whatismyip on google

This will give me my public IP address

```
https://www.whatismyip.com/
```
![image](https://github.com/user-attachments/assets/424f0606-787d-43ca-a412-40e699977c9e)

# 24_3: Edit the Ingress Rule

![image](https://github.com/user-attachments/assets/690d68b6-daaa-44d2-a398-118c3614ecf8)

# 24_4: Input your public IP address.

![image](https://github.com/user-attachments/assets/74c2e2b1-d2cf-4426-84d1-606cc3c085b1)
![image](https://github.com/user-attachments/assets/0ed99aec-ede2-40d1-a8ec-122d8cda401b)

This will allow only my public IP to access the server.


