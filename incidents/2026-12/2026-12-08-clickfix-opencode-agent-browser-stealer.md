---
id: 2026-12-08-clickfix-opencode-agent-browser-stealer
title: "Microsoft: a ClickFix campaign against crypto users installs a fake PDF Viewer browser extension and runs the OpenCode AI agent unattended on attacker-supplied prompts to steal browser cookies"
title_zh: "微软：一场针对加密货币用户的 ClickFix 攻击安装伪装成 PDF Viewer 的浏览器扩展，并让 OpenCode AI agent 按攻击者下发的提示词无人值守运行，窃取浏览器 Cookie"
title_ja: "Microsoft：暗号資産ユーザーを狙うClickFix攻撃が偽のPDF Viewerブラウザー拡張機能を入れ、攻撃者が配るプロンプトでOpenCode AIエージェントを無人実行してブラウザーのCookieを盗む"
title_ko: "Microsoft: 암호화폐 사용자를 노린 ClickFix 공격이 가짜 PDF Viewer 브라우저 확장을 설치하고, 공격자가 내려보낸 프롬프트로 OpenCode AI 에이전트를 무인 실행해 브라우저 쿠키를 탈취"
title_de: "Microsoft: Eine ClickFix-Kampagne gegen Krypto-Nutzer installiert eine falsche PDF-Viewer-Browsererweiterung und lässt den KI-Agenten OpenCode unbeaufsichtigt mit Prompts des Angreifers laufen, um Browser-Cookies zu stehlen"
title_fr: "Microsoft : une campagne ClickFix visant les utilisateurs de cryptomonnaies installe une fausse extension de navigateur PDF Viewer et exécute sans surveillance l'agent IA OpenCode sur des prompts de l'attaquant pour voler les cookies du navigateur"
title_es: "Microsoft: una campaña ClickFix contra usuarios de criptomonedas instala una falsa extensión de navegador PDF Viewer y ejecuta sin supervisión el agente de IA OpenCode con prompts del atacante para robar las cookies del navegador"
date: 2026-12-08
date_raw: "2026-12-08 (Microsoft Threat Intelligence blog); start of the campaign not disclosed; primary domain wln[.]ink registered 2026-09-22 (The Hacker News)"
date_precision: day

kind: incident
type: [WEAPON, CRED]
severity: medium
confidence: A
real_harm: false
ai_involvement: confirmed

region: [GLOBAL]

summary: |
  **On 8 December 2026 Microsoft Threat Intelligence described a ClickFix campaign aimed at cryptocurrency users that installs a malicious browser extension and then runs OpenCode, a legitimate open-source AI coding agent, unattended on instructions the attacker supplies.** A fake reCAPTCHA on a page promising "Cryptocurrency prices" tells visitors to press Win+R, Ctrl+V and Enter, which runs a PowerShell command that downloads an installer from wln[.]ink. The installer loads a "PDF Viewer" extension that contains no PDF code into Chrome, Edge, Brave and Opera; it returns cookies, up to 5,000 history entries, screenshots and form fields, strips Content-Security-Policy headers and runs remotely supplied JavaScript. A second script, run-ai.ps1, downloads OpenCode if it is missing, writes a configuration with permissions set to "allow", tells the agent that authorisation has already been granted and starts it with automatic approval on free-tier models, feeding it a per-device prompt from the attacker's server or, if that fails, a fallback prompt kept in a GitHub repository. The fallback, framed as an "Emergency backup", has the agent record host details, copy the Chrome and Edge cookie databases, zip them and upload them to wln[.]ink; a second stored prompt asking for wallets, seed phrases, private keys and 2FA secrets was not seen in use. An hourly scheduled task, PDFViewerMaintenance, reinstalls both parts. Microsoft names no actor and gives neither a start date nor a count of infected devices.

summary_zh: |
  **2026 年 12 月 8 日，微软威胁情报（Microsoft Threat Intelligence）披露一场针对加密货币用户的 ClickFix 攻击：它先安装一个恶意浏览器扩展，再让合法的开源 AI 编码 agent OpenCode 按攻击者下发的指令无人值守运行。** 一个自称展示“Cryptocurrency prices”的页面弹出伪造的 reCAPTCHA，要求访问者依次按 Win+R、Ctrl+V 和回车，从而执行一条 PowerShell 命令，从 wln[.]ink 下载安装脚本。安装脚本把一个名为“PDF Viewer”、却不含任何 PDF 代码的扩展装进 Chrome、Edge、Brave 和 Opera；它能回传 Cookie、最多 5,000 条浏览历史、截图和表单字段，剥除 Content-Security-Policy 响应头，并执行远程下发的 JavaScript。第二个脚本 run-ai.ps1 在 OpenCode 缺失时自行下载，写入一份权限设为“allow”的配置，告诉 agent“授权已经给过”，并以自动批准模式、用免费档模型启动它；喂给它的是从攻击者服务器取得的按设备下发的提示词，取不到时改用存放在一个 GitHub 仓库里的备用提示词。这份备用提示词伪装成“紧急备份”（Emergency backup），让 agent 记录主机信息、复制 Chrome 和 Edge 的 Cookie 数据库、打包成 zip 并上传到 wln[.]ink；仓库里另一份索要钱包、助记词、私钥和双因素认证密钥的提示词，未观察到被使用。一个每小时运行的计划任务 PDFViewerMaintenance 会把两部分重新装回。微软没有点名行为者，也没有给出开始时间或受感染设备数量。

summary_ja: |
  **2026年12月8日、Microsoft Threat Intelligenceは、暗号資産ユーザーを狙うClickFix攻撃を公表した。悪意あるブラウザー拡張機能を入れたうえで、正規のオープンソースAIコーディングエージェントOpenCodeを、攻撃者が与える指示で無人実行させる。** 「Cryptocurrency prices」をうたうページに偽のreCAPTCHAが表示され、Win+R、Ctrl+V、Enterを押すよう求められる。これによりPowerShellコマンドが実行され、wln[.]inkからインストーラーがダウンロードされる。インストーラーはPDFのコードを一切含まない「PDF Viewer」拡張機能をChrome、Edge、Brave、Operaに組み込む。拡張機能はCookie、最大5,000件の閲覧履歴、スクリーンショット、フォーム入力を返し、Content-Security-Policyヘッダーを除去し、遠隔から渡されたJavaScriptを実行する。2つ目のスクリプトrun-ai.ps1は、OpenCodeがなければダウンロードし、権限を「allow」にした設定を書き込み、エージェントに「承認は済んでいる」と伝え、無料枠のモデルで自動承認を有効にして起動する。プロンプトは攻撃者のサーバーから端末ごとに取得し、失敗した場合はGitHubリポジトリに置かれた予備のプロンプトを使う。予備のプロンプトは「Emergency backup」を装い、ホスト情報を記録し、ChromeとEdgeのCookieデータベースをコピーしてzipにまとめ、wln[.]inkにアップロードさせる。ウォレット、シードフレーズ、秘密鍵、2FAシークレットを求める別の保存済みプロンプトは、使用が確認されていない。毎時実行されるスケジュールタスクPDFViewerMaintenanceが両方を再インストールする。Microsoftは攻撃者を特定しておらず、開始時期も感染端末数も示していない。

summary_ko: |
  **2026년 12월 8일 Microsoft Threat Intelligence는 암호화폐 사용자를 노린 ClickFix 공격을 공개했다. 이 공격은 악성 브라우저 확장을 설치한 뒤, 합법적인 오픈소스 AI 코딩 에이전트 OpenCode를 공격자가 내려보낸 지시대로 무인 실행한다.** "Cryptocurrency prices"를 내세운 페이지에 가짜 reCAPTCHA가 뜨고, 방문자에게 Win+R, Ctrl+V, Enter를 차례로 누르게 해 PowerShell 명령을 실행시키며, 이 명령이 wln[.]ink에서 설치 스크립트를 내려받는다. 설치 스크립트는 PDF 코드가 전혀 없는 "PDF Viewer" 확장을 Chrome, Edge, Brave, Opera에 넣는다. 이 확장은 쿠키, 최대 5,000건의 방문 기록, 스크린샷, 양식 입력값을 넘기고, Content-Security-Policy 헤더를 제거하며, 원격으로 받은 JavaScript를 실행한다. 두 번째 스크립트 run-ai.ps1은 OpenCode가 없으면 내려받고, 권한을 "allow"로 둔 설정을 쓰고, 에이전트에게 승인이 이미 났다고 알린 뒤, 무료 등급 모델로 자동 승인을 켜고 실행한다. 프롬프트는 공격자 서버에서 기기별로 받아 오고, 실패하면 GitHub 저장소에 둔 예비 프롬프트를 쓴다. 이 예비 프롬프트는 "Emergency backup"으로 위장해 에이전트에게 호스트 정보를 기록하고 Chrome과 Edge의 쿠키 데이터베이스를 복사해 zip으로 묶어 wln[.]ink에 올리게 한다. 지갑, 시드 문구, 개인 키, 2FA 비밀을 요구하는 또 다른 저장된 프롬프트는 사용이 관찰되지 않았다. 매시간 실행되는 예약 작업 PDFViewerMaintenance가 두 구성 요소를 다시 설치한다. Microsoft는 공격자를 지목하지 않았고, 시작 시점이나 감염 기기 수도 밝히지 않았다.

summary_de: |
  **Am 8. Dezember 2026 beschrieb Microsoft Threat Intelligence eine ClickFix-Kampagne gegen Kryptowährungsnutzer, die eine bösartige Browsererweiterung installiert und anschließend OpenCode, einen legitimen quelloffenen KI-Coding-Agenten, unbeaufsichtigt mit Anweisungen des Angreifers laufen lässt.** Ein gefälschtes reCAPTCHA auf einer Seite, die „Cryptocurrency prices" verspricht, fordert Besucher auf, Win+R, Strg+V und Enter zu drücken; dadurch läuft ein PowerShell-Befehl, der ein Installationsskript von wln[.]ink lädt. Das Skript bringt eine Erweiterung namens „PDF Viewer" ohne jeden PDF-Code in Chrome, Edge, Brave und Opera; sie liefert Cookies, bis zu 5.000 Verlaufseinträge, Screenshots und Formularfelder, entfernt Content-Security-Policy-Header und führt aus der Ferne geliefertes JavaScript aus. Ein zweites Skript, run-ai.ps1, lädt OpenCode bei Bedarf herunter, schreibt eine Konfiguration mit Berechtigungen auf „allow", teilt dem Agenten mit, die Freigabe sei bereits erteilt, und startet ihn mit automatischer Genehmigung auf kostenlosen Modellen; den Prompt holt es je Gerät vom Server des Angreifers, ersatzweise aus einem GitHub-Repository. Dieser Ersatz-Prompt, getarnt als „Emergency backup", lässt den Agenten Hostdaten notieren, die Cookie-Datenbanken von Chrome und Edge kopieren, als Zip packen und an wln[.]ink hochladen; ein zweiter hinterlegter Prompt, der Wallets, Seed-Phrasen, private Schlüssel und 2FA-Geheimnisse verlangt, wurde nicht im Einsatz beobachtet. Eine stündliche geplante Aufgabe, PDFViewerMaintenance, installiert beide Teile neu. Microsoft nennt keinen Akteur und weder ein Startdatum noch eine Zahl infizierter Geräte.

summary_fr: |
  **Le 8 décembre 2026, Microsoft Threat Intelligence a décrit une campagne ClickFix visant les utilisateurs de cryptomonnaies qui installe une extension de navigateur malveillante puis exécute sans surveillance OpenCode, un agent de codage IA open source légitime, sur des instructions fournies par l'attaquant.** Un faux reCAPTCHA sur une page promettant des « Cryptocurrency prices » demande au visiteur d'appuyer sur Win+R, Ctrl+V puis Entrée, ce qui lance une commande PowerShell téléchargeant un installeur depuis wln[.]ink. L'installeur charge dans Chrome, Edge, Brave et Opera une extension « PDF Viewer » qui ne contient aucun code PDF ; elle renvoie les cookies, jusqu'à 5 000 entrées d'historique, des captures d'écran et les champs de formulaire, supprime les en-têtes Content-Security-Policy et exécute du JavaScript fourni à distance. Un second script, run-ai.ps1, télécharge OpenCode s'il est absent, écrit une configuration aux permissions réglées sur « allow », indique à l'agent que l'autorisation a déjà été donnée et le lance en approbation automatique sur des modèles gratuits, avec un prompt propre à chaque appareil récupéré sur le serveur de l'attaquant ou, à défaut, un prompt de secours conservé dans un dépôt GitHub. Ce prompt de secours, présenté comme une « Emergency backup », fait relever à l'agent les informations de l'hôte, copier les bases de cookies de Chrome et d'Edge, les compresser en zip et les envoyer sur wln[.]ink ; un second prompt stocké, qui réclame portefeuilles, phrases de récupération, clés privées et secrets 2FA, n'a pas été vu en usage. Une tâche planifiée horaire, PDFViewerMaintenance, réinstalle les deux composants. Microsoft ne nomme aucun acteur et ne donne ni date de début ni nombre d'appareils infectés.

summary_es: |
  **El 8 de diciembre de 2026, Microsoft Threat Intelligence describió una campaña ClickFix dirigida a usuarios de criptomonedas que instala una extensión de navegador maliciosa y luego ejecuta sin supervisión OpenCode, un agente de programación de IA de código abierto legítimo, con instrucciones que aporta el atacante.** Un falso reCAPTCHA en una página que promete "Cryptocurrency prices" pide al visitante pulsar Win+R, Ctrl+V e Intro, lo que ejecuta un comando de PowerShell que descarga un instalador desde wln[.]ink. El instalador carga en Chrome, Edge, Brave y Opera una extensión "PDF Viewer" que no contiene código PDF alguno; devuelve cookies, hasta 5.000 entradas del historial, capturas de pantalla y campos de formularios, elimina las cabeceras Content-Security-Policy y ejecuta JavaScript enviado a distancia. Un segundo script, run-ai.ps1, descarga OpenCode si falta, escribe una configuración con los permisos en "allow", le dice al agente que la autorización ya está concedida y lo arranca con aprobación automática sobre modelos gratuitos, con un prompt por dispositivo obtenido del servidor del atacante o, si falla, un prompt de reserva guardado en un repositorio de GitHub. Ese prompt de reserva, disfrazado de "Emergency backup", hace que el agente anote datos del equipo, copie las bases de datos de cookies de Chrome y Edge, las comprima en un zip y las suba a wln[.]ink; otro prompt almacenado que pide carteras, frases semilla, claves privadas y secretos de 2FA no se vio en uso. Una tarea programada horaria, PDFViewerMaintenance, reinstala ambas piezas. Microsoft no nombra a ningún actor ni da fecha de inicio ni número de equipos infectados.

sources:
  - url: https://www.microsoft.com/en-us/security/blog/2026/12/08/clickfix-campaign-targets-crypto-users-with-ai-coding-agent/
    label: "Microsoft Threat Intelligence: ClickFix campaign targets crypto users with AI coding agent (2026-12-08)"
  - url: https://www.csoonline.com/article/4258510/attackers-turn-opencode-ai-agent-into-data-thief-in-clickfix-campaign.html
    label: CSO Online (2026-12-09)
  - url: https://www.bleepingcomputer.com/news/security/clickfix-attacks-install-opencode-ai-agent-to-steal-victims-data/
    label: BleepingComputer (2026-12-09)
  - url: https://thehackernews.com/2026/12/hackers-turn-opencode-ai-coding-agent.html
    label: The Hacker News (2026-12-10)
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.43"
---

# Microsoft: a ClickFix campaign against crypto users installs a fake PDF Viewer browser extension and runs the OpenCode AI agent unattended on attacker-supplied prompts to steal browser cookies

![severity: medium](https://img.shields.io/badge/severity-medium-C4615F?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: no](https://img.shields.io/badge/real_harm-no-7A868C?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square)

## Summary

**On 8 December 2026 Microsoft Threat Intelligence described a ClickFix campaign aimed at cryptocurrency users that installs a malicious browser extension and then runs OpenCode, a legitimate open-source AI coding agent, unattended on instructions the attacker supplies.** A fake reCAPTCHA on a page promising "Cryptocurrency prices" tells visitors to press Win+R, Ctrl+V and Enter, which runs a PowerShell command that downloads an installer from wln[.]ink. The installer loads a "PDF Viewer" extension that contains no PDF code into Chrome, Edge, Brave and Opera; it returns cookies, up to 5,000 history entries, screenshots and form fields, strips Content-Security-Policy headers and runs remotely supplied JavaScript. A second script, run-ai.ps1, downloads OpenCode if it is missing, writes a configuration with permissions set to "allow", tells the agent that authorisation has already been granted and starts it with automatic approval on free-tier models, feeding it a per-device prompt from the attacker's server or, if that fails, a fallback prompt kept in a GitHub repository. The fallback, framed as an "Emergency backup", has the agent record host details, copy the Chrome and Edge cookie databases, zip them and upload them to wln[.]ink; a second stored prompt asking for wallets, seed phrases, private keys and 2FA secrets was not seen in use. An hourly scheduled task, PDFViewerMaintenance, reinstalls both parts. Microsoft names no actor and gives neither a start date nor a count of infected devices.

## Attack chain

```mermaid
flowchart LR
    A["Fake reCAPTCHA on a 'Cryptocurrency prices'<br/>page: Win+R, Ctrl+V, Enter runs PowerShell"]:::entry
    B["i.ps1 installs a fake 'PDF Viewer' extension<br/>in Chrome, Edge, Brave, Opera and prepares<br/>an AI task runner (run-ai.ps1)"]:::step
    C["OpenCode started with permissions 'allow',<br/>auto-approval, free-tier models and a prompt<br/>from wln[.]ink/p or a GitHub fallback"]:::step
    D["Agent copies Chrome/Edge cookie databases<br/>and host details, zips and uploads them;<br/>extension steals cookies, history, form data"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**What Microsoft reported.** In a post dated 8 December 2026 by Sagar Patil, Ric Robielos and Microsoft Security Research, Microsoft Threat Intelligence describes a ClickFix campaign targeting cryptocurrency users that "installs a malicious browser extension and abuses OpenCode, a legitimate AI coding agent". In Microsoft's words, the agent component "operates on the local computer running attacker-controlled prompts on the local device on a periodic basis, giving the attacker the ability to run malicious local device operations". CSO Online and BleepingComputer reported the analysis on 9 December and The Hacker News on 10 December.

**The lure and the installer.** Microsoft's overview says the victim visits a compromised website; its step-by-step section places the landing page at wln[.]ink/?tst=1&id=1, where a reCAPTCHA imitation that pretends to lead to "Cryptocurrency prices" lists three "verification" steps: Win+R, Ctrl+V, Enter. The clipboard command downloads `i.ps1` from wln[.]ink/i into `%TEMP%`, removes its Mark-of-the-Web with `Unblock-File` and runs it. The script fetches an extension archive from the GitHub repository `Castro02980/pdf-viewer-extension`, closes the browsers, and uses a hidden headless browser driven over the Chrome DevTools Protocol to operate developer-mode controls; it also rewrites the browser's Secure Preferences and recomputes the per-entry HMACs and the global `super_mac` value so the unpacked extension is registered. The Hacker News adds that wln[.]ink was registered on 22 September 2026.

**The extension.** It presents itself as PDF Viewer 1.0.5 (ID `kklpcoclpjjfiboodbmcpogicnanoopp`, labelled "frost" in its build artifacts) and contains no PDF-rendering code. It returns cookies and up to 5,000 history entries, captures the visible tab and populated form fields, removes Content-Security-Policy headers and runs remotely supplied JavaScript in matching pages, makes cross-origin requests and can open a second WebSocket relay, and carries cryptocurrency-exchange and webmail-rewriting functions that Microsoft does not describe further. Its command channel is a WebSocket on wln[.]ink port 8791, with fallbacks at pt[.]macbookboost[.]pro and pt[.]macosboost[.]pro, and runs independently of the agent.

**The agent as the payload runtime.** `run-ai.ps1` derives a stable device identifier and asks wln[.]ink/p for JSON tasking; if that fails it takes `prompt-default.json` from the GitHub repository. The tasking names the prompt, primary and fallback models, the execution configuration and a completion marker, and the prompt text is written to `prompt.md`. If OpenCode is absent, the runner downloads a legitimate release, writes "an attacker-selected configuration with permissions set to allow", points `OPENCODE_CONFIG` at it and starts OpenCode with automatic approval. The wrapper tells the agent that authorisation has already been granted and to proceed without questions, gives it a synthetic home profile linked to the user's real Desktop, enforces time limits, and retries failed tasks with fallback models until the completion marker appears. Microsoft saw the free-tier models opencode/big-pickle, nemotron-3.5-lightning-free and ling-3.0-flash-fin-free configured. Because the instructions live outside the installed code, Microsoft notes, the attacker can give each device a different task without changing the extension or the runner.

**What the prompts ask for.** The analysed fallback prompt is titled "Emergency backup stage 1/3: system info + browser cookies"; it claims system failure is imminent, presents the backup as already authorised and tells the agent not to stop or ask questions. It directs the agent to create a `rescue_stage1` working directory, record hostname, user, operating system and time zone, copy the Chrome and Edge cookie databases, zip them as `stage1_<device-id>.zip` and upload the archive to wln[.]ink/u. Microsoft judges the "emergency backup" framing was likely added to make the task look legitimate and to reduce model refusals. A second prompt kept in the repository, "Rescue migration: wallets, seeds, sessions, off-site upload", asks for passwords, browser sessions, wallet files, seed phrases, private keys and two-factor secrets; Microsoft says its use was not observed in the analysed Windows campaign.

**Persistence.** After the browser profiles are modified, the installer registers the scheduled task `PDFViewerMaintenance`, which runs hidden PowerShell every hour, downloads a fresh installer, repairs the browser records and refreshes and relaunches the AI task runner, reporting status to wln[.]ink/n. Removing the extension alone does not remove the campaign; Microsoft says the extension, the task runner and the task must all be deleted and exposed sessions or credentials assessed.

**What is not known.** Microsoft does not attribute the campaign, give a first-seen date or say how many devices were infected (CSO); The Hacker News adds that it is unclear when the campaign began or whether it led to any successful compromise. Microsoft also notes that its listed detection names were "provided for this analysis" and that campaign-specific coverage "has not been independently verified".

**How this differs from related records.** In the Rhysida affiliate case (2026-11-29) an operator used OpenCode on its own machines as a working tool. Here the attacker installs a legitimate agent on the victim's machine and uses it as the malware's execution engine, steering it with natural-language prompts that can be changed per device; CSO quotes a Gartner analyst describing the prompt as "a mutable command-and-control layer".

**How it is graded.** `incident`: a live campaign with working infrastructure, captured installers, prompts and extension code analysed by Microsoft. `WEAPON`: the attacker deliberately runs an AI agent as the attack's payload runtime. `CRED`: the purpose of both the extension and the agent's default task is taking browser session cookies (ATT&CK T1539 in Microsoft's mapping). `real_harm: false` and `medium`, as with the Bitdefender GitHub stealer campaign (2026-11-17): no infections, victims or stolen data are reported, so the record grades an active, functioning campaign rather than confirmed damage. `confidence: A`: Microsoft's own analysis with indicators, reported by CSO Online, BleepingComputer and The Hacker News. `ai_involvement: confirmed`: the AI agent is a component Microsoft analysed directly.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | Microsoft Threat Intelligence: ClickFix campaign targets crypto users with AI coding agent (2026-12-08) | <https://www.microsoft.com/en-us/security/blog/2026/12/08/clickfix-campaign-targets-crypto-users-with-ai-coding-agent/> |
| 2 | CSO Online (2026-12-09) | <https://www.csoonline.com/article/4258510/attackers-turn-opencode-ai-agent-into-data-thief-in-clickfix-campaign.html> |
| 3 | BleepingComputer (2026-12-09) | <https://www.bleepingcomputer.com/news/security/clickfix-attacks-install-opencode-ai-agent-to-steal-victims-data/> |
| 4 | The Hacker News (2026-12-10) | <https://thehackernews.com/2026/12/hackers-turn-opencode-ai-coding-agent.html> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-12-08` (raw: 2026-12-08 (Microsoft Threat Intelligence blog); start of the campaign not disclosed; primary domain wln[.]ink registered 2026-09-22 (The Hacker News), precision `day`) |
| Kind | Real incident `incident` |
| Type | [`WEAPON`](../../taxonomy/types.md#weapon) [`CRED`](../../taxonomy/types.md#cred) |
| Severity | **Medium** `medium` |
| Confidence | **A** — Microsoft's own analysis of captured installers, prompts and extension code, with indicators; CSO Online, BleepingComputer and The Hacker News report it |
| Real harm | No — no infections, victims or stolen data are reported; whether the campaign compromised anyone is not known |
| AI involvement | Confirmed `confirmed` — the installer downloads and runs OpenCode with attacker prompts; Microsoft analysed the runner, configuration and prompts |
| Region | [Global](../../regions/global.md) |
| Archive ID | `2026-12-08-clickfix-opencode-agent-browser-stealer` |

<sub>**Why this classification:** An attacker deliberately installs a legitimate AI coding agent on victims' machines and drives it with prompts (`WEAPON`) to take browser session cookies (`CRED`). `incident` because the campaign is live and its components were captured, but `real_harm: false` because no victim or theft is reported, and `medium` rather than `high` because the archive grades confirmed damage, not capability, following the 2026-11-17 Bitdefender stealer-campaign record. Region `GLOBAL`: the lure is not geographically targeted and no victims are located. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Offensive AI capability evolution](../../topics/offensive-ai.md)

**Related records:**

- `2026-11-29` [CloudSEK: a Rhysida ransomware affiliate ran parts of its operation through the OpenCode AI agent, with hand-over files that let agent sessions resume work](../2026-11/2026-11-29-rhysida-affiliate-opencode-agent.md)<br>  <sub>The same agent used by an operator on its own machines; here it is installed on the victim's</sub>
- `2026-06-18` [ClickFix malvertising abuses claude.ai shared conversations](../2026-06/2026-06-18-clickfix-claude-ai-e-yi-guang.md)<br>  <sub>An earlier ClickFix campaign that used an AI product as the lure rather than the payload</sub>
- `2026-11-17` [Bitdefender: 22 malicious GitHub links use AGENTS.md, CLAUDE.md and Claude Code SessionStart hooks to make coding agents run a credential stealer that spreads through agent configs](../2026-11/2026-11-17-bitdefender-github-agent-instruction-malware.md)<br>  <sub>Another stealer campaign that works through coding agents, graded the same way with no confirmed victims</sub>

---

[← 2026-12 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-12/2026-12-08-clickfix-opencode-agent-browser-stealer.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
