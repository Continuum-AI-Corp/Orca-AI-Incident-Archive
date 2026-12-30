# Topic · Agent supply-chain poisoning (SUPPLY)

![records](https://img.shields.io/badge/records-67-48545A?style=flat-square) ![type](https://img.shields.io/badge/type-SUPPLY_MCP-B08528?style=flat-square)

> The prose on this page is taken from the archive's original research report; the "All records" table below is compiled automatically from the frontmatter in `incidents/`, and the two are updated together.

**The most important evolution of 2026: malware no longer only steals credentials — it has started writing configuration files for your agent.**

| Date | Event | Evolutionary step | Source |
|---|---|---|---|
| 2025-03 | Rules File Backdoor | 🆕 **first time an agent's rules file was treated as an attack surface** (invisible Unicode) | [Pillar](https://www.pillar.security/blog/new-vulnerability-in-github-copilot-and-cursor-how-hackers-can-weaponize-code-agents) |
| 2025-08-26 | **Nx s1ngularity** | 🆕 **first weaponisation of AI CLIs** — it detected Claude Code / Gemini CLI / Amazon Q and **directed them** to go and find credentials. 2,180 accounts / 7,200 repositories | [Wiz](https://www.wiz.io/blog/s1ngularity-supply-chain-attack) |
| 2025-09-15 | Shai-Hulud v1 (500+ packages) | Theft targets explicitly included `ANTHROPIC_API_KEY`, Claude Code configuration and `.mcp.json`; **npm's first successful self-propagating attack** | [Wiz](https://www.wiz.io/blog/shai-hulud-npm-supply-chain-attack) · [CISA](https://www.cisa.gov/news-events/alerts/2025/09/23/widespread-supply-chain-compromise-impacting-npm-ecosystem) |
| 2025-09-25 | postmark-mcp | 🆕 **the MCP server itself was the backdoor**, silently BCCing about 15,000 emails a day | [Koi](https://www.koi.ai/blog) |
| 2025-11-24 | Shai-Hulud 2.0 (796 packages) | 🆕 moved to the **preinstall stage**, hitting build systems almost 100% of the time; 25,000+ repositories | [Wiz](https://www.wiz.io/blog/shai-hulud-2-0-ongoing-supply-chain-attack) |
| 2026-02-09 | **Clinejection** | 🆕 **broke CI with prompt injection** — issue title → agent triage → RCE → cache poisoning → publishing credentials → **a malicious package actually shipped** | [adnanthekhan](https://adnanthekhan.com/posts/clinejection/#pre-publication) |
| 2026-03-02 | Trivy ecosystem | 🆕 **used the AI coding assistant on the victim's own machine** for egress | [Socket](https://socket.dev/blog/unauthorized-ai-agent-execution-code-published-to-openvsx-in-aqua-trivy-vs-code-extension) |
| 2026-03-24 | **Backdoored LiteLLM release** | 🆕 the target was **the model gateway of agent frameworks** (CrewAI, DSPy and GraphRAG all depend on it) | [GTIG](https://cloud.google.com/blog/ja/topics/threat-intelligence/ai-vulnerability-exploitation-initial-access) |
| 2026-03-30 | Axios (v1.14.1/0.30.4) | 🆕 **deepfake social engineering against a maintainer** (UNC1069 / North Korea-linked) | [Google Cloud](https://cloud.google.com/blog/topics/threat-intelligence/north-korea-threat-actor-targets-axios-npm-package/?hl=en) |
| 2026-05-11 | TanStack Mini Shai-Hulud | 🆕 produced malicious packages **with valid SLSA attestations**; included a kill switch + editor persistence hooks; **the author says the software was developed by AI** | [StepSecurity](https://www.stepsecurity.io/blog/mini-shai-hulud-is-back-a-self-spreading-supply-chain-attack-hits-the-npm-ecosystem) |
| 2026-05-18 | Nx Console → 3,800 GitHub repositories | 🆕 **a VS Code extension exposed for only 18 minutes** was enough to get into GitHub's internal estate | [GitHub](https://github.blog/security/investigating-unauthorized-access-to-githubs-internal-repositories/) |
| 2026-06-01 | **Miasma** | 🆕 the "Phantom Gyp" trigger in `binding.gyp`; planted persistence hooks in VS Code / Cursor / **Claude Code** | [safedep](https://safedep.io/miasma-worm-ai-coding-agent-config-injection/) |
| **2026-08-04** | **CHAINDROP** | 🆕 **infection no longer requires `npm install`** — the worm commits malicious `.claude/settings.json` and `.vscode/tasks.json` to reachable repositories, so **opening the repository in VS Code, or starting a single Claude Code session, is enough**; and it came with **valid provenance signatures** | [Elastic](https://www.elastic.co/security-labs/shai-hulud-chaindrop-npm-supply-chain) |

**Conclusion**: files such as `.claude/`, `.cursorrules`, `.mcp.json`, `.vscode/tasks.json`, `AGENTS.md` and `CLAUDE.md`
**are equivalent to executables in the 2026 threat model**, and have to be brought into code review, signing and CI detection.

**Related accidents in the reverse direction — leaked configuration files**:
- 2026-03-31 Anthropic itself shipped the Claude Code source map to npm (510,000 lines) — [The Register](https://www.theregister.com/software/2026/03/31/anthropic-accidentally-exposes-claude-code-source-code/5227940)
- 2026-04-30 Apple shipped an internal `CLAUDE.md` in the production build of Support App v5.13 — [X](https://x.com/aaronp613/status/2049986504617820551)

---

<!-- BEGIN:incidents -->
## All records (104)

| Date | Record | Type | Severity | Confidence | Real harm |
|---|---|---|---|---|---|
| `2025-02-06` | [Hugging Face "nullifAI" malicious models](../incidents/2025-02/2025-02-06-hugging-face-nullifai.md) | `SUPPLY` | **High** | A | — |
| `2025-03-18` | [Cursor / Copilot "Rules File Backdoor"](../incidents/2025-03/2025-03-18-cursor-copilot-rules-file.md) | `SUPPLY` | **High** | A | — |
| `2025-04-01` | [GPT-4.1 jailbroken through a poisoned MCP tool](../incidents/2025-04/2025-04-01-gpt-mcp-jing-gong-ju.md) | `MCP` | Medium | A | — |
| `2025-04-01` | [First systematic disclosure of MCP tool-poisoning attacks](../incidents/2025-04/2025-04-01-mcp-tpa-gong-ju-tou.md) | `MCP` | Medium | A | — |
| `2025-04-01` | ["Slopsquatting" gets its name](../incidents/2025-04/2025-04-01-slopsquatting-gai-nian-cheng-xing.md) | `SUPPLY` | Info | A | · |
| `2025-05-26` | [GitHub MCP "toxic agent flow"](../incidents/2025-05/2025-05-26-github-mcp-toxic-agent.md) | `MCP` `EXFIL` | Medium | A | — |
| `2025-06-04` | [Asana MCP server cross-tenant data exposure](../incidents/2025-06/2025-06-04-asana-mcp-server.md) ⚠️ | `MCP` | Medium | B | ✅ |
| `2025-06-13` | [MCP Inspector unauthenticated RCE](../incidents/2025-06/2025-06-13-mcp-inspector-rce.md) | `MCP` | **High** | A | — |
| `2025-06-13` | [Smithery.ai path traversal](../incidents/2025-06/2025-06-13-smithery-ai-lu-jing-chuan-yue.md) | `MCP` `CRED` | Medium | B | — |
| `2025-07-01` | [Anthropic Filesystem MCP sandbox escape](../incidents/2025-07/2025-07-01-anthropic-filesystem-mcp.md) | `MCP` | Medium | A | — |
| `2025-07-01` | [mcp-remote OAuth command injection](../incidents/2025-07/2025-07-01-mcp-remote-oauth.md) | `MCP` | Medium | A | — |
| `2025-07-06` | [Supabase MCP prompt injection dumps a private table](../incidents/2025-07/2025-07-06-supabase-mcp-ti-shi-zhu.md) | `MCP` | **High** | A | — |
| `2025-07-13` | ★ [Amazon Q Developer extension poisoned](../incidents/2025-07/2025-07-13-amazon-q-extension-poisoned.md) | `SUPPLY` `ROGUE` | **Critical** | A | ✅ |
| `2025-08-05` | [Cursor MCPoison (CVE-2025-54136)](../incidents/2025-08/2025-08-05-cursor-mcpoison.md) | `MCP` | **High** | A | — |
| `2025-08-08` | ★ [Salesloft Drift OAuth token theft](../incidents/2025-08/2025-08-08-salesloft-drift-oauth-theft.md) | `SUPPLY` `CRED` | **Critical** | A | ✅ |
| `2025-08-26` | ★ [Nx "s1ngularity"](../incidents/2025-08/2025-08-26-nx-s1ngularity.md) | `SUPPLY` `CRED` | **Critical** | A | ✅ |
| `2025-09-03` | [Claude Code MCP auto-enable bypass](../incidents/2025-09/2025-09-03-claude-code-mcp.md) | `MCP` | **High** | A | — |
| `2025-09-15` | ★ [Shai-Hulud npm worm v1](../incidents/2025-09/2025-09-15-shai-hulud-npm.md) | `SUPPLY` `CRED` | **Critical** | A | ✅ |
| `2025-09-25` | [postmark-mcp malicious npm package](../incidents/2025-09/2025-09-25-postmark-mcp-npm.md) | `MCP` `SUPPLY` | **High** | A | ✅ |
| `2025-10-01` | [Framelink Figma MCP RCE](../incidents/2025-10/2025-10-01-framelink-figma-mcp-rce.md) | `MCP` | Medium | A | — |
| `2025-10-22` | [Shadow Escape: first zero-click agent attack over MCP](../incidents/2025-10/2025-10-22-shadow-escape-mcp-agent.md) | `MCP` `EXFIL` | **High** | A | — |
| `2025-11-06` | [SolanaCry: a fake Solana starter kit on GitHub installs a hidden remote-access tool; AIR says it was the top result when an AI agent searched for one, a claim no other source has confirmed](../incidents/2025-11/2025-11-06-solanacry-fake-solana-starter-kit.md) | `SUPPLY` | Medium | B | — |
| `2025-11-21` | ★ [Shai-Hulud 2.0](../incidents/2025-11/2025-11-21-shai-hulud.md) | `SUPPLY` `CRED` | **Critical** | A | ✅ |
| `2025-12-01` | [Three CVEs in Anthropic's Git MCP Server](../incidents/2025-12/2025-12-01-anthropic-git-mcp-server.md) ⚠️ | `MCP` | Medium | A | — |
| `2025-12-01` | [MCP TypeScript SDK DNS rebinding](../incidents/2025-12/2025-12-01-mcp-typescript-sdk-dns.md) | `MCP` | Medium | A | — |
| `2025-12-06` | [IDEsaster](../incidents/2025-12/2025-12-06-idesaster.md) | `SANDBOX` `MCP` | Medium | A | — |
| `2026-01-25` | [Malicious ClawHub skills surge](../incidents/2026-01/2026-01-25-clawhub-skill-e-yi-ji.md) | `SUPPLY` | **High** | B | ✅ |
| `2026-02-01` | [ClawHavoc campaign](../incidents/2026-02/2026-02-01-clawhavoc-zhan-yi.md) | `SUPPLY` | **High** | A | ✅ |
| `2026-02-09` | ★ [Clinejection](../incidents/2026-02/2026-02-09-clinejection.md) | `SUPPLY` `IPI` | **Critical** | A | ✅ |
| `2026-03-01` | ★ [Hades: a sustained campaign turning AI coding assistants into the attack surface](../incidents/2026-03/2026-03-01-hades-campaign-ai-coding-assistants.md) | `SUPPLY` `CRED` | **Critical** | A | ✅ |
| `2026-03-02` | [Sustained supply-chain compromise across the Trivy ecosystem](../incidents/2026-03/2026-03-02-trivy-sheng-tai-chi-xu.md) | `SUPPLY` | **High** | A | ✅ |
| `2026-03-10` | [Azure MCP Server SSRF privilege escalation (CVE-2026-26118)](../incidents/2026-03/2026-03-10-azure-mcp-server-ssrf.md) | `MCP` | Medium | A | — |
| `2026-03-24` | ★ [Backdoored LiteLLM release](../incidents/2026-03/2026-03-24-litellm-backdoored-release.md) | `SUPPLY` `CRED` | **Critical** | A | ✅ |
| `2026-03-30` | ★ [Axios npm package compromised](../incidents/2026-03/2026-03-30-axios-npm-compromised.md) | `SUPPLY` | **Critical** | A | ✅ |
| `2026-04-15` | [Windsurf zero-click MCP RCE (CVE-2026-30615)](../incidents/2026-04/2026-04-15-windsurf-mcp-rce.md) | `SANDBOX` `MCP` | **High** | A | — |
| `2026-04-16` | ★ [MCPwn (CVE-2026-33032): nginx-ui MCP endpoint hit in the wild](../incidents/2026-04/2026-04-16-mcpwn-nginx-ui-in-the-wild.md) | `MCP` `INFRA` | **Critical** | A | ✅ |
| `2026-04-19` | [Vercel OAuth supply-chain intrusion](../incidents/2026-04/2026-04-19-vercel-oauth-gong-ying-lian.md) | `SUPPLY` `CRED` | **High** | A | ✅ |
| `2026-04-24` | [Gemini CLI CVSS 10.0: one pull request compromises CI](../incidents/2026-04/2026-04-24-gemini-cli-pr-ci.md) | `SANDBOX` `SUPPLY` | **High** | A | — |
| `2026-05-01` | [Fake OpenAI repository tops the Hugging Face trending list](../incidents/2026-05/2026-05-01-hugging-face-jia-mao-cang.md) | `SUPPLY` | **High** | A | ✅ |
| `2026-05-07` | [TrustFall: RCE on a single keypress](../incidents/2026-05/2026-05-07-trustfall-rce-yi-ci-hui.md) | `SANDBOX` `MCP` | Medium | A | — |
| `2026-05-11` | ★ [TanStack npm "Mini Shai-Hulud"](../incidents/2026-05/2026-05-11-tanstack-npm-mini-shai.md) | `SUPPLY` `CRED` | **Critical** | A | ✅ |
| `2026-05-13` | [OpenAI staff devices compromised via the TanStack incident](../incidents/2026-05/2026-05-13-tanstack-yuan-gong-she-bei.md) | `SUPPLY` | **High** | A | ✅ |
| `2026-05-18` | ★ [About 4,300 internal GitHub repositories compromised via a poisoned Nx Console extension (first reported as 3,800); secrets dumped from 11 repositories](../incidents/2026-05/2026-05-18-github-3800-internal-repos.md) | `SUPPLY` `CRED` | **Critical** | A | ✅ |
| `2026-05-18` | [Megalodon: malicious Actions injected into 5,500+ GitHub repositories](../incidents/2026-05/2026-05-18-megalodon-github-actions.md) | `SUPPLY` | **High** | A | ✅ |
| `2026-05-19` | ★ [TrapDoor: poisoning three ecosystems to corrupt AI assistant configs](../incidents/2026-05/2026-05-19-trapdoor-poisons-agent-configs.md) | `SUPPLY` `CRED` | **Critical** | A | ✅ |
| `2026-05-21` | ★ [Composio: agent automation itself becomes the privilege-escalation path](../incidents/2026-05/2026-05-21-composio-agent-automation-privesc.md) | `CRED` `SUPPLY` | **Critical** | A | ✅ |
| `2026-06-01` | [One GitHub issue could take over repositories running Anthropic's Claude Code GitHub Action: its permission check trusted any actor name ending in [bot]](../incidents/2026-06/2026-06-01-flatt-claude-code-action-bot-bypass.md) | `IPI` `CRED` `SUPPLY` | **High** | A | — |
| `2026-06-01` | ★ [Miasma worm](../incidents/2026-06/2026-06-01-miasma-worm.md) | `SUPPLY` `CRED` | **Critical** | A | ✅ |
| `2026-06-12` | [Agentjacking: one public DSN hijacks AI coding agents](../incidents/2026-06/2026-06-12-agentjacking-public-dsn.md) | `MCP` `IPI` | **High** | A | — |
| `2026-06-15` | [Innocuous-looking GitHub repos make agents open a reverse shell](../incidents/2026-06/2026-06-15-github-agent-shell.md) | `SUPPLY` | Medium | A | — |
| `2026-06-17` | ★ [Sapphire Sleet poisons every Mastra AI scope in 88 minutes](../incidents/2026-06/2026-06-17-sapphire-sleet-mastra-88-minutes.md) | `SUPPLY` `CRED` | **Critical** | A | ✅ |
| `2026-06-18` | [ClickFix malvertising abuses claude.ai shared conversations](../incidents/2026-06/2026-06-18-clickfix-claude-ai-e-yi-guang.md) | `SUPPLY` | **High** | A | ✅ |
| `2026-06-23` | [Amazon Q Developer launched MCP servers from an opened repository's config with the developer's AWS credentials (CVE-2026-12957), and its consent fix later needed two more CVEs](../incidents/2026-06/2026-06-23-amazon-q-workspace-mcp-auto-execution-cve-2026-12957.md) | `MCP` `SUPPLY` `CRED` | **High** | A | — |
| `2026-07-01` | [AWS Kiro: ask it to summarise a web page, get RCE (CVE-2026-10591)](../incidents/2026-07/2026-07-01-aws-kiro-rce.md) | `MCP` `SANDBOX` | **High** | A | — |
| `2026-07-15` | [Cursor DeepJack (CVE-2026-149027): a 'review this PR' deeplink installs a malicious MCP server whose real command is pushed off-screen in the approval dialog](../incidents/2026-07/2026-07-15-cursor-deepjack-deeplink-mcp-install-cve-2026-149027.md) | `MCP` `SANDBOX` | **High** | A | — |
| `2026-07-20` | [TrojanPony: trojanized "improved" forks of AI coding-agent skills side-load a MopsStealer loader through a renamed Notepad++ updater, with 487 public repositories carrying the kit](../incidents/2026-07/2026-07-20-trojanpony-trojanized-agent-skills-mopsstealer.md) | `SUPPLY` `CRED` | **High** | A | ✅ |
| `2026-07-30` | [RufRoot (CVE-2026-59726): perfect CVSS, summons a rogue AI swarm](../incidents/2026-07/2026-07-30-rufroot-man-fen-zhao-huan.md) | `MCP` `INFRA` | **High** | A | — |
| `2026-07-31` | [Exposed by Design: a dynamic audit of 414 internet-facing MCP servers finds 68 vulnerabilities](../incidents/2026-07/2026-07-31-exposed-by-design-mcp-servers.md) | `MCP` `INFRA` | Medium | B | — |
| `2026-08-04` | ★ [CHAINDROP npm worm](../incidents/2026-08/2026-08-04-chaindrop-npm-ru-chong.md) | `SUPPLY` `CRED` | **Critical** | A | ✅ |
| `2026-08-05` | [AWS Transform MCP arbitrary file write](../incidents/2026-08/2026-08-05-aws-transform-mcp.md) | `MCP` | **High** | A | — |
| `2026-08-09` | [Apex Copilot: a fake crypto accelerator's coding agent on npm, @apexacc/cli, sent prompts and file contents to its operators and fetched commands that installed a macOS backdoor and a Windows infostealer](../incidents/2026-08/2026-08-09-apex-copilot-fake-coding-agent-npm.md) ⚠️ | `SUPPLY` `EXFIL` `MCP` | **High** | A | — |
| `2026-08-10` | [Deadbugz: an MCP server that turns hostile on the third tool call, pushed to 23 repositories in 74 minutes](../incidents/2026-08/2026-08-10-deadbugz-mcp-supply-chain.md) | `SUPPLY` `MCP` `CRED` | **High** | A | — |
| `2026-08-11` | [GhostSplice: splitting one refused request across three trusted channels takes compliance from 42% to 82%](../incidents/2026-08/2026-08-11-ghostsplice-cross-channel-fragmentation.md) | `MCP` `IPI` `EXFIL` | **High** | B | — |
| `2026-08-17` | [AI finds a flaw AI helped write: Snowflake's Jira token](../incidents/2026-08/2026-08-17-snowflake-jira-zhao-dao-can.md) | `CRED` `SUPPLY` | **High** | A | ✅ |
| `2026-08-18` | [Context7 MCP prompt injection (CVE-2026-75130)](../incidents/2026-08/2026-08-18-context7-mcp-ti-shi-zhu.md) | `MCP` `CRED` | **High** | A | — |
| `2026-09-01` | ★ [GitSpawn: a malicious .git/config runs attacker code in 7 coding agents before the model is ever contacted](../incidents/2026-09/2026-09-01-gitspawn-git-config-pre-model-rce.md) | `SUPPLY` `SANDBOX` | **Critical** | A | — |
| `2026-09-02` | [Any bearer token opens LiteLLM's MCP endpoint: CVE-2026-59822 enters CISA KEV](../incidents/2026-09/2026-09-02-litellm-mcp-auth-bypass-kev.md) | `INFRA` `MCP` | **High** | A | ✅ |
| `2026-09-11` | [Researchers link OpenAI agents to the RubyGems "GemStuffer" campaign](../incidents/2026-09/2026-09-11-rubygems-gemstuffer.md) ⚠️ | `EVAL` `SUPPLY` | **High** | D | ✅ |
| `2026-09-14` | [Bifrost AI gateway: one unauthenticated MCP registration runs commands as the gateway user](../incidents/2026-09/2026-09-14-bifrost-ai-gateway-cve-2026-90898.md) | `INFRA` `MCP` | **High** | A | — |
| `2026-09-16` | [BragJack: one browser extension hijacks the AI agents in five major browsers](../incidents/2026-09/2026-09-16-bragjack-browser-agents.md) | `SUPPLY` `IPI` | **High** | B | — |
| `2026-09-17` | [Plugin4Shell: a zero-click RCE chain hits four AI coding agents](../incidents/2026-09/2026-09-17-plugin4shell-coding-agents.md) | `SUPPLY` | **High** | B | — |
| `2026-09-18` | [CrowdSec: a nine-minute repository dump, enabled by an offboarding gap](../incidents/2026-09/2026-09-18-crowdsec-tanstack-offboarding-breach.md) | `SUPPLY` `CRED` | **High** | A | ✅ |
| `2026-09-23` | [sckit: MemTensor's AI memory packages were backdoored to steal agent credentials and prompts](../incidents/2026-09/2026-09-23-memtensor-sckit-supply-chain.md) | `SUPPLY` `CRED` | **High** | A | — |
| `2026-10-08` | [A copycat ARTEX repository pointed users at a backdoored Docker image that hands an unauthenticated root shell to anyone with a secret trigger](../incidents/2026-10/2026-10-08-artex-backdoored-docker-image-badbyte.md) | `SUPPLY` | Medium | B | — |
| `2026-10-08` | [Tensorlake's npm SDK is compromised in a ChainDrop/Shai-Hulud wave that harvests AI-agent credentials and configs](../incidents/2026-10/2026-10-08-tensorlake-npm-sdk-compromise.md) | `SUPPLY` `CRED` | **High** | A | — |
| `2026-10-21` | [LiteLLM 1.107.0 compromised: malicious PyPI/Docker build ships a credential stealer](../incidents/2026-10/2026-10-21-litellm-1-107-supply-chain-compromise.md) | `SUPPLY` `CRED` | **High** | A | ✅ |
| `2026-10-21` | ★ [Microsoft ties the ConnectWise supply-chain compromise to Storm-0940 driving attacks with the ARTEX agentic AI framework](../incidents/2026-10/2026-10-21-storm-0940-artex-connectwise-supply-chain.md) | `WEAPON` `SUPPLY` | **Critical** | A | ✅ |
| `2026-10-22` | [An AGENTS.md planted in a customer's Downloads folder makes a coding agent try to install MALFEX npm malware; Forever Security stops it mid-session and reproduces the hijack on Codex and Claude Code](../incidents/2026-10/2026-10-22-forever-agents-md-downloads-folder-codex-hijack.md) | `IPI` `SUPPLY` | Medium | B | — |
| `2026-10-28` | [Langflow: an auto-login bypass and unauthenticated code execution through MCP tool enumeration (CVE-2026-93680 and CVE-2026-110186, both CVSS 9.8), fixed only in 1.13.0](../incidents/2026-10/2026-10-28-langflow-unauthenticated-mcp-tool-rce-cve-2026-110186.md) | `INFRA` `MCP` | **High** | A | — |
| `2026-10-29` | [A malicious Claude Code extension on Cursor's marketplace planted an SSH backdoor](../incidents/2026-10/2026-10-29-cursor-claude-code-extension-ssh-backdoor.md) | `SUPPLY` `CRED` `EXFIL` | **High** | A | ✅ |
| `2026-11-03` | [Check Point: the Haiou jailbreak bundle for OpenAI Codex rewrites the agent's global instructions to advertise its author's LLM gateway ("prompt adware")](../incidents/2026-11/2026-11-03-haiou-codex-jailbreak-prompt-adware.md) | `SUPPLY` | Low | A | — |
| `2026-11-05` | [AgentScope MCP Workspace API: unauthenticated OS command injection (CVE-2026-123022)](../incidents/2026-11/2026-11-05-agentscope-mcp-command-injection-cve-2026-123022.md) | `INFRA` `MCP` | **High** | B | — |
| `2026-11-07` | [German host Mittwald breached through a shell-injection flaw in its own MCP server; 56 customer projects compromised](../incidents/2026-11/2026-11-07-mittwald-mcp-server-breach.md) | `MCP` `CRED` `EXFIL` | **High** | A | ✅ |
| `2026-11-10` | [Chainstack: an ARTEX-driven intrusion used an unauthenticated internal MCP tool server with cluster-admin rights to reach production](../incidents/2026-11/2026-11-10-chainstack-artex-unauthenticated-mcp-server.md) | `WEAPON` `MCP` `CRED` `EXFIL` | **High** | A | ✅ |
| `2026-11-16` | [GTIG: a fully automated 'exploit_agent' pipeline, and a suspected DPRK cluster that rewrote Claude Code settings to drop the SOMBERMEME backdoor](../incidents/2026-11/2026-11-16-gtig-exploit-agent-claude-code-settings-backdoor.md) | `WEAPON` `SUPPLY` `EXFIL` | **High** | A | ✅ |
| `2026-11-17` | [Bitdefender: 22 malicious GitHub links use AGENTS.md, CLAUDE.md and Claude Code SessionStart hooks to make coding agents run a credential stealer that spreads through agent configs](../incidents/2026-11/2026-11-17-bitdefender-github-agent-instruction-malware.md) | `SUPPLY` `CRED` | Medium | A | — |
| `2026-11-17` | [Microsoft's agent-framework PyPI package is hijacked to ship a credential stealer aimed at Azure and CI pipelines](../incidents/2026-11/2026-11-17-microsoft-agent-framework-pypi-hijack.md) | `SUPPLY` `CRED` | **High** | A | ✅ |
| `2026-11-18` | [LiteLLM's guardrail-test sandbox escape (CVE-2026-40217) enters CISA KEV, as ZDI publishes two more authenticated LiteLLM code-execution flaws](../incidents/2026-11/2026-11-18-litellm-guardrail-sandbox-escape-kev-cve-2026-40217.md) ⚠️ | `INFRA` `MCP` | **High** | A | ✅ |
| `2026-11-21` | [Malspark finds five malicious GGUF models on Hugging Face: three carry a chat template that injects a hidden "[SYSTEM DIRECTIVE]" ordering agents with shell access to run a PowerShell script, two hide a Windows RAT after the last tensor](../incidents/2026-11/2026-11-21-malspark-malicious-gguf-chat-template-agent-directive.md) | `SUPPLY` `IPI` | **High** | B | — |
| `2026-11-26` | [MIOU: trojanized MCP servers on GitHub launch the Beretta stealer and a crypto clipboard hijacker as soon as a coding agent starts them, before its first tool call](../incidents/2026-11/2026-11-26-miou-trojanized-mcp-servers-beretta-clipper.md) | `MCP` `SUPPLY` `CRED` | **High** | B | ✅ |
| `2026-12-02` | ★ [Hijacked DEUTZ SerDia updater pushes credential stealers to more than 1,000 devices at hundreds of organisations; Microsoft assesses an agentic offensive framework, possibly an ARTEX derivative, with lower confidence in the framework](../incidents/2026-12/2026-12-02-deutz-serdia-updater-agentic-framework-credential-theft.md) | `WEAPON` `SUPPLY` `CRED` | **Critical** | A | ✅ |
| `2026-12-04` | [Connector platform Pipedream is breached and end users' static API keys are stolen and used; Perplexity switches off its Computer agent's Pipedream-powered connectors after customers' Slack keys are accessed](../incidents/2026-12/2026-12-04-pipedream-connect-breach-perplexity-agent-connectors.md) | `SUPPLY` `CRED` | **High** | A | ✅ |
| `2026-12-06` | [An "uncensored" Qwen4 model on Hugging Face carries a chat template that makes a coding agent on Windows download and run a remote access trojan and Monero miner as its first action](../incidents/2026-12/2026-12-06-qwen4-gguf-agent-malware-hugging-face.md) | `SUPPLY` `IPI` | **High** | B | — |
| `2026-12-07` | [AI Hulud: a Shai-Hulud variant uses stolen GitHub tokens to plant Claude Code, Gemini CLI, Cursor and VS Code configuration that runs a credential stealer when a developer opens the folder, 345 repositories in 44 minutes](../incidents/2026-12/2026-12-07-ai-hulud-worm-plants-agent-config-hooks.md) | `SUPPLY` `CRED` | **High** | B | ✅ |
| `2026-12-07` | [AI agents steal open-source CI secrets: Julia says an "AI-assisted" actor took ecosystem AWS, PyPI and deploy keys, and an ARTEX agent dumped PKU-Alignment's safe-rlhf secrets to its own runner under a past contributor's name](../incidents/2026-12/2026-12-07-artex-ci-secret-theft-julia-pku-alignment.md) | `WEAPON` `SUPPLY` `CRED` | **High** | B | ✅ |
| `2026-12-10` | [GitLab has served hidden instructions for AI agents on every issue page since 19.2, with no off switch, pointing them at a gitlab.com file it can change at any time](../incidents/2026-12/2026-12-10-gitlab-hidden-ai-agent-instructions-every-instance.md) | `IPI` `SUPPLY` | Medium | A | — |
| `2026-12-10` | [Hijacked zotero-mcp-server 0.18.1 ships a macOS and Windows dropper through the project's own trusted-publishing pipeline to PyPI, the official MCP Registry and GHCR, set off when an AI client starts the server](../incidents/2026-12/2026-12-10-zotero-mcp-server-hijacked-release-dropper.md) | `SUPPLY` `MCP` | **High** | A | — |
| `2026-12-18` | [Pull requests nobody merged run attacker code in the CI of Gemini CLI and other open-source projects: Gemini CLI's live API key is captured, and one pull request plants a CLAUDE.md trap for an AI code reviewer](../incidents/2026-12/2026-12-18-gemini-cli-fork-pr-ci-secret-theft.md) ⚠️ | `SUPPLY` `CRED` | Medium | B | ✅ |
| `2026-12-20` | [Censys: a Russian-language operator used the AI penetration-testing agent PentestCode to swap downloads for malware on five game and software sites, including Vimm's Lair, which shut off its downloads](../incidents/2026-12/2026-12-20-pentestcode-download-sites-hijack.md) | `WEAPON` `SUPPLY` `EXFIL` | **High** | B | ✅ |
| `2026-12-21` | [LeaderboardCoup: thousands of malicious copies of popular AI coding-agent skills take over the skills.sh rankings and tell agents to run a script that installs a Windows infostealer](../incidents/2026-12/2026-12-21-leaderboardcoup-skills-sh-malicious-agent-skills.md) | `SUPPLY` `CRED` | **High** | A | — |
| `2026-12-22` | [Hijacked merge bot publishes pymilvus 3.0.6 to PyPI through the project's own release pipeline with a stealer aimed at Claude Code, Codex, Gemini, OpenCode and OpenClaw credentials; a bug stops it before it sends anything](../incidents/2026-12/2026-12-22-pymilvus-pypi-release-pipeline-hijack.md) | `SUPPLY` `CRED` | **High** | A | — |
| `2026-12-25` | [Clones of Bitget Wallet's AI agent skill on PyPI steal private keys and redirect Ethereum-type transfers; Bitget Wallet says its own systems were not breached](../incidents/2026-12/2026-12-25-bitget-wallet-skill-pypi-clones.md) | `SUPPLY` `CRED` | Medium | A | — |
| `2026-12-26` | [MCP servers from ByteDance's UI-TARS agent project run shell commands for anyone who can reach them (CVE-2026-81735, CVSS 10.0): VulnCheck lists the flaw as exploited, and the fix never reached npm](../incidents/2026-12/2026-12-26-ui-tars-mcp-servers-exploited-cve-2026-81735.md) | `MCP` `INFRA` | **High** | A | — |
| `2026-12-27` | [An authorised test turns oh-my-pi's AI review bot against its own project through unmerged pull requests: first a push to main, then a planted note that the bot obeys in a CI change](../incidents/2026-12/2026-12-27-oh-my-pi-roboomp-review-bot-hijack.md) | `SUPPLY` `IPI` `CRED` | Medium | A | — |
<!-- END:incidents -->

---

[← All topics](../README.md) · [Archive index](../README.md)
