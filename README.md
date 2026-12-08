# AWS CloudFormation – Infrastructure as Code

## Project Overview

This repository documents my hands-on journey learning AWS CloudFormation and implementing Infrastructure as Code (IaC).

It contains practical YAML templates, infrastructure exercises, deployment documentation, and evidence from AWS projects built using the AWS CLI.

## Learning Objectives

- Understand Infrastructure as Code principles.
- Write and manage AWS CloudFormation YAML templates.
- Provision and manage AWS resources using the AWS CLI.
- Build cloud networking and compute infrastructure.
- Practise version control using Git and GitHub.
- Develop secure, reusable, and scalable infrastructure.

## Projects and Practical Exercises

| Project | Description | Status |
|---|---|---|
| VPC Networking | VPC, public and private subnets, internet gateway, and routing | Practical deployment exercises |
| EC2 and Load Balancing | EC2 instances, Application Load Balancer, and target groups | CloudFormation exercises |
| Auto Scaling and ALB | Launch templates, Auto Scaling Groups, load balancing, and health checks | Deployed and tested; stack subsequently deleted after evidence collection |
| S3 Storage | S3 bucket creation and static website hosting | Templates validated |
| RDS Database | MySQL database provisioning template | Template validated; deployment not claimed |
| IAM | IAM roles and policies | Template validated |

### Auto Scaling and Load Balancer Deployment

The `asg-alb-stack` project was successfully deployed and tested in AWS.

The practical tests included:

- Successful CloudFormation stack creation.
- Two EC2 instances registered as healthy targets.
- HTTP response of `200 OK` through the Application Load Balancer.
- Auto Scaling Group configuration with minimum, desired, and maximum capacity settings.
- CPU-based target tracking policy configuration.

The stack was deleted after testing to avoid unnecessary ongoing AWS costs. See the [deployment report](documentation/asg-alb-deployment.md) and supporting evidence in `documentation/evidence/`.

Actual scale-out and scale-in events were not tested.

## Template Validation

All nine YAML templates under `templates/` passed AWS CloudFormation template validation on 8 December 2026.

Template validation confirms that CloudFormation can parse the templates. It does not guarantee successful deployment or production readiness.

## Repository Structure

```text
CloudFormation/
├── documentation/
│   ├── evidence/
│   │   ├── auto-scaling-group.json
│   │   ├── stack-status.txt
│   │   └── target-health.json
│   └── asg-alb-deployment.md
├── examples/
│   └── needs-review/
│       ├── README.md
│       └── s3-bucket.yaml
├── templates/
│   ├── compute/
│   ├── database/
│   ├── fundamentals/
│   ├── networking/
│   ├── security/
│   └── storage/
├── .gitignore
└── README.md
```

## Technologies and Tools

- Amazon Web Services (AWS)
- AWS CloudFormation
- AWS CLI
- YAML
- Linux
- Visual Studio Code
- Git and GitHub

## Author

**Charles Mukasa Luyinda**

Aspiring Cloud, AI and DevOps Engineer

GitHub: [cmluyinda](https://github.com/cmluyinda)