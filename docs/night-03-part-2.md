# Night 3, Part 2: Users, groups and shared drive

**Date:** 2026-12-30

**Goal:** Add employees to the domain and give each department its own private folder.

## What I did
- Created 10 employees with PowerShell and put each one in a department group
- Organized Active Directory into Employees, Groups and Workstations
- Required everyone to change their starter password at first sign-in
- Created a Company share with a folder for each department, plus a Public folder

![Employees by department](../screenshots/night-03b-users.png)
![Active Directory Users and Computers](../screenshots/night-03b-ad-console.png)

## How access works
Permissions go to groups, not individual people. Adding someone to the Sales Team gives them the Sales folder, and removing them takes it away.

![Share and folder permissions](../screenshots/night-03b-share-permissions.png)

## Testing it as an employee
I signed in to PC01 as Maria Lopez from Sales:
- She only sees Public and Sales on the S: drive
- She can create files in Sales
- She can't open Accounting

![Maria's access test](../screenshots/night-03b-maria-access.png)

## What I learned
The error said Accounting "does not exist" instead of "access denied." That's because access-based enumeration hides folders a user can't open. If someone reports a missing folder, I'd check their group membership before assuming it was deleted.

In a real company, I'd keep file shares on a separate server from the domain controller.

## Next
Use Group Policy to map the S: drive automatically and set security rules.
