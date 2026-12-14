# Day 2 – Azure Virtual Network and Subnet Configuration

## Objective
Deploy an Azure Virtual Network (VNet) and create separate Web and Application subnets to establish basic network segmentation.

## Deployed Environment

| Setting | Value |
|---|---|
| Resource group | `rg-azsec-foundation` |
| Virtual network | `vnet-azsec-01` |
| Azure region | India South Central |
| VNet address space | `10.0.0.0/16` |

## Network Address Plan

| Component | Name | IP address range | Status |
|---|---|---|---|
| Virtual Network | `vnet-azsec-01` | `10.0.0.0/16` | Deployed |
| Web subnet | `snet-web` | `10.0.1.0/24` | Created and verified |
| Application subnet | `snet-app` | `10.0.2.0/24` | Created and verified |

## Implementation Progress

- [x] Plan the VNet address space.
- [x] Create the Azure Virtual Network.
- [x] Create the Web subnet (`snet-web`).
- [x] Create the Application subnet (`snet-app`).
- [x] Verify subnet address ranges and boundaries in the Azure portal.
- [x] Capture configuration screenshots.
- [x] Document final validation results.

## Validation Results

The Azure portal evidence confirms the VNet address space is `10.0.0.0/16`. The subnet list displays the following entries:

| Subnet | Address range |
|---|---|
| Default | `10.0.0.0/24` |
| Web (`snet-web`) | `10.0.1.0/24` |
| Application (`snet-app`) | `10.0.2.0/24` |

The Web and Application subnet ranges are within the VNet address space and do not overlap. The portal also displayed a successful VNet deployment notification.

## Troubleshooting Note

The initial VNet deployment in West India was denied by an Azure Policy assignment named **Allowed resource deployment regions** (`sys.regionrestriction`). The policy allowed only specific deployment regions. The deployment succeeded after selecting **India South Central**, an allowed region. The VNet address plan was retained.

## Topic Summary – Azure Virtual Network and Subnets

### What is an Azure Virtual Network?
An Azure Virtual Network (VNet) is a private network boundary in Azure that allows supported resources to communicate with one another, with on-premises networks and with the internet when connectivity is configured. It provides the network foundation for cloud workloads.

A subnet is a smaller IP address range within a VNet. Subnets divide the virtual network into logical segments so that different workload tiers can be organized and controlled separately.

### Why did we create it?
We created `vnet-azsec-01` to establish the private network for our lab. We divided it into a Web subnet and an Application subnet to separate two workload roles. This prepares the environment for applying different network security controls to each tier.

### Advantages
- **Network isolation and organization:** Resources can be grouped into logical network segments.
- **Private communication:** Azure resources can communicate over private IP addresses within the VNet when network rules and routes permit it.
- **Security integration:** Subnets can be associated with Network Security Groups and other supported network controls.
- **Connectivity options:** VNets support connectivity patterns such as VNet peering, VPN Gateway and ExpressRoute, subject to configuration and service requirements.
- **Address planning:** CIDR ranges provide a structured way to allocate private IP addresses.

### Limitations and considerations
- Creating subnets alone does not enforce traffic filtering; security controls such as NSGs and appropriate routing must be configured.
- Address ranges must be planned carefully to avoid overlap with connected networks.
- Some Azure services require dedicated subnet sizes, names or delegation settings.
- VNet connectivity does not automatically mean every workload should be allowed to communicate; routing and security rules still matter.
- Network configuration can become complex as the number of subnets, peerings, routes and connected networks increases.

### What we accomplished today
We deployed `vnet-azsec-01` and created separate Web and Application subnets. We verified that the subnet ranges sit within the VNet address space and do not overlap. This gives the project a segmented network foundation for the NSGs configured on Day 3.

## Evidence

Screenshots are stored in the [evidence folder](evidence/):

- `02-vnet-deployment.png` – successful deployment notification.
- `02-vnet-address-space.png` – VNet overview and address space.
- `02-subnet-web.png` – subnet list showing the Web and Application subnet ranges.
- `02-subnet-app.png` – currently uploaded with the same file content as `02-subnet-web.png`; replace it with a separate Application subnet detail screenshot if you want distinct evidence for each subnet.

## Current Status

**Implementation:** Complete.  
**Validation:** Address space and subnet ranges verified in the Azure portal.  
**Evidence:** Uploaded to GitHub; one duplicated subnet screenshot remains to be replaced with a distinct Application subnet detail capture.
