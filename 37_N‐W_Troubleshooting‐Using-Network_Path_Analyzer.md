# Network Path Analyzer in Oracle Cloud Infrastructure (OCI)

# 37_1: Introduction

The Network Path Analyzer is a diagnostic tool in Oracle Cloud Infrastructure (OCI) that simplifies the process of analyzing and troubleshooting network connectivity. This tool allows users to test the reachability between two instances or resources within their OCI network environment on specific ports. Unlike traditional methods where such testing is performed manually using Linux utilities like ping, telnet, or curl, OCI's Network Path Analyzer automates and visually represents the results, making it easier to identify connectivity issues.

This document explains how to use the Network Path Analyzer to test connectivity between two compute instances on port 80 (HTTP) and includes step-by-step instructions with screenshots.

# 37_2: Overview of Network Path Analyzer

The Network Path Analyzer:

* Verifies network reachability between two resources, such as compute instances, subnets, or load balancers.
* Simulates network traffic to determine if firewalls, security lists, or route tables are blocking communication.
* Provides detailed results, including hop-by-hop network path analysis and error detection.

# 37_3: Use Case

Scenario

We have two compute instances in OCI:

Instance A (Application_Server)
Instance B (User_Sysytem)

![image](https://github.com/user-attachments/assets/820cac22-6674-4186-9b00-fd3148d88826)


We will use the Network Path Analyzer to:

Test the reachability from Instance B (User Server) to Instance A (Application Server).

Please note that traffic on port 80 (HTTP) is allowed between the two instances Ingress rules.

This will help ensure that network configurations like route tables, security lists, and firewalls are set up correctly.

# 37_4: Steps to Use Network Path Analyzer

## 37_4_1: Accessing Network Path Analyzer

* Navigate to Networking > Network Command Center > Network Path Analyzer.

![image](https://github.com/user-attachments/assets/985babc2-e82b-42d2-a71c-fc6b1c918c94)

* Alternatively you can choose instance and in more actions choose create a source in path analysis . For example, here User_System is the source and we  

are trying to reach Application_Server(destination server) at port 80.

![image](https://github.com/user-attachments/assets/10aa7b47-bdee-46d5-8fb5-ebd44b7bac43)

## 37_4_2: Policy Creation

* OCI is stating that 'You are missing some policies that Network Path Analyzer requires in order to run path tests.'

![image](https://github.com/user-attachments/assets/63aee859-8b2c-4d61-be5c-8661f82434a8)

* Click on Setup Network Path Analyzer policies

OCI gives the list of the policies needed to run the path analyzer test. We will set up the network path analyzer policies.

![image](https://github.com/user-attachments/assets/5341d786-66ed-4fa8-be34-e5a53008ee90)

Policies are created.

![image](https://github.com/user-attachments/assets/86525072-ca27-4539-ad96-8e5f911f7510)

![image](https://github.com/user-attachments/assets/8bd7e15a-e24c-40eb-90ea-768a40a1f493)

## 37_4_3: Setting Up the Test1

* Specify the name, compartment and protocol(TCP)

![image](https://github.com/user-attachments/assets/0fd2bc74-f2aa-48a9-8174-de21bf6d4f5f)

* Specify Source and Destination:

 For the Source, select Instance User_System, private ip

![image](https://github.com/user-attachments/assets/e61eb2ec-d121-4819-8029-87cdb1dc2d6e)

 For the Destination, select Instance Application_Server, private ip and port 80

![image](https://github.com/user-attachments/assets/03699945-7bb8-4503-be5b-056a5001c7df)

![image](https://github.com/user-attachments/assets/aefd53d6-4d95-4e9a-afe7-e9f52857c8c5)

 Set the port to 80 (HTTP).

![image](https://github.com/user-attachments/assets/0658ab81-71c1-4dd1-8d43-ceb274df38df)

* Run the Analysis:

![image](https://github.com/user-attachments/assets/cd255b49-e672-4fa3-923f-bddccc4976ee)

![image](https://github.com/user-attachments/assets/dfb6d6e7-445f-40d8-b17d-4373c6e11ed8)

## 37_4_4: Analyzing the Results1

After running the test, the Network Path Analyzer will display the results, including:

![image](https://github.com/user-attachments/assets/c4f97e7f-9095-432b-8b08-6884971842d9)

Forward Path (User to Application)

![image](https://github.com/user-attachments/assets/be7a00c7-9403-4e2d-a9e7-8df1c08624c5)

![image](https://github.com/user-attachments/assets/7e027690-bb0d-49e2-a823-dc73e821ba24)

Return Path (Application to User)

![image](https://github.com/user-attachments/assets/6378e4e1-86f2-424c-aedb-5443bd103bf1)

![image](https://github.com/user-attachments/assets/f9974667-e9ec-4683-847d-5bcdc639d508)

## 37_4_5: Setting up the Test2 

We will disable the port 80 in ingress and will see.

![image](https://github.com/user-attachments/assets/4a203c36-3dcb-4041-b40b-d4e6a49d68a6)

Rule Removed.

![image](https://github.com/user-attachments/assets/7aae95e9-01af-429c-a44b-63702fa5c494)

Run the test.

## 37_4_6: Analyzing the Results2

It did not found the return path, so it failed.

![image](https://github.com/user-attachments/assets/f5f4376d-c391-44df-b0c6-4566577d0d50)


# 37_5: Benefits of Network Path Analyzer

* Simplified Troubleshooting: Eliminates the need for manual network diagnostics using Linux tools.

* Real-Time Visualization: Provides a graphical representation of the network path, making it easier to pinpoint issues.

* Enhanced Accuracy: Identifies issues caused by incorrect security lists, route tables, or NAT configurations.

# 37_6: Best Practices

* Use Specific Ports: Always specify the port you need to test (e.g., 80 for HTTP or 443 for HTTPS) to ensure precise diagnostics.

* Review Security Configurations: Verify that security rules and access control lists (ACLs) allow the required traffic.

* Document Results: Use screenshots and logs from the tool to document findings and share with your team for resolution or audits.

# 37_7: Conclusion

The Network Path Analyzer in OCI is a valuable tool for testing and troubleshooting connectivity between resources. By automating the process and providing visual insights, it simplifies network diagnostics and ensures faster resolution of issues. In this example, we successfully tested HTTP connectivity between two instances, demonstrating how the tool can be used for similar scenarios in real-world environments.