---
id: 2026-10-22-doordash-automated-ai-tools-user-data-breach
title: "DoorDash says intruders using \"automated AI tools\" reached user contact data and some Dasher delivery records"
title_zh: "DoorDash 称入侵者借助“自动化 AI 工具”获取用户联系信息及部分骑手配送记录"
title_ja: "DoorDash、「自動化されたAIツール」を使った侵入者がユーザーの連絡先情報と一部配達員の配達記録にアクセスしたと発表"
title_ko: "DoorDash \"'자동화된 AI 도구' 쓴 침입자가 사용자 연락처와 일부 배달원 배달 기록에 접근\""
title_de: "DoorDash: Eindringlinge mit „automatisierten KI-Werkzeugen“ griffen auf Kontaktdaten von Nutzern und einige Lieferdaten von Dashern zu"
title_fr: "DoorDash indique que des intrus munis d'« outils d'IA automatisés » ont accédé aux coordonnées d'utilisateurs et à des données de livraison de certains Dashers"
title_es: "DoorDash afirma que intrusos con \"herramientas de IA automatizadas\" accedieron a datos de contacto de usuarios y a registros de entregas de algunos Dashers"
date: 2026-10-22
date_end: 2026-11-25
date_raw: "2026-10-22→11-25 (activity window in DoorDash's breach notification as reported by BleepingComputer, 'probed … for vulnerabilities', and SecurityWeek, 'had access'); DoorDash's FAQ says only that it discovered the activity in November; disclosed 2026-12-03"
date_precision: day

kind: incident
type: [WEAPON, EXFIL]
severity: high
confidence: A
real_harm: true
ai_involvement: unverified

region: [US]

summary: |
  **On 3 December 2026 DoorDash, the US food-delivery platform, disclosed that "in November, we discovered that unauthorized actors used AI tools to gain access to information about our users", adding that "our investigation indicates unauthorized actors used automated AI tools to gain access".** The vast majority of the data was contact information: names, email addresses, phone numbers and delivery addresses or drop-off locations. For a relatively small subset of Dashers (its couriers), the number of deliveries made or assigned, the date of their first delivery and certain referral bonus amounts may also have been accessed. DoorDash says no full bank account information, payment card information or passwords were accessed, nor Dashers' government ID or driver's licence numbers. It shut down the access, patched the affected systems, contacted law enforcement and engaged an independent cybersecurity firm; it has not said how many people were affected, has no evidence of the actors' identity or motive, and has no evidence the data has been used to cause harm. BleepingComputer, citing a DoorDash breach notification, says the actors probed DoorDash's systems for vulnerabilities between 22 October and 25 November; SecurityWeek describes the same window as the period of access. On 7 December Have I Been Pwned (HIBP) added 273.9 million unique email addresses said to come from the breach, about 56% of them already in its database according to BleepingComputer; a new extortion group calling itself "The Cabal" had claimed the attack on 4 December, posting a sample of 6.9 million rows and claiming more than 300 million, and HIBP's operator Troy Hunt said two relatives whose addresses are in the data had received no notice from DoorDash. A Cabal representative told the malware-research group vx-underground that it used the AI attack framework ARTEX and stolen AI tokens; that is the attackers' claim. DoorDash has named no tool and published no technical detail, so AI involvement is recorded as `unverified`.

summary_zh: |
  **2026 年 12 月 3 日，美国外卖平台 DoorDash 披露，“我们在 11 月发现，未经授权的行为者使用 AI 工具获取了我们用户的信息”，并称“我们的调查表明，未经授权的行为者使用自动化 AI 工具获得了访问权限”。** 受影响的数据绝大多数是联系信息：姓名、电子邮件地址、电话号码以及配送地址或送达地点。对相对少量的 Dasher（其配送员），已完成或被指派的配送次数、首次配送日期以及某些推荐奖励金额也可能被访问。DoorDash 表示，完整的银行账户信息、支付卡信息和密码均未被访问，Dasher 的政府身份证件号码和驾照号码也未被访问。它切断了访问，修补了受影响的系统，联系了执法部门，并聘请了一家独立网络安全公司；它没有说明受影响人数，没有证据显示行为者的身份或动机，也没有证据显示这些数据已被用来造成伤害。BleepingComputer 援引 DoorDash 的数据泄露通知称，行为者在 10 月 22 日至 11 月 25 日之间探测 DoorDash 系统的漏洞；SecurityWeek 则把同一时段描述为攻击者拥有访问权限的时期。12 月 7 日，Have I Been Pwned（HIBP）收录了据称来自此次泄露的 2.739 亿个唯一电子邮件地址，据 BleepingComputer，其中约 56% 已在其数据库中；一个自称“The Cabal”的新勒索团伙已于 12 月 4 日认领此次攻击，公布了 690 万行样本，并声称掌握逾 3 亿行数据；HIBP 运营者 Troy Hunt 说，他两位地址在数据中的家人并未收到 DoorDash 的通知。The Cabal 的一名代表对恶意软件研究团体 vx-underground 说，该团伙用了 AI 攻击框架 ARTEX 和窃得的 AI token；这是攻击者自己的说法。DoorDash 没有点名任何工具，也没有公布技术细节，因此 AI 参与记为 `unverified`。

summary_ja: |
  **2026年12月3日、米国のフードデリバリー大手DoorDashは「11月に、権限のない者がAIツールを使ってユーザーに関する情報にアクセスしたことを発見した」と公表し、「調査によれば、権限のない者は自動化されたAIツールを使ってアクセスした」と述べた。** 影響を受けたデータの大半は連絡先情報で、氏名、メールアドレス、電話番号、配達先住所または受け渡し場所だった。比較的少数のDasher（配達員）については、配達の完了数または割り当て数、初回配達日、特定の紹介ボーナス額にもアクセスされた可能性がある。DoorDashによると、銀行口座の完全な情報、支払いカード情報、パスワードはアクセスされておらず、Dasherの政府発行IDや運転免許証の番号もアクセスされていない。同社はアクセスを遮断し、影響を受けたシステムを修正し、法執行機関に連絡し、独立したサイバーセキュリティ企業を起用した。影響を受けた人数は明らかにしておらず、行為者の身元や動機を示す証拠も、データが被害に使われた証拠もないという。BleepingComputerはDoorDashの侵害通知を引用し、行為者が10月22日から11月25日にかけてDoorDashのシステムの脆弱性を探っていたと報じ、SecurityWeekは同じ期間をアクセスが続いた期間として伝えている。12月7日、Have I Been Pwned（HIBP）は今回の侵害に由来するとされる2億7,390万件の固有メールアドレスを登録した。BleepingComputerによると約56%は既に同サービスのデータベースにあった。「The Cabal」を名乗る新たな恐喝グループは12月4日に犯行を主張し、690万行のサンプルを公開して3億行超を保有すると称した。HIBP運営者のTroy Hunt氏は、データにアドレスが含まれていた家族2人がDoorDashから通知を受け取っていないと述べた。The Cabalの代表者はマルウェア研究グループvx-undergroundに対し、AI攻撃フレームワークARTEXと盗んだAIトークンを使ったと語ったが、これは攻撃者側の主張である。DoorDashはツール名も技術的詳細も公表していないため、AIの関与は`unverified`とする。

summary_ko: |
  **2026년 12월 3일 미국 음식 배달 플랫폼 DoorDash는 "11월에 무단 행위자가 AI 도구를 사용해 우리 사용자에 관한 정보에 접근한 것을 발견했다"고 공개하며 "조사 결과 무단 행위자가 자동화된 AI 도구를 사용해 접근 권한을 얻은 것으로 보인다"고 밝혔다.** 영향받은 데이터의 대부분은 이름, 이메일 주소, 전화번호, 배달 주소 또는 전달 장소 같은 연락처 정보였다. 비교적 소수의 Dasher(배달원)의 경우 완료했거나 배정된 배달 건수, 첫 배달 날짜, 일부 추천 보너스 금액도 접근됐을 수 있다. DoorDash는 전체 은행 계좌 정보, 결제 카드 정보, 비밀번호는 접근되지 않았고 Dasher의 정부 발급 신분증 번호와 운전면허 번호도 접근되지 않았다고 밝혔다. 회사는 접근을 차단하고 영향받은 시스템을 패치했으며, 법 집행 기관에 연락하고 독립 사이버보안 업체를 선임했다. 영향받은 인원은 공개하지 않았고, 행위자의 신원이나 동기를 보여주는 증거도, 데이터가 피해에 쓰였다는 증거도 없다고 한다. BleepingComputer는 DoorDash의 침해 통지를 인용해 행위자가 10월 22일부터 11월 25일까지 DoorDash 시스템의 취약점을 탐색했다고 보도했고, SecurityWeek는 같은 기간을 접근이 이뤄진 기간으로 전했다. 12월 7일 Have I Been Pwned(HIBP)는 이번 침해에서 나온 것으로 알려진 고유 이메일 주소 2억 7,390만 개를 등록했으며, BleepingComputer에 따르면 그중 약 56%는 이미 HIBP 데이터베이스에 있었다. 'The Cabal'이라는 이름의 신생 갈취 조직은 12월 4일 공격을 자처하며 690만 행의 샘플을 공개하고 3억 행 이상을 확보했다고 주장했다. HIBP 운영자 Troy Hunt는 데이터에 주소가 포함된 가족 두 명이 DoorDash로부터 통지를 받지 못했다고 밝혔다. The Cabal의 한 대표는 악성코드 연구 그룹 vx-underground에 AI 공격 프레임워크 ARTEX와 훔친 AI 토큰을 썼다고 말했으나, 이는 공격자 측 주장이다. DoorDash가 도구 이름도 기술적 세부 사항도 공개하지 않았으므로 AI 관여는 `unverified`로 기록한다.

summary_de: |
  **Am 3. Dezember 2026 gab der US-Essenslieferdienst DoorDash bekannt: „Im November haben wir festgestellt, dass Unbefugte KI-Werkzeuge nutzten, um sich Zugang zu Informationen über unsere Nutzer zu verschaffen“; die Untersuchung deute darauf hin, dass die Unbefugten „automatisierte KI-Werkzeuge“ nutzten, um sich Zugang zu verschaffen.** Bei der großen Mehrheit der Daten handelte es sich um Kontaktdaten: Namen, E-Mail-Adressen, Telefonnummern und Lieferadressen oder Übergabeorte. Bei einem relativ kleinen Teil der Dasher (der Kuriere) könnten zudem die Zahl der ausgeführten oder zugewiesenen Lieferungen, das Datum der ersten Lieferung und bestimmte Empfehlungsprämien eingesehen worden sein. Laut DoorDash wurde weder auf vollständige Bankkontodaten noch auf Zahlungskarteninformationen oder Passwörter zugegriffen, auch nicht auf Ausweis- oder Führerscheinnummern von Dashern. Das Unternehmen kappte den Zugang, schloss die Lücke in den betroffenen Systemen, wandte sich an die Strafverfolgung und beauftragte eine unabhängige Cybersicherheitsfirma; wie viele Menschen betroffen sind, sagt es nicht, und es hat weder Hinweise auf Identität oder Motiv der Täter noch darauf, dass die Daten zum Schaden Betroffener verwendet wurden. BleepingComputer zufolge, das sich auf eine Benachrichtigung von DoorDash stützt, suchten die Täter zwischen dem 22. Oktober und dem 25. November nach Schwachstellen in DoorDashs Systemen; SecurityWeek beschreibt denselben Zeitraum als Zeitraum des Zugriffs. Am 7. Dezember nahm Have I Been Pwned (HIBP) 273,9 Millionen eindeutige E-Mail-Adressen auf, die aus dem Vorfall stammen sollen; laut BleepingComputer waren rund 56 % davon bereits in seiner Datenbank. Eine neue Erpressergruppe namens „The Cabal“ hatte den Angriff am 4. Dezember für sich reklamiert, eine Stichprobe von 6,9 Millionen Zeilen veröffentlicht und behauptet, mehr als 300 Millionen zu besitzen; HIBP-Betreiber Troy Hunt sagte, zwei Angehörige, deren Adressen in den Daten stehen, hätten keine Benachrichtigung von DoorDash erhalten. Ein Vertreter von The Cabal sagte der Malware-Forschungsgruppe vx-underground, die Gruppe habe das KI-Angriffsframework ARTEX und gestohlene KI-Token verwendet; das ist die Behauptung der Angreifer. DoorDash nennt kein Werkzeug und veröffentlicht keine technischen Details, daher ist die KI-Beteiligung als `unverified` erfasst.

summary_fr: |
  **Le 3 décembre 2026, la plateforme américaine de livraison de repas DoorDash a révélé qu'« en novembre, nous avons découvert que des acteurs non autorisés avaient utilisé des outils d'IA pour accéder à des informations sur nos utilisateurs », ajoutant que « notre enquête indique que des acteurs non autorisés ont utilisé des outils d'IA automatisés pour obtenir l'accès ».** L'immense majorité des données étaient des coordonnées : noms, adresses électroniques, numéros de téléphone et adresses de livraison ou lieux de dépôt. Pour une part relativement faible des Dashers (ses livreurs), le nombre de livraisons effectuées ou attribuées, la date de leur première livraison et certains montants de primes de parrainage ont aussi pu être consultés. DoorDash affirme qu'aucune information bancaire complète, aucune donnée de carte de paiement ni aucun mot de passe n'a été consulté, pas plus que les numéros de pièce d'identité ou de permis de conduire des Dashers. L'entreprise a coupé l'accès, corrigé les systèmes touchés, contacté les forces de l'ordre et fait appel à une société de cybersécurité indépendante ; elle n'a pas dit combien de personnes sont concernées, n'a aucune preuve de l'identité ou du mobile des acteurs, ni aucune preuve que les données aient servi à nuire. Selon BleepingComputer, qui cite une notification de DoorDash, les acteurs ont sondé ses systèmes à la recherche de vulnérabilités entre le 22 octobre et le 25 novembre ; SecurityWeek présente la même période comme celle de l'accès. Le 7 décembre, Have I Been Pwned (HIBP) a ajouté 273,9 millions d'adresses électroniques uniques présentées comme issues de la fuite, dont environ 56 % figuraient déjà dans sa base selon BleepingComputer ; un nouveau groupe d'extorsion se faisant appeler « The Cabal » avait revendiqué l'attaque le 4 décembre, publiant un échantillon de 6,9 millions de lignes et affirmant en détenir plus de 300 millions, et l'opérateur de HIBP, Troy Hunt, a indiqué que deux de ses proches dont les adresses figurent dans les données n'avaient reçu aucune notification de DoorDash. Un représentant de The Cabal a dit au groupe de recherche sur les malwares vx-underground avoir utilisé le framework d'attaque par IA ARTEX et des jetons d'IA volés ; c'est l'affirmation des attaquants. DoorDash ne nomme aucun outil et ne publie aucun détail technique, d'où l'implication de l'IA notée `unverified`.

summary_es: |
  **El 3 de diciembre de 2026, la plataforma estadounidense de reparto de comida DoorDash reveló que "en noviembre descubrimos que actores no autorizados usaron herramientas de IA para acceder a información sobre nuestros usuarios", y añadió que "nuestra investigación indica que actores no autorizados usaron herramientas de IA automatizadas para obtener acceso".** La gran mayoría de los datos eran de contacto: nombres, direcciones de correo electrónico, números de teléfono y direcciones de entrega o puntos de entrega. En el caso de un subconjunto relativamente pequeño de Dashers (sus repartidores), también pudieron consultarse el número de entregas realizadas o asignadas, la fecha de su primera entrega y ciertos importes de bonificaciones por recomendación. DoorDash afirma que no se accedió a información bancaria completa, datos de tarjetas de pago ni contraseñas, ni a números de documentos de identidad o permisos de conducir de los Dashers. La empresa cortó el acceso, parcheó los sistemas afectados, contactó con las fuerzas del orden y contrató a una empresa de ciberseguridad independiente; no ha dicho cuántas personas están afectadas, no tiene pruebas de la identidad ni del motivo de los autores y no tiene pruebas de que los datos se hayan usado para causar daño. BleepingComputer, citando una notificación de DoorDash, dice que los autores sondearon sus sistemas en busca de vulnerabilidades entre el 22 de octubre y el 25 de noviembre; SecurityWeek describe ese mismo periodo como el del acceso. El 7 de diciembre, Have I Been Pwned (HIBP) incorporó 273,9 millones de direcciones de correo únicas que procederían de la brecha, de las que alrededor del 56 % ya estaban en su base según BleepingComputer; un nuevo grupo de extorsión que se hace llamar "The Cabal" había reivindicado el ataque el 4 de diciembre, publicando una muestra de 6,9 millones de filas y afirmando tener más de 300 millones, y el responsable de HIBP, Troy Hunt, dijo que dos familiares cuyas direcciones figuran en los datos no recibieron ninguna notificación de DoorDash. Un representante de The Cabal dijo al grupo de investigación de malware vx-underground que usaron el framework de ataque con IA ARTEX y tokens de IA robados; es la afirmación de los atacantes. DoorDash no nombra ninguna herramienta ni publica detalles técnicos, por lo que la implicación de la IA se registra como `unverified`.

sources:
  - url: https://help.doordash.com/en-us/dashers/article/dx-november-2026-security-incident
    label: "DoorDash Help Center: What to know about a recent DoorDash security incident (read via Wayback Machine capture of 2026-12-06)"
  - url: https://www.bleepingcomputer.com/news/security/doordash-discloses-data-breach-caused-by-ai-powered-cyberattack
    label: BleepingComputer (2026-12-03, cites DoorDash's breach notification)
  - url: https://www.securityweek.com/doordash-user-information-compromised-in-ai-assisted-attack/
    label: SecurityWeek (2026-12-04)
  - url: https://therecord.media/doordash-data-breach-used-ai-tools
    label: The Record (2026-12-04)
  - url: https://www.theregister.com/cyber-crime/2026/12/04/ai-wielding-crooks-help-themselves-to-doordash-user-data/5314694
    label: The Register (2026-12-04)
  - url: https://www.infosecurity-magazine.com/news/doordash-ai-attack-data-breached/
    label: Infosecurity Magazine (2026-12-04)
  - url: https://haveibeenpwned.com/Breach/DoorDash2026
    label: "Have I Been Pwned: DoorDash (2026) breach entry (added 2026-12-07)"
  - url: https://www.bleepingcomputer.com/news/security/doordash-hack-allegedly-exposed-274-million-email-addresses/
    label: "BleepingComputer: DoorDash hack allegedly exposed 274 million email addresses (2026-12-07)"
  - url: https://www.theregister.com/security/2026/12/07/doordash-data-haul-tops-273m-email-addresses/5314992
    label: The Register (2026-12-07)
  - url: https://techcrunch.com/2026/12/07/doordash-data-breach-leaks-over-273m-users-addresses/
    label: TechCrunch (2026-12-07)
  - url: https://www.securityweek.com/274-million-emails-potentially-impacted-by-doordash-data-breach/
    label: "SecurityWeek: 274 million emails potentially impacted by DoorDash data breach (2026-12-08)"
  - url: https://securityaffairs.com/204968/data-breach/doordash-data-breach-exposes-information-on-over-273-million-customers.html
    label: Security Affairs (2026-12-08)
  - url: https://t.me/s/vxunderground/9658
    label: "vx-underground on Telegram: The Cabal's ARTEX statement (2026-12-07)"
  - url: https://www.kelacyber.com/blog/the-cabal-teenage-hackers-ai/
    label: "KELA: profile of The Cabal (2026-12-22)"
  - url: https://insider-gaming.com/fnatic-cyberattack-data-stolen-users/
    label: "Insider Gaming: Fnatic's statement on its breach (2026-12, read via Wayback Machine capture of 2026-12-17)"
  - url: https://haveibeenpwned.com/Breach/Fnatic
    label: "Have I Been Pwned: Fnatic breach entry (added 2026-12-12)"
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.41"
---

# DoorDash says intruders using "automated AI tools" reached user contact data and some Dasher delivery records

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

> [!WARNING]
> **AI involvement is not confirmed.** DoorDash says its "investigation indicates unauthorized actors used automated AI tools to gain access", but it names no tool, does not say how much of the attack was automated and publishes no technical detail of the vulnerability. Hence `ai_involvement: unverified`. The 22 October to 25 November window comes from a DoorDash notification as reported by BleepingComputer (probing for vulnerabilities) and SecurityWeek (access); DoorDash's public FAQ gives no dates beyond "in November". The only tool named so far comes from the attackers: a Cabal representative told vx-underground that the group used ARTEX and stolen AI tokens. DoorDash has not confirmed that, and no technical evidence of it has been published.

## Summary

**On 3 December 2026 DoorDash, the US food-delivery platform, disclosed that "in November, we discovered that unauthorized actors used AI tools to gain access to information about our users", adding that "our investigation indicates unauthorized actors used automated AI tools to gain access".** The vast majority of the data was contact information: names, email addresses, phone numbers and delivery addresses or drop-off locations. For a relatively small subset of Dashers (its couriers), the number of deliveries made or assigned, the date of their first delivery and certain referral bonus amounts may also have been accessed. DoorDash says no full bank account information, payment card information or passwords were accessed, nor Dashers' government ID or driver's licence numbers. It shut down the access, patched the affected systems, contacted law enforcement and engaged an independent cybersecurity firm; it has not said how many people were affected, has no evidence of the actors' identity or motive, and has no evidence the data has been used to cause harm. BleepingComputer, citing a DoorDash breach notification, says the actors probed DoorDash's systems for vulnerabilities between 22 October and 25 November; SecurityWeek describes the same window as the period of access. On 7 December Have I Been Pwned (HIBP) added 273.9 million unique email addresses said to come from the breach, about 56% of them already in its database according to BleepingComputer; a new extortion group calling itself "The Cabal" had claimed the attack on 4 December, posting a sample of 6.9 million rows and claiming more than 300 million, and HIBP's operator Troy Hunt said two relatives whose addresses are in the data had received no notice from DoorDash. A Cabal representative told the malware-research group vx-underground that it used the AI attack framework ARTEX and stolen AI tokens; that is the attackers' claim. DoorDash has named no tool and published no technical detail, so AI involvement is recorded as `unverified`.

## Attack chain

```mermaid
flowchart LR
    A["Actors DoorDash says used<br/>'automated AI tools'"]:::entry
    B["Systems probed for vulnerabilities<br/>22 Oct - 25 Nov (per notification);<br/>a vulnerability gave access"]:::step
    C["User contact data accessed; for some Dashers,<br/>delivery counts, first-delivery date,<br/>referral bonus amounts"]:::step
    D["Access shut down and systems patched;<br/>users notified; no cards, passwords or<br/>full bank details; count undisclosed"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**What DoorDash said.** Its help-centre article "What to know about a recent DoorDash security incident" says: "In November, we discovered that unauthorized actors used AI tools to gain access to information about our users. We shut down the unauthorized access, launched an investigation, and quickly patched the affected systems." Under "How did the incident happen?" it says: "Our investigation indicates unauthorized actors used automated AI tools to gain access." The data "varied, but the vast majority was contact information such as names, email addresses, phone numbers, and delivery addresses or drop-off locations. For a relatively small subset of Dashers, the number of deliveries made or assigned, date of first delivery, and information regarding certain referral bonus amounts may have been accessed." It says no full bank account information, payment card information or passwords were accessed, and for Dashers no government-issued identification numbers or driver's licence information. Infosecurity Magazine and The Register date the disclosure to 3 December.

**Response.** DoorDash says it "closed the vulnerability", contacted law enforcement, engaged an independent cybersecurity firm and is "strengthening our defenses against AI-driven attacks": "We were already using AI to find and fix vulnerabilities, and we're expanding that work." It says it has directly notified affected users as required and set up a dedicated call centre, that passwords need not be changed, and that it has "no evidence to indicate the identity or motive of the unauthorized actors". It warns that scammers may use names, phone numbers or addresses to make phishing look real.

**Timeline and scope.** BleepingComputer, which says it saw a DoorDash breach notification and updated its article to clarify the timeline, reports that the actors probed DoorDash's systems for vulnerabilities between 22 October and 25 November 2026 and that DoorDash has not said when they first gained access or how long they kept it. SecurityWeek describes the same window as the period in which attackers had access, and reports that affected users are in the US, Australia, Canada and New Zealand and that Deliveroo and Wolt were not affected; the other sources do not state the countries. None of the sources gives a count of affected people.

**What is not known.** DoorDash has not identified the AI tools, said how much of the attack was automated, or described the vulnerability; The Register notes it has not said whether AI was used to find a previously unknown flaw or to automate a known attack. The Record reports that, as of 4 December, no group had claimed responsibility (The Cabal's claim came the same day; see the update below). Apart from The Cabal's own statements (see the updates below), no source links the incident to a named framework or actor.

**Update (7 December 2026) — Have I Been Pwned's count and The Cabal's claim.** On 4 December a new extortion group calling itself "The Cabal" added DoorDash to its Tor-based leak site, published a sample of about 6.9 million rows (names, email addresses, MD5 hashes of the email addresses and phone numbers, per SecurityWeek) and claimed a corpus of more than 300 million records (BleepingComputer, SecurityWeek; BleepingComputer calls it a new ransomware group). On 7 December Have I Been Pwned (HIBP) added the breach: its entry says a collection of 274 million unique email addresses allegedly from the breach was provided to it, counts 273.9 million affected addresses, lists email addresses, names, phone numbers and physical addresses, and dates the breach to October 2026. SecurityWeek reports that HIBP received a 281-million-row file that also held internal DoorDash customer IDs. BleepingComputer reports that HIBP's analysis found the data was not recycled from older leaks and that about 56% of the addresses were already in HIBP, leaving roughly 120.5 million newly exposed; The Register notes that the figure counts unique email addresses, "not necessarily individual victims". BleepingComputer puts DoorDash's customer base at 56 million (SecurityWeek: 56 million monthly active users). DoorDash still has not said how many people were affected: it "refrained from validating the hackers' claims" when SecurityWeek asked, and did not answer BleepingComputer, The Register or TechCrunch, which asked whether it disputes HIBP's figure. On notification, HIBP's operator Troy Hunt said his wife and son were in the data but neither received a notice (The Register, SecurityWeek), other customers said they learned of their exposure only through HIBP (The Register), and BleepingComputer found no reports of users receiving the notice, writing that DoorDash's statement that it notified affected users "appears to be true only for partners". None of these reports says anything about how AI tools were used, so `ai_involvement` stays `unverified`; the count enlarges the scale but not the kind of data (contact details of one company's users, without passwords or payment data), so the severity stays `high`.

**Update (22 December 2026): the group's ARTEX claim and its other claimed victims.** On 7 December vx-underground posted that it had asked the group whether the attack was really AI-powered and was told: "lol ya used artex and stolen ai tokens". ARTEX is an open-source framework in which AI agents run the stages of an intrusion. In the same exchange the group accused DoorDash of "lying", adding "we had access 3 days ago"; vx-underground says it was shown proof but published none. KELA repeated the ARTEX statement in a profile of The Cabal on 22 December, attributing it to the group. DoorDash has confirmed neither point, so `ai_involvement` stays `unverified`. KELA counts five claimed victims: DoorDash, [Bell Canada](../2026-11/2026-11-17-bell-canada-agentic-threat-actor.md), Komatsu, Nestlé and the esports organisation Fnatic. It assesses that two operators it identified are teenagers; this record gives no identifying details. Fnatic confirmed "a sophisticated, AI-assisted cyber attack" that exposed usernames, email addresses and hashed passwords, without explaining the AI part; Have I Been Pwned counts 269,727 unique email addresses, while Insider Gaming reports more than 305,000 users.

**How it is graded.** `incident`: DoorDash itself confirms unauthorized access to user data in its production systems. `WEAPON`: DoorDash attributes the access to actors using automated AI tools. `EXFIL`: personal data of users and Dashers was accessed by outside actors. `real_harm: true`: personal contact data and some Dasher records were exposed and users were notified. `high`, not `critical`: contact data only, no payment data, passwords or identity numbers, and no evidence of misuse, but on a large consumer platform with an undisclosed number of people affected. Confidence `A` for DoorDash's own statement, corroborated by BleepingComputer, SecurityWeek, The Record, The Register and Infosecurity Magazine. `ai_involvement: unverified`, see the warning above.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | DoorDash Help Center: What to know about a recent DoorDash security incident (read via Wayback Machine capture of 2026-12-06) | <https://help.doordash.com/en-us/dashers/article/dx-november-2026-security-incident> |
| 2 | BleepingComputer (2026-12-03, cites DoorDash's breach notification) | <https://www.bleepingcomputer.com/news/security/doordash-discloses-data-breach-caused-by-ai-powered-cyberattack> |
| 3 | SecurityWeek (2026-12-04) | <https://www.securityweek.com/doordash-user-information-compromised-in-ai-assisted-attack/> |
| 4 | The Record (2026-12-04) | <https://therecord.media/doordash-data-breach-used-ai-tools> |
| 5 | The Register (2026-12-04) | <https://www.theregister.com/cyber-crime/2026/12/04/ai-wielding-crooks-help-themselves-to-doordash-user-data/5314694> |
| 6 | Infosecurity Magazine (2026-12-04) | <https://www.infosecurity-magazine.com/news/doordash-ai-attack-data-breached/> |
| 7 | Have I Been Pwned: DoorDash (2026) breach entry (added 2026-12-07) | <https://haveibeenpwned.com/Breach/DoorDash2026> |
| 8 | BleepingComputer: DoorDash hack allegedly exposed 274 million email addresses (2026-12-07) | <https://www.bleepingcomputer.com/news/security/doordash-hack-allegedly-exposed-274-million-email-addresses/> |
| 9 | The Register (2026-12-07) | <https://www.theregister.com/security/2026/12/07/doordash-data-haul-tops-273m-email-addresses/5314992> |
| 10 | TechCrunch (2026-12-07) | <https://techcrunch.com/2026/12/07/doordash-data-breach-leaks-over-273m-users-addresses/> |
| 11 | SecurityWeek: 274 million emails potentially impacted by DoorDash data breach (2026-12-08) | <https://www.securityweek.com/274-million-emails-potentially-impacted-by-doordash-data-breach/> |
| 12 | Security Affairs (2026-12-08) | <https://securityaffairs.com/204968/data-breach/doordash-data-breach-exposes-information-on-over-273-million-customers.html> |
| 13 | vx-underground on Telegram: The Cabal's ARTEX statement (2026-12-07) | <https://t.me/s/vxunderground/9658> |
| 14 | KELA: profile of The Cabal (2026-12-22) | <https://www.kelacyber.com/blog/the-cabal-teenage-hackers-ai/> |
| 15 | Insider Gaming: Fnatic's statement on its breach (2026-12, read via Wayback Machine capture of 2026-12-17) | <https://insider-gaming.com/fnatic-cyberattack-data-stolen-users/> |
| 16 | Have I Been Pwned: Fnatic breach entry (added 2026-12-12) | <https://haveibeenpwned.com/Breach/Fnatic> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-10-22` → `2026-11-25` (raw: activity window per DoorDash's notification as reported by BleepingComputer and SecurityWeek; discovered in November per DoorDash's FAQ; disclosed 2026-12-03, precision `day`) |
| Kind | Real incident `incident` |
| Type | [`WEAPON`](../../taxonomy/types.md#weapon) [`EXFIL`](../../taxonomy/types.md#exfil) |
| Severity | **High** `high` |
| Confidence | **A** — DoorDash's own incident FAQ; BleepingComputer, SecurityWeek, The Record, The Register and Infosecurity Magazine report from it and from DoorDash statements; Have I Been Pwned's entry and BleepingComputer, The Register, TechCrunch, SecurityWeek and Security Affairs cover the data set and The Cabal's claim |
| Real harm | Yes — names, email addresses, phone numbers and delivery addresses of users, and delivery and referral records of some Dashers, accessed; DoorDash has given no count, and Have I Been Pwned counts 273.9 million unique email addresses in data said to come from the breach |
| AI involvement | Unverified `unverified` — DoorDash's investigation "indicates" automated AI tools were used; no tool or technical evidence published. The Cabal says it used ARTEX, which DoorDash has not confirmed |
| Region | [United States](../../regions/us.md) |
| Archive ID | `2026-10-22-doordash-automated-ai-tools-user-data-breach` |

<sub>**Why this classification:** A first-party-confirmed breach of user data that the company attributes to actors using automated AI tools (`WEAPON` + `EXFIL`), hence `incident` and `real_harm: true`. `high`, not `critical`: contact data and limited Dasher records only, no payment data, passwords or identity numbers, and no evidence of misuse. `ai_involvement: unverified` because the AI attribution is the company's own unexplained finding, and the only named tool, ARTEX, is the attackers' unproven claim. Region `US`: SecurityWeek alone says users in Australia, Canada and New Zealand were also affected. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Offensive AI capability evolution](../../topics/offensive-ai.md)

**Related records:**

- `2026-11-17` [Bell Canada says an "agentic threat actor" broke into its systems and took enterprise customer data; residential customers' contact and account details may also have been exposed](../2026-11/2026-11-17-bell-canada-agentic-threat-actor.md)<br>  <sub>Claimed by the same group, The Cabal</sub>
- `2026-11-27` [College Board says attackers using "sophisticated AI tools" reached its account-creation and CSS Profile systems, exposing basic account data](../2026-11/2026-11-27-college-board-ai-tools-account-breach.md)<br>  <sub>Another US organization attributing a user-data breach to AI tools without naming one</sub>
- `2026-11-23` [Interac says an intruder using "AI-assisted methods" reached reporting tools; a confidential letter calls the exposed data "personal or sensitive"](../2026-11/2026-11-23-interac-ai-assisted-reporting-tools-breach.md)<br>  <sub>A breach attributed to AI-assisted methods disclosed the same week</sub>
- `2026-11-24` [American Bar Association website offline for more than a week amid what it calls "a high volume of AI-powered malicious activity"](../2026-11/2026-11-24-american-bar-association-ai-powered-website-outage.md)<br>  <sub>Another US organization disrupted by activity it describes as AI-powered</sub>

---

[← 2026-10 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-10/2026-10-22-doordash-automated-ai-tools-user-data-breach.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
