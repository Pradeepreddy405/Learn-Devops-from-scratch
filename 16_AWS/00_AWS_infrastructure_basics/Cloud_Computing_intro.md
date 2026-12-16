# AWS Fundamentals – 01: Introduction to Cloud Computing

## 1. What is Cloud Computing?

Cloud computing is the delivery of computing resources such as servers, storage, databases, networking and software over the internet on demand.

Instead of purchasing and maintaining physical infrastructure, organizations can use computing resources provided by cloud service providers such as AWS.

**Example:**

If a company needs a server to host an application, it can:

- Purchase and maintain a physical server (On-Premises).
- Provision a virtual server using Amazon EC2 (Cloud).

## 2. What is On-Premises Infrastructure?

On-premises infrastructure means an organization owns and manages its IT infrastructure within its own data center or physical premises.

The organization is responsible for:

- Purchasing physical servers.
- Setting up networking equipment.
- Managing storage devices.
- Providing power and cooling.
- Installing operating systems.
- Maintaining hardware and infrastructure security.
- Handling hardware failures and upgrades.

### Example

A company wants to host an e-commerce application.

It needs to purchase physical servers, configure networking, install an operating system and deploy the application.

## 3. Challenges with On-Premises Infrastructure

| Challenge | Explanation |
|---|---|
| High Initial Investment | Purchasing servers, storage and networking equipment requires significant capital. |
| Limited Scalability | Increasing infrastructure capacity requires additional hardware. |
| Maintenance Overhead | Organizations must manage hardware, power, cooling and upgrades. |
| Resource Underutilization | Servers may remain unused during low-traffic periods. |
| Slow Provisioning | Purchasing and configuring physical infrastructure takes time. |
| Disaster Recovery | Maintaining backup infrastructure requires additional investment. |

## 4. What is AWS?

AWS (Amazon Web Services) is a cloud computing platform that provides on-demand infrastructure and managed services.

Organizations can use AWS to build, deploy, scale and manage applications without owning all the underlying physical infrastructure.

### Common AWS Services

| Requirement | AWS Service |
|---|---|
| Virtual Servers | Amazon EC2 |
| Object Storage | Amazon S3 |
| Virtual Networking | Amazon VPC |
| Identity and Access Management | AWS IAM |
| Managed Databases | Amazon RDS |
| Monitoring | Amazon CloudWatch |
| DNS Management | Amazon Route 53 |

## 5. Why Do Companies Move to Cloud Computing?

1. **Cost Efficiency:** Reduce upfront infrastructure investment and pay according to resource usage.
2. **Scalability:** Increase or decrease resources based on application demand.
3. **High Availability:** Design applications across multiple Availability Zones.
4. **Faster Provisioning:** Create infrastructure within minutes.
5. **Global Reach:** Deploy applications across different geographical regions.
6. **Automation:** Manage infrastructure using APIs, scripts and Infrastructure as Code.
7. **Managed Services:** Reduce operational work by using managed databases, storage and other services.

## 6. On-Premises vs Cloud Computing

| On-Premises | Cloud Computing |
|---|---|
| Purchase physical servers | Provision cloud resources |
| Manage physical hardware | Cloud provider manages underlying hardware |
| High upfront investment | Consumption-based pricing options |
| Hardware-based scaling | Flexible resource scaling |
| Manual provisioning | API and automated provisioning |
| Organization manages data center | Cloud provider manages physical data centers |

**Important:** Cloud computing does not eliminate infrastructure management. Organizations still manage operating systems, applications, configurations, security and architecture depending on the service model.

## 7. Real-World Scenario

Imagine an e-commerce application experiences a sudden increase in traffic during a festival sale.

### On-Premises Approach

- Purchase additional physical servers.
- Configure networking.
- Install operating systems.
- Deploy applications.
- Increase infrastructure capacity.

This process may take days or weeks.

### Cloud Approach

- Provision additional EC2 instances.
- Configure an Application Load Balancer.
- Use Auto Scaling to adjust capacity.
- Monitor application performance using CloudWatch.

Infrastructure can be provisioned and scaled much faster, subject to configuration, service quotas and available capacity.

## 8. Why Should We Learn AWS?

As Cloud and DevOps engineers, AWS knowledge helps us:

- Design cloud infrastructure.
- Deploy applications.
- Configure networking and security.
- Automate infrastructure provisioning.
- Monitor applications and infrastructure.
- Troubleshoot production issues.
- Build scalable and highly available architectures.

## 9. Key Takeaways

- On-premises infrastructure requires organizations to own and maintain physical infrastructure.
- Cloud computing provides on-demand access to computing resources.
- AWS is one of the major cloud service providers.
- Scalability, agility, automation and managed services are important cloud benefits.
- Cloud computing does not automatically guarantee security, availability or lower costs. These depend on architecture and operational practices.

## 10. What's Next?

**Module 01 – AWS Fundamentals**

Next Topic: AWS Global Infrastructure

- AWS Regions
- Availability Zones
- Edge Locations
- AWS Global Infrastructure Architecture

---

### Learning Philosophy

**Learn → Implement → Automate → Troubleshoot → Document**

*Cloud & DevOps – Building practical cloud engineering skills from fundamentals to real-world implementation.*