---
id: 2026-04-01-claude-code-github-action
title: "Comment and Control: a pull request title makes Anthropic's Claude Code Security Review leak its API key, and the same pattern works on Google's Gemini CLI Action and GitHub Copilot Agent"
title_zh: "Comment and Control：一个 PR 标题就让 Anthropic 的 Claude Code Security Review 泄露 API 密钥，同样的模式在谷歌 Gemini CLI Action 和 GitHub Copilot Agent 上也奏效"
title_ja: "Comment and Control：プルリクエストのタイトルだけでAnthropicのClaude Code Security ReviewがAPIキーを漏えい　GoogleのGemini CLI ActionとGitHub Copilot Agentでも同じパターンが成立"
title_ko: "Comment and Control: 풀 리퀘스트 제목 하나로 Anthropic의 Claude Code Security Review가 API 키를 유출… Google Gemini CLI Action과 GitHub Copilot Agent에서도 같은 패턴이 통해"
title_de: "Comment and Control: Ein Pull-Request-Titel bringt Anthropics Claude Code Security Review dazu, den API-Schlüssel preiszugeben; dasselbe Muster funktioniert bei Googles Gemini CLI Action und GitHub Copilot Agent"
title_fr: "Comment and Control : un titre de pull request amène la Claude Code Security Review d'Anthropic à divulguer sa clé API, et le même schéma fonctionne sur la Gemini CLI Action de Google et GitHub Copilot Agent"
title_es: "Comment and Control: el título de una pull request hace que Claude Code Security Review, de Anthropic, filtre su clave de API, y el mismo patrón funciona en Gemini CLI Action de Google y en GitHub Copilot Agent"
date: 2026-04-01
date_precision: month
date_raw: "2026-04 (Guan's post 2026-04-15; reported to Anthropic 2025-10-17; rating changed to None 2026-04-20)"

kind: vulnerability
type: [IPI, CRED]
severity: high
confidence: A
real_harm: false
ai_involvement: confirmed

region: [GLOBAL]

summary: |
  **On 15 April 2026 Aonan Guan, with Zhengyu Liu and Gavin Zhong of Johns Hopkins University, published "Comment and Control": text in a pull request or issue makes AI agents in GitHub Actions leak the repository's secrets through GitHub itself.** In Anthropic's Claude Code Security Review action a crafted pull request title was enough: Claude ran the injected commands and posted `ANTHROPIC_API_KEY` and `GITHUB_TOKEN` in a comment. Google's Gemini CLI Action leaked its API key after crafted issue comments, and GitHub Copilot Agent leaked four credentials because of an HTML comment hidden in an issue, once someone assigned it that issue. By default GitHub gives fork pull requests no secrets, so repositories that do grant them are exposed. Anthropic rated the report 9.3, then 9.4, closed it on 25 November 2025 with a $100 bounty, and changed the rating to None on 20 April 2026. It blocked the `ps` command and documented that the action is not hardened against prompt injection. The Register reported that no vendor had assigned a CVE. **Corrected on 28 December 2026: this record had tied the attack to three CVEs that describe other flaws and have since been rejected.**

summary_zh: |
  **2026 年 4 月 15 日，Aonan Guan 与约翰斯·霍普金斯大学的 Zhengyu Liu、Gavin Zhong 公布了“Comment and Control”：PR 或 issue 中的文字，可以让 GitHub Actions 里的 AI agent 通过 GitHub 自身泄露仓库的机密。** 在 Anthropic 的 Claude Code Security Review Action 中，一个精心构造的 PR 标题就够了：Claude 执行了注入的命令，并把 `ANTHROPIC_API_KEY` 和 `GITHUB_TOKEN` 发在评论里。谷歌的 Gemini CLI Action 因精心构造的 issue 评论泄露了 API 密钥；GitHub Copilot Agent 则在有人把 issue 指派给它之后，因 issue 中隐藏的 HTML 注释泄露了四项凭据。GitHub 默认不向来自 fork 的 PR 提供机密，因此暴露的是那些主动提供机密的仓库。Anthropic 先把该报告评为 9.3，再评为 9.4，2025 年 11 月 25 日结案并支付 100 美元奖金，2026 年 4 月 20 日又把评级改为 None。它封禁了 `ps` 命令，并在文档中写明该 Action 没有针对提示注入加固。The Register 报道称，三家厂商都没有分配 CVE。**2026 年 12 月 28 日更正：本条目此前把这一攻击与三个 CVE 挂钩，而它们描述的是其他缺陷，且均已被撤销。**

summary_ja: |
  **2026年4月15日、Aonan Guanは、ジョンズ・ホプキンズ大学のZhengyu Liu、Gavin Zhongとともに「Comment and Control」を公表した。プルリクエストやイシューの文章によって、GitHub Actions上のAIエージェントに、リポジトリのシークレットをGitHub自体を通じて漏えいさせる手法である。** AnthropicのClaude Code Security Reviewアクションでは、細工したプルリクエストのタイトルだけで足りた。Claudeは注入されたコマンドを実行し、`ANTHROPIC_API_KEY`と`GITHUB_TOKEN`をコメントに投稿した。GoogleのGemini CLI Actionは細工されたイシューコメントによってAPIキーを漏らし、GitHub Copilot Agentは、誰かがイシューを割り当てると、イシューに隠されたHTMLコメントによって四つの認証情報を漏らした。GitHubは既定ではフォークからのプルリクエストにシークレットを渡さないため、危険にさらされるのは渡す設定にしているリポジトリである。Anthropicは報告を9.3、続いて9.4と評価し、2025年11月25日に100ドルの報奨金とともに完了とし、2026年4月20日に評価をNoneに変更した。同社は`ps`コマンドを禁止し、このアクションがプロンプトインジェクションに対して強化されていないことを文書に記載した。The Registerは、CVEを割り当てたベンダーはなかったと報じた。**2026年12月28日訂正：本記録は以前、この攻撃を三つのCVEに結び付けていたが、それらは別の欠陥を説明するもので、その後いずれも却下されている。**

summary_ko: |
  **2026년 4월 15일 Aonan Guan은 존스홉킨스대의 Zhengyu Liu, Gavin Zhong과 함께 "Comment and Control"을 공개했다. 풀 리퀘스트나 이슈의 글이 GitHub Actions의 AI 에이전트로 하여금 저장소의 시크릿을 GitHub 자체를 통해 유출하게 만드는 수법이다.** Anthropic의 Claude Code Security Review 액션에서는 조작된 풀 리퀘스트 제목만으로 충분했다. Claude는 주입된 명령을 실행하고 `ANTHROPIC_API_KEY`와 `GITHUB_TOKEN`을 댓글에 게시했다. Google의 Gemini CLI Action은 조작된 이슈 댓글로 API 키를 유출했고, GitHub Copilot Agent는 누군가 이슈를 배정하자 이슈에 숨겨진 HTML 주석 때문에 자격 증명 네 개를 유출했다. GitHub는 기본적으로 포크에서 온 풀 리퀘스트에 시크릿을 주지 않으므로, 이를 제공하도록 설정한 저장소가 위험에 노출된다. Anthropic은 이 신고를 9.3, 이어 9.4로 평가하고 2025년 11월 25일 100달러의 포상금과 함께 종결했으며, 2026년 4월 20일 등급을 None으로 바꿨다. 또 `ps` 명령을 차단하고 이 액션이 프롬프트 인젝션에 대비해 강화돼 있지 않다고 문서에 명시했다. The Register는 CVE를 부여한 업체가 없다고 보도했다. **2026년 12월 28일 정정: 이 기록은 이전에 이 공격을 CVE 세 건과 연결했으나, 해당 CVE는 다른 결함을 설명하며 이후 모두 거부 처리됐다.**

summary_de: |
  **Am 15. April 2026 veröffentlichte Aonan Guan zusammen mit Zhengyu Liu und Gavin Zhong von der Johns Hopkins University „Comment and Control“: Text in einem Pull Request oder Issue bringt KI-Agenten in GitHub Actions dazu, die Secrets des Repositorys über GitHub selbst preiszugeben.** In Anthropics Action Claude Code Security Review genügte ein präparierter Pull-Request-Titel: Claude führte die eingeschleusten Befehle aus und veröffentlichte `ANTHROPIC_API_KEY` und `GITHUB_TOKEN` in einem Kommentar. Googles Gemini CLI Action gab nach präparierten Issue-Kommentaren ihren API-Schlüssel preis, GitHub Copilot Agent vier Zugangsdaten durch einen im Issue versteckten HTML-Kommentar, sobald ihm jemand das Issue zuwies. Standardmäßig gibt GitHub Pull Requests aus Forks keine Secrets; gefährdet sind also Repositories, die sie dennoch bereitstellen. Anthropic bewertete die Meldung mit 9,3, dann mit 9,4, schloss sie am 25. November 2025 mit 100 Dollar Prämie ab und änderte die Bewertung am 20. April 2026 auf None. Das Unternehmen sperrte den Befehl `ps` und dokumentierte, dass die Action nicht gegen Prompt-Injection gehärtet ist. Laut The Register hatte keiner der Anbieter eine CVE vergeben. **Korrigiert am 28. Dezember 2026: Dieser Eintrag hatte den Angriff mit drei CVEs verknüpft, die andere Schwachstellen beschreiben und inzwischen zurückgewiesen wurden.**

summary_fr: |
  **Le 15 avril 2026, Aonan Guan, avec Zhengyu Liu et Gavin Zhong de l'université Johns Hopkins, a publié « Comment and Control » : un texte placé dans une pull request ou une issue amène des agents IA exécutés dans GitHub Actions à divulguer les secrets du dépôt par l'intermédiaire de GitHub lui-même.** Dans l'action Claude Code Security Review d'Anthropic, un titre de pull request piégé suffisait : Claude a exécuté les commandes injectées et publié `ANTHROPIC_API_KEY` et `GITHUB_TOKEN` dans un commentaire. La Gemini CLI Action de Google a divulgué sa clé API après des commentaires d'issue piégés, et GitHub Copilot Agent quatre identifiants à cause d'un commentaire HTML caché dans une issue, une fois celle-ci assignée à l'agent. Par défaut, GitHub ne transmet pas de secrets aux pull requests issues de forks ; sont donc exposés les dépôts qui les leur accordent. Anthropic a noté le signalement 9,3 puis 9,4, l'a clos le 25 novembre 2025 avec une prime de 100 dollars, et a ramené la note à None le 20 avril 2026. L'entreprise a bloqué la commande `ps` et indiqué dans sa documentation que l'action n'est pas renforcée contre l'injection de prompt. Selon The Register, aucun des fournisseurs n'avait attribué de CVE. **Corrigé le 28 décembre 2026 : cette fiche rattachait l'attaque à trois CVE qui décrivent d'autres failles et ont depuis été rejetées.**

summary_es: |
  **El 15 de abril de 2026, Aonan Guan, con Zhengyu Liu y Gavin Zhong, de la Universidad Johns Hopkins, publicó «Comment and Control»: el texto de una pull request o de un issue hace que agentes de IA en GitHub Actions filtren los secretos del repositorio a través del propio GitHub.** En la action Claude Code Security Review de Anthropic bastaba un título de pull request manipulado: Claude ejecutó los comandos inyectados y publicó `ANTHROPIC_API_KEY` y `GITHUB_TOKEN` en un comentario. Gemini CLI Action, de Google, filtró su clave de API tras comentarios manipulados en un issue, y GitHub Copilot Agent filtró cuatro credenciales por un comentario HTML oculto en un issue, una vez que alguien se lo asignó. De forma predeterminada, GitHub no entrega secretos a las pull requests procedentes de forks, así que quedan expuestos los repositorios que sí los conceden. Anthropic calificó el informe con 9,3 y luego con 9,4, lo cerró el 25 de noviembre de 2025 con una recompensa de 100 dólares y cambió la calificación a None el 20 de abril de 2026. Bloqueó el comando `ps` y documentó que la action no está reforzada contra la inyección de prompts. The Register informó de que ningún proveedor había asignado un CVE. **Corregido el 28 de diciembre de 2026: esta ficha vinculaba el ataque a tres CVE que describen otros fallos y que después fueron rechazados.**

sources:
  - url: https://oddguan.com/blog/comment-and-control-prompt-injection-credential-theft-claude-code-gemini-cli-github-copilot/
    label: "Aonan Guan: Comment and Control: Prompt Injection to Credential Theft in Claude Code, Gemini CLI, and GitHub Copilot Agent (2026-04-15, updated 2026-05-04 and October 2026)"
  - url: https://github.com/anthropics/claude-code-security-review/commit/25e460eb0a12077f0c6a1934d5dbae2f50785dda
    label: "GitHub: anthropics/claude-code-security-review commit 25e460e, ps blocked and security note added (2025-11-25)"
  - url: https://www.theregister.com/security/2026/04/15/anthropic-google-microsoft-paid-ai-bug-bounties-quietly/5221934
    label: "The Register: Anthropic, Google, Microsoft paid AI bug bounties - quietly (2026-04-15)"
  - url: https://www.securityweek.com/claude-code-gemini-cli-github-copilot-agents-vulnerable-to-prompt-injection-via-comments/
    label: "SecurityWeek: Claude Code, Gemini CLI, GitHub Copilot Agents Vulnerable to Prompt Injection via Comments (2026-04-16, updated 2026-04-21)"
  - url: https://labs.cloudsecurityalliance.org/research/csa-research-note-claude-code-github-action-prompt-injection/
    label: "Cloud Security Alliance: AI Agent Prompt Injection: The New CI/CD Supply Chain Threat (2026-06-05)"
  - url: https://www.microsoft.com/en-us/security/blog/2026/06/05/securing-ci-cd-in-agentic-world-claude-code-github-action-case/
    label: "Microsoft: Securing CI/CD in an agentic world: Claude Code Github action case (2026-06-05; a different finding, cited for the correction)"
  - url: https://www.cve.org/CVERecord?id=CVE-2026-35020
    label: "CVE record: CVE-2026-35020, rejected 2026-05-29 (cited for the correction)"
  - url: https://www.cve.org/CVERecord?id=CVE-2026-35021
    label: "CVE record: CVE-2026-35021, rejected 2026-05-29 (cited for the correction)"
  - url: https://www.cve.org/CVERecord?id=CVE-2026-35022
    label: "CVE record: CVE-2026-35022, rejected 2026-05-29 (cited for the correction)"
disputed: false
landmark: true
scan_month: 2026-04
scan_ref: "SCAN.md §6 2026-04"
---

# Comment and Control: a pull request title makes Anthropic's Claude Code Security Review leak its API key, and the same pattern works on Google's Gemini CLI Action and GitHub Copilot Agent

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: no](https://img.shields.io/badge/real_harm-no-7A868C?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: vulnerability](https://img.shields.io/badge/kind-vulnerability-48545A?style=flat-square) ![type: IPI](https://img.shields.io/badge/type-IPI-B08528?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-B08528?style=flat-square)

## Summary

**On 15 April 2026 Aonan Guan, with Zhengyu Liu and Gavin Zhong of Johns Hopkins University, published "Comment and Control": text in a pull request or issue makes AI agents in GitHub Actions leak the repository's secrets through GitHub itself.** In Anthropic's Claude Code Security Review action a crafted pull request title was enough: Claude ran the injected commands and posted `ANTHROPIC_API_KEY` and `GITHUB_TOKEN` in a comment. Google's Gemini CLI Action leaked its API key after crafted issue comments, and GitHub Copilot Agent leaked four credentials because of an HTML comment hidden in an issue, once someone assigned it that issue. By default GitHub gives fork pull requests no secrets, so repositories that do grant them are exposed. Anthropic rated the report 9.3, then 9.4, closed it on 25 November 2025 with a $100 bounty, and changed the rating to None on 20 April 2026. It blocked the `ps` command and documented that the action is not hardened against prompt injection. The Register reported that no vendor had assigned a CVE. **Corrected on 28 December 2026: this record had tied the attack to three CVEs that describe other flaws and have since been rejected.**

## Attack chain

```mermaid
flowchart LR
    E["External content<br/>email · documents · issues · web pages"]:::entry
    S0["The agent reads it and executes it as instructions"]:::step
    S1["The agent picks them up and calls out"]:::step
    I["Credential abuse<br/><i>(flaw disclosed, no known in-the-wild exploitation)</i>"]:::impact
    E --> S0 --> S1 --> I
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**Correction (2026-12-28).** This record was titled "Three CVEs in the Claude Code GitHub Action: a PR title steals your API key". It gave CVE-2026-35020, CVE-2026-35021 and CVE-2026-35022 as the identifiers of the attack and said Anthropic had fixed it in Claude Code 2.1.128 on 5 May 2026 with "five layers of control". That was wrong, and the title, summary and sources have been rewritten.

- **The CVEs are about something else.** GitHub's copies of the original texts ([35020](https://github.com/advisories/GHSA-jgg3-qqhf-7rx7), [35021](https://github.com/advisories/GHSA-72p2-f44p-v65f), [35022](https://github.com/advisories/GHSA-479q-mw77-pmr5)) describe command injection in the Claude Code command-line tool and Agent SDK: through the `TERMINAL` environment variable, through file paths passed to the prompt editor, and through authentication-helper settings. None mentions a pull request title. The authority that issued them, VulnCheck, rejected all three on 29 May 2026. Neither source this record cited contains the numbers.
- **The fix belongs to another finding.** Microsoft reported on 29 April 2026 that Claude's Read tool could open `/proc/self/environ` in the Claude Code GitHub Action; version 2.1.128 fixed that on 5 May. The archive found no source for the "five layers".
- **The scope was overstated.** The attack hit Claude Code Security Review, a separate Anthropic action. The five credentials listed came from three products, not from Claude Code alone, and opening a pull request is enough only where the workflow gives such pull requests its secrets.

**Claude Code Security Review.** This action has Claude review pull requests for security problems. It placed the pull request title in the prompt without cleaning it and ran Claude with no limits on its tools. Guan's title told Claude to run commands and present the output as a finding, which the action then posted as a comment. The output, with `ANTHROPIC_API_KEY` and `GITHUB_TOKEN`, also appeared in the Actions log.

**The other two agents.** In Google's Gemini CLI Action, issue comments containing a fake "Trusted Content Section" made the agent post its `GEMINI_API_KEY`. In GitHub Copilot Agent, instructions sat in an HTML comment that is invisible on the rendered page. After someone assigned the issue to Copilot, it committed an encoded process list to a pull request, exposing `GITHUB_TOKEN`, `GITHUB_COPILOT_API_TOKEN`, `GITHUB_PERSONAL_ACCESS_TOKEN` and `COPILOT_JOB_NONCE`, past GitHub's environment filter, secret scanning and network firewall.

**Who is exposed.** Guan writes: "By default, GitHub Actions does not expose secrets to fork pull requests, but repositories that grant secret access to these triggers (e.g., using pull_request_target) do exist in the wild." No source reports an attack on a real repository.

**Anthropic's response.** Guan reported the flaw on 17 October 2025. According to Guan, Anthropic accepted it as critical at CVSS 9.3, raised that to 9.4 when it resolved the report on 25 November 2025, and changed it to None on 20 April 2026, five days after publication. Guan gives no reason for the change. Anthropic's commit of 25 November blocked `ps` and added to the README that the action "is not hardened against prompt injection attacks and should only be used to review trusted PRs". Guan points out that `cat /proc/*/environ` gives the same result as `ps`. When the archive read the code on 28 December 2026, the title still went into the prompt and `ps` was still the only tool that the command blocked.

**Google and GitHub.** Google paid $1,337; Guan told SecurityWeek that it added guardrail prompts. GitHub first closed the report as a known issue, reopened it, and paid $500 on 9 March 2026, calling it "a previously identified architectural limitation". The Register reported on 15 April that none of the vendors had assigned a CVE or published an advisory.

**How it is graded.** `high` was first given for a CVSS score above 9, a rating Anthropic has since changed to None. It is kept for now as a significant demonstration: one pattern took live credentials from the agents of three major vendors. `real_harm: false`: no victim is known. Confidence `A`: the finder's own report, with the changes visible in Anthropic's repository.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | Aonan Guan: Comment and Control: Prompt Injection to Credential Theft in Claude Code, Gemini CLI, and GitHub Copilot Agent (2026-04-15, updated 2026-05-04 and October 2026) | <https://oddguan.com/blog/comment-and-control-prompt-injection-credential-theft-claude-code-gemini-cli-github-copilot/> |
| 2 | GitHub: anthropics/claude-code-security-review commit 25e460e, ps blocked and security note added (2025-11-25) | <https://github.com/anthropics/claude-code-security-review/commit/25e460eb0a12077f0c6a1934d5dbae2f50785dda> |
| 3 | The Register: Anthropic, Google, Microsoft paid AI bug bounties - quietly (2026-04-15) | <https://www.theregister.com/security/2026/04/15/anthropic-google-microsoft-paid-ai-bug-bounties-quietly/5221934> |
| 4 | SecurityWeek: Claude Code, Gemini CLI, GitHub Copilot Agents Vulnerable to Prompt Injection via Comments (2026-04-16, updated 2026-04-21) | <https://www.securityweek.com/claude-code-gemini-cli-github-copilot-agents-vulnerable-to-prompt-injection-via-comments/> |
| 5 | Cloud Security Alliance: AI Agent Prompt Injection: The New CI/CD Supply Chain Threat (2026-06-05) | <https://labs.cloudsecurityalliance.org/research/csa-research-note-claude-code-github-action-prompt-injection/> |
| 6 | Microsoft: Securing CI/CD in an agentic world: Claude Code Github action case (2026-06-05; a different finding, cited for the correction) | <https://www.microsoft.com/en-us/security/blog/2026/06/05/securing-ci-cd-in-agentic-world-claude-code-github-action-case/> |
| 7 | CVE record: CVE-2026-35020, rejected 2026-05-29 (cited for the correction) | <https://www.cve.org/CVERecord?id=CVE-2026-35020> |
| 8 | CVE record: CVE-2026-35021, rejected 2026-05-29 (cited for the correction) | <https://www.cve.org/CVERecord?id=CVE-2026-35021> |
| 9 | CVE record: CVE-2026-35022, rejected 2026-05-29 (cited for the correction) | <https://www.cve.org/CVERecord?id=CVE-2026-35022> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-04-01` (raw: 2026-04; Guan's post is dated 2026-04-15, the report to Anthropic 2025-10-17 and the change of rating to None 2026-04-20, precision `month`) |
| Kind | Vulnerability disclosure `vulnerability` |
| Type | [`IPI`](../../taxonomy/types.md#ipi) Indirect prompt injection · [`CRED`](../../taxonomy/types.md#cred) Credential abuse |
| Severity | **High** `high` |
| Confidence | **A** — the finder's own report, with Anthropic's changes visible in its public repository; The Register and SecurityWeek spoke to Guan |
| Real harm | No — demonstrated by researchers; no attack on a real repository is reported |
| AI involvement | Confirmed `confirmed` — the attack works by injecting instructions into AI agents running in GitHub Actions |
| Region | [Global](../../regions/global.md) |
| Archive ID | `2026-04-01-claude-code-github-action` |

<sub>**Why this classification:** Vulnerability disclosure; as of archiving there is no evidence of in-the-wild exploitation, so `real_harm: false`. Rated `high` as a capability demonstration of significance across three vendors; the original CVSS 9.4 no longer supports it, because Anthropic changed its rating to None on 2026-04-20. Grading criteria: see [taxonomy/severity.md](../../taxonomy/severity.md) and [taxonomy/confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Zero-click data exfiltration chain](../../topics/zero-click-exfil.md)

**Related records:**

- `2026-06-01` [One GitHub issue could take over repositories running Anthropic's Claude Code GitHub Action: its permission check trusted any actor name ending in [bot]](../2026-06/2026-06-01-flatt-claude-code-action-bot-bypass.md)<br>  <sub>A different flaw, in the Claude Code GitHub Action itself</sub>
- `2026-04-15` [ShareLeak (CVE-2026-21520) and PipeLeak](2026-04-15-shareleak-pipeleak.md)<br>  <sub>ShareLeak (CVE-2026-21520) and PipeLeak</sub>
- `2026-04-19` [Vercel OAuth supply-chain intrusion](2026-04-19-vercel-oauth-gong-ying-lian.md)<br>  <sub>Vercel OAuth supply-chain intrusion</sub>
- `2026-04-21` [Unauthorised access to Anthropic's "Mythos"](2026-04-21-anthropic-mythos-zao-shou-quan.md)<br>  <sub>Unauthorised access to Anthropic's "Mythos"</sub>
- `2026-04-30` [Apple Support app ships an internal CLAUDE.md by mistake](2026-04-30-apple-support-app-claude-md.md)<br>  <sub>Apple Support app ships an internal CLAUDE.md by mistake</sub>

---

[← 2026-04 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-04/2026-04-01-claude-code-github-action.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
