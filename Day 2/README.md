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

## Troubleshooting Note – Azure Region Restriction During VNet Deployment

During the initial attempt to create `vnet-azsec-01`, we selected the **West India** region. Azure rejected the deployment because the subscription had an Azure Policy assignment named **Allowed resource deployment regions** (`sys.regionrestriction`). This policy restricts which Azure regions can be used to deploy resources under the subscription; therefore, the selected region was not permitted by the policy.

To identify the cause, we reviewed the failed deployment details in the Azure portal rather than assuming that the VNet configuration or address ranges were incorrect. The deployment error identified the region-restriction policy assignment, which showed that this was a subscription policy restriction and not a problem with the VNet name, CIDR address space, or subnet configuration.

**How we checked the permitted regions in the Azure portal:**

1. Sign in to the [Azure portal](https://portal.azure.com/).
2. In the top search bar, search for **Policy** and open the **Policy** service.
3. In the Policy left-hand navigation, open **Assignments**.
4. Check the assignments at the subscription scope used by the lab. Locate **Allowed resource deployment regions** (the assignment named `sys.regionrestriction`).
5. Open that policy assignment and review its **Parameters**. The allowed-location parameter lists the Azure regions permitted by that assignment. We used this list to identify a region we could select for the VNet deployment.
6. To inspect the deployment failure itself, open the relevant **Resource group** in the Azure portal, select **Deployments** under its resource-management options, open the failed deployment, and review **Operation details** / the error message. The policy denial identifies the policy assignment responsible for blocking the selected location.

The exact labels can vary slightly with portal updates and the policy's configuration. If the assignment is not visible at the subscription scope, check whether it is inherited from a parent management group or another scope, and confirm that you are viewing the same subscription used for the deployment. The allowed locations are determined by the policy assignment's configured parameters, not by a general list of regions available to every Azure customer.

**Remediation:** We changed the deployment region from **West India** to **India South Central**, which was permitted by the policy. We then retried the VNet deployment, and Azure reported that the deployment succeeded. We retained the planned VNet address space (`10.0.0.0/16`) and subnet address plan.

**What we learned:** Azure resource deployment can be restricted by Azure Policy, including policies that limit allowed locations. When a deployment fails, inspect the deployment error details and policy information to identify the actual cause before changing unrelated configuration. Always choose a region permitted by the subscription's policy assignments.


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
