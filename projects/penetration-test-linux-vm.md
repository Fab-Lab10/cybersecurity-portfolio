# Penetration Test of a Linux Virtual Machine

**Theme:** Offensive security · **Type:** Team of two, university assessment · **Year:** 2026
**Skill areas:** [Offensive security and testing](../SKILLS.md#offensive-security-and-testing) · [Network and cloud security](../SKILLS.md#network-and-cloud-security)

## Summary

A full network penetration test of a provided Linux virtual machine, in an isolated VMware lab with Kali as the attacker. The goals were a user-level shell, then root, with evidence and fixes documented. Everything was in scope for the assessment only.

## What we did

- Discovered and fingerprinted the host with Nmap, then enumerated services: an anonymous read-only SMB share, web content and a Tomcat service.
- Used clues in the exposed files (staff names and notes) to build a username list, then ran a Hydra dictionary attack against SSH to get a user account.
- Found that a second account belonged to the sudo group, cracked its password, and used unrestricted sudo to get a root shell.
- Wrote up findings with evidence and prioritised fixes: strong password policy and MFA, key-based SSH with fail2ban, and least-privilege sudo.


## What went as expected

- The attack chain worked as planned: both the user-level and root-level objectives were achieved.
- Careful enumeration paid off. The usernames and password clues found early drove the successful path.

## What didn't

- Several leads did not lead anywhere. The anonymous SMB session could read one share but not the IPC$ share, the Apache Struts and Tomcat AJP checks did not confirm a vulnerability, the shadow password files were unreadable from the first account, and the second account's shell history was empty.
- Nmap's operating system detection was only an estimate, so we did not rely on it.

## Learnings

- Enumeration usually matters more than exploitation: the way in was weak credentials found through clues, not a clever exploit.
- Over-privileged accounts turn a small foothold into full compromise.
- Recording dead ends is part of good reporting, because it shows what was ruled out.

## Tools

Kali Linux, Nmap, SMB tools, Hydra, SSH, VMware Workstation

[Back to portfolio](../README.md) · [Skill areas](../SKILLS.md)
