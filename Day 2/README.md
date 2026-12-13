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
