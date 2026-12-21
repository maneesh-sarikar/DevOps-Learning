# AWS Learning Journey | Modules 11-14

**Date:** 21/12/2026  
**Course:** AWS Certified Solutions Architect - Associate (SAA-C03): Core Services  
**Platform:** Pluralsight

## Module 11: EC2 Networking and Performance Scenarios

- **Elastic Network Interfaces (ENIs):** Virtual network interfaces with private IP addresses and security groups. Secondary ENIs enable separate network paths for workloads and must attach to instances in the same Availability Zone.
- **Elastic IP addresses:** Static public IPv4 addresses that can be associated with EC2 resources; unlike automatically assigned public IPs, they can be remapped. Public IPv4 usage may incur charges.
- **EC2 placement groups:** Cluster placement groups prioritize low-latency, high-throughput networking; spread groups separate instances across underlying hardware; partition groups isolate groups of instances to reduce correlated failures.
- **AWS Outposts:** AWS-managed infrastructure deployed on premises for workloads requiring local processing, low latency, or data residency.

## Module 12: EC2 Price Optimizations

- **On-Demand Instances:** Pay for compute without a long-term commitment; suitable for variable or unpredictable workloads.
- **Reserved Instances:** Billing discounts in exchange for a one- or three-year commitment; regional RIs do not reserve capacity by default.
- **On-Demand Capacity Reservations:** Reserve EC2 capacity in a specific Availability Zone; capacity reservation is separate from pricing discounts.
- **Savings Plans:** Commit to consistent compute spending for discounted eligible usage, with flexibility depending on plan type.
- **Spot Instances:** Use spare EC2 capacity at discounted rates, with the possibility of interruption; suited to fault-tolerant, flexible workloads.
- **Pricing selection:** Match workload predictability, interruption tolerance, and capacity requirements to the appropriate purchasing option.

## Module 13: Network Storage and Elastic File Systems

- **Amazon EFS:** Elastic, managed NFS file storage that multiple Linux EC2 instances can mount concurrently, including across Availability Zones when configured appropriately.
- **EFS performance and throughput:** Understand performance modes, throughput options, and the trade-offs between elasticity and provisioned capacity.
- **EFS access and security:** Mount targets, security groups, network connectivity, encryption, and access points control access to shared files.
- **Amazon FSx for Windows File Server:** Managed Windows-compatible file storage with SMB and Active Directory integration.
- **Amazon FSx for Lustre:** High-performance file systems for compute-intensive workloads and analytics.
- **Amazon FSx for NetApp ONTAP:** Managed ONTAP file systems for workloads requiring NetApp features and protocols.
- **Amazon FSx for OpenZFS:** Managed file storage for applications that use OpenZFS capabilities.

## Module 14: Amazon S3 Overview

- **Amazon S3 fundamentals:** Regional object storage accessed through a global service interface; stores data as objects inside buckets.
- **Buckets and objects:** Bucket names, object keys, metadata, object size considerations, and regional placement.
- **S3 storage classes:** Choose storage classes based on access frequency, retrieval requirements, resilience, and cost.
- **Multipart upload:** Upload large objects in parts for improved reliability and efficiency.
- **S3 versioning:** Retain multiple versions of objects to support recovery from overwrites and deletions.
- **Lifecycle rules:** Transition objects between storage classes or expire them automatically based on defined policies.
- **Replication:** Copy eligible objects between buckets in the same or different AWS Regions when configured.

## Key Takeaways

- EC2 networking features help balance connectivity, performance, and availability.
- EC2 purchasing options should reflect workload duration and interruption tolerance.
- EFS and FSx support shared file-system workloads, while S3 provides scalable object storage.
- S3 storage classes, versioning, lifecycle management, and replication support cost control and data management.
