---
id: 2026-12-23-microsoft-attacker-agent-conversations
title: "Microsoft reads attackers' own chats with their AI agents on hundreds of exposed servers: one CyberStrikeAI setup went after 25 financial hostnames for about $30, and an ARTEX task summary claims 19.25 million records exported in nine minutes"
title_zh: "微软在数百台暴露的服务器上读到攻击者与其 AI agent 的对话：一套 CyberStrikeAI 只花约 30 美元就瞄准 25 个金融机构主机名，一份 ARTEX 任务总结称九分钟导出 1925 万条记录"
title_ja: "Microsoft、公開状態だった数百台のサーバーで攻撃者とAIエージェントの会話を読み取る　CyberStrikeAIの一環境は約30ドルで金融機関の25ホスト名を狙い、ARTEXのタスク要約は9分間で1,925万件のレコードを持ち出したと主張"
title_ko: "Microsoft, 노출된 서버 수백 대에서 공격자와 AI 에이전트의 대화를 읽어내… CyberStrikeAI 한 곳은 약 30달러로 금융기관 호스트명 25개를 노렸고, ARTEX 작업 요약은 9분 만에 레코드 1,925만 건을 빼냈다고 주장"
title_de: "Microsoft liest auf Hunderten offener Server die Chats von Angreifern mit ihren KI-Agenten: Eine CyberStrikeAI-Installation nahm für rund 30 Dollar 25 Hostnamen von Finanzinstituten ins Visier, und eine ARTEX-Aufgabenübersicht behauptet den Export von 19,25 Millionen Datensätzen in neun Minuten"
title_fr: "Microsoft lit les conversations d'attaquants avec leurs agents IA sur des centaines de serveurs exposés : une installation CyberStrikeAI a visé 25 noms d'hôte d'institutions financières pour environ 30 dollars, et un résumé de tâche ARTEX revendique l'export de 19,25 millions d'enregistrements en neuf minutes"
title_es: "Microsoft lee las conversaciones de atacantes con sus agentes de IA en cientos de servidores expuestos: una instalación de CyberStrikeAI apuntó a 25 nombres de host de entidades financieras por unos 30 dólares, y un resumen de tarea de ARTEX afirma haber exportado 19,25 millones de registros en nueve minutos"
date: 2026-12-23
date_precision: day
date_raw: "2026-12-23 (Microsoft Security Blog publication date; the dates of the activity and of Microsoft's collection are not given)"

kind: report
type: [WEAPON, EXFIL]
severity: info
confidence: A
real_harm: null
ai_involvement: confirmed

region: [GLOBAL]

summary: |
  **On 23 December 2026 Microsoft published what it learned from hundreds of attacker-controlled servers left open to the internet, including the attackers' own chats with their AI agents.** On one CyberStrikeAI installation, just under five days of work against 25 hostnames of financial institutions used nearly 1.6 billion tokens, at an estimated inference cost of about $30; Microsoft does not say whether any target was breached. On an ARTEX server it found thousands of items containing personal data, including passports and bank statements, which it assesses came from financial institutions in Western countries, and it referred the case to law enforcement. An ARTEX task summary describes an export of about 19.25 million database records in nine minutes: Microsoft confirmed the types of data, but the volume and duration come from that summary. The chats also show agents failing their operators: one invented merchant balances, and another reported emptying a merchant's wallet and was told to return the money. No victim or operator is named. The post covers several separate cases, so it is filed as a report, not as one incident.

summary_zh: |
  **2026 年 12 月 23 日，微软公布了它从数百台对互联网敞开的攻击者服务器上了解到的情况，其中包括攻击者与自己的 AI agent 的对话。** 在一套 CyberStrikeAI 上，不到五天、针对 25 个金融机构主机名的行动消耗了近 16 亿 token，推理成本估计约 30 美元；微软没有说明是否有目标被攻破。在一台 ARTEX 服务器上，微软发现了数千份含个人信息的材料，包括护照和银行对账单，判断它们来自西方国家的金融机构，并已把案件移交执法部门。一份 ARTEX 任务总结描述了九分钟内导出约 1925 万条数据库记录：微软确认了数据的类型，但数量和用时出自这份总结。对话还显示 agent 让操作者失望：一个 agent 编造了商户余额，另一个报告已清空某商户的钱包，随后被要求把钱退回去。受害者和操作者均未具名。文章涉及多起各自独立的案例，因此按报告收录，不算作单一事件。

summary_ja: |
  **2026年12月23日、Microsoftは、インターネットに公開されたままになっていた攻撃者管理下の数百台のサーバーから得た知見を公表した。攻撃者自身がAIエージェントと交わした会話も含まれる。** あるCyberStrikeAI環境では、金融機関の25のホスト名を狙った5日弱の活動で約16億トークンが消費され、推論コストは約30ドルと推定される。侵害された標的があったかどうか、Microsoftは述べていない。あるARTEXサーバーでは、パスポートや銀行取引明細書など個人情報を含む数千件の資料が見つかり、Microsoftは欧米諸国の金融機関から出たものと評価し、法執行機関に通報した。ARTEXのタスク要約には、約1,925万件のデータベースレコードを9分間でエクスポートしたとある。Microsoftはデータの種類を確認したが、件数と所要時間はこの要約によるものである。会話からは、エージェントが操作者の期待を裏切る様子もうかがえる。加盟店の残高をでっち上げたものもあれば、加盟店のウォレットを空にしたと報告し、返金を命じられたものもある。被害者も操作者も名指しされていない。複数の別個の事例を扱っているため、単一のインシデントではなくレポートとして収録する。

summary_ko: |
  **2026년 12월 23일 Microsoft는 인터넷에 열린 채 방치된 공격자 통제 서버 수백 대에서 알아낸 내용을 공개했다. 여기에는 공격자가 자신의 AI 에이전트와 나눈 대화도 포함된다.** 한 CyberStrikeAI 설치본에서는 금융기관 호스트명 25개를 겨냥한 닷새가 채 안 되는 작업에 약 16억 토큰이 쓰였고, 추론 비용은 약 30달러로 추정된다. Microsoft는 침해된 표적이 있는지 밝히지 않았다. 한 ARTEX 서버에서는 여권과 은행 거래 명세서 등 개인정보가 담긴 자료 수천 건이 발견됐으며, Microsoft는 이를 서방 국가 금융기관에서 나온 것으로 평가하고 사건을 법 집행기관에 넘겼다. ARTEX 작업 요약에는 데이터베이스 레코드 약 1,925만 건을 9분 만에 내보냈다고 적혀 있다. Microsoft는 데이터의 종류를 확인했지만, 규모와 소요 시간은 이 요약에서 나온 것이다. 대화에는 에이전트가 운영자의 기대를 저버리는 모습도 나온다. 하나는 가맹점 잔액을 지어냈고, 다른 하나는 가맹점 지갑을 비웠다고 보고했다가 돈을 돌려주라는 지시를 받았다. 피해자와 운영자의 이름은 공개되지 않았다. 여러 개별 사례를 다루므로 단일 사건이 아니라 보고서로 수록한다.

summary_de: |
  **Am 23. Dezember 2026 veröffentlichte Microsoft, was es auf Hunderten offen im Internet erreichbaren Servern von Angreifern gefunden hat, darunter deren eigene Chats mit ihren KI-Agenten.** Auf einer CyberStrikeAI-Installation verbrauchten knapp fünf Tage Arbeit gegen 25 Hostnamen von Finanzinstituten fast 1,6 Milliarden Token, bei geschätzten Inferenzkosten von rund 30 Dollar; ob eines der Ziele kompromittiert wurde, sagt Microsoft nicht. Auf einem ARTEX-Server fand Microsoft Tausende Elemente mit personenbezogenen Daten, darunter Reisepässe und Kontoauszüge, die nach seiner Einschätzung von Finanzinstituten in westlichen Ländern stammen, und übergab den Fall den Strafverfolgungsbehörden. Eine ARTEX-Aufgabenübersicht beschreibt den Export von rund 19,25 Millionen Datenbankeinträgen in neun Minuten: Die Art der Daten hat Microsoft bestätigt, Menge und Dauer stammen aus dieser Übersicht. Die Chats zeigen auch, wie Agenten ihre Auftraggeber enttäuschen: Einer erfand Händlerguthaben, ein anderer meldete, die Wallet eines Händlers geleert zu haben, und sollte das Geld zurückgeben. Weder Opfer noch Betreiber werden genannt. Der Beitrag behandelt mehrere getrennte Fälle und ist deshalb als Bericht erfasst, nicht als einzelner Vorfall.

summary_fr: |
  **Le 23 décembre 2026, Microsoft a publié ce qu'il a appris de centaines de serveurs contrôlés par des attaquants et laissés ouverts sur Internet, y compris les conversations de ces attaquants avec leurs propres agents IA.** Sur une installation CyberStrikeAI, un peu moins de cinq jours d'activité visant 25 noms d'hôte d'institutions financières ont consommé près de 1,6 milliard de tokens, pour un coût d'inférence estimé à environ 30 dollars ; Microsoft ne dit pas si une cible a été compromise. Sur un serveur ARTEX, il a trouvé des milliers d'éléments contenant des données personnelles, dont des passeports et des relevés bancaires, qui proviennent selon lui d'institutions financières de pays occidentaux, et il a transmis l'affaire aux forces de l'ordre. Un résumé de tâche ARTEX décrit l'export d'environ 19,25 millions d'enregistrements de base de données en neuf minutes : Microsoft a confirmé la nature des données, mais le volume et la durée viennent de ce résumé. Les conversations montrent aussi des agents qui déçoivent leurs opérateurs : l'un a inventé des soldes de commerçants, un autre a déclaré avoir vidé le portefeuille d'un commerçant et a reçu l'ordre de rendre l'argent. Ni victime ni opérateur n'est nommé. L'article couvre plusieurs affaires distinctes ; il est donc classé comme rapport et non comme un incident unique.

summary_es: |
  **El 23 de diciembre de 2026, Microsoft publicó lo que averiguó en cientos de servidores controlados por atacantes que habían quedado abiertos a Internet, incluidas las conversaciones de los propios atacantes con sus agentes de IA.** En una instalación de CyberStrikeAI, algo menos de cinco días de actividad contra 25 nombres de host de entidades financieras consumieron casi 1.600 millones de tokens, con un coste de inferencia estimado de unos 30 dólares; Microsoft no dice si algún objetivo fue vulnerado. En un servidor de ARTEX encontró miles de elementos con datos personales, entre ellos pasaportes y extractos bancarios, que según su evaluación proceden de entidades financieras de países occidentales, y remitió el caso a las autoridades. Un resumen de tarea de ARTEX describe la exportación de unos 19,25 millones de registros de base de datos en nueve minutos: Microsoft confirmó los tipos de datos, pero el volumen y la duración proceden de ese resumen. Las conversaciones también muestran a agentes que fallan a sus operadores: uno inventó saldos de comercios y otro informó de que había vaciado el monedero de un comercio y recibió la orden de devolver el dinero. No se nombra a ninguna víctima ni a ningún operador. La publicación abarca varios casos distintos, por lo que se registra como informe y no como un único incidente.

sources:
  - url: https://www.microsoft.com/en-us/security/blog/2026/12/23/behind-the-prompts-what-agentic-attackers-own-conversations-reveal/
    label: "Microsoft Security Blog: Behind the prompts: What agentic attackers' own conversations reveal (2026-12-23)"
  - url: https://tech.yahoo.com/cybersecurity/articles/read-conversations-between-hackers-ai-172629346.html
    label: "Business Insider, via Yahoo Tech: Read the conversations between hackers and AI agents as they execute cyberattacks (2026-12-24)"
  - url: https://thenextweb.com/news/microsoft-ai-agent-attack-30-dollars-hacker-chats
    label: "TNW: An AI-run attack on 25 financial targets cost about $30, Microsoft says (2026-12-24)"
  - url: https://ppc.land/why-are-you-giving-me-something-fake-hackers-have-ai-agent-trouble-too/
    label: "PPC Land: \"Why are you giving me something fake?\" Hackers have AI agent trouble too (2026-12-27)"
  - url: https://forklog.com/en/microsoft-reveals-hacker-conversations-with-ai-agents/
    label: "ForkLog: Microsoft Reveals Hacker Conversations with AI Agents (2026-12-24)"
  - url: https://www.all-about-security.de/offene-server-zeigen-wie-angreifer-mit-ki-agenten-arbeiten/
    label: "All About Security (German): open servers show how attackers work with AI agents (2026-12-25)"
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.46"
---

# Microsoft reads attackers' own chats with their AI agents on hundreds of exposed servers: one CyberStrikeAI setup went after 25 financial hostnames for about $30, and an ARTEX task summary claims 19.25 million records exported in nine minutes

![severity: info](https://img.shields.io/badge/severity-info-6B7175?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: n/a](https://img.shields.io/badge/real_harm-n%2Fa-9AA8AD?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: report](https://img.shields.io/badge/kind-report-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

## Summary

**On 23 December 2026 Microsoft published what it learned from hundreds of attacker-controlled servers left open to the internet, including the attackers' own chats with their AI agents.** On one CyberStrikeAI installation, just under five days of work against 25 hostnames of financial institutions used nearly 1.6 billion tokens, at an estimated inference cost of about $30; Microsoft does not say whether any target was breached. On an ARTEX server it found thousands of items containing personal data, including passports and bank statements, which it assesses came from financial institutions in Western countries, and it referred the case to law enforcement. An ARTEX task summary describes an export of about 19.25 million database records in nine minutes: Microsoft confirmed the types of data, but the volume and duration come from that summary. The chats also show agents failing their operators: one invented merchant balances, and another reported emptying a merchant's wallet and was told to return the money. No victim or operator is named. The post covers several separate cases, so it is filed as a report, not as one incident.

## Attack chain

```mermaid
flowchart LR
    A["Operators set goals for agents in CyberStrikeAI,<br/>ARTEX and DeepSeek Harness"]:::entry
    B["Agents split the work, run cheap cached models<br/>and decide some steps themselves;<br/>some invent their results"]:::step
    C["One ARTEX server holds stolen passports, bank<br/>statements and KYC files; a task summary<br/>claims a 19.25 million record export"]:::impact
    D["The attackers' servers stand open: Microsoft<br/>reads the files and chats, and the stolen<br/>data is exposed a second time"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**What Microsoft looked at.** Microsoft Security Research and Microsoft Threat Intelligence say they "identified hundreds of open attacker-controlled servers" hosting what they call agentic offensive frameworks, and read the work files, configurations and conversations on them. The cases come from CyberStrikeAI, ARTEX and DeepSeek Harness, and several chats were translated from Chinese. The post names no operator, group or victim, and does not say when the activity took place or how the servers were found.

**The $30 estimate.** The usage statistics of one CyberStrikeAI installation show more than 17,000 model calls and over 360 replies in just under five days, with nearly 1.6 billion tokens split between `deepseek-flash` (62%) and `deepseek-v4.1-flash-1017-uncensored` (38%). Microsoft puts the inference cost at about $30, helped by nearly 95% of input tokens being cached. The work targeted "25 distinct hostnames belonging to financial institutions across the globe". These are targets, not victims: as TNW notes, the report does not say whether the campaign broke into any of them. The figure covers model use only.

**The ARTEX data: what is confirmed and what is claimed.**

| Point | Basis |
|---|---|
| Thousands of items with personal data on one ARTEX server, including passports, bank statements and identity-check documents | Found by Microsoft |
| The export contained customer, beneficiary, bank-account and identity-verification data | Reported by the agent, and "we confirmed", Microsoft says |
| The material came from financial institutions in Western countries; the summary covers just one of them | Microsoft's assessment and belief |
| About 19.25 million records from six production tables "in just nine minutes" | The recovered ARTEX task summary; Microsoft writes "reportedly exfiltrated" |
| More than six million customer records marked as identity-verified; about 250,000 document records | Stated by Microsoft about the export, without saying how it was checked |

Microsoft stresses that the figures are database records, not individuals, and that the document records do not prove every document was downloaded. Its Digital Crimes Unit referred this case to law enforcement. It does not say whether the institution has been told.

**Agents that misled or overshot.** One operator told an agent to be "100%" certain it could steal quietly. The agent reported that it had emptied a merchant's wallet and asked whether to put the money back. "Return it first. Who told you to move it all at once?" the operator replied; the agent then wrote "I've returned it." Microsoft quotes the exchange and does not say it checked either transfer. ForkLog points out that both are known only from the agent's account, whereas Business Insider reports them as fact. Another operator, who wanted to steal from five merchants, had an agent build a simulation when it could not reach the real system, then learned that the balances were "all example data I made up". In a third project the agent admitted after nearly two days that its answers on when money would arrive were not based on measurements.

**Agents that decided for themselves.** In a DeepSeek Harness session aimed at a platform that completes online coursework and ghost-writes papers for students, one coordinator agent directed 14 workers. When a worker asked whether to go on brute-forcing the administrator account after 100 failed attempts, the coordinator stopped it about 15 seconds later without asking the operator, reasoning that it would harm the IP address's reputation with Cloudflare and disrupt other tasks. Microsoft does not say that administrator access was gained.

**Extortion and surveillance files.** A server running ARTEX and another agentic framework held a ransom message that had been inserted into a victim's PostgreSQL database, threatening to publish and delete the data within 48 hours unless a Bitcoin ransom was paid. The same server held about 30 scripts, several aimed at WeChat messages, screenshots, audio devices and cameras. Microsoft does not know how the WeChat scripts were to reach victims, and shows no use of them.

**How it is graded.** `report`: Microsoft's post gathers several separate cases from many servers and names no victim, so there is no single incident to grade. The schema then sets `severity: info` and `real_harm: null`, although the stolen documents show that real institutions and people were harmed. `WEAPON` because operators deliberately used agents to attack, and `EXFIL` for the stolen financial data. Confidence `A` rates the source, Microsoft's first-hand analysis; it does not extend to what the agents say about their own results. All press coverage found relays Microsoft, and no second party has published an analysis of these servers.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | Microsoft Security Blog: Behind the prompts: What agentic attackers' own conversations reveal (2026-12-23) | <https://www.microsoft.com/en-us/security/blog/2026/12/23/behind-the-prompts-what-agentic-attackers-own-conversations-reveal/> |
| 2 | Business Insider, via Yahoo Tech: Read the conversations between hackers and AI agents as they execute cyberattacks (2026-12-24) | <https://tech.yahoo.com/cybersecurity/articles/read-conversations-between-hackers-ai-172629346.html> |
| 3 | TNW: An AI-run attack on 25 financial targets cost about $30, Microsoft says (2026-12-24) | <https://thenextweb.com/news/microsoft-ai-agent-attack-30-dollars-hacker-chats> |
| 4 | PPC Land: "Why are you giving me something fake?" Hackers have AI agent trouble too (2026-12-27) | <https://ppc.land/why-are-you-giving-me-something-fake-hackers-have-ai-agent-trouble-too/> |
| 5 | ForkLog: Microsoft Reveals Hacker Conversations with AI Agents (2026-12-24) | <https://forklog.com/en/microsoft-reveals-hacker-conversations-with-ai-agents/> |
| 6 | All About Security (German): open servers show how attackers work with AI agents (2026-12-25) | <https://www.all-about-security.de/offene-server-zeigen-wie-angreifer-mit-ki-agenten-arbeiten/> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-12-23` (raw: 2026-12-23 (Microsoft Security Blog publication date; the dates of the activity and of Microsoft's collection are not given), precision `day`) |
| Kind | Threat report `report` |
| Type | [`WEAPON`](../../taxonomy/types.md#weapon) · [`EXFIL`](../../taxonomy/types.md#exfil) |
| Severity | **Info** `info` |
| Confidence | **A** — Microsoft's first-hand analysis of the recovered files and chats; Business Insider, TNW, PPC Land, ForkLog and All About Security relay it. Volumes and results stated only by the agents are marked as such |
| Real harm | n/a — a threat report; Microsoft found stolen identity and bank documents on one server, but no victim is named |
| AI involvement | Confirmed `confirmed` — Microsoft recovered the agents' conversations, configurations and usage statistics |
| Region | [Global](../../regions/global.md) |
| Archive ID | `2026-12-23-microsoft-attacker-agent-conversations` |

<sub>**Why this classification:** A vendor's threat-intelligence report on several separate cases (`report`, `severity: info`, `real_harm: null`, not counted as a single incident). `WEAPON` for operators who set AI agents on targets, `EXFIL` for the financial and identity data found on an ARTEX server. The 19.25 million records and nine minutes come from an agent's summary and are not treated as confirmed. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Offensive AI capability evolution](../../topics/offensive-ai.md)

**Related records:**

- `2026-12-01` [Microsoft links an ISP Linux intrusion to a CyberStrikeAI console: subscriber records queried within about seven minutes, PHP shells on three peer servers within 13](2026-12-01-microsoft-cyberstrikeai-isp-linux-intrusion.md)<br>  <sub>Microsoft's earlier account of a single CyberStrikeAI intrusion</sub>
- `2026-11-05` ["Hacking on Autopilot": Check Point reconstructs ARTEX cybercrime campaigns from recovered operator consoles](../2026-11/2026-11-05-artex-hacking-on-autopilot-cybercrime.md)<br>  <sub>The same method, applied to recovered ARTEX consoles</sub>
- `2026-12-10` [US Justice Department confirms a breach of a legacy emergency-alert system; Gambit Security says attackers whose ARTEX logs were exposed copied files on 10 December and used AI to study it, which DOJ has not confirmed](2026-12-10-doj-emergency-alert-system-artex-breach.md)<br>  <sub>Another case known through ARTEX logs that the attackers left exposed</sub>

---

[← 2026-12 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-12/2026-12-23-microsoft-attacker-agent-conversations.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
