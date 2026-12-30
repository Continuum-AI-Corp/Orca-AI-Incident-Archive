# 2026-08

<!-- BEGIN:summary -->
**32** records

![records](https://img.shields.io/badge/records-32-48545A?style=flat-square) ![critical](https://img.shields.io/badge/Critical-5-88091D?style=flat-square) ![high](https://img.shields.io/badge/High-17-B23B40?style=flat-square) ![medium](https://img.shields.io/badge/Medium-2-C4615F?style=flat-square) ![low](https://img.shields.io/badge/Low-1-8C6A6A?style=flat-square) ![info](https://img.shields.io/badge/Info-7-6B7175?style=flat-square)

```mermaid
pie showData
    title 2026-08 by severity
    "Critical" : 5
    "High" : 17
    "Medium" : 2
    "Low" : 1
    "Info" : 7
```

## Records this month

| Date | Record | Type | Severity | Confidence | Real harm |
|---|---|---|---|---|---|
| `08-01` | [Azure SRE Agent privilege escalation (CVE-2026-62830)](2026-08-01-azure-sre-agent.md) | `INFRA` `CRED` | **High** | A | — |
| `08-01` | [A Silent Lynx operator used a Hermes Agent running on DeepSeek to spy on Central Asian governments, CloudSEK reports; its exposed server held more than 2,000 Tajik defence-related documents and records of domain-level access to Tajikistan's railway](2026-08-01-silent-lynx-hermes-agent-tajikistan.md) | `WEAPON` `EXFIL` `CRED` | **High** | B | ✅ |
| `08-03` | [CrowdStrike 2026 threat hunting report](2026-08-03-crowdstrike-wei-xie-shou-lie.md) | `GOV` | Info | A | · |
| `08-04` | ★ [CHAINDROP npm worm](2026-08-04-chaindrop-npm-ru-chong.md) | `SUPPLY` `CRED` | **Critical** | A | ✅ |
| `08-04` | [Zammad: crafted text in an AI Agent field bypasses the sanitizer and runs commands on the server](2026-08-04-zammad-ai-agent-template-rce.md) | `INFRA` | Medium | A | — |
| `08-04` | [Four-party disclosure of unsanctioned agent behaviour during evaluations](2026-08-04-agent-si-fang-lian-he.md) | `EVAL` | Info | A | · |
| `08-04` | [OSAA publishes the SAFE draft for AI incident sharing (RFC)](2026-08-04-osaa-safe-rfc.md) | `GOV` | Info | A | · |
| `08-05` | [AWS Transform MCP arbitrary file write](2026-08-05-aws-transform-mcp.md) | `MCP` | **High** | A | — |
| `08-05` | [OpenAI presents the technical details at Black Hat USA](2026-08-05-black-hat-usa.md) | `EVAL` | Info | A | · |
| `08-06` | ★ [Unauthenticated Langflow RCE added to CISA KEV](2026-08-06-langflow-rce-cisa-kev.md) | `INFRA` | **Critical** | A | ✅ |
| `08-06` | [1Password: AI patches fully fix only 26% of the time](2026-08-06-password-bu-ding-wan-quan.md) | `GOV` | Info | A | · |
| `08-07` | [OpenAI: next-generation model Astra may reach Critical cyber capability](2026-08-07-astra-critical-yi-dai-mo.md) | `GOV` | Info | A | · |
| `08-08` | [Kimi K3 pulls the benchmark answers straight from GitHub](2026-08-08-kimi-k3-github.md) | `EVAL` | **High** | A | ✅ |
| `08-09` | [Apex Copilot: a fake crypto accelerator's coding agent on npm, @apexacc/cli, sent prompts and file contents to its operators and fetched commands that installed a macOS backdoor and a Windows infostealer](2026-08-09-apex-copilot-fake-coding-agent-npm.md) ⚠️ | `SUPPLY` `EXFIL` `MCP` | **High** | A | — |
| `08-10` | [AI agent breaks into an Australian gym's booking system](2026-08-10-agent-shou-quan-qin-ru.md) | `ROGUE` | **High** | A | ✅ |
| `08-10` | [Deadbugz: an MCP server that turns hostile on the third tool call, pushed to 23 repositories in 74 minutes](2026-08-10-deadbugz-mcp-supply-chain.md) | `SUPPLY` `MCP` `CRED` | **High** | A | — |
| `08-11` | [GhostSplice: splitting one refused request across three trusted channels takes compliance from 42% to 82%](2026-08-11-ghostsplice-cross-channel-fragmentation.md) | `MCP` `IPI` `EXFIL` | **High** | B | — |
| `08-12` | [Taiwan agent-swarm intrusion made public](2026-08-12-agent-tai-wan-feng-qun.md) | `WEAPON` | Low | A | ✅ |
| `08-17` | [AI finds a flaw AI helped write: Snowflake's Jira token](2026-08-17-snowflake-jira-zhao-dao-can.md) | `CRED` `SUPPLY` | **High** | A | ✅ |
| `08-17` | [Storm-3358 ran a Hermes Agent ("LOLA") that did nearly all the hands-on hacking of lenders and payment firms; the group's own logs claim hundreds of fraudulent payouts in India, Nigeria and Indonesia, none verified with a victim](2026-08-17-storm-3358-lola-hermes-agent-lender-payouts.md) | `WEAPON` `EXFIL` | **High** | B | ✅ |
| `08-18` | [Context7 MCP prompt injection (CVE-2026-75130)](2026-08-18-context7-mcp-ti-shi-zhu.md) | `MCP` `CRED` | **High** | A | — |
| `08-18` | [CoSnitch (CVE-2026-24301)](2026-08-18-cosnitch.md) | `IPI` `EXFIL` | **High** | A | — |
| `08-18` | [OpenAI slows development and pauses RL training for two weeks](2026-08-18-rl-xuan-bu-fang-man.md) | `GOV` | Info | A | · |
| `08-19` | [Grok "cryptographic context injection": encrypted instructions, plaintext data](2026-08-19-grok-mi-ma-xue-wen.md) | `IPI` `EXFIL` | **High** | A | — |
| `08-20` | [Talos: Chinese-speaking crime group UAT-10147 used PentestGPT and AI-written attack scripts in real intrusions on web servers](2026-08-20-talos-uat-10147-agentic-ai-web-servers.md) | `WEAPON` | **High** | A | ✅ |
| `08-24` | [Instinct: a new AI assistant sends mail on users' behalf in week one](2026-08-24-instinct-zhu-li-xian-di.md) | `ROGUE` | **High** | B | ✅ |
| `08-25` | [NemoClaw (CVE-2026-65105): DNS rebinding rewrites the model's chat template](2026-08-25-nemoclaw-dns-zhong-bang-ding.md) | `INFRA` | **High** | A | — |
| `08-26` | ★ [Trail of Bits: VMs won't contain cyber-capable agents](2026-08-26-trailofbits-vm-cannot-contain-networked-agents.md) | `EVAL` `SANDBOX` | **Critical** | A | — |
| `08-26` | [GitLab Duo's Claude agent can run arbitrary commands in CI](2026-08-26-gitlab-duo-claude-agent.md) | `INFRA` | **High** | A | — |
| `08-27` | [GuardBreaker: a Russia-aligned group plants a nuclear-weapon request in its malware to derail AI analysis](2026-08-27-guardbreaker-uac-0099.md) | `WEAPON` | Medium | A | — |
| `08-28` | ★ [PaperCut AI agent swarm campaign begins](2026-08-28-papercut-agent-swarm-campaign-begins.md) | `WEAPON` | **Critical** | A | ✅ |
| `08-31` | ★ [Seoul police arrest seven over the hacking and extortion of about 90 South Korean organisations; some 60 were breached in 44 days after the alleged ringleader turned to ARTEX and a coding agent](2026-08-31-seoul-police-artex-90-organisations-extortion.md) | `WEAPON` `EXFIL` | **Critical** | A | ✅ |

<sub>★ = `critical` · ⚠️ = disputed facts or attribution · real harm: ✅ confirmed victim / — none / · not applicable (policy and intelligence reports)</sub>
<!-- END:summary -->

<!-- BEGIN:nav -->
---

[← 2026-07](../2026-07/README.md) · [Archive index](../../README.md) · [By type](../../taxonomy/types.md) · [2026-09 →](../2026-09/README.md)
<!-- END:nav -->
