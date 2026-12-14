---
id: 2026-10-30-chainalysis-offensive-agentic-techniques-breach
title: "Chainalysis says an attacker using \"offensive agentic techniques\" broke into its systems and internal tools, later exposing password hashes and live tokens for all users"
title_zh: "Chainalysis 称攻击者用“攻击性 agentic 技术”侵入其系统和内部工具，后又确认全体用户的密码哈希和有效令牌外泄"
title_ja: "Chainalysis、「攻撃的なエージェント型の手法」を使う攻撃者にシステムと社内ツールへ侵入されたと発表　その後、全ユーザーのパスワードハッシュと有効なトークンの露出を確認"
title_ko: "Chainalysis \"'공격적 에이전트형 기법'을 쓴 공격자가 시스템과 내부 도구에 침입\"… 이후 전체 사용자의 비밀번호 해시와 유효 토큰 노출 확인"
title_de: "Chainalysis: Ein Angreifer mit „offensiven agentischen Techniken“ drang in Systeme und interne Werkzeuge ein – später bestätigt das Unternehmen, dass Passwort-Hashes und aktive Tokens aller Nutzer offenlagen"
title_fr: "Chainalysis indique qu'un attaquant recourant à des « techniques agentiques offensives » a pénétré ses systèmes et outils internes, puis que les hachages de mots de passe et les jetons actifs de tous les utilisateurs ont été exposés"
title_es: "Chainalysis afirma que un atacante que usó «técnicas agénticas ofensivas» entró en sus sistemas y herramientas internas, y después confirma que quedaron expuestos los hashes de contraseñas y los tokens activos de todos los usuarios"
date: 2026-10-30
date_raw: "2026-10-30 (first disclosure, published about 5:14 PM ET per BleepingComputer; Chainalysis says it detected the actor 'this month', with no exact date). Updates: 2026-11-02 (Reactor and Data Solutions offline), 2026-11-04 (on-path attack exposed a subset of passwords; all users' names, usernames, password hashes and live tokens found exposed on Monday 2026-11-02; KYT and login page offline), 2026-11-06 (phased KYT restore), 2026-11-07 (Reactor, KYT and Address Screening back), 2026-11-10 (Data Solutions back)"
date_precision: day

kind: incident
type: [WEAPON, CRED]
severity: high
confidence: A
real_harm: true
ai_involvement: unverified

region: [US, GLOBAL]

summary: |
  **Blockchain-analytics firm Chainalysis, whose tools are used by law-enforcement agencies, exchanges and financial institutions, disclosed on 30 October 2026 that "this month, Chainalysis detected an external actor using offensive agentic techniques to gain unauthorized access to Chainalysis systems and internal tools".** Its first notice said only non-sensitive data such as user IDs, full names, email addresses and organization role labels had been accessed, with no sign of access to investigation content, clear-text passwords, MFA secrets or session tokens. The picture then worsened: on 2 November it took Reactor and Data Solutions offline; on 4 November it said an "on-path attack" had exposed a subset of customer passwords, that it had found on Monday 2 November that "names, usernames, password hashes and live tokens for all Chainalysis users were exposed", and, after further abnormal activity, it took KYT, address screening and the login page offline as well. All users had to reset passwords and rotate API keys; Reactor, KYT and Address Screening came back on 7 November and Data Solutions on 10 November. Chainalysis says it still has no evidence that investigations data was accessed or attribution data manipulated, and that the incident is unrelated to the Binance theft. It has given no technical detail on the "agentic techniques", the attacker or the entry point, so AI involvement is recorded as `unverified`.

summary_zh: |
  **区块链分析公司 Chainalysis（其工具被执法机构、交易所和金融机构使用）于 2026 年 10 月 30 日披露：“本月，Chainalysis 发现一名外部行为者使用攻击性 agentic 技术，未经授权访问了 Chainalysis 的系统和内部工具。”** 首份通知称被访问的只是用户 ID、全名、电子邮件地址和组织角色标签等非敏感数据，没有迹象表明调查内容、明文密码、MFA 密钥或会话令牌遭访问。此后情况恶化：11 月 2 日它下线了 Reactor 和 Data Solutions；11 月 4 日它表示一次“on-path attack”（中间人攻击）泄露了部分客户的密码，并称 11 月 2 日（周一）发现“全体 Chainalysis 用户的姓名、用户名、密码哈希和有效令牌”已暴露给恶意行为者；在又发现异常活动后，它把 KYT、地址筛查产品和登录页也一并下线。所有用户都须重置密码并轮换 API 密钥；Reactor、KYT 和 Address Screening 于 11 月 7 日恢复，Data Solutions 于 11 月 10 日恢复。Chainalysis 称仍没有证据表明调查数据遭访问或归因数据被篡改，并称事件与币安被盗无关。它没有就“agentic 技术”、攻击者或入口给出任何技术细节，因此 AI 参与记为 `unverified`。

summary_ja: |
  **法執行機関や取引所、金融機関が使うツールを提供するブロックチェーン分析企業Chainalysisは2026年10月30日、「今月、Chainalysisは外部の攻撃者が攻撃的なエージェント型の手法を使ってChainalysisのシステムと社内ツールに不正アクセスしたことを検知した」と公表した。** 最初の通知では、アクセスされたのはユーザーID、氏名、メールアドレス、組織内の役割ラベルといった機微でないデータだけで、調査内容、平文のパスワード、MFAシークレット、セッショントークンへのアクセスの兆候はないとしていた。その後、状況は悪化した。11月2日にReactorとData Solutionsを停止し、11月4日には「on-path attack」で一部顧客のパスワードが露出したこと、さらに11月2日（月曜日）に「全Chainalysisユーザーの氏名、ユーザー名、パスワードハッシュ、有効なトークン」が露出していたと判明したことを公表した。さらなる異常な活動を受けて、KYT、アドレススクリーニング製品、ログインページも停止した。全ユーザーにパスワードのリセットとAPIキーのローテーションが求められ、Reactor、KYT、Address Screeningは11月7日、Data Solutionsは11月10日に復旧した。Chainalysisは、調査データへのアクセスや帰属データの改ざんの証拠は依然ないとし、Binanceの窃取事件とは無関係だとしている。「エージェント型の手法」や攻撃者、侵入経路について技術的な説明はなく、AI関与は `unverified` とする。

summary_ko: |
  **법 집행기관과 거래소, 금융기관이 쓰는 도구를 제공하는 블록체인 분석업체 Chainalysis는 2026년 10월 30일 "이번 달 Chainalysis는 외부 행위자가 공격적 에이전트형 기법을 이용해 Chainalysis 시스템과 내부 도구에 무단 접근한 것을 탐지했다"고 공개했다.** 첫 공지에서는 사용자 ID, 이름, 이메일 주소, 조직 내 역할 라벨 같은 민감하지 않은 데이터만 접근됐고 조사 내용, 평문 비밀번호, MFA 시크릿, 세션 토큰에 접근한 흔적은 없다고 했다. 이후 상황은 악화됐다. 11월 2일 Reactor와 Data Solutions를 중단했고, 11월 4일에는 'on-path attack'으로 일부 고객의 비밀번호가 노출됐으며 11월 2일(월요일) "모든 Chainalysis 사용자의 이름, 사용자명, 비밀번호 해시, 유효 토큰"이 악의적 행위자에게 노출된 사실을 발견했다고 밝혔다. 추가 이상 활동이 확인되자 KYT와 주소 스크리닝 제품, 로그인 페이지도 내렸다. 모든 사용자는 비밀번호를 재설정하고 API 키를 교체해야 했으며, Reactor·KYT·Address Screening은 11월 7일, Data Solutions는 11월 10일 복구됐다. Chainalysis는 조사 데이터 접근이나 귀속 데이터 조작의 증거는 여전히 없으며 바이낸스 탈취 사건과는 무관하다고 밝혔다. '에이전트형 기법'이나 공격자, 침입 경로에 대한 기술적 설명이 없어 AI 관여는 `unverified`로 기록한다.

summary_de: |
  **Das Blockchain-Analyseunternehmen Chainalysis, dessen Werkzeuge Strafverfolgungsbehörden, Börsen und Finanzinstitute nutzen, gab am 30. Oktober 2026 bekannt: „Diesen Monat hat Chainalysis einen externen Akteur entdeckt, der offensive agentische Techniken einsetzte, um sich unbefugten Zugang zu Systemen und internen Werkzeugen von Chainalysis zu verschaffen.“** Laut der ersten Mitteilung waren nur nicht sensible Daten wie Nutzer-IDs, vollständige Namen, E-Mail-Adressen und Rollenbezeichnungen in Organisationen betroffen, ohne Hinweis auf Zugriffe auf Ermittlungsinhalte, Klartext-Passwörter, MFA-Geheimnisse oder Sitzungstoken. Danach verschlechterte sich das Bild: Am 2. November nahm das Unternehmen Reactor und Data Solutions vom Netz; am 4. November teilte es mit, ein „On-Path-Angriff“ habe einen Teil der Kundenpasswörter offengelegt, man habe am Montag, dem 2. November, festgestellt, dass „Namen, Benutzernamen, Passwort-Hashes und aktive Tokens aller Chainalysis-Nutzer“ offenlagen, und nach weiteren auffälligen Aktivitäten auch KYT, die Adressprüfung und die Anmeldeseite abgeschaltet. Alle Nutzer mussten Passwörter zurücksetzen und API-Schlüssel erneuern; Reactor, KYT und Address Screening liefen ab 7. November wieder, Data Solutions ab 10. November. Chainalysis sieht nach eigenen Angaben weiterhin keine Hinweise auf Zugriffe auf Ermittlungsdaten oder Manipulation von Zuordnungsdaten und erklärt, der Vorfall habe nichts mit dem Diebstahl bei Binance zu tun. Zu den „agentischen Techniken“, zum Angreifer und zum Einfallstor gibt es keine technischen Angaben; die KI-Beteiligung wird daher als `unverified` geführt.

summary_fr: |
  **La société d'analyse blockchain Chainalysis, dont les outils servent aux forces de l'ordre, aux plateformes d'échange et aux institutions financières, a annoncé le 30 octobre 2026 que « ce mois-ci, Chainalysis a détecté un acteur externe recourant à des techniques agentiques offensives pour accéder sans autorisation aux systèmes et outils internes de Chainalysis ».** Sa première notice indiquait que seules des données non sensibles, comme les identifiants utilisateur, noms complets, adresses e-mail et libellés de rôle dans l'organisation, avaient été consultées, sans signe d'accès aux contenus d'enquête, aux mots de passe en clair, aux secrets MFA ni aux jetons de session. La situation s'est ensuite aggravée : le 2 novembre, Reactor et Data Solutions ont été mis hors ligne ; le 4 novembre, l'entreprise a indiqué qu'une « attaque on-path » avait exposé une partie des mots de passe clients, qu'elle avait découvert le lundi 2 novembre que « les noms, noms d'utilisateur, hachages de mots de passe et jetons actifs de tous les utilisateurs de Chainalysis » avaient été exposés et, après une nouvelle activité anormale, a aussi coupé KYT, le filtrage d'adresses et la page de connexion. Tous les utilisateurs ont dû réinitialiser leur mot de passe et renouveler leurs clés API ; Reactor, KYT et Address Screening sont revenus le 7 novembre et Data Solutions le 10 novembre. Chainalysis dit n'avoir toujours aucune preuve d'un accès aux données d'enquête ni d'une manipulation des données d'attribution, et affirme que l'incident n'a pas de lien avec le vol subi par Binance. Elle n'a donné aucun détail technique sur les « techniques agentiques », l'attaquant ou le point d'entrée ; l'implication de l'IA est donc notée `unverified`.

summary_es: |
  **La empresa de análisis de blockchain Chainalysis, cuyas herramientas usan fuerzas del orden, exchanges e instituciones financieras, comunicó el 30 de octubre de 2026 que «este mes, Chainalysis detectó a un actor externo que usaba técnicas agénticas ofensivas para obtener acceso no autorizado a los sistemas y herramientas internas de Chainalysis».** Su primer aviso decía que solo se habían consultado datos no sensibles, como identificadores de usuario, nombres completos, direcciones de correo y etiquetas de rol en la organización, sin indicios de acceso a contenido de investigaciones, contraseñas en texto claro, secretos MFA ni tokens de sesión. Después el panorama empeoró: el 2 de noviembre desconectó Reactor y Data Solutions; el 4 de noviembre informó de que un «ataque on-path» había expuesto parte de las contraseñas de clientes, de que el lunes 2 de noviembre había descubierto que «los nombres, nombres de usuario, hashes de contraseñas y tokens activos de todos los usuarios de Chainalysis» estaban expuestos y, tras nueva actividad anómala, desconectó también KYT, el cribado de direcciones y la página de acceso. Todos los usuarios tuvieron que restablecer contraseñas y rotar claves API; Reactor, KYT y Address Screening volvieron el 7 de noviembre y Data Solutions el 10 de noviembre. Chainalysis dice que sigue sin pruebas de acceso a datos de investigaciones ni de manipulación de datos de atribución, y que el incidente no está relacionado con el robo a Binance. No ha dado ningún detalle técnico sobre las «técnicas agénticas», el atacante o el punto de entrada, por lo que la implicación de la IA se registra como `unverified`.

sources:
  - url: https://www.chainalysis.com/blog/security-incident-october-30/
    label: "Chainalysis: Updated Nov 10: Chainalysis Security Incident Information (2026-10-30, updates to 2026-11-10)"
  - url: https://www.bleepingcomputer.com/news/security/chainalysis-discloses-data-breach-from-offensive-agentic-techniques/
    label: BleepingComputer (2026-10-31)
  - url: https://www.theregister.com/cyber-crime/2026/11/05/october-crypto-tracker-hack-access-cracked-law-enforcement-tokens-packed/5307852
    label: The Register (2026-11-05)
  - url: https://www.bleepingcomputer.com/news/security/chainalysis-says-breach-exposed-credentials-for-all-customers/
    label: BleepingComputer (2026-11-06)
  - url: https://thehackernews.com/2026/11/chainalysis-breach-exposes-all-users.html
    label: The Hacker News (2026-11-06)
  - url: https://www.ipa.go.jp/digital/ai/security/rcu1hd0000007gji-att/2026-6_1211.pdf
    label: "IPA: AI Security Bulletin, December 2026 issue, item 3.1 (2026-12-11)"
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.43"
---

# Chainalysis says an attacker using "offensive agentic techniques" broke into its systems and internal tools, later exposing password hashes and live tokens for all users

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square)

> [!WARNING]
> **AI involvement is not confirmed.** Chainalysis's only statement on AI is that it "detected an external actor using offensive agentic techniques", alongside a general remark about "an industry-wide rise in AI-driven cyberattacks". It has not said what the agentic techniques were, which vulnerabilities were exploited, which internal tools were reached or how long the attacker had access, and it names no tool, framework or actor. BleepingComputer notes it is unclear whether an existing agentic framework such as ARTEX or custom-built agents were used; The Register says Chainalysis "implied that the culprits used an AI agent". Hence `ai_involvement: unverified`.

## Summary

**Blockchain-analytics firm Chainalysis, whose tools are used by law-enforcement agencies, exchanges and financial institutions, disclosed on 30 October 2026 that "this month, Chainalysis detected an external actor using offensive agentic techniques to gain unauthorized access to Chainalysis systems and internal tools".** Its first notice said only non-sensitive data such as user IDs, full names, email addresses and organization role labels had been accessed, with no sign of access to investigation content, clear-text passwords, MFA secrets or session tokens. The picture then worsened: on 2 November it took Reactor and Data Solutions offline; on 4 November it said an "on-path attack" had exposed a subset of customer passwords, that it had found on Monday 2 November that "names, usernames, password hashes and live tokens for all Chainalysis users were exposed", and, after further abnormal activity, it took KYT, address screening and the login page offline as well. All users had to reset passwords and rotate API keys; Reactor, KYT and Address Screening came back on 7 November and Data Solutions on 10 November. Chainalysis says it still has no evidence that investigations data was accessed or attribution data manipulated, and that the incident is unrelated to the Binance theft. It has given no technical detail on the "agentic techniques", the attacker or the entry point, so AI involvement is recorded as `unverified`.

## Attack chain

```mermaid
flowchart LR
    A["External actor using what Chainalysis calls<br/>'offensive agentic techniques'<br/>(no tool, entry point or actor disclosed)"]:::entry
    B["Unauthorized access to Chainalysis systems<br/>and internal tools; user IDs, names, emails,<br/>role labels accessed (30 Oct notice)"]:::step
    C["'On-path attack' exposes a subset of passwords;<br/>names, usernames, password hashes and live<br/>tokens for all users found exposed (2 Nov)"]:::step
    D["Reactor, Data Solutions, KYT, address screening<br/>and login offline; all users reset passwords and<br/>rotate API keys; restored 7-10 Nov"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**The first disclosure (30 October).** Chainalysis's incident page opens with a Friday 30 October update saying it "was recently the target of a cybersecurity incident, similar to many other tech platforms in recent weeks", that it had found "no evidence of unauthorized access to investigation content, authentication credentials, or session tokens", and that the incident "is not related to the recent crypto theft at Binance". The customer email published with it says: "This month, Chainalysis detected an external actor using offensive agentic techniques to gain unauthorized access to Chainalysis systems and internal tools. Our teams have been working around the clock to investigate unauthorized activity, patch vulnerabilities, and harden our systems." It lists the data accessed as "user IDs, full names, email addresses, and organization role labels", and says Chainalysis engaged third-party experts and is "using sophisticated large language models to support a broader review of our platform's security". BleepingComputer, which dates publication to about 5:14 PM ET that Friday, says a spokesperson confirmed the incident and that Chainalysis shared no technical details.

**The escalation (2 to 4 November).** On Monday 2 November Chainalysis said it was responding to "ongoing cyber threats" and had proactively taken Reactor and Data Solutions offline, while keeping its compliance transaction-monitoring products running. On 4 November at 9:50 AM EST it published an email to customers saying that, in an "ongoing multifront cyberattack", an "on-path attack" had "exposed a subset of customer passwords, including yours"; it said the vector was contained and locked those accounts. At 10:30 AM, citing abnormal activity, it took KYT (user interface and API), other address-screening products and the login page offline, with Reactor, Data Solutions and Chain (Beta) still down. At 11:00 PM it said: "On Monday, we discovered certain customer information including names, usernames, password hashes and live tokens for all Chainalysis users were exposed to a malicious actor", and that it was notifying customers whose KYT accounts appeared to have been accessed without authorization. The Register notes that Chainalysis did not say which hashing algorithm protected the passwords.

**Restoration (6 to 10 November).** Access was restored in phases behind IP allowlists, and every user had to reset passwords and rotate API keys before registering transactions. Reactor, KYT (UI and API) and Address Screening were back online on Saturday 7 November; Data Solutions on Tuesday 10 November. Throughout, Chainalysis says it has "no evidence that any investigations data has been accessed or Chainalysis attribution data has been manipulated".

**Differences between accounts.** The Register writes that Chainalysis "detected the intrusion on October 30"; Chainalysis itself says it detected the actor "this month" and gives 30 October as the disclosure date. BleepingComputer's 6 November article says usernames and password hashes for all customers were exposed "in an 'on-path attack'"; Chainalysis's own text ties the on-path attack to "a subset of customer passwords" and does not say how the all-users data was exposed. The Hacker News places the disclosure alongside other AI-linked intrusions of that period but does not link Chainalysis to any of them.

**What is not known.** What the "offensive agentic techniques" were and what evidence supports the label; the entry point and which internal tools were reached; when the intrusion began; the hashing used; how the all-users data was exposed; who the attacker is.

**How it is graded.** `incident`: the victim confirms unauthorized access, exposure of credentials and live tokens for all users, and multi-day outages of its core products. `WEAPON` because the victim attributes the intrusion to an actor using agentic techniques; `CRED` for the exposed password hashes, live tokens and passwords, and the forced reset and key rotation. `real_harm: true`. `high`: credential exposure across the whole user base of a firm whose customers include law-enforcement agencies, with no evidence of access to investigations data. Confidence `A`: Chainalysis's own incident page, reported by BleepingComputer, The Register, The Hacker News and IPA. `ai_involvement: unverified`, see the warning above.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | Chainalysis: Updated Nov 10: Chainalysis Security Incident Information (2026-10-30, updates to 2026-11-10) | <https://www.chainalysis.com/blog/security-incident-october-30/> |
| 2 | BleepingComputer (2026-10-31) | <https://www.bleepingcomputer.com/news/security/chainalysis-discloses-data-breach-from-offensive-agentic-techniques/> |
| 3 | The Register (2026-11-05) | <https://www.theregister.com/cyber-crime/2026/11/05/october-crypto-tracker-hack-access-cracked-law-enforcement-tokens-packed/5307852> |
| 4 | BleepingComputer (2026-11-06) | <https://www.bleepingcomputer.com/news/security/chainalysis-says-breach-exposed-credentials-for-all-customers/> |
| 5 | The Hacker News (2026-11-06) | <https://thehackernews.com/2026/11/chainalysis-breach-exposes-all-users.html> |
| 6 | IPA: AI Security Bulletin, December 2026 issue, item 3.1 (2026-12-11) | <https://www.ipa.go.jp/digital/ai/security/rcu1hd0000007gji-att/2026-6_1211.pdf> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-10-30` (raw: first disclosure, published about 5:14 PM ET per BleepingComputer; Chainalysis says it detected the actor 'this month', with no exact date. Updates: 2026-11-02 (Reactor and Data Solutions offline), 2026-11-04 (on-path attack exposed a subset of passwords; all users' names, usernames, password hashes and live tokens found exposed on Monday 2026-11-02; KYT and login page offline), 2026-11-06 (phased KYT restore), 2026-11-07 (Reactor, KYT and Address Screening back), 2026-11-10 (Data Solutions back), precision `day`) |
| Kind | Real incident `incident` |
| Type | [`WEAPON`](../../taxonomy/types.md#weapon) [`CRED`](../../taxonomy/types.md#cred) |
| Severity | **High** `high` |
| Confidence | **A** — Chainalysis's own incident page and customer emails; BleepingComputer, The Register, The Hacker News and IPA report from them |
| Real harm | Yes — names, usernames, password hashes and live tokens for all users exposed, a subset of passwords exposed, core products offline for up to eight days; no evidence of access to investigations data, per Chainalysis |
| AI involvement | Unverified `unverified` — Chainalysis says the actor used "offensive agentic techniques" but gives no tool, method or evidence |
| Region | [United States](../../regions/us.md) · [Global](../../regions/global.md) |
| Archive ID | `2026-10-30-chainalysis-offensive-agentic-techniques-breach` |

<sub>**Why this classification:** A victim-confirmed intrusion that the victim attributes to an actor using agentic techniques (`WEAPON`), with credentials and live tokens of all users exposed (`CRED`), hence `incident` and `real_harm: true`. `high`: credential exposure across the whole user base of a law-enforcement supplier and days of product outages, without evidence of investigations-data access. `ai_involvement: unverified` because the "agentic" label comes without a named tool or evidence. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Offensive AI capability evolution](../../topics/offensive-ai.md)

**Related records:**

- `2026-10-30` ["Black October": a coordinated wave breached at least nine AI developer platforms to harvest AI-access credentials](2026-10-30-black-october-ai-developer-platform-breaches.md)<br>  <sub>The wave of platform breaches in the same weeks that Chainalysis likens its incident to</sub>
- `2026-11-06` [WorkOS traces a customer-data breach to a security researcher's escaped ARTEX AI agent](../2026-11/2026-11-06-workos-escaped-artex-agent-breach.md)<br>  <sub>Another company breach of the period attributed to an AI agent, with far more detail published</sub>
- `2026-10-29` [Binance says North Korea's TraderTraitor used an internal AI tool to take over two wallet engineers' computers on the way to a $6.34 billion theft](2026-10-29-binance-tradertraitor-internal-ai-tool-heist.md)<br>  <sub>The crypto theft of the day before, which Chainalysis says is unrelated</sub>
- `2026-12-07` [Fortra says an "AI-driven cybersecurity event" led it to take Cobalt Strike, Brand Protection and email-security services offline and to revoke every Cobalt Strike license key](../2026-12/2026-12-07-fortra-cobalt-strike-ai-driven-event.md)<br>  <sub>The same pattern: a victim's AI attribution with no technical detail</sub>

---

[← 2026-10 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-10/2026-10-30-chainalysis-offensive-agentic-techniques-breach.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
