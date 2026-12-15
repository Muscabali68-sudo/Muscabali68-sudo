# 👋 Hi, I'm Muscab

**DevOps Engineer | AWS • Terraform • Docker • GitHub Actions • Linux • Bash**

*Building, automating and securing cloud infrastructure on AWS*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/muscab-a-ahmed/)

---

## 🙋 About Me

I'm a **DevOps Engineer** based in Örebro, Sweden, focused on AWS, Infrastructure as Code and CI/CD.
I build systems where **security, automation and clear documentation** are part of the design from day one.

- defining cloud infrastructure as code that anyone on the team can rebuild
- pipelines with no long-lived credentials
- small, hardened container images that are scanned before they ship

---

## 🔧 Tech Stack

![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![CI/CD](https://img.shields.io/badge/CI%2FCD-111111?style=for-the-badge)
![OIDC](https://img.shields.io/badge/OIDC-4B5563?style=for-the-badge)

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![ECS Fargate](https://img.shields.io/badge/ECS%20Fargate-FF9900?style=for-the-badge)
![ECR](https://img.shields.io/badge/ECR-E7157B?style=for-the-badge)
![Trivy](https://img.shields.io/badge/Trivy-1904DA?style=for-the-badge&logo=aquasecurity&logoColor=white)

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge)
![VPC](https://img.shields.io/badge/VPC-232F3E?style=for-the-badge)
![IAM](https://img.shields.io/badge/IAM-DD344C?style=for-the-badge)
![EC2](https://img.shields.io/badge/EC2-FF9900?style=for-the-badge)
![ALB](https://img.shields.io/badge/ALB-8C4FFF?style=for-the-badge)
![Route 53](https://img.shields.io/badge/Route%2053-8C4FFF?style=for-the-badge)
![S3](https://img.shields.io/badge/S3-569A31?style=for-the-badge)
![EFS](https://img.shields.io/badge/EFS-569A31?style=for-the-badge)
![CloudWatch](https://img.shields.io/badge/CloudWatch-E7157B?style=for-the-badge)

![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

---

## ⚡ Newest Project

[![Most recent project](https://img.shields.io/badge/Most%20recent%20project-Click%20here-6E40C9?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Muscabali68-sudo/MonitoringStack-Gatus)

---

## 🚀 Featured Projects

### 🔧 [MonitoringStack-Gatus - Production-Style Monitoring on AWS ECS Fargate](https://github.com/Muscabali68-sudo/MonitoringStack-Gatus)

Container platform running Gatus on **ECS Fargate**, defined entirely in **Terraform** and delivered through **GitHub Actions**. VPC across two availability zones, ALB with TLS via ACM, DNS in Route 53, EFS for persistent storage and security groups chained ALB → ECS → EFS. Three pipelines (build and push, deploy, destroy) authenticate to AWS with **OIDC**, and images are distroless, non-root and scanned with **Trivy**.

**Tech:** AWS • ECS Fargate • Terraform • GitHub Actions • OIDC • Docker • ECR • ALB • ACM • Route 53 • EFS • CloudWatch • Trivy

### 🌐 [ALB Multi-AZ - Highly Available Web Tier on AWS](https://github.com/Muscabali68-sudo/ALB-Multi-AZ)

Highly available web architecture with an **Application Load Balancer** across two availability zones. EC2 instances sit in private subnets with no public IPs, a NAT Gateway handles outbound traffic only, and public and private tiers are isolated with least-privilege security groups. Fault tolerance verified by stopping instances per AZ and checking target group health.

**Tech:** AWS • ALB • EC2 • VPC • NAT Gateway • Security Groups • Multi-AZ

### 🔒 [AWS VPC Networking - Public/Private Network Design](https://github.com/Muscabali68-sudo/AWS_VPC_Networking)

Custom VPC with public and private subnets, Internet Gateway, **NAT Gateway**, separate route tables and a **bastion host**. The private instance only accepts traffic from the bastion, never directly from the internet. Traffic flow validated over SSH from inside the instances.

**Tech:** AWS • VPC • EC2 • NAT Gateway • Route Tables • Bastion Host • Security Groups

---

## 📫 Currently

- Open to DevOps, Platform and Cloud Engineer roles in Sweden
- Swedish and English
