# Day 9 – Azure RBAC Effective Access Validation

## Objective

Validate the effective access granted through the Microsoft Entra ID security group created on Day 8. A separate test identity, Jon Smith, was created and added to `grp-azsec-readers`. The group already had the built-in **Reader** role assigned at the `rg-azsec-foundation` Resource Group scope.

The purpose was to verify that group-based RBAC provides the intended read-only access and restricts write operations.

## Environment

| Configuration | Value |
|---|---|
| Cloud platform | Microsoft Azure |
| Identity platform | Microsoft Entra ID |
| Test identity | Jon Smith |
| User type | Member |
| Security group | `grp-azsec-readers` |
| Group membership type | Assigned |
| Azure RBAC role | Reader |
| Assignment scope | `rg-azsec-foundation` |
| Validation target | Resource Group and its resource configuration |

The test user's sign-in name and temporary password are intentionally not included in this documentation. Credentials and personal identifiers must not be published.

## Tasks Completed

- [x] Created a separate Microsoft Entra ID cloud user named **Jon Smith**.
- [x] Added Jon Smith as a member of `grp-azsec-readers`.
- [x] Verified the group membership.
- [x] Used the separate test identity to access the Azure environment.
- [x] Verified read access to the project Resource Group and reviewed its configuration.
- [x] Attempted to modify the Resource Group tags using the test identity.
- [x] Recorded the resulting `AuthorizationFailed` response as evidence that the write operation was not authorised.
- [x] Attempted to create a new Azure resource using the test identity and confirmed that the operation was denied.
- [x] Attempted to delete an Azure resource using the test identity and confirmed that the operation was denied.
- [x] Prepared the RBAC validation results and documented the testing boundary.

## Implementation Procedure

### 1. Create a separate Microsoft Entra ID user

1. Open the [Microsoft Entra admin center](https://entra.microsoft.com/).
2. Navigate to **Identity → Users → All users**.
3. Select **New user → Create new user**.
4. Create a cloud user with the display name **Jon Smith**.
5. Set the user type to **Member** and leave the account enabled.
6. Generate a temporary password and complete user creation.
7. Verify that Jon Smith appears in the All users list.

**Purpose:** A separate identity is required to test the permissions assigned to the security group. Testing with the original administrator account would not demonstrate the group's effective permissions because the administrator may have additional roles.

### 2. Add Jon Smith to the security group

1. In Microsoft Entra admin center, navigate to **Identity → Groups → All groups**.
2. Open `grp-azsec-readers`.
3. Select **Members → Add members**.
4. Search for and select **Jon Smith**.
5. Confirm the selection and verify that Jon Smith appears in the Members list.

**Purpose:** The group is the security principal to which the Azure RBAC role is assigned. Adding the user to the group allows the user to receive the permissions associated with that group, subject to role-assignment propagation and any other applicable access assignments.

### 3. Sign in using the test identity

1. Open a separate browser profile or private browsing session.
2. Open the [Azure portal](https://portal.azure.com).
3. Sign in using Jon Smith's user principal name and temporary password.
4. Complete the first-sign-in password change if prompted.
5. Confirm that the session is using the test identity, not the original administrator account.

**Purpose:** A separate session helps prevent the original administrator's permissions from affecting the test.

### 4. Validate read access

1. In the Azure portal, open **Resource groups**.
2. Select `rg-azsec-foundation`.
3. Review the Resource Group and its available resource configuration.
4. Confirm that the test identity can view the resources within the assigned scope.

**Observed result:** Read access to the project Resource Group and its configuration was available during the test.

### 5. Validate write restriction using Resource Group tags

1. While signed in as Jon Smith, open `rg-azsec-foundation`.
2. Navigate to **Tags**.
3. Attempt to save a tag modification.
4. Observe the authorisation response.

**Observed result:** Azure returned an `AuthorizationFailed` error when the test identity attempted to save changes to the Resource Group tags.

Changing Resource Group tags is a write operation. The denial is consistent with the Reader role, which provides read access to Azure resource configuration but does not grant general resource write or delete permissions.

The failed operation is evidence of an enforced write restriction. It should not be described as a successful tag update.

## RBAC Validation Matrix

| Validation | Expected result | Observed result | Status |
|---|---|---|---|
| Jon Smith user creation | User created | Created | Pass |
| Security group membership | Jon Smith is a member | Membership added and verified | Pass |
| Reader role assignment | Group has Reader at Resource Group scope | Existing Day 8 assignment used | Pass |
| Resource Group visibility | Read allowed | Read access available | Pass |
| Resource configuration review | Read allowed | Reviewed using test identity | Pass |
| Modify Resource Group tags | Write denied | `AuthorizationFailed` | Pass |
| Create a new Azure resource | Write denied | Denied for Jon Smith | Pass |
| Delete an Azure resource | Delete denied | Denied for Jon Smith | Pass |

**Interpretation:** The successful read-access review and denied tag modification demonstrate the intended read-only behaviour for the tested operations. The separate create and delete attempts were also denied for Jon Smith. These results are consistent with the Reader role, provided no other direct, inherited, or group-based role assignment grants additional permissions.

## Key Concepts

### Group-based access management

A security group allows administrators to manage permissions for multiple identities through one group. Instead of assigning an Azure role individually to each user, the role can be assigned to the group and users can be added or removed through group membership.

### Effective access and inheritance

An Azure RBAC role assignment consists of a security principal, a role definition, and a scope. In this lab, the security group is the principal, Reader is the role, and `rg-azsec-foundation` is the scope. The assignment applies to the Resource Group and its applicable child resources through scope inheritance.

### Reader role

Reader is a built-in Azure RBAC role that permits viewing resources and their configuration at the assigned scope. It does not provide general permission to create, update, or delete Azure resources.

### Authentication and authorisation

- **Authentication** verifies the identity signing in.
- **Authorisation** evaluates whether that identity is permitted to perform a requested operation.

Jon Smith authenticated to Azure, while Azure RBAC evaluated the permissions inherited through the security group.

### AuthorizationFailed

An `AuthorizationFailed` response indicates that the signed-in identity was not authorised to perform the requested operation at the target scope. In this test, the response occurred when attempting to save a Resource Group tag modification. This is consistent with the intended Reader-only access model.

### Management-plane and data-plane permissions

The Reader role assignment in this exercise concerns Azure resource management operations. It does not automatically grant permission to read the contents of blobs or other Storage Account data. Storage data access is controlled separately through data-plane roles and relevant configuration.

## Security Rationale

1. **Separate test identity:** Using Jon Smith avoids relying on the original administrator's broader permissions.
2. **Group-based administration:** Membership in `grp-azsec-readers` provides a central way to manage read-only access.
3. **Least privilege:** Reader grants resource visibility without granting general write or delete permissions.
4. **Resource Group scope:** The role assignment is limited to the project Resource Group rather than the entire subscription.
5. **Evidence-based validation:** The denied tag modification and denied create/delete attempts provide observable evidence that write and delete operations were blocked.

## Evidence

Recommended screenshots for this activity:

| Filename | Evidence to capture |
|---|---|
| `04-test-user-created.png` | Jon Smith in the Entra ID user list; redact personal identifiers |
| `05-group-membership.png` | Jon Smith listed as a member of `grp-azsec-readers` |
| `06-reader-access.png` | Resource Group or resource configuration visible in the test-user session |
| `07-write-access-denied.png` | `AuthorizationFailed` response from the attempted tag modification |
| `08-resource-creation-denied.png` | Denied attempt to create a new Azure resource |
| `09-resource-deletion-denied.png` | Denied attempt to delete an Azure resource |

Only upload screenshots that were actually captured. Redact tenant IDs, subscription IDs, user principal names, email addresses, and other personal identifiers. Never upload passwords, access tokens, secrets, private keys, connection strings, or authentication QR codes.

## Validation Boundary and Limitations

- The tag modification attempt was denied with `AuthorizationFailed`, consistent with the Reader role.
- Resource visibility and configuration review were performed using the separate test identity.
- Attempts to create and delete an Azure resource were separately performed using Jon Smith and were denied.
- Azure RBAC permissions are cumulative. Other direct, group-based, inherited, or elevated role assignments could grant additional permissions; the test results should be interpreted in the context of the access assignments present during testing.
- Role and group membership changes can take time to propagate. A fresh sign-in may be required after membership changes.

## Day 9 Summary

Day 9 completed the effective-access validation of the group-based Azure RBAC configuration. A separate Microsoft Entra ID user named **Jon Smith** was created and added to the `grp-azsec-readers` security group. The group had the built-in Reader role assigned at the `rg-azsec-foundation` Resource Group scope from Day 8.

Using the test identity, read access to the project Resource Group and its configuration was reviewed. An attempt to modify the Resource Group tags returned `AuthorizationFailed`, demonstrating that the tested write operation was not authorised. Separate attempts to create and delete Azure resources were also denied.

This exercise demonstrated how Microsoft Entra ID group membership works with Azure RBAC to provide scoped, read-only access. Create and delete attempts were both denied, providing further evidence of the intended read-only access model.
