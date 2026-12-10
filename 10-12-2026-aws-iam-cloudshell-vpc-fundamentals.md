# Daily Learning Log | 10-12-2026

**Learning Path:** AWS Certified Solutions Architect - Associate (SAA-C03) - Core Services  
**Date:** 10-12-2026  
**Focus:** AWS IAM, IAM Users and Groups, IAM Roles, AWS CloudShell, and Amazon VPC Overview  
**Source of Study:** Pluralsight - AWS Certified Solutions Architect - Associate (SAA-C03): Core Services

## Learning Objective
Understand how AWS authenticates identities, authorizes resource access, issues temporary credentials, supports command-line administration, and provides isolated cloud networking.

## Module 1: AWS Identity and Access Management (IAM) Overview

### Topics learned
- **IAM fundamentals:** Global AWS service for managing identities and permissions within AWS accounts.
- **Authentication vs. authorization:** Authentication verifies identity; authorization evaluates permitted actions.
- **Root user:** Highly privileged account identity; avoid routine usage, protect credentials, and enable MFA.
- **Multi-factor authentication (MFA):** Additional verification beyond a password.
- **Least privilege:** Grant only permissions needed for a specific task.

### Key takeaways
- Access is denied by default unless permitted by applicable policies.
- Root access must be tightly protected and monitored.
- Prefer temporary credentials and controlled administrative access.

## Module 2: IAM Users and Groups

### Topics learned
- **IAM users:** Account-specific identities that can have console passwords and/or long-term access keys.
- **IAM groups:** Collections of IAM users that simplify permission assignments; users can belong to multiple groups, but groups cannot be nested.
- **IAM policies:** JSON permission documents with `Version`, `Statement`, `Effect`, `Action`, `Resource`, and optional `Condition` elements.
- **Policy evaluation:** Implicit deny by default; explicit allow grants access only when other applicable controls permit it; explicit deny overrides allow.
- **Policy types:** AWS managed, customer managed, and inline policies.
- **Access keys:** Access key ID and secret access key for signed API requests; avoid hardcoding secrets.
- **Credential reports:** Review password, MFA, and access-key status for IAM users.

### Key takeaways
- Group policies simplify management of many IAM users.
- Customer managed policies are reusable; inline policies are tied to one identity.
- For workforce access, prefer federation/IAM Identity Center where appropriate.

## Module 3: IAM Roles

### Topics learned
- **IAM roles:** Assumable identities for AWS services, workloads, and federated or cross-account principals.
- **Trust policies:** Specify which principals can assume a role.
- **Permissions policies:** Define what an assumed role can do.
- **AWS STS:** Issues temporary credentials containing an access key ID, secret access key, and session token.
- **Cross-account role assumption:** Enables controlled access across AWS accounts without separate permanent users.
- **EC2 instance profiles:** Associate IAM roles with EC2 instances so applications can obtain temporary credentials.
- **Identity federation:** SAML/OIDC and IAM Identity Center support access using external or centralized identities.

### Key takeaways
- Trust policy = who can assume the role; permissions policy = what the role can do.
- Use IAM roles rather than embedded access keys for EC2 workloads.
- Temporary credentials expire, reducing the risks of long-lived secrets.

## Module 4: AWS CloudShell

### Topics learned
- **CloudShell overview:** Browser-based, AWS-managed command-line environment.
- **AWS CLI:** Command-line access to AWS APIs, governed by the active identity's permissions.
- **Credential context:** CloudShell uses credentials associated with the signed-in AWS session.
- **Common commands:** `aws sts get-caller-identity`, `aws ec2 describe-regions`, `aws s3 ls`.
- **Operational considerations:** CloudShell is for administration and experimentation, not a production server; environment limits apply.

### Key takeaways
- CloudShell removes the need for local AWS CLI setup for many tasks.
- IAM permissions still govern all CLI operations.

## Module 5: Amazon Virtual Private Cloud (VPC) Overview

### Topics learned
- **VPC fundamentals:** Logically isolated virtual network scoped to one AWS Region.
- **Regions and Availability Zones:** A VPC spans Availability Zones within its Region; each subnet belongs to one Availability Zone.
- **CIDR addressing:** IPv4 address ranges such as `10.0.0.0/16` and subnet ranges such as `10.0.1.0/24`.
- **Subnet capacity:** AWS reserves five IPv4 addresses per subnet; a `/24` subnet has 251 usable IPv4 addresses.
- **Default vs. custom VPC:** Preconfigured default networking versus deliberately designed IP ranges, subnets, routing, and security.
- **Internet gateway:** Supports internet connectivity when routing, public addressing, and security controls are correctly configured.
- **Route tables:** Destination-to-target routing rules, including local routes and `0.0.0.0/0` default routes.
- **Public and private subnets:** A public subnet has a route to an internet gateway; private subnets do not have a direct route to one.
- **NAT gateway preview:** Allows private IPv4 workloads to initiate outbound internet connections without accepting unsolicited inbound connections through NAT.
- **DNS and DHCP:** Name resolution and network configuration options within VPCs.
- **Multi-AZ design:** Place public-facing entry points, application workloads, and databases into appropriate subnets across Availability Zones.

### Key takeaways
- A public subnet does not automatically give an instance a public IP address.
- An internet gateway alone does not guarantee internet connectivity.
- Separate public, application, and database tiers to improve network isolation and availability.

## Concepts Revision

- IAM is global; VPCs are regional.
- Explicit deny overrides allow.
- IAM groups cannot be nested.
- Roles use temporary STS credentials; EC2 instance profiles deliver roles to instances.
- Cross-account access commonly uses role assumption.
- CloudShell does not bypass IAM permissions.
- Subnets are AZ-specific; VPCs can span multiple AZs.
- Five IPv4 addresses per AWS subnet are reserved.
- Public internet connectivity requires compatible routes, addressing, and security rules.

## Learning Outcome
Built a conceptual foundation in AWS identity security, least-privilege authorization, role-based temporary access, CLI-based AWS administration, and foundational VPC network architecture for the SAA-C03 learning path.

## Next Topic
VPC Subnets, Routing, Network ACLs (NACLs), and Security Groups.
