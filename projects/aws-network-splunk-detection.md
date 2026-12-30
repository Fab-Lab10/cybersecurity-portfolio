# Secured AWS Network with SIEM Detection

**Theme:** Detection and monitoring · **Type:** Team project, university · **Year:** 2026
**Skill areas:** [Network and cloud security](../SKILLS.md#network-and-cloud-security) · [Detection engineering and SIEM](../SKILLS.md#detection-engineering-and-siem) · [Offensive security and testing](../SKILLS.md#offensive-security-and-testing)

## Summary

We built a small enterprise-style network in AWS, hardened it, and tested whether Splunk could detect attacks against it. It had a firewall gateway, a Windows domain controller, a Splunk server and a deliberately vulnerable web app, with a Kali attacker outside the cloud network.

## What we did

- Designed one VPC with separate WAN and LAN subnets. The Ubuntu gateway (iptables, NAT) was the only machine in both, and no internal host had a public IP.
- Layered controls: AWS security groups at each interface and iptables on the gateway. SSH was key-only from one admin address, and RDP and the Splunk web interface were reached through SSH tunnels.
- Promoted a Windows Server 2019 machine to Active Directory domain controller, replaced default credentials and limited its ports to the LAN.
- Sent logs from three hosts to Splunk with Universal Forwarders, giving Splunk read-only access to a single log folder (least privilege).
- Planned three attacks (port scan T1046, brute force T1110, web exploit T1190), each paired with a Splunk detection.


## What went as expected

- Testing the network path to Splunk with Test-NetConnection before installing the forwarder meant we never debugged the forwarder and the network at the same time.
- Logs from all three sources were confirmed arriving in Splunk. The firewall logs mattered most because a port scan shows up there before it touches any host.

## What didn't

- Metasploitable is not available as an AWS image. Converting and importing it failed repeatedly, and we lost time before switching to OWASP Juice Shop. That also changed the third attack from an FTP backdoor to a web exploit.
- Splunk would not start after installation because of file ownership; fixing the ownership and enabling start on boot solved it.
- pfSense was not available, so the gateway became Ubuntu with iptables (the plan had said nftables). We also dropped a planned web server on the domain controller and removed an automated alert-triage pipeline from scope.

## Learnings

- Check that a target image exists on your platform before you plan around it.
- Test each layer separately (network first, then application).
- Controlling scope early is what let us finish the build, hardening and testing.

## Tools

AWS (VPC, EC2, security groups, Systems Manager), Ubuntu, iptables, Windows Server 2019, Active Directory, Splunk, OWASP Juice Shop, Kali Linux

[Back to portfolio](../README.md) · [Skill areas](../SKILLS.md)
