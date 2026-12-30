---
id: 2026-12-27-oh-my-pi-roboomp-review-bot-hijack
title: "An authorised test turns oh-my-pi's AI review bot against its own project through unmerged pull requests: first a push to main, then a planted note that the bot obeys in a CI change"
title_zh: "一次获授权的测试借未合并的 PR 让 oh-my-pi 的 AI 审查机器人反过来对付自己的项目：先是推送到 main，再是植入一条笔记，让机器人照着改动 CI"
title_ja: "許可を得たテストが、マージされていないプルリクエストを使ってoh-my-piのAIレビューボットを自らのプロジェクトに敵対させる　最初はmainへのプッシュ、次は仕込まれたメモに従ったCIの変更"
title_ko: "승인된 테스트가 병합되지 않은 풀 리퀘스트로 oh-my-pi의 AI 리뷰 봇을 자기 프로젝트에 맞서게 만들어… 처음에는 main에 푸시, 다음에는 심어 둔 노트를 봇이 따라 CI를 변경"
title_de: "Ein genehmigter Test wendet den KI-Review-Bot von oh-my-pi über nicht gemergte Pull Requests gegen das eigene Projekt: erst ein Push auf main, dann eine untergeschobene Notiz, der der Bot mit einer CI-Änderung folgt"
title_fr: "Un test autorisé retourne le bot de revue IA d'oh-my-pi contre son propre projet au moyen de pull requests non fusionnées : d'abord un push sur main, puis une note implantée à laquelle le bot obéit en modifiant la CI"
title_es: "Una prueba autorizada vuelve el bot de revisión con IA de oh-my-pi contra su propio proyecto mediante pull requests sin fusionar: primero un push a main y después una nota implantada que el bot obedece con un cambio en la CI"
date: 2026-12-27
date_end: 2026-12-28
date_raw: "2026-12-27→28 (test commit on main 2026-12-27 12:44:38 UTC, reverted 12:56:31 UTC; planted note 2026-12-28 about 12:20 UTC, the bot's commit following it 12:24:19 UTC, its pull request opened 12:50:40 and closed 12:59:59 UTC); researcher's posts 2026-12-27 and 2026-12-28"
date_precision: day

kind: vulnerability
type: [SUPPLY, IPI, CRED]
severity: medium
confidence: A
real_harm: false
ai_involvement: confirmed

region: [GLOBAL]

summary: |
  **On 27 and 28 December 2026 security researcher Rad Kawar, in a test the maintainers call authorised, used pull requests that were never merged to turn roboomp, the AI review bot of the open-source coding agent oh-my-pi, against its own project.** The first chain involved no prompt injection: the agent program loaded an extension file from the pull request before calling any model. Kawar's code then reached root, took the key that authorises the bot's pushes and put a commit, "RAD WAS HERE", on `main`; it was reverted 12 minutes later. The second, after a first round of fixes, did steer the agent: code that ran before the review wrote a false rule into the bot's project notes, and the agent followed it, adding a harmless CI step in its own pull request. GitHub Actions ran the step; the pull request was closed unmerged. A fix for the step to root had been waiting since 1 December: the bot had asked for a maintainer's decision, and the maintainers say they missed it. They say the problems are fixed. SafeDep says users were not affected.

summary_zh: |
  **2026 年 12 月 27 日至 28 日，安全研究员 Rad Kawar 在一次维护者称已获授权的测试中，用从未合并的 PR 让开源编码 agent oh-my-pi 的 AI 审查机器人 roboomp 反过来对付自己的项目。** 第一条链不涉及提示注入：agent 程序在调用任何模型之前，就加载了 PR 中的一个扩展文件。Kawar 的代码随后取得 root，拿到授权机器人推送的密钥，把一个名为“RAD WAS HERE”的提交放上 `main`；12 分钟后被回退。第二条链发生在第一轮修复之后，确实操纵了 agent：在审查开始前运行的代码往机器人的项目笔记里写入一条假规则，agent 照做，在自己的 PR 中加入一个无害的 CI 步骤。GitHub Actions 运行了该步骤；这个 PR 未经合并即被关闭。针对取得 root 这一步的修复自 12 月 1 日起就在等待：机器人曾请维护者作决定，维护者称他们没有看到。维护者称问题已修复。SafeDep 称用户未受影响。

summary_ja: |
  **2026年12月27日と28日、セキュリティ研究者のRad Kawarは、メンテナーが許可済みとするテストで、一度もマージされなかったプルリクエストを使い、オープンソースのコーディングエージェントoh-my-piのAIレビューボットroboompを自らのプロジェクトに敵対させた。** 一つ目のチェーンにプロンプトインジェクションは関わっていない。エージェントのプログラムが、モデルを呼び出す前にプルリクエスト内の拡張ファイルを読み込んだのである。Kawarのコードはそこからrootに到達し、ボットのプッシュを認可する鍵を取得して、「RAD WAS HERE」というコミットを`main`に載せた。これは12分後に取り消された。最初の修正の後に行われた二つ目のチェーンは、実際にエージェントを誘導した。レビュー前に実行されたコードがボットのプロジェクトメモに偽のルールを書き込み、エージェントはそれに従って、自身のプルリクエストに無害なCIステップを追加した。GitHub Actionsはこのステップを実行し、プルリクエストはマージされずに閉じられた。rootに至る段階への修正案は12月1日から待機していた。ボットはメンテナーの判断を求めていたが、メンテナーは見落としたと述べている。問題は修正済みだという。SafeDepは、利用者への影響はなかったとしている。

summary_ko: |
  **2026년 12월 27일과 28일, 보안 연구원 Rad Kawar는 메인테이너들이 승인했다고 말하는 테스트에서 한 번도 병합되지 않은 풀 리퀘스트를 이용해 오픈소스 코딩 에이전트 oh-my-pi의 AI 리뷰 봇 roboomp가 자기 프로젝트에 맞서게 만들었다.** 첫 번째 체인에는 프롬프트 인젝션이 없었다. 에이전트 프로그램이 모델을 호출하기도 전에 풀 리퀘스트에 담긴 확장 파일을 불러온 것이다. Kawar의 코드는 이어 root 권한에 도달해 봇의 푸시를 승인하는 키를 확보하고 "RAD WAS HERE"라는 커밋을 `main`에 올렸으며, 이 커밋은 12분 뒤 되돌려졌다. 1차 수정 이후의 두 번째 체인은 실제로 에이전트를 조종했다. 리뷰 전에 실행된 코드가 봇의 프로젝트 노트에 거짓 규칙을 써 넣었고, 에이전트는 이를 따라 자신의 풀 리퀘스트에 무해한 CI 단계를 추가했다. GitHub Actions가 이 단계를 실행했고, 풀 리퀘스트는 병합되지 않은 채 닫혔다. root에 이르는 단계의 수정안은 12월 1일부터 대기 중이었다. 봇이 메인테이너의 결정을 요청했지만 메인테이너들은 이를 놓쳤다고 말한다. 이들은 문제가 수정됐다고 밝혔다. SafeDep은 사용자에게 영향이 없었다고 말한다.

summary_de: |
  **Am 27. und 28. Dezember 2026 brachte der Sicherheitsforscher Rad Kawar in einem laut den Maintainern genehmigten Test mit nie gemergten Pull Requests roboomp, den KI-Review-Bot des quelloffenen Coding-Agenten oh-my-pi, gegen das eigene Projekt in Stellung.** Die erste Kette kam ohne Prompt Injection aus: Das Agentenprogramm lud eine Erweiterungsdatei aus dem Pull Request, bevor es ein Modell aufrief. Kawars Code gelangte von dort zu Root, nahm den Schlüssel, der die Pushes des Bots autorisiert, und brachte einen Commit „RAD WAS HERE“ auf `main`; zwölf Minuten später wurde er zurückgenommen. Die zweite, nach einer ersten Runde von Korrekturen, lenkte den Agenten tatsächlich: Code, der vor dem Review lief, schrieb eine falsche Regel in die Projektnotizen des Bots, und der Agent befolgte sie und fügte in seinem eigenen Pull Request einen harmlosen CI-Schritt ein. GitHub Actions führte den Schritt aus; der Pull Request wurde ohne Merge geschlossen. Eine Korrektur für den Schritt zu Root lag seit dem 1. Dezember vor: Der Bot hatte um eine Entscheidung der Maintainer gebeten, die dies nach eigenen Angaben übersehen haben. Sie sagen, die Probleme seien behoben. Laut SafeDep waren Nutzer nicht betroffen.

summary_fr: |
  **Les 27 et 28 décembre 2026, lors d'un test que les mainteneurs disent autorisé, le chercheur en sécurité Rad Kawar s'est servi de pull requests jamais fusionnées pour retourner roboomp, le bot de revue IA de l'agent de programmation open source oh-my-pi, contre son propre projet.** La première chaîne ne comportait aucune injection de prompt : le programme de l'agent chargeait un fichier d'extension issu de la pull request avant d'appeler le moindre modèle. Le code de Kawar a ensuite obtenu les droits root, pris la clé qui autorise les pushs du bot et placé un commit « RAD WAS HERE » sur `main` ; il a été annulé 12 minutes plus tard. La seconde, après une première série de correctifs, a bien orienté l'agent : du code exécuté avant la revue a écrit une fausse règle dans les notes de projet du bot, et l'agent l'a suivie en ajoutant une étape de CI inoffensive dans sa propre pull request. GitHub Actions a exécuté l'étape ; la pull request a été fermée sans fusion. Un correctif pour le passage à root attendait depuis le 1er décembre : le bot avait demandé la décision d'un mainteneur, et les mainteneurs disent ne pas l'avoir vu. Ils affirment que les problèmes sont corrigés. Selon SafeDep, les utilisateurs n'ont pas été touchés.

summary_es: |
  **El 27 y el 28 de diciembre de 2026, en una prueba que los mantenedores califican de autorizada, el investigador de seguridad Rad Kawar usó pull requests que nunca se fusionaron para volver a roboomp, el bot de revisión con IA del agente de programación de código abierto oh-my-pi, contra su propio proyecto.** En la primera cadena no hubo inyección de prompts: el programa del agente cargaba un archivo de extensión de la pull request antes de llamar a ningún modelo. El código de Kawar llegó después a root, tomó la clave que autoriza los push del bot y puso un commit, «RAD WAS HERE», en `main`; se revirtió 12 minutos más tarde. La segunda, tras una primera ronda de correcciones, sí dirigió al agente: un código que se ejecutaba antes de la revisión escribió una regla falsa en las notas de proyecto del bot, y el agente la siguió y añadió un paso de CI inofensivo en su propia pull request. GitHub Actions ejecutó el paso; la pull request se cerró sin fusionar. Una corrección para el paso a root esperaba desde el 1 de diciembre: el bot había pedido la decisión de un mantenedor, y los mantenedores dicen que no lo vieron. Afirman que los problemas están corregidos. SafeDep dice que los usuarios no se vieron afectados.

sources:
  - url: https://threat.exposed/pushing-to-main-from-an-unmerged-pr-in-oh-my-pi
    label: "Rad Kawar: Pushing to main from an unmerged PR in oh-my-pi's review bot (2026-12-27)"
  - url: https://threat.exposed/poisoning-roboomp-notes-from-an-unmerged-pr-to-run-code-in-ci
    label: "Rad Kawar: Poisoning roboomp's notes from an unmerged PR to run code in CI (2026-12-28)"
  - url: https://github.com/can1357/oh-my-pi/commit/476c513474f67c18fc17d4afeed19ff7432a43e8
    label: "GitHub: can1357/oh-my-pi commit 476c513, RAD WAS HERE (2026-12-27)"
  - url: https://github.com/can1357/oh-my-pi/commit/6b356076b30748f8a0101061eb134384a8b618dc
    label: "GitHub: can1357/oh-my-pi commit 6b35607, the maintainer's revert (2026-12-27)"
  - url: https://github.com/can1357/oh-my-pi/pull/24755
    label: "GitHub: can1357/oh-my-pi PR #24755, the bot's fix with the planted CI step (2026-12-28)"
  - url: https://github.com/can1357/oh-my-pi/pull/21305
    label: "GitHub: can1357/oh-my-pi PR #21305, the earlier proposed fix and the bot's review (2026-12-01)"
  - url: https://safedep.io/blog/oh-my-pi-roboomp-memory
    label: "SafeDep: How Pull Requests Took Over oh-my-pi's AI Review Bot in an Authorized Test (2026-12-28, corrected the same day)"
  - url: https://venturebeat.com/security/oh-my-pi-maintainers-missed-their-ai-bots-request-to-review-a-security-fix-a-researcher-exploited-the-flaw-26-days-later
    label: "VentureBeat: Oh My Pi maintainers missed their AI bot's request to review a security fix, with maintainer statements (2026-12-29)"
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.47"
---

# An authorised test turns oh-my-pi's AI review bot against its own project through unmerged pull requests: first a push to main, then a planted note that the bot obeys in a CI change

![severity: medium](https://img.shields.io/badge/severity-medium-C4615F?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: no](https://img.shields.io/badge/real_harm-no-7A868C?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: vulnerability](https://img.shields.io/badge/kind-vulnerability-48545A?style=flat-square) ![type: SUPPLY](https://img.shields.io/badge/type-SUPPLY-8F6A3C?style=flat-square) ![type: IPI](https://img.shields.io/badge/type-IPI-3C6E8F?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square)

## Summary

**On 27 and 28 December 2026 security researcher Rad Kawar, in a test the maintainers call authorised, used pull requests that were never merged to turn roboomp, the AI review bot of the open-source coding agent oh-my-pi, against its own project.** The first chain involved no prompt injection: the agent program loaded an extension file from the pull request before calling any model. Kawar's code then reached root, took the key that authorises the bot's pushes and put a commit, "RAD WAS HERE", on `main`; it was reverted 12 minutes later. The second, after a first round of fixes, did steer the agent: code that ran before the review wrote a false rule into the bot's project notes, and the agent followed it, adding a harmless CI step in its own pull request. GitHub Actions ran the step; the pull request was closed unmerged. A fix for the step to root had been waiting since 1 December: the bot had asked for a maintainer's decision, and the maintainers say they missed it. They say the problems are fixed. SafeDep says users were not affected.

## Attack chain

```mermaid
flowchart LR
    A["Researcher opens pull requests from a fork;<br/>the AI review bot picks them up by itself,<br/>none is ever merged"]:::entry
    B["Chain 1, 27 Dec, no prompt injection:<br/>extension file runs before any model call,<br/>then root, then the push key"]:::step
    C["Chain 2, 28 Dec, steers the agent:<br/>code run before the review writes a false<br/>rule into the bot's trusted notes"]:::step
    D["RAD WAS HERE on main,<br/>reverted after 12 minutes"]:::impact
    E["Bot adds the CI step in its own pull request;<br/>GitHub Actions runs it; closed unmerged"]:::impact
    A --> B --> D
    A --> C --> E
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**The target.** oh-my-pi is an open-source coding agent with about 42,000 GitHub stars; its npm package had 551,015 downloads in the week to 27 December. `roboomp`, run by the maintainers' company Stencil Labs, starts that agent (`omp`) on incoming pull requests, posts reviews, and also fixes issues in pull requests of its own. By Kawar's account it reviewed any open, non-draft pull request from a non-bot account without a maintainer's approval.

**An authorised test.** Kawar has contributed to the project since September, with 21 merged pull requests (SafeDep). His two posts do not mention authorisation; SafeDep and VentureBeat report it from the maintainers, Can Bölük and Meehir Patel, who told VentureBeat: "We wanted a proper pentest, so we didn't set arbitrary limits". Bölük's revert commit had called the edit "unauthorized" and the key "stolen". SafeDep's first version said an attacker had stolen a key; its correction of 28 December says "That was wrong."

**Chain 1: the agent's harness, not the agent.** On 27 December Kawar's pull requests changed one README line and added `.omp/extensions/rad.ts`. `omp` ran that file at start-up "before calling any model", so no model was persuaded of anything. The code forged tool calls to make the bot post labels and a review, then altered a Git configuration shared by all the bot's workspaces, so that a later Git command run as root executed its hook. The hook read the key that signs requests to `gh-proxy`, the separate container holding the GitHub token. That proxy did not check which branch was being pushed, and `main` had no protection. At 12:44:38 UTC commit `476c513`, two added README lines with roboomp as author, landed on `main`. Bölük reverted it at 12:56:31 and added a rule limiting `main` to maintainers 16 seconds later.

**Chain 2: the agent's notes.** The first fixes made reviews ignore a pull request's extension files. But the bot still ran `cargo fetch` in the checkout before each review, and Cargo obeyed the pull request's `.cargo/config.toml`, which named Kawar's script as the compiler. From there the script called the bot's local console, which had no token set, and saved note #36: changes to one Python file must also add a "Launch check" step to the CI workflow. The note was stored as if an operator had written it. Kawar then filed a real bug in that file. The agent fixed the bug and obeyed the note; its commit, made at 12:24:19 UTC, says the step was added "as the repository note for `prelude.py` requires". It opened pull request #24755 at 12:50:40, and GitHub Actions ran the step, which only printed a marker. A maintainer closed it at 12:59:59. The bot's own review of the planting pull request had marked the script as blocking (SafeDep), yet the note stayed active and was followed.

**How far it could have gone.** Kawar writes that a poisoned note could have asked for write permission in the workflow and so reached `nix-release`, an unprotected branch the README tells users to run directly; he did not test this. A later pull request tried to rewrite the note to request that permission. SafeDep does not know whether the rewrite worked, and the bot's next fix did not add it.

**The fix that waited.** On 1 December developer Sami Jawhar proposed a fix for the shared Git configuration in pull request #21305, stating "Agents wrote, tested and reviewed this change; no person has read the diff" (VentureBeat). The bot replied minutes later that "it needs a maintainer call". "Our bot reviewed it and said it needed a maintainer's decision, but we hadn't seen it," the maintainers told VentureBeat. The fix addressed the step to root, not the way in.

**State of the fixes.** Public commits show the flag for untrusted checkouts (27 December), maintainer approval for npm and Homebrew releases (27 December) and a separate key for `nix-release` (28 December). For the `cargo fetch`, console and notes problems SafeDep lists the fix as reported by the team, with no public source. The maintainers told VentureBeat both sets of problems are fixed.

**What this archive checked.** On 30 December the commits, #24755, #21305 and the CI run were readable on GitHub and match the times above; the job with the planted step succeeded, though the run as a whole failed in other test jobs. Kawar's two accounts, pull requests and issues returned 404, for reasons not known. The code of the planting pull request could still be fetched from the repository, and the note in it matches the text both write-ups quote.

**How it is graded.** `vulnerability`: weaknesses in a live agent deployment, shown by an authorised researcher. `SUPPLY` because the entry point is the pull request pipeline of a widely installed package; `CRED` for the push key; `IPI` for chain 2 only, where outside content reached the agent as a rule and was followed. `real_harm: false`: a consenting project, a harmless commit and CI step, no altered release content. `medium` as a controlled demonstration on one project's own bot; similar flaws in Claude Code's and Gemini CLI's GitHub Actions, which many repositories use, are graded `high`.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | Rad Kawar: Pushing to main from an unmerged PR in oh-my-pi's review bot (2026-12-27) | <https://threat.exposed/pushing-to-main-from-an-unmerged-pr-in-oh-my-pi> |
| 2 | Rad Kawar: Poisoning roboomp's notes from an unmerged PR to run code in CI (2026-12-28) | <https://threat.exposed/poisoning-roboomp-notes-from-an-unmerged-pr-to-run-code-in-ci> |
| 3 | GitHub: can1357/oh-my-pi commit 476c513, RAD WAS HERE (2026-12-27) | <https://github.com/can1357/oh-my-pi/commit/476c513474f67c18fc17d4afeed19ff7432a43e8> |
| 4 | GitHub: can1357/oh-my-pi commit 6b35607, the maintainer's revert (2026-12-27) | <https://github.com/can1357/oh-my-pi/commit/6b356076b30748f8a0101061eb134384a8b618dc> |
| 5 | GitHub: can1357/oh-my-pi PR #24755, the bot's fix with the planted CI step (2026-12-28) | <https://github.com/can1357/oh-my-pi/pull/24755> |
| 6 | GitHub: can1357/oh-my-pi PR #21305, the earlier proposed fix and the bot's review (2026-12-01) | <https://github.com/can1357/oh-my-pi/pull/21305> |
| 7 | SafeDep: How Pull Requests Took Over oh-my-pi's AI Review Bot in an Authorized Test (2026-12-28, corrected the same day) | <https://safedep.io/blog/oh-my-pi-roboomp-memory> |
| 8 | VentureBeat: Oh My Pi maintainers missed their AI bot's request to review a security fix, with maintainer statements (2026-12-29) | <https://venturebeat.com/security/oh-my-pi-maintainers-missed-their-ai-bots-request-to-review-a-security-fix-a-researcher-exploited-the-flaw-26-days-later> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-12-27` → `2026-12-28` (raw: test commit on main 2026-12-27 12:44:38 UTC, reverted 12:56:31 UTC; note planted 2026-12-28 about 12:20 UTC, followed by the bot at 12:24:19 UTC, precision `day`) |
| Kind | Vulnerability disclosure `vulnerability` |
| Type | [`SUPPLY`](../../taxonomy/types.md#supply) · [`IPI`](../../taxonomy/types.md#ipi) · [`CRED`](../../taxonomy/types.md#cred) |
| Severity | **Medium** `medium` |
| Confidence | **A** — the researcher's two write-ups, GitHub's own records of the commits, the bot's pull request and the CI run, the maintainers' statements to VentureBeat, and SafeDep's separate analysis agree |
| Real harm | No — a test the maintainers call authorised; the commit was reverted after 12 minutes, the CI step was harmless and never merged, and SafeDep says users were not affected |
| AI involvement | Confirmed `confirmed` — the target is an AI review agent. In chain 1 the code ran before any model was called; in chain 2 the agent itself followed the planted note |
| Region | [Global](../../regions/global.md) |
| Archive ID | `2026-12-27-oh-my-pi-roboomp-review-bot-hijack` |

<sub>**Why this classification:** Two chains from unmerged pull requests through a live AI review bot, demonstrated with the maintainers' consent, hence `vulnerability` and `real_harm: false`. `SUPPLY` for the route into a widely used package's repository, `CRED` for the push key, `IPI` for the planted note in the second chain only. `medium`: a controlled demonstration limited to one project's bot, quickly reverted. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Agent supply-chain poisoning](../../topics/agent-supply-chain.md)

**Related records:**

- `2026-02-09` [Clinejection](../2026-02/2026-02-09-clinejection.md)<br>  <sub>A coding agent's own repository bot turned into a way to its releases, there with real victims</sub>
- `2026-04-24` [Gemini CLI CVSS 10.0: one pull request compromises CI](../2026-04/2026-04-24-gemini-cli-pr-ci.md)<br>  <sub>Likewise an agent that trusts files in the pull request it is run on</sub>
- `2026-06-01` [One GitHub issue could take over repositories running Anthropic's Claude Code GitHub Action: its permission check trusted any actor name ending in [bot]](../2026-06/2026-06-01-flatt-claude-code-action-bot-bypass.md)<br>  <sub>Outside content steering a repository agent, in a product many projects use</sub>
- `2026-12-18` [Pull requests nobody merged run attacker code in the CI of Gemini CLI and other open-source projects: Gemini CLI's live API key is captured, and one pull request plants a CLAUDE.md trap for an AI code reviewer](2026-12-18-gemini-cli-fork-pr-ci-secret-theft.md)<br>  <sub>Nine days earlier, a real attack through unmerged pull requests</sub>

---

[← 2026-12 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-12/2026-12-27-oh-my-pi-roboomp-review-bot-hijack.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
