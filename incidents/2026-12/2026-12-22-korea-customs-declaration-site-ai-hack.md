---
id: 2026-12-22-korea-customs-declaration-site-ai-hack
title: "Korea Customs Service says a hack it judges to have used AI exposed data of about 860,000 travellers from its customs-declaration site; it has published no basis for the AI judgement"
title_zh: "韩国关税厅称旅客海关申报网站遭其判断为利用 AI 的黑客攻击，约 86 万人信息外泄，但未公布作出 AI 判断的依据"
title_ja: "韓国関税庁、旅行者向け税関申告サイトへの「AIを利用したとみられる」ハッキングで約86万人の情報が流出した可能性と発表　AIと判断した根拠は公表せず"
title_ko: "관세청 여행자 세관신고 웹 해킹으로 약 86만 명 정보 유출 추정… 관세청은 AI 활용 해킹으로 판단했지만 근거는 공개하지 않아"
title_de: "Koreas Zollbehörde meldet einen nach ihrer Einschätzung mit KI ausgeführten Angriff auf ihre Zollanmeldungs-Website, der Daten von rund 860.000 Reisenden offenlegte; eine Begründung für die KI-Einschätzung hat sie nicht veröffentlicht"
title_fr: "Les douanes sud-coréennes annoncent qu'un piratage qu'elles jugent mené à l'aide de l'IA a exposé les données d'environ 860 000 voyageurs sur leur site de déclaration en douane ; elles n'ont pas publié ce qui fonde ce jugement"
title_es: "La aduana surcoreana dice que un ataque que considera realizado con IA expuso datos de unos 860.000 viajeros en su web de declaración aduanera; no ha publicado en qué se basa para atribuirlo a la IA"
date: 2026-12-22
date_raw: "Abnormal access detected 2026-12-22, about 17:00 (Korea Customs Service; ZDNet Korea for the time); intrusion estimated to have begun 2026-12-20 (ZDNet Korea, Sisaworld); emergency meeting 2026-12-24; press release 2026-12-25"
date_precision: day

kind: incident
type: [WEAPON, EXFIL]
severity: high
confidence: A
real_harm: true
ai_involvement: unverified

region: [KR]

summary: |
  **The Korea Customs Service (KCS) said on 25 December 2026 that three days earlier it had found abnormal access to its website for travellers' customs declarations, which it judges to be hacking that used artificial intelligence, and that information on about 860,000 people is estimated to have been exposed.** The data are names, dates of birth, the first three characters of passport numbers (the other six were masked), some declaration details, the number of accompanying family members and whether the person is aircrew. KCS says it blocked the access at once and is still investigating the scale and cause. It has not explained the AI judgement: ZDNet Korea reports that the site's outside operator saw fast, automated access and that KCS withheld the method for fear of misuse, while AI Times notes that neither the basis nor an attacker was disclosed, nor whether AI assisted people or an agent acted on its own. ZDNet Korea dates the intrusion to about 20 December, two days before it was noticed. No source read for this record names a tool. AI involvement is recorded as `unverified`.

summary_zh: |
  **韩国关税厅 2026 年 12 月 25 日表示，三天前在旅客携带物品海关申报网站上发现异常访问，判断为利用人工智能（AI）的黑客攻击，估计约 86 万人的信息外泄。** 涉及的信息包括姓名、出生日期、护照号前 3 位（其余 6 位已遮蔽）、部分申报内容、同行家属人数以及是否为机组人员。关税厅称已立即阻断访问，规模和原因仍在调查。它没有说明 AI 判断的依据：ZDNet Korea 报道，网站的受托运营方发现了高速、自动化的外部访问，关税厅则以可能被恶意利用为由没有公开具体手法；AI Times 指出，判断依据和攻击者均未公布，也没有说明是人借助 AI，还是 agent 自主行动。ZDNet Korea 称入侵估计发生在 12 月 20 日，两天后才被发现。本条查阅的来源都没有点名具体工具。AI 参与记为 `unverified`。

summary_ja: |
  **韓国関税庁は2026年12月25日、旅行者の携帯品を申告するウェブサイトで3日前に異常なアクセスを確認し、人工知能（AI）を利用したハッキングと判断したと発表した。約86万人の情報が流出したと推定している。** 対象は氏名、生年月日、旅券番号の先頭3桁（残り6桁はマスキング済み）、一部の申告内容、同伴家族の人数、乗務員かどうかである。関税庁は直ちにアクセスを遮断したとし、規模と原因を調査している。AIと判断した理由は説明していない。ZDNet Koreaによると、サイトの運営受託機関は高速で自動化された外部アクセスを確認し、関税庁は悪用の恐れを理由に手口を明かさなかった。AI Timesは、根拠も攻撃者も公表されておらず、人がAIを補助的に使ったのか、エージェントが自律的に動いたのかも確認されていないと指摘する。ZDNet Koreaは侵入を発覚の2日前の12月20日ごろと推定している。確認した情報源に具体的なツール名を挙げたものはない。AIの関与は`unverified`と記録する。

summary_ko: |
  **관세청은 2026년 12월 25일, 사흘 전 여행자 휴대품 세관신고 웹에서 인공지능(AI)을 활용한 해킹으로 판단되는 비정상적 접근을 확인했으며 약 86만 명의 정보가 노출된 것으로 추정한다고 밝혔다.** 해당 정보는 성명, 생년월일, 여권번호 앞 3자리(나머지 6자리는 마스킹), 일부 세관신고 내역, 동반 가족 수, 승무원 여부다. 관세청은 즉시 접근을 차단했으며 규모와 경위를 조사하고 있다고 했다. AI로 판단한 이유는 설명하지 않았다. ZDNet Korea에 따르면 시스템 운영 수탁기관은 고속·자동화된 외부 접근을 확인했고, 관세청은 악용 우려를 들어 수법을 밝히지 않았다. AI타임스는 판단 근거와 공격 주체가 공개되지 않았고, 사람이 AI를 활용한 것인지 에이전트가 자율적으로 공격한 것인지도 확인되지 않았다고 지적했다. ZDNet Korea는 해킹 시점을 발견 이틀 전인 12월 20일로 추정했다. 확인한 자료 가운데 특정 도구를 지목한 것은 없다. AI 관여는 `unverified`로 기록한다.

summary_de: |
  **Die südkoreanische Zollbehörde (KCS) teilte am 25. Dezember 2026 mit, sie habe drei Tage zuvor auffällige Zugriffe auf ihre Website für Zollanmeldungen von Reisenden festgestellt, die sie als Hackerangriff mithilfe künstlicher Intelligenz einstuft; Informationen von schätzungsweise 860.000 Menschen seien offengelegt worden.** Betroffen sind Namen, Geburtsdaten, die ersten drei Zeichen der Passnummer (die übrigen sechs waren maskiert), einige Angaben aus den Anmeldungen, die Zahl mitreisender Angehöriger und ob es sich um Flugpersonal handelt. Die Behörde hat die Zugriffe nach eigenen Angaben sofort gesperrt und untersucht Umfang und Ursache noch. Ihre KI-Einschätzung hat sie nicht erläutert: Laut ZDNet Korea stellte der externe Betreiber der Website schnelle, automatisierte Zugriffe fest, und die Behörde hielt die Methode wegen Missbrauchsgefahr zurück; AI Times weist darauf hin, dass weder Grundlage noch Angreifer genannt wurden und auch offen ist, ob KI Menschen unterstützte oder ein Agent selbstständig handelte. ZDNet Korea datiert das Eindringen auf etwa den 20. Dezember, zwei Tage vor der Entdeckung. Keine der ausgewerteten Quellen nennt ein Werkzeug. Die KI-Beteiligung wird als `unverified` geführt.

summary_fr: |
  **Les douanes sud-coréennes (KCS) ont déclaré le 25 décembre 2026 avoir constaté trois jours plus tôt des accès anormaux à leur site de déclaration en douane des voyageurs, qu'elles jugent relever d'un piratage utilisant l'intelligence artificielle ; les informations d'environ 860 000 personnes auraient été exposées, selon leur estimation.** Il s'agit des noms, dates de naissance, trois premiers caractères du numéro de passeport (les six autres étaient masqués), de certains éléments de déclaration, du nombre de proches accompagnants et de l'appartenance ou non à un équipage. Les douanes disent avoir bloqué ces accès aussitôt et enquêtent encore sur l'ampleur et la cause. Elles n'ont pas expliqué leur jugement sur l'IA : selon ZDNet Korea, l'exploitant externe du site a constaté des accès rapides et automatisés, et les douanes ont tu la méthode par crainte d'abus ; AI Times relève que ni le fondement ni l'attaquant n'ont été divulgués, pas plus que la question de savoir si l'IA a assisté des humains ou si un agent a agi seul. ZDNet Korea situe l'intrusion vers le 20 décembre, deux jours avant sa découverte. Aucune source consultée ne nomme d'outil. L'implication de l'IA est enregistrée comme `unverified`.

summary_es: |
  **La aduana surcoreana (KCS) dijo el 25 de diciembre de 2026 que tres días antes había detectado accesos anómalos a su web de declaración aduanera para viajeros, que considera un ataque realizado con inteligencia artificial, y que calcula que quedó expuesta información de unas 860.000 personas.** Los datos son nombres, fechas de nacimiento, los tres primeros caracteres del número de pasaporte (los otros seis estaban enmascarados), algunos detalles de las declaraciones, el número de familiares acompañantes y si la persona es tripulante. KCS afirma que bloqueó el acceso de inmediato y sigue investigando el alcance y la causa. No ha explicado por qué lo atribuye a la IA: según ZDNet Korea, el operador externo de la web vio accesos rápidos y automatizados, y KCS no reveló el método por temor a que se use con malos fines; AI Times señala que no se han divulgado ni la base ni el atacante, ni si la IA ayudó a personas o un agente actuó por su cuenta. ZDNet Korea sitúa la intrusión hacia el 20 de diciembre, dos días antes de detectarse. Ninguna fuente consultada nombra una herramienta. La implicación de la IA se registra como `unverified`.

sources:
  - url: https://www.customs.go.kr/kcs/na/ntt/selectNttInfo.do?mi=2891&bbsId=1362&nttSn=10187783&nttSnUrl=b94d4546ed5856c06d34ce45ba3c61b9
    label: "Korea Customs Service: press release on emergency measures after the hack of the travellers' declaration website (2026-12-25, in Korean)"
  - url: https://zdnet.co.kr/view/?no=20261225215652
    label: "ZDNet Korea: the operator's account, the estimated intrusion date and the withheld method (2026-12-25, in Korean)"
  - url: https://www.aitimes.com/news/articleView.html?idxno=218874
    label: "AI Times (Korea): no basis given for the AI judgement (2026-12, in Korean)"
  - url: https://www.yna.co.kr/view/AKR20261225038051002
    label: "Yonhap: first report, quoting the press release (2026-12-25, in Korean)"
  - url: https://weekly.khan.co.kr/article/202612252000011
    label: "Weekly Kyunghyang: about five years of data, notices sent (2026-12-25, in Korean)"
  - url: https://www.boannews.com/media/view.asp?idx=148243
    label: "Boannews: investigation looks at how AI was used and what actually left (2026-12-25, in Korean)"
  - url: https://www.newsis.com/view/NISX20261225_0003924014
    label: "Newsis: KCS response and apology (2026-12-25, in Korean)"
  - url: https://www.sisaworld.kr/news/articleView.html?idxno=27489
    label: "Sisaworld: a different start date for the site and criticism of the timing (2026-12, in Korean)"
  - url: https://view.asiae.co.kr/en/article/2026122514591631231
    label: "Asia Business Daily: English report quoting the press release (2026-12-25)"
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.46"
---

# Korea Customs Service says a hack it judges to have used AI exposed data of about 860,000 travellers from its customs-declaration site; it has published no basis for the AI judgement

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

> [!WARNING]
> **The breach is official; the AI part is the agency's own judgement, with no evidence published.** KCS writes of "abnormal access judged to be hacking that used artificial intelligence (AI)" (translated from the Korean). It has not said what that judgement rests on, named a tool or an attacker, or said whether AI helped people or an agent acted on its own (AI Times). The nearest thing to a reason is the site operator's observation of fast, automated access, reported by ZDNet Korea, and ordinary scripts can produce that too. Hence `ai_involvement: unverified`.

## Summary

**The Korea Customs Service (KCS) said on 25 December 2026 that three days earlier it had found abnormal access to its website for travellers' customs declarations, which it judges to be hacking that used artificial intelligence, and that information on about 860,000 people is estimated to have been exposed.** The data are names, dates of birth, the first three characters of passport numbers (the other six were masked), some declaration details, the number of accompanying family members and whether the person is aircrew. KCS says it blocked the access at once and is still investigating the scale and cause. It has not explained the AI judgement: ZDNet Korea reports that the site's outside operator saw fast, automated access and that KCS withheld the method for fear of misuse, while AI Times notes that neither the basis nor an attacker was disclosed, nor whether AI assisted people or an agent acted on its own. ZDNet Korea dates the intrusion to about 20 December, two days before it was noticed. No source read for this record names a tool. AI involvement is recorded as `unverified`.

## Attack chain

```mermaid
flowchart LR
    A["Abnormal access to the travellers'<br/>customs-declaration site, estimated<br/>to have begun about 20 December"]:::entry
    B["Site operator sees fast, automated<br/>access on 22 December; KCS judges<br/>it AI-assisted, basis not published"]:::step
    C["KCS blocks the access;<br/>entry point and method<br/>not disclosed"]:::step
    D["Data of about 860,000 travellers<br/>estimated exposed; last six passport<br/>characters were masked"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**What the agency says.** The press release is dated 25 December, 14:00. It says that on 22 December KCS identified abnormal access to the website travellers use to declare the goods they carry, judged it to be hacking that used AI, and immediately blocked it. "About 860,000 people's information is estimated to have been exposed" so far, and the exact scale and circumstances are under investigation (translated from the Korean). Six kinds of data are listed: name, date of birth, the first three of nine passport-number characters, some declaration details, the number of accompanying family members, and whether the person is aircrew. The other six passport characters were stored as asterisks.

**How it was noticed.** ZDNet Korea reports that the outside organisation that runs the system for KCS saw fast, automated external access at about 17:00 on 22 December. It and Sisaworld give 20 December as the estimated time of the hack, which would mean about two days without detection. The press release does not give that earlier date, so this record uses the detection date.

**The AI judgement.** KCS told reporters it could not describe the method because the details might be misused, but that it presumed an attack using AI (ZDNet Korea). AI Times, a Korean AI news outlet, points out that KCS disclosed neither the specific basis for the judgement nor the attacker, and that it is not confirmed whether AI was used within a conventional hack or an AI agent carried out the attack on its own. Boannews says the investigation will concentrate on how AI was used and how much information actually left. No source read for this record mentions ARTEX or any other named tool.

**Where accounts differ.** Weekly Kyunghyang, AI Times and ZDNet Korea say the site opened in 2021 and that about five years of data were exposed, the first citing a KCS official. Sisaworld says it has run since August 2022, about four years and four months. The press release says notices "will be" sent to everyone suspected of being affected; Weekly Kyunghyang and AI Times report that messages through KakaoTalk went out the same day.

**Response.** KCS held an emergency meeting on 24 December under Commissioner Lee Jong-wook, set up a response team and apologised. The leak was reported to the Personal Information Protection Commission. KCS says it will ask the National Intelligence Service and the Korea Internet & Security Agency for a joint inspection of the system. Sisaworld reports criticism that the public was told three days after detection.

**What is not known.** The entry point, the tool, the attacker, whether the data has been offered for sale or used, and why KCS concluded that AI was involved.

**How it is graded.** `incident`: a government agency confirms the breach of its own system. `WEAPON` reflects the agency's judgement that attackers used AI; `EXFIL` reflects its estimate that personal data was exposed. `real_harm: true`: the victim itself announced it. `high`, like the other government breaches in this archive that rest on an unproven official AI claim (Canada's NEXCOL, Greece): many people are affected, but the data is partial and no misuse is known. Confidence `A` applies to the breach, not to the AI claim.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | Korea Customs Service: press release on emergency measures after the hack of the travellers' declaration website (2026-12-25, in Korean) | <https://www.customs.go.kr/kcs/na/ntt/selectNttInfo.do?mi=2891&bbsId=1362&nttSn=10187783&nttSnUrl=b94d4546ed5856c06d34ce45ba3c61b9> |
| 2 | ZDNet Korea: the operator's account, the estimated intrusion date and the withheld method (2026-12-25, in Korean) | <https://zdnet.co.kr/view/?no=20261225215652> |
| 3 | AI Times (Korea): no basis given for the AI judgement (2026-12, in Korean) | <https://www.aitimes.com/news/articleView.html?idxno=218874> |
| 4 | Yonhap: first report, quoting the press release (2026-12-25, in Korean) | <https://www.yna.co.kr/view/AKR20261225038051002> |
| 5 | Weekly Kyunghyang: about five years of data, notices sent (2026-12-25, in Korean) | <https://weekly.khan.co.kr/article/202612252000011> |
| 6 | Boannews: investigation looks at how AI was used and what actually left (2026-12-25, in Korean) | <https://www.boannews.com/media/view.asp?idx=148243> |
| 7 | Newsis: KCS response and apology (2026-12-25, in Korean) | <https://www.newsis.com/view/NISX20261225_0003924014> |
| 8 | Sisaworld: a different start date for the site and criticism of the timing (2026-12, in Korean) | <https://www.sisaworld.kr/news/articleView.html?idxno=27489> |
| 9 | Asia Business Daily: English report quoting the press release (2026-12-25) | <https://view.asiae.co.kr/en/article/2026122514591631231> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-12-22` (raw: abnormal access detected 2026-12-22, about 17:00 (Korea Customs Service; ZDNet Korea for the time); intrusion estimated to have begun 2026-12-20 (ZDNet Korea, Sisaworld); emergency meeting 2026-12-24; press release 2026-12-25, precision `day`) |
| Kind | Real incident `incident` |
| Type | [`WEAPON`](../../taxonomy/types.md#weapon) · [`EXFIL`](../../taxonomy/types.md#exfil) |
| Severity | **High** `high` |
| Confidence | **A** — the Korea Customs Service's own press release, reported by Yonhap, Newsis, ZDNet Korea, Boannews and others; this covers the breach, not the AI claim |
| Real harm | Yes — the agency estimates that personal information of about 860,000 travellers was exposed; no misuse is known |
| AI involvement | Unverified `unverified` — the agency's own judgement; it has published no basis, tool or attacker |
| Region | [South Korea](../../regions/kr.md) |
| Archive ID | `2026-12-22-korea-customs-declaration-site-ai-hack` |

<sub>**Why this classification:** A confirmed breach of a government website (`EXFIL`) that the agency attributes to attackers using AI (`WEAPON`), hence `incident` and `real_harm: true`. `high`: about 860,000 people, partial identity data, no known misuse. `ai_involvement: unverified` because the attribution is an official statement without anything technical behind it that outsiders can check. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Offensive AI capability evolution](../../topics/offensive-ai.md)

**Related records:**

- `2026-10-06` [An open-source agentic pen-test tool (ARTEX) is tied to breaches at seven South Korean banks](../2026-10/2026-10-06-artex-ai-south-korea-banks.md)<br>  <sub>The autumn breaches of South Korean lenders, where logs were traced to ARTEX</sub>
- `2026-11-29` [South Korea's NHN Cloud is breached and data of about 6 million NHN Payco members leaks, along with data of other customers; an ARTEX console was seen on an IP address linked to the attack, but its use is unconfirmed](../2026-11/2026-11-29-nhn-cloud-payco-breach-artex-console.md)<br>  <sub>Another large South Korean breach a few weeks earlier with unconfirmed AI use</sub>
- `2026-11-25` [Canada says attackers apparently using AI-enabled tools breached its NEXCOL export-permit system, affecting about 125,000 documents](../2026-11/2026-11-25-canada-nexcol-export-permit-breach.md)<br>  <sub>A government trade-permit system breached, also with an official AI attribution and no published evidence</sub>
- `2026-12-04` [Greece calls an attack on the state's core digital-government systems one of the most serious it has faced; the minister says the pattern of intrusion attempts resembles AI tools](2026-12-04-greece-government-services-ai-assisted-attack.md)<br>  <sub>Another government that inferred AI use from the pattern of access</sub>

---

[← 2026-12 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-12/2026-12-22-korea-customs-declaration-site-ai-hack.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
