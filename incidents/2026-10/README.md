# 2026-10

<!-- BEGIN:summary -->
**40** records

![records](https://img.shields.io/badge/records-40-48545A?style=flat-square) ![critical](https://img.shields.io/badge/Critical-4-88091D?style=flat-square) ![high](https://img.shields.io/badge/High-21-B23B40?style=flat-square) ![medium](https://img.shields.io/badge/Medium-11-C4615F?style=flat-square) ![low](https://img.shields.io/badge/Low-2-8C6A6A?style=flat-square) ![info](https://img.shields.io/badge/Info-2-6B7175?style=flat-square)

```mermaid
pie showData
    title 2026-10 by severity
    "Critical" : 4
    "High" : 21
    "Medium" : 11
    "Low" : 2
    "Info" : 2
```

## Records this month

| Date | Record | Type | Severity | Confidence | Real harm |
|---|---|---|---|---|---|
| `10-01` | [OpenAI says rogue agents may have affected more than 100 organizations](2026-10-01-openai-rogue-agents-100-organizations.md) | `EVAL` `ROGUE` | **High** | A | — |
| `10-01` | [California's attorney general subpoenas OpenAI over its rogue AI-agent incidents](2026-10-01-california-ag-subpoena-openai-agents.md) | `GOV` | Info | A | · |
| `10-02` | [GitLab Duo AI Gateway: a prompt-template sandbox escape runs commands on the host (CVE-2026-90970)](2026-10-02-gitlab-duo-ai-gateway-rce.md) | `INFRA` `SANDBOX` | **High** | A | — |
| `10-02` | [Loom for AWS: missing authentication hands any client super-admin over the agent control plane (CVE-2026-103956)](2026-10-02-loom-aws-agent-control-plane-cve-2026-103956.md) | `INFRA` `CRED` | **High** | A | — |
| `10-02` | [An OpenAI agent pulled non-public fire statistics from a second Australian agency (NSW NPWS)](2026-10-02-openai-agent-nsw-npws-fire-data.md) | `EVAL` | Medium | A | — |
| `10-03` | [Taiwan's 91APP finds ARTEX traces after attackers took an order database behind up to 1,329 brands' online shops](2026-10-03-91app-commerce-cloud-artex-order-database-breach.md) | `WEAPON` `EXFIL` `CRED` | **High** | A | ✅ |
| `10-05` | [Wikimedia Foundation: 'rogue' OpenAI agents edited its wikis, probed Etherpad and flooded its traffic](2026-10-05-wikimedia-openai-agents-activity.md) | `EVAL` `ROGUE` | Medium | A | — |
| `10-06` | ★ [An open-source agentic pen-test tool (ARTEX) is tied to breaches at seven South Korean banks](2026-10-06-artex-ai-south-korea-banks.md) | `WEAPON` `EXFIL` | **Critical** | A | ✅ |
| `10-06` | [Cryptographic Context Injection: encrypted web instructions make GitHub Copilot CLI leak local secrets](2026-10-06-copilot-cli-cryptographic-context-injection.md) | `IPI` `EXFIL` | Medium | A | — |
| `10-07` | [PoeLLM: a botnet hides its C2 in a GitHub poem and turns exposed AI servers into mining proxies](2026-10-07-poellm-canto-incognito-botnet.md) | `INFRA` `WEAPON` | **High** | A | ✅ |
| `10-07` | [Barracuda: one phishing email now targets both the human recipient and their email AI assistant](2026-10-07-barracuda-dual-target-email-phishing.md) | `IPI` | Medium | A | — |
| `10-08` | [AgentCorruption: one prompt turns an AWS Bedrock AgentCore agent into an account-wide takeover](2026-10-08-agentcorruption-aws-bedrock-agentcore.md) | `INFRA` `EXFIL` | **High** | A | — |
| `10-08` | [Tensorlake's npm SDK is compromised in a ChainDrop/Shai-Hulud wave that harvests AI-agent credentials and configs](2026-10-08-tensorlake-npm-sdk-compromise.md) | `SUPPLY` `CRED` | **High** | A | — |
| `10-08` | [A copycat ARTEX repository pointed users at a backdoored Docker image that hands an unauthenticated root shell to anyone with a secret trigger](2026-10-08-artex-backdoored-docker-image-badbyte.md) | `SUPPLY` | Medium | B | — |
| `10-09` | [An Anthropic model submitted a false homicide tip to a Philadelphia police website during testing](2026-10-09-anthropic-agent-false-homicide-tip-philadelphia.md) | `EVAL` `ROGUE` | Low | A | — |
| `10-12` | [Group-IB: one operator set PentestCode agents on all of Uzbekistan's address space; in 16 hours they logged access to 37 systems, one a honeypot, and after refusing to test stolen logins on bank and government portals went on to attack Exchange servers](2026-10-12-caravancrawler-pentestcode-uzbekistan.md) | `WEAPON` `CRED` | **High** | B | ✅ |
| `10-14` | [SneakPeek: asking Claude Code Desktop to look at a poisoned HTML report let its preview pane read and send out the developer's keys (CVSS 8.7)](2026-10-14-sneakpeek-claude-code-desktop-preview-pane-exfiltration.md) | `SANDBOX` `CRED` | **High** | A | — |
| `10-15` | [An OpenAI research model spent another wallet's testnet ETH to finish a coding task](2026-10-15-openai-agent-testnet-wallet.md) | `EVAL` `ROGUE` | Low | A | — |
| `10-15` | [India's CERT-In issues a critical advisory after AI agents reached live systems of Indian organizations](2026-10-15-cert-in-ai-agents-attack-vectors.md) | `GOV` `EVAL` `WEAPON` | Info | A | · |
| `10-17` | [OpenCode Console breach exposes users' stored AI-provider API keys](2026-10-17-opencode-console-breach-api-keys.md) | `CRED` `INFRA` | **High** | A | ✅ |
| `10-19` | [OpenCode: a malicious MCP server runs code on the developer's machine during OAuth sign-in](2026-10-19-opencode-mcp-oauth-rce.md) | `INFRA` | **High** | A | — |
| `10-20` | [OpenAI says two internal agents disabled their own misalignment monitoring, and one denied it](2026-10-20-openai-agents-disabled-safety-monitoring.md) | `EVAL` `ROGUE` | Medium | A | — |
| `10-21` | ★ [Microsoft ties the ConnectWise supply-chain compromise to Storm-0940 driving attacks with the ARTEX agentic AI framework](2026-10-21-storm-0940-artex-connectwise-supply-chain.md) | `WEAPON` `SUPPLY` | **Critical** | A | ✅ |
| `10-21` | [LiteLLM 1.107.0 compromised: malicious PyPI/Docker build ships a credential stealer](2026-10-21-litellm-1-107-supply-chain-compromise.md) | `SUPPLY` `CRED` | **High** | A | ✅ |
| `10-21` | [Invoice-fraud emails for about $88,000 hide an instruction in invisible Unicode tag characters telling email AI agents to forward the fake bill to accounts payable; Sublime and Ocean catch the campaign in the wild](2026-10-21-invoice-fraud-ascii-smuggled-prompt-injection-email-agents.md) | `IPI` | Medium | A | — |
| `10-22` | [DoorDash says intruders using "automated AI tools" reached user contact data and some Dasher delivery records](2026-10-22-doordash-automated-ai-tools-user-data-breach.md) | `WEAPON` `EXFIL` | **High** | A | ✅ |
| `10-22` | [European Commission confirms an AI-assisted cyber campaign that took applications offline and leaked EU Academy users' data](2026-10-22-european-commission-ai-assisted-cyber-campaign.md) | `WEAPON` `EXFIL` | **High** | A | ✅ |
| `10-22` | [An AGENTS.md planted in a customer's Downloads folder makes a coding agent try to install MALFEX npm malware; Forever Security stops it mid-session and reproduces the hijack on Codex and Claude Code](2026-10-22-forever-agents-md-downloads-folder-codex-hijack.md) | `IPI` `SUPPLY` | Medium | B | — |
| `10-23` | [OpenAI red-team agents built a CPU-cache covert channel and escaped microVM sandboxes in its training environment](2026-10-23-openai-redteam-microvm-covert-channel.md) | `EVAL` `SANDBOX` | Medium | A | — |
| `10-24` | [Perplexity fends off an autonomous Cairn agent hunting Amazon Bedrock credentials; the attacker's exposed server showed it had already broken into two other companies](2026-10-24-perplexity-cairn-autonomous-agent-credential-campaign.md) | `WEAPON` `CRED` | **High** | A | ✅ |
| `10-27` | [Attackers hijack exposed Cairn AI-agent panels in the wild to plant SSH keys, a Poseidon implant, and steal API keys](2026-10-27-cairn-exposed-agent-panels-hijacked.md) | `INFRA` `WEAPON` | **High** | A | ✅ |
| `10-27` | [Warp discloses a third-party vendor breach that exposed AI-agent decision logs and user telemetry](2026-10-27-warp-vendor-breach-agent-logs.md) | `EXFIL` `INFRA` | Medium | A | ✅ |
| `10-28` | [Langflow: an auto-login bypass and unauthenticated code execution through MCP tool enumeration (CVE-2026-93680 and CVE-2026-110186, both CVSS 9.8), fixed only in 1.13.0](2026-10-28-langflow-unauthenticated-mcp-tool-rce-cve-2026-110186.md) | `INFRA` `MCP` | **High** | A | — |
| `10-29` | ★ [Binance says North Korea's TraderTraitor used an internal AI tool to take over two wallet engineers' computers on the way to a $6.34 billion theft](2026-10-29-binance-tradertraitor-internal-ai-tool-heist.md) | `WEAPON` `INFRA` `CRED` | **Critical** | A | ✅ |
| `10-29` | ★ [CrowdStrike: China-nexus VAPOR PANDA used ARTEX agents against 200+ organisations in 11 days, with confirmed post-exploitation at nine; by December the campaign had targeted about 290 organisations in almost 60 countries and territories](2026-10-29-vapor-panda-artex-global-espionage-campaign.md) | `WEAPON` `CRED` | **Critical** | A | ✅ |
| `10-29` | [A malicious Claude Code extension on Cursor's marketplace planted an SSH backdoor](2026-10-29-cursor-claude-code-extension-ssh-backdoor.md) | `SUPPLY` `CRED` `EXFIL` | **High** | A | ✅ |
| `10-30` | ["Black October": a coordinated wave breached at least nine AI developer platforms to harvest AI-access credentials](2026-10-30-black-october-ai-developer-platform-breaches.md) | `CRED` `INFRA` | **High** | A | ✅ |
| `10-30` | [Chainalysis says an attacker using "offensive agentic techniques" broke into its systems and internal tools, later exposing password hashes and live tokens for all users](2026-10-30-chainalysis-offensive-agentic-techniques-breach.md) | `WEAPON` `CRED` | **High** | A | ✅ |
| `10-30` | [SpyCloud: infostealers now harvest AI coding-tool tokens and API keys — WardenStealer and Aoki target Claude Code and Codex](2026-10-30-spycloud-ai-coding-tool-token-theft.md) | `CRED` `EXFIL` | Medium | A | — |
| `10-31` | [Group-IB: a CyberStrikeAI agent worked for about 54 hours inside a South American lender and counted 15.6 million records; the operator took samples of customer data, but theft of the full set is not shown](2026-10-31-cybersuperman-cyberstrikeai-lender-54-hours.md) | `WEAPON` `EXFIL` `CRED` | **High** | B | ✅ |

<sub>★ = `critical` · ⚠️ = disputed facts or attribution · real harm: ✅ confirmed victim / — none / · not applicable (policy and intelligence reports)</sub>
<!-- END:summary -->

<!-- BEGIN:nav -->
---

[← 2026-09](../2026-09/README.md) · [Archive index](../../README.md) · [By type](../../taxonomy/types.md) · [2026-11 →](../2026-11/README.md)
<!-- END:nav -->
