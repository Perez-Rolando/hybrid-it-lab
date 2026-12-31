# Night 4: Group Policy and first support ticket

**Date:** 2026-12-31

**Goal:** Use Group Policy to set up employee PCs automatically and add basic security rules.

## Mapped drive
Employees now get the S: drive when they sign in. I tested it with James Carter, who had never mapped a drive.

![Drive map policy](../screenshots/night-04-drive-map-policy.png)
![James's S: drive and applied policy](../screenshots/night-04-james-drive.png)

## Account lockout
Accounts lock for 15 minutes after 5 bad passwords. I set this in the Default Domain Policy because lockout rules for domain accounts only apply from the domain level.

![Lockout policy](../screenshots/night-04-lockout-policy.png)
![Lockout settings check](../screenshots/night-04-lockout-check.png)

## Control Panel
Employees can't open Control Panel or Settings.

![Control Panel policy](../screenshots/night-04-control-panel-policy.png)
![Control Panel blocked for James](../screenshots/night-04-control-panel-blocked.png)

## Support ticket
[Ticket 001: Account locked out](tickets/ticket-001.md)

## What I'd improve
The Control Panel rule also blocks Kevin from IT because he's in the Employees OU. I'd exclude the IT Team.

## Next
Connect the domain to Microsoft Entra ID.
