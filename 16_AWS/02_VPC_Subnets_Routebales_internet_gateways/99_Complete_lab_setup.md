# AWS Cloud Networking – From Fundamentals to Hands-on Implementation

## Learning Objective

Understand how networking works in AWS from scratch, including IP addressing, CIDR notation, VPC architecture, subnets, Availability Zones, Regions, Internet Gateways, NAT Gateways, routing and high availability.

By the end of this module, you should be able to:

1. Understand public and private IP addressing.
2. Calculate and allocate CIDR ranges.
3. Design VPCs and divide them into subnets.
4. Understand AWS Regions, Availability Zones and physical data centers.
5. Understand how AWS connects networking resources internally.
6. Configure public and private subnets.
7. Launch EC2 instances in both public and private subnets.
8. Configure Internet Gateway and NAT Gateway.
9. Test internet connectivity from public and private instances.
10. Design a basic highly available AWS network architecture.

---

# MODULE 01 – IP ADDRESSING

## 1. What is an IP Address?

An IP address (Internet Protocol address) is a numerical address assigned to a device or network interface to identify it and enable communication over a network.

Think about an IP address like a house address.

If someone wants to deliver a package to your house, they need your address.

Similarly, if one computer wants to communicate with another computer, it needs the destination IP address.

Example:

- Server A: 192.168.1.10
- Server B: 192.168.1.20

Server A can communicate with Server B using its IP address, provided network connectivity and security rules allow it.

## 2. Types of IP Addresses

There are two major categories of IP addresses:

1. Public IP Address
2. Private IP Address

### 2.1 Public IP Address

A public IP address is globally routable on the internet.

It allows devices or services to communicate with other devices over the public internet.

Example:

- Public IP: 54.210.10.20

Real-world example:

Suppose you host a website on an EC2 instance.

Users from different geographical locations need to access your website.

Your EC2 instance can use a public IPv4 address to receive internet traffic.

Architecture:

Internet User → Public IP → Internet Gateway → EC2 Instance

Important points:

- Public IPv4 addresses must be globally unique while allocated.
- They are used for communication over the internet.
- AWS can automatically assign a public IPv4 address to an EC2 instance.
- An automatically assigned public IPv4 address can change when the instance is stopped and started.
- An Elastic IP provides a static public IPv4 address that you can associate with supported resources.

### 2.2 Private IP Address

A private IP address is used for communication within private networks.

These addresses are not globally routable over the public internet.

Examples of private IP ranges:

| Private IP Range | CIDR |
|---|---|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 |

Real-world example:

Suppose you have three application servers:

- Web Server: 10.0.1.10
- Application Server: 10.0.2.10
- Database Server: 10.0.3.10

The web server communicates with the application server using its private IP.

The application server communicates with the database server using its private IP.

These communications do not need to travel over the public internet.

Architecture:

Web Server → Application Server → Database Server

All communication happens through private networking, provided routing and security rules allow it.

### 2.3 Public IP vs Private IP

| Feature | Public IP | Private IP |
|---|---|---|
| Internet routable | Yes | No |
| Global uniqueness | Yes, while allocated | No |
| Used for | Internet communication | Internal communication |
| Example | 54.210.10.20 | 10.0.1.10 |
| Used inside VPC | Yes | Yes |
| Requires IGW for direct IPv4 internet access | Yes | No direct internet routing |

### 2.4 Important: Why Do We Need Both Public and Private IPs?

Consider an application with three layers:

1. Web Layer
2. Application Layer
3. Database Layer

A typical architecture:

Internet Users
      |
      |
Public IP
      |
      |
Internet Gateway
      |
      |
Web Server (Public Subnet)
      |
      | Private IP Communication
      |
Application Server (Private Subnet)
      |
      | Private IP Communication
      |
Database Server (Private Subnet)

Why this architecture?

**Web Server:**
- Needs to receive requests from internet users.
- Can have a public IP address.
- Runs in a public subnet.

**Application Server:**
- Needs to receive requests from the web server.
- Usually does not need direct internet access.
- Runs in a private subnet.

**Database Server:**
- Needs to receive database requests from the application server.
- Should not be directly accessible from the public internet.
- Runs in a private subnet.

This architecture reduces unnecessary internet exposure.

### Important clarification

A public subnet is not defined by the presence of a public IP address.

A subnet becomes public when its associated route table contains a route to an Internet Gateway.

An EC2 instance in that subnet additionally needs a public IPv4 address and appropriate security configuration for direct IPv4 internet communication.

A private subnet does not have a direct route to an Internet Gateway.

---

# MODULE 02 – CIDR NOTATION AND NETWORK ADDRESSING

## 1. What is CIDR?

CIDR stands for Classless Inter-Domain Routing.

CIDR notation represents an IP address range and indicates how many bits are used for the network portion.

Example:

10.0.0.0/16

Here:

- 10.0.0.0 represents the network address.
- /16 represents the network prefix length.
- The remaining 16 bits are available for host addresses.

IPv4 contains 32 bits.

Therefore:

32 - 16 = 16 host bits.

Total addresses:

2^16 = 65,536 addresses.

## 2. Understanding CIDR Examples

| CIDR | Total IP Addresses |
|---|---:|
| 10.0.0.0/8 | 16,777,216 |
| 10.0.0.0/16 | 65,536 |
| 10.0.0.0/20 | 4,096 |
| 10.0.0.0/24 | 256 |
| 10.0.0.0/25 | 128 |
| 10.0.0.0/26 | 64 |
| 10.0.0.0/27 | 32 |

Remember:

- Smaller prefix number = Larger network.
- Larger prefix number = Smaller network.

For example:

10.0.0.0/16 is larger than 10.0.0.0/24.

## 3. What is a VPC CIDR Range?

When creating a VPC, we allocate a CIDR range to define the private IP address space available inside that VPC.

Example:

VPC CIDR: 10.0.0.0/16

This gives us a large private address range.

We can divide this range into smaller networks called subnets.

## 4. What is Subnetting?

Subnetting means dividing a larger network into smaller networks.

Imagine:

VPC CIDR = 10.0.0.0/16

We can divide it into:

| Subnet | CIDR | Purpose |
|---|---|---|
| Public Subnet A | 10.0.1.0/24 | Web servers |
| Private Subnet A | 10.0.2.0/24 | Application servers |
| Public Subnet B | 10.0.3.0/24 | Web servers |
| Private Subnet B | 10.0.4.0/24 | Application servers |

Each /24 contains 256 total IPv4 addresses.

AWS reserves five IPv4 addresses in every subnet CIDR block, leaving 251 usable addresses in a /24 subnet.

## 5. How Does AWS Know Which Subnet Belongs to Which VPC?

Every VPC has a unique VPC ID.

Example:

| VPC | VPC ID | CIDR |
|---|---|---|
| Production | vpc-111 | 10.0.0.0/16 |
| Development | vpc-222 | 10.0.0.0/16 |

Both VPCs can use the same CIDR because they are separate networking environments.

AWS maintains isolated virtual networking environments for different VPCs.

However, overlapping CIDR ranges cause problems when connecting networks using VPC Peering, Transit Gateway or other routing arrangements.

Therefore, organizations plan their CIDR ranges before building large network architectures.

## 6. CIDR Allocation Strategy

Example enterprise network:

| Environment | CIDR |
|---|---|
| Production VPC | 10.0.0.0/16 |
| Development VPC | 10.1.0.0/16 |
| Testing VPC | 10.2.0.0/16 |
| Shared Services VPC | 10.3.0.0/16 |

This allocation makes it easier to connect different networks in the future.

## 7. CIDR Overlapping

Example:

VPC A: 10.0.0.0/16

VPC B: 10.0.1.0/24

These CIDR ranges overlap because 10.0.1.0/24 falls inside 10.0.0.0/16.

Example of non-overlapping ranges:

VPC A: 10.0.0.0/16

VPC B: 10.1.0.0/16

These ranges do not overlap.

---

# MODULE 03 – AWS REGION, AVAILABILITY ZONE AND DATA CENTER

## 1. What is an AWS Region?

An AWS Region is a geographical area where AWS operates its cloud infrastructure.

Examples:

| Region | Region Code |
|---|---|
| Mumbai | ap-south-1 |
| Hyderabad | ap-south-2 |
| Singapore | ap-southeast-1 |
| US East (N. Virginia) | us-east-1 |
| Frankfurt | eu-central-1 |

When creating a VPC, we select an AWS Region.

For example:

We select Mumbai (ap-south-1).

Our VPC is created inside the Mumbai Region.

Important:

A VPC is a regional resource. Its subnets are created inside individual Availability Zones within that Region.

## 2. What is an Availability Zone?

An Availability Zone (AZ) is one or more physically separate data centers within an AWS Region.

AWS designs Availability Zones to provide independent infrastructure and fault isolation.

For example:

Mumbai Region:

- ap-south-1a
- ap-south-1b
- ap-south-1c

These are Availability Zone names visible to AWS customers.

Important:

Availability Zone names can map to different physical zones across different AWS accounts. Do not assume that ap-south-1a in two accounts necessarily represents the same physical location.

## 3. What is a Data Center?

A data center is a physical facility that contains infrastructure such as:

- Physical servers
- Storage systems
- Network equipment
- Power infrastructure
- Cooling systems
- Physical security systems

AWS operates data centers inside Availability Zones.

An Availability Zone can contain more than one data center.

## 4. Understand the Relationship

Geographical hierarchy:

AWS Cloud
   |
   |
AWS Region (Mumbai)
   |
   |----------------------|
   |                      |
Availability Zone A   Availability Zone B
   |                      |
Data Center(s)        Data Center(s)

A Region contains multiple Availability Zones.

An Availability Zone contains one or more data centers.

## 5. How Are Availability Zones Connected Internally?

An important question:

If we create a VPC in Mumbai and create subnets in two different Availability Zones, how do these subnets communicate?

AWS provides private networking connectivity between Availability Zones within a Region.

For example:

VPC: 10.0.0.0/16

AZ-A:
- Public Subnet: 10.0.1.0/24
- Private Subnet: 10.0.2.0/24

AZ-B:
- Public Subnet: 10.0.3.0/24
- Private Subnet: 10.0.4.0/24

The VPC automatically has a local route for its IPv4 CIDR.

This local route allows communication between subnets in the VPC, subject to security rules and network ACLs.

We do not need VPC Peering to communicate between subnets of the same VPC.

Important:

The subnets are associated with individual Availability Zones, but they belong to the same regional VPC.

## 6. What Happens If One Availability Zone Fails?

Consider this architecture:

AZ-A:
- EC2 Instance A

AZ-B:
- EC2 Instance B

Both instances run the same application.

If AZ-A experiences an infrastructure failure, the application running in AZ-B can continue serving requests, assuming the application and its dependencies are healthy.

This is called High Availability.

However, AWS does not automatically move an EC2 instance from one Availability Zone to another.

We need to design redundancy using multiple instances, load balancing, replicated data and appropriate failover mechanisms.

## 7. High Availability Architecture

Example:

                 INTERNET
                     |
                     |
              Application Load Balancer
                     |
             ---------------------
             |                   |
             |                   |
           AZ-A                 AZ-B
             |                   |
       Web EC2 - A          Web EC2 - B
             |                   |
       App EC2 - A          App EC2 - B
             |                   |
             ---------------------
                     |
                Database Layer
                     |
               Multi-AZ Database

For a typical AWS application:

- Application Load Balancer distributes traffic across healthy targets.
- EC2 instances run in multiple AZs.
- Database services use appropriate replication and failover configurations.
- Monitoring detects infrastructure or application failures.

## 8. High Availability vs Disaster Recovery

These are related but different concepts.

### High Availability

High Availability aims to keep an application operational when an individual component or Availability Zone fails.

Example:

If AZ-A fails, AZ-B continues handling application traffic.

### Disaster Recovery

Disaster Recovery (DR) focuses on recovering an application after a major failure.

For example:

Suppose an entire AWS Region becomes unavailable.

We can maintain recovery infrastructure in another Region.

Example:

Primary Region: Mumbai (ap-south-1)

Disaster Recovery Region: Singapore (ap-southeast-1)

DR architecture can include:

- Cross-region backups.
- Database replication.
- Infrastructure as Code.
- Application images and deployment artifacts.
- DNS failover.
- Recovery procedures.

Important DR concepts:

**RTO (Recovery Time Objective):** How long the application can remain unavailable before it must be restored.

**RPO (Recovery Point Objective):** How much data loss, measured in time, the business can tolerate.

Multi-AZ architecture is not a complete substitute for cross-region disaster recovery.

---

# MODULE 04 – AWS VPC NETWORKING COMPONENTS

## 1. What is a VPC?

VPC stands for Virtual Private Cloud.

It is a logically isolated virtual network inside AWS.

When creating a VPC, we define:

- IPv4 CIDR range.
- Optional IPv6 CIDR range.
- Networking configuration.

Inside a VPC, we can create:

- Subnets
- Route Tables
- Internet Gateways
- NAT Gateways
- Network Interfaces
- Security Groups
- Network ACLs

## 2. What is a Subnet?

A subnet is a smaller IP network inside a VPC.

Subnets are associated with individual Availability Zones.

There are two common subnet designs:

### Public Subnet

A public subnet has an associated route table with a route to an Internet Gateway.

Example:

Destination: 0.0.0.0/0

Target: Internet Gateway

Instances also need public IPv4 addresses for direct public IPv4 internet connectivity.

### Private Subnet

A private subnet does not have a direct route to an Internet Gateway.

It can still communicate with other networks using routes configured for those networks.

For outbound internet access, it commonly uses a NAT Gateway.

## 3. What is a Route Table?

A route table contains rules that determine where network traffic should go.

Example:

| Destination | Target |
|---|---|
| 10.0.0.0/16 | local |
| 0.0.0.0/0 | igw-xxxxxxxx |

The first route allows communication within the VPC.

The second route directs other IPv4 traffic towards the Internet Gateway.

A route table belongs to a VPC and can be associated with multiple subnets.

Every subnet uses one route table at a time.

If no explicit association exists, it uses the VPC's main route table.

## 4. What is an Internet Gateway?

An Internet Gateway (IGW) enables communication between a VPC and the internet.

Important:

- An IGW is created separately.
- It must be attached to a VPC.
- It is not directly attached to a subnet.
- A route table must contain a route pointing to the IGW.
- Public IPv4 connectivity also requires a public IP address and appropriate security rules.

Example:

0.0.0.0/0 → Internet Gateway

## 5. What is a NAT Gateway?

NAT stands for Network Address Translation.

A NAT Gateway allows instances in a private subnet to initiate connections to the internet without allowing unsolicited internet connections directly to those instances.

Example:

Private EC2 Instance
       |
       |
Private Route Table
       |
       |
NAT Gateway
       |
       |
Internet Gateway
       |
       |
Internet

Example use cases:

- Download software packages.
- Install operating system updates.
- Download application dependencies.
- Access external APIs.

Important:

A NAT Gateway does not give a private EC2 instance a public IP address.

It provides outbound internet connectivity through address translation.

A public NAT Gateway is placed in a public subnet, configured with an Elastic IP and routed through an Internet Gateway.

## 6. Public Subnet vs Private Subnet

| Feature | Public Subnet | Private Subnet |
|---|---|---|
| Direct IGW route | Yes | No |
| Public IPv4 on EC2 | Needed for direct IPv4 internet access | Normally not used |
| Internet access | Through IGW | Through NAT Gateway, if configured |
| Common usage | Load balancers, bastion hosts | Application servers, databases |
| Direct inbound internet access | Possible with public IP and security rules | Not directly through IGW |

---

# MODULE 05 – HANDS-ON LAB: BUILD A CUSTOM AWS VPC

## Lab Objective

Build a custom AWS network manually using the AWS Management Console.

We will create:

1. Custom VPC.
2. Public subnets.
3. Private subnets.
4. Public route table.
5. Private route tables.
6. Internet Gateway.
7. NAT Gateways.
8. EC2 instances.
9. Internet connectivity testing.

We will use two Availability Zones to understand high availability.

## 1. Architecture Design

Region: Mumbai (ap-south-1)

VPC CIDR:

10.0.0.0/16

### Subnet Allocation

| Subnet | Availability Zone | CIDR | Type |
|---|---|---|---|
| Public-A | AZ-A | 10.0.1.0/24 | Public |
| Private-A | AZ-A | 10.0.2.0/24 | Private |
| Public-B | AZ-B | 10.0.3.0/24 | Public |
| Private-B | AZ-B | 10.0.4.0/24 | Private |

### Route Table Allocation

Public Route Table:

| Destination | Target |
|---|---|
| 10.0.0.0/16 | local |
| 0.0.0.0/0 | Internet Gateway |

Private Route Table A:

| Destination | Target |
|---|---|
| 10.0.0.0/16 | local |
| 0.0.0.0/0 | NAT Gateway A |

Private Route Table B:

| Destination | Target |
|---|---|
| 10.0.0.0/16 | local |
| 0.0.0.0/0 | NAT Gateway B |

For this highly available design, each NAT Gateway is placed in a public subnet in its respective AZ.

### Complete Architecture

                        INTERNET
                            |
                            |
                     INTERNET GATEWAY
                            |
                   --------------------
                   |                  |
                  AZ-A                AZ-B
                   |                  |
             Public Subnet A    Public Subnet B
              10.0.1.0/24       10.0.3.0/24
                   |                  |
                NAT-A              NAT-B
                   |                  |
             Private Subnet A   Private Subnet B
              10.0.2.0/24       10.0.4.0/24
                   |                  |
                App EC2 A          App EC2 B

Both Availability Zones belong to the same VPC.

## 2. Step 1 – Create a Custom VPC

AWS Console:

VPC → Your VPCs → Create VPC

Choose:

- Resources to create: VPC only
- Name: Production-VPC
- IPv4 CIDR: 10.0.0.0/16
- Tenancy: Default

Click Create VPC.

### Verification

Check:

- VPC status is Available.
- CIDR is 10.0.0.0/16.
- VPC has a unique VPC ID.

## 3. Step 2 – Create Public Subnet A

Navigate to:

VPC → Subnets → Create subnet.

Choose:

- VPC: Production-VPC
- Subnet name: Public-Subnet-A
- Availability Zone: ap-south-1a (select an available AZ)
- IPv4 CIDR: 10.0.1.0/24

Create subnet.

Repeat for Public-Subnet-B:

- CIDR: 10.0.3.0/24
- Availability Zone: Another AZ in Mumbai.

## 4. Step 3 – Create Private Subnets

Create Private-Subnet-A:

- VPC: Production-VPC
- Availability Zone: Same AZ as Public-Subnet-A
- CIDR: 10.0.2.0/24

Create Private-Subnet-B:

- VPC: Production-VPC
- Availability Zone: Same AZ as Public-Subnet-B
- CIDR: 10.0.4.0/24

### Verification

Navigate to:

VPC → Subnets

Verify that all four subnets belong to Production-VPC and are in the intended Availability Zones.

## 5. Step 4 – Create an Internet Gateway

Navigate to:

VPC → Internet Gateways → Create Internet Gateway.

Name:

Production-IGW

Click Create Internet Gateway.

Next:

Select the Internet Gateway → Actions → Attach to a VPC.

Choose:

Production-VPC.

### Verification

Check that the IGW state is Attached.

## 6. Step 5 – Create Public Route Table

Navigate to:

VPC → Route Tables → Create route table.

Name:

Public-RT

VPC:

Production-VPC

Create route table.

Select Public-RT → Routes → Edit routes.

Add:

Destination: 0.0.0.0/0

Target: Internet Gateway → Production-IGW.

Save changes.

The local route should already exist.

## 7. Step 6 – Associate Public Subnets

Select Public-RT.

Go to:

Subnet associations → Edit subnet associations.

Select:

- Public-Subnet-A
- Public-Subnet-B

Save associations.

Now both public subnets use Public-RT.

## 8. Step 7 – Create Private Route Tables

Create:

Private-RT-A

VPC: Production-VPC.

Create:

Private-RT-B

VPC: Production-VPC.

Associate:

- Private-RT-A → Private-Subnet-A
- Private-RT-B → Private-Subnet-B

Do not add an IGW route to these route tables.

The NAT Gateway routes will be added after creating the NAT Gateways.

## 9. Step 8 – Create NAT Gateway A and B

Navigate to:

VPC → NAT Gateways → Create NAT Gateway.

For NAT Gateway A:

- Name: NAT-A
- Subnet: Public-Subnet-A
- Connectivity type: Public
- Allocate an Elastic IP.

Create NAT Gateway.

Repeat for NAT Gateway B:

- Name: NAT-B
- Subnet: Public-Subnet-B
- Connectivity type: Public
- Allocate another Elastic IP.

Wait until both NAT Gateways become Available.

Important: NAT Gateways have hourly and data-processing charges. Two NAT Gateways provide better AZ-level resilience but cost more than one. Monitor your AWS billing and delete them when the lab is finished.

## 10. Step 9 – Configure Private Route Tables

Open Private-RT-A.

Go to Routes → Edit routes.

Add:

Destination: 0.0.0.0/0

Target: NAT-A.

Save.

Now open Private-RT-B.

Add:

Destination: 0.0.0.0/0

Target: NAT-B.

Save.

Our routing is now configured.

## 11. Step 10 – Launch a Public EC2 Instance

Navigate to:

EC2 → Instances → Launch Instance.

Configuration:

- Name: Public-EC2
- AMI: Amazon Linux 2023
- Instance type: t3.micro (subject to account availability and pricing)
- Network: Production-VPC
- Subnet: Public-Subnet-A
- Auto-assign public IP: Enable
- Security Group: Public-EC2-SG

Security Group inbound rules:

| Type | Port | Source |
|---|---:|---|
| SSH | 22 | Your public IP/32 |

For outbound rules, allow the traffic required by your test.

Launch instance.

### Verification

Check:

- Instance is running.
- Private IP is assigned.
- Public IPv4 address is assigned.
- Instance is in Public-Subnet-A.

Connect using SSH.

Test:

```bash
ping -c 4 8.8.8.8
```

Note: ICMP traffic may be blocked by security rules or the destination. A failed ping alone does not prove internet connectivity is broken.

Better test:

```bash
curl -I https://aws.amazon.com
```

If successful, the instance has outbound HTTPS connectivity.

## 12. Step 11 – Launch a Private EC2 Instance

Launch another EC2 instance.

Configuration:

- Name: Private-EC2
- AMI: Amazon Linux 2023
- Instance type: t3.micro (subject to availability and pricing)
- Network: Production-VPC
- Subnet: Private-Subnet-A
- Auto-assign public IP: Disable
- Security Group: Private-EC2-SG

Do not configure an inbound SSH rule from the internet.

For this lab, configure SSH access from the Public-EC2 security group if you intend to use the public EC2 instance as a bastion host. Alternatively, use AWS Systems Manager Session Manager with the required IAM role, SSM connectivity and agent configuration.

Launch instance.

### Verification

Check:

- Instance is running.
- Private IP is assigned.
- Public IPv4 address is not assigned.
- Instance is in Private-Subnet-A.

## 13. Step 12 – Test Private EC2 Internet Connectivity

Connect to Private-EC2 using your chosen private access method.

Execute:

```bash
curl -I https://aws.amazon.com
```

Expected:

The private instance should be able to establish an outbound HTTPS connection through:

Private EC2 → Private Route Table → NAT Gateway A → Internet Gateway → Internet.

Remember:

The private EC2 instance does not receive a public IP address.

The NAT Gateway performs the necessary address translation for internet communication.

Also verify that an unsolicited inbound internet connection to the private EC2 instance is not possible through this NAT Gateway.

---

# MODULE 06 – UNDERSTANDING TRAFFIC FLOW

## Scenario 1: Public EC2 Accessing the Internet

Traffic flow:

Public EC2
   |
   |
Public Route Table
   |
   |
Internet Gateway
   |
   |
Internet

Requirements:

- Public subnet route to IGW.
- Public IPv4 address or Elastic IP.
- Appropriate security group rules.
- Network ACLs and operating system firewall must permit traffic.

## Scenario 2: Private EC2 Accessing the Internet

Traffic flow:

Private EC2
   |
   |
Private Route Table
   |
   |
NAT Gateway
   |
   |
Public Subnet
   |
   |
Internet Gateway
   |
   |
Internet

Requirements:

- Private route table points to NAT Gateway.
- NAT Gateway is in a public subnet.
- NAT Gateway has an Elastic IP.
- Public subnet route table points to IGW.
- Appropriate security and network ACL rules.

## Scenario 3: Private EC2 Communicating with Another Private EC2

Example:

Application Server: 10.0.2.10

Database Server: 10.0.4.10

Traffic flow:

Application EC2
   |
   |
VPC Local Route
   |
   |
Database EC2

No public internet connection is required for this communication.

Security groups and network ACLs must still permit the traffic.

---

# MODULE 07 – HIGH AVAILABILITY EXTENSION

## 1. What If NAT Gateway A Fails?

In our design:

- Private-Subnet-A uses NAT-A.
- Private-Subnet-B uses NAT-B.

If NAT-A fails, private instances in AZ-A may lose outbound internet access.

However, NAT-B continues working for AZ-B.

The application can continue operating if its required services are healthy and redundant across AZs.

## 2. What If an Entire AZ Fails?

If AZ-A fails:

- EC2 instances in AZ-A may become unavailable.
- NAT-A may become unavailable.
- Resources in AZ-B can continue operating.
- The load balancer can route traffic to healthy instances in AZ-B.

This is why distributing application resources across multiple AZs is important.

## 3. What If the Entire Region Fails?

A second Region is needed for a stronger disaster recovery design.

Example:

Primary Region: Mumbai

DR Region: Singapore

Possible components:

- Application infrastructure in both Regions.
- Cross-region backups.
- Database replication.
- Infrastructure deployment through Terraform.
- Route 53 failover or another traffic-management solution.
- Documented recovery procedures.

---

# MODULE 08 – TROUBLESHOOTING CHECKLIST

When an EC2 instance cannot access the internet, verify the following.

### Public EC2 troubleshooting

- Is the instance in the correct VPC?
- Is it in a public subnet?
- Does its route table contain 0.0.0.0/0 → IGW?
- Is the IGW attached to the VPC?
- Does the instance have a public IP?
- Are security group rules correct?
- Are network ACL rules correct?
- Is the operating system firewall allowing traffic?

### Private EC2 troubleshooting

- Is the instance in the correct private subnet?
- Is the correct private route table associated?
- Does the route table contain 0.0.0.0/0 → NAT Gateway?
- Is the NAT Gateway Available?
- Is the NAT Gateway in a public subnet?
- Does the public subnet route table point to the IGW?
- Does the NAT Gateway have an Elastic IP?
- Are security groups and network ACLs allowing traffic?
- Does DNS resolution work?

---

# MODULE 09 – IMPORTANT INTERVIEW QUESTIONS

1. What is an IP address?
2. What is the difference between public and private IP addresses?
3. Why do we need private IP addresses?
4. What is CIDR notation?
5. What does /16 represent?
6. How many addresses are available in a /24 subnet?
7. What is subnetting?
8. Can two AWS VPCs have the same CIDR range?
9. What is CIDR overlapping?
10. Why do overlapping CIDRs cause problems with VPC Peering?
11. What is a VPC?
12. What is a subnet?
13. What is the difference between a public subnet and a private subnet?
14. What makes a subnet public?
15. What is a route table?
16. What is the local route in a VPC?
17. What is an Internet Gateway?
18. Is an Internet Gateway attached to a subnet or a VPC?
19. What is a NAT Gateway?
20. How does a private EC2 instance access the internet?
21. What is the difference between an Internet Gateway and a NAT Gateway?
22. What is an Availability Zone?
23. What is an AWS Region?
24. What is a data center?
25. How do multiple Availability Zones communicate inside a VPC?
26. What happens if an Availability Zone fails?
27. What is High Availability?
28. What is Disaster Recovery?
29. What is RTO?
30. What is RPO?
31. What is the difference between Multi-AZ and Multi-Region architecture?
32. What happens when an EC2 instance in a public subnet loses its public IP?
33. Can a private subnet communicate with a public subnet?
34. Can a public subnet communicate with a private subnet?
35. What is the difference between a Security Group and a Network ACL?

---



## Final Learning Principle

Do not just memorize AWS networking definitions.

For every AWS networking component, follow this process:

**Understand → Create → Associate → Configure → Test → Troubleshoot → Document**

If you cannot explain why an EC2 instance can access the internet, how its route table works, and why a private instance needs a NAT Gateway, you have not fully understood the networking architecture yet.

Your goal is to build and troubleshoot the architecture independently, without depending on the AWS VPC wizard.