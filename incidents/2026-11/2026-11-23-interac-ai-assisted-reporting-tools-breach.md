---
id: 2026-11-23-interac-ai-assisted-reporting-tools-breach
title: "Interac says an intruder using \"AI-assisted methods\" reached reporting tools; a confidential letter calls the exposed data \"personal or sensitive\""
title_zh: "Interac 称入侵者借“AI 辅助手段”进入其报告工具，一封保密信函称外泄数据属“个人或敏感信息”"
title_ja: "Interac、「AI支援の手法」を使った侵入者が報告ツールにアクセスしたと発表　非公開の書簡は流出データを「個人情報または機微情報」と記述"
title_ko: "Interac \"'AI 지원 방식' 쓴 침입자가 보고 도구에 접근\"… 비공개 서한은 유출 데이터를 '개인 또는 민감 정보'로 표현"
title_de: "Interac: Eindringling mit „KI-gestützten Methoden“ drang in Berichtswerkzeuge ein; ein vertrauliches Schreiben nennt die Daten „persönlich oder sensibel“"
title_fr: "Interac indique qu'un intrus usant de « méthodes assistées par l'IA » a atteint des outils de signalement ; une lettre confidentielle qualifie les données de « personnelles ou sensibles »"
title_es: "Interac afirma que un intruso con \"métodos asistidos por IA\" accedió a herramientas de informes; una carta confidencial califica los datos de \"personales o sensibles\""
date: 2026-11-23
date_raw: "2026-11-23 (Interac detected the unauthorized activity and contained it within 24 hours; confidential letter to participants 2026-12-04; public statement 2026-12-05)"
date_precision: day

kind: incident
type: [WEAPON, EXFIL]
severity: medium
confidence: A
real_harm: true
ai_involvement: unverified

region: [CA]

summary: |
  **On 5 December 2026 Interac, which runs Canada's national interbank payment network, said that "an unauthorized party, using AI-assisted methods, gained access to non-critical administrative reporting tools" that some financial institutions use for routine back-office reporting; it detected the activity on 23 November and contained it within 24 hours.** In its public statement Interac says the information related to fewer than 3,600 financial-institution customers and fewer than 4,300 financial-institution employees: names and email addresses, plus some payment card numbers not linked to any name or other personal details and lacking what is needed to make a payment; "given the non-sensitive nature of this information, no specific action is needed". The Globe and Mail obtained a confidential letter Interac sent to affected participants on 4 December that describes the same incident differently: "we believe personal or sensitive information contained within Interac reporting tools was accessed by an unauthorized party", for fewer than 8,000 individuals, mostly business contact information, taken from two client-facing portals, a fraud alert system and a single sign-in portal for Interac documents. The headcounts agree; the description of the data and the systems does not, and both accounts are kept side by side. Interac says Interac Debit, e-Transfer, Verified and its other payment services were not affected. It names no tool and gives no basis for the AI attribution, so AI involvement is recorded as `unverified`.

summary_zh: |
  **2026 年 12 月 5 日，运营加拿大全国银行间支付网络的 Interac 表示，“一名未经授权的人员借助 AI 辅助手段，访问了非关键的行政报告工具”，这些工具供部分金融机构做日常后台报告；它于 11 月 23 日发现这一活动，并在 24 小时内加以遏制。** Interac 在公开声明中称，涉及的信息关系到不足 3,600 名金融机构客户和不足 4,300 名金融机构员工：包括姓名和电子邮件地址，以及部分支付卡号，这些卡号不与任何姓名或其他个人信息关联，也缺少完成支付所需的信息；“鉴于这些信息不属于敏感信息，无需采取特别行动”。《环球邮报》拿到了 Interac 于 12 月 4 日发给受影响参与方的一封保密信函，信中对同一事件的描述不同：“我们认为，Interac 报告工具中包含的个人或敏感信息被未经授权的一方访问”，涉及不足 8,000 人，大部分是业务联系信息，数据取自两个面向客户的门户：一个欺诈警报系统和一个用于获取 Interac 文件的单点登录门户。两边的人数一致，但对数据和系统的描述不一致，本条将两种说法并列。Interac 表示 Interac Debit、e-Transfer、Verified 及其他支付服务未受影响。它没有点名工具，也没有给出 AI 归因的依据，因此 AI 参与记为 `unverified`。

summary_ja: |
  **2026年12月5日、カナダの全国的な銀行間決済ネットワークを運営するInteracは、「権限のない者がAI支援の手法を使い、重要度の低い管理用報告ツールにアクセスした」と発表した。このツールは一部の金融機関が日常的なバックオフィス報告に使うもので、同社は11月23日に活動を検知し、24時間以内に封じ込めたという。** 公式声明によると、関係する情報は金融機関の顧客3,600人未満と金融機関の従業員4,300人未満に関するもので、氏名とメールアドレスのほか、氏名などの個人情報と結び付いておらず決済に必要な情報も欠いた一部の支払いカード番号が含まれる。「情報が機微なものではないため、特段の対応は必要ない」としている。The Globe and Mailは、Interacが12月4日に影響を受けた参加者へ送った非公開の書簡を入手した。書簡は同じ事案を別の言葉で説明しており、「Interacの報告ツールに含まれる個人情報または機微情報が権限のない者にアクセスされたと考えている」とし、対象は8,000人未満で大半はビジネス上の連絡先情報、データは顧客向けの2つのポータル（不正警告システムと、Interac関連文書を見るためのシングルサインオン・ポータル）から取得されたという。人数は一致するが、データとシステムの説明は一致しないため、両方の説明を並べて記す。Interacは、Interac Debit、e-Transfer、Verifiedなどの決済サービスに影響はないとしている。ツール名もAIへの帰属の根拠も示されていないため、AIの関与は`unverified`とする。

summary_ko: |
  **2026년 12월 5일 캐나다 전국 은행 간 결제망을 운영하는 Interac은 "무단 행위자가 AI 지원 방식을 사용해 중요도가 낮은 관리용 보고 도구에 접근했다"고 밝혔다. 이 도구는 일부 금융기관이 일상적인 백오피스 보고에 쓰는 것으로, 회사는 11월 23일 활동을 탐지해 24시간 안에 차단했다고 한다.** 공개 성명에 따르면 관련 정보는 금융기관 고객 3,600명 미만과 금융기관 직원 4,300명 미만에 관한 것으로, 이름과 이메일 주소, 그리고 이름이나 다른 개인 정보와 연결되지 않고 결제에 필요한 정보도 없는 일부 결제 카드 번호가 포함됐다. "정보가 민감하지 않으므로 별도 조치는 필요 없다"고 했다. The Globe and Mail은 Interac이 12월 4일 영향받은 참여 기관에 보낸 비공개 서한을 입수했는데, 서한은 같은 사건을 다르게 설명한다. "Interac 보고 도구에 담긴 개인 또는 민감 정보가 무단 행위자에게 접근된 것으로 본다"며 대상은 8,000명 미만이고 대부분 업무 연락처 정보이며, 데이터는 고객용 포털 두 곳, 즉 사기 경보 시스템과 Interac 문서를 보는 통합 로그인 포털에서 나왔다고 했다. 인원수는 일치하지만 데이터와 시스템에 대한 설명은 달라, 두 설명을 나란히 기록한다. Interac은 Interac Debit, e-Transfer, Verified 등 결제 서비스는 영향받지 않았다고 밝혔다. 도구 이름도 AI 귀속의 근거도 제시하지 않았으므로 AI 관여는 `unverified`로 기록한다.

summary_de: |
  **Am 5. Dezember 2026 erklärte Interac, Betreiber des kanadischen Interbanken-Zahlungsnetzes, „eine unbefugte Partei hat sich mithilfe KI-gestützter Methoden Zugang zu nicht kritischen administrativen Berichtswerkzeugen verschafft“, die einige Finanzinstitute für routinemäßige Back-Office-Berichte nutzen; die Aktivität sei am 23. November entdeckt und binnen 24 Stunden eingedämmt worden.** In der öffentlichen Erklärung heißt es, die Daten beträfen weniger als 3.600 Kunden und weniger als 4.300 Beschäftigte von Finanzinstituten: Namen und E-Mail-Adressen sowie einige Zahlungskartennummern, die mit keinem Namen oder anderen persönlichen Angaben verknüpft sind und denen die für eine Zahlung nötigen Angaben fehlen; „angesichts der nicht sensiblen Natur dieser Informationen ist kein besonderes Handeln nötig“. The Globe and Mail liegt ein vertrauliches Schreiben vor, das Interac am 4. Dezember an betroffene Teilnehmer schickte und das denselben Vorfall anders beschreibt: „Wir gehen davon aus, dass persönliche oder sensible Informationen in Interac-Berichtswerkzeugen von einer unbefugten Partei abgerufen wurden“, betroffen seien weniger als 8.000 Personen, überwiegend mit geschäftlichen Kontaktdaten, abgegriffen aus zwei kundenseitigen Portalen, einem Betrugsmeldesystem und einem Single-Sign-on-Portal für Interac-Dokumente. Die Personenzahlen stimmen überein, die Beschreibung der Daten und Systeme nicht; beide Darstellungen stehen nebeneinander. Interac Debit, e-Transfer, Verified und die übrigen Zahlungsdienste seien nicht betroffen. Interac nennt kein Werkzeug und keine Grundlage für die KI-Zuschreibung, daher ist die KI-Beteiligung als `unverified` erfasst.

summary_fr: |
  **Le 5 décembre 2026, Interac, qui exploite le réseau interbancaire national de paiement du Canada, a déclaré qu'« une partie non autorisée, à l'aide de méthodes assistées par l'IA, a obtenu l'accès à des outils administratifs de déclaration non critiques » utilisés par certaines institutions financières pour leurs déclarations courantes de back-office ; elle a détecté l'activité le 23 novembre et l'a contenue en moins de 24 heures.** Dans sa déclaration publique, Interac indique que les informations concernaient moins de 3 600 clients et moins de 4 300 employés d'institutions financières : noms et adresses électroniques, ainsi que certains numéros de cartes de paiement non liés à un nom ou à d'autres données personnelles et dépourvus des éléments nécessaires pour payer ; « compte tenu du caractère non sensible de ces informations, aucune mesure particulière n'est nécessaire ». The Globe and Mail s'est procuré une lettre confidentielle envoyée par Interac le 4 décembre aux participants touchés, qui décrit le même incident autrement : « nous pensons que des informations personnelles ou sensibles contenues dans les outils de déclaration d'Interac ont été consultées par une partie non autorisée », pour moins de 8 000 personnes, surtout des coordonnées professionnelles, provenant de deux portails destinés aux clients, un système d'alerte à la fraude et un portail à authentification unique donnant accès aux documents d'Interac. Les effectifs concordent ; la description des données et des systèmes, non, et les deux versions sont présentées côte à côte. Interac affirme qu'Interac Débit, Virement Interac, Interac Vérifié et ses autres services de paiement n'ont pas été touchés. Elle ne nomme aucun outil et n'étaye pas l'attribution à l'IA, d'où l'implication de l'IA notée `unverified`.

summary_es: |
  **El 5 de diciembre de 2026, Interac, que opera la red nacional de pagos interbancarios de Canadá, dijo que "una parte no autorizada, usando métodos asistidos por IA, obtuvo acceso a herramientas administrativas de informes no críticas" que algunas instituciones financieras usan para informes rutinarios de back-office; detectó la actividad el 23 de noviembre y la contuvo en menos de 24 horas.** En su comunicado público, Interac afirma que la información correspondía a menos de 3.600 clientes y menos de 4.300 empleados de instituciones financieras: nombres y direcciones de correo electrónico, además de algunos números de tarjetas de pago no vinculados a ningún nombre u otro dato personal y sin la información necesaria para pagar; "dado el carácter no sensible de esta información, no es necesaria ninguna acción específica". The Globe and Mail obtuvo una carta confidencial que Interac envió el 4 de diciembre a los participantes afectados y que describe el mismo incidente de otro modo: "creemos que una parte no autorizada accedió a información personal o sensible contenida en las herramientas de informes de Interac", de menos de 8.000 personas, en su mayoría datos de contacto profesionales, obtenida de dos portales para clientes, un sistema de alertas de fraude y un portal de inicio de sesión único para documentos de Interac. Las cifras de personas coinciden; la descripción de los datos y de los sistemas no, y ambas versiones se recogen en paralelo. Interac dice que Interac Debit, e-Transfer, Verified y sus demás servicios de pago no se vieron afectados. No nombra ninguna herramienta ni da fundamento para la atribución a la IA, por lo que la implicación de la IA se registra como `unverified`.

sources:
  - url: https://www.interac.ca/en/content/news/interac-statement-on-data-security-incident-payment-and-verification-services-not-affected/
    label: "Interac: statement on data security incident, payment and verification services not affected (2026-12-05)"
  - url: https://www.theglobeandmail.com/business/article-interac-ai-assisted-cyberattack-exposed-personal-or-sensitive/
    label: The Globe and Mail (2026-12-05, confidential letter to participants)
  - url: https://www.cbc.ca/news/canada/interac-data-security-9.7450260
    label: CBC News (2026-12-06)
disputed: true
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.41"
---

# Interac says an intruder using "AI-assisted methods" reached reporting tools; a confidential letter calls the exposed data "personal or sensitive"

![severity: medium](https://img.shields.io/badge/severity-medium-C4615F?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

> [!WARNING]
> **Interac describes this breach two ways, and the AI attribution is not confirmed.** Its public statement speaks of "non-critical administrative reporting tools", data of a "non-sensitive nature" and "no specific action" needed. The confidential letter to affected participants, as reported by The Globe and Mail, says "personal or sensitive information" was accessed, from two client-facing portals (a fraud alert system and a single sign-in document portal). The headcounts agree (fewer than 3,600 customers plus fewer than 4,300 employees publicly; fewer than 8,000 individuals in the letter); the characterization of the data and systems does not. The Globe reports the contrast without calling it a contradiction. Both accounts are kept below. The "AI-assisted methods" claim appears in the public statement with no tool or evidence, hence `ai_involvement: unverified`.

## Summary

**On 5 December 2026 Interac, which runs Canada's national interbank payment network, said that "an unauthorized party, using AI-assisted methods, gained access to non-critical administrative reporting tools" that some financial institutions use for routine back-office reporting; it detected the activity on 23 November and contained it within 24 hours.** In its public statement Interac says the information related to fewer than 3,600 financial-institution customers and fewer than 4,300 financial-institution employees: names and email addresses, plus some payment card numbers not linked to any name or other personal details and lacking what is needed to make a payment; "given the non-sensitive nature of this information, no specific action is needed". The Globe and Mail obtained a confidential letter Interac sent to affected participants on 4 December that describes the same incident differently: "we believe personal or sensitive information contained within Interac reporting tools was accessed by an unauthorized party", for fewer than 8,000 individuals, mostly business contact information, taken from two client-facing portals, a fraud alert system and a single sign-in portal for Interac documents. The headcounts agree; the description of the data and the systems does not, and both accounts are kept side by side. Interac says Interac Debit, e-Transfer, Verified and its other payment services were not affected. It names no tool and gives no basis for the AI attribution, so AI involvement is recorded as `unverified`.

## Attack chain

```mermaid
flowchart LR
    A["Unauthorized party Interac says used<br/>'AI-assisted methods'"]:::entry
    B["Access to reporting tools: 'non-critical<br/>administrative' (statement) / fraud alert system<br/>and single sign-in portal (letter)"]:::step
    C["Detected 23 Nov; contained<br/>within 24 hours"]:::step
    D["Names, emails, unlinked card numbers;<br/>under 3,600 customers + under 4,300 staff;<br/>'non-sensitive' vs 'personal or sensitive'"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**The public statement.** Interac's statement of 5 December says it detected the incident on 23 November and that an independent third-party cybersecurity firm confirmed it was contained within 24 hours of detection. "An unauthorized party, using AI-assisted methods, gained access to non-critical administrative reporting tools" used by some financial institutions that offer Interac services for routine, back-office reporting. The information involved basic contact details (names and email addresses) of financial-institution employees who use the tools and of some financial-institution customers, related to fewer than 3,600 customers and fewer than 4,300 employees, plus limited payment card numbers that are not linked to any name or other personal details and lack the additional information needed to make a purchase or payment. "Given the non-sensitive nature of this information, no specific action is needed." Interac Debit, Interac e-Transfer, Interac Verified, Konek, Interac Direct, financial-institution systems and the Real-Time Rail were not affected. Interac says it added safeguards, strengthened monitoring and accelerated security work "to keep pace with AI-assisted attacks".

**The confidential letter.** The Globe and Mail reports a confidential letter sent on Friday 4 December to affected participants, a group Interac defines as including financial institutions, card-accepting device operators and settlement agents. Per the Globe, the letter says Interac detected "unauthorized activity within a portion of its environment" on 23 November, and that "we believe personal or sensitive information contained within Interac reporting tools was accessed by an unauthorized party"; personal information for fewer than 8,000 individuals was accessed, most of it business contact information. The data came from two client-facing portals: a fraud alert system used for fraud reporting, operational support and certificate-related requests, and an online portal that lets authorized users access Interac-related information and documents through a single sign-in. The letter says the third-party firm found no impact on customer-facing payment or verification systems and "no current threat related to this incident". The Globe says Interac moved its public statement up from Monday to Saturday after the newspaper asked about the incident.

**The two accounts side by side.** Scale: fewer than 3,600 customers and fewer than 4,300 employees (statement) against fewer than 8,000 individuals (letter), which are consistent. Data: "non-sensitive", "no specific action is needed" (statement) against "personal or sensitive information" (letter). Systems: "non-critical administrative reporting tools" for back-office reporting (statement) against two client-facing portals including a fraud alert system (letter). CBC, reporting the public statement, rounds the figures to "about 3,600 customers and 4,300 employees" and notes the statement came nearly two weeks after the incident.

**What is not known.** Interac has not said what AI-assisted methods were used or how it reached that conclusion, how the intruder got in, or which actor was behind it. The Globe does not report whether the letter itself mentions AI. The Globe notes this is Interac's second cybersecurity incident in two years, after an August 2025 incident at its subsidiary 2Keys Corp.

**How it is graded.** `incident`: Interac itself confirms unauthorized access to its systems and data. `WEAPON`: Interac attributes the access to a party using AI-assisted methods. `EXFIL`: personal and business contact data and some card numbers were accessed by an outside party. `real_harm: true`: data on several thousand people was accessed, by Interac's own account. `medium`: a bounded number of people, contact details and unlinked card numbers, and no effect on payment services, though the letter calls the data personal or sensitive. Confidence `A` for Interac's own statement, with the letter reported by The Globe and Mail and the statement reported by CBC. `disputed: true` because Interac's public and private descriptions of the data and systems differ. `ai_involvement: unverified`, see the warning above.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | Interac: statement on data security incident, payment and verification services not affected (2026-12-05) | <https://www.interac.ca/en/content/news/interac-statement-on-data-security-incident-payment-and-verification-services-not-affected/> |
| 2 | The Globe and Mail (2026-12-05, confidential letter to participants) | <https://www.theglobeandmail.com/business/article-interac-ai-assisted-cyberattack-exposed-personal-or-sensitive/> |
| 3 | CBC News (2026-12-06) | <https://www.cbc.ca/news/canada/interac-data-security-9.7450260> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-11-23` (raw: detected and contained within 24 hours on 2026-11-23; letter to participants 2026-12-04; public statement 2026-12-05, precision `day`) |
| Kind | Real incident `incident` |
| Type | [`WEAPON`](../../taxonomy/types.md#weapon) [`EXFIL`](../../taxonomy/types.md#exfil) |
| Severity | **Medium** `medium` |
| Confidence | **A** — Interac's own statement; The Globe and Mail reports Interac's confidential letter; CBC reports the statement |
| Real harm | Yes — names, emails and some unlinked card numbers of fewer than 3,600 financial-institution customers and fewer than 4,300 employees accessed |
| AI involvement | Unverified `unverified` — Interac says "AI-assisted methods" were used, without naming a tool or giving its basis |
| Disputed | Yes `disputed: true` — the public statement calls the data non-sensitive and the systems non-critical reporting tools; the confidential letter speaks of personal or sensitive information from two client-facing portals |
| Region | Canada |
| Archive ID | `2026-11-23-interac-ai-assisted-reporting-tools-breach` |

<sub>**Why this classification:** A first-party-confirmed breach of a payment network's reporting tools that the company attributes to AI-assisted methods (`WEAPON` + `EXFIL`), hence `incident` and `real_harm: true`. `medium`, not `high`: fewer than 8,000 people, contact details and card numbers unusable for payment, and no effect on payment services. `disputed: true` and the warning block because Interac's public and private descriptions of the data differ. `ai_involvement: unverified` because the AI claim comes with no tool or evidence. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Offensive AI capability evolution](../../topics/offensive-ai.md)

**Related records:**

- `2026-11-25` [Canada says attackers apparently using AI-enabled tools breached its NEXCOL export-permit system, affecting about 125,000 documents](2026-11-25-canada-nexcol-export-permit-breach.md)<br>  <sub>Another Canadian breach attributed to AI-enabled tools in the same weeks</sub>
- `2026-10-22` [DoorDash says intruders using "automated AI tools" reached user contact data and some Dasher delivery records](../2026-10/2026-10-22-doordash-automated-ai-tools-user-data-breach.md)<br>  <sub>A company breach attributed to AI tools disclosed the same week</sub>
- `2026-11-27` [College Board says attackers using "sophisticated AI tools" reached its account-creation and CSS Profile systems, exposing basic account data](2026-11-27-college-board-ai-tools-account-breach.md)<br>  <sub>Another victim-stated AI attribution without a named tool</sub>

---

[← 2026-11 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-11/2026-11-23-interac-ai-assisted-reporting-tools-breach.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
