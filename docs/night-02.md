# Night 2: Building DC01

**Date:** 2026-12-29

**Goal:** Install Windows Server 2025 and create the pinecrest.internal domain.

## What I did
- Set up a NAT network (10.10.10.0/24) so the VMs can reach each other and the internet
- Installed Windows Server 2025 and gave DC01 a fixed IP of 10.10.10.10
- Installed Active Directory and DNS and created the domain

![Network settings](../screenshots/night-02-vmware-network.png)

## What broke
- In VirtualBox, the first install failed with "The computer restarted unexpectedly"
- The second install froze on a black screen after a restart

- After creating the domain, DNS had no IP address for pinecrest.internal

## How I troubleshot it
- Replaced the virtual disk and raised the RAM from 4 GB to 8 GB
- Compared disk activity 60 seconds apart and found no reads or writes, so the VM was frozen
- Found in the log that VirtualBox was running on top of Hyper-V in a slower mode
- Confirmed Memory Integrity was running on my laptop

## How I fixed it
I moved to VMware Workstation Pro instead of turning off a security feature. The same ISO installed in about 10 minutes, which points to VirtualBox running on Hyper-V as the likely cause.

For DNS, I re-registered DC01 and restarted Netlogon. After that, the domain resolved to 10.10.10.10.

## Checks
![DC01 name, IP and internet](../screenshots/night-02-dc01-network-check.png)
![Domain and services](../screenshots/night-02-domain-check.png)
![DNS records](../screenshots/night-02-domain-dns-check.png)

## Next
Build PC01 and join it to the domain.
