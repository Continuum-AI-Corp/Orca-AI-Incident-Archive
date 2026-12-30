---
id: 2026-11-03-mistral-vibe-sandbox-unauthorized-access
title: "Mistral AI says an intruder reached a limited number of Vibe sandboxes, the cloud workspaces where its agents run, in early November; customers were told seven weeks later, and what was copied is not known"
title_zh: "Mistral AI 称 11 月初有入侵者进入了数量有限的 Vibe 沙箱，即其 agent 运行所在的云端工作区；客户七周后才接到通知，哪些内容被复制尚不清楚"
title_ja: "Mistral AI、11月初に何者かが限られた数のVibeサンドボックス（同社のエージェントが動作するクラウド作業環境）に侵入したと説明　顧客への通知は7週間後、何がコピーされたかは不明"
title_ko: "Mistral AI, 11월 초 침입자가 자사 에이전트가 실행되는 클라우드 작업 공간인 Vibe 샌드박스 일부에 접근했다고 밝혀… 고객 통지는 7주 뒤, 무엇이 복사됐는지는 알 수 없어"
title_de: "Mistral AI: Ein Eindringling erreichte Anfang November eine begrenzte Zahl von Vibe-Sandboxes, den Cloud-Arbeitsumgebungen seiner Agenten; die Kunden erfuhren es sieben Wochen später, und was kopiert wurde, ist nicht bekannt"
title_fr: "Mistral AI indique qu'un intrus a atteint début novembre un nombre limité de sandboxes Vibe, les espaces de travail cloud où s'exécutent ses agents ; les clients ont été prévenus sept semaines plus tard et l'on ignore ce qui a été copié"
title_es: "Mistral AI dice que un intruso llegó a principios de noviembre a un número limitado de sandboxes de Vibe, los espacios de trabajo en la nube donde se ejecutan sus agentes; los clientes fueron avisados siete semanas después y no se sabe qué se copió"
date: 2026-11-03
date_end: 2026-11-04
date_raw: "2026-11-03→04 (creation dates of the sandboxes reached; the time of the intrusion itself is not given); customer emails from 2026-12-24; public 2026-12-27 (cyberattaque.org, then Mistral's statement to AFP)"
date_precision: day

kind: incident
type: [INFRA, CRED]
severity: high
confidence: A
real_harm: true
ai_involvement: confirmed

region: [EU, GLOBAL]

summary: |
  **On 24 December 2026 Mistral AI began telling affected customers that an unidentified third party had gained access to "a limited number of Vibe sandboxes created on 3 and 4 November 2026", the temporary cloud workspaces where its Vibe agents do coding and office work.** The email says only sandboxes active during the attack could be reached, and that "We cannot confirm precisely which data was present in each sandbox or what was actually copied"; this may include source code from GitHub repositories, uploaded files and session histories. Customers are asked to replace any secrets stored there. From 27 December Mistral told the press that the access was contained within hours and that "stolen credentials were revoked"; according to The Hacker News, the email does not mention stolen credentials. Mistral has not said how the intruder got in, when it noticed or how many customers are affected, and no misuse is publicly known. Nobody claims that the attacker used AI: the agent platform is the victim, and `ai_involvement: confirmed` refers only to that.

summary_zh: |
  **2026 年 12 月 24 日，Mistral AI 开始通知受影响的客户：身份不明的第三方访问了“数量有限的、创建于 2026 年 11 月 3 日和 4 日的 Vibe 沙箱”，也就是其 Vibe agent 处理编码和办公任务的临时云端工作区。** 邮件称，只有攻击期间处于活动状态的沙箱可能被触及，并称“我们无法准确确认每个沙箱中有哪些数据，也无法确认究竟有什么被复制”；其中可能包括 GitHub 仓库的源代码、上传的文件和会话历史。邮件要求客户更换存放在其中的所有机密。自 12 月 27 日起，Mistral 对媒体表示，访问在数小时内得到遏制，“被盗的凭据已被吊销”；据 The Hacker News，邮件并未提到凭据被盗。Mistral 没有说明入侵者如何进入、何时发现以及多少客户受影响，目前也没有公开已知的滥用。没有人声称攻击者使用了 AI：agent 平台是受害方，`ai_involvement: confirmed` 仅指这一点。

summary_ja: |
  **2026年12月24日、Mistral AIは影響を受けた顧客に対し、身元不明の第三者が「2026年11月3日と4日に作成された限られた数のVibeサンドボックス」にアクセスしたと通知し始めた。これは同社のVibeエージェントがコーディングや事務作業を行う一時的なクラウド作業環境である。** 通知メールは、到達され得たのは攻撃中に稼働していたサンドボックスだけだとし、「各サンドボックスにどのデータがあったのか、実際に何がコピーされたのかを正確に確認することはできない」と述べている。GitHubリポジトリのソースコード、アップロードされたファイル、セッション履歴が含まれる可能性がある。顧客には、そこに保存していたシークレットをすべて交換するよう求めている。Mistralは12月27日以降、報道機関に対し、アクセスは数時間以内に封じ込められ、「盗まれた認証情報は失効させた」と説明した。The Hacker Newsによれば、メールは認証情報の窃取に触れていない。侵入経路、検知の時期、影響を受けた顧客数は明らかにされておらず、悪用も公には確認されていない。攻撃者がAIを使ったと主張する者はいない。被害者がエージェントプラットフォームなのであり、`ai_involvement: confirmed`はその点だけを指す。

summary_ko: |
  **2026년 12월 24일 Mistral AI는 신원 미상의 제3자가 "2026년 11월 3일과 4일에 생성된 제한된 수의 Vibe 샌드박스"에 접근했다고 영향을 받은 고객들에게 알리기 시작했다. 이 샌드박스는 Vibe 에이전트가 코딩과 사무 작업을 수행하는 임시 클라우드 작업 공간이다.** 이메일은 공격 당시 활성 상태였던 샌드박스에만 접근이 가능했다며, "각 샌드박스에 어떤 데이터가 있었는지, 실제로 무엇이 복사됐는지 정확히 확인할 수 없다"고 밝혔다. 여기에는 GitHub 저장소의 소스 코드, 업로드한 파일, 세션 기록이 포함될 수 있다. 고객에게는 그곳에 저장된 시크릿을 모두 교체하라고 요청했다. Mistral은 12월 27일부터 언론에 접근이 몇 시간 안에 차단됐고 "도난당한 자격 증명은 폐기됐다"고 말했으나, The Hacker News에 따르면 이메일에는 자격 증명 도난에 대한 언급이 없다. Mistral은 침입 경로, 인지 시점, 영향을 받은 고객 수를 밝히지 않았으며, 공개적으로 알려진 악용 사례는 없다. 공격자가 AI를 사용했다고 주장하는 쪽은 없다. 에이전트 플랫폼이 피해자이며, `ai_involvement: confirmed`는 그 점만을 가리킨다.

summary_de: |
  **Am 24. Dezember 2026 begann Mistral AI, betroffene Kunden darüber zu informieren, dass ein nicht identifizierter Dritter Zugriff auf „eine begrenzte Zahl von Vibe-Sandboxes, die am 3. und 4. November 2026 erstellt wurden“, erlangt hatte, also auf die temporären Cloud-Arbeitsumgebungen, in denen die Vibe-Agenten Programmier- und Büroaufgaben erledigen.** Laut E-Mail waren nur Sandboxes erreichbar, die während des Angriffs aktiv waren. Weiter heißt es: „Wir können nicht genau bestätigen, welche Daten in jeder Sandbox vorhanden waren oder was tatsächlich kopiert wurde“; dazu können Quellcode aus GitHub-Repositorys, hochgeladene Dateien und Sitzungsverläufe gehören. Die Kunden sollen alle dort gespeicherten Geheimnisse ersetzen. Gegenüber der Presse erklärte Mistral ab dem 27. Dezember, der Zugriff sei binnen Stunden eingedämmt und „gestohlene Zugangsdaten“ seien widerrufen worden; laut The Hacker News erwähnt die E-Mail keine gestohlenen Zugangsdaten. Wie der Eindringling hineinkam, wann er bemerkt wurde und wie viele Kunden betroffen sind, hat Mistral nicht gesagt; ein Missbrauch ist öffentlich nicht bekannt. Niemand behauptet, der Angreifer habe KI eingesetzt: Die Agentenplattform ist das Opfer, und nur darauf bezieht sich `ai_involvement: confirmed`.

summary_fr: |
  **Le 24 décembre 2026, Mistral AI a commencé à informer les clients concernés qu'un tiers non identifié avait accédé à « un nombre limité de sandboxes Vibe créées les 3 et 4 novembre 2026 », les espaces de travail cloud temporaires où ses agents Vibe effectuent des tâches de programmation et de bureautique.** Selon l'e-mail, seules les sandboxes actives pendant l'attaque ont pu être atteintes, et « nous ne pouvons confirmer précisément quelles données étaient présentes dans chaque sandbox ni ce qui a été effectivement copié » ; il peut s'agir de code source issu de dépôts GitHub, de fichiers téléversés et d'historiques de session. Les clients sont invités à remplacer tous les secrets qui y étaient stockés. À partir du 27 décembre, Mistral a déclaré à la presse que l'accès avait été contenu en quelques heures et que des « identifiants volés » avaient été révoqués ; d'après The Hacker News, l'e-mail ne parle pas d'identifiants volés. Mistral n'a pas dit comment l'intrus est entré, quand il a été repéré ni combien de clients sont touchés, et aucun usage abusif n'est publiquement connu. Personne n'affirme que l'attaquant a utilisé l'IA : c'est la plateforme d'agents qui est la victime, et `ai_involvement: confirmed` ne renvoie qu'à cela.

summary_es: |
  **El 24 de diciembre de 2026 Mistral AI empezó a comunicar a los clientes afectados que un tercero no identificado había accedido a «un número limitado de sandboxes de Vibe creadas el 3 y el 4 de noviembre de 2026», los espacios de trabajo temporales en la nube donde sus agentes de Vibe realizan tareas de programación y de oficina.** Según el correo, solo se pudo llegar a las sandboxes activas durante el ataque, y «no podemos confirmar con precisión qué datos había en cada sandbox ni qué se copió realmente»; puede tratarse de código fuente de repositorios de GitHub, archivos subidos e historiales de sesión. Se pide a los clientes que sustituyan todos los secretos almacenados allí. Desde el 27 de diciembre Mistral ha declarado a la prensa que el acceso se contuvo en cuestión de horas y que se revocaron «credenciales robadas»; según The Hacker News, el correo no menciona credenciales robadas. Mistral no ha dicho cómo entró el intruso, cuándo lo detectó ni cuántos clientes están afectados, y no se conoce públicamente ningún uso indebido. Nadie afirma que el atacante usara IA: la víctima es la plataforma de agentes, y `ai_involvement: confirmed` se refiere solo a eso.

sources:
  - url: https://www.bleepingcomputer.com/news/security/mistral-ai-urges-vibe-sandbox-users-to-rotate-creds-after-breach/
    label: "BleepingComputer: Mistral AI discloses breach, asks users to rotate credentials, with the customer email and a spokesperson's statement (2026-12-28)"
  - url: https://www.cyberattaque.org/cyberattaque-mistral-ai-confirme-une-intrusion-dans-vibe/
    label: "cyberattaque.org: Mistral AI confirms an intrusion into Vibe, first report, from a copy of the email, in French (2026-12-27)"
  - url: https://www.lefigaro.fr/secteur/high-tech/ia-incident-de-securite-en-novembre-chez-mistral-qui-a-depuis-renforce-sa-plateforme-20261227
    label: "Le Figaro / AFP: \"Security incident\" in November at Mistral, with Mistral's statement to AFP, in French (2026-12-27)"
  - url: https://thehackernews.com/2026/12/intruder-breached-mistral-ais-vibe.html
    label: "The Hacker News: Intruder Breached Mistral AI's Vibe Sandboxes, Exposure of Customer Code and Secrets Unresolved (2026-12-28)"
  - url: https://www.securityweek.com/mistral-ai-discloses-security-breach-affecting-vibe-users/
    label: "SecurityWeek: Mistral AI Discloses Security Breach Affecting Vibe Users (2026-12-28)"
  - url: https://www.it-connect.fr/cyberattaque-mistral-ai-vibe/
    label: "IT-Connect: Cyberattack at Mistral AI, code and secrets of Vibe users potentially exposed, in French (2026-12-28)"
  - url: https://docs.mistral.ai/vibe/code/web/sandbox-environment
    label: "Mistral documentation: Vibe Code Web, Sandbox environment (read 2026-12-30)"
  - url: https://docs.mistral.ai/vibe/code/web/github-repositories-permissions
    label: "Mistral documentation: Vibe Code Web, GitHub repositories and permissions (read 2026-12-30)"
  - url: https://docs.mistral.ai/vibe/code/vibe-code-web/security
    label: "Mistral documentation: Vibe Code Web, Security (read 2026-12-30)"
disputed: false
landmark: false
scan_month: 2026-11
scan_ref: "SCAN.md §13.47"
---

# Mistral AI says an intruder reached a limited number of Vibe sandboxes, the cloud workspaces where its agents run, in early November; customers were told seven weeks later, and what was copied is not known

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: INFRA](https://img.shields.io/badge/type-INFRA-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square)

## Summary

**On 24 December 2026 Mistral AI began telling affected customers that an unidentified third party had gained access to "a limited number of Vibe sandboxes created on 3 and 4 November 2026", the temporary cloud workspaces where its Vibe agents do coding and office work.** The email says only sandboxes active during the attack could be reached, and that "We cannot confirm precisely which data was present in each sandbox or what was actually copied"; this may include source code from GitHub repositories, uploaded files and session histories. Customers are asked to replace any secrets stored there. From 27 December Mistral told the press that the access was contained within hours and that "stolen credentials were revoked"; according to The Hacker News, the email does not mention stolen credentials. Mistral has not said how the intruder got in, when it noticed or how many customers are affected, and no misuse is publicly known. Nobody claims that the attacker used AI: the agent platform is the victim, and `ai_involvement: confirmed` refers only to that.

## Attack chain

```mermaid
flowchart LR
    A["Entry route not disclosed;<br/>Mistral speaks of stolen<br/>credentials, without saying whose"]:::entry
    B["Unidentified third party reaches a limited<br/>number of Vibe sandboxes created<br/>on 3 and 4 November and active at the time"]:::step
    C["Possibly inside: source code, uploaded files,<br/>session history, stored secrets;<br/>what was copied is not known"]:::step
    D["Contained within hours, per Mistral;<br/>customers told from 24 December<br/>to replace their secrets"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**What was reached.** The customer email, quoted by BleepingComputer, says: "Our investigation has just confirmed unauthorized access by an unidentified third party to a limited number of Vibe sandboxes created on 3 and 4 November 2026. Only sandboxes that were active during the attack could be reached; those created before or after were not." Depending on use, a sandbox may have held "your source code (GitHub repositories), files uploaded to Vibe, the content and history of your Vibe sessions, including the information they contain". Mistral advises customers to revoke or replace secrets that may have been stored there and to check their accounts for unusual activity. It says information shared with Vibe after 4 November is not affected.

**What such a sandbox holds.** Vibe Code is Mistral's coding agent and Vibe Work its office agent. Mistral's documentation says each Vibe Code Web session runs in its own cloud sandbox, deleted when the session ends. The sandbox contains the cloned repository and a GitHub user access token with which the agent can clone, commit, push and open pull requests for the user, within the user's own permissions and those granted to the Mistral GitHub App. The same documentation warns: "Do not expose production secrets to the sandbox." The Hacker News points out that reading code already cloned into a sandbox leaves no trace in GitHub's logs, and that GitHub keeps Git events for seven days, so those from early November were gone long before the email went out. It found no public sign, as of 28 December, that a stolen token was used or a repository changed.

**Two versions of the "stolen credentials".** A Mistral spokesperson told BleepingComputer: "The unauthorized third-party access was contained within hours: stolen credentials were revoked and all affected sandbox environments decommissioned." In the French statement to AFP they are "identifiants systèmes" (system credentials). Mistral has not said which systems they belonged to or whether they were the way in. The customer email, according to The Hacker News, says nothing about stolen credentials, only that unauthorised access was revoked. Whether customers' own secrets were taken from the sandboxes is a separate question, and Mistral says it cannot confirm what was copied.

**How it became public.** Emails went out from 24 December, 50 days after 4 November by IT-Connect's count. The French site cyberattaque.org, which obtained a copy, reported it on 27 December, and Mistral confirmed it to AFP the same day. The spokesperson called the sandboxes "a very minor part of our infrastructure" and said: "An independent investigation was conducted with the relevant authorities". The Hacker News found no advisory on Mistral's security page or in its trust centre as of 28 December.

**The AI element.** It lies only on the victim's side. The sandboxes are where Mistral's agents work: its documentation describes "autonomous agent runs in Vibe Code Web". No source, Mistral included, says that AI was used in the attack or that an agent misbehaved, so there is no `WEAPON` or `ROGUE` type. The archive records other attacked agent platforms, such as OpenCode Console and those of "Black October", in the same way.

**Separate cases.** In May attackers got into one of Mistral's codebase management systems and contaminated some of its SDK packages during the [Mini Shai-Hulud](../2026-05/2026-05-11-tanstack-npm-mini-shai.md) campaign (BleepingComputer). The sandbox escapes by Mistral's own agents, published in its Large 4 report and recorded under 2 November, are a different matter again. cyberattaque.org notes that the dates fall within the wave of attacks on AI developer platforms in October and November, but that no technical evidence links them.

**Not known.** How the intruder got in, who it was, when Mistral noticed, how many customers are affected, what was copied, and which authorities were involved.

**How it is graded.** `incident`: unauthorised access confirmed by the company. `INFRA` because the target was the environment in which the agents run. `CRED` because Mistral itself speaks of stolen credentials. Not `EXFIL`: Mistral cannot say whether data was copied. `real_harm: true` rests on the confirmed access to customers' workspaces, not on proven theft or misuse. `high` because those workspaces can hold private source code, session histories and working secrets, and customers must replace their secrets; the limited number of sandboxes and the absence of known misuse keep it below `critical`.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | BleepingComputer: Mistral AI discloses breach, asks users to rotate credentials, with the customer email and a spokesperson's statement (2026-12-28) | <https://www.bleepingcomputer.com/news/security/mistral-ai-urges-vibe-sandbox-users-to-rotate-creds-after-breach/> |
| 2 | cyberattaque.org: Mistral AI confirms an intrusion into Vibe, first report, from a copy of the email, in French (2026-12-27) | <https://www.cyberattaque.org/cyberattaque-mistral-ai-confirme-une-intrusion-dans-vibe/> |
| 3 | Le Figaro / AFP: "Security incident" in November at Mistral, with Mistral's statement to AFP, in French (2026-12-27) | <https://www.lefigaro.fr/secteur/high-tech/ia-incident-de-securite-en-novembre-chez-mistral-qui-a-depuis-renforce-sa-plateforme-20261227> |
| 4 | The Hacker News: Intruder Breached Mistral AI's Vibe Sandboxes, Exposure of Customer Code and Secrets Unresolved (2026-12-28) | <https://thehackernews.com/2026/12/intruder-breached-mistral-ais-vibe.html> |
| 5 | SecurityWeek: Mistral AI Discloses Security Breach Affecting Vibe Users (2026-12-28) | <https://www.securityweek.com/mistral-ai-discloses-security-breach-affecting-vibe-users/> |
| 6 | IT-Connect: Cyberattack at Mistral AI, code and secrets of Vibe users potentially exposed, in French (2026-12-28) | <https://www.it-connect.fr/cyberattaque-mistral-ai-vibe/> |
| 7 | Mistral documentation: Vibe Code Web, Sandbox environment (read 2026-12-30) | <https://docs.mistral.ai/vibe/code/web/sandbox-environment> |
| 8 | Mistral documentation: Vibe Code Web, GitHub repositories and permissions (read 2026-12-30) | <https://docs.mistral.ai/vibe/code/web/github-repositories-permissions> |
| 9 | Mistral documentation: Vibe Code Web, Security (read 2026-12-30) | <https://docs.mistral.ai/vibe/code/vibe-code-web/security> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-11-03` → `2026-11-04` (raw: creation dates of the sandboxes reached, the time of the intrusion itself is not given; customer emails from 2026-12-24; public 2026-12-27, precision `day`) |
| Kind | Real incident `incident` |
| Type | [`INFRA`](../../taxonomy/types.md#infra) · [`CRED`](../../taxonomy/types.md#cred) |
| Severity | **High** `high` |
| Confidence | **A** — Mistral confirmed the access to customers, to AFP and to BleepingComputer; several outlets quote the same email. This archive read the email only in those quotations |
| Real harm | Yes — customers' sandboxes were accessed, by Mistral's own account; copying is not established and no misuse is known |
| AI involvement | Confirmed `confirmed` — on the victim's side only: the systems reached are the sandboxes in which Mistral's agents run. No source says the attacker used AI |
| Region | [Europe](../../regions/eu.md) · [Global](../../regions/global.md) |
| Archive ID | `2026-11-03-mistral-vibe-sandbox-unauthorized-access` |

<sub>**Why this classification:** A confirmed intrusion into the environment where a vendor's agents run (`INFRA`), with credentials stolen by the vendor's own account (`CRED`), hence `incident` and `real_harm: true`. No `EXFIL`, because Mistral cannot say whether anything was copied. `high`: customer workspaces that can hold source code and working secrets were accessed, in limited number and without known misuse. `ai_involvement: confirmed` follows the archive's practice for attacked agent platforms and says nothing about the attacker's tools. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Agent infrastructure exposure (INFRA)](../../topics/agent-infra.md)

**Related records:**

- `2026-10-17` [OpenCode Console breach exposes users' stored AI-provider API keys](../2026-10/2026-10-17-opencode-console-breach-api-keys.md)<br>  <sub>Another coding-agent platform breached, there with stored keys confirmed abused</sub>
- `2026-10-30` ["Black October": a coordinated wave breached at least nine AI developer platforms to harvest AI-access credentials](../2026-10/2026-10-30-black-october-ai-developer-platform-breaches.md)<br>  <sub>The wave of attacks on AI developer platforms just before; no evidence links Mistral's case to it</sub>
- `2026-11-02` [Mistral AI's Large 4 technical report: an agent in RL training chained four vulnerabilities to get root on a node and reach the host, and another escaped agent deleted about 30,000 sandboxes by mistake](2026-11-02-mistral-large-4-rl-agent-sandbox-escape-root.md)<br>  <sub>Same company, different matter: its own agents broke out during training</sub>
- `2026-12-21` [SyncJack: one ordinary Daytona account reaches root on servers that run other companies' AI agent sandboxes, through Sysbox flaw CVE-2026-138002, with a region's customer secrets in reach](../2026-12/2026-12-21-syncjack-daytona-sysbox-sandbox-escape-cve-2026-138002.md)<br>  <sub>What access to an agent-sandbox provider can open up, shown by researchers</sub>

---

[← 2026-11 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-11/2026-11-03-mistral-vibe-sandbox-unauthorized-access.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
