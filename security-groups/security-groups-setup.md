# Security Groups Setup

## What is a Security Group?
A Security Group is a virtual firewall for your EC2 instances.
Think of it as a bouncer at a club — controls who gets in and out.

## Security Groups We Created
### 1. Web Server Security Group
| Type | Protocol | Port | Source | Purpose |
|---|---|---|---|---|
| SSH | TCP | 22 | My IP | Remote access |
| HTTP | TCP | 80 | 0.0.0.0/0 | Web traffic |
| HTTPS | TCP | 443 | 0.0.0.0/0 | Secure web traffic |

### 2. App Server Security Group
| Type | Protocol | Port | Source | Purpose |
|---|---|---|---|---|
| SSH | TCP | 22 | Public Subnet | From bastion host only |
| Custom TCP | TCP | 3000 | Public Subnet | Node.js backend |

### 3. Bastion Host Security Group
| Type | Protocol | Port | Source | Purpose |
|---|---|---|---|---|
| SSH | TCP | 22 | My IP | Only my IP can SSH |

## Steps to Create Security Group
1. Go to VPC → Security Groups → "Create security group"
2. Name: `web-server-sg`
3. VPC: select `my-networking-vpc`
4. Add inbound rules
5. Click "Create security group"

## Key Concepts
| Concept | Explanation |
|---|---|
| Inbound rules | Controls incoming traffic |
| Outbound rules | Controls outgoing traffic |
| Stateful | If inbound allowed, outbound auto allowed |
| Source | Where traffic comes from |

## Security Group vs NACL
| Feature | Security Group | NACL |
|---|---|---|
| Level | Instance level | Subnet level |
| State | Stateful | Stateless |
| Rules | Allow only | Allow and Deny |
| Default | Deny all inbound | Allow all |