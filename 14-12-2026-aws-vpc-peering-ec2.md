AWS Certified Solutions Architect – Associate (SAA-C03)
Date: 14 December 2026
Learning Activity: AWS Core Services – Modules 6, 7, and 8

Module 6: VPC – Subnets, Routing, NACLs, and Security Groups
Topics Covered
1. VPC Subnets
Understanding public and private subnets
Subnet CIDR blocks and IP address allocation
AWS reserved IP addresses
Subnet creation and configuration
Availability Zones and subnet associations
2. VPC Routing
Route tables and routing concepts
Main and custom route tables
Local routes within a VPC
Subnet route table associations
Internet Gateway routing
Public and private subnet routing
3. Network Access Control Lists (NACLs)
Subnet-level network security
Stateless firewall behavior
Inbound and outbound rules
Rule numbering and evaluation order
Allow and deny rules
Ephemeral port configuration
4. Security Groups
Instance-level network security
Stateful firewall behavior
Inbound and outbound rules
Security Group referencing
HTTP, HTTPS, and SSH access
Differences between Security Groups and NACLs
Module 7: VPC Peering, Network Gateways, Endpoints, and AWS PrivateLink
Topics Covered
1. VPC Peering
VPC Peering concepts and architecture
Same-account and cross-account peering
Inter-Region VPC Peering
Peering connection requests and acceptance
Route table configuration for peered VPCs
Non-transitive routing
Overlapping CIDR restrictions
2. Internet Gateway (IGW)
Internet Gateway concepts
Attaching an Internet Gateway to a VPC
Public subnet internet connectivity
Configuring default routes
3. NAT Gateway
NAT Gateway concepts
Private subnet outbound internet connectivity
Public NAT Gateway configuration
NAT Gateway routing
NAT Gateway availability and scalability
4. Transit Gateway
AWS Transit Gateway architecture
Hub-and-spoke network connectivity
Connecting multiple VPCs
Transit Gateway attachments
Transit Gateway route tables
5. VPC Endpoints
Private connectivity to AWS services
Gateway Endpoints
Interface Endpoints
Amazon S3 and DynamoDB Gateway Endpoints
Endpoint routing and security
Gateway Endpoint vs Interface Endpoint
6. AWS PrivateLink
AWS PrivateLink architecture
Private connectivity between VPCs and services
Endpoint services
Interface Endpoint connections
Service provider and consumer architecture
Private connectivity without VPC Peering or internet access
Module 8: Compute Cloud – EC2 Overview
Topics Covered
1. Amazon EC2 Fundamentals
Introduction to Amazon Elastic Compute Cloud (EC2)
Virtual machines in AWS
EC2 instance lifecycle
EC2 instance configuration
Compute capacity and scalability
2. EC2 Instance Types
General Purpose instances
Compute Optimized instances
Memory Optimized instances
Storage Optimized instances
Accelerated Computing instances
Burstable performance instances
Selecting instance types based on workload requirements
3. Amazon Machine Images (AMIs)
AMI concepts
Public and private AMIs
AWS Marketplace AMIs
Selecting an AMI for EC2 deployment
4. EC2 Instance Launch
Launching EC2 instances through the AWS Management Console
Selecting AMIs and instance types
Configuring VPC and subnet settings
Configuring Security Groups
Creating and assigning key pairs
Configuring EBS storage
Public IP address configuration
Verifying instance status checks
5. EC2 User Data and Bootstrapping
EC2 User Data concepts
Automating instance configuration
Shell scripts and cloud-init
Installing applications during instance startup
Web server installation and configuration
Verifying bootstrap execution
6. EC2 IAM Roles
IAM Roles for EC2 instances
EC2 Instance Profiles
Temporary security credentials
Attaching IAM Roles to EC2 instances
Accessing AWS services securely from EC2
7. EC2 Security and Operations
EC2 Security Group configuration
SSH connectivity
HTTP and HTTPS connectivity
EBS volume encryption
AWS Key Management Service (KMS)
EC2 hibernation
EC2 instance status checks
Basic connectivity troubleshooting
Learning Summary
Covered AWS VPC networking and connectivity concepts, including subnet configuration, routing, Network ACLs, Security Groups, VPC Peering, network gateways, VPC Endpoints, and AWS PrivateLink.

Also covered Amazon EC2 fundamentals, instance types, AMIs, instance deployment, bootstrapping, IAM Roles, storage encryption, and instance management.
