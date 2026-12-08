# AWS Auto Scaling Group and Application Load Balancer Deployment

## 1. Project Overview

This project demonstrates the deployment of a scalable web application infrastructure on Amazon Web Services (AWS) using AWS CloudFormation.

The infrastructure was provisioned using a YAML template and the AWS CLI. It demonstrates how EC2 instances can be managed through an Auto Scaling Group and accessed through an Application Load Balancer.

**Project details**

| Item | Details |
|---|---|
| Cloud provider | Amazon Web Services (AWS) |
| Infrastructure as Code | AWS CloudFormation |
| Stack name | `asg-alb-stack` |
| Template | `templates/compute/asg.yaml` |
| AWS Region | `eu-north-1` |
| Deployment date | 7 December 2026 |
| Final stack status | Deleted after successful testing |
| Resources created | 21 |

## 2. Architecture Overview

![Martha's Farmhouse Coffee AWS Auto Scaling and Load Balancer Architecture](asg-alb.png)

The deployment included the following infrastructure components:

- A Virtual Private Cloud (VPC).
- Six subnets distributed across two Availability Zones.
- An Internet Gateway and public routing.
- Security groups controlling network access.
- An EC2 Launch Template using Amazon Linux 2023.
- An Auto Scaling Group managing EC2 instances.
- An Application Load Balancer distributing incoming HTTP traffic.
- A Target Group performing instance health checks.
- A CPU-based target tracking scaling policy.

### Network configuration

| Component | Configuration |
|---|---|
| VPC CIDR | `172.16.0.0/16` |
| Availability Zones | `eu-north-1a`, `eu-north-1b` |
| Public subnets | 2 |
| Private subnets | 4 |
| Internet Gateway | Configured |
| Public route | `0.0.0.0/0` |

### Compute configuration

The EC2 instances were launched using a CloudFormation Launch Template with Amazon Linux 2023.

The Auto Scaling Group was configured as follows:

| Setting | Value |
|---|---:|
| Minimum capacity | 1 |
| Desired capacity | 2 |
| Maximum capacity | 3 |
| Running instances during testing | 2 |
| Instance lifecycle | InService |
| Instance health | Healthy |

The two EC2 instances created during testing were:

| Instance ID | Lifecycle | Health |
|---|---|---|
| `i-00547a5432c1bc067` | InService | Healthy |
| `i-0df3367111e57a40e` | InService | Healthy |

## 3. Load Balancer Configuration

An Application Load Balancer was deployed to distribute incoming HTTP traffic to EC2 instances registered with its Target Group.

| Component | Configuration |
|---|---|
| Load Balancer name | `MyAutoScalingALB` |
| Target Group name | `MyWebTargetGroup` |
| Listener protocol | HTTP |
| Listener port | 80 |
| Target port | 80 |
| Registered targets | 2 |
| Target health | Both healthy |

**Application Load Balancer DNS**

`MyAutoScalingALB-471228574.eu-north-1.elb.amazonaws.com`

The EC2 instances served a basic Apache web page containing:

`Hello from AutoScaling Instance`

## 4. Auto Scaling Policy

The Auto Scaling Group was configured with a CPU-based target tracking policy.

| Setting | Value |
|---|---|
| Metric | ASGAverageCPUUtilization |
| Target CPU utilization | 50% |
| Minimum capacity | 1 |
| Desired capacity | 2 |
| Maximum capacity | 3 |

The scaling policy configuration was verified successfully.

**Testing limitation:** Actual scale-out and scale-in events were not triggered or tested during this deployment. The project therefore demonstrates the configuration of Auto Scaling, not a verified scaling event.

## 5. Deployment and Testing Results

The CloudFormation stack was successfully created with all 21 resources reaching `CREATE_COMPLETE`.

The following tests were performed:

| Test | Result |
|---|---|
| CloudFormation stack creation | Successful |
| 21 resource statuses | All CREATE_COMPLETE |
| Auto Scaling configuration | Verified |
| Two EC2 instances | InService and Healthy |
| Target Group health checks | Both healthy |
| ALB HTTP response | 200 OK |
| Web application response | Successful |
| CPU scaling policy | Verified |
| Actual scaling event | Not tested |

### HTTP application test

The Application Load Balancer was tested using `curl`.

The response was:

- HTTP status: `200 OK`
- Web server: Apache 2.4.71 (Amazon Linux)
- Response body: `Hello from AutoScaling Instance`

This confirmed that the Application Load Balancer could successfully forward HTTP requests to healthy EC2 instances.

## 6. Deployment Evidence

Supporting deployment evidence is retained in:

`documentation/evidence/`

The directory contains:

| Evidence file | Description |
|---|---|
| `stack-status.txt` | CloudFormation stack status before cleanup |
| `auto-scaling-group.json` | Auto Scaling Group configuration and instance information |
| `target-health.json` | Target Group health information |

These files preserve important deployment information after the AWS infrastructure was deleted.

## 7. Cleanup Completed

The `asg-alb-stack` CloudFormation stack was successfully deleted after deployment testing and preservation of documentation and evidence.

Post-deletion checks confirmed that the following resources were no longer present:

- EC2 instances tagged to the stack.
- Application Load Balancer `MyAutoScalingALB`.
- The Auto Scaling Group.
- Tagged EBS volumes.
- Tagged network interfaces.

The separate `ec2-stack` was not deleted and remains in `CREATE_COMPLETE` status.

The CloudFormation templates, deployment report, and supporting evidence remain in the Git repository.

## 8. Lessons Learned

1. Availability Zone selection must match the Availability Zones available in the AWS account and region.
2. Explicit Application Load Balancer names must be unique within an AWS region.
3. CloudFormation validation does not guarantee successful deployment.
4. A successful deployment should be followed by resource, target-health, and application-response checks.
5. Configuring Auto Scaling does not prove scaling events have occurred; those require separate testing.
6. CloudFormation makes infrastructure repeatable and easier to manage through Infrastructure as Code.
7. Deleting temporary infrastructure after testing helps avoid unnecessary ongoing AWS charges.

## 9. Conclusion

This project provided practical experience designing, deploying, testing, documenting, and cleaning up AWS infrastructure using CloudFormation.

It demonstrated the integration of VPC networking, EC2, Launch Templates, Auto Scaling Groups, Application Load Balancers, Target Groups, health checks, and CPU-based scaling policies.

The deployment was successfully tested, and its supporting evidence was preserved before the stack was deleted.

The project strengthened my practical understanding of AWS infrastructure automation and Infrastructure as Code.

---

**Project status:** Successfully deployed, tested, documented, and cleaned up.

**Author:** Charles Mukasa Luyinda

**GitHub:** [github.com/cmluyinda](https://github.com/cmluyinda)