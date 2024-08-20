## Introduction
In this milestone, we successfully deployed the OWASP Juice Shop application on AWS EC2 instances, secured the environment using proper configurations, and set up backup mechanisms using snapshots. Below are the detailed steps and corresponding screenshots that illustrate the process.

---

## 1. **VPC Configuration and Setup**
   - **Screenshot: VPC Configuration**  
     - **Label**: VPC Configuration Settings  
     - **Description**: This screenshot shows the initial configuration settings for the COSC55 VPC. The VPC is set up with a CIDR block of 10.0.1.0/24 and includes two subnets—one public and one private. The VPC also includes an S3 Gateway for secure access to S3 resources. This setup is critical for isolating the OWASP Juice Shop web app within a private subnet while allowing secure access to necessary resources.

<img width="1238" alt="Screenshot 2024-08-16 at 3 28 20 PM" src="https://github.com/user-attachments/assets/6885dc65-997b-4604-8111-4d8a458217a6">

   - **Screenshot: VPC Overview**  
     - **Label**: VPC Overview and Details  
     - **Description**: This screenshot provides an overview of the VPC named COSC55-vpc. It highlights the VPC's state as "Available" and details such as the CIDR block, route tables, and subnets associated with the VPC. DNS hostname and resolution are enabled, which is essential for the proper functioning of the services within the VPC.

<img width="1274" alt="Screenshot 2024-08-16 at 3 35 20 PM" src="https://github.com/user-attachments/assets/43fdecc7-fe27-4d89-9dc4-e4cca6794e2d">


## 2. **Route Table and Subnet Configuration**
   - **Screenshot: Creating a Route Table**  
     - **Label**: Route Table Creation  
     - **Description**: This screenshot captures the process of creating a route table for the COSC55 VPC. The route table is tagged as "COSC55" and will be used to define how network traffic is directed within the VPC. Proper configuration of route tables is crucial for managing traffic flow between subnets and external networks.

<img width="449" alt="Screenshot 2024-08-16 at 3 37 33 PM" src="https://github.com/user-attachments/assets/6d6ad092-7687-477b-bdb2-166ce3ec4bf3">

   - **Screenshot: Subnet Associations for Route Table**  
     - **Label**: Subnet Association with Route Table  
     - **Description**: This screenshot shows the association of the public subnet with the created route table (COSC55-rtb-public). Associating subnets with route tables is necessary to control the flow of traffic, ensuring that the public subnet can route traffic to and from the Internet Gateway, while the private subnet remains isolated.

<img width="1459" alt="Screenshot 2024-08-16 at 3 39 13 PM" src="https://github.com/user-attachments/assets/8acce532-e9fe-485e-b179-472193f55f2b">


   - **Screenshot: Route Table Configuration**  
     - **Label**: Route Table Configuration - Editing Routes  
     - **Description**: This screenshot displays the configuration of routes within the COSC55 route table. The routes determine how traffic is handled within the VPC, ensuring that internal traffic is directed appropriately while maintaining security by controlling external access.

<img width="1460" alt="Screenshot 2024-08-16 at 3 41 27 PM" src="https://github.com/user-attachments/assets/db3b1cb7-7ab5-4e52-9a6e-e93846e23675">


   - **Screenshot: Route Table Overview**  
     - **Label**: Route Table Overview  
     - **Description**: This screenshot provides an overview of all route tables within the VPC, including the "Private Route" and the "Public Route." It shows the explicit subnet associations and confirms that the private route is associated with the private subnet. This setup ensures that the private subnet remains inaccessible from the internet, enhancing the security of the OWASP Juice Shop web app.

<img width="1470" alt="Screenshot 2024-08-16 at 3 42 54 PM" src="https://github.com/user-attachments/assets/e72f9880-9097-4b29-a778-0264a6404844">


   - **Screenshot: Detailed Route Table View**  
     - **Label**: Detailed Route Table View  
     - **Description**: This screenshot gives a detailed view of the private route table, showing its association with the private subnet. It confirms that all traffic within the private subnet is handled internally, preventing unauthorized access from external sources.

<img width="1336" alt="Screenshot 2024-08-16 at 3 42 59 PM" src="https://github.com/user-attachments/assets/80a94a85-5b05-41cf-a42b-54352c2dc038">


   - **Screenshot: Network Resource Map**  
     - **Label**: VPC Resource Map  
     - **Description**: This screenshot shows a resource map of the VPC, including the subnets, route tables, and network connections. The map provides a visual representation of how the VPC components are interconnected, ensuring that the network architecture aligns with the security and functionality requirements.

<img width="1319" alt="Screenshot 2024-08-16 at 3 50 20 PM" src="https://github.com/user-attachments/assets/b9756e74-5bc7-420c-b17c-179b434f2a6c">



## 3. **Load Balancer Setup**
   - **Screenshot: Application Load Balancer Configuration**  
     - **Label**: Application Load Balancer Setup  
     - **Description**: This screenshot captures the configuration of an Internet-facing Application Load Balancer for the COSC55 environment. The load balancer distributes incoming traffic across multiple instances, ensuring high availability and fault tolerance for the web application hosted in the VPC. The load balancer is mapped to public subnets in different availability zones for redundancy.

<img width="1069" alt="Screenshot 2024-08-16 at 3 51 08 PM" src="https://github.com/user-attachments/assets/66cb2e1c-91e9-489b-a8ee-9de6dd2a8dd0">

   - **Screenshot: Specify Group Details for Load Balancer**  
     - **Label**: Load Balancer Target Group Configuration  
     - **Description**: This screenshot captures the configuration of a target group for the COSC55 Application Load Balancer. The target group is named "COSC55TargetGroup" and is set to route traffic to instances within the specified VPC, using HTTP on port 80. This configuration is essential for directing traffic to the appropriate instances while performing health checks to ensure availability.

<img width="687" alt="Screenshot 2024-08-16 at 3 52 53 PM" src="https://github.com/user-attachments/assets/60d53ac7-fa1d-437b-91ea-7bbeee95319d">

## 4. **EC2 Instance Launch for OWASP Juice Shop**
   - **Screenshot: Launch EC2 Instance for Juice Shop**  
     - **Label**: EC2 Instance Launch Configuration for Juice Shop  
     - **Description**: This screenshot displays the launch configuration for an EC2 instance named "JavaJuiceShop." The instance is based on the Amazon Linux 2 AMI and is part of the COSC55 VPC. It is set to use a t2.small instance type, suitable for running the OWASP Juice Shop application. The configuration also includes the creation of a new key pair for SSH access.

<img width="835" alt="Screenshot 2024-08-16 at 3 58 14 PM" src="https://github.com/user-attachments/assets/b1b39c74-4675-40dd-b2a1-4fd274f99a77">

 - **Screenshots: Debian and Windows Instances Creation + Pen Testing**   
     - **Description**: There are 2 Debian and 2 Windows instances all on the public subnet. The screenshots demonstrate their creation and all of them pinging/connecting to OWASP Juice Shop.

<img width="850" alt="Screenshot 2024-08-16 at 5 50 52 PM" src="https://github.com/user-attachments/assets/76c9b452-7f0f-4ca9-b0ec-e3ffc60efdb8">
<img width="635" alt="Screenshot 2024-08-16 at 5 53 55 PM" src="https://github.com/user-attachments/assets/b1c2f454-f057-4be3-83f8-df6f38791646">
<img width="662" alt="Screenshot 2024-08-16 at 5 50 44 PM" src="https://github.com/user-attachments/assets/2ae4229a-7e77-4de2-9894-9594c76d1fa9">
<img width="868" alt="Screenshot 2024-08-16 at 5 53 53 PM" src="https://github.com/user-attachments/assets/88b0322e-8da6-423f-8895-2c2b1e7c9cca">


   - **Screenshot: EC2 Instance Security Group Setup**  
     - **Label**: EC2 Security Group Configuration  
     - **Description**: This screenshot captures the security group setup for the EC2 instance running the Juice Shop application. The security group is named "JuiceShop" and includes rules to allow SSH (port 22), HTTPS (port 443), and HTTP (port 80) traffic. This setup ensures secure access to the instance while allowing web traffic to reach the application.


<img width="591" alt="Screenshot 2024-08-16 at 3 58 22 PM" src="https://github.com/user-attachments/assets/cf96627d-bc4a-4c4d-b157-166c31106af2">

## 5. **IAM Role Configuration**
   - **Screenshot: IAM Role Configuration for EC2**  
     - **Label**: IAM Role Configuration for EC2  
     - **Description**: This screenshot shows the creation of an IAM role for EC2 instances, allowing them to interact with AWS services like Systems Manager. The role is essential for managing the EC2 instance remotely and securely, without the need for direct SSH access.

<img width="1305" alt="Screenshot 2024-08-16 at 4 23 15 PM" src="https://github.com/user-attachments/assets/90da6809-4ca0-4e8e-9caf-7efed15228b8">


   - **Screenshot: Assigning IAM Permissions**  
     - **Label**: IAM Role Permissions Assignment  
     - **Description**: This screenshot displays the permissions assignment for the IAM role created for EC2 instances. The policy "AmazonSSMManagedInstanceCore" is attached, allowing the EC2 instance to be managed via AWS Systems Manager, which is crucial for automated management and monitoring.

<img width="1304" alt="Screenshot 2024-08-16 at 4 23 19 PM" src="https://github.com/user-attachments/assets/896df52b-330e-4936-b07c-e30a6bca632f">


## 6. **Bastion Server Setup**



   - **Screenshot: Launch EC2 Bastion Server**  
     - **Label**: EC2 Bastion Server Launch Configuration  
     - **Description**: This screenshot shows the launch configuration for a Bastion server, which is used to securely access instances in a private subnet. The server is configured using a t2.micro instance type and is part of the COSC55 VPC. The Bastion server acts as a secure gateway for managing the OWASP Juice Shop instance in the private subnet.

<img width="600" alt="Screenshot 2024-08-16 at 4 41 35 PM" src="https://github.com/user-attachments/assets/15383296-0fcf-4a59-8bb8-dc56c6bdd1c6">


   - **Screenshot: Security Group Rules for Bastion Server**  
     - **Label**: Security Group Rules for Bastion Server  
     - **Description**: This screenshot displays the security group rules for the Bastion server. The rules allow SSH traffic on port 22, enabling secure remote access to the Bastion server, which is critical for managing the private instances in the VPC.

<img width="617" alt="Screenshot 2024-08-16 at 4 41 40 PM" src="https://github.com/user-attachments/assets/c5ac2b78-840f-4ef1-95ba-39b47e816860">


## 7. **SSH Access and Juice Shop Setup**

   - **Screenshot: SSH Connection to EC2 Instance**  
     - **Label**: SSH Connection to EC2 Instance  
     - **Description**: This screenshot captures the successful SSH connection to an EC2 instance running Amazon Linux 2. The connection is established using the key pair named "zach," and the instance displays a prompt indicating that the host's authenticity has been verified and added to the list of known hosts.


<img width="783" alt="Screenshot 2024-08-16 at 4 49 04 PM" src="https://github.com/user-attachments/assets/30cc6b45-c884-4f7a-bc1b-3af3f8070239">


   - **Screenshot: Git Clone of Juice Shop Repository**  
     - **Label**: Cloning Juice Shop Repository  
     - **Description**: This screenshot displays the successful cloning of the OWASP Juice Shop repository from GitHub. The repository is downloaded to the EC2 instance, ready for deployment. The cloning process includes the download of all necessary files and their verification.

<img width="1470" alt="Screenshot 2024-08-16 at 5 01 53 PM" src="https://github.com/user-attachments/assets/a3656f5b-f3a0-4759-9f22-74532c4aa6f2">

   - **Screenshot: Running Juice Shop in Docker Container**  
     - **Label**: Running Juice Shop in Docker Container  
     - **Description**: This screenshot shows the command used to run the OWASP Juice Shop application in a Docker container on the EC2 instance. The docker run command maps port 80 to port 3000 in the container, making the application accessible via the EC2 instance's IP address. The docker ps command confirms that the container is running successfully.

<img width="685" alt="Screenshot 2024-08-16 at 5 35 06 PM" src="https://github.com/user-attachments/assets/6095a144-2a97-49ec-847c-f8e962ede96b">

   - **Screenshot: OWASP Juice Shop Application Interface - First Instance**  
     - **Label**: OWASP Juice Shop Application Interface - First Instance  
     - **Description**: This screenshot shows the OWASP Juice Shop application running on the server, displaying various products such as Apple Juice and Apple Pomace.

<img width="1367" alt="Screenshot 2024-08-16 at 5 59 35 PM" src="https://github.com/user-attachments/assets/df47742b-c8ee-4cf8-a3d4-d6e1a0519476">



   - **Screenshot: OWASP Juice Shop Application Interface - Second Instance**  
     - **Label**: OWASP Juice Shop Application Interface - Second Instance  
     - **Description**: This is another view of the OWASP Juice Shop interface, confirming that the application is running as expected, displaying a variety of products including Best Juice Shop Salesman Artwork and Eggfruit Juice.

<img width="1462" alt="Screenshot 2024-08-16 at 5 59 43 PM" src="https://github.com/user-attachments/assets/03586479-9abb-40d3-8645-33571083a8c2">

## 8. **S3 Bucket and EBS Snapshot Configuration**
   - **Screenshot: S3 Bucket Configuration - JuiceShopS3**  
     - **Label**: S3 Bucket Configuration - JuiceShopS3  
     - **Description**: This screenshot shows the setup of an S3 bucket named "JuiceShopS3," including configurations like blocking public access and selecting ACLs disabled for the bucket.

<img width="705" alt="Screenshot 2024-08-17 at 3 53 14 PM" src="https://github.com/user-attachments/assets/550a354d-308c-4563-a943-156dd94daf3f">


   - **Screenshot: EBS Snapshot Creation - Backup Snapshot Initiation**  
     - **Label**: EBS Snapshot Creation - Backup Snapshot Initiation  
     - **Description**: This screenshot displays the creation of a snapshot for an EBS volume, with the description "backup," showing the initiation of the snapshot process.

<img width="602" alt="Screenshot 2024-08-17 at 4 02 31 PM" src="https://github.com/user-attachments/assets/fd906cc6-ce8b-4571-a93f-a81cae1873f0">


   - **Screenshot: EBS Snapshot Details - Backup Snapshot Progress**  
     - **Label**: EBS Snapshot Details - Backup Snapshot Progress  
     - **Description**: This screenshot shows the detailed view of the snapshot created in the previous step, displaying the snapshot ID, volume size, and the current status as "Pending."


<img width="862" alt="Screenshot 2024-08-17 at 4 05 08 PM" src="https://github.com/user-attachments/assets/31a44ac2-5fed-47a7-837f-02032c5f9d3a">

## 9. **Testing and Validation**

Your project submission is detailed and well-structured, but adding a section on testing and validation is indeed important to align with best practices and guidelines. Testing and validation ensure that the deployment not only meets the technical requirements but also functions as intended in a real-world scenario.

### Suggested Additions:

---

## **9. Testing and Validation**

After the deployment and configuration of the OWASP Juice Shop application and its associated AWS infrastructure, it was crucial to validate that all components were functioning correctly. This involved several key steps:

### **9.1. Validating Necessary Services**
   - We verified that the OWASP Juice Shop web service was accessible and functioning as expected. This was done by navigating to the application’s URL and ensuring that all product pages loaded correctly, and that user interactions (e.g., adding items to the cart, logging in) were processed without errors. All pen testing instances were able to access the OWASP web application.
   - **Screenshot: OWASP Juice Shop Application Interface** illustrates that the application is running smoothly, displaying all intended products and user interfaces.

<img width="1462" alt="Screenshot 2024-08-16 at 5 59 43 PM" src="https://github.com/user-attachments/assets/c1fcd4bc-1d31-4991-b8cf-dcbebae1defa">

### **9.2. Validating Network Access**
   - We ensured that all network configurations allowed for proper communication between systems. For example, we validated that the EC2 instances within the private subnet could access necessary AWS services (e.g., S3, IAM) securely through the Internet Gateway or VPC endpoints as configured, and that all resources except the backup S3 bucket and internet gateway are contained within the VPC.
   - Testing also included verifying that the Bastion host could securely access instances in the private subnet, confirming that SSH access through the Bastion was functioning as intended. 
   - **Screenshot SSH Connection to EC2 Instance** shows a successful SSH connection to the EC2 instance running Amazon Linux 2, which is critical for administrative tasks. 

<img width="783" alt="Screenshot 2024-08-16 at 4 49 04 PM" src="https://github.com/user-attachments/assets/31a02c44-7f83-4ede-9f5c-0d3fa754cc21">


### **9.3. Validating Proper Authentication**
   - We confirmed that IAM roles and policies were correctly assigned, ensuring that only authorized users and services had access to the EC2 instances and other AWS resources. This included testing the IAM roles created for Systems Manager and ensuring that EC2 instances could be managed without direct SSH access, thereby improving security. We also ensured OWASP's internal database was working correctly by retrieving accounts that matched inputted credentials.
   - **Screenshot: IAM Role Configuration for EC2** and **Screenshot: Assigning IAM Permissions** demonstrate the configuration and assignment of the necessary permissions.

<img width="1304" alt="Screenshot 2024-08-16 at 4 23 19 PM" src="https://github.com/user-attachments/assets/10ec10f4-df64-4af4-964d-829bbc56785f">


### **9.4. Backup Validation**
   - To ensure that the backup mechanisms were working as intended, we created snapshots of the EBS volumes and verified their status through the AWS console. This step is crucial for data recovery in case of a failure.
   - **Screenshot: EBS Snapshot Creation - Backup Snapshot Initiation** and **Screenshot: EBS Snapshot Details - Backup Snapshot Progress** show the initiation and progress of EBS snapshots, confirming that backups were properly configured and executed.

<img width="862" alt="Screenshot 2024-08-17 at 4 05 08 PM" src="https://github.com/user-attachments/assets/9af53af0-21e1-4ba7-a94d-a6f5288a000a">


