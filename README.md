# 👋 Hi, I'm Muscab

**DevOps Engineer | AWS • Terraform • Docker • GitHub Actions • Linux • Bash**

*Building, automating and securing cloud infrastructure on AWS*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/muscab-a-ahmed/)

---

### About Me

I'm a **DevOps Engineer** based in Örebro, Sweden, focused on AWS, Infrastructure as Code and CI/CD.
I build systems where **security, automation and clear documentation** are part of the design from day one.

What I like working on:

- defining cloud infrastructure as code that anyone on the team can rebuild
- pipelines with no long-lived credentials
- small, hardened container images that are scanned before they ship

---

### Featured Projects

**[MonitoringStack-Gatus - Production-Style Monitoring on AWS](https://github.com/Muscabali68-sudo/MonitoringStack-Gatus)**
Container platform on **ECS Fargate**, built with **Terraform** and delivered through **GitHub Actions**.

- VPC across two availability zones, ALB with TLS (ACM), DNS in Route 53, EFS for persistent storage
- Security groups chained ALB → ECS → EFS
- Terraform modules with split state, S3 remote state with native lockfile locking
- Three pipelines (build and push, deploy, destroy) authenticating to AWS with **OIDC**
- Multi-stage builds into distroless, non-root images, scanned with **Trivy** (build fails on critical)

**[ALB Multi-AZ - Highly Available Web Tier on AWS](https://github.com/Muscabali68-sudo/ALB-Multi-AZ)**
Highly available web architecture with an **Application Load Balancer** across two availability zones.
EC2 instances in private subnets with no public IPs, NAT Gateway for outbound only, isolated public and private tiers with least-privilege security groups. Fault tolerance verified by stopping instances per AZ and checking target group health.

**[AWS VPC Networking - Public/Private Network Design](https://github.com/Muscabali68-sudo/AWS_VPC_Networking)**
Custom VPC with public and private subnets, Internet Gateway, **NAT Gateway**, separate route tables and a **bastion host**. The private instance only accepts traffic from the bastion, never directly from the internet. Traffic flow validated over SSH from inside the instances.

---

### Tech Stack

[![Tech](https://skillicons.dev/icons?i=aws,terraform,docker,githubactions,linux,bash,git,python&theme=dark)](https://skillicons.dev)

**AWS:** ECS Fargate, VPC, ALB, Route 53, EFS, S3, IAM, ECR, CloudWatch, ACM

---

### Currently

- Open to DevOps, Platform and Cloud Engineer roles in Sweden
- Swedish and English
