---
id: 2026-12-16-taiwan-mydata-household-data-ai-tools
title: "Taiwan's digital ministry says hackers used AI tools to bypass identity checks on its MyData platform and may have taken household registration data of 458,986 households; it has published no evidence for the AI claim"
title_zh: "台湾数发部称黑客利用 AI 工具绕过 MyData 平台的身份验证，458,986 户的户籍资料可能遭不当下载或读取；AI 说法未附证据"
title_ja: "台湾の数位発展部、ハッカーがAIツールでMyDataの本人確認を回避したと発表　45万8,986世帯の戸籍データが不正に取得された恐れ、AI使用の根拠は示さず"
title_ko: "대만 디지털발전부 \"해커가 AI 도구로 MyData 본인확인 우회\"… 45만 8,986가구 호적 자료 유출 우려, AI 사용의 근거는 공개하지 않아"
title_de: "Taiwans Digitalministerium: Hacker umgingen mit KI-Werkzeugen die Identitätsprüfung der Plattform MyData und griffen womöglich Melderegisterdaten von 458.986 Haushalten ab; Belege für den KI-Einsatz wurden nicht veröffentlicht"
title_fr: "Le ministère taïwanais du Numérique affirme que des pirates ont contourné avec des outils d'IA le contrôle d'identité de sa plateforme MyData et ont pu prendre les données d'état civil de 458 986 foyers ; il n'a publié aucune preuve du recours à l'IA"
title_es: "El ministerio digital de Taiwán afirma que unos hackers eludieron con herramientas de IA la verificación de identidad de su plataforma MyData y pudieron llevarse datos del registro de 458.986 hogares; no ha publicado pruebas del uso de IA"
date: 2026-12-16
date_raw: "2026-12-16 16:20 Taiwan time (MODA staff notice the anomaly), used because it is the only exact day; the reading of data is said to have begun in early November 2026, with no day given; public disclosure 2026-12-29; lookup service open from 2026-12-30 10:00"
date_precision: day

kind: incident
type: [WEAPON, EXFIL]
severity: high
confidence: A
real_harm: true
ai_involvement: unverified

region: [TW]

summary: |
  **On 29 December 2026 Taiwan's Ministry of Digital Affairs (MODA) said hackers had bypassed an identity-verification program of its MyData platform and that household registration data of 458,986 households, about 4.6% of the total, may have been improperly downloaded or read.** MODA's investigation concluded that the attackers used "AI tools" and an IP address in San Jose, California, as a relay. They then pulled household registration and national ID card data from the Interior Ministry's database through its programming interface with MyData; MODA says neither system was itself broken into. The reading apparently began in early November, in many small requests a day, and was noticed on 16 December. Phone numbers, email addresses and financial data were not included. A source-code check before launch, a review in September, a penetration test in November and an AI code scan had not clearly identified the flaw; a different AI tool found it afterwards. The public was told 13 days after detection. MODA has named no AI tool, attacker or evidence, so AI involvement is recorded as `unverified`.

summary_zh: |
  **2026 年 12 月 29 日，台湾数位发展部（数发部）称，黑客绕过其 MyData 平台的一个身份验证程序，458,986 户的户籍资料可能遭到不当下载或读取，约占全台户数的 4.6%。** 数发部调查后研判，攻击者使用了“AI工具”，并以位于美国加州圣何塞（San Jose）的 IP 作为跳板，随后通过内政部户籍资料库与 MyData 之间的程序接口（API）取得户籍和身份证资料；数发部称这两个系统本身都没有被直接侵入。读取疑似自 11 月初开始，每天多次、每次少量，12 月 16 日才被发现。资料不含手机号码、电子邮箱和金融信息。上线前的源码检测、9 月的安全检测、11 月的渗透测试，以及一次 AI 源码扫描都没有明确识别出这个弱点，事后换用另一款 AI 工具才找到。从发现到公开相隔 13 天。数发部没有公布所用 AI 工具、攻击者身份或证据，因此 AI 参与记为 `unverified`。

summary_ja: |
  **台湾の数位発展部（MODA）は2026年12月29日、ハッカーがMyDataプラットフォームの本人確認プログラムを回避し、全体の約4.6%にあたる45万8,986世帯の戸籍データが不正にダウンロードまたは閲覧された可能性があると発表した。** MODAは調査の結果、攻撃者が「AIツール」を使い、米カリフォルニア州サンノゼのIPアドレスを踏み台にしたと判断した。攻撃者はその後、内政部の戸籍データベースとMyDataをつなぐAPIを通じて戸籍と国民身分証のデータを取得した。MODAは、どちらのシステムも直接侵入されてはいないとしている。読み取りは11月初めに始まったとみられ、1日に何度も少量ずつ行われ、12月16日に発覚した。電話番号、メールアドレス、金融情報は含まれない。公開前のソースコード検査、9月の検査、11月の侵入テスト、AIによるコードスキャンはいずれも欠陥を明確に特定できず、事後に別のAIツールが見つけた。公表は検知から13日後だった。MODAは使われたAIツール、攻撃者、証拠を示していないため、AIの関与は`unverified`と記録する。

summary_ko: |
  **대만 디지털발전부(MODA)는 2026년 12월 29일 해커가 MyData 플랫폼의 본인확인 프로그램을 우회했으며, 전체의 약 4.6%인 45만 8,986가구의 호적 자료가 부당하게 내려받아지거나 열람됐을 수 있다고 밝혔다.** MODA는 조사 끝에 공격자가 'AI 도구'를 썼고 미국 캘리포니아주 새너제이의 IP 주소를 경유지로 삼았다고 판단했다. 공격자는 이어 내정부 호적 데이터베이스와 MyData를 잇는 API를 통해 호적과 국민신분증 자료를 가져갔다. MODA는 두 시스템 모두 직접 뚫리지는 않았다고 했다. 읽기는 11월 초부터 하루에 여러 번 소량씩 이뤄진 것으로 보이며 12월 16일에야 발견됐다. 전화번호, 이메일 주소, 금융 정보는 포함되지 않았다. 가동 전 소스코드 점검, 9월 점검, 11월 침투 테스트, 그리고 AI 코드 스캔은 모두 결함을 명확히 찾아내지 못했고, 사후에 다른 AI 도구가 찾아냈다. 공개는 탐지 13일 뒤에 이뤄졌다. MODA가 AI 도구, 공격자, 증거를 밝히지 않았으므로 AI 관여는 `unverified`로 기록한다.

summary_de: |
  **Am 29. Dezember 2026 teilte Taiwans Ministry of Digital Affairs (MODA) mit, Hacker hätten ein Programm zur Identitätsprüfung seiner Plattform MyData umgangen; Melderegisterdaten von 458.986 Haushalten, rund 4,6 % aller Haushalte, seien möglicherweise unbefugt heruntergeladen oder gelesen worden.** Nach den Ermittlungen des MODA nutzten die Angreifer „KI-Werkzeuge“ und eine IP-Adresse in San Jose, Kalifornien, als Zwischenstation. Anschließend holten sie über die Programmierschnittstelle zwischen MyData und der Datenbank des Innenministeriums Melderegister- und Personalausweisdaten ab; laut MODA wurde in keines der beiden Systeme direkt eingebrochen. Die Abfragen begannen offenbar Anfang November, viele kleine pro Tag, und fielen am 16. Dezember auf. Telefonnummern, E-Mail-Adressen und Finanzdaten waren nicht dabei. Eine Quellcodeprüfung vor dem Start, eine Prüfung im September, ein Penetrationstest im November und ein KI-Codescan hatten die Schwachstelle nicht eindeutig erkannt; ein anderes KI-Werkzeug fand sie im Nachhinein. Die Öffentlichkeit erfuhr 13 Tage nach der Entdeckung davon. Das MODA hat weder KI-Werkzeug noch Angreifer noch Belege genannt, daher wird die KI-Beteiligung als `unverified` geführt.

summary_fr: |
  **Le 29 décembre 2026, le Ministry of Digital Affairs (MODA) de Taïwan a déclaré que des pirates avaient contourné un programme de vérification d'identité de sa plateforme MyData et que les données d'état civil de 458 986 foyers, soit environ 4,6 % du total, avaient pu être indûment téléchargées ou consultées.** Selon l'enquête du MODA, les attaquants ont utilisé des « outils d'IA » et une adresse IP située à San Jose, en Californie, comme relais. Ils ont ensuite récupéré des données d'état civil et de carte d'identité par l'interface de programmation reliant MyData à la base du ministère de l'Intérieur ; d'après le MODA, aucun des deux systèmes n'a été directement piraté. Les lectures auraient commencé début novembre, par de nombreuses petites requêtes quotidiennes, et ont été remarquées le 16 décembre. Numéros de téléphone, adresses e-mail et données financières n'étaient pas concernés. Un contrôle du code avant la mise en service, un examen en septembre, un test d'intrusion en novembre et une analyse de code par IA n'avaient pas clairement identifié la faille ; un autre outil d'IA l'a trouvée après coup. Le public a été informé 13 jours après la détection. Le MODA n'a indiqué ni outil d'IA, ni attaquant, ni preuve : l'implication de l'IA est donc enregistrée comme `unverified`.

summary_es: |
  **El 29 de diciembre de 2026 el Ministry of Digital Affairs (MODA) de Taiwán informó de que unos hackers habían eludido un programa de verificación de identidad de su plataforma MyData y de que los datos del registro de 458.986 hogares, alrededor del 4,6 % del total, pudieron descargarse o leerse indebidamente.** Según la investigación del MODA, los atacantes usaron «herramientas de IA» y una dirección IP de San José (California) como intermediaria. Después obtuvieron datos del registro de hogares y del documento de identidad a través de la interfaz de programación que une MyData con la base del Ministerio del Interior; el MODA afirma que ninguno de los dos sistemas fue vulnerado directamente. Las lecturas habrían empezado a principios de noviembre, con muchas consultas pequeñas al día, y se detectaron el 16 de diciembre. No incluían teléfonos, correos electrónicos ni datos financieros. Una revisión del código antes de la puesta en marcha, otra en septiembre, una prueba de penetración en noviembre y un análisis de código con IA no identificaron claramente el fallo; otra herramienta de IA lo encontró después. El público lo supo 13 días después de la detección. El MODA no ha dado a conocer la herramienta de IA, el atacante ni pruebas, por lo que la implicación de la IA se registra como `unverified`.

sources:
  - url: https://moda.gov.tw/press/press-releases/21940
    label: "MODA: press release on the MyData incident and API security (2026-12-29, in Chinese)"
  - url: https://focustaiwan.tw/society/202612300015
    label: "Focus Taiwan (Central News Agency): lookup service launched, reactions from legislators (2026-12-30)"
  - url: https://www.cna.com.tw/news/aipl/202612300198.aspx
    label: "Central News Agency: Interior Ministry on its own system and on changing ID numbers (2026-12-30, in Chinese)"
  - url: https://www.ithome.com.tw/news/181788
    label: "iThome: report from the briefing, on the failed security checks and the Investigation Bureau case (2026-12-29, in Chinese)"
  - url: https://www.taipeitimes.com/News/front/archives/2026/12/30/2003870348
    label: "Taipei Times: MODA launches lookup tool after MyData breach (2026-12-30)"
  - url: https://www.ntd.com/ai-assisted-cyberattack-may-have-exposed-records-of-459000-taiwanese-households_1193875.html
    label: "NTD: scope, incident level and the 13-day gap (2026-12-29)"
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.47"
---

# Taiwan's digital ministry says hackers used AI tools to bypass identity checks on its MyData platform and may have taken household registration data of 458,986 households; it has published no evidence for the AI claim

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-8F6A3C?style=flat-square)

> [!WARNING]
> **The breach is officially confirmed; the use of AI is asserted without evidence.** MODA's release says the attackers worked "through AI tools" (translated from the Chinese), but names no tool and publishes no logs or technical basis for that finding. The press reports read for this record repeat MODA on this point. The wording is "AI tools", not an autonomous agent. Hence `ai_involvement: unverified`.

## Summary

**On 29 December 2026 Taiwan's Ministry of Digital Affairs (MODA) said hackers had bypassed an identity-verification program of its MyData platform and that household registration data of 458,986 households, about 4.6% of the total, may have been improperly downloaded or read.** MODA's investigation concluded that the attackers used "AI tools" and an IP address in San Jose, California, as a relay. They then pulled household registration and national ID card data from the Interior Ministry's database through its programming interface with MyData; MODA says neither system was itself broken into. The reading apparently began in early November, in many small requests a day, and was noticed on 16 December. Phone numbers, email addresses and financial data were not included. A source-code check before launch, a review in September, a penetration test in November and an AI code scan had not clearly identified the flaw; a different AI tool found it afterwards. The public was told 13 days after detection. MODA has named no AI tool, attacker or evidence, so AI involvement is recorded as `unverified`.

## Attack chain

```mermaid
flowchart LR
    A["Attackers bypass a MyData<br/>identity-verification program;<br/>MODA says with AI tools, no evidence"]:::entry
    B["Requests go through the existing API<br/>to the Interior Ministry's<br/>household database"]:::step
    C["Many small reads a day since<br/>early November, apparently<br/>to avoid detection"]:::step
    D["Data of 458,986 households<br/>may have been taken;<br/>noticed on 16 December"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**What was taken.** MyData is a government website where people download their own official records or authorise their use. According to MODA, the data that may have leaked are the fields of a household registration transcript; the attackers obtained household registration and national ID card data. Card and bank details, phone numbers, email addresses and social media or messaging accounts were not included. The 458,986 households are about 4.6% of more than 9.94 million. MODA's wording varies: it says the data "may have been improperly downloaded or read", and elsewhere that the attackers appear to have downloaded "more than 4.6%" before the discovery (translated). No misuse has been reported in the sources read.

**How it worked.** The flaw was in an identity-verification program built by one contractor, run by another and in use since July. Once past it, the attackers used the programming interface between MyData and the Interior Ministry's household database. MODA says they did not directly hack into either system. The Interior Ministry told the Central News Agency that its household system was not hacked. MODA believes the attackers read small amounts many times a day from early November to avoid being noticed.

**The part attributed to AI.** The release says that "through AI tools, with an IP in San Jose in the United States as a springboard", the hackers bypassed the verification program (translated). It also says that the methods in recent incidents at home and abroad are "closely related" to automated AI attacks and the abuse of programming interfaces. It does not say which step the AI performed or how this was established.

**Checks that missed the flaw.** The operating contractor checked the source code before launch. MODA commissioned a security review in September and a penetration test by another firm in November, and also ran an AI tool over the source code. None clearly identified the weakness. After the incident a second AI tool did, and rated it high risk.

**Response.** Staff noticed unusual traffic at 16:20 on 16 December. MODA says it reported a Level 3 incident within an hour (the scale has four levels, NTD notes), blocked the foreign addresses and switched the program off. It has asked the Investigation Bureau to open a case (iThome). It apologised and opened a lookup site on 30 December. Affected people can apply to change their national ID number free of charge, the Interior Ministry says. Legislators from the governing and opposition parties criticised the handling, including the 13 days between detection and disclosure. The attacker has not been named; NTD reports that officials have not linked the breach to China.

**How it is graded.** `incident`: a confirmed breach. `WEAPON` rests on MODA's unproven statement about AI tools. `EXFIL`: registry data left through the interface, although MODA words the extent as possible. `real_harm: true`: citizens' identity records were exposed. `high`, not `critical`: one platform and no known misuse. `date` is the day of detection because the start is known only as "early November"; the archive did the same for the Korea Customs Service breach.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | MODA: press release on the MyData incident and API security (2026-12-29, in Chinese) | <https://moda.gov.tw/press/press-releases/21940> |
| 2 | Focus Taiwan (Central News Agency): lookup service launched, reactions from legislators (2026-12-30) | <https://focustaiwan.tw/society/202612300015> |
| 3 | Central News Agency: Interior Ministry on its own system and on changing ID numbers (2026-12-30, in Chinese) | <https://www.cna.com.tw/news/aipl/202612300198.aspx> |
| 4 | iThome: report from the briefing, on the failed security checks and the Investigation Bureau case (2026-12-29, in Chinese) | <https://www.ithome.com.tw/news/181788> |
| 5 | Taipei Times: MODA launches lookup tool after MyData breach (2026-12-30) | <https://www.taipeitimes.com/News/front/archives/2026/12/30/2003870348> |
| 6 | NTD: scope, incident level and the 13-day gap (2026-12-29) | <https://www.ntd.com/ai-assisted-cyberattack-may-have-exposed-records-of-459000-taiwanese-households_1193875.html> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-12-16` (raw: 2026-12-16 16:20 Taiwan time (MODA staff notice the anomaly), used because it is the only exact day; the reading of data is said to have begun in early November 2026, with no day given; public disclosure 2026-12-29; lookup service open from 2026-12-30 10:00, precision `day`) |
| Kind | Real incident `incident` |
| Type | [`WEAPON`](../../taxonomy/types.md#weapon) · [`EXFIL`](../../taxonomy/types.md#exfil) |
| Severity | **High** `high` |
| Confidence | **A** — MODA's own press release, with separate statements from the Interior Ministry and reporting by the Central News Agency, iThome and others; this covers the breach, not the AI claim |
| Real harm | Yes — household registration and national ID card data of 458,986 households may have been taken; no misuse is known |
| AI involvement | Unverified `unverified` — MODA's own finding; no tool, attacker or evidence published |
| Region | [Taiwan](../../regions/tw.md) |
| Archive ID | `2026-12-16-taiwan-mydata-household-data-ai-tools` |

<sub>**Why this classification:** A confirmed leak of registry data (`EXFIL`) from a government platform that the ministry attributes to hackers using AI tools (`WEAPON`), hence `incident` and `real_harm: true`. `high`: identity data of about 4.6% of households, but one platform and no known misuse. `ai_involvement: unverified` because the ministry's statement comes with nothing that outsiders can check. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Offensive AI capability evolution](../../topics/offensive-ai.md)

**Related records:**

- `2026-12-22` [Korea Customs Service says a hack it judges to have used AI exposed data of about 860,000 travellers from its customs-declaration site; it has published no basis for the AI judgement](2026-12-22-korea-customs-declaration-site-ai-hack.md)<br>  <sub>A government site breached the same month, also with an official AI claim and no published basis</sub>
- `2026-11-30` [Chunghwa Telecom says outside hackers using AI automation tools attacked a non-critical system; about 46,000 past prize-draw records with names, ID numbers and phone numbers suspected of unauthorized access](../2026-11/2026-11-30-chunghwa-telecom-ai-automated-tools-attack.md)<br>  <sub>A Taiwanese company that attributed a personal-data breach to AI tools two weeks earlier</sub>
- `2026-07-01` [Taiwan's nuclear safety commission and other agencies breached by an agent swarm](../2026-07/2026-07-01-taiwan-government-agent-swarm.md)<br>  <sub>The earlier agent-driven campaign against Taiwanese agencies; no source links the two</sub>

---

[← 2026-12 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-12/2026-12-16-taiwan-mydata-household-data-ai-tools.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
