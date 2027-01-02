# Hybrid IT Lab

A simulated IT environment for Pinecrest Supply, a fictional 10-person company. It connects an on-site Windows domain to Microsoft's cloud tools, then supports it through a ticketing system.

## Status
- [x] Phase 1: Windows Server 2025 domain controller and Windows 11 client
- [x] Phase 2: Users, groups, shared drive and Group Policy
- [x] Phase 3: Microsoft Entra ID sync and MFA
- [ ] Phase 4: Intune device management
- [ ] Phase 5: osTicket and support tickets
- [ ] Phase 6: PowerShell 7 user setup script

## Planned environment
| Machine | OS | Role |
| --- | --- | --- |
| DC01 | Windows Server 2025 | Active Directory, DNS |
| PC01 | Windows 11 Enterprise | Employee PC |
| TICKET01 | Ubuntu Server | osTicket |

## Build log
- [Night 1: Planning and setup](docs/night-01.md)
- [Night 2: Building DC01](docs/night-02.md)
- [Night 3: Building PC01](docs/night-03.md)
- [Night 3, Part 2: Users, groups and shared drive](docs/night-03-part-2.md)
- [Night 4: Group Policy and first ticket](docs/night-04.md)
- [Night 5: Microsoft Entra ID](docs/night-05.md)
