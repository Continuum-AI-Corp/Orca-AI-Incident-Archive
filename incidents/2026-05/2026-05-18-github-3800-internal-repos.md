---
id: 2026-05-18-github-3800-internal-repos
title: "About 4,300 internal GitHub repositories compromised via a poisoned Nx Console extension (first reported as 3,800); secrets dumped from 11 repositories"
title_zh: "经被投毒的 Nx Console 扩展，GitHub 内部约 4,300 个仓库被攻陷（最初报告为 3,800 个），11 个仓库的机密被导出"
title_ja: "汚染されたNx Console拡張機能を起点にGitHubの社内リポジトリ約4,300件が侵害（当初報告は3,800件）、11リポジトリのシークレットが抜き取られる"
title_ko: "오염된 Nx Console 확장을 통해 GitHub 내부 저장소 약 4,300개 침해(처음 보고는 3,800개)… 11개 저장소의 시크릿 유출"
title_de: "Rund 4.300 interne GitHub-Repositories über eine vergiftete Nx-Console-Erweiterung kompromittiert (zunächst 3.800 gemeldet); Secrets aus 11 Repositories abgegriffen"
title_fr: "Environ 4 300 dépôts GitHub internes compromis via une extension Nx Console piégée (3 800 annoncés au départ) ; secrets extraits de 11 dépôts"
title_es: "Unos 4.300 repositorios internos de GitHub comprometidos mediante una extensión Nx Console envenenada (inicialmente se informó de 3.800); secretos extraídos de 11 repositorios"
date: 2026-05-18
date_precision: day
date_raw: "2026-05-18"

kind: incident
type: [SUPPLY, CRED]
severity: critical
confidence: A
real_harm: true
ai_involvement: confirmed

region: [GLOBAL]

summary: |
  The starting point was a malicious version of the VS Code extension **Nx Console v18.95.0** — **exposed for only 18 minutes**, yet it infected GitHub employee workstations. The attacker (TeamPCP / UNC6780) exfiltrated internal source code and data. GitHub rotated secrets and the **GitHub Enterprise Server signing key**, and told enterprise customers to update manually. **Update, 10 December 2026:** after a third-party review of the copied data, GitHub put the theft at about 4,300 internal repositories (3,566 downloaded as archives with the employee's stolen GitHub CLI OAuth token, the rest cloned with it and with compromised bot credentials) and said the attacker ran unauthorized GitHub Actions workflows in 11 internal repositories to print their secrets, then deleted the runs. Some internal repositories held a limited amount of customer-provided information, including names and business contact details, and GitHub notified affected enterprise customers that day; it found no access to customer enterprises, organizations or repositories


summary_zh: |
  起点是 VS Code 扩展 **Nx Console v18.95.0** 的恶意版本 —— **仅暴露 18 分钟**，就感染了 GitHub 员工工作站。攻击者（TeamPCP / UNC6780）外带内部源码与数据。GitHub 轮换机密与 **GitHub Enterprise Server 签名密钥**，要求企业客户手动更新。**2026 年 12 月 10 日更新：** 经第三方审查被复制的数据后，GitHub 把被盗仓库数定为约 4,300 个（其中 3,566 个是用该员工被盗的 GitHub CLI OAuth 令牌以压缩包形式下载的，其余是用该令牌和被攻陷的机器人账号凭据克隆的），并称攻击者在 11 个内部仓库中运行了未经授权的 GitHub Actions 工作流来打印其中的机密，随后删除了运行记录。部分内部仓库存有少量客户提供的信息，包括姓名和业务联系方式，GitHub 当天通知了受影响的企业客户；它没有发现攻击者访问客户的企业、组织或仓库

summary_ja: |
  起点はVS Code拡張機能**Nx Console v18.95.0**の悪性バージョン——**公開されていたのはわずか18分間**だったが、GitHub従業員のワークステーションに感染した。攻撃者（TeamPCP／UNC6780）は内部ソースコードとデータを持ち出した。GitHubはシークレットと**GitHub Enterprise Serverの署名鍵**をローテーションし、エンタープライズ顧客には手動での更新を求めた。**2026年12月10日更新：** 複製されたデータを第三者が精査した結果、GitHubは盗まれた社内リポジトリを約4,300件とした（うち3,566件は従業員から盗まれたGitHub CLIのOAuthトークンでアーカイブとしてダウンロードされ、残りはこのトークンと侵害されたボットの認証情報でクローンされた）。攻撃者は11の社内リポジトリで無許可のGitHub Actionsワークフローを実行してシークレットを出力させ、その後実行記録を削除した。一部の社内リポジトリには氏名や業務上の連絡先を含む顧客提供情報が少量含まれており、GitHubは同日、影響を受けたエンタープライズ顧客に通知した。顧客のエンタープライズ、組織、リポジトリへのアクセスは見つかっていない

summary_ko: |
  출발점은 VS Code 확장 프로그램 **Nx Console v18.95.0**의 악성 버전이었다 — **노출된 시간은 18분에 불과했지만** GitHub 직원 워크스테이션을 감염시켰다. 공격자(TeamPCP / UNC6780)는 내부 소스 코드와 데이터를 유출했다. GitHub은 시크릿과 **GitHub Enterprise Server 서명 키**를 교체하고 기업 고객에게 수동 업데이트를 안내했다. **2026년 12월 10일 업데이트:** 복사된 데이터를 제3자가 검토한 뒤 GitHub은 탈취된 내부 저장소를 약 4,300개로 정정했다(3,566개는 직원에게서 탈취한 GitHub CLI OAuth 토큰으로 압축 파일 형태로 내려받았고, 나머지는 이 토큰과 침해된 봇 자격 증명으로 복제했다). 공격자는 11개 내부 저장소에서 승인되지 않은 GitHub Actions 워크플로를 실행해 시크릿을 출력하게 한 뒤 실행 기록을 삭제했다. 일부 내부 저장소에는 이름과 업무 연락처를 포함한 고객 제공 정보가 소량 있었고, GitHub은 같은 날 영향을 받은 기업 고객에게 통지했다. 고객의 엔터프라이즈, 조직, 저장소에 대한 접근은 발견되지 않았다

summary_de: |
  Ausgangspunkt war eine bösartige Version der VS-Code-Erweiterung **Nx Console v18.95.0** — **nur 18 Minuten lang exponiert**, infizierte aber Arbeitsrechner von GitHub-Mitarbeitern. Der Angreifer (TeamPCP / UNC6780) exfiltrierte internen Quellcode und Daten. GitHub rotierte Secrets und den **Signaturschlüssel von GitHub Enterprise Server** und forderte Unternehmenskunden auf, manuell zu aktualisieren. **Update vom 10. Dezember 2026:** Nach einer Prüfung der kopierten Daten durch einen Dritten bezifferte GitHub den Diebstahl auf rund 4.300 interne Repositories (3.566 mit dem gestohlenen GitHub-CLI-OAuth-Token des Mitarbeiters als Archive heruntergeladen, der Rest damit und mit kompromittierten Bot-Zugangsdaten geklont). Der Angreifer ließ in 11 internen Repositories nicht autorisierte GitHub-Actions-Workflows laufen, die deren Secrets ausgaben, und löschte danach die Läufe. Einige interne Repositories enthielten in geringem Umfang von Kunden bereitgestellte Informationen, darunter Namen und geschäftliche Kontaktdaten; GitHub benachrichtigte betroffene Unternehmenskunden am selben Tag und fand keinen Zugriff auf Enterprises, Organisationen oder Repositories von Kunden

summary_fr: |
  Le point de départ était une version malveillante de l'extension VS Code **Nx Console v18.95.0** — **exposée seulement 18 minutes**, elle a pourtant infecté les postes de travail d'employés GitHub. L'attaquant (TeamPCP / UNC6780) a exfiltré du code source interne et des données. GitHub a renouvelé les secrets et la **clé de signature de GitHub Enterprise Server**, et a demandé aux clients entreprise de mettre à jour manuellement. **Mise à jour du 10 décembre 2026 :** après l'examen par un tiers des données copiées, GitHub a porté le vol à environ 4 300 dépôts internes (3 566 téléchargés sous forme d'archives avec le jeton OAuth GitHub CLI volé à l'employé, les autres clonés avec ce jeton et avec des identifiants de bots compromis) et indiqué que l'attaquant avait exécuté des workflows GitHub Actions non autorisés dans 11 dépôts internes pour en afficher les secrets, avant d'en supprimer les exécutions. Certains dépôts internes contenaient une quantité limitée d'informations fournies par des clients, dont des noms et des coordonnées professionnelles ; GitHub a prévenu les clients entreprise concernés le jour même et n'a constaté aucun accès aux entreprises, organisations ou dépôts des clients

summary_es: |
  El punto de partida fue una versión maliciosa de la extensión de VS Code **Nx Console v18.95.0** — **expuesta solo durante 18 minutos**, y aun así infectó estaciones de trabajo de empleados de GitHub. El atacante (TeamPCP / UNC6780) exfiltró código fuente interno y datos. GitHub rotó secretos y la **clave de firma de GitHub Enterprise Server**, y dijo a los clientes empresariales que actualizaran manualmente. **Actualización del 10 de diciembre de 2026:** tras la revisión de los datos copiados por un tercero, GitHub elevó el robo a unos 4.300 repositorios internos (3.566 descargados como archivos con el token OAuth de GitHub CLI robado al empleado y el resto clonados con ese token y con credenciales de bots comprometidas) y dijo que el atacante ejecutó flujos de trabajo de GitHub Actions no autorizados en 11 repositorios internos para imprimir sus secretos y después borró las ejecuciones. Algunos repositorios internos contenían una cantidad limitada de información aportada por clientes, como nombres y datos de contacto profesional; GitHub avisó ese mismo día a los clientes empresariales afectados y no halló acceso a empresas, organizaciones ni repositorios de clientes

sources:
  - url: https://github.com/nrwl/nx-console/security/advisories/GHSA-c9j4-9m59-847w
    label: "nx-console advisory"
  - url: https://github.blog/security/investigating-unauthorized-access-to-githubs-internal-repositories/
    label: GitHub Blog
  - url: https://www.securityweek.com/github-confirms-hack-impacting-3800-internal-repositories/
    label: SecurityWeek
  - url: https://blog.github.com/security/update-on-the-may-2026-github-security-incident/
    label: "GitHub Blog (Alexis Wales): Update on the May 2026 GitHub security incident (2026-12-10)"
  - url: https://thehackernews.com/2026/12/github-confirms-enterprise-customer.html
    label: "The Hacker News (2026-12-11; direct request 403, read via Wayback)"
  - url: https://www.bleepingcomputer.com/news/security/github-says-hackers-breached-4-300-internal-repos-in-may-incident/
    label: "BleepingComputer (2026-12-11; direct request 403, read via Wayback)"
  - url: https://www.govinfosecurity.com/github-confirms-wider-impact-supply-chain-hack-in-may-a-33688
    label: "GovInfoSecurity (2026-12-11)"

disputed: false
landmark: true
scan_month: 2026-05
scan_ref: "SCAN.md §6 2026-05"
---

# About 4,300 internal GitHub repositories compromised via a poisoned Nx Console extension (first reported as 3,800); secrets dumped from 11 repositories

![severity: critical](https://img.shields.io/badge/severity-critical-88091D?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-D1394B?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: SUPPLY](https://img.shields.io/badge/type-SUPPLY-B08528?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-B08528?style=flat-square)

## Summary

The starting point was a malicious version of the VS Code extension **Nx Console v18.95.0** — **exposed for only 18 minutes**, yet it infected GitHub employee workstations. The attacker (TeamPCP / UNC6780) exfiltrated internal source code and data. GitHub rotated secrets and the **GitHub Enterprise Server signing key**, and told enterprise customers to update manually. **Update, 10 December 2026:** after a third-party review of the copied data, GitHub put the theft at about 4,300 internal repositories (3,566 downloaded as archives with the employee's stolen GitHub CLI OAuth token, the rest cloned with it and with compromised bot credentials) and said the attacker ran unauthorized GitHub Actions workflows in 11 internal repositories to print their secrets, then deleted the runs. Some internal repositories held a limited amount of customer-provided information, including names and business contact details, and GitHub notified affected enterprise customers that day; it found no access to customer enterprises, organizations or repositories

## Attack chain

```mermaid
flowchart LR
    E["Poisoned package / repository / agent config"]:::entry
    S0["Developer or agent installs it automatically"]:::step
    S1["The agent picks them up and calls out"]:::step
    I["Credentials are abused"]:::impact
    E --> S0 --> S1 --> I
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**Update (10 December 2026) — GitHub's completed review.** GitHub's CISO Alexis Wales published "Update on the May 2026 GitHub security incident" after a third-party firm finished reviewing the copied data. *Root cause and timeline.* On 18 May a GitHub employee's Nx Console extension auto-updated to the malicious v18.95.0, published to the Visual Studio Marketplace "as part of a broader supply-chain attack against the Nx ecosystem"; at about 15:21 UTC it collected the employee's GitHub CLI OAuth token and sent it to attacker infrastructure. Within minutes the attacker pushed GitHub Actions workflows to internal repositories that printed the repository and organisation secrets available to them, then deleted the workflow runs; repeating this with the token and with bot-account credentials taken from the first workflows, it affected 11 internal repositories, and audit-log records of the secrets passed to each run let GitHub identify exactly which were exposed. Between 16:48 and 17:47 UTC the attacker downloaded 3,566 private internal repositories as archives and cloned several more; cloning with the compromised bot credentials brought the total to approximately 4,300 (revised from the approximately 3,800 reported in May "following further forensic analysis"). On 19 and 20 May it used an internal automation token and several Slack bot tokens to query GitHub's internal API and Slack workspace for more secrets, which canary tokens flagged. Automated detection fired at 16:45 UTC on 18 May, about 85 minutes after the compromise; GitHub's security team revoked the stolen OAuth token at 19:58 (the attacker kept running secret-extraction workflows with bot credentials from 19:57 to 22:55 UTC), production deployments were paused for about eight hours on 20–21 May while high-risk credentials were rotated, and GitHub considers the incident contained as of 23 May. *Impact.* GitHub found no evidence of access to customer enterprises, organisations or repositories. Some internal repositories held "a limited amount of customer-provided information, primarily operational and administrative", in some cases including names and business contact details; GitHub notified affected enterprise customers directly on 10 December, and an organisation not contacted had no such information identified. One copied repository held the GitHub Enterprise Server update-package signing key, rotated out of band (administrator guidance of 26 May). GitHub found one additional affected device in its fleet, and its scan of the copied source code found a limited number of vulnerabilities, none reachable or externally exposed. *Changes.* An allowlist and auto-update controls for VS Code extensions on employee devices, automatic revocation of tokens behaving anomalously, workflow logs that cannot be erased by deleting a run, third-party Actions pinned to full commit SHAs across about 1,950 internal repositories (enforced since 10 June), Slack apps restricted to trusted networks, and a partner containment-request process.

**How others reported it, and where they differ.** The Hacker News, BleepingComputer and GovInfoSecurity (all 11 December) report the 4,300 figure, the 11 repositories and the customer notification. On the attacker's own claim they differ: BleepingComputer (citing KELA) and GovInfoSecurity say TeamPCP claimed about 4,000 repositories, while The Hacker News describes the claim as roughly 3,800 and says GitHub called it "directionally consistent". GitHub's update does not name the attacker; The Hacker News and BleepingComputer note this, and the TeamPCP attribution in this record rests on the group's own claim. GovInfoSecurity says the malicious extension was listed for 11 minutes, and The Hacker News says it was pulled "within the hour"; Nx's advisory gives about 18 minutes on the Visual Studio Marketplace (12:30 to 12:48 UTC) and about 36 minutes on OpenVSX, so this record keeps 18 minutes for the Marketplace. GovInfoSecurity's figure of 700 repositories cloned with bot credentials is not in GitHub's text. The Hacker News adds that the malicious extension is tracked as CVE-2026-48027 (CVSS 9.3) and has been in CISA's KEV catalogue since 27 May, per its CVE record, and that the Nx contributor's token had been stolen in the 11 May TanStack npm compromise.

**On AI involvement.** Neither GitHub's December update nor Nx's advisory describes an AI or agent component in this intrusion; the only AI reference in GitHub's post is its own AI-assisted scanning of the copied code. This record's `ai_involvement` was set when it was first written and is not changed by this update.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | nx-console advisory | <https://github.com/nrwl/nx-console/security/advisories/GHSA-c9j4-9m59-847w> |
| 2 | GitHub Blog | <https://github.blog/security/investigating-unauthorized-access-to-githubs-internal-repositories/> |
| 3 | SecurityWeek | <https://www.securityweek.com/github-confirms-hack-impacting-3800-internal-repositories/> |
| 4 | GitHub Blog (Alexis Wales): Update on the May 2026 GitHub security incident (2026-12-10) | <https://blog.github.com/security/update-on-the-may-2026-github-security-incident/> |
| 5 | The Hacker News (2026-12-11; direct request 403, read via Wayback) | <https://thehackernews.com/2026/12/github-confirms-enterprise-customer.html> |
| 6 | BleepingComputer (2026-12-11; direct request 403, read via Wayback) | <https://www.bleepingcomputer.com/news/security/github-says-hackers-breached-4-300-internal-repos-in-may-incident/> |
| 7 | GovInfoSecurity (2026-12-11) | <https://www.govinfosecurity.com/github-confirms-wider-impact-supply-chain-hack-in-may-a-33688> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-05-18` (raw: 2026-05-18, precision `day`) |
| Kind | Incident `incident` |
| Type | [`SUPPLY`](../../taxonomy/types.md#supply) Supply-chain poisoning · [`CRED`](../../taxonomy/types.md#cred) Credential abuse |
| Severity | **Critical** `critical` |
| Confidence | **A** — primary source (vendor / victim / law enforcement / official report) |
| Real harm | Yes |
| AI involvement | Confirmed `confirmed` |
| Region | [Global](../../regions/global.md) |
| Archive ID | `2026-05-18-github-3800-internal-repos` |

<sub>**Why this classification:** Real incident with a confirmed victim. Rated `critical`: confirmed real damage at the multi-organization / government / critical-infrastructure / supply-chain-worm level, or a first-of-its-kind capability milestone with real victims. Grading criteria: see [taxonomy/severity.md](../../taxonomy/severity.md) and [taxonomy/confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Agent supply-chain poisoning](../../topics/agent-supply-chain.md)

**Related records:**

- `2026-05-19` [TrapDoor: poisoning three ecosystems to corrupt AI assistant configs](2026-05-19-trapdoor-poisons-agent-configs.md)<br>  <sub>TrapDoor: poisoning three ecosystems to corrupt AI assistant configs</sub>
- `2026-05-21` [Composio: agent automation itself becomes the privilege-escalation path](2026-05-21-composio-agent-automation-privesc.md)<br>  <sub>Composio: agent automation itself becomes the privilege-escalation path</sub>
- `2026-05-11` [TanStack npm "Mini Shai-Hulud"](2026-05-11-tanstack-npm-mini-shai.md)<br>  <sub>TanStack npm "Mini Shai-Hulud"</sub>
- `2026-05-04` [Braintrust's AWS account compromised, all customers told to rotate AI keys](2026-05-04-braintrust-aws-zhang-hao-gong.md)<br>  <sub>Braintrust's AWS account compromised, all customers told to rotate AI keys</sub>

---

[← 2026-05 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-05/2026-05-18-github-3800-internal-repos.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
