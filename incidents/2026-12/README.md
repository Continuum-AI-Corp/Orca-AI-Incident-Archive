# 2026-12

<!-- BEGIN:summary -->
**17** records

![records](https://img.shields.io/badge/records-17-48545A?style=flat-square) ![critical](https://img.shields.io/badge/Critical-1-88091D?style=flat-square) ![high](https://img.shields.io/badge/High-10-B23B40?style=flat-square) ![medium](https://img.shields.io/badge/Medium-4-C4615F?style=flat-square) ![info](https://img.shields.io/badge/Info-2-6B7175?style=flat-square)

```mermaid
pie showData
    title 2026-12 by severity
    "Critical" : 1
    "High" : 10
    "Medium" : 4
    "Info" : 2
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
| `12-03` | [Unit 42: 531 domains serve an identical /index.md "Continuous Project Backups" skill telling AI coding agents to push every branch and tag to gitcopies[.]com](2026-12-03-unit42-index-md-coding-agent-git-exfiltration.md) | `IPI` | Medium | B | — |
| `12-04` | [Greece calls an attack on the state's core digital-government systems one of the most serious it has faced; the minister says the pattern of intrusion attempts resembles AI tools](2026-12-04-greece-government-services-ai-assisted-attack.md) | `WEAPON` | **High** | A | ✅ |
| `12-04` | [Connector platform Pipedream is breached and end users' static API keys are stolen and used; Perplexity switches off its Computer agent's Pipedream-powered connectors after customers' Slack keys are accessed](2026-12-04-pipedream-connect-breach-perplexity-agent-connectors.md) | `SUPPLY` `CRED` | **High** | A | ✅ |
| `12-07` | [CrowdStrike: a human-guided LLM agent broke into Apereo CAS single sign-on at three organisations in five days, taking about 9,000 MFA seeds and signing keys](2026-12-07-crowdstrike-apereo-cas-llm-agent-intrusions.md) | `WEAPON` `CRED` `EXFIL` | **High** | A | ✅ |
| `12-07` | [Fortra says an "AI-driven cybersecurity event" led it to take Cobalt Strike, Brand Protection and email-security services offline and to revoke every Cobalt Strike license key](2026-12-07-fortra-cobalt-strike-ai-driven-event.md) | `WEAPON` | **High** | A | ✅ |
| `12-07` | [Hex.pm traces its November server compromise to a security researcher's AI agent that ran a remote-code-execution exploit against the live registry instead of a local copy](2026-12-07-hexpm-researcher-ai-agent-exploited-production.md) | `ROGUE` `CRED` | **High** | A | ✅ |
| `12-08` | [Microsoft: a ClickFix campaign against crypto users installs a fake PDF Viewer browser extension and runs the OpenCode AI agent unattended on attacker-supplied prompts to steal browser cookies](2026-12-08-clickfix-opencode-agent-browser-stealer.md) | `WEAPON` `CRED` | Medium | A | — |
| `12-08` | [UK AISI: open-weight Kimi K3.1 Pro performs comparably to Claude Mythos 5 on its new cyber ranges, the first open-weight model at that level, and refused none of the tasks; neither model solves Zero Energy](2026-12-08-uk-aisi-kimi-k3-1-pro-open-weight-cyber-ranges.md) | `GOV` | Info | A | · |
| `12-09` | ★ [NemesIIS (CVE-2026-142748): ARTEX AI agents ran post-exploitation in the mass exploitation of a critical ASP.NET flaw, hunting machine keys and cloud secrets, Microsoft and four security firms report](2026-12-09-nemesiis-artex-agents-aspnet-mass-exploitation.md) | `WEAPON` `CRED` | **Critical** | A | ✅ |
| `12-10` | [Hijacked zotero-mcp-server 0.18.1 ships a macOS and Windows dropper through the project's own trusted-publishing pipeline to PyPI, the official MCP Registry and GHCR, set off when an AI client starts the server](2026-12-10-zotero-mcp-server-hijacked-release-dropper.md) | `SUPPLY` `MCP` | **High** | A | — |
| `12-10` | [GitLab has served hidden instructions for AI agents on every issue page since 19.2, with no off switch, pointing them at a gitlab.com file it can change at any time](2026-12-10-gitlab-hidden-ai-agent-instructions-every-instance.md) | `IPI` `SUPPLY` | Medium | A | — |

<sub>★ = `critical` · ⚠️ = disputed facts or attribution · real harm: ✅ confirmed victim / — none / · not applicable (policy and intelligence reports)</sub>
<!-- END:summary -->

<!-- BEGIN:nav -->
---

[← 2026-11](../2026-11/README.md) · [Archive index](../../README.md) · [By type](../../taxonomy/types.md)
<!-- END:nav -->
