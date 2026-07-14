🚀 Production-Style AWS Infrastructure using CloudFormation
📌 Project Overview

This project demonstrates how to provision a production-style AWS infrastructure using AWS CloudFormation (Infrastructure as Code). Instead of manually creating AWS resources through the AWS Management Console, the entire infrastructure is defined in a YAML template, making deployments automated, repeatable, and consistent.

The project follows Infrastructure as Code (IaC) principles and showcases how CloudFormation can be used to deploy networking, compute, and load balancing resources in an organized and scalable manner.

🏗️ Architecture
                           Internet
                               │
                    Application Load Balancer
                               │
                      Target Group (HTTP:80)
                               │
                   Auto Scaling Group (2 EC2)
                               │
                     EC2 Launch Template
                               │
                      Security Group (80,22)
                               │
        ┌─────────────────────────────────────────┐
        │                  VPC                    │
        │           10.0.0.0/16                   │
        │                                         │
        │   Public Subnet 1      Public Subnet 2  │
        │   10.0.1.0/24          10.0.2.0/24      │
        │                                         │
        └─────────────────────────────────────────┘
                               │
                    Internet Gateway
                               │
                        Route Table

☁️ AWS Services Used
AWS CloudFormation
Amazon VPC
Public Subnets
Internet Gateway
Route Table
Route Table Associations
Security Groups
Amazon EC2
EC2 Launch Template
Auto Scaling Group
Application Load Balancer (ALB)
Target Group
Listener

✨ Features
Infrastructure as Code (IaC)
Automated AWS infrastructure deployment
Multi-AZ networking
Public networking configuration
Secure inbound traffic using Security Groups
EC2 deployment through Launch Templates
Auto Scaling Group for high availability
Application Load Balancer for traffic distribution
Reusable CloudFormation template
CloudFormation Outputs for resource information

📖 CloudFormation Concepts Demonstrated
Resources
Parameters
Outputs
Ref
GetAtt
Stack Creation
Stack Updates
Infrastructure as Code (IaC)
Launch Templates
Auto Scaling Integration
Load Balancer Integration


🚀 Deployment Steps
1. Clone the Repository
git clone https://github.com/your-username/your-repository.git
2. Open AWS CloudFormation

AWS Console

↓

CloudFormation

↓

Create Stack

3. Upload the Template

Upload:

main.yaml
4. Provide Stack Details

Example:

Stack Name:
production-vpc-stack

Select:

Instance Type
Key Pair
Other parameters (if applicable)
5. Deploy

Click

Next
↓

Next
↓

Submit

CloudFormation provisions the complete infrastructure automatically.

📸 Expected Resources Created
VPC
Two Public Subnets
Internet Gateway
Route Table
Security Group
Launch Template
Auto Scaling Group
Application Load Balancer
Target Group
Listener

🎯 Learning Outcomes

Through this project, I gained hands-on experience with:

Infrastructure as Code using AWS CloudFormation
Designing AWS networking from code
Automating infrastructure deployment
Understanding CloudFormation intrinsic functions
Creating scalable infrastructure
Deploying production-style architectures
Managing infrastructure using reusable templates

🔮 Future Improvements

Planned enhancements include:

Conditions
Mappings
Join
Sub
Nested Stacks
Cross-Stack References
Deletion Policies
Stack Policies
Change Sets
Drift Detection
Private Subnets
NAT Gateway
Bastion Host
RDS Integration

👩‍💻 Author

Dhaneshwari Nerti

Aspiring Cloud & DevOps Engineer

AWS Cloud
Linux
Docker
Kubernetes
Terraform
CloudFormation
Python

⭐ If you found this project interesting, consider giving it a ⭐ on GitHub!
