# Day 11 – Azure Policy Investigation and Remediation

## Objective

Investigate an Azure Policy compliance finding, identify the affected Storage Account, apply a security configuration change, and verify the result through a subsequent policy evaluation.

This exercise demonstrates a practical cloud-security workflow:

**Identify → Investigate → Remediate → Re-evaluate → Document**

## 1. Identify: Initial compliance finding

During the initial review of **Azure Policy → Compliance**, the following policy was identified as non-compliant:

- **Policy:** Storage accounts should restrict network access
- **Affected resource:** `stazsec250874`
- **Resource group:** `rg-azsec-foundation`
- **Initial state:** Non-compliant

The other assigned policy, **Secure transfer to storage accounts should be enabled**, was also reviewed.

## 2. Investigate: Review the affected resource

Opened the policy compliance details and inspected the affected Storage Account.

The investigation focused on the Storage Account's network access configuration and the requirement to restrict access to approved network sources.

## 3. Remediate: Restrict network access

Navigated to:

`Azure Portal → Storage accounts → stazsec250874 → Security + networking → Networking`

Changed **Public network access** to:

**Enabled from selected virtual networks and IP addresses**

This limits network access through the public endpoint to the virtual networks and IP addresses permitted by the Storage Account's network rules, rather than allowing access from all networks.

### Security value

- Reduces exposure to untrusted network sources.
- Applies network-level restrictions to the Storage Account.
- Supports a defence-in-depth approach alongside identity-based authentication and authorization.

**Important:** Network restrictions do not replace authentication or data-plane authorization. A permitted network source does not automatically receive permission to access storage data.

## 4. Re-evaluate: Verify the policy result

After changing the network configuration, reviewed the Azure Policy compliance results again.

The subsequent evaluation showed:

| Policy | Final compliance state |
|---|---|
| Storage accounts should restrict network access | Compliant |
| Secure transfer to storage accounts should be enabled | Compliant |

The compliance dashboard showed:

- **Overall resource compliance:** 100%
- **Compliant resources:** 1
- **Non-compliant resources:** 0

The policy detail view also showed the Storage Account as Compliant.

## 5. Validation record

| Activity | Result |
|---|---|
| Review initial policy compliance | Completed |
| Identify the affected Storage Account | Completed |
| Inspect policy compliance details | Completed |
| Change the network access setting | Completed |
| Review the subsequent policy evaluation | Passed |
| Confirm both assigned policies show Compliant | Passed |

## 6. Analyst observations and limitations

- Azure Policy with an **Audit** effect reports whether resources meet a policy requirement; it does not automatically change the resource configuration.
- The network configuration was changed manually, and the subsequent policy evaluation reported the resource as Compliant.
- The compliance result validates the policy condition, not end-to-end network connectivity.
- No packet-level access test is claimed as part of this exercise.
- The selected virtual networks and IP addresses should be reviewed periodically to ensure that only approved sources remain allowed.

## 7. Evidence

Add the following screenshots to the `evidence/` directory:

| Suggested filename | Evidence |
|---|---|
| `01-initial-policy-compliance.png` | Initial compliance dashboard showing the non-compliant finding |
| `02-policy-details.png` | Policy assignment and compliance details |
| `03-resource-compliance-details.png` | Affected Storage Account and its compliance details |
| `04-storage-network-remediation.png` | Networking blade showing the selected virtual networks and IP addresses option |
| `05-final-policy-compliance.png` | Final compliance dashboard showing both policies as Compliant |

Redact subscription IDs, tenant IDs, personal email addresses and other sensitive identifiers before publishing screenshots.

## 8. Key learning

This task demonstrated how a cloud security analyst can use Azure Policy to identify a configuration gap, investigate the affected resource, coordinate or perform a targeted remediation, and verify the result through policy re-evaluation.

**Outcome:** The Storage Account network access configuration was restricted to selected virtual networks and IP addresses, and the subsequent Azure Policy compliance results showed both assigned policies as Compliant.
