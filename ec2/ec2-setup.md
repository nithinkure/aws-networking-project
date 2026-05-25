# EC2 Setup

## What is EC2?
EC2 (Elastic Compute Cloud) is a virtual server on AWS.
Think of it as renting a computer in Amazon's data center.

## EC2 Instances We Created
| Name | Subnet | Type | Purpose |
|---|---|---|---|
| web-server | public-subnet-1 | t2.micro | Nginx web server |
| app-server | private-subnet-1 | t2.micro | Node.js backend |
| bastion-host | public-subnet-1 | t2.micro | SSH jump box |

## Steps to Create Web Server
1. Go to EC2 → "Launch instance"
2. Name: `web-server`
3. OS: Ubuntu 22.04 LTS
4. Instance type: t2.micro (free tier)
5. Key pair: create or select existing
6. Network: `my-networking-vpc`
7. Subnet: `public-subnet-1`
8. Auto-assign public IP: Enable
9. Security group: `web-server-sg`
10. Click "Launch instance"

## Steps to Create App Server
1. Go to EC2 → "Launch instance"
2. Name: `app-server`
3. OS: Ubuntu 22.04 LTS
4. Instance type: t2.micro (free tier)
5. Key pair: same key pair
6. Network: `my-networking-vpc`
7. Subnet: `private-subnet-1`
8. Auto-assign public IP: Disable
9. Security group: `app-server-sg`
10. Click "Launch instance"

## Steps to Create Bastion Host
1. Go to EC2 → "Launch instance"
2. Name: `bastion-host`
3. OS: Ubuntu 22.04 LTS
4. Instance type: t2.micro (free tier)
5. Key pair: same key pair
6. Network: `my-networking-vpc`
7. Subne