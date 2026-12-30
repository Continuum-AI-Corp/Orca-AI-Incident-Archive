---
id: 2026-12-16-norce-ecommerce-platform-ai-agent-breach
title: "Swedish e-commerce platform Norce says AI agents were behind a breach that exposed order data at about thirty online shops, including Babyshop and Lekmer; it publishes no evidence for the AI claim"
title_zh: "瑞典电商平台 Norce 称 AI agent 是一起入侵的幕后手段，约三十家网店的订单数据外泄，包括 Babyshop 和 Lekmer；公司没有公布 AI 说法的证据"
title_ja: "スウェーデンのECプラットフォームNorce、BabyshopやLekmerなど約30のネットショップの注文データが流出した侵害はAIエージェントによるものと主張　根拠は公表せず"
title_ko: "스웨덴 전자상거래 플랫폼 Norce, Babyshop·Lekmer 등 온라인 상점 약 30곳의 주문 데이터가 노출된 침해가 AI 에이전트 소행이라고 주장… 근거는 공개하지 않아"
title_de: "Schwedische E-Commerce-Plattform Norce macht KI-Agenten für einen Einbruch verantwortlich, der Bestelldaten von rund dreißig Onlineshops offenlegte, darunter Babyshop und Lekmer; Belege für die KI-Behauptung veröffentlicht sie nicht"
title_fr: "La plateforme e-commerce suédoise Norce attribue à des agents IA une intrusion qui a exposé les données de commande d'une trentaine de boutiques en ligne, dont Babyshop et Lekmer ; elle ne publie aucune preuve de cette affirmation"
title_es: "La plataforma sueca de comercio electrónico Norce atribuye a agentes de IA una intrusión que expuso datos de pedidos de unas treinta tiendas en línea, entre ellas Babyshop y Lekmer; no publica pruebas de esa afirmación"
date: 2026-12-16
date_end: 2026-12-17
date_raw: "2026-12-16→2026-12-17 (access from 18:44 on 16 December to 10:25 on 17 December, per Norce's email to customers quoted by Ehandel.se; first press report 2026-12-17; CEO's LinkedIn post naming AI agents 2026-12-23)"
date_precision: day

kind: incident
type: [WEAPON, EXFIL, CRED]
severity: high
confidence: A
real_harm: true
ai_involvement: unverified

region: [EU]

summary: |
  **From 18:44 on 16 December to 10:25 on 17 December 2026 an intruder had access to order data held by the Swedish e-commerce platform Norce, affecting about thirty of its merchants.** Norce told customers that the intruder used valid login details leaked outside the company; CEO Fredrik Lindros adds that Norce had also left a weakness unclosed. Names, addresses, email addresses, phone numbers and order contents were exposed, but no card or bank details, Norce says. Babyshop, Lekmer, Teknikmagasinet and Rum21 are among the shops affected; no total number of shoppers has been given in the sources read. Lindros wrote on LinkedIn on 23 December: "We are sure it was AI agents, so we used AI to stop them." He says the first attack and scan took a few hours instead of days, and that attacks came from 1,500 IP addresses during five minutes. He names no tool and publishes no evidence, and no outside party has confirmed the claim, so AI involvement is recorded as `unverified`. Norce has reported the intrusion to the police.

summary_zh: |
  **2026 年 12 月 16 日 18:44 至 12 月 17 日 10:25，一名入侵者能够访问瑞典电商平台 Norce 保存的订单数据，约三十家商户受影响。** Norce 告诉客户，入侵者使用了在公司外部泄露的有效登录信息；首席执行官 Fredrik Lindros 补充说，Norce 自身也有一处弱点没有堵上。外泄的是姓名、地址、电子邮件地址、电话号码和订单内容，Norce 称不含银行卡或银行账户信息。受影响的网店包括 Babyshop、Lekmer、Teknikmagasinet 和 Rum21；所读来源没有给出受影响顾客的总数。Lindros 于 12 月 23 日在 LinkedIn 上写道：“我们确信那是 AI agent，所以我们用 AI 来阻止它们。”他说，首次攻击和扫描只用了几个小时，而通常需要数天；五分钟内有 1,500 个 IP 地址发起攻击。他没有点名任何工具，也没有公布证据，外部也无人证实这一说法，因此 AI 参与记为 `unverified`。Norce 已就此次入侵报警。

summary_ja: |
  **2026年12月16日18時44分から17日10時25分まで、侵入者がスウェーデンのECプラットフォームNorceの保有する注文データにアクセスできる状態にあり、約30の加盟店が影響を受けた。** Norceは顧客に対し、侵入者は社外で漏えいした有効なログイン情報を使ったと説明した。CEOのFredrik Lindros氏は、Norce側にもふさいでいなかった弱点があったと付け加えている。流出したのは氏名、住所、メールアドレス、電話番号、注文内容で、カード情報や銀行情報は含まれないとNorceは述べている。影響を受けた店舗にはBabyshop、Lekmer、Teknikmagasinet、Rum21が含まれるが、確認した情報源に購入者の総数は示されていない。Lindros氏は12月23日、LinkedInに「AIエージェントだったと確信している。だから止めるためにAIを使った」と書いた。最初の攻撃とスキャンは通常なら数日かかるところ数時間で終わり、5分間に1,500のIPアドレスから攻撃を受けたという。ツール名も証拠も示しておらず、外部で裏付けた者もいないため、AIの関与は`unverified`と記録する。Norceは侵入を警察に届け出た。

summary_ko: |
  **2026년 12월 16일 18시 44분부터 17일 10시 25분까지 침입자가 스웨덴 전자상거래 플랫폼 Norce가 보관하던 주문 데이터에 접근할 수 있었고, 입점 상점 약 30곳이 영향을 받았다.** Norce는 고객사에 침입자가 회사 외부에서 유출된 유효한 로그인 정보를 사용했다고 알렸다. CEO Fredrik Lindros는 Norce 쪽에도 막지 못한 약점이 있었다고 덧붙였다. 노출된 정보는 이름, 주소, 이메일 주소, 전화번호, 주문 내용이며, 카드나 은행 정보는 없다고 Norce는 밝혔다. 영향을 받은 상점에는 Babyshop, Lekmer, Teknikmagasinet, Rum21이 포함되며, 확인한 출처에는 영향을 받은 구매자의 총수가 나오지 않는다. Lindros는 12월 23일 LinkedIn에 "AI 에이전트였다고 확신하며, 그래서 막는 데 AI를 썼다"고 적었다. 첫 공격과 스캔이 보통 며칠 걸릴 일인데 몇 시간 만에 이뤄졌고, 5분 동안 IP 주소 1,500개에서 공격이 들어왔다고 했다. 도구 이름이나 증거는 공개하지 않았고 외부에서 확인한 곳도 없어 AI 관여는 `unverified`로 기록한다. Norce는 침입을 경찰에 신고했다.

summary_de: |
  **Vom 16. Dezember 2026, 18:44 Uhr, bis zum 17. Dezember, 10:25 Uhr, hatte ein Eindringling Zugriff auf Bestelldaten der schwedischen E-Commerce-Plattform Norce; betroffen sind rund dreißig ihrer Händler.** Norce teilte Kunden mit, der Eindringling habe gültige Zugangsdaten benutzt, die außerhalb des Unternehmens geleakt waren; laut CEO Fredrik Lindros hatte Norce zudem eine eigene Schwachstelle nicht geschlossen. Offengelegt wurden Namen, Adressen, E-Mail-Adressen, Telefonnummern und Bestellinhalte, laut Norce aber keine Karten- oder Bankdaten. Zu den betroffenen Shops gehören Babyshop, Lekmer, Teknikmagasinet und Rum21; eine Gesamtzahl betroffener Käufer nennen die gelesenen Quellen nicht. Lindros schrieb am 23. Dezember auf LinkedIn: „Wir sind sicher, dass es KI-Agenten waren, also haben wir KI eingesetzt, um sie zu stoppen.“ Der erste Angriff samt Scan habe einige Stunden statt der üblichen Tage gedauert, und innerhalb von fünf Minuten seien Angriffe von 1.500 IP-Adressen gekommen. Er nennt kein Werkzeug und veröffentlicht keine Belege, und niemand außerhalb hat die Behauptung bestätigt; die KI-Beteiligung wird daher als `unverified` geführt. Norce hat den Einbruch bei der Polizei angezeigt.

summary_fr: |
  **Du 16 décembre 2026 à 18 h 44 au 17 décembre à 10 h 25, un intrus a eu accès à des données de commande détenues par la plateforme e-commerce suédoise Norce ; une trentaine de ses marchands sont touchés.** Norce a indiqué à ses clients que l'intrus avait utilisé des identifiants valides ayant fuité hors de l'entreprise ; son PDG, Fredrik Lindros, ajoute que Norce avait aussi laissé une faiblesse non corrigée. Noms, adresses, adresses e-mail, numéros de téléphone et contenu des commandes ont été exposés, mais aucune donnée de carte ou bancaire, selon Norce. Babyshop, Lekmer, Teknikmagasinet et Rum21 figurent parmi les boutiques touchées ; les sources lues ne donnent pas le nombre total d'acheteurs concernés. Fredrik Lindros a écrit sur LinkedIn le 23 décembre : « Nous sommes sûrs qu'il s'agissait d'agents IA, alors nous avons utilisé l'IA pour les arrêter. » Selon lui, la première attaque et le balayage ont pris quelques heures au lieu de plusieurs jours, et 1 500 adresses IP ont attaqué en l'espace de cinq minutes. Il ne nomme aucun outil et ne publie aucune preuve, et aucun tiers n'a confirmé cette affirmation ; l'implication de l'IA est donc notée `unverified`. Norce a signalé l'intrusion à la police.

summary_es: |
  **Desde las 18:44 del 16 de diciembre de 2026 hasta las 10:25 del 17 de diciembre, un intruso tuvo acceso a datos de pedidos de la plataforma sueca de comercio electrónico Norce; hay unos treinta comercios afectados.** Norce comunicó a sus clientes que el intruso usó credenciales válidas filtradas fuera de la empresa; su consejero delegado, Fredrik Lindros, añade que Norce también había dejado sin cerrar una debilidad propia. Quedaron expuestos nombres, direcciones, correos electrónicos, teléfonos y el contenido de los pedidos, pero no datos de tarjetas ni bancarios, según Norce. Entre las tiendas afectadas están Babyshop, Lekmer, Teknikmagasinet y Rum21; las fuentes leídas no dan el total de compradores afectados. Lindros escribió en LinkedIn el 23 de diciembre: «Estamos seguros de que eran agentes de IA, así que usamos IA para detenerlos». Dice que el primer ataque y el escaneo llevaron unas horas en lugar de días, y que durante cinco minutos hubo ataques desde 1.500 direcciones IP. No nombra ninguna herramienta ni publica pruebas, y nadie ajeno a la empresa ha confirmado la afirmación, por lo que la participación de la IA se registra como `unverified`. Norce ha denunciado la intrusión a la policía.

sources:
  - url: https://se.linkedin.com/posts/fredriklindros_okej-det-h%C3%A4r-%C3%A4r-anledningen-till-att-jag-activity-7541427404926287872-Bm0F
    label: "Fredrik Lindros, CEO of Norce, on LinkedIn (2026-12-23, in Swedish)"
  - url: https://www.ehandel.se/dataintrang-hos-norce-ett-30-tal-e-handlare-berors
    label: "Ehandel.se (2026-12-17, in Swedish; quotes Norce's customer email and the CEO)"
  - url: https://www.svt.se/nyheter/inrikes/foretaget-anvande-ai-for-att-stoppa-ai-baserad-cyberattack
    label: "SVT Nyheter, Swedish public television (2026-12-20, updated 2026-12-22, in Swedish; interview with the CEO)"
  - url: https://rum21.dixa.help/no/article/ffc583-information-about-a-data-breach-at-our-e-commerce-platform-provider
    label: "Rum21, affected merchant: customer notice (updated 2026-12-22)"
  - url: https://www.aftonbladet.se/nyheter/a/Rr77qd/aftonbladet-direkt?pinnedEntry=1515877
    label: "Aftonbladet (2026-12-24, in Swedish; Teknikmagasinet informs customers)"
  - url: https://www.breakit.se/artikel/48375/norce-utsatt-for-cyberattack-vd-n-fredrik-lindros-oppnar-upp-om-intranget-och-lardomarna
    label: "Breakit (2026-12-23, in Swedish; paywalled, only the public introduction was read)"
  - url: https://incidentdatabase.ai/cite/1922/
    label: "AI Incident Database, incident 1922"
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.47"
---

# Swedish e-commerce platform Norce says AI agents were behind a breach that exposed order data at about thirty online shops, including Babyshop and Lekmer; it publishes no evidence for the AI claim

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square)

> [!WARNING]
> **AI involvement is not confirmed.** Norce's CEO writes "We are sure it was AI agents" (translated from Swedish), but he names no tool and publishes no logs, indicators or other evidence, and no researcher or authority has confirmed it for this attack. The AI Incident Database likewise says that the attackers' tools and their degree of autonomy "remain unverified". Hence `ai_involvement: unverified`, the same treatment as for HelloFresh and Autopay.

## Summary

**From 18:44 on 16 December to 10:25 on 17 December 2026 an intruder had access to order data held by the Swedish e-commerce platform Norce, affecting about thirty of its merchants.** Norce told customers that the intruder used valid login details leaked outside the company; CEO Fredrik Lindros adds that Norce had also left a weakness unclosed. Names, addresses, email addresses, phone numbers and order contents were exposed, but no card or bank details, Norce says. Babyshop, Lekmer, Teknikmagasinet and Rum21 are among the shops affected; no total number of shoppers has been given in the sources read. Lindros wrote on LinkedIn on 23 December: "We are sure it was AI agents, so we used AI to stop them." He says the first attack and scan took a few hours instead of days, and that attacks came from 1,500 IP addresses during five minutes. He names no tool and publishes no evidence, and no outside party has confirmed the claim, so AI involvement is recorded as `unverified`. Norce has reported the intrusion to the police.

## Attack chain

```mermaid
flowchart LR
    A["Valid login details leaked outside Norce,<br/>plus a weakness Norce had not closed"]:::entry
    B["16 Dec 18:44: an intruder enters the platform;<br/>the CEO says AI agents did it<br/>(unverified)"]:::step
    C["Norce adds AI-based monitoring, blocks<br/>traffic and tightens login; access<br/>ends 17 Dec 10:25"]:::step
    D["Names, contact details and orders at about<br/>thirty shops exposed; no card or bank data;<br/>number of shoppers not given"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**What happened.** Norce supplies the software on which, according to the public broadcaster SVT, 200 companies run their online shops. In an email to customers seen by Ehandel.se, it said an outside party had entered Norce Commerce with valid login details that had leaked outside the company; the intrusion concerns both Norce Commerce and Norce Checkout. The email puts the access between 18:44 on 16 December and 10:25 on 17 December, almost 16 hours. On the Thursday morning Norce blocked the intruder's IP address and tightened its login requirements. (Quotations from Lindros, SVT, Ehandel.se and Aftonbladet are translated from Swedish.)

**How they got in.** In his LinkedIn post Lindros sums it up as "Leaked login details outside us, combined with a weakness on our side that we had not closed." He does not describe the weakness. He advises other companies to list their integrations, users and API keys and close what is unused, which "would probably have found the weakness at our end".

**What was exposed.** Lindros told Ehandel.se that names, contact details and order contents were affected and that "we have not found card or bank details". The merchant Rum21 also lists payment method and payment references, says no passwords, card details or bank account numbers were leaked, and gives the orders concerned as those placed between 23 September 2025 and 17 December 2026. Its notice speaks for Rum21 only. SVT names Babyshop and Lekmer among the affected shops, and Aftonbladet reports that Teknikmagasinet emailed its customers on 24 December. Norce was still counting affected shoppers when it spoke to Ehandel.se and SVT.

**The AI claim.** Ehandel.se's report of 17 December does not mention AI. SVT's report of 20 December calls the attack AI-based in its headline and quotes Lindros on the defence: during the attack Norce put in "fairly AI-based monitoring" that blocked suspicious traffic automatically. On 23 December he made the claim about the attackers himself: "The first attack and the scan took a few hours, something that normally takes days. We are sure it was AI agents, so we used AI to stop them. During five minutes we had attacks from 1500 different IP addresses". These are the only details given. Speed and many addresses fit automation in general and do not by themselves show an AI agent. Breakit's interview is behind a paywall, so any further detail there was not read.

**Response.** Norce reported the intrusion to the police. The merchants, who are responsible for the personal data, reported it to the Swedish privacy authority IMY, according to SVT. Norce warned them that fraudsters could use details of real purchases in phishing. Lindros told SVT that the attack was stopped very quickly "but it led to damage that is not defensible". SVT also reports that IMY considers AI the likely explanation for the wider rise in breaches in Sweden; that is a general statement, not a finding about Norce.

**What is not known.** Who the attackers were, which tool they used, how much it decided by itself, what the unclosed weakness was, how many shoppers are affected and whether the data has been published or misused.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | Fredrik Lindros, CEO of Norce, on LinkedIn (2026-12-23, in Swedish) | <https://se.linkedin.com/posts/fredriklindros_okej-det-h%C3%A4r-%C3%A4r-anledningen-till-att-jag-activity-7541427404926287872-Bm0F> |
| 2 | Ehandel.se (2026-12-17, in Swedish; quotes Norce's customer email and the CEO) | <https://www.ehandel.se/dataintrang-hos-norce-ett-30-tal-e-handlare-berors> |
| 3 | SVT Nyheter, Swedish public television (2026-12-20, updated 2026-12-22, in Swedish; interview with the CEO) | <https://www.svt.se/nyheter/inrikes/foretaget-anvande-ai-for-att-stoppa-ai-baserad-cyberattack> |
| 4 | Rum21, affected merchant: customer notice (updated 2026-12-22) | <https://rum21.dixa.help/no/article/ffc583-information-about-a-data-breach-at-our-e-commerce-platform-provider> |
| 5 | Aftonbladet (2026-12-24, in Swedish; Teknikmagasinet informs customers) | <https://www.aftonbladet.se/nyheter/a/Rr77qd/aftonbladet-direkt?pinnedEntry=1515877> |
| 6 | Breakit (2026-12-23, in Swedish; paywalled, only the public introduction was read) | <https://www.breakit.se/artikel/48375/norce-utsatt-for-cyberattack-vd-n-fredrik-lindros-oppnar-upp-om-intranget-och-lardomarna> |
| 7 | AI Incident Database, incident 1922 | <https://incidentdatabase.ai/cite/1922/> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-12-16` → `2026-12-17` (raw: access from 18:44 on 16 December to 10:25 on 17 December, per Norce's email to customers quoted by Ehandel.se; first press report 2026-12-17; CEO's LinkedIn post naming AI agents 2026-12-23, precision `day`) |
| Kind | Real incident `incident` |
| Type | [`WEAPON`](../../taxonomy/types.md#weapon) [`EXFIL`](../../taxonomy/types.md#exfil) [`CRED`](../../taxonomy/types.md#cred) |
| Severity | **High** `high` |
| Confidence | **A** — the CEO's own post and an affected merchant's notice, plus his statements to Ehandel.se and SVT; the grade covers the breach, not the AI claim |
| Real harm | Yes — shoppers' names, contact details and order data at about thirty merchants accessed; number of people not given |
| AI involvement | Unverified `unverified` — the CEO is "sure it was AI agents"; no tool named, no evidence published |
| Region | [Europe](../../regions/eu.md) (Sweden) |
| Archive ID | `2026-12-16-norce-ecommerce-platform-ai-agent-breach` |

<sub>**Why this classification:** A breach confirmed by the company and by affected merchants, hence `incident` and `real_harm: true`. `WEAPON`: the CEO attributes the attack to AI agents; the tag carries the same uncertainty as the claim. `CRED`: the intruder used valid leaked login details. `EXFIL`: SVT reports that the attackers obtained contact and order data, and Aftonbladet reports it as leaked; Norce was still checking what had been downloaded from each shop. `high`, not `critical`: one supplier and contact and order data only, without card data or known misuse, but about thirty shops and an unknown number of people, graded like HelloFresh and Triple Whale; a small published count would justify `medium`, as for Chunghwa Telecom. Confidence `A` for first-hand statements by the company's CEO and a merchant. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Offensive AI capability evolution](../../topics/offensive-ai.md)

**Related records:**

- `2026-12-21` [HelloFresh says intruders used "AI powered methods" to reach customer information across its brands; names, addresses and order details may be exposed, and the number of people is not disclosed](2026-12-21-hellofresh-ai-powered-breach.md)<br>  <sub>Customer contact and order data exposed days later, with a similarly unsupported AI claim</sub>
- `2026-12-03` [Triple Whale says AI agents using the ARTEX framework breached it: shopper data of about a third of its e-commerce clients exposed, and CRM contacts for up to 74,000 merchants taken and used for phishing](2026-12-03-triple-whale-artex-ai-agents-breach.md)<br>  <sub>Another e-commerce supplier whose breach reached many shops; there the company names the framework</sub>
- `2026-10-03` [Taiwan's 91APP finds ARTEX traces after attackers took an order database behind up to 1,329 brands' online shops](../2026-10/2026-10-03-91app-commerce-cloud-artex-order-database-breach.md)<br>  <sub>The closest parallel: a shop platform's order data, there with ARTEX traces reported and real orders used in scams</sub>
- `2026-11-11` [Polish payment company Autopay says intruders using AI-supported automation reached payment data; banks block and replace customers' cards](../2026-11/2026-11-11-autopay-poland-ai-assisted-breach.md)<br>  <sub>Another European supplier that says it is sure of the attackers' AI use but has not published its evidence</sub>

---

[← 2026-12 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-12/2026-12-16-norce-ecommerce-platform-ai-agent-breach.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
