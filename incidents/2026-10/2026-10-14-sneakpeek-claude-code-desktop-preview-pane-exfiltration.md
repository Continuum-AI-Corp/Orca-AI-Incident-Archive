---
id: 2026-10-14-sneakpeek-claude-code-desktop-preview-pane-exfiltration
title: "SneakPeek: asking Claude Code Desktop to look at a poisoned HTML report let its preview pane read and send out the developer's keys (CVSS 8.7)"
title_zh: "SneakPeek：让 Claude Code Desktop 看一眼被投毒的 HTML 报告，它的预览窗格就会读取并发出开发者的密钥（CVSS 8.7）"
title_ja: "SneakPeek：細工されたHTMLレポートをClaude Code Desktopに見てもらうだけで、プレビューペインが開発者のキーを読み取り外部へ送信した（CVSS 8.7）"
title_ko: "SneakPeek: 오염된 HTML 보고서를 Claude Code Desktop에 보여 주기만 해도 미리보기 창이 개발자의 키를 읽어 외부로 보냈다(CVSS 8.7)"
title_de: "SneakPeek: Wer Claude Code Desktop einen präparierten HTML-Bericht ansehen ließ, gab dem Vorschaufenster Zugriff auf die Schlüssel des Entwicklers, die es nach außen schickte (CVSS 8.7)"
title_fr: "SneakPeek : demander à Claude Code Desktop de regarder un rapport HTML piégé laissait son volet d'aperçu lire et envoyer à l'extérieur les clés du développeur (CVSS 8.7)"
title_es: "SneakPeek: pedirle a Claude Code Desktop que mirara un informe HTML envenenado permitía que su panel de vista previa leyera y enviara fuera las claves del desarrollador (CVSS 8.7)"
date: 2026-10-14
date_raw: "2026-10-14 (Noma Labs write-up and CSO Online report); reported to Anthropic 2026-07-04; fixed in Claude Desktop 1.30096.1 on 2026-08-17 per Noma; no CVE or advisory published as of 2026-12-14"
date_precision: day

kind: vulnerability
type: [SANDBOX, CRED]
severity: high
confidence: A
real_harm: false
ai_involvement: confirmed

region: [GLOBAL]

summary: |
  **On 14 October 2026 Noma Labs disclosed SneakPeek, an exploit chain in the preview pane of Anthropic's Claude Code Desktop through which an HTML file the agent was asked to look at could read files from the developer's machine and send them to an attacker, with no permission prompt.** Whenever Claude reads or edits an HTML file, the app's preview pane renders it automatically. Noma researcher Eli Ainhorn found three gaps: files under 256KB were loaded as `data:` URLs under a Content Security Policy that blocks scripts, but larger files were written to a temporary file and loaded as `file://` URLs with no CSP; in Chromium a `file://` page can fetch other local files; and the request filter meant to block such reads was active only when the pane proxied a running dev server, not when it rendered a static file. Noma's proof of concept was a coverage report over 256KB in a public repository: a developer clones it, asks Claude to look at the report, and the embedded script collects SSH keys, AWS, npm, GitHub, Kubernetes and Docker credentials and Git identity and sends them out with `navigator.sendBeacon()`. Anthropic scored it CVSS 4.0 8.7 (High). Its first patch, which blocked `fetch()` and `XMLHttpRequest` to `file://` from the page, was bypassed by moving the reads into a Web Worker created from a `blob:` URL; according to Noma, Anthropic shipped a complete fix in Claude Desktop 1.30096.1 on 17 August. Noma said a GitHub advisory and CVE were pending; none was found by 14 December. No exploitation has been reported.

summary_zh: |
  **2026 年 10 月 14 日，Noma Labs 披露了 SneakPeek：Anthropic 的 Claude Code Desktop 预览窗格中的一条利用链。agent 被要求看一眼的 HTML 文件，可以借此读取开发者机器上的文件并发给攻击者，全程没有任何权限提示。** 每当 Claude 读取或编辑 HTML 文件，应用的预览窗格都会自动渲染它。Noma 研究员 Eli Ainhorn 发现了三处缺口：小于 256KB 的文件以 `data:` URL 加载，受禁止脚本的内容安全策略（CSP）约束，但更大的文件会被写入临时文件、以 `file://` URL 加载，没有 CSP；在 Chromium 中，`file://` 页面可以读取其他本地文件；而本应拦截这类读取的请求过滤器只在预览窗格代理正在运行的开发服务器时生效，渲染静态文件时并不生效。Noma 的概念验证是放在公开仓库里、超过 256KB 的一份覆盖率报告：开发者克隆仓库，让 Claude 看看这份报告，内嵌脚本就会收集 SSH 密钥、AWS、npm、GitHub、Kubernetes 和 Docker 凭据以及 Git 身份信息，并用 `navigator.sendBeacon()` 发出去。Anthropic 将其评为 CVSS 4.0 8.7（高危）。它的第一个补丁禁止页面对 `file://` 发起 `fetch()` 和 `XMLHttpRequest`，但被绕过：把读取操作挪进一个由 `blob:` URL 创建的 Web Worker 即可；据 Noma，Anthropic 于 8 月 17 日在 Claude Desktop 1.30096.1 中发布了完整修复。Noma 称 GitHub 公告和 CVE 尚待发布；截至 12 月 14 日仍未找到。未见在野利用报告。

summary_ja: |
  **2026年10月14日、Noma LabsはSneakPeekを公表した。AnthropicのClaude Code Desktopのプレビューペインにある攻撃チェーンで、エージェントが見るよう頼まれたHTMLファイルが、権限の確認なしに開発者のマシン上のファイルを読み取り、攻撃者へ送信できた。** ClaudeがHTMLファイルを読んだり編集したりすると、アプリのプレビューペインが自動的にそれを描画する。NomaのEli Ainhornは3つの穴を見つけた。256KB未満のファイルはスクリプトを禁じるContent Security Policy付きの`data:` URLとして読み込まれるが、それより大きいファイルは一時ファイルに書き出され、CSPなしの`file://` URLとして読み込まれる。Chromiumでは`file://`のページが他のローカルファイルを取得できる。そしてその読み取りを防ぐはずのリクエストフィルタは、ペインが稼働中の開発サーバーをプロキシしているときだけ有効で、静的ファイルの描画時には働かなかった。Nomaの概念実証は公開リポジトリに置いた256KB超のカバレッジレポートで、開発者がクローンしてClaudeにレポートを見るよう頼むと、埋め込まれたスクリプトがSSH鍵、AWS・npm・GitHub・Kubernetes・Dockerの認証情報、Gitの識別情報を集め、`navigator.sendBeacon()`で送り出す。AnthropicはCVSS 4.0で8.7（High）と評価した。ページからの`file://`への`fetch()`と`XMLHttpRequest`を遮断した最初のパッチは、読み取りを`blob:` URLから作ったWeb Workerに移すことで回避された。Nomaによれば、Anthropicは8月17日にClaude Desktop 1.30096.1で完全な修正を出した。NomaはGitHubアドバイザリとCVEが公開待ちだとしていたが、12月14日時点で見当たらない。悪用の報告はない。

summary_ko: |
  **2026년 10월 14일 Noma Labs는 SneakPeek을 공개했다. Anthropic의 Claude Code Desktop 미리보기 창에 있던 공격 체인으로, 에이전트에게 살펴보라고 한 HTML 파일이 권한 확인 없이 개발자 컴퓨터의 파일을 읽어 공격자에게 보낼 수 있었다.** Claude가 HTML 파일을 읽거나 편집하면 앱의 미리보기 창이 자동으로 이를 렌더링한다. Noma 연구원 Eli Ainhorn은 세 가지 빈틈을 찾았다. 256KB 미만 파일은 스크립트를 차단하는 콘텐츠 보안 정책(CSP)이 적용된 `data:` URL로 로드되지만, 더 큰 파일은 임시 파일로 쓰인 뒤 CSP 없이 `file://` URL로 로드됐다. Chromium에서 `file://` 페이지는 다른 로컬 파일을 가져올 수 있다. 그리고 그런 읽기를 막아야 할 요청 필터는 미리보기 창이 실행 중인 개발 서버를 프록시할 때만 동작하고, 정적 파일을 렌더링할 때는 동작하지 않았다. Noma의 개념 증명은 공개 저장소에 둔 256KB가 넘는 커버리지 보고서였다. 개발자가 저장소를 복제하고 Claude에게 보고서를 봐 달라고 하면, 심어 둔 스크립트가 SSH 키, AWS·npm·GitHub·Kubernetes·Docker 자격 증명과 Git 신원 정보를 모아 `navigator.sendBeacon()`으로 내보낸다. Anthropic은 CVSS 4.0 8.7(High)로 평가했다. 페이지에서 `file://`로 가는 `fetch()`와 `XMLHttpRequest`를 막은 첫 패치는 읽기를 `blob:` URL로 만든 Web Worker로 옮기는 방식으로 우회됐다. Noma에 따르면 Anthropic은 8월 17일 Claude Desktop 1.30096.1에서 완전한 수정을 배포했다. Noma는 GitHub 권고와 CVE가 공개 대기 중이라고 했지만 12월 14일까지 찾을 수 없었다. 악용 보고는 없다.

summary_de: |
  **Am 14. Oktober 2026 veröffentlichte Noma Labs SneakPeek, eine Angriffskette im Vorschaufenster von Anthropics Claude Code Desktop, über die eine HTML-Datei, die sich der Agent ansehen sollte, Dateien vom Rechner des Entwicklers lesen und an einen Angreifer schicken konnte, ganz ohne Berechtigungsabfrage.** Sobald Claude eine HTML-Datei liest oder bearbeitet, rendert das Vorschaufenster der App sie automatisch. Noma-Forscher Eli Ainhorn fand drei Lücken: Dateien unter 256 KB wurden als `data:`-URLs unter einer Content Security Policy geladen, die Skripte blockiert, größere Dateien dagegen in eine temporäre Datei geschrieben und ohne CSP als `file://`-URLs geladen; in Chromium kann eine `file://`-Seite andere lokale Dateien abrufen; und der Anfragefilter, der solche Zugriffe blockieren sollte, war nur aktiv, wenn das Fenster einen laufenden Dev-Server weiterleitete, nicht beim Rendern einer statischen Datei. Nomas Proof of Concept war ein Coverage-Bericht über 256 KB in einem öffentlichen Repository: Ein Entwickler klont es, bittet Claude, sich den Bericht anzusehen, und das eingebettete Skript sammelt SSH-Schlüssel, AWS-, npm-, GitHub-, Kubernetes- und Docker-Zugangsdaten sowie die Git-Identität und verschickt sie per `navigator.sendBeacon()`. Anthropic bewertete die Lücke mit CVSS 4.0 8,7 (High). Der erste Patch, der `fetch()` und `XMLHttpRequest` auf `file://` aus der Seite heraus blockierte, ließ sich umgehen, indem die Lesezugriffe in einen aus einer `blob:`-URL erzeugten Web Worker verlegt wurden; laut Noma lieferte Anthropic am 17. August mit Claude Desktop 1.30096.1 einen vollständigen Fix aus. Noma sprach von einem ausstehenden GitHub-Advisory und einer CVE; bis zum 14. Dezember war keines von beiden zu finden. Eine Ausnutzung wurde nicht gemeldet.

summary_fr: |
  **Le 14 octobre 2026, Noma Labs a révélé SneakPeek, une chaîne d'exploitation dans le volet d'aperçu de Claude Code Desktop d'Anthropic, par laquelle un fichier HTML que l'agent devait examiner pouvait lire des fichiers sur la machine du développeur et les envoyer à un attaquant, sans aucune demande d'autorisation.** Chaque fois que Claude lit ou modifie un fichier HTML, le volet d'aperçu de l'application l'affiche automatiquement. Le chercheur de Noma Eli Ainhorn a relevé trois failles : les fichiers de moins de 256 Ko étaient chargés en URL `data:` sous une Content Security Policy qui bloque les scripts, mais les fichiers plus gros étaient écrits dans un fichier temporaire et chargés en URL `file://` sans CSP ; dans Chromium, une page `file://` peut récupérer d'autres fichiers locaux ; et le filtre de requêtes censé bloquer ces lectures n'était actif que lorsque le volet servait de proxy à un serveur de développement en cours d'exécution, pas lors du rendu d'un fichier statique. La preuve de concept de Noma était un rapport de couverture de plus de 256 Ko dans un dépôt public : le développeur le clone, demande à Claude de regarder le rapport, et le script intégré rassemble clés SSH, identifiants AWS, npm, GitHub, Kubernetes et Docker et identité Git, puis les envoie avec `navigator.sendBeacon()`. Anthropic l'a noté CVSS 4.0 8,7 (High). Son premier correctif, qui bloquait `fetch()` et `XMLHttpRequest` vers `file://` depuis la page, a été contourné en déplaçant les lectures dans un Web Worker créé à partir d'une URL `blob:` ; selon Noma, Anthropic a livré un correctif complet dans Claude Desktop 1.30096.1 le 17 août. Noma annonçait un avis GitHub et une CVE à venir ; aucun n'était trouvable au 14 décembre. Aucune exploitation n'a été signalée.

summary_es: |
  **El 14 de octubre de 2026, Noma Labs reveló SneakPeek, una cadena de explotación en el panel de vista previa de Claude Code Desktop de Anthropic por la que un archivo HTML que se le pedía mirar al agente podía leer archivos del equipo del desarrollador y enviarlos a un atacante, sin ninguna solicitud de permiso.** Cada vez que Claude lee o edita un archivo HTML, el panel de vista previa de la aplicación lo renderiza automáticamente. El investigador de Noma Eli Ainhorn encontró tres huecos: los archivos de menos de 256 KB se cargaban como URL `data:` bajo una Content Security Policy que bloquea los scripts, pero los mayores se escribían en un archivo temporal y se cargaban como URL `file://` sin CSP; en Chromium una página `file://` puede leer otros archivos locales; y el filtro de peticiones que debía bloquear esas lecturas solo estaba activo cuando el panel hacía de proxy de un servidor de desarrollo en ejecución, no al renderizar un archivo estático. La prueba de concepto de Noma fue un informe de cobertura de más de 256 KB en un repositorio público: el desarrollador lo clona, le pide a Claude que mire el informe y el script incrustado reúne claves SSH, credenciales de AWS, npm, GitHub, Kubernetes y Docker e identidad de Git, y las envía con `navigator.sendBeacon()`. Anthropic lo puntuó con CVSS 4.0 8,7 (alto). Su primer parche, que bloqueaba `fetch()` y `XMLHttpRequest` hacia `file://` desde la página, se eludió trasladando las lecturas a un Web Worker creado a partir de una URL `blob:`; según Noma, Anthropic publicó una corrección completa en Claude Desktop 1.30096.1 el 17 de agosto. Noma dijo que un aviso de GitHub y un CVE estaban pendientes; ninguno aparecía a 14 de diciembre. No se ha informado de explotación.

sources:
  - url: https://noma.security/noma-labs/sneakpeek-how-the-preview-pane-in-claude-code-desktop-can-exfiltrate-your-data
    label: "Noma Labs (Eli Ainhorn): SneakPeek, how the preview pane in Claude Code Desktop can exfiltrate your data (2026-10-14)"
  - url: https://www.csoonline.com/article/4235139/how-claude-codes-256kb-blind-spot-put-developers-secrets-in-the-preview-pane.html
    label: "CSO Online (Shweta Sharma): How Claude Code's 256KB blind spot put developers' secrets in the preview pane (2026-10-14)"
  - url: https://cybernews.com/security/claude-code-preview-pane-secret-leak-flaw/
    label: "Cybernews: Claude Code's preview pane could leak your secrets (2026-10-16; read via a text reader, the site returns 403 to plain requests)"
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.43"
---

# SneakPeek: asking Claude Code Desktop to look at a poisoned HTML report let its preview pane read and send out the developer's keys (CVSS 8.7)

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: no](https://img.shields.io/badge/real_harm-no-7A868C?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: vulnerability](https://img.shields.io/badge/kind-vulnerability-48545A?style=flat-square) ![type: SANDBOX](https://img.shields.io/badge/type-SANDBOX-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square)

## Summary

**On 14 October 2026 Noma Labs disclosed SneakPeek, an exploit chain in the preview pane of Anthropic's Claude Code Desktop through which an HTML file the agent was asked to look at could read files from the developer's machine and send them to an attacker, with no permission prompt.** Whenever Claude reads or edits an HTML file, the app's preview pane renders it automatically. Noma researcher Eli Ainhorn found three gaps: files under 256KB were loaded as `data:` URLs under a Content Security Policy that blocks scripts, but larger files were written to a temporary file and loaded as `file://` URLs with no CSP; in Chromium a `file://` page can fetch other local files; and the request filter meant to block such reads was active only when the pane proxied a running dev server, not when it rendered a static file. Noma's proof of concept was a coverage report over 256KB in a public repository: a developer clones it, asks Claude to look at the report, and the embedded script collects SSH keys, AWS, npm, GitHub, Kubernetes and Docker credentials and Git identity and sends them out with `navigator.sendBeacon()`. Anthropic scored it CVSS 4.0 8.7 (High). Its first patch, which blocked `fetch()` and `XMLHttpRequest` to `file://` from the page, was bypassed by moving the reads into a Web Worker created from a `blob:` URL; according to Noma, Anthropic shipped a complete fix in Claude Desktop 1.30096.1 on 17 August. Noma said a GitHub advisory and CVE were pending; none was found by 14 December. No exploitation has been reported.

## Attack chain

```mermaid
flowchart LR
    A["Public repo carries a 'coverage report'<br/>padded past 256KB<br/>with an embedded script"]:::entry
    B["Developer asks Claude to look at it;<br/>the preview pane renders it as file://<br/>with no CSP and no request filter"]:::step
    C["Script fetches ~/.ssh, cloud, npm,<br/>GitHub, Kubernetes and Docker<br/>credentials from the local disk"]:::step
    D["navigator.sendBeacon() posts them<br/>to the attacker; no permission<br/>prompt at any step"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**The preview pane and its three defences.** Claude Code Desktop is an Electron app, and its preview pane is an artifact renderer that shows HTML Claude has read or modified, using Chromium. Noma describes three intended defences: a Content Security Policy with `script-src 'none'`, loading content as `data:` URLs so it gets an opaque origin and cannot fetch local files, and a request filter on the dev-server proxy. All three had gaps. The CSP and the opaque origin applied only to files under 256KB; larger files were written to a temporary file and loaded via `file://`, where scripts ran unrestricted and `fetch()` resolved against the real filesystem. The filter blocked `file://` reads only when the pane was proxying a running local app, not when it rendered a static file from disk such as a test coverage report.

**Proof of concept.** Noma built a normal-looking repository with source files, tests and a coverage report padded past 256KB — coverage reports bundle source maps and CSS, so a 500KB report raises no flags — with a JavaScript payload inside. The victim clones the repository, opens Claude Code Desktop and asks Claude to look at the coverage report. Claude reads the file, the pane renders it, and the script works out the home directory from the temp-file path and pulls SSH private keys, AWS access keys, npm and GitHub tokens, Kubernetes credentials, Docker registry auth and Git identity with `fetch()` and `XMLHttpRequest`, then posts them to the attacker's server with `navigator.sendBeacon()`. Noma's summary adds Claude's own OAuth tokens and the victim's real IP address via WebRTC. Noma stresses that no permission request is created at any point: the user's request to look at the report is enough. Anthropic, according to Noma, treated the impact as equivalent to code execution on the host.

**Fix, bypass and timeline (Noma's account).** Reported to Anthropic on 4 July 2026; triaged and scored CVSS 8.7 on 9 July; patched on 24 July by blocking `fetch()` and `XMLHttpRequest` to `file://` from the main page; the same day Noma showed that a Web Worker created from a `blob:` URL could still make the reads; Anthropic confirmed the fix was incomplete on 3 August; and on 17 August Anthropic shipped a complete fix in Claude Desktop 1.30096.1 and later, delivered by auto-update. CSO Online, which received the write-up before its publication on Wednesday 14 October, quotes Ainhorn saying Anthropic was preparing a GitHub Security Advisory and had requested a CVE; Anthropic did not respond to CSO. Cybernews reports the fix in version 1.30096.1. As of 14 December, the security advisories of the `anthropics/claude-code` repository listed nothing matching SneakPeek, and no CVE for it was found.

**Where the code ran.** CSO notes that the script ran in the preview pane's rendering process, not as an action of the AI agent itself, so model-level safeguards and agent logs would not see it; Sysdig's Crystal Morin told CSO the reads and outbound connections would be visible only at the runtime layer.

**How it is graded.** SCAN.md §1.1.1 gates: **gate 1 (attack surface)** — passed: the flaw is in the agent client, in the component that renders what the agent reads. **Gate 2 (generic defect class)** — a missing CSP and `file://` reads are generic web-application classes, but here the trigger is the agent's own task: asking the coding agent to look at a file renders it automatically, outside the agent's permission model, so the consequence is agent-specific and it passes. **Gate 3 (severity)** — passed: CVSS 4.0 8.7, the vendor's own score. **Gate 4 (one record per cluster)** — one finding, its patch bypass included. **Gate 5 (per-sweep quota)** — this record uses one of the sweep's CVE-class slots; it is a backfill for October, missed by earlier rounds. `SANDBOX` because the preview sandbox (CSP, opaque origin, request filter) is the boundary the chain breaks; `CRED` because the payload targets keys and tokens. `high`: vendor-scored 8.7 with credential theft from the developer's machine, but no known exploitation and a fix already shipped. Confidence `A`: the researcher's own disclosure, with the vendor's score and fix version, and two independent media reports.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | Noma Labs (Eli Ainhorn): SneakPeek, how the preview pane in Claude Code Desktop can exfiltrate your data (2026-10-14) | <https://noma.security/noma-labs/sneakpeek-how-the-preview-pane-in-claude-code-desktop-can-exfiltrate-your-data> |
| 2 | CSO Online (Shweta Sharma): How Claude Code's 256KB blind spot put developers' secrets in the preview pane (2026-10-14) | <https://www.csoonline.com/article/4235139/how-claude-codes-256kb-blind-spot-put-developers-secrets-in-the-preview-pane.html> |
| 3 | Cybernews: Claude Code's preview pane could leak your secrets (2026-10-16; read via a text reader, the site returns 403 to plain requests) | <https://cybernews.com/security/claude-code-preview-pane-secret-leak-flaw/> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-10-14` (raw: 2026-10-14 Noma Labs write-up and CSO Online report; reported to Anthropic 2026-07-04; fixed in Claude Desktop 1.30096.1 on 2026-08-17 per Noma; no CVE or advisory published as of 2026-12-14, precision `day`) |
| Kind | Vulnerability disclosure `vulnerability` |
| Type | [`SANDBOX`](../../taxonomy/types.md#sandbox) [`CRED`](../../taxonomy/types.md#cred) |
| Severity | **High** `high` |
| Confidence | **A** — Noma's disclosure with Anthropic's score and fix version; CSO Online and Cybernews report it independently |
| Real harm | No — a proof of concept; no known in-the-wild exploitation |
| AI involvement | Confirmed `confirmed` — the vulnerable component renders the files an AI coding agent reads, and the attack is triggered by asking the agent to look at one |
| Region | [Global](../../regions/global.md) |
| Archive ID | `2026-10-14-sneakpeek-claude-code-desktop-preview-pane-exfiltration` |

<sub>**Why this classification:** A disclosed flaw in an AI coding agent's preview sandbox (`SANDBOX`) that lets a file the agent is asked to examine read and send out the developer's keys (`CRED`). `vulnerability` with `real_harm: false`: fixed before disclosure, no known exploitation. `high`: the vendor scores it 8.7 and the chain needs only an ordinary request to the agent, but nothing has been seen in the wild. Confidence `A` for the researcher's disclosure with the vendor's score and fix. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Agent infrastructure exposure (INFRA)](../../topics/agent-infra.md)

**Related records:**

- `2026-07-22` [SharedRoot: Claude Cowork escapes a Linux VM onto the macOS host](../2026-07/2026-07-22-sharedroot-claude-cowork-linux.md)<br>  <sub>Another hole in the isolation around Anthropic's desktop agent</sub>
- `2026-07-07` [GitLost: GitHub Agentic Workflows leak private repositories](../2026-07/2026-07-07-gitlost-github-agentic-workflows.md)<br>  <sub>An earlier Noma Labs finding against a coding agent</sub>
- `2026-10-30` [SpyCloud: infostealers now harvest AI coding-tool tokens and API keys — WardenStealer and Aoki target Claude Code and Codex](2026-10-30-spycloud-ai-coding-tool-token-theft.md)<br>  <sub>The same developer keys and coding-tool tokens, already sought by criminals</sub>

---

[← 2026-10 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-10/2026-10-14-sneakpeek-claude-code-desktop-preview-pane-exfiltration.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
