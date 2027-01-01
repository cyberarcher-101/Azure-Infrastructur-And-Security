# Azure Infrastructure and Security

## Overview
This repository documents my hands-on journey into Microsoft Azure infrastructure and cloud security. It focuses on building, configuring, and securing cloud resources through practical implementation, validation, and clear technical documentation.

The project is designed as a progressive learning portfolio, using an Azure for Students subscription and prioritising cost-conscious implementation.

## Objectives

- Build and secure foundational Azure infrastructure.
- Configure network security and access controls.
- Explore cloud threat detection, investigation, and incident response.
- Practise Microsoft Entra ID and Identity and Access Management (IAM) security.
- Explore infrastructure automation and security baselines.
- Document implementation steps, evidence, validation results, and lessons learned.

## Project Roadmap

| Phase | Project | Status |
|---|---|---|
| 01 | Azure Infrastructure Security Foundation | In progress |
| 02 | Azure Cloud Threat Detection and Response | Planned |
| 03 | Azure Identity and Access Management Security | Planned |
| 04 | Infrastructure as Code and Security Automation | Planned |

## Project 01 – Azure Infrastructure Security Foundation

**Goal:** Build a secure Azure infrastructure foundation and document the configuration and validation of each component.

### Progress

- [x] Day 1 – Environment setup and resource group creation
- [x] Day 2 – Virtual network and Web/Application subnet creation
- [x] Day 3 – Create Web and Application NSGs, associate them with the correct subnets, and review default inbound/outbound rules
- [x] Day 4 – Configure custom inbound SSH and RDP deny rules for the Web and Application NSGs; document source selection, rule priorities and intended traffic matrix
- [x] Day 5 – Review Web and Application NSG inbound/outbound rules, inspect subnet associations, and verify the VNet subnet configuration
- [x] Day 6 – Secure an Azure Storage Account: deployment, transport security, anonymous-access controls, selected-network restriction, data protection, encryption, and diagnostic-settings review
- [x] Day 7 – Weekly infrastructure and security review: verify resources, naming, tags, network and storage configuration, and cost exposure
- [x] Day 8 – Create a Microsoft Entra ID security group and assign the built-in Reader role at the project Resource Group scope
- [x] Day 9 – Create a separate test identity, add it to the Reader group, and validate effective read-only access and a denied write operation
- [x] Day 10 – Assign Azure Policy security baselines in Audit mode and review Storage Account compliance
- [x] Day 11 – Investigate a non-compliant Storage Account policy result, remediate the network access configuration, and verify the subsequent compliant result
- [x] Day 12 – Apply a `CanNotDelete` resource lock, verify that Azure blocks a Storage Account deletion request, and remove the temporary lock
- [x] Day 13 – Review Azure Activity Log and inspect a delete-related management event

### Current Environment

| Item | Details |
|---|---|
| Cloud platform | Microsoft Azure |
| Subscription | Azure for Students |
| Resource group | `rg-azsec-foundation` |
| Virtual network | `vnet-azsec-01` |
| Web subnet | `snet-web` — `10.0.1.0/24` |
| Application subnet | `snet-app` — `10.0.2.0/24` |
| Storage Account | `stazsec250874` |
| Environment tag | `Lab` |
| Project tag | `AzureSecurityFoundation` |

### Daily Documentation

- [Day 1 – Environment setup and resource group creation](Day%201/README.md)
- [Day 2 – Virtual network and subnet configuration](Day%202/README.md)
- [Day 3 – Network Security Groups and subnet association](Day%203/README.md)
- [Day 4 – Custom NSG inbound security rules](Day%204/README.md)
- [Day 5 – Network Security Review](Day%205/README.md)
- [Day 6 – Secure an Azure Storage Account](Day%206/README.md)
- [Day 7 – Weekly Infrastructure and Security Review](Day%207/README.md)
- [Day 8 – Microsoft Entra ID Security Group and Azure RBAC](Day%208/README.md)
- [Day 9 – Azure RBAC Effective Access Validation](Day%209/README.md)
- [Day 11 – Azure Policy Investigation and Remediation](Day-11/README.md)
- [Day 12 – Azure Resource Locks: Deletion Protection](Day-12/README.md)
- [Day 13 – Azure Activity Log Review and Control-Plane Visibility](Day-13/README.md)

**Documentation note:** The daily README files contain the implementation details, portal navigation, concepts, and validation status for each day's work. Always distinguish configuration review from live connectivity testing. Screenshots should be added to each day's evidence directory after sensitive identifiers have been redacted.
