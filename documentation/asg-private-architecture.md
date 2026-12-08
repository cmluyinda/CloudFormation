# Improved AWS Auto Scaling Architecture – Private Application Subnets

## 1. Overview

This document describes an improved version of the AWS Auto Scaling and Application Load Balancer architecture developed for Martha's Farmhouse Coffee.

The main improvement is moving the application EC2 instances from public subnets into private application subnets while keeping the Application Load Balancer (ALB) in public subnets.

This design improves network isolation and follows a common AWS three-tier architecture pattern.

**Status:** Architecture template created and successfully validated with AWS CloudFormation. This improved version has not been deployed.

## 2. Architecture Components

The architecture uses the following AWS resources:

| Component | Purpose |
|---|---|
| Amazon VPC | Provides an isolated network |
| Two public subnets | Host the internet-facing ALB |
| Two private application subnets | Host Auto Scaling EC2 instances |
| Two private database subnets | Reserved for future database resources |
| Internet Gateway | Provides internet connectivity to public resources |
| NAT Gateway | Provides outbound internet access to private application instances |
| Elastic IP | Provides a static public IP for the NAT Gateway |
| Application Load Balancer | Distributes incoming HTTP requests |
| Target Group | Registers and monitors application instances |
| Launch Template | Defines the EC2 instance configuration |
| Auto Scaling Group | Maintains the desired number of instances |
| CPU Target Tracking Policy | Adjusts capacity based on average CPU utilization |

## 3. Network Design

The VPC uses the CIDR block `172.16.0.0/16`.

| Subnet | Availability Zone | CIDR | Purpose |
|---|---|---|---|
| PublicSubnet1A | eu-north-1a | 172.16.1.0/24 | ALB and NAT Gateway |
| AppPrivateSubnet1A | eu-north-1a | 172.16.2.0/24 | Application instances |
| DataPrivateSubnet1A | eu-north-1a | 172.16.3.0/24 | Future database resources |
| PublicSubnet2B | eu-north-1b | 172.16.4.0/24 | ALB |
| AppPrivateSubnet2B | eu-north-1b | 172.16.5.0/24 | Application instances |
| DataPrivateSubnet2B | eu-north-1b | 172.16.6.0/24 | Future database resources |

The two application subnets use a shared private route table with a default route through the NAT Gateway.

The database subnets are separate and are not currently associated with the application route table.

## 4. Traffic Flow

1. A customer accesses the application over HTTP.
2. The internet-facing ALB receives the request through the public subnets.
3. The ALB forwards the request to a healthy EC2 instance registered in the target group.
4. The EC2 instance runs the Apache HTTP Server.
5. Application instances use the NAT Gateway for outbound internet access, including downloading packages during initialization.
6. Responses return through the ALB to the customer.

The EC2 instances do not need public IP addresses to serve requests through the ALB.

## 5. Security Design

The architecture uses separate security groups for the load balancer and application instances.

**Load Balancer Security Group**
- Allows inbound HTTP traffic on TCP port 80 from the internet.
- Acts as the public entry point to the application.

**Instance Security Group**
- Allows inbound HTTP traffic on TCP port 80 only from the ALB security group.
- Does not allow direct public HTTP access to application instances.

The launch template also requires IMDSv2 tokens for EC2 instance metadata access.

For a production deployment, HTTPS, restricted administrative access, monitoring and additional security controls should be considered.

## 6. Auto Scaling Configuration

The Auto Scaling Group is configured with:

- Minimum capacity: 1 instance
- Desired capacity: 2 instances
- Maximum capacity: 3 instances
- Application subnets: two private Availability Zone subnets
- Scaling policy: CPU target tracking
- Target average CPU utilization: 50%
- Estimated instance warm-up: 300 seconds

The Auto Scaling Group distributes instances across the configured private subnets.

## 7. Why Private Application Subnets?

Moving application servers into private subnets provides several benefits:

- Application instances are not directly exposed to inbound internet traffic.
- Internet-facing requests enter through the ALB.
- Security groups restrict application access to traffic from the ALB.
- Network tiers have clearer responsibilities.
- The architecture is closer to common production AWS designs.

## 8. NAT Gateway: Cost and Availability Trade-offs

A public NAT Gateway allows private application instances to initiate outbound internet connections without assigning them public IP addresses.

This is useful for installing operating system packages and accessing external services.

This learning design uses one NAT Gateway in `PublicSubnet1A`.

**Advantages**
- Lower cost than deploying a separate NAT Gateway in each Availability Zone.
- Provides outbound internet access to both application subnets.

**Trade-offs**
- NAT Gateway hourly and data-processing charges apply.
- Both application subnets depend on a NAT Gateway in one Availability Zone.
- An outage affecting that Availability Zone or NAT Gateway can disrupt outbound connectivity from both application subnets.

A more highly available production architecture would normally consider a NAT Gateway in each Availability Zone, with each private subnet routing through its local NAT Gateway.

## 9. Original Architecture vs Improved Architecture

| Feature | Original Version | Improved Version |
|---|---|---|
| ALB | Public subnets | Public subnets |
| EC2 instances | Public subnets | Private application subnets |
| NAT Gateway | Not included | One NAT Gateway |
| Internet access for EC2 | Direct public subnet routing | Outbound through NAT |
| Application isolation | Lower | Improved |
| Deployment status | Deployed and tested, then deleted | Template validated only |

The original deployment and its report remain historical records of the architecture that was actually tested.

This improved version is a separate design and has not been deployed or performance-tested.

## 10. CloudFormation Template

The improved architecture is defined in:

`templates/compute/asg-private.yaml`

The template passed AWS CloudFormation `validate-template` successfully in the `eu-north-1` region.

Template validation confirms that CloudFormation can parse the template and recognize its basic structure. It does not prove that all resources will deploy successfully or that the application will work as expected.

## 11. Future Improvements

Potential future enhancements include:

- Deploying a NAT Gateway in each Availability Zone.
- Enabling HTTPS using AWS Certificate Manager.
- Adding an Amazon RDS database in the private database subnets.
- Adding CloudWatch monitoring and alarms.
- Testing actual Auto Scaling scale-out and scale-in events.
- Adding AWS Systems Manager access for administration without public SSH access.

## 12. Conclusion

This improved architecture demonstrates how an AWS application can use public and private network tiers, an internet-facing load balancer, private EC2 instances, NAT-based outbound connectivity and automatic scaling.

It builds on the original CloudFormation project while introducing better network isolation and a more production-oriented design.