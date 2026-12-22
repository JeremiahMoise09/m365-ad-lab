# Microsoft 365 and Active Directory Help Desk Lab

A home lab for the account and device work a Tier 1 help desk does every day: a Windows Server domain controller, a domain-joined Windows 11 PC, PowerShell scripts for new hires and leavers, and a Microsoft 365 trial tenant with MFA and Intune.

**Status:** in progress. See [PROGRESS.md](PROGRESS.md).

## What it covers
- Active Directory: OUs, users, groups, password resets, account unlocks, Group Policy
- DNS and DHCP on the domain controller
- PowerShell: onboarding from a CSV, offboarding, reset and unlock, with Pester tests
- Help desk tickets and knowledge base articles for common account problems
- Microsoft 365: users, licenses, MFA, a shared mailbox, Outlook fixes, Intune enrollment

## Lab layout
| Machine | Role | Network |
|---|---|---|
| DC01 | Windows Server 2025 (evaluation): AD DS, DNS, DHCP | `labnet` (internal) + NAT |
| WIN11-USER01 | Windows 11 user PC, domain joined | `labnet` + NAT |

The company, people and domain (`corp.lab.local`) are made up. Lab passwords stay in a local `secrets/` folder that is not in git.

## How it was made
Planned around real help desk job postings and built with help from Claude Code.
