# Day 9 Evidence

This folder stores screenshots captured during the Day 9 Azure RBAC effective-access validation.

## Evidence checklist

| Filename | Evidence |
|---|---|
| `04-test-user-created.png` | Jon Smith displayed in the Microsoft Entra ID user list |
| `05-group-membership.png` | Jon Smith listed as a member of `grp-azsec-readers` |
| `06-reader-access.png` | Resource Group or resource configuration visible in Jon Smith's session |
| `07-write-access-denied.png` | `AuthorizationFailed` response when attempting to modify Resource Group tags |

## Upload guidance

- Upload only screenshots that were actually captured.
- Redact user principal names, email addresses, tenant IDs, subscription IDs, and other personal or sensitive identifiers.
- Never upload passwords, access tokens, secrets, private keys, connection strings, or authentication QR codes.
- Keep the screenshots readable and make sure the Azure portal context is visible where practical.

The evidence supports the Day 9 validation documented in [Day 9 README](../README.md).