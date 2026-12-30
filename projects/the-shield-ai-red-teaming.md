# The Shield: AI Red-Teaming Platform

**Theme:** AI and software · **Type:** Team, 48-hour hackathon · **Year:** 2026
**Skill areas:** [AI security](../SKILLS.md#ai-security) · [Governance, risk and compliance](../SKILLS.md#governance-risk-and-compliance) · [Privacy and breach response](../SKILLS.md#privacy-and-breach-response)

## Summary

A 48-hour hackathon prototype: an automated red-teaming platform that attacks AI systems the way a real adversary would, testing for prompt injection, jailbreaks and data leaks before they reach production. Instead of only scanning code, it probes how a model behaves under pressure across the prompt, logic, retrieval and agent layers. The team won the People's Award at the NZ AI Hackathon 2026.

## What we did

- My role was the GRC research: finding which laws and frameworks apply to Shield in New Zealand and Australia and mapping the platform to them. The result was a compliance-positioning reference. It is a planning document, not legal advice, and it covered the points below.
- Mapped Shield to the New Zealand legal and policy landscape: the Privacy Act 2020 and its 13 information privacy principles, MBIE's AI Strategy and Responsible AI Guidance (2025), the Algorithm Charter, the Public Service AI Framework, the Protective Security Requirements and NZISM, and the Crimes Act 1961 rules on authorised access.
- Mapped Shield's four test layers (input, model, data and retrieval, agentic workflow) to international frameworks: NIST AI RMF, NIST AI 600-1, ISO/IEC 42001 and 27001, OWASP Top 10 for LLM Applications, and MITRE ATLAS.
- Mapped Shield to Australian and NZ financial-services requirements for banking clients: APRA CPS 234 and CPS 230, the Australian Privacy Act 1988 and its Australian Privacy Principles, the NZ Privacy Act 2020 and RBNZ's outsourcing policy.
- Proposed a compliance pack for clients: a signed authorisation and rules-of-engagement template, a privacy impact assessment, and a control mapping table.

## Compliance mapping at a glance

The mapping had two halves: what Shield has to satisfy by law, and which global standards it is benchmarked against.

| Satisfies binding law | Benchmarked to global standards |
|---|---|
| APRA CPS 234 and CPS 230 (Australia) | NIST AI RMF and AI 600-1 |
| Privacy Act 1988 and Australian Privacy Principles (Australia) | ISO/IEC 42001 and 27001 |
| Privacy Act 2020 (New Zealand) | OWASP Top 10 for LLM Applications |
| RBNZ Outsourcing Policy BS11 (New Zealand) | MITRE ATLAS |


## What went as expected

- NZ has no AI-specific statute, so aligning to existing law plus international standards was the workable approach, and the same standards carried across to the Australian requirements.
- The four test layers lined up neatly with NIST AI 600-1 risk categories and the OWASP LLM Top 10, which made the mapping easy to explain.

## What didn't

- The mapping is positioning, not legal advice. It was not checked by a lawyer, and it reflects public guidance as of August 2026, which is still changing.
- An offensive AI tool creates its own compliance risk: it can surface personal information during testing, so Shield's own data handling has to meet the privacy principles too.

## Learnings

- Written authorisation and a defined scope are the most important legal control for offensive testing.
- Compliance here means showing alignment to recognised standards with evidence, not making up a custom claim.
- Marketing claims such as 'NIST-aligned' must be backed up with evidence (Fair Trading Act).

## Tools

NIST AI RMF, NIST AI 600-1, ISO/IEC 42001, ISO/IEC 27001, OWASP Top 10 for LLM Applications, MITRE ATLAS, NZ Privacy Act 2020

[Back to portfolio](../README.md) · [Skill areas](../SKILLS.md)
