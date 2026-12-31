# Day 10 – Azure Policy Implementation & Compliance Assessment

## Objective

Explore Azure Policy and use a built-in storage security policy to assess the network-access configuration of the project's Azure Storage Account.

The objective was to understand policy definitions, assignments, parameters, effects, and compliance results. The policy investigation was started in Audit mode so that configuration could be assessed without intentionally blocking resource operations.

## Environment

| Configuration | Value |
|---|---|
| Cloud platform | Microsoft Azure |
| Governance service | Azure Policy |
| Policy category | Storage |
| Policy reviewed | Storage accounts should restrict network access |
| Policy type | Built-in |
| Policy version observed | 1.2.0 |
| Policy mode | Indexed |
| Affected resource | `stazsec250874` |
| Resource type | `Microsoft.Storage/storageAccounts` |
| Observed policy effect | Audit |

## Tasks Performed

- [x] Opened Azure Policy and explored its main areas: Overview, Definitions, Assignments, and Compliance.
- [x] Reviewed the built-in policy **Storage accounts should restrict network access**.
- [x] Reviewed the built-in policy **Secure transfer to storage accounts should be enabled** as a relevant storage-security policy.
- [x] Inspected the network-access policy definition, description, category, type, version, and mode.
- [x] Inspected the policy parameters.
- [x] Reviewed the compliance result for the network-access policy.
- [x] Identified the affected Storage Account, `stazsec250874`.
- [ ] Verify the assignment scope and effective parameter values.
- [ ] Inspect the exact evaluated property or reason for non-compliance.
- [ ] Complete the compliance review for the secure-transfer policy.

## Implementation and Investigation Procedure

### 1. Open Azure Policy

1. Sign in to the Azure portal.
2. Search for **Policy**.
3. Open the Azure Policy service.
4. Review the Overview, Definitions, Assignments, and Compliance sections.

**Purpose:** Azure Policy provides a governance mechanism to evaluate resource configurations against organisational requirements.

### 2. Review the built-in policy definition

1. Navigate to **Azure Policy → Definitions**.
2. Search for **Storage accounts should restrict network access**.
3. Open the policy definition.
4. Review its description and metadata.

Observed definition details:

| Property | Observed value |
|---|---|
| Type | Built-in |
| Category | Storage |
| Version | 1.2.0 |
| Mode | Indexed |
| Available effect shown in Essentials | Audit |

The policy description states that network access to storage accounts should be restricted through network rules so that only applications from allowed networks can access the storage account.

**Purpose:** Reviewing the definition helps establish what configuration requirement Azure evaluates before interpreting a compliance result.

### 3. Inspect policy parameters

The definition displayed two parameters:

| Parameter | Type | Default value | Observed allowed values |
|---|---|---|---|
| Effect | String | Audit | Audit, Deny, Disabled |
| Managed services to exclude | Array | Empty array (`[]`) | Azure Red Hat OpenShift, Azure Databricks, Microsoft Purview, and all managed resource groups |

**Purpose:** Parameters allow an assignment to configure supported policy behaviour and exclusions.

**Lab approach:** Audit was the intended effect for this assessment. The managed-services exclusion parameter was reviewed; no exclusion was configured during the inspection.

**Important clarification:** The definition's Parameters tab lists Audit, Deny, and Disabled as allowed values for the Effect parameter. The assignment's actual selected value must be checked in the assignment configuration. Do not infer the effective assignment value from the default alone.

### 4. Review policy compliance

1. Navigate to **Azure Policy → Compliance**.
2. Open the compliance result for **Storage accounts should restrict network access**.
3. Review the overall compliance state and resource-level result.
4. Open the affected resource's compliance record.

Observed result:

| Item | Observation |
|---|---|
| Policy | Storage accounts should restrict network access |
| Compliance state | Non-compliant |
| Overall resource compliance shown | 0% |
| Resources shown | 1 |
| Compliant resources | 0 |
| Non-compliant resources | 1 |
| Affected resource | `stazsec250874` |
| Resource type | `Microsoft.Storage/storageAccounts` |
| Effect type displayed in resource compliance | Audit |

The compliance details pane initially displayed **"No compliance data found for the resource."** The resource-level page subsequently identified the storage account and listed the policy as non-compliant.

**Interpretation:** Azure reported that the storage account did not satisfy the evaluated policy requirement. The exact evaluated property or configuration causing the result has not yet been confirmed.

### 5. Review policy assignment scope

The resource compliance page displayed the scope label **Azure subscription 1**. The assignment's exact scope still needs to be verified in the Assignments tab.

The intended project scope is:

`rg-azsec-foundation`

**Pending validation:** Open the policy's **Assignments** tab and inspect the assignment scope and selected Effect parameter. Do not document the resource-group scope as confirmed until the assignment details show it.

## Findings and Observations

1. Azure Policy successfully returned a non-compliant result for the storage network-access policy.
2. The affected resource was identified as `stazsec250874`.
3. The policy is a built-in Storage-category definition, version 1.2.0.
4. The definition exposes an Effect parameter with Audit, Deny, and Disabled as allowed values.
5. The resource compliance view displayed Audit as the effect type.
6. The first compliance-details pane did not return resource details, but the resource-level compliance page showed the affected storage account and policy result.
7. The exact non-compliant property has not yet been established.
8. The assignment scope needs confirmation because the compliance page displayed the subscription label.

## Security Significance

Restricting Storage Account network access reduces network exposure by limiting access to permitted network locations, such as selected virtual networks or approved IP ranges. Network restrictions are an additional security layer; they do not replace identity-based authentication, authorisation, or data protection controls.

An Audit result identifies a configuration that requires review. It is not, by itself, proof of a security incident or unauthorised data access.

## Pending Activities

Continue the investigation in the next session:

1. Open the policy definition's **Assignments** tab.
2. Confirm the assignment scope and selected Effect parameter.
3. Inspect the policy's resource compliance record and evaluated properties, if available.
4. Determine the exact reason that `stazsec250874` is non-compliant.
5. Review the compliance result for **Secure transfer to storage accounts should be enabled**.
6. Record the verified findings before making any configuration changes.

Remediation is intentionally deferred to the next activity. No Storage Account network configuration change is claimed in this Day 10 record.

## Evidence

Place screenshots captured during the exercise in the `evidence/` directory.

| Suggested filename | Evidence |
|---|---|
| `01-policy-overview.png` | Azure Policy service overview |
| `02-policy-definition.png` | Network-access policy definition and metadata |
| `03-policy-parameters.png` | Effect and managed-services exclusion parameters |
| `04-policy-compliance-overview.png` | Compliance result showing the non-compliant policy |
| `05-affected-storage-account.png` | Resource-level compliance page identifying `stazsec250874` |
| `06-assignment-scope.png` | Pending: assignment scope and parameter configuration |

Only add screenshots that were actually captured. Redact subscription IDs, tenant IDs, user principal names, email addresses, and other personal identifiers. Never upload passwords, access tokens, secrets, connection strings, or private keys.

## Day 10 Summary

Day 10 introduced Azure Policy as a cloud-governance and compliance-assessment service. The built-in **Storage accounts should restrict network access** policy was reviewed, including its definition metadata and parameters. Azure Policy reported the Storage Account `stazsec250874` as non-compliant, with Audit shown as the effect type in the resource compliance view.

The finding has been recorded for further investigation. The assignment scope and exact evaluated property remain pending verification. No remediation has been performed or claimed in this activity.
