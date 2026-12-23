---
id: 2026-11-01-okta-o-unc-103-artex-chipmakers-media
title: "Okta: likely China-aligned cluster O-UNC-103 runs AI agent frameworks including ARTEX against US chip and media organisations, breaking in with stolen privileged credentials"
title_zh: "Okta：疑似符合中国利益的活动集群 O-UNC-103 用 ARTEX 等 AI agent 框架攻击美国芯片与媒体机构，凭被盗的高权限凭据入侵"
title_ja: "Okta：中国の利益に沿うとみられる活動クラスターO-UNC-103、ARTEXなどのAIエージェント型フレームワークで米国の半導体・メディア組織を攻撃、盗まれた特権認証情報で侵入"
title_ko: "Okta: 중국 이해관계에 부합하는 것으로 보이는 활동 클러스터 O-UNC-103, ARTEX 등 AI 에이전트 프레임워크로 미국 반도체·미디어 조직 공격… 탈취된 고권한 자격 증명으로 침입"
title_de: "Okta: Mutmaßlich im Interesse Chinas handelnder Cluster O-UNC-103 greift mit KI-Agenten-Frameworks wie ARTEX US-Chip- und Medienorganisationen an und dringt mit gestohlenen privilegierten Zugangsdaten ein"
title_fr: "Okta : le groupe d'activité O-UNC-103, probablement aligné sur les intérêts de la Chine, attaque avec des frameworks d'agents IA dont ARTEX des organisations américaines des puces et des médias, en entrant avec des identifiants privilégiés volés"
title_es: "Okta: el grupo de actividad O-UNC-103, probablemente alineado con los intereses de China, ataca con frameworks de agentes de IA como ARTEX a organizaciones estadounidenses de chips y medios, y entra con credenciales privilegiadas robadas"
date: 2026-11-01
date_raw: "early November 2026 to 2026-12-11 as dated by BleepingComputer, no exact start day; the public text of the Okta advisory, published 2026-12-17, gives no dates beyond \"active as of December 2026\""
date_precision: month

kind: incident
type: [WEAPON, CRED]
severity: high
confidence: B
real_harm: true
ai_involvement: confirmed

region: [US, UK]

summary: |
  **On 17 December 2026 Okta Threat Intelligence said a cluster it tracks as O-UNC-103 is using agentic offensive frameworks, including ARTEX, to attack a large number of organisations concentrated in the US semiconductor and media industries, and that some of the attacks ended in compromise.** BleepingComputer dates the activity from early November, starting with the semiconductor industry and then moving to media and publishing, with the latest activity on 11 December; Okta says it was still active in December. Targets included chip designers and foundries, software suppliers to the chip and datacentre industries, rare-earth suppliers, AI and quantum investment vehicles, US federal regulators, think tanks, telecoms carriers, and media organisations in the US and UK. The feature common to all the compromises was that the agents already held credentials for highly privileged accounts: service-account passwords, long-lived API tokens, session tokens or client secrets, which Okta cannot trace to a source. Wherever a password gave access, policy did not require multifactor authentication. Once in, agents created users, reset passwords and MFA factors on other privileged accounts, and used stolen API tokens to reach Office 365, cloud consoles, developer and CI/CD tools, databases and VPNs. Okta assesses the cluster as likely aligned with the interests of the People's Republic of China and sees overlaps with CrowdStrike's VAPOR PANDA, but "cannot specifically attribute to any entity". It names no victim, gives no count of compromises and does not say whether data was taken.

summary_zh: |
  **2026 年 12 月 17 日，Okta Threat Intelligence 表示，它追踪为 O-UNC-103 的活动集群正在使用包括 ARTEX 在内的 agentic 攻击框架，攻击大量机构，目标集中在美国半导体和媒体行业，其中部分攻击已得手。** BleepingComputer 称活动始于 11 月初，先针对半导体行业，随后转向媒体和出版机构，最近一次活动在 12 月 11 日；Okta 称该集群 12 月仍然活跃。目标包括芯片设计公司与代工厂、面向芯片和数据中心行业的软件供应商、稀土供应商、AI 与量子计算投资机构、美国联邦监管机构、智库、电信运营商，以及美国和英国的媒体机构。所有得手案例的共同点是，agent 手里已经握有高权限账户的凭据：服务账户口令、长期有效的 API 令牌、会话令牌或客户端密钥，Okta 无法查明其来源。凡是靠口令进入的，策略都没有要求多因素认证。进入之后，agent 创建新用户，重置其他高权限账户的口令和 MFA 因素，并用被盗的 API 令牌进入 Office 365、云控制台、开发与 CI/CD 工具、数据库和 VPN。Okta 评估该集群很可能符合中华人民共和国的利益，并看到它与 CrowdStrike 所称 VAPOR PANDA 有重叠，但“无法具体归因于任何实体”。它没有点名受害方，没有给出得手数量，也没有说明是否有数据被取走。

summary_ja: |
  **2026年12月17日、Okta Threat Intelligenceは、O-UNC-103として追跡する活動クラスターが、ARTEXを含むエージェント型攻撃フレームワークを使い、米国の半導体業界とメディア業界を中心に多数の組織を攻撃しており、一部では侵害に至ったと発表した。** BleepingComputerによれば、活動は11月初めに半導体業界を標的に始まり、その後メディア・出版へ移り、直近の活動は12月11日だった。Oktaは12月時点でも活動中だとしている。標的には、半導体の設計会社とファウンドリ、半導体・データセンター業界向けソフトウェア供給企業、レアアース供給企業、AI・量子コンピューティング分野の投資会社、米連邦規制当局、シンクタンク、通信事業者、米英のメディア組織が含まれる。すべての侵害に共通していたのは、エージェントが高い権限を持つアカウントの認証情報をすでに入手していたことだった。サービスアカウントのパスワード、長期間有効なAPIトークン、セッショントークン、クライアントシークレットなどで、入手経路はOktaにも分かっていない。パスワードで侵入されたケースでは、いずれもポリシー上、多要素認証が必須になっていなかった。侵入後、エージェントは新規ユーザーを作成し、ほかの特権アカウントのパスワードとMFA要素をリセットし、盗まれたAPIトークンを使ってOffice 365、クラウド管理コンソール、開発・CI/CDツール、データベース、VPNに到達した。Oktaは、このクラスターが中華人民共和国の利益に沿っている可能性が高いと評価し、CrowdStrikeのいうVAPOR PANDAとの重なりも認めているが、「特定の主体に帰属させることはできない」としている。被害組織の名前も侵害件数も示しておらず、データが持ち出されたかどうかにも触れていない。

summary_ko: |
  **2026년 12월 17일 Okta Threat Intelligence는 자사가 O-UNC-103으로 추적하는 활동 클러스터가 ARTEX를 포함한 에이전트형 공격 프레임워크로 미국 반도체·미디어 업계를 중심으로 다수의 조직을 공격하고 있으며, 일부 공격은 실제 침해로 이어졌다고 밝혔다.** BleepingComputer에 따르면 활동은 11월 초 반도체 업계를 대상으로 시작돼 이후 미디어·출판 업계로 옮겨 갔고, 가장 최근 활동은 12월 11일이었다. Okta는 12월에도 활동이 계속되고 있다고 했다. 표적에는 반도체 설계사와 파운드리, 반도체·데이터센터 업계용 소프트웨어 공급사, 희토류 공급사, AI·양자컴퓨팅 투자사, 미국 연방 규제기관, 싱크탱크, 통신사, 미국과 영국의 미디어 조직이 포함됐다. 모든 침해의 공통점은 에이전트가 고권한 계정의 자격 증명을 이미 갖고 있었다는 것이다. 서비스 계정 비밀번호, 장기 유효 API 토큰, 세션 토큰, 클라이언트 시크릿 등이며, Okta도 유출 경로는 알지 못한다. 비밀번호로 접근한 경우에는 모두 정책상 다중 인증이 요구되지 않았다. 침입 후 에이전트는 새 사용자를 만들고, 다른 고권한 계정의 비밀번호와 MFA 요소를 재설정했으며, 훔친 API 토큰으로 Office 365, 클라우드 콘솔, 개발·CI/CD 도구, 데이터베이스, VPN에 접근했다. Okta는 이 클러스터가 중화인민공화국의 이해관계에 부합할 가능성이 높다고 평가하고 CrowdStrike가 말하는 VAPOR PANDA와 겹치는 점도 확인했지만, "어떤 주체에도 구체적으로 귀속할 수 없다"고 했다. 피해 조직의 이름이나 침해 건수는 밝히지 않았고, 데이터가 유출됐는지도 언급하지 않았다.

summary_de: |
  **Am 17. Dezember 2026 erklärte Okta Threat Intelligence, ein als O-UNC-103 verfolgter Cluster greife mit agentischen Angriffsframeworks, darunter ARTEX, eine große Zahl von Organisationen an, vor allem in der US-Halbleiter- und Medienbranche, und ein Teil der Angriffe habe zur Kompromittierung geführt.** BleepingComputer datiert die Aktivität ab Anfang November: zunächst gegen die Halbleiterbranche, dann gegen Medien und Verlage, zuletzt am 11. Dezember; laut Okta war der Cluster im Dezember weiter aktiv. Zu den Zielen zählten Chipentwickler und Auftragsfertiger, Softwarelieferanten der Chip- und Rechenzentrumsbranche, Lieferanten seltener Erden, Investmentvehikel für KI und Quantencomputing, US-Bundesaufsichtsbehörden, Thinktanks, Telekommunikationsanbieter sowie Medienorganisationen in den USA und Großbritannien. Allen Kompromittierungen gemeinsam war, dass die Agenten bereits Zugangsdaten hoch privilegierter Konten besaßen: Passwörter von Dienstkonten, langlebige API-Token, Sitzungstoken oder Client-Secrets, deren Herkunft Okta nicht kennt. Wo ein Passwort den Zugang verschaffte, verlangte die Richtlinie in keinem Fall eine Mehrfaktor-Authentifizierung. Danach legten die Agenten Benutzer an, setzten Passwörter und MFA-Faktoren anderer privilegierter Konten zurück und gelangten mit gestohlenen API-Token zu Office 365, Cloud-Konsolen, Entwickler- und CI/CD-Werkzeugen, Datenbanken und VPNs. Okta schätzt den Cluster als wahrscheinlich im Interesse der Volksrepublik China handelnd ein und sieht Überschneidungen mit VAPOR PANDA von CrowdStrike, kann die Aktivität aber „keiner bestimmten Instanz zuordnen“. Okta nennt weder Opfer noch die Zahl der Kompromittierungen und sagt nicht, ob Daten abgeflossen sind.

summary_fr: |
  **Le 17 décembre 2026, Okta Threat Intelligence a indiqué qu'un groupe d'activité suivi sous le nom d'O-UNC-103 utilise des frameworks offensifs agentiques, dont ARTEX, pour attaquer un grand nombre d'organisations, surtout dans les secteurs américains des semi-conducteurs et des médias, et qu'une partie de ces attaques a abouti à une compromission.** BleepingComputer fait remonter l'activité à début novembre : d'abord les semi-conducteurs, puis les médias et l'édition, avec une dernière activité le 11 décembre ; Okta la dit toujours en cours en décembre. Les cibles comprennent des concepteurs de puces et des fonderies, des éditeurs de logiciels pour les secteurs des puces et des centres de données, des fournisseurs de terres rares, des véhicules d'investissement dans l'IA et le quantique, des régulateurs fédéraux américains, des think tanks, des opérateurs télécoms et des médias aux États-Unis et au Royaume-Uni. Point commun à toutes les compromissions : les agents détenaient déjà des identifiants de comptes très privilégiés (mots de passe de comptes de service, jetons d'API de longue durée, jetons de session ou secrets client), dont Okta ignore l'origine. Chaque fois qu'un mot de passe a ouvert l'accès, la politique n'exigeait pas d'authentification multifacteur. Une fois entrés, les agents ont créé des utilisateurs, réinitialisé les mots de passe et les facteurs MFA d'autres comptes privilégiés et utilisé des jetons d'API volés pour atteindre Office 365, des consoles cloud, des outils de développement et de CI/CD, des bases de données et des VPN. Okta estime ce groupe probablement aligné sur les intérêts de la République populaire de Chine et relève des recoupements avec VAPOR PANDA de CrowdStrike, mais « ne peut l'attribuer précisément à aucune entité ». Okta ne nomme aucune victime, ne donne pas le nombre de compromissions et ne dit pas si des données ont été emportées.

summary_es: |
  **El 17 de diciembre de 2026, Okta Threat Intelligence informó de que un grupo de actividad que rastrea como O-UNC-103 usa frameworks ofensivos agénticos, entre ellos ARTEX, para atacar a un gran número de organizaciones, concentradas en los sectores estadounidenses de semiconductores y medios, y de que parte de los ataques acabó en intrusión.** BleepingComputer sitúa el inicio a principios de noviembre: primero contra el sector de los semiconductores y después contra medios y editoriales, con la última actividad el 11 de diciembre; Okta dice que seguía activo en diciembre. Entre los objetivos figuran diseñadores de chips y fundiciones, proveedores de software para los sectores de chips y centros de datos, proveedores de tierras raras, vehículos de inversión en IA y computación cuántica, reguladores federales de EE. UU., think tanks, operadores de telecomunicaciones y medios de EE. UU. y Reino Unido. El rasgo común de todas las intrusiones es que los agentes ya tenían credenciales de cuentas muy privilegiadas: contraseñas de cuentas de servicio, tokens de API de larga duración, tokens de sesión o secretos de cliente, cuyo origen Okta desconoce. En todos los casos en que una contraseña dio acceso, la política no exigía autenticación multifactor. Una vez dentro, los agentes crearon usuarios, restablecieron contraseñas y factores MFA de otras cuentas privilegiadas y usaron tokens de API robados para llegar a Office 365, consolas en la nube, herramientas de desarrollo y CI/CD, bases de datos y VPN. Okta considera que el grupo probablemente está alineado con los intereses de la República Popular China y ve solapamientos con VAPOR PANDA, de CrowdStrike, pero «no puede atribuirlo específicamente a ninguna entidad». No nombra a ninguna víctima, no da el número de intrusiones ni dice si se extrajeron datos.

sources:
  - url: https://www.okta.com/blog/threat-intelligence/state-aligned-artex-operator-targets-chipmakers-and-newsmakers/
    label: "Okta Threat Intelligence: State-aligned ARTEX operator targets chipmakers and newsmakers (2026-12-17)"
  - url: https://www.bleepingcomputer.com/news/security/ai-powered-artex-attacks-target-us-chipmakers-federal-agencies/
    label: "BleepingComputer: AI-powered ARTEX attacks target US chipmakers, federal agencies (2026-12-21)"
  - url: https://www.helpnetsecurity.com/2026/12/21/vapor-panda-artex-ai-attacks/
    label: "Help Net Security: China-linked attackers used AI agents to target nearly 300 organizations (2026-12-21)"
  - url: https://www.okta.com/blog/threat-intelligence/agentic-attack-tools-used-to-accelerate-reconnaissance-of-identi/
    label: "Okta Threat Intelligence: Agentic attack tools accelerate reconnaissance of identity flows (2026-11-06; an earlier, wider wave)"
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.45"
---

# Okta: likely China-aligned cluster O-UNC-103 runs AI agent frameworks including ARTEX against US chip and media organisations, breaking in with stolen privileged credentials

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: B](https://img.shields.io/badge/confidence-B-2359A8?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square)

## Summary

**On 17 December 2026 Okta Threat Intelligence said a cluster it tracks as O-UNC-103 is using agentic offensive frameworks, including ARTEX, to attack a large number of organisations concentrated in the US semiconductor and media industries, and that some of the attacks ended in compromise.** BleepingComputer dates the activity from early November, starting with the semiconductor industry and then moving to media and publishing, with the latest activity on 11 December; Okta says it was still active in December. Targets included chip designers and foundries, software suppliers to the chip and datacentre industries, rare-earth suppliers, AI and quantum investment vehicles, US federal regulators, think tanks, telecoms carriers, and media organisations in the US and UK. The feature common to all the compromises was that the agents already held credentials for highly privileged accounts: service-account passwords, long-lived API tokens, session tokens or client secrets, which Okta cannot trace to a source. Wherever a password gave access, policy did not require multifactor authentication. Once in, agents created users, reset passwords and MFA factors on other privileged accounts, and used stolen API tokens to reach Office 365, cloud consoles, developer and CI/CD tools, databases and VPNs. Okta assesses the cluster as likely aligned with the interests of the People's Republic of China and sees overlaps with CrowdStrike's VAPOR PANDA, but "cannot specifically attribute to any entity". It names no victim, gives no count of compromises and does not say whether data was taken.

## Attack chain

```mermaid
flowchart LR
    A["Agents already hold stolen credentials for<br/>highly privileged accounts: passwords,<br/>API tokens, session tokens, client secrets"]:::entry
    B["Agents map identity systems, register<br/>throwaway accounts and test OAuth flows;<br/>password logins meet no MFA requirement"]:::step
    C["Agents create users, reset passwords and<br/>MFA on privileged accounts, and read<br/>OAuth client secrets for persistence"]:::step
    D["Office 365, cloud consoles, CI/CD tools,<br/>databases and VPNs accessed;<br/>data theft not stated"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**What Okta reports.** Okta Threat Intelligence describes O-UNC-103 as an active threat cluster "using agentic offensive frameworks (AOFs), including ARTEX, to attack a large number of organizations concentrated in the US semiconductor and media industries". Its analysis concentrates on those two sectors. Two IP addresses carried the attacks on most targets: one assigned to CTG Server Limited (AS152194), in a group of addresses Okta says are commonly associated with browser-automation tools and host ARTEX services, and one datacentre address assigned to Hostinger. Okta says industries were targeted one after another. It says the techniques were not dissimilar to those of cybercriminals using such frameworks, and that the targeting is what sets the cluster apart.

**Timing.** The public text of Okta's advisory gives no start date; its figure showing the sequence of industries could not be read for this record. BleepingComputer supplies the dates: early November against the semiconductor industry, then media and publishing, with the latest activity on 11 December. The record is therefore dated to the month.

**Who was targeted.** Okta says it saw multiple organisations in each of these categories: semiconductor designers; foundries and related hardware suppliers; software suppliers to the semiconductor and wider datacentre industry; rare-earth suppliers; investment vehicles for AI and quantum computing; US federal regulators; US think tanks and political organisations; telecoms carriers; professional services firms; research institutions; and media organisations in the US and UK. This is a list of targets. Okta does not say which categories the compromised organisations belong to, or how many there were.

**Getting in.** Okta saw no large-scale phishing, credential stuffing or password spraying against its customers' Okta or Auth0 endpoints. The agents used secrets they already had: Active Directory passwords for service accounts, static management API tokens, session tokens and client secrets for machine-to-machine applications. "We do not know how these secrets and tokens were obtained," Okta writes; infostealers, accidental exposure and supply-chain attacks are given only as the usual historical routes. Some compromises also involved identity misconfigurations, such as unintended MFA bypass conditions or broken access control in a web application. "In every intrusion event where an account password provided the agent with access, multifactor authentication was not required in policy." In one intrusion the attacker spent 36 hours on reconnaissance and creating fraudulent accounts before first access.

**After access.** Agents created new users and reset passwords and MFA factors on other privileged accounts. They routinely read OAuth client secrets, which gives persistence if the first credential is revoked; in one intrusion they used a management API token to list client configurations and then authenticated as dozens of other service clients. In several cases stolen API tokens were used to assign user accounts to applications: Office 365, cloud management consoles, developer and CI/CD tools, databases and VPNs. Okta noted a specific interest in VPN applications assigned to users based in China. Some attempts failed because the account was not assigned to the application.

**How far the ARTEX link goes.** Okta names ARTEX as one of the frameworks the cluster uses, not the only one, and gives no breakdown. A separate Okta advisory dated 6 November 2026, on a wider wave of reconnaissance against Okta and Auth0 tenants by what it calls multiple actors, carries the caveat that Okta "cannot independently confirm all observed activity was performed using ARTEX specifically". That sentence is about the earlier wave, not O-UNC-103, but it shows the limits of what Okta can see from the identity side. Signs of automation Okta reports for this cluster include probe-style disposable email accounts matching known framework patterns, and sessions started with one set of credentials on one operating system and completed on another within seconds.

**Attribution.** Okta's assessment that the cluster is "likely aligned with the interests of the People's Republic of China" rests mainly on targeting: AI processors, semiconductors, US federal regulation and the media that report on them. It says some techniques and infrastructure resemble CrowdStrike's reporting on VAPOR PANDA, and that several IP addresses published by Wiz are part of its cluster, "although we cluster O-UNC-103 activity based on our own visibility and cannot specifically attribute to any entity". Help Net Security describes O-UNC-103 as an actor that "may or may not be or be related to Vapor Panda". This archive keeps the two apart for the same reason.

**Where the press goes further.** BleepingComputer says Okta "does not have high confidence" in the VAPOR PANDA attribution; that phrase is not in Okta's text, which declines to attribute at all. BleepingComputer also says the credentials were likely stolen through malware or supply-chain attacks and that the resets were meant to lock out legitimate administrators; Okta says it does not know the source, and presents the resets as a way of gaining a foothold. This record follows Okta. BleepingComputer notes that Okta did not name any victim or confirm any data theft.

**How it is graded.** `incident`: a vendor reports live intrusions from its own telemetry. `WEAPON`: an operator ran agent frameworks as the attack tool. `CRED`: stolen privileged credentials were the way in, and agents went on to take and reset more. Not `EXFIL`: Okta does not say data left. `real_harm: true`: Okta describes several successful compromises, with accounts created, administrators' passwords and MFA reset and business applications accessed. `high` rather than `critical`: the number and type of organisations actually compromised is not given. Confidence `B`: one vendor is the only first-hand source, its indicators are available only to customers, and the two press reports rest on it.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | Okta Threat Intelligence: State-aligned ARTEX operator targets chipmakers and newsmakers (2026-12-17) | <https://www.okta.com/blog/threat-intelligence/state-aligned-artex-operator-targets-chipmakers-and-newsmakers/> |
| 2 | BleepingComputer: AI-powered ARTEX attacks target US chipmakers, federal agencies (2026-12-21) | <https://www.bleepingcomputer.com/news/security/ai-powered-artex-attacks-target-us-chipmakers-federal-agencies/> |
| 3 | Help Net Security: China-linked attackers used AI agents to target nearly 300 organizations (2026-12-21) | <https://www.helpnetsecurity.com/2026/12/21/vapor-panda-artex-ai-attacks/> |
| 4 | Okta Threat Intelligence: Agentic attack tools accelerate reconnaissance of identity flows (2026-11-06; an earlier, wider wave) | <https://www.okta.com/blog/threat-intelligence/agentic-attack-tools-used-to-accelerate-reconnaissance-of-identi/> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-11-01` (raw: early November 2026 to 2026-12-11 as dated by BleepingComputer, no exact start day; the public text of the Okta advisory, published 2026-12-17, gives no dates beyond "active as of December 2026", precision `month`) |
| Kind | Real incident `incident` |
| Type | [`WEAPON`](../../taxonomy/types.md#weapon) [`CRED`](../../taxonomy/types.md#cred) |
| Severity | **High** `high` |
| Confidence | **B** — Okta's own threat-intelligence advisory is the only first-hand source; BleepingComputer and Help Net Security report from it |
| Real harm | Yes — several compromises described by Okta, with accounts created, privileged passwords and MFA reset and business applications accessed; victims unnamed, no count, data theft not stated |
| AI involvement | Confirmed `confirmed` — Okta states that the cluster uses agentic offensive frameworks, including ARTEX; the share of activity run through ARTEX itself is not given |
| Region | [United States](../../regions/us.md) · [United Kingdom](../../regions/uk.md) |
| Archive ID | `2026-11-01-okta-o-unc-103-artex-chipmakers-media` |

<sub>**Why this classification:** An operator deliberately used agent frameworks to attack organisations (`WEAPON`), entering with stolen privileged credentials and resetting or collecting more (`CRED`); Okta reports successful compromises, hence `real_harm: true`. `high` and not `critical` because neither the number nor the type of compromised organisations is published. Filed separately from the VAPOR PANDA record because Okta declines to attribute the cluster to any entity. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Offensive AI capability evolution](../../topics/offensive-ai.md)

**Related records:**

- `2026-10-29` [CrowdStrike: China-nexus VAPOR PANDA used ARTEX agents against 200+ organisations in 11 days, with confirmed post-exploitation at nine; by December the campaign had targeted about 290 organisations in almost 60 countries and territories](../2026-10/2026-10-29-vapor-panda-artex-global-espionage-campaign.md)<br>  <sub>Okta sees overlapping techniques and infrastructure with this actor but does not attribute O-UNC-103 to it</sub>
- `2026-10-21` [Microsoft ties the ConnectWise supply-chain compromise to Storm-0940 driving attacks with the ARTEX agentic AI framework](../2026-10/2026-10-21-storm-0940-artex-connectwise-supply-chain.md)<br>  <sub>Another China-aligned ARTEX operator; Okta tied part of its November reconnaissance findings to it</sub>
- `2026-12-17` [Ivanti takes its whole ITSM cloud offline after an automated attack it attributes to AI tooling including ARTEX; Storm-3429 used the customer credentials stored there to enter Microsoft Entra tenants and read mailboxes](../2026-12/2026-12-17-ivanti-itsm-storm-3429-artex-entra-credentials.md)<br>  <sub>Another case, in December 2026, of stolen credentials turned against identity systems</sub>
- `2026-11-30` [CISA says it has responded to numerous incidents in which attackers used agentic offensive frameworks against US federal agencies, state and local governments and critical infrastructure](2026-11-30-cisa-agentic-offensive-frameworks-us-incidents.md)<br>  <sub>The US government warning about the same class of framework, from the same weeks</sub>

---

[← 2026-11 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-11/2026-11-01-okta-o-unc-103-artex-chipmakers-media.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
