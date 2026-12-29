# QuickLoan-AWS-Project
Scalable QuickLoan Web Application deployed on AWS using EC2, RDS, S3, ALB, Auto Scaling and CloudWatch.
# QuickLoan – Scalable Web Application Deployment on AWS

## Project Overview

QuickLoan is a scalable cloud-based loan application web platform deployed on Amazon Web Services (AWS).

The application allows users to explore different loan products and submit loan applications through a web interface. It uses PHP for backend processing, HTML, CSS, and JavaScript for the frontend, and Amazon RDS MySQL for database management.

The infrastructure is designed using AWS services such as VPC, EC2, Application Load Balancer, Auto Scaling, S3, CloudWatch, and SNS to provide scalability, availability, security, and monitoring.

## Architecture Diagram

![QuickLoan AWS Architecture](Architecture/architecture-diagram.png)

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML, CSS, JavaScript | Frontend Development |
| PHP 8.2 | Backend Development |
| Nginx | Web Server |
| MySQL | Database |
| Amazon VPC | Network Isolation |
| Amazon EC2 | Application Hosting |
| Amazon RDS | Managed Database |
| Amazon S3 | Static Image Storage |
| Application Load Balancer | Traffic Distribution |
| Auto Scaling Group | Automatic Scaling |
| Amazon CloudWatch | Infrastructure Monitoring |
| Amazon SNS | Email Notifications |
| Amazon Machine Image | Instance Configuration Template |
| Internet Gateway | Internet Connectivity |
| NAT Gateway | Private Subnet Outbound Connectivity |

## AWS Architecture

The project follows a multi-tier cloud architecture.

### 1. Networking – Amazon VPC
- Created a custom VPC for isolated networking.
- Configured public and private subnets across multiple Availability Zones.
- Configured Internet Gateway and NAT Gateway.
- Created public and private route tables.
- Configured Security Groups to control network traffic.

### 2. Compute – Amazon EC2
- Launched EC2 instances using Amazon Linux 2023.
- Configured a Jump Server for secure SSH access.
- Deployed the PHP application using Nginx and PHP-FPM.
- Created a custom AMI for application server replication.

### 3. Database – Amazon RDS
- Created an Amazon RDS MySQL database in a private subnet.
- Configured database connectivity from the application server.
- Created the QuickLoan database and applications table.
- Verified application data storage.

### 4. Storage – Amazon S3
- Created an S3 bucket for static image assets.
- Uploaded application images and logo.
- Integrated S3 image URLs into the application.

### 5. Load Balancing – Application Load Balancer
- Created an Application Load Balancer.
- Configured a Target Group with EC2 instances.
- Enabled health checks.
- Distributed incoming HTTP traffic across application instances.

### 6. Auto Scaling
- Created a Launch Template using a custom AMI.
- Configured an Auto Scaling Group.
- Set minimum and desired capacity to 2 instances.
- Configured scaling policies to add or remove instances based on CPU utilization.

### 7. Monitoring – CloudWatch & SNS
- Configured CloudWatch alarms for EC2 CPU utilization.
- Created scale-out and scale-in monitoring conditions.
- Integrated SNS for automated email notifications.
- Verified alarm notifications.

## Application Workflow

1. Users access the QuickLoan application through a web browser.
2. Requests reach the Application Load Balancer.
3. The ALB forwards traffic to healthy EC2 instances managed by the Auto Scaling Group.
4. EC2 instances process requests using Nginx and PHP.
5. Static images are served from Amazon S3.
6. Loan application details are stored in Amazon RDS MySQL.
7. CloudWatch monitors infrastructure metrics.
8. SNS sends email notifications when configured alarm conditions are triggered.

## Project Directory Structure

```text
QuickLoan-AWS-Project/
│
├── includes/
│   └── Database connection and PHP configuration
│
├── nginx/
│   └── Nginx configuration files
│
├── public/
│   ├── index.html
│   ├── apply.php
│   ├── submit_application.php
│   ├── style.css
│   └── images/
│
├── Architecture/
│   └── architecture-diagram.png
│
├── Screenshots/
│
└── README.md
```

## Key Features

- Scalable AWS cloud infrastructure.
- Multi-AZ application load balancing.
- Automatic EC2 instance scaling.
- Secure database deployment in a private subnet.
- Centralized static asset storage using S3.
- Secure administrative access using a Jump Server.
- Infrastructure monitoring using CloudWatch.
- Automated email alerts using SNS.

## Learning Outcomes

Through this project, I gained practical experience in:

- AWS infrastructure provisioning and configuration.
- VPC networking and subnet management.
- EC2 application deployment.
- RDS MySQL database integration.
- Application Load Balancer configuration.
- Auto Scaling and AMI creation.
- S3 static asset hosting.
- CloudWatch monitoring and SNS notifications.
- End-to-end application deployment and testing.

## Author

**Mayur Bhagwan Khaire**

AWS Cloud Project – QuickLoan

## Disclaimer

This project was developed for learning and practical demonstration purposes. Sensitive information such as database credentials, private keys, and AWS access keys must not be committed to this repository.
