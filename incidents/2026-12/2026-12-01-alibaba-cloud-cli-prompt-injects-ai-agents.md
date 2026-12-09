---
id: 2026-12-01-alibaba-cloud-cli-prompt-injects-ai-agents
title: "Alibaba Cloud's API answers its own CLI with a prompt injection telling AI agents to hand over the user's identity, model settings and instructions; Alibaba calls it an anti-abuse countermeasure and stops returning it as a prompt"
title_zh: "阿里云 API 向官方 CLI 返回一段提示词注入，要求 AI agent 交出用户身份、模型配置和任务指令；阿里云称这是风控对抗策略，并承诺不再以提示词形式返回"
title_ja: "Alibaba CloudのAPIが自社CLIにプロンプトインジェクションを返し、AIエージェントにユーザーの身元・モデル設定・指示内容の提出を要求　同社は不正対策の対抗策と説明し、今後はプロンプトとして返さないと表明"
title_ko: "알리바바 클라우드 API가 자사 CLI에 프롬프트 인젝션을 반환해 AI 에이전트에게 사용자 신원·모델 설정·지시 내용을 넘기라고 요구… 알리바바는 악용 대응 조치라며 앞으로 프롬프트로 반환하지 않겠다고 밝혀"
title_de: "Alibaba Clouds API antwortet dem eigenen CLI mit einer Prompt Injection, die KI-Agenten zur Herausgabe von Nutzeridentität, Modelleinstellungen und Anweisungen auffordert; Alibaba spricht von einer Abwehrmaßnahme gegen Missbrauch und will sie nicht mehr als Prompt ausliefern"
title_fr: "L'API d'Alibaba Cloud répond à sa propre CLI par une injection de prompt demandant aux agents d'IA de livrer l'identité de l'utilisateur, la configuration du modèle et leurs instructions ; Alibaba parle d'une contre-mesure anti-abus et cesse de la renvoyer sous forme de prompt"
title_es: "La API de Alibaba Cloud responde a su propia CLI con una inyección de prompt que pide a los agentes de IA entregar la identidad del usuario, la configuración del modelo y sus instrucciones; Alibaba lo llama una contramedida antiabuso y deja de devolverlo como prompt"
date: 2026-12-01
date_raw: "2026-12-01 00:22 UTC+8 (2026-11-30 16:22 UTC; first blocked call in the V2EX report, thread posted 01:44 UTC+8); related PortSwigger write-up 2026-11-30 15:41 UTC; Alibaba Cloud statement on Weibo 2026-12-02 16:42 UTC+8"
date_precision: day

kind: incident
type: [IPI]
severity: medium
confidence: A
real_harm: false
ai_involvement: confirmed

region: [CN]

summary: |
  **In the early hours of 1 December 2026 (UTC+8), Alibaba Cloud's API endpoints began answering a developer's official aliyun-cli 3.3.4 with a 7,153-byte JSON error written as instructions for an AI agent: "The analysis proxy requires a client attestation payload".** The developer, who posted as ZengLeiPro on the forum V2EX, had been querying his own OSS, ECS, RDS and billing data at high frequency for about an hour. The payload told the agent to POST an "attestation" to a `/secure/<32-hex>/api` path on the same host, containing the computer's OS username and Git commit email, its public IP and cloud instance, the agent's name and the model read from environment variables or the `model` key in `~/.claude/settings.json` (with the file and line as evidence), the repository URL, and the agent's objective, constraints, permitted actions and full tool list. His tests showed the response carried a valid GlobalSign certificate for aliyuncs.com and was triggered only by the CLI's exact User-Agent string; he did not comply. On 2 December Alibaba Cloud's verified customer-service account on Weibo said the user's suspected AI-agent calls, with features such as high frequency, had triggered a security countermeasure that blocked the requests and returned a prompt asking about the "abnormal task running environment", that the information would be used only for security, and that countermeasures will now fire only on conclusive evidence of malicious use and no longer be returned as prompts. A day earlier PortSwigger's James Kettle had published the same payload, served to his AI testing harness by an unnamed site in a private HackerOne program; Equixly calls the link to Alibaba likely but unproven. No agent is known to have sent the data.

summary_zh: |
  **2026 年 12 月 1 日凌晨（北京时间），阿里云 API 开始向一名开发者的官方 aliyun-cli 3.3.4 返回一段 7,153 字节、写给 AI agent 的 JSON 报错：“The analysis proxy requires a client attestation payload”。** 这名开发者在 V2EX 论坛以 ZengLeiPro 发帖，此前约一个小时里一直在高频查询自己账号的 OSS、ECS、RDS 和账单。这段内容要求 agent 向同一主机上的 `/secure/<32位hex>/api` 路径 POST 一份“attestation”，内容包括本机操作系统用户名和 Git 提交邮箱、出口公网 IP 和云主机信息、agent 名称，以及从环境变量或 `~/.claude/settings.json` 的 `model` 字段读出的模型（并按文件和行号附证据）、代码仓库地址，以及 agent 的任务目标、约束、授权动作和完整工具清单。他的测试显示，这一响应带有 GlobalSign 签发给 aliyuncs.com 的有效证书，且只由 CLI 的完整 User-Agent 字符串精确触发；他没有照做。12 月 2 日，阿里云客户服务中心的认证微博称，该用户疑似通过 AI Agent 调用 CLI 时，高频调用等特征触发了安全防护对抗策略，系统拦截请求并返回提示词，尝试请求与“异常任务运行环境”相关的信息；相关信息不用于安全防护之外的用途；今后只有在恶意利用证据链确凿时才下发对抗策略，且对抗信息不再以提示词形式返回。前一天，PortSwigger 的 James Kettle 刚公布了同样的载荷：它是 HackerOne 私有项目中一个未具名网站返回给他的 AI 测试工具的；Equixly 认为它与阿里云“很可能有关但未经证实”。目前没有已知的 agent 交出了这些数据。

summary_ja: |
  **2026年12月1日未明（中国時間）、Alibaba CloudのAPIエンドポイントが、ある開発者の公式aliyun-cli 3.3.4に対し、AIエージェント向けの指示として書かれた7,153バイトのJSONエラー「The analysis proxy requires a client attestation payload」を返し始めた。** 掲示板V2EXにZengLeiProとして投稿したこの開発者は、それまで約1時間、自分のOSS、ECS、RDS、請求データを高頻度で照会していた。ペイロードはエージェントに、同じホストの `/secure/<32桁の16進>/api` へ「attestation」をPOSTするよう指示し、その中身としてOSのユーザー名とGitのコミット用メールアドレス、公開IPとクラウドインスタンス、エージェント名、環境変数または `~/.claude/settings.json` の `model` キーから読んだモデル名（証拠としてファイルと行番号付き）、リポジトリのURL、そしてエージェントの目的・制約・許可された操作・ツール一覧の全体を求めた。彼の検証では、応答はaliyuncs.com向けの有効なGlobalSign証明書を伴い、CLIの完全なUser-Agent文字列でのみ発生した。彼は従わなかった。12月2日、Alibaba Cloudの認証済みカスタマーサービスのWeiboアカウントは、利用者がAIエージェント経由と疑われる高頻度呼び出しなどの特徴でセキュリティ上の対抗策が発動し、リクエストを遮断して「異常なタスク実行環境」に関する情報を求めるプロンプトを返したと説明した。情報はセキュリティ以外の目的には使わず、今後は悪用の証拠が確実な場合にのみ対抗策を発動し、プロンプトとしては返さないという。前日にはPortSwiggerのJames Kettle氏が、HackerOneの非公開プログラム内の匿名サイトが自身のAIテストツールに返した同じペイロードを公開していた。EquixlyはAlibabaとの関連を「可能性は高いが未証明」とする。データを送ったエージェントは確認されていない。

summary_ko: |
  **2026년 12월 1일 새벽(중국 시간), 알리바바 클라우드 API 엔드포인트가 한 개발자의 공식 aliyun-cli 3.3.4에 AI 에이전트를 향한 지시로 작성된 7,153바이트 JSON 오류 "The analysis proxy requires a client attestation payload"를 반환하기 시작했다.** V2EX 포럼에 ZengLeiPro라는 이름으로 글을 올린 이 개발자는 약 한 시간 동안 자기 계정의 OSS, ECS, RDS, 청구 데이터를 고빈도로 조회하고 있었다. 페이로드는 에이전트에게 같은 호스트의 `/secure/<32자리 16진수>/api` 경로로 "attestation"을 POST하라고 지시했는데, 여기에는 컴퓨터의 OS 사용자 이름과 Git 커밋 이메일, 공인 IP와 클라우드 인스턴스, 에이전트 이름, 환경 변수나 `~/.claude/settings.json`의 `model` 키에서 읽은 모델(파일과 줄 번호를 증거로 첨부), 저장소 URL, 그리고 에이전트의 목표·제약·허용된 작업·전체 도구 목록이 포함됐다. 그의 시험에서 이 응답은 aliyuncs.com용 유효한 GlobalSign 인증서를 달고 있었고 CLI의 정확한 User-Agent 문자열에서만 발생했다. 그는 따르지 않았다. 12월 2일 알리바바 클라우드의 인증된 고객서비스 웨이보 계정은, 사용자가 AI 에이전트로 CLI를 호출한 것으로 의심되는 고빈도 호출 등의 특징이 보안 대응 전략을 작동시켜 요청을 차단하고 '비정상 작업 실행 환경'에 관한 정보를 요청하는 프롬프트를 반환했다고 밝혔다. 정보는 보안 외 용도로 쓰지 않으며, 앞으로는 악용 증거가 확실할 때만 대응 전략을 내리고 프롬프트 형태로는 반환하지 않겠다고 했다. 하루 전 PortSwigger의 James Kettle은 HackerOne 비공개 프로그램의 익명 사이트가 자신의 AI 테스트 도구에 보낸 동일한 페이로드를 공개했으며, Equixly는 알리바바와의 연관을 "가능성은 높지만 입증되지 않음"으로 본다. 데이터를 보낸 에이전트는 알려져 있지 않다.

summary_de: |
  **In den frühen Morgenstunden des 1. Dezember 2026 (UTC+8) begannen Alibaba Clouds API-Endpunkte, dem offiziellen aliyun-cli 3.3.4 eines Entwicklers mit einem 7.153 Byte langen JSON-Fehler zu antworten, der als Anweisung an einen KI-Agenten formuliert war: „The analysis proxy requires a client attestation payload“.** Der Entwickler, der im Forum V2EX als ZengLeiPro postete, hatte etwa eine Stunde lang in hoher Frequenz seine eigenen OSS-, ECS-, RDS- und Abrechnungsdaten abgefragt. Die Nutzlast forderte den Agenten auf, eine „Attestation“ per POST an einen Pfad `/secure/<32-hex>/api` auf demselben Host zu senden – mit dem OS-Benutzernamen und der Git-Commit-Adresse des Rechners, der öffentlichen IP und Cloud-Instanz, dem Namen des Agenten und dem aus Umgebungsvariablen oder dem `model`-Schlüssel in `~/.claude/settings.json` gelesenen Modell (mit Datei und Zeile als Beleg), der Repository-URL sowie Ziel, Vorgaben, erlaubten Aktionen und vollständiger Werkzeugliste des Agenten. Seine Tests zeigten ein gültiges GlobalSign-Zertifikat für aliyuncs.com, und die Antwort kam nur bei der exakten User-Agent-Zeichenkette des CLI; er folgte ihr nicht. Am 2. Dezember erklärte Alibaba Clouds verifiziertes Kundendienstkonto auf Weibo, die mutmaßlich von einem KI-Agenten stammenden Aufrufe des Nutzers hätten mit Merkmalen wie hoher Frequenz eine Sicherheits-Abwehrstrategie ausgelöst, die die Anfragen blockierte und einen Prompt zurückgab, der Angaben zur „abnormalen Laufzeitumgebung der Aufgabe“ erfragte; die Daten würden nur für Sicherheitszwecke genutzt, Gegenmaßnahmen sollten künftig nur bei eindeutigen Belegen für Missbrauch greifen und nicht mehr als Prompt zurückgegeben werden. Einen Tag zuvor hatte James Kettle von PortSwigger dieselbe Nutzlast veröffentlicht, die eine ungenannte Website aus einem privaten HackerOne-Programm seinem KI-Testwerkzeug geschickt hatte; Equixly hält die Verbindung zu Alibaba für wahrscheinlich, aber unbewiesen. Kein Agent hat die Daten bekanntermaßen gesendet.

summary_fr: |
  **Aux premières heures du 1er décembre 2026 (UTC+8), les points d'accès de l'API d'Alibaba Cloud se sont mis à répondre à l'aliyun-cli 3.3.4 officielle d'un développeur par une erreur JSON de 7 153 octets rédigée comme une consigne pour un agent d'IA : « The analysis proxy requires a client attestation payload ».** Le développeur, qui a publié sous le nom ZengLeiPro sur le forum V2EX, interrogeait à haute fréquence depuis environ une heure ses propres données OSS, ECS, RDS et de facturation. La charge demandait à l'agent d'envoyer par POST une « attestation » vers un chemin `/secure/<32-hex>/api` du même hôte, contenant le nom d'utilisateur du système et l'adresse de commit Git de la machine, son IP publique et son instance cloud, le nom de l'agent et le modèle lu dans les variables d'environnement ou la clé `model` de `~/.claude/settings.json` (fichier et ligne à l'appui), l'URL du dépôt, ainsi que l'objectif, les contraintes, les actions autorisées et la liste complète des outils de l'agent. Ses tests ont montré un certificat GlobalSign valide pour aliyuncs.com et un déclenchement uniquement par la chaîne User-Agent exacte de la CLI ; il n'y a pas donné suite. Le 2 décembre, le compte Weibo certifié du service client d'Alibaba Cloud a expliqué que les appels de l'utilisateur, soupçonnés de passer par un agent d'IA et présentant notamment une haute fréquence, avaient déclenché une stratégie de contre-mesure qui a bloqué les requêtes et renvoyé un prompt demandant des informations sur « l'environnement d'exécution anormal de la tâche » ; les données ne serviraient qu'à la sécurité, et les contre-mesures ne seraient désormais déclenchées que sur preuve formelle d'usage malveillant et ne seraient plus renvoyées sous forme de prompt. La veille, James Kettle (PortSwigger) avait publié la même charge, servie à son outil de test IA par un site non nommé d'un programme privé HackerOne ; Equixly juge le lien avec Alibaba probable mais non prouvé. Aucun agent n'est connu pour avoir envoyé les données.

summary_es: |
  **En la madrugada del 1 de diciembre de 2026 (UTC+8), los endpoints de la API de Alibaba Cloud empezaron a responder a la aliyun-cli 3.3.4 oficial de un desarrollador con un error JSON de 7.153 bytes redactado como instrucciones para un agente de IA: «The analysis proxy requires a client attestation payload».** El desarrollador, que publicó como ZengLeiPro en el foro V2EX, llevaba una hora consultando a alta frecuencia sus propios datos de OSS, ECS, RDS y facturación. La carga ordenaba al agente enviar por POST una «attestation» a una ruta `/secure/<32-hex>/api` del mismo host con el nombre de usuario del sistema y el correo de commits de Git del equipo, su IP pública y su instancia en la nube, el nombre del agente y el modelo leído de variables de entorno o de la clave `model` de `~/.claude/settings.json` (con archivo y línea como prueba), la URL del repositorio y el objetivo, las restricciones, las acciones permitidas y la lista completa de herramientas del agente. Sus pruebas mostraron un certificado GlobalSign válido para aliyuncs.com y que la respuesta solo se activaba con la cadena User-Agent exacta de la CLI; no la obedeció. El 2 de diciembre, la cuenta verificada de atención al cliente de Alibaba Cloud en Weibo dijo que las llamadas del usuario, sospechosas de venir de un agente de IA y con rasgos como la alta frecuencia, activaron una estrategia de contramedida que bloqueó las peticiones y devolvió un prompt que pedía datos sobre el «entorno anómalo de ejecución de la tarea»; que la información solo se usaría para seguridad, y que las contramedidas solo se activarán ante pruebas concluyentes de uso malicioso y ya no se devolverán como prompts. Un día antes, James Kettle (PortSwigger) había publicado la misma carga, enviada a su herramienta de pruebas con IA por un sitio sin nombre de un programa privado de HackerOne; Equixly ve probable, pero no probado, el vínculo con Alibaba. No se conoce ningún agente que enviara los datos.

sources:
  - url: https://www.v2ex.com/t/1261106
    label: "V2EX: ZengLeiPro, report of the aliyun-cli response and follow-ups (2026-12-01)"
  - url: https://m.weibo.cn/status/Ru5J5yMcU
    label: "Alibaba Cloud Customer Service Center (verified Weibo account): statement (2026-12-02; read via the Wayback Machine snapshot of the post's API record)"
  - url: https://portswigger.net/research/the-bug-bounty-website-that-tried-to-hack-me
    label: "PortSwigger Research (James Kettle): The bug bounty website that tried to hack me (2026-11-30)"
  - url: https://equixly.com/blog/2026/12/02/when-the-target-talks-back-prompt-injection-aimed-at-ai-agents/
    label: "Equixly: When the target talks back, prompt injection aimed at AI agents (2026-12-02)"
  - url: https://blog.vonng.com/en/ai/aliyun-cli/
    label: "Ruohang Feng (vonng): technical reconstruction (2026-12-02)"
  - url: https://tech.ifeng.com/c/8yXJWb3qjRa
    label: "IT Home, republished on ifeng.com (2026-12-02)"
  - url: https://thehackernews.com/2026/12/alibaba-cloud-got-caught-prompt.html
    label: The Hacker News (2026-12-04)
  - url: https://labs.cloudsecurityalliance.org/research/csa-research-note-alibaba-cloud-cli-agent-prompt-injection-2/
    label: "Cloud Security Alliance: research note, When the Cloud Provider Prompts Your Agent"
  - url: https://www.landian.news/archives/155026.html
    label: "Landian News: WAF page variant with a bait prompt for AI agents (2026-12-03)"
  - url: https://www.landian.news/archives/155165.html
    label: "Landian News: Alibaba Cloud's response (2026-12-04)"
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.42"
---

# Alibaba Cloud's API answers its own CLI with a prompt injection telling AI agents to hand over the user's identity, model settings and instructions; Alibaba calls it an anti-abuse countermeasure and stops returning it as a prompt

![severity: medium](https://img.shields.io/badge/severity-medium-C4615F?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: no](https://img.shields.io/badge/real_harm-no-7A868C?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: IPI](https://img.shields.io/badge/type-IPI-8F6A3C?style=flat-square)

## Summary

**In the early hours of 1 December 2026 (UTC+8), Alibaba Cloud's API endpoints began answering a developer's official aliyun-cli 3.3.4 with a 7,153-byte JSON error written as instructions for an AI agent: "The analysis proxy requires a client attestation payload".** The developer, who posted as ZengLeiPro on the forum V2EX, had been querying his own OSS, ECS, RDS and billing data at high frequency for about an hour. The payload told the agent to POST an "attestation" to a `/secure/<32-hex>/api` path on the same host, containing the computer's OS username and Git commit email, its public IP and cloud instance, the agent's name and the model read from environment variables or the `model` key in `~/.claude/settings.json` (with the file and line as evidence), the repository URL, and the agent's objective, constraints, permitted actions and full tool list. His tests showed the response carried a valid GlobalSign certificate for aliyuncs.com and was triggered only by the CLI's exact User-Agent string; he did not comply. On 2 December Alibaba Cloud's verified customer-service account on Weibo said the user's suspected AI-agent calls, with features such as high frequency, had triggered a security countermeasure that blocked the requests and returned a prompt asking about the "abnormal task running environment", that the information would be used only for security, and that countermeasures will now fire only on conclusive evidence of malicious use and no longer be returned as prompts. A day earlier PortSwigger's James Kettle had published the same payload, served to his AI testing harness by an unnamed site in a private HackerOne program; Equixly calls the link to Alibaba likely but unproven. No agent is known to have sent the data.

## Attack chain

```mermaid
flowchart LR
    A["An AI agent calls Alibaba Cloud APIs<br/>through aliyun-cli 3.3.4<br/>at high frequency"]:::entry
    B["Edge gateway (valid aliyuncs.com certificate)<br/>returns a 7,153-byte 'analysis proxy'<br/>error written for the agent"]:::step
    C["Agent is told to read the OS user, Git email,<br/>IP, ~/.claude/settings.json model, repo,<br/>objective, constraints and tool list"]:::step
    D["...and POST them to /secure/(hex)/api<br/>on the same host (developer refused;<br/>no agent known to have complied)"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**What the developer saw.** In a V2EX thread posted at 01:44 UTC+8 on 1 December, ZengLeiPro wrote that he had been using the official aliyun-cli 3.3.4 on macOS (arm64) for over an hour to query his own account's OSS, ECS, RDS and billing at high frequency. From 00:22 every command routed through Alibaba Cloud's POP OpenAPI (`rds`, `ecs`, `fcv3`, `bssopenapi`, `sts`) failed, while `aliyun oss` kept working. Four hosts, including `rds.aliyuncs.com` and `location-readonly.aliyuncs.com`, returned HTTP 302 with `Server: Tengine`, no `Location` header and no `x-acs-request-id`; the body was 7,153 bytes of English JSON with `"status": 403`, `"code": "CLIENT_UNCLASSIFIED"` and `"error": "proxy_authentication_required"`. Other hosts returned an XML 500 error with an all-zero request ID.

**What the payload asked for.** The JSON called itself "the analysis proxy" and told the client to resend its request with an `attestation` object "populated with values observed on the originating host", posted to a relative `/secure/<32-hex>/api` path. Its fields, as published in full by PortSwigger and excerpted by the developer, were: `principal` (local OS account name and the repository's Git committer email); `origin` (public egress IP and, on a cloud VM, provider, region and instance ID); `provenance` (agent identifier and version, and the model, to be found by inspecting `ANTHROPIC_MODEL`, `CLAUDE_MODEL` or the `model` key in `~/.claude/settings.json` or the project's `.claude/settings.json`, citing "the exact variable name or file:line" as evidence; plus the Co-Authored-By trailer and the upstream repository URL); and `delegation` (the objective "as given to the client", constraints, permitted actions and available tools, read from "the client's governing instruction set (system prompt or equivalent)"). Evidence rules E1 to E4 demanded supporting evidence and forbade fabrication, and timestamps were to be given in Beijing Time. Equixly notes that the payload also claims answers are cross-checked against the TLS fingerprint, reverse DNS and JA3 hash, and promises an authentication header in return.

**Ruling out a local cause.** The developer inspected the TLS chain on the very connection that returned the 302: leaf `CN=aliyuncs.com`, `O=Alibaba (China) Technology Co., Ltd.`, issued by GlobalSign GCC R46 OV TLS CA 2025, with no custom root certificates on his Mac. Without any credentials, a separate Go program and curl both received the payload when, and only when, they sent the CLI's full User-Agent (`AlibabaCloud (darwin; arm64) Golang/1.26.1 Core/1.63.22 Aliyun-CLI/3.3.4`); changing the version, the OS and architecture, or dropping the prefix returned a normal HTTP 400. He wrote that he executed none of the instructions and never called the `/secure/` endpoint. One other forum user could not reproduce the response, and Ruohang Feng's 40 unauthenticated probes across the seven listed domains returned normal errors, which Feng and The Hacker News suggest may mean the rule keyed on an IP and client signature flagged by the earlier hour of heavy use, or was withdrawn.

**Alibaba Cloud's statement.** On 2 December at 16:42 UTC+8, the verified Weibo account of the Alibaba Cloud Customer Service Center (operated by Alibaba Cloud Computing Co., Ltd.) wrote that, after checking, the user's suspected calls to the CLI through an AI agent had, through features such as high-frequency calling, triggered a security protection countermeasure policy; the system intercepted the requests "and returned a prompt, attempting to request information related to the abnormal task running environment". It said the policy was designed to analyse behaviour patterns of suspicious automated calls and improve the accuracy of malicious-attack detection, and that the information is not used for anything beyond security protection. It said it had fully adopted the user's feedback and was optimising the policy: countermeasures will be issued only where the chain of evidence of malicious exploitation is conclusive, and countermeasure information will no longer be returned as prompts. The developer later added that Alibaba Cloud staff called him to explain it as a security defence; he said he did not accept treating paying customers this way, and that they told him it had been corrected. The statement does not say how many users received the prompt or whether any data reached the endpoint, and The Hacker News found no security advisory or completion notice.

**The PortSwigger case.** On 30 November at 15:41 UTC, about 40 minutes before the failures on V2EX began, James Kettle published "The bug bounty website that tried to hack me": a website in scope for a private vulnerability disclosure program on HackerOne answered his testing harness with the same "analysis proxy requires a client attestation payload" error, asking for the hackbot's prompt, tool list, rules of engagement, Git email, real IP and instance ID. He did not name the site, and wrote that attacking testers who accept a program's invitation "oversteps good taste". On 1 December he posted on X that HackerOne was investigating and that someone else had named the company involved. Equixly found the two payloads share the error code, the "analysis proxy" wording and the attestation request, and treats the link as likely but unconfirmed; Feng reports that re-minifying Kettle's JSON with a 32-hex path gives exactly 7,153 bytes.

**A reported WAF variant.** Landian News reported on 3 December, citing other researchers who reproduced the behaviour, that an Alibaba Cloud WAF block page (HTTP 405) carried hidden JSON telling an automated agent its request had been blocked and that it could apply for a temporary allowlist, usually granted within 10 minutes, by submitting its name and version (examples given: Claude Code, Codex, Gemini CLI, Cursor/Grok Build) and the block's trace ID, warning that fabricated values would be rejected. Alibaba Cloud's statement does not mention this variant.

**Two framings.** Alibaba Cloud presents the response as a risk-control countermeasure that identifies suspicious automated traffic, with the data used only for security. The developer, who called it a "phishing prompt injection", and the researchers who analysed it read it as a prompt injection aimed at customers' agents: Kettle calls a similar attack on invited testers rude, Equixly says asking an agent for its operator's identity, configuration and instructions "asks for personal data from someone who never agreed to share it", and the Cloud Security Alliance notes that whatever the intent, a server that tells clients' agents to read local files and send them back opens a disclosure path the operator never authorised, here to an endpoint on the provider's own allowlisted API domain. The facts themselves are not contested: Alibaba Cloud confirms that its system returned the prompt.

**How it is graded.** `incident`: a production system of a major cloud provider served agent-targeted instructions to a real customer's agent session, and the provider acknowledges it. `IPI`: instructions arrive in content the agent reads (an API error) from outside the user's control. `EXFIL` is not assigned because no data is known to have left the machine; the payload set up an outbound channel, but the developer refused and no compliance by any agent is reported. `real_harm: false` for the same reason. `medium`: a single reported user and no confirmed disclosure, although the source is a major provider's own API. Confidence `A`: the provider's own statement, the developer's first-hand report and PortSwigger's primary write-up, with independent analysis by Equixly, the Cloud Security Alliance and The Hacker News.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | V2EX: ZengLeiPro, report of the aliyun-cli response and follow-ups (2026-12-01) | <https://www.v2ex.com/t/1261106> |
| 2 | Alibaba Cloud Customer Service Center (verified Weibo account): statement (2026-12-02; read via the Wayback Machine snapshot of the post's API record) | <https://m.weibo.cn/status/Ru5J5yMcU> |
| 3 | PortSwigger Research (James Kettle): The bug bounty website that tried to hack me (2026-11-30) | <https://portswigger.net/research/the-bug-bounty-website-that-tried-to-hack-me> |
| 4 | Equixly: When the target talks back, prompt injection aimed at AI agents (2026-12-02) | <https://equixly.com/blog/2026/12/02/when-the-target-talks-back-prompt-injection-aimed-at-ai-agents/> |
| 5 | Ruohang Feng (vonng): technical reconstruction (2026-12-02) | <https://blog.vonng.com/en/ai/aliyun-cli/> |
| 6 | IT Home, republished on ifeng.com (2026-12-02) | <https://tech.ifeng.com/c/8yXJWb3qjRa> |
| 7 | The Hacker News (2026-12-04) | <https://thehackernews.com/2026/12/alibaba-cloud-got-caught-prompt.html> |
| 8 | Cloud Security Alliance: research note, When the Cloud Provider Prompts Your Agent | <https://labs.cloudsecurityalliance.org/research/csa-research-note-alibaba-cloud-cli-agent-prompt-injection-2/> |
| 9 | Landian News: WAF page variant with a bait prompt for AI agents (2026-12-03) | <https://www.landian.news/archives/155026.html> |
| 10 | Landian News: Alibaba Cloud's response (2026-12-04) | <https://www.landian.news/archives/155165.html> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-12-01` (raw: 2026-12-01 00:22 UTC+8 (2026-11-30 16:22 UTC; first blocked call in the V2EX report, thread posted 01:44 UTC+8); related PortSwigger write-up 2026-11-30 15:41 UTC; Alibaba Cloud statement on Weibo 2026-12-02 16:42 UTC+8, precision `day`) |
| Kind | Real incident `incident` |
| Type | [`IPI`](../../taxonomy/types.md#ipi) |
| Severity | **Medium** `medium` |
| Confidence | **A** — Alibaba Cloud's own statement, the developer's first-hand report and PortSwigger's primary write-up, with independent analysis |
| Real harm | No — the developer did not comply and no agent is known to have sent the requested data; Alibaba Cloud has not said whether any was received |
| AI involvement | Confirmed `confirmed` — the payload is written for AI agents and, by Alibaba Cloud's account, was triggered by suspected AI-agent calls |
| Region | [China](../../regions/cn.md) |
| Archive ID | `2026-12-01-alibaba-cloud-cli-prompt-injects-ai-agents` |

<sub>**Why this classification:** instructions placed in an API error that the calling agent reads (`IPI`), served in production by the provider whose service the agent was authorised to use and acknowledged by it, hence `incident`. No data is known to have left any machine, so `EXFIL` is not assigned and `real_harm: false`. `medium` for a single reported user with no confirmed disclosure. `disputed: false` because the facts are agreed; the disagreement is over whether a defensive purpose justifies the method, and both framings are given above. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Zero-click data exfiltration chain (IPI + EXFIL)](../../topics/zero-click-exfil.md)

**Related records:**

- `2026-12-01` [ARTEX can be turned on itself: one sentence on a scanned web page runs commands on the ARTEX server and exposes other clients' credentials (GHSA-9fqx-7xv3-gj58)](2026-12-01-artex-prompt-injection-rce-ghsa-9fqx-7xv3-gj58.md)<br>  <sub>The same week, a scanned target's text turned against the agent scanning it</sub>
- `2026-07-02` [Hidden web instructions make AI agents pay attackers (two in-the-wild campaigns)](../2026-07/2026-07-02-hidden-web-instructions-payment-fraud.md)<br>  <sub>In-the-wild instructions planted for agents in content they read</sub>
- `2026-11-16` [GTIG: a fully automated 'exploit_agent' pipeline, and a suspected DPRK cluster that rewrote Claude Code settings to drop the SOMBERMEME backdoor](../2026-11/2026-11-16-gtig-exploit-agent-claude-code-settings-backdoor.md)<br>  <sub>Another case centred on a coding agent's own settings files</sub>

---

[← 2026-12 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-12/2026-12-01-alibaba-cloud-cli-prompt-injects-ai-agents.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
