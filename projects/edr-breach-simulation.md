# EDR Breach Simulation

**Theme:** Detection and monitoring · **Type:** Team of four, university project · **Year:** 2026
**Skill areas:** [Detection engineering and SIEM](../SKILLS.md#detection-engineering-and-siem) · [Endpoint security and logging](../SKILLS.md#endpoint-security-and-logging) · [Threat intelligence and ATT&CK](../SKILLS.md#threat-intelligence-and-attck)

## Summary

We tested how well an open-source EDR and SIEM setup (Wazuh and Sysmon) detects a realistic attack chain. Six APT28 techniques were run against a Windows 10 endpoint with Atomic Red Team, and each was checked for a named alert, basic telemetry or nothing at all.

## What we did

- Built an isolated lab: a Windows 10 endpoint with the Wazuh agent, an Ubuntu server running Wazuh, and a Kali attacker, kept separate from other networks.
- Ran six techniques mapped to MITRE ATT&CK, covering phishing, command execution, registry persistence, UAC bypass (T1548.002), LSASS credential dumping (T1003.001) and local data staging (T1074.001).
- Rated each technique as alert, telemetry only or no evidence, then reported the gaps with a red-amber-green heat map and a 90-day SANS PICERL roadmap.


## What went as expected

- Installing Sysmon with a community configuration, plus PowerShell script block and module logging, widened visibility into process creation, file and registry changes and LSASS access.
- After the logging changes and custom Wazuh rules, all six techniques were detected.

## What didn't

- With largely default settings, fewer than half of the six techniques produced a clear, actionable alert. The biggest gaps were event suppression (T1562.002) and LSASS credential dumping (T1003.001), where the endpoint looked healthy while compromised.
- Turning logging up created a new problem: noise. File integrity monitoring and routine Windows privilege audit failures flooded the dashboard. We fixed it with a three-tier file monitoring policy and local suppression rules.
- The Wazuh dashboard could not be reached from outside the lab at first; we solved it with a zero-trust access client.

## Learnings

- Having a SIEM is the start, not the finish. Detection depends on configuration, tuning and testing.
- More logging is not better detection unless you also tune out the noise.
- The four remediation actions we proposed (RunAsPPL, PowerShell script block logging, registry monitoring and log-volume anomaly alerting) needed no new products.

## Tools

Wazuh, Sysmon, Atomic Red Team, Kali Linux, MITRE ATT&CK, SANS PICERL

[Back to portfolio](../README.md) · [Skill areas](../SKILLS.md)
