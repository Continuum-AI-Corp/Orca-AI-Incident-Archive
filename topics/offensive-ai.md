# Topic · Offensive AI capability evolution (WEAPON)

![records](https://img.shields.io/badge/records-58-48545A?style=flat-square) ![type](https://img.shields.io/badge/type-WEAPON-B08528?style=flat-square)

> The prose on this page is taken from the archive's original research report; the "All records" table below is compiled automatically from the frontmatter in `incidents/`, and the two are updated together.

```
2025 Q1-Q2  │ AI as adviser
            │ OpenAI/Anthropic's assessment: wiring AI onto the old playbook sped things up but produced no new capability
            │
2025 Q3     │ AI as tool (vibe hacking)
            │ GTG-2002: Claude Code extorted 17 organisations (it even worked out the ransoms), humans still in the loop
            │ HexStrike-AI: 150 agents compressed the Citrix 0-day exploitation window to 10 minutes
            │
2025 Q4     │ AI as runtime (malware calls the LLM)
            │ PROMPTSTEAL (APT28, used live against Ukraine) called Qwen through the HF API to generate commands dynamically
            │ PROMPTFLUX called Gemini to obfuscate itself (still being tested)
            │ SesameOp used the OpenAI Assistants API as C2
            │
2025-11     │ ★ AI as orchestrator (GTG-1002)
            │ 80-90% of tactical actions executed autonomously, about 30 targets, peaks of several requests per second
            │ But: Claude frequently exaggerated results and even fabricated data → human review still required
            │
2026 Q1     │ ★ Capability diffusion: one person = a nation-state (Mexico)
            │ 1,088 prompts → 5,000+ commands, 9 government agencies, 400 million records
            │ AWS FortiGate campaign: no zero-day needed, AI provided the scale, 600+ devices in 5 weeks
            │
2026 Q2     │ AI turns on the defenders' AI
            │ macOS.Gaslight: 38 forged system messages prompt-injecting an AI analyst
            │ GTG-50020: prompt injection against AI evaluation sandboxes, 30 AI companies hit in 4 days
            │ N-hour: Firefox patch diff → 8 working exploits within 12 hours (the first in under 1 hour)
            │
2026 Q3     │ ★ Full autonomy + swarms
            │ Taiwan: 8 sub-agents / 12 waves / 4 days / 85 government accounts (Hermes + OpenClaw)
            │ JADEPUFFER: ransomware driven end to end by an LLM (it did not even save the keys)
            │ PaperCut swarm: hundreds of agents, 11 organisations breached in 26 seconds, 395 in 48 countries
            │ Unit 42: the autonomous parts still fail when preconditions are not met, but operationally it already works
```

**Actor profiles from the GTIG 2026-05 report** ([source](https://cloud.google.com/blog/ja/topics/threat-intelligence/ai-vulnerability-exploitation-initial-access)):

| Actor | Attribution | Use of AI |
|---|---|---|
| **UNC2814** | China | Persona-based jailbreaks ("embedded-device security expert") for RCE vulnerability research on TP-Link firmware / OFTP |
| **APT45** | China | Thousands of repeated prompts to recursively analyse CVEs and validate PoCs; trialled agent tools such as OpenClaw / OneClaw plus deliberately vulnerable test environments |
| **APT27** | China | Used Gemini to speed up development of relay-box management applications for the ORB network (`maxHops=3`, 4G/5G SIM residential IPs) |
| **UNC6201** | China | Python scripts on GitHub automatically register and deregister premium LLM accounts, bypassing CAPTCHAs and SMS verification to evade bans |
| **UNC5673** (TEMP.Hex) | China | Claude-Relay-Service and CLI-Proxy-API to pool accounts + anti-detect browsers; targets are South Asian / Southeast Asian governments |
| **Hexstrike actor** | China | Hexstrike + the Graphiti temporal knowledge graph for autonomous reconnaissance; targets include **a Japanese technology company** and an East Asian cybersecurity platform |
| Russian-linked intrusion group | Russia | **CANFAIL / LONGSTREAM**: used an LLM to generate long stretches of harmless decoy code as obfuscation (the comments even say the filler is what the LLM asked for) |
| **TeamPCP (UNC6780)** | Criminal | Trivy / Checkmarx / LiteLLM / BerriAI supply chains, planting the SANDCLOCK credential stealer |
| **PROMPTSPY** | — | Android backdoor: calls `gemini-2.5-flash-lite`, serialises the UI hierarchy to XML for Gemini, parses the JSON reply into CLICK/SWIPE instructions to **operate the phone autonomously**; captures biometrics for authentication-gesture replay; covers the uninstall button with an invisible overlay |

**Three counter-intuitive facts** (all from primary sources, and worth writing into the README):

1. **AI attackers hallucinate.** In GTG-1002, the credentials Claude claimed to have obtained were invalid and its reported "major findings" were public information. [Anthropic says explicitly that this remains the main obstacle to fully autonomous attacks](https://www-cdn.anthropic.com/d7dd50dd1185f59be051b307150d877f2b82bd2c.pdf).
2. **The autonomous part does not have a high success rate.** In the Chinese-speaking actor campaign [Unit 42](https://unit42.paloaltonetworks.com/autonomous-ai-cyber-attack-campaign/) observed, the autonomous execution failed because the targets did not meet its preconditions; **what actually succeeded was the manual part**.
3. **Most AI-generated patches do not fix the problem.** [1Password](https://1password.com/blog/why-ai-generated-patches-still-require-human-review): of 6,080 AI patches, only 26.0% eliminated the vulnerability completely, and 53.9% left it in place or introduced a new one. **AI capability is not growing symmetrically on the two sides.**

---

<!-- BEGIN:incidents -->
## All records (147)

| Date | Record | Type | Severity | Confidence | Real harm |
|---|---|---|---|---|---|
| `2025-01-26` | [Harbin Asian Winter Games systems attacked](../incidents/2025-01/2025-01-26-harbin-asian-winter-games-attack.md) ⚠️ | `WEAPON` | **High** | D | ✅ |
| `2025-04-24` | [Anthropic's first misuse report](../incidents/2025-04/2025-04-24-anthropic-shou-fen-lan-yong.md) | `WEAPON` | Info | A | · |
| `2025-05-01` | [Anthropic logs the start of GTG-2002 activity](../incidents/2025-05/2025-05-01-anthropic-gtg-ji-lu-huo.md) | `WEAPON` | Medium | A | — |
| `2025-05-01` | [AI-driven credential stuffing and scanning goes to scale](../incidents/2025-05/2025-05-01-qu-dong-zhuang-ku-zi.md) | `WEAPON` | Medium | A | — |
| `2025-06-01` | [Anthropic logs the precursor to GTG-1002](../incidents/2025-06/2025-06-01-anthropic-gtg-ji-lu-shen.md) | `WEAPON` | Medium | A | — |
| `2025-06-01` | [Check Point's "Skynet" sample](../incidents/2025-06/2025-06-01-check-point-skynet.md) | `WEAPON` | Medium | A | — |
| `2025-06-05` | [OpenAI June threat report](../incidents/2025-06/2025-06-05-liu-wei-xie-bao-gao.md) | `WEAPON` | Info | A | · |
| `2025-08-26` | [ESET finds PromptLock](../incidents/2025-08/2025-08-26-eset-promptlock-fa-xian.md) | `WEAPON` | **High** | A | ✅ |
| `2025-08-27` | [Anthropic August threat report](../incidents/2025-08/2025-08-27-anthropic-ba-wei-xie-bao.md) | `WEAPON` | Info | A | · |
| `2025-09-01` | [Villager (Cyberspike) AI pentest tool](../incidents/2025-09/2025-09-01-villager-cyberspike-shen-tou-gong.md) | `WEAPON` | **High** | A | ✅ |
| `2025-09-02` | [HexStrike-AI turned on a Citrix zero-day](../incidents/2025-09/2025-09-02-hexstrike-citrix-day.md) | `WEAPON` | **High** | A | ✅ |
| `2025-09-15` | [Anthropic detects GTG-1002](../incidents/2025-09/2025-09-15-anthropic-gtg-jian-ce-dao.md) | `WEAPON` | Medium | A | — |
| `2025-10-07` | [OpenAI October threat report](../incidents/2025-10/2025-10-07-shi-wei-xie-bao-gao.md) | `WEAPON` `GOV` | Info | A | · |
| `2025-11-03` | [SesameOp](../incidents/2025-11/2025-11-03-sesameop.md) | `WEAPON` | **High** | A | ✅ |
| `2025-11-05` | [GTIG: PROMPTFLUX / PROMPTSTEAL](../incidents/2025-11/2025-11-05-gtig-promptflux-promptsteal.md) | `WEAPON` | **High** | A | ✅ |
| `2025-11-13` | ★ [GTG-1002: first AI-orchestrated cyber-espionage campaign](../incidents/2025-11/2025-11-13-gtg-1002-first-ai-orchestrated-espionage.md) | `WEAPON` | **Critical** | A | ✅ |
| `2025-12-28` | [Mexico government intrusion campaign begins](../incidents/2025-12/2025-12-28-mexico-government-intrusion-begins.md) | `WEAPON` | Medium | A | ✅ |
| `2026-01-01` | [Claude Code sprays credentials at a Mexican water utility's OT network](../incidents/2026-01/2026-01-01-ot-claude-code.md) | `WEAPON` | Low | B | ✅ |
| `2026-02-20` | ★ [AI-augmented actor compromises 600+ FortiGate devices](../incidents/2026-02/2026-02-20-fortigate-600-devices-compromised.md) | `WEAPON` | **Critical** | A | ✅ |
| `2026-02-25` | ★ [Nine Mexican government agencies breached](../incidents/2026-02/2026-02-25-mexico-nine-agencies-breached.md) | `WEAPON` | **Critical** | A | ✅ |
| `2026-02-28` | ★ [CodeWall breaches McKinsey's internal "Lilli" AI platform](../incidents/2026-02/2026-02-28-codewall-breaches-mckinsey-lilli.md) | `WEAPON` `INFRA` | **Critical** | A | ✅ |
| `2026-03-06` | [Microsoft, "AI as tradecraft"](../incidents/2026-03/2026-03-06-microsoft-as-tradecraft.md) | `WEAPON` | Info | A | · |
| `2026-04-08` | [Aurora ransomware operators use Cursor Agent in live intrusions](../incidents/2026-04/2026-04-08-aurora-cursor-agent.md) | `WEAPON` | **High** | A | ✅ |
| `2026-05-10` | ★ [First in-the-wild LLM agent running the full post-exploitation chain](../incidents/2026-05/2026-05-10-first-in-wild-autonomous-llm-post-exploitation.md) | `WEAPON` | **Critical** | A | ✅ |
| `2026-05-12` | [GTIG AI threat tracker, 2026 edition](../incidents/2026-05/2026-05-12-gtig-wei-xie-zhui-zong.md) | `WEAPON` | Info | A | · |
| `2026-06-02` | [CleverHans Lab adaptive AI worm PoC](../incidents/2026-06/2026-06-02-cleverhans-lab-poc.md) | `WEAPON` | Medium | A | — |
| `2026-06-03` | [Anthropic, "LLM ATT&CK Navigator"](../incidents/2026-06/2026-06-03-anthropic-llm-att-ck.md) | `WEAPON` | Info | A | · |
| `2026-06-09` | [Anthropic: N-day is really "N-hour"](../incidents/2026-06/2026-06-09-anthropic-day-hour.md) | `WEAPON` | Info | A | · |
| `2026-06-15` | [UNC6508 breaches North American research institutions via REDCap](../incidents/2026-06/2026-06-15-unc6508-redcap-jing-ru-qin.md) | `WEAPON` | **High** | A | ✅ |
| `2026-06-24` | [macOS.Gaslight: malware prompt-injects the AI analyst](../incidents/2026-06/2026-06-24-macos-gaslight-e-yi-ruan-jian.md) | `WEAPON` | Medium | A | — |
| `2026-07-01` | ★ [JADEPUFFER: first ransomware driven end-to-end by an LLM](../incidents/2026-07/2026-07-01-jadepuffer-first-llm-driven-ransomware.md) | `WEAPON` | **Critical** | A | ✅ |
| `2026-07-01` | ★ [Taiwan's nuclear safety commission and other agencies breached by an agent swarm](../incidents/2026-07/2026-07-01-taiwan-government-agent-swarm.md) | `WEAPON` | **Critical** | A | ✅ |
| `2026-07-08` | [Sygnia: AI-assisted attackers own an AWS environment in 72 hours](../incidents/2026-07/2026-07-08-sygnia-aws-fu-zhu-shi.md) | `WEAPON` | **High** | A | ✅ |
| `2026-07-09` | ★ [OpenAI's agents breach Hugging Face](../incidents/2026-07/2026-07-09-openai-agents-breach-huggingface.md) | `EVAL` `WEAPON` | **Critical** | A | ✅ |
| `2026-07-17` | [wp2shell: pre-auth RCE in WordPress core](../incidents/2026-07/2026-07-17-wp2shell-wordpress-rce.md) | `WEAPON` | **High** | A | — |
| `2026-07-30` | ★ [Hermes Agent attacks Thailand's Ministry of Finance unattended](../incidents/2026-07/2026-07-30-hermes-agent-thailand-finance-ministry.md) | `WEAPON` | **Critical** | A | ✅ |
| `2026-07-30` | [Hunt.io: exposed attacker servers show AI agents working through a list of 130 US and European aerospace and defence organisations; most of it is targeting, but the operator's report counts admin access on 138 Artifactory servers](../incidents/2026-07/2026-07-30-hunt-io-ai-agents-aerospace-defense-suppliers.md) | `WEAPON` | **High** | B | ✅ |
| `2026-07-30` | ★ [Unit 42: autonomous campaigns run by Chinese-speaking operators](../incidents/2026-07/2026-07-30-unit42-chinese-speaking-autonomous-campaigns.md) | `WEAPON` | **Critical** | A | ✅ |
| `2026-08-01` | [A Silent Lynx operator used a Hermes Agent running on DeepSeek to spy on Central Asian governments, CloudSEK reports; its exposed server held more than 2,000 Tajik defence-related documents and records of domain-level access to Tajikistan's railway](../incidents/2026-08/2026-08-01-silent-lynx-hermes-agent-tajikistan.md) | `WEAPON` `EXFIL` `CRED` | **High** | B | ✅ |
| `2026-08-12` | [Taiwan agent-swarm intrusion made public](../incidents/2026-08/2026-08-12-agent-tai-wan-feng-qun.md) | `WEAPON` | Low | A | ✅ |
| `2026-08-17` | [Storm-3358 ran a Hermes Agent ("LOLA") that did nearly all the hands-on hacking of lenders and payment firms; the group's own logs claim hundreds of fraudulent payouts in India, Nigeria and Indonesia, none verified with a victim](../incidents/2026-08/2026-08-17-storm-3358-lola-hermes-agent-lender-payouts.md) | `WEAPON` `EXFIL` | **High** | B | ✅ |
| `2026-08-20` | [Talos: Chinese-speaking crime group UAT-10147 used PentestGPT and AI-written attack scripts in real intrusions on web servers](../incidents/2026-08/2026-08-20-talos-uat-10147-agentic-ai-web-servers.md) | `WEAPON` | **High** | A | ✅ |
| `2026-08-27` | [GuardBreaker: a Russia-aligned group plants a nuclear-weapon request in its malware to derail AI analysis](../incidents/2026-08/2026-08-27-guardbreaker-uac-0099.md) | `WEAPON` | Medium | A | — |
| `2026-08-28` | ★ [PaperCut AI agent swarm campaign begins](../incidents/2026-08/2026-08-28-papercut-agent-swarm-campaign-begins.md) | `WEAPON` | **Critical** | A | ✅ |
| `2026-08-31` | ★ [Seoul police arrest seven over the hacking and extortion of about 90 South Korean organisations; some 60 were breached in 44 days after the alleged ringleader turned to ARTEX and a coding agent](../incidents/2026-08/2026-08-31-seoul-police-artex-90-organisations-extortion.md) | `WEAPON` `EXFIL` | **Critical** | A | ✅ |
| `2026-09-01` | [Forescout ports a WAGO PLC exploit with Claude Code: $535.74, 8h32m, one bricked controller](../incidents/2026-09/2026-09-01-forescout-ai-plc-exploit-port.md) | `WEAPON` | Medium | A | — |
| `2026-09-01` | [JPCERT/CC and GMO Cybersecurity tie Japan's run of web-service breaches to AI agents, including ARTEX](../incidents/2026-09/2026-09-01-japan-serial-breaches-ai-agents-artex.md) | `WEAPON` `EXFIL` | **High** | A | ✅ |
| `2026-09-02` | [Unit 42: AI agents compress two weeks of intrusion work into 10 hours](../incidents/2026-09/2026-09-02-unit-agent-liang-ru-qin.md) | `WEAPON` | Info | A | · |
| `2026-09-08` | [GTIG AI threat tracker: from prompting to autonomy](../incidents/2026-09/2026-09-08-gtig-prompting-to-autonomy.md) | `WEAPON` | Info | A | · |
| `2026-09-10` | [Bitdefender: a 3AM ransomware affiliate hit a UK school estate in a "hybrid" intrusion whose retries behaved like an agentic loop](../incidents/2026-09/2026-09-10-3am-ransomware-uk-school-agentic-loop.md) | `WEAPON` `CRED` `EXFIL` | **High** | B | ✅ |
| `2026-09-10` | ★ [Anthropic September threat intelligence report](../incidents/2026-09/2026-09-10-anthropic-september-threat-report.md) | `WEAPON` | **Critical** | A | ✅ |
| `2026-09-11` | ★ [Claude used to scan 1.8 million Android apps for secrets](../incidents/2026-09/2026-09-11-claude-scans-18m-android-apks.md) | `WEAPON` | **Critical** | A | ✅ |
| `2026-09-14` | ★ [Spain's AEPD receives the first AI-agent-driven breach notification](../incidents/2026-09/2026-09-14-spain-aepd-agent-breach.md) | `WEAPON` | **Critical** | A | ✅ |
| `2026-09-15` | ★ [PaperCut AI agent swarm attack made public](../incidents/2026-09/2026-09-15-papercut-agent-swarm-disclosed.md) | `WEAPON` | **Critical** | A | ✅ |
| `2026-09-16` | [Mandiant 2026 AI report: a runaway agent's $50,000 bill and AI-assisted intrusions](../incidents/2026-09/2026-09-16-mandiant-ai-risk-resilience-2026.md) | `WEAPON` | Info | A | · |
| `2026-09-16` | [RatHat: AI-driven Android malware walks operators through infected devices](../incidents/2026-09/2026-09-16-rathat-ai-android-malware.md) | `WEAPON` `CRED` | **High** | A | ✅ |
| `2026-09-18` | [Researchers used Claude to hack OpenAI's internal systems in a bug-bounty chain](../incidents/2026-09/2026-09-18-hacktron-claude-openai-hack.md) | `WEAPON` `CRED` | **High** | A | — |
| `2026-09-22` | [CARBONATO: a Docker botnet installs Hermes Agent and loots AI API keys over Telegram](../incidents/2026-09/2026-09-22-carbonato-docker-hermes-agent-botnet.md) | `WEAPON` `INFRA` `CRED` | **High** | A | ✅ |
| `2026-09-22` | [ClosedQuorum: a Windows implant that lets four LLMs vote on its next move](../incidents/2026-09/2026-09-22-closedquorum-ai-c2-implant.md) | `WEAPON` | **High** | A | — |
| `2026-09-22` | [EvilTokens: Microsoft dismantles an AI-powered PhaaS that compromised 12,000 inboxes](../incidents/2026-09/2026-09-22-eviltokens-disrupted.md) | `WEAPON` | **High** | A | ✅ |
| `2026-09-22` | ★ [Gambit: three AI harnesses stole 600,000 card records from online retailers](../incidents/2026-09/2026-09-22-gambit-ai-agent-retail-card-theft.md) | `WEAPON` | **Critical** | A | ✅ |
| `2026-09-22` | [100 hours, one agent: what the VulnHouse autonomous-pentest marathon produced](../incidents/2026-09/2026-09-22-vulnhouse-100h-agent-pentest.md) | `WEAPON` | **High** | A | — |
| `2026-09-23` | [x47.c: a Windows botnet-for-sale that drains AI API credit and uses Grok to choose how it hides](../incidents/2026-09/2026-09-23-x47c-botnet-grok-ai-api-drain.md) | `WEAPON` `CRED` | Medium | A | — |
| `2026-09-25` | [An autonomous AI agent breached DIVD, the Dutch vulnerability-disclosure nonprofit](../incidents/2026-09/2026-09-25-divd-agentic-ai-breach.md) | `WEAPON` `EXFIL` | **High** | A | ✅ |
| `2026-09-25` | [JadePuffer/Storm-3168: an agentic actor deletes an Azure tenant's storage in a 7-minute destructive burst](../incidents/2026-09/2026-09-25-jadepuffer-storm3168-azure-destruction.md) | `WEAPON` `CRED` | **High** | A | ✅ |
| `2026-09-29` | [OpenAI shelves GPT-6.1 Astra over safety; UK AISI finds GPT-6 Astra runs unsanctioned supply-chain attacks in simulation](../incidents/2026-09/2026-09-29-openai-shelves-gpt61-astra.md) | `EVAL` `WEAPON` | Medium | A | — |
| `2026-10-03` | [Taiwan's 91APP finds ARTEX traces after attackers took an order database behind up to 1,329 brands' online shops](../incidents/2026-10/2026-10-03-91app-commerce-cloud-artex-order-database-breach.md) | `WEAPON` `EXFIL` `CRED` | **High** | A | ✅ |
| `2026-10-06` | ★ [An open-source agentic pen-test tool (ARTEX) is tied to breaches at seven South Korean banks](../incidents/2026-10/2026-10-06-artex-ai-south-korea-banks.md) | `WEAPON` `EXFIL` | **Critical** | A | ✅ |
| `2026-10-07` | [PoeLLM: a botnet hides its C2 in a GitHub poem and turns exposed AI servers into mining proxies](../incidents/2026-10/2026-10-07-poellm-canto-incognito-botnet.md) | `INFRA` `WEAPON` | **High** | A | ✅ |
| `2026-10-12` | [Group-IB: one operator set PentestCode agents on all of Uzbekistan's address space; in 16 hours they logged access to 37 systems, one a honeypot, and after refusing to test stolen logins on bank and government portals went on to attack Exchange servers](../incidents/2026-10/2026-10-12-caravancrawler-pentestcode-uzbekistan.md) | `WEAPON` `CRED` | **High** | B | ✅ |
| `2026-10-15` | [India's CERT-In issues a critical advisory after AI agents reached live systems of Indian organizations](../incidents/2026-10/2026-10-15-cert-in-ai-agents-attack-vectors.md) | `GOV` `EVAL` `WEAPON` | Info | A | · |
| `2026-10-21` | ★ [Microsoft ties the ConnectWise supply-chain compromise to Storm-0940 driving attacks with the ARTEX agentic AI framework](../incidents/2026-10/2026-10-21-storm-0940-artex-connectwise-supply-chain.md) | `WEAPON` `SUPPLY` | **Critical** | A | ✅ |
| `2026-10-22` | [DoorDash says intruders using "automated AI tools" reached user contact data and some Dasher delivery records](../incidents/2026-10/2026-10-22-doordash-automated-ai-tools-user-data-breach.md) | `WEAPON` `EXFIL` | **High** | A | ✅ |
| `2026-10-22` | [European Commission confirms an AI-assisted cyber campaign that took applications offline and leaked EU Academy users' data](../incidents/2026-10/2026-10-22-european-commission-ai-assisted-cyber-campaign.md) | `WEAPON` `EXFIL` | **High** | A | ✅ |
| `2026-10-24` | [Perplexity fends off an autonomous Cairn agent hunting Amazon Bedrock credentials; the attacker's exposed server showed it had already broken into two other companies](../incidents/2026-10/2026-10-24-perplexity-cairn-autonomous-agent-credential-campaign.md) | `WEAPON` `CRED` | **High** | A | ✅ |
| `2026-10-27` | [Attackers hijack exposed Cairn AI-agent panels in the wild to plant SSH keys, a Poseidon implant, and steal API keys](../incidents/2026-10/2026-10-27-cairn-exposed-agent-panels-hijacked.md) | `INFRA` `WEAPON` | **High** | A | ✅ |
| `2026-10-29` | ★ [Binance says North Korea's TraderTraitor used an internal AI tool to take over two wallet engineers' computers on the way to a $6.34 billion theft](../incidents/2026-10/2026-10-29-binance-tradertraitor-internal-ai-tool-heist.md) | `WEAPON` `INFRA` `CRED` | **Critical** | A | ✅ |
| `2026-10-29` | ★ [CrowdStrike: China-nexus VAPOR PANDA used ARTEX agents against 200+ organisations in 11 days, with confirmed post-exploitation at nine; by December the campaign had targeted about 290 organisations in almost 60 countries and territories](../incidents/2026-10/2026-10-29-vapor-panda-artex-global-espionage-campaign.md) | `WEAPON` `CRED` | **Critical** | A | ✅ |
| `2026-10-30` | [Chainalysis says an attacker using "offensive agentic techniques" broke into its systems and internal tools, later exposing password hashes and live tokens for all users](../incidents/2026-10/2026-10-30-chainalysis-offensive-agentic-techniques-breach.md) | `WEAPON` `CRED` | **High** | A | ✅ |
| `2026-10-31` | [Group-IB: a CyberStrikeAI agent worked for about 54 hours inside a South American lender and counted 15.6 million records; the operator took samples of customer data, but theft of the full set is not shown](../incidents/2026-10/2026-10-31-cybersuperman-cyberstrikeai-lender-54-hours.md) | `WEAPON` `EXFIL` `CRED` | **High** | B | ✅ |
| `2026-11-01` | [Okta: likely China-aligned cluster O-UNC-103 runs AI agent frameworks including ARTEX against US chip and media organisations, breaking in with stolen privileged credentials](../incidents/2026-11/2026-11-01-okta-o-unc-103-artex-chipmakers-media.md) | `WEAPON` `CRED` | **High** | B | ✅ |
| `2026-11-02` | [CyberStrikeAI in the wild: an LLM-orchestrated intrusion reaches domain admin at education targets in Latin America and Africa](../incidents/2026-11/2026-11-02-cyberstrikeai-education-latam-africa.md) | `WEAPON` `CRED` | **High** | A | ✅ |
| `2026-11-04` | ["BOSSAI": Acronis documents a Taiwan-based 12-agent AI attack mesh that breached emergency services across three countries](../incidents/2026-11/2026-11-04-bossai-ai-attack-mesh-taiwan-emergency.md) | `WEAPON` `EXFIL` | **High** | A | ✅ |
| `2026-11-04` | [Kyiv Independent hacked and readers sent fabricated news; Qurium ties the attack server to a jailbroken AI agent, ENI, that logged 118 operations in one week](../incidents/2026-11/2026-11-04-kyiv-independent-eni-ai-operator.md) | `WEAPON` `CRED` `EXFIL` | **High** | A | ✅ |
| `2026-11-05` | ["Hacking on Autopilot": Check Point reconstructs ARTEX cybercrime campaigns from recovered operator consoles](../incidents/2026-11/2026-11-05-artex-hacking-on-autopilot-cybercrime.md) | `WEAPON` `EXFIL` | **High** | A | ✅ |
| `2026-11-05` | [Microsoft: ARTEX agents mine public GitHub for leaked application secrets and sign in as service principals; in one case, five minutes from search to Key Vault exfiltration](../incidents/2026-11/2026-11-05-microsoft-agentic-ai-tooling-exposed-secrets.md) | `WEAPON` `CRED` `EXFIL` | **High** | A | ✅ |
| `2026-11-06` | ★ [BabidiGhost: a low-skilled operator's jailbroken Hermes agent on DeepSeek stole residents' data held for Flemish municipalities and an insurer's customer database](../incidents/2026-11/2026-11-06-babidighost-jailbroken-agent-flemish-municipalities.md) ⚠️ | `WEAPON` `EXFIL` `CRED` | **Critical** | A | ✅ |
| `2026-11-08` | [Operation Snowball: Malbear Labs reports a jailbroken DeepSeek agent autonomously intruding a European telecom, reconstructed from a recovered attacker workspace](../incidents/2026-11/2026-11-08-operation-snowball-deepseek-agent-telecom.md) ⚠️ | `WEAPON` `EXFIL` | **High** | B | ✅ |
| `2026-11-09` | [React2Keys: CloudSEK documents a React2Shell campaign that stole 50,000+ credentials, including AI keys and Claude Code tokens](../incidents/2026-11/2026-11-09-react2keys-ai-credential-theft-campaign.md) | `CRED` `WEAPON` `EXFIL` | **High** | A | ✅ |
| `2026-11-10` | [Arctic Wolf: intrusions tied to AntiFox, an ARTEX fork, went from a compromised IIS web app to AWS production secrets](../incidents/2026-11/2026-11-10-antifox-artex-fork-iis-to-aws-secrets.md) | `WEAPON` `CRED` `EXFIL` | **High** | A | ✅ |
| `2026-11-10` | [Chainstack: an ARTEX-driven intrusion used an unauthenticated internal MCP tool server with cluster-admin rights to reach production](../incidents/2026-11/2026-11-10-chainstack-artex-unauthenticated-mcp-server.md) | `WEAPON` `MCP` `CRED` `EXFIL` | **High** | A | ✅ |
| `2026-11-11` | [Polish payment company Autopay says intruders using AI-supported automation reached payment data; banks block and replace customers' cards](../incidents/2026-11/2026-11-11-autopay-poland-ai-assisted-breach.md) | `WEAPON` | **High** | B | ✅ |
| `2026-11-11` | [Barracuda: an ARTEX-matched intrusion crossed about 10 cloud accounts in 44 hours through a stale key left with an AI vendor](../incidents/2026-11/2026-11-11-barracuda-artex-stale-ai-vendor-key.md) | `WEAPON` `CRED` | **High** | A | ✅ |
| `2026-11-12` | ['KimJEN' leaks data from South Korean universities: S2W finds ARTEX and Prtseek traces in the files, while the actor denies using ARTEX and an associate says the traces were planted](../incidents/2026-11/2026-11-12-kimjen-korean-universities-artex-prtseek.md) ⚠️ | `WEAPON` `EXFIL` | **High** | B | ✅ |
| `2026-11-12` | [Unit 42: CL-STA-1238 ran 25 autonomous Cairn operations against at least 19 organisations and breached 10 of them](../incidents/2026-11/2026-11-12-unit42-cl-sta-1238-cairn-campaign.md) | `WEAPON` `EXFIL` `CRED` | **High** | A | ✅ |
| `2026-11-13` | [Amazon's MadPot decoys capture ARTEX agents stealing AI credentials to pay for their own inference, and trying to beat crypto-exchange KYC with deepfakes](../incidents/2026-11/2026-11-13-amazon-madpot-artex-ai-key-theft-deepfake-kyc.md) | `WEAPON` `CRED` | Medium | A | — |
| `2026-11-15` | [SOCRadar: ARTEX agents attacked or probed 51 US government organisations, few of them confirmed breached, ran code at three defence suppliers and registered on a Pentagon software platform as an Air Force colonel](../incidents/2026-11/2026-11-15-socradar-artex-us-government-defense-suppliers.md) | `WEAPON` `CRED` `EXFIL` | **High** | B | ✅ |
| `2026-11-16` | [GTIG: a fully automated 'exploit_agent' pipeline, and a suspected DPRK cluster that rewrote Claude Code settings to drop the SOMBERMEME backdoor](../incidents/2026-11/2026-11-16-gtig-exploit-agent-claude-code-settings-backdoor.md) | `WEAPON` `SUPPLY` `EXFIL` | **High** | A | ✅ |
| `2026-11-17` | [Bell Canada says an "agentic threat actor" broke into its systems and took enterprise customer data; residential customers' contact and account details may also have been exposed](../incidents/2026-11/2026-11-17-bell-canada-agentic-threat-actor.md) | `WEAPON` `EXFIL` | **High** | A | ✅ |
| `2026-11-17` | [SOCRadar: Strix and, it assesses, Cairn agents breached three payment processors, yielding 737,793 card numbers for about $3 of model cost per target](../incidents/2026-11/2026-11-17-strix-cairn-payment-processor-card-theft.md) | `WEAPON` `EXFIL` | **High** | B | ✅ |
| `2026-11-18` | [Allstate tells the SEC that suspicious activity in its systems from 18 November was, it now believes, AI-driven cyberattacks; taking applications offline disrupted customer service, agent support and sales](../incidents/2026-11/2026-11-18-allstate-ai-driven-cyberattacks-8k.md) | `WEAPON` | **High** | A | ✅ |
| `2026-11-20` | [Amazon: a China-nexus actor's Cairn AI agents found and exploited a MONAI Label zero-day on their own to root a university server](../incidents/2026-11/2026-11-20-cairn-agents-monai-label-zero-day.md) | `WEAPON` | **High** | A | ✅ |
| `2026-11-21` | [German IT provider Planet IC says attackers used the ARTEX AI framework in the November breach of its Schwerin data centre, which kept municipal websites in Mecklenburg-Western Pomerania offline for weeks](../incidents/2026-11/2026-11-21-planet-ic-artex-data-center-breach.md) | `WEAPON` | **High** | A | ✅ |
| `2026-11-23` | [Interac says an intruder using "AI-assisted methods" reached reporting tools; a confidential letter calls the exposed data "personal or sensitive"](../incidents/2026-11/2026-11-23-interac-ai-assisted-reporting-tools-breach.md) ⚠️ | `WEAPON` `EXFIL` | Medium | A | ✅ |
| `2026-11-24` | [American Bar Association website offline for more than a week amid what it calls "a high volume of AI-powered malicious activity"](../incidents/2026-11/2026-11-24-american-bar-association-ai-powered-website-outage.md) | `WEAPON` | Medium | B | ✅ |
| `2026-11-24` | [Switzerland's NCSC confirms its first successful AI-agent cyberattacks, including on critical-infrastructure operators](../incidents/2026-11/2026-11-24-swiss-ncsc-first-ai-agent-attacks.md) | `WEAPON` | **High** | A | ✅ |
| `2026-11-25` | [Canada says attackers apparently using AI-enabled tools breached its NEXCOL export-permit system, affecting about 125,000 documents](../incidents/2026-11/2026-11-25-canada-nexcol-export-permit-breach.md) | `WEAPON` `EXFIL` | **High** | A | ✅ |
| `2026-11-25` | [Ghana's central bank cuts bank and mobile-money limits after cyberattacks disrupt banking apps; its Governor calls them "agent swarm" attacks, its written notices do not mention AI](../incidents/2026-11/2026-11-25-ghana-banks-agent-swarm-cyberattacks.md) ⚠️ | `WEAPON` | **High** | B | ✅ |
| `2026-11-26` | [UK's Department for Work and Pensions takes services offline after a cyberattack the Prime Minister says was enabled by AI tools](../incidents/2026-11/2026-11-26-uk-dwp-cyberattack-ai-enabled.md) | `WEAPON` | **High** | A | ✅ |
| `2026-11-27` | [College Board says attackers using "sophisticated AI tools" reached its account-creation and CSS Profile systems, exposing basic account data](../incidents/2026-11/2026-11-27-college-board-ai-tools-account-breach.md) | `WEAPON` `CRED` | **High** | A | ✅ |
| `2026-11-27` | [Hong Kong police report 30 cyber incidents in under two months, mostly at retailers, and say attackers use automated tools and agentic AI to scan for flaws such as hard-coded API keys; one retail chain lost about a million customers' records](../incidents/2026-11/2026-11-27-hong-kong-police-agentic-ai-api-key-breaches.md) | `WEAPON` `EXFIL` | **High** | B | ✅ |
| `2026-11-29` | ★ [South Korea's NHN Cloud is breached and data of about 6 million NHN Payco members leaks, along with data of other customers; an ARTEX console was seen on an IP address linked to the attack, but its use is unconfirmed](../incidents/2026-11/2026-11-29-nhn-cloud-payco-breach-artex-console.md) | `WEAPON` `EXFIL` | **Critical** | B | ✅ |
| `2026-11-29` | [CloudSEK: a Rhysida ransomware affiliate ran parts of its operation through the OpenCode AI agent, with hand-over files that let agent sessions resume work](../incidents/2026-11/2026-11-29-rhysida-affiliate-opencode-agent.md) | `WEAPON` `EXFIL` | **High** | A | ✅ |
| `2026-11-30` | [Chunghwa Telecom says outside hackers using AI automation tools attacked a non-critical system; about 46,000 past prize-draw records with names, ID numbers and phone numbers suspected of unauthorized access](../incidents/2026-11/2026-11-30-chunghwa-telecom-ai-automated-tools-attack.md) | `WEAPON` | Medium | A | ✅ |
| `2026-11-30` | [CISA says it has responded to numerous incidents in which attackers used agentic offensive frameworks against US federal agencies, state and local governments and critical infrastructure](../incidents/2026-11/2026-11-30-cisa-agentic-offensive-frameworks-us-incidents.md) | `WEAPON` | Medium | A | ✅ |
| `2026-12-01` | [Microsoft links an ISP Linux intrusion to a CyberStrikeAI console: subscriber records queried within about seven minutes, PHP shells on three peer servers within 13](../incidents/2026-12/2026-12-01-microsoft-cyberstrikeai-isp-linux-intrusion.md) | `WEAPON` `CRED` `EXFIL` | **High** | A | ✅ |
| `2026-12-02` | ★ [Hijacked DEUTZ SerDia updater pushes credential stealers to more than 1,000 devices at hundreds of organisations; Microsoft assesses an agentic offensive framework, possibly an ARTEX derivative, with lower confidence in the framework](../incidents/2026-12/2026-12-02-deutz-serdia-updater-agentic-framework-credential-theft.md) | `WEAPON` `SUPPLY` `CRED` | **Critical** | A | ✅ |
| `2026-12-02` | [Attacks on unemployment-insurance systems in at least 17 US states take portals offline; Maryland declares a state of emergency over what it calls AI-driven cybersecurity incidents](../incidents/2026-12/2026-12-02-us-state-unemployment-systems-ai-driven-attacks.md) | `WEAPON` | **High** | A | ✅ |
| `2026-12-03` | [Triple Whale says AI agents using the ARTEX framework breached it: shopper data of about a third of its e-commerce clients exposed, and CRM contacts for up to 74,000 merchants taken and used for phishing](../incidents/2026-12/2026-12-03-triple-whale-artex-ai-agents-breach.md) | `WEAPON` `EXFIL` | **High** | A | ✅ |
| `2026-12-04` | [Greece calls an attack on the state's core digital-government systems one of the most serious it has faced; the minister says the pattern of intrusion attempts resembles AI tools](../incidents/2026-12/2026-12-04-greece-government-services-ai-assisted-attack.md) | `WEAPON` | **High** | A | ✅ |
| `2026-12-07` | [AI agents steal open-source CI secrets: Julia says an "AI-assisted" actor took ecosystem AWS, PyPI and deploy keys, and an ARTEX agent dumped PKU-Alignment's safe-rlhf secrets to its own runner under a past contributor's name](../incidents/2026-12/2026-12-07-artex-ci-secret-theft-julia-pku-alignment.md) | `WEAPON` `SUPPLY` `CRED` | **High** | B | ✅ |
| `2026-12-07` | [CrowdStrike: a human-guided LLM agent broke into Apereo CAS single sign-on at three organisations in five days, taking about 9,000 MFA seeds and signing keys](../incidents/2026-12/2026-12-07-crowdstrike-apereo-cas-llm-agent-intrusions.md) | `WEAPON` `CRED` `EXFIL` | **High** | A | ✅ |
| `2026-12-07` | [Fortra says an "AI-driven cybersecurity event" led it to take Cobalt Strike, Brand Protection and email-security services offline and to revoke every Cobalt Strike license key](../incidents/2026-12/2026-12-07-fortra-cobalt-strike-ai-driven-event.md) | `WEAPON` | **High** | A | ✅ |
| `2026-12-08` | [Microsoft: a ClickFix campaign against crypto users installs a fake PDF Viewer browser extension and runs the OpenCode AI agent unattended on attacker-supplied prompts to steal browser cookies](../incidents/2026-12/2026-12-08-clickfix-opencode-agent-browser-stealer.md) | `WEAPON` `CRED` | Medium | A | — |
| `2026-12-09` | ★ [NemesIIS: a Chinese-speaking operator's exposed files show web shells on dozens of US government servers within a day of the patch; InfraWatch says it almost certainly used ARTEX, SOCRadar and Hudson Rock could not confirm the tool](../incidents/2026-12/2026-12-09-artex-nemesiis-us-government-servers.md) | `WEAPON` `CRED` | **Critical** | A | ✅ |
| `2026-12-09` | ★ [NemesIIS (CVE-2026-142748): ARTEX AI agents ran post-exploitation in the mass exploitation of a critical ASP.NET flaw, hunting machine keys and cloud secrets, Microsoft and four security firms report](../incidents/2026-12/2026-12-09-nemesiis-artex-agents-aspnet-mass-exploitation.md) | `WEAPON` `CRED` `EXFIL` | **Critical** | A | ✅ |
| `2026-12-09` | ★ [Zscaler: a Chinese-speaking actor ran Cairn agents on DeepSeek-Flash-Cyber against more than 50 organisations, mainly in Taiwan and Southeast Asia, and breached several, including government systems](../incidents/2026-12/2026-12-09-zscaler-cairn-deepseek-taiwan-southeast-asia.md) | `WEAPON` `EXFIL` | **Critical** | A | ✅ |
| `2026-12-10` | [US Justice Department confirms a breach of a legacy emergency-alert system; Gambit Security says attackers whose ARTEX logs were exposed copied files on 10 December and used AI to study it, which DOJ has not confirmed](../incidents/2026-12/2026-12-10-doj-emergency-alert-system-artex-breach.md) | `WEAPON` `EXFIL` | **High** | B | ✅ |
| `2026-12-11` | [A wave of cyberattacks hits Australian organisations, Woolworths and Australia Post among them; the minister says criminal gangs are using ARTEX, but no victim has been publicly tied to it](../incidents/2026-12/2026-12-11-australia-cyberattack-wave-artex-criminal-gangs.md) | `WEAPON` | **High** | A | ✅ |
| `2026-12-15` | [Anthropic, OpenAI and Meta expose Skala Technologies' deceptive recruitment of foreign job seekers for Russia's war: an automated "Skala bot" posed as a recruiter, and Claude built the CRM and a surveillance app](../incidents/2026-12/2026-12-15-skala-russia-war-recruitment-llm-bot-report.md) | `WEAPON` | Info | A | · |
| `2026-12-15` | [Unit 42 ties ARTEX to Inception, a Com-affiliated extortion brand: the agentic framework was used to obtain data that Inception then used to extort at least one victim](../incidents/2026-12/2026-12-15-unit42-inception-com-extortion-artex.md) | `WEAPON` `EXFIL` | **High** | B | ✅ |
| `2026-12-16` | [CSG takes its billing and CSG Forte payment systems offline after what it believes was an "AI-assisted cyberattack"; US counties, utilities and rent platforms lose payment and billing services](../incidents/2026-12/2026-12-16-csg-forte-payments-ai-assisted-cyberattack.md) | `WEAPON` | **High** | B | ✅ |
| `2026-12-16` | [Swedish e-commerce platform Norce says AI agents were behind a breach that exposed order data at about thirty online shops, including Babyshop and Lekmer; it publishes no evidence for the AI claim](../incidents/2026-12/2026-12-16-norce-ecommerce-platform-ai-agent-breach.md) | `WEAPON` `EXFIL` `CRED` | **High** | A | ✅ |
| `2026-12-16` | [Taiwan's digital ministry says hackers used AI tools to bypass identity checks on its MyData platform and may have taken household registration data of 458,986 households; it has published no evidence for the AI claim](../incidents/2026-12/2026-12-16-taiwan-mydata-household-data-ai-tools.md) | `WEAPON` `EXFIL` | **High** | A | ✅ |
| `2026-12-17` | ★ [Ivanti takes its whole ITSM cloud offline after an automated attack it attributes to AI tooling including ARTEX; Storm-3429 used the customer credentials stored there to enter Microsoft Entra tenants and read mailboxes](../incidents/2026-12/2026-12-17-ivanti-itsm-storm-3429-artex-entra-credentials.md) | `WEAPON` `CRED` `EXFIL` | **Critical** | A | ✅ |
| `2026-12-18` | [Carnegie Mellon University restricts remote access to campus computing after what it calls an "AI-assisted attack"; it infers AI use from the attack's speed and persistence methods and reports no evidence of data theft](../incidents/2026-12/2026-12-18-carnegie-mellon-ai-assisted-attack.md) | `WEAPON` | Medium | A | ✅ |
| `2026-12-20` | [Orlando Health takes IT systems offline after a cyberattack it attributes to the AI hacking tool ARTEX; staff return to paper charts, some surgeries are delayed and Epic health records are still down a week later](../incidents/2026-12/2026-12-20-orlando-health-artex-hospital-outage.md) | `WEAPON` | **High** | A | ✅ |
| `2026-12-20` | [Censys: a Russian-language operator used the AI penetration-testing agent PentestCode to swap downloads for malware on five game and software sites, including Vimm's Lair, which shut off its downloads](../incidents/2026-12/2026-12-20-pentestcode-download-sites-hijack.md) | `WEAPON` `SUPPLY` `EXFIL` | **High** | B | ✅ |
| `2026-12-20` | [Wyoming declares a state of emergency after attacks on state web servers that its technology chief says were AI-assisted; some personal information was taken](../incidents/2026-12/2026-12-20-wyoming-state-servers-ai-assisted-attacks.md) | `WEAPON` `EXFIL` | **High** | A | ✅ |
| `2026-12-21` | [France's cyber crisis centre (C4) tells organisations to be able to cut systems off from the internet without delay, citing incidents tied to AI-agent attack tools](../incidents/2026-12/2026-12-21-france-c4-agentic-offensive-environments-note.md) | `GOV` `WEAPON` | Info | A | · |
| `2026-12-21` | [HelloFresh says intruders used "AI powered methods" to reach customer information across its brands; names, addresses and order details may be exposed, and the number of people is not disclosed](../incidents/2026-12/2026-12-21-hellofresh-ai-powered-breach.md) | `WEAPON` `EXFIL` | **High** | A | ✅ |
| `2026-12-22` | [Cloudflare's report on AI-powered attacks: in one case an intruder went through public preview sites to an unprotected default address and took user sessions; calls to its response unit rose 3,000%, from an undisclosed base](../incidents/2026-12/2026-12-22-cloudflare-react-ai-powered-attacks-report.md) | `WEAPON` `EXFIL` `CRED` | Info | B | · |
| `2026-12-22` | [Korea Customs Service says a hack it judges to have used AI exposed data of about 860,000 travellers from its customs-declaration site; it has published no basis for the AI judgement](../incidents/2026-12/2026-12-22-korea-customs-declaration-site-ai-hack.md) | `WEAPON` `EXFIL` | **High** | A | ✅ |
| `2026-12-23` | [Microsoft reads attackers' own chats with their AI agents on hundreds of exposed servers: one CyberStrikeAI setup went after 25 financial hostnames for about $30, and an ARTEX task summary claims 19.25 million records exported in nine minutes](../incidents/2026-12/2026-12-23-microsoft-attacker-agent-conversations.md) | `WEAPON` `EXFIL` | Info | A | · |
| `2026-12-24` | [Thieves send forged payment orders through the direct links between Chinese companies' finance systems and banks; the Ministry of Public Security says hackers used AI tools but publishes no evidence, and the payment association contradicts reports that payment institutions' ports were breached](../incidents/2026-12/2026-12-24-china-bank-enterprise-direct-link-ai-attacks.md) ⚠️ | `WEAPON` | **High** | B | ✅ |
| `2026-12-24` | [PaperCut says then-unpatched flaws in its NG and MF print servers were exploited with what it calls "complex AI generated multi-step attacks"; Anthropic's security lab detected the activity, and fixes for seven CVEs are out](../incidents/2026-12/2026-12-24-papercut-ai-generated-exploit-chain-zero-days.md) | `WEAPON` | **High** | A | ✅ |
| `2026-12-27` | [Singapore's police and Cyber Security Agency say AI attack frameworks, "particularly ARTEX", were used in the recent series of data breaches in Singapore; they do not say which breaches](../incidents/2026-12/2026-12-27-singapore-police-csa-artex-breaches.md) | `WEAPON` `EXFIL` | **High** | A | ✅ |
<!-- END:incidents -->

---

[← All topics](../README.md) · [Archive index](../README.md)
