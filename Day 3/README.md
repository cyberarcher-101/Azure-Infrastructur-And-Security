# Day 3 – Network Security Groups and Subnet Association

## Objective

Create separate Network Security Groups (NSGs) for the Web and Application subnets, associate each NSG with its intended subnet, and review Azure's default inbound and outbound security rules.

## Environment

| Configuration | Value |
|---|---|
| Resource group | `rg-azsec-foundation` |
| Virtual network | `vnet-azsec-01` |
| Web subnet | `snet-web` |
| Application subnet | `snet-app` |
| Web NSG | `nsg-web-01` |
| Application NSG | `nsg-app-01` |
| Region | India South Central (as recorded in Day 2 documentation) |

## Tasks Completed

- [x] Created the Web Network Security Group (`nsg-web-01`).
- [x] Created the Application Network Security Group (`nsg-app-01`).
- [x] Associated `nsg-web-01` with `snet-web`.
- [x] Associated `nsg-app-01` with `snet-app`.
- [x] Reviewed the default inbound security rules.
- [x] Reviewed the default outbound security rules.
- [x] Reviewed default rule priorities and evaluation behaviour.

## NSG Association

| Network Security Group | Associated subnet | Intended purpose |
|---|---|---|
| `nsg-web-01` | `snet-web` | Apply network traffic controls to the Web tier. |
| `nsg-app-01` | `snet-app` | Apply separate network traffic controls to the Application tier. |

## Default Rule Review

The default NSG rules were inspected for both inbound and outbound traffic.

Key points reviewed:

- Inbound rules control traffic entering the protected network interface or subnet.
- Outbound rules control traffic leaving it.
- Lower numerical priority values are evaluated before higher numerical values.
- The first matching rule determines whether the traffic is allowed or denied.
- Azure provides default virtual-network, Azure Load Balancer and deny rules for inbound traffic, and virtual-network, Internet and deny rules for outbound traffic.

No custom NSG rules were added during Day 3. Custom traffic rules are scheduled for Day 4.

## Validation

| Validation item | Result |
|---|---|
| Web NSG created | Completed, based on portal work reported |
| Application NSG created | Completed, based on portal work reported |
| Web NSG associated with Web subnet | Completed, based on portal work reported |
| Application NSG associated with App subnet | Completed, based on portal work reported |
| Default inbound rules reviewed | Completed, based on portal work reported |
| Default outbound rules reviewed | Completed, based on portal work reported |
| Packet-level traffic testing | Not performed |

**Testing limitation:** No virtual machines or application workloads have been deployed for this baseline. Therefore, this day validates NSG configuration and subnet association; it does not demonstrate packet-level traffic filtering.

## Evidence

Add the actual Azure portal screenshots to the [evidence folder](evidence/). Use the filenames listed in its README.

Do not upload screenshots containing subscription IDs, tenant IDs, personal email addresses, public IP addresses, credentials, tokens, or other sensitive information.

## Learning Outcomes

- Understood the purpose of Network Security Groups in Azure.
- Learned why separate NSGs can be used to apply different controls to different network tiers.
- Practised associating NSGs with subnets.
- Reviewed inbound and outbound traffic filtering.
- Learned how NSG rule priority affects rule evaluation.
- Distinguished configuration review from live network traffic testing.

## Status

**Day 3 implementation:** Completed, as reported.  
**Portal evidence upload:** Pending.  
**GitHub documentation:** Added.  
**Custom NSG rules:** Not in scope for Day 3; planned for Day 4.
