# 49_1: Introduction

In Oracle Cloud Infrastructure (OCI), instances in a private subnet do not have direct internet access. However, certain use cases require these instances to access the internet for software updates, patches, and API calls without being publicly accessible. To achieve this, we use a NAT Gateway (Network Address Translation Gateway).

A NAT Gateway allows outbound internet access for instances in a private subnet, while blocking any inbound connections. This ensures security while enabling essential network functions.

# 49_2:  Use Case

* Private compute instances need internet access for OS updates, software downloads, and API calls.

* Security mandates that instances do not have public IP addresses.

* A one-way connectivity setup where private instances can reach the internet, but the internet cannot reach them.

# 49_3: Steps to Set Up a NAT Gateway

## Step1: Create a NAT Gateway

1: Ping google.com(Unsucccessful)

![image](https://github.com/user-attachments/assets/e570d03e-3ce3-404d-aed9-64ac6e5dfce1)

2: Navigate to Networking > Virtual Cloud Networks (VCNs)

![image](https://github.com/user-attachments/assets/58abe74c-8122-434c-8cd1-303acb745c06)

3. Click on NAT Gateways. Click Create NAT Gateway, provide a name, and associate it with your VCN.

![image](https://github.com/user-attachments/assets/8191f4c1-2977-453d-b0ee-87c825cb95e0)
![image](https://github.com/user-attachments/assets/2fb6831e-b379-4ae8-8a25-aeed2406d030)

4. NAT Gateway is created, and automatically a public IP has been assigned.
![image](https://github.com/user-attachments/assets/d453a3a3-d859-42ab-9a3f-c9492c047377)

## Step2: Update the Route Table

1. Go to Networking > Virtual Cloud Networks (VCNs)> Private Subnet VCN
2. Go to the Private-Subnet in the Spoke VCN 

![image](https://github.com/user-attachments/assets/36c516b7-142a-49c5-ae76-e2ced2e22593)

3. Click on Route Tables.

![image](https://github.com/user-attachments/assets/73e92ef9-4a96-4694-a945-6e57c696c9bd)

4. Add the Route Table.

![image](https://github.com/user-attachments/assets/6f7ee69b-52f1-4635-be0a-2d707d1e811d)

5. Choose the gateway and take IP of the google.com

![image](https://github.com/user-attachments/assets/b2f5ac08-94c6-4c8c-8759-a9843b51b85d)

![image](https://github.com/user-attachments/assets/53270261-7db2-499b-95b4-76804004c087)

![image](https://github.com/user-attachments/assets/79a546f9-5268-42ba-9917-51910f02412a)

## Step3: Verify Connectivity

Ping is successful.

![image](https://github.com/user-attachments/assets/66cc9bf5-b7eb-46dd-9ab4-47f6e5f6bba0)

# 49_4: . Conclusion

By setting up a NAT Gateway, private instances can securely access the internet without exposing them to inbound traffic. This is ideal for scenarios requiring software updates, license verifications, or API calls while maintaining a secure private network.

Key Takeaways:

✔ One-way internet access for private instances.

✔ No need for a public IP on the private instance.

✔ More secure than using an Internet Gateway.

✔ Route table must be updated for traffic to flow through the NAT Gateway.

This setup ensures secure, controlled, and efficient internet access for your OCI private instances



