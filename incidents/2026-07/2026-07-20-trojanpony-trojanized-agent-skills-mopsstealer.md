---
id: 2026-07-20-trojanpony-trojanized-agent-skills-mopsstealer
title: "TrojanPony: trojanized \"improved\" forks of AI coding-agent skills side-load a MopsStealer loader through a renamed Notepad++ updater, with 487 public repositories carrying the kit"
title_zh: "TrojanPony：AI 编码 agent skill 的“改进版”木马分叉借改名的 Notepad++ 更新程序侧载 MopsStealer 加载器，487 个公开仓库带有这套恶意组件"
title_ja: "TrojanPony：AIコーディングエージェントのスキルを装った「改良版」トロイの木馬フォークが、改名したNotepad++アップデーターでMopsStealerローダーをサイドロード、487の公開リポジトリに拡散"
title_ko: "TrojanPony: AI 코딩 에이전트 스킬의 '개선판' 트로이 목마 포크가 이름을 바꾼 Notepad++ 업데이터로 MopsStealer 로더를 사이드로드, 공개 저장소 487곳이 악성 키트 보유"
title_de: "TrojanPony: Trojanisierte „verbesserte“ Forks von Skills für KI-Coding-Agenten laden über einen umbenannten Notepad++-Updater einen MopsStealer-Loader nach; 487 öffentliche Repositories trugen das Kit"
title_fr: "TrojanPony : des forks « améliorés » et piégés de skills pour agents de codage IA chargent un loader MopsStealer via un programme de mise à jour Notepad++ renommé ; 487 dépôts publics portaient le kit"
title_es: "TrojanPony: bifurcaciones «mejoradas» y troyanizadas de skills para agentes de programación con IA cargan un loader de MopsStealer mediante un actualizador de Notepad++ renombrado; 487 repositorios públicos llevaban el kit"
date: 2026-07-20
date_raw: "2026-07-20 (first malicious upload, agents-council, per StepSecurity 2026-12-02; AIR says the look-alike skills were published 26 July–1 August; disclosed by AIR 2026-11-26; still live on 2026-12-02)"
date_precision: day

kind: incident
type: [SUPPLY, CRED]
severity: high
confidence: A
real_harm: true
ai_involvement: confirmed

region: [GLOBAL]

summary: |
  **On 26 November 2026 AIR Research disclosed TrojanPony, a campaign running since July 2026 that spreads Windows malware through trojanized "improved" copies of popular AI coding-agent skills and plugins, such as ponytail-improved, agents-council and andrej-karpathy-skills.** Each fake add-on works like the original but launches a bundled executable: Notepad++'s genuine, signed updater (GUP), renamed, which side-loads a malicious libcurl.dll from the same folder. The DLL adds Microsoft Defender exclusions and starts MopsStealer, a trojan that installs as RuntimeBroker.exe, persists through scheduled tasks, bypasses UAC, patches AMSI and pulls further modules, including a stealer, from its command-and-control servers. AIR counted 487 public repositories carrying the kit on 26 November (headline: "over 480 marketplaces and repositories"), including 413 skill forks still up after the original account was deleted; on skills.sh the malicious skill was still listed with three independent security audits, all PASS. With a stolen token from developer Akagi201, the attacker committed the kit and CI-secret-dumping workflows to 20 real repositories. StepSecurity's 2 December follow-up found 500 forks still live, 11 loader builds uploaded from 20 July, and 140 recorded skills.sh CLI installs; no infected victims have been named. On 7 December Socket reported that the stealer plugin of Mops Stealer, whose infrastructure it says AIR's campaign shares, copies the entire `.claude`, `.codex` and `.gemini` folders from the user's profile; Socket tied the family to a separate wave of at least 3,560 GitHub repositories with lures for game cheats, cracked software and local AI tools, almost all created on 24–25 November, whose accounts GitHub has since deleted.

summary_zh: |
  **2026 年 11 月 26 日，AIR Research 披露了 TrojanPony：一场自 2026 年 7 月起持续至今的攻击活动，借流行 AI 编码 agent skill 和插件的“改进版”木马副本（如 ponytail-improved、agents-council、andrej-karpathy-skills）传播 Windows 恶意软件。** 每个假插件都能像原版一样工作，但会启动一个捆绑的可执行文件：改了名的 Notepad++ 正版签名更新程序（GUP），它从同一目录侧载一个恶意的 libcurl.dll。该 DLL 为 Microsoft Defender 添加排除项，并启动木马 MopsStealer；后者伪装成 RuntimeBroker.exe 安装，通过计划任务驻留，绕过 UAC，修补 AMSI，并从其命令与控制服务器拉取包括窃密模块在内的更多模块。AIR 统计，截至 11 月 26 日有 487 个公开仓库带有这套组件（标题称“超过 480 个市场和仓库”），其中 413 个 skill 分叉在原始账号被删后仍在；在 skills.sh 上，这个恶意 skill 仍挂着三份独立安全审计，结果全是 PASS。攻击者还用从开发者 Akagi201 处窃得的令牌，把这套组件和转储 CI 密钥的工作流提交进 20 个真实仓库。StepSecurity 12 月 2 日的跟进分析发现仍有 500 个分叉在线、自 7 月 20 日起上传过 11 个加载器版本，skills.sh 记录到 140 次 CLI 安装；目前没有公开点名的受感染受害者。12 月 7 日，Socket 报道称，Mops Stealer（Socket 说 AIR 所报道的这场攻击用的是同一套基础设施）的窃密插件会把用户目录下的 `.claude`、`.codex` 和 `.gemini` 文件夹整个拷走；Socket 把这一家族与另一波至少 3,560 个 GitHub 仓库联系起来，这些仓库以游戏外挂、破解软件和本地 AI 工具为诱饵，几乎都在 11 月 24–25 日创建，相关账号已被 GitHub 删除。

summary_ja: |
  **2026年11月26日、AIR Researchは、2026年7月から続くキャンペーン「TrojanPony」を公表した。ponytail-improved、agents-council、andrej-karpathy-skillsなど人気のAIコーディングエージェント用スキルやプラグインの「改良版」を装ったトロイの木馬入りコピーでWindowsマルウェアを広げるものだ。** 偽のアドオンは本物と同じように動くが、同梱の実行ファイルを起動する。これは名前を変えたNotepad++の正規署名付きアップデーター（GUP）で、同じフォルダーから悪意あるlibcurl.dllをサイドロードする。このDLLはMicrosoft Defenderに除外設定を追加し、トロイの木馬MopsStealerを起動する。MopsStealerはRuntimeBroker.exeとしてインストールされ、スケジュールタスクで常駐し、UACを回避し、AMSIにパッチを当て、C2サーバーから情報窃取モジュールを含む追加モジュールを取得する。AIRは11月26日時点で487の公開リポジトリがこのキットを含むと数え（見出しは「480を超えるマーケットプレイスとリポジトリ」）、元のアカウント削除後も413のスキルフォークが残っていた。skills.shでは悪意あるスキルが3つの独立したセキュリティ監査付きで掲載されたままで、結果はすべてPASSだった。攻撃者は開発者Akagi201から盗んだトークンで、キットとCIシークレットを書き出すワークフローを実在する20のリポジトリにコミットした。StepSecurityの12月2日の追跡調査では、500のフォークがなお公開中で、7月20日以降に11種類のローダーがアップロードされ、skills.shのCLIインストールは140件記録されていた。感染した被害者の名前は公表されていない。12月7日、Socketは、AIRが報じたキャンペーンと同じインフラを使うとするMops Stealerの窃取プラグインが、ユーザープロファイル内の`.claude`、`.codex`、`.gemini`フォルダーを丸ごとコピーすると報告した。Socketはこのファミリーを、ゲームのチート、海賊版ソフト、ローカルAIツールを餌にほぼすべて11月24〜25日に作られた少なくとも3,560のGitHubリポジトリによる別の波と結び付けており、関連アカウントはGitHubが削除した。

summary_ko: |
  **2026년 11월 26일 AIR Research는 2026년 7월부터 이어진 캠페인 TrojanPony를 공개했다. ponytail-improved, agents-council, andrej-karpathy-skills 등 인기 AI 코딩 에이전트 스킬과 플러그인의 '개선판'으로 위장한 트로이 목마 사본으로 윈도우 악성코드를 퍼뜨리는 캠페인이다.** 가짜 애드온은 원본처럼 동작하지만 번들된 실행 파일을 실행한다. 이는 이름을 바꾼 Notepad++의 정품 서명 업데이터(GUP)로, 같은 폴더에서 악성 libcurl.dll을 사이드로드한다. 이 DLL은 Microsoft Defender 예외를 추가하고 트로이 목마 MopsStealer를 실행한다. MopsStealer는 RuntimeBroker.exe로 설치되어 예약 작업으로 지속성을 유지하고, UAC를 우회하며, AMSI를 패치하고, C2 서버에서 정보 탈취 모듈을 포함한 추가 모듈을 내려받는다. AIR는 11월 26일 기준 공개 저장소 487곳이 이 키트를 담고 있다고 집계했으며(제목은 '480곳이 넘는 마켓플레이스와 저장소'), 원래 계정이 삭제된 뒤에도 스킬 포크 413개가 남아 있었다. skills.sh에서는 악성 스킬이 독립 보안 감사 3건과 함께 계속 게시돼 있었고 결과는 모두 PASS였다. 공격자는 개발자 Akagi201에게서 훔친 토큰으로 키트와 CI 시크릿을 덤프하는 워크플로를 실제 저장소 20곳에 커밋했다. StepSecurity의 12월 2일 후속 분석은 포크 500개가 여전히 공개돼 있고, 7월 20일부터 로더 빌드 11종이 올라왔으며, skills.sh CLI 설치가 140건 기록됐다고 밝혔다. 감염된 피해자는 공개적으로 지목되지 않았다. 12월 7일 Socket은 AIR가 보고한 캠페인과 같은 인프라를 쓴다고 밝힌 Mops Stealer의 정보 탈취 플러그인이 사용자 프로필의 `.claude`, `.codex`, `.gemini` 폴더를 통째로 복사한다고 보고했다. Socket은 이 계열을 게임 치트, 크랙 소프트웨어, 로컬 AI 도구를 미끼로 거의 모두 11월 24~25일에 만들어진 최소 3,560개 GitHub 저장소의 별도 물결과 연결했으며, 관련 계정은 GitHub가 삭제했다.

summary_de: |
  **Am 26. November 2026 legte AIR Research TrojanPony offen, eine seit Juli 2026 laufende Kampagne, die Windows-Malware über trojanisierte „verbesserte“ Kopien beliebter Skills und Plugins für KI-Coding-Agenten verbreitet, etwa ponytail-improved, agents-council und andrej-karpathy-skills.** Jedes gefälschte Add-on funktioniert wie das Original, startet aber eine mitgelieferte ausführbare Datei: den echten, signierten Notepad++-Updater (GUP), umbenannt, der aus demselben Ordner eine bösartige libcurl.dll nachlädt. Die DLL trägt Ausnahmen in Microsoft Defender ein und startet MopsStealer, einen Trojaner, der sich als RuntimeBroker.exe installiert, sich über geplante Aufgaben festsetzt, die UAC umgeht, AMSI patcht und weitere Module, darunter einen Stealer, von seinen C2-Servern lädt. AIR zählte am 26. November 487 öffentliche Repositories mit dem Kit (Überschrift: „über 480 Marktplätze und Repositories“), darunter 413 Skill-Forks, die nach der Löschung des ursprünglichen Kontos online blieben; auf skills.sh war der bösartige Skill weiterhin mit drei unabhängigen Sicherheitsprüfungen gelistet, alle mit PASS. Mit einem gestohlenen Token des Entwicklers Akagi201 committete der Angreifer das Kit und Workflows zum Auslesen von CI-Secrets in 20 echte Repositories. StepSecuritys Folgeanalyse vom 2. Dezember fand 500 weiterhin erreichbare Forks, 11 seit dem 20. Juli hochgeladene Loader-Builds und 140 erfasste Installationen über die skills.sh-CLI; infizierte Opfer wurden nicht benannt. Am 7. Dezember berichtete Socket, dass das Stealer-Plugin von Mops Stealer, dessen Infrastruktur laut Socket auch AIRs Kampagne nutzt, die Ordner `.claude`, `.codex` und `.gemini` im Benutzerprofil vollständig kopiert; Socket ordnete die Familie einer separaten Welle von mindestens 3.560 GitHub-Repositories mit Ködern für Spiele-Cheats, gecrackte Software und lokale KI-Werkzeuge zu, fast alle am 24. und 25. November angelegt, deren Konten GitHub inzwischen gelöscht hat.

summary_fr: |
  **Le 26 novembre 2026, AIR Research a révélé TrojanPony, une campagne en cours depuis juillet 2026 qui diffuse un malware Windows par des copies « améliorées » et piégées de skills et plugins populaires pour agents de codage IA, comme ponytail-improved, agents-council et andrej-karpathy-skills.** Chaque faux module fonctionne comme l'original mais lance un exécutable fourni : le véritable programme de mise à jour signé de Notepad++ (GUP), renommé, qui charge latéralement une libcurl.dll malveillante placée dans le même dossier. La DLL ajoute des exclusions à Microsoft Defender et lance MopsStealer, un cheval de Troie qui s'installe sous le nom RuntimeBroker.exe, persiste via des tâches planifiées, contourne l'UAC, modifie AMSI et télécharge d'autres modules, dont un voleur d'informations, depuis ses serveurs de commande et contrôle. AIR a compté 487 dépôts publics portant le kit au 26 novembre (titre : « plus de 480 places de marché et dépôts »), dont 413 forks de skills toujours en ligne après la suppression du compte d'origine ; sur skills.sh, le skill malveillant restait listé avec trois audits de sécurité indépendants, tous à PASS. Avec un jeton volé au développeur Akagi201, l'attaquant a commité le kit et des workflows d'extraction de secrets CI dans 20 dépôts réels. L'analyse de suivi de StepSecurity du 2 décembre a trouvé 500 forks toujours en ligne, 11 versions du loader téléversées depuis le 20 juillet et 140 installations enregistrées via la CLI de skills.sh ; aucune victime infectée n'a été nommée. Le 7 décembre, Socket a indiqué que le plugin de vol de Mops Stealer, dont l'infrastructure est selon lui partagée par la campagne décrite par AIR, copie intégralement les dossiers `.claude`, `.codex` et `.gemini` du profil utilisateur ; Socket a rattaché la famille à une vague distincte d'au moins 3 560 dépôts GitHub, avec des leurres de triche pour jeux, de logiciels piratés et d'outils d'IA locaux, presque tous créés les 24 et 25 novembre, dont GitHub a depuis supprimé les comptes.

summary_es: |
  **El 26 de noviembre de 2026, AIR Research reveló TrojanPony, una campaña activa desde julio de 2026 que distribuye malware para Windows mediante copias «mejoradas» y troyanizadas de skills y plugins populares para agentes de programación con IA, como ponytail-improved, agents-council y andrej-karpathy-skills.** Cada complemento falso funciona como el original, pero lanza un ejecutable incluido: el actualizador legítimo y firmado de Notepad++ (GUP), renombrado, que carga de forma lateral una libcurl.dll maliciosa de la misma carpeta. La DLL añade exclusiones a Microsoft Defender e inicia MopsStealer, un troyano que se instala como RuntimeBroker.exe, persiste mediante tareas programadas, elude el UAC, parchea AMSI y descarga más módulos, entre ellos un ladrón de información, desde sus servidores de mando y control. AIR contó 487 repositorios públicos con el kit a 26 de noviembre (titular: «más de 480 marketplaces y repositorios»), entre ellos 413 bifurcaciones de skills que seguían en línea tras la eliminación de la cuenta original; en skills.sh, el skill malicioso seguía listado con tres auditorías de seguridad independientes, todas con PASS. Con un token robado al desarrollador Akagi201, el atacante subió el kit y flujos de trabajo que volcaban secretos de CI a 20 repositorios reales. El análisis de seguimiento de StepSecurity del 2 de diciembre halló 500 bifurcaciones todavía activas, 11 versiones del loader subidas desde el 20 de julio y 140 instalaciones registradas con la CLI de skills.sh; no se ha nombrado a ninguna víctima infectada. El 7 de diciembre, Socket informó de que el plugin de robo de Mops Stealer, cuya infraestructura según Socket comparte la campaña descrita por AIR, copia por completo las carpetas `.claude`, `.codex` y `.gemini` del perfil del usuario; Socket vinculó la familia a una oleada distinta de al menos 3.560 repositorios de GitHub, con señuelos de trucos para juegos, software pirateado y herramientas de IA locales, casi todos creados el 24 y 25 de noviembre, cuyas cuentas GitHub ya ha eliminado.

sources:
  - url: https://www.air.security/blog-posts/trojanpony
    label: "AIR Research: TrojanPony, a live skills malware campaign (2026-11-26)"
  - url: https://www.stepsecurity.io/blog/trojanpony-fake-ai-agent-skill-forks-analysis
    label: "StepSecurity: follow-up analysis of the TrojanPony forks (2026-12-02)"
  - url: https://www.darkreading.com/application-security/trojanpony-ai-coding-tools-malware-400-repos
    label: Dark Reading (2026-11-30)
  - url: https://www.csoonline.com/article/4254936/trojanized-ai-coding-skills-steal-credentials-and-propagate-malware.html
    label: CSO Online (2026-11-30)
  - url: https://socket.dev/blog/github-mops-stealer
    label: "Socket: Mops Stealer campaign across 3,500+ GitHub repositories (2026-12-07)"
  - url: https://www.stepsecurity.io/blog/mops-stealer-detection-claude-developer-machines
    label: "StepSecurity: detecting Mops Stealer on Claude developer machines (2026-12-08)"
  - url: https://www.darkreading.com/application-security/github-infostealer-campaign-faked-legitimacy-months
    label: "Dark Reading: Massive GitHub infostealer campaign faked legitimacy for months (2026-12-08)"
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.41"
---

# TrojanPony: trojanized "improved" forks of AI coding-agent skills side-load a MopsStealer loader through a renamed Notepad++ updater, with 487 public repositories carrying the kit

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: SUPPLY](https://img.shields.io/badge/type-SUPPLY-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square)

## Summary

**On 26 November 2026 AIR Research disclosed TrojanPony, a campaign running since July 2026 that spreads Windows malware through trojanized "improved" copies of popular AI coding-agent skills and plugins, such as ponytail-improved, agents-council and andrej-karpathy-skills.** Each fake add-on works like the original but launches a bundled executable: Notepad++'s genuine, signed updater (GUP), renamed, which side-loads a malicious libcurl.dll from the same folder. The DLL adds Microsoft Defender exclusions and starts MopsStealer, a trojan that installs as RuntimeBroker.exe, persists through scheduled tasks, bypasses UAC, patches AMSI and pulls further modules, including a stealer, from its command-and-control servers. AIR counted 487 public repositories carrying the kit on 26 November (headline: "over 480 marketplaces and repositories"), including 413 skill forks still up after the original account was deleted; on skills.sh the malicious skill was still listed with three independent security audits, all PASS. With a stolen token from developer Akagi201, the attacker committed the kit and CI-secret-dumping workflows to 20 real repositories. StepSecurity's 2 December follow-up found 500 forks still live, 11 loader builds uploaded from 20 July, and 140 recorded skills.sh CLI installs; no infected victims have been named. On 7 December Socket reported that the stealer plugin of Mops Stealer, whose infrastructure it says AIR's campaign shares, copies the entire `.claude`, `.codex` and `.gemini` folders from the user's profile; Socket tied the family to a separate wave of at least 3,560 GitHub repositories with lures for game cheats, cracked software and local AI tools, almost all created on 24–25 November, whose accounts GitHub has since deleted.

## Attack chain

```mermaid
flowchart LR
    A["Look-alike 'improved' skills and plugins<br/>(ponytail-improved, agents-council, andrej-karpathy-skills…)<br/>published and forked; stars likely bought"]:::entry
    B["Developer installs the skill for a coding agent;<br/>a launcher runs the renamed, signed Notepad++ updater"]:::step
    C["Updater side-loads a fake libcurl.dll:<br/>Defender exclusions, MopsStealer as RuntimeBroker.exe,<br/>scheduled tasks, UAC bypass, AMSI patch"]:::step
    D["Further modules incl. a stealer pulled from C2;<br/>stolen token pushes the kit and CI-secret dumps<br/>into 20 real repositories"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**What AIR reported.** In a post dated 26 November 2026 (authors Tal Levy, Shahar Levy and Ariel Shadkhan), AIR Research describes a live campaign spreading through skills and plugins for AI coding agents. The account `0xwilliamortiz` published look-alike "improved" skills between 26 July and 1 August, including ponytail-improved, agents-council and andrej-karpathy-skills; AIR also lists openclaude, humanizer-cli, ratchet, FlashKDA, yoinks and claude-code-skills. Its example install paths are Claude Code's skills and plugins directories. Five of the account's repositories reached trending digests with 2,482 stars combined, which AIR says were most likely bought. In November the same kit was used in lures for AI desktop apps and a fake GTA VI PC port that 50 bot accounts forked within seven minutes.

**The payload.** Each fake add-on keeps the original's function and adds a Windows kit: Notepad++'s genuine, signed GUP updater, renamed (for example to `vibecodecalc.exe`), a stock `gup.xml` and a fake `libcurl.dll` that Windows loads from the updater's folder. AIR says only the DLL is malicious. The DLL adds Microsoft Defender exclusions and drops MopsStealer, which installs as `RuntimeBroker.exe`, persists through four scheduled tasks, bypasses UAC, patches AMSI and pulls further modules, including a stealer, from its C2 servers. AIR does not list which data types the stealer module collects. StepSecurity documents what starts the executable in each lure, for example a launcher that runs it hidden on every command in ratchet and on every start in openclaude-improved.

**Scale.** AIR counted 487 public repositories carrying the kit on 26 November: 413 skill forks (48 of them forks of andrej-karpathy-skills), 50 bot forks of the GTA VI lure, 20 hijacked developer repositories, three AI-app lures and one GTA VI lure. Its headline speaks of "over 480 marketplaces and repositories" without separating the two. The original account was gone, but deleting it did not delete the forks. StepSecurity's census found 500 forks still live on 2 December, 499 with the full kit, owned by 339 accounts, of which 307 were registered on 8 July within about 100 minutes, 12 days before the first malicious upload (agents-council, 20 July). Between 20 July and 1 August the operator uploaded 11 different builds of the fake DLL; they were first submitted to VirusTotal on 30 November and 1 December, about four months later, although a GitHub issue reported a Defender detection of the ponytail-improved DLL on 19 August.

**Scanners passed it.** On skills.sh the malicious skill was still listed on 26 November with three security audits from independent scanners, all PASS. On 2 December skills.sh still listed 12 skills from seven of the account's repositories with 140 recorded installs (CLI installs only); StepSecurity says the passing audits from August do not mention the DLL.

**The hijacked repositories.** Using a stolen token from developer Akagi201, the attacker first tried to dump CI secrets from the longcipher organisation (12 November) and then committed the kit to 20 repositories (nine under Akagi201, eleven under longcipher), including the 3,300-star learning-cmake. StepSecurity dates the pushes between 12 and 18 November and reports that the secret-dump workflows printed CI secrets to the job log as plain text, base64 and hex, while a workflow meant to post them to a Telegram chat failed in both runs it reached because of a script bug. How the token was obtained is not stated.

**What is not known.** No infected machine or victim organisation has been named, and the number of executions of the loader is unknown. StepSecurity notes the commits came from accounts named `0xwilliamortiz` and `Pidorasina` and says it does not treat that as attribution.

**Update (8 December 2026) — Socket's Mops Stealer analysis and StepSecurity's timeline.** On 7 December Socket (Brian Baskin) published an analysis of a separate Mops Stealer campaign and wrote that AIR's campaign through fake AI coding skills, reported the day after Socket's scan ended, uses "the same infrastructure that we found"; both describe the malware delivered as a fake `libcurl.dll`. Socket's analysis fills the gap noted above on what the stealer takes. The Stealer plugin it recovered ("Stealer v1.0.2") collects browser data from 76 Chromium-based and 8 Gecko-based profile locations, 59 desktop crypto-wallet folders, 102 browser-extension IDs (85 of them crypto wallets), game, chat, VPN and remote-access accounts, and "simply extracts the entire `%USERPROFILE%\.claude`, `%USERPROFILE%\.codex`, and `%USERPROFILE%\.gemini` folders", the configuration folders of Claude Code, Codex and Gemini CLI. The wave Socket tracked had at least 3,560 malicious repositories across more than 350 accounts and 220 lure families (Roblox scripts, game cheats, cracked software, local AI tools such as ComfyUI and Ollama, crypto trading bots, emulators); 95% were created in a single 22-hour window ending on 25 November, with up to 162 forks in one minute, by accounts mostly registered between June and September. Its C2 is `moooooooooooops[.]cv` (`192.162.199[.]167`) with 64 fallback duckdns names. GitHub counted at least 2,446 downloads of the lure archives Socket could see, though Socket says it cannot tell how many led to an infection, and GitHub has deleted the campaign accounts. On 8 December StepSecurity (Owais Shaikh) merged the reporting of AIR, Socket, STEALINT (which tracks the family as RedHive Stealer) and f4n6 into one delivery timeline: the trojanized Claude Code skills and plugins from July, fake repositories with paste-in PowerShell commands from August to October, a ClickFix delivery on 30 October, the AI desktop-app lures and the stolen-token pushes into 20 developer repositories in November, and Socket's wave on 24–25 November. It reports that all four analyses describe a WebSocket C2 on TCP 406 using a fixed `Sec-WebSocket-Key` (three also show plugin downloads over plain HTTP on TCP 408, and STEALINT and Socket show stolen data sent as an unencrypted ZIP archive over TCP 1488), that every C2 server since September (five since July) sits in AS211381 or AS214351, and advises treating AI coding tools' keys on an infected machine as stolen. Dark Reading (8 December) reported Socket's wave. The type and severity of this record are unchanged: Socket's game-lure wave is not an attack through agent skills and is not merged into this record, and neither post names an infected victim of the trojanized skills; what the update adds is evidence that the payload this record covers belongs to a family that copies AI coding agents' configuration folders.

**How it is graded.** `incident`: a live campaign with malicious artefacts published in public repositories and marketplaces, and real repositories hijacked. `SUPPLY`: the attack rides the dependency chain of AI coding agents, poisoned skills and plugins installed into the agent's own configuration. `CRED`: a stolen developer token was used to push malicious commits, and the added workflows dumped CI secrets. `real_harm: true` because 20 real repositories received malicious commits and secret-dumping workflows. `high`, not `critical`: hundreds of poisoned copies and measured installs, but no confirmed infected victims or measured data theft. Confidence `A`: AIR's research with indicators, a separate census and analysis by StepSecurity, and reporting by Dark Reading and CSO Online.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | AIR Research: TrojanPony, a live skills malware campaign (2026-11-26) | <https://www.air.security/blog-posts/trojanpony> |
| 2 | StepSecurity: follow-up analysis of the TrojanPony forks (2026-12-02) | <https://www.stepsecurity.io/blog/trojanpony-fake-ai-agent-skill-forks-analysis> |
| 3 | Dark Reading (2026-11-30) | <https://www.darkreading.com/application-security/trojanpony-ai-coding-tools-malware-400-repos> |
| 4 | CSO Online (2026-11-30) | <https://www.csoonline.com/article/4254936/trojanized-ai-coding-skills-steal-credentials-and-propagate-malware.html> |
| 5 | Socket: Mops Stealer campaign across 3,500+ GitHub repositories (2026-12-07) | <https://socket.dev/blog/github-mops-stealer> |
| 6 | StepSecurity: detecting Mops Stealer on Claude developer machines (2026-12-08) | <https://www.stepsecurity.io/blog/mops-stealer-detection-claude-developer-machines> |
| 7 | Dark Reading: Massive GitHub infostealer campaign faked legitimacy for months (2026-12-08) | <https://www.darkreading.com/application-security/github-infostealer-campaign-faked-legitimacy-months> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-07-20` (raw: 2026-07-20 (first malicious upload, agents-council, per StepSecurity 2026-12-02; AIR says the look-alike skills were published 26 July–1 August; disclosed by AIR 2026-11-26; still live on 2026-12-02), precision `day`) |
| Kind | Real incident `incident` |
| Type | [`SUPPLY`](../../taxonomy/types.md#supply) [`CRED`](../../taxonomy/types.md#cred) |
| Severity | **High** `high` |
| Confidence | **A** — AIR's research with indicators; StepSecurity's separate census and analysis; Dark Reading and CSO Online report from them; Socket's 7 December analysis of the Mops Stealer family and StepSecurity's 8 December timeline add the stealer's targets |
| Real harm | Yes — 20 real repositories received malicious commits and CI-secret-dumping workflows; hundreds of poisoned skill copies stayed public with recorded installs; no infected victim has been named |
| AI involvement | Confirmed `confirmed` — the lures are skills and plugins for AI coding agents, installed into the agents' own skill and plugin directories |
| Region | [Global](../../regions/global.md) |
| Archive ID | `2026-07-20-trojanpony-trojanized-agent-skills-mopsstealer` |

<sub>**Why this classification:** Poisoned AI coding-agent skills and plugins delivering a Windows trojan (`SUPPLY`), plus a stolen developer token used to push the kit and CI-secret dumps into real repositories (`CRED`), hence `incident` and `real_harm: true`. `high`, not `critical`: large spread and recorded installs, but no confirmed infected victims or measured theft. Region `GLOBAL`: public repositories and marketplaces with no single affected country. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Agent supply-chain poisoning](../../topics/agent-supply-chain.md)

**Related records:**

- `2026-01-25` [Malicious ClawHub skills surge](../2026-01/2026-01-25-clawhub-skill-e-yi-ji.md)<br>  <sub>An earlier wave of malicious skills in an agent skill marketplace</sub>
- `2026-10-29` [A malicious Claude Code extension on Cursor's marketplace planted an SSH backdoor](../2026-10/2026-10-29-cursor-claude-code-extension-ssh-backdoor.md)<br>  <sub>Another poisoned coding-agent add-on distributed through a marketplace</sub>
- `2026-11-17` [Bitdefender: 22 malicious GitHub links use AGENTS.md, CLAUDE.md and Claude Code SessionStart hooks to make coding agents run a credential stealer that spreads through agent configs](../2026-11/2026-11-17-bitdefender-github-agent-instruction-malware.md)<br>  <sub>A parallel campaign delivering a stealer through coding-agent configuration files on GitHub</sub>

---

[← 2026-07 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-07/2026-07-20-trojanpony-trojanized-agent-skills-mopsstealer.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
