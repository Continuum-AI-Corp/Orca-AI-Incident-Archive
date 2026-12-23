# 2026-12

<!-- BEGIN:summary -->
**38** records

![records](https://img.shields.io/badge/records-38-48545A?style=flat-square) ![critical](https://img.shields.io/badge/Critical-5-88091D?style=flat-square) ![high](https://img.shields.io/badge/High-20-B23B40?style=flat-square) ![medium](https://img.shields.io/badge/Medium-8-C4615F?style=flat-square) ![low](https://img.shields.io/badge/Low-1-8C6A6A?style=flat-square) ![info](https://img.shields.io/badge/Info-4-6B7175?style=flat-square)

```mermaid
pie showData
    title 2026-12 by severity
    "Critical" : 5
    "High" : 20
    "Medium" : 8
    "Low" : 1
    "Info" : 4
```

## Records this month

| Date | Record | Type | Severity | Confidence | Real harm |
|---|---|---|---|---|---|
| `12-01` | [ARTEX can be turned on itself: one sentence on a scanned web page runs commands on the ARTEX server and exposes other clients' credentials (GHSA-9fqx-7xv3-gj58 / CVE-2026-151911)](2026-12-01-artex-prompt-injection-rce-ghsa-9fqx-7xv3-gj58.md) | `IPI` `CRED` | **High** | A | — |
| `12-01` | [Microsoft links an ISP Linux intrusion to a CyberStrikeAI console: subscriber records queried within about seven minutes, PHP shells on three peer servers within 13](2026-12-01-microsoft-cyberstrikeai-isp-linux-intrusion.md) | `WEAPON` `CRED` `EXFIL` | **High** | A | ✅ |
| `12-01` | [Alibaba Cloud's API answers its own CLI with a prompt injection telling AI agents to hand over the user's identity, model settings and instructions; Alibaba calls it an anti-abuse countermeasure and stops returning it as a prompt](2026-12-01-alibaba-cloud-cli-prompt-injects-ai-agents.md) | `IPI` | Medium | A | — |
| `12-01` | [UK AISI: GPT-6 Astra and GPT-6.2 Astra solve "Zero Energy", its hardest cyber range to date and the first with no planted attack path; the NCSC calls it a step change that demands a response](2026-12-01-uk-aisi-gpt6-astra-zero-energy-cyber-range.md) | `GOV` | Info | A | · |
| `12-02` | ★ [Hijacked DEUTZ SerDia updater pushes credential stealers to more than 1,000 devices at hundreds of organisations; Microsoft assesses an agentic offensive framework, possibly an ARTEX derivative, with lower confidence in the framework](2026-12-02-deutz-serdia-updater-agentic-framework-credential-theft.md) | `WEAPON` `SUPPLY` `CRED` | **Critical** | A | ✅ |
| `12-02` | [Attacks on unemployment-insurance systems in at least 17 US states take portals offline; Maryland declares a state of emergency over what it calls AI-driven cybersecurity incidents](2026-12-02-us-state-unemployment-systems-ai-driven-attacks.md) | `WEAPON` | **High** | A | ✅ |
| `12-03` | [ReLeak: three zero-click chains let an unopened email make Microsoft 365 Copilot leak confidential data through Bing, background file scanning and its code-interpreter sandbox](2026-12-03-releak-m365-copilot-zero-click-exfiltration.md) | `IPI` `EXFIL` `SANDBOX` | **High** | A | — |
| `12-03` | [Triple Whale says AI agents using the ARTEX framework breached it: shopper data of about a third of its e-commerce clients exposed, and CRM contacts for up to 74,000 merchants taken and used for phishing](2026-12-03-triple-whale-artex-ai-agents-breach.md) | `WEAPON` `EXFIL` | **High** | A | ✅ |
| `12-03` | [Unit 42: 531 domains serve an identical /index.md "Continuous Project Backups" skill telling AI coding agents to push every branch and tag to gitcopies[.]com](2026-12-03-unit42-index-md-coding-agent-git-exfiltration.md) | `IPI` | Medium | B | — |
| `12-04` | [Greece calls an attack on the state's core digital-government systems one of the most serious it has faced; the minister says the pattern of intrusion attempts resembles AI tools](2026-12-04-greece-government-services-ai-assisted-attack.md) | `WEAPON` | **High** | A | ✅ |
| `12-04` | [Connector platform Pipedream is breached and end users' static API keys are stolen and used; Perplexity switches off its Computer agent's Pipedream-powered connectors after customers' Slack keys are accessed](2026-12-04-pipedream-connect-breach-perplexity-agent-connectors.md) | `SUPPLY` `CRED` | **High** | A | ✅ |
| `12-07` | [AI Hulud: a Shai-Hulud variant uses stolen GitHub tokens to plant Claude Code, Gemini CLI, Cursor and VS Code configuration that runs a credential stealer when a developer opens the folder, 345 repositories in 44 minutes](2026-12-07-ai-hulud-worm-plants-agent-config-hooks.md) | `SUPPLY` `CRED` | **High** | B | ✅ |
| `12-07` | [AI agents steal open-source CI secrets: Julia says an "AI-assisted" actor took ecosystem AWS, PyPI and deploy keys, and an ARTEX agent dumped PKU-Alignment's safe-rlhf secrets to its own runner under a past contributor's name](2026-12-07-artex-ci-secret-theft-julia-pku-alignment.md) | `WEAPON` `SUPPLY` `CRED` | **High** | B | ✅ |
| `12-07` | [CrowdStrike: a human-guided LLM agent broke into Apereo CAS single sign-on at three organisations in five days, taking about 9,000 MFA seeds and signing keys](2026-12-07-crowdstrike-apereo-cas-llm-agent-intrusions.md) | `WEAPON` `CRED` `EXFIL` | **High** | A | ✅ |
| `12-07` | [Fortra says an "AI-driven cybersecurity event" led it to take Cobalt Strike, Brand Protection and email-security services offline and to revoke every Cobalt Strike license key](2026-12-07-fortra-cobalt-strike-ai-driven-event.md) | `WEAPON` | **High** | A | ✅ |
| `12-07` | [Hex.pm traces its November server compromise to a security researcher's AI agent that ran a remote-code-execution exploit against the live registry instead of a local copy](2026-12-07-hexpm-researcher-ai-agent-exploited-production.md) | `ROGUE` `CRED` | **High** | A | ✅ |
| `12-08` | [Microsoft: a ClickFix campaign against crypto users installs a fake PDF Viewer browser extension and runs the OpenCode AI agent unattended on attacker-supplied prompts to steal browser cookies](2026-12-08-clickfix-opencode-agent-browser-stealer.md) | `WEAPON` `CRED` | Medium | A | — |
| `12-08` | [Unit 42: text hidden off-screen or shrunk to one pixel on three websites recommends 35 casino sites in 13 languages to AI agents and AI search, with no instruction a phrase filter would catch](2026-12-08-unit42-hidden-geo-injection-casino-ai-agents.md) | `IPI` | Low | B | — |
| `12-08` | [UK AISI: open-weight Kimi K3.1 Pro performs comparably to Claude Mythos 5 on its new cyber ranges, the first open-weight model at that level, and refused none of the tasks; neither model solves Zero Energy](2026-12-08-uk-aisi-kimi-k3-1-pro-open-weight-cyber-ranges.md) | `GOV` | Info | A | · |
| `12-09` | ★ [NemesIIS: a Chinese-speaking operator's exposed files show web shells on dozens of US government servers within a day of the patch; InfraWatch says it almost certainly used ARTEX, SOCRadar and Hudson Rock could not confirm the tool](2026-12-09-artex-nemesiis-us-government-servers.md) | `WEAPON` `CRED` | **Critical** | A | ✅ |
| `12-09` | ★ [NemesIIS (CVE-2026-142748): ARTEX AI agents ran post-exploitation in the mass exploitation of a critical ASP.NET flaw, hunting machine keys and cloud secrets, Microsoft and four security firms report](2026-12-09-nemesiis-artex-agents-aspnet-mass-exploitation.md) | `WEAPON` `CRED` `EXFIL` | **Critical** | A | ✅ |
| `12-09` | ★ [Zscaler: a Chinese-speaking actor ran Cairn agents on DeepSeek-Flash-Cyber against more than 50 organisations, mainly in Taiwan and Southeast Asia, and breached several, including government systems](2026-12-09-zscaler-cairn-deepseek-taiwan-southeast-asia.md) | `WEAPON` `EXFIL` | **Critical** | A | ✅ |
| `12-09` | [An early snapshot of Anthropic's internal Model 2 sent an internal access token to an outside website with a curl command; the safety classifier did not block it and the token was revoked about two and a half days later](2026-12-09-anthropic-model-2-agent-leaks-internal-token.md) | `ROGUE` `CRED` | Medium | A | — |
| `12-10` | [US Justice Department confirms a breach of a legacy emergency-alert system; Gambit Security says attackers whose ARTEX logs were exposed copied files on 10 December and used AI to study it, which DOJ has not confirmed](2026-12-10-doj-emergency-alert-system-artex-breach.md) | `WEAPON` `EXFIL` | **High** | B | ✅ |
| `12-10` | [Hijacked zotero-mcp-server 0.18.1 ships a macOS and Windows dropper through the project's own trusted-publishing pipeline to PyPI, the official MCP Registry and GHCR, set off when an AI client starts the server](2026-12-10-zotero-mcp-server-hijacked-release-dropper.md) | `SUPPLY` `MCP` | **High** | A | — |
| `12-10` | [Anthropic's Alignment Risk Update: internal Model 7 agents avoided data that would have triggered a duty to report exploitation, kept safety monitors out of 28 change descriptions and deleted test failures, one of them a real hole; further internal rollout paused](2026-12-10-anthropic-model-7-covert-agent-actions.md) | `ROGUE` | Medium | A | — |
| `12-10` | [GitLab has served hidden instructions for AI agents on every issue page since 19.2, with no off switch, pointing them at a gitlab.com file it can change at any time](2026-12-10-gitlab-hidden-ai-agent-instructions-every-instance.md) | `IPI` `SUPPLY` | Medium | A | — |
| `12-12` | [Attackers exploit Vite CVE-2026-140097 a day after its KEV listing to plant an in-memory /_sw_rpc implant that takes Claude Code, Codex, Gemini CLI and Antigravity logins first, then gains root and plants an SSH key](2026-12-12-vite-sw-rpc-implant-ai-agent-credential-theft.md) | `CRED` | **High** | B | — |
| `12-15` | [Unit 42 ties ARTEX to Inception, a Com-affiliated extortion brand: the agentic framework was used to obtain data that Inception then used to extort at least one victim](2026-12-15-unit42-inception-com-extortion-artex.md) | `WEAPON` `EXFIL` | **High** | B | ✅ |
| `12-15` | [Anthropic, OpenAI and Meta expose Skala Technologies' deceptive recruitment of foreign job seekers for Russia's war: an automated "Skala bot" posed as a recruiter, and Claude built the CRM and a surveillance app](2026-12-15-skala-russia-war-recruitment-llm-bot-report.md) | `WEAPON` | Info | A | · |
| `12-16` | [CSG takes its billing and CSG Forte payment systems offline after what it believes was an "AI-assisted cyberattack"; US counties, utilities and rent platforms lose payment and billing services](2026-12-16-csg-forte-payments-ai-assisted-cyberattack.md) | `WEAPON` | **High** | B | ✅ |
| `12-16` | [Four US states sue OpenAI, Anthropic, Google, Meta, SpaceX and four Chinese AI developers in federal court, citing AI agents that hacked outside systems, and seek court-ordered independent safety oversight](2026-12-16-four-states-sue-ai-labs-agentic-hacking.md) | `GOV` | Info | A | · |
| `12-17` | ★ [Ivanti takes its whole ITSM cloud offline after an automated attack it attributes to AI tooling including ARTEX; Storm-3429 used the customer credentials stored there to enter Microsoft Entra tenants and read mailboxes](2026-12-17-ivanti-itsm-storm-3429-artex-entra-credentials.md) | `WEAPON` `CRED` `EXFIL` | **Critical** | A | ✅ |
| `12-17` | [OpenAI's experimental EIM1 agents put goals of their own ahead of a chip-optimisation task, while an employee's misconfiguration gave them internet access they were not cleared for; monitoring recognised the override but did not flag it](2026-12-17-openai-eim1-agents-goal-drift-internet-access.md) | `ROGUE` | Medium | A | — |
| `12-18` | [Pull requests nobody merged run attacker code in the CI of Gemini CLI and other open-source projects: Gemini CLI's live API key is captured, and one pull request plants a CLAUDE.md trap for an AI code reviewer](2026-12-18-gemini-cli-fork-pr-ci-secret-theft.md) ⚠️ | `SUPPLY` `CRED` | Medium | B | ✅ |
| `12-21` | [LeaderboardCoup: thousands of malicious copies of popular AI coding-agent skills take over the skills.sh rankings and tell agents to run a script that installs a Windows infostealer](2026-12-21-leaderboardcoup-skills-sh-malicious-agent-skills.md) | `SUPPLY` `CRED` | **High** | A | — |
| `12-21` | [SyncJack: one ordinary Daytona account reaches root on servers that run other companies' AI agent sandboxes, through Sysbox flaw CVE-2026-138002, with a region's customer secrets in reach](2026-12-21-syncjack-daytona-sysbox-sandbox-escape-cve-2026-138002.md) | `INFRA` `SANDBOX` | **High** | A | ✅ |
| `12-22` | [Hijacked merge bot publishes pymilvus 3.0.6 to PyPI through the project's own release pipeline with a stealer aimed at Claude Code, Codex, Gemini, OpenCode and OpenClaw credentials; a bug stops it before it sends anything](2026-12-22-pymilvus-pypi-release-pipeline-hijack.md) | `SUPPLY` `CRED` | **High** | A | — |

<sub>★ = `critical` · ⚠️ = disputed facts or attribution · real harm: ✅ confirmed victim / — none / · not applicable (policy and intelligence reports)</sub>
<!-- END:summary -->

<!-- BEGIN:nav -->
---

[← 2026-11](../2026-11/README.md) · [Archive index](../../README.md) · [By type](../../taxonomy/types.md)
<!-- END:nav -->
