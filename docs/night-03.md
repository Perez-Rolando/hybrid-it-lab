# Night 3: Building PC01 and joining the domain

**Date:** 2026-12-30

**Goal:** Install Windows 11 Enterprise and join it to pinecrest.internal.

## What I did
- Created PC01 with a virtual TPM, which Windows 11 requires
- Set up a local admin account instead of using a work or school account
- Pointed PC01's DNS at DC01 (10.10.10.10)
- Renamed the computer and joined it to the domain

![Local account option during setup](../screenshots/night-03-domain-join-option.png)

## Why DNS came first
PC01 got VMware's DNS server by default, which doesn't know about pinecrest.internal. A PC uses DNS to find its domain controller, so I changed that and tested it before joining.

![DNS and connection test](../screenshots/night-03-pc01-dns-check.png)

## What broke
Nothing major. Checking DNS and the connection to DC01 first meant the join worked on the first try.

## Checks
PC01 is part of the domain and its trust with DC01 works:

![PC01 domain status](../screenshots/night-03-pc01-joined.png)

DC01 lists both computers:

![Computers in Active Directory](../screenshots/night-03-dc01-computers.png)

## Next
Create employee accounts and groups, then test a normal domain login on PC01.
