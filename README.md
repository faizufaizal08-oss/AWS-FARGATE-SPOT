## 🚀 Strapi Deployment on AWS ECS Fargate Spot using Terraform

## 📌 Project Overview

This project demonstrates how to deploy a Dockerized Strapi application on AWS ECS using Fargate Spot, fully provisioned with Terraform.

The deployment uses:
Amazon ECS
Fargate Spot (cost-optimized compute)
Amazon ECR
IAM Roles
Default VPC Networking
Infrastructure as Code (Terraform)

## 🏗 Architecture

1 Strapi application is containerized using Docker.
2 Docker image is pushed to Amazon ECR.
3 Terraform provisions:
    ECS Cluster
    Task Definition
    ECS Service (Fargate Spot)
    Security Group
4 ECS pulls image from ECR and runs the container.

## ⚙️ Technologies Used

Docker
AWS ECS
AWS Fargate Spot
Amazon ECR
Terraform
IAM
GitHub

## 📂 Project Structure
.
├── terraform/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── terraform.tfvars (not committed)
│
├── Dockerfile
├── .gitignore
└── README.md

## 🚀 Deployment Steps

1️⃣ Build Docker Image
docker build -t strapi-app .

2️⃣ Tag Image for ECR
docker tag strapi-app:latest \
<account-id>.dkr.ecr.us-east-1.amazonaws.com/strapi-app:latest

3️⃣ Push Image to ECR
docker push \
<account-id>.dkr.ecr.us-east-1.amazonaws.com/strapi-app:latest

4️⃣ Deploy Infrastructure using Terraform
Inside terraform folder:
terraform init
terraform apply \
-var="image_url=<account-id>.dkr.ecr.us-east-1.amazonaws.com/strapi-app:latest"

## 🔐 IAM Configuration
The ECS task uses a custom IAM role:
ecs_fargate_taskRole
Required:
Trust relationship:
ecs-tasks.amazonaws.com
Policy:
AmazonECSTaskExecutionRolePolicy

## 💰 Why Fargate Spot?
Fargate Spot provides:
Up to 70% cost savings
Fully managed serverless containers
No EC2 instance management
Pay only for running tasks

## 🎯 Key Learnings
Debugging ECS task failures (Exit Code 255)
Fixing IAM assume role issues
Handling Docker image pull errors
Configuring environment variables for Strapi
Using capacity provider strategy for FARGATE_SPOT
Deploying infrastructure with Terraform

## 🧠 Production Improvements (Future Scope)
Add Application Load Balancer (ALB)
Add RDS PostgreSQL
Enable Auto Scaling
Add CloudWatch logging & metrics
Implement CI/CD using GitHub Actions
Store secrets in AWS Secrets Manager

