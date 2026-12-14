# AWS Certified Solutions Architect – Associate (SAA-C03)

* **Date:** 14 December 2026
* **Learning Activity:** AWS Core Services – Modules 6, 7, and 8

---

## Module 6: VPC – Subnets, Routing, NACLs, and Security Groups

### Topics Covered

#### VPC Subnets
* Understanding public and private subnets
* Subnet CIDR blocks and IP address allocation
* AWS reserved IP addresses (5 per subnet)
* Subnet creation and configuration
* Availability Zones and subnet associations

#### VPC Routing
* Route tables and routing concepts
* Main and custom route tables
* Local routes within a VPC
* Subnet route table associations
* Internet Gateway routing
* Public and private subnet routing

#### Network Access Control Lists (NACLs)
* Subnet-level network security
* Stateless firewall behavior
* Inbound and outbound rules
* Rule numbering and evaluation order
* Allow and deny rules
* Ephemeral port configuration (`1024–65535`)

#### Security Groups
* Instance-level network security
* Stateful firewall behavior
* Inbound and outbound rules
* Security Group referencing
* HTTP, HTTPS, and SSH access configuration
* Key differences between Security Groups and NACLs

---

## Module 7: VPC Peering, Network Gateways, Endpoints, and AWS PrivateLink

### Topics Covered

#### VPC Peering
* VPC Peering concepts and architecture
* Same-account and cross-account peering
* Inter-Region VPC Peering
* Peering connection requests and acceptance
* Route table configuration for peered VPCs
* Non-transitive routing behavior
* Overlapping CIDR block restrictions

#### Internet Gateway (IGW)
* Internet Gateway concepts
* Attaching an Internet Gateway to a VPC
* Enabling public subnet internet connectivity
* Configuring default routes (`0.0.0.0/0`)

#### NAT Gateway
* NAT Gateway concepts
* Enabling private subnet outbound internet connectivity
* Public NAT Gateway configuration
* NAT Gateway routing
* NAT Gateway availability and scalability

#### Transit Gateway
* AWS Transit Gateway architecture
* Hub-and-spoke network connectivity
* Connecting multiple VPCs
* Transit Gateway attachments
* Transit Gateway route tables

#### VPC Endpoints
* Private connectivity to AWS services without traversing the public internet
* Gateway Endpoints vs. Interface Endpoints
* Amazon S3 and DynamoDB Gateway Endpoints
* Endpoint routing and security

#### AWS PrivateLink
* AWS PrivateLink architecture
* Private connectivity between VPCs and services
* Endpoint services and Interface Endpoint connections
* Service provider and consumer architecture
* Private connectivity without VPC Peering or internet access

---

## Module 8: Compute Cloud – EC2 Overview

### Topics Covered

#### Amazon EC2 Fundamentals
* Introduction to Amazon Elastic Compute Cloud (EC2)
* Virtual machines in AWS
* EC2 instance lifecycle
* EC2 instance configuration
* Compute capacity and scalability

#### EC2 Instance Types
* General Purpose instances
* Compute Optimized instances
* Memory Optimized instances
* Storage Optimized instances
* Accelerated Computing instances
* Burstable performance instances
* Selecting instance types based on workload requirements

#### Amazon Machine Images (AMIs)
* AMI concepts
* Public and private AMIs
* AWS Marketplace AMIs
* Selecting an appropriate AMI for EC2 deployment

#### EC2 Instance Launch
* Launching EC2 instances through the AWS Management Console
* Selecting AMIs and instance types
* Configuring VPC and subnet settings
* Configuring Security Groups
* Creating and assigning key pairs
* Configuring EBS storage
* Public IP address configuration
* Verifying instance status checks

#### EC2 User Data and Bootstrapping
* EC2 User Data concepts
* Automating instance configuration at first boot
* Shell scripts and `cloud-init`
* Installing applications during instance startup
* Web server installation and configuration
* Verifying bootstrap execution

#### EC2 IAM Roles
* IAM Roles for EC2 instances
* EC2 Instance Profiles
* Temporary security credentials via STS
* Attaching IAM Roles to EC2 instances
* Accessing AWS services securely from EC2 without hardcoded credentials

#### EC2 Security and Operations
* EC2 Security Group configuration
* SSH, HTTP, and HTTPS connectivity
* EBS volume encryption using AWS Key Management Service (KMS)
* EC2 hibernation
* EC2 instance status checks (System vs. Instance checks)
* Basic connectivity troubleshooting

---

## 📝 Learning Summary

Covered core AWS VPC networking and connectivity concepts, including subnet configuration, route tables, Network ACLs, Security Groups, VPC Peering, network gateways (IGW, NAT, Transit Gateway), VPC Endpoints, and AWS PrivateLink. Additionally, explored Amazon EC2 fundamentals, instance families, AMIs, instance deployment, bootstrapping with User Data, IAM Roles, EBS encryption, and operational troubleshooting.
