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

## Topic Summary – Azure Network Security Groups (NSGs)

### What is an NSG?
A Network Security Group is an Azure network security control that contains rules to allow or deny inbound and outbound network traffic. Rules can match traffic using properties such as source and destination IP addresses, ports, protocols and direction.

An NSG can be associated with a subnet or a network interface (NIC). When associated with a subnet, its rules apply to the supported network traffic for resources in that subnet.

### Why did we create two NSGs?
We created `nsg-web-01` for the Web subnet and `nsg-app-01` for the Application subnet. Separate NSGs let us define and manage different traffic policies for each workload tier. This supports segmentation and the principle of allowing only the traffic each tier requires.

### How do NSG rules work?
- Rules are evaluated by priority, from the lowest numerical value to the highest.
- The first matching rule determines the allow or deny decision.
- Inbound rules evaluate traffic entering the protected resource or subnet.
- Outbound rules evaluate traffic leaving it.
- Azure includes default rules, including virtual-network and Azure Load Balancer allowances and catch-all deny rules. Custom rules can take precedence when they have a higher priority (lower number).

### Advantages
- **Traffic filtering:** Allows or denies network traffic using IP addresses, ports, protocols and direction.
- **Subnet-level control:** A single NSG association can apply a common policy to resources in a subnet.
- **Workload separation:** Different NSGs can enforce different policies for Web and Application tiers.
- **Stateful filtering:** Return traffic for an allowed connection is automatically permitted; a separate reverse-direction rule is not normally required.
- **Rule visibility:** Rules and priorities can be reviewed and managed centrally in Azure.

### Limitations and considerations
- NSGs provide network-layer and transport-layer filtering; they do not inspect application payloads like a Web Application Firewall or provide full next-generation firewall capabilities.
- NSGs do not replace identity controls, endpoint protection, threat detection or security monitoring.
- A rule that is too broad can expose workloads to unnecessary traffic.
- Large or poorly documented rule sets can become difficult to maintain and troubleshoot.
- An NSG association by itself does not prove that traffic is correctly filtered; effective rules, routing and actual workload traffic must be validated.
- When NSGs are associated at both subnet and NIC levels, the effective result depends on the combined rule evaluation at both points.

### What we accomplished today
We created two NSGs, associated each with its intended subnet, and reviewed the default inbound and outbound rules. We did not add custom rules; that work is planned for Day 4. No VMs or application workloads have been deployed, so Day 3 validates configuration and association rather than packet-level traffic behaviour.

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
**GitHub documentation:** Updated with topic summary.  
**Custom NSG rules:** Not in scope for Day 3; planned for Day 4.
