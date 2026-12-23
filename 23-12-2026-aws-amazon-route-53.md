# AWS Learning Journey | Module 17: Amazon Route 53

**Date:** 23/12/2026  
**Course:** AWS Certified Solutions Architect - Associate (SAA-C03): Core Services  
**Platform:** Pluralsight

## Amazon Route 53: Zones, Records, Policies, and Health Checks

### DNS and Hosted Zones
- **DNS fundamentals:** Translates domain names into DNS records so clients can locate services. Route 53 provides highly available managed DNS.
- **Public hosted zones:** Hold DNS records that can be resolved on the public internet.
- **Private hosted zones:** Resolve internal DNS names from associated VPCs without publishing them publicly.
- **Domain registration:** Register and manage domain names, then configure authoritative name servers and DNS records.

### DNS Records
- **A and AAAA:** Map hostnames to IPv4 and IPv6 addresses.
- **CNAME:** Alias one DNS name to another; cannot be used at the zone apex.
- **Alias records:** Route 53-specific records that can point to supported AWS resources, including load balancers and CloudFront distributions, and can work at the zone apex.
- **MX, TXT, NS, SOA:** Support mail routing, text-based verification, delegated name servers, and zone metadata.
- **TTL:** Controls how long DNS resolvers cache a response; affects how quickly DNS changes propagate to clients.

### Routing Policies
- **Simple:** Standard response for a single resource or multiple records without special routing logic.
- **Weighted:** Split responses across endpoints by configured relative weights, useful for gradual deployments.
- **Failover:** Route to a secondary endpoint when the primary becomes unhealthy, based on health checks.
- **Latency-based:** Respond using the AWS Region with the best measured latency for the requester.
- **Geolocation:** Choose a response based on the geographic location of the DNS requester.
- **Geoproximity:** Route by resource and requester location, with optional bias, using Route 53 Traffic Flow.
- **Multivalue answer:** Return multiple healthy records, providing basic DNS-level response distribution; not a replacement for a load balancer.
- **IP-based:** Route based on defined client IP CIDR ranges when supported by the chosen setup.

### Health Checks and Traffic Flow
- **Endpoint health checks:** Monitor publicly reachable endpoints and use results to influence DNS failover.
- **Calculated health checks:** Combine the status of multiple child health checks.
- **Private resources:** Route 53 public health checkers cannot directly reach private VPC endpoints; use CloudWatch metric/alarm-based approaches where appropriate.
- **Traffic Flow:** Visual editor for creating and managing complex DNS routing configurations.

## Key Takeaways
- Hosted zones define where DNS records are published and resolved.
- Select routing policies based on failover, latency, traffic splitting, and geography requirements.
- DNS-based failover depends on health checks and caching, so it is not instantaneous.

