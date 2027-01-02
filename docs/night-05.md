# Night 5: Connecting to Microsoft Entra ID

**Date:** 2027-01-02

**Goal:** Sync employees to Microsoft's cloud so they can use one password in both places.

## What I did
- Created a Microsoft Entra tenant and a separate admin account for the lab
- Installed the Entra provisioning agent on DC01
- Limited the sync to the Employees and Groups OUs, so built-in accounts stay out of the cloud
- Tested one user before turning it on for everyone
- Confirmed security defaults were on, which require MFA registration

![Lab admin account](../screenshots/night-05-entra-users.png)
![Sync agent running on DC01](../screenshots/night-05-sync-agent.png)
![OUs included in the sync](../screenshots/night-05-sync-scope.png)

## Testing one user first
![Maria's test sync](../screenshots/night-05-maria-test-sync.png)

## Results
All 10 employees synced from Active Directory:

![Synced users](../screenshots/night-05-synced-users.png)

MFA registration is required through security defaults:

![Security defaults](../screenshots/night-05-security-defaults.png)

Maria signed in to the cloud with the same password she uses on PC01:

![Maria signed in](../screenshots/night-05-maria-cloud-signin.png)

## Setting up MFA
Security defaults were on, but Maria was not asked to set up MFA the first time she signed in. I registered Microsoft Authenticator for her manually, then checked it in the Entra admin center.

![Maria MFA method](../screenshots/night-05-maria-mfa.png)

## What I learned
- pinecrest.internal isn't a real internet domain, so cloud usernames end in onmicrosoft.com. A real company would add its own domain.
- Password hash sync sends a protected hash, not the actual password.
- In a real company, I'd run the sync agent on its own server instead of a domain controller.

Account names and my public IP address are covered in the screenshots.

## Next
Manage PC01 from the cloud with Intune.
