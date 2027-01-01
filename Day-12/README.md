# Day 12 – Azure Resource Locks: Deletion Protection

## Objective

Apply an Azure Resource Manager (ARM) resource lock to a lab Storage Account, verify that the lock blocks a deletion request, and remove the temporary lock after the test.

This exercise demonstrates an operational protection control:

**Inspect → Apply Lock → Test → Verify → Remove Lock**

## 1. Inspect: Check the initial lock state

Opened the Storage Account:

- **Resource:** `stazsec250874`
- **Resource group:** `rg-azsec-foundation`
- **Portal navigation:** Storage accounts → `stazsec250874` → Settings → Locks

The Locks blade was checked before creating the test lock. No existing lock was present on the Storage Account.

## 2. Apply: Create a deletion lock

Created a resource lock on the Storage Account with the following configuration:

| Setting | Value |
|---|---|
| Lock name | `lock-storage-cannot-delete` |
| Lock type shown in portal | Delete |
| ARM lock level | `CanNotDelete` |
| Scope | Storage Account `stazsec250874` |

The Azure portal's **Delete** lock option corresponds to the ARM `CanNotDelete` lock level.

### Security value

A `CanNotDelete` lock allows users to read and modify the resource but prevents deletion while the lock remains in place. It helps reduce the risk of accidental deletion of important Azure resources.

## 3. Test: Verify deletion protection

Attempted to delete the Storage Account while the lock was active.

Azure blocked the deletion request and displayed the following message:

> 'stazsec250874' can't be deleted because this resource or its parent has a delete lock. Locks must be removed before this resource can be deleted.

**Expected result:** Azure should block the deletion request while the applicable delete lock is present.

**Actual result:** The deletion request was blocked. The Storage Account was not deleted.

This confirms the deletion-protection behaviour for the tested resource.

## 4. Remove: Clean up the temporary lock

After the test:

1. Returned to the Storage Account's **Settings → Locks** blade.
2. Selected the temporary `CanNotDelete` lock.
3. Removed the lock.
4. Rechecked the Locks blade and confirmed that the temporary lock was no longer listed.

The Storage Account was retained. Only the temporary resource lock was removed.

## 5. Validation record

| Activity | Result |
|---|---|
| Check the initial lock state | Completed — no lock was present |
| Create a `CanNotDelete` lock | Completed |
| Attempt Storage Account deletion | Blocked by Azure |
| Confirm the Storage Account was retained | Passed |
| Remove the temporary lock | Completed |
| Verify the lock was removed | Passed |

**Overall outcome: Passed.** The delete lock blocked the deletion request and was removed after the demonstration.

## 6. Analyst observations and limitations

- Resource locks are an additional protection layer; they do not replace Azure RBAC or least-privilege access.
- A `CanNotDelete` lock prevents deletion of the locked resource through the Azure Resource Manager management plane while the lock is active.
- It does not prevent data-plane operations such as deleting an individual blob or file inside a Storage Account.
- Locks can be applied at resource, resource-group, or subscription scope. A lock applied at a parent scope can be inherited by child resources.
- A user with sufficient permissions can remove a lock. Therefore, access to lock-management permissions should also be controlled.
- No actual Storage Account deletion was performed. The test stopped when Azure returned the lock-protection error.

## 7. Evidence

Save the screenshots in this directory after redacting subscription IDs, tenant IDs, personal email addresses, and other sensitive identifiers.

| Suggested filename | Evidence |
|---|---|
| `01-initial-lock-status.png` | Locks blade showing that no lock was present before the test |
| `02-lock-applied.png` | Locks blade showing the applied Delete / `CanNotDelete` lock |
| `03-deletion-blocked.png` | Azure error message showing that deletion was blocked |
| `04-lock-removed.png` | Locks blade showing that the temporary lock was removed |

## 8. Key learning

This task demonstrated how Azure Resource Manager locks provide an additional safeguard against accidental resource deletion. The lock was applied to the Storage Account, its protection behaviour was verified through a blocked deletion request, and the temporary lock was removed after testing.

**Outcome:** Deletion protection was successfully demonstrated without deleting the Storage Account.
