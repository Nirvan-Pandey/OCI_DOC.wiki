# 29_1: Overview of Telnet

Telnet is a network protocol used to establish a remote connection to a device or server over TCP. It allows users to test port reachability and troubleshoot network connectivity issues by verifying if a specific port on a target server is open and reachable. However, since Telnet transmits data in plain text and lacks encryption, it is typically used for troubleshooting purposes in controlled environments and is not recommended for production systems.

# 29_2: Introduction

In this lab, we will use Telnet to verify the port reachability between two compute instances in the same subnet in Oracle Cloud Infrastructure (OCI). The goal is to confirm whether the required port on one instance is open and accessible from the other instance. If the Telnet connection fails, we will identify and resolve the issue. 
By the end of this lab, you will:

* Understand how to use Telnet to test port reachability between OCI instances.
* Learn how to troubleshoot connectivity issues by modifying security configurations such as VCN Security Rules, NSGs, and firewall settings.
* Successfully verify port reachability in a controlled OCI environment.