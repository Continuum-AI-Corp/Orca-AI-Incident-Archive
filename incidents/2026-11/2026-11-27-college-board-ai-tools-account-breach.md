---
id: 2026-11-27-college-board-ai-tools-account-breach
title: "College Board says attackers using \"sophisticated AI tools\" reached its account-creation and CSS Profile systems, exposing basic account data"
title_zh: "College Board 称攻击者借“先进 AI 工具”侵入其账户创建与 CSS Profile 系统，部分用户基本账户信息外泄"
title_ja: "College Board、「高度なAIツール」を使った攻撃者がアカウント作成とCSS Profileのシステムに侵入し、基本的なアカウント情報が流出したと発表"
title_ko: "College Board \"정교한 AI 도구 쓴 공격자가 계정 생성·CSS Profile 시스템에 침입\"… 기본 계정 정보 노출"
title_de: "College Board: Angreifer mit „ausgefeilten KI-Werkzeugen“ drangen in Kontoerstellung und CSS Profile ein und legten Basis-Kontodaten offen"
title_fr: "Le College Board indique que des attaquants munis d'« outils d'IA sophistiqués » ont atteint ses systèmes de création de comptes et CSS Profile, exposant des données de compte de base"
title_es: "College Board afirma que atacantes con \"herramientas de IA sofisticadas\" accedieron a sus sistemas de creación de cuentas y CSS Profile y expusieron datos básicos de cuentas"
date: 2026-11-27
date_raw: "2026-11-27 (College Board security-update page first published; detection date not stated; page last updated 2026-12-02)"
date_precision: day

kind: incident
type: [WEAPON, CRED]
severity: high
confidence: A
real_harm: true
ai_involvement: unverified

region: [US]

summary: |
  **On 27 November 2026 College Board, the US non-profit that runs the SAT and Advanced Placement exams, disclosed unauthorized activity affecting certain user accounts and products, saying its "preliminary assessment is that this activity involved sophisticated AI tools that have recently been leveraged to gain access to the systems of other major institutions worldwide".** The activity involved access to the systems students and professionals use to create new College Board accounts and to submit CSS Profile applications for financial aid; it let the actors see basic account information for a subset of users and, in some cases, initiate password resets. College Board disabled the affected accounts, notified federal law enforcement, suspended new account creation, took CSS Profile temporarily offline, signed out active sessions, forced password resets and added a one-time verification code at every sign-in. It says it has no evidence of improper access to its repository of test scores and content. The Record reports a spokesperson told NPR the incident "has the markings of being facilitated by ARTEX", and CyberScoop reports a spokesperson told ABC News that ARTEX or another AI tool may have been involved; College Board's own page names no tool, and CyberScoop notes the FBI has not publicly confirmed a link. Because the AI attribution is a preliminary assessment without published evidence, AI involvement is recorded as `unverified`.

summary_zh: |
  **2026 年 11 月 27 日，主办 SAT 和 AP 考试的美国非营利机构 College Board 披露，部分用户账户和产品受到未经授权活动的影响，并称其“初步评估认为，此次活动涉及近期已被用于入侵全球其他大型机构系统的先进 AI 工具”。** 这些活动涉及学生和专业人士用来创建 College Board 新账户、提交 CSS Profile 助学金申请的系统；攻击者因此能看到部分用户的基本账户信息，并在某些情况下发起密码重置。College Board 停用了受影响的账户，通报了联邦执法部门，暂停新建账户，临时下线 CSS Profile，登出所有活跃会话，强制重置密码，并在每次登录时增加一次性验证码。它表示没有证据显示其考试成绩和试题库遭到不当访问。The Record 报道，一名发言人对 NPR 表示此事“带有由 ARTEX 促成的特征”；CyberScoop 报道，一名发言人对 ABC News 表示可能涉及 ARTEX 或其他 AI 工具。College Board 自己的页面没有点名任何工具，CyberScoop 也指出 FBI 没有公开确认二者有关。由于 AI 归因只是初步评估，没有公布证据，AI 参与记为 `unverified`。

summary_ja: |
  **2026年11月27日、SATとAP試験を運営する米国の非営利団体College Boardは、一部のユーザーアカウントと製品に影響する不正な活動を公表し、「予備的な評価では、この活動には、最近世界の他の主要機関のシステムへのアクセスに利用された高度なAIツールが関わっていた」と述べた。** 活動は、学生や専門家がCollege Boardの新規アカウント作成や奨学金申請CSS Profileの提出に使うシステムへのアクセスに及び、攻撃者は一部ユーザーの基本的なアカウント情報を閲覧し、場合によってはパスワードのリセットを開始できた。College Boardは影響を受けたアカウントを無効化し、連邦捜査当局に通報し、新規アカウント作成を停止し、CSS Profileを一時停止し、有効なセッションをサインアウトさせ、パスワードの再設定を求め、毎回のサインインにワンタイム認証コードを追加した。試験の成績や問題のリポジトリへの不正アクセスの証拠はないという。The Recordによると広報担当者はNPRに対し、この事案は「ARTEXによって助長された特徴がある」と述べ、CyberScoopによると広報担当者はABC Newsに対し、ARTEXか別のAIツールが関与した可能性があると述べた。College Board自身のページはツール名を挙げておらず、CyberScoopはFBIが関連を公に確認していないと指摘している。AIへの帰属は証拠が公表されていない予備的評価であるため、AIの関与は`unverified`とする。

summary_ko: |
  **2026년 11월 27일 SAT와 AP 시험을 운영하는 미국 비영리 기관 College Board는 일부 사용자 계정과 제품에 영향을 준 무단 활동을 공개하며 "예비 평가로는 이번 활동에 최근 세계 다른 주요 기관의 시스템에 접근하는 데 쓰인 정교한 AI 도구가 관여했다"고 밝혔다.** 활동은 학생과 전문가가 College Board 신규 계정을 만들고 학자금 지원 신청서 CSS Profile을 제출하는 시스템에 대한 접근을 포함했고, 공격자는 일부 사용자의 기본 계정 정보를 볼 수 있었으며 경우에 따라 비밀번호 재설정을 시작할 수 있었다. College Board는 영향받은 계정을 비활성화하고 연방 수사 당국에 알렸으며, 신규 계정 생성을 중단하고 CSS Profile을 일시 중단했고, 활성 세션을 로그아웃시키고 비밀번호 재설정을 요구했으며 모든 로그인에 일회용 인증 코드를 추가했다. 시험 성적과 문제 저장소에 대한 부적절한 접근의 증거는 없다고 한다. The Record에 따르면 대변인은 NPR에 이 사건이 "ARTEX로 촉진된 흔적이 있다"고 말했고, CyberScoop에 따르면 대변인은 ABC News에 ARTEX나 다른 AI 도구가 관여했을 수 있다고 말했다. College Board 자체 페이지는 어떤 도구도 거명하지 않으며, CyberScoop은 FBI가 연관성을 공개적으로 확인하지 않았다고 짚었다. AI 귀속은 증거가 공개되지 않은 예비 평가이므로 AI 관여는 `unverified`로 기록한다.

summary_de: |
  **Am 27. November 2026 machte College Board, die US-Non-Profit-Organisation hinter den SAT- und Advanced-Placement-Prüfungen, unbefugte Aktivitäten bekannt, die bestimmte Nutzerkonten und Produkte betrafen, und erklärte, ihre „vorläufige Einschätzung ist, dass diese Aktivität ausgefeilte KI-Werkzeuge umfasste, die kürzlich genutzt wurden, um sich Zugang zu den Systemen anderer großer Institutionen weltweit zu verschaffen“.** Betroffen waren die Systeme, mit denen Schüler und Fachleute neue College-Board-Konten anlegen und CSS-Profile-Anträge auf Studienfinanzierung einreichen; die Täter konnten dadurch Basis-Kontoinformationen eines Teils der Nutzer einsehen und in einigen Fällen Passwortrücksetzungen auslösen. College Board deaktivierte die betroffenen Konten, informierte Bundesbehörden, setzte die Neuanlage von Konten aus, nahm CSS Profile vorübergehend vom Netz, meldete aktive Sitzungen ab, erzwang neue Passwörter und führte bei jeder Anmeldung einen Einmal-Bestätigungscode ein. Es gebe keine Belege für einen unzulässigen Zugriff auf das Archiv der Testergebnisse und Prüfungsinhalte. Laut The Record sagte ein Sprecher dem Sender NPR, der Vorfall „trägt die Merkmale einer Unterstützung durch ARTEX“; laut CyberScoop sagte ein Sprecher ABC News, ARTEX oder ein anderes KI-Werkzeug könnte beteiligt gewesen sein. Die eigene Seite von College Board nennt kein Werkzeug, und CyberScoop weist darauf hin, dass das FBI keinen Zusammenhang öffentlich bestätigt hat. Da die KI-Zuschreibung eine vorläufige Einschätzung ohne veröffentlichte Belege ist, ist die KI-Beteiligung als `unverified` erfasst.

summary_fr: |
  **Le 27 novembre 2026, le College Board, l'organisme américain à but non lucratif qui gère le SAT et les examens Advanced Placement, a révélé une activité non autorisée touchant certains comptes d'utilisateurs et produits, en précisant que son « évaluation préliminaire est que cette activité a impliqué des outils d'IA sophistiqués récemment utilisés pour accéder aux systèmes d'autres grandes institutions dans le monde ».** L'activité a porté sur les systèmes servant aux élèves et aux professionnels à créer de nouveaux comptes College Board et à soumettre des demandes d'aide financière CSS Profile ; elle a permis aux auteurs de voir des informations de compte de base pour une partie des utilisateurs et, dans certains cas, de lancer des réinitialisations de mot de passe. Le College Board a désactivé les comptes touchés, prévenu les autorités fédérales, suspendu la création de comptes, mis CSS Profile temporairement hors ligne, déconnecté les sessions actives, imposé la réinitialisation des mots de passe et ajouté un code de vérification à usage unique à chaque connexion. Il dit n'avoir aucune preuve d'un accès indu à son référentiel de scores et de contenus d'examen. The Record rapporte qu'un porte-parole a déclaré à NPR que l'incident « porte les marques d'une attaque facilitée par ARTEX », et CyberScoop qu'un porte-parole a dit à ABC News qu'ARTEX ou un autre outil d'IA pourrait être en cause ; la page du College Board ne nomme aucun outil, et CyberScoop note que le FBI n'a pas confirmé publiquement de lien. L'attribution à l'IA étant une évaluation préliminaire sans preuve publiée, l'implication de l'IA est notée `unverified`.

summary_es: |
  **El 27 de noviembre de 2026, College Board, la organización estadounidense sin ánimo de lucro que gestiona el SAT y los exámenes Advanced Placement, reveló actividad no autorizada que afectó a algunas cuentas de usuario y productos, y dijo que su "evaluación preliminar es que esta actividad implicó herramientas de IA sofisticadas que recientemente se han usado para acceder a los sistemas de otras grandes instituciones de todo el mundo".** La actividad afectó a los sistemas que estudiantes y profesionales usan para crear nuevas cuentas de College Board y presentar solicitudes de ayuda financiera CSS Profile; permitió a los autores ver información básica de cuenta de una parte de los usuarios y, en algunos casos, iniciar restablecimientos de contraseña. College Board desactivó las cuentas afectadas, avisó a las autoridades federales, suspendió la creación de cuentas, desconectó temporalmente CSS Profile, cerró las sesiones activas, obligó a restablecer contraseñas y añadió un código de verificación de un solo uso en cada inicio de sesión. Afirma no tener pruebas de acceso indebido a su repositorio de puntuaciones y contenidos de examen. The Record informa de que un portavoz dijo a NPR que el incidente "tiene las señas de haber sido facilitado por ARTEX", y CyberScoop, de que un portavoz dijo a ABC News que pudo intervenir ARTEX u otra herramienta de IA; la página de College Board no nombra ninguna herramienta y CyberScoop señala que el FBI no ha confirmado públicamente un vínculo. Como la atribución a la IA es una evaluación preliminar sin pruebas publicadas, la implicación de la IA se registra como `unverified`.

sources:
  - url: https://newsroom.collegeboard.org/securityupdate
    label: "College Board: Security Incident: Latest Updates (2026-11-27, last updated 2026-12-02)"
  - url: https://therecord.media/cyberattack-college-board-ai
    label: The Record (2026-11-30, spokesperson's ARTEX remark to NPR)
  - url: https://cyberscoop.com/college-board-data-breach-ai-tool-artex/
    label: CyberScoop (2026-11-30)
  - url: https://www.securityweek.com/sat-administrator-college-board-breached-in-ai-assisted-attack/
    label: SecurityWeek (2026-11-30)
  - url: https://www.infosecurity-magazine.com/news/ai-attack-college-board-financial/
    label: Infosecurity Magazine (2026-11-30)
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.40"
---

# College Board says attackers using "sophisticated AI tools" reached its account-creation and CSS Profile systems, exposing basic account data

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square)

> [!WARNING]
> **AI involvement is not confirmed.** College Board's own statement is a "preliminary assessment" that the activity "involved sophisticated AI tools"; it names no tool and publishes no evidence. The ARTEX link comes only from spokesperson remarks reported second-hand (to NPR, per The Record; to ABC News, per CyberScoop), and CyberScoop notes the FBI has not publicly confirmed it. Hence `ai_involvement: unverified`.

## Summary

**On 27 November 2026 College Board, the US non-profit that runs the SAT and Advanced Placement exams, disclosed unauthorized activity affecting certain user accounts and products, saying its "preliminary assessment is that this activity involved sophisticated AI tools that have recently been leveraged to gain access to the systems of other major institutions worldwide".** The activity involved access to the systems students and professionals use to create new College Board accounts and to submit CSS Profile applications for financial aid; it let the actors see basic account information for a subset of users and, in some cases, initiate password resets. College Board disabled the affected accounts, notified federal law enforcement, suspended new account creation, took CSS Profile temporarily offline, signed out active sessions, forced password resets and added a one-time verification code at every sign-in. It says it has no evidence of improper access to its repository of test scores and content. The Record reports a spokesperson told NPR the incident "has the markings of being facilitated by ARTEX", and CyberScoop reports a spokesperson told ABC News that ARTEX or another AI tool may have been involved; College Board's own page names no tool, and CyberScoop notes the FBI has not publicly confirmed a link. Because the AI attribution is a preliminary assessment without published evidence, AI involvement is recorded as `unverified`.

## Attack chain

```mermaid
flowchart LR
    A["Actors College Board says used<br/>'sophisticated AI tools'"]:::entry
    B["Access to account-creation and<br/>CSS Profile submission systems"]:::step
    C["Basic account data of a subset of users seen;<br/>password resets initiated on some accounts"]:::step
    D["Accounts disabled; new accounts and CSS Profile<br/>suspended; forced resets and one-time codes;<br/>no evidence test scores or content accessed"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**What College Board said.** Its "Security Incident: Latest Updates" page, dated 27 November 2026 and last updated 2 December, says College Board identified unauthorized activity affecting certain user accounts and products. "Our preliminary assessment is that this activity involved sophisticated AI tools that have recently been leveraged to gain access to the systems of other major institutions worldwide." The activity involved access to the systems used to create new College Board accounts and to submit CSS Profile applications for financial aid. "This access allowed the actors to access basic account information for a subset of users and to initiate password resets in some cases." College Board notified federal law enforcement and says: "To date, we have no evidence of improper access to our repository of test scores and content."

**Response.** College Board disabled accounts where it detected the unauthorized activity and is contacting those users by email. New accounts cannot be created and CSS Profile is temporarily unavailable; existing users can sign in with reduced functionality. It signed out active sessions, requires a password reset before sign-in, and now requires a one-time verification code sent by email or text at every sign-in. It is asking institutions that use CSS Profile to give applicants flexibility on financial-aid deadlines. The page says the 5 December SAT administration is going ahead.

**The ARTEX remarks.** The Record says College Board did not respond to its questions about the nature of the attack, and that a spokesperson told NPR the incident "has the markings of being facilitated by ARTEX". CyberScoop says a spokesperson told ABC News the incident may have involved ARTEX or another AI tool that carries out tasks on its own, and that the FBI has not publicly confirmed a link between the tool and the incident. Infosecurity Magazine notes that no further detail was given on the type of AI tool or the threat actors. No timeline of the intrusion, entry point or count of affected users has been published.

**How it is graded.** `incident`: the organization itself confirms unauthorized access to its production systems and user accounts. `WEAPON`: College Board attributes the activity to attackers using AI tools. `CRED`: the intrusion reached account systems, exposed basic account data and was used to trigger password resets, forcing a platform-wide reset and new sign-in verification. `real_harm: true`: basic account data was exposed and account creation and the CSS Profile financial-aid service were taken offline during application season. `high`, not `critical`: one organization, basic account data only, and no evidence of access to test scores or content. Confidence `A` for College Board's own statement, corroborated by The Record, CyberScoop, SecurityWeek and Infosecurity Magazine. `ai_involvement: unverified`, see the warning above.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | College Board: Security Incident: Latest Updates (2026-11-27, last updated 2026-12-02) | <https://newsroom.collegeboard.org/securityupdate> |
| 2 | The Record (2026-11-30, spokesperson's ARTEX remark to NPR) | <https://therecord.media/cyberattack-college-board-ai> |
| 3 | CyberScoop (2026-11-30) | <https://cyberscoop.com/college-board-data-breach-ai-tool-artex/> |
| 4 | SecurityWeek (2026-11-30) | <https://www.securityweek.com/sat-administrator-college-board-breached-in-ai-assisted-attack/> |
| 5 | Infosecurity Magazine (2026-11-30) | <https://www.infosecurity-magazine.com/news/ai-attack-college-board-financial/> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-11-27` (raw: security-update page first published 2026-11-27; detection date not stated; last updated 2026-12-02, precision `day`) |
| Kind | Real incident `incident` |
| Type | [`WEAPON`](../../taxonomy/types.md#weapon) [`CRED`](../../taxonomy/types.md#cred) |
| Severity | **High** `high` |
| Confidence | **A** — College Board's own incident page; The Record, CyberScoop, SecurityWeek and Infosecurity Magazine report from it and from spokesperson remarks |
| Real harm | Yes — basic account data of a subset of users exposed, password resets initiated on some accounts, account creation and CSS Profile taken offline |
| AI involvement | Unverified `unverified` — a "preliminary assessment" by College Board; the ARTEX link appears only in spokesperson remarks reported by media |
| Region | [United States](../../regions/us.md) |
| Archive ID | `2026-11-27-college-board-ai-tools-account-breach` |

<sub>**Why this classification:** A first-party-confirmed intrusion into account and financial-aid systems that the organization attributes to AI tools (`WEAPON` + `CRED`), hence `incident` and `real_harm: true`. `high`, not `critical`: a single organization, basic account data, and no evidence of access to test scores or content. `ai_involvement: unverified` because the AI attribution is preliminary and the named tool appears only in second-hand spokesperson remarks. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Offensive AI capability evolution](../../topics/offensive-ai.md)

**Related records:**

- `2026-11-05` ["Hacking on Autopilot": Check Point reconstructs ARTEX cybercrime campaigns from recovered operator consoles](2026-11-05-artex-hacking-on-autopilot-cybercrime.md)<br>  <sub>Research on the framework a College Board spokesperson pointed to</sub>
- `2026-11-06` [WorkOS traces a customer-data breach to a security researcher's escaped ARTEX AI agent](2026-11-06-workos-escaped-artex-agent-breach.md)<br>  <sub>Another US organization's breach tied to ARTEX, there with first-party evidence</sub>
- `2026-11-26` [UK's Department for Work and Pensions takes services offline after a cyberattack the Prime Minister says was enabled by AI tools](2026-11-26-uk-dwp-cyberattack-ai-enabled.md)<br>  <sub>An attack attributed to AI tools disclosed the same week</sub>

---

[← 2026-11 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-11/2026-11-27-college-board-ai-tools-account-breach.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
