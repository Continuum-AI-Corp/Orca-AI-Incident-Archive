---
id: 2026-12-04-pipedream-connect-breach-perplexity-agent-connectors
title: "Connector platform Pipedream is breached and end users' static API keys are stolen and used; Perplexity switches off its Computer agent's Pipedream-powered connectors after customers' Slack keys are accessed"
title_zh: "连接器平台 Pipedream 遭入侵，终端用户的静态 API 密钥被盗并被使用；Perplexity 在部分客户的 Slack 密钥遭访问后关闭其 Computer agent 中由 Pipedream 驱动的连接器"
title_ja: "連携基盤Pipedreamが侵害され、エンドユーザーの静的APIキーが盗まれて使われる　顧客のSlackキーへのアクセスを受け、PerplexityはComputerエージェントのPipedream経由コネクタを停止"
title_ko: "커넥터 플랫폼 Pipedream 침해로 최종 사용자의 정적 API 키가 탈취·사용돼… Perplexity, 고객 Slack 키 접근 확인 후 Computer 에이전트의 Pipedream 기반 커넥터 중단"
title_de: "Konnektor-Plattform Pipedream kompromittiert, statische API-Schlüssel von Endnutzern gestohlen und verwendet; Perplexity schaltet die Pipedream-Konnektoren seines Computer-Agenten ab, nachdem auf Slack-Schlüssel von Kunden zugegriffen wurde"
title_fr: "La plateforme de connecteurs Pipedream est piratée et des clés d'API statiques d'utilisateurs finaux sont volées puis utilisées ; Perplexity coupe les connecteurs Pipedream de son agent Computer après l'accès à des clés Slack de clients"
title_es: "La plataforma de conectores Pipedream sufre una intrusión y roban y usan claves de API estáticas de usuarios finales; Perplexity desactiva los conectores de Pipedream de su agente Computer tras el acceso a claves de Slack de clientes"
date: 2026-12-04
date_raw: "2026-12-04 (Pipedream disables its service at 17:27 UTC and Perplexity posts at 18:40 UTC; development environment breached 2026-12-02, Workspace Invitation flaw exploited and keys taken 2026-12-03; all Connect API client secrets and user API keys revoked 2026-12-10 16:51 UTC; Connect available again 2026-12-10 22:27 UTC; Workflows still down when read on 2026-12-14)"
date_precision: day

kind: incident
type: [SUPPLY, CRED]
severity: high
confidence: A
real_harm: true
ai_involvement: unverified

region: [US]

summary: |
  **On 4 December 2026 Pipedream, an integration platform whose Connect product supplies third-party connectors to other companies' apps and AI agents, took its whole service offline over a cybersecurity incident, and Perplexity disabled the Pipedream-powered connectors in its Perplexity Computer agent.** Pipedream says an attacker exploited a vulnerability on 2 December to get into its development environment and copy some of its code, then on 3 December exploited a separate flaw in its Workspace Invitation system to join a limited number of Pipedream workspaces, exfiltrate some static API keys and make calls to third-party systems on behalf of some end users. It says API keys belonging to end users of a subset of its customers were compromised. Perplexity says it detected malicious activity from static API keys stored on Pipedream's platform the night before and notified Pipedream; it later said attackers had accessed a small number of its customers' Slack API keys and that it had contacted every customer with affected credentials. Pipedream says the incident "appears consistent with a broader pattern of attacks using the latest multi-agent frameworks", but has published no evidence of how AI was used, so AI involvement is recorded as `unverified`. On 10 December Pipedream revoked every Connect API client secret and Pipedream user API key as a precaution, saying it had found no evidence they were compromised, and at 22:27 UTC made Connect available again, with a few integrations still unavailable. When read on 14 December its Workflows product was still down and Perplexity's status page still listed its Pipedream connectors as disabled; Nango, a competing integration platform, notes that Workflows was already in maintenance mode and is due to shut down on 31 March 2027.

summary_zh: |
  **2026 年 12 月 4 日，集成平台 Pipedream 因一起网络安全事件下线了全部服务，其 Connect 产品为其他公司的应用和 AI agent 提供第三方连接器；Perplexity 随即关闭了其 Perplexity Computer agent 中由 Pipedream 驱动的连接器。** Pipedream 称，攻击者 12 月 2 日利用一个漏洞进入其开发环境并取得部分代码的副本，12 月 3 日又利用其“工作区邀请”系统中的另一个漏洞加入了少量 Pipedream 工作区，外泄部分静态 API 密钥，并代表部分终端用户调用第三方系统。它说，属于其部分客户的终端用户的 API 密钥已被攻破。Perplexity 称，它在前一天夜里发现了来自存放在 Pipedream 平台上的静态 API 密钥的恶意活动并通知了 Pipedream；随后又说攻击者访问了少数 Perplexity 客户的 Slack API 密钥，并已联系所有凭据受影响的客户。Pipedream 称事件“似乎与利用最新多 agent 框架的更大范围攻击模式一致”，但没有公布 AI 如何被使用的证据，因此 AI 参与记为 `unverified`。12 月 10 日，Pipedream 作为预防措施吊销了全部 Connect API 客户端密钥和 Pipedream 用户 API 密钥，称没有发现它们遭泄露的证据，并于 22:27 UTC 重新开放 Connect，少数集成仍不可用。12 月 14 日读取时，其 Workflows 产品仍处于停服状态，Perplexity 的状态页仍显示其 Pipedream 连接器处于关闭状态；同类集成平台 Nango 指出，Workflows 此前已进入维护模式，定于 2027 年 3 月 31 日停止服务。

summary_ja: |
  **2026年12月4日、他社のアプリやAIエージェントにサードパーティ連携のコネクタを提供するConnect製品を持つ連携プラットフォームPipedreamは、サイバーセキュリティインシデントを理由にサービス全体を停止し、PerplexityはAIエージェント「Perplexity Computer」のPipedream経由のコネクタを無効にした。** Pipedreamによると、攻撃者は12月2日に脆弱性を突いて開発環境に入り、コードの一部のコピーを取得した。12月3日にはワークスペース招待システムの別の欠陥を突いて少数のPipedreamワークスペースに参加し、一部の静的APIキーを持ち出し、一部のエンドユーザーになりすまして外部システムを呼び出した。同社は、一部の顧客のエンドユーザーに属するAPIキーが侵害されたとしている。Perplexityは、前夜にPipedreamのプラットフォームに保存された静的APIキーによる不正な活動を検知してPipedreamに通知したと述べ、その後、攻撃者が少数の顧客のSlack APIキーにアクセスしたこと、影響を受けた認証情報を持つ全顧客に連絡したことを明らかにした。Pipedreamはこのインシデントが「最新のマルチエージェントフレームワークを使った、より広範な攻撃のパターンと一致するとみられる」としているが、AIがどう使われたかの証拠は公表していないため、AI関与は `unverified` とする。12月10日、Pipedreamは予防措置としてConnect APIのクライアントシークレットとPipedreamのユーザーAPIキーをすべて失効させ（侵害された証拠は見つかっていないとしている）、22:27 UTCにConnectを再開した。一部の連携はまだ使えない。12月14日に確認した時点で、Workflows製品は停止したままで、PerplexityのステータスページもPipedreamコネクタを停止中としていた。競合する連携プラットフォームのNangoによれば、Workflowsはすでに保守モードにあり、2027年3月31日に提供を終了する予定だという。

summary_ko: |
  **2026년 12월 4일, 다른 회사의 앱과 AI 에이전트에 서드파티 커넥터를 제공하는 Connect 제품을 운영하는 통합 플랫폼 Pipedream이 사이버 보안 사고를 이유로 서비스 전체를 중단했고, Perplexity는 자사 AI 에이전트 Perplexity Computer의 Pipedream 기반 커넥터를 비활성화했다.** Pipedream에 따르면 공격자는 12월 2일 취약점을 이용해 개발 환경에 들어가 코드 일부의 사본을 확보했고, 12월 3일에는 워크스페이스 초대 시스템의 별도 결함을 이용해 소수의 Pipedream 워크스페이스에 참여한 뒤 일부 정적 API 키를 빼내고 일부 최종 사용자를 대신해 외부 시스템을 호출했다. 회사는 일부 고객의 최종 사용자에게 속한 API 키가 침해됐다고 밝혔다. Perplexity는 전날 밤 Pipedream 플랫폼에 저장된 정적 API 키에서 나온 악성 활동을 탐지해 Pipedream에 알렸다고 했으며, 이후 공격자가 소수 고객의 Slack API 키에 접근했고 자격 증명이 영향을 받은 모든 고객에게 연락했다고 밝혔다. Pipedream은 이 사고가 "최신 멀티 에이전트 프레임워크를 이용한 더 넓은 공격 패턴과 일치하는 것으로 보인다"고 했지만 AI가 어떻게 쓰였는지 증거는 공개하지 않아 AI 관여는 `unverified`로 기록한다. 12월 10일 Pipedream은 예방 조치로 모든 Connect API 클라이언트 시크릿과 Pipedream 사용자 API 키를 폐기했으며(침해된 증거는 찾지 못했다고 밝혔다), 22:27 UTC에 Connect를 다시 열었다. 일부 연동은 아직 쓸 수 없다. 12월 14일 확인 시점에 Workflows 제품은 여전히 중단 상태였고, Perplexity 상태 페이지도 Pipedream 커넥터를 꺼진 상태로 표시했다. 경쟁 연동 플랫폼 Nango에 따르면 Workflows는 이미 유지보수 모드에 있었고 2027년 3월 31일 서비스를 종료할 예정이다.

summary_de: |
  **Am 4. Dezember 2026 nahm Pipedream, eine Integrationsplattform, deren Produkt Connect Drittanbieter-Konnektoren für Apps und KI-Agenten anderer Firmen liefert, wegen eines Sicherheitsvorfalls seinen gesamten Dienst vom Netz, und Perplexity deaktivierte die über Pipedream laufenden Konnektoren seines Agenten Perplexity Computer.** Laut Pipedream nutzte ein Angreifer am 2. Dezember eine Schwachstelle, um in die Entwicklungsumgebung einzudringen und eine Kopie eines Teils des Codes zu ziehen, und am 3. Dezember eine weitere Lücke im Workspace-Einladungssystem, um einer begrenzten Zahl von Pipedream-Workspaces beizutreten, einige statische API-Schlüssel abzuziehen und im Namen einiger Endnutzer Drittsysteme aufzurufen. API-Schlüssel von Endnutzern eines Teils der Kunden seien kompromittiert. Perplexity erklärt, es habe in der Nacht zuvor bösartige Aktivität über auf Pipedreams Plattform gespeicherte statische API-Schlüssel entdeckt und Pipedream informiert; später teilte es mit, Angreifer hätten auf die Slack-API-Schlüssel einer kleinen Zahl seiner Kunden zugegriffen, und alle Kunden mit betroffenen Zugangsdaten seien kontaktiert. Pipedream sagt, der Vorfall scheine „zu einem breiteren Muster von Angriffen mit den neuesten Multi-Agenten-Frameworks zu passen“, legt aber keine Belege zum KI-Einsatz vor; die KI-Beteiligung wird daher als `unverified` geführt. Am 10. Dezember widerrief Pipedream vorsorglich alle Connect-API-Client-Secrets und Pipedream-Nutzer-API-Schlüssel, ohne nach eigener Aussage Hinweise auf deren Kompromittierung gefunden zu haben, und machte Connect um 22:27 UTC wieder verfügbar, wobei einige Integrationen noch fehlten. Beim Abruf am 14. Dezember war das Produkt Workflows weiter außer Betrieb, und Perplexitys Statusseite führte die Pipedream-Konnektoren weiter als abgeschaltet; laut der konkurrierenden Integrationsplattform Nango war Workflows bereits im Wartungsmodus und soll am 31. März 2027 eingestellt werden.

summary_fr: |
  **Le 4 décembre 2026, Pipedream, plateforme d'intégration dont le produit Connect fournit des connecteurs tiers aux applications et aux agents IA d'autres entreprises, a mis l'ensemble de son service hors ligne à la suite d'un incident de cybersécurité, et Perplexity a désactivé les connecteurs reposant sur Pipedream dans son agent Perplexity Computer.** Selon Pipedream, un attaquant a exploité une vulnérabilité le 2 décembre pour pénétrer dans son environnement de développement et copier une partie de son code, puis, le 3 décembre, une autre faille de son système d'invitation aux espaces de travail pour rejoindre un nombre limité d'espaces Pipedream, exfiltrer des clés d'API statiques et effectuer des appels vers des systèmes tiers au nom de certains utilisateurs finaux. Des clés d'API appartenant aux utilisateurs finaux d'une partie de ses clients ont été compromises. Perplexity indique avoir détecté la nuit précédente une activité malveillante provenant de clés d'API statiques stockées sur la plateforme de Pipedream et l'avoir prévenu ; il a ensuite précisé que des attaquants avaient accédé aux clés d'API Slack d'un petit nombre de ses clients et qu'il avait contacté tous les clients concernés. Pipedream affirme que l'incident « semble correspondre à un schéma plus large d'attaques utilisant les derniers cadres multi-agents », sans publier de preuve de l'usage de l'IA ; l'implication de l'IA est donc notée `unverified`. Le 10 décembre, Pipedream a révoqué par précaution tous les secrets client de l'API Connect et toutes les clés API utilisateur Pipedream, en disant n'avoir trouvé aucune preuve de leur compromission, puis a rouvert Connect à 22 h 27 UTC, quelques intégrations restant indisponibles. Lors de la lecture du 14 décembre, son produit Workflows était toujours arrêté et la page de statut de Perplexity indiquait toujours ses connecteurs Pipedream comme désactivés ; selon Nango, une plateforme d'intégration concurrente, Workflows était déjà en mode maintenance et doit fermer le 31 mars 2027.

summary_es: |
  **El 4 de diciembre de 2026, Pipedream, una plataforma de integración cuyo producto Connect suministra conectores de terceros a aplicaciones y agentes de IA de otras empresas, dejó fuera de línea todo su servicio por un incidente de ciberseguridad, y Perplexity desactivó los conectores basados en Pipedream de su agente Perplexity Computer.** Según Pipedream, un atacante explotó una vulnerabilidad el 2 de diciembre para entrar en su entorno de desarrollo y copiar parte de su código, y el 3 de diciembre explotó otro fallo de su sistema de invitaciones a espacios de trabajo para unirse a un número limitado de espacios de Pipedream, exfiltrar algunas claves de API estáticas y hacer llamadas a sistemas de terceros en nombre de algunos usuarios finales. Afirma que se vieron comprometidas claves de API de usuarios finales de una parte de sus clientes. Perplexity dice que la noche anterior detectó actividad maliciosa desde claves de API estáticas guardadas en la plataforma de Pipedream y avisó a la empresa; después indicó que los atacantes accedieron a las claves de API de Slack de un pequeño número de sus clientes y que había contactado a todos los clientes con credenciales afectadas. Pipedream sostiene que el incidente «parece coherente con un patrón más amplio de ataques que usan los marcos multiagente más recientes», pero no ha publicado pruebas de cómo se usó la IA, por lo que la implicación de la IA se registra como `unverified`. El 10 de diciembre Pipedream revocó por precaución todos los secretos de cliente de la API de Connect y todas las claves API de usuario de Pipedream, afirmando que no halló pruebas de que estuvieran comprometidos, y a las 22:27 UTC volvió a poner Connect a disposición, con algunas integraciones aún no disponibles. Al leerlo el 14 de diciembre, su producto Workflows seguía caído y la página de estado de Perplexity seguía mostrando sus conectores de Pipedream como desactivados; según Nango, una plataforma de integración competidora, Workflows ya estaba en modo de mantenimiento y dejará de funcionar el 31 de marzo de 2027.

sources:
  - url: https://status.pipedream.com/incidents/b0z0nrj3gdk9
    label: "Pipedream status page: cybersecurity incident and service shutdown, now titled Outage - Pipedream Workflows (updates 2026-12-04 to 2026-12-10)"
  - url: https://status.perplexity.com/incidents/01M915PACNW98P5015NZ4NTQHE
    label: "Perplexity status page: third-party Computer connectors unavailable (2026-12-04 to 2026-12-05)"
  - url: https://status.perplexity.com/incidents/01M910J9KVFNZVQ1SESSS2VFZF
    label: "Perplexity status page: Slack integrations unavailable (2026-12-04 to 2026-12-06)"
  - url: https://www.stepsecurity.io/blog/pipedream-security-incident
    label: "StepSecurity: Pipedream security incident analysis (2026-12-06)"
  - url: https://news.risky.biz/risky-bulletin-ai-labs-broke-p256-cryptography-because-tech-firms-are-rushing-to-drop-it/
    label: "Risky Business: Risky Bulletin (2026-12-07)"
  - url: https://pipedream.com/docs/service-restoration
    label: "Pipedream docs: Service restoration (read 2026-12-14)"
  - url: https://nango.dev/blog/learnings-from-the-pipedream-and-composio-security-incidents
    label: "Nango: Learnings from the Pipedream and Composio security incidents (2026-12-10)"
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.42"
---

# Connector platform Pipedream is breached and end users' static API keys are stolen and used; Perplexity switches off its Computer agent's Pipedream-powered connectors after customers' Slack keys are accessed

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: SUPPLY](https://img.shields.io/badge/type-SUPPLY-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square)

> [!WARNING]
> **AI involvement is not confirmed.** Pipedream says the incident "appears consistent with a broader pattern of attacks using the latest multi-agent frameworks" and that its "speed, scale, and tactics" are "aligned with a broader pattern of attacks using the latest agentic frameworks", but it names no framework and publishes no indicator or other evidence of how AI was used. Hence `ai_involvement: unverified` and no `WEAPON` type. The agent element that is established is on the victim side: the stolen keys sat behind connectors that AI agents such as Perplexity Computer use.

## Summary

**On 4 December 2026 Pipedream, an integration platform whose Connect product supplies third-party connectors to other companies' apps and AI agents, took its whole service offline over a cybersecurity incident, and Perplexity disabled the Pipedream-powered connectors in its Perplexity Computer agent.** Pipedream says an attacker exploited a vulnerability on 2 December to get into its development environment and copy some of its code, then on 3 December exploited a separate flaw in its Workspace Invitation system to join a limited number of Pipedream workspaces, exfiltrate some static API keys and make calls to third-party systems on behalf of some end users. It says API keys belonging to end users of a subset of its customers were compromised. Perplexity says it detected malicious activity from static API keys stored on Pipedream's platform the night before and notified Pipedream; it later said attackers had accessed a small number of its customers' Slack API keys and that it had contacted every customer with affected credentials. Pipedream says the incident "appears consistent with a broader pattern of attacks using the latest multi-agent frameworks", but has published no evidence of how AI was used, so AI involvement is recorded as `unverified`. On 10 December Pipedream revoked every Connect API client secret and Pipedream user API key as a precaution, saying it had found no evidence they were compromised, and at 22:27 UTC made Connect available again, with a few integrations still unavailable. When read on 14 December its Workflows product was still down and Perplexity's status page still listed its Pipedream connectors as disabled; Nango, a competing integration platform, notes that Workflows was already in maintenance mode and is due to shut down on 31 March 2027.

## Attack chain

```mermaid
flowchart LR
    A["2 Dec: a vulnerability gives the attacker<br/>Pipedream's development environment;<br/>a copy of some code is taken"]:::entry
    B["3 Dec: a separate Workspace Invitation flaw<br/>lets the attacker join a limited number<br/>of Pipedream workspaces"]:::step
    C["Static API keys of customers' end users<br/>exfiltrated and used to call<br/>third-party systems on their behalf"]:::step
    D["Perplexity detects the activity; Slack keys of<br/>some Perplexity customers accessed;<br/>Pipedream offline from 4 Dec, agent connectors disabled"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**What Pipedream is.** Pipedream is a workflow-automation and integration platform. Through its Connect product, developers embed integrations in their own applications so that their end users can link accounts on third-party services; to do that the platform holds those users' OAuth tokens and static API keys. StepSecurity notes that the company advertises integrations with more than 3,000 services and that Pipedream is widely used as connector infrastructure for AI agents. Perplexity uses it for certain third-party connectors in Perplexity Computer, its agent product.

**Pipedream's account.** At 17:27 UTC on 4 December Pipedream posted that it was investigating a cybersecurity incident and had "temporarily disabled the Pipedream service". At 21:37 UTC it said it had become aware on 3 December of an incident affecting Pipedream workspaces, had engaged outside forensic experts, and had determined that "API keys belonging to end users of a subset of our customers were compromised". Its update of 5 December (20:22 UTC) set out the initial findings:

- **2 December.** An attacker "was able to exploit a vulnerability to gain access to our development environment" and from there obtained "a copy of some of our code". Pipedream says it detected this the same day, took containment actions and mitigated the vulnerability.
- **3 December.** The attacker exploited "a separate vulnerability in our Workspace Invitation system that allowed them to join a limited number of Pipedream workspaces and exfiltrate some static API keys", and "was able to use their access to make calls on behalf of some end users to third-party systems". The same day Pipedream fixed the flaw, removed known attacker access, halted suspicious requests and began widespread credential rotation; its logging identified the specific customers affected.
- **4 December.** Pipedream saw "additional suspicious attempts to regain access" and took the service offline.

Pipedream says it has asked customers to notify their affected end users and is asking vendors to revoke the affected end-user API keys. It has not said what the first vulnerability was, what the copied code was, or whether that code helped the attacker find the invitation flaw.

**Perplexity's account.** At 18:40 UTC on 4 December Perplexity said that, following a cybersecurity incident at Pipedream, "a third-party provider used for certain connectors in Perplexity Computer", it had disabled the Pipedream-powered connectors as a precaution. "Last night we detected malicious activity from static API keys stored on Pipedream's platform and promptly notified Pipedream." It said user data and credentials stored on Perplexity were not compromised, that there was no current indication that user OAuth tokens were affected, and that users who had connected static API keys through those connectors should rotate them. At 23:59 UTC it added: "As a result of the Pipedream hack, attackers were able to access a small number of Perplexity customers' Slack API keys." The Slack connector and Computer in Slack had been unavailable since 17:10 UTC; Perplexity says Slack re-enabled its app on the evening of 4 December (US Eastern) and marked the Slack incident resolved at 18:01 UTC on 6 December. At 02:03 UTC on 5 December it said it had "contacted all customers with affected credentials".

**Restoration, to 9 December.** On 6 December Pipedream estimated Connect back by 5pm PST on 8 December and resumed some backend services, including its OAuth Heartbeat service from 02:41 UTC that day. On 8 December it accepted inbound trigger events again from 15:58 UTC but was not yet emitting them, and at 20:46 UTC it moved the estimate for Connect to 5pm PST on Friday 11 December, with Workflows to be updated separately, saying it is "using the latest cybersecurity models to validate each improvement" and is making changes "to protect against the evolving agentic threat landscape". Perplexity's connector incident was last updated at 02:03 UTC on 5 December: "Pipedream connectors remain disabled."

**Update (10 December 2026) — credentials revoked, Connect back.** At 16:51 UTC on 10 December Pipedream posted that "as a proactive security measure, we've revoked all Connect API Client Secrets and Pipedream user API Keys", adding: "We have found no evidence that any credentials for Pipedream API Clients or Pipedream User API Keys were compromised in this attack. We revoked them as a preventive measure, so that every credential in use going forward is newly issued." Requests using a revoked credential now fail with 401 or 403. At 18:48 UTC it said customers who authenticate to the Connect API with a client secret must rotate it (those using private-key JWT need do nothing), that a small number of integrations would be unavailable at start-up, and that it had added scopes so customers can limit an API client to specific actions. At 22:27 UTC it posted "Pipedream Connect is now available", thanking customers for their patience "while we made the improvements necessary to help protect Pipedream against today's agentic threats". Its service-restoration page says "Pipedream Connect is restored. Workflows are still disabled", including deployed workflows and their triggers.

**Status when read on 14 December 2026.** The status-page incident, now titled "Outage - Pipedream Workflows", is still open ("identified"); Connect, the Connect API and the REST API are listed as operational, while the Workflows HTTP, timer and email components, Pipedream destinations and GitHub Sync are in major outage. Perplexity's connector incident has had no update since 5 December and still says Pipedream connectors remain disabled. Nango, a competing integration platform, wrote on 10 December that Pipedream (acquired by Workday in December 2025) had put Workflows in maintenance mode and that it "shuts down on March 31, 2027"; that plan predates the breach. Pipedream has still not said how many workspaces, end users or keys were affected.

**The AI element.** Both statements in which Pipedream mentions AI are assessments of resemblance: the 4 December "appears consistent with a broader pattern of attacks using the latest multi-agent frameworks to obtain initial access and quickly move laterally", and the 5 December "the speed, scale, and tactics of this issue are aligned with a broader pattern of attacks using the latest agentic frameworks". Later updates add only general wording: on 6 December it cited "the sophistication of the attack we experienced and the evolving agentic threat landscape" and said it was "reworking our systems architecture to protect Pipedream from new agentic threats", and on 10 December it spoke of "today's agentic threats". No framework, indicator or log evidence has been published, and Nango notes that Pipedream "hasn't yet published more details" behind its attribution.

**Coverage.** StepSecurity's analysis (6 December) reconstructs the timeline from both status pages and notes that, according to Perplexity, a customer rather than Pipedream first spotted the stolen keys being used. Risky Business's newsletter of 7 December reports the shutdown; its one-line summary describes a pivot into Pipedream's "internal Google Workspace", which does not match Pipedream's own wording (joining Pipedream workspaces through the invitation flaw), so this record follows Pipedream. No report from a general technology outlet was found.

**What is not known.** The number of affected customers, end users and keys; which third-party services the attacker called and what it did there; the first vulnerability; and the attacker.

**How it is graded.** `incident`: a breach confirmed by the platform and by a downstream customer, with stolen keys used. `SUPPLY` because the compromise is in a connector platform that agents and applications depend on, and reaches two levels downstream (Pipedream's customers and their end users). `CRED` because what was taken and abused was static API keys. `high`: end users' working keys for third-party services stolen and used, a downstream agent's Slack keys accessed, and a whole integration platform offline for days. `WEAPON` is not assigned while the only basis is the victim's resemblance statement.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | Pipedream status page: cybersecurity incident and service shutdown, now titled Outage - Pipedream Workflows (updates 2026-12-04 to 2026-12-10) | <https://status.pipedream.com/incidents/b0z0nrj3gdk9> |
| 2 | Perplexity status page: third-party Computer connectors unavailable (2026-12-04 to 2026-12-05) | <https://status.perplexity.com/incidents/01M915PACNW98P5015NZ4NTQHE> |
| 3 | Perplexity status page: Slack integrations unavailable (2026-12-04 to 2026-12-06) | <https://status.perplexity.com/incidents/01M910J9KVFNZVQ1SESSS2VFZF> |
| 4 | StepSecurity: Pipedream security incident analysis (2026-12-06) | <https://www.stepsecurity.io/blog/pipedream-security-incident> |
| 5 | Risky Business: Risky Bulletin (2026-12-07) | <https://news.risky.biz/risky-bulletin-ai-labs-broke-p256-cryptography-because-tech-firms-are-rushing-to-drop-it/> |
| 6 | Pipedream docs: Service restoration (read 2026-12-14) | <https://pipedream.com/docs/service-restoration> |
| 7 | Nango: Learnings from the Pipedream and Composio security incidents (2026-12-10) | <https://nango.dev/blog/learnings-from-the-pipedream-and-composio-security-incidents> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-12-04` (raw: 2026-12-04 (Pipedream disables its service at 17:27 UTC and Perplexity posts at 18:40 UTC; development environment breached 2026-12-02, Workspace Invitation flaw exploited and keys taken 2026-12-03; all Connect API client secrets and user API keys revoked 2026-12-10 16:51 UTC; Connect available again 2026-12-10 22:27 UTC; Workflows still down when read on 2026-12-14), precision `day`) |
| Kind | Real incident `incident` |
| Type | [`SUPPLY`](../../taxonomy/types.md#supply) [`CRED`](../../taxonomy/types.md#cred) |
| Severity | **High** `high` |
| Confidence | **A** — Pipedream's and Perplexity's own status pages; StepSecurity, Risky Business and Nango report from them |
| Real harm | Yes — static API keys of customers' end users exfiltrated and used to call third-party systems; some Perplexity customers' Slack API keys accessed; Pipedream offline from 4 December, Connect until 10 December and Workflows still down on 14 December; every Connect API client secret and user API key revoked |
| AI involvement | Unverified `unverified` — Pipedream says the attack resembles attacks using the latest multi-agent frameworks but publishes no evidence |
| Region | [United States](../../regions/us.md) |
| Archive ID | `2026-12-04-pipedream-connect-breach-perplexity-agent-connectors` |

<sub>**Why this classification:** A confirmed breach of a connector platform that AI agents depend on (`SUPPLY`) in which end users' static API keys were taken and used (`CRED`), hence `incident` and `real_harm: true`. `high`: working third-party credentials stolen and used two levels downstream, including a downstream agent's Slack keys, and the platform down for days. `confidence: A` for both companies' own statements. `ai_involvement: unverified` because the AI element is only the victim's statement of resemblance, without a named framework or evidence; no `WEAPON` for the same reason. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Agent supply-chain poisoning](../../topics/agent-supply-chain.md)

**Related records:**

- `2026-10-24` [Perplexity fends off an autonomous Cairn agent hunting Amazon Bedrock credentials; the attacker's exposed server showed it had already broken into two other companies](../2026-10/2026-10-24-perplexity-cairn-autonomous-agent-credential-campaign.md)<br>  <sub>A separate, earlier case: a failed agent attack on Perplexity's own infrastructure, not on a connector vendor</sub>
- `2026-10-30` ["Black October": a coordinated wave breached at least nine AI developer platforms to harvest AI-access credentials](../2026-10/2026-10-30-black-october-ai-developer-platform-breaches.md)<br>  <sub>Another wave aimed at platforms that hold other parties' credentials</sub>
- `2025-08-08` [Salesloft Drift OAuth token theft](../2025-08/2025-08-08-salesloft-drift-oauth-theft.md)<br>  <sub>An earlier integration-vendor breach in which stored third-party tokens were used against downstream customers</sub>

---

[← 2026-12 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-12/2026-12-04-pipedream-connect-breach-perplexity-agent-connectors.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
