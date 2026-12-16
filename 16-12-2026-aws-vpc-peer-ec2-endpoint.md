# AWS SAA-C03 Core Services | Hands-on Labs: Modules 6–10

**Date:** 16 December 2026  

## Objective

Build a working understanding of AWS networking, compute, storage, and instance access by performing the demonstrations from the course. For each lab, record the resources created, key settings, verification results, troubleshooting notes, and cleanup performed.

## Prerequisites

- AWS sandbox account with permissions for VPC, EC2, EBS, IAM roles, and Systems Manager as applicable.
- Access to AWS Management Console and, where relevant, AWS CLI/CloudShell.
- Choose one sandbox Region and record it before starting. Some labs need two Regions or multiple Availability Zones.
- Know VPC CIDR notation, public/private subnet routing, IAM roles, and security group basics from Modules 1–5.
- Check sandbox restrictions and quotas before each lab. Some services, instance types, public IPv4 addresses, endpoints, and NAT gateways may be unavailable or billable.
- Never put access keys, private SSH keys, passwords, or session tokens in this repository.


## Module 6: VPC Subnets, Routing, NACLs, and Security Groups

**Goal:** Understand how a packet finds its destination and how subnet- and instance-level controls affect it.

- [ ] **Lab 6.1: VPC route tables and subnets**
  - Inspect or create public and private subnets in a VPC.
  - Inspect the `local` route, main versus custom route tables, subnet associations, and an IGW default route where permitted.
  - Verify which subnet has a route to an internet gateway; distinguish routing from public IP assignment.
- [ ] **Lab 6.2: Create NACLs and security groups**
  - Compare numbered inbound/outbound NACL allow/deny rules with security-group allow-only rules.
  - Test permitted and blocked traffic using safe, restricted ports and sources.
  - Observe stateless NACL return-path requirements versus stateful security-group behavior.
- [ ] **Lab 6.3: Create a DHCP option set**
  - Review DNS-related DHCP options, create an option set, associate it with a test VPC, and inspect the result.
  - Restore the original option set if needed.

**Record:** Subnet CIDRs, route destinations/targets, NACL rule numbers, SG protocol/port/source, DHCP options, and test outcomes.

## Module 7: VPC Peering, Network Gateways, Endpoints, and AWS PrivateLink

**Goal:** Distinguish private VPC-to-VPC traffic, private access to AWS services, and outbound internet access.

- [ ] **Lab 7.1: Peer two VPCs**
  - Use non-overlapping CIDRs; create/accept the peering connection; configure routes in both directions.
  - Adjust security rules and test private connectivity if the sandbox permits instances.
  - Observe that VPC peering is not transitive.
- [ ] **Lab 7.2: Deploy a public NAT gateway**
  - Review the public subnet, IGW route, Elastic IP, and private-subnet default route to NAT.
  - Test outbound-only access from a private instance if supported.
  - **Cost alert:** NAT gateways and data processing incur charges. Delete immediately after verification.
- [ ] **Lab 7.3: Create an S3 gateway endpoint**
  - Associate route tables and review the endpoint policy and S3 prefix-list route.
  - Validate private S3 access with suitable IAM and bucket permissions.
- [ ] **Lab 7.4: Create an interface endpoint**
  - Select a supported service, subnet(s), security group, and private DNS setting.
  - Inspect endpoint ENIs and verify DNS/private connectivity where possible.
  - **Cost alert:** Interface endpoints generally incur hourly and data-processing charges.

**Conceptual checkpoint:** Transit VPC is an architecture, not a separate demonstration in this section. Compare it with peering and managed Transit Gateway without provisioning extra resources.

## Module 8: Amazon EC2 Overview

**Goal:** Launch, configure, image, and manage the lifecycle of virtual servers.

- [ ] **Lab 8.1: Launch an EC2 instance and create an AMI**
  - Choose a supported AMI, instance type, subnet, security group, key/access method, and storage.
  - Verify the instance is running; create a custom AMI and inspect its status.
- [ ] **Lab 8.2: Pass EC2 user data**
  - Supply a small cloud-init or shell script at launch (for example, install and start a test web server).
  - Verify expected software/service state and check cloud-init logs if necessary.
- [ ] **Lab 8.3: Hibernate an EC2 instance**
  - Confirm support for the chosen AMI/instance type, encrypted EBS root, and sufficient root-volume capacity.
  - Hibernate and resume; compare with ordinary stop/start behavior.

**Record:** AMI ID, instance family/size, instance state transitions, user-data script (without secrets), and observed results.

## Module 9: EC2 and Amazon EBS

**Goal:** Compare persistent block storage, backups, encryption, and temporary host storage.

- [ ] **Lab 9.1: Create an EBS volume and snapshot**
  - Create a supported EBS volume in the instance's AZ; attach, format/mount if appropriate, write test data.
  - Create a snapshot and inspect recovery options.
- [ ] **Lab 9.2: Copy a snapshot between Regions**
  - Copy a test snapshot to a second permitted Region; inspect the destination snapshot.
  - Note cross-Region transfer/storage charges and KMS requirements.
- [ ] **Lab 9.3: Create an encrypted copy of an unencrypted snapshot**
  - If permitted, copy a test unencrypted snapshot with encryption enabled.
  - Verify the copied snapshot is encrypted and the original is unchanged.
- [ ] **Lab 9.4: Explore EC2 instance store**
  - Identify an instance type that supports local instance-store devices; inspect devices and persistence characteristics.
  - Skip provisioning if unsupported or too costly; document the distinction from EBS.

**Record:** Volume type, size, AZ, filesystem, snapshot ID, Region, encryption/KMS settings, and persistence observations.

## Module 10: EC2 Security Features

**Goal:** Compare direct remote access, jump hosts, managed sessions, and metadata protections.

- [ ] **Lab 10.1: Connect to EC2 using SSH**
  - Use a supported Linux instance, an approved key/authentication method, and restricted port 22 access.
- [ ] **Lab 10.2: Connect to EC2 using RDP**
  - If Windows instances are allowed, use a supported Windows AMI and tightly restricted RDP access on port 3389.
- [ ] **Lab 10.3: Use EC2 Instance Connect**
  - Check supported AMI/network prerequisites; connect using temporary SSH public-key authorization.
- [ ] **Lab 10.4: Deploy and use a bastion host**
  - Place a hardened jump instance in a public subnet and a target in a private subnet.
  - Restrict private-instance SSH to the bastion security group; test the path.
- [ ] **Lab 10.5: Session Manager through the Console**
  - Verify SSM Agent, IAM instance role, user permissions, and SSM network access.
  - Start a session without inbound SSH/RDP.
- [ ] **Lab 10.6: Session Manager through the CLI**
  - With the Session Manager plugin and permissions available, run `aws ssm start-session --target <instance-id>`.
- [ ] **Lab 10.7: Explore IMDSv2**
  - On a test instance, request an IMDSv2 token using the metadata endpoint.
  - Retrieve non-sensitive metadata such as the instance ID with that token.
  - Confirm the instance can require IMDSv2; do not publish temporary role credentials.

**Record:** Connection path, inbound rules, IAM instance role, SSM managed-instance status, endpoint dependencies, and IMDSv2 settings.

## How the Labs Connect: One Secure Technology Campus

- **Module 5:** VPC and CIDR = campus and address plan.
- **Module 6:** Subnets = buildings; routes = roads; IGW = public gate; NACLs = building checkpoints; security groups = room guards; DHCP options = network directory.
- **Module 7:** Peering = private road between campuses; NAT = outbound courier; endpoints = private service counters.
- **Module 8:** EC2 = servers working inside buildings; AMIs = standard server blueprints; user data = startup checklist.
- **Module 9:** EBS = persistent drives; snapshots = recoverable backups; instance store = temporary workspace.
- **Module 10:** SSH/RDP = direct admin access; bastion = guarded entry office; Session Manager = centralized management channel; IMDSv2 = token-protected instance information desk.


