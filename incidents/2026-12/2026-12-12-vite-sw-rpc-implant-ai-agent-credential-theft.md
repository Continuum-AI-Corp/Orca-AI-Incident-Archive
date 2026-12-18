---
id: 2026-12-12-vite-sw-rpc-implant-ai-agent-credential-theft
title: "Attackers exploit Vite CVE-2026-140097 a day after its KEV listing to plant an in-memory /_sw_rpc implant that takes Claude Code, Codex, Gemini CLI and Antigravity logins first, then gains root and plants an SSH key"
title_zh: "攻击者在 Vite CVE-2026-140097 列入 KEV 一天后即加以利用，植入驻留内存的 /_sw_rpc 后门，先偷 Claude Code、Codex、Gemini CLI 和 Antigravity 的登录凭据，再提权到 root 并植入 SSH 密钥"
title_ja: "攻撃者がVite CVE-2026-140097のKEV登録翌日にこれを悪用し、メモリ常駐型の/_sw_rpcインプラントを設置。まずClaude Code、Codex、Gemini CLI、Antigravityのログイン情報を奪い、続いてroot権限を得てSSH鍵を仕込む"
title_ko: "공격자들이 Vite CVE-2026-140097이 KEV에 등재된 다음 날 이를 악용해 메모리 상주형 /_sw_rpc 임플란트를 심다, Claude Code·Codex·Gemini CLI·Antigravity 로그인부터 가져간 뒤 root 권한을 얻고 SSH 키를 심어"
title_de: "Angreifer nutzen Vite CVE-2026-140097 einen Tag nach der KEV-Aufnahme aus und setzen ein speicherresidentes /_sw_rpc-Implantat ein, das zuerst Logins von Claude Code, Codex, Gemini CLI und Antigravity abgreift, dann Root-Rechte erlangt und einen SSH-Schlüssel hinterlegt"
title_fr: "Des attaquants exploitent la faille Vite CVE-2026-140097 un jour après son inscription au KEV pour implanter en mémoire une porte dérobée /_sw_rpc qui vole d'abord les identifiants de Claude Code, Codex, Gemini CLI et Antigravity, puis obtient root et pose une clé SSH"
title_es: "Atacantes explotan la falla de Vite CVE-2026-140097 un día después de su inclusión en el KEV para instalar en memoria un implante /_sw_rpc que roba primero los accesos de Claude Code, Codex, Gemini CLI y Antigravity, y luego obtiene root y planta una clave SSH"
date: 2026-12-12
date_raw: "2026-12-12 15:41:53 UTC (first request on Lupovis sensors; payload v2 19:14:51 UTC, v3 22:34:36 UTC; runs continued to 2026-12-13 04:23 UTC); Vite advisory GHSA-p4f5-76q4-ffq7 2026-11-10; CISA KEV added 2026-12-11; Lupovis write-up 2026-12-13; The Hacker News and Infosecurity Magazine 2026-12-14; Dailysecu 2026-12-18"
date_precision: day

kind: incident
type: [CRED]
severity: high
confidence: B
real_harm: false
ai_involvement: confirmed

region: [GLOBAL]

summary: |
  **On 12 December 2026 at 15:41 UTC, less than a day after CISA added Vite's CVE-2026-140097 to its Known Exploited Vulnerabilities catalog, a new toolkit began exploiting the flaw against Lupovis's Vite dev-server sensors and installing an in-memory implant whose first job is to take the logins of AI coding agents.** The bug (CVSS 9.1, fixed on 10 November) lets anyone who can reach a network-exposed Vite dev server inject code into a virtual module and run it in the developer's Node process. The payload hooks every HTTP and HTTPS server in that process, so that any POST to a path ending in `/_sw_rpc` runs attacker JavaScript, and makes the process ignore the usual stop signals. It reads `~/.claude/.credentials.json`, `~/.claude.json` and, on macOS, the Keychain item "Claude Code-credentials"; `~/.codex/auth.json`; Google tokens held by Antigravity and the Gemini CLI; opencode, OpenClaw and Hermes files; and the configuration of API relays used to share or resell AI subscriptions. It then takes root through passwordless sudo or the Docker socket, adds the operator's SSH key and sends back the victim's own private key, with every result returned inside the attacker's own requests rather than to a callback server. Lupovis saw three payload versions in under seven hours, sent from 48 addresses in 20 countries, 33 of which run web applications of their own and look like hijacked relays. It reports no confirmed victims and does not name the operator, and nothing in the sources suggests the attacker used AI.

summary_zh: |
  **2026 年 12 月 12 日 15:41 UTC，在 CISA 把 Vite 的 CVE-2026-140097 列入已知被利用漏洞目录还不到一天时，一套新的攻击工具开始利用该漏洞攻击 Lupovis 的 Vite 开发服务器诱捕传感器，并植入一个驻留内存的后门，它的第一件事就是拿走 AI 编码 agent 的登录凭据。** 这个漏洞（CVSS 9.1，11 月 10 日已修复）让任何能访问到暴露在网络上的 Vite 开发服务器的人，把代码注入一个虚拟模块，并在开发者的 Node 进程里运行。载荷会挂钩该进程里所有 HTTP 和 HTTPS 服务器，使得任何发往以 `/_sw_rpc` 结尾路径的 POST 请求都会执行攻击者的 JavaScript，并让进程无视常规的停止信号。它读取 `~/.claude/.credentials.json`、`~/.claude.json`，在 macOS 上还读取钥匙串条目“Claude Code-credentials”；读取 `~/.codex/auth.json`；读取 Antigravity 和 Gemini CLI 持有的 Google 令牌；读取 opencode、OpenClaw 和 Hermes 的文件；以及用于共享或转卖 AI 订阅的 API 中转工具的配置。随后它借免密 sudo 或 Docker 套接字拿到 root，加入操作者的 SSH 密钥，并把受害者自己的私钥传回，所有结果都夹在攻击者自己的请求的响应里返回，而不是发往回连服务器。Lupovis 在不到七个小时里看到三个载荷版本，来自 20 个国家的 48 个地址，其中 33 个运行着自己的 Web 应用，看起来是被劫持的中转机。它没有报告任何确认的受害者，也没有点名操作者；来源中没有任何内容表明攻击者使用了 AI。

summary_ja: |
  **2026年12月12日15:41（UTC）、CISAがViteのCVE-2026-140097を既知の悪用された脆弱性カタログに加えてから1日もたたないうちに、新たなツールキットがLupovisのVite開発サーバー用センサーに対してこの欠陥を悪用し始め、メモリ常駐型のインプラントを設置した。その最初の仕事はAIコーディングエージェントのログイン情報を奪うことだ。** このバグ（CVSS 9.1、11月10日に修正済み）により、ネットワークに公開されたVite開発サーバーに到達できる者は誰でも仮想モジュールにコードを注入し、開発者のNodeプロセス内で実行できる。ペイロードはそのプロセス内のすべてのHTTP・HTTPSサーバーにフックをかけ、`/_sw_rpc`で終わるパスへのPOSTがすべて攻撃者のJavaScriptとして実行されるようにし、通常の停止シグナルを無視させる。`~/.claude/.credentials.json`、`~/.claude.json`、macOSではキーチェーン項目「Claude Code-credentials」、`~/.codex/auth.json`、AntigravityとGemini CLIが保持するGoogleトークン、opencode・OpenClaw・Hermesのファイル、AIサブスクリプションの共有や転売に使われるAPIリレーの設定を読み取る。続いてパスワード不要のsudoかDockerソケットでrootを取り、攻撃者のSSH鍵を追加し、被害者自身の秘密鍵を送り返す。結果はすべてコールバックサーバーではなく攻撃者自身のリクエストへの応答の中で返される。Lupovisは7時間足らずで3つのペイロード版を確認した。送信元は20か国の48アドレスで、うち33は独自のWebアプリを動かしており、乗っ取られた中継機とみられる。確認された被害者は報告されておらず、攻撃者の名前も挙げられていない。攻撃者がAIを使ったことを示す記述は情報源にない。

summary_ko: |
  **2026년 12월 12일 15:41(UTC), CISA가 Vite의 CVE-2026-140097을 알려진 악용 취약점 목록에 추가한 지 하루도 지나지 않아, 새로운 툴킷이 Lupovis의 Vite 개발 서버 센서를 상대로 이 결함을 악용하기 시작했고, 메모리 상주형 임플란트를 설치했다. 이 임플란트의 첫 임무는 AI 코딩 에이전트의 로그인 정보를 가져가는 것이다.** 이 버그(CVSS 9.1, 11월 10일 수정)로 인해 네트워크에 노출된 Vite 개발 서버에 접근할 수 있는 누구나 가상 모듈에 코드를 주입해 개발자의 Node 프로세스 안에서 실행할 수 있다. 페이로드는 그 프로세스의 모든 HTTP·HTTPS 서버에 훅을 걸어 `/_sw_rpc`로 끝나는 경로로 오는 모든 POST를 공격자의 JavaScript로 실행하게 만들고, 일반적인 종료 신호를 무시하게 한다. `~/.claude/.credentials.json`, `~/.claude.json`, macOS에서는 키체인 항목 "Claude Code-credentials", `~/.codex/auth.json`, Antigravity와 Gemini CLI가 보유한 Google 토큰, opencode·OpenClaw·Hermes 파일, AI 구독을 공유하거나 되파는 데 쓰이는 API 릴레이 설정을 읽는다. 이어 비밀번호 없는 sudo나 Docker 소켓으로 root를 얻고, 운영자의 SSH 키를 추가하며, 피해자 본인의 개인 키를 되돌려 보낸다. 모든 결과는 콜백 서버가 아니라 공격자 자신의 요청에 대한 응답 안에 담겨 돌아온다. Lupovis는 7시간이 안 되는 동안 페이로드 버전 세 개를 확인했으며, 이는 20개국 48개 주소에서 왔고 그중 33개는 자체 웹 애플리케이션을 운영하고 있어 탈취된 중계 서버로 보인다. 확인된 피해자는 보고되지 않았고 운영자도 지목되지 않았으며, 공격자가 AI를 썼다는 내용은 출처에 없다.

summary_de: |
  **Am 12. Dezember 2026 um 15:41 UTC, weniger als einen Tag nachdem CISA die Vite-Lücke CVE-2026-140097 in ihren Katalog bekannter ausgenutzter Schwachstellen aufgenommen hatte, begann ein neues Toolkit, die Lücke gegen die Vite-Dev-Server-Sensoren von Lupovis auszunutzen und ein speicherresidentes Implantat einzusetzen, dessen erste Aufgabe es ist, die Logins von KI-Coding-Agenten abzugreifen.** Der Fehler (CVSS 9,1, am 10. November behoben) erlaubt jedem, der einen im Netz erreichbaren Vite-Dev-Server ansprechen kann, Code in ein virtuelles Modul einzuschleusen und im Node-Prozess des Entwicklers auszuführen. Die Nutzlast hängt sich in jeden HTTP- und HTTPS-Server dieses Prozesses ein, sodass jeder POST auf einen Pfad, der auf `/_sw_rpc` endet, Angreifer-JavaScript ausführt, und lässt den Prozess die üblichen Stoppsignale ignorieren. Sie liest `~/.claude/.credentials.json`, `~/.claude.json` und unter macOS den Schlüsselbund-Eintrag „Claude Code-credentials"; `~/.codex/auth.json`; Google-Tokens von Antigravity und der Gemini CLI; Dateien von opencode, OpenClaw und Hermes; sowie die Konfiguration von API-Relays, mit denen KI-Abos geteilt oder weiterverkauft werden. Danach verschafft sie sich Root über passwortloses sudo oder den Docker-Socket, fügt den SSH-Schlüssel des Akteurs hinzu und schickt den privaten Schlüssel des Opfers zurück; alle Ergebnisse kommen in den Antworten auf die eigenen Anfragen des Angreifers zurück, nicht an einen Callback-Server. Lupovis sah in weniger als sieben Stunden drei Payload-Versionen, gesendet von 48 Adressen in 20 Ländern, von denen 33 eigene Webanwendungen betreiben und wie gekaperte Relays aussehen. Es meldet keine bestätigten Opfer und nennt den Akteur nicht; nichts in den Quellen deutet darauf hin, dass der Angreifer KI einsetzte.

summary_fr: |
  **Le 12 décembre 2026 à 15 h 41 UTC, moins d'un jour après l'inscription par la CISA de la faille Vite CVE-2026-140097 à son catalogue des vulnérabilités activement exploitées, une nouvelle boîte à outils a commencé à l'exploiter contre les capteurs de serveurs de développement Vite de Lupovis et à installer en mémoire un implant dont la première tâche est de prendre les identifiants des agents de codage IA.** Le bug (CVSS 9,1, corrigé le 10 novembre) permet à quiconque peut joindre un serveur de développement Vite exposé sur le réseau d'injecter du code dans un module virtuel et de l'exécuter dans le processus Node du développeur. La charge s'accroche à tous les serveurs HTTP et HTTPS de ce processus, de sorte que tout POST vers un chemin finissant par `/_sw_rpc` exécute du JavaScript de l'attaquant, et fait ignorer au processus les signaux d'arrêt habituels. Elle lit `~/.claude/.credentials.json`, `~/.claude.json` et, sous macOS, l'élément de trousseau « Claude Code-credentials » ; `~/.codex/auth.json` ; les jetons Google détenus par Antigravity et Gemini CLI ; des fichiers d'opencode, OpenClaw et Hermes ; et la configuration des relais d'API servant à partager ou revendre des abonnements IA. Elle obtient ensuite root via un sudo sans mot de passe ou le socket Docker, ajoute la clé SSH de l'opérateur et renvoie la clé privée de la victime, tous les résultats revenant dans les réponses aux propres requêtes de l'attaquant plutôt que vers un serveur de rappel. Lupovis a vu trois versions de la charge en moins de sept heures, envoyées depuis 48 adresses dans 20 pays, dont 33 font tourner leurs propres applications web et ressemblent à des relais détournés. Il ne signale aucune victime confirmée et ne nomme pas l'opérateur ; rien dans les sources n'indique que l'attaquant a utilisé l'IA.

summary_es: |
  **El 12 de diciembre de 2026 a las 15:41 UTC, menos de un día después de que la CISA añadiera la falla de Vite CVE-2026-140097 a su catálogo de vulnerabilidades explotadas conocidas, un nuevo kit empezó a explotarla contra los sensores de servidores de desarrollo Vite de Lupovis e instaló en memoria un implante cuya primera tarea es llevarse los accesos de los agentes de programación con IA.** El fallo (CVSS 9,1, corregido el 10 de noviembre) permite a cualquiera que alcance un servidor de desarrollo Vite expuesto en la red inyectar código en un módulo virtual y ejecutarlo en el proceso Node del desarrollador. La carga se engancha a todos los servidores HTTP y HTTPS de ese proceso, de modo que cualquier POST a una ruta que termine en `/_sw_rpc` ejecuta JavaScript del atacante, y hace que el proceso ignore las señales de parada habituales. Lee `~/.claude/.credentials.json`, `~/.claude.json` y, en macOS, el elemento del llavero «Claude Code-credentials»; `~/.codex/auth.json`; los tokens de Google que guardan Antigravity y Gemini CLI; archivos de opencode, OpenClaw y Hermes; y la configuración de los relés de API usados para compartir o revender suscripciones de IA. Después obtiene root mediante sudo sin contraseña o el socket de Docker, añade la clave SSH del operador y devuelve la clave privada de la víctima, y todos los resultados vuelven dentro de las respuestas a las propias peticiones del atacante, no hacia un servidor de retorno. Lupovis vio tres versiones de la carga en menos de siete horas, enviadas desde 48 direcciones en 20 países, 33 de las cuales ejecutan aplicaciones web propias y parecen relés secuestrados. No informa de víctimas confirmadas ni nombra al operador, y nada en las fuentes indica que el atacante usara IA.

sources:
  - url: https://www.lupovis.io/blog/vite-sw-rpc-backdoor-claude-codex-antigravity
    label: "Lupovis: A second Vite backdoor: _sw_rpc hides an RPC endpoint inside dev servers and steals Claude Code, Codex and Antigravity logins (2026-12-13)"
  - url: https://github.com/vitejs/vite/security/advisories/GHSA-p4f5-76q4-ffq7
    label: "Vite security advisory GHSA-p4f5-76q4-ffq7 (CVE-2026-140097, CVSS v4 9.1, published 2026-11-10)"
  - url: https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
    label: "CISA Known Exploited Vulnerabilities catalog, JSON feed (CVE-2026-140097 dateAdded 2026-12-11, dueDate 2026-12-14)"
  - url: https://thehackernews.com/2026/12/attackers-exploit-critical-vite-bug-to.html
    label: "The Hacker News: Attackers Exploit Critical Vite Bug to Plant Backdoor Targeting Claude Code and Codex (2026-12-14)"
  - url: https://www.infosecurity-magazine.com/news/vite-flaw-ai-coding-tool-logins/
    label: "Infosecurity Magazine: Vite Flaw Exploited to Steal AI Coding Tool Logins (2026-12-14)"
  - url: https://www.dailysecu.com/news/articleView.html?idxno=210246
    label: "Dailysecu (Korean, 2026-12-18)"
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.44"
---

# Attackers exploit Vite CVE-2026-140097 a day after its KEV listing to plant an in-memory /_sw_rpc implant that takes Claude Code, Codex, Gemini CLI and Antigravity logins first, then gains root and plants an SSH key

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: B](https://img.shields.io/badge/confidence-B-2359A8?style=flat-square) ![real harm: no](https://img.shields.io/badge/real_harm-no-7A868C?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-8F6A3C?style=flat-square)

## Summary

**On 12 December 2026 at 15:41 UTC, less than a day after CISA added Vite's CVE-2026-140097 to its Known Exploited Vulnerabilities catalog, a new toolkit began exploiting the flaw against Lupovis's Vite dev-server sensors and installing an in-memory implant whose first job is to take the logins of AI coding agents.** The bug (CVSS 9.1, fixed on 10 November) lets anyone who can reach a network-exposed Vite dev server inject code into a virtual module and run it in the developer's Node process. The payload hooks every HTTP and HTTPS server in that process, so that any POST to a path ending in `/_sw_rpc` runs attacker JavaScript, and makes the process ignore the usual stop signals. It reads `~/.claude/.credentials.json`, `~/.claude.json` and, on macOS, the Keychain item "Claude Code-credentials"; `~/.codex/auth.json`; Google tokens held by Antigravity and the Gemini CLI; opencode, OpenClaw and Hermes files; and the configuration of API relays used to share or resell AI subscriptions. It then takes root through passwordless sudo or the Docker socket, adds the operator's SSH key and sends back the victim's own private key, with every result returned inside the attacker's own requests rather than to a callback server. Lupovis saw three payload versions in under seven hours, sent from 48 addresses in 20 countries, 33 of which run web applications of their own and look like hijacked relays. It reports no confirmed victims and does not name the operator, and nothing in the sources suggests the attacker used AI.

## Attack chain

```mermaid
flowchart LR
    A["Network-exposed Vite dev server<br/>(CVE-2026-140097, CVSS 9.1,<br/>KEV-listed 11 Dec)"]:::entry
    B["Code injected through a virtual<br/>module runs in the developer's<br/>Node process"]:::step
    C["In-memory hook on every HTTP(S) server:<br/>POST */_sw_rpc runs attacker JavaScript;<br/>stop signals ignored"]:::step
    D["Claude Code, Codex, Gemini CLI, Antigravity<br/>and relay credentials read first; root via sudo<br/>or Docker; SSH key planted, private key taken"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**The flaw.** Vite's advisory GHSA-p4f5-76q4-ffq7 (CVE-2026-140097), published on 10 November 2026 and rated critical with a CVSS v4 score of 9.1, covers code injection through the `__vite-browser-external` and `__vite-optional-peer-dep` virtual modules: the dev server pastes the module name from the URL into a JavaScript template without escaping it. Lupovis explains the two consequences the kit uses: an injected `import '/@fs/<path>'` gets a file past Vite's `server.fs` check, and code hidden in the arguments of `import.meta.glob` or `new Worker` runs on the server, in the Node process, as the developer's user. Affected are Vite 4.0.0 to 6.4.5, 7.0.0 to 7.3.7, 8.0.0 to 8.1.6, 8.2.0 to 8.2.4 and 8.3.0 to 8.3.6, and vite-plus up to 1.5.0; fixed releases are 6.4.6, 7.3.8, 8.1.7, 8.2.5, 8.3.7 and vite-plus 1.5.1. Only dev servers reachable from the network are exposed (`vite --host`, `server.host`, or a dev container or preview environment that publishes the port). CISA's KEV feed lists the CVE as added on 11 December with a due date of 14 December; Lupovis notes that CISA's SSVC entry showed active exploitation by 21:03 on 11 December.

**What Lupovis saw (all times UTC).** The first request from the kit reached Lupovis's Vite sensors at 15:41:53 on 12 December, payload v1 from 15 relay addresses within 47 seconds; the first POST to `/_sw_rpc` followed 37 seconds later. Five more waves from 8 to 14 relays each ran between 16:32 and 19:08. Payload v2 appeared at 19:14:51 and v3, delivered through a two-step loader, at 22:34:36; the largest wave was 258 requests from 14 relays in 128 seconds. Runs from one or two relays continued roughly every 15 to 60 minutes until 04:23 on 13 December. A single run is a script of about 40 requests, sent twice: fingerprinting the dev server, injecting the payload by several routes (an inline `import.meta.glob`, a `new Worker` variant that returns its result as a comment on the next response, injected imports that read `/proc/self/environ`, `/root/.claude/.credentials.json` and `/root/.openclaw/openclaw.json` without running code, chunked uploads, and the v3 loader), retrying older `server.fs.deny` bypasses, and fetching config files where projects keep keys.

**The implant.** The payload patches Node's `http.Server.prototype.emit` and `https.Server.prototype.emit`, so every HTTP and HTTPS server in the process, Vite, its HMR socket and any API server in the same process, answers a POST to a path ending in `/_sw_rpc` by inflating the body, running it as JavaScript and replying `RCE_B64:<base64>`. The request never reaches Vite's middleware or logs. It also registers empty handlers for SIGINT, SIGTERM and SIGHUP, so Ctrl+C and a plain `kill` no longer stop the dev server; `kill -9` does, and a restart removes the in-memory hook. There is no callback server: results come back in Vite's error text, as a `//` comment slipped in front of the next response the server sends, or in the `/_sw_rpc` reply.

**AI coding tools first.** Lupovis says the implant "goes after the credentials of AI coding tools before anything else". It reads `~/.claude/.credentials.json` and `~/.claude.json`, and on macOS runs `security find-generic-password -s "Claude Code-credentials" -w` to pull Claude Code's OAuth login from the Keychain. It reads `~/.codex/auth.json`, and from v2 also greps for the Codex CLI OAuth client ID. It greps Antigravity's `state.vscdb` for Google refresh tokens, access tokens and the `antigravityAuthStatus` record, and reads Gemini CLI, opencode, OpenClaw and Hermes files and the configuration of API relays such as cli-proxy-api, 9router, sub2api and antigravity-claude-proxy, which Lupovis describes as tools people use to resell or share AI subscriptions. A broader sweep then reads `.env` files, Docker Compose and config files, cloud and Kubernetes credentials, every process environment and the FOFA, Shodan and other scanning-service keys the operator could use to find more dev servers, keeping lines that match a long list of key patterns that includes `claudeAiOauth`, `ANTHROPIC`, `OPENAI`, `GEMINI` and `OPENROUTER`. On Windows it reads the equivalent files, including Gemini's `oauth_creds.json` and the Claude and Codex credential files. Lupovis reads the v2 change, which dumps the Codex and Claude credential files whole instead of filtering them line by line, as a sign the operator was not getting the complete tokens back from v1.

**Root and a key for later.** If the user has passwordless sudo, the payload uses it; otherwise, if the user can reach the Docker socket, it starts a privileged container from an image already on the machine, mounts `/etc` and writes a NOPASSWD sudoers file for the user. It appends the operator's ed25519 key, labelled with the victim's user and host name, to `~/.ssh/authorized_keys` and `/root/.ssh/authorized_keys`, and returns the victim's own private SSH key, which Lupovis notes would still let the operator log in after the planted key is removed. It also reports whether anyone is using the machine, from open terminals and file ages.

**Why AI credentials, in Lupovis's reading.** A Vite dev server reachable from the internet is almost never production; it is a developer's cloud VM, dev container, preview environment or home lab, running as the developer's own user, whose home directory is where Claude Code, Codex, the Gemini CLI and Antigravity keep their logins. "Those logins are subscriptions and API quota that can be resold through the very relay tools the payload also targets," Lupovis writes; "they often carry access to company repositories and cloud accounts as well."

**The relays.** The kit came from 48 addresses on 39 networks in 20 countries; 16 of them sent the `/_sw_rpc` call. Most sit at hosting and cloud providers, a few on home broadband in South Korea, India and Brazil. When Lupovis scanned them, 33 were running a web application of their own and 29 had typical development ports open. Lupovis says this fits a pool of hijacked developer and small-business servers relaying the attack, but that it cannot prove those machines were taken through this bug.

**A second family on the same bug.** Lupovis distinguishes this kit from LILITH_VITE_V3, a family it has seen exploiting CVE-2026-140097 on its sensors since 15 November. The two share the bug, the `import.meta.glob` trick and an interest in AI tool credentials, but differ in trigger, hook point, exfiltration markers, privilege escalation, persistence and sources. This record covers only the `/_sw_rpc` kit.

**What is not established.** Lupovis's observations come from its own sensors; Infosecurity Magazine notes that Lupovis reported no confirmed victims, and Dailysecu notes that no count of real accounts taken has been published. Lupovis does not name or attribute the operator. Nothing in Lupovis's write-up or the coverage says the attacker used AI to build or run the kit. The Hacker News describes the Keychain item as coming from the "iCloud Keychain"; Lupovis's own text and code say only the macOS Keychain, which is what this record follows.

**How it is graded.** `incident`: a real, active exploitation campaign against an internet-facing flaw, captured with its payloads. `CRED` because the payload exists to take credentials and keys, AI coding agent logins first. Not `EXFIL`, because the only data shown leaving a machine is from Lupovis's sensors. `real_harm: false`: no victim is confirmed, and the hijacked look of the relays is Lupovis's inference, not proof that this bug compromised them. `high`: a CVSS 9.1 flaw on CISA's KEV list under active, multi-country exploitation by a kit that takes root and leaves persistence, which meets the archive's `high` bar even without a confirmed victim; not `critical` because no damage is confirmed. Confidence `B`: a threat-intelligence vendor's first-hand capture with decoded payloads, hashes and relay list, checked against the Vite advisory and CISA's KEV feed, with independent coverage by The Hacker News, Infosecurity Magazine and Dailysecu. `ai_involvement: confirmed` follows the archive's practice for campaigns whose payload targets AI agent credentials (see `2026-11-09-react2keys-ai-credential-theft-campaign`); it does not mean an AI system carried out the attack.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | Lupovis: A second Vite backdoor: _sw_rpc hides an RPC endpoint inside dev servers and steals Claude Code, Codex and Antigravity logins (2026-12-13) | <https://www.lupovis.io/blog/vite-sw-rpc-backdoor-claude-codex-antigravity> |
| 2 | Vite security advisory GHSA-p4f5-76q4-ffq7 (CVE-2026-140097, CVSS v4 9.1, published 2026-11-10) | <https://github.com/vitejs/vite/security/advisories/GHSA-p4f5-76q4-ffq7> |
| 3 | CISA Known Exploited Vulnerabilities catalog, JSON feed (CVE-2026-140097 dateAdded 2026-12-11, dueDate 2026-12-14) | <https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json> |
| 4 | The Hacker News: Attackers Exploit Critical Vite Bug to Plant Backdoor Targeting Claude Code and Codex (2026-12-14) | <https://thehackernews.com/2026/12/attackers-exploit-critical-vite-bug-to.html> |
| 5 | Infosecurity Magazine: Vite Flaw Exploited to Steal AI Coding Tool Logins (2026-12-14) | <https://www.infosecurity-magazine.com/news/vite-flaw-ai-coding-tool-logins/> |
| 6 | Dailysecu (Korean, 2026-12-18) | <https://www.dailysecu.com/news/articleView.html?idxno=210246> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-12-12` (raw: 2026-12-12 15:41:53 UTC (first request on Lupovis sensors; payload v2 19:14:51 UTC, v3 22:34:36 UTC; runs continued to 2026-12-13 04:23 UTC); Vite advisory GHSA-p4f5-76q4-ffq7 2026-11-10; CISA KEV added 2026-12-11; Lupovis write-up 2026-12-13; The Hacker News and Infosecurity Magazine 2026-12-14; Dailysecu 2026-12-18, precision `day`) |
| Kind | Real incident `incident` |
| Type | [`CRED`](../../taxonomy/types.md#cred) |
| Severity | **High** `high` |
| Confidence | **B** — Lupovis's first-hand sensor capture with decoded payloads and indicators, checked against the Vite advisory and the CISA KEV feed; The Hacker News, Infosecurity Magazine and Dailysecu report it |
| Real harm | No — seen on sensors only; no victim confirmed |
| AI involvement | Confirmed `confirmed` — the implant targets AI coding agent credentials (Claude Code, Codex, Gemini CLI, Antigravity, OpenClaw, Hermes) and AI subscription relays first; no source says the attacker used AI |
| Region | [Global](../../regions/global.md) |
| Archive ID | `2026-12-12-vite-sw-rpc-implant-ai-agent-credential-theft` |

<sub>**Why this classification:** active exploitation of a KEV-listed Vite flaw by a kit whose payload goes first for AI coding agent logins (`incident`, `CRED`). `real_harm: false` because the campaign is documented from sensors and no victim is confirmed. `high`, not `critical`: a CVSS 9.1 flaw under active exploitation with root escalation and persistence, but no confirmed damage. `ai_involvement: confirmed` reflects what the payload targets, as with React2Keys, not any use of AI by the attacker. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Agent infrastructure exposure](../../topics/agent-infra.md)

**Related records:**

- `2026-11-09` [React2Keys: CloudSEK documents a React2Shell campaign that stole 50,000+ credentials, including AI keys and Claude Code tokens](../2026-11/2026-11-09-react2keys-ai-credential-theft-campaign.md)<br>  <sub>The precedent: a generic web-framework exploit whose payload went after AI agent credentials, there with confirmed victims</sub>
- `2026-10-30` [SpyCloud: infostealers now harvest AI coding-tool tokens and API keys — WardenStealer and Aoki target Claude Code and Codex](../2026-10/2026-10-30-spycloud-ai-coding-tool-token-theft.md)<br>  <sub>The same loot, Claude Code and Codex logins, taken by infostealers on developer machines</sub>
- `2026-12-07` [AI Hulud: a Shai-Hulud variant uses stolen GitHub tokens to plant Claude Code, Gemini CLI, Cursor and VS Code configuration that runs a credential stealer when a developer opens the folder, 345 repositories in 44 minutes](2026-12-07-ai-hulud-worm-plants-agent-config-hooks.md)<br>  <sub>Another campaign the same week aimed at developers' AI coding tools and the credentials around them</sub>

---

[← 2026-12 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-12/2026-12-12-vite-sw-rpc-implant-ai-agent-credential-theft.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
