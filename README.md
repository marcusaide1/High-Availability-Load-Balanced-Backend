Project Overview
This project demonstrates the deployment of a highly available and scalable web infrastructure on Amazon Web Services (AWS) using Terraform (Infrastructure as Code).

The infrastructure provisions an AWS Virtual Private Cloud (VPC), public subnets across multiple Availability Zones, an Application Load Balancer (ALB), and an EC2 Auto Scaling Group.

The Application Load Balancer distributes incoming HTTP traffic across EC2 instances, while the Auto Scaling Group manages the number of running instances based on its configured capacity.

The entire infrastructure is provisioned and managed using Terraform.
Architecture
The infrastructure consists of:
- AWS VPC: Provides an isolated networking environment.
- Public Subnets: Two public subnets distributed across different Availability Zones.
- Internet Gateway: Enables internet connectivity.
- Security Groups: Controls inbound and outbound traffic.
- Launch Template: Defines the EC2 instance configuration.
- EC2 Auto Scaling Group: Maintains the desired number of application instances.
- Application Load Balancer: Distributes incoming HTTP traffic.
- Target Group: Registers EC2 instances and performs health checks.
Technologies Used
- Amazon Web Services (AWS)
- Terraform
- Infrastructure as Code (IaC)
- Amazon EC2
- Application Load Balancer (ALB)
- Auto Scaling Groups (ASG)
- VPC and Subnet Networking
- Linux (Ubuntu 22.04)
- Apache Web Server
Project Structure
High-Availability-Load-Balanced-Backend/
│
└── main.tf
main.tf: Contains all Terraform configurations required to provision the AWS infrastructure, including networking, security groups, EC2 Launch Template, Auto Scaling Group, Application Load Balancer, target groups, and outputs.
Infrastructure Configuration
The project provisions the following resources:
Resource	Configuration
AWS Region	us-east-1
VPC CIDR	10.0.0.0/16
Public Subnets	2
EC2 Instance Type	t2.micro
Operating System	Ubuntu 22.04
Auto Scaling Desired Capacity	2
Minimum Instances	1
Maximum Instances	3
Load Balancer	Application Load Balancer
Web Server	Apache
Traffic Protocol	HTTP (Port 80)How It Works
1. Terraform creates an AWS VPC and provisions two public subnets across different Availability Zones.
2. An Internet Gateway and route table provide internet connectivity.
3. Security groups control traffic between the load balancer and EC2 instances.
4. A Launch Template defines the EC2 instance configuration and installs Apache using user data.
5. An Auto Scaling Group launches and maintains EC2 instances across the configured subnets.
6. An Application Load Balancer receives incoming HTTP requests.
7. The Target Group distributes requests across registered EC2 instances and performs health checks.
Deployment Instructions
Prerequisites
Before deploying this infrastructure, ensure you have:
- An AWS account.
- AWS CLI installed and configured.
- Terraform installed.
- AWS credentials configured with the necessary permissions.
Step 1: Clone the Repository
git clone https://github.com/marcusaide1/High-Availability-Load-Balanced-Backend.git
Step 2: Navigate into the Project
cd High-Availability-Load-Balanced-Backend
Step 3: Initialize Terraform
terraform init
Step 4: Validate the Configuration
terraform validate
Step 5: Preview the Infrastructure
terraform plan
Step 6: Deploy the Infrastructure
terraform apply
Type yes when prompted to approve the deployment.
Step 7: Retrieve the Load Balancer DNS
After deployment, retrieve the Application Load Balancer DNS name:
terraform output alb_dns_name
Open the resulting DNS address in your browser using HTTP:
http://<ALB-DNS-NAME>
You should see a response displaying the hostname of the EC2 instance serving your request.
Cleanup
To avoid unnecessary AWS charges, destroy the infrastructure when you have finished testing:
terraform destroy
Confirm with yes when prompted.
Key DevOps Concepts Demonstrated
- Infrastructure as Code using Terraform.
- AWS cloud infrastructure provisioning.
- VPC and subnet networking.
- Application Load Balancing.
- EC2 instance management.
- Auto Scaling Group configuration.
- Automated instance initialization using user data.
- Target group health checks.
- Cloud infrastructure deployment and management.
