---
id: 2026-10-24-perplexity-cairn-autonomous-agent-credential-campaign
title: "Perplexity fends off an autonomous Cairn agent hunting Amazon Bedrock credentials; the attacker's exposed server showed it had already broken into two other companies"
title_zh: "Perplexity 挡住一个搜寻 Amazon Bedrock 凭据的自主 Cairn agent；攻击者暴露的服务器显示它已入侵另外两家公司"
title_ja: "Perplexity、Amazon Bedrockの認証情報を狙う自律型Cairnエージェントを撃退。攻撃者の露出サーバーから、別の2社にすでに侵入していたことが判明"
title_ko: "Perplexity, Amazon Bedrock 자격 증명을 노린 자율 Cairn 에이전트를 막아 내다… 공격자의 노출된 서버에서 다른 두 회사에 이미 침입한 사실 드러나"
title_de: "Perplexity wehrt einen autonomen Cairn-Agenten ab, der Amazon-Bedrock-Zugangsdaten suchte; der offen zugängliche Server des Angreifers zeigte Einbrüche bei zwei weiteren Firmen"
title_fr: "Perplexity repousse un agent Cairn autonome en quête d'identifiants Amazon Bedrock ; le serveur exposé de l'attaquant montre qu'il avait déjà pénétré deux autres entreprises"
title_es: "Perplexity repele a un agente autónomo de Cairn que buscaba credenciales de Amazon Bedrock; el servidor expuesto del atacante mostró que ya había entrado en otras dos empresas"
date: 2026-10-24
date_end: 2026-11-08
date_raw: "2026-10-24→11-08 (Perplexity timeline in UTC: accounts and low-volume recon 10-24 to 10-28; peak 11-02; last accounts created 11-06, probing stops 11-06 to 11-08; its traffic chart runs 10-24 to 11-07; CSO Online gives 10-24 to 11-08; disclosed 2026-12-02)"
date_precision: day

kind: incident
type: [WEAPON, CRED]
severity: high
confidence: A
real_harm: true
ai_involvement: confirmed

region: [US, GLOBAL]

summary: |
  **On 2 December 2026 Perplexity disclosed that from late October to early November 2026 an operator ran an autonomous agent built on the open-source Cairn harness against its infrastructure, aiming to obtain cloud or service credentials that could invoke two frontier models through Amazon Bedrock.** The agent cycled through more than 40 disposable-email accounts and roughly 290 residential and cloud proxy addresses, probed link-fetching features for server-side request forgery, swept object storage and API routes, and tried privilege escalation and cross-tenant access; probing peaked on 2 November at roughly 48,000 requests in 13 minutes. Perplexity says its outbound URL validation and authorization checks blocked every probe and the attacker accessed no internal services, customer data or platform secrets. Probes pointed back to an attacker server, 185.87.121[.]140, whose unauthenticated directory listings exposed more than 10,000 files, including live Cairn workspaces against two other companies. According to the agent's own notes there, at Company A it found a live customer OAuth credential in deleted git history, took administrative control of that customer's workspace, captured a stored Git token and obtained short-lived AWS workload credentials; at Company B it logged into an exposed management API on a demo environment and collected password stores, Kubernetes secrets and EC2 instance-role credentials. Neither reached Bedrock. Perplexity notified both companies on 4 November and cautions that agents can misread responses or overstate partial access.

summary_zh: |
  **2026 年 12 月 2 日，Perplexity 披露：2026 年 10 月下旬至 11 月上旬，一名操作者用基于开源 Cairn 框架的自主 agent 攻击其基础设施，目标是拿到能通过 Amazon Bedrock 调用两款前沿模型的云服务或服务凭据。** 该 agent 轮换使用了 40 多个一次性邮箱账号和约 290 个住宅与云代理地址，针对链接抓取功能探测服务器端请求伪造（SSRF），扫描对象存储和 API 路径，并尝试提权和跨租户访问；探测在 11 月 2 日达到高峰，13 分钟内约 48,000 次请求。Perplexity 称，其出站 URL 校验和授权检查拦下了每一次探测，攻击者没有访问到任何内部服务、客户数据或平台机密。探测指向攻击者的一台服务器 185.87.121[.]140，其上未经认证的目录列表暴露了 1 万多个文件，其中包括针对另外两家公司、仍在运行的 Cairn 工作区。按 agent 自己在那里留下的记录：在 A 公司，它在已删除的 git 历史中找到一个仍有效的客户 OAuth 凭据，接管了该客户工作区的管理权限，截获了一个存储的 Git 令牌，并拿到短期 AWS 工作负载凭据；在 B 公司，它登录了演示环境上一个暴露的管理 API，收集了密码库、Kubernetes 机密和 EC2 实例角色凭据。两者都没能拿到 Bedrock 访问权。Perplexity 于 11 月 4 日通知了这两家公司，并提醒 agent 可能误读响应或夸大部分访问的程度。

summary_ja: |
  **2026年12月2日、Perplexityは、2026年10月下旬から11月上旬にかけて、ある運用者がオープンソースのCairnハーネスで構築した自律型エージェントを同社インフラに向けて動かしていたと公表した。狙いは、Amazon Bedrock経由で2つのフロンティアモデルを呼び出せるクラウドまたはサービスの認証情報だった。** エージェントは40を超える使い捨てメールアカウントと約290の住宅用・クラウドのプロキシアドレスを切り替えながら、リンク取得機能でサーバーサイドリクエストフォージェリ（SSRF）を探り、オブジェクトストレージやAPIルートを洗い出し、権限昇格とテナント横断アクセスを試みた。探査は11月2日にピークを迎え、13分間で約48,000リクエストに達した。Perplexityによれば、送信URLの検証と認可チェックがすべての探査を阻み、攻撃者は内部サービス、顧客データ、プラットフォームの秘密情報のいずれにもアクセスしなかった。探査は攻撃者のサーバー185.87.121[.]140を指しており、その認証なしのディレクトリ一覧から1万を超えるファイルが露出していた。そこには別の2社を狙う稼働中のCairnワークスペースも含まれていた。そこに残されたエージェント自身の記録によると、A社では削除済みのgit履歴から有効な顧客OAuth認証情報を見つけ、その顧客のワークスペースの管理権限を奪い、保存されたGitトークンを取得し、短期のAWSワークロード認証情報を得た。B社ではデモ環境で露出した管理APIにログインし、パスワードストア、Kubernetesのシークレット、EC2インスタンスロールの認証情報を収集した。いずれもBedrockには到達しなかった。Perplexityは11月4日に両社へ通知し、エージェントは応答を読み違えたり部分的なアクセスを誇張したりし得ると注意を促している。

summary_ko: |
  **2026년 12월 2일 Perplexity는 2026년 10월 하순부터 11월 초까지 한 운영자가 오픈소스 Cairn 하네스로 만든 자율 에이전트를 자사 인프라에 투입했다고 공개했다. 목표는 Amazon Bedrock을 통해 두 프런티어 모델을 호출할 수 있는 클라우드 또는 서비스 자격 증명이었다.** 에이전트는 40개가 넘는 일회용 이메일 계정과 약 290개의 주거용·클라우드 프록시 주소를 돌려 가며, 링크 가져오기 기능에서 서버 측 요청 위조(SSRF)를 탐색하고, 객체 스토리지와 API 경로를 훑고, 권한 상승과 테넌트 간 접근을 시도했다. 탐색은 11월 2일 13분 동안 약 48,000건의 요청으로 정점을 찍었다. Perplexity는 아웃바운드 URL 검증과 권한 확인이 모든 탐색을 막았고 공격자는 내부 서비스, 고객 데이터, 플랫폼 비밀 어디에도 접근하지 못했다고 밝혔다. 탐색은 공격자 서버 185.87.121[.]140을 가리켰고, 인증 없는 디렉터리 목록을 통해 1만 개가 넘는 파일이 노출돼 있었다. 여기에는 다른 두 회사를 노린 가동 중인 Cairn 작업 공간도 있었다. 그곳에 남은 에이전트 자신의 기록에 따르면, A사에서는 삭제된 git 이력에서 유효한 고객 OAuth 자격 증명을 찾아 그 고객 작업 공간의 관리 권한을 장악하고, 저장된 Git 토큰을 가로채고, 단기 AWS 워크로드 자격 증명을 얻었다. B사에서는 데모 환경의 노출된 관리 API에 로그인해 비밀번호 저장소, Kubernetes 시크릿, EC2 인스턴스 역할 자격 증명을 수집했다. 둘 다 Bedrock에는 닿지 못했다. Perplexity는 11월 4일 두 회사에 알렸으며, 에이전트가 응답을 잘못 읽거나 부분적인 접근을 과장할 수 있다고 경고했다.

summary_de: |
  **Am 2. Dezember 2026 legte Perplexity offen, dass ein Betreiber von Ende Oktober bis Anfang November 2026 einen autonomen Agenten auf Basis des Open-Source-Harness Cairn gegen seine Infrastruktur laufen ließ, um Cloud- oder Dienst-Zugangsdaten zu erlangen, mit denen sich zwei Frontier-Modelle über Amazon Bedrock aufrufen lassen.** Der Agent wechselte durch mehr als 40 Wegwerf-E-Mail-Konten und rund 290 Proxy-Adressen aus Privat- und Cloud-Netzen, prüfte Link-Abruf-Funktionen auf Server-Side Request Forgery, durchsuchte Objektspeicher und API-Routen und versuchte Rechteausweitung und mandantenübergreifenden Zugriff; der Höhepunkt lag am 2. November bei rund 48.000 Anfragen in 13 Minuten. Laut Perplexity blockierten die Prüfung ausgehender URLs und die Autorisierungskontrollen jeden Versuch, und der Angreifer erreichte weder interne Dienste noch Kundendaten oder Plattformgeheimnisse. Die Proben führten zu einem Angreifer-Server, 185.87.121[.]140, dessen nicht authentifizierte Verzeichnislisten mehr als 10.000 Dateien offenlegten, darunter laufende Cairn-Arbeitsbereiche gegen zwei weitere Firmen. Nach den eigenen Notizen des Agenten fand er bei Firma A in gelöschter Git-Historie gültige OAuth-Zugangsdaten eines Kunden, übernahm die Administration von dessen Arbeitsbereich, erbeutete ein gespeichertes Git-Token und erhielt kurzlebige AWS-Workload-Zugangsdaten; bei Firma B meldete er sich an einer offen erreichbaren Management-API einer Demo-Umgebung an und sammelte Passwortspeicher, Kubernetes-Secrets und Zugangsdaten einer EC2-Instanzrolle. Keiner der Einbrüche erreichte Bedrock. Perplexity informierte beide Firmen am 4. November und warnt, dass Agenten Antworten falsch deuten oder Teilzugriffe übertreiben können.

summary_fr: |
  **Le 2 décembre 2026, Perplexity a révélé que, de fin octobre à début novembre 2026, un opérateur avait lancé contre son infrastructure un agent autonome bâti sur le harnais open source Cairn, dans le but d'obtenir des identifiants cloud ou de service permettant d'appeler deux modèles de pointe via Amazon Bedrock.** L'agent a utilisé plus de 40 comptes à adresse e-mail jetable et environ 290 adresses de proxy résidentielles et cloud, sondé les fonctions de récupération de liens à la recherche de falsification de requêtes côté serveur (SSRF), balayé le stockage objet et les routes d'API, et tenté une élévation de privilèges et un accès inter-locataires ; le pic a eu lieu le 2 novembre, avec environ 48 000 requêtes en 13 minutes. Selon Perplexity, la validation des URL sortantes et les contrôles d'autorisation ont bloqué chaque sonde, et l'attaquant n'a accédé à aucun service interne, aucune donnée client ni aucun secret de la plateforme. Les sondes renvoyaient vers un serveur de l'attaquant, 185.87.121[.]140, dont les listes de répertoires non authentifiées exposaient plus de 10 000 fichiers, dont des espaces de travail Cairn actifs visant deux autres entreprises. D'après les propres notes de l'agent, chez l'entreprise A il a trouvé dans un historique git supprimé un identifiant OAuth client encore valide, pris le contrôle administratif de l'espace de travail de ce client, capturé un jeton Git stocké et obtenu des identifiants AWS de courte durée ; chez l'entreprise B il s'est connecté à une API de gestion exposée d'un environnement de démonstration et a collecté des gestionnaires de mots de passe, des secrets Kubernetes et des identifiants de rôle d'instance EC2. Aucune des deux n'a mené à Bedrock. Perplexity a prévenu les deux entreprises le 4 novembre et souligne que les agents peuvent mal interpréter des réponses ou exagérer un accès partiel.

summary_es: |
  **El 2 de diciembre de 2026, Perplexity reveló que, entre finales de octubre y principios de noviembre de 2026, un operador lanzó contra su infraestructura un agente autónomo basado en el arnés de código abierto Cairn, con el objetivo de obtener credenciales de nube o de servicio capaces de invocar dos modelos de frontera a través de Amazon Bedrock.** El agente rotó más de 40 cuentas con correos desechables y unas 290 direcciones de proxy residenciales y en la nube, sondeó las funciones de obtención de enlaces en busca de falsificación de solicitudes del lado del servidor (SSRF), barrió el almacenamiento de objetos y las rutas de API, e intentó escalar privilegios y acceder a otros inquilinos; el sondeo alcanzó su pico el 2 de noviembre, con unas 48.000 solicitudes en 13 minutos. Perplexity afirma que la validación de URL salientes y los controles de autorización bloquearon cada sondeo y que el atacante no accedió a servicios internos, datos de clientes ni secretos de la plataforma. Los sondeos apuntaban a un servidor del atacante, 185.87.121[.]140, cuyos listados de directorios sin autenticación exponían más de 10.000 archivos, entre ellos espacios de trabajo de Cairn activos contra otras dos empresas. Según las propias notas del agente allí guardadas, en la empresa A encontró una credencial OAuth de cliente válida en el historial de git borrado, tomó el control administrativo del espacio de trabajo de ese cliente, capturó un token de Git almacenado y obtuvo credenciales de carga de trabajo de AWS de corta duración; en la empresa B inició sesión en una API de gestión expuesta de un entorno de demostración y recogió almacenes de contraseñas, secretos de Kubernetes y credenciales de rol de instancia EC2. Ninguna de las dos llegó a Bedrock. Perplexity avisó a ambas empresas el 4 de noviembre y advierte que los agentes pueden malinterpretar respuestas o exagerar un acceso parcial.

sources:
  - url: https://www.perplexity.ai/hub/blog/how-perplexity-defended-against-an-autonomous-ai-attacker
    label: "Perplexity: How Perplexity defended against an autonomous AI attacker (2026-12-02)"
  - url: https://www.bleepingcomputer.com/news/security/autonomous-ai-attack-targeted-perplexity-to-steal-cloud-credentials/
    label: BleepingComputer (2026-12-02)
  - url: https://www.csoonline.com/article/4256164/perplexity-caught-an-ai-attacker-casing-its-cloud.html
    label: CSO Online (2026-12-03)
  - url: https://www.infosecurity-magazine.com/news/attacker-bombards-perplexity-ai/
    label: Infosecurity Magazine
  - url: https://www.ithome.com.tw/news/180999
    label: iThome (Taiwan)
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.41"
---

# Perplexity fends off an autonomous Cairn agent hunting Amazon Bedrock credentials; the attacker's exposed server showed it had already broken into two other companies

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square)

## Summary

**On 2 December 2026 Perplexity disclosed that from late October to early November 2026 an operator ran an autonomous agent built on the open-source Cairn harness against its infrastructure, aiming to obtain cloud or service credentials that could invoke two frontier models through Amazon Bedrock.** The agent cycled through more than 40 disposable-email accounts and roughly 290 residential and cloud proxy addresses, probed link-fetching features for server-side request forgery, swept object storage and API routes, and tried privilege escalation and cross-tenant access; probing peaked on 2 November at roughly 48,000 requests in 13 minutes. Perplexity says its outbound URL validation and authorization checks blocked every probe and the attacker accessed no internal services, customer data or platform secrets. Probes pointed back to an attacker server, 185.87.121[.]140, whose unauthenticated directory listings exposed more than 10,000 files, including live Cairn workspaces against two other companies. According to the agent's own notes there, at Company A it found a live customer OAuth credential in deleted git history, took administrative control of that customer's workspace, captured a stored Git token and obtained short-lived AWS workload credentials; at Company B it logged into an exposed management API on a demo environment and collected password stores, Kubernetes secrets and EC2 instance-role credentials. Neither reached Bedrock. Perplexity notified both companies on 4 November and cautions that agents can misread responses or overstate partial access.

## Attack chain

```mermaid
flowchart LR
    A["One operator prompt: get AWS keys or<br/>Bedrock bearer tokens for two frontier models"]:::entry
    B["Cairn workers (CLI coding agents in Kali)<br/>search repos, git history and images for secrets;<br/>register throwaway accounts behind ~290 proxies"]:::step
    C["Perplexity: SSRF, storage and API sweeps,<br/>~48,000 requests in 13 min on 11-02, all blocked"]:::step
    D["Companies A and B: workspace admin, Git token,<br/>K8s secrets, short-lived AWS and EC2 role creds;<br/>no Bedrock access"]:::impact
    A --> B --> C
    B --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**What Perplexity reported.** In a post published on 2 December 2026, Perplexity says an attacker ran an autonomous LLM-driven agent against its infrastructure in late October and early November 2026. Perplexity Computer, the company's agent platform, flagged the probing in application logs on 2 November and escalated it to the security team, then grouped the throwaway accounts by shared IPs, disposable email domains and callback hosts. Perplexity's timeline (UTC): 24–28 October, initial disposable accounts and low-volume reconnaissance; 2 November, high-rate SSRF and API sweeps and the alert; 3 November, dedicated monitoring and extra blocks; 4 November, the attacker's server found, the other targets notified, the attacker shifts to proxies; 5 November, active response wraps up; 6–8 November, last disposable accounts created on 6 November and probing stops. Perplexity's traffic chart covers 24 October to 7 November; CSO Online gives the campaign as 24 October to 8 November.

**What it did at Perplexity.** The largest sweep on 2 November sent roughly 48,000 requests in 13 minutes across about 28,000 guessed routes at more than 200 requests per second; two 15-minute sweeps on 3 November sent about 9,300 and 12,700 requests, all returning 404s. Object-storage probing produced 3,681 failed lookups across more than 3,300 keys in 14 hours. Techniques included SSRF with DNS rebinding and IP-format evasions, route discovery, privilege escalation and cross-tenant attempts. By 4 November the agent had used more than 40 disposable-email accounts and roughly 290 proxy addresses. Perplexity says outbound URL validation and authorization checks blocked every probe and "the attacker accessed no internal services, private customer data, or platform secrets over two weeks of activity".

**The attacker's server.** Several SSRF and callback probes pointed to 185.87.121[.]140. A scan of all TCP ports found 207 open, nearly all ad-hoc Python HTTP services, 29 of them serving unauthenticated directory listings with more than 10,000 files. They held Cairn campaign workspaces whose operator prompt called for AWS keys or Bedrock bearer tokens and named a primary and secondary model. Cairn ran its workers as CLI coding agents inside a Kali Linux container; in Company A's task graph one prompt grew into 277 intents (276 created by the agent itself) and 265 recorded facts over 19.5 hours, with up to 14 tasks in parallel. Perplexity says the host "was almost certainly only one slice of a larger operation".

**Companies A and B.** In Company A's campaign, the agent found a live customer OAuth credential in deleted git history, took administrative control of that customer's workspace, ran code on managed compute, reached internal endpoints behind IP allowlists, captured a stored Git token and obtained short-lived AWS workload credentials, which lacked permission to invoke Bedrock. In Company B's campaign, it logged into an exposed management API on a demo environment, deployed a persistent command runner that recorded roughly 1,000 callbacks over 15 hours, and collected local password stores, Kubernetes secrets and EC2 instance-role credentials; its preserved attempts to invoke models through Company B's Bedrock proxy were rejected. Perplexity sent both security teams reports and indicators on 4 November, while the operations were still under way. Neither company is named.

**Caveats.** The Company A and B findings come from the agent's own compressed notes, and Perplexity warns that "agents can misread responses or overstate partial access". Perplexity did not test the recovered credentials against third-party systems, only Company A's directory kept its full task graph, and the Cairn control plane was not visible. CSO Online presents the account as Perplexity's statements rather than independently verified facts.

**Who was behind it.** No source names the operator, and Perplexity says the prompt shows the operator wanted frontier Bedrock access "but not for what purpose". Perplexity describes Cairn as "recently observed in other offensive campaigns" and links Google Threat Intelligence and other reports; BleepingComputer recalls earlier abuse of Cairn to exploit a zero-day for root access on a server. Neither ties this campaign to the operators in those cases, and this record does not either.

**How it is graded.** `incident`: a real campaign against Perplexity and two other companies, documented from Perplexity's logs and the attacker's own files. `WEAPON`: an operator deliberately pointed an autonomous agent harness at targets. `CRED`: the campaign's purpose was credential theft, and at Companies A and B the agent obtained OAuth, Git, Kubernetes and cloud credentials. `real_harm: true` because, by the agent's notes, two companies were breached and credentials taken, even though Perplexity itself was not. `high`, not `critical`: Perplexity was not breached, the two victims are unnamed, the extent of their compromise rests on the agent's own notes, and no Bedrock access or downstream damage is reported. Confidence `A`: the defender's own detailed account, reported by BleepingComputer, CSO Online, Infosecurity Magazine and iThome.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | Perplexity: How Perplexity defended against an autonomous AI attacker (2026-12-02) | <https://www.perplexity.ai/hub/blog/how-perplexity-defended-against-an-autonomous-ai-attacker> |
| 2 | BleepingComputer (2026-12-02) | <https://www.bleepingcomputer.com/news/security/autonomous-ai-attack-targeted-perplexity-to-steal-cloud-credentials/> |
| 3 | CSO Online (2026-12-03) | <https://www.csoonline.com/article/4256164/perplexity-caught-an-ai-attacker-casing-its-cloud.html> |
| 4 | Infosecurity Magazine | <https://www.infosecurity-magazine.com/news/attacker-bombards-perplexity-ai/> |
| 5 | iThome (Taiwan) | <https://www.ithome.com.tw/news/180999> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-10-24` → `2026-11-08` (raw: 2026-10-24→11-08 (Perplexity timeline in UTC: accounts and low-volume recon 10-24 to 10-28; peak 11-02; last accounts created 11-06, probing stops 11-06 to 11-08; its traffic chart runs 10-24 to 11-07; CSO Online gives 10-24 to 11-08; disclosed 2026-12-02), precision `day`) |
| Kind | Real incident `incident` |
| Type | [`WEAPON`](../../taxonomy/types.md#weapon) [`CRED`](../../taxonomy/types.md#cred) |
| Severity | **High** `high` |
| Confidence | **A** — Perplexity's own investigation with logs, a timeline and indicators; independent reporting by BleepingComputer, CSO Online, Infosecurity Magazine and iThome |
| Real harm | Yes — per the agent's own notes, two unnamed companies were breached and credentials taken; Perplexity itself was not breached |
| AI involvement | Confirmed `confirmed` — the campaign ran autonomously on the Cairn agent harness, with workers as CLI coding agents |
| Region | [United States](../../regions/us.md) · [Global](../../regions/global.md) |
| Archive ID | `2026-10-24-perplexity-cairn-autonomous-agent-credential-campaign` |

<sub>**Why this classification:** an operator deliberately pointed an autonomous agent harness at targets (`WEAPON`) to steal cloud and AI-service credentials, and obtained some at two companies (`CRED`), hence `incident` and `real_harm: true`. `high`, not `critical`: the named target held, the two victims are unnamed and their compromise rests on the agent's own notes, and no Bedrock access or further damage is reported. Region `US` for Perplexity and `GLOBAL` because the other two companies' locations are not disclosed. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Offensive AI capability evolution](../../topics/offensive-ai.md)

**Related records:**

- `2026-10-27` [Attackers hijack exposed Cairn AI-agent panels in the wild to plant SSH keys, a Poseidon implant, and steal API keys](2026-10-27-cairn-exposed-agent-panels-hijacked.md)<br>  <sub>Exposed Cairn infrastructure in the wild during the same weeks</sub>
- `2026-11-12` [Unit 42: CL-STA-1238 ran 25 autonomous Cairn operations against at least 19 organisations and breached 10 of them](../2026-11/2026-11-12-unit42-cl-sta-1238-cairn-campaign.md)<br>  <sub>Another Cairn campaign; no source links it to this operator</sub>
- `2026-11-16` [GTIG: a fully automated 'exploit_agent' pipeline, and a suspected DPRK cluster that rewrote Claude Code settings to drop the SOMBERMEME backdoor](../2026-11/2026-11-16-gtig-exploit-agent-claude-code-settings-backdoor.md)<br>  <sub>Google report Perplexity cites for Cairn use in other offensive campaigns</sub>
- `2026-11-20` [Amazon: a China-nexus actor's Cairn AI agents found and exploited a MONAI Label zero-day on their own to root a university server](../2026-11/2026-11-20-cairn-agents-monai-label-zero-day.md)<br>  <sub>The earlier Cairn zero-day case BleepingComputer recalls; no operator link is claimed</sub>
- `2026-11-13` [Amazon's MadPot decoys capture ARTEX agents stealing AI credentials to pay for their own inference, and trying to beat crypto-exchange KYC with deepfakes](../2026-11/2026-11-13-amazon-madpot-artex-ai-key-theft-deepfake-kyc.md)<br>  <sub>Agents hunting AI-service credentials to fund their own model access</sub>

---

[← 2026-10 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-10/2026-10-24-perplexity-cairn-autonomous-agent-credential-campaign.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
