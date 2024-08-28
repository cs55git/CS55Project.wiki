# Project Summary

This project is focused on securing web applications hosted on AWS from common vulnerabilities and Distributed Denial of Service (DDoS) attacks using AWS's comprehensive suite of security services. The objective is to implement a layered security approach without modifying the application's source code, ensuring the integrity and functionality of the existing application while enhancing its security posture.

## Key Features and Use Cases

1. **Protection Against Web Exploits**: 
   - **AWS WAF (Web Application Firewall)**: Filters and monitors HTTP requests to block common web exploits such as SQL injection and cross-site scripting (XSS).
   - **AWS Shield**: Provides protection against DDoS attacks, ensuring the web application's availability even under attack.

2. **High Availability and Fault Tolerance**:
   - **Amazon CloudFront**: Acts as a Content Delivery Network (CDN) to distribute traffic efficiently and securely.
   - **Application Load Balancer (ALB)**: Distributes incoming traffic across multiple EC2 instances, enhancing the application's availability and fault tolerance.

3. **Secure Management of Sensitive Information**:
   - **AWS Secrets Manager**: Manages and rotates credentials, API keys, and other sensitive information securely.
   - **AWS Key Management Service (KMS)**: Encrypts data at rest within S3 buckets, ensuring the protection of sensitive information.

4. **Robust Network Security**:
   - **Amazon VPC Security Groups and Network ACLs**: Control inbound and outbound traffic to EC2 instances, providing fine-grained control over network traffic.

5. **Automated Monitoring and Threat Detection**:
   - **AWS CloudTrail and Amazon GuardDuty**: Log all actions across the AWS account and analyze logs for potential security threats.

## Milestones Overview

### Milestone 1: Research and Project Site

- **Topic Area for Exploration**: Securing web applications on AWS from common exploits and DDoS attacks using a layered security approach.
- **Relevant AWS Services**: WAF, Shield, CloudFront, Secrets Manager, VPC Security Groups, Network ACLs, CloudTrail, GuardDuty.

### Milestone 2: Plan to Deploy Systems

- **VPC and Subnet Configuration**: Establishing a secure VPC with both public and private subnets.
- **EC2 Instances Setup**: Deploying Pen Testing instances and the OWASP Juice Shop vulnerable web application within the VPC.
- **S3 Bucket Configuration**: Creating encrypted S3 buckets for backups.
- **Security Groups and IAM Roles**: Configuring security groups and IAM roles to manage access and permissions securely.

### Milestone 3: Deploying OWASP Juice Shop on AWS EC2

- **VPC Configuration and Setup**: Isolating the Juice Shop web app within a private subnet while allowing secure access to necessary resources.
- **Load Balancer Setup**: Configuring an Internet-facing Application Load Balancer to distribute traffic across multiple instances.
- **EC2 Instance Launch**: Deploying the OWASP Juice Shop application on an EC2 instance and securing the environment.
- **Backup Mechanisms**: Setting up snapshots and S3 buckets for data recovery.

### Milestone 4: Cloud Security Implementation

- **WAF Configuration**: Protecting against SQL injection, XSS, DDoS, and web hooking by attaching WAF to the ALB.
- **AWS Shield Deployment**: Defending against DDoS attacks with AWS Shield attached to the ALB.
- **DDoS Attack Simulation**: Using the High Orbit Ion Cannon (HOIC) tool to test the effectiveness of the WAF and Shield configuration.
- **KMS for Data Encryption**: Encrypting data stored in S3 buckets using AWS KMS.
- **Security Group Configurations**: Ensuring proper traffic routing and secure access between EC2 instances.
- **Vulnerability Testing**: Extensive testing using tools like WFUZZ for brute force, and manual XSS and SQL injection tests to validate security configurations.

## Conclusion

The project demonstrates our approach to securing an AWS environment by implementing a layered security model that includes WAF, Shield, KMS, and security groups. Despite limitations in the AWS Academy Learner Lab, the configurations and testing validated the effectiveness of these security measures in protecting web applications from common exploits and DDoS attacks.
