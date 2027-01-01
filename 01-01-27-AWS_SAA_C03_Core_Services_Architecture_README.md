# AWS Core Services Architecture: Flowchart & Real-World Analogy

*Course Reference: AWS Certified Solutions Architect – Associate (SAA-C03): Core Services*

---

## 1. The Master Analogy: "The High-Security Corporate Office Complex"

To visualize how all these AWS services connect and operate together, imagine building and running a **High-Security Enterprise Office Complex (AWS Cloud)** in a specific city (**AWS Region**).

| AWS Service / Concept | Real-World Analogy | How It Fits Into the Ecosystem |
| :--- | :--- | :--- |
| **IAM (Identity & Access Management)** | **Corporate Security & HR Badge System** | **Root User** is the building owner (locked in a vault with **MFA**; never does daily chores). **IAM Users** are employees, **Groups** are departments (HR, Devs), and **Policies** are the rulebooks defining which doors badges can open. |
| **IAM Roles & STS** | **Temporary Visitor / Contractor Badges** | Instead of giving permanent keys to delivery trucks or visiting auditors, **STS** issues temporary, self-expiring visitor badges (**Roles**). **EC2 Instance Profiles** are the badge lanyards worn by automated robots inside the building. |
| **IAM Identity Center & Directory Services** | **Master Corporate Single Sign-On (SSO) Portal** | One master keycard (**Identity Center**) lets employees enter multiple office buildings (**AWS Accounts**) and cloud apps. **Managed AD / AD Connector** links to the company's existing HQ employee directory. |
| **AWS CloudShell** | **Built-in Wall Intercom / Admin Terminal** | A pre-authenticated terminal mounted right inside the security lobby so admins can run quick commands without setting up a laptop. |
| **Amazon VPC & Subnets** | **Private Walled Campus & Floor Zones** | The **VPC** is your private walled property (**CIDR** = street address range). **Public Subnets** are the front lobby (open to street visitors); **Private Subnets** are secure back-office floors isolated from the street. |
| **Internet Gateway (IGW) & NAT Gateway** | **Main Lobby Doors & One-Way Mail Chute** | The **IGW** is the main front entrance allowing two-way street traffic to the public lobby. The **NAT Gateway** is a one-way outgoing mail chute in the lobby allowing back-office workers to send packages out without letting strangers walk in. |
| **Route Tables** | **Campus Directional Signposts** | Signs at every hallway intersection telling traffic where to go next (`0.0.0.0/0` -> Front Doors/IGW; local addresses -> internal hallways). |
| **NACLs & Security Groups** | **Building Perimeter Guards & Office Door Locks** | **NACLs** are stateless perimeter guards checking every person entering/exiting a floor (**Subnet**), needing both entry and exit passes (**Ephemeral Ports**). **Security Groups** are smart stateful locks on individual office doors (**EC2/ENI**) that automatically remember who walked in so they can walk back out. |
| **VPC Peering, Transit Gateway & VPN/DX** | **Private Tunnels, Central Transit Hub & Armored Roads** | **VPC Peering** is a direct underground tunnel between two buildings (non-transitive). **Transit Gateway** is a central Grand Central Station connecting thousands of buildings and offices. **VPN** is an encrypted armored van on public roads; **Direct Connect (DX)** is a private, dedicated highway straight from HQ to the campus. |
| **VPC Endpoints & PrivateLink** | **Private Pneumatic Tubes & Internal Service Windows** | Instead of walking out onto the public street (**Internet**) to visit the post office (**S3/DynamoDB**) or partner suites, **Gateway/Interface Endpoints** create private internal chutes inside the building walls. |
| **Amazon EC2 & AMIs** | **Office Workstations & Standardized Room Blueprints** | **EC2 Instances** are the computers/servers doing the work. **AMIs** are pre-configured room blueprints ("Golden Images"), **User Data** is the automated setup checklist run on Day 1, and **Hibernate** saves desk work to a drawer (**EBS**) before turning off the lights. |
| **Bastion Hosts, Session Manager & IMDSv2** | **Escorted Reception Desk, Remote Admin Console & Employee ID Tag** | **Bastion Hosts** are guarded jump-boxes in the lobby. **Systems Manager (SSM) Session Manager** is a secure, portless remote console requiring zero open doors. **IMDSv2** (`169.254.169.254`) is the badge a worker looks at to check their own name, role, and shift notes. |
| **ENIs, EIPs & Placement Groups** | **Network Jacks, Static Phone Numbers & Desk Seating Charts** | **ENIs** are detachable network cards (**Dual-Home** = two jacks on separate networks). **Elastic IPs** are static public phone numbers. **Placement Groups** arrange desks: **Cluster** (same table for fast teamwork), **Spread** (separate rooms so one leak doesn't ruin all critical machines), **Partition** (separate wings for big data clusters). |
| **Amazon EBS & Instance Stores** | **Detachable Hard Drives & Whiteboard Scratchpads** | **EBS** is a durable external hard drive attached to one workstation in the same room (**AZ**), backed up via **Snapshots** to the central warehouse (**S3**). **Instance Stores** are temporary desk whiteboards—fast for scratch work, but wiped clean if the desk is shut down. |
| **Amazon EFS & FSx** | **Shared Central File Cabinets** | **EFS** is a self-expanding Linux network filing cabinet accessible across multiple floors (**Multi-AZ**). **FSx** provides specialized cabinets: **Windows** (NTFS/SMB), **Lustre** (super-fast HPC), **NetApp ONTAP**, and **OpenZFS**. |
| **Amazon S3** | **Infinite Global Warehouse** | **Buckets** are uniquely named rooms holding unlimited **Objects** (up to 5 TB). Features include **Storage Classes** (front shelf vs. deep cold **Glacier** vault), **Versioning** (keeping old drafts with **Delete Markers**), **Object Lock** (tamper-proof WORM vaults), **Presigned URLs** (temporary guest passes), and **Event Notifications** (ringing a bell to trigger **Lambda/SQS/SNS** when a box arrives). |
| **Amazon Route 53** | **Global Switchboard & Reception Directory** | Translates human names (`example.com`) into building addresses (**A / AAAA / Alias** records). Uses **Health Checks** and **Routing Policies** (Weighted, Failover, Latency, Geolocation) to direct callers to the healthiest, closest branch, while **Resolver Endpoints** bridge on-prem and cloud phonebooks. |

---

## 2. End-to-End Architecture Flowchart

This flowchart illustrates the complete request lifecycle, security layers, networking paths, compute execution, and storage integrations covered across the course.

```mermaid
flowchart TD
    %% Styling
    classDef user fill:#1e293b,stroke:#38bdf8,stroke-width:2px,color:#f8fafc
    classDef iam fill:#3b0764,stroke:#c084fc,stroke-width:2px,color:#faf5ff
    classDef edge fill:#064e3b,stroke:#34d399,stroke-width:2px,color:#ecfdf5
    classDef vpc fill:#0f172a,stroke:#60a5fa,stroke-width:2px,color:#eff6ff
    classDef compute fill:#431407,stroke:#fb923c,stroke-width:2px,color:#fff7ed
    classDef storage fill:#172554,stroke:#818cf8,stroke-width:2px,color:#eef2ff

    %% External & Identity Layer
    User(["🌐 End Users / Clients"]):::user
    OnPrem(["🏢 On-Premises Data Center<br/>(Customer Gateway / On-Prem DNS)"]):::user

    subgraph Identity ["🔐 Identity & Governance Layer (Global)"]
        IAM["<b>AWS IAM & Identity Center (SSO)</b><br/>Root Account (MFA) | Users, Groups & Policies<br/>AWS Managed AD / AD Connector"]:::iam
        STS["<b>AWS STS</b><br/>Assumed Roles & Temporary Credentials"]:::iam
        IAM -->|Issues Temp Tokens| STS
    end

    %% Edge & DNS Layer
    subgraph Edge ["🌍 Edge, DNS & Global Storage"]
        R53["<b>Amazon Route 53</b><br/>Public/Private Hosted Zones | Alias/A Records<br/>Routing Policies (Latency, Failover, Geo) & Health Checks"]:::edge
        S3["<b>Amazon S3 (Object Storage)</b><br/>Buckets & Prefixes | Versioning & Object Lock (WORM)<br/>Classes: Standard -> IA -> Glacier | Presigned URLs<br/>Event Notifications (Lambda, SQS, SNS, EventBridge)"]:::storage
    end

    User -->|1. DNS Query| R53
    User -->|Direct HTTPS / Transfer Accel| S3
    IAM -.->|Bucket Policies, IAM & Access Points| S3

    %% Hybrid Connectivity
    OnPrem <-->|"Encrypted IPSec Tunnel<br/>(Site-to-Site VPN / CloudHub)"| VGW["<b>Virtual Private Gateway (VGW)</b>"]:::vpc
    OnPrem <-->|"Private Dedicated Fiber<br/>(Direct Connect + Public/Private VIF)"| DXGW["<b>Direct Connect Gateway</b>"]:::vpc
    OnPrem <-->|"Central Hub-and-Spoke Router"| TGW["<b>AWS Transit Gateway</b><br/>(VPC, VPN & Peering Attachments)"]:::vpc

    %% VPC Layer
    subgraph VPC ["☁️ Amazon VPC (Regional Isolated Network: e.g., 10.0.0.0/16)"]
        IGW["<b>Internet Gateway (IGW)</b><br/>(IPv4 & IPv6 Public Access)"]:::vpc
        EIGW["<b>Egress-Only IGW</b><br/>(IPv6 Outbound Only)"]:::vpc
        R53Res["<b>Route 53 Resolver (.2 IP)</b><br/>Inbound/Outbound Endpoints & DNS Firewall"]:::vpc
        FlowLogs["<b>VPC Flow Logs & Traffic Mirroring</b><br/>(Monitoring to S3, CloudWatch, GWLB)"]:::vpc

        R53 -->|2. Resolves IP| IGW
        VGW --- VPC
        DXGW --- VPC
        TGW --- VPC
        OnPrem <-->|Hybrid DNS Rules| R53Res

        subgraph PublicSub ["Public Subnet (AZ-A) + Public NACL (Stateless)"]
            NAT["<b>NAT Gateway (with Static EIP)</b><br/>Outbound Internet for Private Subnets"]:::vpc
            Bastion["<b>Bastion Host (Jump Box)</b><br/>Port 22 SSH Locked to Admin IP"]:::compute
            IGW <-->|Route: 0.0.0.0/0| NAT
            IGW <-->|Route: 0.0.0.0/0| Bastion
        end

        subgraph PrivateSub ["Private Subnet (AZ-A & AZ-B) + Private NACL (Stateless)"]
            SG["<b>Security Group (Stateful Firewall)</b><br/>Attached to ENI (Allow Rules Only)"]:::vpc
            
            subgraph EC2Box ["Amazon EC2 Instance (AMI + User Data + Placement Group)"]
                EC2["<b>EC2 Compute</b><br/>ENI (Primary/Secondary IP) | ENA / EFA<br/>IMDSv2 (169.254.169.254) | EC2 Hibernate"]:::compute
                SSM["<b>SSM Agent (Session Manager)</b><br/>Zero-Inbound-Port Console/CLI Access"]:::compute
            end

            VPCE["<b>VPC Endpoints</b><br/>Gateway Endpoint (Free: S3, DynamoDB)<br/>Interface Endpoint (PrivateLink ENI: SSM, KMS)"]:::vpc

            SG --- EC2
            Bastion -.->|SSH Port 22| SG
            NAT <-->|Outbound Traffic| EC2
            EIGW <-->|IPv6 Outbound| EC2
            SSM <-->|Private HTTPS| VPCE
            EC2 -->|Private Backbone Traffic| VPCE
        end

        %% Storage Layer
        subgraph StorageLayer ["💾 Attached Block & Network File Storage"]
            EBS["<b>Amazon EBS (Single-AZ Block)</b><br/>Root & Data Volumes (gp3, io2, st1, sc1)<br/>KMS Encrypted & Incremental Snapshots"]:::storage
            InstStore["<b>EC2 Instance Store</b><br/>Ephemeral Host-Attached Scratch Disk"]:::storage
            EFS["<b>Amazon EFS (Multi-AZ Linux NFS)</b><br/>Auto-Scaling Shared File System"]:::storage
            FSx["<b>Amazon FSx</b><br/>Windows (SMB) | Lustre (HPC) | ONTAP | OpenZFS"]:::storage
        end

        EC2 <-->|Block I/O| EBS
        EC2 <-->|Temp Cache| InstStore
        EC2 <-->|"NFS v4.1 (Port 2049)"| EFS
        EC2 <-->|SMB / Lustre / ZFS| FSx
    end

    %% Cross-Service Connections
    STS -.->|Instance Profile Credentials| EC2
    VPCE -->|AWS Private Backbone| S3
    EBS -.->|Automated Backups| S3
    FSx -.->|Data Integration & Backups| S3

    PeerVPC(["🔗 Peered VPC<br/>(Non-Transitive, Non-Overlapping CIDR)"]):::vpc <-->|VPC Peering| VPC
    Outposts(["🏭 AWS Outposts<br/>(On-Prem Rack/Server)"]):::compute <-->|Extends AWS Region| VPC
```

---

## 3. How Everything Connects: Step-by-Step Request & Data Flow

1. **Identity & Access Control (The Gatekeepers):**
   - Administrators secure the **Root Account** with **MFA**, never create root access keys, and manage day-to-day access via **IAM Users**, **IAM Groups**, and **IAM Policies** (or **IAM Identity Center** for multi-account SSO).
   - Policy evaluation always follows: **Explicit Deny → SCPs → Resource-Based Policies → Identity-Based Policies → Permission Boundaries → Session Policies** (defaulting to **Implicit Deny**).
   - **EC2 instances** never store hardcoded access keys; instead, they assume an **IAM Role** via an **Instance Profile**, receiving temporary credentials from **AWS STS** accessible locally via **IMDSv2** (`169.254.169.254`).

2. **DNS & Traffic Entry (Finding the Door):**
   - A client queries **Amazon Route 53**, which uses **Routing Policies** (Simple, Weighted, Latency, Failover, Geolocation, Geoproximity, Multivalue) and **Health Checks** to return the optimal IP or **Alias** target.
   - Traffic enters the **Amazon VPC** through the **Internet Gateway (IGW)** (for public resources), or from on-premises data centers via **Site-to-Site VPN**, **AWS Direct Connect** (using Private/Public VIFs and **Direct Connect Gateways**), or a central **AWS Transit Gateway**.

3. **Network Filtering & Routing (Hallways & Locks):**
   - **Route Tables** direct packets based on the longest prefix match: public subnets route `0.0.0.0/0` to the **IGW**, while private subnets route outbound internet traffic through a **NAT Gateway** (IPv4) or **Egress-Only IGW** (IPv6).
   - Traffic first passes through stateless **NACLs** at the subnet boundary (requiring explicit inbound and outbound ephemeral port rules) and then through stateful **Security Groups** attached to the instance's **ENI**.

4. **Compute & Administration (Doing the Work):**
   - **EC2 instances** launch from **AMIs**, run startup scripts via **User Data**, optimize hardware placement using **Placement Groups** (Cluster, Spread, Partition), and optimize spend via **Savings Plans**, **Reserved Instances**, or **Spot Instances**.
   - Admins manage private instances securely without opening inbound ports using **AWS Systems Manager (SSM) Session Manager** (routed privately through **VPC Interface Endpoints** powered by **AWS PrivateLink**).

5. **Storage & Persistence (Saving the Results):**
   - **OS & Databases:** Persisted on single-AZ **Amazon EBS** volumes (`gp3`, `io2`) encrypted with KMS and backed up to S3 via **EBS Snapshots**; temporary scratch data uses ephemeral **Instance Stores**.
   - **Shared File Systems:** Linux fleets share multi-AZ storage via **Amazon EFS**, while Windows/HPC workloads mount **Amazon FSx**.
   - **Object & Archival Storage:** Unstructured files and backups live in **Amazon S3**, accessed privately from the VPC via free **Gateway Endpoints**, tiered automatically with **Lifecycle Policies** to **Glacier**, protected with **Versioning/Object Lock**, and integrated into event-driven workflows via **S3 Event Notifications**.
