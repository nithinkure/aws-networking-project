# Subnets Setup

## What is a Subnet?
A subnet is a smaller network inside your VPC.
Think of it like rooms inside your house — each room has a purpose.

## Types of Subnets
| Type | Purpose |
|---|---|
| Public Subnet | Faces internet · web servers live here |
| Private Subnet | Hidden from internet · databases live here |

## Subnet Details
| Name | CIDR | Type | Purpose |
|---|---|---|---|
| public-subnet-1 | 10.0.1.0/24 | Public | Web server · Nginx |
| private-subnet-1 | 10.0.2.0/24 | Private | App server · Node.js |

## Steps to Create Public Subnet
1. Go to VPC → Subnets → "Create subnet"
2. VPC: select `my-networking-vpc`
3. Name: `public-subnet-1`
4. Availability Zone: `us-east-1a`
5. IPv4 CIDR: `10.0.1.0/24`
6. Click "Create subnet"
7. Select subnet → Actions → "Modify auto-assign IP" → Enable

## Steps to Create Private Subnet
1. Go to VPC → Subnets → "Create subnet"
2. VPC: select `my-networking-vpc`
3. Name: `private-subnet-1`
4. Availability Zone: `us-east-1b`
5. IPv4 CIDR: `10.0.2.0/24`
6. Click "Create subnet"

## What /24 means
- `10.0.1.0/24` = 256 IP addresses
- First 3 numbers (10.0.1) are fixed
- Last number can change (0 to 255)

## Public vs Private
| Feature | Public | Private |
|---|---|---|
| Internet access | Yes | No |
| Has public IP | Yes | No |
| Used for | Web servers | Databases · backends |
| Security | Less strict | More strict |