# Day 4 – Custom NSG Inbound Security Rules

## Objective

Configure custom inbound Network Security Group (NSG) rules for the Web and Application subnets to deny unsolicited Internet-originated SSH and RDP management traffic. Retain Azure's default NSG rules, review rule priority, and document the intended network traffic policy.

## Environment

| Configuration | Value |
|---|---|
| Resource group | `rg-azsec-foundation` |
| Virtual network | `vnet-azsec-01` |
| Web subnet | `snet-web` (`10.20.1.0/24`) |
| Application subnet | `snet-app` (`10.20.2.0/24`) |
| Web NSG | `nsg-web-01` |
| Application NSG | `nsg-app-01` |

## Tasks Completed

- [x] Inspected the existing inbound rules in `nsg-web-01`.
- [x] Inspected the existing inbound rules in `nsg-app-01`.
- [x] Added an Internet-originated SSH deny rule (TCP 22) to the Web NSG.
- [x] Added an Internet-originated RDP deny rule (TCP 3389) to the Web NSG.
- [x] Added an Internet-originated SSH deny rule (TCP 22) to the Application NSG.
- [x] Added an Internet-originated RDP deny rule (TCP 3389) to the Application NSG.
- [x] Retained Azure's default NSG rules.
- [x] Reviewed rule priorities and documented the intended traffic matrix.

## Custom Inbound Rule Design

The following rule design was used for both NSGs:

| Rule name | Source type | Source service tag | Source port | Destination | Destination port | Protocol | Priority | Action |
|---|---|---|---|---|---:|---|---:|---|
| `Deny-Internet-SSH` | Service Tag | Internet | `*` | Any | 22 | TCP | 100 | Deny |
| `Deny-Internet-RDP` | Service Tag | Internet | `*` | Any | 3389 | TCP | 110 | Deny |

**Configuration note:** These are the intended values recorded for the lab. Confirm the actual portal configuration and evidence screenshots before treating each individual setting as independently verified.

## Why Source Type = Service Tag?

The Source field identifies where inbound network traffic originates. The Source Type tells Azure how that source should be specified.

For this lab, **Service Tag** was selected because a service tag represents a Microsoft-maintained group of IP address prefixes. It lets an NSG rule refer to a predefined network category rather than requiring us to manually maintain a list of IP ranges.

Other source types serve different purposes:

- **Any:** Matches traffic from any source.
- **IP Addresses:** Lets the administrator specify individual IP addresses or CIDR ranges.
- **Service Tag:** Selects a predefined group of IP address prefixes.
- **Application Security Group:** Uses an application security group to identify applicable network interfaces/resources as a source or destination.

## Why Source Service Tag = Internet?

The objective was to target unsolicited Internet-originated management traffic.

Selecting the **Internet** service tag tells the NSG to match source addresses represented by Azure's Internet service tag. This is more targeted than selecting **Any**, which would match all source addresses for the other conditions in the rule.

For example, the SSH rule matches inbound traffic when:
1. The source matches the Internet service tag.
2. The destination port is TCP 22.
3. The other rule conditions match.

The NSG then applies the configured **Deny** action.

The same logic applies to TCP 3389 for RDP.

**Important:** The Internet service tag is an Azure-defined set of address prefixes; it should not be described as a perfect trust classification for every physically external or untrusted connection. Service-tag definitions and effective traffic behaviour should be interpreted using Microsoft's documentation and the actual network design.

## Why Not Source = Any?

Using **Any** would make the rule broader. It could also match traffic from internal or other source ranges, depending on the effective network configuration.

Using **Internet** better expresses the specific intent of this lab: deny matching Internet-originated SSH and RDP traffic without indiscriminately denying all possible source traffic on those ports.

This does not mean internal traffic is automatically trusted. Internal communication should also be restricted to explicitly required sources and ports.

## Understanding Destination and Destination Port

- **Destination = Any** means the rule is not limited to one destination IP address or destination range within the NSG's scope.
- **Destination port = 22 or 3389** narrows the rule to the selected management port.
- **Source port = `*`** is used because client-side source ports are generally ephemeral and are not the service port being protected.

The combination is therefore: match Internet-tagged sources attempting to reach any destination covered by this NSG on the specified TCP management port, then deny the traffic.

## Rule Priority and Default Rules

NSG rules are evaluated in ascending numerical priority order: a lower number is evaluated before a higher number. The first matching rule determines the result.

The custom rules use priorities 100 and 110 so they are evaluated before the standard default inbound rules, whose priorities include:

| Default inbound rule | Priority | Action |
|---|---:|---|
| AllowVNetInBound | 65000 | Allow |
| AllowAzureLoadBalancerInBound | 65001 | Allow |
| DenyAllInBound | 65500 | Deny |

Do not assume the custom deny rules will win against every possible custom rule: a conflicting matching Allow rule with a lower numerical priority (for example, priority 90) would be evaluated first. Review the complete rule set for conflicts.

The default `DenyAllInBound` rule remains as the fallback for inbound traffic that has not matched an earlier rule.

## Intended Network Traffic Matrix

| Source | Destination | Protocol / port | Intended action | Reason |
|---|---|---|---|---|
| Internet | Web subnet | TCP 22 (SSH) | Deny | Prevent unsolicited Internet-originated SSH management access. |
| Internet | Web subnet | TCP 3389 (RDP) | Deny | Prevent unsolicited Internet-originated RDP management access. |
| Internet | Application subnet | TCP 22 (SSH) | Deny | Keep application-tier management access from the Internet blocked. |
| Internet | Application subnet | TCP 3389 (RDP) | Deny | Keep application-tier management access from the Internet blocked. |
| Web subnet | Application subnet | Application-specific | Allow only if required | Future application communication must be defined by actual workload requirements and a restricted source/port. |
| Other unmatched inbound traffic | Protected subnet | Any | Deny by default | Azure's default `DenyAllInBound` rule provides the fallback. |

**Scope clarification:** The Web-to-Application row documents an intended future flow only. No allow rule was added for it because no workload or required application port has been deployed or established.

## Why These Controls Matter

- Reduce unnecessary exposure of remote administration services.
- Apply consistent inbound restrictions to both network tiers.
- Support network segmentation and defence in depth.
- Make the intended traffic policy explicit and reviewable.
- Avoid broad allow rules that permit traffic without a defined business requirement.

## Validation and Evidence

The Day 4 evidence folder follows the same structure as Day 3. Add the actual, redacted Azure portal screenshots to [`evidence/`](evidence/). The evidence checklist and recommended filenames are maintained in [`evidence/README.md`](evidence/README.md).

| Evidence filename | Expected content | Evidence status |
|---|---|---|
| `04-nsg-web-inbound-rules.png` | Web NSG inbound rules showing the custom SSH/RDP deny rules and default rules | Upload pending |
| `04-nsg-app-inbound-rules.png` | Application NSG inbound rules showing the custom SSH/RDP deny rules and default rules | Upload pending |
| `04-nsg-web-ssh-rule.png` | Web NSG SSH deny rule configuration details | Upload pending |
| `04-nsg-web-rdp-rule.png` | Web NSG RDP deny rule configuration details | Upload pending |
| `04-nsg-app-ssh-rule.png` | Application NSG SSH deny rule configuration details | Upload pending |
| `04-nsg-app-rdp-rule.png` | Application NSG RDP deny rule configuration details | Upload pending |
| `04-traffic-matrix.png` | Documented intended network traffic matrix | Upload pending |

### Validation status

| Validation item | Status |
|---|---|
| Existing inbound rules inspected in both NSGs | Completed, as reported |
| Custom SSH/RDP deny rules configured in both NSGs | Completed, as reported |
| Default rules retained | Completed, as reported |
| Rule priority and intended traffic matrix reviewed | Completed, as reported |
| Screenshot evidence committed to GitHub | Pending |
| Packet-level connectivity testing | Not performed |

**Testing limitation:** No virtual machines or application workloads are deployed in this baseline. Therefore, this day documents and reviews NSG configuration; it does not demonstrate packet-level connectivity or prove traffic blocking through a live connection test.

## Key Learning Outcomes

- Understood how the Source field identifies the origin of inbound traffic.
- Distinguished source types such as Any, IP Addresses, Service Tag and Application Security Group.
- Learned why a service tag can simplify source-prefix management.
- Understood why the Internet service tag was selected instead of Any for this specific objective.
- Reviewed the meaning of Destination = Any, destination ports and wildcard source ports.
- Practised NSG priority reasoning and retained the default inbound deny rule.
- Distinguished configuration review from live packet-level testing.

## Official Microsoft References

- [Network Security Groups overview](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)
- [Create, change, or delete a network security group](https://learn.microsoft.com/en-us/azure/virtual-network/manage-network-security-group)
- [Azure service tags overview](https://learn.microsoft.com/en-us/azure/virtual-network/service-tags-overview)

## Day 4 Outcome

Custom inbound SSH and RDP deny rules were configured for both the Web and Application NSGs, using the Internet service tag as the source. Azure's default rules were retained, and the intended network traffic matrix and rule-selection rationale were documented.

**Day 4 implementation:** Completed, as reported.  
**GitHub documentation:** Added.  
**Portal screenshots:** Pending upload.  
**Packet-level testing:** Not performed.
