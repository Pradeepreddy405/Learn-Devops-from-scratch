# AWS VPC Networking – EC2, Subnets, Route Tables, IGW & NAT Gateway

## 1. EC2 Instance
Amazon EC2 (Elastic Compute Cloud) provides virtual servers in AWS to run applications and workloads.

**Example:**
- Public EC2: Accessible from the internet (when configured with a public IP and appropriate security rules).
- Private EC2: Runs internal applications without direct internet access.

## 2. Subnets
A subnet is a logical division of a VPC's IP address range.

- **Public Subnet:** Hosts resources that need direct internet connectivity through an Internet Gateway.
- **Private Subnet:** Hosts resources that should not be directly accessible from the internet.

**Example:**
- Public subnet: `10.0.1.0/24`
- Private subnet: `10.0.2.0/24`

## 3. Route Tables
Route tables define where network traffic from a subnet should be directed.

- **Public Route Table:** Contains a route to the Internet Gateway.
- **Private Route Table:** Contains a route to the NAT Gateway for outbound internet access.

**Example:**
- Public: `0.0.0.0/0 → Internet Gateway`
- Private: `0.0.0.0/0 → NAT Gateway`

## 4. Internet Gateway (IGW)
An Internet Gateway enables communication between resources in a VPC and the public internet.

**Example:**
A public EC2 instance with a public IPv4 address can access the internet through an Internet Gateway when its route table and security rules allow it.

## 5. NAT Gateway
A Network Address Translation (NAT) Gateway allows instances in private subnets to initiate outbound internet connections without allowing unsolicited inbound internet connections.

**Example:**
A private EC2 instance can download software updates from the internet through a NAT Gateway located in a public subnet.

## 6. Architecture Example

| Component | Configuration |
|---|---|
| VPC | `10.0.0.0/16` |
| Public Subnet | `10.0.1.0/24` |
| Private Subnet | `10.0.2.0/24` |
| Public EC2 | Public subnet |
| Private EC2 | Private subnet |
| Public Route | `0.0.0.0/0 → IGW` |
| Private Route | `0.0.0.0/0 → NAT Gateway` |

## 7. Key Takeaways

- **EC2:** Virtual server.
- **Subnet:** Divides a VPC into smaller networks.
- **Route Table:** Controls traffic routing.
- **Internet Gateway:** Enables internet connectivity for public resources.
- **NAT Gateway:** Provides outbound internet access to private resources.

**Real-world use case:** Host a web server in a public subnet and an application server in a private subnet. Use a NAT Gateway to allow the private application server to download updates without exposing it directly to the internet.