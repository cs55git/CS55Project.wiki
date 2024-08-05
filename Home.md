Welcome to the CS55Project wiki!

This wiki serves as the home for Zach and Arjun's CS 55 project. 

The project has four milestones:

Milestone 1: Research and Project Site
Milestone 2: System Design
Milestone 3: System Implementation
Milestone 4: Cloud Security Solution


### Topic Area for Exploration
Protecting Web Applications from Common Exploits and DDoS Attacks

This topic focuses on securing web applications hosted on AWS from common vulnerabilities and Distributed Denial of Service (DDoS) attacks using AWS's comprehensive suite of security services. It involves implementing a layered security approach without modifying the application's source code, thus ensuring the integrity and functionality of the existing application while enhancing its security posture.

### Relevance to Cloud Security
Web applications are frequent targets of various cyberattacks that aim to exploit vulnerabilities, gain unauthorized access, or disrupt service availability. Protecting these applications is crucial to maintain their availability, integrity, and confidentiality. This project will explore and implement AWS services designed to safeguard web applications against such threats, ensuring robust security in a cloud environment.

### Relevant AWS Services

1. **AWS WAF (Web Application Firewall)**
   - Protects web applications by filtering and monitoring HTTP requests.
   - Blocks common web exploits such as SQL injection and cross-site scripting (XSS).

2. **AWS Shield**
   - Provides protection against Distributed Denial of Service (DDoS) attacks.
   - AWS Shield Standard is automatically enabled, while AWS Shield Advanced offers more sophisticated protection.

3. **Amazon CloudFront**
   - Acts as a Content Delivery Network (CDN) to distribute traffic and provide additional security.
   - Supports SSL/TLS termination and geolocation restrictions.

4. **AWS Secrets Manager**
   - Manages and rotates credentials, API keys, and other sensitive information securely.

5. **Amazon VPC Security Groups and Network ACLs**
   - Controls inbound and outbound traffic to EC2 instances.
   - Provides fine-grained control over network traffic.

6. **AWS CloudTrail and Amazon GuardDuty**
   - CloudTrail logs all actions across the AWS account.
   - GuardDuty analyzes logs for potential security threats.

### Reference Links

1. **AWS WAF with CloudFront**:
   - [Use AWS WAF protections - Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/distribution-web-awswaf.html) 
   - [How AWS WAF works with Amazon CloudFront features](https://docs.aws.amazon.com/waf/latest/developerguide/cloudfront-features.html) 

2. **AWS Shield**:
   - [Application Security - AWS](https://aws.amazon.com/solutions/cloud-foundations/capabilities/application-security/) 

3. **AWS WAF Ready Partners**:
   - [Protect Your Web Applications with AWS WAF Ready Partners](https://aws.amazon.com/blogs/apn/protect-your-web-applications-with-aws-waf-ready-partners/) 
