# Network Troubleshooting: Unable to Ping Server but Telnet is Working

When troubleshooting network issues where you can connect to a server using Telnet but cannot ping it, it indicates specific network configurations or restrictions. Here’s a systematic guide to analyze and resolve the problem:

# 30_1: Ping vs Telnet

* Ping uses the ICMP (Internet Control Message Protocol) to test network connectivity. A failed ping suggests ICMP packets are being blocked.

* Telnet works on the TCP protocol for connecting to specific ports. A successful Telnet connection indicates the TCP port is open and the service is reachable.

For details, please refer to https://github.com/Nirvan-Pandey/OCI_DOC/wiki/28_Telnet_VS_Ping

# 30_2:  Possible Causes

* ICMP Blocked: Network devices (firewalls, routers) might block ICMP packets.

* Host Configuration: The server’s operating system might be configured to drop ICMP requests.

* Network Path Issues: ICMP packets might be dropped at intermediate hops due to security policies.

* Telnet Allowed: The TCP port for the Telnet connection is open, which indicates that application traffic is permitted.

# 30_3: Steps to Troubleshoot

## 30_3_A: Verify Connectivity Using Telnet.
```
telnet <server_ip> <port>
```
Telnet Connection is working.

![image](https://github.com/user-attachments/assets/88d77140-6f20-4bb0-8917-d430b1878fbe)

## 30_3_B: Test Ping.

```
ping <server_ip>
```
Both instances are not able to ping each other.

![image](https://github.com/user-attachments/assets/d21d79c1-429d-4fcb-856e-09537032afb7)

## 30_3_B: Check for ICMP Blocking

Ingress Rule

![image](https://github.com/user-attachments/assets/b3c96b73-46a3-47c8-b5db-c4ca82f28219)

There is no rule defined for ping(ICMP) to reach to each other.

Egress Rule

![image](https://github.com/user-attachments/assets/83cc42b7-e000-49d4-975f-12fc5190e8a7)

## 30_3_C: Create ICMP rule in Ingress Rule

* Navigate Menu-->Networking-->Click on vcn-->Copy IPV4(series) of the public subnet

![image](https://github.com/user-attachments/assets/7663f11f-62ca-4a69-853b-5df598b01da0)

* Allow this copied public subnet by adding Ingress rule under Security list.

Networking-->Virtual Cloud Networks-->VCN-->Security List Details-->Ingress Rule-->Add

![image](https://github.com/user-attachments/assets/5de7ca3b-7a12-4b89-a97b-fd12f0b0f6df)

Choose Source Type- CIDR, Source CIDR-- Copied public ip series IP Protocol --ICMP

![image](https://github.com/user-attachments/assets/bab9a4e2-ecb1-415b-9824-0bb7617c62f9)

![image](https://github.com/user-attachments/assets/19b1dc7c-e996-4622-b28f-68504ad5b8f0)

* Ping got successful, hence the servers are able to reach one another, within the subnet.

![image](https://github.com/user-attachments/assets/6e9ee287-c518-47b8-8483-c721951a9162)










