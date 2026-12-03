---
id: 2026-10-22-european-commission-ai-assisted-cyber-campaign
title: "European Commission confirms an AI-assisted cyber campaign that took applications offline and leaked EU Academy users' data"
title_zh: "欧盟委员会确认遭 AI 辅助网络攻击：多个应用下线，EU Academy 用户数据泄露"
title_ja: "欧州委員会、AIを使ったサイバー攻撃キャンペーンを確認——複数のアプリケーションを停止、EU Academy利用者のデータが流出"
title_ko: "EU 집행위원회, AI 지원 사이버 공격 캠페인 확인… 애플리케이션 중단·EU Academy 이용자 데이터 유출"
title_de: "EU-Kommission bestätigt KI-gestützte Cyberkampagne: Anwendungen vom Netz genommen, Daten von EU-Academy-Nutzern abgeflossen"
title_fr: "La Commission européenne confirme une campagne cyber assistée par IA qui a mis des applications hors ligne et fait fuiter des données d'utilisateurs de l'EU Academy"
title_es: "La Comisión Europea confirma una campaña cibernética asistida por IA que dejó aplicaciones fuera de línea y filtró datos de usuarios de EU Academy"
date: 2026-10-22
date_raw: "2026-10-22 (detected; confirmed 2026-10-26); first public confirmation at the midday briefing 2026-11-19 after a Politico report; EU Academy data leak confirmed 2026-11-23"
date_precision: day

kind: incident
type: [WEAPON, EXFIL]
severity: high
confidence: A
real_harm: true
ai_involvement: confirmed

region: [EU]

summary: |
  **On 19 November 2026 the European Commission confirmed it had been hit by a cyber campaign first detected on 22 October and confirmed on 26 October, and its spokesperson Thomas Regnier said that "following our investigation, we can confirm that this was an AI generated cyber campaign", carried out with "an AI tool that is publicly available".** As a protective measure the Commission temporarily took down several applications, most of which had been restored by 19 November; it said it was in close contact with CERT-EU and the European Data Protection Supervisor (EDPS), had found no evidence of a data breach affecting Commission staff as a whole, and was not aware of any ransom demand. The confirmation followed a Politico report that day which, per SecurityWeek and Infosecurity Magazine, said the HR platform Sysper, the medical-reimbursement system and translation systems were disrupted and that the ARTEX tool was used; the Commission did not name the tool. On 23 November Regnier said the EU Academy learning platform had been affected and that the campaign "resulted in leak of personal data of EU Academy users", including names and email addresses of external users; public access to the platform was disabled, users were informed by a notice on its website rather than individually, the EDPS was notified, and the scale of the leak remained under investigation. No attribution has been made.

summary_zh: |
  **2026 年 11 月 19 日，欧盟委员会确认遭到一场网络攻击活动，该活动于 10 月 22 日首次被发现、10 月 26 日得到确认；委员会发言人 Thomas Regnier 表示，“根据我们的调查，可以确认这是一场由 AI 生成的网络攻击活动”，使用的是“一款公开可得的 AI 工具”。** 作为防护措施，委员会临时下线了多个应用，截至 11 月 19 日大部分已恢复；委员会称正与 CERT-EU 和欧洲数据保护监督官（EDPS）保持密切联系，没有发现影响委员会全体员工的数据泄露证据，也不知道有任何勒索要求。这一确认是在 Politico 当天的报道之后作出的；据 SecurityWeek 和 Infosecurity Magazine 转述，Politico 称人事平台 Sysper、医疗报销系统和翻译系统受到干扰，并称攻击使用了 ARTEX 工具，委员会则没有点名工具。11 月 23 日，Regnier 表示 EU Academy 学习平台受到影响，这场攻击“导致 EU Academy 用户的个人数据泄露”，包括外部用户的姓名和电子邮件地址；平台的公开访问已被关闭，用户是通过网站上的通告而非逐一通知获悉的，EDPS 已获通报，泄露规模仍在调查。尚未作出攻击者归属。

summary_ja: |
  **2026年11月19日、欧州委員会は10月22日に初めて検知され10月26日に確認されたサイバー攻撃キャンペーンの被害を認め、報道官のThomas Regnierは「調査の結果、これはAIによって生成されたサイバーキャンペーンだったと確認できる」と述べ、「一般に入手可能なAIツール」が使われたとした。** 委員会は防護措置として複数のアプリケーションを一時停止し、11月19日までに大半が復旧した。CERT-EUおよび欧州データ保護監察官（EDPS）と緊密に連絡を取っており、委員会職員全体に影響するデータ侵害の証拠は見つかっておらず、身代金要求も把握していないという。この確認は同日のPolitico報道を受けたもので、SecurityWeekとInfosecurity Magazineによると、Politicoは人事プラットフォームSysper、医療費精算システム、翻訳システムに障害が出たこと、ARTEXツールが使われたことを報じたが、委員会はツール名を明らかにしていない。11月23日、Regnier報道官は学習プラットフォームEU Academyが影響を受け、キャンペーンが「EU Academy利用者の個人データの流出につながった」と述べ、外部利用者の氏名とメールアドレスが含まれるとした。プラットフォームの一般公開は停止され、利用者には個別ではなくウェブサイト上の告知で知らされ、EDPSに通知され、流出の規模は調査中である。攻撃者の特定は行われていない。

summary_ko: |
  **2026년 11월 19일 EU 집행위원회는 10월 22일 처음 탐지되고 10월 26일 확인된 사이버 공격 캠페인의 피해를 확인했으며, Thomas Regnier 대변인은 "조사 결과 이것이 AI가 생성한 사이버 캠페인이었음을 확인할 수 있다"며 "공개적으로 구할 수 있는 AI 도구"가 쓰였다고 말했다.** 집행위는 보호 조치로 여러 애플리케이션을 일시 중단했고 11월 19일까지 대부분 복구했다. CERT-EU, 유럽 데이터보호감독관(EDPS)과 긴밀히 연락하고 있으며, 집행위 직원 전체에 영향을 준 데이터 침해의 증거는 찾지 못했고 몸값 요구도 알지 못한다고 밝혔다. 이 확인은 같은 날 Politico 보도 뒤에 나왔다. SecurityWeek와 Infosecurity Magazine에 따르면 Politico는 인사 플랫폼 Sysper, 의료비 정산 시스템, 번역 시스템이 차질을 빚었고 ARTEX 도구가 쓰였다고 보도했지만, 집행위는 도구를 거명하지 않았다. 11월 23일 Regnier 대변인은 학습 플랫폼 EU Academy가 영향을 받아 캠페인이 "EU Academy 이용자의 개인정보 유출로 이어졌다"고 말했으며, 외부 이용자의 이름과 이메일 주소가 포함됐다. 플랫폼의 공개 접근은 차단됐고 이용자에게는 개별 연락이 아니라 웹사이트 공지로 알렸으며, EDPS에 통보했고 유출 규모는 조사 중이다. 공격 주체는 특정되지 않았다.

summary_de: |
  **Am 19. November 2026 bestätigte die Europäische Kommission, Ziel einer Cyberkampagne geworden zu sein, die am 22. Oktober erstmals entdeckt und am 26. Oktober bestätigt worden war; ihr Sprecher Thomas Regnier sagte, „nach unserer Untersuchung können wir bestätigen, dass dies eine KI-generierte Cyberkampagne war“, ausgeführt mit „einem öffentlich verfügbaren KI-Werkzeug“.** Als Schutzmaßnahme nahm die Kommission vorübergehend mehrere Anwendungen vom Netz, von denen die meisten bis zum 19. November wiederhergestellt waren; sie stehe in engem Kontakt mit CERT-EU und dem Europäischen Datenschutzbeauftragten (EDSB), habe keine Belege für eine Datenpanne, die das Kommissionspersonal insgesamt betreffe, und wisse von keiner Lösegeldforderung. Die Bestätigung folgte auf einen Politico-Bericht vom selben Tag, der laut SecurityWeek und Infosecurity Magazine Störungen der HR-Plattform Sysper, des Systems für Arztkostenerstattungen und von Übersetzungssystemen sowie den Einsatz des Werkzeugs ARTEX meldete; die Kommission nannte kein Werkzeug. Am 23. November sagte Regnier, die Lernplattform EU Academy sei betroffen und die Kampagne habe „zu einem Abfluss personenbezogener Daten von EU-Academy-Nutzern geführt“, darunter Namen und E-Mail-Adressen externer Nutzer; der öffentliche Zugang zur Plattform wurde gesperrt, die Nutzer wurden über einen Hinweis auf der Website statt einzeln informiert, der EDSB wurde benachrichtigt, und das Ausmaß des Abflusses wird noch untersucht. Eine Zuschreibung gibt es nicht.

summary_fr: |
  **Le 19 novembre 2026, la Commission européenne a confirmé avoir été visée par une campagne cyber détectée pour la première fois le 22 octobre et confirmée le 26 octobre, et son porte-parole Thomas Regnier a déclaré qu'« à la suite de notre enquête, nous pouvons confirmer qu'il s'agissait d'une campagne cyber générée par IA », menée avec « un outil d'IA accessible au public ».** Par mesure de protection, la Commission a temporairement mis hors ligne plusieurs applications, dont la plupart avaient été rétablies au 19 novembre ; elle a dit rester en contact étroit avec le CERT-EU et le Contrôleur européen de la protection des données (CEPD), n'avoir détecté aucune preuve d'une violation de données touchant le personnel de la Commission dans son ensemble et n'avoir connaissance d'aucune demande de rançon. Cette confirmation a suivi un article de Politico du même jour qui, selon SecurityWeek et Infosecurity Magazine, faisait état de perturbations de la plateforme RH Sysper, du système de remboursement des frais médicaux et de systèmes de traduction, et de l'usage de l'outil ARTEX ; la Commission n'a nommé aucun outil. Le 23 novembre, Thomas Regnier a indiqué que la plateforme d'apprentissage EU Academy avait été touchée et que la campagne avait « entraîné une fuite de données personnelles d'utilisateurs de l'EU Academy », dont les noms et adresses électroniques d'utilisateurs externes ; l'accès public à la plateforme a été coupé, les utilisateurs ont été informés par un avis sur le site plutôt qu'individuellement, le CEPD a été notifié et l'ampleur de la fuite reste à l'étude. Aucune attribution n'a été faite.

summary_es: |
  **El 19 de noviembre de 2026, la Comisión Europea confirmó haber sufrido una campaña cibernética detectada por primera vez el 22 de octubre y confirmada el 26 de octubre, y su portavoz Thomas Regnier dijo que "tras nuestra investigación, podemos confirmar que fue una campaña cibernética generada por IA", llevada a cabo con "una herramienta de IA de acceso público".** Como medida de protección, la Comisión desconectó temporalmente varias aplicaciones, la mayoría restablecidas el 19 de noviembre; dijo estar en estrecho contacto con el CERT-EU y el Supervisor Europeo de Protección de Datos (SEPD), no haber detectado pruebas de una brecha de datos que afectara al personal de la Comisión en su conjunto y no tener constancia de ninguna petición de rescate. La confirmación llegó tras un artículo de Politico de ese día que, según SecurityWeek e Infosecurity Magazine, informaba de interrupciones en la plataforma de recursos humanos Sysper, el sistema de reembolsos médicos y los sistemas de traducción, y del uso de la herramienta ARTEX; la Comisión no nombró la herramienta. El 23 de noviembre, Regnier dijo que la plataforma de aprendizaje EU Academy se había visto afectada y que la campaña "provocó la filtración de datos personales de usuarios de EU Academy", incluidos nombres y direcciones de correo de usuarios externos; se desactivó el acceso público a la plataforma, se informó a los usuarios mediante un aviso en el sitio web y no individualmente, se notificó al SEPD y el alcance de la filtración sigue en investigación. No se ha hecho ninguna atribución.

sources:
  - url: https://audiovisual.ec.europa.eu/en/media/video/I-298222
    label: "European Commission Audiovisual Service: midday briefing 2026-11-19, 'Cyber campaign against the European Commission: Q&A' (I-298222, with transcript)"
  - url: https://audiovisual.ec.europa.eu/en/media/video/I-298395
    label: "European Commission Audiovisual Service: midday briefing 2026-11-23, EU Academy data leak (I-298395, with transcript)"
  - url: https://www.securityweek.com/european-commission-confirms-ai-assisted-cyberattack-disrupted-services/
    label: SecurityWeek (2026-11-20)
  - url: https://www.infosecurity-magazine.com/news/commission-ai-attack-systems/
    label: Infosecurity Magazine (2026-11-19)
  - url: https://www.theregister.com/cyber-crime/2026/11/24/european-commission-confirms-personal-data-stolen-in-ai-assisted-cyberattack/5311834
    label: The Register (2026-11-24, EU Academy data and EDPS comment)
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.40"
---

# European Commission confirms an AI-assisted cyber campaign that took applications offline and leaked EU Academy users' data

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

## Summary

**On 19 November 2026 the European Commission confirmed it had been hit by a cyber campaign first detected on 22 October and confirmed on 26 October, and its spokesperson Thomas Regnier said that "following our investigation, we can confirm that this was an AI generated cyber campaign", carried out with "an AI tool that is publicly available".** As a protective measure the Commission temporarily took down several applications, most of which had been restored by 19 November; it said it was in close contact with CERT-EU and the European Data Protection Supervisor (EDPS), had found no evidence of a data breach affecting Commission staff as a whole, and was not aware of any ransom demand. The confirmation followed a Politico report that day which, per SecurityWeek and Infosecurity Magazine, said the HR platform Sysper, the medical-reimbursement system and translation systems were disrupted and that the ARTEX tool was used; the Commission did not name the tool. On 23 November Regnier said the EU Academy learning platform had been affected and that the campaign "resulted in leak of personal data of EU Academy users", including names and email addresses of external users; public access to the platform was disabled, users were informed by a notice on its website rather than individually, the EDPS was notified, and the scale of the leak remained under investigation. No attribution has been made.

## Attack chain

```mermaid
flowchart LR
    A["Cyber campaign using a publicly available<br/>AI tool, per the Commission"]:::entry
    B["Detected 22 Oct, confirmed 26 Oct;<br/>a series of incidents"]:::step
    C["Several applications taken down as a<br/>precaution; most restored by 19 Nov"]:::step
    D["EU Academy affected: names and email<br/>addresses of external users leaked;<br/>platform access disabled"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**The 19 November briefing.** Asked about a Politico report at the Commission's midday briefing, spokesperson Thomas Regnier said the Commission "has recently taken necessary steps in response to a detected cyber campaign. As a protective and preventive measure, we temporarily took down several applications, and most of them have since then been restored." He said the incident "was detected on the 22nd of October and it was confirmed following the initial investigation on the 26th of October", that the Commission was in close contact with CERT-EU and the EDPS, and that "we have not detected any evidence of a data breach affecting Commission staff as a whole". He was not aware of any ransom demand and declined to discuss attribution or goals. Asked whether AI tools were used, he said: "following our investigation, we can confirm that this was an AI generated cyber campaign. Yes, indeed. So a misuse of an AI tool", and later that "it was an AI tool that is publicly available" and "we can confirm that this was done with AI tools." He described it as "a campaign, so there was a series of incidents" and declined to characterise its scale.

**What the press reported.** SecurityWeek and Infosecurity Magazine relay Politico's report that the attack potentially compromised large amounts of data, caused disruption lasting more than ten days, and affected the HR platform Sysper, the MyPMO medical-reimbursement system and translation systems, and that it used the ARTEX AI penetration-testing tool. The Politico article itself was not readable for this record, and the Commission has not confirmed which systems were affected or named ARTEX. Infosecurity also quotes a Commission statement that the attack targeted "individual systems". SecurityWeek notes that CERT-EU had warned about two weeks earlier of threat actors using ARTEX against its constituency.

**The EU Academy leak.** At the 23 November briefing Regnier said: "we can confirm that the EU Academy platform has been affected by the detected cyber campaign against the Commission. This resulted in leak of personal data of EU Academy users." He said the affected people were external users of the platform, which offers courses on EU policies, that the confirmed leak included names and email addresses, that public access had been disabled and that users were informed through a general message on the EU Academy website rather than by individual email; the EDPS had been informed and the exact scale was still under investigation. The Register adds that the EDPS confirmed it had been "informed and notified in phases", and that a separate notice says the platform will be offline from 11 November 2026 to 14 January 2027 while it is rebuilt, with all users required to register again.

**How it is graded.** `incident`: an EU institution confirms a real cyber campaign against its systems with a personal-data leak. `WEAPON`: the Commission says the campaign was carried out with a publicly available AI tool. `EXFIL`: personal data of EU Academy users, including names and email addresses, was leaked. `real_harm: true`. `high`, not `critical`: the confirmed data loss is names and email addresses of external platform users, no staff-wide breach was found, and most applications were restored; the scale is still under investigation. Confidence `A` for the spokesperson's statements in the Commission's own briefing recordings. `ai_involvement: confirmed` because the affected institution states, after its investigation, that the campaign used an AI tool; it has not explained how it determined this or named the tool.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | European Commission Audiovisual Service: midday briefing 2026-11-19, 'Cyber campaign against the European Commission: Q&A' (I-298222, with transcript) | <https://audiovisual.ec.europa.eu/en/media/video/I-298222> |
| 2 | European Commission Audiovisual Service: midday briefing 2026-11-23, EU Academy data leak (I-298395, with transcript) | <https://audiovisual.ec.europa.eu/en/media/video/I-298395> |
| 3 | SecurityWeek (2026-11-20) | <https://www.securityweek.com/european-commission-confirms-ai-assisted-cyberattack-disrupted-services/> |
| 4 | Infosecurity Magazine (2026-11-19) | <https://www.infosecurity-magazine.com/news/commission-ai-attack-systems/> |
| 5 | The Register (2026-11-24, EU Academy data and EDPS comment) | <https://www.theregister.com/cyber-crime/2026/11/24/european-commission-confirms-personal-data-stolen-in-ai-assisted-cyberattack/5311834> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-10-22` (raw: detected 2026-10-22, confirmed 2026-10-26; publicly confirmed 2026-11-19; EU Academy data leak confirmed 2026-11-23, precision `day`) |
| Kind | Real incident `incident` |
| Type | [`WEAPON`](../../taxonomy/types.md#weapon) [`EXFIL`](../../taxonomy/types.md#exfil) |
| Severity | **High** `high` |
| Confidence | **A** — the Commission spokesperson's statements in the Commission's own briefing recordings; SecurityWeek, Infosecurity Magazine and The Register report from them |
| Real harm | Yes — several applications taken offline; names and email addresses of EU Academy users leaked; platform access disabled |
| AI involvement | Confirmed `confirmed` — stated by the Commission after its investigation ("a publicly available" AI tool); the tool is not named and the basis is not explained |
| Region | [Europe](../../regions/eu.md) |
| Archive ID | `2026-10-22-european-commission-ai-assisted-cyber-campaign` |

<sub>**Why this classification:** An EU institution confirms a real cyber campaign, carried out with an AI tool by its own account (`WEAPON`), that leaked users' personal data (`EXFIL`), hence `incident` and `real_harm: true`. `high`: confirmed loss limited so far to names and email addresses of external users, with no staff-wide breach found and most applications restored. `ai_involvement: confirmed` on the institution's own post-investigation statement, while the unnamed tool and Politico's ARTEX claim are kept separate. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Offensive AI capability evolution](../../topics/offensive-ai.md)

**Related records:**

- `2026-11-24` [Switzerland's NCSC confirms its first successful AI-agent cyberattacks, including on critical-infrastructure operators](../2026-11/2026-11-24-swiss-ncsc-first-ai-agent-attacks.md)<br>  <sub>Another European public body confirming successful AI-agent attacks the same month</sub>
- `2026-11-25` [Canada says attackers apparently using AI-enabled tools breached its NEXCOL export-permit system, affecting about 125,000 documents](../2026-11/2026-11-25-canada-nexcol-export-permit-breach.md)<br>  <sub>A national government breach attributed to AI-enabled tools a month later</sub>
- `2026-11-05` ["Hacking on Autopilot": Check Point reconstructs ARTEX cybercrime campaigns from recovered operator consoles](../2026-11/2026-11-05-artex-hacking-on-autopilot-cybercrime.md)<br>  <sub>Research on the framework Politico said was used</sub>

---

[← 2026-10 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-10/2026-10-22-european-commission-ai-assisted-cyber-campaign.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
