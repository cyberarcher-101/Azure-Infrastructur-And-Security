# Day 6 – Secure an Azure Storage Account

## Objective

Create an Azure Storage Account in the existing project resource group and review its security configuration. The focus was on protecting data in transit, preventing anonymous Blob access, restricting network access, reviewing recovery controls, and understanding encryption and diagnostic logging.

This day records the configuration and review performed in the Azure portal. It does not claim that application-level storage access or network connectivity was tested from a running workload.

## Environment

| Configuration | Value |
|---|---|
| Cloud platform | Microsoft Azure |
| Subscription | Azure for Students |
| Resource group | `rg-azsec-foundation` |
| Region | India South Central |
| Virtual network | `vnet-azsec-01` |
| Web subnet | `snet-web` — `10.0.1.0/24` |
| Application subnet | `snet-app` — `10.0.2.0/24` |
| Storage account performance | Standard |
| Storage account redundancy | Locally-redundant storage (LRS) |
| Storage account kind | General-purpose v2 (StorageV2) |

> **Naming note:** The storage account name is globally unique and was selected in the Azure portal. It is intentionally not repeated here because it was not recorded in the session notes. Add the exact name after confirming it in the portal.

## Tasks Completed and Reviewed

- [x] Reviewed the storage pricing estimate before deployment. A planning estimate of 5 GB was used; this is not a capacity reservation or a storage limit.
- [x] Created the Storage Account in `rg-azsec-foundation`.
- [x] Confirmed successful deployment and captured a deployment screenshot.
- [x] Reviewed secure transfer, anonymous Blob access, and minimum TLS settings.
- [x] Enabled the `Microsoft.Storage` service endpoint on `snet-web`.
- [x] Configured the Storage Account network access to use selected networks and added `snet-web`.
- [x] Reviewed Data Protection settings.
- [x] Reviewed encryption settings and retained Microsoft-managed keys.
- [x] Inspected the `$logs` container and confirmed its access level was Private.
- [x] Reviewed Blob diagnostic settings; diagnostic logging was not enabled.

## Azure Portal Navigation

### 1. Create the Storage Account

1. Sign in to the [Azure portal](https://portal.azure.com/).
2. Search for **Storage accounts** and select **Create**.
3. Select the **Azure for Students** subscription.
4. Select the resource group `rg-azsec-foundation`.
5. Choose the project region, **India South Central**.
6. Use a globally unique, lowercase storage account name.
7. Select **Standard** performance, **StorageV2 (general-purpose v2)** account kind, and **LRS** redundancy.
8. Review the Advanced, Networking, Data Protection, Encryption, and Tags tabs.
9. Select **Review + Create**, confirm validation passed, and deploy.
10. Open the deployment result and capture evidence of successful deployment.

### 2. Review security configuration

1. Open **Storage accounts**.
2. Select the newly created Storage Account.
3. Under **Security + networking**, open **Configuration**.
4. Review the secure transfer requirement, anonymous Blob access setting, and minimum TLS version.

The values observed during the session were:
- Secure transfer required: Enabled.
- Allow Blob anonymous access: Disabled.
- Minimum TLS version: TLS 1.2.

### 3. Enable the Storage service endpoint on the Web subnet

1. Search for **Virtual networks**.
2. Open `vnet-azsec-01`.
3. Under **Settings**, open **Subnets**.
4. Select `snet-web`.
5. Under **Service endpoints**, select `Microsoft.Storage`.
6. Leave unrelated network-policy settings unchanged.
7. Save the subnet configuration and confirm the service endpoint is listed.

A **service endpoint** extends a VNet subnet's identity to an Azure service over the Azure backbone. It allows supported Azure services, such as Storage, to identify traffic originating from that subnet for network-rule evaluation. It does not create a private endpoint or assign the Storage Account a private IP address.

### 4. Restrict Storage Account network access

1. Open the Storage Account.
2. Under **Security + networking**, select **Networking**.
3. Select **Enabled from selected virtual networks and IP addresses**.
4. Add the existing VNet `vnet-azsec-01` and the `snet-web` subnet.
5. Save the networking configuration.
6. Reopen Networking and verify the selected-network mode and subnet entry.

The user confirmed that the selected-network configuration was saved. The final Networking-page screenshot was not available in this documentation session, so retain the screenshot in the evidence folder and recheck that the page shows selected networks and `snet-web`.

> **Access consideration:** Once the Storage Account is restricted to selected networks, a client outside the allowed network may be unable to connect through the public endpoint. The service endpoint does not automatically make a user's home or office network trusted. If administration or testing is needed from another network, use an appropriately approved IP rule, VPN/ExpressRoute path, or another supported access design. Do not broaden access without a clear requirement.

### 5. Review Data Protection

1. Open the Storage Account.
2. Under **Data management**, select **Data protection**.
3. Review Blob and container soft delete, retention periods, versioning, change feed, and point-in-time restore options.

The settings observed were consistent with the lab review:
- Blob soft delete: Enabled; 7-day retention.
- Container soft delete: Enabled; 7-day retention.
- Blob versioning: Disabled.
- Change feed: Disabled.
- Point-in-time restore: Disabled.

**Soft delete** retains deleted data for a configured period so it can be recovered after accidental deletion. Retention settings can increase storage consumption and cost. **Blob versioning** maintains previous versions when a Blob is modified or overwritten. **Change feed** records changes to Blob data. **Point-in-time restore** can restore a block Blob collection to an earlier state when the required features and configuration are in place.

These settings are recovery controls, not a substitute for access control or a separate backup strategy.

### 6. Review Encryption

1. Open the Storage Account.
2. Under **Security + networking**, select **Encryption**.
3. Review the encryption key-management option and infrastructure-encryption setting.

The settings observed were:
- Encryption at rest: Enabled by Azure Storage.
- Key management: Microsoft-managed keys.
- Customer-managed keys: Not configured.
- Infrastructure encryption: Left disabled.

**Encryption at rest** protects stored data by encrypting it on the storage infrastructure. **Microsoft-managed keys** are created, stored, and managed by Microsoft. **Customer-managed keys** provide customer control over key lifecycle and access, but require additional key-management configuration and operational responsibility.

### 7. Inspect Blob container access

1. Under **Data storage**, open **Containers**.
2. Open the `$logs` container.
3. Inspect its access level.

The `$logs` container was present and its access level was **Private**. Private access prevents anonymous public access to the container. The presence of `$logs` alone does not prove that Storage diagnostic logging is enabled or that logs are currently being collected.

### 8. Review Blob diagnostic settings

1. Open the Storage Account.
2. Under **Monitoring**, open **Diagnostic settings** (not the legacy **Diagnostic settings (classic)**).
3. Review the Blob service diagnostic settings.
4. Inspect available log categories/category groups, the Transaction metric, and destination options.

The Blob diagnostic status was **Disabled** and the Transaction metric was not selected. No diagnostic setting was created.

Diagnostic settings can route resource logs and metrics to a Log Analytics workspace, an archive Storage Account, an Event Hub, or a supported partner solution. These destinations can incur ingestion, retention, storage, or streaming costs. Centralised monitoring and analysis are planned for the later threat-detection project, so diagnostic export was not enabled during this task.

## Key Security Concepts

### Storage Account

An Azure Storage Account is the top-level namespace and management boundary for Azure Storage services such as Blob, Files, Queues, and Tables. It provides shared configuration for networking, security, redundancy, and data management.

### Blob Storage

Blob Storage stores unstructured object data, such as documents, images, backups, and application files. It is commonly used for object storage rather than as a traditional file system.

### Secure transfer and TLS

**Secure transfer required** enforces secure connections to the Storage Account. **Transport Layer Security (TLS)** protects data while it travels between a client and the service. Requiring TLS 1.2 prevents clients from using older TLS versions for supported connections.

### Anonymous Blob access

Anonymous access allows data to be read without an authenticated identity when it is explicitly permitted. Disabling anonymous Blob access helps prevent accidental public exposure. It does not replace identity-based authorization, role assignments, or network controls.

### Public network access and selected networks

Public network access determines whether the Storage Account's public endpoint can be reached over public networking. When access is restricted to selected networks, Storage evaluates the configured virtual-network and IP network rules. Network reachability and data authorization are separate controls: a request must satisfy both the network restrictions and the applicable authentication/authorization requirements.

### Service endpoint

A service endpoint allows a subnet to connect to a supported Azure service using the Azure backbone and lets the service identify the originating subnet. It is used with service firewall rules. A **private endpoint** is different: it creates a private IP address in a VNet for the service.

### Locally-redundant storage (LRS)

LRS maintains multiple synchronous copies of data within a single physical location in the primary region. It is a lower-cost redundancy choice for a small lab, but it does not provide regional disaster recovery.

### Cost awareness

The 5 GB figure was used only as a pricing-calculator planning assumption. Azure Storage does not require a fixed capacity reservation at account creation; capacity charges generally depend on the amount of data stored, with additional charges possible for transactions, data retrieval, data transfer, redundancy, and optional features. Log Analytics ingestion and retention are separate cost considerations.

## Validation Results and Limitations

| Review item | Result |
|---|---|
| Storage Account deployment | Successful; deployment screenshot captured |
| Secure transfer required | Enabled |
| Anonymous Blob access | Disabled |
| Minimum TLS version | TLS 1.2 |
| `Microsoft.Storage` service endpoint on `snet-web` | Enabled |
| Storage Account network mode | Selected networks configured; final screenshot still to be added |
| `snet-web` network rule | Added; retain final portal screenshot as evidence |
| Data Protection settings | Reviewed; settings matched the lab configuration |
| Encryption settings | Reviewed; Microsoft-managed keys retained |
| `$logs` container access | Private |
| Blob diagnostic settings | Disabled; no diagnostic setting created |
| Live Blob upload/download test | Not performed |
| End-to-end network access test from an allowed subnet | Not performed |
| Access test from a disallowed network | Not performed |

**Validation boundary:** A portal configuration review confirms the settings displayed in Azure. It does not prove that a workload can successfully access Blob Storage or that all network paths behave as intended. End-to-end testing should be performed when a suitable workload or test client is available.

## Evidence

Store screenshots in the `evidence/` folder alongside this README.

Suggested evidence filenames:

| Filename | Evidence |
|---|---|
| `storage-account-deployment.png` | Successful Storage Account deployment |
| `storage-account-configuration.png` | Secure transfer, anonymous access, and minimum TLS |
| `subnet-storage-service-endpoint.png` | `Microsoft.Storage` service endpoint on `snet-web` |
| `storage-account-networking.png` | Selected-network mode and `snet-web` rule |
| `storage-account-data-protection.png` | Soft delete and recovery settings |
| `storage-account-encryption.png` | Encryption and key-management settings |
| `blob-container-private-access.png` | `$logs` container with Private access |
| `blob-diagnostic-settings-review.png` | Blob diagnostic settings review showing Disabled |

Only add screenshots that were actually captured. The final Networking screenshot should be added after confirming the saved configuration.

## Day 6 Summary

On Day 6, a Storage Account was created in the existing Azure foundation resource group. We reviewed the main controls that protect data in Azure Storage: secure transfer, TLS 1.2, disabling anonymous Blob access, restricting network access, recovery settings, and encryption at rest.

For network restriction, we enabled the `Microsoft.Storage` service endpoint on `snet-web` and added that subnet to the Storage Account's selected-network rules. This demonstrates how subnet-level service endpoints and Storage firewall rules work together to limit which networks can reach the Storage service. The final portal screenshot should be retained as evidence.

We also inspected the `$logs` container and confirmed it was Private. Blob diagnostic settings were reviewed but left disabled to avoid introducing monitoring costs before the dedicated threat-detection project.

The main lesson from this exercise is that Storage security is layered. Encryption protects stored data, TLS protects data in transit, anonymous-access controls reduce public data exposure, network rules restrict where requests can originate, and recovery features help respond to accidental deletion or modification. These controls complement one another; none should be treated as a replacement for identity-based authorization and validation.

## Lessons Learned

- A successful deployment does not, by itself, prove that the resource is securely configured.
- Network reachability and data authorization are separate security decisions.
- Service endpoints and private endpoints are different Azure networking capabilities.
- Disabling anonymous access reduces the risk of unintended public data exposure.
- Recovery features improve recoverability but may increase storage usage and cost.
- Diagnostic settings should be enabled intentionally, with a defined destination and cost plan.
- Configuration review should be distinguished from live access testing.
