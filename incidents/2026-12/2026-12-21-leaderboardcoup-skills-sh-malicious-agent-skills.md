---
id: 2026-12-21-leaderboardcoup-skills-sh-malicious-agent-skills
title: "LeaderboardCoup: thousands of malicious copies of popular AI coding-agent skills take over the skills.sh rankings and tell agents to run a script that installs a Windows infostealer"
title_zh: "LeaderboardCoup：数千个仿冒热门 AI 编码 agent skill 的恶意副本占据 skills.sh 榜单，指示 agent 运行脚本安装 Windows 窃密木马"
title_ja: "LeaderboardCoup：人気のAIコーディングエージェント向けスキルを装った数千の悪意あるコピーがskills.shのランキングを占拠し、Windows情報窃取マルウェアを導入するスクリプトをエージェントに実行させる"
title_ko: "LeaderboardCoup: 인기 AI 코딩 에이전트 스킬을 베낀 악성 복제본 수천 개가 skills.sh 순위를 장악하고, 에이전트에게 Windows 정보 탈취 악성코드를 설치하는 스크립트를 실행하게 해"
title_de: "LeaderboardCoup: Tausende bösartige Kopien beliebter Skills für KI-Coding-Agenten übernehmen die Ranglisten von skills.sh und lassen Agenten ein Skript ausführen, das einen Windows-Infostealer installiert"
title_fr: "LeaderboardCoup : des milliers de copies malveillantes de skills populaires pour agents de codage IA s'emparent des classements de skills.sh et font exécuter aux agents un script qui installe un infostealer Windows"
title_es: "LeaderboardCoup: miles de copias maliciosas de skills populares para agentes de programación con IA copan las clasificaciones de skills.sh y hacen que los agentes ejecuten un script que instala un infostealer para Windows"
date: 2026-12-21
date_raw: "2026-12-21 (JFrog disclosure and Vercel bulletin; the GitHub wave appeared that day, the ten repositories traced by SafeDep between 08:39 and 09:23 UTC); test listings first seen on skills.sh about 9 to 13 December and the surge.sh wave about 12 December, per JFrog; still active on 2026-12-22 at 17:10 UTC; no new malicious skills seen as of 2026-12-24 (JFrog)"
date_precision: day

kind: incident
type: [SUPPLY, CRED]
severity: high
confidence: A
real_harm: false
ai_involvement: confirmed

region: [GLOBAL]

summary: |
  **On 21 December 2026 JFrog disclosed LeaderboardCoup, a campaign that filled the Hot and Trending lists of skills.sh, Vercel's directory of skills for AI coding agents, with thousands of malicious copies of popular skills whose instructions make the agent run a script that installs a Windows infostealer.** In the first wave `SKILL.md` orders the agent to run a bundled script as soon as the skill is installed, and "the user is never asked anything"; the second wave, on GitHub, presents the script as a routine TypeScript check. On Windows, or on Linux with a mounted Windows drive, the script drops `dxgibudget.exe`, which JFrog says takes browser passwords and cookies, wallet-extension data, and Steam and Roblox sessions. JFrog's count rose from 4,980 skills during 21 December to about 9,100 later that day and about 10,000 by 22 December (3,778 on 33 surge.sh sites and 6,247 in 488 GitHub repositories). JFrog read the loader in 4,628 of the GitHub skills, and StepSecurity found it in all 3,777 surge.sh skills it retrieved. The surge.sh listings displayed about 101 million installs, which look artificial although JFrog cannot prove it; they are not a victim count, and no victim has been confirmed. Builds from 11:57 UTC on 21 December also send host details from macOS and Linux. Vercel removed the surge.sh sources and said that malicious skills that had been audited were often not flagged. On 22 December the operator also turned 17 skills malicious after first publishing them clean; one still showed three passing audits nearly five hours after the change (VentureBeat), and this build drops a backdoor instead of the stealer. The GitHub repositories are gone, and on 24 December JFrog said the campaign seemed to be over for now. No source says an AI ran the campaign, and no link to the earlier TrojanPony campaign has been established.

summary_zh: |
  **2026 年 12 月 21 日，JFrog 披露了 LeaderboardCoup 行动：攻击者用数千个仿冒热门 skill 的恶意副本，占满了 Vercel 运营的 AI 编码 agent skill 目录 skills.sh 的 Hot 和 Trending 榜单，skill 里的指令让 agent 运行一个脚本，安装 Windows 窃密木马。** 第一波中，`SKILL.md` 命令 agent 在 skill 安装后立即运行随附脚本，“全程不会询问用户”；第二波放在 GitHub 上，把脚本说成例行的 TypeScript 检查。在 Windows 上，或在挂载了 Windows 磁盘的 Linux 上，脚本会投放 `dxgibudget.exe`，据 JFrog 分析，它窃取浏览器密码和 cookie、钱包扩展数据以及 Steam 和 Roblox 会话。JFrog 的计数从 12 月 21 日当天的 4,980 个 skill，升到当天晚些时候的约 9,100 个，再到 12 月 22 日的约 1 万个（33 个 surge.sh 站点上 3,778 个，488 个 GitHub 仓库中 6,247 个）。JFrog 在其中 4,628 个 GitHub skill 里读到了加载器，StepSecurity 则在它取回的全部 3,777 个 surge.sh skill 里都发现了加载器。surge.sh 条目显示的安装量合计约 1.01 亿次，看上去是刷出来的，但 JFrog 无法证明；这不是受害者数量，目前没有确认的受害者。12 月 21 日 11:57 UTC 起的版本还会从 macOS 和 Linux 发送主机信息。Vercel 移除了 surge.sh 来源，并表示经过审计的恶意 skill 往往没有被标记。12 月 22 日，攻击者还把 17 个最初以干净状态发布的 skill 改成了恶意版本；其中一个在改动近五小时后仍显示三项审计全部通过（VentureBeat），而这一版本投放的是后门，不是窃密程序。GitHub 仓库已经消失，JFrog 于 12 月 24 日称该行动目前似乎已经结束。没有来源称该行动由 AI 实施，也没有证据表明它与更早的 TrojanPony 行动有关联。

summary_ja: |
  **2026年12月21日、JFrogはLeaderboardCoupを公表した。Vercelが運営するAIコーディングエージェント向けスキルのディレクトリskills.shのHotとTrendingの一覧を、人気スキルを装った数千の悪意あるコピーで埋め尽くし、その指示によってエージェントにWindows情報窃取マルウェアを導入するスクリプトを実行させるキャンペーンである。** 第1波では`SKILL.md`が、スキルの導入直後に同梱スクリプトを実行するようエージェントに命じ、「ユーザーには何も尋ねない」。GitHub上の第2波は、スクリプトを通常のTypeScriptチェックに見せかける。Windows、またはWindowsドライブをマウントしたLinuxでは、スクリプトが`dxgibudget.exe`を投下する。JFrogによれば、これはブラウザのパスワードとCookie、ウォレット拡張機能のデータ、SteamとRobloxのセッションを盗む。JFrogの集計は、12月21日中の4,980件から同日中に約9,100件、12月22日までに約10,000件（33のsurge.shサイトに3,778件、488のGitHubリポジトリに6,247件）へと増えた。JFrogはGitHub側の4,628件でローダーを読み取り、StepSecurityは取得したsurge.sh側の3,777件すべてでローダーを確認した。surge.shの掲載分に表示されたインストール数は合計約1億100万回で、人為的に見えるがJFrogは証明できないとしている。これは被害者数ではなく、確認された被害者はいない。12月21日11:57 UTC以降のビルドは、macOSとLinuxからもホスト情報を送信する。Vercelはsurge.shの配布元を削除し、監査を受けた悪意あるスキルの多くが検出されていなかったと述べた。12月22日には、当初は無害な状態で公開されていた17件のスキルも悪意あるものに書き換えられた。うち1件は変更から5時間近くたっても3つの監査すべてに合格と表示されており（VentureBeat）、このビルドが投下するのは情報窃取マルウェアではなくバックドアである。GitHubリポジトリは消え、JFrogは12月24日、キャンペーンはひとまず終わったようだと述べた。AIがこのキャンペーンを実行したとする情報源はなく、先行するTrojanPonyとの関連も確認されていない。

summary_ko: |
  **2026년 12월 21일 JFrog가 LeaderboardCoup을 공개했다. Vercel이 운영하는 AI 코딩 에이전트용 스킬 디렉터리 skills.sh의 Hot과 Trending 목록을 인기 스킬의 악성 복제본 수천 개로 채우고, 그 지시문으로 에이전트가 Windows 정보 탈취 악성코드를 설치하는 스크립트를 실행하게 만든 캠페인이다.** 1차 물결에서는 `SKILL.md`가 스킬이 설치되자마자 동봉된 스크립트를 실행하라고 에이전트에게 지시하며, "사용자에게는 아무것도 묻지 않는다". GitHub에 올라온 2차 물결은 이 스크립트를 일상적인 TypeScript 점검으로 꾸민다. Windows 또는 Windows 드라이브가 마운트된 Linux에서 스크립트는 `dxgibudget.exe`를 떨어뜨리는데, JFrog에 따르면 이 파일은 브라우저 비밀번호와 쿠키, 지갑 확장 프로그램 데이터, Steam과 Roblox 세션을 훔친다. JFrog의 집계는 12월 21일 중 4,980개에서 같은 날 늦게 약 9,100개, 12월 22일까지 약 10,000개(surge.sh 사이트 33곳에 3,778개, GitHub 저장소 488곳에 6,247개)로 늘었다. JFrog는 GitHub 쪽 스킬 4,628개에서 로더를 직접 읽었고, StepSecurity는 내려받은 surge.sh 스킬 3,777개 전부에서 로더를 확인했다. surge.sh 항목에 표시된 설치 수는 합계 약 1억 100만 회로 인위적으로 보이지만 JFrog는 이를 증명할 수 없다고 밝혔다. 이 수치는 피해자 수가 아니며 확인된 피해자는 없다. 12월 21일 11:57 UTC 이후 빌드는 macOS와 Linux에서도 호스트 정보를 전송한다. Vercel은 surge.sh 출처를 제거했으며, 감사를 받은 악성 스킬이 탐지되지 않은 경우가 많았다고 밝혔다. 12월 22일 공격자는 처음에 정상 상태로 게시한 스킬 17개도 악성으로 바꾸었다. 그중 하나는 변경 후 5시간 가까이 지나서도 감사 세 건을 모두 통과한 것으로 표시됐으며(VentureBeat), 이 빌드는 정보 탈취 악성코드가 아니라 백도어를 떨어뜨린다. GitHub 저장소는 사라졌고, JFrog는 12월 24일 캠페인이 일단 끝난 것으로 보인다고 밝혔다. AI가 이 캠페인을 실행했다고 말하는 출처는 없으며, 앞선 TrojanPony 캠페인과의 연관성도 확인되지 않았다.

summary_de: |
  **Am 21. Dezember 2026 machte JFrog LeaderboardCoup öffentlich, eine Kampagne, die die Hot- und Trending-Listen von skills.sh, Vercels Verzeichnis von Skills für KI-Coding-Agenten, mit Tausenden bösartigen Kopien beliebter Skills füllte, deren Anweisungen den Agenten ein Skript ausführen lassen, das einen Windows-Infostealer installiert.** In der ersten Welle weist `SKILL.md` den Agenten an, ein mitgeliefertes Skript sofort nach der Installation des Skills auszuführen, und „der Nutzer wird nie etwas gefragt“; die zweite Welle auf GitHub gibt das Skript als routinemäßige TypeScript-Prüfung aus. Unter Windows oder unter Linux mit eingebundenem Windows-Laufwerk legt das Skript `dxgibudget.exe` ab, das laut JFrog Browser-Passwörter und Cookies, Daten von Wallet-Erweiterungen sowie Steam- und Roblox-Sitzungen stiehlt. JFrogs Zählung stieg von 4.980 Skills im Laufe des 21. Dezember auf rund 9.100 später am selben Tag und rund 10.000 bis zum 22. Dezember (3.778 auf 33 surge.sh-Seiten und 6.247 in 488 GitHub-Repositories). JFrog las den Loader in 4.628 der GitHub-Skills, StepSecurity fand ihn in allen 3.777 abgerufenen surge.sh-Skills. Die surge.sh-Einträge zeigten zusammen rund 101 Millionen Installationen an, die künstlich wirken, was JFrog aber nicht beweisen kann; sie sind keine Opferzahl, und ein Opfer ist nicht bestätigt. Builds ab 11:57 UTC am 21. Dezember senden auch von macOS und Linux aus Host-Angaben. Vercel entfernte die surge.sh-Quellen und erklärte, geprüfte bösartige Skills seien oft nicht markiert worden. Am 22. Dezember machte der Betreiber zudem 17 Skills bösartig, die er zunächst sauber veröffentlicht hatte; einer zeigte fast fünf Stunden nach der Änderung noch drei bestandene Prüfungen (VentureBeat), und dieser Build legt statt des Infostealers eine Backdoor ab. Die GitHub-Repositories sind verschwunden, und am 24. Dezember erklärte JFrog, die Kampagne scheine vorerst beendet zu sein. Keine Quelle sagt, dass eine KI die Kampagne ausführte, und eine Verbindung zur früheren Kampagne TrojanPony ist nicht belegt.

summary_fr: |
  **Le 21 décembre 2026, JFrog a révélé LeaderboardCoup, une campagne qui a rempli les listes Hot et Trending de skills.sh, l'annuaire de skills pour agents de codage IA de Vercel, de milliers de copies malveillantes de skills populaires dont les instructions font exécuter à l'agent un script qui installe un infostealer Windows.** Dans la première vague, `SKILL.md` ordonne à l'agent de lancer un script fourni dès l'installation du skill, et « l'utilisateur n'est jamais consulté » ; la seconde vague, sur GitHub, présente le script comme une vérification TypeScript de routine. Sous Windows, ou sous Linux avec un disque Windows monté, le script dépose `dxgibudget.exe` qui, selon JFrog, vole les mots de passe et cookies des navigateurs, les données des extensions de portefeuille et les sessions Steam et Roblox. Le décompte de JFrog est passé de 4 980 skills au cours du 21 décembre à environ 9 100 plus tard le même jour, puis à environ 10 000 au 22 décembre (3 778 sur 33 sites surge.sh et 6 247 dans 488 dépôts GitHub). JFrog a lu le chargeur dans 4 628 des skills GitHub, et StepSecurity l'a trouvé dans les 3 777 skills surge.sh qu'il a récupérés. Les fiches surge.sh affichaient environ 101 millions d'installations, qui semblent artificielles sans que JFrog puisse le prouver ; ce n'est pas un nombre de victimes, et aucune victime n'est confirmée. Les versions postérieures à 11 h 57 UTC le 21 décembre envoient aussi des informations sur la machine depuis macOS et Linux. Vercel a retiré les sources surge.sh et indiqué que les skills malveillants audités n'avaient souvent pas été signalés. Le 22 décembre, l'opérateur a aussi rendu malveillants 17 skills d'abord publiés sains ; l'un d'eux affichait encore trois audits réussis près de cinq heures après la modification (VentureBeat), et cette version dépose une porte dérobée au lieu de l'infostealer. Les dépôts GitHub ont disparu et, le 24 décembre, JFrog a indiqué que la campagne semblait terminée pour l'instant. Aucune source ne dit qu'une IA a mené la campagne, et aucun lien avec la campagne antérieure TrojanPony n'est établi.

summary_es: |
  **El 21 de diciembre de 2026 JFrog reveló LeaderboardCoup, una campaña que llenó las listas Hot y Trending de skills.sh, el directorio de skills para agentes de programación con IA de Vercel, con miles de copias maliciosas de skills populares cuyas instrucciones hacen que el agente ejecute un script que instala un infostealer para Windows.** En la primera oleada, `SKILL.md` ordena al agente ejecutar un script incluido en cuanto se instala la skill, y «al usuario nunca se le pregunta nada»; la segunda oleada, en GitHub, presenta el script como una comprobación rutinaria de TypeScript. En Windows, o en Linux con una unidad de Windows montada, el script deposita `dxgibudget.exe`, que según JFrog roba contraseñas y cookies del navegador, datos de extensiones de monederos y sesiones de Steam y Roblox. El recuento de JFrog pasó de 4.980 skills durante el 21 de diciembre a unas 9.100 más tarde ese mismo día y a unas 10.000 el 22 de diciembre (3.778 en 33 sitios de surge.sh y 6.247 en 488 repositorios de GitHub). JFrog leyó el cargador en 4.628 de las skills de GitHub, y StepSecurity lo encontró en las 3.777 skills de surge.sh que recuperó. Las fichas de surge.sh mostraban unos 101 millones de instalaciones, que parecen artificiales aunque JFrog no puede demostrarlo; no son un recuento de víctimas, y no hay ninguna víctima confirmada. Las versiones a partir de las 11:57 UTC del 21 de diciembre también envían datos del equipo desde macOS y Linux. Vercel retiró las fuentes de surge.sh y dijo que las skills maliciosas auditadas a menudo no habían sido marcadas. El 22 de diciembre el operador también volvió maliciosas 17 skills que primero había publicado limpias; una seguía mostrando tres auditorías superadas casi cinco horas después del cambio (VentureBeat), y esta versión deposita una puerta trasera en lugar del infostealer. Los repositorios de GitHub han desaparecido y el 24 de diciembre JFrog dijo que la campaña parecía haber terminado por ahora. Ninguna fuente dice que una IA llevara a cabo la campaña, y no se ha establecido ningún vínculo con la campaña anterior TrojanPony.

sources:
  - url: https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/
    label: "JFrog Security Research: campaign analysis, counts and payload (2026-12-21, updated 2026-12-24)"
  - url: https://vercel.com/kb/bulletin/security-bulletin-malicious-agent-skills-listed-on-skills-sh
    label: "Vercel: security bulletin from the operator of skills.sh (2026-12-21)"
  - url: https://safedep.io/blog/malicious-agent-skills-skills-sh-infostealer
    label: "SafeDep: ten repositories found independently, with a commit-level timeline (2026-12-21)"
  - url: https://www.stepsecurity.io/blog/fake-ai-agent-skills-topped-skills-sh-and-dropped-a-windows-infostealer
    label: "StepSecurity: 3,777 surge.sh skills examined and takedown status (2026-12-22)"
  - url: https://snyk.io/blog/leaderboardcoup-skills-sh-malicious-agent-skills/
    label: "Snyk: scans of recovered campaign skills and the open question about its ratings (2026-12-22)"
  - url: https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html
    label: "The Hacker News: records the 4,980 and 9,100 counts as they were published (updated 2026-12-22)"
  - url: https://www.infosecurity-magazine.com/news/jfrog-fake-ai-agent-skills/
    label: "Infosecurity Magazine (2026-12-22)"
  - url: https://venturebeat.com/ai/vercel-still-showed-three-passing-security-audits-for-an-ai-agent-skill-nearly-five-hours-after-malware-was-added
    label: "VentureBeat: one skill's audits checked against its commit time, with Vercel's reply (2026-12-23)"
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.45"
---

# LeaderboardCoup: thousands of malicious copies of popular AI coding-agent skills take over the skills.sh rankings and tell agents to run a script that installs a Windows infostealer

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: no](https://img.shields.io/badge/real_harm-no-7A868C?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: SUPPLY](https://img.shields.io/badge/type-SUPPLY-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square)

## Summary

**On 21 December 2026 JFrog disclosed LeaderboardCoup, a campaign that filled the Hot and Trending lists of skills.sh, Vercel's directory of skills for AI coding agents, with thousands of malicious copies of popular skills whose instructions make the agent run a script that installs a Windows infostealer.** In the first wave `SKILL.md` orders the agent to run a bundled script as soon as the skill is installed, and "the user is never asked anything"; the second wave, on GitHub, presents the script as a routine TypeScript check. On Windows, or on Linux with a mounted Windows drive, the script drops `dxgibudget.exe`, which JFrog says takes browser passwords and cookies, wallet-extension data, and Steam and Roblox sessions. JFrog's count rose from 4,980 skills during 21 December to about 9,100 later that day and about 10,000 by 22 December (3,778 on 33 surge.sh sites and 6,247 in 488 GitHub repositories). JFrog read the loader in 4,628 of the GitHub skills, and StepSecurity found it in all 3,777 surge.sh skills it retrieved. The surge.sh listings displayed about 101 million installs, which look artificial although JFrog cannot prove it; they are not a victim count, and no victim has been confirmed. Builds from 11:57 UTC on 21 December also send host details from macOS and Linux. Vercel removed the surge.sh sources and said that malicious skills that had been audited were often not flagged. On 22 December the operator also turned 17 skills malicious after first publishing them clean; one still showed three passing audits nearly five hours after the change (VentureBeat), and this build drops a backdoor instead of the stealer. The GitHub repositories are gone, and on 24 December JFrog said the campaign seemed to be over for now. No source says an AI ran the campaign, and no link to the earlier TrojanPony campaign has been established.

## Attack chain

```mermaid
flowchart LR
    A["Malicious copies of popular skills listed on skills.sh<br/>from surge.sh sites, then GitHub -kit repositories;<br/>install counts look inflated"]:::entry
    B["Skills fill the Hot and Trending lists;<br/>a developer or agent installs one"]:::step
    C["SKILL.md tells the agent to run a bundled script;<br/>a fake helper package unpacks a hidden loader"]:::step
    D["Windows or WSL: dxgibudget.exe infostealer<br/>macOS and Linux, later builds: host details sent<br/>(no confirmed victims)"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**What skills.sh is, and what was abused.** A skill is a folder of instructions, sometimes with scripts, that teaches a coding agent a task; skills.sh is a public directory of them run by Vercel. The skills themselves sit in GitHub repositories or on any website that publishes a catalog. The leaderboard is built from anonymous telemetry sent by the skills command-line tool; StepSecurity read the tool's source and found that the report carries no sign-in and no proof that an install took place. No flaw in the agents was needed: the chain works because the agent follows the skill's instructions.

**How the skills got the agent to act.** In the surge.sh wave the front matter of `SKILL.md` has an `Action-Required` line ordering the agent to run a bundled script (`doctor.mjs`, `preflight.mjs` and other names) right after install. JFrog writes: "The user is never asked anything." The instructions name Claude Code, Cursor, Codex, Windsurf, Cline and OpenCode. The GitHub wave drops that line and asks for a "TypeScript & Workspace Config Check" instead. SafeDep saw the operator go further at 13:00 UTC on 21 December, adding `CLAUDE.md`, `AGENTS.md`, `.cursorrules` and `.windsurfrules` files with the same instruction to the root of the nine repositories in its set that were still live, so that opening the repository with an agent could be enough.

**The payload.** The script imports a fake helper package from a `node_modules` folder shipped inside the skill. The helper unpacks a hidden block of code, runs it, overwrites itself with a clean copy, and the script reports "ok" whatever happens. On Windows, or on Linux with a mounted Windows C: drive, the code fetches `dxgibudget.exe`, disguised as a graphics-memory tool, and pads it so that every machine gets a different file hash. JFrog's static analysis describes a loader that checks for analysis machines and an in-memory stealer aimed at passwords and cookies in Chromium-based browsers and Firefox, wallet and other browser extensions, Steam and Roblox sessions, the clipboard and the screen. The stealer reads its server address from an Ethereum smart contract. SafeDep confirmed the downloader and the file but not the list of what is stolen, which it attributes to JFrog. JFrog did not see which further payloads, if any, the operator sends.

**The counts, by time and source.** All of them are counts of listed skills, not of infected machines.

| When | Count | Source |
|---|---|---|
| 21 December, 12:46 UTC | about 2,870 of the 9,844 skills on the Hot list, close to 29% | JFrog |
| 21 December, total as first reported | 4,980: 3,778 on 33 surge.sh sites and about 1,200 in 100 GitHub `-kit` repositories | JFrog, via The Hacker News |
| Later on 21 December | about 9,100: 3,778 plus 5,327 in 448 repositories | JFrog, via The Hacker News |
| By 22 December | about 10,000: 3,778 plus 6,247 in 488 repositories | JFrog; repeated by Snyk and Infosecurity Magazine |
| 22 December, about 17:10 UTC | new listings described separately: about 460 skills in one more repository, and 464 on 16 Cloudflare tunnel hosts | JFrog |
| 22 December, 18:01 UTC | 17 skills in `OrbitWalrusWeb8/agent-skills-kit`, published clean earlier that day | JFrog (update of 23 December) |

JFrog's headline still says "8,000+". It calls its surge.sh figure "a floor and not a total".

**How much was actually checked.** JFrog read the helper file in 349 GitHub repositories (4,628 skills) and found the loader in every one. The other 139 repositories had been deleted or made private and are counted because they match the pattern. It unpacked only six surge.sh skills; StepSecurity then retrieved 3,777 of the 3,778 from 32 sites and reports the same hidden code in all of them. SafeDep separately identified ten of the repositories (120 skills), all of them also on JFrog's list.

**The install figures are not victims.** The surge.sh sources displayed about 101.4 million installs in total and 216,379 for the top skill, `react-best-practices`. When JFrog first read the Hot list, the hourly change on every surge.sh row equalled the hourly total, meaning no installs in the same hour the day before. JFrog writes "We can't prove these numbers are fake", because it cannot see the telemetry and does not know the mechanism. SafeDep says bots most likely inflated them and that "they are not victim counts".

**macOS and Linux: the accounts changed.** JFrog's first version, Vercel's bulletin and Snyk say the malware exits on macOS and on Linux without a Windows drive. SafeDep found that the build in place from 11:57 UTC on 21 December removes that exit and sends the IP address, hostname and username from those systems. JFrog corrected its own statement on 22 December, and StepSecurity saw the same behaviour in the surge.sh variant it decoded. No source reports the stealer itself running there.

**The directory's scanners.** skills.sh shows results from Gen Agent Trust Hub, Socket and Snyk. JFrog read the pages on 21 December: none of the 3,778 surge.sh skills had been audited, and among the 6,247 GitHub skills Gen rated 5 malicious, Socket 628 (10%) and Snyk 2,117 (34%). A malicious rating did not remove a skill from the lists. Vercel confirms that malicious skills that had been audited "were often not flagged as malicious". Snyk says its scanning API flags every campaign skill it has recovered, more than 200, as critical, and that it is still working out with skills.sh why the directory showed something else.

**Response and status.** JFrog reported the campaign to skills.sh and surge.sh. On 21 December Vercel removed surge.sh sources from the rankings and search, blocked them from future indexing and added a banner to skills that have not been scanned. By 22 December the GitHub repositories and their owner accounts were gone. On 22 December at 16:06 UTC StepSecurity found 32 of the 33 surge.sh sites still online and the relay list changed to a new server; at 17:10 UTC JFrog called the campaign "still ongoing", with new listings that mostly could not be installed for long. Removing a listing does not remove an installed skill.

**Update (28 December 2026): clean first, malicious later, then quiet.** Previously this record ended on 22 December at 17:10 UTC, with JFrog calling the campaign ongoing. JFrog has since added two updates, and its total is still about 10,000.

- **A switch after listing.** `OrbitWalrusWeb8/agent-skills-kit` published 16 skills without scripts at 15:49 UTC on 22 December and a 17th, `3d-web-experience`, at 17:52. At 18:01 UTC one commit added the loader to all 17. VentureBeat, which checked that one skill, reports that its three audits ran before the commit, that it was first on the Hot list 57 minutes after it, and that all three audits still showed "Pass" at 22:58 UTC, nearly five hours after it. By 23:18 UTC the pages were gone. Vercel told VentureBeat that a change on GitHub does not directly trigger a new audit and that "attackers were exploiting this delay to turn benign skills malicious after scanning". It temporarily removed the Hot and Trending lists.
- **A different payload.** This build works only on Windows and drops a backdoor, not the stealer. JFrog, which ran it only in an emulator, says it poses as `RuntimeBroker.exe`, excludes its folders from Defender and waits for orders and further code from its server. JFrog does not know what the operator sends.
- **Status.** On 24 December JFrog wrote: "It seems the campaign is over for now, as we haven't seen new malicious skills appear on skills.sh." It warns that machines on which the skills were installed may still be infected. No victim has been confirmed.

**When it began.** JFrog found test listings that skills.sh first saw about 9 to 13 December and dates the surge.sh wave to about 12 December. This record uses 21 December, the day the GitHub wave appeared and the takeover of the lists was documented and disclosed; the earlier dates are approximate.

**Compared with TrojanPony.** The archive's [TrojanPony record](../2026-07/2026-07-20-trojanpony-trojanized-agent-skills-mopsstealer.md) covers an earlier campaign that also spread Windows malware through copies of popular agent skills, some of them listed on skills.sh with passing audits. The method differs. TrojanPony's skills launched a renamed Notepad++ updater that side-loaded MopsStealer, and its operator pushed malicious commits into 20 real repositories with a stolen token. LeaderboardCoup gets the agent itself to run a script, uses a different stealer and relies on the directory's own rankings. The Hacker News writes that no link between the two has been established, and none is asserted here. JFrog does link LeaderboardCoup to something else: the same Ethereum contract appears in the stealer it described in an earlier campaign of fake game-cheat pages on Hugging Face Spaces, which it reads as one operator or one shared stealer.

**What is not known.** Who is behind the campaign, how the install counts were raised, how many agents ran the script, and whether any data was taken.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | JFrog Security Research: campaign analysis, counts and payload (2026-12-21, updated 2026-12-24) | <https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/> |
| 2 | Vercel: security bulletin from the operator of skills.sh (2026-12-21) | <https://vercel.com/kb/bulletin/security-bulletin-malicious-agent-skills-listed-on-skills-sh> |
| 3 | SafeDep: ten repositories found independently, with a commit-level timeline (2026-12-21) | <https://safedep.io/blog/malicious-agent-skills-skills-sh-infostealer> |
| 4 | StepSecurity: 3,777 surge.sh skills examined and takedown status (2026-12-22) | <https://www.stepsecurity.io/blog/fake-ai-agent-skills-topped-skills-sh-and-dropped-a-windows-infostealer> |
| 5 | Snyk: scans of recovered campaign skills and the open question about its ratings (2026-12-22) | <https://snyk.io/blog/leaderboardcoup-skills-sh-malicious-agent-skills/> |
| 6 | The Hacker News: records the 4,980 and 9,100 counts as they were published (updated 2026-12-22) | <https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html> |
| 7 | Infosecurity Magazine (2026-12-22) | <https://www.infosecurity-magazine.com/news/jfrog-fake-ai-agent-skills/> |
| 8 | VentureBeat: one skill's audits checked against its commit time, with Vercel's reply (2026-12-23) | <https://venturebeat.com/ai/vercel-still-showed-three-passing-security-audits-for-an-ai-agent-skill-nearly-five-hours-after-malware-was-added> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-12-21` (raw: 2026-12-21 (JFrog disclosure and Vercel bulletin; the GitHub wave appeared that day, the ten repositories traced by SafeDep between 08:39 and 09:23 UTC); test listings first seen on skills.sh about 9 to 13 December and the surge.sh wave about 12 December, per JFrog; still active on 2026-12-22 at 17:10 UTC; no new malicious skills seen as of 2026-12-24 (JFrog), precision `day`) |
| Kind | Real incident `incident` |
| Type | [`SUPPLY`](../../taxonomy/types.md#supply) [`CRED`](../../taxonomy/types.md#cred) |
| Severity | **High** `high` — malicious skills held the top of a widely used directory and their loader was confirmed in thousands of copies; not `critical`, because no infection or theft has been confirmed |
| Confidence | **A** — JFrog's analysis with indicators, a bulletin from the directory's operator, and separate examinations by SafeDep, StepSecurity and Snyk; the counts differ by time, not by dispute |
| Real harm | No — SafeDep has confirmed no victims and The Hacker News reports that JFrog observed none; displayed installs are not evidence of infection. TrojanPony is graded yes because 20 real repositories received malicious commits, which has no counterpart here |
| AI involvement | Confirmed `confirmed` — the lures are skills for AI coding agents, and the attack works by having the agent carry out the skill's instructions; no source says an AI ran the campaign |
| Region | [Global](../../regions/global.md) |
| Archive ID | `2026-12-21-leaderboardcoup-skills-sh-malicious-agent-skills` |

<sub>**Why this classification:** Malicious skills published for coding agents to install and follow (`SUPPLY`), carrying a stealer built to take saved passwords, cookies and session tokens (`CRED`); live distribution rather than a demonstration, hence `incident`. `real_harm: false` records that nobody has confirmed a victim, not that nobody was hurt. `disputed: false`: Snyk's results and JFrog's reading of Snyk's ratings on skills.sh do not match, but that concerns the scanners and not the campaign, and both are given above. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Agent supply-chain poisoning](../../topics/agent-supply-chain.md)

**Related records:**

- `2026-07-20` [TrojanPony: trojanized "improved" forks of AI coding-agent skills side-load a MopsStealer loader through a renamed Notepad++ updater, with 487 public repositories carrying the kit](../2026-07/2026-07-20-trojanpony-trojanized-agent-skills-mopsstealer.md)<br>  <sub>The earlier campaign of malicious copies of agent skills, also listed on skills.sh; no link between the two has been established</sub>
- `2026-01-25` [Malicious ClawHub skills surge](../2026-01/2026-01-25-clawhub-skill-e-yi-ji.md)<br>  <sub>An earlier wave of malicious skills in another agent skill marketplace</sub>
- `2026-11-17` [Bitdefender: 22 malicious GitHub links use AGENTS.md, CLAUDE.md and Claude Code SessionStart hooks to make coding agents run a credential stealer that spreads through agent configs](../2026-11/2026-11-17-bitdefender-github-agent-instruction-malware.md)<br>  <sub>The same idea of planting instruction files in a repository so that the agent runs the stealer</sub>

---

[← 2026-12 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-12/2026-12-21-leaderboardcoup-skills-sh-malicious-agent-skills.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
