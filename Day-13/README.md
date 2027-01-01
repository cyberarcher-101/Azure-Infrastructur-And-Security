# Day 13 – Azure Activity Log Review and Control-Plane Visibility

## Objective

Review Azure Activity Log entries to understand how Azure records management-plane operations, and preserve evidence of the Activity Log and a delete-related management event from the recent resource-lock exercise.

## Scope

This review used the existing project environment. No new Azure resources were created, and no additional delete operation was performed for this exercise.

- Resource group: `rg-azsec-foundation`
- Related resource: Storage Account `stazsec250874`
- Previous exercise: Day 12 – Azure Resource Locks and deletion protection

## Investigation

1. Opened **Azure Monitor → Activity Log** in the Azure portal.
2. Reviewed the Activity Log overview and available management events.
3. Opened the delete-related management event associated with the recent resource-management activity.
4. Captured screenshots of the Activity Log and the event details for the project evidence folder.

## Evidence

Place the two screenshots in the `evidence/` directory:

| File | Description |
|---|---|
| `01-activity-log-overview.png` | Activity Log view showing the available management activity |
| `02-delete-management-event.png` | Opened delete-related management event and its available details |

Before publishing screenshots, redact personal email addresses, subscription IDs, tenant IDs, and any other sensitive identifiers.

## Validation Checklist

- [x] Azure Activity Log opened and reviewed.
- [x] A delete-related management event was opened for inspection.
- [x] Two screenshots were captured for evidence.
- [ ] Screenshots uploaded to this repository's `evidence/` directory.

## Key Learning

Azure Activity Log provides visibility into Azure Resource Manager (control-plane) operations, such as resource creation, configuration changes, and deletion requests. Event details can help an analyst review the operation, status, timestamp, caller information, and affected resource when those fields are available.

A resource-lock test and its Activity Log record are different forms of evidence: the lock test demonstrates the resource-management protection behaviour, while the Activity Log provides an audit trail of management activity. The event's actual operation name and status should be read from the captured portal details rather than assumed.

## Limitations

- Activity Log is primarily a control-plane log. It is not a complete record of Microsoft Entra sign-ins or data-plane activity such as individual Storage Blob reads and writes.
- This exercise reviewed the available events; it did not perform a comprehensive audit of every operation in the subscription.
- The screenshots document the views inspected. They do not independently prove data-plane access restrictions or network connectivity.

## Outcome

The Activity Log review and delete-related event inspection were completed. The two screenshots were captured locally; they still need to be uploaded to this folder to complete the repository evidence.

## Reference

- [Azure Activity Log – Microsoft Learn](https://learn.microsoft.com/en-us/azure/azure-monitor/platform/activity-log)
