# Configure Bidirectional Traffic Connectivity Between Instances in Private and Public Networks

39_1: Overview

This document provides detailed steps to set up bidirectional traffic connectivity between instances located in a public subnet (with internet access) and instances located in a private subnet within a Virtual Cloud Network (VCN). The architecture diagram and configuration instructions are provided below.

**VCN (NP_Test_VCN):**

CIDR Block: 10.0.0.0/16

Components:

**Jump Server (Public Subnet)**

Public Subnet CIDR: 10.0.0.0/24

Public IP: 150.136.240.28

Private IP: 10.0.0.168

Purpose: Acts as a bastion host for accessing private instances.

**Application Server (Private Subnet)**

Private Subnet CIDR: 10.0.1.0/24

Private IP: 10.0.1.106

Purpose: Application server located in a private subnet without public internet access.

**Connectivity:**

Bidirectional traffic is allowed between the Jump Server and the Application Server.

![image](https://github.com/user-attachments/assets/d382ae12-d9bd-4007-a8e4-1f0615c88454)

# 39_2: Step-by-Step Configuration

## Step1: Instances overview

![image](https://github.com/user-attachments/assets/b21e9b6c-233e-472b-8573-6d2ff280a990)

![image](https://github.com/user-attachments/assets/ea0fe9e6-c8c0-4e5d-a4bf-709bfec6a47f)

## Step2: Configure Security Lists






