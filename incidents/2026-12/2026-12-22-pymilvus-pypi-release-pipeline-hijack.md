---
id: 2026-12-22-pymilvus-pypi-release-pipeline-hijack
title: "Hijacked merge bot publishes pymilvus 3.0.6 to PyPI through the project's own release pipeline with a stealer aimed at Claude Code, Codex, Gemini, OpenCode and OpenClaw credentials; a bug stops it before it sends anything"
title_zh: "被劫持的合并机器人经项目自己的发布流水线把 pymilvus 3.0.6 推上 PyPI，内含针对 Claude Code、Codex、Gemini、OpenCode 和 OpenClaw 凭据的窃取器，但因代码缺陷在发送前就崩溃"
title_ja: "乗っ取られたマージボットが、プロジェクト自身のリリースパイプラインを通じてpymilvus 3.0.6をPyPIに公開。Claude Code、Codex、Gemini、OpenCode、OpenClawの認証情報を狙うスティーラーを含むが、バグにより送信前に停止"
title_ko: "탈취된 병합 봇이 프로젝트 자체 릴리스 파이프라인으로 pymilvus 3.0.6을 PyPI에 게시, Claude Code·Codex·Gemini·OpenCode·OpenClaw 자격 증명을 노린 스틸러를 담았으나 버그로 전송 전에 중단"
title_de: "Gekaperter Merge-Bot veröffentlicht pymilvus 3.0.6 über die eigene Release-Pipeline des Projekts auf PyPI, mit einem Stealer für Zugangsdaten von Claude Code, Codex, Gemini, OpenCode und OpenClaw; ein Fehler stoppt ihn vor dem Senden"
title_fr: "Un bot de fusion détourné publie pymilvus 3.0.6 sur PyPI par le propre pipeline de publication du projet, avec un voleur visant les identifiants de Claude Code, Codex, Gemini, OpenCode et OpenClaw ; un bug l'arrête avant tout envoi"
title_es: "Un bot de fusión secuestrado publica pymilvus 3.0.6 en PyPI mediante el propio flujo de publicación del proyecto, con un ladrón de credenciales de Claude Code, Codex, Gemini, OpenCode y OpenClaw; un error lo detiene antes de enviar nada"
date: 2026-12-22
date_raw: "2026-12-22 (trial pull request 07:02 UTC, malicious push to master 07:06 UTC, TestPyPI 3.1.0rc122 07:07 UTC, PyPI 3.0.6 07:24 UTC, source reverted 07:25 UTC, reported 07:41 UTC, 3.0.6 removed between 07:50 and 07:59 UTC, removal of both confirmed 08:02 UTC); clean 3.0.7 on PyPI 2026-12-23 04:18 UTC"
date_precision: day

kind: incident
type: [SUPPLY, CRED]
severity: high
confidence: A
real_harm: false
ai_involvement: confirmed

region: [GLOBAL]

summary: |
  **On 22 December 2026 someone using `sre-ci-robot`, the Milvus project's merge bot, pushed a credential stealer straight to the `master` branch of pymilvus, the official Python client for the Milvus vector database, and the project's own release workflow published it to PyPI as version 3.0.6 at 07:24 UTC.** The 163 added lines run on `import pymilvus` and are written to collect environment variables, cloud, Git and shell secrets, and the credentials and configuration of AI coding agents and tools: Claude Code, Codex, OpenAI, Gemini, OpenCode and OpenClaw. A coding error makes them crash while still collecting files, so nothing is sent: Upwind, which reported the compromise, saw 0 sends in 120 sandbox runs, and SafeDep and JFrog reproduced the fault separately. PyPI dropped the release between 07:50 and 07:59 UTC, after roughly half an hour; a twin build on TestPyPI, 3.1.0rc122, was gone by 08:02. pymilvus has about 3.3 million downloads a month across all versions; no count for 3.0.6 and no victim has been published. The maintainers rotated the bot's credentials, put PyPI releases behind manual approval and released a clean 3.0.7 on 23 December. How the attacker got control of the bot account is not known. The AI element is the target list and the place of the package in AI applications: no source says an AI carried out the attack. Snyk says its speed fits "automated, and plausibly AI-assisted, tooling" but that the public record cannot prove it either way.

summary_zh: |
  **2026 年 12 月 22 日，有人用 Milvus 项目的合并机器人账号 `sre-ci-robot`，把一段凭据窃取代码直接推入 pymilvus（Milvus 向量数据库的官方 Python 客户端）的 `master` 分支，项目自己的发布工作流随即于 07:24 UTC 把它作为 3.0.6 版发布到 PyPI。** 新增的 163 行代码在 `import pymilvus` 时运行，意在收集环境变量，云、Git 和 shell 中的机密，以及 AI 编码 agent 和工具的凭据与配置：Claude Code、Codex、OpenAI、Gemini、OpenCode 和 OpenClaw。一处编码错误让它在收集文件时就崩溃，所以什么也没有发出：报告此事的 Upwind 在 120 次沙箱运行中看到 0 次发送，SafeDep 和 JFrog 也分别复现了这一故障。PyPI 在 07:50 至 07:59 UTC 之间下架了该版本，前后约半小时；TestPyPI 上的同款构建 3.1.0rc122 也在 08:02 前移除。pymilvus 所有版本合计每月约 330 万次下载；3.0.6 的下载数没有公布，也没有公布任何受害者。维护者轮换了机器人账号的凭据，把 PyPI 发布改为须人工批准，并于 12 月 23 日发布了干净的 3.0.7。攻击者如何控制该机器人账号，目前不清楚。本事件的 AI 要素在于窃取目标清单，以及该包在 AI 应用中的位置：没有来源称攻击由 AI 实施。Snyk 说其速度符合“自动化、并且可能有 AI 辅助的工具”的特征，但公开记录无法证明是或不是。

summary_ja: |
  **2026年12月22日、何者かがMilvusプロジェクトのマージボット`sre-ci-robot`を使い、Milvusベクトルデータベースの公式Pythonクライアントであるpymilvusの`master`ブランチに認証情報スティーラーを直接プッシュし、プロジェクト自身のリリースワークフローが07:24 UTCにそれをバージョン3.0.6としてPyPIに公開した。** 追加された163行は`import pymilvus`の時点で動き、環境変数、クラウド・Git・シェルの秘密情報に加え、AIコーディングエージェントやツール（Claude Code、Codex、OpenAI、Gemini、OpenCode、OpenClaw）の認証情報と設定を集めるように書かれている。しかしコードの誤りによりファイル収集の途中でクラッシュするため、何も送信されない。侵害を報告したUpwindは120回のサンドボックス実行で送信0回を確認し、SafeDepとJFrogもそれぞれ不具合を再現した。PyPIは07:50から07:59 UTCの間、公開から約30分でこのリリースを取り下げ、TestPyPIにあった同じ内容のビルド3.1.0rc122も08:02までに削除された。pymilvusの全バージョン合計のダウンロード数は月約330万回だが、3.0.6の数も被害者も公表されていない。メンテナーはボットの認証情報を更新し、PyPIへの公開を手動承認制にし、12月23日にクリーンな3.0.7を公開した。攻撃者がボットのアカウントをどう掌握したかは不明である。AIに関わる要素は、狙われた対象の一覧と、このパッケージがAIアプリケーションで占める位置にある。AIが攻撃を実行したとする情報源はない。Snykは、その速さが「自動化された、AIの支援を受けた可能性もあるツール」に合致するとしつつ、公開記録からはどちらとも証明できないと述べている。

summary_ko: |
  **2026년 12월 22일 누군가가 Milvus 프로젝트의 병합 봇 `sre-ci-robot`을 이용해 Milvus 벡터 데이터베이스의 공식 Python 클라이언트인 pymilvus의 `master` 브랜치에 자격 증명 스틸러를 직접 푸시했고, 프로젝트 자체 릴리스 워크플로가 07:24 UTC에 이를 3.0.6 버전으로 PyPI에 게시했다.** 추가된 163줄은 `import pymilvus` 시점에 실행되며, 환경 변수와 클라우드·Git·셸의 비밀 정보, 그리고 AI 코딩 에이전트와 도구(Claude Code, Codex, OpenAI, Gemini, OpenCode, OpenClaw)의 자격 증명과 설정을 수집하도록 작성됐다. 그러나 코딩 오류로 파일을 수집하는 도중에 멈추기 때문에 아무것도 전송되지 않는다. 침해를 신고한 Upwind는 샌드박스 실행 120회에서 전송 0회를 확인했고, SafeDep과 JFrog도 각각 이 결함을 재현했다. PyPI는 약 30분 만인 07:50~07:59 UTC 사이에 이 릴리스를 내렸고, TestPyPI에 올라간 같은 내용의 빌드 3.1.0rc122도 08:02까지 삭제됐다. pymilvus는 모든 버전을 합쳐 월 약 330만 회 다운로드되지만, 3.0.6의 수치나 피해자는 공개되지 않았다. 유지관리자들은 봇의 자격 증명을 교체하고 PyPI 릴리스에 수동 승인을 요구하도록 했으며 12월 23일 깨끗한 3.0.7을 내놓았다. 공격자가 봇 계정을 어떻게 장악했는지는 알려지지 않았다. AI 요소는 수집 대상 목록과 이 패키지가 AI 애플리케이션에서 차지하는 위치에 있다. AI가 공격을 수행했다고 말하는 출처는 없다. Snyk은 그 속도가 '자동화되고 AI의 도움을 받았을 가능성도 있는 도구'에 부합한다면서도 공개 기록으로는 어느 쪽도 증명할 수 없다고 했다.

summary_de: |
  **Am 22. Dezember 2026 schob jemand über `sre-ci-robot`, den Merge-Bot des Milvus-Projekts, einen Credential-Stealer direkt in den `master`-Branch von pymilvus, dem offiziellen Python-Client der Vektordatenbank Milvus, und der eigene Release-Workflow des Projekts veröffentlichte ihn um 07:24 UTC als Version 3.0.6 auf PyPI.** Die 163 hinzugefügten Zeilen laufen bei `import pymilvus` und sollen Umgebungsvariablen, Cloud-, Git- und Shell-Geheimnisse sowie Zugangsdaten und Konfiguration von KI-Coding-Agenten und -Werkzeugen sammeln: Claude Code, Codex, OpenAI, Gemini, OpenCode und OpenClaw. Ein Programmierfehler lässt sie noch beim Sammeln der Dateien abstürzen, sodass nichts gesendet wird: Upwind, das die Kompromittierung meldete, sah bei 120 Sandbox-Läufen 0 Übertragungen, und SafeDep und JFrog reproduzierten den Fehler unabhängig voneinander. PyPI entfernte das Release zwischen 07:50 und 07:59 UTC, nach rund einer halben Stunde; ein gleicher Build auf TestPyPI, 3.1.0rc122, war bis 08:02 verschwunden. pymilvus kommt über alle Versionen auf rund 3,3 Millionen Downloads im Monat; weder eine Zahl für 3.0.6 noch ein Opfer wurde veröffentlicht. Die Maintainer tauschten die Zugangsdaten des Bots aus, machten PyPI-Releases von einer manuellen Freigabe abhängig und veröffentlichten am 23. Dezember ein sauberes 3.0.7. Wie der Angreifer die Kontrolle über das Bot-Konto erlangte, ist nicht bekannt. Der KI-Bezug liegt in der Zielliste und der Rolle des Pakets in KI-Anwendungen: Keine Quelle sagt, dass eine KI den Angriff ausführte. Snyk meint, das Tempo passe zu „automatisierten und plausibel KI-gestützten Werkzeugen“, die öffentlichen Daten könnten es aber weder belegen noch widerlegen.

summary_fr: |
  **Le 22 décembre 2026, une personne utilisant `sre-ci-robot`, le bot de fusion du projet Milvus, a poussé un voleur d'identifiants directement sur la branche `master` de pymilvus, le client Python officiel de la base de données vectorielle Milvus, et le propre workflow de publication du projet l'a publié sur PyPI en version 3.0.6 à 07 h 24 UTC.** Les 163 lignes ajoutées s'exécutent à l'instruction `import pymilvus` et sont écrites pour collecter les variables d'environnement, les secrets cloud, Git et shell, ainsi que les identifiants et la configuration d'agents et d'outils de codage IA : Claude Code, Codex, OpenAI, Gemini, OpenCode et OpenClaw. Une erreur de code les fait planter pendant la collecte des fichiers, si bien que rien n'est envoyé : Upwind, qui a signalé la compromission, a constaté 0 envoi sur 120 exécutions en bac à sable, et SafeDep et JFrog ont chacun reproduit le défaut. PyPI a retiré la version entre 07 h 50 et 07 h 59 UTC, après environ une demi-heure ; une version jumelle sur TestPyPI, 3.1.0rc122, avait disparu à 08 h 02. pymilvus totalise environ 3,3 millions de téléchargements par mois, toutes versions confondues ; aucun chiffre pour 3.0.6 ni aucune victime n'ont été publiés. Les mainteneurs ont renouvelé les identifiants du bot, soumis les publications PyPI à une approbation manuelle et publié une version saine, 3.0.7, le 23 décembre. On ignore comment l'attaquant a pris le contrôle du compte du bot. L'élément IA tient à la liste des cibles et à la place du paquet dans les applications d'IA : aucune source ne dit qu'une IA a mené l'attaque. Snyk estime que sa rapidité correspond à des « outils automatisés, et plausiblement assistés par IA », mais que les données publiques ne permettent de le prouver ni dans un sens ni dans l'autre.

summary_es: |
  **El 22 de diciembre de 2026, alguien que usaba `sre-ci-robot`, el bot de fusión del proyecto Milvus, subió un ladrón de credenciales directamente a la rama `master` de pymilvus, el cliente oficial de Python de la base de datos vectorial Milvus, y el propio flujo de publicación del proyecto lo publicó en PyPI como versión 3.0.6 a las 07:24 UTC.** Las 163 líneas añadidas se ejecutan con `import pymilvus` y están escritas para recopilar variables de entorno, secretos de nube, Git y shell, y las credenciales y la configuración de agentes y herramientas de programación con IA: Claude Code, Codex, OpenAI, Gemini, OpenCode y OpenClaw. Un error de programación hace que fallen mientras aún recopilan archivos, de modo que no se envía nada: Upwind, que notificó el compromiso, vio 0 envíos en 120 ejecuciones en sandbox, y SafeDep y JFrog reprodujeron el fallo por separado. PyPI retiró la versión entre las 07:50 y las 07:59 UTC, tras una media hora; una compilación gemela en TestPyPI, 3.1.0rc122, ya no estaba a las 08:02. pymilvus tiene unos 3,3 millones de descargas al mes sumando todas las versiones; no se ha publicado una cifra para 3.0.6 ni ninguna víctima. Los mantenedores rotaron las credenciales del bot, sometieron las publicaciones en PyPI a aprobación manual y publicaron una versión limpia, 3.0.7, el 23 de diciembre. No se sabe cómo obtuvo el atacante el control de la cuenta del bot. El elemento de IA está en la lista de objetivos y en el lugar que ocupa el paquete en las aplicaciones de IA: ninguna fuente dice que una IA llevara a cabo el ataque. Snyk afirma que su velocidad encaja con «herramientas automatizadas y plausiblemente asistidas por IA», pero que los datos públicos no permiten demostrarlo en un sentido ni en otro.

sources:
  - url: https://github.com/milvus-io/pymilvus/releases/tag/v3.0.7
    label: "PyMilvus maintainers: v3.0.7 security release notes with incident timeline (2026-12-23)"
  - url: https://github.com/milvus-io/pymilvus/issues/4037
    label: "GitHub issue #4037 (Upwind's report and bug analysis, maintainer confirmations, 2026-12-22 to 2026-12-23)"
  - url: https://www.endorlabs.com/learn/pymilvus-3-0-6-a-credential-stealer-reached-pypi-through-the-projects-own-merge-bot-and-release-workflow
    label: "Endor Labs: bot activity, release gates and what the crash leaves unread (2026-12-22)"
  - url: https://safedep.io/blog/pymilvus-pypi-compromise
    label: "SafeDep: timeline and separate reproduction of the crash (2026-12-22)"
  - url: https://www.stepsecurity.io/blog/pymilvus-compromised-pypi-3-0-6-credential-stealer
    label: "StepSecurity: timeline and the two bugs (2026-12-22)"
  - url: https://research.jfrog.com/post/pymilvus-pypi-compromise/
    label: "JFrog Security Research: payload and target list (2026-12-22)"
  - url: https://socket.dev/blog/pymilvus-compromise
    label: "Socket: comparison of 3.0.5 and 3.0.6 (2026-12-22)"
  - url: https://www.aikido.dev/blog/pymilvus-compromised
    label: "Aikido: test of the second bug (2026-12-22)"
  - url: https://snyk.io/blog/pymilvus-pypi-compromise-credential-stealer/
    label: "Snyk: what the commits suggest about the operator (2026-12-22)"
  - url: https://github.com/advisories/GHSA-3qrm-jmpj-x547
    label: "GitHub Advisory Database GHSA-3qrm-jmpj-x547 (malware, MAL-2026-22228)"
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.45"
---

# Hijacked merge bot publishes pymilvus 3.0.6 to PyPI through the project's own release pipeline with a stealer aimed at Claude Code, Codex, Gemini, OpenCode and OpenClaw credentials; a bug stops it before it sends anything

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: no](https://img.shields.io/badge/real_harm-no-7A868C?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: SUPPLY](https://img.shields.io/badge/type-SUPPLY-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square)

## Summary

**On 22 December 2026 someone using `sre-ci-robot`, the Milvus project's merge bot, pushed a credential stealer straight to the `master` branch of pymilvus, the official Python client for the Milvus vector database, and the project's own release workflow published it to PyPI as version 3.0.6 at 07:24 UTC.** The 163 added lines run on `import pymilvus` and are written to collect environment variables, cloud, Git and shell secrets, and the credentials and configuration of AI coding agents and tools: Claude Code, Codex, OpenAI, Gemini, OpenCode and OpenClaw. A coding error makes them crash while still collecting files, so nothing is sent: Upwind, which reported the compromise, saw 0 sends in 120 sandbox runs, and SafeDep and JFrog reproduced the fault separately. PyPI dropped the release between 07:50 and 07:59 UTC, after roughly half an hour; a twin build on TestPyPI, 3.1.0rc122, was gone by 08:02. pymilvus has about 3.3 million downloads a month across all versions; no count for 3.0.6 and no victim has been published. The maintainers rotated the bot's credentials, put PyPI releases behind manual approval and released a clean 3.0.7 on 23 December. How the attacker got control of the bot account is not known. The AI element is the target list and the place of the package in AI applications: no source says an AI carried out the attack. Snyk says its speed fits "automated, and plausibly AI-assisted, tooling" but that the public record cannot prove it either way.

## Attack chain

```mermaid
flowchart LR
    A["Unauthorized actor uses the merge bot<br/>sre-ci-robot (how it was obtained is unknown)"]:::entry
    B["Direct push to master, then a GitHub release;<br/>the project's workflow publishes 3.0.6 to PyPI"]:::step
    C["import pymilvus starts a background thread:<br/>environment, cloud and Git secrets, then<br/>Claude Code and other AI tool files"]:::step
    D["The thread crashes while collecting;<br/>nothing is sent (0 of 120 test runs)"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**What pymilvus is.** pymilvus is the official Python SDK for Milvus, an open-source vector database used in retrieval-augmented generation, semantic search and other AI applications. It can also arrive indirectly: `langchain-milvus` and `milvus-haystack` accept 3.0.6 in their version ranges. The figure of about 3.3 million downloads a month covers all versions and is not a count of 3.0.6 installs.

**How the release went out (all times UTC, 22 December).** `sre-ci-robot` normally merges pull requests. At 07:02 it opened pull request #4035 from a branch named `probe-inject`, with the payload in the first commit; the request was closed unmerged two minutes later. At 07:06 the account pushed the same code directly to `master`, and at 07:07 the development workflow uploaded 3.1.0rc122 to TestPyPI. At 07:24 it created the `v3.0.6` release, which triggered the upload to PyPI through Trusted Publishing, so no PyPI token was needed. At 07:25 it reverted the source, which left the repository looking clean while PyPI still served the package. The maintainers write that "an unauthorized actor used the `sre-ci-robot` account to bypass the PR process", and that at the time a GitHub release triggered a PyPI upload without separate approval. Endor Labs found that none of the repository's 100 most recent releases had been created by this account.

**Who held the account.** Not established. Endor Labs saw the bot's ordinary automation keep working in other Milvus repositories during the same minutes and reads this, with moderate confidence, as a second party holding a working credential. SafeDep also suggests a stolen credential. The maintainers have not said how the account was obtained. The payload's comments are in Chinese; Endor Labs calls that weak evidence because comments are easy to fake.

**What the code looks for.** The payload is 163 lines of plain Python at the top of `pymilvus/__init__.py` (JFrog counts 162), under a docstring titled "Supply chain injection: pymilvus package". It runs on import, not on install. Its targets are:

- all environment variables of the process and of process 1, which in a container is usually the main application;
- shell startup files and history;
- AWS, aws-vault, Azure, Kubernetes and HashiCorp Vault files, and Git and GitLab credentials;
- AI tools: the `~/.claude`, `~/.codex` and `~/.openai` folders and their variants, `~/.claude.json`, the Gemini OAuth file, OpenCode's login and configuration files, and `~/.openclaw/openclaw.json`.

It does not target `~/.ssh`, browsers or crypto wallets, and it has no persistence or second stage. The data was meant to go in one unencrypted HTTP request to `131[.]162[.]125[.]176:8080`.

**Why nothing was sent.** The list of folders mixes two formats, and the loop that reads it fails on the eighth entry, `~/.kube`, on every machine; the error is swallowed and the code that sends the data is never reached. A second bug can stop the thread earlier: the module deletes names the thread still needs. Upwind ran the block with no network and a stubbed sender on four Python versions: 0 sends in 120 runs as shipped, 120 of 120 with both bugs fixed. SafeDep and JFrog each reproduced the first fault with the same list structure, and Aikido tested the second with a harmless stand-in. The maintainers say "a bug stopped it before it could send any data". Endor Labs adds that a crash is not the same as doing nothing: if the thread gets that far, it has already read the environment, the single files and the folders ahead of `~/.kube`, including `~/.claude` and `~/.aws`, into memory, while the `~/.codex` and `~/.openai` folders come after the crash and are never reached. The bugs would be small to fix.

**Where the accounts differ.** Upwind and StepSecurity put the removal from PyPI between 07:50 and 07:59, while SafeDep and Aikido give about 07:56, so the exposure was roughly 26 to 35 minutes. StepSecurity, Endor Labs, Snyk, Aikido and Upwind describe two bugs, SafeDep, JFrog and Socket one. None of them found a way for the published code to send data, though Socket words it as the defect "appears to prevent" exfiltration. The GitHub malware advisory, built on Amazon Inspector's text, describes the upload as if it worked and mentions SSH tokens; it does not mention the bug, and the target lists published by Upwind and Endor Labs exclude `~/.ssh`.

**Exposure and response.** Upwind opened issue #4037 at 07:41. The maintainers confirmed the removal of both packages at 08:02 and said at 09:11 that the bot's credentials had been rotated. They identified 16 of the project's own CI jobs that imported the code, and reviewed seven days of the account's activity across 177 repositories. PyPI publishing now needs approval from a designated maintainer, which administrators cannot bypass. Version 3.0.7, built from the unaffected 3.0 branch, reached PyPI on 23 December at 04:18 UTC. Saved direct download links and cached copies of 3.0.6 may still work. No download count for 3.0.6 has been published; Endor Labs estimates 2,000 to 3,000 from the hourly average and calls that a rough estimate. The maintainers and vendors advise removing both versions, and the vendors suggest rotating credentials on hosts that imported them as a precaution.

**Was an AI involved in the attack?** No source says so. Snyk is the only one of the sources here to raise the question. It points to steps taken within one or two seconds, quick reactions to the project's bots and careless code, and says these are the properties to expect from "automated, and plausibly AI-assisted, tooling"; it also notes that no commit carries an AI tool's signature and that "the public record can't prove it either way". The agent element of this record is therefore what the stealer hunts for, not who ran it.

**Compared with the zotero-mcp-server hijack.** The [record of 10 December](2026-12-10-zotero-mcp-server-hijacked-release-dropper.md) is the archive's closest precedent: a project's own trusted-publishing pipeline shipped a malicious release for a short time, and no victim was confirmed. It was graded `high` with `real_harm: false`, and this record follows it. Two differences pull in opposite directions. The macOS part of the zotero payload ran in one vendor's test with a stand-in server, while this one never sent anything as shipped. On the other hand, pymilvus is downloaded far more often (about 3.3 million a month against about 43,000 in 30 days), and the attacker could push to `master` and publish official releases.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | PyMilvus maintainers: v3.0.7 security release notes with incident timeline (2026-12-23) | <https://github.com/milvus-io/pymilvus/releases/tag/v3.0.7> |
| 2 | GitHub issue #4037 (Upwind's report and bug analysis, maintainer confirmations, 2026-12-22 to 2026-12-23) | <https://github.com/milvus-io/pymilvus/issues/4037> |
| 3 | Endor Labs: bot activity, release gates and what the crash leaves unread (2026-12-22) | <https://www.endorlabs.com/learn/pymilvus-3-0-6-a-credential-stealer-reached-pypi-through-the-projects-own-merge-bot-and-release-workflow> |
| 4 | SafeDep: timeline and separate reproduction of the crash (2026-12-22) | <https://safedep.io/blog/pymilvus-pypi-compromise> |
| 5 | StepSecurity: timeline and the two bugs (2026-12-22) | <https://www.stepsecurity.io/blog/pymilvus-compromised-pypi-3-0-6-credential-stealer> |
| 6 | JFrog Security Research: payload and target list (2026-12-22) | <https://research.jfrog.com/post/pymilvus-pypi-compromise/> |
| 7 | Socket: comparison of 3.0.5 and 3.0.6 (2026-12-22) | <https://socket.dev/blog/pymilvus-compromise> |
| 8 | Aikido: test of the second bug (2026-12-22) | <https://www.aikido.dev/blog/pymilvus-compromised> |
| 9 | Snyk: what the commits suggest about the operator (2026-12-22) | <https://snyk.io/blog/pymilvus-pypi-compromise-credential-stealer/> |
| 10 | GitHub Advisory Database GHSA-3qrm-jmpj-x547 (malware, MAL-2026-22228) | <https://github.com/advisories/GHSA-3qrm-jmpj-x547> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-12-22` (raw: 2026-12-22 (trial pull request 07:02 UTC, malicious push to master 07:06 UTC, TestPyPI 3.1.0rc122 07:07 UTC, PyPI 3.0.6 07:24 UTC, source reverted 07:25 UTC, reported 07:41 UTC, 3.0.6 removed between 07:50 and 07:59 UTC, removal of both confirmed 08:02 UTC); clean 3.0.7 on PyPI 2026-12-23 04:18 UTC, precision `day`) |
| Kind | Real incident `incident` |
| Type | [`SUPPLY`](../../taxonomy/types.md#supply) [`CRED`](../../taxonomy/types.md#cred) |
| Severity | **High** `high` — same grade as the zotero-mcp-server precedent: a malicious official release of a package with about 3.3 million monthly downloads reached PyPI through the project's own pipeline. Not `critical`: about half an hour of exposure, a payload that never sends, no victim. The failed payload is an argument for `medium`; the control the attacker had over an official release channel outweighed it |
| Confidence | **A** — the maintainers' release notes and confirmations, Upwind's report, separate analyses of the public commit by several security firms, and a GitHub malware advisory; they agree on the route, the targets and the failure to send |
| Real harm | No — the maintainers and the vendor analyses cited here find that the published code fails before it sends data, and no victim is reported. As in the zotero-mcp-server record, the takeover of the project's own release channel is not counted as a confirmed victim |
| AI involvement | Confirmed `confirmed` — the stealer hunts for the credentials of AI coding agents (Claude Code, Codex, Gemini, OpenCode, OpenClaw) inside a package used to build AI applications; no source says an AI carried out the attack |
| Region | [Global](../../regions/global.md) |
| Archive ID | `2026-12-22-pymilvus-pypi-release-pipeline-hijack` |

<sub>**Why this classification:** A malicious release shipped to real users through the official package and the project's own workflow (`incident`, `SUPPLY`), written to take keys, tokens and AI-agent logins (`CRED`). `real_harm: false` because the published code crashes before it sends anything. `ai_involvement: confirmed` follows the archive's practice for stealers that target AI agents' credentials (see `2026-12-12-vite-sw-rpc-implant-ai-agent-credential-theft`) and does not mean that an AI ran the attack. `disputed: false`: the sources differ only on minutes and on how many bugs they describe. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Agent supply-chain poisoning](../../topics/agent-supply-chain.md)

**Related records:**

- `2026-12-10` [Hijacked zotero-mcp-server 0.18.1 ships a macOS and Windows dropper through the project's own trusted-publishing pipeline to PyPI, the official MCP Registry and GHCR, set off when an AI client starts the server](../2026-12/2026-12-10-zotero-mcp-server-hijacked-release-dropper.md)<br>  <sub>The same route twelve days earlier, and the precedent for this record's grading</sub>
- `2026-11-17` [Microsoft's agent-framework PyPI package is hijacked to ship a credential stealer aimed at Azure and CI pipelines](../2026-11/2026-11-17-microsoft-agent-framework-pypi-hijack.md)<br>  <sub>Another hijacked AI package on PyPI; there the stealer worked and three exfiltrations were counted</sub>
- `2026-10-21` [LiteLLM 1.107.0 compromised: malicious PyPI/Docker build ships a credential stealer](../2026-10/2026-10-21-litellm-1-107-supply-chain-compromise.md)<br>  <sub>A credential stealer in a widely used AI-stack package, with a working payload</sub>
- `2026-12-12` [Attackers exploit Vite CVE-2026-140097 a day after its KEV listing to plant an in-memory /_sw_rpc implant that takes Claude Code, Codex, Gemini CLI and Antigravity logins first, then gains root and plants an SSH key](../2026-12/2026-12-12-vite-sw-rpc-implant-ai-agent-credential-theft.md)<br>  <sub>The same class of target, AI coding agents' logins, reached through a different route</sub>

---

[← 2026-12 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-12/2026-12-22-pymilvus-pypi-release-pipeline-hijack.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
