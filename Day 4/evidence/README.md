# Day 4 – Evidence

The following screenshots have been uploaded to this folder. The custom inbound SSH and RDP rules for each NSG are shown together in a single screenshot per NSG.

## Uploaded screenshots

1. `01-web-nsg-existing-rules.png` – Existing inbound rules in the Web NSG.
2. `02-app-nsg-existing-rules.png` – Existing inbound rules in the Application NSG.
3. `03-web-nsg-custom-inbound-rules.png` – Web NSG custom inbound rules, showing both SSH (TCP 22) and RDP (TCP 3389) deny rules together.
4. `04-app-nsg-custom-inbound-rules.png` – Application NSG custom inbound rules, showing both SSH (TCP 22) and RDP (TCP 3389) deny rules together.

## Evidence scope

- Separate screenshots for the individual SSH and RDP rules were not captured; both rules are visible together in the relevant NSG screenshot.
- A separate screenshot of the traffic matrix was not captured. The intended traffic matrix is documented in the Day 4 project README.
- Only actual Azure Portal screenshots are used as implementation evidence.

## Security precautions

Before sharing screenshots publicly, check that they do not expose subscription IDs, tenant IDs, personal email addresses, sensitive public IP addresses, credentials, tokens, or other confidential information.
