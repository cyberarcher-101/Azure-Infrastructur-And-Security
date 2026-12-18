# Day 5 – Network Security Review

## Objective

Review the Azure network security configuration created in the previous days. The focus was to inspect the Web and Application Network Security Groups (NSGs), review their inbound and outbound rules, confirm their subnet associations, and review the Virtual Network and subnet layout.

This was a configuration review. No live network connectivity or packet-level testing was performed.

## Environment Reviewed

| Configuration | Value |
|---|---|
| Resource group | `rg-azsec-foundation` |
| Virtual network | `vnet-azsec-01` |
| Web subnet | `snet-web` — `10.0.1.0/24` |
| Application subnet | `snet-app` — `10.0.2.0/24` |
| Web NSG | `nsg-web-01` |
| Application NSG | `nsg-app-01` |

> **Addressing note:** The subnet ranges above are the corrected values confirmed during the Day 5 review. Use these values when documenting the current environment.

## Tasks Completed

- [x] Reviewed inbound security rules in the Web NSG.
- [x] Reviewed outbound security rules in the Web NSG.
- [x] Reviewed inbound security rules in the Application NSG.
- [x] Reviewed outbound security rules in the Application NSG.
- [x] Inspected the subnet association of the Web NSG.
- [x] Inspected the subnet association of the Application NSG.
- [x] Opened the Virtual Network configuration and reviewed its subnet layout.
- [x] Confirmed the Web and Application subnet names and CIDR ranges.

## Azure Portal Navigation

### 1. Review the Network Security Groups

1. Sign in to the [Azure portal](https://portal.azure.com/).
2. In the search bar, search for **Network security groups**.
3. Open the Network Security Groups service.
4. Select `nsg-web-01`.
5. Under **Settings**, open **Inbound security rules** and review the configured rules.
6. Under **Settings**, open **Outbound security rules** and review the configured rules.
7. Under **Settings**, open **Subnets** to inspect the subnet association.
8. Repeat the same review for `nsg-app-01`.

### 2. Review the Virtual Network and Subnets

1. Return to the Azure portal search bar.
2. Search for **Virtual networks**.
3. Open the Virtual Networks service and select `vnet-azsec-01`.
4. Under **Settings**, select **Subnets**.
5. Review the subnet names and address ranges shown in the configuration.

The subnet configuration reviewed was:

| Subnet | Address range | Intended tier |
|---|---|---|
| `snet-web` | `10.0.1.0/24` | Web |
| `snet-app` | `10.0.2.0/24` | Application |

## Concepts Reviewed

### 1. Network Security Group (NSG)

A Network Security Group is an Azure network security control that contains rules to allow or deny inbound and outbound network traffic. Rules can evaluate information such as:

- Source and destination IP addresses or service tags
- Source and destination ports
- Protocol, such as TCP, UDP, or Any
- Traffic direction: inbound or outbound
- Rule priority
- Action: Allow or Deny

An NSG can be associated with a subnet or a network interface (NIC). In this project, we inspected the NSG associations at the subnet level.

**Why it matters:** NSGs help restrict communication to only the traffic required by a workload. This supports least privilege and reduces unnecessary network exposure.

### 2. Inbound and Outbound Rules

- **Inbound rules** control traffic entering the scope protected by the NSG.
- **Outbound rules** control traffic leaving the scope protected by the NSG.

Both directions matter. Restricting inbound traffic alone does not provide a complete network security policy; outbound communication should also be reviewed against the workload's requirements.

### 3. Understanding an NSG Rule

A rule is made up of several conditions and an action:

| Field | Meaning |
|---|---|
| Source | Where the traffic originates |
| Source port | Port used by the source; often set to `*` because client ports are commonly dynamic |
| Destination | The target IP address, range, service tag, or other supported target |
| Destination port | The service port being accessed |
| Protocol | The network protocol to match |
| Priority | Determines the order in which rules are evaluated |
| Action | Allows or denies matching traffic |

A rule applies only when its matching conditions are met. Reviewing each field helps identify rules that are broader than necessary.

### 4. NSG Rule Priority

Azure evaluates NSG rules in ascending numerical priority order. A lower number has higher priority and is evaluated first. The first matching rule determines the result.

For example, a rule with priority `100` is evaluated before a rule with priority `200`.

Azure also provides default NSG rules. Custom rules can take precedence over default rules when their priority is higher (that is, when they have a lower numerical value) and their conditions match.

**Why it matters:** A rule may look correct in isolation but produce an unexpected result if another matching rule has a higher priority. Reviewing the full rule list is therefore important.

### 5. NSG-to-Subnet Association

Creating an NSG does not, by itself, apply its rules to a subnet. The NSG must be associated with the relevant subnet or NIC.

During this review, we inspected the subnet associations for the Web and Application NSGs to check that each security policy was attached to its intended network tier.

If an NSG is associated with a subnet, its rules apply to the supported traffic for resources in that subnet. If NSGs are applied at both subnet and NIC levels, traffic must satisfy the applicable rules at both points.

**Why it matters:** Correct association is essential. A well-designed rule set attached to the wrong subnet may not protect the intended resources.

### 6. Virtual Network and Subnet Segmentation

An Azure Virtual Network (VNet) provides a private network boundary for Azure resources. A VNet address space can be divided into smaller networks called subnets.

In this project, the VNet contains separate Web and Application subnets:

- `snet-web` — `10.0.1.0/24`
- `snet-app` — `10.0.2.0/24`

Subnetting separates workload tiers and provides a place to apply different network controls. Subnet address ranges must fit within the VNet address space and must not overlap with one another.

**Why it matters:** Separating Web and Application workloads makes it easier to apply different security policies, manage network traffic, and reduce unnecessary communication between tiers.

## Why This Review Matters

A network configuration should be reviewed as a whole, not only one rule at a time. Day 5 brought together the NSG rule configuration, subnet associations, and VNet layout.

This review helps to:

- Check that both inbound and outbound policies have been considered.
- Confirm that NSGs are associated with the intended subnets.
- Understand how rule fields and priorities affect traffic decisions.
- Confirm the documented subnet names and address ranges.
- Support network segmentation and least-privilege design.
- Identify configuration items that may need further validation.

## Validation Status and Limitations

| Review item | Status |
|---|---|
| Web NSG inbound rules reviewed | Completed |
| Web NSG outbound rules reviewed | Completed |
| Application NSG inbound rules reviewed | Completed |
| Application NSG outbound rules reviewed | Completed |
| Web NSG subnet association inspected | Completed |
| Application NSG subnet association inspected | Completed |
| VNet subnet layout reviewed | Completed |
| Subnet names and CIDR ranges confirmed | Completed |
| Live connectivity or packet-level testing | Not performed |
| Screenshots captured for Day 5 | No |

**Important:** This day records inspection of the Azure configuration. It does not claim that traffic was successfully allowed or blocked in a live test. Actual traffic behaviour can also depend on routing, NIC-level NSGs, workload configuration, and other network controls.

No screenshots were captured for Day 5. No screenshots or evidence folders have been created as part of this documentation update.

## Day 5 Summary

On Day 5, we reviewed the existing network security configuration in Azure. We inspected the inbound and outbound rules of both Web and Application NSGs, checked their subnet associations, and reviewed the VNet and its subnet layout.

The review reinforced how NSG rules filter traffic, how rule priority determines which matching rule is applied, why NSGs must be associated with the correct subnet, and how subnet segmentation separates workload tiers.

The confirmed subnet ranges are `10.0.1.0/24` for the Web subnet and `10.0.2.0/24` for the Application subnet.

**Day 5 outcome:** Configuration review completed. No live connectivity testing was performed, and no screenshots were captured.
