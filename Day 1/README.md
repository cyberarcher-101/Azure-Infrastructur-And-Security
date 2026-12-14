# Day 1 – Environment Setup and Resource Group Creation

**Date:** 12 December 2026

## Objective
Prepare the Azure environment and create the first resource group for the Azure Infrastructure and Security project.

## Tasks Completed

- [x] Verified that the Azure for Students subscription was active.
- [x] Verified that the account had Owner permissions.
- [x] Prepared the GitHub repository.
- [x] Created the Azure Resource Group `rg-azsec-foundation`.
- [x] Selected West India as the resource group location.
- [x] Added the resource tags confirmed in the Azure portal.

## Resource Group Details

| Configuration | Value |
|---|---|
| Resource Group | `rg-azsec-foundation` |
| Azure Region | West India |
| Environment tag | `Lab` |
| Project tag | `AzureSecurityFoundation` |

## Topic Summary – Azure Resource Groups

### What is an Azure Resource Group?
An Azure Resource Group is a logical container used to organize and manage related Azure resources. For this project, it provides a common management boundary for the infrastructure components created as part of the lab.

### Why did we create it?
We created `rg-azsec-foundation` before deploying other resources so that the project components can be organized, managed, monitored and cleaned up together. Resource tags also help identify the purpose and environment of resources.

### Advantages
- **Organization:** Keeps related resources together.
- **Lifecycle management:** Makes it easier to deploy, manage and remove a group of related resources.
- **Access management:** Azure RBAC roles can be assigned at resource-group scope and inherited by supported resources.
- **Governance:** Azure Policy assignments and resource locks can be applied at this scope.
- **Cost visibility:** Helps organize cost analysis and reporting by resource group, although tags and billing data may also be needed for accurate allocation.

### Limitations and considerations
- A resource group is a management container, not a network or security isolation boundary.
- Resources in one resource group can still communicate with resources elsewhere if networking and access controls allow it.
- A resource group has a location for its metadata; the resources inside it can have different supported deployment regions.
- Deleting a resource group can delete the resources contained in it, so cleanup must be deliberate.
- Moving resources between resource groups has service-specific restrictions and dependencies.

### What we accomplished today
We prepared the Azure lab, confirmed subscription access, created `rg-azsec-foundation`, selected its location and applied project tags. This establishes the organizational foundation for the resources deployed in later days.

## Learning Outcome

Learned how to create an Azure Resource Group, select a location, and use resource tags to organize Azure resources.

## Evidence

Add the Resource Group configuration screenshot to the `evidence/` subfolder. See [evidence/README.md](evidence/README.md) for the recommended filename and screenshot guidance.

## Cost and Safety Notes

This is a learning project using an Azure for Students subscription. No billable resources are intended to be deployed without checking their pricing and subscription eligibility first.

## Status

**Day 1 – Environment Setup and Resource Group Creation: Completed.**
