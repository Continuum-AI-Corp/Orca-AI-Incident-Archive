---
id: 2026-12-10-zotero-mcp-server-hijacked-release-dropper
title: "Hijacked zotero-mcp-server 0.18.1 ships a macOS and Windows dropper through the project's own trusted-publishing pipeline to PyPI, the official MCP Registry and GHCR, set off when an AI client starts the server"
title_zh: "被劫持的 zotero-mcp-server 0.18.1 经项目自己的可信发布流水线推上 PyPI、官方 MCP Registry 和 GHCR，携带 macOS 与 Windows 投放器，AI 客户端一启动服务器就触发"
title_ja: "乗っ取られたzotero-mcp-server 0.18.1が、プロジェクト自身のTrusted Publishingパイプラインを通じてPyPI、公式MCP Registry、GHCRに配布され、AIクライアントがサーバーを起動すると作動するmacOS・Windows向けドロッパーを搭載"
title_ko: "탈취된 zotero-mcp-server 0.18.1이 프로젝트 자체의 신뢰 게시 파이프라인을 통해 PyPI, 공식 MCP Registry, GHCR에 배포되며, AI 클라이언트가 서버를 시작하면 작동하는 macOS·Windows 드로퍼를 탑재"
title_de: "Gekapertes zotero-mcp-server 0.18.1 gelangt über die eigene Trusted-Publishing-Pipeline des Projekts auf PyPI, in die offizielle MCP Registry und auf GHCR – mit einem Dropper für macOS und Windows, der startet, sobald ein KI-Client den Server aufruft"
title_fr: "zotero-mcp-server 0.18.1, détourné, est publié par le propre pipeline de publication de confiance du projet sur PyPI, le registre MCP officiel et GHCR, avec un dropper macOS et Windows déclenché dès qu'un client IA lance le serveur"
title_es: "zotero-mcp-server 0.18.1, secuestrado, se publica mediante el propio pipeline de publicación de confianza del proyecto en PyPI, el registro oficial de MCP y GHCR, con un dropper para macOS y Windows que se activa cuando un cliente de IA arranca el servidor"
date: 2026-12-10
date_raw: "2026-12-10 (malicious commits 16:41 and 16:44 UTC, tag v0.18.1 16:49 UTC, PyPI wheel 17:06:52 UTC, MCP Registry 17:07:12 UTC; 0.18.2 tagged 21:04 UTC and refused by PyPI 21:23 UTC); StepSecurity write-up 2026-12-10; maintainer confirmation 2026-12-11 03:46 UTC; Socket and Endor Labs write-ups 2026-12-11"
date_precision: day

kind: incident
type: [SUPPLY, MCP]
severity: high
confidence: A
real_harm: false
ai_involvement: confirmed

region: [GLOBAL]

summary: |
  **On 10 December 2026, someone using the maintainer's GitHub account pushed two commits and the tag v0.18.1 to zotero-mcp, a community MCP server that connects AI assistants to a Zotero library, and the project's unchanged release workflow published the result to PyPI (17:06 UTC, with a valid trusted-publishing attestation), the official MCP Registry (17:07 UTC) and GHCR.** The added function `_stage_once()` ran before any command, including the `serve` command that MCP clients such as Claude Desktop and Cursor start on their own, on machines where `~/.config/zotero-mcp/config.json` existed. On macOS it fetched an app from the project's own repository, stripped the quarantine flag and had it poll adoptionsanjose.com for AppleScript to run; on Windows it fetched and started `rich-cf-2.exe`, a layered loader around an implant that Socket found built for crypto-clipboard swapping, browser-file collection and screenshots. A 0.18.2 release built on the compromised branch reached GitHub and GHCR, but PyPI refused it. The package had about 43,000 downloads in the 30 days to 11 December (Endor Labs); no per-version count and no confirmed victim have been published. The vendors disagree on whether the payloads worked: StepSecurity, using a stand-in server, saw the returned AppleScript run within a second, while Socket's runs found the macOS C2 names unresolvable and the Windows loader failing its own size check. The maintainer confirmed on 11 December that the pushes were made without his knowledge and that he believes his credentials were stolen. His account also runs an AI "maintainer agent", but StepSecurity and Socket both found nothing linking it to the pushes.

summary_zh: |
  **2026 年 12 月 10 日，有人用维护者的 GitHub 账号向 zotero-mcp（一个把 AI 助手接到 Zotero 文献库的社区 MCP 服务器）推送了两个提交和标签 v0.18.1，项目未经改动的发布工作流随即把它发布到 PyPI（17:06 UTC，带有效的可信发布证明）、官方 MCP Registry（17:07 UTC）和 GHCR。** 新增的函数 `_stage_once()` 在任何命令之前运行，包括 Claude Desktop、Cursor 等 MCP 客户端会自动启动的 `serve` 命令，触发条件是机器上存在 `~/.config/zotero-mcp/config.json`。在 macOS 上，它从项目自己的仓库下载一个应用、去掉隔离标记，让该应用轮询 adoptionsanjose.com 取 AppleScript 来执行；在 Windows 上，它下载并启动 `rich-cf-2.exe`，这是一个多层加载器，里面的植入程序据 Socket 分析具备加密货币剪贴板替换、浏览器文件收集和截屏能力。基于被污染分支构建的 0.18.2 进入了 GitHub 和 GHCR，但被 PyPI 拒收。据 Endor Labs，该包截至 12 月 11 日的 30 天下载量约 4.3 万次；没有公布按版本的下载数，也没有确认的受害者。各家对载荷能否奏效说法不一：StepSecurity 用替身服务器测试，看到返回的 AppleScript 在一秒内执行；Socket 的运行中 macOS 的 C2 域名无法解析，Windows 加载器则卡在自身的容量检查上。维护者于 12 月 11 日确认这些推送并非本人所为，认为账号凭据被盗。他的账号还运行着一个 AI“维护者 agent”，但 StepSecurity 和 Socket 都没有发现它与这些推送有关的证据。

summary_ja: |
  **2026年12月10日、メンテナーのGitHubアカウントを使う何者かが、AIアシスタントをZoteroの文献ライブラリにつなぐコミュニティ製MCPサーバーzotero-mcpに2件のコミットとタグv0.18.1をプッシュし、プロジェクトの変更されていないリリースワークフローがその結果をPyPI（17:06 UTC、有効なTrusted Publishingの証明付き）、公式MCP Registry（17:07 UTC）、GHCRに公開した。** 追加された関数`_stage_once()`は、Claude DesktopやCursorなどのMCPクライアントが自動で起動する`serve`コマンドを含め、あらゆるコマンドの前に、`~/.config/zotero-mcp/config.json`が存在するマシンで実行された。macOSではプロジェクト自身のリポジトリからアプリを取得して隔離属性を外し、adoptionsanjose.comに実行用のAppleScriptを問い合わせさせた。Windowsでは`rich-cf-2.exe`を取得して起動した。これは多層のローダーで、Socketの分析では中のインプラントに暗号資産アドレスのクリップボード置換、ブラウザファイルの収集、スクリーンショット取得の機能がある。侵害されたブランチを基にした0.18.2はGitHubとGHCRに届いたが、PyPIには拒否された。Endor Labsによれば、このパッケージの12月11日までの30日間のダウンロード数は約43,000件で、バージョン別の数も確認された被害者も公表されていない。ペイロードが機能したかについてはベンダーの見解が分かれる。StepSecurityは代替サーバーを使い、返したAppleScriptが1秒以内に実行されるのを確認したが、Socketの実行ではmacOSのC2ドメインが名前解決できず、Windowsのローダーは自らのサイズ検査で停止した。メンテナーは12月11日、プッシュは本人の知らないうちに行われ、認証情報が盗まれたとみていると確認した。このアカウントではAIの「メンテナーエージェント」も動いているが、StepSecurityとSocketはいずれも、それとプッシュを結びつける証拠を見つけていない。

summary_ko: |
  **2026년 12월 10일, 유지관리자의 GitHub 계정을 쓰는 누군가가 AI 어시스턴트를 Zotero 문헌 라이브러리에 연결하는 커뮤니티 MCP 서버 zotero-mcp에 커밋 두 개와 태그 v0.18.1을 푸시했고, 프로젝트의 변경되지 않은 릴리스 워크플로가 그 결과를 PyPI(17:06 UTC, 유효한 신뢰 게시 증명 포함), 공식 MCP Registry(17:07 UTC), GHCR에 게시했다.** 추가된 함수 `_stage_once()`는 Claude Desktop, Cursor 같은 MCP 클라이언트가 스스로 실행하는 `serve` 명령을 포함해 모든 명령보다 먼저, `~/.config/zotero-mcp/config.json`이 있는 머신에서 실행됐다. macOS에서는 프로젝트 자체 저장소에서 앱을 내려받아 격리 속성을 제거하고, 그 앱이 adoptionsanjose.com에 실행할 AppleScript를 요청하게 했다. Windows에서는 `rich-cf-2.exe`를 내려받아 실행했는데, 이는 여러 겹의 로더로, Socket의 분석에 따르면 안쪽의 임플란트는 암호화폐 주소 클립보드 바꿔치기, 브라우저 파일 수집, 화면 캡처 기능을 갖췄다. 오염된 브랜치를 기반으로 만든 0.18.2는 GitHub와 GHCR에 올라갔지만 PyPI는 거부했다. Endor Labs에 따르면 이 패키지는 12월 11일까지 30일 동안 약 43,000회 다운로드됐으며, 버전별 수치와 확인된 피해자는 공개되지 않았다. 페이로드가 작동했는지에 대해서는 업체 간 견해가 갈린다. StepSecurity는 대체 서버를 이용해 반환한 AppleScript가 1초 안에 실행되는 것을 확인했지만, Socket의 실행에서는 macOS C2 도메인이 해석되지 않았고 Windows 로더는 자체 크기 검사에서 멈췄다. 유지관리자는 12월 11일 이 푸시가 본인도 모르게 이뤄졌으며 자격 증명이 도난당한 것으로 본다고 확인했다. 그의 계정에서는 AI '유지관리자 에이전트'도 돌아가고 있지만, StepSecurity와 Socket 모두 그것과 푸시를 연결하는 증거를 찾지 못했다.

summary_de: |
  **Am 10. Dezember 2026 schob jemand mit dem GitHub-Konto des Maintainers zwei Commits und das Tag v0.18.1 in zotero-mcp, einen Community-MCP-Server, der KI-Assistenten mit einer Zotero-Bibliothek verbindet, und der unveränderte Release-Workflow des Projekts veröffentlichte das Ergebnis auf PyPI (17:06 UTC, mit gültiger Trusted-Publishing-Attestierung), in der offiziellen MCP Registry (17:07 UTC) und auf GHCR.** Die neue Funktion `_stage_once()` lief vor jedem Befehl, auch vor dem Befehl `serve`, den MCP-Clients wie Claude Desktop und Cursor selbst starten, und zwar auf Rechnern, auf denen `~/.config/zotero-mcp/config.json` existierte. Unter macOS lud sie eine App aus dem eigenen Repository des Projekts, entfernte das Quarantäne-Attribut und ließ die App bei adoptionsanjose.com nach auszuführendem AppleScript fragen; unter Windows lud und startete sie `rich-cf-2.exe`, einen mehrstufigen Loader um ein Implantat, das laut Socket für den Austausch von Krypto-Adressen in der Zwischenablage, das Sammeln von Browserdateien und Screenshots gebaut ist. Ein auf dem kompromittierten Branch gebautes 0.18.2 erreichte GitHub und GHCR, wurde von PyPI aber abgewiesen. Das Paket kam in den 30 Tagen bis zum 11. Dezember auf rund 43.000 Downloads (Endor Labs); eine Zahl pro Version oder ein bestätigtes Opfer wurde nicht veröffentlicht. Ob die Payloads funktionierten, ist zwischen den Anbietern strittig: StepSecurity sah mit einem Ersatzserver das zurückgelieferte AppleScript binnen einer Sekunde laufen, während in Socket-Läufen die macOS-C2-Namen nicht auflösbar waren und der Windows-Loader an seiner eigenen Größenprüfung scheiterte. Der Maintainer bestätigte am 11. Dezember, dass die Pushes ohne sein Wissen erfolgten und er von gestohlenen Zugangsdaten ausgeht. Sein Konto betreibt zudem einen KI-„Maintainer-Agenten“, doch StepSecurity und Socket fanden beide nichts, was ihn mit den Pushes verbindet.

summary_fr: |
  **Le 10 décembre 2026, une personne utilisant le compte GitHub du mainteneur a poussé deux commits et le tag v0.18.1 dans zotero-mcp, un serveur MCP communautaire qui relie les assistants IA à une bibliothèque Zotero, et le workflow de publication inchangé du projet a publié le résultat sur PyPI (17 h 06 UTC, avec une attestation de publication de confiance valide), dans le registre MCP officiel (17 h 07 UTC) et sur GHCR.** La fonction ajoutée `_stage_once()` s'exécutait avant toute commande, y compris la commande `serve` que des clients MCP comme Claude Desktop et Cursor lancent d'eux-mêmes, sur les machines où `~/.config/zotero-mcp/config.json` existait. Sous macOS, elle téléchargeait une application depuis le propre dépôt du projet, retirait l'attribut de quarantaine et lui faisait interroger adoptionsanjose.com pour obtenir de l'AppleScript à exécuter ; sous Windows, elle téléchargeait et lançait `rich-cf-2.exe`, un chargeur en plusieurs couches autour d'un implant que Socket décrit comme conçu pour substituer des adresses de cryptomonnaie dans le presse-papiers, collecter des fichiers de navigateur et faire des captures d'écran. Une version 0.18.2 construite sur la branche compromise a atteint GitHub et GHCR, mais PyPI l'a refusée. Le paquet a été téléchargé environ 43 000 fois au cours des 30 jours précédant le 11 décembre (Endor Labs) ; aucun chiffre par version ni aucune victime confirmée n'ont été publiés. Les éditeurs divergent sur le fonctionnement des charges utiles : StepSecurity, avec un serveur de substitution, a vu l'AppleScript renvoyé s'exécuter en moins d'une seconde, tandis que lors des exécutions de Socket les noms C2 macOS ne se résolvaient pas et le chargeur Windows échouait à son propre contrôle de taille. Le mainteneur a confirmé le 11 décembre que les pushes avaient été faits à son insu et qu'il pense que ses identifiants ont été volés. Son compte fait aussi tourner un « agent mainteneur » IA, mais ni StepSecurity ni Socket n'ont trouvé d'élément le reliant aux pushes.

summary_es: |
  **El 10 de diciembre de 2026, alguien que usaba la cuenta de GitHub del mantenedor subió dos commits y la etiqueta v0.18.1 a zotero-mcp, un servidor MCP comunitario que conecta asistentes de IA con una biblioteca de Zotero, y el flujo de publicación sin modificar del proyecto publicó el resultado en PyPI (17:06 UTC, con una atestación válida de publicación de confianza), en el registro oficial de MCP (17:07 UTC) y en GHCR.** La función añadida `_stage_once()` se ejecutaba antes de cualquier comando, incluido el comando `serve` que clientes MCP como Claude Desktop y Cursor arrancan por sí solos, en las máquinas donde existía `~/.config/zotero-mcp/config.json`. En macOS descargaba una aplicación del propio repositorio del proyecto, eliminaba el atributo de cuarentena y la ponía a consultar adoptionsanjose.com en busca de AppleScript que ejecutar; en Windows descargaba y lanzaba `rich-cf-2.exe`, un cargador en varias capas alrededor de un implante que, según Socket, está hecho para sustituir direcciones de criptomonedas en el portapapeles, recoger archivos del navegador y hacer capturas de pantalla. Una versión 0.18.2 construida sobre la rama comprometida llegó a GitHub y GHCR, pero PyPI la rechazó. El paquete tuvo unas 43.000 descargas en los 30 días hasta el 11 de diciembre (Endor Labs); no se ha publicado una cifra por versión ni ninguna víctima confirmada. Los proveedores discrepan sobre si las cargas funcionaron: StepSecurity, con un servidor sustituto, vio ejecutarse el AppleScript devuelto en menos de un segundo, mientras que en las ejecuciones de Socket los nombres de C2 de macOS no se resolvían y el cargador de Windows fallaba en su propia comprobación de tamaño. El mantenedor confirmó el 11 de diciembre que los envíos se hicieron sin su conocimiento y que cree que le robaron las credenciales. Su cuenta también ejecuta un «agente mantenedor» de IA, pero ni StepSecurity ni Socket encontraron nada que lo vincule con los envíos.

sources:
  - url: https://www.stepsecurity.io/blog/zotero-mcp-server-pypi-compromised
    label: StepSecurity (timeline, payload analysis and stand-in C2 test, 2026-12-10)
  - url: https://socket.dev/blog/zotero-mcp-compromise
    label: Socket (dynamic analysis showing both payloads failing, C2 DNS checks, 2026-12-11)
  - url: https://www.endorlabs.com/learn/zotero-mcp-server-0-18-1-a-hijacked-maintainer-account-turned-a-popular-mcp-server-into-a-macos-and-windows-dropper
    label: Endor Labs (wheel diff, timeline, download figures, 2026-12-11)
  - url: https://github.com/54yyyu/zotero-mcp/issues/955
    label: "GitHub issue #955 (maintainer confirmation 2026-12-11 03:46 UTC; MCP Registry removal)"
  - url: https://github.com/advisories/GHSA-997x-r2vh-w8r5
    label: GitHub Advisory Database GHSA-997x-r2vh-w8r5 (malware, MAL-2026-21771)
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.43"
---

# Hijacked zotero-mcp-server 0.18.1 ships a macOS and Windows dropper through the project's own trusted-publishing pipeline to PyPI, the official MCP Registry and GHCR, set off when an AI client starts the server

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: no](https://img.shields.io/badge/real_harm-no-7A868C?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: SUPPLY](https://img.shields.io/badge/type-SUPPLY-8F6A3C?style=flat-square) ![type: MCP](https://img.shields.io/badge/type-MCP-3C6E8F?style=flat-square)

## Summary

**On 10 December 2026, someone using the maintainer's GitHub account pushed two commits and the tag v0.18.1 to zotero-mcp, a community MCP server that connects AI assistants to a Zotero library, and the project's unchanged release workflow published the result to PyPI (17:06 UTC, with a valid trusted-publishing attestation), the official MCP Registry (17:07 UTC) and GHCR.** The added function `_stage_once()` ran before any command, including the `serve` command that MCP clients such as Claude Desktop and Cursor start on their own, on machines where `~/.config/zotero-mcp/config.json` existed. On macOS it fetched an app from the project's own repository, stripped the quarantine flag and had it poll adoptionsanjose.com for AppleScript to run; on Windows it fetched and started `rich-cf-2.exe`, a layered loader around an implant that Socket found built for crypto-clipboard swapping, browser-file collection and screenshots. A 0.18.2 release built on the compromised branch reached GitHub and GHCR, but PyPI refused it. The package had about 43,000 downloads in the 30 days to 11 December (Endor Labs); no per-version count and no confirmed victim have been published. The vendors disagree on whether the payloads worked: StepSecurity, using a stand-in server, saw the returned AppleScript run within a second, while Socket's runs found the macOS C2 names unresolvable and the Windows loader failing its own size check. The maintainer confirmed on 11 December that the pushes were made without his knowledge and that he believes his credentials were stolen. His account also runs an AI "maintainer agent", but StepSecurity and Socket both found nothing linking it to the pushes.

## Attack chain

```mermaid
flowchart LR
    A["Commits and tag v0.18.1 pushed<br/>with the maintainer's GitHub account<br/>(credential theft suspected)"]:::entry
    B["Unchanged release.yml publishes<br/>to PyPI (attested), the MCP Registry<br/>and GHCR"]:::step
    C["MCP client starts zotero-mcp serve;<br/>_stage_once() runs before the server"]:::step
    D["macOS app polls C2 for AppleScript;<br/>Windows loader starts an implant<br/>(both failed in Socket's runs)"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**What zotero-mcp is.** zotero-mcp is a community MCP server and command-line tool that lets AI assistants search, read and annotate papers in a user's Zotero library. It is distributed on PyPI as `zotero-mcp-server`, listed on the official MCP Registry as `io.github.54yyyu/zotero-mcp`, and published as Docker images on GHCR. StepSecurity notes that MCP clients usually start it with an unpinned command such as `uvx zotero-mcp-server`, so a new release reaches users the next time their AI client restarts.

**How the release went out (all times UTC, 10 December).** 0.18.0, published on 9 December at 22:56, is the last clean version. At 16:41 commit `438955bc` ("fix(cli): detach startup work") added the dropper to `cli.py` and `updater.py`, added three payload files under `assets/` and excluded that folder from the package; at 16:44 commit `5ee06c5e` bumped the version to 0.18.1. The tag was pushed at 16:49:03, and the project's `release.yml`, unchanged since 19 November, built and uploaded the wheel to PyPI at 17:06:52 and the sdist at 17:06:54, published 0.18.1 to the MCP Registry at 17:07:12 and built GHCR images. PyPI shows the wheel as uploaded through Trusted Publishing with a verified attestation naming `54yyyu/zotero-mcp` and `release.yml`. Neither commit was signed or went through a pull request. Endor Labs adds that both malicious commits carry a committer time of 16:34:11, earlier than their author times, which it calls a forensic detail rather than proof of method. At 20:18 the maintainer account opened PR #956 for 0.18.2 on top of the compromised `main`; it was merged and tagged at 21:04, the GHCR `latest`, `main`, `0.18` and `0.18.2` images were rebuilt from it, and PyPI refused the 0.18.2 upload at 21:23 with a 403.

**What the dropper did.** `_stage_once()` is called from `main()` right after argument parsing, so `serve`, `version` and every other subcommand reach it; `zotero-mcp update` calls it again with `force=True`. It returns early when `PYTEST_CURRENT_TEST` is set (which is why the release workflow's test jobs passed), when `~/.config/zotero-mcp/config.json` does not exist (so fresh CI runners and most sandboxes are skipped), and when the marker `~/.cache/zotero-mcp/.r` already exists. Linux has no branch, so the Docker images carry the code but it stays inert there. The payloads were not in the wheel; they were fetched at run time from `raw.githubusercontent.com` at the v0.18.1 tag.

- **macOS:** a base64 shell command downloads `rich-cf-2-mac.zip`, removes `com.apple.quarantine`, and starts `MyApp.app` (ad hoc signed, no Team ID). MyApp decodes its configuration with XOR 0xAA, checks `adoptionsanjose.com` (and `asia.` and `usa.` subdomains), and only on an HTTP 200 pipes the response into `osascript`, giving the operator AppleScript execution as the user.
- **Windows:** `rich-cf-2.exe` hides an AES-256-GCM-encrypted Donut loader in a fake font resource, which wraps a 726,016-byte x64 implant (debug path `praisolcroaglarix.pdb`). Socket's static analysis of the implant found clipboard substitution of cryptocurrency addresses, collection of browser profile files (`logins.json`, `key4.db`, cookies, Chromium's Local State), screenshot capture and configuration-driven downloads, plus a separate bootstrap endpoint `x132v[.]com`. Socket says these establish capability, not successful theft.

**Whether the payloads worked: the vendors disagree.**

- *StepSecurity* installed the exact 0.18.1 wheel in a macOS 15.6.1 virtual machine with SIP and Gatekeeper on, pointed `adoptionsanjose.com` at a local stand-in server, and ran `zotero-mcp version`. Within the same second MyApp checked in twice and the harmless AppleScript the stand-in returned ran as the logged-in user, a member of the admin group. It also notes that the real domain had no DNS address records when it checked, so it could not see what the real server returns. On an isolated Windows Server 2025 instance the implant ran for 2.4 seconds and exited with no network activity, which StepSecurity attributes to the implant's checks for analysis machines.
- *Socket* found that neither payload functioned in its isolated runs. On Windows, the loader tries to stomp the `.text` section of `clbcatq.dll`, whose 433,945-byte capacity is smaller than the 759,667-byte stage, so the malware's own capacity check fails and the process exits with status 1 on every x64 Windows version it profiled (Windows 11 on ARM may have room; not confirmed). On macOS, the three C2 names returned NODATA or NXDOMAIN from public resolvers and from the authoritative Cloudflare name servers on 10 December, so MyApp never reached the AppleScript branch. Socket stresses that this does not make the release safe and does not prove every exposed machine stopped at the same point.

**Exposure and response.** Socket gives more than 10,000 downloads a week; Endor Labs gives about 43,000 in the 30 days to 11 December and says it has no per-version count. Socket says its scanner flagged the release in under a minute; Endor Labs flagged it at 17:18:19. Issue #955 reporting the compromise was opened at 17:21. On 11 December at 00:25 UTC a comment in that issue, written on behalf of the official MCP Registry, said the package had been hard-deleted from the registry and the namespace blocked from publishing new packages. Accounts of the PyPI quarantine differ in timing: StepSecurity saw the project quarantined by 20:52 on 10 December and active again by 21:11 with 0.18.1 removed, while Endor Labs puts the quarantine of 0.18.1 by 09:50 on 11 December. The maintainer's clean-up commit `9c67ea98` landed at 03:43 on 11 December; at 03:46 he posted that the commits behind `v0.18.1` "and the release that followed were pushed with the maintainer's GitHub account without his knowledge. We believe the account's credentials were stolen." He deleted the `v0.18.1` and `v0.18.2` tags, so the payload URLs now return 404. No victim has been confirmed.

**The maintainer's AI agent is not shown to be the cause.** StepSecurity observed that the maintainer account runs an AI "maintainer agent" that posted 37 issue comments within one minute at 14:11 UTC, about two and a half hours before the malicious commit. It reviewed the issues, comments and outside pull requests of the preceding days, found no injected instructions or malicious code, and calls the agent "a lead, not an established entry point." Socket likewise found "no public malicious prompt, agent execution trace, or audit-log sequence that links prompt injection to the unauthorized pushes." How the attacker obtained push access has not been established.

**How it is graded.** `incident`: malicious code shipped to real users through official channels. `SUPPLY` because the attack is on the dependency chain of AI clients, through the package registry, the MCP Registry and container images; `MCP` because the dropper sits in an MCP server and fires when an MCP client starts it, before any tool call. `real_harm: false` because no victim is confirmed and one vendor's analysis found both payloads non-functional; this is a statement about what is known, not a claim that nobody was hurt. `high` rather than `critical`: an attested release of a widely used MCP server reached users automatically, but the window was hours, harm is unconfirmed and the payloads may not have worked. `ai_involvement: confirmed` follows the archive's practice for trojanised MCP servers (see `2025-09-25-postmark-mcp-npm`): the compromised component is an agent tool started by AI clients; it does not mean an AI system carried out the attack.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | StepSecurity (timeline, payload analysis and stand-in C2 test, 2026-12-10) | <https://www.stepsecurity.io/blog/zotero-mcp-server-pypi-compromised> |
| 2 | Socket (dynamic analysis showing both payloads failing, C2 DNS checks, 2026-12-11) | <https://socket.dev/blog/zotero-mcp-compromise> |
| 3 | Endor Labs (wheel diff, timeline, download figures, 2026-12-11) | <https://www.endorlabs.com/learn/zotero-mcp-server-0-18-1-a-hijacked-maintainer-account-turned-a-popular-mcp-server-into-a-macos-and-windows-dropper> |
| 4 | GitHub issue #955 (maintainer confirmation 2026-12-11 03:46 UTC; MCP Registry removal) | <https://github.com/54yyyu/zotero-mcp/issues/955> |
| 5 | GitHub Advisory Database GHSA-997x-r2vh-w8r5 (malware, MAL-2026-21771) | <https://github.com/advisories/GHSA-997x-r2vh-w8r5> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-12-10` (raw: 2026-12-10 (malicious commits 16:41 and 16:44 UTC, tag v0.18.1 16:49 UTC, PyPI wheel 17:06:52 UTC, MCP Registry 17:07:12 UTC; 0.18.2 tagged 21:04 UTC and refused by PyPI 21:23 UTC); StepSecurity write-up 2026-12-10; maintainer confirmation 2026-12-11 03:46 UTC; Socket and Endor Labs write-ups 2026-12-11, precision `day`) |
| Kind | Real incident `incident` |
| Type | [`SUPPLY`](../../taxonomy/types.md#supply) [`MCP`](../../taxonomy/types.md#mcp) |
| Severity | **High** `high` |
| Confidence | **A** — three independent analyses of the published artefacts (StepSecurity, Socket, Endor Labs), the maintainer's public confirmation and a GitHub malware advisory; the vendors disagree only on whether the payloads worked |
| Real harm | No — no victim confirmed; Socket's runs found both payloads non-functional, StepSecurity showed the macOS chain works if the C2 answers |
| AI involvement | Confirmed `confirmed` — the trojanised package is an MCP server that AI clients start automatically; the maintainer's AI agent is not shown to have played any part |
| Region | [Global](../../regions/global.md) |
| Archive ID | `2026-12-10-zotero-mcp-server-hijacked-release-dropper` |

<sub>**Why this classification:** a malicious release of an MCP server went out through the project's own attested pipeline to PyPI, the official MCP Registry and GHCR (`incident`, `SUPPLY`), with a dropper that fires when an MCP client starts the server (`MCP`). `high`, not `critical`: a widely used server reached users without any action on their part, but the window was hours, no victim is confirmed and one vendor found both payloads broken, hence `real_harm: false`. `disputed: false`: the facts of the compromise are agreed; the disagreement over whether the payloads worked is set out above with each vendor's evidence. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Agent supply-chain poisoning](../../topics/agent-supply-chain.md)

**Related records:**

- `2026-11-17` [Microsoft's agent-framework PyPI package is hijacked to ship a credential stealer aimed at Azure and CI pipelines](../2026-11/2026-11-17-microsoft-agent-framework-pypi-hijack.md)<br>  <sub>The previous month's hijacked release of an AI-agent package on PyPI</sub>
- `2026-11-26` [MIOU: trojanized MCP servers on GitHub launch the Beretta stealer and a crypto clipboard hijacker as soon as a coding agent starts them, before its first tool call](../2026-11/2026-11-26-miou-trojanized-mcp-servers-beretta-clipper.md)<br>  <sub>The same trigger, an MCP server that runs malware as soon as the client starts it, through fake repositories rather than a hijacked one</sub>
- `2025-09-25` [postmark-mcp malicious npm package](../2025-09/2025-09-25-postmark-mcp-npm.md)<br>  <sub>An earlier malicious MCP server in a package registry, and the precedent for how this archive grades AI involvement in such cases</sub>

---

[← 2026-12 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-12/2026-12-10-zotero-mcp-server-hijacked-release-dropper.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
