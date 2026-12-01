# AWS Global Infrastructure

## 1. What is AWS Global Infrastructure?

AWS Global Infrastructure is the worldwide network of physical infrastructure used by Amazon Web Services (AWS) to provide cloud services.

AWS operates infrastructure across different geographical locations around the world.

It includes:

- Regions
- Availability Zones (AZs)
- Data Centers
- Edge Locations
- AWS Global Network

### Simple Understanding

Think of AWS as a company that owns thousands of physical buildings around the world.

Inside these buildings, AWS maintains:
- Physical servers
- Storage systems
- Networking equipment
- Power supply
- Cooling systems

These physical resources are used to provide cloud services such as EC2, S3, RDS, EKS, Lambda, etc.

---

## 2. AWS Global Infrastructure Architecture

The basic hierarchy:

```text
           AWS GLOBAL INFRASTRUCTURE
                       |
          +------------+------------+
          |            |            |
        Region      Global       Edge Locations
                     Network
          |
     +----+----+
     |    |    |
    AZ-A AZ-B AZ-C
     |    |    |
  Data  Data  Data
 Centers Centers Centers
     |
 Physical Servers
 Storage & Networking
```

**Remember:**

- Global Infrastructure = Worldwide AWS infrastructure.
- Region = Geographical location.
- Availability Zone = Isolated infrastructure location within a Region.
- Data Center = Physical building containing IT infrastructure.

---

## 3. What is an AWS Region?

A Region is a separate geographical area where AWS operates its cloud infrastructure.

AWS creates Regions in different parts of the world to provide cloud services closer to customers.

### Examples of AWS Regions

| Region Name | Region Code |
|---|---|
| Mumbai | ap-south-1 |
| Hyderabad | ap-south-2 |
| Singapore | ap-southeast-1 |
| Tokyo | ap-northeast-1 |
| Northern Virginia | us-east-1 |
| Ireland | eu-west-1 |

### Why does AWS have multiple Regions?

1. To reduce network latency for customers.
2. To support data residency requirements.
3. To provide geographical isolation.
4. To support disaster recovery.
5. To improve application availability.

### Real-Time Example

Suppose a company has customers in India.

If the application is hosted in the USA, Indian customers may experience higher network latency.

Instead, the company can host its application in the Mumbai Region.

This helps reduce network latency for Indian customers.

**Important:** Each Region is designed to operate independently from other Regions.

---

## 4. What is an Availability Zone (AZ)?

An Availability Zone is an isolated infrastructure location inside an AWS Region.

A Region contains multiple Availability Zones.

For example, the Mumbai Region has multiple AZs.

Example AZ naming:

```text
Mumbai Region
    |
    +-- ap-south-1a
    |
    +-- ap-south-1b
    |
    +-- ap-south-1c
```

Each Availability Zone has independent infrastructure, including:

- Power supply
- Cooling systems
- Networking
- Physical security
- Data Centers

### Why does AWS create multiple AZs?

To improve application availability and protect applications from infrastructure failures.

### Real-Time Example

Suppose a company deploys its application in AZ-A.

If AZ-A experiences a major power or networking failure, the application may become unavailable.

Instead, the company can deploy its application across multiple AZs.

```text
              MUMBAI REGION
                    |
          +---------+---------+
          |                   |
        AZ-A                 AZ-B
          |                   |
       EC2-1                 EC2-2
          |                   |
      Application         Application
          |                   |
       Database          Database Standby
```

If AZ-A fails, the application can continue serving traffic through AZ-B, provided load balancing, application capacity and database recovery are configured correctly.

**Important:** AWS does not automatically move every EC2 instance from one AZ to another.

You must design your application for high availability.

---

## 5. What is a Data Center?

A Data Center is a physical building that contains the hardware required to operate cloud infrastructure.

### What is inside a Data Center?

| Component | Purpose |
|---|---|
| Physical Servers | Run computing workloads |
| Storage Systems | Store application data |
| Network Switches | Connect servers and networks |
| Routers | Forward network traffic |
| Firewalls | Control network access |
| UPS | Provide backup power |
| Generators | Provide backup electricity |
| Cooling Systems | Maintain operating temperature |

### Relationship between Data Centers and AZs

One Availability Zone can contain one or more physical Data Centers.

Example (illustrative only):

```text
             AWS REGION
                  |
          +-------+-------+
          |               |
         AZ-A            AZ-B
          |               |
      +---+---+       +---+---+
      |       |       |       |
     DC-1   DC-2     DC-3   DC-4
      |       |       |       |
   Servers Servers Servers Servers
```

**Remember:**

- Region = Geographical area.
- AZ = Isolated infrastructure location.
- Data Center = Physical building.
- Server = Physical machine running workloads.

---

## 6. How are Regions, AZs and Data Centers Connected?

AWS uses a private global network and redundant fiber-optic infrastructure to connect its infrastructure.

There are two important connectivity levels.

### A. Connectivity Between AZs

Availability Zones within the same Region are connected through dedicated, high-bandwidth, low-latency networking.

This allows applications and services to communicate across AZs.

Example:

```text
              MUMBAI REGION
                    |
          +---------+---------+
          |                   |
        AZ-A                 AZ-B
          |                   |
       EC2-1                 EC2-2
          |                   |
          +-------------------+
              AWS Network
```

**Use case:** Database replication between Availability Zones.

### B. Connectivity Between Regions

AWS connects different Regions through its private global network, using terrestrial and subsea fiber-optic infrastructure.

Example:

```text
       MUMBAI REGION
             |
       AWS Global Network
             |
       HYDERABAD REGION
             |
       AWS Global Network
             |
       SINGAPORE REGION
```

**Important:**

Network connectivity does not mean automatic data synchronization.

For example:
- EC2 instances are not automatically copied between Regions.
- EBS volumes are not automatically replicated between Regions.
- RDS databases are not automatically replicated between Regions.

You must configure replication and backup mechanisms.

---

## 7. How Does AWS Handle Infrastructure Failures?

AWS infrastructure is designed with redundancy and fault isolation.

Let's understand four failure scenarios.

### Scenario 1: Physical Server Failure

Suppose an EC2 instance is running on a physical server.

If the underlying hardware fails:

- The EC2 instance may become unavailable.
- AWS infrastructure detects hardware problems.
- Recovery depends on the failure and instance recovery configuration.
- Auto Scaling can launch replacement EC2 instances if configured.

### Scenario 2: Data Center Failure

Suppose one Data Center experiences a power failure.

If other infrastructure within the AZ remains healthy, it may continue operating.

Other AZs are designed to remain isolated from the affected facility.

### Scenario 3: Availability Zone Failure

Suppose AZ-A becomes unavailable.

If the application is deployed across AZ-A and AZ-B:

- AZ-A becomes unavailable.
- The load balancer can route requests to healthy targets in AZ-B.
- Application capacity in AZ-B continues serving traffic.
- The database must have an appropriate failover configuration.

### Scenario 4: Entire Region Failure

Suppose Mumbai Region becomes unavailable.

If the application is deployed only in Mumbai, it will not automatically start running in Hyderabad.

You need a Multi-Region Disaster Recovery architecture.

Example:

```text
          PRIMARY REGION
              MUMBAI
                |
         Application
                |
           Database
                |
        Data Replication
                |
          DR REGION
           HYDERABAD
                |
        Recovery Environment
                |
         Replicated Data
```

If Mumbai becomes unavailable, the recovery environment in Hyderabad can be activated according to the disaster recovery plan.

---

## 8. AWS Services Used for High Availability and Disaster Recovery

| AWS Service | Purpose |
|---|---|
| Application Load Balancer | Distributes application traffic |
| EC2 Auto Scaling | Automatically adjusts EC2 capacity |
| Amazon RDS Multi-AZ | Database standby and automatic failover |
| Amazon Route 53 | DNS routing and health checks |
| Amazon CloudWatch | Monitoring and alarms |
| AWS Backup | Centralized backup management |
| AWS Elastic Disaster Recovery | Server disaster recovery |
| Amazon S3 Cross-Region Replication | Copies objects across Regions |
| RDS Cross-Region Read Replica | Supports cross-Region database replication |

**Note:** These services must be configured according to application requirements. They do not automatically create a complete disaster recovery architecture.

---

## 9. What is High Availability?

High Availability (HA) means designing an application to remain operational even when some infrastructure components fail.

### Single AZ Architecture

```text
          AWS REGION
               |
              AZ-A
               |
             EC2-1
               |
           Application
```

Problem: If AZ-A becomes unavailable, the application may become unavailable.

### Multi-AZ Architecture

```text
             AWS REGION
                  |
          +-------+-------+
          |               |
         AZ-A            AZ-B
          |               |
         EC2-1           EC2-2
          |               |
          +-------+-------+
                  |
          Application Service
```

Benefit: If one AZ fails, another AZ can continue serving traffic, assuming the application and its dependencies are configured for failover.

---

## 10. Disaster Recovery Concepts

Two important terms every Cloud and DevOps Engineer must understand.

### RPO - Recovery Point Objective

RPO defines how much data loss a business can tolerate.

Example:

RPO = 15 minutes.

This means the business aims to recover with no more than 15 minutes of data loss.

### RTO - Recovery Time Objective

RTO defines how much downtime a business can tolerate.

Example:

RTO = 1 hour.

This means the business aims to restore its service within one hour.

### AWS Disaster Recovery Strategies

| Strategy | Explanation | Relative Cost |
|---|---|---|
| Backup and Restore | Restore from backups after a disaster | Low |
| Pilot Light | Maintain essential infrastructure and replicated data | Low to Medium |
| Warm Standby | Maintain a smaller running recovery environment | Medium to High |
| Multi-Site Active/Active | Run applications in multiple Regions simultaneously | High |

---

## 11. Important Differences

| Concept | Meaning |
|---|---|
| AWS Global Infrastructure | Worldwide AWS infrastructure |
| Region | Geographical area |
| Availability Zone | Isolated infrastructure location inside a Region |
| Data Center | Physical building |
| Server | Physical computing machine |
| High Availability | Application remains operational during failures |
| Disaster Recovery | Recover application after a major disruption |
| RPO | Acceptable data loss |
| RTO | Acceptable recovery time |

---

## 12. Key Points to Remember

1. A Region contains multiple Availability Zones.
2. An Availability Zone contains one or more Data Centers.
3. Data Centers contain physical servers, storage and networking equipment.
4. AZs within a Region communicate through dedicated, redundant networking.
5. Different Regions are geographically isolated.
6. AWS provides infrastructure redundancy, but application-level availability requires proper architecture.
7. Multi-AZ improves availability within a Region.
8. Multi-Region supports geographical disaster recovery.
9. Data replication and backups must be configured.
10. RPO and RTO define business recovery requirements.

---

## 13. Interview Questions

**Q1. What is AWS Global Infrastructure?**

AWS Global Infrastructure is the worldwide network of Regions, Availability Zones, Data Centers, edge locations and networking infrastructure used to deliver AWS cloud services.

**Q2. What is an AWS Region?**

A Region is a geographical area where AWS operates multiple Availability Zones.

**Q3. What is an Availability Zone?**

An Availability Zone is an isolated infrastructure location within an AWS Region, consisting of one or more physical Data Centers.

**Q4. What is the difference between a Region and an AZ?**

A Region represents a geographical area, whereas an AZ represents an isolated infrastructure location within that Region.

**Q5. Can one AZ failure affect another AZ?**

AZs are designed to isolate infrastructure failures. However, shared dependencies, network configurations or application design can still cause wider impact.

**Q6. Does AWS automatically replicate EC2 instances across AZs?**

No. You need to configure services such as Auto Scaling and appropriate deployment mechanisms.

**Q7. What happens if an entire Region fails?**

Applications deployed in that Region may become unavailable. A preconfigured Multi-Region disaster recovery architecture can help recover the application in another Region.

**Q8. What is the difference between High Availability and Disaster Recovery?**

High Availability focuses on maintaining service during component failures. Disaster Recovery focuses on restoring service after a major disruption.

---

## 14. Official AWS Documentation

- [AWS Global Infrastructure](https://aws.amazon.com/about-aws/global-infrastructure/)
- [AWS Regions and Availability Zones](https://docs.aws.amazon.com/global-infrastructure/latest/regions/aws-regions-availability-zones.html)
- [AWS Disaster Recovery](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-workloads-on-aws.html)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)

---

