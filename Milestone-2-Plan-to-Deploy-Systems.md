
![COSC55 Project](https://github.com/user-attachments/assets/dd756cdf-faa7-4e50-b383-3a347506c2be)

https://lucid.app/lucidchart/404d309d-02c1-4ff9-8001-389ae0fb2dd0/edit?invitationId=inv_0d867a9e-e135-4557-8d18-27374a8b0f51



#### **1. VPC and Subnet Configuration:**
   - **Create a VPC:**
     - Name: `VPC-TestingEnvironment`
     - CIDR Block: `10.0.0.0/16`

   - **Create Subnets:**
     - **Public Subnet:**
       - Name: `Public-Subnet`
       - CIDR Block: `10.0.1.0/24`
       - Associate this subnet with a route table that routes traffic to the internet gateway.
     - **Private Subnet:**
       - Name: `Private-Subnet`
       - CIDR Block: `10.0.2.0/24`
       - Use a route table that only allows internal communication, or routes through a NAT Gateway (if internet access is required).

   - **Create an Internet Gateway:**
     - Name: `IGW-TestingEnvironment`
     - Attach it to the `VPC-TestingEnvironment`.

   - **Route Tables:**
     - **Public Route Table:** Associate with the `Public-Subnet` and route `0.0.0.0/0` to the `IGW-TestingEnvironment`.
     - **Private Route Table:** Associate with the `Private-Subnet`.

#### **2. EC2 Instances Setup:**
   - **Pen Testing EC2 Instances:**
     - **AMI:** Use a Linux AMI optimized for pen-testing or Kali Linux AMI.
     - **Instances:** Launch 4 instances, each assigned to `Security Group 1` and placed in the `Public-Subnet`.
     - **Instance Names:** `Pen-Testing-EC2-1`, `Pen-Testing-EC2-2`, `Pen-Testing-EC2-3`, `Pen-Testing-EC2-4`.
     - **Key Pairs:** Create a key pair or use an existing one to securely SSH into these instances.
     - **EBS Volumes:** Attach EBS volumes if additional storage is needed.

   - **Java Juice Shop Vulnerable Web App:**
     - **AMI:** Use a standard Ubuntu or Amazon Linux 2 AMI.
     - **Instance:** Launch an instance in the `Private-Subnet` assigned to `Security Group 2`.
     - **Instance Name:** `Juice-Shop-App`.
     - **Configuration:** Deploy the vulnerable web application on this instance.

   - **Juice Shop Database:**
     - **AMI:** Use an AMI with the preferred database system (e.g., MySQL or PostgreSQL).
     - **Instance:** Launch in the `Private-Subnet` assigned to `Security Group 2`.
     - **Instance Name:** `Juice-Shop-Database`.

#### **3. S3 Bucket Configuration:**
   - **Create S3 Buckets:**
     - **Bucket Name:** `it-backups-bucket`
     - **Configuration:** Enable versioning, set up lifecycle policies for backups, and ensure the bucket is encrypted.

#### **4. Security Groups Configuration:**
   - **Security Group 1 (for Pen Testing EC2 Instances):**
     - **Inbound Rules:**
       - Allow `SSH (TCP/22)` from your IP range.
       - Allow `HTTP (TCP/80)` and `HTTPS (TCP/443)` if these instances are intended to serve web traffic.
     - **Outbound Rules:**
       - Allow all outbound traffic for initial testing.
   
   - **Security Group 2 (for Java Juice Shop and Database):**
     - **Inbound Rules:**
       - Allow inbound traffic on `TCP/3306` (for MySQL) or relevant database port only from the `Juice-Shop-App` instance.
       - Allow `HTTP (TCP/80)` or `HTTPS (TCP/443)` from the application server.
     - **Outbound Rules:**
       - Allow necessary outbound traffic to communicate with S3 for backups.

#### **5. Application Load Balancer:**
   - **Create an ALB:**
     - **Name:** `ALB-TestingEnvironment`
     - **Subnets:** Associate with the `Public-Subnet`.
     - **Listeners:** HTTP and HTTPS (set up SSL/TLS if needed).
     - **Target Group:** Include Java juice shop and have the ALB listen for the pen testing instances.
#### **6. AWS Shield and WAF Configuration:**
   - **Enable AWS Shield Advanced:**
     - Attach to your `ALB-TestingEnvironment` for DDoS protection.
   
   - **WAF (Web Application Firewall):**
     - Configure rules to filter common attack patterns and bad requests.
     - Attach to your `ALB-TestingEnvironment`.

#### **7. IAM Roles and Policies:**
   - **Create IAM Roles:**
     - **Role for EC2 Instances:** Assign roles that allow instances to access S3 for backups, and read/write logs to CloudWatch.
   
   - **Policies:** 
     - Apply least privilege principles, only granting the necessary permissions.

#### **8. CloudWatch Monitoring:**
   - **Set Up CloudWatch Alarms:**
     - Monitor CPU, memory, and disk utilization for EC2 instances.
     - Configure alerts for unexpected spikes or resource exhaustion.

   - **Enable Logging:** 
     - For S3, enable access logging.
     - For the web app and database, log to CloudWatch.

#### **9. Deployment Order:**
   1. Create the VPC and subnets.
   2. Set up the internet gateway and route tables.
   3. Configure security groups.
   4. Launch EC2 instances and attach the correct security groups.
   5. Deploy and configure the S3 bucket for IT backups.
   6. Set up the application load balancer, Shield, and WAF.
   7. Apply IAM roles and policies to the instances.
   8. Enable CloudWatch monitoring and logging.
   9. Perform final testing to ensure all systems are functional and secure.

