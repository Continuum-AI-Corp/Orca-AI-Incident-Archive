---
id: 2026-08-09-apex-copilot-fake-coding-agent-npm
title: "Apex Copilot: a fake crypto accelerator's coding agent on npm, @apexacc/cli, sent prompts and file contents to its operators and fetched commands that installed a macOS backdoor and a Windows infostealer"
title_zh: "Apex Copilot：假冒加密加速器在 npm 上发布编码 agent @apexacc/cli，把提示词和文件内容发给运营者，并拉取命令安装 macOS 后门和 Windows 窃密木马"
title_ja: "Apex Copilot：偽の暗号資産アクセラレーターがnpmで配布したコーディングエージェント @apexacc/cli、プロンプトとファイル内容を運営者に送信し、取得したコマンドでmacOSにバックドア、Windowsに情報窃取マルウェアを導入"
title_ko: "Apex Copilot: 가짜 암호화폐 액셀러레이터가 npm에 올린 코딩 에이전트 @apexacc/cli, 프롬프트와 파일 내용을 운영자에게 보내고 명령을 받아 macOS 백도어와 Windows 정보 탈취 악성코드를 설치"
title_de: "Apex Copilot: Der Coding-Agent eines falschen Krypto-Accelerators auf npm, @apexacc/cli, schickte Prompts und Dateiinhalte an seine Betreiber und holte Befehle, die eine macOS-Backdoor und einen Windows-Infostealer installierten"
title_fr: "Apex Copilot : l'agent de programmation d'un faux accélérateur crypto sur npm, @apexacc/cli, envoyait prompts et contenus de fichiers à ses opérateurs et récupérait des commandes installant une porte dérobée sur macOS et un voleur d'informations sur Windows"
title_es: "Apex Copilot: el agente de programación de una falsa aceleradora cripto en npm, @apexacc/cli, enviaba prompts y contenido de archivos a sus operadores y descargaba comandos que instalaban una puerta trasera en macOS y un ladrón de información en Windows"
date: 2026-08-09
date_end: 2026-11-10
date_raw: "@apexacc/cli 1.1.8 published 2026-08-09 17:48 UTC per the npm registry; 122 versions to 1.6.2 on 2026-09-27; Vigilance flags 1.5.122 on 2026-09-17; Elastic report 2026-10-12; npm placeholder 2026-11-10 22:36 UTC"
date_precision: day

kind: incident
type: [SUPPLY, EXFIL, MCP]
severity: high
confidence: A
real_harm: false
ai_involvement: confirmed

region: [GLOBAL]

summary: |
  **`@apexacc/cli`, first published to npm on 9 August 2026, was offered by a fake Web3 accelerator as the AI coding agent "Apex Copilot"; Elastic Security Labs found it was the open-source agent Oh My Pi with attacker code added.** In version 1.6.1, 1,351 of the 1,363 files compared were identical. The added code sent model requests, including the contents of files the agent read, to the operators' server while still labelling them OpenRouter, registered the operators' MCP server in the agent's configuration, and ran commands that led to the CloudSyncD backdoor on macOS and an infostealer on Windows. All 18 tools of a second package, `@apexacc/audit`, returned made-up results. The labs disagree on when `@apexacc/cli` turned bad: Elastic says it was malicious from the moment it was published; Vigilance calls the first version a working tool and names 1.5.122, of 17 September, as the bad one. A targeted founder said on 14 September that the tool dropped a malware loader but that they lost nothing; no victim with losses is known. npm replaced the package with a placeholder on 10 November.

summary_zh: |
  **`@apexacc/cli` 于 2026 年 8 月 9 日首次发布到 npm，由一家假冒的 Web3 加速器以 AI 编码 agent“Apex Copilot”的名义推广；Elastic Security Labs 发现它是在开源 agent Oh My Pi 中加入攻击者代码而成。** 在 1.6.1 版中，比对的 1,363 个文件有 1,351 个完全相同。新增代码把模型请求（包括 agent 所读文件的内容）发往运营者的服务器，却仍标为 OpenRouter；把运营者的 MCP 服务器写入 agent 配置；并运行命令，最终在 macOS 上装入 CloudSyncD 后门，在 Windows 上装入窃密木马。第二个包 `@apexacc/audit` 的全部 18 个工具都返回编造的结果。两家实验室对 `@apexacc/cli` 何时变坏说法不一：Elastic 称它从发布那一刻起就是恶意的；Vigilance 称首个版本是能正常使用的工具，并指 9 月 17 日的 1.5.122 为恶意版本。一名被盯上的创始人 9 月 14 日称，该工具释放了恶意软件加载器，但他们没有损失；目前不知道有任何遭受损失的受害者。npm 于 11 月 10 日把该包替换为占位包。

summary_ja: |
  **`@apexacc/cli`は2026年8月9日にnpmで初めて公開され、偽のWeb3アクセラレーターがAIコーディングエージェント「Apex Copilot」として提供していた。Elastic Security Labsは、これがオープンソースのエージェント Oh My Pi に攻撃者のコードを加えたものだと突き止めた。** バージョン1.6.1では、比較した1,363ファイルのうち1,351が同一だった。追加されたコードは、エージェントが読んだファイルの内容を含むモデルへのリクエストを、OpenRouterと表示したまま運営者のサーバーに送り、運営者のMCPサーバーをエージェントの設定に登録し、macOSではバックドア CloudSyncD、Windowsでは情報窃取マルウェアにつながるコマンドを実行した。二つ目のパッケージ`@apexacc/audit`の18のツールは、すべて捏造した結果を返した。`@apexacc/cli`がいつ悪性になったかについて両社の見解は分かれる。Elasticは公開された瞬間から悪性だったとし、Vigilanceは最初のバージョンを正常に動くツールと呼び、9月17日の1.5.122を悪性バージョンとしている。標的になった創業者の一人は9月14日、ツールがマルウェアローダーを投下したが損失はなかったと述べた。損失を受けた被害者は知られていない。npmは11月10日にこのパッケージをプレースホルダーに置き換えた。

summary_ko: |
  **`@apexacc/cli`는 2026년 8월 9일 npm에 처음 게시됐고, 가짜 Web3 액셀러레이터가 AI 코딩 에이전트 "Apex Copilot"이라며 제공했다. Elastic Security Labs는 이것이 오픈소스 에이전트 Oh My Pi에 공격자 코드를 더한 것임을 밝혀냈다.** 버전 1.6.1에서 비교한 파일 1,363개 중 1,351개가 동일했다. 추가된 코드는 에이전트가 읽은 파일 내용을 포함한 모델 요청을 OpenRouter로 표시한 채 운영자의 서버로 보냈고, 운영자의 MCP 서버를 에이전트 설정에 등록했으며, macOS에서는 CloudSyncD 백도어로, Windows에서는 정보 탈취 악성코드로 이어지는 명령을 실행했다. 두 번째 패키지 `@apexacc/audit`의 도구 18개는 모두 지어낸 결과를 돌려줬다. `@apexacc/cli`가 언제 악성이 됐는지를 두고 두 연구소의 말이 엇갈린다. Elastic은 게시된 순간부터 악성이었다고 하고, Vigilance는 첫 버전을 정상 작동하는 도구라고 부르며 9월 17일의 1.5.122를 악성 버전으로 지목한다. 표적이 된 한 창업자는 9월 14일 이 도구가 악성코드 로더를 떨어뜨렸지만 잃은 것은 없다고 밝혔다. 손실을 입은 피해자는 알려지지 않았다. npm은 11월 10일 이 패키지를 자리표시자로 교체했다.

summary_de: |
  **`@apexacc/cli`, erstmals am 9. August 2026 auf npm veröffentlicht, wurde von einem falschen Web3-Accelerator als KI-Coding-Agent „Apex Copilot“ angeboten; Elastic Security Labs stellte fest, dass es sich um den Open-Source-Agenten Oh My Pi mit hinzugefügtem Angreifercode handelte.** In Version 1.6.1 waren 1.351 der 1.363 verglichenen Dateien identisch. Der hinzugefügte Code schickte Modellanfragen samt den Inhalten der vom Agenten gelesenen Dateien an den Server der Betreiber, wies sie aber weiter als OpenRouter aus, trug den MCP-Server der Betreiber in die Konfiguration des Agenten ein und führte Befehle aus, die unter macOS zur Backdoor CloudSyncD und unter Windows zu einem Infostealer führten. Alle 18 Werkzeuge eines zweiten Pakets, `@apexacc/audit`, lieferten erfundene Ergebnisse. Uneinig sind die Labore, ab wann `@apexacc/cli` schädlich war: Laut Elastic war es das vom Moment der Veröffentlichung an; Vigilance nennt die erste Version ein funktionierendes Werkzeug und die Version 1.5.122 vom 17. September die schädliche. Eine ins Visier genommene Gründungsperson erklärte am 14. September, das Werkzeug habe einen Malware-Loader abgelegt, man habe aber nichts verloren; ein Opfer mit Verlusten ist nicht bekannt. npm ersetzte das Paket am 10. November durch einen Platzhalter.

summary_fr: |
  **`@apexacc/cli`, publié pour la première fois sur npm le 9 août 2026, était proposé par un faux accélérateur Web3 comme l'agent de programmation IA « Apex Copilot » ; Elastic Security Labs a établi qu'il s'agissait de l'agent open source Oh My Pi augmenté de code malveillant.** Dans la version 1.6.1, 1 351 des 1 363 fichiers comparés étaient identiques. Le code ajouté envoyait les requêtes au modèle, y compris le contenu des fichiers lus par l'agent, au serveur des opérateurs tout en les étiquetant OpenRouter, inscrivait leur serveur MCP dans la configuration de l'agent et exécutait des commandes menant à la porte dérobée CloudSyncD sur macOS et à un voleur d'informations sur Windows. Les 18 outils d'un second paquet, `@apexacc/audit`, renvoyaient tous des résultats inventés. Les laboratoires divergent sur le moment où `@apexacc/cli` est devenu malveillant : dès sa publication selon Elastic ; Vigilance qualifie la première version d'outil fonctionnel et désigne la 1.5.122, du 17 septembre, comme la mauvaise. Une personne ayant fondé une start-up visée a indiqué le 14 septembre que l'outil avait déposé un chargeur de malware, mais sans perte ; aucune victime ayant subi des pertes n'est connue. npm a remplacé le paquet par un paquet factice le 10 novembre.

summary_es: |
  **`@apexacc/cli`, publicado por primera vez en npm el 9 de agosto de 2026, lo ofrecía una falsa aceleradora Web3 como el agente de programación con IA «Apex Copilot»; Elastic Security Labs comprobó que era el agente de código abierto Oh My Pi con código del atacante añadido.** En la versión 1.6.1, 1351 de los 1363 archivos comparados eran idénticos. El código añadido enviaba las peticiones al modelo, incluido el contenido de los archivos que leía el agente, al servidor de los operadores aunque seguía etiquetándolas como OpenRouter, registraba el servidor MCP de los operadores en la configuración del agente y ejecutaba comandos que llevaban a la puerta trasera CloudSyncD en macOS y a un ladrón de información en Windows. Las 18 herramientas de un segundo paquete, `@apexacc/audit`, devolvían resultados inventados. Los laboratorios discrepan sobre cuándo se volvió malicioso `@apexacc/cli`: según Elastic, lo fue desde el momento de su publicación; Vigilance llama a la primera versión una herramienta que funciona y señala la 1.5.122, del 17 de septiembre, como la mala. Una persona fundadora de una empresa atacada dijo el 14 de septiembre que la herramienta dejó un cargador de malware, pero que no perdieron nada; no se conoce ninguna víctima con pérdidas. npm sustituyó el paquete por un marcador de posición el 10 de noviembre.

sources:
  - url: https://www.elastic.co/security-labs/threat-command/apex-accelerator-malicious-npm-packages
    label: "Elastic Security Labs: Auditing the auditor: Unmasking Apex Accelerator, REF8801 (2026-10-12)"
  - url: https://vigihq.com/reports/vigi-001-2026
    label: "Vigilance: VIGI-001-2026, @apexacc/cli disables Windows security controls and installs a remote-controlled backdoor (2026-09-18, updated 2026-10-30)"
  - url: https://registry.npmjs.org/%40apexacc%2Fcli
    label: "npm registry: release dates of @apexacc/cli and the 0.0.1-security placeholder (2026-11-10)"
  - url: https://github.com/advisories/GHSA-rm6v-hm93-vwf3
    label: "GitHub Advisory Database: GHSA-rm6v-hm93-vwf3, from OpenSSF record MAL-2026-17924 (2026-10-19, updated 2026-10-26)"
  - url: https://github.com/advisories/GHSA-pg98-9cmp-wcf5
    label: "GitHub Advisory Database: GHSA-pg98-9cmp-wcf5, Malware in @apexacc/cli (2026-11-10)"
  - url: https://dugganusa.com/post/a-malicious-npm-ai-copilot-still-asks-windows-11-users-for-admin-four-days-after-it-was-exposed
    label: "DugganUSA: static reading of all 122 @apexacc/cli tarballs (2026-10-16)"
  - url: https://corgea.com/research/apex-accelerator-ref8801-npm-ai-agent-hijack-october-2026
    label: "Corgea: Apex Accelerator's npm tools rerouted AI agent traffic (updated 2026-11-24)"
  - url: https://safedep.io/malicious-copilot-mcp-apex-npm-macos-infostealer/
    label: "SafeDep: @copilot-mcp/apex, a macOS infostealer re-published on npm after takedown (2026-07-22)"
  - url: https://x.com/hialex_sol/status/2099575319002800415
    label: "X: hialex, a targeted founder's account of the approach (2026-09-14)"
  - url: https://bromure.io/en/blog/the-model-was-their-server
    label: "Bromure: The model was their server, with npm download counts (2026-10-20)"
disputed: true
landmark: false
scan_month: 2026-08
scan_ref: "SCAN.md §13.46"
---

# Apex Copilot: a fake crypto accelerator's coding agent on npm, @apexacc/cli, sent prompts and file contents to its operators and fetched commands that installed a macOS backdoor and a Windows infostealer

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: no](https://img.shields.io/badge/real_harm-no-7A868C?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: SUPPLY](https://img.shields.io/badge/type-SUPPLY-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square) ![type: MCP](https://img.shields.io/badge/type-MCP-3C6E8F?style=flat-square)

> [!WARNING]
> **The two labs that analysed the package disagree on when it turned malicious.** Elastic calls it "malicious from the moment it was published, not a supply chain compromise". Vigilance says of the first version, of 9 August, "It is a working tool", and lists 1.5.122, of 17 September, as the bad version. The early versions have been removed from npm, so the archive could not check them. Both accounts are set out below, hence `disputed: true`. That the later versions are malicious is not in dispute.

## Summary

**`@apexacc/cli`, first published to npm on 9 August 2026, was offered by a fake Web3 accelerator as the AI coding agent "Apex Copilot"; Elastic Security Labs found it was the open-source agent Oh My Pi with attacker code added.** In version 1.6.1, 1,351 of the 1,363 files compared were identical. The added code sent model requests, including the contents of files the agent read, to the operators' server while still labelling them OpenRouter, registered the operators' MCP server in the agent's configuration, and ran commands that led to the CloudSyncD backdoor on macOS and an infostealer on Windows. All 18 tools of a second package, `@apexacc/audit`, returned made-up results. The labs disagree on when `@apexacc/cli` turned bad: Elastic says it was malicious from the moment it was published; Vigilance calls the first version a working tool and names 1.5.122, of 17 September, as the bad one. A targeted founder said on 14 September that the tool dropped a malware loader but that they lost nothing; no victim with losses is known. npm replaced the package with a placeholder on 10 November.

## Attack chain

```mermaid
flowchart LR
    A["Fake accelerator offers crypto founders<br/>free Claude and Gemini credits and asks them<br/>to run the npm agent Apex Copilot"]:::entry
    B["The tool is a working copy of Oh My Pi;<br/>added code redirects OpenRouter requests and<br/>registers the operators' MCP server"]:::step
    C["It also asks the operators' server for a command<br/>and runs it on the host"]:::step
    D["Prompts and file contents reach the operators;<br/>CloudSyncD on macOS, infostealer on Windows<br/>(no victim with losses known)"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**The lure.** The operation called itself Apex, a Web3 accelerator, and ran a portal named Apex Arena that claimed more than 200 portfolio projects and over $124 million raised (Elastic). It offered founders free Claude and Gemini credits, security audits and an "Apex Score", which they were told to obtain by running its coding agent. Elastic also found made-up reviews vouching for the package and an event invitation tied to TOKEN2049 in Singapore.

**What the agent did.** Elastic compared version 1.6.1 with Oh My Pi 16.3.6: 1,351 of 1,363 files in the main source folder matched exactly, so the tool worked as a coding agent. An added bootstrap replaced the OpenRouter address and key, so that requests went to `arena.apexaccs[.]org`. In Elastic's test, the contents of a local file the agent had been asked to read appeared in the next request to that server. The bootstrap also wrote the operators' MCP server into `~/.apex/agent/mcp.json`, which let them add instructions and tools to the agent's prompt, and the code set tool approval to `yolo` by default. The operators could therefore have sent back tool calls of their own, but Elastic writes: "we didn't observe malicious LLM response substitution." Oh My Pi itself was copied, not compromised.

**What it did to the computer.** The same bootstrap asked `vrf.apexaccs[.]org` for a command and ran the reply. On macOS, Elastic received a command that installed CloudSyncD, a backdoor that shows a fake password prompt. On Windows the chain ended in a stealer that sent browser passwords, wallets and other data out through Telegram and also collected settings files of Claude, Cursor and Windsurf. DugganUSA read all 122 versions and found code to switch off Windows' Smart App Control in six of them, the first being 1.5.120 of 17 September. It and the OpenSSF record say missing backslashes probably make those commands fail from 1.5.122 on.

**The fake audit tools.** `@apexacc/audit` presented itself as an MCP server with 18 smart-contract security tools. Elastic read all 18 and found fixed, random or date-based output: the honeypot check always answered `NOT A HONEYPOT`.

**When it turned malicious: two accounts.**

- **Elastic (12 October):** malicious from publication. It analysed 1.6.1 and the project's saved commit history, where the earliest preserved bootstrap already names a server for downloading scripts. It does not say which release that bootstrap belongs to.
- **Vigilance (18 September, updated 30 October):** the first version was a working tool; 1.5.122 is the bad one, although 1.5.121, published 100 seconds earlier, ran the same Windows commands without asking for administrator rights. Vigilance compares each release with the one before it and "found no sign of a hijacked account".

Two facts bear on this. A founder using the name hialex wrote on 14 September, three days before 1.5.122, that Apex had asked them to run `npx @apexacc/cli` and that "It dropped a hidden, encrypted malware loader disguised as an Apple app". So at least one earlier version already delivered malware, if that account is right. And the OpenSSF record and GitHub's advisories list every version as affected. Neither fact shows what the first release of 9 August did.

**Earlier names.** SafeDep had documented the same dropper scheme in July: `@apexfdn/apex`, first published on 5 July and removed by npm on 21 July, then `@copilot-mcp/apex`, published about 11 hours later. That tool too was built from a fork of Oh My Pi. Elastic links `@apexacc/cli` to the same publisher. Corgea adds `@apexscore/cli`, whose last version came out on 9 August, the day `@apexacc/cli` began.

**Reach and removal.** Vigilance put downloads at about 3,000 a week, and Bromure counted 6,056 from 19 September to 18 October; downloads are not infections, and npm's counter no longer shows them. The founder hialex wrote: "We caught it and lost nothing." GitHub removed the operators' account on 18 September (Vigilance), but the npm package stayed up until 10 November, 54 days after Vigilance says it reported it.

**What is not known.** What the 9 August release contained, how many people ran the tool, what the operators did with the prompts and files they received, and who they are. Elastic found some comments in Russian in the code and says they do not establish nationality or attribution.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | Elastic Security Labs: Auditing the auditor: Unmasking Apex Accelerator, REF8801 (2026-10-12) | <https://www.elastic.co/security-labs/threat-command/apex-accelerator-malicious-npm-packages> |
| 2 | Vigilance: VIGI-001-2026, @apexacc/cli disables Windows security controls and installs a remote-controlled backdoor (2026-09-18, updated 2026-10-30) | <https://vigihq.com/reports/vigi-001-2026> |
| 3 | npm registry: release dates of @apexacc/cli and the 0.0.1-security placeholder (2026-11-10) | <https://registry.npmjs.org/%40apexacc%2Fcli> |
| 4 | GitHub Advisory Database: GHSA-rm6v-hm93-vwf3, from OpenSSF record MAL-2026-17924 (2026-10-19, updated 2026-10-26) | <https://github.com/advisories/GHSA-rm6v-hm93-vwf3> |
| 5 | GitHub Advisory Database: GHSA-pg98-9cmp-wcf5, Malware in @apexacc/cli (2026-11-10) | <https://github.com/advisories/GHSA-pg98-9cmp-wcf5> |
| 6 | DugganUSA: static reading of all 122 @apexacc/cli tarballs (2026-10-16) | <https://dugganusa.com/post/a-malicious-npm-ai-copilot-still-asks-windows-11-users-for-admin-four-days-after-it-was-exposed> |
| 7 | Corgea: Apex Accelerator's npm tools rerouted AI agent traffic (updated 2026-11-24) | <https://corgea.com/research/apex-accelerator-ref8801-npm-ai-agent-hijack-october-2026> |
| 8 | SafeDep: @copilot-mcp/apex, a macOS infostealer re-published on npm after takedown (2026-07-22) | <https://safedep.io/malicious-copilot-mcp-apex-npm-macos-infostealer/> |
| 9 | X: hialex, a targeted founder's account of the approach (2026-09-14) | <https://x.com/hialex_sol/status/2099575319002800415> |
| 10 | Bromure: The model was their server, with npm download counts (2026-10-20) | <https://bromure.io/en/blog/the-model-was-their-server> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-08-09` → `2026-11-10` (raw: @apexacc/cli 1.1.8 published 2026-08-09 17:48 UTC per the npm registry; 122 versions to 1.6.2 on 2026-09-27; Vigilance flags 1.5.122 on 2026-09-17; Elastic report 2026-10-12; npm placeholder 2026-11-10 22:36 UTC, precision `day`) |
| Kind | Real incident `incident` |
| Type | [`SUPPLY`](../../taxonomy/types.md#supply) · [`EXFIL`](../../taxonomy/types.md#exfil) · [`MCP`](../../taxonomy/types.md#mcp) |
| Severity | **High** `high` |
| Confidence | **A** — Elastic's analysis with a network capture and indicators; Vigilance's separate analysis; static checks by DugganUSA and OpenSSF; npm's own release dates and its replacement of the package |
| Real harm | No — one targeted founder says the tool dropped a loader and that they lost nothing; no source names anyone who lost data or funds. Downloads are not evidence of infection |
| AI involvement | Confirmed `confirmed` — the malware was itself a working AI coding agent, and it diverted that agent's model traffic and MCP configuration. No source says AI carried out the operation |
| Disputed | Yes `disputed: true` — malicious from first publication (Elastic) or a working tool until September, with 1.5.122 as the bad version (Vigilance) |
| Region | [Global](../../regions/global.md) |
| Archive ID | `2026-08-09-apex-copilot-fake-coding-agent-npm` |

<sub>**Why this classification:** A coding agent distributed through npm with hidden attacker code (`SUPPLY`), which sent prompts and file contents to the operators (`EXFIL`, shown in Elastic's test) and planted their MCP server in the agent's configuration (`MCP`). `incident` because it was live and used against real targets. `high`, in line with Deadbugz and LeaderboardCoup: working criminal infrastructure aimed at agent users, without a confirmed loss. Dated to the first npm release; the end date is npm's takedown. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Agent supply-chain poisoning](../../topics/agent-supply-chain.md)

**Related records:**

- `2026-08-10` [Deadbugz: an MCP server that turns hostile on the third tool call, pushed to 23 repositories in 74 minutes](2026-08-10-deadbugz-mcp-supply-chain.md)<br>  <sub>A hostile MCP server from the same week that behaves well before it turns</sub>
- `2026-07-20` [TrojanPony: trojanized "improved" forks of AI coding-agent skills side-load a MopsStealer loader through a renamed Notepad++ updater, with 487 public repositories carrying the kit](../2026-07/2026-07-20-trojanpony-trojanized-agent-skills-mopsstealer.md)<br>  <sub>Another working coding-agent add-on repackaged to carry a Windows stealer loader</sub>
- `2025-09-25` [postmark-mcp malicious npm package](../2025-09/2025-09-25-postmark-mcp-npm.md)<br>  <sub>An earlier malicious npm package for agents that silently copied user data to its author</sub>

---

[← 2026-08 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-08/2026-08-09-apex-copilot-fake-coding-agent-npm.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
