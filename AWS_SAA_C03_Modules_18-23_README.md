# AWS SAA-C03 Core Services 3 | Modules 18-23

**Study date:** 28-12-2026  
**Course:** AWS Certified Solutions Architect - Associate (SAA-C03): Core Services 3  
**Scope:** Route 53 Resolver through Advanced IAM

These are my revision notes from Modules 18-23, focusing on how the services work, when to choose them, and important exam distinctions.

## Module 18 - Amazon Route 53 Resolvers

Route 53 Resolver provides DNS resolution for resources inside a VPC and supports hybrid DNS between AWS and on-premises networks.

- **AmazonProvidedDNS:** The VPC's built-in resolver is reachable at the VPC CIDR base address + 2 (and `169.254.169.253`). It resolves AWS internal names and can resolve public names.
- **DNS attributes:** `enableDnsSupport` enables DNS resolution; `enableDnsHostnames` controls assignment of public DNS hostnames to eligible instances.
- **Inbound Resolver endpoint:** On-premises DNS servers forward queries for AWS-hosted private names to endpoint IP addresses in the VPC.
- **Outbound Resolver endpoint:** AWS resources forward selected DNS queries toward on-premises DNS servers.
- **Resolver forwarding rules:** Match domain suffixes and forward to designated DNS servers; associate rules with VPCs as required.
- **Private hosted zones:** Supply private DNS records to associated VPCs. Hybrid DNS requires the appropriate endpoints, rules, network routes, and firewall permissions.
- **Exam distinction:** Inbound = on-premises to AWS DNS; outbound = AWS to on-premises DNS. Resolver endpoints are not a substitute for VPN or Direct Connect connectivity.

## Module 19 - Advanced VPC: Virtual Private Networks (VPNs)

VPNs create encrypted connections over existing networks for hybrid or remote access.

- **Site-to-Site VPN:** IPsec tunnels between a customer gateway (on-premises side) and an AWS virtual private gateway or transit gateway. AWS typically provides two tunnels for redundancy.
- **Customer gateway:** Represents the customer-side VPN device and its configuration; the virtual private gateway is the AWS-side gateway for a VPC-based VPN.
- **Routing:** Static routes or BGP can exchange reachable networks depending on the setup. Both ends need compatible routes and security rules.
- **AWS Client VPN:** Managed, TLS-based remote access for individual users and devices; useful for distributed workforces.
- **VPN CloudHub:** Hub-and-spoke connectivity among multiple remote sites through AWS VPN connections, subject to routing requirements.
- **Software VPN appliance:** EC2-based option when specialized VPN features are needed, but the customer manages the appliance.
- **Exam distinction:** Site-to-Site VPN connects networks; Client VPN connects individual clients. VPN encryption does not imply dedicated network bandwidth.

## Module 20 - Advanced VPC: Direct Connections and Direct Connect

AWS Direct Connect provides a dedicated network connection from a customer location to AWS through a Direct Connect location.

- **Direct Connect (DX):** More consistent network performance than internet-based connectivity; the physical connection is **not encrypted by default**.
- **Private virtual interface (VIF):** Accesses private resources in VPCs through an appropriate gateway arrangement.
- **Public VIF:** Accesses supported AWS public service endpoints, not the public internet generally.
- **Transit VIF:** Connects through a Direct Connect gateway to a transit gateway for larger hybrid networks.
- **Direct Connect gateway:** Helps connect a DX setup to supported gateways and VPCs across Regions within service constraints.
- **Transit Gateway:** Regional routing hub connecting VPCs and hybrid attachments; simplifies many-to-many connectivity compared with numerous individual peerings.
- **Transit Gateway attachments:** Common types include VPC, VPN, peering, and Direct Connect gateway-associated connectivity.
- **Design:** Use redundant DX connections in separate locations for resilience; consider VPN backup and encryption requirements.
- **Exam distinction:** DX = dedicated connectivity; Site-to-Site VPN = encrypted tunnel over a network. They can be combined.

## Module 21 - Advanced VPC: Miscellaneous Features

These features improve visibility, traffic control, and specialized network designs.

- **Network ACLs:** Stateless subnet-level allow/deny rules, evaluated by rule number. Can quickly block a known IP range at subnet boundaries, but return traffic rules matter.
- **VPC Flow Logs:** Capture metadata about IP traffic for VPCs, subnets, or ENIs. Useful for troubleshooting and security analysis; they do **not** capture packet payloads.
- **Flow Log destinations:** CloudWatch Logs, Amazon S3, or supported delivery destinations for analysis and retention.
- **Traffic Mirroring:** Copies supported ENI traffic to monitoring/security appliances for deeper packet inspection; unlike Flow Logs, it can expose packet contents.
- **Egress-only Internet Gateway:** Allows outbound-initiated IPv6 internet communication while blocking unsolicited inbound-initiated connections. For IPv4 private-subnet egress, consider NAT gateway instead.
- **Exam distinction:** Flow Logs = traffic metadata; Traffic Mirroring = packet copies; NACL = stateless filtering; security group = stateful filtering.

## Module 22 - Advanced IAM: Identity Center and Directory Services

Centralized identity reduces the need to manage separate IAM users in every AWS account.

- **AWS Directory Service for Microsoft Active Directory:** Managed Microsoft AD directory for compatible Windows workloads and directory integration.
- **AD Connector:** Proxy connecting AWS applications to an existing on-premises Microsoft AD; it does not store a separate copy of directory users.
- **Simple AD:** Basic managed directory option for simpler compatible use cases; not a full replacement for enterprise Microsoft AD features.
- **AWS IAM Identity Center:** Central workforce access to AWS accounts and supported applications, using users/groups and permission sets.
- **Permission sets:** Define account access; Identity Center provisions corresponding IAM roles into target accounts.
- **External identity providers:** Identity Center can integrate with supported IdPs for authentication and provisioning.
- **AWS Organizations:** Groups accounts into an organization and organizational units (OUs), enabling centralized account governance.
- **Exam distinction:** IAM roles grant temporary AWS permissions; Identity Center centralizes workforce assignments across accounts; Directory Service provides directory capabilities.

## Module 23 - Advanced IAM: Complex IAM Policies

Policy evaluation requires checking the principal, requested action, resource, conditions, and all applicable policy types.

- **Identity-based policies:** Attach to users, groups, or roles and specify allowed or denied actions.
- **Resource-based policies:** Attach to supported resources such as S3 buckets; specify who can access the resource.
- **Service Control Policies (SCPs):** Organization-level guardrails that limit maximum permissions for affected accounts. SCPs do not grant permissions by themselves.
- **Permissions boundaries:** Limit the maximum identity-based permissions available to a user or role.
- **Session policies:** Further restrict permissions for a temporary session.
- **Evaluation:** Explicit deny wins; otherwise the request needs applicable allow permissions, while boundaries/SCPs/session policies can constrain them. Cross-account requests require careful evaluation of both sides.
- **`aws:SourceIp`:** Condition key for restricting requests by source IP where supported; beware service-mediated requests and private endpoint scenarios.
- **`sts:ExternalId`:** Helps prevent the confused-deputy problem when granting third parties cross-account role assumption. It is a trust-policy condition, not a secret authentication factor.
- **Role trust policy vs permissions policy:** Trust controls *who can assume* the role; permissions control *what the assumed role can do*.
- **Exam distinction:** An allow in one policy cannot override an explicit deny. An SCP alone never gives access.

## Quick Decision Guide

| Requirement | AWS feature |
|---|---|
| Resolve on-premises names from a VPC | Route 53 Resolver outbound endpoint and forwarding rules |
| Resolve private AWS names from on premises | Route 53 Resolver inbound endpoint |
| Encrypted office-to-VPC network connection | Site-to-Site VPN |
| Remote employee access | AWS Client VPN |
| Dedicated hybrid network connection | AWS Direct Connect |
| Connect many VPCs and hybrid networks | Transit Gateway |
| Analyze connection metadata | VPC Flow Logs |
| Inspect copies of packets | Traffic Mirroring |
| Central workforce sign-in across accounts | IAM Identity Center |
| Restrict account permissions organization-wide | SCP |
| Safeguard third-party role assumption | `sts:ExternalId` condition |

## Revision Checklist

- [ ] Explain inbound vs outbound Route 53 Resolver endpoints.
- [ ] Compare Site-to-Site VPN, Client VPN, and Direct Connect.
- [ ] Distinguish public, private, and transit VIFs.
- [ ] Explain Transit Gateway attachments and routing.
- [ ] Compare Flow Logs and Traffic Mirroring.
- [ ] Explain Directory Service options and IAM Identity Center permission sets.
- [ ] Evaluate explicit denies, SCPs, boundaries, and resource policies.
- [ ] Explain `aws:SourceIp` and `sts:ExternalId` use cases.

## Reference

- Pluralsight course transcript: *AWS Certified Solutions Architect - Associate (SAA-C03): Core Services 3*, Modules 18-23.
- Notes summarize the course concepts for revision; AWS console features and service availability may change.
