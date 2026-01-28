# Terraform AWS Multi-Environment DevOps Project

🚀 Project Overview
-  A production inspired DevOps project that demonstrates how to build, manage and scale AWS infrastructure using Terraform while maintaining strict separation between development,     staging, and production environments.

  This repository focuses on solving common infrastructure problems such as environment drift, manual provisioning errors, and unsafe state management.


🎯 Problem Statement

Modern cloud teams often struggle with:
- Manual AWS resource creation through the console
- Inconsistent configurations across environments
- Difficult rollbacks and poor change visibility
- Terraform state conflicts in team environments
- Infrastructure that does not scale or tolerate failures

✅ Solution Overview
- This repository provides:
  - Fully automated AWS infrastructure provisioning using Terraform
  - Isolated dev / stage / prod environments
  - Reusable Terraform modules
  - Centralized, locked Terraform state
  - Scalable and highly available architecture

- All infrastructure changes are:
  - Version-controlled
  - Reproducible
  - Reviewable
 
    
📌 What this project does
  1) Provisions AWS infrastructure using Terraform
  2) Supports multiple environments (dev / stage / prod)
  3) Uses Terraform modules for reusability
  4) Stores Terraform state remotely in S3 with DynamoDB state locking
  5) Deploys a scalable web architecture using:
     - VPC
     - Public subnets
     - Application Load Balancer (ALB)
     - EC2 Auto Scaling Group

   
🏗️ Architecture

Each environment contains:
  - Dedicated VPC
  - Multiple public subnets (multi-AZ)
  - Internet Gateway
  - Application Load Balancer
  - Auto Scaling Group of EC2 instances
    
Terraform state is managed using:
 - Amazon S3 (remote state)
 - Amazon DynamoDB (state locking)


🔧 Technologies Used

  - Terraform
  - AWS (VPC, EC2, ALB, ASG, S3, DynamoDB)
  - AWS CLI
  - Git

🔐 Terraform State Management
  - To prevent state corruption and enable team collaboration:
      - Terraform state is stored remotely in S3
      - DynamoDB is used for state locking
      - Each environment has a separate state file

🚀 Getting Started
Prerequisites
 - Terraform >= 1.3
 - AWS CLI configured
 - AWS account with appropriate permissions
 - Configure AWS Credentials: aws configure

   
⚙️ Deploying an Environment

- Example: Deploy dev environment

    cd environments/dev
    terraform init
    terraform plan
    terraform apply

  Repeat the same process for stage and prod environment

🔄 Environment Strategy
  - Dev: for development and testing
  - stage: for pre-production
  - prod: for live workloads

🔒 Security Considerations
- IAM roles instead of static credentials
- Encrypted Terraform state
- Least-privilege access model
- Environment isolation


🧪 Best Practices Followed
- Infrastructure as Code (IaC)
- Modular Terraform design
- Remote state & locking
- Environment parity
- Scalable architecture

🛣️ Future Enhancements
- Private subnets & NAT Gateways
- CI/CD with GitHub Actions
- Blue/Green deployments
- Migration to EKS
- Monitoring & alerting


👤 Author
- Vishwa Patel
 - DevOps / Cloud Engineer
