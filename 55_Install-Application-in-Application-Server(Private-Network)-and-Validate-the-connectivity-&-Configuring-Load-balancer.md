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