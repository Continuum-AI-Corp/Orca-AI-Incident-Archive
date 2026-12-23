---
id: 2026-11-12-kimjen-korean-universities-artex-prtseek
title: "'KimJEN' leaks data from South Korean universities: S2W finds ARTEX and Prtseek traces in the files, while the actor denies using ARTEX and an associate says the traces were planted"
title_zh: "“KimJEN”公开韩国多所大学数据：S2W 在文件中发现 ARTEX 和 Prtseek 痕迹，行为者否认使用 ARTEX，其关联者称痕迹是故意留下的"
title_ja: "「KimJEN」が韓国の大学のデータを公開　S2Wはファイル内にARTEXとPrtseekの痕跡を確認、本人はARTEXの使用を否定し、関係者は痕跡を意図的に残したと主張"
title_ko: "'KimJEN', 국내 대학 데이터 유포… S2W는 파일에서 ARTEX·Prtseek 흔적 확인, 당사자는 ARTEX 사용 부인하고 관계자는 흔적을 일부러 심었다고 주장"
title_de: "„KimJEN“ veröffentlicht Daten südkoreanischer Universitäten: S2W findet Spuren von ARTEX und Prtseek in den Dateien, der Akteur bestreitet den Einsatz von ARTEX, und eine Kontaktperson nennt die Spuren absichtlich platziert"
title_fr: "« KimJEN » publie des données d'universités sud-coréennes : S2W relève des traces d'ARTEX et de Prtseek dans les fichiers, l'acteur nie avoir utilisé ARTEX et une personne liée affirme que ces traces ont été placées exprès"
title_es: "«KimJEN» publica datos de universidades surcoreanas: S2W halla rastros de ARTEX y Prtseek en los archivos, mientras el actor niega haber usado ARTEX y una persona vinculada dice que los rastros se dejaron a propósito"
date: 2026-11-12
date_end: 2026-11-17
date_raw: "2026-11-12→17 (period of KimJEN's postings analysed by S2W; several universities date their leaks to 2026-11-14); D4rkn3ttz analysis reported 2026-11-17; S2W report 2026-11-18; Education Ministry figures released 2026-12-02"
date_precision: day

kind: incident
type: [WEAPON, EXFIL]
severity: high
confidence: B
real_harm: true
ai_involvement: disputed

region: [KR]

summary: |
  **From 12 to 17 November 2026 an account called KimJEN claimed on a dark-web forum and on Telegram to have hacked South Korean universities and public bodies, and published files it said were stolen from them.** The security firm S2W analysed the files and found attacks on the Webcash rERP research-administration system at about 20 universities, through a file-read flaw, stolen deployment keys and web shells, and unauthenticated access to the UNIVais accounting system at four. **Whether AI agents did the work is disputed.** S2W found an ARTEX working path and task IDs, a comment from the ARTEX-based tool Prtseek and an intrusion report apparently written by an AI agent, and rates AI-based automation highly likely; the research group D4rkn3ttz independently found ARTEX-related paths but calls them a possibility, not proof. KimJEN denied using ARTEX and said they prefer the CyberStrike hacking agent. A person presenting as a member of the KrrK team linked to the leaks told DailySecu that S2W was mostly wrong and that the traces had been planted. Press outlets matched the published file list to 28 universities, several of which then confirmed leaks, including Dongseoul (5,885 records), Daegu Haany (1,281) and Hallym (947). No source opened proves that KimJEN carried out each of those breaches. Education Ministry data released by a lawmaker on 2 December, 68,644 accounts at 18 of 31 universities under investigation, covers the wider wave and is not this actor's victim count.

summary_zh: |
  **2026 年 11 月 12 日至 17 日，一个名为 KimJEN 的账号在暗网论坛和 Telegram 上声称入侵了韩国多所大学和公共机构，并公开了据称从中窃取的文件。** 安全公司 S2W 分析这些文件后发现，约 20 所大学的 Webcash rERP 科研管理系统遭到攻击，手法包括利用文件读取漏洞、窃取部署密钥和植入 webshell；另有四所大学的 UNIVais 会计系统被未经认证访问。**这些操作是否由 AI agent 完成存在争议。** S2W 发现了 ARTEX 的工作路径和任务编号、基于 ARTEX 的工具 Prtseek 留下的注释，以及一份看似由 AI agent 撰写的入侵报告，认为使用 AI 自动化工具的可能性很高；研究团队 D4rkn3ttz 也独立发现了与 ARTEX 有关的路径，但称这只是可能性，并非确证。KimJEN 否认使用 ARTEX，称自己更喜欢 CyberStrike 黑客 agent。一名自称与泄露有关的 KrrK 团队成员对 DailySecu 说，S2W 的分析大多是错的，痕迹是故意留下的。媒体将公开的文件清单对应到 28 所大学，其中多所随后确认数据泄露，包括东首尔大学（5,885 条）、大邱韩医大学（1,281 条）和翰林大学（947 条）。所查来源均未证明上述每一起入侵都是 KimJEN 所为。一名国会议员 12 月 2 日公布的教育部数据显示，在接受调查的 31 所大学中，有 18 所共泄露 68,644 个账户；该数字涵盖更大范围的一波事件，不是这名行为者的受害者数量。

summary_ja: |
  **2026年11月12日から17日にかけて、KimJENと名乗るアカウントがダークウェブのフォーラムとTelegramで韓国の大学や公共機関をハッキングしたと主張し、盗んだとするファイルを公開した。** セキュリティ企業S2Wがファイルを分析したところ、約20大学のWebcash製研究行政システムrERPに対し、ファイル読み取りの欠陥、窃取した配布用認証鍵、Webシェルを使った攻撃が確認され、4大学では会計システムUNIVaisに認証なしでアクセスされていた。**AIエージェントが実行したかどうかは争いがある。** S2WはARTEXの作業パスとタスクID、ARTEXを基にしたツールPrtseekのコメント、AIエージェントが書いたとみられる侵入報告書を見つけ、AIによる自動化ツールが使われた可能性が高いとみている。研究グループD4rkn3ttzも独自にARTEX関連のパスを見つけたが、確証ではなく可能性だとしている。KimJENはARTEXの使用を否定し、CyberStrikeというハッキングエージェントの方が好みだと述べた。流出に関わるKrrKチームの一員を名乗る人物はDailySecuに対し、S2Wの分析は大部分が誤りで、痕跡は意図的に残したと語った。報道各社は公開されたファイル一覧を28大学と照合し、そのうち複数がその後に流出を認めた。東ソウル大学（5,885件）、大邱韓医大学（1,281件）、翰林大学（947件）などである。これらの侵害のそれぞれがKimJENによるものだと証明する情報源は確認できなかった。12月2日に国会議員が公表した教育部のデータ（調査対象31大学のうち18大学で6万8,644アカウント）は、より広い一連の事案を対象としたもので、この人物による被害件数ではない。

summary_ko: |
  **2026년 11월 12일부터 17일까지 KimJEN이라는 계정이 다크웹 포럼과 텔레그램에서 국내 대학과 공공기관을 해킹했다고 주장하며, 탈취했다는 파일을 공개했다.** 보안기업 S2W는 이 파일을 분석해 약 20개 대학의 웹케시 연구행정통합시스템 rERP가 파일 읽기 취약점, 탈취한 배포용 인증키, 웹셸을 통해 공격받았고, 4개 대학에서는 회계시스템 UNIVais에 인증 없이 접근한 정황을 확인했다. **AI 에이전트가 작업을 수행했는지는 다툼이 있다.** S2W는 ARTEX 작업 경로와 작업 ID, ARTEX 기반 도구 Prtseek의 주석, AI 에이전트가 작성한 것으로 보이는 침투 보고서를 찾아냈고, AI 기반 자동화 도구를 활용했을 가능성이 높다고 봤다. 연구 그룹 다크넷즈(D4rkn3ttz)도 독자적으로 ARTEX 관련 경로를 발견했지만 확증이 아니라 가능성이라고 했다. KimJEN은 ARTEX 사용을 부인하며 CyberStrike 해킹 에이전트를 선호한다고 말했다. 유출과 연관된 KrrK 팀의 일원이라고 밝힌 인물은 데일리시큐에 S2W 분석이 대부분 틀렸고 흔적은 일부러 남겼다고 주장했다. 언론은 공개된 파일 목록을 28개 대학과 대조했으며, 이 가운데 동서울대(5,885건), 대구한의대(1,281건), 한림대(947건) 등 여러 곳이 이후 유출을 확인했다. 확인한 출처 가운데 각 침해가 KimJEN의 소행임을 입증한 것은 없다. 12월 2일 한 국회의원이 공개한 교육부 자료(조사 대상 31개 대학 중 18곳, 6만8,644개 계정)는 더 넓은 범위의 연쇄 사고를 집계한 것으로, 이 행위자의 피해 규모가 아니다.

summary_de: |
  **Vom 12. bis 17. November 2026 behauptete ein Konto namens KimJEN in einem Darkweb-Forum und auf Telegram, südkoreanische Universitäten und öffentliche Stellen gehackt zu haben, und veröffentlichte angeblich dort gestohlene Dateien.** Das Sicherheitsunternehmen S2W wertete die Dateien aus und fand Angriffe auf das Forschungsverwaltungssystem rERP von Webcash an rund 20 Universitäten, und zwar über eine Schwachstelle zum Auslesen von Dateien, gestohlene Deployment-Schlüssel und Webshells, sowie Zugriffe ohne Anmeldung auf das Buchhaltungssystem UNIVais an vier Universitäten. **Ob KI-Agenten die Arbeit erledigten, ist umstritten.** S2W fand einen ARTEX-Arbeitspfad samt Aufgaben-IDs, einen Kommentar des auf ARTEX aufbauenden Werkzeugs Prtseek und einen offenbar von einem KI-Agenten verfassten Einbruchsbericht und hält KI-gestützte Automatisierung für sehr wahrscheinlich; die Forschungsgruppe D4rkn3ttz fand unabhängig davon ARTEX-bezogene Pfade, spricht aber von einer Möglichkeit, nicht von einem Beweis. KimJEN bestritt den Einsatz von ARTEX und gab an, den Hacking-Agenten CyberStrike zu bevorzugen. Eine Person, die sich als Mitglied des mit den Leaks verbundenen Teams KrrK ausgab, sagte DailySecu, S2W liege größtenteils falsch und die Spuren seien absichtlich gelegt worden. Medien ordneten die veröffentlichte Dateiliste 28 Universitäten zu, von denen mehrere danach Datenabflüsse bestätigten, darunter Dongseoul (5.885 Datensätze), Daegu Haany (1.281) und Hallym (947). Keine der geöffneten Quellen belegt, dass KimJEN jeden dieser Einbrüche begangen hat. Die am 2. Dezember von einem Parlamentsmitglied veröffentlichten Zahlen des Bildungsministeriums, 68.644 Konten an 18 von 31 untersuchten Universitäten, betreffen die gesamte Angriffswelle und sind nicht die Opferzahl dieses Akteurs.

summary_fr: |
  **Du 12 au 17 novembre 2026, un compte nommé KimJEN a affirmé, sur un forum du dark web et sur Telegram, avoir piraté des universités et des organismes publics sud-coréens, et a publié des fichiers présentés comme volés.** La société de sécurité S2W a analysé ces fichiers et y a relevé des attaques contre le système de gestion de la recherche rERP de Webcash dans une vingtaine d'universités, au moyen d'une faille de lecture de fichiers, de clés de déploiement volées et de web shells, ainsi que des accès sans authentification au système comptable UNIVais dans quatre universités. **Le rôle d'agents IA est contesté.** S2W a trouvé un chemin de travail et des identifiants de tâches ARTEX, un commentaire de Prtseek, outil fondé sur ARTEX, et un rapport d'intrusion apparemment rédigé par un agent IA, et juge très probable le recours à une automatisation par IA ; le groupe de recherche D4rkn3ttz a trouvé de son côté des chemins liés à ARTEX, mais parle d'une possibilité et non d'une preuve. KimJEN a nié avoir utilisé ARTEX et dit préférer l'agent de piratage CyberStrike. Une personne se présentant comme membre de l'équipe KrrK, liée aux fuites, a déclaré à DailySecu que S2W se trompait pour l'essentiel et que les traces avaient été laissées exprès. La presse a rapproché la liste des fichiers publiés de 28 universités, dont plusieurs ont ensuite confirmé des fuites, notamment Dongseoul (5 885 enregistrements), Daegu Haany (1 281) et Hallym (947). Aucune source consultée ne prouve que KimJEN soit l'auteur de chacune de ces intrusions. Les données du ministère de l'Éducation publiées par un parlementaire le 2 décembre, soit 68 644 comptes dans 18 des 31 universités examinées, portent sur l'ensemble de la vague et ne correspondent pas au nombre de victimes de cet acteur.

summary_es: |
  **Del 12 al 17 de noviembre de 2026, una cuenta llamada KimJEN afirmó en un foro de la dark web y en Telegram haber hackeado universidades y organismos públicos surcoreanos, y publicó archivos supuestamente robados.** La empresa de seguridad S2W analizó los archivos y encontró ataques contra el sistema de gestión de la investigación rERP de Webcash en unas 20 universidades, mediante un fallo de lectura de archivos, claves de despliegue robadas y web shells, además de accesos sin autenticación al sistema contable UNIVais en cuatro. **Está en disputa si el trabajo lo hicieron agentes de IA.** S2W halló una ruta de trabajo e identificadores de tareas de ARTEX, un comentario de Prtseek, herramienta basada en ARTEX, y un informe de intrusión al parecer redactado por un agente de IA, y considera muy probable el uso de automatización con IA; el grupo de investigación D4rkn3ttz encontró por su cuenta rutas relacionadas con ARTEX, pero habla de una posibilidad, no de una prueba. KimJEN negó haber usado ARTEX y dijo que prefiere el agente de hacking CyberStrike. Una persona que se presentó como miembro del equipo KrrK, vinculado a las filtraciones, dijo a DailySecu que S2W se equivocaba en su mayor parte y que los rastros se habían dejado a propósito. La prensa cotejó la lista de archivos publicados con 28 universidades, varias de las cuales confirmaron después filtraciones, entre ellas Dongseoul (5.885 registros), Daegu Haany (1.281) y Hallym (947). Ninguna fuente consultada prueba que KimJEN cometiera cada una de esas intrusiones. Los datos del Ministerio de Educación difundidos por un parlamentario el 2 de diciembre, 68.644 cuentas en 18 de las 31 universidades investigadas, abarcan la oleada en su conjunto y no son el número de víctimas de este actor.

sources:
  - url: https://s2w.inc/en/resources/1168
    label: "S2W: A Threat Actor Targeting South Korean Education: @KimJEN (2026-11-18; English and Korean editions)"
  - url: https://www.boannews.com/news/articleView.html?idxno=147326
    label: "Boannews: serial hacking of 28 universities, with the D4rkn3ttz analysis (2026-11-17, in Korean)"
  - url: https://www.boannews.com/news/articleView.html?idxno=147469
    label: "Boannews: what the rERP hacking means for research networks (2026-11-23, in Korean)"
  - url: https://supple.kr/news/cmwqze26jro66kwp8ol13496l
    label: "Yonhap, carried by Supple: traces of AI tools linked to a Chinese hacking community (2026-11-22, in Korean)"
  - url: https://byline.network/2026/11/19-688/
    label: "Byline Network: hacking spreads to universities (2026-11-19, in Korean)"
  - url: https://www.dailysecu.com/news/articleView.html?idxno=209522
    label: "DailySecu: forum post claims data of 31 Korean universities (2026-11-15, in Korean)"
  - url: https://www.dailysecu.com/news/articleView.html?idxno=209539
    label: "DailySecu: Kangwon and Daegu Haany report leaks at the same minute (2026-11-16, in Korean)"
  - url: https://www.dailysecu.com/news/articleView.html?idxno=209544
    label: "DailySecu: Dongseoul University confirms 5,885 leaked staff records (2026-11-16, in Korean)"
  - url: https://www.dailysecu.com/news/articleView.html?idxno=209552
    label: "DailySecu: Hallym, Sookmyung, Hankyong and other universities report breaches (2026-11-16, in Korean)"
  - url: https://www.dailysecu.com/news/articleView.html?idxno=209555
    label: "DailySecu: first interview with a self-described team member (2026-11-17; interview held 2026-11-16, in Korean)"
  - url: https://www.dailysecu.com/news/articleView.html?idxno=209699
    label: "DailySecu: second interview, claiming the traces were planted (2026-11-24; interview held 2026-11-22, in Korean)"
  - url: https://mbiz.heraldcorp.com/article/10956937
    label: "The Herald Business: 68,644 accounts exposed at 18 universities, lawmaker says (2026-12-02)"
disputed: true
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.45"
---

# 'KimJEN' leaks data from South Korean universities: S2W finds ARTEX and Prtseek traces in the files, while the actor denies using ARTEX and an associate says the traces were planted

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: B](https://img.shields.io/badge/confidence-B-2359A8?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: disputed](https://img.shields.io/badge/AI_involvement-disputed-D1394B?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

> [!WARNING]
> **AI involvement is disputed.** S2W says the leaked files show that ARTEX was used, contrary to the actor's denial, and rates the use of AI-based automation as highly likely. KimJEN denies using ARTEX. A person presenting as a member of the KrrK team says the traces were planted on purpose, but did not say which files were altered. D4rkn3ttz, which also examined the files, calls the ARTEX link a possibility rather than proof. The accounts are kept side by side below; do not cite any one of them alone.
> **Attribution of individual breaches is not established.** Universities on the published list have confirmed leaks, but no source opened proves that KimJEN carried out each of them.

## Summary

**From 12 to 17 November 2026 an account called KimJEN claimed on a dark-web forum and on Telegram to have hacked South Korean universities and public bodies, and published files it said were stolen from them.** The security firm S2W analysed the files and found attacks on the Webcash rERP research-administration system at about 20 universities, through a file-read flaw, stolen deployment keys and web shells, and unauthenticated access to the UNIVais accounting system at four. **Whether AI agents did the work is disputed.** S2W found an ARTEX working path and task IDs, a comment from the ARTEX-based tool Prtseek and an intrusion report apparently written by an AI agent, and rates AI-based automation highly likely; the research group D4rkn3ttz independently found ARTEX-related paths but calls them a possibility, not proof. KimJEN denied using ARTEX and said they prefer the CyberStrike hacking agent. A person presenting as a member of the KrrK team linked to the leaks told DailySecu that S2W was mostly wrong and that the traces had been planted. Press outlets matched the published file list to 28 universities, several of which then confirmed leaks, including Dongseoul (5,885 records), Daegu Haany (1,281) and Hallym (947). No source opened proves that KimJEN carried out each of those breaches. Education Ministry data released by a lawmaker on 2 December, 68,644 accounts at 18 of 31 universities under investigation, covers the wider wave and is not this actor's victim count.

## Attack chain

```mermaid
flowchart LR
    A["Externally reachable university systems:<br/>rERP at about 20 universities,<br/>UNIVais at four, others"]:::entry
    B["File-read flaw, stolen deployment keys<br/>and web shells, or access without login<br/>(S2W's reconstruction)"]:::step
    C["<i>Disputed:</i> ARTEX or another AI agent<br/>automates reconnaissance, collection<br/>and checking of results"]:::step
    D["User, account and staff data published<br/>on Telegram; university<br/>web pages defaced"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**What was published.** S2W's report of 18 November 2026 says KimJEN joined the forum on 27 October, a day after the Telegram channel was opened, and began posting claims and data on 12 November. By 17 November the account had posted 10 forum threads about South Korea. It claimed access to about 100 universities, which S2W could not confirm. DailySecu found that a post titled as the data of 31 Korean universities listed domains belonging to 28. The defaced pages carried the attacker name KrrK.

**How the systems were entered.** S2W reconstructs three routes from the files:

- **rERP, about 20 universities:** an arbitrary-file-read flaw gave up remote-deployment keys and web-server configuration; the attacker authenticated with the stolen key, installed a web shell, and collected user lists, departments and permission groups. Some pages were defaced.
- **UNIVais, four universities:** a server interface that could be called without authentication returned login accounts, user information, bank account information and login history.
- **"University A":** a test page for running SQL had been left on a production server, and the attacker also logged in to the groupware as admin by means S2W could not determine.

D4rkn3ttz describes a different technique for rERP: repeated calls to normal lookup functions with previously stolen sessions and accounts. It found rERP data in the folders of 17 universities. Boannews notes that neither analysis established a flaw in the rERP product itself or a breach of its vendor. Hallym University, for its part, said an outsider had entered a server of the company that manages its system.

**The evidence for AI.** S2W lists:

- the working path and two task IDs of ARTEX, an open-source penetration-testing framework driven by a large language model, in the university archive;
- a Chinese comment in a defacement page saying Prtseek is only for learning and authorised use. S2W describes Prtseek as an ARTEX-based tool;
- an intrusion report that appears to have been written by an agent and is marked "Engagement: authorised CTF". This report concerns a public portal, not a university, and came in an archive labelled as police data. DailySecu says the actor later corrected that label, saying the files came from a tourism site;
- a record that a job stopped when its execution budget ran out, and notes that appear to summarise decisions made during the intrusion.

S2W concludes that there is "a high likelihood of utilizing AI-based attack automation tools". It cautions that the Chinese text may have been generated by ARTEX and does not identify the attacker's nationality or language. Yonhap reports that S2W found no evidence that a Chinese hacking-community user who helped develop Prtseek took part.

**The other side.** S2W reports that KimJEN denied using ARTEX, saying law enforcement monitors it, and said they prefer the CyberStrike hacking agent. That is a denial of one tool, not of AI agents in general. On 16 November a person who contacted DailySecu as a member of the team said AI tools help with hacking but answered "no comment" when asked whether CyberStrikeAI had been used. On 22 November the same contact, using the name Samantha Sage, said of the S2W report that it was "mostly wrong" and that "the traces were left on purpose", describing attack reports in several languages placed in the leaked data to confuse analysts. They did not say which files were altered. DailySecu notes that this claim may itself be an attempt to undermine the analysis, and that there is no basis for treating KimJEN, KrrK and Samantha Sage as one person.

**Independent check.** D4rkn3ttz examined the published archive separately and found directory and input/output path strings related to ARTEX in Python code, and mentions of Prtseek. Its representative told Boannews that this was a possibility "rather than confirmation that these tools were used", and that it was too early to trust all of the data as genuine.

**Confirmed harm.** Several universities on the list published their own notices. Dongseoul reported 5,885 staff records taken from its portal on 14 November, including encrypted resident registration numbers; Daegu Haany 1,281 records, Hallym 947 and Hankyong National 772 from research-administration systems. Kangwon, Daegu Haany and Hankyong all gave the same time, 06:22 on 14 November. Inje reported 24,011 records after an attack on a course server; DailySecu saw an archive named after an Inje course site on the Telegram channel on 12 November, the day before the university's notice. DailySecu and Byline both say that a direct link between the individual breaches and KimJEN is unconfirmed, and S2W's report does not name the universities.

**Sale of the data.** S2W says the files were released with no sales terms and that KimJEN claimed to act for fun. In the second DailySecu interview the contact claimed the student data had been sold for the USDT cryptocurrency. They showed no wallet or transaction, and the claim is unverified.

**Context, not this actor's count.** Ministry of Education data released by a lawmaker's office on 2 December put the leak at 68,644 accounts at 18 of 31 universities under investigation, led by Inje (24,011), Pusan National (12,170) and Chungnam National (7,331). The article does not mention KimJEN or attribute the total to any actor.

**What is not known.** Who is behind the accounts; how much was done by a person and how much by an agent; whether any trace was altered; and the full number of universities and people affected. No arrest was found in the sources.

**How it is graded.** `incident`: universities have confirmed leaks and stolen files were published. `WEAPON` rests on the disputed finding that an agentic tool was used against the universities; `EXFIL` because data was taken out and published. `high`: confirmed damage at several universities, but mostly hundreds to a few thousand records each, with the link to a single actor unproven, so not `critical`. `confidence: B`: a security firm's first-hand analysis of the files, a second group's separate look at them, and press reports of the universities' notices. `ai_involvement: disputed` rather than `unverified`: `unverified` is for cases where no AI can be found in the primary sources, whereas here the primary source reports specific artifacts and the other side contests them.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | S2W: A Threat Actor Targeting South Korean Education: @KimJEN (2026-11-18; English and Korean editions) | <https://s2w.inc/en/resources/1168> |
| 2 | Boannews: serial hacking of 28 universities, with the D4rkn3ttz analysis (2026-11-17, in Korean) | <https://www.boannews.com/news/articleView.html?idxno=147326> |
| 3 | Boannews: what the rERP hacking means for research networks (2026-11-23, in Korean) | <https://www.boannews.com/news/articleView.html?idxno=147469> |
| 4 | Yonhap, carried by Supple: traces of AI tools linked to a Chinese hacking community (2026-11-22, in Korean) | <https://supple.kr/news/cmwqze26jro66kwp8ol13496l> |
| 5 | Byline Network: hacking spreads to universities (2026-11-19, in Korean) | <https://byline.network/2026/11/19-688/> |
| 6 | DailySecu: forum post claims data of 31 Korean universities (2026-11-15, in Korean) | <https://www.dailysecu.com/news/articleView.html?idxno=209522> |
| 7 | DailySecu: Kangwon and Daegu Haany report leaks at the same minute (2026-11-16, in Korean) | <https://www.dailysecu.com/news/articleView.html?idxno=209539> |
| 8 | DailySecu: Dongseoul University confirms 5,885 leaked staff records (2026-11-16, in Korean) | <https://www.dailysecu.com/news/articleView.html?idxno=209544> |
| 9 | DailySecu: Hallym, Sookmyung, Hankyong and other universities report breaches (2026-11-16, in Korean) | <https://www.dailysecu.com/news/articleView.html?idxno=209552> |
| 10 | DailySecu: first interview with a self-described team member (2026-11-17; interview held 2026-11-16, in Korean) | <https://www.dailysecu.com/news/articleView.html?idxno=209555> |
| 11 | DailySecu: second interview, claiming the traces were planted (2026-11-24; interview held 2026-11-22, in Korean) | <https://www.dailysecu.com/news/articleView.html?idxno=209699> |
| 12 | The Herald Business: 68,644 accounts exposed at 18 universities, lawmaker says (2026-12-02) | <https://mbiz.heraldcorp.com/article/10956937> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-11-12` → `2026-11-17` (raw: 2026-11-12→17 (period of KimJEN's postings analysed by S2W; several universities date their leaks to 2026-11-14); D4rkn3ttz analysis reported 2026-11-17; S2W report 2026-11-18; Education Ministry figures released 2026-12-02, precision `day`) |
| Kind | Real incident `incident` |
| Type | [`WEAPON`](../../taxonomy/types.md#weapon) [`EXFIL`](../../taxonomy/types.md#exfil) |
| Severity | **High** `high` |
| Confidence | **B** — S2W's analysis of the leaked files, a separate examination by D4rkn3ttz and press reports of the universities' notices |
| Real harm | Yes — several universities on the published list confirmed leaks; the link between each breach and KimJEN is unproven |
| AI involvement | Disputed `disputed` — S2W reports ARTEX and Prtseek traces; KimJEN denies using ARTEX, and a self-described team member says the traces were planted |
| Region | [South Korea](../../regions/kr.md) |
| Archive ID | `2026-11-12-kimjen-korean-universities-artex-prtseek` |

<sub>**Why this classification:** Stolen university data was published (`EXFIL`), and the leaked files contain artifacts of an agentic attack tool (`WEAPON`, disputed), hence `incident` and `real_harm: true`. `high`: several confirmed victims with limited records each and no proven single actor. `confidence: B`: research-firm analysis and press reports. `disputed: true`: the researchers and the actor's side give conflicting accounts of the AI evidence. The ministry's 68,644 accounts are context only. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Offensive AI capability evolution](../../topics/offensive-ai.md)

**Related records:**

- `2026-11-02` [CyberStrikeAI in the wild: an LLM-orchestrated intrusion reaches domain admin at education targets in Latin America and Africa](2026-11-02-cyberstrikeai-education-latam-africa.md)<br>  <sub>Another agentic framework used against education targets; no link to this actor is reported</sub>
- `2026-08-31` [Seoul police arrest seven over the hacking and extortion of about 90 South Korean organisations](../2026-08/2026-08-31-seoul-police-artex-90-organisations-extortion.md)<br>  <sub>An earlier South Korean case in which police confirmed AI tool use; no link to this one is reported</sub>
- `2026-10-06` [An open-source agentic pen-test tool (ARTEX) is tied to breaches at seven South Korean banks](../2026-10/2026-10-06-artex-ai-south-korea-banks.md)<br>  <sub>Same tool and country, separate case; no source says the same actor was involved</sub>

---

[← 2026-11 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-11/2026-11-12-kimjen-korean-universities-artex-prtseek.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
