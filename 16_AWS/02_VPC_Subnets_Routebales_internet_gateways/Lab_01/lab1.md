# AWS Custom VPC – Public & Private Subnets with Internet Gateway

## 1. Project Overview

In this hands-on lab, we create a custom Virtual Private Cloud (VPC) in AWS and configure public and private subnets, route tables, and an Internet Gateway (IGW).

We then launch an Amazon EC2 instance inside the public subnet and verify internet connectivity using Linux commands.

**Project objective:**

- Create a custom VPC.
- Understand and configure IPv4 CIDR ranges.
- Create public and private subnets.
- Configure route tables and subnet associations.
- Create and attach an Internet Gateway.
- Launch an EC2 instance in the public subnet.
- Verify internet connectivity using `ping` and `yum update`.

---

## 2. AWS Infrastructure Details

### AWS Environment

| Property | Configuration |
|---|---|
| Cloud Provider | Amazon Web Services |
| Region | us-east-1 (N. Virginia) |
| VPC Type | Custom VPC |
| Operating System | Amazon Linux 2023 |
| Networking | IPv4 |

### 2.1 VPC Configuration

| Property | Value |
|---|---|
| VPC Name | Cloud_Automation |
| VPC ID | vpc-02b776cbc4c3c02a5 |
| IPv4 CIDR | 10.0.0.0/16 |
| State | Available |
| Region | us-east-1 |

### 2.2 Subnet Configuration

We divided the VPC CIDR range into two subnets.

| Property | Public Subnet | Private Subnet |
|---|---|---|
| Name | Cloud_Automation_public_Subnet | Cloud_Automation_private_subnet |
| Subnet ID | subnet-05a1a3c2634d7e41f | subnet-0322e590a9f72a0dc |
| IPv4 CIDR | 10.0.0.0/17 | 10.0.128.0/17 |
| Availability Zone | us-east-1d | us-east-1d |
| Total IP addresses | 32,768 | 32,768 |
| AWS usable IPs | 32,763 | 32,763 |

### 2.3 Subnet CIDR Calculation

Parent VPC:

`10.0.0.0/16`

We divided it into two equal `/17` subnets.

**Public subnet:**

- Network: 10.0.0.0/17
- Subnet mask: 255.255.128.0
- IP range: 10.0.0.0 – 10.0.127.255
- Total IP addresses: 32,768
- AWS usable IP addresses: 32,763

**Private subnet:**

- Network: 10.0.128.0/17
- Subnet mask: 255.255.128.0
- IP range: 10.0.128.0 – 10.0.255.255
- Total IP addresses: 32,768
- AWS usable IP addresses: 32,763

Both subnet CIDR ranges are non-overlapping and belong to the parent VPC.

---

## 3. Internet Gateway Configuration

| Property | Value |
|---|---|
| Name | Cloud_automation_IGW |
| Internet Gateway ID | igw-0275026f7db7c17e5 |
| Purpose | Connect the VPC to the internet |

An Internet Gateway is a horizontally scaled, redundant, and highly available VPC component that enables communication between a VPC and the internet.

**Important:** Creating an Internet Gateway is not sufficient. We must attach it to the VPC and configure an appropriate route in the route table.

---

## 4. Route Table Configuration

| Property | Value |
|---|---|
| Route Table Name | Cloud_automation_Route_tables |
| Route Table ID | rtb-03fe8af7d8374c0fa |
| VPC | Cloud_Automation |
| Associated Subnets | Public and Private |

### Understanding Route Tables

A route table contains rules that determine where network traffic from associated subnets should be directed.

For this lab, the expected routes for public internet connectivity are:

| Destination | Target | Purpose |
|---|---|---|
| 10.0.0.0/16 | local | Communication within the VPC |
| 0.0.0.0/0 | Internet Gateway | Route IPv4 internet-bound traffic |

### Subnet Associations

The custom route table was explicitly associated with:

1. Cloud_Automation_public_Subnet
2. Cloud_Automation_private_subnet

**Important learning:** When multiple subnets are associated with the same route table, they use the same routing rules.

For production-style network isolation, separate public and private route tables are recommended.

---

## 5. Architecture Diagram

```text
                       INTERNET
                           |
                           |
                 INTERNET GATEWAY
                  igw-0275026f7db7c17e5
                           |
                           |
              AWS CUSTOM VPC - us-east-1
                    10.0.0.0/16
                           |
                           |
               Cloud_automation_Route_tables
                  rtb-03fe8af7d8374c0fa
                           |
                 +---------+---------+
                 |                   |
                 |                   |
          PUBLIC SUBNET         PRIVATE SUBNET
          10.0.0.0/17          10.0.128.0/17
                 |                   |
                 |                   |
             EC2 INSTANCE          No EC2
                 |
                 |
          AMAZON LINUX 2023
                 |
                 |
         PUBLIC IPv4 ADDRESS
          35.172.201.231
                 |
                 |
          INTERNET ACCESS
```

Note: This diagram represents the lab's logical components. The route table association information shows that both subnets currently share one route table. The diagram does not imply that the private subnet has been independently isolated.

---

## 6. Launch EC2 Instance in the Public Subnet

We launched an EC2 instance inside the public subnet to verify internet connectivity.

### EC2 Instance Details

| Property | Value |
|---|---|
| Instance Name | Cloud_automation_instance |
| Instance ID | i-03c5b5b07768ea77f |
| Operating System | Amazon Linux 2023 |
| Public IPv4 | 35.172.201.231 |
| Private IPv4 | 10.0.69.234 |
| Subnet | Cloud_Automation_public_Subnet |
| VPC | Cloud_Automation |

### Understanding Public and Private IP Addresses

The EC2 instance has two IPv4 addresses:

**Public IPv4:**

`35.172.201.231`

- Used for communication over the internet.
- Allows direct IPv4 internet connectivity when the network configuration and security rules permit it.

**Private IPv4:**

`10.0.69.234`

- Used for communication within the VPC and connected private networks.
- Not directly routable over the public internet.

---

## 7. Connect to the EC2 Instance

Connect to the EC2 instance using EC2 Instance Connect or SSH.

Once connected, verify the operating system:

```bash
cat /etc/os-release
```

Expected operating system:

```text
Amazon Linux 2023
```

---

## 8. Verify Internet Connectivity

We performed two tests to validate internet connectivity.

### Test 1: Update Linux Packages

Execute:

```bash
sudo yum update
```

Observed output:

```text
Dependencies resolved.
Nothing to do.
Complete!
```

This confirms that the package manager completed its operation successfully. It also indicates that no package updates were required.

### Test 2: Ping Google

Execute:

```bash
ping google.com
```

Observed output:

```text
PING google.com (172.253.115.101)
56(84) bytes of data.

64 bytes from bg-in-f101.1e100.net:
icmp_seq=1 ttl=105 time=2.39 ms

64 bytes from bg-in-f101.1e100.net:
icmp_seq=2 ttl=105 time=2.38 ms

64 bytes from bg-in-f101.1e100.net:
icmp_seq=3 ttl=105 time=2.37 ms

--- google.com ping statistics ---
3 packets transmitted, 3 received, 0% packet loss
```

### Test Result

| Test | Result |
|---|---|
| DNS resolution | Successful |
| Google hostname resolution | Successful |
| ICMP connectivity | Successful |
| Packet loss | 0% |
| Linux package update command | Completed successfully |

**Conclusion:** The EC2 instance successfully resolved Google and received ICMP responses, demonstrating working internet connectivity during the test.

---

## 9. Important AWS Networking Concepts Learned

### VPC

A logically isolated virtual network in AWS where we launch and manage cloud resources.

### Subnet

A subdivision of a VPC's IPv4 CIDR range.

### Public Subnet

A subnet whose associated route table has a route to an Internet Gateway.

### Private Subnet

A subnet whose associated route table does not provide direct internet routing through an Internet Gateway.

### Route Table

Controls how traffic leaving a subnet is routed.

### Internet Gateway

Allows resources with appropriate public IP addressing and security configuration to communicate directly with the internet.

### Public IP vs Private IP

A public IP enables direct public IPv4 communication when routing and security permit it. A private IP is used for internal network communication.

---

## 10. Final Learning Outcomes

After completing this lab, we understand:

- How to create a custom VPC.
- How IPv4 CIDR allocation works.
- How to divide a VPC into public and private subnets.
- How to create and attach an Internet Gateway.
- How route tables control subnet traffic.
- How subnet associations work.
- How to launch an EC2 instance inside a specific subnet.
- How to verify internet connectivity from Amazon Linux 2023.
- How public and private IPv4 addresses differ.

---

## 11. Future Improvements

The next stage of this lab can include:

1. Create separate public and private route tables.
2. Configure the public route table with an Internet Gateway route.
3. Configure a NAT Gateway for private subnet outbound internet access.
4. Launch an EC2 instance in the private subnet.
5. Verify private-to-public EC2 communication.
6. Configure Security Groups and Network ACLs.
7. Enable VPC Flow Logs.
8. Test network failures and troubleshoot routing issues.
9. Automate the entire VPC infrastructure using Terraform.

---

## 12. Project Summary

**Project:** AWS Custom VPC with Public and Private Subnets

**Environment:** AWS – us-east-1

**VPC CIDR:** 10.0.0.0/16

**Networking components:** VPC, Subnets, Route Tables, Internet Gateway

**Compute:** Amazon EC2 – Amazon Linux 2023

**Connectivity verification:** `ping google.com` and `sudo yum update`

**Methodology:**

Learn → Implement → Verify → Troubleshoot → Document

This project demonstrates the fundamentals of AWS VPC networking and internet connectivity using a manually configured AWS environment.
