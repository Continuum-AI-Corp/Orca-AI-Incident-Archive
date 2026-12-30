---
id: 2026-12-20-wyoming-state-servers-ai-assisted-attacks
title: "Wyoming declares a state of emergency after attacks on state web servers that its technology chief says were AI-assisted; some personal information was taken"
title_zh: "怀俄明州因州政府 Web 服务器遭攻击宣布进入紧急状态：该州技术主管称攻击有 AI 辅助，部分个人信息被取走"
title_ja: "米ワイオミング州、州のWebサーバーへの攻撃を受け非常事態を宣言　州の技術責任者は「AI支援」の攻撃と説明、一部の個人情報が流出"
title_ko: "미국 와이오밍주, 주 정부 웹 서버 공격에 비상사태 선포… 주 기술 책임자 \"AI 지원 공격\", 일부 개인정보 유출"
title_de: "Wyoming ruft nach Angriffen auf staatliche Webserver den Notstand aus; die IT-Leitung des Bundesstaats nennt sie KI-gestützt, einige personenbezogene Daten wurden entwendet"
title_fr: "Le Wyoming décrète l'état d'urgence après des attaques contre des serveurs web de l'État que son responsable informatique dit assistées par IA ; des informations personnelles ont été dérobées"
title_es: "Wyoming declara el estado de emergencia tras ataques a servidores web estatales que su responsable de tecnología considera asistidos por IA; se sustrajo información personal"
date: 2026-12-20
date_end: 2026-12-25
date_raw: "unauthorised activity on state web servers detected early on Sunday 2026-12-20; second attack at 02:00 on 2026-12-25. Named in the same emergency order but not covered by the AI statements: CGI outage 2026-12-08 and the NemesIIS mass exploitation 2026-12-09. AI finding on the first attack reported 2026-12-22; emergency declared and data theft confirmed 2026-12-28"
date_precision: day

kind: incident
type: [WEAPON, EXFIL]
severity: high
confidence: A
real_harm: true
ai_involvement: unverified

region: [US]

summary: |
  **On 28 December 2026 Wyoming's governor declared a state of emergency over four cyber incidents that month and said "some personal information has been taken".** The state's chief information officer, Jeff Clines, said the attack of 25 December was AI-assisted, citing how quickly the intruders moved, and called it very similar to that of 20 December; an agency spokesperson had already said preliminary forensic findings pointed to AI in the earlier one. Both hit state web servers, and Clines said the attackers were after machine keys. The state links the data theft mainly, but not finally, to 25 December. State employees and members of the public are affected; how many, and what was taken, is not known. Several services, including the governor's website and some Secretary of State systems, were still listed as offline on 29 December. The AI statements do not cover the two earlier incidents: an outage at the financial-system vendor CGI on 8 December, and a mass exploitation on 9 December that Clines identified as NemesIIS. No tool, attacker or technical evidence has been published, so AI involvement is recorded as `unverified`.

summary_zh: |
  **2026 年 12 月 28 日，怀俄明州州长就当月四起网络事件宣布进入紧急状态，并称“部分个人信息已被取走”。** 该州首席信息官 Jeff Clines 称 12 月 25 日的攻击有 AI 辅助，理由是入侵者行动之快，并称它与 12 月 20 日的攻击非常相似；该州技术机构的发言人此前已表示，初步取证结果显示前一次攻击用到了 AI。两次攻击都针对州政府 Web 服务器，Clines 称攻击者的目标是 machine key。该州认为数据失窃主要与 12 月 25 日有关，但尚未定论。受影响的既有州雇员，也有普通公众；人数和被取走的内容都不清楚。截至 12 月 29 日，州长网站和州务卿办公室部分系统等多项服务仍被列为下线。关于 AI 的说法不涵盖更早的两起事件：12 月 8 日财务系统供应商 CGI 的中断，以及 12 月 9 日 Clines 指为 NemesIIS 的大规模漏洞利用。官方没有公布任何工具、攻击者或技术证据，因此 AI 参与记为 `unverified`。

summary_ja: |
  **2026年12月28日、米ワイオミング州の知事は同月に起きた4件のサイバー事案を受けて非常事態を宣言し、「一部の個人情報が持ち出された」と述べた。** 州の最高情報責任者Jeff Clines氏は、侵入者の動きの速さを根拠に、12月25日の攻撃はAIの支援を受けたものだと説明し、12月20日の攻撃と非常によく似ているとした。20日の攻撃については、州の技術部門の広報担当者がすでに、予備的なフォレンジック調査でAIの使用が示されたと述べていた。いずれも州のWebサーバーが標的で、Clines氏によれば攻撃者はマシンキーを狙っていた。州は情報の持ち出しを主に25日の攻撃と結び付けているが、確定ではない。影響は州職員と一般市民に及ぶが、人数も持ち出された内容も分かっていない。12月29日時点で、知事のWebサイトや州務長官の一部システムなど複数のサービスがなお停止中とされていた。AIに関する説明は、それ以前の2件、すなわち財務システムのベンダーCGIで12月8日に起きた停止と、Clines氏がNemesIISと特定した12月9日の大規模悪用には及ばない。ツール、攻撃者、技術的証拠は公表されておらず、AIの関与は`unverified`と記録する。

summary_ko: |
  **2026년 12월 28일 미국 와이오밍주 주지사는 그달 발생한 네 건의 사이버 사건을 이유로 비상사태를 선포하고 "일부 개인정보가 유출됐다"고 밝혔다.** 주 최고정보책임자 Jeff Clines는 침입자의 움직임이 빨랐다는 점을 근거로 12월 25일 공격이 AI의 지원을 받은 것이라고 말했고, 12월 20일 공격과 매우 비슷하다고 설명했다. 20일 공격에 대해서는 주 기술 기관 대변인이 이미 예비 포렌식 결과 AI 사용이 나타났다고 밝힌 바 있다. 두 공격 모두 주 정부 웹 서버를 겨냥했으며, Clines는 공격자가 머신 키를 노렸다고 말했다. 주 정부는 정보 유출을 주로 25일 공격과 연결하지만 확정하지는 않았다. 피해자에는 주 공무원과 일반 시민이 모두 포함되며, 인원과 유출된 내용은 알려지지 않았다. 12월 29일 현재 주지사 웹사이트와 주 국무장관실 일부 시스템 등 여러 서비스가 여전히 중단된 것으로 안내돼 있었다. AI에 관한 발언은 앞선 두 사건, 즉 12월 8일 재무 시스템 공급업체 CGI의 중단과 Clines가 NemesIIS로 지목한 12월 9일 대규모 악용에는 해당하지 않는다. 도구, 공격자, 기술적 증거가 공개되지 않아 AI 관여는 `unverified`로 기록한다.

summary_de: |
  **Am 28. Dezember 2026 rief der Gouverneur von Wyoming wegen vier Cybervorfällen in diesem Monat den Notstand aus und erklärte, „einige personenbezogene Daten“ seien entwendet worden.** Der Chief Information Officer des Bundesstaats, Jeff Clines, bezeichnete den Angriff vom 25. Dezember als KI-gestützt, verwies dabei auf das Tempo der Eindringlinge und nannte ihn dem vom 20. Dezember sehr ähnlich; die Pressestelle der Technikbehörde hatte bereits erklärt, vorläufige forensische Ergebnisse deuteten beim früheren Angriff auf KI hin. Beide trafen staatliche Webserver, und laut Clines hatten es die Angreifer auf Machine-Keys abgesehen. Der Bundesstaat bringt den Datendiebstahl vor allem, aber nicht abschließend, mit dem 25. Dezember in Verbindung. Betroffen sind Staatsbedienstete und Bürger; wie viele und welche Daten, ist nicht bekannt. Mehrere Dienste, darunter die Website des Gouverneurs und einige Systeme des Secretary of State, waren am 29. Dezember noch als offline aufgeführt. Die KI-Aussagen gelten nicht für die beiden früheren Vorfälle: einen Ausfall beim Finanzsystem-Anbieter CGI am 8. Dezember und eine Massenausnutzung am 9. Dezember, die Clines als NemesIIS bezeichnete. Werkzeug, Angreifer oder technische Belege wurden nicht veröffentlicht, daher ist die KI-Beteiligung als `unverified` erfasst.

summary_fr: |
  **Le 28 décembre 2026, le gouverneur du Wyoming a décrété l'état d'urgence après quatre incidents informatiques survenus dans le mois et déclaré que « certaines informations personnelles ont été dérobées ».** Le directeur des systèmes d'information de l'État, Jeff Clines, a dit que l'attaque du 25 décembre était assistée par IA, en invoquant la rapidité des intrus, et l'a jugée très semblable à celle du 20 décembre ; le service de communication de l'agence technique avait déjà indiqué que les premiers résultats d'analyse pointaient vers l'IA pour cette dernière. Les deux ont visé des serveurs web de l'État et, selon Jeff Clines, les attaquants cherchaient des clés machine. L'État rattache le vol de données principalement, mais pas définitivement, au 25 décembre. Des agents de l'État et des particuliers sont touchés ; leur nombre et la nature des données ne sont pas connus. Plusieurs services, dont le site du gouverneur et certains systèmes du secrétaire d'État, figuraient encore comme hors ligne le 29 décembre. Les déclarations sur l'IA ne couvrent pas les deux incidents antérieurs : une panne chez CGI, fournisseur du système financier, le 8 décembre, et une exploitation massive le 9 décembre, que Jeff Clines a identifiée comme NemesIIS. Aucun outil, attaquant ni élément technique n'a été publié ; l'implication de l'IA est donc consignée comme `unverified`.

summary_es: |
  **El 28 de diciembre de 2026 el gobernador de Wyoming declaró el estado de emergencia por cuatro incidentes informáticos ocurridos ese mes y afirmó que «se ha sustraído cierta información personal».** El director de información del estado, Jeff Clines, dijo que el ataque del 25 de diciembre fue asistido por IA, aludiendo a la rapidez de los intrusos, y lo consideró muy similar al del 20 de diciembre; el servicio de comunicación del organismo tecnológico ya había señalado que los resultados forenses preliminares apuntaban a la IA en el anterior. Ambos afectaron a servidores web estatales y, según Clines, los atacantes buscaban claves de máquina. El estado vincula el robo de datos sobre todo, pero no de forma definitiva, con el 25 de diciembre. Hay empleados estatales y ciudadanos afectados; no se sabe cuántos ni qué datos se sustrajeron. Varios servicios, entre ellos el sitio web del gobernador y algunos sistemas del secretario de Estado, seguían figurando como fuera de línea el 29 de diciembre. Las declaraciones sobre la IA no abarcan los dos incidentes anteriores: una interrupción en CGI, proveedor del sistema financiero, el 8 de diciembre, y una explotación masiva el 9 de diciembre que Clines identificó como NemesIIS. No se ha publicado ninguna herramienta, atacante ni prueba técnica, por lo que la implicación de la IA se registra como `unverified`.

sources:
  - url: https://drive.google.com/file/d/1-USaqCjHEHvn0XQV80s5YldtUjahpDMp/view
    label: "State of Wyoming: Executive Order 2026-13, Declaration of Emergency for Multiple Cyber Events (signed 2026-12-28)"
  - url: https://www.youtube.com/watch?v=0eOe37ZyGRE
    label: "State of Wyoming: press conference on the emergency declaration (2026-12-28; quoted from the video's automatic captions)"
  - url: https://ets.wyo.gov/cybersecurity/2026-cyber-incident-update
    label: "Wyoming Enterprise Technology Services: 2026 Cyber Incident Update (latest entry 2026-12-29 16:20 MST)"
  - url: https://content.govdelivery.com/accounts/WYGOV/bulletins/43719bf
    label: "Governor of Wyoming: bulletin on the cyberattack impacting state government servers (2026-12-20)"
  - url: https://statescoop.com/wyoming-links-weekend-cyberattack-to-ai-assisted-exploitation-of-server-vulnerabilities/
    label: "StateScoop: Wyoming links weekend cyberattack to AI-assisted exploitation of server vulnerabilities (2026-12-22)"
  - url: https://www.wyomingpublicmedia.org/politics-government/2026-12-28/gordon-declares-state-of-emergency-over-cyberattacks
    label: "Wyoming Public Media: Gordon declares state of emergency over cyberattacks (2026-12-28)"
  - url: https://wyofile.com/wyoming-governor-readies-national-guard-under-cyberattack-state-of-emergency/
    label: "WyoFile: Personal data compromised in recent cyberattacks on Wyoming's state servers (2026-12-28)"
  - url: https://cowboystatedaily.com/2026/12/28/personal-data-breached-in-wyo-cyber-attacks-national-guard-activates/
    label: "Cowboy State Daily: Personal Information Stolen In Wyoming Cyberattacks, State Braces For More (2026-12-28)"
  - url: https://therecord.media/wyoming-state-government-cyberattacks
    label: "The Record: Wyoming latest state to declare state of emergency after series of cyber intrusions (2026-12-29)"
  - url: https://www.bleepingcomputer.com/news/security/wyoming-declares-state-of-emergency-after-flood-of-cyberattacks/
    label: "BleepingComputer: Wyoming declares state of emergency after flood of cyberattacks (2026-12-29)"
  - url: https://www.securityweek.com/wyoming-becomes-fourth-state-to-declare-cyber-emergency-in-december/
    label: "SecurityWeek: Wyoming Becomes Fourth State to Declare Cyber Emergency in December (2026-12-30)"
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.47"
---

# Wyoming declares a state of emergency after attacks on state web servers that its technology chief says were AI-assisted; some personal information was taken

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

> [!WARNING]
> **AI involvement is not confirmed.** It rests on statements by the state, none of them backed by published evidence. For 20 December, an agency spokesperson told StateScoop that "preliminary forensic findings" indicate the attackers used AI to probe state systems. For 25 December, CIO Jeff Clines said the state believes it was AI-assisted "because they were in so quickly and looking at things". No tool, model, log or indicator has been named. Hence `ai_involvement: unverified`. Neither statement covers the incidents of 8 and 9 December.

## Summary

**On 28 December 2026 Wyoming's governor declared a state of emergency over four cyber incidents that month and said "some personal information has been taken".** The state's chief information officer, Jeff Clines, said the attack of 25 December was AI-assisted, citing how quickly the intruders moved, and called it very similar to that of 20 December; an agency spokesperson had already said preliminary forensic findings pointed to AI in the earlier one. Both hit state web servers, and Clines said the attackers were after machine keys. The state links the data theft mainly, but not finally, to 25 December. State employees and members of the public are affected; how many, and what was taken, is not known. Several services, including the governor's website and some Secretary of State systems, were still listed as offline on 29 December. The AI statements do not cover the two earlier incidents: an outage at the financial-system vendor CGI on 8 December, and a mass exploitation on 9 December that Clines identified as NemesIIS. No tool, attacker or technical evidence has been published, so AI involvement is recorded as `unverified`.

## Attack chain

```mermaid
flowchart LR
    A["8-9 Dec: CGI finance system taken offline;<br/>NemesIIS mass exploitation reaches state<br/>servers (AI statements do not cover these)"]:::entry
    B["20 Dec: attack on state web servers;<br/>servers taken offline; state later cites<br/>preliminary findings of AI use (unverified)"]:::step
    C["25 Dec, 02:00: similar attack on web<br/>infrastructure, seeking machine keys;<br/>CIO calls it AI-assisted (unverified)"]:::step
    D["28 Dec: theft of some personal information<br/>confirmed; emergency declared; services<br/>rebuilt on clean servers"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**Four incidents, one order.** Executive Order 2026-13, signed by Governor Mark Gordon on 28 December, lists four events. On or about 8 December the state's financial-system vendor, CGI, took systems offline over suspicious activity in its data centre. On or about 9 December the state was notified "of a mass exploitation event through Crowdstrike which affected servers on the state system". On or about 20 and 25 December it was hit by attacks that "exploited web servers and application vulnerabilities". The order itself does not mention AI or stolen data. Clines, who heads the state's Enterprise Technology Services (ETS), called the CGI outage a completely separate issue and said the vendor had confirmed no impact on Wyoming's data in that system.

**What the AI statements cover.** They concern the last two attacks only. On 22 December StateScoop reported the spokesperson's account of the 20 December attack. At the press conference on 28 December Clines was asked about 25 December and answered: "it was very sophisticated", adding that "because they were in so quickly and looking at things", the state understands "this was an AI assisted attack as well", and that it was "very similar to the December 20th". (Quotes from the conference follow the video's automatic captions, without filler words.) WyoFile attaches the statement to 25 December; Wyoming Public Media, The Record, BleepingComputer and SecurityWeek attach it to both dates. Clines said the attackers were trying to steal machine keys, secrets that web servers use to protect session data; SecurityWeek notes that officials have not said whether they succeeded.

**9 December was NemesIIS.** The order names no flaw. Clines did: the captions render it as "the nemesis attack which was the December 9th", and Clines described a Microsoft patch on the 8th, widespread exploitation on the 9th, and attacks on Microsoft IIS servers in search of machine keys. That matches [NemesIIS](2026-12-09-nemesiis-artex-agents-aspnet-mass-exploitation.md). Clines used it as an example of how fast flaws are now exploited and did not say that AI was used against Wyoming that day. Nobody has published a link between Wyoming and [the operator whose files show web shells on US government servers](2026-12-09-artex-nemesiis-us-government-servers.md), and the state has not said which flaws were used on 20 and 25 December.

**Personal information: which attack?** On 20 December the governor's office said there was "no indication that personal information was taken". On 28 December Gordon said: "Since the first wave of attacks in early December, we can now confirm that some personal information has been taken." The Record quotes that line without tying the theft to one attack, and Cowboy State Daily writes of data stolen "in a series of cyberattacks" that began on 8 December. BleepingComputer says it was stolen in the Christmas Day attack. Clines's own answer was more cautious: this was still being worked out, "primarily with the December 25th", pending full log analysis. Wyoming Public Media and SecurityWeek report it that way. Clines said both state employees and members of the public are affected and declined to give a number. Those affected are to be notified individually.

**Services and response.** Servers were disconnected after the 20 December attack; Gordon said the 25 December attack came at 2 a.m. and was shut down "within moments". The state's incident page, last updated on 29 December when read, lists the governor's website, parts of the Department of Health, workforce services and Secretary of State systems for business filings among the affected services, and says applications are being rebuilt on clean servers. Clines cautioned that a site being offline does not mean it was compromised. Payroll, retirement and unemployment-insurance systems were unaffected, officials said. Five National Guard members and about six staff from the US cyber agency CISA are helping. Secretary of State Chuck Gray said the office hoped to have its site back by the beginning of the following week.

**What is not known.** Who the attackers are (Adjutant General Greg Porter said it was too early to attribute the attacks) and what they wanted; Clines said no ransomware had been seen. Also open: how many people are affected and what data was taken, whether machine keys were stolen, and what the AI assessment rests on beyond speed and unpublished preliminary findings. The state's page calls the activity "part of a sustained nationwide campaign targeting state web applications"; it gives no evidence for that.

**How it is graded.** `incident`: the state confirms repeated intrusions into its servers. `WEAPON` because the state attributes the two late-December attacks to AI-assisted attackers, with the uncertainty stated above. `EXFIL` because the governor says personal information was taken. `real_harm: true` for that theft and the loss of public services. `high`, like the archive's records on state unemployment systems and on Greece: one state government is hit, services are down and, unlike in Greece, data was taken, but its extent is unknown. The `critical` NemesIIS record involves dozens of government bodies. Confidence `A` rests on the state's own order, press conference and incident page; it does not extend to the AI claim.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | State of Wyoming: Executive Order 2026-13, Declaration of Emergency for Multiple Cyber Events (signed 2026-12-28) | <https://drive.google.com/file/d/1-USaqCjHEHvn0XQV80s5YldtUjahpDMp/view> |
| 2 | State of Wyoming: press conference on the emergency declaration (2026-12-28; quoted from the video's automatic captions) | <https://www.youtube.com/watch?v=0eOe37ZyGRE> |
| 3 | Wyoming Enterprise Technology Services: 2026 Cyber Incident Update (latest entry 2026-12-29 16:20 MST) | <https://ets.wyo.gov/cybersecurity/2026-cyber-incident-update> |
| 4 | Governor of Wyoming: bulletin on the cyberattack impacting state government servers (2026-12-20) | <https://content.govdelivery.com/accounts/WYGOV/bulletins/43719bf> |
| 5 | StateScoop: Wyoming links weekend cyberattack to AI-assisted exploitation of server vulnerabilities (2026-12-22) | <https://statescoop.com/wyoming-links-weekend-cyberattack-to-ai-assisted-exploitation-of-server-vulnerabilities/> |
| 6 | Wyoming Public Media: Gordon declares state of emergency over cyberattacks (2026-12-28) | <https://www.wyomingpublicmedia.org/politics-government/2026-12-28/gordon-declares-state-of-emergency-over-cyberattacks> |
| 7 | WyoFile: Personal data compromised in recent cyberattacks on Wyoming's state servers (2026-12-28) | <https://wyofile.com/wyoming-governor-readies-national-guard-under-cyberattack-state-of-emergency/> |
| 8 | Cowboy State Daily: Personal Information Stolen In Wyoming Cyberattacks, State Braces For More (2026-12-28) | <https://cowboystatedaily.com/2026/12/28/personal-data-breached-in-wyo-cyber-attacks-national-guard-activates/> |
| 9 | The Record: Wyoming latest state to declare state of emergency after series of cyber intrusions (2026-12-29) | <https://therecord.media/wyoming-state-government-cyberattacks> |
| 10 | BleepingComputer: Wyoming declares state of emergency after flood of cyberattacks (2026-12-29) | <https://www.bleepingcomputer.com/news/security/wyoming-declares-state-of-emergency-after-flood-of-cyberattacks/> |
| 11 | SecurityWeek: Wyoming Becomes Fourth State to Declare Cyber Emergency in December (2026-12-30) | <https://www.securityweek.com/wyoming-becomes-fourth-state-to-declare-cyber-emergency-in-december/> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-12-20` → `2026-12-25` (raw: unauthorised activity on state web servers detected early on Sunday 2026-12-20; second attack at 02:00 on 2026-12-25. Named in the same emergency order but not covered by the AI statements: CGI outage 2026-12-08 and the NemesIIS mass exploitation 2026-12-09. AI finding on the first attack reported 2026-12-22; emergency declared and data theft confirmed 2026-12-28, precision `day`) |
| Kind | Real incident `incident` |
| Type | [`WEAPON`](../../taxonomy/types.md#weapon) · [`EXFIL`](../../taxonomy/types.md#exfil) |
| Severity | **High** `high` |
| Confidence | **A** — the governor's executive order and bulletin, the state's press conference and its incident page; own reporting by Wyoming Public Media, WyoFile, Cowboy State Daily, The Record and StateScoop |
| Real harm | Yes — the governor confirms that some personal information was taken; several state online services offline for days |
| AI involvement | Unverified `unverified` — the state says the attacks of 20 and 25 December were AI-assisted, citing preliminary findings and speed; no tool or evidence published |
| Region | [United States](../../regions/us.md) |
| Archive ID | `2026-12-20-wyoming-state-servers-ai-assisted-attacks` |

<sub>**Why this classification:** A state government confirms attacks on its web servers, describes the last two as AI-assisted (`WEAPON`) and says personal information was taken (`EXFIL`), hence `incident` and `real_harm: true`. `high`: confirmed harm at one state government, extent unknown. `ai_involvement: unverified` because the label is an official assessment with nothing technical published. The record is dated to the two attacks the AI statements cover; the incidents of 8 and 9 December are context. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Offensive AI capability evolution](../../topics/offensive-ai.md)

**Related records:**

- `2026-12-02` [Attacks on unemployment-insurance systems in at least 17 US states take portals offline; Maryland declares a state of emergency over what it calls AI-driven cybersecurity incidents](2026-12-02-us-state-unemployment-systems-ai-driven-attacks.md)<br>  <sub>The multi-state wave earlier in the month, behind the emergencies in Maryland, Missouri and Kansas; Wyoming officials reported no known connection</sub>
- `2026-12-09` [NemesIIS (CVE-2026-142748): ARTEX AI agents ran post-exploitation in the mass exploitation of a critical ASP.NET flaw, hunting machine keys and cloud secrets, Microsoft and four security firms report](2026-12-09-nemesiis-artex-agents-aspnet-mass-exploitation.md)<br>  <sub>The mass exploitation that Wyoming's CIO named as the state's 9 December incident</sub>
- `2026-12-09` [NemesIIS: a Chinese-speaking operator's exposed files show web shells on dozens of US government servers within a day of the patch; InfraWatch says it almost certainly used ARTEX, SOCRadar and Hudson Rock could not confirm the tool](2026-12-09-artex-nemesiis-us-government-servers.md)<br>  <sub>One operator's NemesIIS campaign against US government servers; nothing published ties Wyoming to that operator</sub>
- `2026-12-04` [Greece calls an attack on the state's core digital-government systems one of the most serious it has faced; the minister says the pattern of intrusion attempts resembles AI tools](2026-12-04-greece-government-services-ai-assisted-attack.md)<br>  <sub>Another government that inferred AI use from how the attack behaved, without publishing evidence</sub>

---

[← 2026-12 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-12/2026-12-20-wyoming-state-servers-ai-assisted-attacks.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
