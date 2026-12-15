## Module 9: EC2 and Amazon Elastic Block Store (EBS)

### Topics Covered

#### 1. Amazon EC2 Storage
- Block storage options for EC2
- Persistent EBS storage versus temporary instance store storage
- EBS volumes and their Availability Zone scope

#### 2. Amazon Elastic Block Store (EBS)
- Creating, attaching, detaching, and deleting EBS volumes
- EBS volume persistence and the delete-on-termination setting
- Resizing EBS volumes and extending file systems
- EBS performance characteristics and volume selection

#### 3. EBS Volume Types
- General Purpose SSD: gp3 and gp2
- Provisioned IOPS SSD: io2 and io1
- Throughput Optimized HDD: st1
- Cold HDD: sc1
- Choosing storage based on IOPS, throughput, and workload

#### 4. EBS Encryption
- Encryption at rest using AWS KMS
- Encryption of volumes and snapshots
- Default EBS encryption settings
- Creating encrypted copies of unencrypted snapshots

#### 5. Amazon EBS Snapshots
- Point-in-time volume backups
- Incremental snapshot behavior
- Restoring volumes from snapshots
- Snapshot sharing and copying across Regions
- Snapshot lifecycle and recovery use cases

#### 6. EC2 Instance Stores
- Physically attached temporary storage
- Instance store lifecycle and data loss considerations
- Use cases: caches, buffers, and scratch data
- EBS versus instance store comparison

---

## Module 10: EC2 Security Features

### Topics Covered

#### 1. Bastion Hosts
- Bastion hosts as controlled entry points to private instances
- Public subnet placement and SSH access
- Security group restrictions for administrative connections
- Connecting to private EC2 instances through a jump host

#### 2. EC2 Connection Methods
- SSH access for Linux instances
- RDP access for Windows instances
- EC2 Instance Connect and supported access patterns
- Choosing access methods based on network and security requirements

#### 3. AWS Systems Manager Session Manager
- Browser-based or CLI-based sessions without opening inbound SSH ports
- IAM permissions and EC2 instance roles
- SSM Agent and connectivity requirements
- Using Systems Manager VPC interface endpoints for private instances
- Session logging and access control considerations

#### 4. EC2 Instance Metadata Service (IMDSv2)
- Retrieving instance metadata from within EC2
- Session-oriented metadata requests using IMDSv2 tokens
- Instance profile credentials and metadata security
- Requiring IMDSv2 to reduce metadata exposure risks

---

## Learning Summary
- Reviewed EC2 deployment, instance configuration, user data, and hibernation.
- Studied persistent EBS volumes, volume types, encryption, snapshots, and temporary instance stores.
- Covered secure EC2 administration using bastion hosts, EC2 connection options, Session Manager, and IMDSv2.

**Modules Covered:**
- Module 9: EC2 and Amazon Elastic Block Store (EBS)
- Module 10: EC2 Security Features
