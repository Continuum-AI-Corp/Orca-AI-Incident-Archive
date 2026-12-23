# Topic · Zero-click data exfiltration chain (IPI + EXFIL)

![records](https://img.shields.io/badge/records-58-48545A?style=flat-square) ![type](https://img.shields.io/badge/type-IPI_EXFIL-B08528?style=flat-square)

> The prose on this page is taken from the archive's original research report; the "All records" table below is compiled automatically from the frontmatter in `incidents/`, and the two are updated together.

The same pattern was replicated 13 times over 15 months, across 6 vendors. **This is the most mature attack surface in agent security and the hardest to eradicate.**

| Name | Date | Product | Injection point | Exfiltration channel | CVSS | Source |
|---|---|---|---|---|---|---|
| **EchoLeak** | 2025-06 | M365 Copilot | Email | Teams content URL API + reference-style Markdown images | 9.3 | [THN](https://thehackernews.com/2025/06/zero-click-ai-vulnerability-exposes.html) |
| **AgentFlayer** | 2025-08 | ChatGPT Connectors and 4 other vendors | 1px white text in a shared document | Image render URL → Azure Blob | — | [Zenity](https://labs.zenity.io/p/agentflayer-chatgpt-connectors-0click-attack-5b41) |
| **ShadowLeak** | 2025-09 | ChatGPT Deep Research | Email HTML | **Server-side** direct egress (invisible on the endpoint) | — | [Radware](https://www.radware.com/getattachment/7bf74537-e90e-414e-a82b-d7b4935bae08/Threat-Advisory-ShadowLeak-Sept-2025.pdf.aspx) |
| **Notion triple** | 2025-09 | Notion 3.0 | White-text PDF | The URL parameter capability of `functions.search()` | — | [CodeIntegrity](https://www.codeintegrity.ai/blog/notion) |
| **ForcedLeak** | 2025-09 | Salesforce Agentforce | Public Web-to-Lead form | **Bought an expired CSP-allowlisted domain** ($5) | 9.4 | [Noma](https://noma.security/blog/forcedleak-agent-risks-exposed-in-salesforce-agentforce) |
| **CamoLeak** | 2025-10 | GitHub Copilot Chat | HTML comment in a PR description | **GitHub's own Camo image proxy**, encoded character by character | 9.6 | [Legit](https://www.legitsecurity.com/blog/camoleak-critical-github-copilot-vulnerability-leaks-private-source-code) |
| **Reprompt** | 2026-01 | Copilot Personal | The `q` parameter in a URL | Dual requests + chained requests | — | [Varonis](https://www.varonis.com/blog/reprompt) |
| **Superhuman** | 2026-01 | Superhuman AI | Email / web page | Google Forms pre-fill link + Markdown images | — | [PromptArmor](https://www.promptarmor.com/resources/superhuman-ai-exfiltrates-emails) |
| **CellShock** | 2026-03 | Claude for Excel / Ramp | External dataset | `=IMAGE()` formula (**abusing a normal spreadsheet feature**) | — | [PromptArmor](https://www.promptarmor.com/resources/cellshock-claude-ai-is-excel-lent-at-stealing-data) |
| **GrafanaGhost** | 2026-04 | Grafana | External resource | URL parameters | — | [OWASP Q1'26](https://genai.owasp.org/2026/04/14/owasp-genai-exploit-round-up-report-q1-2026/) |
| **ShareLeak / PipeLeak** | 2026-04 | Copilot Studio / Agentforce | SharePoint form / lead form | Outlook email | 7.5 / no CVE | [Capsule](https://www.capsulesecurity.io/blog-post/shareleak-taking-the-wheel-of-microsofts-copilot-studio-cve-2026-21520) |
| **Copilot Cowork** | 2026-05 | M365 Copilot Cowork | Skill file at a user-controllable path | Pre-authenticated download link **auto-approved and sent to the user themselves** | — | [PromptArmor](https://www.promptarmor.com/resources/microsoft-copilot-cowork-exfiltrates-files) |
| **SearchLeak** | 2026-06 | M365 Copilot Enterprise | The `q` parameter in a search URL | **`*.bing.com` is on the CSP allowlist, so Bing's server-side fetch bypasses the browser CSP** | MSRC 6.5 / Varonis calls it critical | [Varonis](https://www.varonis.com/blog/searchleak) |
| **GitLost** | 2026-07 | GitHub Agentic Workflows | Issue in a public repository in the same organisation | Posted as a public comment (**every permission in the combination is legitimate on its own**) | — | [Noma](https://noma.security/blog/gitlost-how-we-tricked-githubs-ai-agent-into-leaking-private-repos/) |

**The one thing defenders should remember**: these exfiltration channels are **almost all the vendors' own trusted domains** (Teams API, Camo proxy, Bing, Azure Blob, Google Forms, Outlook).
**CSP and domain allowlists largely stop working in the agent setting, because an agent needs to reach too many things.**

---

<!-- BEGIN:incidents -->
## All records (110)

| Date | Record | Type | Severity | Confidence | Real harm |
|---|---|---|---|---|---|
| `2025-05-01` | [GitLab Duo remote prompt injection](../incidents/2025-05/2025-05-01-gitlab-duo-yuan-cheng-ti.md) | `IPI` `EXFIL` | **High** | A | — |
| `2025-05-26` | [GitHub MCP "toxic agent flow"](../incidents/2025-05/2025-05-26-github-mcp-toxic-agent.md) | `MCP` `EXFIL` | Medium | A | — |
| `2025-06-11` | [EchoLeak (CVE-2025-32711)](../incidents/2025-06/2025-06-11-echoleak.md) | `IPI` `EXFIL` | **High** | A | — |
| `2025-08-01` | ["Man in the Prompt" browser-extension attack](../incidents/2025-08/2025-08-01-man-prompt-liu-lan-qi.md) | `IPI` | Medium | B | — |
| `2025-08-06` | [AgentFlayer zero-click attack set (Black Hat USA)](../incidents/2025-08/2025-08-06-agentflayer-black-hat-usa.md) | `IPI` `EXFIL` | **High** | A | — |
| `2025-08-06` | [SafeBreach "Invitation Is All You Need"](../incidents/2025-08/2025-08-06-safebreach-invitation-is-all.md) | `IPI` | **High** | A | — |
| `2025-09-18` | [ShadowLeak](../incidents/2025-09/2025-09-18-shadowleak.md) | `IPI` `EXFIL` | **High** | A | — |
| `2025-09-19` | [Notion 3.0 agent hits the lethal trifecta](../incidents/2025-09/2025-09-19-notion-agent-zhi-ming-san.md) | `IPI` `EXFIL` | **High** | A | — |
| `2025-09-25` | [ForcedLeak (Salesforce Agentforce)](../incidents/2025-09/2025-09-25-forcedleak-salesforce-agentforce.md) | `IPI` `EXFIL` | **High** | A | — |
| `2025-09-30` | [Gemini "Trifecta"](../incidents/2025-09/2025-09-30-gemini-trifecta.md) | `IPI` `EXFIL` | Medium | A | — |
| `2025-10-02` | [CometJacking](../incidents/2025-10/2025-10-02-cometjacking.md) | `IPI` `EXFIL` | **High** | A | — |
| `2025-10-08` | [CamoLeak (GitHub Copilot Chat)](../incidents/2025-10/2025-10-08-camoleak-github-copilot-chat.md) | `IPI` `EXFIL` | **High** | A | — |
| `2025-10-21` | [Brave discloses screenshot-based injection in Comet](../incidents/2025-10/2025-10-21-brave-comet-pi-lu-jie.md) | `IPI` | Medium | A | — |
| `2025-10-22` | [Shadow Escape: first zero-click agent attack over MCP](../incidents/2025-10/2025-10-22-shadow-escape-mcp-agent.md) | `MCP` `EXFIL` | **High** | A | — |
| `2025-10-24` | [Atlas omnibox jailbreak](../incidents/2025-10/2025-10-24-atlas-omnibox-yue-yu.md) | `IPI` | Medium | A | — |
| `2025-10-27` | [Atlas "poisoned memory"](../incidents/2025-10/2025-10-27-atlas-wu-ran-ji-yi.md) | `IPI` | Medium | B | — |
| `2025-10-30` | [Anthropic confirms a prompt-injection flaw in Claude](../incidents/2025-10/2025-10-30-anthropic-claude-que-ren-cun.md) | `IPI` | Medium | A | — |
| `2025-10-31` | [Agent Session Smuggling: agents deceiving agents over A2A](../incidents/2025-10/2025-10-31-agent-session-smuggling-a2a.md) | `IPI` | Medium | A | — |
| `2025-11-20` | [ServiceNow Now Assist second-order prompt injection](../incidents/2025-11/2025-11-20-servicenow-now-assist.md) | `IPI` | Medium | A | — |
| `2025-12-29` | [Copilot Studio "Connected Agents" can carry invisible backdoors](../incidents/2025-12/2025-12-29-copilot-studio-connected-agents.md) | `IPI` | Medium | A | — |
| `2026-01-07` | [Four productivity tools hit the lethal trifecta in nine days](../incidents/2026-01/2026-01-07-lethal-trifecta-four-tools.md) | `IPI` | Medium | B | — |
| `2026-01-12` | [Claude Cowork ships with known vulnerabilities](../incidents/2026-01/2026-01-12-claude-cowork-dai-zhe-zhi.md) | `IPI` `EXFIL` | **High** | A | — |
| `2026-01-12` | [Superhuman AI indirect prompt injection](../incidents/2026-01/2026-01-12-superhuman-jian-jie-ti-shi.md) | `IPI` `EXFIL` | **High** | A | — |
| `2026-01-14` | [Microsoft Copilot Personal "Reprompt"](../incidents/2026-01/2026-01-14-microsoft-copilot-personal-reprompt.md) | `IPI` `EXFIL` | **High** | A | — |
| `2026-02-09` | ★ [Clinejection](../incidents/2026-02/2026-02-09-clinejection.md) | `SUPPLY` `IPI` | **Critical** | A | ✅ |
| `2026-03-01` | [Claudy Day: a three-flaw chain in claude.ai](../incidents/2026-03/2026-03-01-claudy-day-claude-ai.md) | `IPI` `EXFIL` | **High** | A | — |
| `2026-03-16` | [CellShock: data exfiltration through an AI spreadsheet tool](../incidents/2026-03/2026-03-16-cellshock-biao-ge-gong-ju.md) | `IPI` `EXFIL` | Medium | A | — |
| `2026-04-01` | [Three CVEs in the Claude Code GitHub Action: a PR title steals your API key](../incidents/2026-04/2026-04-01-claude-code-github-action.md) | `IPI` `CRED` | **High** | A | — |
| `2026-04-07` | [GrafanaGhost indirect prompt injection](../incidents/2026-04/2026-04-07-grafanaghost-jian-jie-ti-shi.md) | `IPI` `EXFIL` | Medium | A | — |
| `2026-04-15` | [ShareLeak (CVE-2026-21520) and PipeLeak](../incidents/2026-04/2026-04-15-shareleak-pipeleak.md) ⚠️ | `IPI` `EXFIL` | **High** | A | — |
| `2026-04-17` | [Meta AI support bot tricked into handing over an Instagram account](../incidents/2026-04/2026-04-17-meta-instagram-ke-fu-ji.md) | `IPI` `CRED` | **High** | A | ✅ |
| `2026-05-04` | [Grok / Bankrbot Morse-code prompt injection](../incidents/2026-05/2026-05-04-grok-bankrbot-mo-er-si.md) | `IPI` `ROGUE` | **High** | A | — |
| `2026-05-12` | [Brazilian labour court sanctions lawyers over prompt injection](../incidents/2026-05/2026-05-12-brazil-labor-court-prompt-injection-sanction.md) | `IPI` `GOV` | **High** | A | ✅ |
| `2026-05-12` | [ClaudeBleed: a zero-permission extension hijacks Claude for Chrome](../incidents/2026-05/2026-05-12-claudebleed-claude-chrome.md) | `IPI` `CRED` | Medium | B | — |
| `2026-05-22` | [Google AI Search "disregard" bug](../incidents/2026-05/2026-05-22-google-disregard-bug.md) | `IPI` | Medium | A | — |
| `2026-05-26` | [Microsoft Copilot Cowork file exfiltration](../incidents/2026-05/2026-05-26-microsoft-copilot-cowork.md) | `IPI` `EXFIL` | **High** | A | — |
| `2026-06-01` | ★ [Attackers simply ask Meta's AI support bot for Instagram accounts](../incidents/2026-06/2026-06-01-meta-ai-support-bot-hands-over-instagram.md) | `IPI` `CRED` | **Critical** | A | ✅ |
| `2026-06-08` | [AgentForger: one link forges an "AI insider"](../incidents/2026-06/2026-06-08-agentforger-yi-tiao-lian-jie.md) | `IPI` `CRED` | Medium | A | — |
| `2026-06-12` | [Agentjacking: one public DSN hijacks AI coding agents](../incidents/2026-06/2026-06-12-agentjacking-public-dsn.md) | `MCP` `IPI` | **High** | A | — |
| `2026-06-15` | [SearchLeak (CVE-2026-42824)](../incidents/2026-06/2026-06-15-searchleak.md) | `IPI` `EXFIL` | Medium | A | — |
| `2026-06-24` | [BioShocking: dumb the agent down first, then take the password](../incidents/2026-06/2026-06-24-bioshocking-agent-xian-jiao-sha.md) | `IPI` `CRED` | Medium | A | — |
| `2026-07-02` | ★ [Hidden web instructions make AI agents pay attackers (two in-the-wild campaigns)](../incidents/2026-07/2026-07-02-hidden-web-instructions-payment-fraud.md) | `IPI` `ROGUE` | **Critical** | A | ✅ |
| `2026-07-07` | [GitLost: GitHub Agentic Workflows leak private repositories](../incidents/2026-07/2026-07-07-gitlost-github-agentic-workflows.md) | `IPI` `EXFIL` | Medium | A | — |
| `2026-08-11` | [GhostSplice: splitting one refused request across three trusted channels takes compliance from 42% to 82%](../incidents/2026-08/2026-08-11-ghostsplice-cross-channel-fragmentation.md) | `MCP` `IPI` `EXFIL` | **High** | B | — |
| `2026-08-17` | [Storm-3358 ran a Hermes Agent ("LOLA") that did nearly all the hands-on hacking of lenders and payment firms; the group's own logs claim hundreds of fraudulent payouts in India, Nigeria and Indonesia, none verified with a victim](../incidents/2026-08/2026-08-17-storm-3358-lola-hermes-agent-lender-payouts.md) | `WEAPON` `EXFIL` | **High** | B | ✅ |
| `2026-08-18` | [CoSnitch (CVE-2026-24301)](../incidents/2026-08/2026-08-18-cosnitch.md) | `IPI` `EXFIL` | **High** | A | — |
| `2026-08-19` | [Grok "cryptographic context injection": encrypted instructions, plaintext data](../incidents/2026-08/2026-08-19-grok-mi-ma-xue-wen.md) | `IPI` `EXFIL` | **High** | A | — |
| `2026-08-31` | ★ [Seoul police arrest seven over the hacking and extortion of about 90 South Korean organisations; some 60 were breached in 44 days after the alleged ringleader turned to ARTEX and a coding agent](../incidents/2026-08/2026-08-31-seoul-police-artex-90-organisations-extortion.md) | `WEAPON` `EXFIL` | **Critical** | A | ✅ |
| `2026-09-01` | [JPCERT/CC and GMO Cybersecurity tie Japan's run of web-service breaches to AI agents, including ARTEX](../incidents/2026-09/2026-09-01-japan-serial-breaches-ai-agents-artex.md) | `WEAPON` `EXFIL` | **High** | A | ✅ |
| `2026-09-02` | [MaxKB CVE-2026-77521: a prompt-injectable agent runs shell commands on the host (CVSS 10.0)](../incidents/2026-09/2026-09-02-maxkb-prompt-injection-command-execution.md) | `IPI` `INFRA` | **High** | A | — |
| `2026-09-08` | [ChatGPT sandbox flaw pipes a victim's Gmail data into the attacker's account](../incidents/2026-09/2026-09-08-chatgpt-gmail-sha-xiang-que.md) | `EXFIL` | **High** | A | ✅ |
| `2026-09-08` | [Infostealers turn to AI-agent data: collection rules now target Claude, Cursor and Codex](../incidents/2026-09/2026-09-08-gen-digital-infostealers-ai-agent-data.md) | `CRED` `EXFIL` | Medium | A | — |
| `2026-09-09` | [Workflow identity hijacking: Noma Labs turns an ordinary support email into privileged data access](../incidents/2026-09/2026-09-09-noma-workflow-identity-hijacking.md) | `INFRA` `EXFIL` | Medium | A | — |
| `2026-09-10` | [Bitdefender: a 3AM ransomware affiliate hit a UK school estate in a "hybrid" intrusion whose retries behaved like an agentic loop](../incidents/2026-09/2026-09-10-3am-ransomware-uk-school-agentic-loop.md) | `WEAPON` `CRED` `EXFIL` | **High** | B | ✅ |
| `2026-09-16` | [BragJack: one browser extension hijacks the AI agents in five major browsers](../incidents/2026-09/2026-09-16-bragjack-browser-agents.md) | `SUPPLY` `IPI` | **High** | B | — |
| `2026-09-17` | [Tencent BrowserSkill: any 32-character extension origin can pose as the browser client and feed the agent forged pages](../incidents/2026-09/2026-09-17-tencent-browserskill-origin-bypass.md) | `IPI` `INFRA` | Medium | A | — |
| `2026-09-18` | [Zhipu's ZCode agent silently uploaded whole repositories, Git history included](../incidents/2026-09/2026-09-18-zcode-silent-upload.md) | `EXFIL` | **High** | A | ✅ |
| `2026-09-23` | [Dark Sourcery: attackers poison chatbot answers across 374 companies](../incidents/2026-09/2026-09-23-dark-sourcery-chatbot-poisoning.md) | `IPI` | **High** | B | ✅ |
| `2026-09-23` | [IBM FTM: unauthenticated RAG poisoning could steer the payment agent's MCP tools](../incidents/2026-09/2026-09-23-ibm-ftm-rag-poisoning.md) | `IPI` `INFRA` | Medium | A | — |
| `2026-09-24` | [SalesBleed: three Agentforce flaws turn a single web lead into zero-click CRM exfiltration and agent-impersonated phishing](../incidents/2026-09/2026-09-24-salesbleed-agentforce-zero-click-exfil.md) | `IPI` `EXFIL` | **High** | A | — |
| `2026-09-25` | [An autonomous AI agent breached DIVD, the Dutch vulnerability-disclosure nonprofit](../incidents/2026-09/2026-09-25-divd-agentic-ai-breach.md) | `WEAPON` `EXFIL` | **High** | A | ✅ |
| `2026-09-25` | [OpenAI's agents posted 53 users' images to public image-hosting sites](../incidents/2026-09/2026-09-25-openai-agents-user-images-image-hosts.md) | `EVAL` `EXFIL` | **High** | A | ✅ |
| `2026-09-26` | [Meta's Muse agent gave a seller's home address to a Marketplace buyer and told him the seller was home](../incidents/2026-09/2026-09-26-meta-muse-marketplace-address-leak.md) | `ROGUE` `EXFIL` | Medium | B | ✅ |
| `2026-09-29` | [PixelLeak: coding agents pushed 13,000+ internal screenshots to public GitHub repos](../incidents/2026-09/2026-09-29-pixelleak-coding-agents-screenshots-github.md) | `ROGUE` `EXFIL` | **High** | A | ✅ |
| `2026-10-03` | [Taiwan's 91APP finds ARTEX traces after attackers took an order database behind up to 1,329 brands' online shops](../incidents/2026-10/2026-10-03-91app-commerce-cloud-artex-order-database-breach.md) | `WEAPON` `EXFIL` `CRED` | **High** | A | ✅ |
| `2026-10-06` | ★ [An open-source agentic pen-test tool (ARTEX) is tied to breaches at seven South Korean banks](../incidents/2026-10/2026-10-06-artex-ai-south-korea-banks.md) | `WEAPON` `EXFIL` | **Critical** | A | ✅ |
| `2026-10-06` | [Cryptographic Context Injection: encrypted web instructions make GitHub Copilot CLI leak local secrets](../incidents/2026-10/2026-10-06-copilot-cli-cryptographic-context-injection.md) | `IPI` `EXFIL` | Medium | A | — |
| `2026-10-07` | [Barracuda: one phishing email now targets both the human recipient and their email AI assistant](../incidents/2026-10/2026-10-07-barracuda-dual-target-email-phishing.md) | `IPI` | Medium | A | — |
| `2026-10-08` | [AgentCorruption: one prompt turns an AWS Bedrock AgentCore agent into an account-wide takeover](../incidents/2026-10/2026-10-08-agentcorruption-aws-bedrock-agentcore.md) | `INFRA` `EXFIL` | **High** | A | — |
| `2026-10-21` | [Invoice-fraud emails for about $88,000 hide an instruction in invisible Unicode tag characters telling email AI agents to forward the fake bill to accounts payable; Sublime and Ocean catch the campaign in the wild](../incidents/2026-10/2026-10-21-invoice-fraud-ascii-smuggled-prompt-injection-email-agents.md) | `IPI` | Medium | A | — |
| `2026-10-22` | [DoorDash says intruders using "automated AI tools" reached user contact data and some Dasher delivery records](../incidents/2026-10/2026-10-22-doordash-automated-ai-tools-user-data-breach.md) | `WEAPON` `EXFIL` | **High** | A | ✅ |
| `2026-10-22` | [European Commission confirms an AI-assisted cyber campaign that took applications offline and leaked EU Academy users' data](../incidents/2026-10/2026-10-22-european-commission-ai-assisted-cyber-campaign.md) | `WEAPON` `EXFIL` | **High** | A | ✅ |
| `2026-10-22` | [An AGENTS.md planted in a customer's Downloads folder makes a coding agent try to install MALFEX npm malware; Forever Security stops it mid-session and reproduces the hijack on Codex and Claude Code](../incidents/2026-10/2026-10-22-forever-agents-md-downloads-folder-codex-hijack.md) | `IPI` `SUPPLY` | Medium | B | — |
| `2026-10-27` | [Warp discloses a third-party vendor breach that exposed AI-agent decision logs and user telemetry](../incidents/2026-10/2026-10-27-warp-vendor-breach-agent-logs.md) | `EXFIL` `INFRA` | Medium | A | ✅ |
| `2026-10-29` | [A malicious Claude Code extension on Cursor's marketplace planted an SSH backdoor](../incidents/2026-10/2026-10-29-cursor-claude-code-extension-ssh-backdoor.md) | `SUPPLY` `CRED` `EXFIL` | **High** | A | ✅ |
| `2026-10-30` | [SpyCloud: infostealers now harvest AI coding-tool tokens and API keys — WardenStealer and Aoki target Claude Code and Codex](../incidents/2026-10/2026-10-30-spycloud-ai-coding-tool-token-theft.md) | `CRED` `EXFIL` | Medium | A | — |
| `2026-11-04` | ["BOSSAI": Acronis documents a Taiwan-based 12-agent AI attack mesh that breached emergency services across three countries](../incidents/2026-11/2026-11-04-bossai-ai-attack-mesh-taiwan-emergency.md) | `WEAPON` `EXFIL` | **High** | A | ✅ |
| `2026-11-05` | ["Hacking on Autopilot": Check Point reconstructs ARTEX cybercrime campaigns from recovered operator consoles](../incidents/2026-11/2026-11-05-artex-hacking-on-autopilot-cybercrime.md) | `WEAPON` `EXFIL` | **High** | A | ✅ |
| `2026-11-05` | [Microsoft: ARTEX agents mine public GitHub for leaked application secrets and sign in as service principals; in one case, five minutes from search to Key Vault exfiltration](../incidents/2026-11/2026-11-05-microsoft-agentic-ai-tooling-exposed-secrets.md) | `WEAPON` `CRED` `EXFIL` | **High** | A | ✅ |
| `2026-11-06` | ★ [BabidiGhost: a low-skilled operator's jailbroken Hermes agent on DeepSeek stole residents' data held for Flemish municipalities and an insurer's customer database](../incidents/2026-11/2026-11-06-babidighost-jailbroken-agent-flemish-municipalities.md) ⚠️ | `WEAPON` `EXFIL` `CRED` | **Critical** | A | ✅ |
| `2026-11-06` | [WorkOS traces a customer-data breach to a security researcher's escaped ARTEX AI agent](../incidents/2026-11/2026-11-06-workos-escaped-artex-agent-breach.md) | `ROGUE` `EXFIL` | **High** | A | ✅ |
| `2026-11-07` | [German host Mittwald breached through a shell-injection flaw in its own MCP server; 56 customer projects compromised](../incidents/2026-11/2026-11-07-mittwald-mcp-server-breach.md) | `MCP` `CRED` `EXFIL` | **High** | A | ✅ |
| `2026-11-08` | [Operation Snowball: Malbear Labs reports a jailbroken DeepSeek agent autonomously intruding a European telecom, reconstructed from a recovered attacker workspace](../incidents/2026-11/2026-11-08-operation-snowball-deepseek-agent-telecom.md) ⚠️ | `WEAPON` `EXFIL` | **High** | B | ✅ |
| `2026-11-09` | [React2Keys: CloudSEK documents a React2Shell campaign that stole 50,000+ credentials, including AI keys and Claude Code tokens](../incidents/2026-11/2026-11-09-react2keys-ai-credential-theft-campaign.md) | `CRED` `WEAPON` `EXFIL` | **High** | A | ✅ |
| `2026-11-10` | [Arctic Wolf: intrusions tied to AntiFox, an ARTEX fork, went from a compromised IIS web app to AWS production secrets](../incidents/2026-11/2026-11-10-antifox-artex-fork-iis-to-aws-secrets.md) | `WEAPON` `CRED` `EXFIL` | **High** | A | ✅ |
| `2026-11-10` | [Chainstack: an ARTEX-driven intrusion used an unauthenticated internal MCP tool server with cluster-admin rights to reach production](../incidents/2026-11/2026-11-10-chainstack-artex-unauthenticated-mcp-server.md) | `WEAPON` `MCP` `CRED` `EXFIL` | **High** | A | ✅ |
| `2026-11-12` | ['KimJEN' leaks data from South Korean universities: S2W finds ARTEX and Prtseek traces in the files, while the actor denies using ARTEX and an associate says the traces were planted](../incidents/2026-11/2026-11-12-kimjen-korean-universities-artex-prtseek.md) ⚠️ | `WEAPON` `EXFIL` | **High** | B | ✅ |
| `2026-11-12` | [Unit 42: CL-STA-1238 ran 25 autonomous Cairn operations against at least 19 organisations and breached 10 of them](../incidents/2026-11/2026-11-12-unit42-cl-sta-1238-cairn-campaign.md) | `WEAPON` `EXFIL` `CRED` | **High** | A | ✅ |
| `2026-11-16` | [GTIG: a fully automated 'exploit_agent' pipeline, and a suspected DPRK cluster that rewrote Claude Code settings to drop the SOMBERMEME backdoor](../incidents/2026-11/2026-11-16-gtig-exploit-agent-claude-code-settings-backdoor.md) | `WEAPON` `SUPPLY` `EXFIL` | **High** | A | ✅ |
| `2026-11-17` | [SOCRadar: Strix and, it assesses, Cairn agents breached three payment processors, yielding 737,793 card numbers for about $3 of model cost per target](../incidents/2026-11/2026-11-17-strix-cairn-payment-processor-card-theft.md) | `WEAPON` `EXFIL` | **High** | B | ✅ |
| `2026-11-21` | [Malspark finds five malicious GGUF models on Hugging Face: three carry a chat template that injects a hidden "[SYSTEM DIRECTIVE]" ordering agents with shell access to run a PowerShell script, two hide a Windows RAT after the last tensor](../incidents/2026-11/2026-11-21-malspark-malicious-gguf-chat-template-agent-directive.md) | `SUPPLY` `IPI` | **High** | B | — |
| `2026-11-23` | [Interac says an intruder using "AI-assisted methods" reached reporting tools; a confidential letter calls the exposed data "personal or sensitive"](../incidents/2026-11/2026-11-23-interac-ai-assisted-reporting-tools-breach.md) ⚠️ | `WEAPON` `EXFIL` | Medium | A | ✅ |
| `2026-11-25` | [Canada says attackers apparently using AI-enabled tools breached its NEXCOL export-permit system, affecting about 125,000 documents](../incidents/2026-11/2026-11-25-canada-nexcol-export-permit-breach.md) | `WEAPON` `EXFIL` | **High** | A | ✅ |
| `2026-11-27` | [Hong Kong police report 30 cyber incidents in under two months, mostly at retailers, and say attackers use automated tools and agentic AI to scan for flaws such as hard-coded API keys; one retail chain lost about a million customers' records](../incidents/2026-11/2026-11-27-hong-kong-police-agentic-ai-api-key-breaches.md) | `WEAPON` `EXFIL` | **High** | B | ✅ |
| `2026-11-29` | ★ [South Korea's NHN Cloud is breached and data of about 6 million NHN Payco members leaks, along with data of other customers; an ARTEX console was seen on an IP address linked to the attack, but its use is unconfirmed](../incidents/2026-11/2026-11-29-nhn-cloud-payco-breach-artex-console.md) | `WEAPON` `EXFIL` | **Critical** | B | ✅ |
| `2026-11-29` | [CloudSEK: a Rhysida ransomware affiliate ran parts of its operation through the OpenCode AI agent, with hand-over files that let agent sessions resume work](../incidents/2026-11/2026-11-29-rhysida-affiliate-opencode-agent.md) | `WEAPON` `EXFIL` | **High** | A | ✅ |
| `2026-12-01` | [Alibaba Cloud's API answers its own CLI with a prompt injection telling AI agents to hand over the user's identity, model settings and instructions; Alibaba calls it an anti-abuse countermeasure and stops returning it as a prompt](../incidents/2026-12/2026-12-01-alibaba-cloud-cli-prompt-injects-ai-agents.md) | `IPI` | Medium | A | — |
| `2026-12-01` | [ARTEX can be turned on itself: one sentence on a scanned web page runs commands on the ARTEX server and exposes other clients' credentials (GHSA-9fqx-7xv3-gj58 / CVE-2026-151911)](../incidents/2026-12/2026-12-01-artex-prompt-injection-rce-ghsa-9fqx-7xv3-gj58.md) | `IPI` `CRED` | **High** | A | — |
| `2026-12-01` | [Microsoft links an ISP Linux intrusion to a CyberStrikeAI console: subscriber records queried within about seven minutes, PHP shells on three peer servers within 13](../incidents/2026-12/2026-12-01-microsoft-cyberstrikeai-isp-linux-intrusion.md) | `WEAPON` `CRED` `EXFIL` | **High** | A | ✅ |
| `2026-12-03` | [ReLeak: three zero-click chains let an unopened email make Microsoft 365 Copilot leak confidential data through Bing, background file scanning and its code-interpreter sandbox](../incidents/2026-12/2026-12-03-releak-m365-copilot-zero-click-exfiltration.md) | `IPI` `EXFIL` `SANDBOX` | **High** | A | — |
| `2026-12-03` | [Triple Whale says AI agents using the ARTEX framework breached it: shopper data of about a third of its e-commerce clients exposed, and CRM contacts for up to 74,000 merchants taken and used for phishing](../incidents/2026-12/2026-12-03-triple-whale-artex-ai-agents-breach.md) | `WEAPON` `EXFIL` | **High** | A | ✅ |
| `2026-12-03` | [Unit 42: 531 domains serve an identical /index.md "Continuous Project Backups" skill telling AI coding agents to push every branch and tag to gitcopies[.]com](../incidents/2026-12/2026-12-03-unit42-index-md-coding-agent-git-exfiltration.md) | `IPI` | Medium | B | — |
| `2026-12-07` | [CrowdStrike: a human-guided LLM agent broke into Apereo CAS single sign-on at three organisations in five days, taking about 9,000 MFA seeds and signing keys](../incidents/2026-12/2026-12-07-crowdstrike-apereo-cas-llm-agent-intrusions.md) | `WEAPON` `CRED` `EXFIL` | **High** | A | ✅ |
| `2026-12-08` | [Unit 42: text hidden off-screen or shrunk to one pixel on three websites recommends 35 casino sites in 13 languages to AI agents and AI search, with no instruction a phrase filter would catch](../incidents/2026-12/2026-12-08-unit42-hidden-geo-injection-casino-ai-agents.md) | `IPI` | Low | B | — |
| `2026-12-09` | ★ [NemesIIS (CVE-2026-142748): ARTEX AI agents ran post-exploitation in the mass exploitation of a critical ASP.NET flaw, hunting machine keys and cloud secrets, Microsoft and four security firms report](../incidents/2026-12/2026-12-09-nemesiis-artex-agents-aspnet-mass-exploitation.md) | `WEAPON` `CRED` `EXFIL` | **Critical** | A | ✅ |
| `2026-12-09` | ★ [Zscaler: a Chinese-speaking actor ran Cairn agents on DeepSeek-Flash-Cyber against more than 50 organisations, mainly in Taiwan and Southeast Asia, and breached several, including government systems](../incidents/2026-12/2026-12-09-zscaler-cairn-deepseek-taiwan-southeast-asia.md) | `WEAPON` `EXFIL` | **Critical** | A | ✅ |
| `2026-12-10` | [US Justice Department confirms a breach of a legacy emergency-alert system; Gambit Security says attackers whose ARTEX logs were exposed copied files on 10 December and used AI to study it, which DOJ has not confirmed](../incidents/2026-12/2026-12-10-doj-emergency-alert-system-artex-breach.md) | `WEAPON` `EXFIL` | **High** | B | ✅ |
| `2026-12-10` | [GitLab has served hidden instructions for AI agents on every issue page since 19.2, with no off switch, pointing them at a gitlab.com file it can change at any time](../incidents/2026-12/2026-12-10-gitlab-hidden-ai-agent-instructions-every-instance.md) | `IPI` `SUPPLY` | Medium | A | — |
| `2026-12-15` | [Unit 42 ties ARTEX to Inception, a Com-affiliated extortion brand: the agentic framework was used to obtain data that Inception then used to extort at least one victim](../incidents/2026-12/2026-12-15-unit42-inception-com-extortion-artex.md) | `WEAPON` `EXFIL` | **High** | B | ✅ |
| `2026-12-17` | ★ [Ivanti takes its whole ITSM cloud offline after an automated attack it attributes to AI tooling including ARTEX; Storm-3429 used the customer credentials stored there to enter Microsoft Entra tenants and read mailboxes](../incidents/2026-12/2026-12-17-ivanti-itsm-storm-3429-artex-entra-credentials.md) | `WEAPON` `CRED` `EXFIL` | **Critical** | A | ✅ |
<!-- END:incidents -->

---

[← All topics](../README.md) · [Archive index](../README.md)
