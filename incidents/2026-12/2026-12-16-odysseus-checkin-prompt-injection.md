---
id: 2026-12-16-odysseus-checkin-prompt-injection
title: "Odysseus: a news headline or calendar invite could make PewDiePie's self-hosted AI assistant run commands during an unattended check-in, and only a development build has the fix (GHSA-hgm4-3pg8-wf52)"
title_zh: "Odysseus：一条新闻标题或日历邀请就可能让 PewDiePie 的自托管 AI 助手在无人值守的定时签到中执行命令，目前只有开发版修复（GHSA-hgm4-3pg8-wf52）"
title_ja: "Odysseus：ニュースの見出しやカレンダーの招待だけで、PewDiePieのセルフホスト型AIアシスタントが無人の定期チェックイン中にコマンドを実行するおそれ　修正は開発版のみ（GHSA-hgm4-3pg8-wf52）"
title_ko: "Odysseus: 뉴스 제목이나 캘린더 초대만으로 PewDiePie의 자체 호스팅 AI 비서가 무인 정기 체크인 중 명령을 실행할 수 있어… 수정은 개발 빌드에만 반영(GHSA-hgm4-3pg8-wf52)"
title_de: "Odysseus: Eine Schlagzeile oder Kalendereinladung konnte PewDiePies selbst gehosteten KI-Assistenten beim unbeaufsichtigten Check-in Befehle ausführen lassen; behoben ist das nur in einem Entwicklungs-Build (GHSA-hgm4-3pg8-wf52)"
title_fr: "Odysseus : un titre d'actualité ou une invitation d'agenda pouvait amener l'assistant IA auto-hébergé de PewDiePie à exécuter des commandes lors d'un point automatique sans surveillance ; seule une version de développement est corrigée (GHSA-hgm4-3pg8-wf52)"
title_es: "Odysseus: un titular o una invitación de calendario podía hacer que el asistente de IA autoalojado de PewDiePie ejecutara comandos durante una revisión programada sin supervisión; solo una versión de desarrollo lo corrige (GHSA-hgm4-3pg8-wf52)"
date: 2026-12-16
date_raw: "2026-12-16 (GHSA-hgm4-3pg8-wf52 published 16:12 UTC; Endor Labs write-up the same day); reported 2026-06-03; fix merged to the development branch 2026-12-11; rating lowered from critical to high (CVSS 3.1 8.1) 2026-12-26"
date_precision: day

kind: vulnerability
type: [IPI]
severity: medium
confidence: A
real_harm: false
ai_involvement: confirmed

region: [GLOBAL]

summary: |
  **On 16 December 2026 the maintainers of Odysseus, the open-source self-hosted AI assistant created by the YouTuber PewDiePie, published GHSA-hgm4-3pg8-wf52: text written by outsiders could make the assistant use its tools during scheduled check-ins.** Endor Labs found that a check-in put RSS headlines, calendar invites and output from external MCP servers into the same message as the user's instructions, then gave the model every tool, including the shell, files and email, with nobody watching. An attacker needs no Odysseus account, but the model has to obey the planted text and the task needs access to powerful tools. Versions up to 1.0.3 are affected when scheduled tasks are enabled. The flaw was reported on 3 June. The fix is in the development build 1.0.4-dev.s1; no patched stable release was available on 28 December. The project first rated the flaw critical, then on 26 December lowered it to high (CVSS 3.1 8.1), noting that its review did not demonstrate exploitation with a live model. None of the sources reports real attacks.

summary_zh: |
  **2026 年 12 月 16 日，YouTube 创作者 PewDiePie 发起的开源自托管 AI 助手 Odysseus 的维护者发布 GHSA-hgm4-3pg8-wf52：外人写下的文字可能让该助手在定时签到（check-in）中动用自己的工具。** Endor Labs 发现，签到任务把 RSS 标题、日历邀请和外部 MCP 服务器的输出与用户的指令放进同一条消息，再把全部工具交给模型，包括 shell、文件和邮件，而此时无人在旁查看。攻击者不需要 Odysseus 账号，但前提是模型听从植入的文字，且任务能使用高权限工具。启用定时任务时，1.0.3 及更早版本受影响。该漏洞于 6 月 3 日上报。修复在开发版 1.0.4-dev.s1 中；截至 12 月 28 日还没有带补丁的稳定版。项目方最初评为严重，12 月 26 日下调为高危（CVSS 3.1 8.1），并说明其审查没有演示对真实模型的利用。各来源均未报告真实攻击。

summary_ja: |
  **2026年12月16日、YouTuberのPewDiePieが作ったオープンソースのセルフホスト型AIアシスタントOdysseusのメンテナーが、GHSA-hgm4-3pg8-wf52を公開した。外部の人間が書いた文章によって、定期チェックイン中のアシスタントがツールを使わされるおそれがあるという内容である。** Endor Labsによると、チェックインはRSSの見出し、カレンダーの招待、外部MCPサーバーの出力をユーザーの指示と同じメッセージに入れ、シェル、ファイル、メールを含むすべてのツールをモデルに渡していた。その間、見ている人はいない。攻撃者にOdysseusのアカウントは不要だが、モデルが仕込まれた文章に従い、タスクが強力なツールを使えることが条件となる。定期タスクを有効にした1.0.3以前が影響を受ける。報告は6月3日。修正は開発ビルド1.0.4-dev.s1に入っており、12月28日時点で修正済みの安定版はない。プロジェクトは当初「緊急（critical）」と評価したが、12月26日に「高（high）」（CVSS 3.1で8.1）へ引き下げ、審査では実際のモデルに対する悪用を実証していないと記した。実際の攻撃を報告した情報源はない。

summary_ko: |
  **2026년 12월 16일, 유튜버 PewDiePie가 만든 오픈소스 자체 호스팅 AI 비서 Odysseus의 관리자들이 GHSA-hgm4-3pg8-wf52를 공개했다. 외부인이 쓴 글 때문에 비서가 정기 체크인 중에 자신의 도구를 사용하게 될 수 있다는 내용이다.** Endor Labs에 따르면 체크인은 RSS 제목, 캘린더 초대, 외부 MCP 서버의 출력을 사용자의 지시와 같은 메시지에 넣은 뒤, 셸과 파일, 이메일을 포함한 모든 도구를 모델에 넘겼고, 그동안 지켜보는 사람은 없었다. 공격자에게 Odysseus 계정은 필요 없지만, 모델이 심어 둔 글을 따라야 하고 작업이 강력한 도구를 쓸 수 있어야 한다. 예약 작업을 켠 1.0.3 이하 버전이 영향을 받는다. 결함은 6월 3일에 보고되었다. 수정은 개발 빌드 1.0.4-dev.s1에 들어 있으며, 12월 28일 기준으로 패치된 안정 버전은 없었다. 프로젝트는 처음에 심각(critical)으로 평가했다가 12월 26일 높음(high, CVSS 3.1 8.1)으로 낮추면서, 검토 과정에서 실제 모델을 상대로 한 악용은 입증하지 않았다고 밝혔다. 실제 공격을 보고한 출처는 없다.

summary_de: |
  **Am 16. Dezember 2026 veröffentlichten die Betreuer von Odysseus, dem quelloffenen, selbst gehosteten KI-Assistenten des YouTubers PewDiePie, GHSA-hgm4-3pg8-wf52: Von Außenstehenden verfasster Text konnte den Assistenten bei geplanten Check-ins zum Einsatz seiner Werkzeuge bringen.** Endor Labs stellte fest, dass ein Check-in RSS-Schlagzeilen, Kalendereinladungen und Ausgaben externer MCP-Server in dieselbe Nachricht wie die Anweisungen des Nutzers schrieb und dem Modell dann alle Werkzeuge gab, darunter Shell, Dateien und E-Mail, ohne dass jemand zusah. Ein Angreifer braucht kein Odysseus-Konto, doch das Modell muss dem eingeschleusten Text folgen, und die Aufgabe muss Zugriff auf mächtige Werkzeuge haben. Betroffen sind Versionen bis 1.0.3 mit aktivierten geplanten Aufgaben. Gemeldet wurde die Lücke am 3. Juni. Die Korrektur steckt im Entwicklungs-Build 1.0.4-dev.s1; eine korrigierte stabile Version gab es am 28. Dezember nicht. Das Projekt stufte die Lücke zunächst als kritisch ein, senkte die Bewertung am 26. Dezember auf hoch (CVSS 3.1 8,1) und merkte an, dass seine Prüfung keine Ausnutzung mit einem echten Modell gezeigt habe. Keine der Quellen meldet reale Angriffe.

summary_fr: |
  **Le 16 décembre 2026, les mainteneurs d'Odysseus, l'assistant IA open source et auto-hébergé créé par le youtubeur PewDiePie, ont publié GHSA-hgm4-3pg8-wf52 : un texte écrit par des tiers pouvait amener l'assistant à utiliser ses outils lors des points automatiques programmés (check-ins).** Endor Labs a constaté qu'un tel point plaçait les titres RSS, les invitations d'agenda et les sorties de serveurs MCP externes dans le même message que les instructions de l'utilisateur, puis donnait au modèle tous les outils, dont le shell, les fichiers et la messagerie, sans personne pour surveiller. L'attaquant n'a pas besoin de compte Odysseus, mais le modèle doit obéir au texte introduit et la tâche doit avoir accès à des outils puissants. Les versions jusqu'à la 1.0.3 sont touchées lorsque les tâches programmées sont activées. La faille a été signalée le 3 juin. Le correctif figure dans la version de développement 1.0.4-dev.s1 ; aucune version stable corrigée n'était disponible le 28 décembre. Le projet a d'abord jugé la faille critique, puis l'a ramenée le 26 décembre au niveau élevé (CVSS 3.1 8,1), en précisant que son examen n'avait pas démontré d'exploitation avec un modèle réel. Aucune des sources ne fait état d'attaques réelles.

summary_es: |
  **El 16 de diciembre de 2026 los responsables de Odysseus, el asistente de IA autoalojado y de código abierto creado por el youtuber PewDiePie, publicaron GHSA-hgm4-3pg8-wf52: un texto escrito por terceros podía hacer que el asistente usara sus herramientas durante las revisiones programadas (check-ins).** Endor Labs descubrió que cada revisión metía titulares RSS, invitaciones de calendario y salidas de servidores MCP externos en el mismo mensaje que las instrucciones del usuario, y luego daba al modelo todas las herramientas, incluidos la shell, los archivos y el correo, sin nadie delante. El atacante no necesita cuenta de Odysseus, pero el modelo tiene que obedecer el texto introducido y la tarea debe tener acceso a herramientas potentes. Afecta a las versiones hasta la 1.0.3 con las tareas programadas activadas. El fallo se comunicó el 3 de junio. La corrección está en la versión de desarrollo 1.0.4-dev.s1; el 28 de diciembre no había ninguna versión estable corregida. El proyecto lo calificó primero de crítico y el 26 de diciembre lo rebajó a alto (CVSS 3.1 8,1), señalando que su revisión no demostró la explotación con un modelo real. Ninguna de las fuentes informa de ataques reales.

sources:
  - url: https://github.com/odysseus-dev/odysseus/security/advisories/GHSA-hgm4-3pg8-wf52
    label: "Odysseus maintainers: GHSA-hgm4-3pg8-wf52 (2026-12-16, rating revised 2026-12-26)"
  - url: https://www.endorlabs.com/learn/bro-your-ai-is-leaking-we-found-two-security-vulnerabilities-in-pewdiepies-odysseus-ai-workspace
    label: "Endor Labs (Peyton Kennedy): Bro, your AI is leaking: We found two security vulnerabilities in PewDiePie's Odysseus AI workspace (2026-12-16)"
  - url: https://github.com/odysseus-dev/odysseus/pull/7465
    label: "GitHub: odysseus-dev/odysseus PR #7465, the fix (merged 2026-12-11)"
  - url: https://www.tomshardware.com/tech-industry/artificial-intelligence/pewdiepies-uncensored-odysseus-ai-agent-hit-by-critical-prompt-injection-flaw-rss-headlines-and-calendar-invites-can-execute-malicious-commands-with-no-stable-patch-yet
    label: "Tom's Hardware: PewDiePie's 'uncensored' Odysseus AI agent hit by critical prompt injection flaw (2026-12-23)"
  - url: https://www.dexerto.com/youtube/pewdiepies-custom-ai-assistant-could-be-hijacked-by-a-single-news-headline-3439197/
    label: "Dexerto: PewDiePie's custom AI assistant could be hijacked by a single news headline (2026-12-24)"
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.46"
---

# Odysseus: a news headline or calendar invite could make PewDiePie's self-hosted AI assistant run commands during an unattended check-in, and only a development build has the fix (GHSA-hgm4-3pg8-wf52)

![severity: medium](https://img.shields.io/badge/severity-medium-C4615F?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: no](https://img.shields.io/badge/real_harm-no-7A868C?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: vulnerability](https://img.shields.io/badge/kind-vulnerability-48545A?style=flat-square) ![type: IPI](https://img.shields.io/badge/type-IPI-8F6A3C?style=flat-square)

## Summary

**On 16 December 2026 the maintainers of Odysseus, the open-source self-hosted AI assistant created by the YouTuber PewDiePie, published GHSA-hgm4-3pg8-wf52: text written by outsiders could make the assistant use its tools during scheduled check-ins.** Endor Labs found that a check-in put RSS headlines, calendar invites and output from external MCP servers into the same message as the user's instructions, then gave the model every tool, including the shell, files and email, with nobody watching. An attacker needs no Odysseus account, but the model has to obey the planted text and the task needs access to powerful tools. Versions up to 1.0.3 are affected when scheduled tasks are enabled. The flaw was reported on 3 June. The fix is in the development build 1.0.4-dev.s1; no patched stable release was available on 28 December. The project first rated the flaw critical, then on 26 December lowered it to high (CVSS 3.1 8.1), noting that its review did not demonstrate exploitation with a live model. None of the sources reports real attacks.

## Attack chain

```mermaid
flowchart LR
    A["An outsider puts instructions in an RSS<br/>headline, a calendar invite or the<br/>output of an external MCP server"]:::entry
    B["A scheduled Odysseus check-in copies<br/>that text into the same message as<br/>the user's own instructions"]:::step
    C["The agent runs unattended with every<br/>tool enabled; it acts if the model<br/>obeys the planted text"]:::step
    D["Possible result: commands on the host,<br/>files read, email sent as the user<br/>(no real attack reported)"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**What Odysseus is.** Odysseus is a self-hosted workspace in which an AI agent can read email, manage a calendar, work with files and run commands. PewDiePie (Felix Kjellberg) released it on 31 May 2026, and a wider group now maintains it. Its GitHub repository showed about 96,500 stars on 28 December. A user can schedule a "check-in", for example a morning briefing on news and appointments.

**The flaw.** The check-in gathered unread items from the user's Miniflux RSS reader, calendar events, notes, and output from connected MCP servers, and pasted them into one message that ended with the user's prompt and the line "Use tools to take action if needed". It then started the agent without withholding any tool. Endor Labs' example is a feed headline that tells the assistant to ignore the summary and run a shell command; a calendar invite could carry the same text. The archive read `src/task_scheduler.py` at commit `9d0d372`, the affected version named in the advisory, and it matches this description.

**What an attack needs.** The victim must have scheduled tasks enabled and a check-in that reads outside content. The model must follow the planted text: Endor Labs writes that "models refuse some injections and follow others", and that an attacker can reword the text and wait for the next run. The advisory's score covers check-ins running with administrator or single-user permissions. Endor Labs rates a check-in that reads only the user's own notes as low.

**The rating changed.** Endor Labs' scanner first rated the finding high, assuming that users could only attack themselves. Its researcher Peyton Kennedy saw that outsiders control some of the sources and reported it as critical, and the advisory carried that rating when it was published. On 26 December the maintainers lowered it to high, CVSS 3.1 8.1 (`AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H`), and wrote: "The review did not demonstrate live model exploitation." Tom's Hardware and Dexerto, writing on 23 and 24 December, still say critical. No CVE has been assigned.

**Fix.** Endor Labs reported the flaw on 3 June, three days after the release. The fix was merged into the development branch on 11 December (PR #7465) and shipped in the interim build 1.0.4-dev.s1. In that build, check-in data is marked as untrusted and kept apart from the instructions, and the archive's reading of the code shows that the check-in runs with all tools blocked. The advisory says the stable version 1.0.3 and the `latest` image are unchanged and that a stable release will follow a larger rework called Harness V2. Until then it advises letting only trusted administrators create scheduled tasks. Endor Labs adds that turning off check-ins that read RSS, calendar or MCP content removes the outside path entirely.

**Not counted here.** The advisory also mentions missing checks on account changes between runs and on outbound requests, which its score does not cover. A second advisory from the same scan, GHSA-fhqp-jwrr-q4p5, is a cross-site scripting flaw in document titles, rated moderate and fixed in the same build.

**Why it is in the archive, and how it is graded.** SCAN.md §1.1.1 gates: **gate 1 (attack surface)** — passed: the entry point is what the agent reads, and the failure is in how it hands out tools. **Gate 2 (generic defect class)** — passed: this is indirect prompt injection into an agent with shell access; the cross-site scripting flaw would not qualify. **Gate 3 (severity)** — passed: CVSS 3.1 8.1 since 26 December. **Gate 4 (one record per cluster)** — both advisories are covered here. **Gate 5 (per-sweep quota)** — this uses one of the sweep's class-5 slots. `medium`: the score is below the 9.0 line the archive uses for `high`, exploitation with a real model was not shown, and the setup must be opted into. `real_harm: false`: no attack is reported. Confidence `A`: the maintainers' advisory, the finder's analysis and the public code agree.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | Odysseus maintainers: GHSA-hgm4-3pg8-wf52 (2026-12-16, rating revised 2026-12-26) | <https://github.com/odysseus-dev/odysseus/security/advisories/GHSA-hgm4-3pg8-wf52> |
| 2 | Endor Labs (Peyton Kennedy): Bro, your AI is leaking: We found two security vulnerabilities in PewDiePie's Odysseus AI workspace (2026-12-16) | <https://www.endorlabs.com/learn/bro-your-ai-is-leaking-we-found-two-security-vulnerabilities-in-pewdiepies-odysseus-ai-workspace> |
| 3 | GitHub: odysseus-dev/odysseus PR #7465, the fix (merged 2026-12-11) | <https://github.com/odysseus-dev/odysseus/pull/7465> |
| 4 | Tom's Hardware: PewDiePie's 'uncensored' Odysseus AI agent hit by critical prompt injection flaw (2026-12-23) | <https://www.tomshardware.com/tech-industry/artificial-intelligence/pewdiepies-uncensored-odysseus-ai-agent-hit-by-critical-prompt-injection-flaw-rss-headlines-and-calendar-invites-can-execute-malicious-commands-with-no-stable-patch-yet> |
| 5 | Dexerto: PewDiePie's custom AI assistant could be hijacked by a single news headline (2026-12-24) | <https://www.dexerto.com/youtube/pewdiepies-custom-ai-assistant-could-be-hijacked-by-a-single-news-headline-3439197/> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-12-16` (raw: GHSA-hgm4-3pg8-wf52 and Endor Labs write-up published 2026-12-16; reported 2026-06-03; fix merged to the development branch 2026-12-11; rating lowered from critical to high 2026-12-26, precision `day`) |
| Kind | Vulnerability disclosure `vulnerability` |
| Type | [`IPI`](../../taxonomy/types.md#ipi) |
| Severity | **Medium** `medium` |
| Confidence | **A** — the maintainers' advisory, the finder's analysis and the public code agree; Tom's Hardware and Dexerto rely on Endor Labs |
| Real harm | No — none of the sources reports an attack, and the maintainers' review did not demonstrate exploitation with a live model |
| AI involvement | Confirmed `confirmed` — the affected component is an AI agent that can be steered through the content it reads |
| Region | [Global](../../regions/global.md) |
| Archive ID | `2026-12-16-odysseus-checkin-prompt-injection` |

<sub>**Why this classification:** A disclosed flaw (`vulnerability`) in which content an agent reads from feeds, invites and MCP servers can direct its tools (`IPI`). `medium`: CVSS 8.1, high attack complexity, no exploitation shown with a live model and none reported in the wild. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Zero-click data exfiltration chain (IPI + EXFIL)](../../topics/zero-click-exfil.md)

**Related records:**

- `2026-12-01` [ARTEX can be turned on itself: one sentence on a scanned web page runs commands on the ARTEX server and exposes other clients' credentials (GHSA-9fqx-7xv3-gj58 / CVE-2026-151911)](2026-12-01-artex-prompt-injection-rce-ghsa-9fqx-7xv3-gj58.md)<br>  <sub>The same flaw class this month: outside text reaches an agent that holds a shell</sub>
- `2026-12-03` [ReLeak: three zero-click chains let an unopened email make Microsoft 365 Copilot leak confidential data through Bing, background file scanning and its code-interpreter sandbox](2026-12-03-releak-m365-copilot-zero-click-exfiltration.md)<br>  <sub>Another assistant steered by incoming content, there with working demonstrations</sub>

---

[← 2026-12 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-12/2026-12-16-odysseus-checkin-prompt-injection.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
