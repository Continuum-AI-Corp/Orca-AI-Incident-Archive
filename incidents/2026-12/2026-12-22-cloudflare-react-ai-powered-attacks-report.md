---
id: 2026-12-22-cloudflare-react-ai-powered-attacks-report
title: "Cloudflare's report on AI-powered attacks: in one case an intruder went through public preview sites to an unprotected default address and took user sessions; calls to its response unit rose 3,000%, from an undisclosed base"
title_zh: "Cloudflare 关于 AI 驱动攻击的报告：一起案例中，入侵者经公开预览站点找到未受保护的默认地址，取走用户会话；其应急响应部门接到的求助增加 3,000%，但未公布基数"
title_ja: "CloudflareのAI駆動型攻撃レポート：ある事例では侵入者が公開プレビューサイトから無防備なデフォルトアドレスへ進み、ユーザーセッションを取得。対応部門への相談は3,000%増、ただし基準値は非公表"
title_ko: "Cloudflare의 AI 기반 공격 보고서: 한 사례에서 침입자는 공개 프리뷰 사이트를 거쳐 보호되지 않은 기본 주소로 들어가 사용자 세션을 가져갔다… 대응 조직에 걸려온 요청은 3,000% 늘었지만 기준 수치는 비공개"
title_de: "Cloudflares Bericht über KI-gestützte Angriffe: In einem Fall gelangte ein Eindringling über öffentliche Vorschauseiten zu einer ungeschützten Standardadresse und griff Nutzersitzungen ab; die Anrufe beim Reaktionsteam stiegen um 3.000 %, die Ausgangszahl bleibt ungenannt"
title_fr: "Rapport de Cloudflare sur les attaques dopées à l'IA : dans un cas, un intrus est passé par des sites de prévisualisation publics jusqu'à une adresse par défaut non protégée et a récupéré des sessions utilisateur ; les appels à son unité d'intervention ont bondi de 3 000 %, sans chiffre de départ"
title_es: "Informe de Cloudflare sobre ataques impulsados por IA: en un caso, un intruso pasó por sitios de vista previa públicos hasta una dirección predeterminada sin protección y se llevó sesiones de usuarios; las llamadas a su unidad de respuesta subieron un 3.000 %, sin cifra de partida"

date: 2026-12-22
date_precision: day
date_raw: "2026-12-22 (Cloudflare blog publication date; the dates of the attacks are not given)"

kind: report
type: [WEAPON, EXFIL, CRED]
severity: info
confidence: B
real_harm: null
ai_involvement: unverified

region: [GLOBAL]

summary: |
  **On 22 December 2026 Cloudflare described several attacks seen by its incident-response and threat-intelligence teams, and said calls to its REACT response unit had risen 3,000% since 1 December, without giving a base number.** In the main, anonymised case an attacker failed for 3.5 hours against a company's protected domain, then guessed numbered addresses of public preview sites and found more than 4,200 test reports. It went on to take user sessions from the same application at its unprotected default address: 141 according to the text, 200 according to the log excerpt. Less than five hours later it was back with a valid API token and spent ten hours in the account. In another case 7,156 documents were taken in 24 hours. Cloudflare presents all this as AI-powered and credits an AI agent in the document case, but not in the main one. It names no tool or model and shows no evidence of AI use, so AI involvement is recorded as `unverified`. No victim or attack date is given.

summary_zh: |
  **2026 年 12 月 22 日，Cloudflare 介绍了其应急响应和威胁情报团队观察到的数起攻击，并称其应急响应部门 REACT 接到的求助自 12 月 1 日以来增加了 3,000%，但没有给出基数。** 在主要的匿名案例中，攻击者对一家公司受保护的域名尝试了 3.5 小时未果，随后猜测公开预览站点的编号地址，找到 4,200 多份测试报告。接着，它从同一应用未受保护的默认地址取走了用户会话：正文称 141 个，日志摘录则写 200 个。不到五小时后，它带着有效的 API 令牌返回，在账户内停留了十个小时。在另一起案例中，24 小时内有 7,156 份文档被取走。Cloudflare 把这些都归为 AI 驱动的攻击，并在文档一案中明确提到 AI agent，但在主要案例中没有。它没有点名任何工具或模型，也没有出示使用 AI 的证据，因此 AI 参与记为 `unverified`。受害者和攻击日期均未公布。

summary_ja: |
  **2026年12月22日、Cloudflareは自社のインシデント対応チームと脅威インテリジェンスチームが確認した複数の攻撃を紹介し、対応部門REACTへの相談が12月1日以降3,000%増えたと述べたが、基準となる件数は示さなかった。** 匿名化された主要事例では、攻撃者は企業の保護されたドメインに3.5時間挑んで失敗した後、公開プレビューサイトの連番アドレスを推測し、4,200件を超えるテストレポートを見つけた。続いて、同じアプリケーションの無防備なデフォルトアドレスからユーザーセッションを取得した。その数は本文では141件、ログの抜粋では200件とされている。5時間足らず後には有効なAPIトークンを持って戻り、アカウント内で10時間活動した。別の事例では24時間で7,156件の文書が持ち出された。CloudflareはこれらをすべてAI駆動の攻撃として紹介し、文書の事例ではAIエージェントによるものとしているが、主要事例ではそう述べていない。ツールやモデルの名前は挙げず、AI使用の証拠も示していないため、AIの関与は `unverified` と記録する。被害者名も攻撃の日付も明らかにされていない。

summary_ko: |
  **2026년 12월 22일 Cloudflare는 자사 침해 대응팀과 위협 인텔리전스팀이 확인한 여러 공격을 소개하면서, 대응 조직 REACT에 걸려온 요청이 12월 1일 이후 3,000% 늘었다고 밝혔지만 기준 건수는 제시하지 않았다.** 익명 처리된 주요 사례에서 공격자는 한 기업의 보호된 도메인을 3.5시간 동안 공략하다 실패한 뒤, 공개 프리뷰 사이트의 번호가 매겨진 주소를 추측해 4,200건이 넘는 테스트 보고서를 찾아냈다. 이어 같은 애플리케이션의 보호되지 않은 기본 주소에서 사용자 세션을 가져갔는데, 본문에는 141개, 로그 발췌에는 200개로 적혀 있다. 5시간이 채 지나지 않아 유효한 API 토큰을 들고 돌아와 계정 안에서 10시간을 보냈다. 또 다른 사례에서는 24시간 동안 문서 7,156건이 유출됐다. Cloudflare는 이 모두를 AI 기반 공격으로 소개하고 문서 사례는 AI 에이전트의 소행으로 설명하지만, 주요 사례에 대해서는 그렇게 말하지 않는다. 도구나 모델의 이름을 밝히지 않았고 AI 사용의 증거도 제시하지 않아, AI 관여는 `unverified`로 기록한다. 피해자와 공격 날짜는 공개되지 않았다.

summary_de: |
  **Am 22. Dezember 2026 beschrieb Cloudflare mehrere Angriffe, die seine Teams für Incident Response und Threat Intelligence beobachtet hatten, und erklärte, die Anrufe bei der Reaktionseinheit REACT seien seit dem 1. Dezember um 3.000 % gestiegen, ohne eine Ausgangszahl zu nennen.** Im anonymisierten Hauptfall scheiterte ein Angreifer 3,5 Stunden lang an der geschützten Domain eines Unternehmens, erriet dann die durchnummerierten Adressen öffentlicher Vorschauseiten und fand mehr als 4.200 Testberichte. Anschließend griff er Nutzersitzungen derselben Anwendung über deren ungeschützte Standardadresse ab: laut Text 141, laut Protokollauszug 200. Keine fünf Stunden später kam er mit einem gültigen API-Token zurück und verbrachte zehn Stunden im Konto. In einem anderen Fall wurden binnen 24 Stunden 7.156 Dokumente entwendet. Cloudflare stellt all das als KI-gestützt dar und schreibt den Dokumentenfall einem KI-Agenten zu, den Hauptfall jedoch nicht. Es nennt weder Werkzeug noch Modell und legt keine Belege für KI-Einsatz vor; die KI-Beteiligung wird daher als `unverified` geführt. Opfer und Angriffsdaten werden nicht genannt.

summary_fr: |
  **Le 22 décembre 2026, Cloudflare a décrit plusieurs attaques observées par ses équipes de réponse à incident et de renseignement sur les menaces, et indiqué que les appels à son unité d'intervention REACT avaient augmenté de 3 000 % depuis le 1er décembre, sans donner de chiffre de départ.** Dans le cas principal, anonymisé, un attaquant a échoué pendant 3,5 heures face au domaine protégé d'une entreprise, puis a deviné les adresses numérotées de sites de prévisualisation publics et trouvé plus de 4 200 rapports de test. Il a ensuite récupéré des sessions utilisateur de la même application à son adresse par défaut, non protégée : 141 selon le texte, 200 selon l'extrait de journal. Moins de cinq heures plus tard, il est revenu avec un jeton d'API valide et a passé dix heures dans le compte. Dans un autre cas, 7 156 documents ont été dérobés en 24 heures. Cloudflare présente l'ensemble comme des attaques dopées à l'IA et attribue le cas des documents à un agent IA, mais pas le cas principal. L'entreprise ne nomme aucun outil ni modèle et ne montre aucune preuve d'un recours à l'IA ; l'implication de l'IA est donc classée `unverified`. Ni les victimes ni les dates des attaques ne sont précisées.

summary_es: |
  **El 22 de diciembre de 2026 Cloudflare describió varios ataques observados por sus equipos de respuesta a incidentes y de inteligencia de amenazas, y afirmó que las llamadas a su unidad de respuesta REACT habían aumentado un 3.000 % desde el 1 de diciembre, sin dar una cifra de partida.** En el caso principal, anonimizado, un atacante fracasó durante 3,5 horas ante el dominio protegido de una empresa, después adivinó las direcciones numeradas de sitios de vista previa públicos y encontró más de 4.200 informes de pruebas. A continuación se llevó sesiones de usuarios de la misma aplicación desde su dirección predeterminada, sin protección: 141 según el texto, 200 según el extracto del registro. Menos de cinco horas después volvió con un token de API válido y pasó diez horas dentro de la cuenta. En otro caso se sustrajeron 7.156 documentos en 24 horas. Cloudflare presenta todo ello como ataques impulsados por IA y atribuye el caso de los documentos a un agente de IA, pero no el principal. No nombra ninguna herramienta ni modelo ni muestra pruebas del uso de IA, por lo que la implicación de la IA se registra como `unverified`. No se indican víctimas ni fechas de los ataques.

sources:
  - url: https://blog.cloudflare.com/defending-against-ai-powered-cyber-attacks/
    label: "Cloudflare (Blake Darché, Grant Bourzikas, Tom De Stefano): Lessons from the front lines: Defending against AI-powered cyber attacks (2026-12-22)"
  - url: https://techcrunch.com/2026/12/23/cloudflare-reports-3000-jump-in-cyberattack-response-calls-in-december-as-ai-hacking-takes-off/
    label: "TechCrunch: Cloudflare reports 3,000% jump in cyberattack response calls in December as AI hacking takes off (2026-12-23)"
  - url: https://www.techtimes.com/articles/332973/20261224/ai-agent-attack-breached-guarded-app-through-unprotected-default-url-cloudflare-says.htm
    label: "Tech Times: AI agent attack breached guarded app through unprotected default URL, Cloudflare says (2026-12-24)"
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.47"
---

# Cloudflare's report on AI-powered attacks: in one case an intruder went through public preview sites to an unprotected default address and took user sessions; calls to its response unit rose 3,000%, from an undisclosed base

![severity: info](https://img.shields.io/badge/severity-info-6B7175?style=flat-square) ![confidence: B](https://img.shields.io/badge/confidence-B-2359A8?style=flat-square) ![real harm: n/a](https://img.shields.io/badge/real_harm-n%2Fa-9AA8AD?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: report](https://img.shields.io/badge/kind-report-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square)

> [!WARNING]
> **AI use is asserted by Cloudflare, not shown, and not for the main case.** The post is titled "Lessons from the front lines: Defending against AI-powered cyber attacks" and says "We observed firsthand how an AI agent looped through an entire exploitation sequence, adapted its techniques, and then modified its payloads to achieve its objective." That sentence belongs to a separate section on error messages. Of the main case Cloudflare says only that numbered addresses made guessing "trivial for an automated framework". It names no tool or model and does not explain how it told an agent from a script. Hence `ai_involvement: unverified`.

## Summary

**On 22 December 2026 Cloudflare described several attacks seen by its incident-response and threat-intelligence teams, and said calls to its REACT response unit had risen 3,000% since 1 December, without giving a base number.** In the main, anonymised case an attacker failed for 3.5 hours against a company's protected domain, then guessed numbered addresses of public preview sites and found more than 4,200 test reports. It went on to take user sessions from the same application at its unprotected default address: 141 according to the text, 200 according to the log excerpt. Less than five hours later it was back with a valid API token and spent ten hours in the account. In another case 7,156 documents were taken in 24 hours. Cloudflare presents all this as AI-powered and credits an AI agent in the document case, but not in the main one. It names no tool or model and shows no evidence of AI use, so AI involvement is recorded as `unverified`. No victim or attack date is given.

## Attack chain

```mermaid
flowchart LR
    A["Main case: 3.5 hours of probing<br/>against the protected domain fail"]:::entry
    B["About 3,000 guesses at numbered<br/>preview addresses; 800 answer and<br/>expose 4,200+ test reports"]:::step
    C["The same application answers at its default<br/>address without protection: 141 user<br/>sessions taken (log excerpt: 200)"]:::step
    D["Back with a valid API token of<br/>unexplained origin: ten hours in the<br/>account, access never revoked"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**The main case.** Cloudflare calls it "an actual, anonymized attack based on a recent compromise" and describes four phases:

| Phase | Duration | What Cloudflare reports |
|---|---|---|
| Protected domain | 3.5 hours | SQL injection, secret files, source maps and around 100 debug paths tried; "The perimeter held" |
| Pull-request previews | 6 hours | Public preview sites numbered in order: 3,000 guesses, 800 answered, more than 4,200 compressed test reports (about 200 MB) and internal SDK documentation |
| "The unprotected twin" | 5 hours | The application also answered at its default `workers.dev` address, without the protections of the custom domain; user sessions taken without authentication |
| Inside the account | 10 hours | A valid API token used to try usernames, passwords and tokens; about 10,000 requests rate-limited; access never revoked |

The post does not say how the attacker got the token; Tech Times points this out too. The log excerpt ends with a refused request and the note "attacker finished, wasn't kicked out".

**141 or 200 sessions.** The text says the attacker could "scrape 141 user sessions without authentication". The log excerpt below it reads "200 sessions, 100 MB, no authentication". Cloudflare does not explain the difference, so both figures are given here.

**The other cases.** These are separate from the main case, and the post does not say whether any of them are linked:

- **Documents.** An actor chained a CSRF token from an old endpoint, a half-finished login and an invoice endpoint that returned any document for a guessed number, and downloaded "7,156 distinct sequential documents in 24 hours". Here Cloudflare does refer to "the AI agent", without saying how it knows.
- **A read-only token.** One token was used to take more than 28 GB in roughly 10 hours; a rate limit slowed it down.
- **Error messages.** Three short request sequences illustrate the "AI agent looped" sentence. In one, a blocked Python client returned five seconds later posing as Chrome and got through. In another, requests to a password-update endpoint from 35 rotating Tor addresses were corrected over 22 minutes until the server accepted their structure; the last response shown is a server error, not a changed password.

**The 3,000% figure.** Cloudflare writes that REACT "has seen a 3,000% increase in incident response calls since December 1". It gives no number of calls and no comparison period. TechCrunch asked for more detail and had no immediate answer. Tech Times cites a Business Insider report in which Cloudflare's Blake Darché put the team's load before December at one to two real attacks a day, and notes that attacks are not calls, so the sum still cannot be checked. The figure measures requests for help to one company, not attacks or AI-run attacks.

**Limits of the source.** Cloudflare names no victim, sector or country for these cases and gives no dates. It also says nation-states have used agentic frameworks "to compromise government targets", again without details. The post recommends Cloudflare products, including a web application firewall entering closed beta. The press coverage cited here relies on the post; no second party has confirmed the cases.

**How it is graded.** `report`: several separate, anonymous cases in one vendor post, so there is no single incident to grade. The schema then sets `severity: info` and `real_harm: null`, although Cloudflare describes real compromises. `WEAPON` follows Cloudflare's framing and its explicit attribution of the document case; `EXFIL` is for the sessions, documents and 28 GB; `CRED` is for the two cases with valid tokens. Confidence `B`: a first-hand account, but anonymous, unconfirmed and with one figure that does not match its own log.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | Cloudflare (Blake Darché, Grant Bourzikas, Tom De Stefano): Lessons from the front lines: Defending against AI-powered cyber attacks (2026-12-22) | <https://blog.cloudflare.com/defending-against-ai-powered-cyber-attacks/> |
| 2 | TechCrunch: Cloudflare reports 3,000% jump in cyberattack response calls in December as AI hacking takes off (2026-12-23) | <https://techcrunch.com/2026/12/23/cloudflare-reports-3000-jump-in-cyberattack-response-calls-in-december-as-ai-hacking-takes-off/> |
| 3 | Tech Times: AI agent attack breached guarded app through unprotected default URL, Cloudflare says (2026-12-24) | <https://www.techtimes.com/articles/332973/20261224/ai-agent-attack-breached-guarded-app-through-unprotected-default-url-cloudflare-says.htm> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-12-22` (raw: 2026-12-22 (Cloudflare blog publication date; the dates of the attacks are not given), precision `day`) |
| Kind | Threat report `report` |
| Type | [`WEAPON`](../../taxonomy/types.md#weapon) · [`EXFIL`](../../taxonomy/types.md#exfil) · [`CRED`](../../taxonomy/types.md#cred) |
| Severity | **Info** `info` |
| Confidence | **B** — Cloudflare's own account of cases its teams tracked, with log excerpts but no names, dates or base figure; TechCrunch and Tech Times rely on it |
| Real harm | n/a — a threat report; Cloudflare says user sessions and documents were taken, but names no victim |
| AI involvement | Unverified `unverified` — Cloudflare attributes the document case and the error-message examples to an AI agent without showing how it knows, and does not attribute the main case to one |
| Region | [Global](../../regions/global.md) |
| Archive ID | `2026-12-22-cloudflare-react-ai-powered-attacks-report` |

<sub>**Why this classification:** A vendor's report on several anonymous cases (`report`, `severity: info`, `real_harm: null`, not counted as a single incident). `WEAPON`, `EXFIL` and `CRED` describe what Cloudflare reports; `ai_involvement: unverified` because the AI claim comes without a named tool or evidence and does not cover the main case. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Offensive AI capability evolution](../../topics/offensive-ai.md)

**Related records:**

- `2026-12-23` [Microsoft reads attackers' own chats with their AI agents on hundreds of exposed servers: one CyberStrikeAI setup went after 25 financial hostnames for about $30, and an ARTEX task summary claims 19.25 million records exported in nine minutes](2026-12-23-microsoft-attacker-agent-conversations.md)<br>  <sub>A vendor report from the next day that does show the attackers' agents at work</sub>
- `2026-12-07` [CrowdStrike: a human-guided LLM agent broke into Apereo CAS single sign-on at three organisations in five days, taking about 9,000 MFA seeds and signing keys](2026-12-07-crowdstrike-apereo-cas-llm-agent-intrusions.md)<br>  <sub>Intrusions for which the vendor sets out why it concludes an agent was used</sub>
- `2026-11-05` ["Hacking on Autopilot": Check Point reconstructs ARTEX cybercrime campaigns from recovered operator consoles](../2026-11/2026-11-05-artex-hacking-on-autopilot-cybercrime.md)<br>  <sub>Campaigns run with an agentic offensive framework, reconstructed from the operators' consoles</sub>

---

[← 2026-12 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-12/2026-12-22-cloudflare-react-ai-powered-attacks-report.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
