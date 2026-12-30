# Day 8 – Microsoft Entra ID Security Group and Azure RBAC

## Objective

Implement a basic least-privilege access-control model for the Azure lab by creating a Microsoft Entra ID security group and assigning that group the built-in **Reader** role at the project Resource Group scope.

This separates identity grouping from Azure resource authorisation and demonstrates how access can be managed centrally rather than assigning permissions to individual users one by one.

## Environment

| Configuration | Value |
|---|---|
| Cloud platform | Microsoft Azure |
| Account environment | Personal Azure account |
| Identity platform | Microsoft Entra ID |
| Resource group | `rg-azsec-foundation` |
| Security group | `grp-azsec-readers` |
| Group type | Security |
| Membership type | Assigned |
| Azure RBAC role | Reader |
| Assignment scope | Resource group |

The personal Azure environment was recreated to match the infrastructure baseline used in the earlier project work. The previous education-organisation account had restricted access to Microsoft Entra ID; the personal account is used for the identity-management tasks in this phase.

No tenant-wide authentication or security settings were changed as part of this task.

## Tasks Completed

- [x] Opened Microsoft Entra ID and reviewed the identity-management sections relevant to the lab.
- [x] Created the `grp-azsec-readers` security group.
- [x] Configured the group as a Security group with Assigned membership.
- [x] Opened the project Resource Group's Access control (IAM) blade.
- [x] Assigned the built-in Reader role to the security group.
- [x] Verified the role assignment in the Resource Group's Role assignments view.
- [x] Recorded the role, principal and assignment scope for documentation.

## Implementation Procedure

### 1. Explore Microsoft Entra ID

1. Sign in to the [Azure portal](https://portal.azure.com).
2. Search for **Microsoft Entra ID** and open the service.
3. Review the Overview, Users, Groups, and Roles and administrators sections.
4. Identify where users and groups are managed.

**Purpose:** Microsoft Entra ID is Microsoft's cloud identity and access management service. It provides the identity objects that can be used as principals in Azure access assignments.

### 2. Create the security group

1. In Microsoft Entra ID, navigate to **Groups → All groups**.
2. Select **New group**.
3. Configure the group:
   - **Group type:** Security
   - **Group name:** `grp-azsec-readers`
   - **Membership type:** Assigned
   - **Description:** Read-only access group for the Azure infrastructure lab.
4. Configure the owner and membership as appropriate for the lab.
5. Select **Create**.
6. Open the new group and verify its details.

**Why a security group?**

A security group allows permissions to be assigned to a collection of identities. When users are added to or removed from the group, the group-based access model can be maintained without creating a separate role assignment for every user.

The group itself does not grant Azure resource permissions. An Azure RBAC role assignment is required to authorise access to the relevant Azure scope.

### 3. Assign the Reader role at Resource Group scope

1. In the Azure portal, search for **Resource groups**.
2. Open `rg-azsec-foundation`.
3. Navigate to **Access control (IAM)**.
4. Select **Add → Add role assignment**.
5. Search for and select the built-in **Reader** role.
6. Under Members, select **User, group, or service principal**.
7. Select **Select members** and search for `grp-azsec-readers`.
8. Select the group, review the assignment, and complete the role assignment.

**Why Reader?**

The Reader role provides read-only access to the Azure resources within its assigned scope. It allows a user to inspect resource configuration without granting the ability to create, modify, or delete those resources.

For this demonstration, Reader is more appropriate than Contributor or Owner:

| Role | General permission level | Why it was not selected |
|---|---|---|
| Reader | View resources and configuration | Selected for least-privilege, read-only access |
| Contributor | Manage resources, excluding access assignment management | Broader write permissions than required |
| Owner | Manage resources and assign access | Excessive privilege for a read-only use case |

### 4. Validate the role assignment

1. Return to the Resource Group's **Access control (IAM)** blade.
2. Open **Role assignments**.
3. Locate `grp-azsec-readers`.
4. Verify that the assigned role is **Reader**.
5. Confirm that the assignment is at the intended Resource Group scope.

**Expected assignment metadata:**

| Field | Expected value |
|---|---|
| Principal type | Group |
| Principal | `grp-azsec-readers` |
| Role | Reader |
| Scope | `rg-azsec-foundation` |

The assignment metadata confirms that the group has been granted the Reader role at the Resource Group scope.

## Key Concepts

### Microsoft Entra ID

Microsoft Entra ID is a cloud identity platform used to manage identities such as users, groups, and applications. It provides identity objects that can be used to authenticate and access services.

### Security group

A security group is a collection of identity objects used to manage access to resources. Assigning permissions to a group makes access administration easier to scale and maintain.

### Azure Role-Based Access Control (RBAC)

Azure RBAC is the authorisation system used to manage who can perform which actions on Azure resources and at what scope. A role assignment connects a security principal, a role definition, and a scope.

### Principal

A security principal is an identity to which permissions can be assigned. Examples include a user, group, service principal, or managed identity.

### Role definition

A role definition is a collection of permissions. The built-in Reader role provides read-only access to resources at the scope where it is assigned.

### Scope

Scope defines where an Azure RBAC role assignment applies. Common scopes include management group, subscription, resource group, and individual resource.

Assigning Reader at the Resource Group scope limits this assignment to the project Resource Group and its applicable child resources, rather than assigning it across the entire subscription.

### Authentication versus authorisation

- **Authentication:** Establishes or verifies an identity.
- **Authorisation:** Determines what that identity is permitted to do.

Microsoft Entra ID supports identity and authentication services, while Azure RBAC evaluates permissions for Azure resource operations.

### Microsoft Entra roles versus Azure RBAC roles

Microsoft Entra roles manage permissions for directory-level administration, such as managing users or groups. Azure RBAC roles control access to Azure resources, such as virtual networks, storage accounts, and resource groups.

These role systems have different scopes and purposes.

## Validation Summary

| Validation area | Result |
|---|---|
| Microsoft Entra ID access | Available in the personal Azure account |
| Security group creation | Completed |
| Group name and type | Configured as documented |
| Membership type | Assigned |
| Reader role assignment | Completed |
| Assignment principal | `grp-azsec-readers` |
| Assignment scope | Project Resource Group |
| Role assignment review | Completed in IAM |
| Effective read-only access using a separate test identity | Reserved for Day 9 validation |

**Validation boundary:** Day 8 verifies the group configuration and the Azure RBAC assignment metadata. It does not claim that a separate user successfully accessed resources or that a write operation was denied. Effective-access testing is the focus of Day 9.

**Permission note:** The Reader role assignment described here is an Azure control-plane access assignment. It should not be interpreted as automatically granting access to the data stored inside the Storage Account. Data-plane access is governed by the relevant data permissions and configuration.

## Security Rationale

1. **Centralised access management:** A group provides a maintainable way to manage permissions for multiple identities.
2. **Least privilege:** Reader was selected because the intended requirement is resource visibility, not resource modification.
3. **Narrower scope:** Assigning the role at Resource Group scope avoids unnecessarily granting the same access at subscription scope.
4. **Separation of responsibilities:** Identity objects are managed in Microsoft Entra ID, while Azure RBAC controls authorisation to Azure resources.
5. **Evidence-based validation:** The role, principal, and scope are recorded so the configuration can be reviewed.

## Evidence

Screenshots for this activity should be uploaded to the [evidence folder](evidence/README.md).

Recommended evidence:

| Filename | Evidence to capture |
|---|---|
| `01-entra-id-overview.png` | Microsoft Entra ID overview |
| `02-security-group-details.png` | `grp-azsec-readers` group details, including group type and membership type |
| `03-reader-role-assignment.png` | Reader role assignment with the security group as principal |
| `04-rbac-validation.png` | Resource Group IAM Role assignments view showing the Reader assignment |

Only upload screenshots that were actually captured. Redact subscription IDs, tenant IDs, personal email addresses, and other sensitive identifiers. Never include passwords, access tokens, secrets, private keys, or authentication QR codes.

## Day 8 Summary

Day 8 implemented the identity and access-control foundation for the Azure infrastructure lab. A Microsoft Entra ID security group named `grp-azsec-readers` was created, and the built-in Reader role was assigned to that group at the `rg-azsec-foundation` Resource Group scope.

This demonstrates group-based access management and the principle of least privilege. The assignment was reviewed in Azure IAM to verify the principal, role, and scope.

The next activity is Day 9 – validate effective access. The goal will be to distinguish the permissions recorded in the role assignment from the permissions an identity can actually exercise, using a second test identity if available.
