# APT29 Threat Profile and TTP Mapping

**Theme:** Threat intelligence and investigation · **Type:** Individual, university report · **Year:** 2026
**Skill areas:** [Threat intelligence and ATT&CK](../SKILLS.md#threat-intelligence-and-attck) · [Governance, risk and compliance](../SKILLS.md#governance-risk-and-compliance)

## Summary

A threat profile of APT29, a state-aligned espionage group, written for a fictional defence contractor. It maps the group's techniques to MITRE ATT&CK and turns them into prevention, detection and response recommendations.

## What I did

- Profiled the group's motives, typical targets and tooling, including its use of spear-phishing, PowerShell and valid accounts.
- Mapped techniques to ATT&CK, including T1566.001 (spear-phishing attachment), T1059.001 (PowerShell), T1078 (valid accounts) and T1567.002 (exfiltration to cloud storage), and showed how each could target the contractor.
- Grouped recommendations into Prevent, Detect and Respond or Recover, with the people, tools and rough costs each would need.


## What went as expected

- Mapping technique by technique gave a clear route from threat intelligence to detection requirements, for example email gateway controls for spear-phishing and command-line logging for PowerShell abuse.

## What didn't

- The profile rests on public reporting only. There was no telemetry to check against, so the mapping and recommendations were not tested.
- Resource estimates are qualitative (roles and cost categories), not budgets.

## Learnings

- ATT&CK is most useful as a translation layer: from what attackers do to what to log and what to fix first.
- Mapping to a specific organisation makes intelligence something a business can act on.

## Tools

MITRE ATT&CK and Navigator, open-source threat reporting

[Back to portfolio](../README.md) · [Skill areas](../SKILLS.md)
