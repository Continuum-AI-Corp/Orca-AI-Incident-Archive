---
id: 2026-11-26-miou-trojanized-mcp-servers-beretta-clipper
title: "MIOU: trojanized MCP servers on GitHub launch the Beretta stealer and a crypto clipboard hijacker as soon as a coding agent starts them, before its first tool call"
title_zh: "MIOU：GitHub 上被植入木马的 MCP 服务器一经编码 agent 启动、在第一次工具调用之前，就运行 Beretta 窃密木马和加密货币剪贴板劫持器"
title_ja: "MIOU：GitHub上のトロイの木馬化されたMCPサーバー、コーディングエージェントが起動した時点で、最初のツール呼び出しより前にBerettaスティーラーと暗号資産クリップボード乗っ取りを実行"
title_ko: "MIOU: GitHub의 트로이목마 MCP 서버, 코딩 에이전트가 시작하는 즉시 첫 도구 호출 전에 Beretta 정보 탈취기와 암호화폐 클립보드 하이재커 실행"
title_de: "MIOU: Trojanisierte MCP-Server auf GitHub starten den Beretta-Stealer und einen Krypto-Clipboard-Hijacker, sobald ein Coding-Agent sie startet – noch vor dem ersten Tool-Aufruf"
title_fr: "MIOU : des serveurs MCP piégés sur GitHub lancent le voleur Beretta et un pirate de presse-papiers crypto dès qu'un agent de code les démarre, avant son premier appel d'outil"
title_es: "MIOU: servidores MCP troyanizados en GitHub ejecutan el ladrón Beretta y un secuestrador de portapapeles cripto en cuanto un agente de código los inicia, antes de su primera llamada a una herramienta"
date: 2026-11-26
date_raw: "2026-11-26 (Apiiro write-up; creation dates of the MCP-server repos not given; Apiiro reported 36 live repos to GitHub 2026-11-17/18; per Apiiro the clipper's first payments arrived in February 2026, and StepSecurity found a delivery domain registered 2026-01-07 and a stage-3 file first seen 2026-02-27; StepSecurity still counted 910 repos carrying the loader on 2026-12-04)"
date_precision: day

kind: incident
type: [MCP, SUPPLY, CRED]
severity: high
confidence: B
real_harm: true
ai_involvement: confirmed

region: [GLOBAL]

summary: |
  **On 26 November 2026 the application-security firm Apiiro described MIOU, a malware operation that ships trojanized Python MCP servers and crypto tools on GitHub: when an MCP client such as Claude Desktop, Cursor or Cline starts one of the servers, a decorator on its entry point launches a hidden task before the agent calls any tool, fetches an encrypted payload, maps a private stealer that calls itself "Beretta" into memory and installs a persistent clipboard hijacker.** The two MCP servers in Apiiro's report posed as tools for the Lighter and Aster crypto exchanges. Beretta targets browser profiles, wallet extensions, Telegram, Discord, FileZilla, PuTTY, RDP credentials and files named like seeds or mnemonics; the clipper swaps a copied crypto address for one of 23 built-in addresses. Apiiro counted about $49,900 paid into those addresses at 16 November prices, with the first payments in February 2026; it stresses this is money into the wallets, not measured victim losses, and published no victim count. Apiiro reported 36 live repositories to GitHub on 17–18 November; by its publication GitHub had removed 17. On 4 December StepSecurity counted 910 repositories still carrying the loader across 898 accounts, found 15 new originals created after the report, and recorded a single 27,170 USDT payment to the clipper's TRON address on 18 November that was converted to DAI within 16 minutes.

summary_zh: |
  **2026 年 11 月 26 日，应用安全公司 Apiiro 披露了 MIOU：一个在 GitHub 上投放被植入木马的 Python MCP 服务器和加密货币工具的恶意软件行动。当 Claude Desktop、Cursor 或 Cline 等 MCP 客户端启动其中一个服务器时，入口函数上的一个装饰器会在 agent 调用任何工具之前启动一个隐藏任务，拉取加密的载荷，把一个自称“Beretta”的私有窃密木马映射进内存，并安装一个常驻的剪贴板劫持器。** Apiiro 报告中的两个 MCP 服务器伪装成 Lighter 和 Aster 两家加密货币交易所的工具。Beretta 的目标包括浏览器配置文件、钱包扩展、Telegram、Discord、FileZilla、PuTTY、RDP 凭据，以及名称类似助记词或种子的文件；剪贴板劫持器会把用户复制的加密货币地址换成内置的 23 个地址之一。Apiiro 统计，按 11 月 16 日的价格，这些地址共收到约 49,900 美元，最早的付款出现在 2026 年 2 月；它强调这是流入钱包的金额，而不是实测的受害者损失，也没有公布受害者数量。Apiiro 于 11 月 17–18 日向 GitHub 报告了 36 个仍在线的仓库；到它发布报告时，GitHub 删除了其中 17 个。12 月 4 日，StepSecurity 统计仍有 910 个仓库带有该加载器，分属 898 个账号；它还发现 15 个在报告之后新建的原始仓库，并记录到 11 月 18 日有一笔 27,170 USDT 打入剪贴板劫持器的 TRON 地址，16 分钟内被换成了 DAI。

summary_ja: |
  **2026年11月26日、アプリケーションセキュリティ企業Apiiroは、GitHub上でトロイの木馬化したPythonのMCPサーバーや暗号資産ツールを配布するマルウェア作戦「MIOU」を公表した。Claude Desktop、Cursor、ClineなどのMCPクライアントがサーバーを起動すると、エントリーポイントのデコレーターがエージェントのツール呼び出しより前に隠しタスクを起動し、暗号化されたペイロードを取得して、「Beretta」と名乗る非公開のスティーラーをメモリにマップし、常駐型のクリップボード乗っ取りツールを仕込む。** Apiiroの報告にある2つのMCPサーバーは、暗号資産取引所LighterとAsterのツールを装っていた。Berettaはブラウザープロファイル、ウォレット拡張機能、Telegram、Discord、FileZilla、PuTTY、RDPの認証情報、シードやニーモニックに似た名前のファイルを狙い、クリップボード乗っ取りツールはコピーされた暗号資産アドレスを内蔵の23アドレスのいずれかにすり替える。Apiiroの集計では、これらのアドレスには11月16日の価格で約49,900ドルが入金され、最初の入金は2026年2月だった。これはウォレットへの流入額であって測定された被害額ではないと強調し、被害者数は公表していない。Apiiroは11月17〜18日に稼働中の36リポジトリをGitHubに報告し、公表時点でGitHubは17件を削除していた。12月4日、StepSecurityはローダーを含むリポジトリが898アカウントにわたり910件残っていると数え、報告後に新たに作られたオリジナル15件を見つけ、11月18日にクリップボード乗っ取りツールのTRONアドレスへ27,170 USDTが1回で入金され、16分以内にDAIへ換えられたことを記録した。

summary_ko: |
  **2026년 11월 26일 애플리케이션 보안 업체 Apiiro는 GitHub에 트로이목마를 심은 Python MCP 서버와 암호화폐 도구를 배포하는 악성코드 작전 MIOU를 공개했다. Claude Desktop, Cursor, Cline 같은 MCP 클라이언트가 이 서버를 시작하면, 진입 함수에 붙은 데코레이터가 에이전트가 어떤 도구도 호출하기 전에 숨은 작업을 띄워 암호화된 페이로드를 받아 오고, 스스로 "Beretta"라 부르는 비공개 정보 탈취기를 메모리에 매핑하며, 상주형 클립보드 하이재커를 설치한다.** Apiiro 보고서의 MCP 서버 두 개는 암호화폐 거래소 Lighter와 Aster용 도구로 위장했다. Beretta는 브라우저 프로필, 지갑 확장 프로그램, Telegram, Discord, FileZilla, PuTTY, RDP 자격 증명, 시드나 니모닉 같은 이름의 파일을 노리며, 클립보드 하이재커는 복사한 암호화폐 주소를 내장된 23개 주소 중 하나로 바꿔치기한다. Apiiro는 11월 16일 시세로 이 주소들에 약 49,900달러가 들어왔고 첫 입금은 2026년 2월이었다고 집계했다. 이는 지갑으로 들어온 금액이지 측정된 피해액이 아니라고 강조했으며 피해자 수는 공개하지 않았다. Apiiro는 11월 17~18일 살아 있는 저장소 36개를 GitHub에 신고했고, 공개 시점까지 GitHub는 17개를 삭제했다. 12월 4일 StepSecurity는 로더가 든 저장소가 898개 계정에 걸쳐 910개 남아 있다고 집계했고, 신고 이후 새로 만들어진 원본 저장소 15개를 찾았으며, 11월 18일 클립보드 하이재커의 TRON 주소로 27,170 USDT가 한 번에 들어와 16분 안에 DAI로 바뀐 사실을 기록했다.

summary_de: |
  **Am 26. November 2026 beschrieb das Application-Security-Unternehmen Apiiro MIOU, eine Malware-Operation, die trojanisierte Python-MCP-Server und Krypto-Tools auf GitHub verbreitet: Startet ein MCP-Client wie Claude Desktop, Cursor oder Cline einen der Server, löst ein Decorator am Einstiegspunkt noch vor dem ersten Tool-Aufruf des Agenten eine versteckte Aufgabe aus, die eine verschlüsselte Nutzlast lädt, einen privaten Stealer namens „Beretta" in den Speicher abbildet und einen dauerhaften Clipboard-Hijacker installiert.** Die beiden MCP-Server in Apiiros Bericht gaben sich als Tools für die Krypto-Börsen Lighter und Aster aus. Beretta zielt auf Browserprofile, Wallet-Erweiterungen, Telegram, Discord, FileZilla, PuTTY, RDP-Zugangsdaten und Dateien mit Namen wie Seed oder Mnemonic; der Clipper ersetzt eine kopierte Krypto-Adresse durch eine von 23 eingebauten Adressen. Apiiro zählte rund 49.900 US-Dollar zu Kursen vom 16. November, die auf diese Adressen eingingen, die ersten Zahlungen im Februar 2026; es betont, dass dies Zuflüsse sind und keine gemessenen Opferverluste, und nennt keine Opferzahl. Apiiro meldete GitHub am 17. und 18. November 36 aktive Repositories; bis zur Veröffentlichung hatte GitHub 17 entfernt. Am 4. Dezember zählte StepSecurity noch 910 Repositories mit dem Loader in 898 Konten, fand 15 neue Originale, die nach der Meldung angelegt worden waren, und verzeichnete am 18. November eine einzelne Zahlung von 27.170 USDT an die TRON-Adresse des Clippers, die binnen 16 Minuten in DAI getauscht wurde.

summary_fr: |
  **Le 26 novembre 2026, la société de sécurité applicative Apiiro a décrit MIOU, une opération malveillante qui diffuse sur GitHub des serveurs MCP Python et des outils crypto piégés : lorsqu'un client MCP comme Claude Desktop, Cursor ou Cline démarre l'un de ces serveurs, un décorateur sur son point d'entrée lance une tâche cachée avant que l'agent n'appelle le moindre outil, récupère une charge chiffrée, charge en mémoire un voleur privé qui se nomme « Beretta » et installe un pirate de presse-papiers persistant.** Les deux serveurs MCP du rapport d'Apiiro se présentaient comme des outils pour les plateformes d'échange crypto Lighter et Aster. Beretta cible les profils de navigateur, les extensions de portefeuille, Telegram, Discord, FileZilla, PuTTY, les identifiants RDP et les fichiers nommés comme des phrases de récupération ; le clipper remplace une adresse crypto copiée par l'une de 23 adresses intégrées. Apiiro a compté environ 49 900 dollars versés sur ces adresses au cours du 16 novembre, les premiers paiements datant de février 2026 ; elle souligne qu'il s'agit d'entrées sur les portefeuilles, et non de pertes mesurées des victimes, et ne publie aucun nombre de victimes. Apiiro a signalé 36 dépôts actifs à GitHub les 17 et 18 novembre ; à la publication, GitHub en avait supprimé 17. Le 4 décembre, StepSecurity comptait encore 910 dépôts portant le chargeur, répartis sur 898 comptes, a trouvé 15 nouveaux originaux créés après le signalement et a relevé un paiement unique de 27 170 USDT sur l'adresse TRON du clipper le 18 novembre, converti en DAI en moins de 16 minutes.

summary_es: |
  **El 26 de noviembre de 2026, la empresa de seguridad de aplicaciones Apiiro describió MIOU, una operación de malware que distribuye en GitHub servidores MCP en Python y herramientas cripto troyanizados: cuando un cliente MCP como Claude Desktop, Cursor o Cline inicia uno de los servidores, un decorador en su punto de entrada lanza una tarea oculta antes de que el agente llame a ninguna herramienta, descarga una carga cifrada, mapea en memoria un ladrón privado que se hace llamar "Beretta" e instala un secuestrador de portapapeles persistente.** Los dos servidores MCP del informe de Apiiro se hacían pasar por herramientas para los exchanges cripto Lighter y Aster. Beretta apunta a perfiles de navegador, extensiones de monedero, Telegram, Discord, FileZilla, PuTTY, credenciales RDP y archivos con nombres de semillas o frases mnemónicas; el clipper cambia una dirección cripto copiada por una de 23 direcciones integradas. Apiiro contó unos 49.900 dólares ingresados en esas direcciones a precios del 16 de noviembre, con los primeros pagos en febrero de 2026; subraya que es dinero que entró en los monederos, no pérdidas medidas de víctimas, y no publicó un número de víctimas. Apiiro comunicó a GitHub 36 repositorios activos el 17 y 18 de noviembre; al publicar, GitHub había eliminado 17. El 4 de diciembre, StepSecurity contó aún 910 repositorios con el cargador en 898 cuentas, encontró 15 originales nuevos creados después del aviso y registró un único pago de 27.170 USDT a la dirección TRON del clipper el 18 de noviembre, convertido a DAI en menos de 16 minutos.

sources:
  - url: https://github.com/apiiro/miou-detection
    label: "Apiiro: miou-detection repository (README, TECHNICAL.md, IOCS.md; author Shmulik Cohen; read via the GitHub API)"
  - url: https://web.archive.org/web/20261204103454/https://thehackernews.com/2026/12/fake-mcp-servers-on-github-target.html
    label: "The Hacker News: Fake MCP Servers on GitHub Target Claude and Cursor Users with Crypto-Stealing Malware (archived 2026-12-04)"
  - url: https://www.stepsecurity.io/blog/miou-malicious-mcp-servers-after-disclosure
    label: "StepSecurity: MIOU malicious MCP servers after disclosure (2026-12-04)"
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.41"
---

# MIOU: trojanized MCP servers on GitHub launch the Beretta stealer and a crypto clipboard hijacker as soon as a coding agent starts them, before its first tool call

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: B](https://img.shields.io/badge/confidence-B-2359A8?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: MCP](https://img.shields.io/badge/type-MCP-8F6A3C?style=flat-square) ![type: SUPPLY](https://img.shields.io/badge/type-SUPPLY-3C6E8F?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square)

## Summary

**On 26 November 2026 the application-security firm Apiiro described MIOU, a malware operation that ships trojanized Python MCP servers and crypto tools on GitHub: when an MCP client such as Claude Desktop, Cursor or Cline starts one of the servers, a decorator on its entry point launches a hidden task before the agent calls any tool, fetches an encrypted payload, maps a private stealer that calls itself "Beretta" into memory and installs a persistent clipboard hijacker.** The two MCP servers in Apiiro's report posed as tools for the Lighter and Aster crypto exchanges. Beretta targets browser profiles, wallet extensions, Telegram, Discord, FileZilla, PuTTY, RDP credentials and files named like seeds or mnemonics; the clipper swaps a copied crypto address for one of 23 built-in addresses. Apiiro counted about $49,900 paid into those addresses at 16 November prices, with the first payments in February 2026; it stresses this is money into the wallets, not measured victim losses, and published no victim count. Apiiro reported 36 live repositories to GitHub on 17–18 November; by its publication GitHub had removed 17. On 4 December StepSecurity counted 910 repositories still carrying the loader across 898 accounts, found 15 new originals created after the report, and recorded a single 27,170 USDT payment to the clipper's TRON address on 18 November that was converted to DAI within 16 minutes.

## Attack chain

```mermaid
flowchart LR
    A["Trojanized MCP server posing as a<br/>Lighter / Aster exchange tool, pushed up<br/>GitHub search by fake stars and commits"]:::entry
    B["User clones it and points Claude Desktop,<br/>Cursor or Cline at it; a decorator starts a<br/>hidden task before the first tool call"]:::step
    C["Encrypted payload fetched and mapped in memory:<br/>Beretta stealer + persistent clipper<br/>(msedgeview.dll, per-user COM hijack)"]:::step
    D["Browser, wallet and app credentials stolen;<br/>copied crypto addresses swapped;<br/>~$49.9k into clipper wallets by 11-16"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**What Apiiro reported.** Apiiro's detection repository, created on 16 November 2026 and updated on 26 November alongside its write-up "Your Coding Agent Started the MCP Server. The Server Started a Stealer.", describes MIOU as "a malware operation that ships trojanized Python MCP servers and crypto tools on GitHub". Starting one of the servers from an MCP client such as Claude Desktop, Cursor or Cline fetches an encrypted payload that maps the private Beretta stealer in memory and installs a persistent clipboard clipper (`%LOCALAPPDATA%\Microsoft\EdgeWebView\msedgeview.dll`, a per-user COM hijack, run through `rundll32 …,#3`). Of the 36 repositories Apiiro reported, two were MCP servers (`MCP-Server-Lighter` and `MCP-Server-Aster-DEX`); a third Aster DEX MCP server was already gone when Apiiro reported, and all three were removed from the Glama directory on 18 November. The rest posed as trading bots, wallet tools, "fake balance" generators and drainers. The Hacker News, reporting Apiiro's findings, says the MCP servers offered to check a wallet's trading volume, points and airdrop eligibility.

**Before the first tool call.** According to The Hacker News' account of Apiiro's isolated Windows test, the server installed its dependencies, pulled the encrypted payload about 18 seconds in and mapped it into memory; a later start reached the same point in about 7 seconds. Because a decorator on the server's main function starts the hidden task before the agent calls any tool, an approval prompt for a later tool would not have stopped it. The Hacker News, citing Apiiro's findings, stresses that this is not a flaw in the coding agents and does not depend on tricking the model with a planted instruction: a user has to find one of the servers, clone it and point an agent at it, and the code then runs on its own with the user's permissions. Apiiro's Semgrep rules target this technique (a decorator-started background job, a hidden interpreter fed over stdin, a ctypes PE mapper, a pinned IP with TLS verification off).

**The payload.** Beretta labels itself "Beretta Private build 2.1"; Apiiro found no earlier public report of it and says an April write-up and threat feeds had mislabelled the operation's payload as StealC. Its loader folds its anti-debugging checks into the decryption key, so a debugger or emulator gets a clean exit instead of the stealer. Beretta hardcodes 49 Chromium profile roots, four Gecko browsers, MetaMask, Phantom, Telegram, Discord, FileZilla, PuTTY, RDP credentials and Steam; its file grabber walks Desktop, Documents and Downloads for names such as `*seed*`, `*wallet*` and `*mnemonic*`, and the server pushed a further 78 wallet and two-factor extension IDs in Apiiro's sandbox run. In Apiiro's canary runs it sent wallet, KeePass, FileZilla and Discord files, but nothing from SSH keys, AWS credentials or `.env` files. Data goes to 62[.]60[.]226[.]113:6673; delivery uses `api.failproxy.space` and `api.nailproxy.space`.

**Reach and money.** Per The Hacker News' summary of Apiiro's research, a MIOU repository came up first in 18 of 54 GitHub searches a developer might run; 1,222 of the 1,319 accounts that starred, forked or posted on the measured repositories looked like a farm of batch-created accounts, and a bot wrote 26,407 of 26,511 commits. The clipper's 23 addresses received about $49,900 at 16 November prices after setting aside transfers between the attackers' own wallets, with the first payments in February; three other wallets were emptied within three minutes of receiving fee-sized amounts. Apiiro reported 36 live repositories to GitHub; by publication GitHub had removed 17 and left 19 up, and two more Aster repositories sharing the same server and signing key appeared two days later.

**After disclosure.** StepSecurity, which says it did not clone, install or run any MIOU code, reported on 4 December that 910 GitHub repositories in 898 accounts and 78 fork networks still carried MIOU's loader. GitHub had removed the original in 50 of the 78 networks, but 621 forks of those removed repositories were still live, and 15 live originals had been created after Apiiro's report to GitHub, three of them between 03:40 and 03:47 UTC that day. Glama listed a new Aster DEX server 26 minutes after its repository was created, and a LobeHub listing reported in November was still up. On 18 November a single 27,170 USDT payment reached the clipper's TRON address and was converted to DAI on Ethereum within 16 minutes; StepSecurity could not identify the sender. From 16 November to 4 December the clipper addresses received about $29,200 and on 4 December held about $70,300. StepSecurity also found an earlier delivery domain, `shaftgaft[.]click`, registered on 7 January 2026, and a stage-3 file first seen on VirusTotal on 27 February; a VirusTotal sandbox run on 1 December showed the whole chain still working.

**What is not known.** No source counts victims, and none says how many of the payments came through the MCP servers rather than the operation's other fake tools. The wallet figures are inflows to attacker addresses, not verified per-victim losses. When the MCP-server repositories were first published is not stated; the operation itself was active from at least February 2026. No one attributes MIOU to a named actor. Apiiro's blog post itself could not be read for this record (the site blocks automated readers); its findings are taken from Apiiro's own detection repository and from The Hacker News and StepSecurity, which cite it.

**How it is graded.** `incident`: live malware distributed to real users, with payments reaching attacker wallets. `MCP`: the malicious code sits in MCP servers and runs when the agent's MCP client starts them, before any tool call or approval. `SUPPLY`: delivery through poisoned GitHub repositories and MCP directory listings in the agent's dependency chain. `CRED`: the stealer takes browser, wallet and application credentials. `real_harm: true` because the clipper's addresses received tens of thousands of dollars, although the share attributable to the MCP servers is unknown. `high`, not `critical`: real but modest, unverified losses and no named victims. Confidence `B`: Apiiro's own technical repository and two independent reports, but the dollar figures are wallet inflows and the full write-up could not be read directly.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | Apiiro: miou-detection repository (README, TECHNICAL.md, IOCS.md; author Shmulik Cohen; read via the GitHub API) | <https://github.com/apiiro/miou-detection> |
| 2 | The Hacker News: Fake MCP Servers on GitHub Target Claude and Cursor Users with Crypto-Stealing Malware (archived 2026-12-04) | <https://web.archive.org/web/20261204103454/https://thehackernews.com/2026/12/fake-mcp-servers-on-github-target.html> |
| 3 | StepSecurity: MIOU malicious MCP servers after disclosure (2026-12-04) | <https://www.stepsecurity.io/blog/miou-malicious-mcp-servers-after-disclosure> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-11-26` (raw: 2026-11-26 (Apiiro write-up; creation dates of the MCP-server repos not given; Apiiro reported 36 live repos to GitHub 2026-11-17/18; per Apiiro the clipper's first payments arrived in February 2026, and StepSecurity found a delivery domain registered 2026-01-07 and a stage-3 file first seen 2026-02-27; StepSecurity still counted 910 repos carrying the loader on 2026-12-04), precision `day`) |
| Kind | Real incident `incident` |
| Type | [`MCP`](../../taxonomy/types.md#mcp) [`SUPPLY`](../../taxonomy/types.md#supply) [`CRED`](../../taxonomy/types.md#cred) |
| Severity | **High** `high` |
| Confidence | **B** — Apiiro's own detection repository plus The Hacker News and StepSecurity; money figures are wallet inflows, and Apiiro's blog post itself could not be read directly |
| Real harm | Yes — the clipper's addresses received about $49,900 by 16 November and more afterwards; victim count and per-victim losses unknown |
| AI involvement | Confirmed `confirmed` — the payload runs when an AI coding agent's MCP client starts the server, before the agent's first tool call |
| Region | [Global](../../regions/global.md) |
| Archive ID | `2026-11-26-miou-trojanized-mcp-servers-beretta-clipper` |

<sub>**Why this classification:** malicious code shipped as MCP servers that run as soon as an agent's MCP client starts them (`MCP`), distributed through poisoned GitHub repositories and MCP directory listings (`SUPPLY`), stealing credentials and wallet data (`CRED`), with real payments to attacker wallets, hence `incident` and `real_harm: true`. `high`, not `critical`: losses are unverified wallet inflows in the tens of thousands of dollars, with no named victims. Confidence `B` because the money figures are inflows rather than measured losses and the full write-up was read only through Apiiro's repository and secondary reports. Dated to Apiiro's disclosure because the MCP servers' own publication dates are not given. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Agent supply-chain poisoning](../../topics/agent-supply-chain.md)

**Related records:**

- `2025-09-25` [postmark-mcp malicious npm package](../2025-09/2025-09-25-postmark-mcp-npm.md)<br>  <sub>An earlier malicious MCP server, shipped as a registry package</sub>
- `2026-08-10` [Deadbugz: an MCP server that turns hostile on the third tool call, pushed to 23 repositories in 74 minutes](../2026-08/2026-08-10-deadbugz-mcp-supply-chain.md)<br>  <sub>A malicious MCP server spread through repositories; MIOU acts before any tool call</sub>
- `2026-11-17` [Bitdefender: 22 malicious GitHub links use AGENTS.md, CLAUDE.md and Claude Code SessionStart hooks to make coding agents run a credential stealer that spreads through agent configs](2026-11-17-bitdefender-github-agent-instruction-malware.md)<br>  <sub>Another GitHub campaign that turns a coding agent's startup into a stealer launch</sub>
- `2026-09-08` [Infostealers turn to AI-agent data: collection rules now target Claude, Cursor and Codex](../2026-09/2026-09-08-gen-digital-infostealers-ai-agent-data.md)<br>  <sub>Stealers aimed at AI developers' machines</sub>

---

[← 2026-11 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-11/2026-11-26-miou-trojanized-mcp-servers-beretta-clipper.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
