### Milestone 4 Writeup: Cloud Security Implementation

In Milestone 4, we focused on implementing and validating the cloud security measures planned during Milestone 3. The goal was to enhance the security posture of our test environment while working within the constraints of the AWS Academy Learner Lab. Below is a detailed breakdown of the tasks accomplished and the challenges faced during this phase, supplemented by relevant screenshots to illustrate our progress.

#### 1. **Web Application Firewall (WAF) Configuration**
We successfully created a WAF and attached it to the Application Load Balancer (ALB) to protect against common web vulnerabilities such as SQL injection, Cross-Site Scripting (XSS), DDoS attacks, and web hooking. Several managed rule sets were employed, tailored to block specific threats.

- **SQL Injection Protection**: We configured rules to inspect incoming requests for patterns indicative of SQL injection attacks. This is crucial for preventing database exploitation. The screenshot below shows the specific rule configured to block SQL injection attempts.

  <img width="414" alt="c18" src="https://github.com/user-attachments/assets/0f1e656c-dd86-4472-804e-c504126c6eb7">

- **XSS Protection**: Initially, our testing exposed some gaps in the XSS protection, which we addressed by creating custom rules. The updated rules now effectively mitigate XSS attempts, as shown in the screenshot below, where query strings are inspected for patterns indicative of XSS attempts.

  <img width="760" alt="i" src="https://github.com/user-attachments/assets/675a5855-0651-41ee-b5fd-78837b748afa">

- **DDoS Mitigation**: WAF was used in conjunction with AWS Shield to provide an additional layer of defense against DDoS attacks. Shield blocked over 99% of the malicious traffic during simulated DDoS attacks using the High Orbit Ion Cannon (HOIC) tool. The three screenshots below display the AWS WAF traffic overview, illustrating the significant volume of blocked requests.

  <img width="760" alt="u" src="https://github.com/user-attachments/assets/fed325f2-e27f-4398-be84-efcc9ef4c5f0">
  <img width="751" alt="v" src="https://github.com/user-attachments/assets/0e00e96e-64ed-4a4b-be6c-58afc75a79dc">
  <img width="785" alt="w" src="https://github.com/user-attachments/assets/43a25bc5-7eb9-4a06-850e-36ef6a2a13fc">


#### 2. **AWS Shield Deployment**
AWS Shield was a critical component in our strategy to defend against Distributed Denial of Service (DDoS) attacks, which can severely disrupt service availability by overwhelming the network or server infrastructure with an excessive amount of traffic.

- **Implementation**: AWS Shield was attached to the Application Load Balancer (ALB) as our primary defense mechanism against DDoS attacks. AWS Shield provides always-on detection and automatic inline mitigations to minimize application downtime and latency.

- **Cost Considerations**: Although AWS Shield Advanced offers enhanced DDoS protection features such as near real-time visibility, DDoS cost protection, and advanced attack mitigation, we opted for the standard version of AWS Shield due to cost constraints within the AWS Academy Learner Lab environment. This decision was made after carefully weighing the benefits of the advanced features against the budget limitations inherent in our lab environment.

  <img width="514" alt="lap" src="https://github.com/user-attachments/assets/81548eb6-51f4-45f7-9ec9-d4b5bc2cbc19">

#### 3. **DDoS Attack Testing Using High Orbit Ion Cannon (HOIC)**
One of the key aspects of our security testing involved simulating DDoS attacks to evaluate the effectiveness of our WAF and Shield configuration. The High Orbit Ion Cannon (HOIC) tool was used to generate high-volume traffic spikes targeting the ALB.

- **HOIC Tool Configuration**: The HOIC tool was set up on a Windows instance within our environment, configured to send a significant number of requests to the ALB. The goal was to observe how AWS Shield and WAF would handle this simulated DDoS attack.

   
  <img width="993" alt="qwe" src="https://github.com/user-attachments/assets/dc7760ae-b623-4b02-8456-e02aa232343d">


- **Traffic Monitoring and Analysis**: Although we were unable to utilize CloudFront for monitoring due to restrictions in the Learner Lab environment, we closely monitored the WAF and Shield consoles. The screenshots below detail the total number of requests, as well as the number of requests that were blocked and allowed. These metrics provided real-time insights into the performance of our security configurations during the DDoS simulation.

  <img width="751" alt="v" src="https://github.com/user-attachments/assets/0e00e96e-64ed-4a4b-be6c-58afc75a79dc">
  <img width="785" alt="w" src="https://github.com/user-attachments/assets/43a25bc5-7eb9-4a06-850e-36ef6a2a13fc">

- **Results**: The test demonstrated that AWS Shield effectively blocked the vast majority of incoming requests during the DDoS attack. The traffic statistics provided by the WAF console confirmed that the ALB remained stable and accessible throughout the simulation, with over 99% of the malicious traffic being filtered out.

#### 4. **AWS KMS for Data Encryption**
To ensure that sensitive information stored in our S3 bucket was protected from unauthorized access, we implemented AWS Key Management Service (KMS) for data encryption at rest.

- **KMS Key Creation**: We began by creating a customer-managed key (CMK) using AWS KMS. This key, identified by its alias 'JuiceShop', was configured to handle encryption and decryption of data within the S3 bucket. The creation process involved defining key administrative permissions, which were granted to specific IAM roles such as 'vocareum' and 'voclabs'.

- **S3 Bucket Encryption Configuration**: After the KMS key was established, it was integrated with our S3 bucket to enforce server-side encryption (SSE) for all stored objects. This setup ensures that any data uploaded to the bucket is automatically encrypted using the KMS key, providing an additional layer of security.

  <img width="1316" alt="bnm" src="https://github.com/user-attachments/assets/4d4b6b4c-03c3-4e06-9af8-b534cce2a37a">
  <img width="2" alt="jkl" src="https://github.com/user-attachments/assets/83a959e0-bb28-4bc6-8cef-8e08c92b23e7">

#### 5. **IAM Policies and SSL/TLS Challenges**
Although our plan included creating IAM policies for fine-grained access control, the AWS Academy Learner Lab role restrictions prevented this. The inability to create IAM policies and SSL certificates posed challenges. Specifically, the SSL certificate could not be attached to the ALB because domain registration and pointing were not allowed in our lab environment. Additionally, attempts to use DuckDNS were infeasible due to the private subnet configuration of the Juice Shop instance, requiring access through a bastion server.

  
<img width="915" alt="Screenshot 2024-08-27 at 6 36 09 PM" src="https://github.com/user-attachments/assets/f4cf91a4-a5d6-44ff-b8ae-134bf1df1928">


#### 6. **Security Group Configurations and DDoS Testing**
We configured security groups to ensure proper traffic routing to the ALB, which listens on port 80. Using the HOIC tool, we launched several DDoS attacks to test the robustness of our setup. The results were overwhelmingly positive, with AWS Shield blocking the vast majority of malicious traffic. The screenshots below detail the configuration of WAF rules and their priority.

  <img width="476" alt="s" src="https://github.com/user-attachments/assets/8052041b-ee0c-4997-a2b2-359ae455b80b">
  <img width="439" alt="r" src="https://github.com/user-attachments/assets/36d01703-fc28-4395-8c28-fcd7cb318b23">

#### 7. **WFUZZ Tool for Brute Force Testing**
We installed and configured the WFUZZ tool on a Debian instance to perform brute force fuzzing against the Juice Shop application. Initially, WAF failed to block the first 900 requests, but upon reconfiguration to include the rate limiter rule, it successfully blocked all subsequent requests from the same IP address. Below we can see the setup process and results of the WFUZZ fuzzing attempts, including the installation command and the corresponding 403 Forbidden responses.

  <img width="570" alt="p" src="https://github.com/user-attachments/assets/97d30ccd-0a33-44af-bf4c-b027367042ea">
  <img width="630" alt="l" src="https://github.com/user-attachments/assets/0926cb6b-1acb-4391-bf7d-9e94505f4235">

- **Installation Command**: 
  ```bash
  sudo apt install wfuzz -y
  ```

####

 8. **XSS, SQL Injection Vulnerability Testing**
We conducted extensive testing for XSS and SQL injection vulnerabilities. The tests revealed that our initial WAF setup needed further refinement, particularly for XSS protection. After modifying the WAF rules to include more robust XSS protection, subsequent tests confirmed the elimination of this vulnerability. Similarly, SQL injection tests showed that our protections were effective in preventing unauthorized database access.


- **XSS Rejection**: One of the key indicators of successful XSS mitigation was the rejection of attempts to inject malicious scripts via the review submission process. The screenshot below shows that the submitted review, which contained a script tag, was not displayed after submission, confirming that the WAF rules blocked the attempt.

<img width="472" alt="Screenshot 2024-08-23 at 9 41 14 PM" src="https://github.com/user-attachments/assets/7332d3cf-d460-47a8-a9b9-c03cefd50e0d">

The screenshot above shows an XSS attempt on a product review. After the review was submitted, WAF blocked the POST request. The image below shows that the review was not posted to the site and the javascript alert did not fire.
 
<img width="506" alt="Screenshot 2024-08-23 at 9 41 18 PM" src="https://github.com/user-attachments/assets/952c836d-05f8-46d2-a546-cd04b36be860">

- **SQL Injection Rejection**: During the SQL injection testing, attempts to manipulate the SQL query via the login field were effectively blocked, as indicated by the rejected request and error message shown in the screenshot below.

<img width="1117" alt="Screenshot 2024-08-23 at 6 37 46 PM" src="https://github.com/user-attachments/assets/1b1bfabc-ec4d-4e1a-8e99-5fdd2ca771a3">

  
#### 9. **Webhook Vulnerability Testing**
Testing for webhook vulnerabilities was performed as a part of our security assessment. The WAF effectively blocked unauthorized attempts to exploit this vector, further solidifying the security of the Juice Shop application in our test environment.

- **Webhook XSS Rejection**: The webhook vulnerability test involved attempting to inject a script via a webhook URL. The WAF rules successfully blocked this attempt to post a webhook through XSS. The code snippet used for the XSS attack is shown in the screenshot below.

<img width="471" alt="Screenshot 2024-08-23 at 9 47 46 PM" src="https://github.com/user-attachments/assets/411d8f37-aad6-4a79-8acd-e2fe0b63ca91">


### Conclusion
Despite the limitations imposed by the AWS Academy Learner Lab, we successfully implemented a robust cloud security solution. Our configuration of WAF, Shield, KMS, and security groups, combined with thorough testing, demonstrates a comprehensive approach to securing a cloud-based application environment. The project documentation, including detailed screenshots and command snippets, is available on our project site, showcasing our work from research through implementation.