# Day 7 – Weekly Infrastructure and Security Review

## Objective

Complete the Week 1 checkpoint for Project 01 by reviewing the Azure resources created during Days 1–6, verifying naming and tags, reviewing network and Storage Account security configurations, checking cost exposure, and recording the current architecture and findings.

No new Azure infrastructure was deployed during this review.

## Environment

| Configuration | Value |
|---|---|
| Cloud platform | Microsoft Azure |
| Subscription | Azure for Students |
| Resource group | `rg-azsec-foundation` |
| Virtual network | `vnet-azsec-01` |
| Web subnet | `snet-web` — `10.0.1.0/24` |
| Application subnet | `snet-app` — `10.0.2.0/24` |
| Network security groups | `nsg-web-01`, `nsg-app-01` |
| Region | India South Central |

The Storage Account's globally unique name is not repeated here. Refer to the Day 6 documentation and the Azure portal for its exact name.

## Review Activities

- [x] Reviewed the project Resource Group and its resources.
- [x] Checked resource naming conventions against the project design.
- [x] Reviewed the Resource Group tags.
- [x] Reviewed the VNet address space, subnet configuration, and NSG associations.
- [x] Reviewed the Storage Account created on Day 6 and its security configuration.
- [x] Reviewed Cost Management for unexpected resources and expenditure.
- [x] Recorded the Week 1 checkpoint findings and architecture overview.

## Azure Portal Review Procedure

### 1. Resource inventory

1. Open the Azure portal.
2. Search for **Resource groups**.
3. Open `rg-azsec-foundation`.
4. Review the resources listed in the resource group.
5. Confirm that the expected project resources are present and that no unexpected resources were identified.

**Result:** The user reviewed the project resource group and confirmed that the resources were present as expected under the SOP and the instructions followed during the project.

### 2. Naming and tags

1. From the Resource Group, review the resource names.
2. Open the Resource Group's **Tags** blade.
3. Check the existing metadata tags and their values.

The review was reported as consistent with the project configuration. No resources were renamed during this checkpoint.

Tags are metadata key-value pairs used to organise resources, identify ownership or environment, and support reporting and cost allocation. Tags do not enforce access control or provide a security boundary.

### 3. Network configuration

1. Open **Virtual networks** and select `vnet-azsec-01`.
2. Review the VNet address space.
3. Open **Subnets** and inspect `snet-web` and `snet-app`.
4. Confirm the intended NSG is associated with each subnet.
5. Review the existing NSG rules for priorities, sources, destinations, ports, protocols, and actions.

**Result:** The user reported that the network configuration and NSG associations were reviewed and matched the expected project configuration.

**Validation boundary:** This was a configuration review. No VM or application workload was deployed, so this review does not demonstrate packet-level connectivity or end-to-end traffic filtering.

### 4. Storage Account security

1. Open **Storage accounts** and select the project Storage Account.
2. Open **Configuration** and review secure transfer, minimum TLS, and anonymous Blob access.
3. Review **Networking** and the selected-network configuration.
4. Review the other security and data-protection settings recorded in the Day 6 documentation.

**Result:** The user confirmed that the Storage Account configuration was reviewed and matched the SOP and the Day 6 implementation notes.

For the detailed settings and their validation boundaries, see [Day 6 – Secure an Azure Storage Account](../Day%206/README.md).

### 5. Cost exposure review

1. Open **Cost Management** in the Azure portal.
2. Open **Cost analysis**, where available.
3. Select the Azure for Students subscription and review the available billing period.
4. Inspect the reported resources and service-level costs.

**Observed result, as reported by the user:**

- No unexpected resources were identified.
- The Storage Account was the only resource shown with a reported amount.
- The displayed amount was below **0.01**.
- No other unexpected expenditure was identified.

**Reporting limitation:** The currency, exact amount, and billing-period dates were not recorded in the session. Therefore, the figure is retained as displayed by the user and should not be interpreted as a complete final invoice or a guarantee of zero future charges. Cost Management data can also be delayed.

## Week 1 Architecture Overview

The following is a logical architecture sketch based on the resources and configuration documented during Week 1. It does not represent live workload connectivity.

```mermaid
flowchart TB
    A["Azure Subscription"] --> B["Resource Group: rg-azsec-foundation"]
    B --> C["VNet: vnet-azsec-01"]
    C --> D["Web subnet: snet-web"]
    C --> E["Application subnet: snet-app"]
    D --- F["NSG: nsg-web-01"]
    E --- G["NSG: nsg-app-01"]
    B --> H["Azure Storage Account"]
    D -. "Microsoft.Storage service endpoint and selected-network rule documented on Day 6" .-> H
```

The VNet contains separate Web and Application subnets. Each subnet has its corresponding NSG. The Storage Account is configured with security and network restrictions documented on Day 6.

## Key Concepts

### Resource inventory review

A resource inventory review checks that deployed resources are expected, correctly named, located in the intended resource group, and consistent with the documented design. It helps identify configuration drift and unintended deployments.

### Naming convention

A naming convention is a consistent pattern for resource names. It makes resource type, purpose, tier, and instance easier to identify and manage.

### Azure resource tags

Tags are metadata labels attached to Azure resources. They support organisation, ownership identification, reporting, and cost analysis. Tags are not a substitute for Azure RBAC or Azure Policy.

### Configuration validation versus functional testing

Configuration validation checks settings shown in the Azure control plane. Functional testing checks actual behaviour, such as whether a workload can connect or whether a request is allowed or denied. Because this lab has no deployed VM or application workload, network validation remains configuration-based.

### Cost exposure review

Cost exposure review examines resource usage and reported charges to identify unexpected spending. A displayed low amount is not a spending cap; continue monitoring the subscription and review pricing before enabling additional services.

## Day 7 Validation Summary

| Review area | Result |
|---|---|
| Resource inventory | Reviewed; user confirmed expected resources |
| Naming conventions | Reviewed; no deviation reported |
| Resource tags | Reviewed; consistent with project configuration |
| VNet and subnet configuration | Reviewed |
| NSG associations and rules | Reviewed |
| Storage Account security | Reviewed; confirmed against SOP |
| Cost exposure | No unexpected resources identified; Storage Account displayed below 0.01 |
| Live network connectivity | Not tested; no workload deployed |
| Exact currency and billing period | Not recorded |

## Evidence

The Day 7 activity was a review of existing Azure configuration and Cost Management. No new screenshots were supplied during this documentation update.

Suggested evidence to add if captured:

| Suggested filename | Evidence |
|---|---|
| `01-resource-inventory-review.png` | Resource Group resource overview |
| `02-resource-tags-review.png` | Resource Group tags |
| `03-network-configuration-review.png` | VNet, subnet prefixes, and NSG associations |
| `04-storage-security-review.png` | Storage Account security configuration |
| `05-cost-management-review.png` | Cost Analysis view, with subscription and personal identifiers redacted |

Only add screenshots that were actually captured. Redact subscription IDs, tenant IDs, email addresses, and other personal or sensitive identifiers.

## Day 7 Summary

Day 7 completed the first weekly review of the Azure Infrastructure and Security project. The existing Resource Group, resource names, tags, VNet, subnets, NSG associations, and Storage Account security configuration were reviewed. The user confirmed that the environment matched the SOP and the implementation instructions followed during the first six days.

Cost Management was also reviewed. No unexpected resources were identified. The Storage Account was the only resource showing a reported amount, below 0.01 as displayed in the portal. The exact currency and billing period were not recorded, so continued cost monitoring remains important.

No new Azure resources were created during this checkpoint. The review was configuration-based and did not include live network or application testing.

**Week 1 checkpoint: Completed**, based on the reviews reported by the user. The next planned activity is Day 8 – create an Entra security group for the lab and assign the built-in Reader role at the Resource Group scope, subject to available permissions.
