---
id: 2026-11-27-hong-kong-police-agentic-ai-api-key-breaches
title: "Hong Kong police report 30 cyber incidents in under two months, mostly at retailers, and say attackers use automated tools and agentic AI to scan for flaws such as hard-coded API keys; one retail chain lost about a million customers' records"
title_zh: "香港警方称不足两个月处理 30 宗网络安全事故、以零售业为主，指黑客利用自动化工具和代理式 AI 扫描硬编码 API 密钥等漏洞；一间连锁零售店约百万客户资料外泄"
title_ja: "香港警察、2か月足らずで小売業中心に30件のサイバー事案を処理と発表　攻撃者は自動化ツールとエージェント型AIでハードコードされたAPIキーなどの欠陥を探索と指摘、ある小売チェーンでは約100万人分の顧客データが流出"
title_ko: "홍콩 경찰, 두 달이 채 안 돼 소매업 중심 사이버 사고 30건 처리… 공격자가 자동화 도구와 에이전트형 AI로 하드코딩된 API 키 등 취약점을 스캔한다고 밝혀, 한 소매 체인에서 고객 약 100만 명 정보 유출"
title_de: "Hongkongs Polizei meldet 30 Cybervorfälle in weniger als zwei Monaten, vor allem im Einzelhandel, und sagt, Angreifer suchten mit automatisierten Werkzeugen und agentischer KI nach Schwachstellen wie fest einprogrammierten API-Schlüsseln; eine Einzelhandelskette verlor Daten von rund einer Million Kunden"
title_fr: "La police de Hong Kong recense 30 incidents cyber en moins de deux mois, surtout dans le commerce de détail, et affirme que des attaquants utilisent des outils automatisés et de l'IA agentique pour chercher des failles comme des clés d'API codées en dur ; une chaîne de magasins a perdu les données d'environ un million de clients"
title_es: "La policía de Hong Kong informa de 30 incidentes cibernéticos en menos de dos meses, sobre todo en el comercio minorista, y dice que los atacantes usan herramientas automatizadas e IA agéntica para buscar fallos como claves de API incrustadas en el código; una cadena minorista perdió los datos de cerca de un millón de clientes"
date: 2026-11-27
date_raw: "2026-11-27 (joint press conference of the Hong Kong Police Force, the Privacy Commissioner's office and HKCERT; the 30 cases were handled 2026-10-01 to 2026-11-24; privacy-office figures to 2026-11-25)"
date_precision: day

kind: incident
type: [WEAPON, EXFIL]
severity: high
confidence: B
real_harm: true
ai_involvement: unverified

region: [HK]

summary: |
  **At a joint press conference on 27 November 2026, the Hong Kong Police Force said it had handled 30 cybersecurity cases between 1 October and 24 November, mostly involving retailers, and that attackers were using automated tools and AI to scan for system flaws.** Of the 30 cases, 14 involved ransomware, after unpatched systems, exposed remote logins or leaked credentials were exploited; the other 16 were intrusions, 11 of them through flaws in application programming interfaces (APIs), and HK01 reports 5 involved phishing and similar methods. A superintendent of the Cyber Security and Technology Crime Bureau said many companies hard-code API keys into app and website source code that anyone, hackers included, can read and scan, and that attackers then scan many websites at scale "through automated artificial intelligence", using scanning programs freely available on platforms such as GitHub. Unwire, citing Wen Wei Po, reports that the police named agentic AI able to carry out tasks on its own, and that a retail chain's website and app were recently breached and more than one million records taken in a short time; HK01 reports the largest case exposed the personal data of about one million customers. Neither the chain nor any tool is named. The Privacy Commissioner's office said it had received 330 data-breach notifications by 25 November, up from 223 a year earlier, 156 of them involving hacking. The next day the Digital Policy Office ordered security reviews of government systems, citing a rising trend of AI-driven attacks. No technical evidence of AI use has been published, so AI involvement is recorded as `unverified`.

summary_zh: |
  **2026 年 11 月 27 日，香港警务处在联合记者会上表示，10 月 1 日至 11 月 24 日期间共处理 30 宗网络安全个案，主要涉及零售业，并指黑客利用自动化工具和人工智能扫描系统漏洞。** 30 宗个案中，14 宗涉及勒索软件，起因是系统未及时更新、远程登录被利用或登录凭证泄露；其余 16 宗为入侵，其中 11 宗经应用程序接口（API）漏洞入侵；据香港01报道，另有 5 宗涉及网络钓鱼等。网络安全及科技罪案调查科一名警司指出，不少企业把 API 密钥直接写在应用程序和网站的原始码里，包括黑客在内的任何人都能查阅并扫描漏洞，黑客再“透过自动化人工智能”大规模扫描不同网站，所用的扫描程序在 GitHub 等平台随手可得。unwire 援引《文汇报》报道，警方提到了能自行执行任务的代理式 AI，并称近日有连锁零售店的网站及应用程序遭入侵，黑客在短时间内取得逾 100 万项资料；香港01则报道，影响最大的一宗个案约有 100 万名客户的个人资料外泄。涉事连锁店和所用工具均未点名。个人资料私隐专员公署表示，截至 11 月 25 日共接获 330 宗资料外泄通报，去年同期为 223 宗，其中 156 宗涉及黑客入侵。次日，数字政策办公室以利用人工智能的网络攻击呈上升趋势为由，要求各政府部门优先检视系统安全。目前没有公布任何 AI 被使用的技术证据，因此 AI 参与记为 `unverified`。

summary_ja: |
  **2026年11月27日の合同記者会見で、香港警察は10月1日から11月24日までに小売業を中心とする30件のサイバーセキュリティ事案を処理したと発表し、攻撃者が自動化ツールとAIを使ってシステムの欠陥を探していると述べた。** 30件のうち14件はランサムウェアで、未更新のシステム、リモートログイン、漏えいした認証情報が悪用されたもの。残る16件は侵入で、うち11件はアプリケーション・プログラミング・インターフェース（API）の欠陥を突いたもの。HK01によれば5件はフィッシングなどだった。サイバーセキュリティ・テクノロジー犯罪捜査課の警視は、多くの企業がAPIキーをアプリやウェブサイトのソースコードに直書きしており、ハッカーを含め誰でも読んで欠陥を探せること、攻撃者は「自動化された人工知能」で多数のサイトを大規模にスキャンし、そのスキャンプログラムはGitHubなどで簡単に入手できることを指摘した。unwireは文匯報を引用し、警察が自らタスクを実行できるエージェント型AIに言及したこと、最近ある小売チェーンのウェブサイトとアプリが侵入され、短時間で100万件超のデータが取られたことを伝えた。HK01は、最大の事案で約100万人の顧客の個人データが流出したとする。チェーン名もツール名も明らかにされていない。個人情報プライバシー・コミッショナー公署は、11月25日までにデータ漏えい通報を330件受けた（前年同期223件）とし、うち156件がハッキング関連だった。翌日、デジタル政策弁公室はAIを使った攻撃の増加傾向を理由に政府システムのセキュリティ点検を指示した。AI使用の技術的証拠は公表されておらず、AI関与は `unverified` とする。

summary_ko: |
  **2026년 11월 27일 합동 기자회견에서 홍콩 경찰은 10월 1일부터 11월 24일까지 주로 소매업과 관련된 사이버보안 사건 30건을 처리했다고 밝히고, 공격자들이 자동화 도구와 AI로 시스템 취약점을 스캔하고 있다고 말했다.** 30건 중 14건은 랜섬웨어로, 업데이트되지 않은 시스템, 원격 로그인, 유출된 로그인 자격 증명이 악용된 경우였다. 나머지 16건은 침입이며 이 중 11건은 애플리케이션 프로그래밍 인터페이스(API) 취약점을 통한 것이었고, HK01에 따르면 5건은 피싱 등이었다. 사이버보안·기술범죄수사과의 한 경정은 많은 기업이 API 키를 앱과 웹사이트 소스 코드에 하드코딩해 해커를 포함한 누구나 읽고 취약점을 찾을 수 있으며, 공격자들은 "자동화된 인공지능"으로 여러 웹사이트를 대규모로 스캔하고 그 스캔 프로그램은 GitHub 등에서 쉽게 구할 수 있다고 지적했다. unwire는 문회보를 인용해 경찰이 스스로 작업을 수행하는 에이전트형 AI를 언급했으며, 최근 한 소매 체인의 웹사이트와 앱이 침입당해 짧은 시간에 100만 건이 넘는 데이터가 탈취됐다고 전했다. HK01은 가장 큰 사건에서 고객 약 100만 명의 개인정보가 유출됐다고 보도했다. 체인 이름도 도구 이름도 공개되지 않았다. 개인정보보호관공서는 11월 25일까지 데이터 유출 신고 330건(전년 동기 223건)을 접수했으며 그중 156건이 해킹 관련이라고 밝혔다. 다음 날 디지털정책판공실은 AI를 활용한 공격의 증가 추세를 이유로 정부 시스템 보안 점검을 지시했다. AI 사용의 기술적 증거는 공개되지 않아 AI 관여는 `unverified`로 기록한다.

summary_de: |
  **Auf einer gemeinsamen Pressekonferenz am 27. November 2026 erklärte die Polizei Hongkongs, sie habe vom 1. Oktober bis 24. November 30 Cybersicherheitsfälle bearbeitet, überwiegend im Einzelhandel, und Angreifer nutzten automatisierte Werkzeuge und KI, um nach Systemschwachstellen zu suchen.** Von den 30 Fällen betrafen 14 Ransomware, nachdem nicht aktualisierte Systeme, Fernzugänge oder geleakte Zugangsdaten ausgenutzt worden waren; die übrigen 16 waren Einbrüche, 11 davon über Schwachstellen in Programmierschnittstellen (APIs), und laut HK01 betrafen 5 Phishing und Ähnliches. Ein Superintendent des Cyber Security and Technology Crime Bureau sagte, viele Unternehmen schrieben API-Schlüssel direkt in den Quellcode von Apps und Websites, den jeder, auch Hacker, lesen und auf Schwachstellen durchsuchen könne; Angreifer scannten dann „mit automatisierter künstlicher Intelligenz“ massenhaft Websites, mit Scanprogrammen, die etwa auf GitHub frei verfügbar seien. Unwire berichtet unter Berufung auf Wen Wei Po, die Polizei habe agentische KI genannt, die Aufgaben selbstständig ausführt, und kürzlich seien Website und App einer Einzelhandelskette angegriffen und in kurzer Zeit über eine Million Datensätze erbeutet worden; HK01 berichtet, im größten Fall seien die Personendaten von rund einer Million Kunden abgeflossen. Weder die Kette noch ein Werkzeug werden genannt. Das Büro des Datenschutzbeauftragten meldete bis 25. November 330 Meldungen von Datenpannen, nach 223 im Vorjahreszeitraum, 156 davon mit Hacking. Am Folgetag ordnete das Digital Policy Office unter Verweis auf zunehmende KI-gestützte Angriffe Sicherheitsprüfungen der Regierungssysteme an. Technische Belege für KI-Einsatz wurden nicht veröffentlicht, daher wird die KI-Beteiligung als `unverified` geführt.

summary_fr: |
  **Lors d'une conférence de presse conjointe le 27 novembre 2026, la police de Hong Kong a indiqué avoir traité 30 affaires de cybersécurité entre le 1er octobre et le 24 novembre, surtout dans le commerce de détail, et que des attaquants utilisaient des outils automatisés et l'IA pour chercher des failles.** Sur les 30 affaires, 14 relevaient du rançongiciel, après l'exploitation de systèmes non mis à jour, d'accès à distance ou d'identifiants divulgués ; les 16 autres étaient des intrusions, dont 11 via des failles d'interfaces de programmation (API), et selon HK01 5 relevaient de l'hameçonnage et de méthodes similaires. Un commissaire du Cyber Security and Technology Crime Bureau a expliqué que beaucoup d'entreprises inscrivent leurs clés d'API en dur dans le code source de leurs applications et sites, lisible par tous, pirates compris, qui scannent ensuite de nombreux sites à grande échelle « par une intelligence artificielle automatisée », avec des programmes d'analyse disponibles sur des plateformes comme GitHub. Unwire, citant Wen Wei Po, rapporte que la police a évoqué une IA agentique capable d'exécuter des tâches seule, et que le site et l'application d'une chaîne de magasins ont récemment été piratés, plus d'un million de données étant dérobées en peu de temps ; HK01 indique que l'affaire la plus grave a exposé les données personnelles d'environ un million de clients. Ni la chaîne ni aucun outil ne sont nommés. Le bureau du commissaire à la vie privée a reçu 330 notifications de fuites de données au 25 novembre, contre 223 un an plus tôt, dont 156 liées à du piratage. Le lendemain, le Digital Policy Office a ordonné des revues de sécurité des systèmes publics en invoquant la hausse des attaques fondées sur l'IA. Aucune preuve technique d'usage de l'IA n'a été publiée ; l'implication de l'IA est donc notée `unverified`.

summary_es: |
  **En una rueda de prensa conjunta el 27 de noviembre de 2026, la policía de Hong Kong dijo que había atendido 30 casos de ciberseguridad entre el 1 de octubre y el 24 de noviembre, sobre todo en el comercio minorista, y que los atacantes usaban herramientas automatizadas e IA para buscar fallos en los sistemas.** De los 30 casos, 14 fueron de ransomware, tras explotarse sistemas sin actualizar, accesos remotos o credenciales filtradas; los otros 16 fueron intrusiones, 11 de ellas a través de fallos en interfaces de programación (API), y según HK01 5 implicaron phishing y métodos similares. Un superintendente de la Cyber Security and Technology Crime Bureau dijo que muchas empresas incrustan las claves de API en el código fuente de sus apps y webs, que cualquiera, incluidos los atacantes, puede leer y escanear, y que estos luego escanean muchos sitios a gran escala «mediante inteligencia artificial automatizada», con programas disponibles en plataformas como GitHub. Unwire, citando a Wen Wei Po, informa de que la policía mencionó IA agéntica capaz de ejecutar tareas por sí sola y de que la web y la app de una cadena minorista fueron vulneradas hace poco y se obtuvieron más de un millón de datos en poco tiempo; HK01 informa de que el caso más grave expuso los datos personales de cerca de un millón de clientes. No se nombra ni la cadena ni ninguna herramienta. La oficina del Comisionado de Privacidad recibió 330 notificaciones de filtraciones hasta el 25 de noviembre, frente a 223 un año antes, 156 de ellas por intrusión. Al día siguiente, la Digital Policy Office ordenó revisar la seguridad de los sistemas del gobierno, citando el aumento de ataques impulsados por IA. No se ha publicado ninguna prueba técnica del uso de IA, por lo que la implicación de la IA se registra como `unverified`.

sources:
  - url: https://www.hk01.com/%E7%A4%BE%E6%9C%83%E6%96%B0%E8%81%9E/60415666/
    label: "HK01: report of the 27 November press conference (2026-11-27)"
  - url: https://unwire.hk/2026/11/28/hong-kong-police-cyber-incidents-ai-scams/tech-secure/
    label: "unwire.hk, citing Wen Wei Po (2026-11-28)"
  - url: https://www.thestandard.com.hk/news/article/349900/Govt-tightens-cybersecurity-measures-amid-surge-in-AI-driven-cyberattacks
    label: "The Standard: Govt tightens cybersecurity measures amid surge in AI-driven cyberattacks (2026-11-28)"
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.42"
---

# Hong Kong police report 30 cyber incidents in under two months, mostly at retailers, and say attackers use automated tools and agentic AI to scan for flaws such as hard-coded API keys; one retail chain lost about a million customers' records

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: B](https://img.shields.io/badge/confidence-B-2359A8?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

> [!WARNING]
> **AI involvement is not confirmed.** The statements that attackers use "automated artificial intelligence" and agentic AI to scan for flaws come from police remarks at a press conference, as reported by HK01 and by unwire citing Wen Wei Po. No tool, framework or technical evidence was named, police did not say which of the 30 cases involved AI, and no written police or Privacy Commissioner release was found. The retail chain that lost about a million records is not named, and its link to AI scanning rests on the reported remarks alone. Hence `ai_involvement: unverified`.

## Summary

**At a joint press conference on 27 November 2026, the Hong Kong Police Force said it had handled 30 cybersecurity cases between 1 October and 24 November, mostly involving retailers, and that attackers were using automated tools and AI to scan for system flaws.** Of the 30 cases, 14 involved ransomware, after unpatched systems, exposed remote logins or leaked credentials were exploited; the other 16 were intrusions, 11 of them through flaws in application programming interfaces (APIs), and HK01 reports 5 involved phishing and similar methods. A superintendent of the Cyber Security and Technology Crime Bureau said many companies hard-code API keys into app and website source code that anyone, hackers included, can read and scan, and that attackers then scan many websites at scale "through automated artificial intelligence", using scanning programs freely available on platforms such as GitHub. Unwire, citing Wen Wei Po, reports that the police named agentic AI able to carry out tasks on its own, and that a retail chain's website and app were recently breached and more than one million records taken in a short time; HK01 reports the largest case exposed the personal data of about one million customers. Neither the chain nor any tool is named. The Privacy Commissioner's office said it had received 330 data-breach notifications by 25 November, up from 223 a year earlier, 156 of them involving hacking. The next day the Digital Policy Office ordered security reviews of government systems, citing a rising trend of AI-driven attacks. No technical evidence of AI use has been published, so AI involvement is recorded as `unverified`.

## Attack chain

```mermaid
flowchart LR
    A["API keys hard-coded in app and<br/>website source; unpatched systems,<br/>exposed remote logins, leaked credentials"]:::entry
    B["Attackers scan many sites at scale<br/>with automated tools and, per police,<br/>agentic AI (no tool named)"]:::step
    C["30 cases, 1 Oct to 24 Nov: 14 ransomware,<br/>16 intrusions (11 via API flaws),<br/>mostly at retailers"]:::step
    D["One retail chain: about a million<br/>customers' records taken; 330 breach<br/>notifications to the privacy office"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**The press conference.** On 27 November 2026 the Hong Kong Police Force held a press conference with the Office of the Privacy Commissioner for Personal Data (PCPD); HK01 quotes an information security consultant of the Hong Kong Computer Emergency Response Team Coordination Centre (HKCERT) and the chair of the Hong Kong Retail Management Association, and unwire reports that HKCERT also took part. HK01 reports that, according to the police, Hong Kong faced 1.48 million cybersecurity threats from January to October 2026, up 24.4% from 1.19 million a year earlier, with phishing the largest share at 26.84%.

**The 30 cases.** Police said that from 1 October to 24 November they handled 30 cybersecurity cases, mainly involving the retail sector. According to HK01, 14 involved ransomware: the companies had not updated their systems in time, remote logins were exploited, or login credentials had leaked before the intrusion. The other 16 were intrusions through system problems, 11 of them through APIs, and HK01 also lists 5 cases of phishing and similar methods. Unwire, citing Wen Wei Po, gives the same split of 14 ransomware and 16 intrusions with 11 involving API flaws, and says the affected organisations came from various sectors, retail most of all.

**What police said about AI.** HK01 reports that a superintendent of the Cyber Security and Technology Crime Bureau (CSTCB) said many companies write API keys directly into the source code of their apps and websites, so that anyone, hackers included, can read the code and scan it for flaws, and that attackers then scan different websites at scale through automated artificial intelligence before attacking. The superintendent added that vulnerability-scanning programs are not hard to obtain, for example on GitHub, which greatly lowers the bar to offending. Unwire, citing Wen Wei Po, reports that police said offenders use automated tools and agentic AI, able to carry out tasks on its own, to scan for system vulnerabilities and speed up attacks, and that with leaked API keys attackers can access customer data beyond their authorisation. No specific tool, framework or attacker was named.

**The retail chain.** Unwire, citing Wen Wei Po, reports that police mentioned a retail chain whose website and app were recently breached, with more than one million records taken in a short time, and that the case is still under investigation. HK01 reports that the largest of the 30 cases involved the personal data of about one million customers. Neither outlet names the chain.

**Privacy-office figures.** The PCPD said it had received 330 data-breach notifications by 25 November 2026, up from 223 in the same period of 2025; 113 of them (34%) came in October or later, and 156 (47%) involved hacking, more than double the 75 a year earlier. A PCPD senior personal data officer said that outsourcing network operations does not outsource responsibility, and urged companies to ensure third parties do not keep outdated or excessive customer data. Police and HKCERT advised companies to keep sensitive data out of page code, manage access rights, separate test and production systems and collect only the data they need.

**Government response.** On 28 November the Digital Policy Office announced enhanced measures in response to recent unauthorised system intrusions and data breaches across multiple local institutions, citing an increasing trend of cyberattacks leveraging artificial intelligence: all bureaus and departments must prioritise security reviews of key systems holding personal and sensitive data, and report anomalies or breaches to the office immediately, according to The Standard.

**What is not known.** Which cases involved AI, what tools were used, the identity of the retail chain, and whether the "about one million" figure counts customers or records (the two reports differ) have not been published. No written police or PCPD release on the press conference was found.

**How it is graded.** `incident`: police and the privacy regulator report real breaches, including one retail chain's loss of about a million records. `WEAPON`: police attribute the scanning to attackers using automated tools and agentic AI. `EXFIL`: customer data was taken in the intrusions. `real_harm: true` for the confirmed breaches. `high`, not `critical`: damage across many companies in one city, but the AI role is asserted, not shown, and no single case is described as AI-driven in detail. Confidence `B`: two independent news reports of the press conference, with no written official release found. `ai_involvement: unverified`, see the warning above.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | HK01: report of the 27 November press conference (2026-11-27) | <https://www.hk01.com/%E7%A4%BE%E6%9C%83%E6%96%B0%E8%81%9E/60415666/> |
| 2 | unwire.hk, citing Wen Wei Po (2026-11-28) | <https://unwire.hk/2026/11/28/hong-kong-police-cyber-incidents-ai-scams/tech-secure/> |
| 3 | The Standard: Govt tightens cybersecurity measures amid surge in AI-driven cyberattacks (2026-11-28) | <https://www.thestandard.com.hk/news/article/349900/Govt-tightens-cybersecurity-measures-amid-surge-in-AI-driven-cyberattacks> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-11-27` (raw: 2026-11-27 (joint press conference of the Hong Kong Police Force, the Privacy Commissioner's office and HKCERT; the 30 cases were handled 2026-10-01 to 2026-11-24; privacy-office figures to 2026-11-25), precision `day`) |
| Kind | Real incident `incident` |
| Type | [`WEAPON`](../../taxonomy/types.md#weapon) [`EXFIL`](../../taxonomy/types.md#exfil) |
| Severity | **High** `high` |
| Confidence | **B** — police and PCPD statements at a press conference, reported by HK01 and by unwire citing Wen Wei Po; no written official release found |
| Real harm | Yes — 30 cases including 14 ransomware attacks; one retail chain lost about a million customers' records |
| AI involvement | Unverified `unverified` — police say attackers use automated AI and agentic AI to scan, but name no tool and publish no evidence |
| Region | [Hong Kong](../../regions/hk.md) |
| Archive ID | `2026-11-27-hong-kong-police-agentic-ai-api-key-breaches` |

<sub>**Why this classification:** a law-enforcement account of a wave of real breaches in Hong Kong that police attribute partly to attackers scanning with automated tools and agentic AI (`WEAPON`), with customer data taken (`EXFIL`), hence `incident` and `real_harm: true`. `high` for confirmed damage across many companies, not `critical` because the AI role is asserted rather than shown. `confidence: B` and `ai_involvement: unverified` because the AI claim rests on reported press-conference remarks with no named tool or published evidence. Region `HK`. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Offensive AI capability evolution](../../topics/offensive-ai.md)

**Related records:**

- `2026-11-24` [Switzerland's NCSC confirms its first successful AI-agent cyberattacks, including on critical-infrastructure operators](2026-11-24-swiss-ncsc-first-ai-agent-attacks.md)<br>  <sub>Another authority attributing attacks that exploited known flaws and weak credentials to AI agents, the same week</sub>
- `2026-11-25` [Ghana's central bank cuts bank and mobile-money limits after cyberattacks disrupt banking apps; its Governor calls them "agent swarm" attacks, its written notices do not mention AI](2026-11-25-ghana-banks-agent-swarm-cyberattacks.md)<br>  <sub>Officials attributing a wave of attacks to AI without published evidence, two days earlier</sub>
- `2026-11-30` [Chunghwa Telecom says outside hackers using AI automation tools attacked a non-critical system; about 46,000 past prize-draw records with names, ID numbers and phone numbers suspected of unauthorized access](2026-11-30-chunghwa-telecom-ai-automated-tools-attack.md)<br>  <sub>A victim attributing a data breach to AI automation tools without naming one, three days later</sub>

---

[← 2026-11 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-11/2026-11-27-hong-kong-police-agentic-ai-api-key-breaches.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
