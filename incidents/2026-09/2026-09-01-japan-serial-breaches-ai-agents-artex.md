---
id: 2026-09-01-japan-serial-breaches-ai-agents-artex
title: "JPCERT/CC and GMO Cybersecurity tie Japan's run of web-service breaches to AI agents, including ARTEX"
title_zh: "JPCERT/CC 与 GMO Cybersecurity 将日本接连发生的网络服务入侵与 AI agent（包括 ARTEX）挂钩"
title_ja: "JPCERT/CCとGMOサイバーセキュリティ、日本で相次ぐWebサービスへの不正アクセスにARTEXを含むAIエージェントの関与を確認"
title_ko: "JPCERT/CC와 GMO 사이버시큐리티, 일본에서 잇따른 웹 서비스 침해에 ARTEX를 포함한 AI 에이전트가 관여했다고 확인"
title_de: "JPCERT/CC und GMO Cybersecurity führen Japans Serie von Einbrüchen in Webdienste auf KI-Agenten zurück, darunter ARTEX"
title_fr: "JPCERT/CC et GMO Cybersecurity relient la série d'intrusions dans des services web au Japon à des agents IA, dont ARTEX"
title_es: "JPCERT/CC y GMO Cybersecurity vinculan la serie de intrusiones en servicios web de Japón con agentes de IA, entre ellos ARTEX"
date: 2026-09-01
date_raw: "From around September 2026 (breach disclosures by Japanese organisations); JPCERT/CC alert 2026-10-08 (updated 2026-10-23 with an AI-pentest-framework case); NICT CYNEX alert 2026-10-13; Scutum detections 2026-10-10 to 10-14; JPCERT/CC confirms AI use 2026-10-15; GMO Cybersecurity confirms ARTEX 2026-10-19"
date_precision: month

kind: incident
type: [WEAPON, EXFIL]
severity: high
confidence: A
real_harm: true
ai_involvement: confirmed

region: [JP]

summary: |
  **From around September 2026 Japanese organisations disclosed one data leak after another from unauthorised access, and in October Japan's CERT and security firms tied part of the wave to AI agents.** On 8 October JPCERT/CC issued an alert on the run of breaches: attackers scanned each target for a range of known vulnerabilities and management gaps (stealing configuration and backup files), and abused management APIs found by analysing public smartphone apps — changing user privileges, creating accounts, blind NoSQL injection, and reusing API keys stolen elsewhere. NICT's CYNEX team warned on 13 October of "App-to-Backend" attacks built on Android app analysis. Scutum, a WAF operator, said that by 14 October it had confirmed AI-agent attacks on Japanese company websites from at least three IP addresses, one switching tools over nearly eight hours. On 15 October JPCERT/CC said its investigation of attack-source servers confirmed the attackers used AI to scan for known vulnerabilities and attack through APIs, with servers holding APK files, Flutter and Android reverse-engineering tools and SSRF test scripts, and also attacking services outside Japan. On 19 October GMO Cybersecurity said ARTEX was in use on attack infrastructure behind intrusions at Japanese companies: that infrastructure targeted about 20 Japanese companies, nine in one industry; GMO found six more AI-driven attack servers aimed almost only at Japanese firms, and eight of the Japanese companies it confirmed as targets had already announced leaks in September–October. JPCERT/CC's alert was updated on 23 October with a case of attacks using AI pentest frameworks such as Cairn, CyberStrikeAI and ARTEX. No public source sizes the total harm or attributes individual leaks one by one. Recorded `incident` / `WEAPON` + `EXFIL` / `high` / `real_harm: true`.

summary_zh: |
  **约从 2026 年 9 月起，日本多家机构接连公布因非法访问导致的数据泄露；10 月，日本的 CERT 和安全企业把这波攻击中的一部分与 AI agent 挂钩。** 10 月 8 日，JPCERT/CC 就这一连串入侵发布注意唤起：攻击者对每个目标扫描多种已知漏洞和管理疏漏（窃取环境配置文件和备份文件），并滥用通过解析公开智能手机 App 找到的管理用 API——修改用户权限、创建账号、NoSQL 盲注，以及复用在别处窃得的 API 密钥。NICT 的 CYNEX 团队 10 月 13 日就基于 Android App 解析的“App-to-Backend”攻击发出警告。WAF 运营方 Scutum 称，截至 10 月 14 日，它已确认至少 3 个 IP 地址对日本企业网站发起了 AI agent 攻击，其中一次切换多种工具、持续近 8 小时。10 月 15 日，JPCERT/CC 表示，对攻击源服务器的调查确认攻击者利用 AI 扫描已知漏洞并经 API 发起攻击；这些服务器上存有 APK 文件、Flutter 与 Android 逆向工具和 SSRF 测试脚本，也在攻击日本以外地区的服务。10 月 19 日，GMO Cybersecurity 表示，日本企业入侵案背后的攻击基础设施在使用 ARTEX：该基础设施瞄准约 20 家日本企业，其中 9 家属同一行业；GMO 另外找到 6 台几乎只打日本企业的 AI 攻击服务器，在它确认被瞄准的日本企业中，有 8 家已在 9 至 10 月公布信息泄露。10 月 23 日，JPCERT/CC 更新注意唤起，增加了利用 Cairn、CyberStrikeAI、ARTEX 等 AI 渗透测试框架进行攻击的案例。目前没有公开来源给出总的损害规模，也没有逐一认定具体泄露案件的归属。记为 `incident` / `WEAPON` + `EXFIL` / `high` / `real_harm: true`。

summary_ja: |
  **2026年9月ごろから日本の組織による不正アクセスでの情報漏えいの公表が相次ぎ、10月には日本のCERTやセキュリティ企業がその一部をAIエージェントと結び付けた。** 10月8日、JPCERT/CCは相次ぐ不正アクセスについて注意喚起を出した。攻撃者は標的ごとにさまざまな既知の脆弱性や管理不備を探して悪用し（環境設定ファイルやバックアップファイルの窃取）、公開スマートフォンアプリの解析で見つけた管理用APIを悪用していた。ユーザー権限の変更、アカウント作成、NoSQLインジェクションによるブラインド探索、他システムの侵害で盗んだAPIキーの使用などである。NICTのCYNEXは10月13日、Androidアプリ解析を手がかりにした「A2B攻撃（App-to-Backend）」について注意喚起した。WAF「Scutum」は、10月14日までに少なくとも3つのIPアドレスから日本企業のWebサイトへのAIエージェントによる攻撃を確認し、うち1件は8時間近くツールを切り替えながら続いたとした。10月15日、JPCERT/CCは攻撃元サーバーの調査で、攻撃者がAIを使って既知の脆弱性のスキャンやAPI経由の攻撃を行っていたことを確認したと発表した。サーバーにはAPKファイル、FlutterやAndroidの解析ツール、SSRF検証用スクリプトがあり、日本以外の地域向けサービスも攻撃していた。10月19日、GMOサイバーセキュリティは、日本企業を狙った侵害事案の攻撃元インフラでARTEXが使われていたと発表した。そのインフラは日本企業約20社を標的にし、うち9社は同業種だった。GMOはほぼ日本企業だけを狙うAI攻撃インフラをさらに6台見つけ、標的と確認した日本企業のうち8社が9〜10月に情報漏えいを公表していた。JPCERT/CCは10月23日、Cairn、CyberStrikeAI、ARTEXなどAIペネトレーションテスト基盤を悪用した攻撃事例を注意喚起に追記した。被害の総規模を示したり、個々の漏えい事案を一件ずつ帰属させたりした公開情報はない。`incident` / `WEAPON` + `EXFIL` / `high` / `real_harm: true`。

summary_ko: |
  **2026년 9월 무렵부터 일본 조직들이 무단 접근에 따른 정보 유출을 잇따라 공표했고, 10월에는 일본 CERT와 보안 기업들이 이 공격 물결의 일부를 AI 에이전트와 연결했다.** 10월 8일 JPCERT/CC는 연쇄 침해에 대한 주의 환기를 발표했다. 공격자는 표적마다 다양한 알려진 취약점과 관리 부실을 탐색해 악용했고(환경 설정 파일·백업 파일 탈취), 공개 스마트폰 앱을 분석해 찾은 관리용 API를 악용했다. 사용자 권한 변경, 계정 생성, NoSQL 인젝션 블라인드 탐색, 다른 곳에서 훔친 API 키 재사용 등이다. NICT의 CYNEX 팀은 10월 13일 안드로이드 앱 분석을 발판으로 한 'App-to-Backend' 공격을 경고했다. WAF 운영사 Scutum은 10월 14일까지 최소 3개 IP 주소에서 일본 기업 웹사이트를 노린 AI 에이전트 공격을 확인했으며, 그중 하나는 거의 8시간 동안 도구를 바꿔 가며 이어졌다고 밝혔다. 10월 15일 JPCERT/CC는 공격 원점 서버 조사에서 공격자가 AI로 알려진 취약점을 스캔하고 API를 통해 공격했음을 확인했다고 발표했다. 서버에는 APK 파일, Flutter·안드로이드 역분석 도구, SSRF 검증 스크립트가 있었고 일본 밖 지역 대상 서비스도 공격하고 있었다. 10월 19일 GMO 사이버시큐리티는 일본 기업 침해 사건의 공격 원점 인프라에서 ARTEX가 쓰였다고 발표했다. 그 인프라는 일본 기업 약 20곳을 노렸고 그중 9곳이 같은 업종이었다. GMO는 거의 일본 기업만 노리는 AI 공격 인프라 6대를 추가로 찾았고, 표적으로 확인된 일본 기업 가운데 8곳이 이미 9〜10월에 정보 유출을 공표했다. JPCERT/CC는 10월 23일 Cairn, CyberStrikeAI, ARTEX 등 AI 침투 테스트 프레임워크를 악용한 공격 사례를 주의 환기에 추가했다. 전체 피해 규모를 제시하거나 개별 유출 사건을 하나하나 귀속한 공개 자료는 없다. `incident` / `WEAPON` + `EXFIL` / `high` / `real_harm: true`.

summary_de: |
  **Ab etwa September 2026 meldeten japanische Organisationen einen Datenabfluss durch unbefugte Zugriffe nach dem anderen, und im Oktober brachten Japans CERT und Sicherheitsfirmen einen Teil dieser Welle mit KI-Agenten in Verbindung.** Am 8. Oktober veröffentlichte JPCERT/CC eine Warnung zu der Serie: Die Angreifer suchten bei jedem Ziel nach einer Reihe bekannter Schwachstellen und Verwaltungsmängel (Diebstahl von Konfigurations- und Backup-Dateien) und missbrauchten Verwaltungs-APIs, die sie durch Analyse öffentlicher Smartphone-Apps gefunden hatten — Änderung von Benutzerrechten, Anlegen von Konten, blinde NoSQL-Injection und Wiederverwendung anderswo gestohlener API-Schlüssel. Das CYNEX-Team des NICT warnte am 13. Oktober vor „App-to-Backend“-Angriffen auf Basis von Android-App-Analysen. Der WAF-Betreiber Scutum erklärte, bis zum 14. Oktober KI-Agenten-Angriffe auf Websites japanischer Unternehmen von mindestens drei IP-Adressen bestätigt zu haben, einer davon mit wechselnden Werkzeugen über fast acht Stunden. Am 15. Oktober teilte JPCERT/CC mit, die Untersuchung von Angriffsservern habe bestätigt, dass die Angreifer KI für Scans nach bekannten Schwachstellen und für Angriffe über APIs nutzten; die Server enthielten APK-Dateien, Werkzeuge zur Analyse von Flutter- und Android-Apps sowie SSRF-Testskripte und griffen auch Dienste außerhalb Japans an. Am 19. Oktober erklärte GMO Cybersecurity, auf der Angriffsinfrastruktur hinter Einbrüchen bei japanischen Unternehmen sei ARTEX im Einsatz: Diese Infrastruktur zielte auf rund 20 japanische Unternehmen, neun davon aus derselben Branche; GMO fand sechs weitere KI-gestützte Angriffsserver, die fast nur japanische Firmen anvisierten, und acht der als Ziele bestätigten japanischen Unternehmen hatten im September und Oktober bereits Datenabflüsse gemeldet. JPCERT/CC ergänzte seine Warnung am 23. Oktober um einen Fall mit KI-Pentest-Frameworks wie Cairn, CyberStrikeAI und ARTEX. Keine öffentliche Quelle beziffert den Gesamtschaden oder ordnet einzelne Abflüsse im Einzelnen zu. `incident` / `WEAPON` + `EXFIL` / `high` / `real_harm: true`.

summary_fr: |
  **À partir de septembre 2026 environ, des organisations japonaises ont annoncé l'une après l'autre des fuites de données dues à des accès non autorisés, et en octobre le CERT japonais et des entreprises de sécurité ont relié une partie de cette vague à des agents IA.** Le 8 octobre, JPCERT/CC a publié une alerte sur cette série : les attaquants cherchaient sur chaque cible diverses vulnérabilités connues et failles de gestion (vol de fichiers de configuration et de sauvegarde) et abusaient d'API d'administration trouvées en analysant des applications mobiles publiques — modification de droits d'utilisateurs, création de comptes, injection NoSQL à l'aveugle et réutilisation de clés d'API volées ailleurs. L'équipe CYNEX du NICT a mis en garde le 13 octobre contre les attaques « App-to-Backend » fondées sur l'analyse d'applications Android. L'opérateur de WAF Scutum a indiqué avoir confirmé au 14 octobre des attaques d'agents IA contre des sites d'entreprises japonaises depuis au moins trois adresses IP, dont une enchaînant les outils pendant près de huit heures. Le 15 octobre, JPCERT/CC a déclaré que son enquête sur des serveurs d'attaque confirmait l'usage de l'IA pour rechercher des vulnérabilités connues et attaquer via des API ; ces serveurs contenaient des fichiers APK, des outils d'analyse d'applications Flutter et Android et des scripts de test SSRF, et attaquaient aussi des services hors du Japon. Le 19 octobre, GMO Cybersecurity a indiqué qu'ARTEX était utilisé sur l'infrastructure d'attaque derrière des intrusions chez des entreprises japonaises : elle visait une vingtaine d'entreprises japonaises, dont neuf du même secteur ; GMO a trouvé six autres serveurs d'attaque pilotés par IA visant presque uniquement des firmes japonaises, et huit des entreprises japonaises qu'il a confirmées comme cibles avaient déjà annoncé des fuites en septembre-octobre. JPCERT/CC a complété son alerte le 23 octobre avec un cas d'attaques utilisant des frameworks de pentest IA comme Cairn, CyberStrikeAI et ARTEX. Aucune source publique ne chiffre le préjudice total ni n'attribue une à une les fuites. `incident` / `WEAPON` + `EXFIL` / `high` / `real_harm: true`.

summary_es: |
  **Desde aproximadamente septiembre de 2026, organizaciones japonesas anunciaron una tras otra filtraciones de datos por accesos no autorizados, y en octubre el CERT de Japón y empresas de seguridad vincularon parte de esa ola con agentes de IA.** El 8 de octubre, JPCERT/CC publicó una alerta sobre la serie: los atacantes buscaban en cada objetivo diversas vulnerabilidades conocidas y fallos de gestión (robo de archivos de configuración y copias de seguridad) y abusaban de API de administración halladas al analizar aplicaciones móviles públicas: cambio de privilegios de usuarios, creación de cuentas, inyección NoSQL a ciegas y reutilización de claves de API robadas en otros sistemas. El equipo CYNEX del NICT advirtió el 13 de octubre de los ataques «App-to-Backend» basados en el análisis de aplicaciones Android. El operador de WAF Scutum dijo que hasta el 14 de octubre había confirmado ataques de agentes de IA contra webs de empresas japonesas desde al menos tres direcciones IP, uno de ellos cambiando de herramienta durante casi ocho horas. El 15 de octubre, JPCERT/CC afirmó que su investigación de servidores de ataque confirmaba que los atacantes usaban IA para buscar vulnerabilidades conocidas y atacar a través de API; esos servidores guardaban archivos APK, herramientas de análisis de aplicaciones Flutter y Android y scripts de prueba de SSRF, y también atacaban servicios fuera de Japón. El 19 de octubre, GMO Cybersecurity dijo que ARTEX se usaba en la infraestructura de ataque detrás de intrusiones en empresas japonesas: esa infraestructura apuntaba a unas 20 empresas japonesas, nueve del mismo sector; GMO halló otros seis servidores de ataque con IA dirigidos casi solo contra firmas japonesas, y ocho de las empresas japonesas que confirmó como objetivos ya habían anunciado filtraciones en septiembre y octubre. JPCERT/CC amplió su alerta el 23 de octubre con un caso de ataques que usaban frameworks de pentest con IA como Cairn, CyberStrikeAI y ARTEX. Ninguna fuente pública cuantifica el daño total ni atribuye una por una las filtraciones. `incident` / `WEAPON` + `EXFIL` / `high` / `real_harm: true`.

sources:
  - url: https://blogs.jpcert.or.jp/ja/2026/10/web_api_attacks.html
    label: "JPCERT/CC Eyes: investigation of attack methods in the serial unauthorised-access cases (2026-10-15, in Japanese)"
  - url: https://www.jpcert.or.jp/at/2026/at260030.html
    label: "JPCERT/CC: alert on the recent run of unauthorised access at Japanese organisations (2026-10-08, updated 2026-10-23, in Japanese)"
  - url: https://gmo-cybersecurity.com/blog/20261019/
    label: "GMO Cybersecurity by IERAE: most attack sources behind the serial unauthorised access confirmed as AI (2026-10-19, updated 2026-10-21, in Japanese)"
  - url: https://www.scutum.jp/information/waf_tech_blog/2026/10/waf-blog-085.html
    label: "Scutum WAF Tech Blog (BitForest): warning on AI-agent attacks against websites (2026-10-14, in Japanese)"
  - url: https://cynex.nict.go.jp/library/261013-01.html
    label: "NICT CYNEX (LETTICE): alert on App-to-Backend attacks behind the serial leaks (2026-10-13, in Japanese)"
  - url: https://www.ipa.go.jp/digital/ai/security/rcu1hd0000007gji-att/2026-5_1113.pdf
    label: "IPA: AI Security Bulletin, November 2026 issue, section 3.2 (2026-11-13, in Japanese)"
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.40"
---

# JPCERT/CC and GMO Cybersecurity tie Japan's run of web-service breaches to AI agents, including ARTEX

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

## Summary

**From around September 2026 Japanese organisations disclosed one data leak after another from unauthorised access, and in October Japan's CERT and security firms tied part of the wave to AI agents.** On 8 October JPCERT/CC issued an alert on the run of breaches: attackers scanned each target for a range of known vulnerabilities and management gaps (stealing configuration and backup files), and abused management APIs found by analysing public smartphone apps — changing user privileges, creating accounts, blind NoSQL injection, and reusing API keys stolen elsewhere. NICT's CYNEX team warned on 13 October of "App-to-Backend" attacks built on Android app analysis. Scutum, a WAF operator, said that by 14 October it had confirmed AI-agent attacks on Japanese company websites from at least three IP addresses, one switching tools over nearly eight hours. On 15 October JPCERT/CC said its investigation of attack-source servers confirmed the attackers used AI to scan for known vulnerabilities and attack through APIs, with servers holding APK files, Flutter and Android reverse-engineering tools and SSRF test scripts, and also attacking services outside Japan. On 19 October GMO Cybersecurity said ARTEX was in use on attack infrastructure behind intrusions at Japanese companies: that infrastructure targeted about 20 Japanese companies, nine in one industry; GMO found six more AI-driven attack servers aimed almost only at Japanese firms, and eight of the Japanese companies it confirmed as targets had already announced leaks in September–October. JPCERT/CC's alert was updated on 23 October with a case of attacks using AI pentest frameworks such as Cairn, CyberStrikeAI and ARTEX. No public source sizes the total harm or attributes individual leaks one by one. Recorded `incident` / `WEAPON` + `EXFIL` / `high` / `real_harm: true`.

## Attack chain

```mermaid
flowchart LR
    A["AI agents and pentest frameworks<br/>(ARTEX among them) pointed<br/>at Japanese web services"]:::entry
    B["Scans for known flaws and exposed<br/>config/backup files; APK analysis<br/>to find backend APIs"]:::step
    C["API abuse: privilege changes, new<br/>accounts, blind NoSQL injection,<br/>stolen API keys, SSRF"]:::step
    D["Personal data leaked at multiple<br/>Japanese organisations from<br/>around September 2026"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**The wave.** JPCERT/CC's alert of 8 October says that, as the victims' own announcements and press reports show, unauthorised access leading to leaks of personal and other information had hit organisations in Japan one after another around September 2026, across multiple products and services, with technical information sharing lagging. It singles out attack types that were driving large leaks rather than routine ransomware. Its "Case A" is attackers scanning each target for whatever known vulnerabilities it had, rather than one common flaw, and abusing management gaps to steal configuration and backup files. "Case B" is illegitimate operations through APIs: analysing publicly released smartphone apps to identify API endpoints and keys, attacking internal APIs that the user interface cannot reach (changing user privileges, creating rogue accounts, probing with malformed authentication tokens, blind NoSQL injection to identify account information), and using API keys stolen from other systems. Back-office systems such as BI tools and employee management systems were also breached. The alert lists suspicious source IP addresses.

**NICT and the app-to-backend method.** On 13 October NICT's CYNEX threat-analysis team LETTICE warned that one cause of the leaks was what it calls the A2B (App-to-Backend) attack: analysing a public Android app to learn its API endpoints and specifications, then attacking the backend server even when the app itself has no flaw. It notes that AI makes app analysis and vulnerability discovery more efficient, so such attacks can reach more systems.

**Scutum's detections.** Scutum, a cloud WAF run by BitForest, writes that leaks had been reported one after another since around September 2026. From the night of 10 October it added a mechanism to the WAF designed to tell AI agents from conventional tools, and by 14 October had confirmed AI-agent attacks on Japanese company websites from at least three IP addresses. One did only mass scanning (around 1,000 mostly-404 requests); others moved through stages and tools in a way it calls typical of agents, one of them for nearly eight hours, cycling through scanners, known-vulnerability probes, forms and login attempts. It says the defensive measures do not change much whether or not the attacker uses an agent.

**JPCERT/CC's server investigation.** On 15 October JPCERT/CC said that, working with several organisations on infrastructure possibly used in the attacks, it had confirmed that attackers were using AI to scan for known vulnerabilities and to attack via APIs, and that multiple such attack-source servers existed and were also attacking web services aimed at regions outside Japan. On one server it found traces of APK analysis and checks of the related APIs for SSRF, including a Python script acting as an HTTPS server returning 302 redirects for SSRF testing; on another, APK files alongside Blutter (for reverse-engineering Flutter apps) and jadx; on a third server, not directly tied to this campaign, files for attacking MySQL, Jenkins and mail gateways, traces of EDR-bypass attempts and web shells. JPCERT/CC says it contacts organisations it finds being targeted.

**GMO Cybersecurity and ARTEX.** On 15 October GMO Cybersecurity by IERAE wrote that, from forensic logs across many cases it handled, AI was almost certainly used, noting WAF-evasion such as rotating through hundreds of IP addresses just under rate-limit thresholds. On 19 October it said that investigation of the attack-source infrastructure in an intrusion against Japanese companies confirmed the use of ARTEX, the AI autonomous penetration-testing system, supporting that inference. Within what it could observe, that infrastructure targeted almost only Japan — about 20 Japanese companies, nine of them sites in the same industry — which, read with CrowdStrike's South Korean findings, suggests campaigns split by country and industry with separate attack hosts. Following that lead it found six more AI-driven attack servers aimed almost only at Japanese companies, each focused on particular sectors (digital gifts and retail; education, gifts and printing; points and marketing; insurance and finance; e-commerce, media and logistics; e-commerce). Of the Japanese companies it confirmed as targets, eight had already issued leak announcements in September–October, which GMO says shows multiple victims of the same group; it shared the information with law enforcement. It added on 21 October that the open-source tool's developer being a Chinese engineer has nothing to do with who is using it.

**JPCERT/CC's update and IPA.** On 23 October JPCERT/CC added "Case E" to its alert: attack attempts abusing AI-based penetration-testing platforms such as Cairn, CyberStrikeAI and ARTEX, mainly against internet-facing web applications, including attempts on internet-exposed WSUS servers, with source IPs observed from late September to 20 October. IPA's AI Security Bulletin for November (section 3.2) summarises the Scutum, JPCERT/CC, NICT and GMO findings.

**What is not established.** No source gives a total number of victims or records, names the eight companies GMO matched, or attributes each disclosed leak to an AI-driven attack; JPCERT/CC says its information is limited and fragmentary and that not every case used the same method. Figures circulating elsewhere about the number of Japanese victims and named companies are not used here because they could not be traced to these primary sources.

**How it is graded.** `incident`: real breaches with real leaks, and a national CERT plus security firms confirming AI involvement from attack infrastructure and live traffic. `WEAPON`: attackers deliberately ran AI agents and agentic pentest frameworks. `EXFIL`: personal and other data left the victims. `real_harm: true`. `high`, not `critical`: the wave spans many organisations, but which leaks the AI-driven activity caused is established only partly (GMO's eight matched companies), and no total is published. `confidence: A`: JPCERT/CC, NICT and IPA are official sources; GMO and Scutum report their own investigations and detections. Dated to the start of the breach wave (around September 2026, `month` precision); the AI findings came in October.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | JPCERT/CC Eyes: investigation of attack methods in the serial unauthorised-access cases (2026-10-15, in Japanese) | <https://blogs.jpcert.or.jp/ja/2026/10/web_api_attacks.html> |
| 2 | JPCERT/CC: alert on the recent run of unauthorised access at Japanese organisations (2026-10-08, updated 2026-10-23, in Japanese) | <https://www.jpcert.or.jp/at/2026/at260030.html> |
| 3 | GMO Cybersecurity by IERAE: most attack sources behind the serial unauthorised access confirmed as AI (2026-10-19, updated 2026-10-21, in Japanese) | <https://gmo-cybersecurity.com/blog/20261019/> |
| 4 | Scutum WAF Tech Blog (BitForest): warning on AI-agent attacks against websites (2026-10-14, in Japanese) | <https://www.scutum.jp/information/waf_tech_blog/2026/10/waf-blog-085.html> |
| 5 | NICT CYNEX (LETTICE): alert on App-to-Backend attacks behind the serial leaks (2026-10-13, in Japanese) | <https://cynex.nict.go.jp/library/261013-01.html> |
| 6 | IPA: AI Security Bulletin, November 2026 issue, section 3.2 (2026-11-13, in Japanese) | <https://www.ipa.go.jp/digital/ai/security/rcu1hd0000007gji-att/2026-5_1113.pdf> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-09-01` (raw: From around September 2026 (breach disclosures by Japanese organisations); JPCERT/CC alert 2026-10-08 (updated 2026-10-23 with an AI-pentest-framework case); NICT CYNEX alert 2026-10-13; Scutum detections 2026-10-10 to 10-14; JPCERT/CC confirms AI use 2026-10-15; GMO Cybersecurity confirms ARTEX 2026-10-19, precision `month`) |
| Kind | Real incident `incident` |
| Type | [`WEAPON`](../../taxonomy/types.md#weapon) [`EXFIL`](../../taxonomy/types.md#exfil) |
| Severity | **High** `high` |
| Confidence | **A** — JPCERT/CC alert and investigation, NICT and IPA publications, plus GMO Cybersecurity's and Scutum's own findings |
| Real harm | Yes — personal-data leaks at multiple Japanese organisations; GMO matched eight companies that announced leaks to infrastructure it tied to AI-driven attacks; total scale unpublished |
| AI involvement | Confirmed `confirmed` — JPCERT/CC confirmed AI use from attack-source servers; GMO confirmed ARTEX on attack infrastructure; Scutum detected agent behaviour in live traffic; not every leak is attributed |
| Region | [Japan](../../regions/jp.md) |
| Archive ID | `2026-09-01-japan-serial-breaches-ai-agents-artex` |

<sub>**Why this classification:** A national wave of breaches with real data leaks (`EXFIL`) in which a CERT and security firms confirmed attackers deliberately running AI agents and agentic pentest frameworks such as ARTEX (`WEAPON`), hence `real_harm: true`. `high` rather than `critical`: the link between the AI-driven activity and specific leaks is only partly established and no total is published. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Offensive AI capability evolution](../../topics/offensive-ai.md)

**Related records:**

- `2026-10-06` [An open-source agentic pen-test tool (ARTEX) is tied to breaches at seven South Korean banks](../2026-10/2026-10-06-artex-ai-south-korea-banks.md)<br>  <sub>The South Korean ARTEX campaign GMO compares this one to</sub>
- `2026-10-03` [Taiwan's 91APP finds ARTEX traces after attackers took an order database behind up to 1,329 brands' online shops](../2026-10/2026-10-03-91app-commerce-cloud-artex-order-database-breach.md)<br>  <sub>A Taiwanese breach in the same weeks, also with ARTEX traces</sub>
- `2026-10-15` [India's CERT-In issues a critical advisory after AI agents reached live systems of Indian organizations](../2026-10/2026-10-15-cert-in-ai-agents-attack-vectors.md)<br>  <sub>Another national CERT warning about AI agents in the same month</sub>
- `2026-11-24` [Switzerland's NCSC confirms its first successful AI-agent cyberattacks, including on critical-infrastructure operators](../2026-11/2026-11-24-swiss-ncsc-first-ai-agent-attacks.md)<br>  <sub>A later national-agency confirmation naming ARTEX</sub>

---

[← 2026-09 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-09/2026-09-01-japan-serial-breaches-ai-agents-artex.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
