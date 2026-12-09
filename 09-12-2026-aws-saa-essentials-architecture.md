# 09 Dec 2026 – AWS Certified Solutions Architect Essentials & Cloud Architecture

Notes and core concepts from the **AWS Certified Solutions Architect – Associate (SAA-C03): Certification Essentials** module, focusing on AWS global infrastructure, security responsibility, architectural best practices, resiliency, and CLI configuration.

---

## 🌍 1. AWS Global Infrastructure
* **AWS Regions:** Completely separate geographical areas hosting multiple isolated data centers to provide fault tolerance, stability, and global reach. Standard regions exist alongside specialized **GovCloud** regions for strict government compliance workloads.
* **Availability Zones (AZs):** Isolated, independent clusters of data centers within a Region (typically 3 or more per region) with redundant power, networking, and low-latency connectivity. Physical separation prevents localized disasters (e.g., floods, hurricanes) from taking down an entire region.
  * **AZ Names vs. AZ IDs:** AZ names (e.g., `us-west-2a`) are abstracted labels that map differently across separate AWS accounts. **AZ IDs** (e.g., `usw2-az1`) represent the exact same physical set of data centers across all accounts, which is critical for multi-account infrastructure planning.
* **Edge Locations:** Data centers and telco points of presence (PoPs) used for regional edge caching to deliver content closer to end users with minimal latency.

---

## 🛡️ 2. The Shared Responsibility Model
Security and compliance are split between AWS and the customer:
* **AWS Responsibility ("Security *of* the Cloud"):**
  * Physical security and redundancy of data centers.
  * Underlying hardware maintenance, networking infrastructure, and virtualization layers.
  * Global infrastructure (Regions, AZs, Edge Locations) and managed service software updates/patching.
* **Customer Responsibility ("Security *in* the Cloud"):**
  * Data protection and encryption (at rest and in transit).
  * Data backups to meet business and compliance requirements.
  * Identity and Access Management (authentication, access control, and authorization).
  * Guest operating systems, network configurations, and firewall rules.

---

## 🏛️ 3. AWS Well-Architected Framework (6 Pillars)
A set of architectural principles evaluated using the **AWS Well-Architected Tool** to measure workloads against best practices and document design decisions:

1. **Operational Excellence:** Running and monitoring systems to deliver business value while continuously improving processes (e.g., Operations as Code, frequent small updates, leveraging managed services).
2. **Security:** Protecting data, systems, and assets through defense-in-depth, traceability, identity controls, and encryption (TLS in transit, AES-256 at rest).
3. **Reliability:** Ensuring workloads perform consistently and recover quickly from failures using automated recovery (Auto Scaling groups, DNS failover), chaos/load testing, and multi-AZ/multi-region designs.
4. **Performance Efficiency:** Using the right compute, storage, network, and database resources for the workload while scaling dynamically (e.g., serverless architectures like AWS Lambda, global region placement).
5. **Cost Optimization:** Avoiding unnecessary expenses by adopting consumption-based models, volume discounts, right-sizing instances, and using cold storage for infrequent access.
6. **Sustainability:** Minimizing the environmental impact of cloud workloads by maximizing resource utilization, scaling on demand, and avoiding idle compute capacity.

---

## 🔄 4. High Availability, Fault Tolerance & Disaster Recovery
* **High Availability (HA):** Designing systems to remain operational with minimal downtime (targeting ~99.99% uptime) using redundancy and self-healing mechanisms across multiple AZs (e.g., Load Balancer + Auto Scaling across AZs).
* **Fault Tolerance (FT):** Designing systems to operate with **zero interruption** (targeting 100% uptime) even when components fail, often spanning multiple Regions (e.g., Amazon Aurora Global Database with synchronous replication).
* **Recovery Time Objective (RTO):** The maximum acceptable downtime—how quickly a system must be restored after an outage.
* **Recovery Point Objective (RPO):** The maximum acceptable amount of data loss measured in time—how old the last backup/replicated data can be during a disruption.

---

## 💻 5. AWS CLI Setup & Configuration
* Installed **AWS CLI v2** and verified installation via `aws --version`.
* Configured credentials and profiles using `aws configure` and `aws configure --profile <profile_name>`, storing settings in `~/.aws/config` and `~/.aws/credentials`:
  * **Authentication:** AWS Access Key ID and Secret Access Key.
  * **Defaults:** Default region (e.g., `us-east-1`) and output format (`json`).
* Verified active identity and account context using `aws sts get-caller-identity`.
