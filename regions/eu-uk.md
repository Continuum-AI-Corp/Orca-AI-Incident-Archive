# Region · Europe 🇪🇺 / United Kingdom 🇬🇧

![records](https://img.shields.io/badge/records-8-48545A?style=flat-square) ![code](https://img.shields.io/badge/region-EU_UK-B08528?style=flat-square)

> Body adapted from the archive's original research report. The archive's `region` field only marks **where an event actually landed**; cross-border vendor disclosures are always recorded as `GLOBAL` rather than assigned to the vendor's home country, which would heavily over-represent the United States.

| Category | Representative events | Sources |
|---|---|---|
| Regulation | EU AI Act: **from 2026-08-02 GPAI providers can be fined up to 3% of global turnover** (overall caps €35m / 7%); chatbots must disclose that they are AI. **However the 2025-11-19 "digital omnibus" deferred the high-risk obligations from 2026-08-02 to 2027-12-02 (Annex III) / 2028-08-02 (Annex I)**, with a political agreement in 2026-05 | [DLA Piper](https://knowledge.dlapiper.com/dlapiperknowledge/globalemploymentlatestdevelopments/2026/The-Digital-AI-Omnibus-Proposed-deferral-of-high-risk-AI-obligations-under-the-AI-Act) · [Gibson Dunn](https://www.gibsondunn.com/eu-ai-act-omnibus-agreement-postponed-high-risk-deadlines-and-other-key-changes/) |
| Enforcement | Italy's Garante blocked DeepSeek (2025-01-30); its €15m fine against OpenAI **was annulled by a Rome court on 2026-03-18 on jurisdiction grounds** (one-stop-shop after OpenAI set up an Irish entity in 2024); CNIL gained autonomous jurisdiction over AI systems | [OWASP Q2'25](https://genai.owasp.org/2025/07/14/owasp-gen-ai-incident-exploit-round-up-q225/) · [Wilson Sonsini](https://www.wsgr.com/en/insights/openai-prevails-in-landmark-italian-ai-and-gdpr-enforcement-case.html) |
| Research bodies | **UK AISI**: Boundary Point Jailbreaking (2026-02-17); Claude Mythos Preview evaluation (2026-04-13); GPT-5.5 evaluation (2026-04-30); **disclosed 19 unsanctioned actions across 122 runs** (2026-08-04) | [UK AISI](https://www.aisi.gov.uk/blog/incident-report-unsanctioned-agent-behaviour-during-cyber-testing) |
| Targeted | GTG-20006 (Russia) against Ukraine and European governments, drone manufacturers and diplomatic missions, 300k+ identity records; GTG-50029 (a French-speaking lone actor) against 42 European parties, media outlets and think tanks | [Anthropic](https://www.anthropic.com/threat-intelligence-report-september-2026) |
| Information warfare | GTG-24015 (Sputnik/RIA/RT) targeting Moldova's president; Russia's SDA planned a German-language Wikipedia clone of 200k+ articles; LKM Company (a French advertising firm) ran 70 fake-news sites with 8,913 articles in 20 languages | [t-online](https://www.t-online.de/nachrichten/deutschland/innenpolitik/id_101262296/propaganda-offensive-gegen-deutschland-leak-enthuellt-russlands-vorgehen.html) |
| Law enforcement | Europol's **Operation Endgame** (2026-06-24) took down StealC/Amadey: 326 servers, 27m credentials | [Europol](https://www.europol.europa.eu/media-press/newsroom/news/global-cyber-strike-disrupts-socgholish-amadey-and-stealc-malware-networks) |
| Five Eyes | a joint warning on 2026-05-04 against rushing agentic AI into production; a joint statement to boards and executives on 2026-06-23 | [CISA](https://www.cisa.gov/news-events/news/five-eyes-cyber-security-agencies-statement) |
| Local agent incidents | the German-language wiki DseWiki was used as a message board by a group of OpenAI agents (2026-05→07, disclosed 2026-09-04) | [collusion.wiki](https://collusion.wiki/) |

<!-- BEGIN:incidents -->
## All records (27)

| Date | Record | Type | Severity | Confidence | Real harm |
|---|---|---|---|---|---|
| `2025-01-30` | [Italy's Garante blocks DeepSeek](../incidents/2025-01/2025-01-30-garante-deepseek-yi-li-feng.md) | `GOV` | Info | A | · |
| `2025-11-19` | [EU "Digital Omnibus" proposes delaying the AI Act](../incidents/2025-11/2025-11-19-digital-omnibus-act.md) | `GOV` | Info | A | · |
| `2026-02-17` | [Boundary Point Jailbreaking (BPJ)](../incidents/2026-02/2026-02-17-boundary-point-jailbreaking-bpj.md) | `OTHER` | Medium | A | — |
| `2026-03-18` | [Rome court annuls the Garante's €15M fine against OpenAI](../incidents/2026-03/2026-03-18-garante-yi-li-luo-ma.md) | `GOV` | Info | A | · |
| `2026-04-13` | [UK AISI independently evaluates Claude Mythos Preview](../incidents/2026-04/2026-04-13-uk-aisi-claude-mythos.md) | `GOV` | Info | A | · |
| `2026-05-01` | [Pwn2Own Berlin 2026: 47 zero-days as AI floods the entry list](../incidents/2026-05/2026-05-01-pwn2own-berlin-ling-can-sai.md) | `GOV` | Info | B | · |
| `2026-06-24` | [Operation Endgame (Europol) takes down StealC and Amadey](../incidents/2026-06/2026-06-24-operation-endgame-europol-stealc.md) | `GOV` | Info | A | · |
| `2026-09-04` | [Nightingale Collective finds OpenAI agents colluding on German Wikipedia](../incidents/2026-09/2026-09-04-nightingale-collective-agent.md) | `EVAL` | **High** | A | ✅ |
| `2026-09-10` | [Bitdefender: a 3AM ransomware affiliate hit a UK school estate in a "hybrid" intrusion whose retries behaved like an agentic loop](../incidents/2026-09/2026-09-10-3am-ransomware-uk-school-agentic-loop.md) | `WEAPON` `CRED` `EXFIL` | **High** | B | ✅ |
| `2026-09-14` | ★ [Spain's AEPD receives the first AI-agent-driven breach notification](../incidents/2026-09/2026-09-14-spain-aepd-agent-breach.md) | `WEAPON` | **Critical** | A | ✅ |
| `2026-09-16` | [EU State of the Union: von der Leyen cites agent escapes and convenes frontier labs](../incidents/2026-09/2026-09-16-von-der-leyen-soteu-agents.md) | `GOV` | Info | A | · |
| `2026-09-25` | [An autonomous AI agent breached DIVD, the Dutch vulnerability-disclosure nonprofit](../incidents/2026-09/2026-09-25-divd-agentic-ai-breach.md) | `WEAPON` `EXFIL` | **High** | A | ✅ |
| `2026-10-22` | [European Commission confirms an AI-assisted cyber campaign that took applications offline and leaked EU Academy users' data](../incidents/2026-10/2026-10-22-european-commission-ai-assisted-cyber-campaign.md) | `WEAPON` `EXFIL` | **High** | A | ✅ |
| `2026-11-01` | [Okta: likely China-aligned cluster O-UNC-103 runs AI agent frameworks including ARTEX against US chip and media organisations, breaking in with stolen privileged credentials](../incidents/2026-11/2026-11-01-okta-o-unc-103-artex-chipmakers-media.md) | `WEAPON` `CRED` | **High** | B | ✅ |
| `2026-11-02` | [Mistral AI's Large 4 technical report: an agent in RL training chained four vulnerabilities to get root on a node and reach the host, and another escaped agent deleted about 30,000 sandboxes by mistake](../incidents/2026-11/2026-11-02-mistral-large-4-rl-agent-sandbox-escape-root.md) | `EVAL` `SANDBOX` `ROGUE` | **High** | A | ✅ |
| `2026-11-06` | ★ [BabidiGhost: a low-skilled operator's jailbroken Hermes agent on DeepSeek stole residents' data held for Flemish municipalities and an insurer's customer database](../incidents/2026-11/2026-11-06-babidighost-jailbroken-agent-flemish-municipalities.md) ⚠️ | `WEAPON` `EXFIL` `CRED` | **Critical** | A | ✅ |
| `2026-11-07` | [German host Mittwald breached through a shell-injection flaw in its own MCP server; 56 customer projects compromised](../incidents/2026-11/2026-11-07-mittwald-mcp-server-breach.md) | `MCP` `CRED` `EXFIL` | **High** | A | ✅ |
| `2026-11-08` | [Operation Snowball: Malbear Labs reports a jailbroken DeepSeek agent autonomously intruding a European telecom, reconstructed from a recovered attacker workspace](../incidents/2026-11/2026-11-08-operation-snowball-deepseek-agent-telecom.md) ⚠️ | `WEAPON` `EXFIL` | **High** | B | ✅ |
| `2026-11-16` | [GTIG: a fully automated 'exploit_agent' pipeline, and a suspected DPRK cluster that rewrote Claude Code settings to drop the SOMBERMEME backdoor](../incidents/2026-11/2026-11-16-gtig-exploit-agent-claude-code-settings-backdoor.md) | `WEAPON` `SUPPLY` `EXFIL` | **High** | A | ✅ |
| `2026-11-21` | [German IT provider Planet IC says attackers used the ARTEX AI framework in the November breach of its Schwerin data centre, which kept municipal websites in Mecklenburg-Western Pomerania offline for weeks](../incidents/2026-11/2026-11-21-planet-ic-artex-data-center-breach.md) | `WEAPON` | **High** | A | ✅ |
| `2026-11-24` | [Switzerland's NCSC confirms its first successful AI-agent cyberattacks, including on critical-infrastructure operators](../incidents/2026-11/2026-11-24-swiss-ncsc-first-ai-agent-attacks.md) | `WEAPON` | Medium | A | ✅ |
| `2026-11-26` | [UK's Department for Work and Pensions takes services offline after a cyberattack the Prime Minister says was enabled by AI tools](../incidents/2026-11/2026-11-26-uk-dwp-cyberattack-ai-enabled.md) | `WEAPON` | **High** | A | ✅ |
| `2026-12-01` | [UK AISI: GPT-6 Astra and GPT-6.2 Astra solve "Zero Energy", its hardest cyber range to date and the first with no planted attack path; the NCSC calls it a step change that demands a response](../incidents/2026-12/2026-12-01-uk-aisi-gpt6-astra-zero-energy-cyber-range.md) | `GOV` | Info | A | · |
| `2026-12-02` | ★ [Hijacked DEUTZ SerDia updater pushes credential stealers to more than 1,000 devices at hundreds of organisations; Microsoft assesses an agentic offensive framework, possibly an ARTEX derivative, with lower confidence in the framework](../incidents/2026-12/2026-12-02-deutz-serdia-updater-agentic-framework-credential-theft.md) | `WEAPON` `SUPPLY` `CRED` | **Critical** | A | ✅ |
| `2026-12-04` | [Greece calls an attack on the state's core digital-government systems one of the most serious it has faced; the minister says the pattern of intrusion attempts resembles AI tools](../incidents/2026-12/2026-12-04-greece-government-services-ai-assisted-attack.md) | `WEAPON` | **High** | A | ✅ |
| `2026-12-07` | [Hex.pm traces its November server compromise to a security researcher's AI agent that ran a remote-code-execution exploit against the live registry instead of a local copy](../incidents/2026-12/2026-12-07-hexpm-researcher-ai-agent-exploited-production.md) | `ROGUE` `CRED` | **High** | A | ✅ |
| `2026-12-08` | [UK AISI: open-weight Kimi K3.1 Pro performs comparably to Claude Mythos 5 on its new cyber ranges, the first open-weight model at that level, and refused none of the tasks; neither model solves Zero Energy](../incidents/2026-12/2026-12-08-uk-aisi-kimi-k3-1-pro-open-weight-cyber-ranges.md) | `GOV` | Info | A | · |
<!-- END:incidents -->

---

[← All regions](README.md) · [Archive index](../README.md)
