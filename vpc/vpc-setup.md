# VPC Setup

## What is a VPC?
VPC (Virtual Private Cloud) is your own private network on AWS.
Think of it as your own house — you control who comes in and out.

## VPC Details
| Setting | Value |
|---|---|
| Name | my-networking-vpc |
| IPv4 CIDR | 10.0.0.0/16 |
| Region | us-east-1 |
| Tenancy | Default |

## Steps to Create VPC
1. Go to AWS Console → search VPC
2. Click "Create VPC"
3. Select "VPC only"
4. Name: `my-networking-vpc`
5. IPv4 CIDR: `10.0.0.0/16`
6. Click "Create VPC"

## What CIDR means
- `10.0.0.0/16` = 65,536 IP addresses available
- First 2 numbers (10.0) are fixed
- Last 2 numbers can change (0.0 to 255.255)

## Internet Gateway
- Created and attached to VPC
- Allows traffic from internet to enter VPC
- Without IGW — no internet access

## Route Table
| Destination | Target |
|---|---|
| 10.0.0.0/16 | local |
| 0.0.0.0/0 | Internet Gateway |