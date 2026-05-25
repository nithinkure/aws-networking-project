# AWS Networking Project

A complete hands-on AWS networking project covering VPC, Subnets, Internet Gateway, Security Groups, and EC2 instances.

## Project Architecture
Internet
↓
Internet Gateway
↓
VPC (10.0.0.0/16)
├── Public Subnet (10.0.1.0/24)
│       └── Web Server EC2 (Nginx)
└── Private Subnet (10.0.2.0/24)
└── App Server EC2 (Node.js)

## What I Learned
- How to create a custom VPC
- How to create public and private subnets
- How to attach an Internet Gateway
- How to configure Route Tables
- How to set up Security Groups
- How to launch EC2 instances in correct subnets
- How to SSH using a Bastion Host

## Tools Used
| Tool | Purpose |
|---|---|
| AWS VPC | Custom private network |
| Subnets | Divide network into public/private |
| Internet Gateway | Connect VPC to internet |
| Route Tables | Direct network traffic |
| Security Groups | Firewall rules |
| EC2 | Virtual servers |
| Nginx | Web server |

## Steps
1. [VPC Setup](vpc/vpc-setup.md)
2. [Subnets Setup](subnets/subnets-setup.md)
3. [Security Groups](security-groups/security-groups-setup.md)
4. [EC2 Setup](ec2/ec2-setup.md)