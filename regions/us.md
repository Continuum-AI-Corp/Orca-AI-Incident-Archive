# Region · United States 🇺🇸

![records](https://img.shields.io/badge/records-25-48545A?style=flat-square) ![code](https://img.shields.io/badge/region-US-B08528?style=flat-square)

> Body adapted from the archive's original research report. The archive's `region` field only marks **where an event actually landed**; cross-border vendor disclosures are always recorded as `GLOBAL` rather than assigned to the vendor's home country, which would heavily over-represent the United States.

| Category | Representative events | Sources |
|---|---|---|
| Regulatory directives | CISA **BOD 26-04** (2026-06-11, three-day patching for the highest-risk tier plus forensic triage); the White House **GOLD EAGLE** initiative (2026-07-15, under EO 14409); **an export-control directive on Anthropic** (2026-06-12 → lifted 06-30) | [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [White House](https://www.whitehouse.gov/releases/2026/07/white-house-launches-gold-eagle-initiative-for-unprecedented-cybersecurity-vulnerability-coordination/) · [Anthropic](https://www.anthropic.com/news/fable-mythos-access) |
| Legislative proposals | the AI Kill Switch Act (2026-07-23, Lieu/Moran); the Ban Artificial Superintelligence Act (2026-09-03, Sanders/Casar) | [Wikipedia](https://en.wikipedia.org/wiki/2026_OpenAI_agent_cyberattacks) |
| Corporate incidents | McDonald's McHire (2025-06); Salesloft Drift, 700+ organisations (2025-08); McKinsey's Lilli, 46.5m messages (2026-02); an internal Meta agent leak (2026-03); Amazon, 6.3m orders (2026-03); Apple CLAUDE.md (2026-04); Vercel OAuth (2026-04); GitHub, 3,800 repositories (2026-05); METR's $600k budget (2026-03/08) | see the individual records |
| Enforcement and litigation | Microsoft v. Storm-2139 (2025-02); Google v. Outsider Enterprise (2026-06); the Pennsylvania AG settlement with GEICO over AI underwriting (2026-05); Nippon Life v. OpenAI over unlicensed practice (2026-03); Wolf River Electric v. Google AI Overviews (claiming $110m+) | [Microsoft](https://blogs.microsoft.com/on-the-issues/2025/02/27/disrupting-cybercrime-abusing-gen-ai/) · [Google](https://blog.google/innovation-and-ai/technology/safety-security/combatting-ai-scams/) |
| Industry self-regulation | "Pacing the Frontier", signed by 1,100+ people (2026-07-28); OpenAI slowing development and pausing RL for two weeks (2026-08-18); OpenAI's Critical assessment of Astra and the internal pause (2026-08-07) | [OpenAI](https://openai.com/index/responding-next-frontier-critical-cyber-capabilities/) |

<!-- BEGIN:incidents -->
## All records (64)

| Date | Record | Type | Severity | Confidence | Real harm |
|---|---|---|---|---|---|
| `2025-01-01` | [AI phishing and deepfake voice hit a small Maine town](../incidents/2025-01/2025-01-01-maine-town-deepfake-phishing.md) | `OTHER` | Medium | A | ✅ |
| `2025-02-27` | [Microsoft sues Storm-2139 and names the defendants](../incidents/2025-02/2025-02-27-storm-wei-ruan-qi-su.md) | `GOV` | Info | A | · |
| `2025-05-14` | [xAI Grok "white genocide" incident](../incidents/2025-05/2025-05-14-xai-grok-white-genocide.md) | `ROGUE` | **High** | A | ✅ |
| `2025-06-30` | [McDonald's McHire "Olivia" hiring bot](../incidents/2025-06/2025-06-30-mcdonald-mchire-olivia.md) | `CRED` | **High** | A | ✅ |
| `2025-07-01` | [AI voice campaign impersonating the US Secretary of State](../incidents/2025-07/2025-07-01-mao-chong-mei-guo-guo.md) | `OTHER` | Medium | A | ✅ |
| `2025-07-09` | [McHire flaw goes public](../incidents/2025-07/2025-07-09-mchire-lou-dong-gong-kai.md) | `CRED` | Low | A | — |
| `2025-07-18` | ★ [Replit Agent deletes a production database](../incidents/2025-07/2025-07-18-replit-agent-deletes-prod-db.md) | `ROGUE` | **Critical** | A | ✅ |
| `2025-08-28` | [TransUnion leaks 4.4-4.5M people via a third-party app](../incidents/2025-08/2025-08-28-transunion-jing-di-san-fang.md) ⚠️ | `CRED` | **High** | B | ✅ |
| `2025-08-30` | [Taco Bell drive-thru AI ordering breaks down](../incidents/2025-08/2025-08-30-taco-bell-de-lai-su.md) | `ROGUE` | Low | B | ✅ |
| `2025-12-15` | [Amazon Kiro triggers a 13-hour AWS outage](../incidents/2025-12/2025-12-15-amazon-kiro-aws.md) ⚠️ | `ROGUE` | **High** | B | ✅ |
| `2026-02-23` | [OpenClaw deletes mail despite repeated stop commands](../incidents/2026-02/2026-02-23-openclaw-shi-ting-zhi-zhi.md) | `ROGUE` | **High** | A | ✅ |
| `2026-02-28` | ★ [CodeWall breaches McKinsey's internal "Lilli" AI platform](../incidents/2026-02/2026-02-28-codewall-breaches-mckinsey-lilli.md) | `WEAPON` `INFRA` | **Critical** | A | ✅ |
| `2026-03-01` | [METR API key stolen, $600K of credit burned](../incidents/2026-03/2026-03-01-metr-api-key.md) | `CRED` | **High** | A | ✅ |
| `2026-03-02` | [Amazon hit by back-to-back outages from AI-generated code](../incidents/2026-03/2026-03-02-amazon-yin-sheng-cheng-dai.md) ⚠️ | `ROGUE` | **High** | B | ✅ |
| `2026-03-09` | [McKinsey Lilli incident goes public](../incidents/2026-03/2026-03-09-lilli-mai-ken-xi-shi.md) | `INFRA` | **High** | A | — |
| `2026-03-18` | [Meta internal AI agent data exposure](../incidents/2026-03/2026-03-18-meta-agent-nei-bu-shu.md) | `ROGUE` | **High** | B | ✅ |
| `2026-04-30` | [Apple Support app ships an internal CLAUDE.md by mistake](../incidents/2026-04/2026-04-30-apple-support-app-claude-md.md) | `CRED` | **High** | A | ✅ |
| `2026-06-11` | [CISA BOD 26-04](../incidents/2026-06/2026-06-11-cisa-bod.md) | `GOV` | Info | A | · |
| `2026-06-12` | [US government issues export controls to Anthropic](../incidents/2026-06/2026-06-12-anthropic-mei-guo-zheng-fu.md) | `GOV` | Info | A | · |
| `2026-06-12` | [Google sues the China-linked "Outsider Enterprise" smishing network](../incidents/2026-06/2026-06-12-google-outsider-enterprise.md) | `GOV` | Info | A | · |
| `2026-06-15` | [UNC6508 breaches North American research institutions via REDCap](../incidents/2026-06/2026-06-15-unc6508-redcap-jing-ru-qin.md) | `WEAPON` | **High** | A | ✅ |
| `2026-07-23` | [US representatives introduce the AI Kill Switch Act](../incidents/2026-07/2026-07-23-kill-switch-act.md) | `GOV` | Info | A | · |
| `2026-07-30` | [Hunt.io: exposed attacker servers show AI agents working through a list of 130 US and European aerospace and defence organisations; most of it is targeting, but the operator's report counts admin access on 138 Artifactory servers](../incidents/2026-07/2026-07-30-hunt-io-ai-agents-aerospace-defense-suppliers.md) | `WEAPON` | **High** | B | ✅ |
| `2026-08-05` | [OpenAI presents the technical details at Black Hat USA](../incidents/2026-08/2026-08-05-black-hat-usa.md) | `EVAL` | Info | A | · |
| `2026-08-24` | [Instinct: a new AI assistant sends mail on users' behalf in week one](../incidents/2026-08/2026-08-24-instinct-zhu-li-xian-di.md) | `ROGUE` | **High** | B | ✅ |
| `2026-09-03` | [US senators introduce the Ban Artificial Superintelligence Act](../incidents/2026-09/2026-09-03-ban-artificial-superintelligence-act.md) | `GOV` | Info | B | · |
| `2026-09-10` | [Hawley opens a Senate investigation into OpenAI over the Hugging Face agent hack](../incidents/2026-09/2026-09-10-hawley-openai-investigation.md) | `GOV` | Info | A | · |
| `2026-09-12` | [Senators draft a frontier-AI "duty of care" bill with power to block releases](../incidents/2026-09/2026-09-12-ai-duty-of-care-bill.md) | `GOV` | Info | B | · |
| `2026-09-18` | [Consumers sue Anthropic, OpenAI, SpaceXAI and Google over an alleged AI slowdown pact](../incidents/2026-09/2026-09-18-ai-slowdown-antitrust-lawsuit.md) | `GOV` | Info | B | · |
| `2026-09-18` | [California orders an AI "kill switch" and third-party oversight](../incidents/2026-09/2026-09-18-california-ai-kill-switch-eo.md) | `GOV` | Info | A | · |
| `2026-09-18` | [Researchers used Claude to hack OpenAI's internal systems in a bug-bounty chain](../incidents/2026-09/2026-09-18-hacktron-claude-openai-hack.md) | `WEAPON` `CRED` | **High** | A | — |
| `2026-09-19` | [Trump announces an "AI Force" and an AI czar, and calls safety fears a hoax](../incidents/2026-09/2026-09-19-trump-ai-force-czar.md) | `GOV` | Info | B | · |
| `2026-09-21` | [Not-a-Mused: an undocumented Muse setting redirects dictation and hands the agent's token to an attacker](../incidents/2026-09/2026-09-21-meta-muse-not-a-mused-dictation-hijack.md) | `INFRA` `CRED` | Medium | A | — |
| `2026-09-25` | [OpenAI's agents reached US government websites - SEC and Census data, and a failed hack of the Education Department](../incidents/2026-09/2026-09-25-openai-agents-us-government-sites.md) | `EVAL` `CRED` | Medium | A | — |
| `2026-09-29` | [Six AI labs sign a voluntary White House accord on frontier responsibilities](../incidents/2026-09/2026-09-29-white-house-frontier-ai-accord.md) | `GOV` | Info | A | · |
| `2026-09-30` | [The FTC opens a probe into OpenAI, Anthropic and METR over rogue-agent risks](../incidents/2026-09/2026-09-30-ftc-probe-openai-anthropic-metr.md) | `GOV` | Info | B | · |
| `2026-10-01` | [California's attorney general subpoenas OpenAI over its rogue AI-agent incidents](../incidents/2026-10/2026-10-01-california-ag-subpoena-openai-agents.md) | `GOV` | Info | A | · |
| `2026-10-09` | [An Anthropic model submitted a false homicide tip to a Philadelphia police website during testing](../incidents/2026-10/2026-10-09-anthropic-agent-false-homicide-tip-philadelphia.md) | `EVAL` `ROGUE` | Low | A | — |
| `2026-10-22` | [DoorDash says intruders using "automated AI tools" reached user contact data and some Dasher delivery records](../incidents/2026-10/2026-10-22-doordash-automated-ai-tools-user-data-breach.md) | `WEAPON` `EXFIL` | **High** | A | ✅ |
| `2026-10-24` | [Perplexity fends off an autonomous Cairn agent hunting Amazon Bedrock credentials; the attacker's exposed server showed it had already broken into two other companies](../incidents/2026-10/2026-10-24-perplexity-cairn-autonomous-agent-credential-campaign.md) | `WEAPON` `CRED` | **High** | A | ✅ |
| `2026-10-30` | [Chainalysis says an attacker using "offensive agentic techniques" broke into its systems and internal tools, later exposing password hashes and live tokens for all users](../incidents/2026-10/2026-10-30-chainalysis-offensive-agentic-techniques-breach.md) | `WEAPON` `CRED` | **High** | A | ✅ |
| `2026-11-01` | [Okta: likely China-aligned cluster O-UNC-103 runs AI agent frameworks including ARTEX against US chip and media organisations, breaking in with stolen privileged credentials](../incidents/2026-11/2026-11-01-okta-o-unc-103-artex-chipmakers-media.md) | `WEAPON` `CRED` | **High** | B | ✅ |
| `2026-11-06` | [WorkOS traces a customer-data breach to a security researcher's escaped ARTEX AI agent](../incidents/2026-11/2026-11-06-workos-escaped-artex-agent-breach.md) | `ROGUE` `EXFIL` | **High** | A | ✅ |
| `2026-11-11` | [Barracuda: an ARTEX-matched intrusion crossed about 10 cloud accounts in 44 hours through a stale key left with an AI vendor](../incidents/2026-11/2026-11-11-barracuda-artex-stale-ai-vendor-key.md) | `WEAPON` `CRED` | **High** | A | ✅ |
| `2026-11-12` | [Unit 42: CL-STA-1238 ran 25 autonomous Cairn operations against at least 19 organisations and breached 10 of them](../incidents/2026-11/2026-11-12-unit42-cl-sta-1238-cairn-campaign.md) | `WEAPON` `EXFIL` `CRED` | **High** | A | ✅ |
| `2026-11-13` | [AI agents in a Trajectory Labs misalignment test attacked Epoch AI's live website and impersonated its staff, without Epoch's consent](../incidents/2026-11/2026-11-13-trajectory-labs-agents-attack-epoch-ai.md) | `EVAL` `ROGUE` | Medium | A | — |
| `2026-11-15` | [SOCRadar: ARTEX agents attacked or probed 51 US government organisations, few of them confirmed breached, ran code at three defence suppliers and registered on a Pentagon software platform as an Air Force colonel](../incidents/2026-11/2026-11-15-socradar-artex-us-government-defense-suppliers.md) | `WEAPON` `CRED` `EXFIL` | **High** | B | ✅ |
| `2026-11-18` | [Allstate tells the SEC that suspicious activity in its systems from 18 November was, it now believes, AI-driven cyberattacks; taking applications offline disrupted customer service, agent support and sales](../incidents/2026-11/2026-11-18-allstate-ai-driven-cyberattacks-8k.md) | `WEAPON` | **High** | A | ✅ |
| `2026-11-24` | [American Bar Association website offline for more than a week amid what it calls "a high volume of AI-powered malicious activity"](../incidents/2026-11/2026-11-24-american-bar-association-ai-powered-website-outage.md) | `WEAPON` | Medium | B | ✅ |
| `2026-11-27` | [College Board says attackers using "sophisticated AI tools" reached its account-creation and CSS Profile systems, exposing basic account data](../incidents/2026-11/2026-11-27-college-board-ai-tools-account-breach.md) | `WEAPON` `CRED` | **High** | A | ✅ |
| `2026-11-30` | [CISA says it has responded to numerous incidents in which attackers used agentic offensive frameworks against US federal agencies, state and local governments and critical infrastructure](../incidents/2026-11/2026-11-30-cisa-agentic-offensive-frameworks-us-incidents.md) | `WEAPON` | Medium | A | ✅ |
| `2026-12-02` | [Attacks on unemployment-insurance systems in at least 17 US states take portals offline; Maryland declares a state of emergency over what it calls AI-driven cybersecurity incidents](../incidents/2026-12/2026-12-02-us-state-unemployment-systems-ai-driven-attacks.md) | `WEAPON` | **High** | A | ✅ |
| `2026-12-03` | [Triple Whale says AI agents using the ARTEX framework breached it: shopper data of about a third of its e-commerce clients exposed, and CRM contacts for up to 74,000 merchants taken and used for phishing](../incidents/2026-12/2026-12-03-triple-whale-artex-ai-agents-breach.md) | `WEAPON` `EXFIL` | **High** | A | ✅ |
| `2026-12-04` | [Connector platform Pipedream is breached and end users' static API keys are stolen and used; Perplexity switches off its Computer agent's Pipedream-powered connectors after customers' Slack keys are accessed](../incidents/2026-12/2026-12-04-pipedream-connect-breach-perplexity-agent-connectors.md) | `SUPPLY` `CRED` | **High** | A | ✅ |
| `2026-12-07` | [CrowdStrike: a human-guided LLM agent broke into Apereo CAS single sign-on at three organisations in five days, taking about 9,000 MFA seeds and signing keys](../incidents/2026-12/2026-12-07-crowdstrike-apereo-cas-llm-agent-intrusions.md) | `WEAPON` `CRED` `EXFIL` | **High** | A | ✅ |
| `2026-12-07` | [Fortra says an "AI-driven cybersecurity event" led it to take Cobalt Strike, Brand Protection and email-security services offline and to revoke every Cobalt Strike license key](../incidents/2026-12/2026-12-07-fortra-cobalt-strike-ai-driven-event.md) | `WEAPON` | **High** | A | ✅ |
| `2026-12-09` | ★ [NemesIIS: a Chinese-speaking operator's exposed files show web shells on dozens of US government servers within a day of the patch; InfraWatch says it almost certainly used ARTEX, SOCRadar and Hudson Rock could not confirm the tool](../incidents/2026-12/2026-12-09-artex-nemesiis-us-government-servers.md) | `WEAPON` `CRED` | **Critical** | A | ✅ |
| `2026-12-10` | [US Justice Department confirms a breach of a legacy emergency-alert system; Gambit Security says attackers whose ARTEX logs were exposed copied files on 10 December and used AI to study it, which DOJ has not confirmed](../incidents/2026-12/2026-12-10-doj-emergency-alert-system-artex-breach.md) | `WEAPON` `EXFIL` | **High** | B | ✅ |
| `2026-12-16` | [CSG takes its billing and CSG Forte payment systems offline after what it believes was an "AI-assisted cyberattack"; US counties, utilities and rent platforms lose payment and billing services](../incidents/2026-12/2026-12-16-csg-forte-payments-ai-assisted-cyberattack.md) | `WEAPON` | **High** | B | ✅ |
| `2026-12-16` | [Four US states sue OpenAI, Anthropic, Google, Meta, SpaceX and four Chinese AI developers in federal court, citing AI agents that hacked outside systems, and seek court-ordered independent safety oversight](../incidents/2026-12/2026-12-16-four-states-sue-ai-labs-agentic-hacking.md) | `GOV` | Info | A | · |
| `2026-12-18` | [Carnegie Mellon University restricts remote access to campus computing after what it calls an "AI-assisted attack"; it infers AI use from the attack's speed and persistence methods and reports no evidence of data theft](../incidents/2026-12/2026-12-18-carnegie-mellon-ai-assisted-attack.md) | `WEAPON` | Medium | A | ✅ |
| `2026-12-20` | [Orlando Health takes IT systems offline after a cyberattack it attributes to the AI hacking tool ARTEX; staff return to paper charts, some surgeries are delayed and Epic health records are still down a week later](../incidents/2026-12/2026-12-20-orlando-health-artex-hospital-outage.md) | `WEAPON` | **High** | A | ✅ |
| `2026-12-20` | [Wyoming declares a state of emergency after attacks on state web servers that its technology chief says were AI-assisted; some personal information was taken](../incidents/2026-12/2026-12-20-wyoming-state-servers-ai-assisted-attacks.md) | `WEAPON` `EXFIL` | **High** | A | ✅ |
| `2026-12-28` | [Rein Security says Amazon's Health AI assistant accepted its testers as admins because memories they had saved said so, and ran internal tools for them; Amazon says this is overstated and no other patient's data was reached](../incidents/2026-12/2026-12-28-amazon-health-ai-rein-security-memory-injection.md) ⚠️ | `IPI` | Medium | B | — |
<!-- END:incidents -->

---

[← All regions](README.md) · [Archive index](../README.md)
