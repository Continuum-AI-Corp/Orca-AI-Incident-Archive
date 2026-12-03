---
id: 2026-11-09-react2keys-ai-credential-theft-campaign
title: "React2Keys: CloudSEK documents a React2Shell campaign that stole 50,000+ credentials, including AI keys and Claude Code tokens"
title_zh: "React2Keys：CloudSEK 记录一场 React2Shell 攻击活动窃取 5 万多份凭据，包括 AI 密钥与 Claude Code 令牌"
title_ja: "React2Keys：CloudSEK、AIキーやClaude Codeトークンを含む5万件超の認証情報を盗んだReact2Shell悪用キャンペーンを記録"
title_ko: "React2Keys: CloudSEK, AI 키와 Claude Code 토큰을 포함해 5만 건 이상의 자격 증명을 훔친 React2Shell 캠페인을 기록"
title_de: "React2Keys: CloudSEK dokumentiert eine React2Shell-Kampagne, die über 50.000 Zugangsdaten stahl, darunter KI-Schlüssel und Claude-Code-Tokens"
title_fr: "React2Keys : CloudSEK documente une campagne React2Shell qui a volé plus de 50 000 identifiants, dont des clés d'IA et des jetons Claude Code"
title_es: "React2Keys: CloudSEK documenta una campaña con React2Shell que robó más de 50.000 credenciales, incluidas claves de IA y tokens de Claude Code"
date: 2026-11-09
date_end: 2026-11-19
date_precision: day
date_raw: "2026-11-09→19 (campaign window per CloudSEK as reported by BleepingComputer and SecurityWeek; CloudSEK report 2026-11-30)"

kind: incident
type: [CRED, WEAPON, EXFIL]
severity: high
confidence: A
real_harm: true
ai_involvement: confirmed

region: [GLOBAL]

summary: |
  **On 30 November 2026 CloudSEK published "React2Keys", an investigation built on the attacker's own infrastructure into a campaign that exploited React2Shell (CVE-2025-55182, unauthenticated remote code execution in React Server Components and Next.js Server Actions) to steal more than 50,000 credentials from over 19,000 hosts, reaching the CI/CD, cloud and AI infrastructure of more than 400 organisations between 9 and 19 November.** The operation polled six Certificate Transparency logs every three minutes for new targets, harvested environment variables and secret files from vulnerable Next.js servers, pivoted to cloud identities, databases, Git repositories and a secrets manager, planted an SSH key for persistence, and ranked every stolen secret by estimated monetary value before live-validating it. AI services were part of the monetisation: harvested keys were tested against roughly ten LLM providers and OpenRouter, and the actor stole victims' Claude Code login tokens, refreshed them and ran inference billed to the victims' subscriptions. CloudSEK says the lifecycle from target discovery to credential triage was "automated with assistance from AI", pointing to a scanner that imports from a `.hermes/skills` path; it does not publish more detail on how AI drove the operation. Victims span dozens of countries and are not named by CloudSEK.

summary_zh: |
  **2026 年 11 月 30 日，CloudSEK 发布基于攻击者自身基础设施的调查《React2Keys》：一场利用 React2Shell（CVE-2025-55182，React Server Components 与 Next.js Server Actions 中的未认证远程代码执行）的攻击活动，在 11 月 9 日至 19 日间从 19,000 多台主机窃取了 5 万多份凭据，触及 400 多家组织的 CI/CD、云和 AI 基础设施。** 该行动每三分钟轮询六个证书透明度日志寻找新目标，从存在漏洞的 Next.js 服务器上收割环境变量和密钥文件，进而横向到云身份、数据库、Git 仓库和一个密钥管理系统，植入 SSH 密钥维持访问，并按估计的变现价值给每份被盗密钥排序后逐一实时验证。AI 服务是变现环节的一部分：收割到的密钥被拿去约十家大模型服务商和 OpenRouter 验证，攻击者还窃取受害者的 Claude Code 登录令牌、刷新后用来跑推理，费用记在受害者的订阅上。CloudSEK 称，从发现目标到凭据分拣的整个流程“在 AI 协助下实现了自动化”，并指出一个扫描器从 `.hermes/skills` 路径导入代码；关于 AI 如何驱动行动，它没有公布更多细节。受害方遍布数十个国家，CloudSEK 没有点名。

summary_ja: |
  **2026年11月30日、CloudSEKは攻撃者自身のインフラに基づく調査「React2Keys」を公開した。React2Shell（CVE-2025-55182、React Server ComponentsとNext.js Server Actionsの認証不要なリモートコード実行）を悪用したキャンペーンで、11月9日から19日にかけて1万9,000超のホストから5万件超の認証情報を盗み、400超の組織のCI/CD、クラウド、AI基盤に及んだ。** 作戦は6つの証明書透明性ログを3分ごとに巡回して新たな標的を探し、脆弱なNext.jsサーバーから環境変数と秘密ファイルを収集し、クラウドID、データベース、Gitリポジトリ、シークレット管理基盤へ横展開し、SSH鍵を置いて持続性を確保し、盗んだ秘密情報を推定金銭価値で順位付けして実際に検証した。AIサービスは収益化の一部で、収集したキーは約10のLLMプロバイダーとOpenRouterで検証され、攻撃者は被害者のClaude Codeログイントークンを盗んで更新し、被害者のサブスクリプションに課金される形で推論を実行した。CloudSEKは標的発見から認証情報の選別までが「AIの支援で自動化されていた」とし、`.hermes/skills`パスからインポートするスキャナーを挙げるが、AIがどう作戦を動かしたかの詳細は公表していない。被害者は数十か国にわたり、CloudSEKは名前を挙げていない。

summary_ko: |
  **2026년 11월 30일 CloudSEK은 공격자 자체 인프라를 바탕으로 한 조사 「React2Keys」를 공개했다. React2Shell(CVE-2025-55182, React Server Components와 Next.js Server Actions의 인증 없는 원격 코드 실행)을 악용한 이 캠페인은 11월 9~19일 1만 9천 대 이상의 호스트에서 5만 건 이상의 자격 증명을 훔쳤고, 400개 이상 조직의 CI/CD·클라우드·AI 인프라에 닿았다.** 작전은 인증서 투명성 로그 6곳을 3분마다 조회해 새 표적을 찾고, 취약한 Next.js 서버에서 환경 변수와 비밀 파일을 수집한 뒤 클라우드 ID, 데이터베이스, Git 저장소, 비밀 관리 시스템으로 확장했으며, SSH 키를 심어 지속성을 확보하고 훔친 비밀을 추정 금전 가치로 순위를 매겨 실시간 검증했다. AI 서비스는 수익화의 일부였다. 수집한 키는 약 10개 LLM 제공업체와 OpenRouter에서 검증됐고, 공격자는 피해자의 Claude Code 로그인 토큰을 훔쳐 갱신한 뒤 피해자 구독에 과금되도록 추론을 돌렸다. CloudSEK은 표적 발견부터 자격 증명 분류까지의 과정이 "AI의 도움으로 자동화"됐다며 `.hermes/skills` 경로에서 가져오는 스캐너를 근거로 들지만, AI가 작전을 어떻게 움직였는지에 대한 세부 내용은 공개하지 않았다. 피해자는 수십 개국에 걸쳐 있으며 CloudSEK은 이름을 밝히지 않았다.

summary_de: |
  **Am 30. November 2026 veröffentlichte CloudSEK „React2Keys", eine auf der Infrastruktur des Angreifers beruhende Untersuchung einer Kampagne, die React2Shell (CVE-2025-55182, unauthentifizierte Remotecodeausführung in React Server Components und Next.js Server Actions) ausnutzte, um zwischen dem 9. und 19. November mehr als 50.000 Zugangsdaten von über 19.000 Hosts zu stehlen und dabei CI/CD-, Cloud- und KI-Infrastruktur von mehr als 400 Organisationen zu erreichen.** Die Operation fragte alle drei Minuten sechs Certificate-Transparency-Logs nach neuen Zielen ab, sammelte Umgebungsvariablen und Geheimnisdateien von verwundbaren Next.js-Servern, bewegte sich weiter zu Cloud-Identitäten, Datenbanken, Git-Repositories und einem Secrets-Manager, hinterlegte einen SSH-Schlüssel zur Persistenz und ordnete jedes gestohlene Geheimnis nach geschätztem Geldwert, bevor sie es live prüfte. KI-Dienste waren Teil der Verwertung: Erbeutete Schlüssel wurden gegen rund zehn LLM-Anbieter und OpenRouter getestet, und der Akteur stahl Claude-Code-Login-Tokens von Opfern, erneuerte sie und ließ Inferenz auf Kosten der Abonnements der Opfer laufen. CloudSEK sagt, der Ablauf von der Zielsuche bis zur Sichtung der Zugangsdaten sei „mit Unterstützung von KI automatisiert" gewesen, und verweist auf einen Scanner, der aus einem `.hermes/skills`-Pfad importiert; mehr Details dazu, wie KI die Operation steuerte, veröffentlicht es nicht. Die Opfer verteilen sich auf Dutzende Länder und werden von CloudSEK nicht genannt.

summary_fr: |
  **Le 30 novembre 2026, CloudSEK a publié « React2Keys », une enquête fondée sur l'infrastructure même de l'attaquant, sur une campagne qui a exploité React2Shell (CVE-2025-55182, exécution de code à distance sans authentification dans React Server Components et les Server Actions de Next.js) pour voler plus de 50 000 identifiants sur plus de 19 000 hôtes, atteignant l'infrastructure CI/CD, cloud et IA de plus de 400 organisations entre le 9 et le 19 novembre.** L'opération interrogeait toutes les trois minutes six journaux Certificate Transparency pour trouver de nouvelles cibles, récoltait variables d'environnement et fichiers de secrets sur les serveurs Next.js vulnérables, rebondissait vers des identités cloud, des bases de données, des dépôts Git et un gestionnaire de secrets, plantait une clé SSH pour persister et classait chaque secret volé selon sa valeur marchande estimée avant de le valider en direct. Les services d'IA faisaient partie de la monétisation : les clés récoltées étaient testées auprès d'une dizaine de fournisseurs de LLM et d'OpenRouter, et l'acteur volait les jetons de connexion Claude Code des victimes, les rafraîchissait et lançait de l'inférence facturée sur leurs abonnements. CloudSEK affirme que le cycle, de la découverte des cibles au tri des identifiants, était « automatisé avec l'aide de l'IA », en citant un scanner qui importe depuis un chemin `.hermes/skills` ; il ne publie pas plus de détails sur la façon dont l'IA pilotait l'opération. Les victimes se répartissent dans des dizaines de pays et ne sont pas nommées par CloudSEK.

summary_es: |
  **El 30 de noviembre de 2026, CloudSEK publicó "React2Keys", una investigación basada en la propia infraestructura del atacante sobre una campaña que explotó React2Shell (CVE-2025-55182, ejecución remota de código sin autenticación en React Server Components y en las Server Actions de Next.js) para robar más de 50.000 credenciales de más de 19.000 equipos, alcanzando la infraestructura de CI/CD, nube e IA de más de 400 organizaciones entre el 9 y el 19 de noviembre.** La operación consultaba cada tres minutos seis registros de Certificate Transparency en busca de nuevos objetivos, recolectaba variables de entorno y archivos de secretos de servidores Next.js vulnerables, pivotaba a identidades en la nube, bases de datos, repositorios Git y un gestor de secretos, plantaba una clave SSH para persistir y ordenaba cada secreto robado por su valor monetario estimado antes de validarlo en vivo. Los servicios de IA formaban parte de la monetización: las claves recolectadas se probaban contra una decena de proveedores de LLM y OpenRouter, y el actor robaba los tokens de inicio de sesión de Claude Code de las víctimas, los renovaba y ejecutaba inferencia facturada a sus suscripciones. CloudSEK afirma que el ciclo, del descubrimiento de objetivos a la clasificación de credenciales, estaba "automatizado con ayuda de IA", y señala un escáner que importa desde una ruta `.hermes/skills`; no publica más detalles sobre cómo la IA dirigía la operación. Las víctimas se reparten por decenas de países y CloudSEK no las nombra.

sources:
  - url: https://www.cloudsek.com/blog/react2keys-react2shell-ai-powered-credential-theft
    label: "CloudSEK: React2Keys: AI-Powered React2Shell Campaign Steals 50,000+ AI, Cloud, Database, Payment, Registrar, and Crypto Keys from 19K+ Victims (2026-11-30)"
  - url: https://www.bleepingcomputer.com/news/security/ai-powered-react2keys-campaign-steals-secrets-from-400-organizations/
    label: BleepingComputer
  - url: https://www.securityweek.com/react2keys-campaign-steals-50000-credentials-via-react2shell-exploitation/
    label: SecurityWeek
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.40"
---

# React2Keys: CloudSEK documents a React2Shell campaign that stole 50,000+ credentials, including AI keys and Claude Code tokens

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-8F6A3C?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-3C6E8F?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

## Summary

**On 30 November 2026 CloudSEK published "React2Keys", an investigation built on the attacker's own infrastructure into a campaign that exploited React2Shell (CVE-2025-55182, unauthenticated remote code execution in React Server Components and Next.js Server Actions) to steal more than 50,000 credentials from over 19,000 hosts, reaching the CI/CD, cloud and AI infrastructure of more than 400 organisations between 9 and 19 November.** The operation polled six Certificate Transparency logs every three minutes for new targets, harvested environment variables and secret files from vulnerable Next.js servers, pivoted to cloud identities, databases, Git repositories and a secrets manager, planted an SSH key for persistence, and ranked every stolen secret by estimated monetary value before live-validating it. AI services were part of the monetisation: harvested keys were tested against roughly ten LLM providers and OpenRouter, and the actor stole victims' Claude Code login tokens, refreshed them and ran inference billed to the victims' subscriptions. CloudSEK says the lifecycle from target discovery to credential triage was "automated with assistance from AI", pointing to a scanner that imports from a `.hermes/skills` path; it does not publish more detail on how AI drove the operation. Victims span dozens of countries and are not named by CloudSEK.

## Attack chain

```mermaid
flowchart LR
    A["New TLS certificates from six CT logs,<br/>polled every 3 min; ~3% fingerprinted<br/>as Next.js"]:::entry
    B["React2Shell (CVE-2025-55182) RCE:<br/>env vars, .env files, cloud and SSH keys,<br/>K8s tokens harvested"]:::step
    C["Pivot to cloud identities, databases,<br/>Git repos, a secrets manager;<br/>SSH key planted for persistence"]:::step
    D["50,000+ credentials from 19,000+ hosts at 400+ orgs;<br/>AI keys validated, victims' Claude Code<br/>tokens used for inference"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**How CloudSEK saw it.** CloudSEK's Global Threat Intelligence team says that "upon engaging with adversaries and their infrastructure" it mapped the attack lifecycle and recovered a 1.9-million-line exfiltration log, per-victim result folders, a toolkit of more than 900,000 files, and scan-ledger and inventory databases. It describes a fully automated credential-harvesting operation against servers exposed to React2Shell (CVE-2025-55182), a critical unauthenticated remote code execution flaw in Next.js Server Actions that has been exploited in the wild since December 2025. CloudSEK published on 30 November 2026 and launched an exposure-check tool for organisations.

**The pipeline.** The actor polled six public Certificate Transparency logs every three minutes, so a newly issued certificate could become a target within minutes; domains were de-duplicated and fingerprinted for Next.js from a previously compromised server's network, and only about 3% passed. A single unauthenticated POST carrying a crafted React Flight object executed attacker JavaScript inside the live Node.js process, with output returned through Next.js's own error handling. The payload fingerprinted the runtime (Kubernetes pod, Lambda, ECS Fargate and others), matched every environment variable against a credential pattern and read known secret files (`.env*`, cloud credential files, SSH keys, the Kubernetes service-account token). Follow-on payloads exchanged Kubernetes tokens for temporary AWS credentials, stole Azure managed-identity tokens, minted Google OAuth tokens from service-account keys, opened live connections to victims' PostgreSQL, Redis and MongoDB databases, exfiltrated full Git archives with history, ran GitHub code search across victims' organisations with stolen tokens, and pulled every secret from a third-party secrets manager using a gateway credential found in an environment. The actor appended its own SSH key ("bluelocale-foothold") to `authorized_keys`, so patching alone does not remove access. Every secret was scored by estimated monetary value and live-validated into states such as live, no-credit or quota-capped; exchange keys with trade or withdraw scope were tagged as spendable. Stolen cloud tokens were then reused to fund more scanning.

**The AI angle.** Two things tie this campaign to AI agents. First, the loot: CloudSEK's table of "how AI was used by the threat actor" shows the actor stealing victims' Claude Code login tokens, refreshing them and running inference billed to the victims' subscriptions; validating stolen keys through OpenAI Codex with streamed requests sent from inside victims' own networks; testing OpenRouter keys against four Claude models, Azure AI Foundry endpoints, the OpenCode Zen gateway and Gemini; and, where a stolen AWS account was gated, submitting the Bedrock use-case form with the stolen credentials. Second, the tooling: CloudSEK says the lifecycle was "automated with assistance from AI" and notes that the scanner imports from a `.hermes/skills` path, "hinting at an AI-agent framework". The public report does not show agent session logs or prompts, so how much of the operation an agent ran is not established; BleepingComputer and SecurityWeek repeat CloudSEK's characterisation.

**Scale and victims.** CloudSEK counts more than 50,000 credentials from more than 19,000 victim hosts and more than 400 organisations across dozens of countries and multiple cloud providers, from enterprises to small businesses. BleepingComputer and SecurityWeek report the campaign window as 9 to 19 November, with SecurityWeek adding that mass exploitation ran from 9 to 18 November and the last exfiltration was observed on 19 November, and that Brazil was the most affected country, followed by India, Germany, Russia and France. The 50,000 figure is a count of harvested credentials, not of keys confirmed live.

**How it is graded.** `incident`: real credentials were stolen from real organisations. `CRED` leads because the defining loss is keys and tokens, including AI-agent credentials. `WEAPON`: the operation was an automated attack pipeline that CloudSEK says was built and run with AI assistance. `EXFIL`: environment secrets, database contents and Git archives left victims' systems. `real_harm: true`. `high`, not `critical`: broad but credential-focused theft without disclosed downstream damage such as fund theft or destructive action. `confidence: A` for CloudSEK's first-hand investigation of the attacker's infrastructure, reported independently by BleepingComputer and SecurityWeek. `ai_involvement: confirmed` because AI-agent credentials (Claude Code tokens, AI provider keys) were the stolen and abused assets; the extent to which an AI agent ran the intrusions is stated by CloudSEK but thinly evidenced in public.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | CloudSEK: React2Keys: AI-Powered React2Shell Campaign Steals 50,000+ AI, Cloud, Database, Payment, Registrar, and Crypto Keys from 19K+ Victims (2026-11-30) | <https://www.cloudsek.com/blog/react2keys-react2shell-ai-powered-credential-theft> |
| 2 | BleepingComputer | <https://www.bleepingcomputer.com/news/security/ai-powered-react2keys-campaign-steals-secrets-from-400-organizations/> |
| 3 | SecurityWeek | <https://www.securityweek.com/react2keys-campaign-steals-50000-credentials-via-react2shell-exploitation/> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-11-09` → `2026-11-19` (raw: 2026-11-09→19 (campaign window per CloudSEK as reported by BleepingComputer and SecurityWeek; CloudSEK report 2026-11-30), precision `day`) |
| Kind | Real incident `incident` |
| Type | [`CRED`](../../taxonomy/types.md#cred) [`WEAPON`](../../taxonomy/types.md#weapon) [`EXFIL`](../../taxonomy/types.md#exfil) |
| Severity | **High** `high` |
| Confidence | **A** — CloudSEK's first-hand investigation of the attacker's infrastructure; BleepingComputer and SecurityWeek report it |
| Real harm | Yes — more than 50,000 credentials stolen from over 400 organisations, with victims' AI subscriptions used for inference |
| AI involvement | Confirmed `confirmed` — AI-agent credentials (Claude Code login tokens, AI provider keys) were stolen and abused; CloudSEK's statement that the pipeline was AI-assisted rests publicly on a `.hermes/skills` import |
| Region | [Global](../../regions/global.md) |
| Archive ID | `2026-11-09-react2keys-ai-credential-theft-campaign` |

<sub>**Why this classification:** A real, large credential-theft campaign whose defining loss is keys and tokens (`CRED`), including AI-agent credentials abused to bill inference to victims, run as an automated attack pipeline CloudSEK describes as AI-assisted (`WEAPON`), with secrets, database contents and source code taken out (`EXFIL`); hence `incident` and `real_harm: true`. `high`, not `critical`: no disclosed downstream damage beyond the credential theft itself. `confidence: A` for the vendor's first-hand investigation. The degree of AI autonomy in the intrusions is not established by the public material and is stated as CloudSEK's characterisation. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Agent infrastructure exposure (INFRA)](../../topics/agent-infra.md) · [Offensive AI capability evolution](../../topics/offensive-ai.md)

**Related records:**

- `2026-10-30` [SpyCloud: infostealers now harvest AI coding-tool tokens and API keys — WardenStealer and Aoki target Claude Code and Codex](../2026-10/2026-10-30-spycloud-ai-coding-tool-token-theft.md)<br>  <sub>The same class of loot, Claude Code tokens, harvested by infostealers instead of a server exploit</sub>
- `2026-10-30` ["Black October": a coordinated wave breached at least nine AI developer platforms to harvest AI-access credentials](../2026-10/2026-10-30-black-october-ai-developer-platform-breaches.md)<br>  <sub>Another campaign aimed at AI-access credentials</sub>
- `2026-11-17` [SOCRadar: Strix and, it assesses, Cairn agents breached three payment processors](2026-11-17-strix-cairn-payment-processor-card-theft.md)<br>  <sub>Agents used React2Shell as the entry point for the largest card theft in that case</sub>

---

[← 2026-11 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-11/2026-11-09-react2keys-ai-credential-theft-campaign.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
