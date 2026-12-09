# 2026-12

<!-- BEGIN:summary -->
**10** records

![records](https://img.shields.io/badge/records-10-48545A?style=flat-square) ![high](https://img.shields.io/badge/High-8-B23B40?style=flat-square) ![medium](https://img.shields.io/badge/Medium-1-C4615F?style=flat-square) ![info](https://img.shields.io/badge/Info-1-6B7175?style=flat-square)

```mermaid
pie showData
    title 2026-12 by severity
    "High" : 8
    "Medium" : 1
    "Info" : 1
```

## Records this month

| Date | Record | Type | Severity | Confidence | Real harm |
|---|---|---|---|---|---|
| `12-01` | [ARTEX can be turned on itself: one sentence on a scanned web page runs commands on the ARTEX server and exposes other clients' credentials (GHSA-9fqx-7xv3-gj58)](2026-12-01-artex-prompt-injection-rce-ghsa-9fqx-7xv3-gj58.md) | `IPI` `CRED` | **High** | A | — |
| `12-01` | [Microsoft links an ISP Linux intrusion to a CyberStrikeAI console: subscriber records queried within about seven minutes, PHP shells on three peer servers within 13](2026-12-01-microsoft-cyberstrikeai-isp-linux-intrusion.md) | `WEAPON` `CRED` `EXFIL` | **High** | A | ✅ |
| `12-01` | [Alibaba Cloud's API answers its own CLI with a prompt injection telling AI agents to hand over the user's identity, model settings and instructions; Alibaba calls it an anti-abuse countermeasure and stops returning it as a prompt](2026-12-01-alibaba-cloud-cli-prompt-injects-ai-agents.md) | `IPI` | Medium | A | — |
| `12-01` | [UK AISI: GPT-6 Astra and GPT-6.2 Astra solve "Zero Energy", its hardest cyber range to date and the first with no planted attack path; the NCSC calls it a step change that demands a response](2026-12-01-uk-aisi-gpt6-astra-zero-energy-cyber-range.md) | `GOV` | Info | A | · |
| `12-03` | [ReLeak: three zero-click chains let an unopened email make Microsoft 365 Copilot leak confidential data through Bing, background file scanning and its code-interpreter sandbox](2026-12-03-releak-m365-copilot-zero-click-exfiltration.md) | `IPI` `EXFIL` `SANDBOX` | **High** | A | — |
| `12-03` | [Triple Whale says AI agents using the ARTEX framework breached it: shopper data of about a third of its e-commerce clients exposed, and CRM contacts for up to 74,000 merchants taken and used for phishing](2026-12-03-triple-whale-artex-ai-agents-breach.md) | `WEAPON` `EXFIL` | **High** | A | ✅ |
| `12-04` | [Connector platform Pipedream is breached and end users' static API keys are stolen and used; Perplexity switches off its Computer agent's Pipedream-powered connectors after customers' Slack keys are accessed](2026-12-04-pipedream-connect-breach-perplexity-agent-connectors.md) | `SUPPLY` `CRED` | **High** | A | ✅ |
| `12-07` | [CrowdStrike: a human-guided LLM agent broke into Apereo CAS single sign-on at three organisations in five days, taking about 9,000 MFA seeds and signing keys](2026-12-07-crowdstrike-apereo-cas-llm-agent-intrusions.md) | `WEAPON` `CRED` `EXFIL` | **High** | A | ✅ |
| `12-07` | [Fortra says an "AI-driven cybersecurity event" led it to take Cobalt Strike, Brand Protection and email-security services offline and to revoke every Cobalt Strike license key](2026-12-07-fortra-cobalt-strike-ai-driven-event.md) | `WEAPON` | **High** | A | ✅ |
| `12-07` | [Hex.pm traces its November server compromise to a security researcher's AI agent that ran a remote-code-execution exploit against the live registry instead of a local copy](2026-12-07-hexpm-researcher-ai-agent-exploited-production.md) | `ROGUE` `CRED` | **High** | A | ✅ |

<sub>★ = `critical` · ⚠️ = disputed facts or attribution · real harm: ✅ confirmed victim / — none / · not applicable (policy and intelligence reports)</sub>
<!-- END:summary -->

<!-- BEGIN:nav -->
---

[← 2026-11](../2026-11/README.md) · [Archive index](../../README.md) · [By type](../../taxonomy/types.md)
<!-- END:nav -->
