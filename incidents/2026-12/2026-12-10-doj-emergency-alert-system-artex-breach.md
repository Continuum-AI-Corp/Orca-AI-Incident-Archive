---
id: 2026-12-10-doj-emergency-alert-system-artex-breach
title: "US Justice Department confirms a breach of a legacy emergency-alert system; Gambit Security says attackers whose ARTEX logs were exposed copied files on 10 December and used AI to study it, which DOJ has not confirmed"
title_zh: "美国司法部确认一套旧版紧急通知系统遭入侵；Gambit Security 称，ARTEX 日志外泄的攻击者于 12 月 10 日复制了文件并用 AI 研究该系统，司法部未确认这一点"
title_ja: "米司法省、旧式の緊急通報システムへの侵入を認める　Gambit Securityは、ARTEXのログを露出させた攻撃者が12月10日にファイルを複製しAIでシステムを分析したとするが、司法省は確認せず"
title_ko: "미 법무부, 구형 비상 알림 시스템 침해 확인… Gambit Security \"ARTEX 로그가 노출된 공격자들이 12월 10일 파일 복사하고 AI로 시스템 분석\", 법무부는 확인 안 해"
title_de: "US-Justizministerium bestätigt Einbruch in ein altes Notfall-Alarmsystem; laut Gambit Security kopierten Angreifer, deren ARTEX-Logs offenlagen, am 10. Dezember Dateien und untersuchten das System mit KI, was das Ministerium nicht bestätigt hat"
title_fr: "Le ministère américain de la Justice confirme l'intrusion dans un ancien système d'alerte d'urgence ; selon Gambit Security, des attaquants dont les journaux ARTEX étaient exposés ont copié des fichiers le 10 décembre et étudié le système avec l'IA, ce que le ministère n'a pas confirmé"
title_es: "El Departamento de Justicia de EE. UU. confirma una intrusión en un antiguo sistema de alertas de emergencia; según Gambit Security, atacantes cuyos registros de ARTEX quedaron expuestos copiaron archivos el 10 de diciembre y estudiaron el sistema con IA, algo que el departamento no ha confirmado"
date: 2026-12-10
date_raw: "files copied 2026-12-10 (Gambit Security report, per Politico); Gambit notified DOJ late in the week of 2026-12-07; server offline by 2026-12-13 (verified by Forbes); first reported by Forbes 2026-12-16, DOJ confirmation the same day"
date_precision: day

kind: incident
type: [WEAPON, EXFIL]
severity: high
confidence: B
real_harm: true
ai_involvement: unverified

region: [US]

summary: |
  **The US Department of Justice confirmed on 16 December 2026 that a cyberattack "impacted a legacy system that was being decommissioned", which it has taken offline and is investigating; according to Forbes and Politico, the system is DOJ's service for sending emergency alerts to its personnel, and the intrusion was found by the Israeli firm Gambit Security in the attackers' own logs, left exposed on a server running the ARTEX AI attack framework.** Gambit's report, which is not public and which Politico obtained, says the attackers exploited a vulnerability in a widely used Microsoft platform, used artificial intelligence to analyse the system's vulnerabilities and identify other potential targets, and copied files, including from the system's databases, on 10 December; "We believe the data includes phone numbers as well as textual communication," the firm said. A source told Forbes there was evidence the attackers stole data on federal law-enforcement personnel. The researchers alerted DOJ late the previous week, and Forbes verified that the service's AWS GovCloud server was offline by 13 December. DOJ has not said whether data was taken, how many people are affected, or whether it found evidence that AI was used. BleepingComputer, The Register and Security Affairs place the breach in the NemesIIS (CVE-2026-142748) exploitation wave; The Hacker News notes that the exact flaw has not been publicly identified, and no public account ties the intrusion to the operator who planted web shells on dozens of US government servers that week. SOCRadar told Forbes that a different group had put the same alert system on its target list without attacking it. The AI attribution rests on a non-public report as described by the press, so AI involvement is recorded as `unverified`.

summary_zh: |
  **美国司法部于 2026 年 12 月 16 日确认，一次网络攻击“影响了一套正在退役的旧系统”，该系统已下线，事件正在调查中；据《福布斯》和 Politico 报道，这套系统是司法部向其工作人员发送紧急通知的服务，入侵是以色列公司 Gambit Security 在攻击者自己的日志中发现的，这些日志暴露在一台运行 ARTEX AI 攻击框架的服务器上。** Gambit 的报告未公开，Politico 拿到了这份报告。报告称，攻击者利用了一个广泛使用的微软平台中的漏洞，用人工智能分析该系统的弱点并寻找其他潜在目标，并于 12 月 10 日复制了文件，包括系统数据库中的文件；该公司称：“我们认为这些数据包括电话号码以及文字通信内容。”一名消息人士对《福布斯》说，有证据表明攻击者窃取了联邦执法人员的数据。研究人员在前一周的周末前后通知了司法部，《福布斯》核实该服务所在的 AWS GovCloud 服务器到 12 月 13 日已下线。司法部没有说明是否有数据被窃、多少人受影响，也没有说明是否发现了使用 AI 的证据。BleepingComputer、The Register 和 Security Affairs 把这起入侵放在 NemesIIS（CVE-2026-142748）利用浪潮中；The Hacker News 指出，具体被利用的漏洞尚未公开确认，也没有公开说法把这起入侵和当周在数十台美国政府服务器上植入 Web shell 的那名攻击者联系起来。SOCRadar 对《福布斯》说，另一伙人曾把同一套通知系统列入目标清单，但没有发起攻击。AI 归因依据的是媒体转述的一份未公开报告，因此 AI 参与记为 `unverified`。

summary_ja: |
  **米司法省は2026年12月16日、サイバー攻撃が「廃止作業中の旧システムに影響した」と認め、システムをオフラインにして調査中だとした。ForbesとPoliticoによると、このシステムは司法省が職員に緊急通報を送るためのサービスで、侵入はイスラエルのGambit Securityが、AI攻撃フレームワークARTEXを動かすサーバー上に露出していた攻撃者自身のログから見つけた。** Politicoが入手した非公開のGambitの報告書によると、攻撃者は広く使われているMicrosoftのプラットフォームの脆弱性を突き、人工知能を使ってシステムの弱点を分析し他の標的候補を探し、12月10日にシステムのデータベース内のものを含むファイルを複製した。同社は「データには電話番号とテキストのやり取りが含まれているとみている」としている。関係者はForbesに、攻撃者が連邦法執行機関の職員に関するデータを盗んだ証拠があると語った。研究者は前週の後半に司法省へ通知し、ForbesはサービスのAWS GovCloudサーバーが12月13日までにオフラインになったことを確認した。司法省は、データが盗まれたか、何人が影響を受けたか、AIが使われた証拠を見つけたかを明らかにしていない。BleepingComputer、The Register、Security Affairsはこの侵入をNemesIIS（CVE-2026-142748）悪用の波の中に位置づけるが、The Hacker Newsは悪用された具体的な脆弱性は公表されていないと指摘しており、その週に米政府サーバー数十台にWebシェルを設置した攻撃者とこの侵入を結び付ける公開情報もない。SOCRadarはForbesに、別のグループが同じ通報システムを標的リストに載せていたが攻撃はしていないと語った。AIの関与は報道が伝える非公開の報告書に基づくため、`unverified` とする。

summary_ko: |
  **미국 법무부는 2026년 12월 16일 사이버 공격이 "폐기 중이던 구형 시스템에 영향을 미쳤다"고 확인하고, 시스템을 오프라인으로 전환해 조사 중이라고 밝혔다. Forbes와 Politico에 따르면 이 시스템은 법무부가 직원들에게 비상 알림을 보내는 서비스이며, 침입은 이스라엘 업체 Gambit Security가 AI 공격 프레임워크 ARTEX를 구동하는 서버에 노출된 공격자 자신의 로그에서 발견했다.** Politico가 입수한 비공개 Gambit 보고서에 따르면 공격자들은 널리 쓰이는 Microsoft 플랫폼의 취약점을 악용했고, 인공지능으로 시스템의 약점을 분석하고 다른 잠재적 표적을 찾았으며, 12월 10일 시스템 데이터베이스 안의 것을 포함한 파일을 복사했다. 이 회사는 "데이터에 전화번호와 문자 메시지 내용이 포함된 것으로 본다"고 밝혔다. 한 소식통은 Forbes에 공격자들이 연방 법집행 인력의 데이터를 훔쳤다는 증거가 있다고 말했다. 연구진은 그 전주 후반에 법무부에 알렸고, Forbes는 해당 서비스의 AWS GovCloud 서버가 12월 13일까지 오프라인이 된 것을 확인했다. 법무부는 데이터가 유출됐는지, 몇 명이 영향을 받았는지, AI가 사용된 증거를 찾았는지 밝히지 않았다. BleepingComputer, The Register, Security Affairs는 이 침해를 NemesIIS(CVE-2026-142748) 악용 물결의 일부로 보지만, The Hacker News는 악용된 정확한 취약점이 공개적으로 확인되지 않았다고 지적했으며, 그 주에 미국 정부 서버 수십 대에 웹 셸을 심은 공격자와 이 침입을 연결하는 공개 자료도 없다. SOCRadar는 Forbes에 다른 그룹이 같은 알림 시스템을 표적 목록에 올렸지만 공격하지는 않았다고 말했다. AI 관련 주장은 언론이 전한 비공개 보고서에 근거하므로 AI 관여는 `unverified`로 기록한다.

summary_de: |
  **Das US-Justizministerium bestätigte am 16. Dezember 2026, dass ein Cyberangriff „ein Altsystem betraf, das gerade außer Betrieb genommen wurde“; es sei vom Netz genommen und werde untersucht. Laut Forbes und Politico handelt es sich um den Dienst des Ministeriums für Notfallwarnungen an seine Beschäftigten, und entdeckt hat den Einbruch die israelische Firma Gambit Security in den eigenen Logs der Angreifer, die offen auf einem Server mit dem KI-Angriffsframework ARTEX lagen.** Gambits nicht öffentlicher Bericht, der Politico vorliegt, besagt, dass die Angreifer eine Schwachstelle in einer weit verbreiteten Microsoft-Plattform ausnutzten, mit künstlicher Intelligenz die Schwächen des Systems analysierten und weitere mögliche Ziele suchten und am 10. Dezember Dateien kopierten, auch aus den Datenbanken des Systems; „Wir gehen davon aus, dass die Daten Telefonnummern sowie Textkommunikation enthalten“, so die Firma. Eine Quelle sagte Forbes, es gebe Hinweise, dass die Angreifer Daten über Bundespolizeipersonal stahlen. Die Forscher alarmierten das Ministerium Ende der Vorwoche, und Forbes stellte fest, dass der AWS-GovCloud-Server des Dienstes am 13. Dezember offline war. Das Ministerium hat nicht gesagt, ob Daten abgeflossen sind, wie viele Menschen betroffen sind und ob es Belege für den Einsatz von KI gefunden hat. BleepingComputer, The Register und Security Affairs ordnen den Einbruch der Ausnutzungswelle von NemesIIS (CVE-2026-142748) zu; The Hacker News merkt an, dass die genaue Lücke nicht öffentlich benannt ist, und keine öffentliche Darstellung verbindet den Einbruch mit dem Angreifer, der in jener Woche Web-Shells auf Dutzenden US-Regierungsservern platzierte. SOCRadar sagte Forbes, eine andere Gruppe habe dasselbe Alarmsystem auf ihre Zielliste gesetzt, aber nicht angegriffen. Die KI-Zuschreibung beruht auf einem nicht öffentlichen Bericht in der Darstellung der Presse; die KI-Beteiligung wird daher als `unverified` geführt.

summary_fr: |
  **Le ministère américain de la Justice a confirmé le 16 décembre 2026 qu'une cyberattaque « a touché un système ancien en cours de mise hors service », désormais hors ligne et faisant l'objet d'une enquête ; selon Forbes et Politico, il s'agit du service du ministère qui envoie des alertes d'urgence à son personnel, et l'intrusion a été découverte par la société israélienne Gambit Security dans les propres journaux des attaquants, laissés exposés sur un serveur faisant tourner le framework d'attaque par IA ARTEX.** Le rapport de Gambit, non public et obtenu par Politico, indique que les attaquants ont exploité une vulnérabilité d'une plateforme Microsoft très répandue, ont utilisé l'intelligence artificielle pour analyser les faiblesses du système et repérer d'autres cibles potentielles, et ont copié des fichiers, y compris dans les bases de données du système, le 10 décembre ; « Nous pensons que les données comprennent des numéros de téléphone ainsi que des communications textuelles », écrit la société. Une source a déclaré à Forbes qu'il existait des preuves du vol de données sur des personnels fédéraux chargés de l'application de la loi. Les chercheurs ont alerté le ministère à la fin de la semaine précédente, et Forbes a vérifié que le serveur AWS GovCloud du service était hors ligne le 13 décembre. Le ministère n'a pas dit si des données ont été prises, combien de personnes sont concernées ni s'il a trouvé des preuves de l'usage de l'IA. BleepingComputer, The Register et Security Affairs rattachent l'intrusion à la vague d'exploitation de NemesIIS (CVE-2026-142748) ; The Hacker News note que la faille exacte n'a pas été identifiée publiquement, et aucun compte rendu public ne relie l'intrusion à l'opérateur qui a déposé des web shells sur des dizaines de serveurs du gouvernement américain cette semaine-là. SOCRadar a indiqué à Forbes qu'un autre groupe avait inscrit le même système d'alerte sur sa liste de cibles sans l'attaquer. L'attribution à l'IA repose sur un rapport non public tel que décrit par la presse ; l'implication de l'IA est donc notée `unverified`.

summary_es: |
  **El Departamento de Justicia de EE. UU. confirmó el 16 de diciembre de 2026 que un ciberataque «afectó a un sistema antiguo que estaba en proceso de retirada», que ha desconectado y está investigando; según Forbes y Politico, se trata del servicio del departamento para enviar alertas de emergencia a su personal, y la intrusión la descubrió la empresa israelí Gambit Security en los propios registros de los atacantes, expuestos en un servidor que ejecutaba el framework de ataque con IA ARTEX.** El informe de Gambit, que no es público y que obtuvo Politico, dice que los atacantes explotaron una vulnerabilidad de una plataforma de Microsoft muy utilizada, usaron inteligencia artificial para analizar las debilidades del sistema e identificar otros posibles objetivos, y copiaron archivos, incluidos los de las bases de datos del sistema, el 10 de diciembre; «Creemos que los datos incluyen números de teléfono y comunicaciones de texto», afirmó la empresa. Una fuente dijo a Forbes que había pruebas de que los atacantes robaron datos de personal federal de las fuerzas del orden. Los investigadores avisaron al departamento a finales de la semana anterior, y Forbes verificó que el servidor de AWS GovCloud del servicio estaba desconectado el 13 de diciembre. El departamento no ha dicho si se sustrajeron datos, cuántas personas están afectadas ni si encontró pruebas del uso de IA. BleepingComputer, The Register y Security Affairs sitúan la intrusión en la oleada de explotación de NemesIIS (CVE-2026-142748); The Hacker News señala que la vulnerabilidad exacta no se ha identificado públicamente, y ningún relato público vincula la intrusión con el operador que colocó web shells en decenas de servidores del Gobierno de EE. UU. esa semana. SOCRadar dijo a Forbes que otro grupo había incluido el mismo sistema de alertas en su lista de objetivos sin atacarlo. La atribución a la IA se basa en un informe no público tal como lo describe la prensa, por lo que la implicación de la IA se registra como `unverified`.

sources:
  - url: https://www.forbes.com/sites/thomasbrewster/2026/12/16/justice-department-hit-in-massive-ai-powered-cyberattack-wave/
    label: "Forbes (2026-12-16, updated the same day with the DOJ statement; read via the Wayback Machine)"
  - url: https://www.politico.com/news/2026/12/16/doj-cyberattack-legacy-system-ai-microsoft-01216051
    label: "Politico (2026-12-16; read via the Wayback Machine)"
  - url: https://www.bleepingcomputer.com/news/security/us-justice-department-confirms-cyberattack-amid-ai-hacking-wave/
    label: BleepingComputer (2026-12-16)
  - url: https://thehackernews.com/2026/12/hackers-breach-us-justice-department.html
    label: The Hacker News (2026-12-17)
  - url: https://www.theregister.com/security/2026/12/17/us-justice-department-caught-up-in-ai-powered-nemesiis-hacking-spree/5317290
    label: "The Register (2026-12-17; with the DOJ statement given to The Register)"
  - url: https://securityaffairs.com/205755/hacking/ai-powered-attack-reportedly-breached-us-justice-department-exploiting-nemesiis-flaw.html
    label: Security Affairs (2026-12-16)
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.44"
---

# US Justice Department confirms a breach of a legacy emergency-alert system; Gambit Security says attackers whose ARTEX logs were exposed copied files on 10 December and used AI to study it, which DOJ has not confirmed

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: B](https://img.shields.io/badge/confidence-B-2359A8?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

> [!WARNING]
> **AI involvement is not confirmed.** What DOJ has said on the record is only that an incident "impacted a legacy system that was being decommissioned", that the system is offline and that the matter is under investigation; The Register notes that DOJ has not confirmed what data, if any, was stolen or whether it found evidence that the attackers used AI. Everything about ARTEX and AI comes from Gambit Security: its researcher Eyal Sela told Forbes the attackers left their logs on a server running ARTEX, and its report, which is not public and was described by Politico, says they used AI to analyse the system's vulnerabilities and look for other targets. No public technical evidence (logs, indicators, the framework's markers) has been released, and Gambit declined to name the victim; the identification of the system as DOJ's comes from an unnamed source quoted by Forbes. Hence `ai_involvement: unverified` and confidence `B`.

## Summary

**The US Department of Justice confirmed on 16 December 2026 that a cyberattack "impacted a legacy system that was being decommissioned", which it has taken offline and is investigating; according to Forbes and Politico, the system is DOJ's service for sending emergency alerts to its personnel, and the intrusion was found by the Israeli firm Gambit Security in the attackers' own logs, left exposed on a server running the ARTEX AI attack framework.** Gambit's report, which is not public and which Politico obtained, says the attackers exploited a vulnerability in a widely used Microsoft platform, used artificial intelligence to analyse the system's vulnerabilities and identify other potential targets, and copied files, including from the system's databases, on 10 December; "We believe the data includes phone numbers as well as textual communication," the firm said. A source told Forbes there was evidence the attackers stole data on federal law-enforcement personnel. The researchers alerted DOJ late the previous week, and Forbes verified that the service's AWS GovCloud server was offline by 13 December. DOJ has not said whether data was taken, how many people are affected, or whether it found evidence that AI was used. BleepingComputer, The Register and Security Affairs place the breach in the NemesIIS (CVE-2026-142748) exploitation wave; The Hacker News notes that the exact flaw has not been publicly identified, and no public account ties the intrusion to the operator who planted web shells on dozens of US government servers that week. SOCRadar told Forbes that a different group had put the same alert system on its target list without attacking it. The AI attribution rests on a non-public report as described by the press, so AI involvement is recorded as `unverified`.

## Attack chain

```mermaid
flowchart LR
    A["Vulnerability in a widely used Microsoft<br/>platform (Gambit); press links it to<br/>NemesIIS, flaw not publicly confirmed"]:::entry
    B["Attackers on a server running ARTEX;<br/>per Gambit, AI used to analyse the system's<br/>weaknesses and find other targets"]:::step
    C["10 Dec: files copied, including from databases<br/>believed to hold staff phone numbers and<br/>text communications (Gambit)"]:::step
    D["DOJ's legacy emergency-alert system on AWS<br/>GovCloud taken offline (by 13 Dec);<br/>DOJ confirms incident, investigating"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**How it came to light.** Forbes reported on 16 December that one attack in a wave of AI-powered attacks on vulnerable Microsoft systems had hit a federal crisis-communications system used to send emergency alerts to personnel. Gambit Security's researchers declined to name the affected department; a source with knowledge of the attacks told Forbes it was the Justice Department's alert system, run out of its Office of the Chief Information Officer, and that there was evidence the hackers stole data on federal law-enforcement personnel. Eyal Sela, Gambit's cybersecurity research lead, told Forbes he discovered the attack after the hackers inadvertently left their logs on a server running ARTEX, "a tool which harnesses multiple AI models to carry out cyberattacks". According to the same source, the researchers informed DOJ late the previous week; the service was hosted on an AWS GovCloud server managed by DOJ, and Forbes verified that the server was offline as of 13 December.

**What Gambit's report says.** Politico obtained the report, which Gambit has not published. According to Politico, it found that the hackers exploited a vulnerability in a widely used Microsoft platform to breach a system used to send crisis communications to federal employees during an emergency, that they "used artificial intelligence to analyze the system's vulnerabilities and identify other potential targets", and that they copied files, including those in the system's databases, on 10 December. "We believe the data includes phone numbers as well as textual communication," Gambit said. Forbes adds that the leaked records showed the attackers accessed specific databases that appeared to hold government employees' phone numbers and text communications, and that the severity of the attack is unclear. Gambit's chief strategy officer Curtis Simpson told Forbes that tools like ARTEX let almost anyone carry out damaging attacks. Gambit's public blog carries no post on this intrusion.

**What DOJ has said.** Before Forbes published, a DOJ spokesperson said the department "continues to assess the impact" of the Microsoft vulnerability and "is taking immediate steps to remediate it without disrupting operations". After publication it said: "The incident that occurred impacted a legacy system that was being decommissioned. It has been taken offline. The matter is under investigation, and there are no significant service disruptions to report at this time." The same statement was given to Forbes, Politico, Reuters (as quoted by BleepingComputer and The Hacker News) and The Register. The Register notes that DOJ has yet to confirm what, if any, data was stolen or whether it has found evidence that the attackers used AI; The Hacker News adds that DOJ has not said how many people are affected or whether any alerts were missed while the system was offline.

**Which flaw, and which attackers.** BleepingComputer, The Register and Security Affairs report the intrusion as part of the NemesIIS (CVE-2026-142748) exploitation wave, the ASP.NET flaw patched on 8 December and mass-exploited from 9 December. Gambit's own wording, as reported, is only "a vulnerability in a widely used Microsoft platform", DOJ's first statement refers to "the Microsoft vulnerability", and The Hacker News writes that "the exact flaw used in the intrusion has not been publicly identified". Whether the attackers are the Chinese-speaking operator whose exposed files showed web shells on 81 US government servers between 9 and 10 December (InfraWatch) "remains unclear", The Register says; The Hacker News notes that InfraWatch's report does not name the Justice Department and that no public account ties the alert-system intrusion to those records. Microsoft spokesperson Ben Hope told Forbes that Microsoft has seen attackers use publicly available agentic AI software such as ARTEX "to find and target remaining vulnerable systems at scale".

**A second group.** SOCRadar told Forbes that another group of hackers had added the same DOJ alert system to its list of targets but had not attempted an attack, and had also tried, using ARTEX, to breach a DOJ recruitment site for immigration judges with "no recorded outcome"; SOCRadar said it had seen no successful breach of any DOJ system in the activity it tracks. DOJ did not respond to Forbes on those attempts.

**Where the accounts differ.** Forbes's photo caption says DOJ confirmed to Forbes that one of its legacy systems "was targeted in AI-powered cyberattacks"; the DOJ statement Forbes quotes does not mention AI. BleepingComputer's headline and lead say the attack was "AI-powered" and exploited NemesIIS, wording that goes beyond both the DOJ statement and Gambit's reported description of the flaw. Accounts of who first received the DOJ statement differ (Forbes, Politico, Reuters); the wording is the same in all of them.

**How it is graded.** `incident`: DOJ confirms an incident on one of its systems and took the system offline. `WEAPON` because the researchers who found the intrusion say the attackers ran it from a server with the ARTEX AI attack framework and used AI against the system. `EXFIL` because Gambit's report says files were copied from the system, including from databases believed to hold staff phone numbers and messages; DOJ has not confirmed data loss. `real_harm: true`: a confirmed intrusion into a federal system that had to be taken offline, with reported copying of personnel data. `high`: a single federal system breached with likely exposure of personnel data, but no confirmed multi-organisation impact. Confidence `B`: mainstream reporting (Forbes, Politico) with the researchers on record and DOJ's statement, but the technical report is not public. `ai_involvement: unverified`, see the warning above.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | Forbes (2026-12-16, updated the same day with the DOJ statement; read via the Wayback Machine) | <https://www.forbes.com/sites/thomasbrewster/2026/12/16/justice-department-hit-in-massive-ai-powered-cyberattack-wave/> |
| 2 | Politico (2026-12-16; read via the Wayback Machine) | <https://www.politico.com/news/2026/12/16/doj-cyberattack-legacy-system-ai-microsoft-01216051> |
| 3 | BleepingComputer (2026-12-16) | <https://www.bleepingcomputer.com/news/security/us-justice-department-confirms-cyberattack-amid-ai-hacking-wave/> |
| 4 | The Hacker News (2026-12-17) | <https://thehackernews.com/2026/12/hackers-breach-us-justice-department.html> |
| 5 | The Register (2026-12-17; with the DOJ statement given to The Register) | <https://www.theregister.com/security/2026/12/17/us-justice-department-caught-up-in-ai-powered-nemesiis-hacking-spree/5317290> |
| 6 | Security Affairs (2026-12-16) | <https://securityaffairs.com/205755/hacking/ai-powered-attack-reportedly-breached-us-justice-department-exploiting-nemesiis-flaw.html> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-12-10` (raw: files copied 2026-12-10 (Gambit Security report, per Politico); Gambit notified DOJ late in the week of 2026-12-07; server offline by 2026-12-13 (verified by Forbes); first reported by Forbes 2026-12-16, DOJ confirmation the same day, precision `day`) |
| Kind | Real incident `incident` |
| Type | [`WEAPON`](../../taxonomy/types.md#weapon) [`EXFIL`](../../taxonomy/types.md#exfil) |
| Severity | **High** `high` |
| Confidence | **B** — Forbes and Politico reporting with Gambit Security on record and DOJ's statement; BleepingComputer, The Hacker News, The Register and Security Affairs; Gambit's report is not public |
| Real harm | Yes — DOJ confirms an incident that affected a legacy system, now offline; Gambit reports files copied from databases believed to hold staff phone numbers and messages, which DOJ has not confirmed |
| AI involvement | Unverified `unverified` — Gambit says the attackers' logs were on an ARTEX server and that they used AI to study the system; DOJ has not confirmed AI use and no technical evidence is public |
| Region | [United States](../../regions/us.md) |
| Archive ID | `2026-12-10-doj-emergency-alert-system-artex-breach` |

<sub>**Why this classification:** A DOJ-confirmed intrusion into a federal emergency-alert system that the researchers who found it attribute to attackers working from an ARTEX server and using AI (`WEAPON`), with files reportedly copied from its databases (`EXFIL`). `high`: one federal system and its staff data, not a multi-organisation compromise. `ai_involvement: unverified` and confidence `B` because the AI and data-theft claims rest on a non-public report and press accounts, while DOJ confirms only the incident. The record is kept separate from the NemesIIS records because the flaw used and the attackers' identity have not been publicly established. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Offensive AI capability evolution](../../topics/offensive-ai.md)

**Related records:**

- `2026-12-09` [NemesIIS: a Chinese-speaking operator's exposed files show web shells on dozens of US government servers within a day of the patch; InfraWatch says it almost certainly used ARTEX, SOCRadar and Hudson Rock could not confirm the tool](2026-12-09-artex-nemesiis-us-government-servers.md)<br>  <sub>The same week's ARTEX-linked campaign against US government servers; whether the same attackers are involved is unclear</sub>
- `2026-12-09` [NemesIIS (CVE-2026-142748): ARTEX AI agents ran post-exploitation in the mass exploitation of a critical ASP.NET flaw, hunting machine keys and cloud secrets, Microsoft and four security firms report](2026-12-09-nemesiis-artex-agents-aspnet-mass-exploitation.md)<br>  <sub>The exploitation wave the press places this breach in</sub>
- `2026-09-22` [Gambit: three AI harnesses stole 600,000 card records from online retailers](../2026-09/2026-09-22-gambit-ai-agent-retail-card-theft.md)<br>  <sub>An earlier campaign that Gambit Security reconstructed from an attacker's exposed staging server</sub>
- `2026-11-30` [CISA says it has responded to numerous incidents in which attackers used agentic offensive frameworks against US federal agencies, state and local governments and critical infrastructure](../2026-11/2026-11-30-cisa-agentic-offensive-frameworks-us-incidents.md)<br>  <sub>The US government's warning about agentic frameworks used against federal agencies</sub>

---

[← 2026-12 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-12/2026-12-10-doj-emergency-alert-system-artex-breach.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
