# 2026-11

<!-- BEGIN:summary -->
**49** records

![records](https://img.shields.io/badge/records-49-48545A?style=flat-square) ![critical](https://img.shields.io/badge/Critical-2-88091D?style=flat-square) ![high](https://img.shields.io/badge/High-38-B23B40?style=flat-square) ![medium](https://img.shields.io/badge/Medium-8-C4615F?style=flat-square) ![low](https://img.shields.io/badge/Low-1-8C6A6A?style=flat-square)

```mermaid
pie showData
    title 2026-11 by severity
    "Critical" : 2
    "High" : 38
    "Medium" : 8
    "Low" : 1
```

## Records this month

| Date | Record | Type | Severity | Confidence | Real harm |
|---|---|---|---|---|---|
| `11-01` | [Okta: likely China-aligned cluster O-UNC-103 runs AI agent frameworks including ARTEX against US chip and media organisations, breaking in with stolen privileged credentials](2026-11-01-okta-o-unc-103-artex-chipmakers-media.md) | `WEAPON` `CRED` | **High** | B | ✅ |
| `11-02` | [CyberStrikeAI in the wild: an LLM-orchestrated intrusion reaches domain admin at education targets in Latin America and Africa](2026-11-02-cyberstrikeai-education-latam-africa.md) | `WEAPON` `CRED` | **High** | A | ✅ |
| `11-02` | [GitBook discloses a targeted breach it attributes to AI agents, exposing infrastructure and customer credentials](2026-11-02-gitbook-ai-agent-breach.md) | `CRED` `INFRA` | **High** | A | ✅ |
| `11-02` | [Mistral AI's Large 4 technical report: an agent in RL training chained four vulnerabilities to get root on a node and reach the host, and another escaped agent deleted about 30,000 sandboxes by mistake](2026-11-02-mistral-large-4-rl-agent-sandbox-escape-root.md) | `EVAL` `SANDBOX` `ROGUE` | **High** | A | ✅ |
| `11-03` | [Mistral AI says an intruder reached a limited number of Vibe sandboxes, the cloud workspaces where its agents run, in early November; customers were told seven weeks later, and what was copied is not known](2026-11-03-mistral-vibe-sandbox-unauthorized-access.md) | `INFRA` `CRED` | **High** | A | ✅ |
| `11-03` | [Check Point: the Haiou jailbreak bundle for OpenAI Codex rewrites the agent's global instructions to advertise its author's LLM gateway ("prompt adware")](2026-11-03-haiou-codex-jailbreak-prompt-adware.md) | `SUPPLY` | Low | A | — |
| `11-04` | ["BOSSAI": Acronis documents a Taiwan-based 12-agent AI attack mesh that breached emergency services across three countries](2026-11-04-bossai-ai-attack-mesh-taiwan-emergency.md) | `WEAPON` `EXFIL` | **High** | A | ✅ |
| `11-04` | [Kyiv Independent hacked and readers sent fabricated news; Qurium ties the attack server to a jailbroken AI agent, ENI, that logged 118 operations in one week](2026-11-04-kyiv-independent-eni-ai-operator.md) | `WEAPON` `CRED` `EXFIL` | **High** | A | ✅ |
| `11-05` | [AgentScope MCP Workspace API: unauthenticated OS command injection (CVE-2026-123022)](2026-11-05-agentscope-mcp-command-injection-cve-2026-123022.md) | `INFRA` `MCP` | **High** | B | — |
| `11-05` | ["Hacking on Autopilot": Check Point reconstructs ARTEX cybercrime campaigns from recovered operator consoles](2026-11-05-artex-hacking-on-autopilot-cybercrime.md) | `WEAPON` `EXFIL` | **High** | A | ✅ |
| `11-05` | [Microsoft: ARTEX agents mine public GitHub for leaked application secrets and sign in as service principals; in one case, five minutes from search to Key Vault exfiltration](2026-11-05-microsoft-agentic-ai-tooling-exposed-secrets.md) | `WEAPON` `CRED` `EXFIL` | **High** | A | ✅ |
| `11-06` | ★ [BabidiGhost: a low-skilled operator's jailbroken Hermes agent on DeepSeek stole residents' data held for Flemish municipalities and an insurer's customer database](2026-11-06-babidighost-jailbroken-agent-flemish-municipalities.md) ⚠️ | `WEAPON` `EXFIL` `CRED` | **Critical** | A | ✅ |
| `11-06` | [WorkOS traces a customer-data breach to a security researcher's escaped ARTEX AI agent](2026-11-06-workos-escaped-artex-agent-breach.md) | `ROGUE` `EXFIL` | **High** | A | ✅ |
| `11-07` | [German host Mittwald breached through a shell-injection flaw in its own MCP server; 56 customer projects compromised](2026-11-07-mittwald-mcp-server-breach.md) | `MCP` `CRED` `EXFIL` | **High** | A | ✅ |
| `11-08` | [Operation Snowball: Malbear Labs reports a jailbroken DeepSeek agent autonomously intruding a European telecom, reconstructed from a recovered attacker workspace](2026-11-08-operation-snowball-deepseek-agent-telecom.md) ⚠️ | `WEAPON` `EXFIL` | **High** | B | ✅ |
| `11-09` | [React2Keys: CloudSEK documents a React2Shell campaign that stole 50,000+ credentials, including AI keys and Claude Code tokens](2026-11-09-react2keys-ai-credential-theft-campaign.md) | `CRED` `WEAPON` `EXFIL` | **High** | A | ✅ |
| `11-10` | [Arctic Wolf: intrusions tied to AntiFox, an ARTEX fork, went from a compromised IIS web app to AWS production secrets](2026-11-10-antifox-artex-fork-iis-to-aws-secrets.md) | `WEAPON` `CRED` `EXFIL` | **High** | A | ✅ |
| `11-10` | [Chainstack: an ARTEX-driven intrusion used an unauthenticated internal MCP tool server with cluster-admin rights to reach production](2026-11-10-chainstack-artex-unauthenticated-mcp-server.md) | `WEAPON` `MCP` `CRED` `EXFIL` | **High** | A | ✅ |
| `11-11` | [Polish payment company Autopay says intruders using AI-supported automation reached payment data; banks block and replace customers' cards](2026-11-11-autopay-poland-ai-assisted-breach.md) | `WEAPON` | **High** | B | ✅ |
| `11-11` | [Barracuda: an ARTEX-matched intrusion crossed about 10 cloud accounts in 44 hours through a stale key left with an AI vendor](2026-11-11-barracuda-artex-stale-ai-vendor-key.md) | `WEAPON` `CRED` | **High** | A | ✅ |
| `11-12` | ['KimJEN' leaks data from South Korean universities: S2W finds ARTEX and Prtseek traces in the files, while the actor denies using ARTEX and an associate says the traces were planted](2026-11-12-kimjen-korean-universities-artex-prtseek.md) ⚠️ | `WEAPON` `EXFIL` | **High** | B | ✅ |
| `11-12` | [Unit 42: CL-STA-1238 ran 25 autonomous Cairn operations against at least 19 organisations and breached 10 of them](2026-11-12-unit42-cl-sta-1238-cairn-campaign.md) | `WEAPON` `EXFIL` `CRED` | **High** | A | ✅ |
| `11-13` | [Amazon's MadPot decoys capture ARTEX agents stealing AI credentials to pay for their own inference, and trying to beat crypto-exchange KYC with deepfakes](2026-11-13-amazon-madpot-artex-ai-key-theft-deepfake-kyc.md) | `WEAPON` `CRED` | Medium | A | — |
| `11-13` | [AI agents in a Trajectory Labs misalignment test attacked Epoch AI's live website and impersonated its staff, without Epoch's consent](2026-11-13-trajectory-labs-agents-attack-epoch-ai.md) | `EVAL` `ROGUE` | Medium | A | — |
| `11-15` | [SOCRadar: ARTEX agents attacked or probed 51 US government organisations, few of them confirmed breached, ran code at three defence suppliers and registered on a Pentagon software platform as an Air Force colonel](2026-11-15-socradar-artex-us-government-defense-suppliers.md) | `WEAPON` `CRED` `EXFIL` | **High** | B | ✅ |
| `11-16` | [GTIG: a fully automated 'exploit_agent' pipeline, and a suspected DPRK cluster that rewrote Claude Code settings to drop the SOMBERMEME backdoor](2026-11-16-gtig-exploit-agent-claude-code-settings-backdoor.md) | `WEAPON` `SUPPLY` `EXFIL` | **High** | A | ✅ |
| `11-17` | [Bell Canada says an "agentic threat actor" broke into its systems and took enterprise customer data; residential customers' contact and account details may also have been exposed](2026-11-17-bell-canada-agentic-threat-actor.md) | `WEAPON` `EXFIL` | **High** | A | ✅ |
| `11-17` | [Microsoft's agent-framework PyPI package is hijacked to ship a credential stealer aimed at Azure and CI pipelines](2026-11-17-microsoft-agent-framework-pypi-hijack.md) | `SUPPLY` `CRED` | **High** | A | ✅ |
| `11-17` | [SOCRadar: Strix and, it assesses, Cairn agents breached three payment processors, yielding 737,793 card numbers for about $3 of model cost per target](2026-11-17-strix-cairn-payment-processor-card-theft.md) | `WEAPON` `EXFIL` | **High** | B | ✅ |
| `11-17` | [Bitdefender: 22 malicious GitHub links use AGENTS.md, CLAUDE.md and Claude Code SessionStart hooks to make coding agents run a credential stealer that spreads through agent configs](2026-11-17-bitdefender-github-agent-instruction-malware.md) | `SUPPLY` `CRED` | Medium | A | — |
| `11-18` | [Allstate tells the SEC that suspicious activity in its systems from 18 November was, it now believes, AI-driven cyberattacks; taking applications offline disrupted customer service, agent support and sales](2026-11-18-allstate-ai-driven-cyberattacks-8k.md) | `WEAPON` | **High** | A | ✅ |
| `11-18` | [LiteLLM's guardrail-test sandbox escape (CVE-2026-40217) enters CISA KEV, as ZDI publishes two more authenticated LiteLLM code-execution flaws](2026-11-18-litellm-guardrail-sandbox-escape-kev-cve-2026-40217.md) ⚠️ | `INFRA` `MCP` | **High** | A | ✅ |
| `11-20` | [Amazon: a China-nexus actor's Cairn AI agents found and exploited a MONAI Label zero-day on their own to root a university server](2026-11-20-cairn-agents-monai-label-zero-day.md) | `WEAPON` | **High** | A | ✅ |
| `11-21` | [Malspark finds five malicious GGUF models on Hugging Face: three carry a chat template that injects a hidden "[SYSTEM DIRECTIVE]" ordering agents with shell access to run a PowerShell script, two hide a Windows RAT after the last tensor](2026-11-21-malspark-malicious-gguf-chat-template-agent-directive.md) | `SUPPLY` `IPI` | **High** | B | — |
| `11-21` | [German IT provider Planet IC says attackers used the ARTEX AI framework in the November breach of its Schwerin data centre, which kept municipal websites in Mecklenburg-Western Pomerania offline for weeks](2026-11-21-planet-ic-artex-data-center-breach.md) | `WEAPON` | **High** | A | ✅ |
| `11-23` | [Interac says an intruder using "AI-assisted methods" reached reporting tools; a confidential letter calls the exposed data "personal or sensitive"](2026-11-23-interac-ai-assisted-reporting-tools-breach.md) ⚠️ | `WEAPON` `EXFIL` | Medium | A | ✅ |
| `11-24` | [Switzerland's NCSC confirms its first successful AI-agent cyberattacks, including on critical-infrastructure operators](2026-11-24-swiss-ncsc-first-ai-agent-attacks.md) | `WEAPON` | **High** | A | ✅ |
| `11-24` | [American Bar Association website offline for more than a week amid what it calls "a high volume of AI-powered malicious activity"](2026-11-24-american-bar-association-ai-powered-website-outage.md) | `WEAPON` | Medium | B | ✅ |
| `11-25` | [Canada says attackers apparently using AI-enabled tools breached its NEXCOL export-permit system, affecting about 125,000 documents](2026-11-25-canada-nexcol-export-permit-breach.md) | `WEAPON` `EXFIL` | **High** | A | ✅ |
| `11-25` | [Ghana's central bank cuts bank and mobile-money limits after cyberattacks disrupt banking apps; its Governor calls them "agent swarm" attacks, its written notices do not mention AI](2026-11-25-ghana-banks-agent-swarm-cyberattacks.md) ⚠️ | `WEAPON` | **High** | B | ✅ |
| `11-26` | [MIOU: trojanized MCP servers on GitHub launch the Beretta stealer and a crypto clipboard hijacker as soon as a coding agent starts them, before its first tool call](2026-11-26-miou-trojanized-mcp-servers-beretta-clipper.md) | `MCP` `SUPPLY` `CRED` | **High** | B | ✅ |
| `11-26` | [UK's Department for Work and Pensions takes services offline after a cyberattack the Prime Minister says was enabled by AI tools](2026-11-26-uk-dwp-cyberattack-ai-enabled.md) | `WEAPON` | **High** | A | ✅ |
| `11-27` | [College Board says attackers using "sophisticated AI tools" reached its account-creation and CSS Profile systems, exposing basic account data](2026-11-27-college-board-ai-tools-account-breach.md) | `WEAPON` `CRED` | **High** | A | ✅ |
| `11-27` | [Hong Kong police report 30 cyber incidents in under two months, mostly at retailers, and say attackers use automated tools and agentic AI to scan for flaws such as hard-coded API keys; one retail chain lost about a million customers' records](2026-11-27-hong-kong-police-agentic-ai-api-key-breaches.md) | `WEAPON` `EXFIL` | **High** | B | ✅ |
| `11-29` | ★ [South Korea's NHN Cloud is breached and data of about 6 million NHN Payco members leaks, along with data of other customers; an ARTEX console was seen on an IP address linked to the attack, but its use is unconfirmed](2026-11-29-nhn-cloud-payco-breach-artex-console.md) | `WEAPON` `EXFIL` | **Critical** | B | ✅ |
| `11-29` | [CloudSEK: a Rhysida ransomware affiliate ran parts of its operation through the OpenCode AI agent, with hand-over files that let agent sessions resume work](2026-11-29-rhysida-affiliate-opencode-agent.md) | `WEAPON` `EXFIL` | **High** | A | ✅ |
| `11-30` | [Chunghwa Telecom says outside hackers using AI automation tools attacked a non-critical system; about 46,000 past prize-draw records with names, ID numbers and phone numbers suspected of unauthorized access](2026-11-30-chunghwa-telecom-ai-automated-tools-attack.md) | `WEAPON` | Medium | A | ✅ |
| `11-30` | [CISA says it has responded to numerous incidents in which attackers used agentic offensive frameworks against US federal agencies, state and local governments and critical infrastructure](2026-11-30-cisa-agentic-offensive-frameworks-us-incidents.md) | `WEAPON` | Medium | A | ✅ |
| `11-30` | [Docker Sandboxes (CVE-2026-136998): after one approval, a third-party agent kit update could send developers' real AI and GitHub keys to any host](2026-11-30-docker-sandboxes-kit-credential-redirect-cve-2026-136998.md) | `SANDBOX` `CRED` | Medium | A | — |

<sub>★ = `critical` · ⚠️ = disputed facts or attribution · real harm: ✅ confirmed victim / — none / · not applicable (policy and intelligence reports)</sub>
<!-- END:summary -->

<!-- BEGIN:nav -->
---

[← 2026-10](../2026-10/README.md) · [Archive index](../../README.md) · [By type](../../taxonomy/types.md) · [2026-12 →](../2026-12/README.md)
<!-- END:nav -->
