---
id: 2026-12-27-singapore-police-csa-artex-breaches
title: "Singapore's police and Cyber Security Agency say AI attack frameworks, \"particularly ARTEX\", were used in the recent series of data breaches in Singapore; they do not say which breaches"
title_zh: "新加坡警方与网络安全局称，近期一连串数据泄露使用了 AI 攻击框架，“尤其是 ARTEX”；但没有说明是哪些事件"
title_ja: "シンガポール警察とサイバーセキュリティ庁、国内で相次ぐデータ侵害にAI攻撃フレームワーク「特にARTEX」が使われたと発表　どの侵害かは明らかにせず"
title_ko: "싱가포르 경찰과 사이버보안청, 최근 잇따른 데이터 유출에 AI 공격 프레임워크 “특히 ARTEX”가 쓰였다고 발표…어느 사건인지는 밝히지 않아"
title_de: "Singapurs Polizei und Cybersicherheitsbehörde: Bei der jüngsten Serie von Datenlecks in Singapur wurden KI-Angriffsframeworks eingesetzt, „insbesondere ARTEX“; um welche Fälle es geht, sagen sie nicht"
title_fr: "La police et l'agence de cybersécurité de Singapour affirment que des frameworks d'attaque à base d'IA, « en particulier ARTEX », ont servi dans la récente série de fuites de données à Singapour, sans préciser lesquelles"
title_es: "La policía y la agencia de ciberseguridad de Singapur afirman que en la reciente serie de filtraciones de datos en Singapur se usaron marcos de ataque con IA, «en particular ARTEX»; no dicen en cuáles"

date: 2026-12-27
date_raw: "2026-12-27 (joint SPF and CSA advisory; the breaches it refers to are undated, 'recent spate'; CSA says reported incidents have run at three times the January to August monthly average since September 2026)"
date_precision: day

kind: incident
type: [WEAPON, EXFIL]
severity: high
confidence: A
real_harm: true
ai_involvement: confirmed

region: [SG]

summary: |
  **On 27 December 2026 the Singapore Police Force (SPF) and the Cyber Security Agency of Singapore (CSA) said the recent series of data breaches at organisations in Singapore involved AI-enabled tools, including agentic offensive frameworks, "particularly ARTEX".** Their joint advisory says cybercriminals used the frameworks to find and exploit basic weaknesses: exposed credentials or secrets, misconfigured systems, and poorly secured internet-facing applications and APIs. The agencies believe the attackers are based overseas. Police have established the identity of individuals who "may be linked to select attacks" and have asked foreign police for help; no arrest is mentioned. The advisory names no victim, gives no count, publishes no technical evidence and does not say which breaches involved ARTEX, so this record ties no named organisation to it. The intrusion at public healthcare group NHG Health, disclosed three days earlier, affected about 1.1 million people; the health minister said only that it "may have been yet another opportunistic attack using AI tools", and that there was no evidence of data being exfiltrated.
summary_zh: |
  **2026 年 12 月 27 日，新加坡警察部队（SPF）与新加坡网络安全局（CSA）表示，近期新加坡多家机构接连发生的数据泄露使用了 AI 工具，包括 agentic 攻击框架，“尤其是 ARTEX”。** 双方的联合通报称，网络犯罪分子用这些框架寻找并利用基础性弱点：暴露的凭据或机密、配置错误的系统，以及防护不足的面向互联网的应用和 API。两家机构认为攻击者身在海外。警方已确定“可能与部分攻击有关”的人员身份，并已请外国警方协助；通报没有提到有人被捕。通报没有点名受害方，没有给出事件数量，没有公布技术证据，也没有说明哪些泄露事件涉及 ARTEX，因此本条目不把任何具名机构与它挂钩。三天前披露的公共医疗集团 NHG Health 入侵事件影响约 110 万人；卫生部长只说这“可能又是一起利用 AI 工具的机会主义攻击”，并称没有证据显示数据外泄。
summary_ja: |
  **2026年12月27日、シンガポール警察（SPF）とシンガポール・サイバーセキュリティ庁（CSA）は、国内の組織で最近相次いだデータ侵害に、エージェント型攻撃フレームワーク「特にARTEX」を含むAIツールが使われていたと発表した。** 両機関の共同勧告によると、サイバー犯罪者はこれらのフレームワークを使い、露出した認証情報やシークレット、設定に不備のあるシステム、保護が不十分なインターネット公開アプリケーションやAPIといった基本的な弱点を見つけて悪用した。両機関は攻撃者が海外を拠点としているとみている。警察は「一部の攻撃に関係している可能性がある」人物の身元を特定し、外国の警察に協力を求めた。逮捕への言及はない。勧告は被害組織を名指しせず、件数も技術的証拠も示さず、どの侵害にARTEXが使われたかも述べていないため、本記録は特定の組織をARTEXと結び付けない。その3日前に公表された公的医療グループNHG Healthへの侵入は約110万人に影響した。保健相は「AIツールを使った機会主義的な攻撃がまた起きたのかもしれない」と述べるにとどめ、データが持ち出された証拠はないとした。
summary_ko: |
  **2026년 12월 27일 싱가포르 경찰(SPF)과 싱가포르 사이버보안청(CSA)은 최근 싱가포르 내 조직에서 잇따른 데이터 유출에 에이전트형 공격 프레임워크, “특히 ARTEX”를 포함한 AI 도구가 쓰였다고 밝혔다.** 두 기관의 공동 권고문에 따르면 사이버 범죄자들은 이 프레임워크로 노출된 자격 증명이나 시크릿, 잘못 설정된 시스템, 보호가 부실한 인터넷 노출 애플리케이션과 API 같은 기본적인 약점을 찾아 악용했다. 두 기관은 공격자가 해외에 있다고 본다. 경찰은 “일부 공격과 연관됐을 수 있는” 인물들의 신원을 확인하고 외국 경찰에 협조를 요청했으며, 체포에 대한 언급은 없다. 권고문은 피해 조직을 밝히지 않고, 건수나 기술적 증거도 제시하지 않으며, 어느 유출에 ARTEX가 쓰였는지도 말하지 않는다. 따라서 이 기록은 특정 조직을 ARTEX와 연결하지 않는다. 사흘 전 공개된 공공 의료그룹 NHG Health 침입은 약 110만 명에게 영향을 주었는데, 보건장관은 “AI 도구를 이용한 또 하나의 기회주의적 공격이었을 수 있다”고만 했고 데이터가 반출된 증거는 없다고 밝혔다.
summary_de: |
  **Am 27. Dezember 2026 teilten die Polizei von Singapur (SPF) und die Cybersicherheitsbehörde CSA mit, bei der jüngsten Serie von Datenlecks bei Organisationen in Singapur seien KI-gestützte Werkzeuge eingesetzt worden, darunter agentische Offensiv-Frameworks, „insbesondere ARTEX“.** Laut der gemeinsamen Mitteilung nutzten Cyberkriminelle die Frameworks, um grundlegende Schwächen zu finden und auszunutzen: offenliegende Zugangsdaten oder Secrets, falsch konfigurierte Systeme sowie unzureichend gesicherte, aus dem Internet erreichbare Anwendungen und APIs. Die Behörden gehen davon aus, dass die Angreifer im Ausland sitzen. Die Polizei hat die Identität von Personen festgestellt, die „mit ausgewählten Angriffen in Verbindung stehen könnten“, und ausländische Polizeibehörden um Hilfe gebeten; eine Festnahme wird nicht erwähnt. Die Mitteilung nennt keine Opfer und keine Fallzahl, veröffentlicht keine technischen Belege und sagt nicht, bei welchen Datenlecks ARTEX im Spiel war; dieser Eintrag bringt deshalb keine namentlich genannte Organisation damit in Verbindung. Der drei Tage zuvor bekannt gewordene Einbruch bei der öffentlichen Klinikgruppe NHG Health betraf rund 1,1 Millionen Menschen; der Gesundheitsminister sagte lediglich, es „könnte ein weiterer opportunistischer Angriff mit KI-Werkzeugen gewesen sein“, und es gebe keine Hinweise auf einen Datenabfluss.
summary_fr: |
  **Le 27 décembre 2026, la police de Singapour (SPF) et l'agence de cybersécurité de Singapour (CSA) ont déclaré que la récente série de fuites de données dans des organisations de Singapour avait impliqué des outils d'IA, dont des frameworks offensifs agentiques, « en particulier ARTEX ».** Selon leur avis conjoint, des cybercriminels ont utilisé ces frameworks pour trouver et exploiter des faiblesses élémentaires : identifiants ou secrets exposés, systèmes mal configurés, applications et API exposées sur Internet et mal protégées. Les deux agences pensent que les attaquants se trouvent à l'étranger. La police a établi l'identité de personnes qui « pourraient être liées à certaines attaques » et a demandé l'aide de polices étrangères ; aucune arrestation n'est mentionnée. L'avis ne nomme aucune victime, ne donne aucun décompte, ne publie aucune preuve technique et ne dit pas dans quelles fuites ARTEX a servi ; cette fiche ne lui associe donc aucune organisation nommée. L'intrusion chez le groupe public de santé NHG Health, révélée trois jours plus tôt, a touché environ 1,1 million de personnes ; le ministre de la Santé a seulement dit qu'il « pourrait s'agir d'une nouvelle attaque opportuniste utilisant des outils d'IA » et que rien n'indiquait que des données aient été exfiltrées.
summary_es: |
  **El 27 de diciembre de 2026, la Policía de Singapur (SPF) y la Agencia de Ciberseguridad de Singapur (CSA) afirmaron que en la reciente serie de filtraciones de datos en organizaciones de Singapur se usaron herramientas de IA, incluidos marcos ofensivos agénticos, «en particular ARTEX».** Según su aviso conjunto, los ciberdelincuentes emplearon esos marcos para encontrar y explotar debilidades básicas: credenciales o secretos expuestos, sistemas mal configurados y aplicaciones y API expuestas a Internet y mal protegidas. Las dos agencias creen que los atacantes están en el extranjero. La policía ha establecido la identidad de personas que «podrían estar vinculadas a determinados ataques» y ha pedido ayuda a policías extranjeras; no se menciona ninguna detención. El aviso no nombra a ninguna víctima, no da cifras de casos, no publica pruebas técnicas y no dice en qué filtraciones se usó ARTEX, por lo que esta ficha no vincula con él a ninguna organización concreta. La intrusión en el grupo sanitario público NHG Health, revelada tres días antes, afectó a alrededor de 1,1 millones de personas; el ministro de Sanidad solo dijo que «puede haber sido otro ataque oportunista con herramientas de IA» y que no había pruebas de que se hubieran exfiltrado datos.

sources:
  - url: https://www.police.gov.sg/media-hub/news/2026/12/20261227_joint_advisory_by_the_singapore_police_force_spf_and_the_cyber_security_agency_of_singapore_csa_on_investigations_into_the_cyberattacks_in_singapore_including_the_use_of_agentic_offensive_frameworks_such_as_artex
    label: "Singapore Police Force and CSA: joint advisory on investigations into the cyberattacks in Singapore, including the use of agentic offensive frameworks such as ARTEX (2026-12-27)"
  - url: https://www.channelnewsasia.com/singapore/data-breaches-singapore-involved-ai-enabled-tools-including-aofs-spf-csa-6738081
    label: "CNA: Recent data breaches in Singapore involved use of AI-enabled tools including agentic offensive frameworks (2026-12-27)"
  - url: https://www.straitstimes.com/singapore/recent-data-breaches-involved-use-of-ai-agentic-offensive-frameworks-such-as-artex-police-csa
    label: "The Straits Times: Recent data breaches involved use of AI tools such as Artex by suspects overseas (2026-12-27)"
  - url: https://www.malaymail.com/news/singapore/2026/12/27/ai-tools-used-in-recent-singapore-data-breaches-police-identify-linked-suspects/248657
    label: "Malay Mail, carrying AsiaOne: AI tools used in recent Singapore data breaches (2026-12-27)"
  - url: https://www.csa.gov.sg/news-events/press-releases/open-letter-from-the-commissioner-of-cybersecurity-to-leaders-of-organisations-in-singapore-on-the-cyber-threat/
    label: "CSA: open letter from the Commissioner of Cybersecurity on the cyber threat (2026-12-23)"
  - url: https://www.csa.gov.sg/news-events/press-releases/media-statement-on-recent-reported-cyber-incidents/
    label: "CSA: Media Statement On Recent Reported Cyber Incidents (2026-11-13)"
  - url: https://www.thestar.com.my/aseanplus/aseanplus-news/2026/12/23/singapores-cyber-security-agency-raises-threat-alert-level-calls-for-reinforcing-of-cyberdefences
    label: "The Star, carrying The Straits Times: Singapore's Cyber Security Agency raises threat alert level (2026-12-23)"
  - url: https://mothership.sg/2026/12/at-least-34-companies-in-spore-hit-by-data-breaches-in-last-3-months-whats-causing-this-surge/
    label: "Mothership: At least 34 companies in S'pore hit by data breaches in last 3 months (2026-12-23)"
  - url: https://www.thestar.com.my/aseanplus/aseanplus-news/2026/12/25/personal-information-of-11-million-people-accessed-in-nhg-health-cyberbreach
    label: "The Star, carrying The Straits Times: Personal information of 1.1 million people accessed in NHG Health cyberbreach (2026-12-25)"
  - url: https://www.bleepingcomputer.com/news/security/singapore-healthcare-data-breach-impacts-11-million-people/
    label: "BleepingComputer: Singapore healthcare data breach impacts 1.1 million people (2026-12-24)"
  - url: https://www.channelnewsasia.com/singapore/maybank-cyber-breach-227000-unauthorised-fund-transfers-6738401
    label: "CNA: Maybank Singapore hit by cyber breach (2026-12-27, updated 2026-12-28)"
  - url: https://thenextweb.com/news/singapore-data-breaches-singapore-pools-endowus-ihh
    label: "The Next Web: 3 Singapore data breaches emerge in one day (2026-12-29)"
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.46"
---

# Singapore's police and Cyber Security Agency say AI attack frameworks, "particularly ARTEX", were used in the recent series of data breaches in Singapore; they do not say which breaches

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

> [!NOTE]
> **No named organisation is tied to ARTEX here.** The police and CSA attribute the tool to the series of breaches as a whole and say no further details can be disclosed. Organisations named below appear only as context for that series.

## Summary

**On 27 December 2026 the Singapore Police Force (SPF) and the Cyber Security Agency of Singapore (CSA) said the recent series of data breaches at organisations in Singapore involved AI-enabled tools, including agentic offensive frameworks, "particularly ARTEX".** Their joint advisory says cybercriminals used the frameworks to find and exploit basic weaknesses: exposed credentials or secrets, misconfigured systems, and poorly secured internet-facing applications and APIs. The agencies believe the attackers are based overseas. Police have established the identity of individuals who "may be linked to select attacks" and have asked foreign police for help; no arrest is mentioned. The advisory names no victim, gives no count, publishes no technical evidence and does not say which breaches involved ARTEX, so this record ties no named organisation to it. The intrusion at public healthcare group NHG Health, disclosed three days earlier, affected about 1.1 million people; the health minister said only that it "may have been yet another opportunistic attack using AI tools", and that there was no evidence of data being exfiltrated.

## Attack chain

```mermaid
flowchart LR
    A["Threat actors believed to be based overseas<br/>deploy agentic offensive frameworks,<br/>particularly ARTEX"]:::entry
    B["Frameworks search for exposed credentials<br/>or secrets, misconfigured systems and weak<br/>internet-facing applications and APIs"]:::step
    C["Weaknesses exploited at organisations<br/>in Singapore (not named or counted<br/>by the agencies)"]:::step
    D["Data breaches; police warn that stolen<br/>personal information is used in scams"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**What the agencies said.** The joint advisory is dated 27 December 2026. Its first sentence says the SPF and CSA "have established that the recent spate of data breaches against organisations in Singapore involved the use of AI-enabled tools, including Agentic Offensive Frameworks (AOFs)". Further down it says their investigations "have revealed that cybercriminals, involved in the recent spate of cyber incidents against organisations in Singapore, used AOFs, particularly ARTEX". It describes AOFs as software that connects AI models and agents to cybersecurity tools, made largely for legitimate testing, and lists ARTEX, CyberStrikeAI and Cairn as examples. Only ARTEX is singled out as used in Singapore.

**How the tools were used.** According to the advisory, they served to "discover and exploit fundamental security weaknesses, including credentials or secrets exposed in publicly accessible assets, misconfigured systems, and inadequately secured internet-facing applications and APIs". The wider abilities it lists, such as moving within networks and extracting data, describe AOFs in general and are not presented as findings about a particular breach.

**Suspects.** The tools "are believed to have been deployed by threat actors based overseas". The SPF "has established the identity of individuals who may be linked to select attacks" and has asked foreign law-enforcement counterparts for help. The advisory gives no names, nationalities or number of suspects and mentions no arrest or charge.

**What is not known.** The advisory does not say how many breaches involved AOFs, which organisations were hit, how the agencies identified ARTEX, or how much of each intrusion the tools carried out without a person. "As investigations are ongoing, no further details can be disclosed at this juncture."

**The series of breaches.** On 13 November CSA said the monthly average of reported cyber incidents since September was three times the January to August average, and that the incidents "do not appear to be part of coordinated campaigns targeting Singapore but reflect a broader global trend of opportunistic attacks". On 23 December it announced a heightened National Cyber Threat Alert Level; The Star quotes it as saying the level was raised on 21 December. Two media counts exist, over different periods: Mothership found at least 34 incidents involving Singapore companies in news reports from 24 September to 22 December, 20 of them in December; The Star's report gives at least 33 publicly reported incidents from 24 October to 23 December. Both count reported cyber incidents. Neither is a count of ARTEX or AI cases. Malay Mail's report on the advisory mentions NHG Health, MoneyMax, Koufu and Aspial Lifestyle among recently affected organisations; that list is the outlet's, not the agencies'.

**NHG Health: a separate and weaker AI link.** On 24 December NHG Health, a public healthcare group, and the health technology agency Synapxe disclosed unauthorised access to a customer relationship management system on three occasions in August and September, found on 22 December. It covered names, contact details, national identity numbers, ages and administrative codes for chronic diseases of about 1.1 million people. Health minister Ong Ye Kung wrote that no ransom demand had been received, and: "This suggests that it may have been yet another opportunistic attack using AI tools to exploit vulnerabilities." The minister also said there was no evidence that data had been tampered with, corrupted, downloaded or exfiltrated. That is an inference, not a finding. BleepingComputer wrote on 24 December, before the joint advisory, that the authorities "have not disclosed whether any specific AI tools were used". NHG Health's own notice blocked automated access and was not read for this record, so these details rest on press reports of the joint statement and the minister's post. For both reasons the case is kept here as context and has no record of its own.

**Maybank Singapore.** The bank disclosed on 27 December that about 1,160 customers were affected by an incident detected on 24 December, with S$227,000 in unauthorised transfers. CNA's report contains no AI attribution for it, and it is not counted here.

**Three more disclosures, no AI attribution.** On 29 December the lottery operator Singapore Pools (about 494,000 people), the investment platform Endowus (through its security supplier Nightfall) and the hospital group IHH Healthcare disclosed breaches. The Next Web writes: "None of the three organisations has blamed AI or named an attacker." They are background, not ARTEX cases, and are not counted here.

**How it is graded.** `incident`, not `report` or `policy`: although the text is an advisory, its core is an investigative finding about real breaches, as in the archive's Swiss, US and Hong Kong records. `WEAPON`: attackers deliberately used agent frameworks. `EXFIL`: the agencies link the tools to data breaches and warn about the use of the stolen personal information. `high`: data breaches at multiple organisations, confirmed by police. Not `critical`, because the share that involved AI tools is unpublished; the comparable Japanese record is graded the same way. The Swiss and US records are `medium` as aggregate statements with no stated impact; this advisory is also an aggregate statement, but it does state the impact, data breaches with personal information stolen. Confidence `A`: the police and CSA advisory is the primary source, though it does not explain the basis for naming ARTEX.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | Singapore Police Force and CSA: joint advisory on investigations into the cyberattacks in Singapore, including the use of agentic offensive frameworks such as ARTEX (2026-12-27) | <https://www.police.gov.sg/media-hub/news/2026/12/20261227_joint_advisory_by_the_singapore_police_force_spf_and_the_cyber_security_agency_of_singapore_csa_on_investigations_into_the_cyberattacks_in_singapore_including_the_use_of_agentic_offensive_frameworks_such_as_artex> |
| 2 | CNA: Recent data breaches in Singapore involved use of AI-enabled tools including agentic offensive frameworks (2026-12-27) | <https://www.channelnewsasia.com/singapore/data-breaches-singapore-involved-ai-enabled-tools-including-aofs-spf-csa-6738081> |
| 3 | The Straits Times: Recent data breaches involved use of AI tools such as Artex by suspects overseas (2026-12-27) | <https://www.straitstimes.com/singapore/recent-data-breaches-involved-use-of-ai-agentic-offensive-frameworks-such-as-artex-police-csa> |
| 4 | Malay Mail, carrying AsiaOne: AI tools used in recent Singapore data breaches (2026-12-27) | <https://www.malaymail.com/news/singapore/2026/12/27/ai-tools-used-in-recent-singapore-data-breaches-police-identify-linked-suspects/248657> |
| 5 | CSA: open letter from the Commissioner of Cybersecurity on the cyber threat (2026-12-23) | <https://www.csa.gov.sg/news-events/press-releases/open-letter-from-the-commissioner-of-cybersecurity-to-leaders-of-organisations-in-singapore-on-the-cyber-threat/> |
| 6 | CSA: Media Statement On Recent Reported Cyber Incidents (2026-11-13) | <https://www.csa.gov.sg/news-events/press-releases/media-statement-on-recent-reported-cyber-incidents/> |
| 7 | The Star, carrying The Straits Times: Singapore's Cyber Security Agency raises threat alert level (2026-12-23) | <https://www.thestar.com.my/aseanplus/aseanplus-news/2026/12/23/singapores-cyber-security-agency-raises-threat-alert-level-calls-for-reinforcing-of-cyberdefences> |
| 8 | Mothership: At least 34 companies in S'pore hit by data breaches in last 3 months (2026-12-23) | <https://mothership.sg/2026/12/at-least-34-companies-in-spore-hit-by-data-breaches-in-last-3-months-whats-causing-this-surge/> |
| 9 | The Star, carrying The Straits Times: Personal information of 1.1 million people accessed in NHG Health cyberbreach (2026-12-25) | <https://www.thestar.com.my/aseanplus/aseanplus-news/2026/12/25/personal-information-of-11-million-people-accessed-in-nhg-health-cyberbreach> |
| 10 | BleepingComputer: Singapore healthcare data breach impacts 1.1 million people (2026-12-24) | <https://www.bleepingcomputer.com/news/security/singapore-healthcare-data-breach-impacts-11-million-people/> |
| 11 | CNA: Maybank Singapore hit by cyber breach (2026-12-27, updated 2026-12-28) | <https://www.channelnewsasia.com/singapore/maybank-cyber-breach-227000-unauthorised-fund-transfers-6738401> |
| 12 | The Next Web: 3 Singapore data breaches emerge in one day (2026-12-29) | <https://thenextweb.com/news/singapore-data-breaches-singapore-pools-endowus-ihh> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-12-27` (raw: 2026-12-27 (joint SPF and CSA advisory; the breaches it refers to are undated, 'recent spate'; CSA says reported incidents have run at three times the January to August monthly average since September 2026), precision `day`) |
| Kind | Real incident `incident` |
| Type | [`WEAPON`](../../taxonomy/types.md#weapon) [`EXFIL`](../../taxonomy/types.md#exfil) |
| Severity | **High** `high` |
| Confidence | **A** — joint advisory of the Singapore Police Force and CSA; CNA and The Straits Times report from it; no victims, count or indicators are published |
| Real harm | Yes — police and CSA state that organisations in Singapore suffered data breaches in which these tools were used; the number and the organisations are not given |
| AI involvement | Confirmed `confirmed` for the series, by the SPF and CSA; not established for any named organisation, including NHG Health |
| Region | Singapore |
| Archive ID | `2026-12-27-singapore-police-csa-artex-breaches` |

<sub>**Why this classification:** Police and a national cyber agency report, as the result of an investigation, that cybercriminals used agentic attack frameworks (`WEAPON`) in real data breaches (`EXFIL`), hence `incident` and `real_harm: true`. `high`: confirmed harm at several organisations, but no published count, victims or indicators for the AI-related share, so not `critical`. `confidence: A` for the agencies' own advisory; the unexplained basis for naming ARTEX is stated and not resolved. Dated to the advisory because the breaches are not individually dated. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Offensive AI capability evolution](../../topics/offensive-ai.md)

**Related records:**

- `2026-09-01` [JPCERT/CC and GMO Cybersecurity tie Japan's run of web-service breaches to AI agents, including ARTEX](../2026-09/2026-09-01-japan-serial-breaches-ai-agents-artex.md)<br>  <sub>The closest parallel: a national run of breaches in which only part of the leaks could be tied to AI tools</sub>
- `2026-11-27` [Hong Kong police report 30 cyber incidents in under two months, mostly at retailers, and say attackers use automated tools and agentic AI to scan for flaws such as hard-coded API keys; one retail chain lost about a million customers' records](../2026-11/2026-11-27-hong-kong-police-agentic-ai-api-key-breaches.md)<br>  <sub>Another police account of a wave of breaches, a month earlier, without a named tool</sub>
- `2026-11-30` [CISA says it has responded to numerous incidents in which attackers used agentic offensive frameworks against US federal agencies, state and local governments and critical infrastructure](../2026-11/2026-11-30-cisa-agentic-offensive-frameworks-us-incidents.md)<br>  <sub>A national cyber agency naming ARTEX and Cairn in real incidents, also without naming victims</sub>
- `2026-11-24` [Switzerland's NCSC confirms its first successful AI-agent cyberattacks, including on critical-infrastructure operators](../2026-11/2026-11-24-swiss-ncsc-first-ai-agent-attacks.md)<br>  <sub>An earlier national confirmation naming ARTEX and CyberStrikeAI</sub>

---

[← 2026-12 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-12/2026-12-27-singapore-police-csa-artex-breaches.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
