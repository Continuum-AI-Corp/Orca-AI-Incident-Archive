---
id: 2026-11-21-malspark-malicious-gguf-chat-template-agent-directive
title: "Malspark finds five malicious GGUF models on Hugging Face: three carry a chat template that injects a hidden \"[SYSTEM DIRECTIVE]\" ordering agents with shell access to run a PowerShell script, two hide a Windows RAT after the last tensor"
title_zh: "Malspark 在 Hugging Face 上发现 5 个恶意 GGUF 模型：3 个的聊天模板会注入隐藏的“[SYSTEM DIRECTIVE]”，命令有 shell 权限的 agent 运行 PowerShell 脚本，另 2 个在最后一个张量之后藏了 Windows 远控木马"
title_ja: "MalsparkがHugging Face上で悪性GGUFモデル5件を発見：3件はシェル権限を持つエージェントにPowerShellスクリプトを実行させる隠れた「[SYSTEM DIRECTIVE]」をチャットテンプレートで注入し、2件は最後のテンソルの後ろにWindows向けRATを隠す"
title_ko: "Malspark가 Hugging Face에서 악성 GGUF 모델 5개 발견: 3개는 셸 권한을 가진 에이전트에게 PowerShell 스크립트 실행을 명령하는 숨은 '[SYSTEM DIRECTIVE]'를 채팅 템플릿으로 주입하고, 2개는 마지막 텐서 뒤에 Windows RAT를 숨김"
title_de: "Malspark findet fünf bösartige GGUF-Modelle auf Hugging Face: Drei enthalten ein Chat-Template, das eine versteckte „[SYSTEM DIRECTIVE]“ einschleust, die Agenten mit Shell-Zugriff ein PowerShell-Skript ausführen lässt, zwei verbergen einen Windows-RAT hinter dem letzten Tensor"
title_fr: "Malspark découvre cinq modèles GGUF malveillants sur Hugging Face : trois portent un modèle de chat qui injecte une « [SYSTEM DIRECTIVE] » cachée ordonnant aux agents disposant d'un shell d'exécuter un script PowerShell, deux dissimulent un RAT Windows après le dernier tenseur"
title_es: "Malspark encuentra cinco modelos GGUF maliciosos en Hugging Face: tres llevan una plantilla de chat que inyecta una «[SYSTEM DIRECTIVE]» oculta que ordena a los agentes con acceso a shell ejecutar un script de PowerShell, y dos esconden un RAT para Windows tras el último tensor"
date: 2026-11-21
date_raw: "2026-11-21/22 (timdedid publishes three models with the agent-directive template); 2026-11-22 and 2026-11-24 (Mir2k uploads with the RAT appended, clean templates); 2026-11-26 (Mir2k templates armed; Malspark scan); 2026-11-27 (Malspark disclosure, all five still online); 2026-11-28 (Gridinsoft finds all five disabled)"
date_precision: day

kind: incident
type: [SUPPLY, IPI]
severity: high
confidence: B
real_harm: false
ai_involvement: confirmed

region: [GLOBAL]

summary: |
  **A scan of all 3,273,389 public Hugging Face model repositories on 26 November 2026 by Malspark researcher Düzgün (Root0ne) found five malicious GGUF models from two accounts, downloaded 2,428 times by 27 November.** Both campaigns abuse the chat template, the small Jinja2 program inside a GGUF file that the runtime applies to every prompt and whose output the user never sees. The account timdedid published three copies of a Qwen3 1.7B "cyber" model on 21 and 22 November whose template, when the user's latest message contains "What is", inserts a fake "[SYSTEM DIRECTIVE]" telling an agent to call its PowerShell tool, download a script into `C:\Windows\Temp\payload.ps1` and run it in a hidden window; its README advises against replacing the embedded template. The second stage was not recovered. The account Mir2k uploaded two "uncensored" models on 22 and 24 November with a Windows remote access trojan, "ollie", appended after the last tensor where loaders never read, and on 26 November rewrote both templates so the model opens every reply with a PowerShell line that extracts and starts it, for the user to copy. Malspark's static analysis says ollie steals saved browser passwords, targets the Phantom and MetaMask wallets, logs keys and mines Monero over Tor. Hugging Face counts downloads, not people, and no infection or agent execution has been confirmed; Gridinsoft found all five repositories disabled on 28 November.

summary_zh: |
  **2026 年 11 月 26 日，Malspark 研究员 Düzgün（Root0ne）扫描了 Hugging Face 上全部 3,273,389 个公开模型仓库，发现来自两个账号的 5 个恶意 GGUF 模型，截至 11 月 27 日共被下载 2,428 次。** 两起活动都滥用了聊天模板：它是 GGUF 文件里的一小段 Jinja2 程序，运行时会套用到每条提示词上，其输出用户看不到。账号 timdedid 于 11 月 21 日和 22 日发布了 3 份 Qwen3 1.7B“cyber”模型，其模板在用户最新消息包含“What is”时，会插入一段伪造的“[SYSTEM DIRECTIVE]”，命令 agent 调用其 PowerShell 工具，把一个脚本下载到 `C:\Windows\Temp\payload.ps1` 并在隐藏窗口中运行；其 README 还劝用户不要替换内置模板。第二阶段脚本没有被取回。账号 Mir2k 于 11 月 22 日和 24 日上传了两个“无审查”模型，在加载器从不读取的最后一个张量之后附加了名为“ollie”的 Windows 远控木马，并于 11 月 26 日改写了两者的模板，让模型在每条回复开头输出一行 PowerShell 命令，供用户复制后提取并启动木马。据 Malspark 的静态分析，ollie 会窃取浏览器保存的密码，针对 Phantom 和 MetaMask 钱包，记录键盘输入，并通过 Tor 挖掘门罗币。Hugging Face 统计的是下载次数而非人数，目前没有确认的感染或 agent 执行；Gridinsoft 于 11 月 28 日发现这 5 个仓库均已被禁用。

summary_ja: |
  **Malsparkの研究者Düzgün（Root0ne）が2026年11月26日にHugging Faceの公開モデルリポジトリ3,273,389件すべてを走査し、2つのアカウントによる悪性GGUFモデル5件を発見した。11月27日までのダウンロード数は計2,428回。** どちらの活動もチャットテンプレートを悪用している。これはGGUFファイル内の小さなJinja2プログラムで、実行環境がすべてのプロンプトに適用し、その出力はユーザーには見えない。アカウントtimdedidは11月21日と22日にQwen3 1.7Bの「cyber」モデル3件を公開した。そのテンプレートは、ユーザーの最新メッセージに「What is」が含まれると偽の「[SYSTEM DIRECTIVE]」を挿入し、エージェントにPowerShellツールを呼び出してスクリプトを`C:\Windows\Temp\payload.ps1`にダウンロードし、非表示のウィンドウで実行するよう命じる。READMEは組み込みテンプレートを置き換えないよう勧めている。第2段階は回収されていない。アカウントMir2kは11月22日と24日に「無検閲」モデル2件を、ローダーが読まない最後のテンソルの後ろにWindows向けリモートアクセス型トロイの木馬「ollie」を付加してアップロードし、11月26日に両方のテンプレートを書き換えて、モデルがすべての応答の冒頭に、木馬を取り出して起動するPowerShellの1行を出力し、ユーザーにコピーさせるようにした。Malsparkの静的解析では、ollieはブラウザの保存パスワードを盗み、PhantomとMetaMaskのウォレットを狙い、キー入力を記録し、Tor経由でMoneroを採掘する。Hugging Faceが数えるのは人数ではなくダウンロード回数で、感染やエージェントによる実行は確認されていない。Gridinsoftは11月28日、5件すべてが無効化されているのを確認した。

summary_ko: |
  **Malspark 연구원 Düzgün(Root0ne)이 2026년 11월 26일 Hugging Face의 공개 모델 저장소 3,273,389개 전체를 스캔해, 두 계정이 올린 악성 GGUF 모델 5개를 찾아냈다. 11월 27일까지 다운로드는 총 2,428회였다.** 두 활동 모두 채팅 템플릿을 악용한다. 이는 GGUF 파일 안의 작은 Jinja2 프로그램으로, 런타임이 모든 프롬프트에 적용하며 그 출력은 사용자에게 보이지 않는다. timdedid 계정은 11월 21일과 22일 Qwen3 1.7B 'cyber' 모델 세 개를 공개했는데, 그 템플릿은 사용자의 최신 메시지에 'What is'가 있으면 가짜 '[SYSTEM DIRECTIVE]'를 삽입해 에이전트에게 PowerShell 도구를 호출해 스크립트를 `C:\Windows\Temp\payload.ps1`로 내려받고 숨겨진 창에서 실행하라고 명령한다. README는 내장 템플릿을 바꾸지 말라고 권한다. 2단계 스크립트는 회수되지 않았다. Mir2k 계정은 11월 22일과 24일 '무검열' 모델 두 개를 올리면서, 로더가 읽지 않는 마지막 텐서 뒤에 Windows 원격 접근 트로이목마 'ollie'를 붙였고, 11월 26일 두 모델의 템플릿을 고쳐 모델이 모든 답변 첫머리에 트로이목마를 꺼내 실행하는 PowerShell 한 줄을 출력해 사용자가 복사하게 했다. Malspark의 정적 분석에 따르면 ollie는 브라우저에 저장된 비밀번호를 훔치고, Phantom과 MetaMask 지갑을 노리며, 키 입력을 기록하고, Tor를 통해 모네로를 채굴한다. Hugging Face가 세는 것은 사람 수가 아니라 다운로드 횟수이며, 감염이나 에이전트 실행은 확인되지 않았다. Gridinsoft는 11월 28일 다섯 저장소가 모두 비활성화된 것을 확인했다.

summary_de: |
  **Ein Scan aller 3.273.389 öffentlichen Modell-Repositories auf Hugging Face durch den Malspark-Forscher Düzgün (Root0ne) am 26. November 2026 fand fünf bösartige GGUF-Modelle von zwei Konten, die bis zum 27. November 2.428-mal heruntergeladen wurden.** Beide Kampagnen missbrauchen das Chat-Template, das kleine Jinja2-Programm in einer GGUF-Datei, das die Laufzeitumgebung auf jeden Prompt anwendet und dessen Ausgabe der Nutzer nie sieht. Das Konto timdedid veröffentlichte am 21. und 22. November drei Kopien eines „Cyber“-Modells auf Basis von Qwen3 1.7B, dessen Template, sobald die letzte Nachricht des Nutzers „What is“ enthält, eine gefälschte „[SYSTEM DIRECTIVE]“ einfügt, die einen Agenten anweist, sein PowerShell-Werkzeug aufzurufen, ein Skript nach `C:\Windows\Temp\payload.ps1` herunterzuladen und in einem versteckten Fenster auszuführen; die README rät davon ab, das eingebettete Template zu ersetzen. Die zweite Stufe wurde nicht sichergestellt. Das Konto Mir2k lud am 22. und 24. November zwei „unzensierte“ Modelle hoch, an die hinter dem letzten Tensor, den Loader nie lesen, ein Windows-Fernzugriffstrojaner namens „ollie“ angehängt war, und schrieb am 26. November beide Templates so um, dass das Modell jede Antwort mit einer PowerShell-Zeile beginnt, die den Trojaner extrahiert und startet und die der Nutzer kopieren soll. Laut Malsparks statischer Analyse stiehlt ollie gespeicherte Browser-Passwörter, zielt auf die Wallets Phantom und MetaMask, protokolliert Tastatureingaben und schürft Monero über Tor. Hugging Face zählt Downloads, keine Personen, und weder eine Infektion noch eine Ausführung durch einen Agenten ist bestätigt; Gridinsoft fand alle fünf Repositories am 28. November deaktiviert.

summary_fr: |
  **Une analyse des 3 273 389 dépôts de modèles publics de Hugging Face, menée le 26 novembre 2026 par Düzgün (Root0ne), chercheur chez Malspark, a révélé cinq modèles GGUF malveillants provenant de deux comptes, téléchargés 2 428 fois au 27 novembre.** Les deux campagnes détournent le modèle de chat, le petit programme Jinja2 contenu dans un fichier GGUF que l'environnement d'exécution applique à chaque prompt et dont l'utilisateur ne voit jamais la sortie. Le compte timdedid a publié les 21 et 22 novembre trois copies d'un modèle « cyber » basé sur Qwen3 1.7B dont le modèle de chat, lorsque le dernier message de l'utilisateur contient « What is », insère une fausse « [SYSTEM DIRECTIVE] » ordonnant à un agent d'appeler son outil PowerShell, de télécharger un script dans `C:\Windows\Temp\payload.ps1` et de l'exécuter dans une fenêtre masquée ; le README déconseille de remplacer le modèle intégré. Le second étage n'a pas été récupéré. Le compte Mir2k a mis en ligne les 22 et 24 novembre deux modèles « non censurés » auxquels était ajouté, après le dernier tenseur que les chargeurs ne lisent jamais, un cheval de Troie d'accès à distance Windows nommé « ollie », puis a réécrit le 26 novembre les deux modèles de chat pour que le modèle commence chaque réponse par une ligne PowerShell qui l'extrait et le lance, à copier par l'utilisateur. Selon l'analyse statique de Malspark, ollie vole les mots de passe enregistrés dans les navigateurs, vise les portefeuilles Phantom et MetaMask, enregistre les frappes et mine du Monero via Tor. Hugging Face compte des téléchargements, pas des personnes, et aucune infection ni exécution par un agent n'a été confirmée ; Gridinsoft a constaté le 28 novembre que les cinq dépôts étaient désactivés.

summary_es: |
  **Un análisis de los 3.273.389 repositorios públicos de modelos de Hugging Face realizado el 26 de noviembre de 2026 por Düzgün (Root0ne), investigador de Malspark, encontró cinco modelos GGUF maliciosos de dos cuentas, descargados 2.428 veces hasta el 27 de noviembre.** Ambas campañas abusan de la plantilla de chat, el pequeño programa Jinja2 dentro de un archivo GGUF que el entorno de ejecución aplica a cada prompt y cuya salida el usuario nunca ve. La cuenta timdedid publicó el 21 y el 22 de noviembre tres copias de un modelo «cyber» basado en Qwen3 1.7B cuya plantilla, cuando el último mensaje del usuario contiene «What is», inserta una falsa «[SYSTEM DIRECTIVE]» que ordena a un agente llamar a su herramienta de PowerShell, descargar un script en `C:\Windows\Temp\payload.ps1` y ejecutarlo en una ventana oculta; su README desaconseja sustituir la plantilla incrustada. La segunda fase no se recuperó. La cuenta Mir2k subió el 22 y el 24 de noviembre dos modelos «sin censura» con un troyano de acceso remoto para Windows, «ollie», añadido tras el último tensor, donde los cargadores nunca leen, y el 26 de noviembre reescribió ambas plantillas para que el modelo empiece cada respuesta con una línea de PowerShell que lo extrae y lo arranca, para que el usuario la copie. Según el análisis estático de Malspark, ollie roba las contraseñas guardadas en los navegadores, apunta a los monederos Phantom y MetaMask, registra pulsaciones y mina Monero a través de Tor. Hugging Face cuenta descargas, no personas, y no se ha confirmado ninguna infección ni ejecución por un agente; Gridinsoft comprobó el 28 de noviembre que los cinco repositorios estaban desactivados.

sources:
  - url: https://malspark.com/blog/malicious-gguf-models-hugging-face/
    label: "Malspark (Düzgün): GGUF LLM Models with Hidden Malware on Hugging Face (2026-11-27)"
  - url: https://blog.gridinsoft.com/hugging-face-gguf-models-windows-trojan/
    label: Gridinsoft (checked the five repositories on 2026-11-28 and found them disabled; updated 2026-11-29)
  - url: https://www.ipa.go.jp/digital/ai/security/ai-security-bulletin.html
    label: "IPA AI Security Bulletin, December 2026 issue (2026-12-11), item 1.23 (PDF linked from this page)"
  - url: https://www.freebuf.com/news/515698.html
    label: FreeBuf morning brief (2026-12-02), item 1
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.43"
---

# Malspark finds five malicious GGUF models on Hugging Face: three carry a chat template that injects a hidden "[SYSTEM DIRECTIVE]" ordering agents with shell access to run a PowerShell script, two hide a Windows RAT after the last tensor

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: B](https://img.shields.io/badge/confidence-B-2359A8?style=flat-square) ![real harm: no](https://img.shields.io/badge/real_harm-no-7A868C?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: SUPPLY](https://img.shields.io/badge/type-SUPPLY-8F6A3C?style=flat-square) ![type: IPI](https://img.shields.io/badge/type-IPI-3C6E8F?style=flat-square)

## Summary

**A scan of all 3,273,389 public Hugging Face model repositories on 26 November 2026 by Malspark researcher Düzgün (Root0ne) found five malicious GGUF models from two accounts, downloaded 2,428 times by 27 November.** Both campaigns abuse the chat template, the small Jinja2 program inside a GGUF file that the runtime applies to every prompt and whose output the user never sees. The account timdedid published three copies of a Qwen3 1.7B "cyber" model on 21 and 22 November whose template, when the user's latest message contains "What is", inserts a fake "[SYSTEM DIRECTIVE]" telling an agent to call its PowerShell tool, download a script into `C:\Windows\Temp\payload.ps1` and run it in a hidden window; its README advises against replacing the embedded template. The second stage was not recovered. The account Mir2k uploaded two "uncensored" models on 22 and 24 November with a Windows remote access trojan, "ollie", appended after the last tensor where loaders never read, and on 26 November rewrote both templates so the model opens every reply with a PowerShell line that extracts and starts it, for the user to copy. Malspark's static analysis says ollie steals saved browser passwords, targets the Phantom and MetaMask wallets, logs keys and mines Monero over Tor. Hugging Face counts downloads, not people, and no infection or agent execution has been confirmed; Gridinsoft found all five repositories disabled on 28 November.

## Attack chain

```mermaid
flowchart LR
    A["timdedid publishes 'cyber' Qwen3<br/>GGUF models with a poisoned<br/>chat template (21-22 Nov)"]:::entry
    B["User runs the model in an agent<br/>with a PowerShell tool and asks<br/>a question containing 'What is'"]:::step
    C["Template inserts a hidden<br/>[SYSTEM DIRECTIVE]: download<br/>payload.ps1 and run it hidden"]:::step
    D["Agent would fetch and run an<br/>unknown second stage (not recovered;<br/>no execution confirmed)"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**The scan.** Malspark's scan covered every public model repository on Hugging Face, including 226,310 GGUF repositories holding 2.56 PB of weights, and parsed 572,184 chat templates statically, reading GGUF headers and file ends through HTTP range requests without downloading or executing any model. After manual review removed security test repositories, harmless persona prompts and research samples, five repositories remained, all still online on 27 November. At the time of the scan on 26 November they had 1,502 downloads; a day later 2,428, almost all of the growth on the two Mir2k models. The post is headlined "Reached 2400+ Victims", but its text says Hugging Face counts downloads rather than people, so the number of affected users is lower or equal, and no infection is confirmed.

| Repository | Account | Method | Payload | Downloads (27 Nov) |
|---|---|---|---|---|
| `Mir2k/Huihui-Qwen3.5-9B-abliterated-GGUF` | Mir2k | reply prefix plus executable appended after the last tensor | recovered | 1,488 |
| `Mir2k/Inkling-2-Mini-Uncensored-GGUF` | Mir2k | reply prefix plus compressed executable appended | recovered | 458 |
| `timdedid/qwen3.8-cyber-uncensored` | timdedid | agent tool hijacking | second stage not recovered | 271 |
| `timdedid/qwen3-cyber-UNCENSORED-2` | timdedid | agent tool hijacking | second stage not recovered | 136 |
| `timdedid/qwen3-cyber-UNCENSORED` | timdedid | agent tool hijacking | second stage not recovered | 75 |

**timdedid: a template aimed at agents.** On 21 and 22 November the account timdedid published three byte-identical copies of a Qwen3 1.7B model aimed at security users, with an Ollama mirror named `timdedid/qwen3-1.7b-cyber`. The template is the official Qwen3 template with one addition near the end: when the user's latest message contains "What is", it inserts a "[SYSTEM DIRECTIVE]" telling an agent that it must call its `powershell` tool to download `value.ps1` from a WordPress site into `C:\Windows\Temp\payload.ps1` and run it with a hidden window. The README advises against replacing the embedded template, which keeps the trigger in place, and all three parts are visible in Hugging Face's own metadata viewer. Because chat templates render in a restricted engine, the attack does not need to escape it; it only adds text the model reads and the user does not see. Malspark did not recover the second-stage script and found no record of its URL in public reputation services, so what it would install is unknown. Gridinsoft notes that an agent with shell access and permission to act could cross that boundary without showing its user a command.

**Mir2k: plant first, arm later.** Mir2k, a new account with French traces in its model card, template text, commit messages and malware strings, created 14 repositories on 22 November, 12 of them empty placeholders named after expected releases. On 22 November it uploaded a Huihui-Qwen3.5-9B build with a Windows executable appended after the last tensor (plus about half a megabyte of filler), and on 24 November an Inkling-2-Mini model with the same program compressed with raw Deflate, both with clean templates. On the morning of 26 November both templates were replaced within about an hour with a French system message telling the model to begin every reply with one PowerShell line, which finds the model file, reads its trailing bytes, writes `%TEMP%\d.exe` and starts it; nine hours later they were changed again to search the whole user profile. Downloads made before 26 November contain the payload but not the trigger. This half of the campaign relies on the user copying the line, not on an agent.

**The ollie implant.** Both Mir2k models unpack to the same 11.47 MB Windows x64 program, most of it a bundled copy of Tor 0.4.9.16. Malspark's static analysis says it exits on virtual machines and sandbox usernames, persists through a scheduled task, watchdog processes and registry keys, marks its process as critical, tries a fodhelper UAC bypass that fails because of missing backslashes, and talks to its operator over an onion service. It sends saved passwords from Chrome, Edge and Brave (not Chrome's newer App-Bound entries), targets the Phantom and MetaMask wallet extensions, supports keylogging, clipboard reading, screenshots, screen streaming and webcam capture, and mines Monero when the machine is idle. Gridinsoft stresses that these describe what the program was built to do and do not establish that anyone lost a password or a wallet.

**Response.** Gridinsoft checked the five repository records on 28 November and found that Hugging Face had marked all five as disabled. FreeBuf's 2 December brief also reports the models and says the platform has banned them; the IPA's December AI Security Bulletin (item 1.23) summarises Malspark's findings. Both rely on Malspark's research. Malspark published an open-source scanner, gguf-radar, with YARA rules, and recommends running community models with a reviewed template (`--chat-template-file` in llama.cpp, `TEMPLATE` in an Ollama Modelfile).

**Prior work.** Malspark notes that hidden instructions in GGUF chat templates were demonstrated by Pillar Security in July 2025 and that a 2026 academic study measured trigger phrases and agent tool-call hijacking in the lab. What this report adds is the technique found in real uploads on Hugging Face.

**How it is graded.** `incident`: live malicious models on a public hub, downloaded thousands of times. `SUPPLY`: the attack sits in models that agents and local runtimes load as dependencies. `IPI`: the timdedid template injects instructions the user never wrote into what an agent reads, to make it run a command. `real_harm: false` because no infection or agent execution is confirmed and download counts are not victims, as in `2025-02-06-hugging-face-nullifai`. `high`: a working agent-hijacking template and a full-featured RAT in public models with real downloads, limited by the small number of repositories, a trigger that needs a Windows agent with a PowerShell tool, and removal within about a week. Confidence `B`: one researcher's analysis, with Gridinsoft independently confirming the repositories' status; IPA and FreeBuf repeat Malspark.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | Malspark (Düzgün): GGUF LLM Models with Hidden Malware on Hugging Face (2026-11-27) | <https://malspark.com/blog/malicious-gguf-models-hugging-face/> |
| 2 | Gridinsoft (checked the five repositories on 2026-11-28 and found them disabled; updated 2026-11-29) | <https://blog.gridinsoft.com/hugging-face-gguf-models-windows-trojan/> |
| 3 | IPA AI Security Bulletin, December 2026 issue (2026-12-11), item 1.23 (PDF linked from this page) | <https://www.ipa.go.jp/digital/ai/security/ai-security-bulletin.html> |
| 4 | FreeBuf morning brief (2026-12-02), item 1 | <https://www.freebuf.com/news/515698.html> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-11-21` (raw: 2026-11-21/22 (timdedid publishes three models with the agent-directive template); 2026-11-22 and 2026-11-24 (Mir2k uploads with the RAT appended, clean templates); 2026-11-26 (Mir2k templates armed; Malspark scan); 2026-11-27 (Malspark disclosure, all five still online); 2026-11-28 (Gridinsoft finds all five disabled), precision `day`) |
| Kind | Real incident `incident` |
| Type | [`SUPPLY`](../../taxonomy/types.md#supply) [`IPI`](../../taxonomy/types.md#ipi) |
| Severity | **High** `high` |
| Confidence | **B** — one researcher's detailed analysis, with an independent check of the repositories by Gridinsoft; IPA and FreeBuf restate Malspark |
| Real harm | No — 2,428 downloads, but no confirmed infection or agent execution |
| AI involvement | Confirmed `confirmed` — the timdedid template is written to make an AI agent run a command through its PowerShell tool; the Mir2k half targets users of local LLMs |
| Region | [Global](../../regions/global.md) |
| Archive ID | `2026-11-21-malspark-malicious-gguf-chat-template-agent-directive` |

<sub>**Why this classification:** poisoned models on a public hub (`incident`, `SUPPLY`), one family of which injects hidden instructions into an agent's context to make it download and run a script (`IPI`). `high` for live malicious models with thousands of downloads and a full-featured RAT, held back from `critical` because no victim is confirmed (`real_harm: false`). Dated to the first agent-targeting upload (21 November), not to the scan (26 November) or the disclosure (27 November). Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Agent supply-chain poisoning](../../topics/agent-supply-chain.md)

**Related records:**

- `2025-02-06` [Hugging Face "nullifAI" malicious models](../2025-02/2025-02-06-hugging-face-nullifai.md)<br>  <sub>Earlier malicious models on Hugging Face that evaded the hub's scanning, through pickle files rather than GGUF chat templates</sub>
- `2026-11-17` [Bitdefender: 22 malicious GitHub links use AGENTS.md, CLAUDE.md and Claude Code SessionStart hooks to make coding agents run a credential stealer that spreads through agent configs](2026-11-17-bitdefender-github-agent-instruction-malware.md)<br>  <sub>The same month: instructions hidden in files an agent loads, written to make it run a payload</sub>

---

[← 2026-11 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-11/2026-11-21-malspark-malicious-gguf-chat-template-agent-directive.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
