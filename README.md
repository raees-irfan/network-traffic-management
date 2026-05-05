# Azure Network Traffic Management
## AZ-104 Lab 06 — Load Balancer & Application Gateway

## Project Overview
Implemented a two-tier load balancing architecture on Azure
using an Azure Load Balancer (Layer 4) and Azure Application 
Gateway (Layer 7) with URL path-based routing across three 
virtual machines.

## Architecture
![Architecture Diagram](architecture/architecture-diagram.png)

## What Was Built
- 1 Virtual Network (10.60.0.0/22) with 4 subnets
- 3 Windows Server 2019 VMs running IIS
- 1 Azure Load Balancer (Standard SKU)
  - Distributes traffic across vm0 and vm1
  - Health probe on port 80
- 1 Azure Application Gateway (Standard V2)
  - Path-based routing
  - /image/* → vm1
  - /video/* → vm2
- 1 Network Security Group (RDP + HTTP rules)

## Key Concepts Demonstrated
- Layer 4 vs Layer 7 load balancing
- URL path-based routing
- Health probes and circuit breaker pattern
- Network segmentation (dedicated App GW subnet)
- Workload isolation (vm2 reserved for video only)
- Infrastructure as Code via ARM templates

## Architecture Decisions
| Decision | Reason |
|---|---|
| vm2 excluded from LB | Reserved exclusively for video workload |
| Dedicated App GW subnet | Azure requirement + network segmentation |
| Standard SKU for LB | Required for health probes + static IP |
| Path-based routing | Route /image/ and /video/ to specialist VMs |

## Screenshots
### Load Balancer
![Load Balancer](screenshots/load-balancer.png)

### Application Gateway Backend Health
![Backend Health](screenshots/backend-health.png)

### Path-based Routing Result
![Image Routing](screenshots/image-routing.png)
![Video Routing](screenshots/video-routing.png)

## Real World Application
This architecture mirrors patterns used by companies like:
- Netflix — isolating video streaming from general API traffic
- YouTube — routing media requests to specialist servers
- Uber — directing different API paths to different microservices

## Technologies Used
- Microsoft Azure
- Azure Load Balancer (Standard)
- Azure Application Gateway (Standard V2)
- Azure Virtual Network
- ARM Templates (Infrastructure as Code)
- IIS (Windows Server 2019)
- PowerShell (custom script extensions)

## How to Deploy
1. Clone this repository
2. Go to Azure Portal → Deploy a custom template
3. Load template/az104-06-vms-template.json
4. Provide admin password
5. Follow setup steps in the lab guide
