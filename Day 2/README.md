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
| Web subnet | `snet-web` | `10.0.1.0/24` | Created |
| Application subnet | `snet-app` | `10.0.2.0/24` | Created |

## Implementation Progress

- [x] Plan the VNet address space.
- [x] Create the Azure Virtual Network.
- [x] Create the Web subnet (`snet-web`).
- [x] Create the Application subnet (`snet-app`).
- [ ] Verify subnet address ranges and boundaries in the Azure portal.
- [ ] Capture configuration screenshots.
- [ ] Document final validation results.

## Troubleshooting Note

The initial VNet deployment in West India was denied by an Azure Policy assignment named **Allowed resource deployment regions** (`sys.regionrestriction`). The policy allowed only specific deployment regions. The deployment succeeded after selecting **India South Central**, an allowed region. The VNet address plan was retained.

## Evidence

Add screenshots to the `evidence/` subfolder. See [evidence/README.md](evidence/README.md) for the required filenames and guidance.

## Current Status

**Implementation:** VNet and both subnets created.  
**Remaining:** Portal verification, screenshots, and final validation documentation.
