# aws-3tier-architecture-project
AWS 3-Tier Architecture Project: Built a scalable AWS 3-tier architecture using VPC, EC2, S3, IAM, ALB, Auto Scaling, Route 53, ACM, CloudFront, Nginx, Node.js, and RDS (design/configuration), implementing secure networking, HTTPS, DNS routing, and private content delivery

## Overview
This project demonstrates the implementation of a scalable 3-Tier Architecture on AWS.

## Architecture

User
↓
External ALB
↓
Web Tier (EC2 + Nginx)
↓
Internal ALB
↓
Application Tier (Node.js + PM2)
↓
RDS MySQL

## Services Used

- Amazon VPC
- EC2
- S3
- IAM
- Systems Manager
- Application Load Balancer
- Auto Scaling Group
- Route 53
- ACM
- RDS MySQL

## Features

- Public and Private Subnets
- Multi-AZ Design
- Internal and External Load Balancers
- Secure Security Groups
- Node.js Application Deployment
- Nginx Reverse Proxy
- Auto Scaling Design
- HTTPS Ready Architecture

## Learning Outcomes

- VPC Design
- Network Security
- High Availability
- Application Deployment
- AWS Infrastructure Design
