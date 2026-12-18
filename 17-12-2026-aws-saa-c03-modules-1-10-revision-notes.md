# AWS Certified Solutions Architect Associate (SAA-C03) | Modules 1-10 Revision Notes

**Date:** 17 Dec 2026  
**Focus:** IAM, CloudShell, VPC networking, EC2, AMIs, EBS and EC2 security

## 1. IAM Overview and Root Account Security
- IAM controls **who can access AWS** and **what they can do**. Authentication establishes identity; authorization evaluates permissions.
- The root user has full account access. Enable MFA, avoid routine root use and protect root credentials.
- IAM is a global service. Follow least privilege and prefer temporary credentials over long-lived access keys.

## 2. IAM Users, Groups and Policies
- **User:** identity for a person or workload; **group:** collection of users with shared permissions.
- Policies are JSON documents containing `Effect`, `Action`, `Resource` and optionally `Condition`.
- Identity-based policies attach to users, groups or roles. AWS-managed policies are convenient; customer-managed policies allow tighter control. Inline policies belong to one identity.
- Evaluation reminder: **explicit deny wins**; otherwise an applicable allow is needed. A permissions boundary or organization policy can further restrict access.
- Console passwords and programmatic access keys are different credential types. Rotate/remove unused keys; use IAM credential reports for audits.

## 3. IAM Roles and Temporary Access
- Roles are assumed by trusted principals such as EC2, AWS services or another AWS account.
- **Trust policy:** who may assume the role. **Permissions policy:** what the role may do after assumption.
- AWS STS issues temporary credentials. For EC2 applications, attach an IAM role via an instance profile rather than storing keys on disk.
- Cross-account access requires the target role's trust policy and the caller's authorization to assume it.

## 4. AWS CloudShell and CLI
- CloudShell provides a browser-based shell with AWS CLI available and credentials based on the current console identity.
- Useful checks: `aws sts get-caller-identity`, `aws configure list`, `aws ec2 describe-vpcs --region <region>`.
- Verify the selected account, role and region before creating resources.

## 5. VPC Foundations
- A VPC is a logically isolated network in an AWS Region. Subnets belong to one Availability Zone.
- Plan non-overlapping CIDR blocks. Public/private is determined by **routing**, not the subnet name.
- VPC DNS and DHCP options influence hostname resolution and network configuration.
- A route table maps destination CIDRs to targets; the longest matching prefix is selected.

## 6. Subnets, Routing and Network Controls
- **Internet Gateway (IGW):** enables internet routing for resources with suitable public addressing and rules.
- **Security Group:** stateful, allow-only rules attached to network interfaces; return traffic is automatically permitted.
- **Network ACL:** stateless, ordered allow/deny rules at subnet level; return traffic needs explicit rules.
- Troubleshooting order: instance status, IP address, subnet route table, IGW/NAT path, SG, NACL and OS firewall.

## 7. VPC Connectivity
- **VPC Peering:** private connectivity between VPCs; add routes on both sides and avoid overlapping CIDRs. Peering is not transitive.
- **NAT Gateway:** lets private IPv4 instances initiate outbound connections; it does not allow unsolicited inbound access.
- **Gateway endpoint:** private route-based access for S3/DynamoDB. **Interface endpoint:** private IPs and endpoint ENIs for supported services using AWS PrivateLink.
- Compare options by traffic direction, supported services, routing, availability and cost.

## 8. EC2 and AMIs
- EC2 provides virtual servers. Select an AMI, instance family/size, network placement, storage, key pair and security group.
- Instance families target different compute, memory, storage or accelerator needs.
- An **AMI** captures the launch configuration and referenced snapshots used to create repeatable instances.
- SSH checklist: running instance, passed status checks, reachable IP/network path, inbound TCP 22 restricted to your IP, correct username/key and appropriate key-file permissions.

## 9. EC2 Storage and Amazon EBS
- **EBS:** persistent block storage attached to EC2, scoped to an Availability Zone. Volumes can outlive an instance depending on delete-on-termination settings.
- **Instance store:** physically attached ephemeral storage; not suitable as the only copy of important data.
- EBS snapshots are incremental backups stored by AWS; they can be used to restore volumes and support AMI workflows.
- Know the trade-offs between gp3/general purpose SSD, provisioned IOPS SSD and throughput-oriented HDD volume types.
- Encryption at rest uses AWS KMS keys; consider backups, snapshots, volume sizing and performance limits.

## 10. EC2 Security and Operations
- Use IAM roles for applications, security groups for network access, encrypted EBS for data and Systems Manager where appropriate for remote management.
- Limit SSH exposure; prefer narrowly scoped source CIDRs over `0.0.0.0/0`.
- EC2 status checks distinguish AWS infrastructure issues from instance-level problems.
- Before terminating lab resources, confirm whether volumes, snapshots, AMIs, Elastic IPs and NAT gateways still incur charges.

## Practical Revision Checklist
- [ ] Explain root user vs IAM user vs role and identify an explicit deny.
- [ ] Read an IAM policy and distinguish trust from permissions.
- [ ] Identify public/private subnet routes and SG vs NACL behavior.
- [ ] Explain peering, NAT, gateway endpoints and interface endpoints.
- [ ] Trace the steps from launching EC2 to creating an AMI and launching a second instance.
- [ ] Compare EBS, snapshots and instance store; diagnose a failed SSH connection.

**Key takeaway:** IAM governs access, VPC controls network reachability, EC2 supplies compute, and EBS supplies persistent block storage. Correct architecture depends on how these layers work together.
