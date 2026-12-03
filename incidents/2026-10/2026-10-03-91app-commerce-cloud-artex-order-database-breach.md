---
id: 2026-10-03-91app-commerce-cloud-artex-order-database-breach
title: "Taiwan's 91APP finds ARTEX traces after attackers took an order database behind up to 1,329 brands' online shops"
title_zh: "台湾 91APP 订单数据库遭入侵并发现 ARTEX 痕迹，最多涉及 1,329 个品牌的网店"
title_ja: "台湾の91APP、最大1,329ブランドのネットショップを支える注文データベースへの侵入でARTEXの痕跡を確認"
title_ko: "대만 91APP, 최대 1,329개 브랜드 온라인몰의 주문 데이터베이스 침해에서 ARTEX 흔적 발견"
title_de: "Taiwans 91APP findet ARTEX-Spuren, nachdem Angreifer eine Bestelldatenbank hinter den Onlineshops von bis zu 1.329 Marken abgegriffen haben"
title_fr: "Le taïwanais 91APP découvre des traces d'ARTEX après le piratage d'une base de commandes desservant jusqu'à 1 329 marques"
title_es: "La taiwanesa 91APP halla rastros de ARTEX tras el acceso de atacantes a una base de datos de pedidos de hasta 1.329 marcas"
date: 2026-10-03
date_end: 2026-10-14
date_raw: "2026-10-03 11:00 (order database accessed, per 91APP) to 2026-10-14 23:00 (intrusion blocked); MOPS material-information filing 2026-10-16; 18-day report naming ARTEX 2026-10-22; scope published 2026-10-29"
date_precision: day

kind: incident
type: [WEAPON, EXFIL, CRED]
severity: high
confidence: A
real_harm: true
ai_involvement: confirmed

region: [TW]

summary: |
  **91APP, a Taiwanese company that builds and runs online shops and apps for retail brands, says an order database in its Commerce Cloud platform was illegally accessed on 3 October 2026 at 11:00 in an attack by AI automated penetration tooling, and that its investigation found traces of ARTEX in its systems.** According to its 22 October 18-day investigation report, the way in was Appsmith, an internal tool whose vulnerability 91APP had not patched: the attacker entered the internal network, found the key to one order database on the internal GitLab, and used it to read order data. 91APP first heard of scam messages from a brand customer on 4 October, initially suspected the customer's ERP vendor because the details did not match its own records, set up an emergency team on 8 October with outside responders, found an unauthorised process run on a CI host on 3 October and blocked the intrusion at 23:00 on 14 October; it reported to the Ministry of Digital Affairs on 15 October and filed a material-information notice on 16 October. On 29 October it put the maximum possible scope at 1,329 brands and about 4.8 million consumers — anyone who ordered from a brand site or app on 91APP between 4 April 2025 and 14 October 2026 — with names, phone numbers, delivery addresses, email addresses and order records exposed, but no card data or member passwords. Consumers had been receiving scam messages in brands' names that contained real order details. 91APP's chairman apologised for the delay in warning brands and the company promised compensation. Recorded `incident` / `WEAPON` + `EXFIL` + `CRED` / `high` / `real_harm: true`.

summary_zh: |
  **为零售品牌搭建和运营网店与 App 的台湾公司 91APP 表示，其 Commerce Cloud 平台中的一座订单数据库于 2026 年 10 月 3 日 11 时遭 AI 自动化渗透工具攻击、被非法存取，调查在系统内发现了 ARTEX 的痕迹。** 根据它 10 月 22 日公布的 18 天调查报告，破口是一个内部工具 Appsmith：其漏洞 91APP 未及时修补，攻击者由此进入内网，在内部 GitLab 上找到其中一座订单数据库的金钥，进而读取订单数据。91APP 于 10 月 4 日首次接到品牌客户通报消费者收到诈骗讯息，因诈骗内容与自家数据对不上，起初怀疑是该客户的 ERP 厂商；10 月 8 日成立紧急应变小组并引入外部团队，之后发现一台 CI 主机在 10 月 3 日有一支未授权的执行绪，于 10 月 14 日 23 时完全阻断入侵；10 月 15 日通报数位发展部，10 月 16 日发布重大讯息。10 月 29 日它公布最大可能影响范围为 1,329 个品牌、约 480 万名消费者——凡在 2025 年 4 月 4 日至 2026 年 10 月 14 日间在使用 91APP 系统的品牌官网或 App 下过单者均在其内——外泄的是姓名、电话、配送地址、电子邮件和订单记录，不含信用卡资料和会员密码。此前消费者已陆续收到冒用品牌名义、带有真实订单内容的诈骗讯息。91APP 董事长为延误提醒品牌致歉，公司承诺赔偿。记为 `incident` / `WEAPON` + `EXFIL` + `CRED` / `high` / `real_harm: true`。

summary_ja: |
  **小売ブランド向けにネットショップやアプリを構築・運営する台湾の91APPは、Commerce Cloudプラットフォームの注文データベースの一つが2026年10月3日11時にAIによる自動ペネトレーションツールの攻撃を受けて不正にアクセスされ、調査でシステム内にARTEXの痕跡が見つかったと発表した。** 10月22日の18日間調査報告によると、侵入口は社内ツールAppsmithで、91APPはその脆弱性を修正していなかった。攻撃者はそこから内部ネットワークに入り、社内GitLab上で注文データベースの一つの鍵を見つけ、注文データを読み取った。91APPは10月4日にブランド顧客から消費者への詐欺メッセージの通報を初めて受けたが、内容が自社データと一致しなかったため当初は顧客のERP業者を疑った。10月8日に外部の対応チームを入れて緊急対応チームを設置し、CIホストで10月3日に無許可のプロセスが実行されていたことを突き止め、10月14日23時に侵入を完全に遮断した。10月15日にデジタル発展部へ報告し、10月16日に重大情報を開示した。10月29日には最大の影響範囲を1,329ブランド、約480万人の消費者（2025年4月4日から2026年10月14日に91APPを使うブランドのサイトやアプリで注文した人）とし、氏名、電話番号、配送先住所、メールアドレス、注文履歴が対象で、カード情報と会員パスワードは含まれないとした。消費者にはそれまでに、本物の注文内容を含むブランドを名乗る詐欺メッセージが届いていた。91APPの会長はブランドへの警告の遅れを謝罪し、会社は補償を約束した。`incident` / `WEAPON` + `EXFIL` + `CRED` / `high` / `real_harm: true`。

summary_ko: |
  **소매 브랜드를 위해 온라인몰과 앱을 구축·운영하는 대만 기업 91APP은 Commerce Cloud 플랫폼의 주문 데이터베이스 하나가 2026년 10월 3일 11시 AI 자동 침투 도구의 공격으로 불법 접근됐으며, 조사 과정에서 시스템 안에서 ARTEX 흔적을 발견했다고 밝혔다.** 10월 22일 공개한 18일간의 조사 보고서에 따르면 침입 경로는 91APP이 취약점을 패치하지 않은 내부 도구 Appsmith였다. 공격자는 이를 통해 내부망에 들어가 사내 GitLab에서 주문 데이터베이스 하나의 키를 찾아 주문 데이터를 읽었다. 91APP은 10월 4일 브랜드 고객사로부터 소비자들이 사기 메시지를 받았다는 첫 신고를 받았지만, 내용이 자사 데이터와 맞지 않아 처음에는 고객사의 ERP 업체를 의심했다. 10월 8일 외부 대응팀과 함께 긴급대응팀을 꾸렸고, CI 호스트에서 10월 3일 무단 프로세스가 실행된 것을 찾아 10월 14일 23시에 침입을 완전히 차단했다. 10월 15일 디지털발전부에 신고하고 10월 16일 중요 정보 공시를 했다. 10월 29일에는 최대 영향 범위를 1,329개 브랜드, 약 480만 명의 소비자(2025년 4월 4일부터 2026년 10월 14일 사이 91APP을 쓰는 브랜드 사이트나 앱에서 주문한 사람)로 발표했으며, 노출된 정보는 이름, 전화번호, 배송 주소, 이메일, 주문 기록이고 카드 정보와 회원 비밀번호는 포함되지 않았다. 소비자들은 이미 실제 주문 내용이 담긴 브랜드 사칭 사기 메시지를 받고 있었다. 91APP 회장은 브랜드에 늦게 알린 데 대해 사과했고 회사는 보상을 약속했다. `incident` / `WEAPON` + `EXFIL` + `CRED` / `high` / `real_harm: true`.

summary_de: |
  **91APP, ein taiwanisches Unternehmen, das Onlineshops und Apps für Einzelhandelsmarken baut und betreibt, erklärt, dass eine Bestelldatenbank seiner Plattform Commerce Cloud am 3. Oktober 2026 um 11 Uhr bei einem Angriff mit KI-gestützten automatischen Pentest-Werkzeugen unrechtmäßig ausgelesen wurde und die Untersuchung Spuren von ARTEX in seinen Systemen fand.** Laut dem 18-Tage-Untersuchungsbericht vom 22. Oktober war das Einfallstor Appsmith, ein internes Werkzeug, dessen Schwachstelle 91APP nicht gepatcht hatte: Der Angreifer gelangte ins interne Netz, fand im internen GitLab den Schlüssel zu einer Bestelldatenbank und las damit Bestelldaten. 91APP erfuhr am 4. Oktober erstmals von einem Markenkunden von Betrugsnachrichten, verdächtigte zunächst dessen ERP-Anbieter, weil die Angaben nicht zu den eigenen Daten passten, setzte am 8. Oktober mit externen Fachleuten ein Krisenteam ein, fand einen am 3. Oktober auf einem CI-Host ausgeführten unautorisierten Prozess und blockierte den Einbruch am 14. Oktober um 23 Uhr; am 15. Oktober meldete es den Vorfall dem Digitalministerium, am 16. Oktober folgte eine Pflichtmitteilung. Am 29. Oktober bezifferte es den größtmöglichen Umfang auf 1.329 Marken und rund 4,8 Millionen Verbraucher — alle, die zwischen dem 4. April 2025 und dem 14. Oktober 2026 auf einer Marken-Website oder -App auf 91APP bestellt hatten —, betroffen seien Namen, Telefonnummern, Lieferadressen, E-Mail-Adressen und Bestellhistorien, nicht aber Kartendaten oder Mitgliederpasswörter. Verbraucher hatten bereits Betrugsnachrichten im Namen der Marken mit echten Bestelldetails erhalten. Der Vorsitzende von 91APP entschuldigte sich für die verspätete Warnung der Marken, das Unternehmen sagte Entschädigung zu. `incident` / `WEAPON` + `EXFIL` + `CRED` / `high` / `real_harm: true`.

summary_fr: |
  **91APP, entreprise taïwanaise qui conçoit et exploite des boutiques en ligne et des applications pour des marques de distribution, indique qu'une base de commandes de sa plateforme Commerce Cloud a fait l'objet d'un accès illégal le 3 octobre 2026 à 11 h lors d'une attaque menée avec des outils d'intrusion automatisés par IA, et que son enquête a trouvé des traces d'ARTEX dans ses systèmes.** Selon son rapport d'enquête de 18 jours publié le 22 octobre, la porte d'entrée était Appsmith, un outil interne dont 91APP n'avait pas corrigé la vulnérabilité : l'attaquant est entré dans le réseau interne, a trouvé sur le GitLab interne la clé d'une base de commandes et s'en est servi pour lire les données de commande. 91APP a été alerté pour la première fois le 4 octobre par une marque cliente de messages frauduleux ; les détails ne correspondant pas à ses propres données, il a d'abord soupçonné le prestataire ERP du client, a mis sur pied le 8 octobre une cellule de crise avec des intervenants externes, a découvert un processus non autorisé exécuté le 3 octobre sur un hôte d'intégration continue et a bloqué l'intrusion le 14 octobre à 23 h ; il a notifié le ministère des Affaires numériques le 15 octobre et publié une information importante le 16. Le 29 octobre, il a fixé le périmètre maximal à 1 329 marques et environ 4,8 millions de consommateurs — toute personne ayant commandé sur un site ou une application de marque utilisant 91APP entre le 4 avril 2025 et le 14 octobre 2026 —, avec noms, numéros de téléphone, adresses de livraison, e-mails et historiques de commande exposés, mais ni données de carte ni mots de passe de membres. Des consommateurs recevaient déjà, au nom des marques, des messages frauduleux contenant de vrais détails de commande. Le président de 91APP s'est excusé du retard à prévenir les marques et l'entreprise a promis des indemnisations. `incident` / `WEAPON` + `EXFIL` + `CRED` / `high` / `real_harm: true`.

summary_es: |
  **91APP, empresa taiwanesa que crea y gestiona tiendas en línea y aplicaciones para marcas minoristas, afirma que una base de datos de pedidos de su plataforma Commerce Cloud sufrió un acceso ilegal el 3 de octubre de 2026 a las 11:00 en un ataque con herramientas de intrusión automatizadas por IA, y que su investigación halló rastros de ARTEX en sus sistemas.** Según su informe de investigación de 18 días, publicado el 22 de octubre, la puerta de entrada fue Appsmith, una herramienta interna cuya vulnerabilidad 91APP no había parcheado: el atacante entró en la red interna, encontró en el GitLab interno la clave de una base de datos de pedidos y la usó para leer los datos. 91APP recibió el 4 de octubre el primer aviso de una marca cliente sobre mensajes fraudulentos; como los datos no coincidían con los suyos, sospechó primero del proveedor de ERP del cliente, creó el 8 de octubre un equipo de emergencia con especialistas externos, encontró un proceso no autorizado ejecutado el 3 de octubre en un servidor de integración continua y bloqueó la intrusión el 14 de octubre a las 23:00; el 15 de octubre lo notificó al Ministerio de Asuntos Digitales y el 16 publicó un aviso de información relevante. El 29 de octubre fijó el alcance máximo en 1.329 marcas y unos 4,8 millones de consumidores —cualquiera que hiciera un pedido en la web o app de una marca que usa 91APP entre el 4 de abril de 2025 y el 14 de octubre de 2026—, con nombres, teléfonos, direcciones de entrega, correos electrónicos e historiales de pedidos expuestos, pero sin datos de tarjetas ni contraseñas de miembros. Los consumidores ya venían recibiendo mensajes fraudulentos en nombre de las marcas con detalles reales de sus pedidos. El presidente de 91APP pidió disculpas por el retraso en avisar a las marcas y la empresa prometió indemnizaciones. `incident` / `WEAPON` + `EXFIL` + `CRED` / `high` / `real_harm: true`.

sources:
  - url: https://91app.com/91app-202610-security-incident/
    label: "91APP: incident explanation and compensation plan, 18-day investigation report (2026-10-22, in Chinese)"
  - url: https://91app.com/91app-202610-security-incident-compensation/
    label: "91APP: consumer personal-data compensation and notification notice, maximum scope (2026-10-29, updated 2026-11-02, in Chinese)"
  - url: https://91app.com/blog/91app-202610-security-incident/
    label: "91APP newsroom: 91APP publishes its 18-day investigation report (2026-10-22, in Chinese)"
  - url: https://www.ithome.com.tw/news/179923
    label: "iThome: 91APP breach investigation finds ARTEX attack traces (2026-10-22, in Chinese)"
  - url: https://www.bnext.com.tw/article/92753/91app-data-breach-compensation-security-measures
    label: "Business Next (Bnext): 91APP's latest investigation, 1,329 brands and 4.79 million consumers affected (2026-10-29, in Chinese)"
  - url: https://www.nownews.com/news/6891817
    label: "NOWnews: Ministry of Digital Affairs on AI-driven attacks on Taiwanese companies, citing the 91APP case (2026-11-12, in Chinese)"
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.40"
---

# Taiwan's 91APP finds ARTEX traces after attackers took an order database behind up to 1,329 brands' online shops

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square)

## Summary

**91APP, a Taiwanese company that builds and runs online shops and apps for retail brands, says an order database in its Commerce Cloud platform was illegally accessed on 3 October 2026 at 11:00 in an attack by AI automated penetration tooling, and that its investigation found traces of ARTEX in its systems.** According to its 22 October 18-day investigation report, the way in was Appsmith, an internal tool whose vulnerability 91APP had not patched: the attacker entered the internal network, found the key to one order database on the internal GitLab, and used it to read order data. 91APP first heard of scam messages from a brand customer on 4 October, initially suspected the customer's ERP vendor because the details did not match its own records, set up an emergency team on 8 October with outside responders, found an unauthorised process run on a CI host on 3 October and blocked the intrusion at 23:00 on 14 October; it reported to the Ministry of Digital Affairs on 15 October and filed a material-information notice on 16 October. On 29 October it put the maximum possible scope at 1,329 brands and about 4.8 million consumers — anyone who ordered from a brand site or app on 91APP between 4 April 2025 and 14 October 2026 — with names, phone numbers, delivery addresses, email addresses and order records exposed, but no card data or member passwords. Consumers had been receiving scam messages in brands' names that contained real order details. 91APP's chairman apologised for the delay in warning brands and the company promised compensation. Recorded `incident` / `WEAPON` + `EXFIL` + `CRED` / `high` / `real_harm: true`.

## Attack chain

```mermaid
flowchart LR
    A["AI automated pentest tooling<br/>(ARTEX traces found) hits an<br/>unpatched internal Appsmith tool"]:::entry
    B["Attacker reaches the internal network;<br/>unauthorised process runs<br/>on a CI host (3 Oct)"]:::step
    C["Order-database key found on the<br/>internal GitLab and used against<br/>a Commerce Cloud order database"]:::step
    D["Order data for up to 1,329 brands /<br/>~4.8M consumers exposed; scam messages<br/>quote real orders"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**Who 91APP is.** 91APP (listed in Taiwan as 6741) provides e-commerce technology to brands: the shop websites and apps, run on its Commerce Cloud platform. A breach there exposes the customers of every brand on that platform, which is why the scope is counted in brands as well as people.

**Timeline as 91APP tells it.** A brand customer first reported on 4 October that consumers were receiving scam messages. A first internal check found no evidence of a large leak; the personal details in the scams did not match 91APP's records (wrong names, addresses or order contents), and the reporting brands shared an ERP vendor whose data did match, so 91APP first helped investigate that ERP system. On 7 October five more brands reported in one day and brands that were not 91APP customers were receiving similar messages. On 8 October 91APP formed an emergency response team and decided to bring in outside investigators, confirming CyCraft on 9 October; logs were analysed over the holiday weekend. On the morning of 14 October the outside team arrived on site; that evening it found that a CI host had run an unauthorised process on 3 October and confirmed that one Commerce Cloud order database had been accessed. 91APP took the compromised tool offline, isolated the network, closed external database connections, disabled the misused account and rotated keys, confirming the intrusion blocked at 23:00. On 15 October it notified the Ministry of Digital Affairs under the Personal Data Protection Act and began briefing customers. Its 16 October material-information filing on the Market Observation Post System described an "automated attack" on the Commerce Cloud database, partial illegal extraction of information, a police report and an assessment of no material impact on operations; it did not yet mention AI or ARTEX.

**Root cause and the AI link.** The 22 October report, titled as an 18-day investigation, says the attack type was ARTEX: traces of ARTEX — which 91APP describes as an AI autonomous penetration-testing system that finds vulnerabilities, plans intrusion paths, executes attacks and steals data — were found in its systems; the accompanying press release says traces of ARTEX "and other tools" were found. The main breach point was an unpatched third-party internal tool, Appsmith, from which the attacker entered the internal network, found the key to an order database on the internal GitLab, and accessed it. 91APP removed Appsmith, replaced internal tokens and database credentials, rebuilt GitLab permissions, separated test and production, restricted CI-to-database network paths and preserved the compromised hosts for investigation. It says the novelty of the attack tool does not change its responsibility. It also states that in September–October several South Korean banks, about 20 Japanese companies and more than 100 US company websites were attacked by the same kind of tool; that is 91APP's characterisation, not part of its own forensic findings.

**Scope.** On 29 October 91APP published the maximum possible scope: orders placed between 4 April 2025 and 14 October 2026 on brand websites or apps using 91APP, covering 1,329 brands (including brands that have since closed) and about 4.8 million consumers; Business Next reported 4.79 million. Possibly exposed are names, phone numbers, delivery addresses, email addresses where given, and order records; credit-card data and member login passwords were not in the accessed database, and convenience-store pickups carry no delivery address. 91APP says it cannot tell which records were actually taken, so it treats the whole range as affected. Marketing Cloud, 91APP Payments and iCHEF were not affected.

**Consequences.** Business Next reports that consumers received scam messages in brands' names containing real order information. 91APP promised to compensate consumers who suffered financial loss from scams linked to the incident, opened registration for personal-data damage claims as well, and from 2 November began notifying affected consumers by email or SMS once brands authorised it. Chairman Ho Ying-chi apologised, saying the company should have warned brands when it formed its emergency team on 8 October. NOWnews reported on 12 November that the Ministry of Digital Affairs said more than ten Taiwanese companies and platforms had been attacked, with over a million records affected and nearly half of the incidents AI-related, citing 91APP among them.

**How it is graded.** `incident`: a confirmed breach acknowledged by the victim company in regulatory filings and its own reports. `WEAPON`: an AI automated penetration framework was used as the attack tool. `CRED`: the decisive step was a database key taken from the internal GitLab. `EXFIL`: order data left the company and was used in scams. `real_harm: true`. `high`, not `critical`: one breached company, though a platform for many brands and millions of consumers; no payment data or passwords, and the 4.8 million figure is a maximum, not confirmed loss. `confidence: A` from 91APP's own reports and filing. `ai_involvement: confirmed` rests on 91APP's statement that ARTEX traces were found; it does not publish how much of the intrusion the tool performed.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | 91APP: incident explanation and compensation plan, 18-day investigation report (2026-10-22, in Chinese) | <https://91app.com/91app-202610-security-incident/> |
| 2 | 91APP: consumer personal-data compensation and notification notice, maximum scope (2026-10-29, updated 2026-11-02, in Chinese) | <https://91app.com/91app-202610-security-incident-compensation/> |
| 3 | 91APP newsroom: 91APP publishes its 18-day investigation report (2026-10-22, in Chinese) | <https://91app.com/blog/91app-202610-security-incident/> |
| 4 | iThome: 91APP breach investigation finds ARTEX attack traces (2026-10-22, in Chinese) | <https://www.ithome.com.tw/news/179923> |
| 5 | Business Next (Bnext): 91APP's latest investigation, 1,329 brands and 4.79 million consumers affected (2026-10-29, in Chinese) | <https://www.bnext.com.tw/article/92753/91app-data-breach-compensation-security-measures> |
| 6 | NOWnews: Ministry of Digital Affairs on AI-driven attacks on Taiwanese companies, citing the 91APP case (2026-11-12, in Chinese) | <https://www.nownews.com/news/6891817> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-10-03` → `2026-10-14` (raw: 2026-10-03 11:00 (order database accessed, per 91APP) to 2026-10-14 23:00 (intrusion blocked); MOPS material-information filing 2026-10-16; 18-day report naming ARTEX 2026-10-22; scope published 2026-10-29, precision `day`) |
| Kind | Real incident `incident` |
| Type | [`WEAPON`](../../taxonomy/types.md#weapon) [`EXFIL`](../../taxonomy/types.md#exfil) [`CRED`](../../taxonomy/types.md#cred) |
| Severity | **High** `high` |
| Confidence | **A** — the victim's own investigation report, scope notice and stock-exchange filing; iThome, Business Next and NOWnews report from them |
| Real harm | Yes — order data for up to 1,329 brands and about 4.8 million consumers exposed and used in scam messages; no card data or passwords |
| AI involvement | Confirmed `confirmed` — 91APP states ARTEX traces were found in its systems; the share of the intrusion the tool performed is not published |
| Region | [Taiwan](../../regions/tw.md) |
| Archive ID | `2026-10-03-91app-commerce-cloud-artex-order-database-breach` |

<sub>**Why this classification:** A victim-confirmed breach in which an AI automated penetration framework (`WEAPON`) went through an unpatched internal tool, took a database key from GitLab (`CRED`) and read an order database whose contents were then used in scams (`EXFIL`), hence `real_harm: true`. `high` rather than `critical`: a single breached company, with the 4.8 million figure a maximum scope rather than confirmed loss and no payment data involved. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Offensive AI capability evolution](../../topics/offensive-ai.md)

**Related records:**

- `2026-10-06` [An open-source agentic pen-test tool (ARTEX) is tied to breaches at seven South Korean banks](2026-10-06-artex-ai-south-korea-banks.md)<br>  <sub>The South Korean ARTEX breaches 91APP itself points to</sub>
- `2026-09-01` [JPCERT/CC and GMO Cybersecurity tie Japan's run of web-service breaches to AI agents, including ARTEX](../2026-09/2026-09-01-japan-serial-breaches-ai-agents-artex.md)<br>  <sub>The Japanese wave 91APP cites, with ARTEX found on attack infrastructure</sub>
- `2026-08-12` [Taiwan agent-swarm intrusion made public](../2026-08/2026-08-12-agent-tai-wan-feng-qun.md)<br>  <sub>An earlier agent-driven intrusion in Taiwan</sub>
- `2026-11-06` [WorkOS traces a customer-data breach to a security researcher's escaped ARTEX AI agent](../2026-11/2026-11-06-workos-escaped-artex-agent-breach.md)<br>  <sub>Another company-confirmed customer-data breach tied to ARTEX</sub>

---

[← 2026-10 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-10/2026-10-03-91app-commerce-cloud-artex-order-database-breach.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
