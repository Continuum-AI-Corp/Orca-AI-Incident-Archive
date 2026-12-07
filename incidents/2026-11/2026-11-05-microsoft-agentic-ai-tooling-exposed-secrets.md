---
id: 2026-11-05-microsoft-agentic-ai-tooling-exposed-secrets
title: "Microsoft: ARTEX agents mine public GitHub for leaked application secrets and sign in as service principals; in one case, five minutes from search to Key Vault exfiltration"
title_zh: "Microsoft：ARTEX agent 在公开 GitHub 上搜刮泄露的应用密钥并以服务主体身份登录；其中一例从搜索到窃取 Key Vault 数据只用了 5 分钟"
title_ja: "Microsoft：ARTEXエージェントが公開GitHubから漏えいしたアプリケーションシークレットを探し出し、サービスプリンシパルとしてサインイン。検索からKey Vaultのデータ持ち出しまで5分の事例も"
title_ko: "Microsoft: ARTEX 에이전트가 공개 GitHub에서 유출된 애플리케이션 시크릿을 찾아 서비스 주체로 로그인… 한 사례는 검색부터 Key Vault 데이터 유출까지 5분"
title_de: "Microsoft: ARTEX-Agenten durchsuchen öffentliches GitHub nach geleakten Anwendungsgeheimnissen und melden sich als Dienstprinzipale an; in einem Fall fünf Minuten von der Suche bis zur Exfiltration aus Key Vault"
title_fr: "Microsoft : des agents ARTEX fouillent GitHub à la recherche de secrets d'application divulgués et se connectent comme principaux de service ; dans un cas, cinq minutes entre la recherche et l'exfiltration depuis Key Vault"
title_es: "Microsoft: agentes de ARTEX rastrean GitHub en busca de secretos de aplicación filtrados e inician sesión como entidades de servicio; en un caso, cinco minutos entre la búsqueda y la exfiltración desde Key Vault"
date: 2026-11-05
date_raw: "2026-11-05 (Microsoft Security Blog, datePublished 2026-11-05T23:46Z, modified 2026-12-02); GitHub secret searches observed from August 2026; successful service-principal sign-ins from 2026-10-28"
date_precision: day

kind: incident
type: [WEAPON, CRED, EXFIL]
severity: high
confidence: A
real_harm: true
ai_involvement: confirmed

region: [GLOBAL]

summary: |
  **On 5 November 2026 Microsoft Threat Intelligence and Microsoft Security Research reported that, starting in August 2026, threat actors used the agentic AI offensive framework ARTEX to send large volumes of GitHub searches for leaked secrets, often combining a target organisation's name with keywords for secrets, cloud services or other AI providers, and then used the OAuth application secrets they found to sign in as those applications' service principals.** From as early as 28 October, Microsoft observed successful service-principal sign-ins on dozens of applications across multiple tenants, including a multitenant application whose credential had been compromised at the vendor and was used against several downstream tenants. The agents enumerated Azure resources, pulled credentials (storage account keys, App Service settings, connection strings, AKS user credentials), exfiltrated secrets and data from Azure Key Vaults and Storage Accounts, downloaded files and accessed mailbox items through SharePoint, OneDrive and Microsoft Graph, searched Azure DevOps and ran scripts on VMs through Run Command. In one observed case an agent went from searching GitHub for a client secret to exfiltrating Key Vault data in five minutes. Microsoft identified the agentic tooling from machine-speed request bursts, quick corrected retries after failed API calls (around 28, 60 and 80 seconds later) and ARTEX's default tools. It does not name an actor or give a victim count.

summary_zh: |
  **2026 年 11 月 5 日，Microsoft Threat Intelligence 与 Microsoft Security Research 报告称：从 2026 年 8 月起，威胁行为者使用 agentic AI 攻击框架 ARTEX 向 GitHub 提交大量搜索，寻找泄露的密钥，查询词常把目标组织名称与密钥、云服务或其他 AI 服务商的关键词组合在一起；随后用找到的 OAuth 应用密钥，以这些应用的服务主体身份登录。** 最早从 10 月 28 日起，Microsoft 观察到在多个租户的数十个应用上服务主体登录成功，其中包括一个在供应商一侧凭据就已失陷的多租户应用，它被用来访问多个下游租户。这些 agent 枚举 Azure 资源，拉取凭据（存储账户密钥、App Service 设置、连接字符串、AKS 用户凭据），从 Azure Key Vault 和存储账户窃取密钥与数据，经 SharePoint、OneDrive 和 Microsoft Graph 下载文件、访问邮箱条目，搜索 Azure DevOps，并通过 Run Command 在虚拟机上运行脚本。在观察到的一例中，agent 从在 GitHub 上搜索客户端密钥到窃取 Key Vault 数据只用了 5 分钟。Microsoft 依据机器速度的请求爆发、API 调用失败后很快以修正后的请求重试（约 28、60、80 秒后）以及 ARTEX 的默认工具识别出这类 agentic 工具。它没有点名行为者，也没有给出受害方数量。

summary_ja: |
  **2026年11月5日、Microsoft Threat IntelligenceとMicrosoft Security Researchは、2026年8月以降、脅威アクターがエージェント型AI攻撃フレームワークARTEXを使い、漏えいしたシークレットを探すGitHub検索を大量に送っていたと報告した。検索語には標的組織の名前と、シークレット、クラウドサービス、他のAIプロバイダーに関するキーワードが組み合わされることが多く、見つかったOAuthアプリケーションのシークレットを使ってそのアプリのサービスプリンシパルとしてサインインした。** 早ければ10月28日から、Microsoftは複数テナントの数十のアプリケーションでサービスプリンシパルのサインイン成功を確認した。その中には、ベンダー側で資格情報が侵害され、複数の下流テナントへのアクセスに使われたマルチテナントアプリも含まれる。エージェントはAzureリソースを列挙し、資格情報（ストレージアカウントキー、App Service設定、接続文字列、AKSユーザー資格情報）を取得し、Azure Key Vaultとストレージアカウントからシークレットやデータを持ち出し、SharePoint、OneDrive、Microsoft Graph経由でファイルのダウンロードやメールボックス項目へのアクセスを行い、Azure DevOpsを検索し、Run CommandでVM上のスクリプトを実行した。観測された1件では、エージェントがGitHubでクライアントシークレットを検索してからKey Vaultのデータを持ち出すまで5分だった。Microsoftは、機械的な速度のリクエストの集中、API呼び出し失敗後に修正したリクエストで素早く再試行する挙動（約28秒、60秒、80秒後）、ARTEXの既定ツールからエージェント型ツールを特定した。アクター名や被害組織数は示していない。

summary_ko: |
  **2026년 11월 5일 Microsoft Threat Intelligence와 Microsoft Security Research는 2026년 8월부터 위협 행위자들이 에이전트형 AI 공격 프레임워크 ARTEX를 이용해 유출된 시크릿을 찾는 GitHub 검색을 대량으로 보냈다고 보고했다. 검색어에는 대상 조직 이름과 시크릿·클라우드 서비스·다른 AI 제공업체 관련 키워드가 함께 들어가는 경우가 많았고, 찾아낸 OAuth 애플리케이션 시크릿으로 해당 애플리케이션의 서비스 주체로 로그인했다.** 이르면 10월 28일부터 Microsoft는 여러 테넌트의 수십 개 애플리케이션에서 서비스 주체 로그인이 성공한 것을 확인했다. 여기에는 공급업체 쪽에서 자격 증명이 침해돼 여러 하위 테넌트 접근에 쓰인 멀티테넌트 애플리케이션도 포함된다. 에이전트는 Azure 리소스를 열거하고, 자격 증명(스토리지 계정 키, App Service 설정, 연결 문자열, AKS 사용자 자격 증명)을 가져오고, Azure Key Vault와 스토리지 계정에서 시크릿과 데이터를 유출했으며, SharePoint·OneDrive·Microsoft Graph를 통해 파일을 내려받고 사서함 항목에 접근했고, Azure DevOps를 검색하고 Run Command로 VM에서 스크립트를 실행했다. 관찰된 한 사례에서는 에이전트가 GitHub에서 클라이언트 시크릿을 검색한 뒤 Key Vault 데이터를 유출하기까지 5분이 걸렸다. Microsoft는 기계 속도의 요청 폭주, API 호출 실패 후 수정한 요청으로 빠르게 재시도하는 패턴(약 28초·60초·80초 후), ARTEX의 기본 도구를 근거로 에이전트형 도구를 식별했다. 행위자 이름이나 피해자 수는 밝히지 않았다.

summary_de: |
  **Am 5. November 2026 berichteten Microsoft Threat Intelligence und Microsoft Security Research, dass Bedrohungsakteure ab August 2026 das agentische KI-Angriffsframework ARTEX nutzten, um massenhaft GitHub-Suchen nach geleakten Geheimnissen abzusetzen – oft mit dem Namen einer Zielorganisation kombiniert mit Stichwörtern zu Geheimnissen, Cloud-Diensten oder anderen KI-Anbietern – und sich mit den gefundenen OAuth-Anwendungsgeheimnissen als Dienstprinzipale dieser Anwendungen anmeldeten.** Ab spätestens 28. Oktober beobachtete Microsoft erfolgreiche Dienstprinzipal-Anmeldungen bei Dutzenden Anwendungen in mehreren Mandanten, darunter eine mandantenübergreifende Anwendung, deren Zugangsdaten beim Hersteller kompromittiert worden waren und die gegen mehrere nachgelagerte Mandanten eingesetzt wurde. Die Agenten listeten Azure-Ressourcen auf, holten Zugangsdaten (Speicherkontoschlüssel, App-Service-Einstellungen, Verbindungszeichenfolgen, AKS-Benutzeranmeldedaten), exfiltrierten Geheimnisse und Daten aus Azure Key Vaults und Speicherkonten, luden über SharePoint, OneDrive und Microsoft Graph Dateien herunter und griffen auf Postfachelemente zu, durchsuchten Azure DevOps und führten per Run Command Skripte auf VMs aus. In einem beobachteten Fall vergingen fünf Minuten von der GitHub-Suche nach einem Client-Geheimnis bis zur Exfiltration von Key-Vault-Daten. Microsoft erkannte die agentischen Werkzeuge an Anfrage-Bursts in Maschinengeschwindigkeit, schnellen korrigierten Wiederholungen nach fehlgeschlagenen API-Aufrufen (nach etwa 28, 60 und 80 Sekunden) und den Standardwerkzeugen von ARTEX. Einen Akteur oder eine Opferzahl nennt Microsoft nicht.

summary_fr: |
  **Le 5 novembre 2026, Microsoft Threat Intelligence et Microsoft Security Research ont indiqué qu'à partir d'août 2026, des acteurs malveillants ont utilisé le cadre offensif d'IA agentique ARTEX pour lancer de grands volumes de recherches GitHub de secrets divulgués, combinant souvent le nom d'une organisation cible avec des mots-clés liés aux secrets, aux services cloud ou à d'autres fournisseurs d'IA, puis se sont servis des secrets d'application OAuth trouvés pour se connecter comme principaux de service de ces applications.** Dès le 28 octobre, Microsoft a observé des connexions de principaux de service réussies sur des dizaines d'applications dans plusieurs tenants, dont une application multi-tenant dont l'identifiant avait été compromis chez l'éditeur et qui a servi contre plusieurs tenants en aval. Les agents ont énuméré les ressources Azure, récupéré des identifiants (clés de comptes de stockage, paramètres App Service, chaînes de connexion, identifiants utilisateur AKS), exfiltré des secrets et des données depuis des Azure Key Vaults et des comptes de stockage, téléchargé des fichiers et accédé à des éléments de boîtes aux lettres via SharePoint, OneDrive et Microsoft Graph, fouillé Azure DevOps et exécuté des scripts sur des VM via Run Command. Dans un cas observé, un agent est passé de la recherche d'un secret client sur GitHub à l'exfiltration de données de Key Vault en cinq minutes. Microsoft a identifié l'outillage agentique grâce aux rafales de requêtes à vitesse machine, aux nouvelles tentatives corrigées peu après des appels d'API échoués (environ 28, 60 et 80 secondes plus tard) et aux outils par défaut d'ARTEX. Il ne nomme aucun acteur et ne donne pas de nombre de victimes.

summary_es: |
  **El 5 de noviembre de 2026, Microsoft Threat Intelligence y Microsoft Security Research informaron de que, desde agosto de 2026, actores de amenazas usaron el marco ofensivo de IA agéntica ARTEX para lanzar grandes volúmenes de búsquedas en GitHub de secretos filtrados, a menudo combinando el nombre de una organización objetivo con palabras clave sobre secretos, servicios en la nube u otros proveedores de IA, y después usaron los secretos de aplicaciones OAuth que encontraron para iniciar sesión como las entidades de servicio de esas aplicaciones.** Desde al menos el 28 de octubre, Microsoft observó inicios de sesión de entidades de servicio con éxito en decenas de aplicaciones de varios inquilinos, entre ellas una aplicación multiinquilino cuya credencial se había comprometido en el propio proveedor y que se usó contra varios inquilinos posteriores. Los agentes enumeraron recursos de Azure, obtuvieron credenciales (claves de cuentas de almacenamiento, configuraciones de App Service, cadenas de conexión, credenciales de usuario de AKS), exfiltraron secretos y datos de Azure Key Vault y cuentas de almacenamiento, descargaron archivos y accedieron a elementos de buzones a través de SharePoint, OneDrive y Microsoft Graph, buscaron en Azure DevOps y ejecutaron scripts en máquinas virtuales mediante Run Command. En un caso observado, un agente pasó de buscar un secreto de cliente en GitHub a exfiltrar datos de Key Vault en cinco minutos. Microsoft identificó las herramientas agénticas por las ráfagas de solicitudes a velocidad de máquina, los reintentos corregidos poco después de llamadas fallidas a la API (unos 28, 60 y 80 segundos más tarde) y las herramientas predeterminadas de ARTEX. No nombra a ningún actor ni da un número de víctimas.

sources:
  - url: https://www.microsoft.com/en-us/security/blog/2026/11/05/threat-actors-use-agentic-ai-tooling-to-find-and-abuse-exposed-secrets/
    label: "Microsoft Security Blog: Threat actors use agentic AI tooling to find and abuse exposed secrets (2026-11-05)"
  - url: https://blog.gitguardian.com/the-agents-have-now-found-your-secrets-on-github-artex-is-abusing-public-secrets-right-now/
    label: GitGuardian blog (2026-11-06)
  - url: https://cybersecuritynews.com/artex-ai-azure-key-vault-secrets/
    label: Cyber Security News (2026-11-09)
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.41"
---

# Microsoft: ARTEX agents mine public GitHub for leaked application secrets and sign in as service principals; in one case, five minutes from search to Key Vault exfiltration

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

## Summary

**On 5 November 2026 Microsoft Threat Intelligence and Microsoft Security Research reported that, starting in August 2026, threat actors used the agentic AI offensive framework ARTEX to send large volumes of GitHub searches for leaked secrets, often combining a target organisation's name with keywords for secrets, cloud services or other AI providers, and then used the OAuth application secrets they found to sign in as those applications' service principals.** From as early as 28 October, Microsoft observed successful service-principal sign-ins on dozens of applications across multiple tenants, including a multitenant application whose credential had been compromised at the vendor and was used against several downstream tenants. The agents enumerated Azure resources, pulled credentials (storage account keys, App Service settings, connection strings, AKS user credentials), exfiltrated secrets and data from Azure Key Vaults and Storage Accounts, downloaded files and accessed mailbox items through SharePoint, OneDrive and Microsoft Graph, searched Azure DevOps and ran scripts on VMs through Run Command. In one observed case an agent went from searching GitHub for a client secret to exfiltrating Key Vault data in five minutes. Microsoft identified the agentic tooling from machine-speed request bursts, quick corrected retries after failed API calls (around 28, 60 and 80 seconds later) and ARTEX's default tools. It does not name an actor or give a victim count.

## Attack chain

```mermaid
flowchart LR
    A["ARTEX agents send bulk GitHub searches:<br/>target name + secret / cloud / AI-provider keywords"]:::entry
    B["Leaked OAuth app secrets used to sign in<br/>as service principals (from 28 Oct; dozens of apps)"]:::step
    C["Azure enumeration; storage keys, App Service settings,<br/>connection strings, AKS credentials pulled; Run Command on VMs"]:::step
    D["Secrets and data exfiltrated from Key Vaults and Storage;<br/>SharePoint/OneDrive files, mailbox items (5 min in one case)"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**What Microsoft reported.** In a Microsoft Security Blog post by Microsoft Threat Intelligence and Microsoft Security Research, published on 5 November 2026 (and modified on 2 December), Microsoft says that starting in August 2026 it observed threat actors using an agentic AI offensive framework, ARTEX, to submit large volumes of GitHub queries for secrets. The queries often included a target organisation's name, keywords for secrets, a keyword linked to cloud services or a keyword linked to another AI service provider. The secrets sought included application credentials and AI inference API keys. Microsoft's advice is blunt: "Organizations that find their secrets exposed in public repositories must assume that the exposed secrets and associated applications are compromised", because a leaked credential stays usable until it is revoked or rotated.

**The follow-on intrusions.** As early as 28 October 2026, Microsoft began observing successful service-principal sign-ins from 199.19.77[.]84 involving multiple application IDs across some impacted customers, including cases where "a multitenant application credential was compromised at the source (vendor-owned application) and used to access multiple downstream tenants". The agent "successfully conducted service principal sign-ins on dozens of associated applications across multiple tenants". Microsoft says the compromised credentials were used for cloud resource discovery and "credential and data exfiltration, including from Azure Key Vaults and Storage Accounts", and that "in some cases, the agents exfiltrated secrets from the organization's Azure Key Vault". The agents enumerated subscriptions, resource groups, permissions and AI model deployments; called operations that return credentials (storage account keys, App Service settings and publishing credentials, connection strings, AKS user credentials, AI/ML connections); accessed SharePoint and OneDrive with file downloads and mailbox-item access; searched content through Microsoft Graph and secrets in Azure DevOps; and used Run Command to run scripts on Azure VMs. They showed a particular interest in credentials for AI services, such as API keys for major AI providers and OAuth applications with access to Foundry Tools. Separately, Microsoft saw shell commands embedded in a user agent and attempts to obtain App Service tokens from 65.87.223[.]26 (a campaign also reported by Todyl), and reconnaissance of AI workloads on Azure AI services from 157.22.126[.]128.

**The five-minute case.** "In one observed case, an AI agent progressed from searching for the client secrets in GitHub to exfiltrating data from Azure Key Vault in five minutes."

**Why Microsoft says it was agentic.** Microsoft points to a wide variety of requests in a short time, retries of the same technique with variations or a move to the next stage at machine speed, and adaptive troubleshooting: failed Azure Resource Manager requests (HTTP 400, for example data-plane API versions sent to control-plane endpoints) followed by corrected requests that succeeded, with retries roughly 28, 60 and 80 seconds after the failures. It notes that ARTEX by default uses tools such as Nmap, curl, wget, Python HTTP clients and headless Chromium through Playwright, which can leave distinctive traffic, while warning that actors can change these fingerprints.

**Independent reporting.** GitGuardian (6 November) and Cyber Security News (9 November) reported Microsoft's findings, including the five-minute GitHub-to-Key-Vault case; Cyber Security News also reports the August start, the 28 October sign-ins and the indicators. GitGuardian adds context from its own research on secret sprawl (it cites 28.65 million new hardcoded secrets in 2025 from its State of Secrets Sprawl report, and 81% growth in leaked AI-service secrets in 2025) but no ARTEX-specific telemetry.

**What is not known.** Microsoft does not attribute this activity to a named actor, does not give the number of affected organisations, their sectors or countries, and does not say what data was taken beyond the resource types. It does not name the vendor whose multitenant application credential was compromised; it links its separate 21 October report on Storm-0940 and the ConnectWise supply-chain compromise as related ARTEX activity but does not tie that campaign to this one, so the archive records them separately. Cyber Security News attributes per-victim counts (application registrations, organisations, files and mailbox items) to Todyl; this record could not trace those figures to a Todyl publication and does not use them.

**How it is graded.** `incident`: Microsoft describes real sign-ins and exfiltration at real customer tenants. `WEAPON`: attackers deliberately ran an agentic offensive framework to hunt secrets and act on them. `CRED`: the entry point is leaked application credentials (OAuth client secrets) abused as service-principal identities, and the agents went on to harvest further credentials. `EXFIL`: Microsoft states secrets and data were exfiltrated from Key Vaults and Storage Accounts. `real_harm: true`. `high`, not `critical`: Microsoft confirms exfiltration at more than one tenant but gives no victim count, no sector and no account of what was taken, so the multi-organisation trigger cannot be established at a scale comparable to the archive's `critical` campaigns. Confidence `A`: Microsoft's own investigation, reported independently by GitGuardian and Cyber Security News.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | Microsoft Security Blog: Threat actors use agentic AI tooling to find and abuse exposed secrets (2026-11-05) | <https://www.microsoft.com/en-us/security/blog/2026/11/05/threat-actors-use-agentic-ai-tooling-to-find-and-abuse-exposed-secrets/> |
| 2 | GitGuardian blog (2026-11-06) | <https://blog.gitguardian.com/the-agents-have-now-found-your-secrets-on-github-artex-is-abusing-public-secrets-right-now/> |
| 3 | Cyber Security News (2026-11-09) | <https://cybersecuritynews.com/artex-ai-azure-key-vault-secrets/> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-11-05` (raw: 2026-11-05 (Microsoft Security Blog, datePublished 2026-11-05T23:46Z, modified 2026-12-02); GitHub secret searches observed from August 2026; successful service-principal sign-ins from 2026-10-28, precision `day`) |
| Kind | Real incident `incident` |
| Type | [`WEAPON`](../../taxonomy/types.md#weapon) [`CRED`](../../taxonomy/types.md#cred) [`EXFIL`](../../taxonomy/types.md#exfil) |
| Severity | **High** `high` |
| Confidence | **A** — Microsoft's own investigation with indicators; GitGuardian and Cyber Security News report from it |
| Real harm | Yes — Microsoft states secrets and data were exfiltrated from Key Vaults and Storage Accounts at affected tenants; victims are not named or counted |
| AI involvement | Confirmed `confirmed` — Microsoft names the ARTEX agentic framework and describes AI agents carrying out the searches and follow-on actions |
| Region | [Global](../../regions/global.md) |
| Archive ID | `2026-11-05-microsoft-agentic-ai-tooling-exposed-secrets` |

<sub>**Why this classification:** Attackers ran an agentic offensive framework (`WEAPON`) to find leaked application secrets and use them as service-principal identities (`CRED`), then exfiltrated secrets and data from Key Vaults and Storage Accounts (`EXFIL`), hence `incident` and `real_harm: true`. `high`, not `critical`: confirmed exfiltration across more than one tenant, but no victim count, sector or data description. Kept separate from the Storm-0940 / ConnectWise record because Microsoft does not tie the two. Dated to Microsoft's disclosure; the August start and 28 October sign-ins are kept in `date_raw`. Region `GLOBAL` because victims' countries are not disclosed. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Offensive AI capability evolution](../../topics/offensive-ai.md)

**Related records:**

- `2026-10-21` [Microsoft ties the ConnectWise supply-chain compromise to Storm-0940 driving attacks with the ARTEX agentic AI framework](../2026-10/2026-10-21-storm-0940-artex-connectwise-supply-chain.md)<br>  <sub>Microsoft's earlier ARTEX campaign report, also built on abused multitenant application credentials</sub>
- `2026-11-11` [Barracuda: an ARTEX-matched intrusion crossed about 10 cloud accounts in 44 hours through a stale key left with an AI vendor](2026-11-11-barracuda-artex-stale-ai-vendor-key.md)<br>  <sub>Another ARTEX-linked intrusion that ran on a leftover credential</sub>
- `2026-11-13` [Amazon's MadPot decoys capture ARTEX agents stealing AI credentials to pay for their own inference, and trying to beat crypto-exchange KYC with deepfakes](2026-11-13-amazon-madpot-artex-ai-key-theft-deepfake-kyc.md)<br>  <sub>The same appetite for AI-service keys, seen from AWS honeypots</sub>
- `2026-11-05` ["Hacking on Autopilot": Check Point reconstructs ARTEX cybercrime campaigns from recovered operator consoles](2026-11-05-artex-hacking-on-autopilot-cybercrime.md)<br>  <sub>Check Point's view of ARTEX operators, published the same day</sub>

---

[← 2026-11 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-11/2026-11-05-microsoft-agentic-ai-tooling-exposed-secrets.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
