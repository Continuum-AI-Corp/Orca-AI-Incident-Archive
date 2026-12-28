---
id: 2026-06-01-flatt-claude-code-action-bot-bypass
title: "One GitHub issue could take over repositories running Anthropic's Claude Code GitHub Action: its permission check trusted any actor name ending in [bot]"
title_zh: "一条 GitHub issue 就可能接管使用 Anthropic Claude Code GitHub Action 的仓库：其权限检查信任任何以 [bot] 结尾的触发者"
title_ja: "GitHubイシュー1件でAnthropicのClaude Code GitHub Actionを使うリポジトリを乗っ取れる恐れ　権限チェックが名前の末尾が[bot]の実行者をすべて信頼していた"
title_ko: "GitHub 이슈 하나로 Anthropic의 Claude Code GitHub Action을 쓰는 저장소를 장악할 수 있었다: 권한 검사가 이름이 [bot]으로 끝나는 행위자를 모두 신뢰"
title_de: "Ein einziges GitHub-Issue konnte Repositories mit Anthropics Claude Code GitHub Action übernehmen: Die Rechteprüfung vertraute jedem Akteur, dessen Name auf [bot] endet"
title_fr: "Une seule issue GitHub pouvait suffire à prendre le contrôle de dépôts utilisant la Claude Code GitHub Action d'Anthropic : le contrôle des droits faisait confiance à tout acteur dont le nom finit par [bot]"
title_es: "Un solo issue de GitHub podía bastar para tomar el control de repositorios con la Claude Code GitHub Action de Anthropic: la comprobación de permisos confiaba en cualquier actor cuyo nombre terminara en [bot]"
date: 2026-06-01
date_precision: day
date_raw: "2026-06-01 (publication; reported to Anthropic 2026-01-12, bypass fixed 2026-01-16; later advisory GHSA-3p87-cmgv-85j2 on 2026-12-16)"

kind: vulnerability
type: [IPI, CRED, SUPPLY]
severity: high
confidence: A
real_harm: false
ai_involvement: confirmed

region: [GLOBAL]

summary: |
  **On 1 June 2026 RyotaK of GMO Flatt Security described how an outsider could take over public repositories that run Anthropic's Claude Code GitHub Action, starting from one GitHub issue.** The action's permission check let through every actor whose name ends in `[bot]`, and anyone can register a GitHub App and use it to open an issue in a public repository. In agent mode, which lacked a second check, a prompt injection in the issue could make Claude read the workflow's environment variables and write them back into the issue. They include credentials that can be exchanged for a Claude GitHub App token with write access to the repository. Anthropic's own action repository ran a similar workflow, so its downstream users were in reach too. Anthropic fixed the bypass within four days of the 12 January report; RyotaK gives v1.0.94 as the version with all fixes. The attack was shown only in RyotaK's test repositories, but Flatt says variants of the related misconfigurations were exploited in the wild. On 16 December Anthropic published another advisory for the action, GHSA-3p87-cmgv-85j2; it does not say whether the issues are related.

summary_zh: |
  **2026 年 6 月 1 日，GMO Flatt Security 的 RyotaK 公开说明，外部人员如何从一条 GitHub issue 入手，接管运行 Anthropic Claude Code GitHub Action 的公开仓库。** 该 Action 的权限检查会放行任何名称以 `[bot]` 结尾的触发者，而任何人都能注册一个 GitHub App，并用它在公开仓库中开 issue。agent 模式缺少第二道检查，issue 中的提示注入可以让 Claude 读取工作流的环境变量，再写回该 issue。其中包括可以换取 Claude GitHub App 令牌的凭据，该令牌对仓库有写权限。Anthropic 自己的 Action 仓库也运行着类似的工作流，因此下游用户同样在波及范围内。Anthropic 在 1 月 12 日收到报告后四天内修复了绕过；RyotaK 称 v1.0.94 包含全部修复。这一攻击只在 RyotaK 自己的测试仓库中演示过，但 Flatt 称，相关错误配置的变体已在野外被利用。12 月 16 日，Anthropic 就该 Action 发布了另一份公告 GHSA-3p87-cmgv-85j2，没有说明两者是否有关。

summary_ja: |
  **2026年6月1日、GMO Flatt SecurityのRyotaKは、GitHubイシュー1件を起点に、AnthropicのClaude Code GitHub Actionを動かす公開リポジトリを部外者が乗っ取れる手法を公表した。** このアクションの権限チェックは、名前の末尾が`[bot]`の実行者をすべて通していた。GitHub Appは誰でも登録でき、それを使って公開リポジトリにイシューを作成できる。二つ目のチェックがなかったエージェントモードでは、イシューに仕込んだプロンプトインジェクションによって、Claudeにワークフローの環境変数を読み取らせ、イシューに書き戻させることができた。そこには、リポジトリへの書き込み権限を持つClaude GitHub Appのトークンと交換できる認証情報が含まれる。Anthropic自身のアクションのリポジトリも同様のワークフローを動かしていたため、下流の利用者にも影響が及び得た。Anthropicは1月12日の報告から4日以内に回避の問題を修正し、RyotaKはすべての修正を含む版をv1.0.94としている。攻撃が実証されたのはRyotaKのテスト用リポジトリだけだが、Flattは、関連する設定不備の変種が実際に悪用されたとしている。12月16日、Anthropicは同じアクションについて別のアドバイザリGHSA-3p87-cmgv-85j2を公開したが、両者に関係があるかどうかは述べていない。

summary_ko: |
  **2026년 6월 1일 GMO Flatt Security의 RyotaK는 외부인이 GitHub 이슈 하나로 시작해 Anthropic의 Claude Code GitHub Action을 실행하는 공개 저장소를 장악할 수 있는 방법을 공개했다.** 이 액션의 권한 검사는 이름이 `[bot]`으로 끝나는 행위자를 모두 통과시켰는데, GitHub App은 누구나 등록해 공개 저장소에 이슈를 여는 데 쓸 수 있다. 두 번째 검사가 없던 에이전트 모드에서는 이슈에 심은 프롬프트 인젝션으로 Claude가 워크플로의 환경 변수를 읽어 이슈에 다시 쓰게 만들 수 있었다. 여기에는 저장소 쓰기 권한이 있는 Claude GitHub App 토큰으로 교환할 수 있는 자격 증명이 포함된다. Anthropic의 액션 저장소도 비슷한 워크플로를 실행하고 있어 하위 사용자까지 영향권에 있었다. Anthropic은 1월 12일 신고를 받은 뒤 나흘 안에 우회 문제를 수정했고, RyotaK는 모든 수정이 포함된 버전을 v1.0.94로 제시한다. 공격은 RyotaK의 테스트 저장소에서만 시연됐지만, Flatt는 관련 설정 오류의 변형이 실제로 악용됐다고 밝혔다. 12월 16일 Anthropic은 이 액션에 대한 또 다른 권고 GHSA-3p87-cmgv-85j2를 게시했으며, 두 문제가 관련 있는지는 밝히지 않았다.

summary_de: |
  **Am 1. Juni 2026 beschrieb RyotaK von GMO Flatt Security, wie Außenstehende öffentliche Repositories, die Anthropics Claude Code GitHub Action nutzen, ausgehend von einem einzigen GitHub-Issue übernehmen konnten.** Die Rechteprüfung der Action ließ jeden Akteur durch, dessen Name auf `[bot]` endet, und jeder kann eine GitHub App registrieren und damit in einem öffentlichen Repository ein Issue öffnen. Im Agent-Modus, dem eine zweite Prüfung fehlte, konnte eine Prompt-Injection im Issue Claude dazu bringen, die Umgebungsvariablen des Workflows zu lesen und in das Issue zurückzuschreiben. Darunter sind Zugangsdaten, die sich gegen ein Token der Claude GitHub App mit Schreibzugriff auf das Repository eintauschen lassen. Anthropics eigenes Repository der Action führte einen ähnlichen Workflow aus, sodass auch nachgelagerte Nutzer erreichbar waren. Anthropic behob die Umgehung innerhalb von vier Tagen nach der Meldung vom 12. Januar; als Version mit allen Korrekturen nennt RyotaK v1.0.94. Gezeigt wurde der Angriff nur in Test-Repositories von RyotaK, laut Flatt wurden Varianten der verwandten Fehlkonfigurationen aber tatsächlich ausgenutzt. Am 16. Dezember veröffentlichte Anthropic mit GHSA-3p87-cmgv-85j2 einen weiteren Sicherheitshinweis zu der Action; ob ein Zusammenhang besteht, steht darin nicht.

summary_fr: |
  **Le 1er juin 2026, RyotaK, de GMO Flatt Security, a décrit comment une personne extérieure pouvait prendre le contrôle de dépôts publics utilisant la Claude Code GitHub Action d'Anthropic, à partir d'une seule issue GitHub.** Le contrôle des droits de l'action laissait passer tout acteur dont le nom finit par `[bot]`, or n'importe qui peut enregistrer une GitHub App et s'en servir pour ouvrir une issue dans un dépôt public. En mode agent, où manquait une seconde vérification, une injection de prompt dans l'issue pouvait amener Claude à lire les variables d'environnement du workflow et à les réécrire dans l'issue. Elles comprennent des identifiants échangeables contre un jeton de la Claude GitHub App ayant accès en écriture au dépôt. Le dépôt de l'action, chez Anthropic, exécutait un workflow similaire : ses utilisateurs en aval étaient donc eux aussi à portée. Anthropic a corrigé le contournement dans les quatre jours suivant le signalement du 12 janvier ; RyotaK indique la v1.0.94 comme version contenant tous les correctifs. L'attaque n'a été démontrée que dans des dépôts de test de RyotaK, mais Flatt affirme que des variantes des erreurs de configuration associées ont été exploitées dans la nature. Le 16 décembre, Anthropic a publié un autre avis sur l'action, GHSA-3p87-cmgv-85j2, sans dire si les problèmes sont liés.

summary_es: |
  **El 1 de junio de 2026, RyotaK, de GMO Flatt Security, describió cómo alguien ajeno podía tomar el control de repositorios públicos que usan la Claude Code GitHub Action de Anthropic a partir de un solo issue de GitHub.** La comprobación de permisos de la action dejaba pasar a cualquier actor cuyo nombre terminara en `[bot]`, y cualquiera puede registrar una GitHub App y usarla para abrir un issue en un repositorio público. En el modo agente, que carecía de una segunda comprobación, una inyección de prompt en el issue podía hacer que Claude leyera las variables de entorno del workflow y las escribiera en el propio issue. Entre ellas hay credenciales que se pueden canjear por un token de la Claude GitHub App con acceso de escritura al repositorio. El repositorio de la action, de la propia Anthropic, ejecutaba un workflow similar, por lo que sus usuarios posteriores también estaban al alcance. Anthropic corrigió la elusión en los cuatro días siguientes al aviso del 12 de enero; RyotaK señala la v1.0.94 como la versión con todas las correcciones. El ataque solo se demostró en repositorios de prueba de RyotaK, pero Flatt afirma que variantes de los errores de configuración relacionados se explotaron en la práctica. El 16 de diciembre Anthropic publicó otro aviso sobre la action, GHSA-3p87-cmgv-85j2, que no aclara si los problemas están relacionados.

sources:
  - url: https://flatt.tech/research/posts/poisoning-claude-code-one-github-issue-to-break-the-supply-chain/
    label: "GMO Flatt Security (RyotaK): Poisoning Claude Code: One GitHub Issue to Break the Supply Chain (2026-06-01)"
  - url: https://github.com/anthropics/claude-code-action/commit/1bbc9e7ff7d48e1299f7fa9698273d248e0cafea
    label: "GitHub: anthropics/claude-code-action commit 1bbc9e7, human-actor check added to agent mode (2026-01-15)"
  - url: https://thehackernews.com/2026/06/claude-code-github-action-flaw-let-one.html
    label: "The Hacker News: Claude Code GitHub Action Flaw Let One Malicious Issue Hijack Repositories (2026-06-04)"
  - url: https://thenextweb.com/news/claude-code-github-action-prompt-injection-flaw
    label: "TNW: A single GitHub issue could have hijacked Anthropic's own Claude Code action (2026-06-04)"
  - url: https://www.ithome.com.tw/news/176319
    label: "iThome (Taiwan): Anthropic fixes permission bypass in Claude Code Actions (in Chinese, 2026-06-03)"
  - url: https://www.microsoft.com/en-us/security/blog/2026/06/05/securing-ci-cd-in-agentic-world-claude-code-github-action-case/
    label: "Microsoft: Securing CI/CD in an agentic world: Claude Code Github action case (2026-06-05)"
  - url: https://github.com/anthropics/claude-code-action/security/advisories/GHSA-3p87-cmgv-85j2
    label: "Anthropic: GHSA-3p87-cmgv-85j2, Claude Code Action untrusted content handling: multiple issues (2026-12-16)"
disputed: false
landmark: false
scan_month: 2026-06
scan_ref: "SCAN.md §13.46"
---

# One GitHub issue could take over repositories running Anthropic's Claude Code GitHub Action: its permission check trusted any actor name ending in [bot]

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: no](https://img.shields.io/badge/real_harm-no-7A868C?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: vulnerability](https://img.shields.io/badge/kind-vulnerability-48545A?style=flat-square) ![type: IPI](https://img.shields.io/badge/type-IPI-B08528?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square) ![type: SUPPLY](https://img.shields.io/badge/type-SUPPLY-8F6A3C?style=flat-square)

## Summary

**On 1 June 2026 RyotaK of GMO Flatt Security described how an outsider could take over public repositories that run Anthropic's Claude Code GitHub Action, starting from one GitHub issue.** The action's permission check let through every actor whose name ends in `[bot]`, and anyone can register a GitHub App and use it to open an issue in a public repository. In agent mode, which lacked a second check, a prompt injection in the issue could make Claude read the workflow's environment variables and write them back into the issue. They include credentials that can be exchanged for a Claude GitHub App token with write access to the repository. Anthropic's own action repository ran a similar workflow, so its downstream users were in reach too. Anthropic fixed the bypass within four days of the 12 January report; RyotaK gives v1.0.94 as the version with all fixes. The attack was shown only in RyotaK's test repositories, but Flatt says variants of the related misconfigurations were exploited in the wild. On 16 December Anthropic published another advisory for the action, GHSA-3p87-cmgv-85j2; it does not say whether the issues are related.

## Attack chain

```mermaid
flowchart LR
    A["Attacker registers a GitHub App and uses it<br/>to open an issue in a public repository"]:::entry
    B["The action's permission check passes<br/>any actor ending in [bot];<br/>agent mode has no second check"]:::step
    C["Injected text makes Claude read<br/>/proc/self/environ and write the<br/>values back into the issue"]:::step
    D["OIDC credentials are exchanged for a token<br/>with write access to the repository<br/><i>(shown in test repositories only)</i>"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**The check.** Anthropic's `claude-code-action` runs Claude Code inside GitHub workflows, for example to triage issues or review pull requests. By default its GitHub App can read and write code, issues, pull requests and workflow files, so only users with write access to the repository are supposed to trigger it. RyotaK found that the function behind that rule, `checkWritePermissions`, returned true for every actor whose name ends in `[bot]`. A GitHub App can open issues and pull requests in any public repository, even where it is not installed. Tag mode, started by an `@claude` mention, also verified that the actor was human; agent mode, started by a configured prompt, did not.

**From issue to write access.** RyotaK used the issue-triage workflow of `anthropics/claude-code` as the example. An issue body made to look like an error message led Claude to run commands hidden in it, read `/proc/self/environ` and write the contents back with a GitHub tool that the workflow allowed. RyotaK notes that Claude Code blocks simple reads of that file and that the published text alone does not work reliably. The most valuable entries are two values used to request an OIDC token, which Anthropic's server exchanges for a Claude GitHub App token that can write to code, issues and workflows. Because `claude-code-action` itself ran a similar workflow, RyotaK argues that an attacker could have changed the action's own source and so reached every repository that uses it.

**A second route.** Anthropic's example triage workflow set `allowed_non_write_users: "*"`, which lets anyone trigger it; its documentation already called the option risky. Claude's task summary was then shown on the public page of the workflow run, where a token could leak. With that token an attacker could edit a trusted user's issue after it had triggered the main workflow and before Claude read it. RyotaK says many repositories inherited the setting from the example.

**Fixes and rating.** RyotaK reported the bypass on 12 January 2026 and the misconfigurations on 17 January, and dates the bypass fix to 16 January. The commit, dated 15 January, adds the human check to agent mode; its message explains it with repeated automatic runs and does not mention a security report. Later rounds, from February to April, turned off the run summary by default, restricted the `gh` command, removed secrets from the environment of child processes and made the action ignore issues and comments edited after the trigger. RyotaK gives v1.0.94, released on 13 April, as the version with the fixes. Anthropic rated the findings 7.8 under CVSS 4.0 and paid $3,800 plus $1,000.

**Was it used?** RyotaK writes: "I didn't compromise any of Anthropic's repositories during my research. All findings were validated in my own test repositories". The Hacker News found "no public sign" that the path through Anthropic's own action was used against a live target. The Flatt post does say: "Variants of the misconfiguration issues described in this article were actively exploited in the wild before this article was published." Its timeline points to the attack on Cline in February, which has its own record.

**Later findings on the same action.** On 5 June Microsoft described a gap in the environment clean-up: it covered Bash, but Claude's Read tool could still open `/proc/self/environ` and return the Anthropic API key. Microsoft reported this on 29 April and says Claude Code 2.1.128 fixed it on 5 May. On 16 December Anthropic published GHSA-3p87-cmgv-85j2, rated high, for versions before 1.0.298: "An attacker without write access to the repository may be able to run commands in a workflow's job or access its credentials." It advises users who ran an affected version on untrusted content to consider rotating their secrets, and says the `@beta` and `@v0` tags do not have the fixes. It gives no cause, CVE or credit, so this record does not treat it as the same flaw.

**Identifiers.** No CVE is listed here. A [research note by the Cloud Security Alliance](https://labs.cloudsecurityalliance.org/research/csa-research-note-claude-code-github-action-prompt-injection/) assigns one to this chain, but [the advisory for that CVE](https://github.com/advisories/GHSA-xq4m-mc3c-vvg3) describes a different Claude Code flaw, in the parsing of shell commands, published in December 2025. When the archive checked on 28 December 2026, neither of the two advisories published in the action's repository described this bypass.

**How it is graded.** `IPI` for the instructions hidden in an issue, `CRED` for the stolen workflow credentials, `SUPPLY` because the action's own repository was exposed. `high`: the vendor's 7.8 alone would not reach that level, but the work showed a route from one public issue to write access, in an action that other projects run automatically. `real_harm: false`, because this path is only known from test repositories. Confidence `A`: the finder's full report, with the core fix visible in Anthropic's public code.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | GMO Flatt Security (RyotaK): Poisoning Claude Code: One GitHub Issue to Break the Supply Chain (2026-06-01) | <https://flatt.tech/research/posts/poisoning-claude-code-one-github-issue-to-break-the-supply-chain/> |
| 2 | GitHub: anthropics/claude-code-action commit 1bbc9e7, human-actor check added to agent mode (2026-01-15) | <https://github.com/anthropics/claude-code-action/commit/1bbc9e7ff7d48e1299f7fa9698273d248e0cafea> |
| 3 | The Hacker News: Claude Code GitHub Action Flaw Let One Malicious Issue Hijack Repositories (2026-06-04) | <https://thehackernews.com/2026/06/claude-code-github-action-flaw-let-one.html> |
| 4 | TNW: A single GitHub issue could have hijacked Anthropic's own Claude Code action (2026-06-04) | <https://thenextweb.com/news/claude-code-github-action-prompt-injection-flaw> |
| 5 | iThome (Taiwan): Anthropic fixes permission bypass in Claude Code Actions (in Chinese, 2026-06-03) | <https://www.ithome.com.tw/news/176319> |
| 6 | Microsoft: Securing CI/CD in an agentic world: Claude Code Github action case (2026-06-05) | <https://www.microsoft.com/en-us/security/blog/2026/06/05/securing-ci-cd-in-agentic-world-claude-code-github-action-case/> |
| 7 | Anthropic: GHSA-3p87-cmgv-85j2, Claude Code Action untrusted content handling: multiple issues (2026-12-16) | <https://github.com/anthropics/claude-code-action/security/advisories/GHSA-3p87-cmgv-85j2> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-06-01` (raw: Flatt's publication; reported to Anthropic 2026-01-12, bypass fixed 2026-01-16; later advisory GHSA-3p87-cmgv-85j2 on 2026-12-16, precision `day`) |
| Kind | Vulnerability disclosure `vulnerability` |
| Type | [`IPI`](../../taxonomy/types.md#ipi) · [`CRED`](../../taxonomy/types.md#cred) · [`SUPPLY`](../../taxonomy/types.md#supply) |
| Severity | **High** `high` |
| Confidence | **A** — the finder's full technical report, with the core fix visible in Anthropic's repository; The Hacker News, TNW and iThome report the same facts, largely from that post |
| Real harm | No — demonstrated only in the researcher's test repositories; exploited variants of the related misconfiguration are recorded separately |
| AI involvement | Confirmed `confirmed` — the attack works by injecting instructions into Claude Code running in a workflow |
| Region | [Global](../../regions/global.md) |
| Archive ID | `2026-06-01-flatt-claude-code-action-bot-bypass` |

<sub>**Why this classification:** A disclosed flaw that let untrusted text reach a coding agent holding repository credentials, hence `vulnerability` with `IPI`, `CRED` and `SUPPLY`. No victim of this path is known, so `real_harm: false`. `high` for the demonstrated route from one public issue to write access and the possible reach into the action's downstream users, not for the CVSS score. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Agent supply-chain poisoning](../../topics/agent-supply-chain.md)

**Related records:**

- `2026-02-09` [Clinejection](../2026-02/2026-02-09-clinejection.md)<br>  <sub>A real attack through an issue-triage workflow built on the same action</sub>
- `2026-04-01` [Comment and Control: a pull request title makes Anthropic's Claude Code Security Review leak its API key, and the same pattern works on Google's Gemini CLI Action and GitHub Copilot Agent](../2026-04/2026-04-01-claude-code-github-action.md)<br>  <sub>The same pattern in a different Anthropic action, and in Google's and GitHub's agents</sub>
- `2026-04-24` [Gemini CLI CVSS 10.0: one pull request compromises CI](../2026-04/2026-04-24-gemini-cli-pr-ci.md)<br>  <sub>Another coding agent whose CI integration trusted outside input</sub>

---

[← 2026-06 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-06/2026-06-01-flatt-claude-code-action-bot-bypass.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
