# Difference between Region, AD and FD
## Region
_A Region is a collection of data centers located in a particular part of the world. It allows users to deploy cloud resources close to their customers or operations to reduce latency and meet data residency requirements. For example, regions include India West (Mumbai), US East (Ashburn),etc._
### Key Purposes of OCI Regions
- Geographic Proximity: Regions let businesses deploy resources closer to their users, reducing latency and improving performance.
- Disaster Recovery & Resilience: By spreading workloads across multiple regions, organizations can build strong disaster recovery strategies and maintain business continuity.
- Performance Optimization: Deploying workloads in regions near end-users improves application speed and responsiveness.
## Availability Domain(AD)
Availability Domain is an isolated data center within a region. 
### Key Characteristics of Availability Domains
- Physical Isolation: Each AD has its own power, cooling, and network infrastructure, ensuring independence.
- Fault Tolerance: Failures in one AD are unlikely to impact another, reducing risk of downtime.
- Disaster Recovery: Deploy applications in different ADs within the same Region for resilience.
## Fault Domain(FD)
_A Fault Domain is a group of hardware inside an Availability Domain and a logical subdivision that helps protect workloads from localized hardware failures._
### Key Characteristics of Fault Domain
- Subdivision of Availability Domains: Each AD is divided into multiple Fault Domains, typically three.
- Logical Hardware Grouping: An FD represents a set of physical hardware (servers, racks) within an AD.
- Operational Continuity: Even if one FD experiences hardware issues, other FDs in the same AD continue to function normally.

### In short

<img width="720" height="261" alt="image" src="https://github.com/user-attachments/assets/d2e112f3-53ee-4723-9005-9dd23ea58e17" />







