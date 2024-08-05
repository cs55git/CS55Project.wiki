Welcome to the CS55Project wiki!

This wiki serves as the home for Zach and Arjun's CS 55 project. 

The project has four milestones:

Milestone 1: Research and Project Site
Milestone 2: System Design
Milestone 3: System Implementation
Milestone 4: Cloud Security Solution

### Topic Area: Securing Vulnerable Web Applications

The topic area focuses on securing vulnerable web applications like DVWA (Damn Vulnerable Web Application) or Juice Shop using AWS infrastructure and security services. This approach emphasizes adding protective layers around the application without modifying its code.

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
   - [Use AWS WAF protections - Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/distribution-web-awswaf.html) [1]
   - [How AWS WAF works with Amazon CloudFront features](https://docs.aws.amazon.com/waf/latest/developerguide/cloudfront-features.html) [4]

2. **AWS Shield**:
   - [Application Security - AWS](https://aws.amazon.com/solutions/cloud-foundations/capabilities/application-security/) [5]

3. **AWS WAF Ready Partners**:
   - [Protect Your Web Applications with AWS WAF Ready Partners](https://aws.amazon.com/blogs/apn/protect-your-web-applications-with-aws-waf-ready-partners/) [3]

These resources provide detailed information on how to implement and configure AWS services to secure web applications effectively.

Citations:
[1] https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/distribution-web-awswaf.html
[2] https://docs.aws.amazon.com/glossary/latest/reference/glos-chap.html
[3] https://aws.amazon.com/blogs/apn/protect-your-web-applications-with-aws-waf-ready-partners/
[4] https://docs.aws.amazon.com/waf/latest/developerguide/cloudfront-features.html
[5] https://aws.amazon.com/solutions/cloud-foundations/capabilities/application-security/
[6] https://www.reddit.com/r/aws/comments/aa7v1p/is_it_just_me_or_is_aws_is_a_nightmare_for/
[7] https://aws.amazon.com/solutions/implementations/discovering-hot-topics-using-machine-learning/
[8] https://stackoverflow.com/questions/20822021/amazon-ec2-instance-cant-update-or-use-yum