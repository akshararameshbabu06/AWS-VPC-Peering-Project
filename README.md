# AWS VPC Peering Project

## Design and Implementation of Secure Communication Between Two AWS VPCs Using VPC Peering

### Project Details
- **Student:** Akshara Ramesh Babu
- **Institution:** Panimalar Engineering College
- **Department:** Artificial Intelligence and Data Science
- **Year:** Second Year
- **Cloud Platform:** Amazon Web Services (AWS)
- **Region:** Asia Pacific (Sydney) – `ap-southeast-2`

## Project Overview
This project demonstrates the configuration of two Amazon Virtual Private Clouds (VPCs) and the use of VPC Peering to enable private communication between them.

The project includes VPC creation, subnet configuration, route tables, security groups, EC2 instances, and a bastion host.

## Objectives
- Create two VPCs with non-overlapping CIDR blocks.
- Configure public and private subnets.
- Establish a VPC Peering connection.
- Configure route tables for private communication.
- Deploy EC2 instances.
- Apply security-group rules to control network access.
- Explore secure access and connectivity troubleshooting.

## AWS Architecture

| Resource | Name | CIDR / Address |
|---|---|---|
| VPC A | ewb-vpc-a | 10.10.0.0/16 |
| VPC B | ewb-vpc-b | 10.20.0.0/16 |
| Public Subnet | ewb-a-public | 10.10.1.0/24 |
| Private Subnet A | ewb-a-private | 10.10.2.0/24 |
| Private Subnet B | ewb-b-private | 10.20.1.0/24 |

## EC2 Instances

| Instance | Private IP | Role |
|---|---|---|
| ewb-bastion | 10.10.1.10 | Bastion Host |
| ewb-app-a | 10.10.2.10 | Private Application Instance |
| ewb-app-b | 10.20.1.120 | Private Application Instance |

## Technologies Used
- Amazon VPC
- VPC Peering
- Amazon EC2
- Internet Gateway
- Route Tables
- Security Groups
- Amazon Linux 2023
- SSH and ICMP

## Implementation Summary
1. Created two VPCs with separate IPv4 CIDR blocks.
2. Created the required public and private subnets.
3. Attached an Internet Gateway to VPC A.
4. Launched a bastion host and two private EC2 instances.
5. Created and activated the VPC Peering connection.
6. Configured route-table entries for communication between the VPCs.
7. Configured security groups to restrict SSH and ICMP traffic.
8. Performed SSH access troubleshooting using an EC2 Instance Connect Endpoint.

## Current Validation Status
The VPC Peering connection was verified in the Active state, and the AWS network resources and security configurations were reviewed. SSH connectivity to App-A through the EC2 Instance Connect Endpoint remained unresolved during the recorded implementation session. Therefore, successful end-to-end ping communication has not been claimed.

## Project Report
The detailed project report is available in this repository:

**Akshara_Ramesh_Babu_EWB_VPC_Peering_Report.pdf**

## Learning Outcomes
- Understanding AWS VPC architecture.
- Learning public and private subnet configuration.
- Understanding VPC Peering and route tables.
- Applying security-group rules.
- Learning bastion-host access and AWS connectivity troubleshooting.

## Author
**Akshara Ramesh Babu**  
Artificial Intelligence and Data Science  
Panimalar Engineering College
