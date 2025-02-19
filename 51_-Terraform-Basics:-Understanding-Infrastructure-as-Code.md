# 51_1: Introduction

## Infrastructure as a Code (IaaC): 

Infrastructure as Code (IaaC) is a modern provisioning and management way of computing infrastructure by which machine-readable scripts are utilized in lieu of physical hardware setup or interactive consoles. It offers several benefits like consistency, reproducibility, version control, and automation, thus positioning itself as one of the prominent DevOps and cloud computing paradigms.

## Terraform:

Terraform is an open-source Infrastructure as Code (IaC) tool that allows users to define and provision infrastructure using a declarative configuration language. It enables automation, scalability, and repeatability in cloud infrastructure deployment.

With Terraform, you can manage resources across multiple cloud providers, including Oracle Cloud Infrastructure (OCI), AWS, Azure, and Google Cloud.

# 51_2: Why Use Terraform?

✅ Infrastructure as Code (IaC): Define infrastructure in code, making it repeatable and version-controlled.

✅ Multi-Cloud Support: Manage resources across multiple cloud providers.

✅ Declarative Syntax: Specify what you want instead of how to create it.

✅ State Management: Terraform maintains the state of infrastructure for tracking changes.

✅ Automated Provisioning: Reduces manual work and eliminates configuration drift.

# 51_3: Installing Terraform
 
 Step 1: Download Terraform
 Terraform can be installed on Windows, Linux, or macOS. Download the latest version from the official Terraform [official website](https://www.terraform.io/downloads.html)

 Step 2: Install Terraform
 
 Windows: Extract the downloaded .zip file and add the path to the system environment variables.

 Linux/macOS: Run the following command:

```
sudo unzip terraform_<version>_linux_amd64.zip -d /usr/local/bin/terraform --version
```
This verifies that Terraform is installed correctly.

# 51_4: Understanding Terraform Workflow

Terraform follows a three-step process:

1️⃣ Write → Define infrastructure in a Terraform configuration file (.tf).

2️⃣ Plan → Preview the changes before applying them.

3️⃣ Apply → Execute the plan to provision infrastructure.

Basic Terraform Workflow

terraform init      # Initialize Terraform  

terraform plan      # Preview the changes  

terraform apply     # Create or update infrastructure 
 
terraform destroy   # Delete infrastructure  

# 51_5 : Writing a Basic Terraform Configuration
 
A Terraform configuration consists of three key elements:

Providers → Define cloud providers (OCI, AWS, Azure, etc.).

Resources → Define cloud resources (Compute, Networking, Storage).

Variables & Outputs → Store reusable values and return outputs.

# 51_6: