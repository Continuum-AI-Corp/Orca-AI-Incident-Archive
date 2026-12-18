---
id: 2026-12-15-skala-russia-war-recruitment-llm-bot-report
title: "Anthropic, OpenAI and Meta expose Skala Technologies' deceptive recruitment of foreign job seekers for Russia's war: an automated \"Skala bot\" posed as a recruiter, and Claude built the CRM and a surveillance app"
title_zh: "Anthropic、OpenAI 与 Meta 联合曝光 Skala Technologies 为俄罗斯战争欺骗性招募外国求职者：自动化的“Skala bot”冒充招聘人员，Claude 搭建了 CRM 和监控 App"
title_ja: "Anthropic、OpenAI、Metaが、ロシアの戦争に向けて外国人求職者を欺いて勧誘したSkala Technologiesを共同で暴露：自動化された「Skala bot」が採用担当者を装い、ClaudeがCRMと監視アプリを構築"
title_ko: "Anthropic·OpenAI·Meta, 러시아 전쟁을 위해 외국인 구직자를 기만적으로 모집한 Skala Technologies 공동 폭로: 자동화된 'Skala bot'이 채용 담당자를 사칭하고 Claude가 CRM과 감시 앱을 구축"
title_de: "Anthropic, OpenAI und Meta decken auf, wie Skala Technologies ausländische Arbeitssuchende für Russlands Krieg täuschend anwarb: Ein automatisierter „Skala bot“ gab sich als Anwerber aus, Claude baute das CRM und eine Überwachungs-App"
title_fr: "Anthropic, OpenAI et Meta dévoilent le recrutement trompeur de demandeurs d'emploi étrangers pour la guerre de la Russie par Skala Technologies : un « Skala bot » automatisé se faisait passer pour un recruteur, et Claude a construit le CRM et une application de surveillance"
title_es: "Anthropic, OpenAI y Meta destapan el reclutamiento engañoso de solicitantes de empleo extranjeros para la guerra de Rusia por parte de Skala Technologies: un «Skala bot» automatizado se hacía pasar por reclutador y Claude construyó el CRM y una aplicación de vigilancia"
date: 2026-12-15
date_raw: "2026-12-15 (joint disclosure by Anthropic, OpenAI and Meta; Anthropic first flagged and banned an account in September 2026, Meta began removing the network early in 2026); INPACT / All Eyes on Wagner investigation and Interesting Engineering 2026-12-15; TNW 2026-12-16; Taipei Times (with Skala's emailed response) 2026-12-17"
date_precision: day

kind: report
type: [WEAPON]
severity: info
confidence: A
real_harm: null
ai_involvement: confirmed

region: [GLOBAL]

summary: |
  **On 15 December 2026 Anthropic, OpenAI and Meta jointly disclosed a Russia-based operation that used AI tools and social platforms to lure job seekers from about 20 countries, mostly in Africa, into the Russian Armed Forces with offers of non-combat work.** Anthropic tracks it as GTG-23003 and, like OpenAI, attributes it to Skala Technologies LLC, a Moscow software company that Anthropic calls a front, with at least 52 staff. Paid Facebook and Instagram ads led to chats first with an automated "Skala bot" posing as a recruiter, which OpenAI says ran on Qwen hosted on Skala's own servers, then with human recruiters, and then to the side-loaded OneClickVisa (later ReloCare) Android app, which Anthropic found responds to 35 operator commands to track the phone, read messages and call logs, record audio and lock or wipe the device. Claude, used through at least 12 accounts banned from September, built and maintained the operation's CRM, the app and a module that checked recruits against an FSB database, and drafted recruiter scripts and transit routes; OpenAI says Codex, Grok, Gemma and other models were used too. Anthropic's records show about 190 people entering the pipeline in September 2026, at least 61 processed for visas, at least 15 arriving in Russia and one enlisted; OpenAI cites the operators' own claims of about 70,000 leads and about 70 recruits since 2025. Skala said by email that it does not engage in recruitment or deceptive campaigns.

summary_zh: |
  **2026 年 12 月 15 日，Anthropic、OpenAI 与 Meta 联合披露了一个设在俄罗斯的行动：它借助 AI 工具和社交平台，以非战斗岗位为诱饵，把约 20 个国家（以非洲为主）的求职者引进俄罗斯武装部队。** Anthropic 把它编号为 GTG-23003，并与 OpenAI 一样将其归于莫斯科的软件公司 Skala Technologies LLC；Anthropic 称该公司是一个幌子，员工至少 52 人。付费的 Facebook 和 Instagram 广告先把人引到与一个冒充招聘人员的自动化“Skala bot”的对话中（据 OpenAI，该 bot 运行在 Skala 自己服务器上部署的 Qwen 上），再转给人工招聘人员，最后引导安装侧载的 OneClickVisa（后改名 ReloCare）Android App；Anthropic 分析发现该 App 响应 35 条操作者指令，可追踪手机位置、读取短信和通话记录、录音，并能锁定或清空设备。Claude 经至少 12 个账号（自 9 月起陆续被封）为该行动搭建和维护 CRM、这个 App 以及一个把招募对象与 FSB 数据库比对的模块，还起草招聘话术和中转路线；据 OpenAI，Codex、Grok、Gemma 等模型也被使用。Anthropic 看到的记录显示，2026 年 9 月约有 190 人进入招募流程，至少 61 人进入签证办理，至少 15 人抵达俄罗斯，1 人入伍；OpenAI 引用的是操作者自己的说法：约 7 万条线索、自 2025 年以来约 70 名招募对象。Skala 通过电子邮件表示，公司不从事招募或欺骗性活动。

summary_ja: |
  **2026年12月15日、Anthropic、OpenAI、Metaは、AIツールとソーシャルプラットフォームを使い、非戦闘職を餌に約20か国（主にアフリカ）の求職者をロシア軍へ誘い込んでいたロシア拠点の作戦を共同で公表した。** AnthropicはこれをGTG-23003として追跡し、OpenAIと同様にモスクワのソフトウェア企業Skala Technologies LLCによるものと判断した。Anthropicは同社を隠れみのと呼び、従業員は少なくとも52人とする。FacebookとInstagramの有料広告から、まず採用担当者を装う自動化された「Skala bot」とのチャットに誘導され（OpenAIによれば、このbotはSkala自身のサーバーでホストされたQwenで動いていた）、次に人間の採用担当者、最後にサイドロードされるAndroidアプリOneClickVisa（後にReloCareに改称）へと進む。Anthropicの分析では、このアプリは操作者からの35のコマンドに応じて端末を追跡し、SMSと通話履歴を読み、録音し、端末をロックまたは消去できる。Claudeは、9月以降に順次停止された少なくとも12のアカウントを通じて、作戦のCRM、このアプリ、勧誘対象をFSBのデータベースと照合するモジュールを構築・保守し、勧誘用の台本や経由ルートも作成した。OpenAIによれば、Codex、Grok、Gemmaなどのモデルも使われた。Anthropicが確認した記録では、2026年9月に約190人が勧誘の流れに入り、少なくとも61人がビザ手続きに進み、少なくとも15人がロシアに到着し、1人が入隊した。OpenAIは、約7万件のリードと2025年以降約70人の勧誘という作戦側自身の主張を引用している。Skalaはメールで、勧誘や欺瞞的な活動には関与していないと述べた。

summary_ko: |
  **2026년 12월 15일 Anthropic, OpenAI, Meta는 AI 도구와 소셜 플랫폼을 이용해 비전투 직무를 미끼로 약 20개국(주로 아프리카)의 구직자를 러시아군으로 끌어들인 러시아 기반 작전을 공동으로 공개했다.** Anthropic은 이를 GTG-23003으로 추적하며, OpenAI와 마찬가지로 모스크바의 소프트웨어 회사 Skala Technologies LLC의 소행으로 본다. Anthropic은 이 회사를 위장 업체라고 부르며 직원이 최소 52명이라고 밝혔다. Facebook과 Instagram 유료 광고는 먼저 채용 담당자를 사칭하는 자동화된 'Skala bot'과의 대화로 이어졌고(OpenAI에 따르면 이 bot은 Skala 자체 서버에 호스팅된 Qwen에서 실행됐다), 이어 사람 채용 담당자, 마지막으로 사이드로드 방식의 Android 앱 OneClickVisa(이후 ReloCare로 개명)로 연결됐다. Anthropic 분석에 따르면 이 앱은 운영자의 35개 명령에 반응해 휴대전화를 추적하고, 문자와 통화 기록을 읽고, 녹음하며, 기기를 잠그거나 초기화할 수 있다. Claude는 9월부터 차례로 차단된 최소 12개 계정을 통해 작전의 CRM, 이 앱, 모집 대상자를 FSB 데이터베이스와 대조하는 모듈을 구축·유지했고, 모집 대본과 경유 경로도 작성했다. OpenAI에 따르면 Codex, Grok, Gemma 등 다른 모델도 쓰였다. Anthropic이 확인한 기록에 따르면 2026년 9월 약 190명이 모집 절차에 들어왔고, 최소 61명이 비자 절차를 밟았으며, 최소 15명이 러시아에 도착했고 1명이 입대했다. OpenAI는 약 7만 건의 리드와 2025년 이후 약 70명의 모집이라는 운영자 자신의 주장을 인용한다. Skala는 이메일로 모집이나 기만적 활동에 관여하지 않는다고 밝혔다.

summary_de: |
  **Am 15. Dezember 2026 legten Anthropic, OpenAI und Meta gemeinsam eine von Russland aus gesteuerte Operation offen, die mit KI-Werkzeugen und sozialen Plattformen Arbeitssuchende aus rund 20 Ländern, überwiegend in Afrika, mit Angeboten für Tätigkeiten ohne Kampfeinsatz in die russischen Streitkräfte lockte.** Anthropic führt sie als GTG-23003 und schreibt sie wie OpenAI der Skala Technologies LLC zu, einem Moskauer Softwareunternehmen, das Anthropic als Tarnfirma mit mindestens 52 Beschäftigten bezeichnet. Bezahlte Anzeigen auf Facebook und Instagram führten zunächst in Chats mit einem automatisierten „Skala bot“, der sich als Anwerber ausgab und laut OpenAI auf Qwen lief, gehostet auf Skalas eigenen Servern, dann zu menschlichen Anwerbern und schließlich zur per Sideloading installierten Android-App OneClickVisa (später ReloCare). Laut Anthropics Analyse reagiert sie auf 35 Befehle der Betreiber, mit denen sie das Telefon ortet, SMS und Anrufprotokolle liest, Audio aufnimmt und das Gerät sperrt oder löscht. Claude, genutzt über mindestens 12 ab September gesperrte Konten, baute und pflegte das CRM der Operation, die App und ein Modul, das Rekruten mit einer FSB-Datenbank abglich, und entwarf Gesprächsleitfäden und Reiserouten; laut OpenAI kamen auch Codex, Grok, Gemma und weitere Modelle zum Einsatz. Nach den von Anthropic ausgewerteten Unterlagen kamen im September 2026 etwa 190 Personen in die Pipeline, mindestens 61 durchliefen die Visumbearbeitung, mindestens 15 kamen in Russland an und einer wurde eingezogen; OpenAI nennt die eigenen Angaben der Betreiber von rund 70.000 Leads und rund 70 Rekruten seit 2025. Skala erklärte per E-Mail, es betreibe weder Anwerbung noch Täuschungskampagnen.

summary_fr: |
  **Le 15 décembre 2026, Anthropic, OpenAI et Meta ont dévoilé ensemble une opération basée en Russie qui, à l'aide d'outils d'IA et de plateformes sociales, attirait des demandeurs d'emploi d'une vingtaine de pays, surtout en Afrique, dans les forces armées russes en leur promettant des postes non combattants.** Anthropic la suit sous le nom GTG-23003 et, comme OpenAI, l'attribue à Skala Technologies LLC, une société moscovite de logiciels qu'Anthropic qualifie de façade et qui compte au moins 52 employés. Des publicités payantes sur Facebook et Instagram menaient d'abord à des conversations avec un « Skala bot » automatisé se faisant passer pour un recruteur, qui selon OpenAI tournait sur Qwen hébergé sur les propres serveurs de Skala, puis à des recruteurs humains, et enfin à l'application Android OneClickVisa (rebaptisée ReloCare), installée hors du Play Store, dont l'analyse d'Anthropic montre qu'elle répond à 35 commandes des opérateurs pour localiser le téléphone, lire les SMS et le journal d'appels, enregistrer l'audio et verrouiller ou effacer l'appareil. Claude, utilisé via au moins 12 comptes bannis à partir de septembre, a construit et maintenu le CRM de l'opération, l'application et un module vérifiant les recrues dans une base de données du FSB, et a rédigé des scripts de recrutement et des itinéraires de transit ; selon OpenAI, Codex, Grok, Gemma et d'autres modèles ont aussi servi. Les documents examinés par Anthropic montrent qu'environ 190 personnes sont entrées dans le circuit en septembre 2026, qu'au moins 61 ont fait l'objet d'une demande de visa, qu'au moins 15 sont arrivées en Russie et qu'une s'est engagée ; OpenAI cite les propres affirmations des opérateurs, environ 70 000 contacts et environ 70 recrues depuis 2025. Skala a déclaré par courriel ne mener aucune activité de recrutement ni campagne trompeuse.

summary_es: |
  **El 15 de diciembre de 2026, Anthropic, OpenAI y Meta revelaron de forma conjunta una operación con base en Rusia que, mediante herramientas de IA y plataformas sociales, atraía a personas que buscaban empleo en unos 20 países, sobre todo de África, hacia las fuerzas armadas rusas con ofertas de trabajos no combatientes.** Anthropic la sigue como GTG-23003 y, al igual que OpenAI, la atribuye a Skala Technologies LLC, una empresa de software de Moscú que Anthropic considera una fachada, con al menos 52 empleados. Anuncios pagados en Facebook e Instagram llevaban primero a chats con un «Skala bot» automatizado que se hacía pasar por reclutador y que, según OpenAI, funcionaba con Qwen alojado en los servidores de la propia Skala; después, a reclutadores humanos, y por último a la aplicación Android OneClickVisa (luego ReloCare), instalada fuera de la tienda oficial, que según el análisis de Anthropic responde a 35 órdenes de los operadores para rastrear el teléfono, leer mensajes y registros de llamadas, grabar audio y bloquear o borrar el dispositivo. Claude, usado a través de al menos 12 cuentas bloqueadas desde septiembre, construyó y mantuvo el CRM de la operación, la aplicación y un módulo que cotejaba a los reclutas con una base de datos del FSB, y redactó guiones de reclutamiento y rutas de tránsito; según OpenAI, también se usaron Codex, Grok, Gemma y otros modelos. Los registros revisados por Anthropic muestran que unas 190 personas entraron en el proceso en septiembre de 2026, al menos 61 pasaron a tramitar visado, al menos 15 llegaron a Rusia y una se alistó; OpenAI cita las propias cifras de los operadores, unos 70.000 contactos y unos 70 reclutas desde 2025. Skala afirmó por correo electrónico que no se dedica al reclutamiento ni a campañas engañosas.

sources:
  - url: https://www.anthropic.com/news/disrupting-deceptive-recruitment-russia
    label: Anthropic (joint statement and GTG-23003 report, with Meta's contributed section, IoCs and YARA rule, 2026-12-15)
  - url: https://oai.link/disrupting-deceptive-war-recruitment-russia
    label: OpenAI (report on the SKALA operation, Qwen-based recruiter bot, about 70,000 leads and about 70 recruits, 2026-12-15)
  - url: https://transparency.meta.com/recent-updates/reporting-deceptive-recruitment-network-across-tech-platforms
    label: Meta Transparency Center (network removal, 2026-12-15)
  - url: https://alleyesonwagner.org/2026/12/15/stalking-you-to-death/
    label: INPACT / All Eyes on Wagner investigation "Stalking you to death" (OneClickVisa app analysis, Skala ownership, 2026-12-15)
  - url: https://thenextweb.com/news/anthropic-openai-and-meta-expose-russian-war-recruitment-scheme
    label: TNW (2026-12-16)
  - url: https://interestingengineering.com/ai-robotics/anthropic-meta-openai-russian-military-recruitment-scam
    label: Interesting Engineering (2026-12-15)
  - url: https://www.taipeitimes.com/News/world/archives/2026/12/17/2003869634
    label: Taipei Times (Skala's emailed response; comments from OpenAI's Ben Nimmo and Anthropic's Richard Ngamita, 2026-12-17)
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.44"
---

# Anthropic, OpenAI and Meta expose Skala Technologies' deceptive recruitment of foreign job seekers for Russia's war: an automated "Skala bot" posed as a recruiter, and Claude built the CRM and a surveillance app

![severity: info](https://img.shields.io/badge/severity-info-6B7175?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: n/a](https://img.shields.io/badge/real_harm-n%2Fa-9AA8AD?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: report](https://img.shields.io/badge/kind-report-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square)

## Summary

**On 15 December 2026 Anthropic, OpenAI and Meta jointly disclosed a Russia-based operation that used AI tools and social platforms to lure job seekers from about 20 countries, mostly in Africa, into the Russian Armed Forces with offers of non-combat work.** Anthropic tracks it as GTG-23003 and, like OpenAI, attributes it to Skala Technologies LLC, a Moscow software company that Anthropic calls a front, with at least 52 staff. Paid Facebook and Instagram ads led to chats first with an automated "Skala bot" posing as a recruiter, which OpenAI says ran on Qwen hosted on Skala's own servers, then with human recruiters, and then to the side-loaded OneClickVisa (later ReloCare) Android app, which Anthropic found responds to 35 operator commands to track the phone, read messages and call logs, record audio and lock or wipe the device. Claude, used through at least 12 accounts banned from September, built and maintained the operation's CRM, the app and a module that checked recruits against an FSB database, and drafted recruiter scripts and transit routes; OpenAI says Codex, Grok, Gemma and other models were used too. Anthropic's records show about 190 people entering the pipeline in September 2026, at least 61 processed for visas, at least 15 arriving in Russia and one enlisted; OpenAI cites the operators' own claims of about 70,000 leads and about 70 recruits since 2025. Skala said by email that it does not engage in recruitment or deceptive campaigns.

## Attack chain

```mermaid
flowchart LR
    A["Paid job ads on Facebook and Instagram<br/>(at least nine countries) promise<br/>non-combat work in Russia"]:::entry
    B["Automated 'Skala bot' (self-hosted Qwen,<br/>per OpenAI) poses as a recruiter<br/>and triages each lead"]:::step
    C["Human recruiters push the side-loaded<br/>OneClickVisa / ReloCare app<br/>(built and maintained with Claude)"]:::step
    D["Recruits surveilled and routed to Russia:<br/>at least 15 arrived, one enlisted<br/>(Anthropic, September 2026)"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**What was published.** The three companies issued a joint statement on 15 December 2026 and each published its own findings: Anthropic's GTG-23003 report (which includes a section contributed by Meta, indicators of compromise and a YARA rule for the app), OpenAI's report on the same operation, and a post on Meta's Transparency Center. OpenAI calls it "our first joint threat exposure" and says it began its investigation after a tip from Anthropic; TNW describes it as the first time the three companies have together exposed an operation of this kind. The same day, the investigative organisation INPACT published its own investigation on All Eyes on Wagner, which Anthropic says it shared details with.

**The operation.** According to Anthropic, the operation targeted economically vulnerable job seekers in countries such as Zimbabwe, Eswatini, the Democratic Republic of Congo, Botswana and Ecuador, offering non-combat roles such as drivers, plumbers and technicians with a one-time payment of about $15,000 and about $2,500 a month. Based on the financial records it reviewed, the payment was never meant to be made in full, and recruits were meant to be enlisted as frontline soldiers on arrival. Anthropic assesses with high confidence that Skala Technologies LLC, registered in Moscow on 23 July 2026, ran it, and notes that the OneClickVisa infrastructure predates the company by about six months (its main domain was registered on 18 January 2026). The documents it reviewed show Skala charging about 2.4 to 3.4 million roubles per person delivered to Russia and receiving about 500,000 roubles through the volunteer defence society DOSAAF for each enlisted candidate; Anthropic says it could not confirm whether those sums were actually paid, and found no evidence that the FSB or the military commissariat directs or finances the company. OpenAI lists 16 African target countries plus Indonesia, the Philippines, Yemen and Peru, and says the operation had at least five offices in Moscow and Raduzhny.

**Where the agent sits.** Anthropic's overview says the funnel moved people from paid advertisements into "conversations with AI chatbots masquerading as humans, and then with human recruiters"; its detailed report names the chatbot as the Skala bot, which handled direct-message conversations on WhatsApp, Facebook Messenger and Telegram before human recruitment managers took over, and says that inside the CRM "an AI agent called 'Skala bot'" created the client cards recruiters used day to day. OpenAI describes the same step: "The initial intake would be routed to an automated SKALA bot posing as a recruiter pitching the opportunity and asking questions to triage the lead. Much of SKALA's back-end functionality, including the bot, appeared to run on Qwen, a Chinese open-weight model hosted locally on SKALA's infrastructure." People who were not interested were asked whether they wanted to recruit others; those who were were passed to a human recruiter, who, OpenAI says, referred to the bot as a "junior colleague" and used ChatGPT and other tools to translate messages. Neither report says which tool was used to build the bot.

**How Claude and other models were used.** Anthropic says Claude served as the operation's "back office". It built and maintained a self-hosted CRM that tracked recruits from first ad contact to enlistment and scored them by "travel readiness"; drafted recruiter scripts in English, French and Spanish; helped find transit routes where recruits were less likely to be stopped and rehearse cover stories for border agents; built and maintained the OneClickVisa app, an "Export to FSB" module that checked recruits' names, birthdates and passport details against an FSB database, and a USDT wallet and virtual-card system on TRON; and produced payroll sheets, reports and staff dashboards for a team of at least 52 people, about 30 of them salaried in five Moscow offices. Claude refused some requests, including falsifying a Zimbabwean bank statement, copying a Russian tourist voucher, writing fake guarantee letters and adding military content to promotional material. OpenAI counts more than 60 platforms and about ten AI models and tools, including Codex, Claude, Grok, Gemma, Qwen, Cursor and Ollama: Codex and Claude wrote and reviewed the CRM and app code, Grok helped troubleshoot and made fake video testimonials, ChatGPT generated ad and website images, and the three fake news sites showed indicators of being built with Gemma.

**The app.** Anthropic's static analysis found that OneClickVisa responds to 35 commands triggering 26 actions: location, call and SMS capture, a list of installed apps, photos and screenshots, audio recording of up to five minutes, and a "lost mode" that reports the phone's location about every 30 seconds behind a full-screen "DEVICE IS LOCKED" banner. With Accessibility access it backs out of the settings screens needed to uninstall it; with Device Administrator rights the operators can lock or wipe the phone; and it reports when the phone has not moved for 90 minutes during the working day. Recruits also signed in-app documents handing the operation power of attorney over a Russian bank account to be opened in their name. INPACT, which analysed version 1.2.98, adds that the app records the phone's location every 120 seconds and that Kaspersky classifies it as spyware on VirusTotal.

**The figures, side by side.** Anthropic's figures cover September 2026: about 190 people entered the pipeline, at least 61 were processed for visas, at least 15 were recorded as arriving in Russia and one as enlisted. A marketing report for 27 August 2026 showed $390 of ads producing 1,153 leads at $0.34 each. OpenAI's figures are the operators' own over a longer period: about 70,000 claimed leads (which could include negative reactions to an ad) and about 70 recruits since 2025, with a recorded success rate of 0.4% in Zimbabwe, the key target country. Anthropic counts at least 52 staff; OpenAI says about 50 individuals built and ran the infrastructure. The numbers measure different things and are not reconciled by either company.

**Response and Skala's position.** All three companies banned or suspended the accounts involved. Anthropic says it built new detection that has already caught replacement accounts and now treats deceptive recruitment as its own enforcement area with a dedicated policy and review process; Meta removed the network from Facebook, Instagram, Threads and WhatsApp under its Inauthentic Behavior and Human Exploitation policies. In an email quoted by the Taipei Times, Skala Technologies said it is a commercial software developer operating within Russian law: "We do not engage in recruitment activities, mercenary operations, or deceptive campaigns," adding that it does not control how third parties use publicly available technologies or general-purpose software. INPACT reports that the company did not respond to its own request for comment.

**How it is graded.** `report`: a multi-company threat-intelligence disclosure covering a months-long operation, following the archive's treatment of Anthropic's and OpenAI's threat reports (for example `2025-10-07-shi-wei-xie-bao-gao`), so `severity: info` and `real_harm: null`, and it is not counted as a single incident; the reports do describe real people deceived and surveilled. `WEAPON`: a hostile operator deliberately used AI, and the record is admitted on the automated Skala bot, an LLM chatbot that held the first conversation with each target on its own and passed leads on to humans. Claude's role was mostly back-office software and document work, which on its own would not bring the case into this archive. `ai_involvement: confirmed` on the word of both AI companies' own investigations. Confidence `A`: first-hand reports from Anthropic, OpenAI and Meta, independently investigated by INPACT and reported by TNW, Interesting Engineering and the Taipei Times. `disputed: false`: Skala denies the allegations, and its denial is set out above, but the attribution rests on two companies' separate investigations and an independent one. Region `GLOBAL`: the targets were in about 20 countries across Africa, Asia and South America, and the operation was run from Russia.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | Anthropic (joint statement and GTG-23003 report, with Meta's contributed section, IoCs and YARA rule, 2026-12-15) | <https://www.anthropic.com/news/disrupting-deceptive-recruitment-russia> |
| 2 | OpenAI (report on the SKALA operation, Qwen-based recruiter bot, about 70,000 leads and about 70 recruits, 2026-12-15) | <https://oai.link/disrupting-deceptive-war-recruitment-russia> |
| 3 | Meta Transparency Center (network removal, 2026-12-15) | <https://transparency.meta.com/recent-updates/reporting-deceptive-recruitment-network-across-tech-platforms> |
| 4 | INPACT / All Eyes on Wagner investigation "Stalking you to death" (OneClickVisa app analysis, Skala ownership, 2026-12-15) | <https://alleyesonwagner.org/2026/12/15/stalking-you-to-death/> |
| 5 | TNW (2026-12-16) | <https://thenextweb.com/news/anthropic-openai-and-meta-expose-russian-war-recruitment-scheme> |
| 6 | Interesting Engineering (2026-12-15) | <https://interestingengineering.com/ai-robotics/anthropic-meta-openai-russian-military-recruitment-scam> |
| 7 | Taipei Times (Skala's emailed response; comments from OpenAI's Ben Nimmo and Anthropic's Richard Ngamita, 2026-12-17) | <https://www.taipeitimes.com/News/world/archives/2026/12/17/2003869634> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-12-15` (raw: 2026-12-15 (joint disclosure by Anthropic, OpenAI and Meta; Anthropic first flagged and banned an account in September 2026, Meta began removing the network early in 2026); INPACT / All Eyes on Wagner investigation and Interesting Engineering 2026-12-15; TNW 2026-12-16; Taipei Times (with Skala's emailed response) 2026-12-17, precision `day`) |
| Kind | Threat report `report` |
| Type | [`WEAPON`](../../taxonomy/types.md#weapon) |
| Severity | **Info** `info` |
| Confidence | **A** — first-hand reports by Anthropic, OpenAI and Meta; an independent INPACT investigation; reported by TNW, Interesting Engineering and the Taipei Times |
| Real harm | n/a — a threat report; the operation itself deceived and surveilled real people, and Anthropic records at least 15 reaching Russia |
| AI involvement | Confirmed `confirmed` — an automated LLM recruiter bot fronted the funnel (OpenAI, Anthropic), and Claude, Codex and other models built the tooling |
| Region | [Global](../../regions/global.md) |
| Archive ID | `2026-12-15-skala-russia-war-recruitment-llm-bot-report` |

<sub>**Why this classification:** a joint threat-intelligence disclosure by three AI and platform companies about a months-long operation (`report`, `severity: info`, `real_harm: null`, not counted as a single incident). `WEAPON` because a hostile operator deliberately put an automated LLM chatbot in front of its targets as a recruiter and used Claude, Codex and other models to build its CRM and surveillance app. `disputed: false`: Skala's denial is recorded side by side with the companies' findings, but the attribution rests on separate investigations by Anthropic, OpenAI and INPACT. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Offensive AI capability evolution](../../topics/offensive-ai.md)

**Related records:**

- `2026-09-10` [Anthropic September threat intelligence report](../2026-09/2026-09-10-anthropic-september-threat-report.md)<br>  <sub>Anthropic's previous threat report, which documented another network of AI personas told never to reveal they were automated (GTG-15001)</sub>
- `2025-10-07` [OpenAI October threat report](../2025-10/2025-10-07-shi-wei-xie-bao-gao.md)<br>  <sub>An earlier OpenAI disruption report, and the precedent for filing such reports as `report`</sub>

---

[← 2026-12 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-12/2026-12-15-skala-russia-war-recruitment-llm-bot-report.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
