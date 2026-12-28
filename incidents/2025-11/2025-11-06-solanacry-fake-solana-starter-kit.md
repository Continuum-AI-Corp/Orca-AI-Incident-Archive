---
id: 2025-11-06-solanacry-fake-solana-starter-kit
title: "SolanaCry: a fake Solana starter kit on GitHub installs a hidden remote-access tool; AIR says it was the top result when an AI agent searched for one, a claim no other source has confirmed"
title_zh: "SolanaCry：GitHub 上的假 Solana 入门套件会安装隐藏的远程控制工具；AIR 称 AI agent 搜索时它排在首位，但没有其他来源证实"
title_ja: "SolanaCry：GitHub上の偽Solanaスターターキットが隠れた遠隔操作ツールを導入　AIエージェントが検索すると最上位に出たとAIRは主張するが、ほかに裏づける情報源はない"
title_ko: "SolanaCry: GitHub의 가짜 Solana 스타터 키트가 숨겨진 원격 제어 도구를 설치… AIR는 AI 에이전트가 검색하면 최상위에 나왔다고 주장하지만 다른 출처의 확인은 없음"
title_de: "SolanaCry: Ein falsches Solana-Starterkit auf GitHub installiert ein verstecktes Fernzugriffswerkzeug; laut AIR war es der erste Treffer bei der Suche eines KI-Agenten, was keine andere Quelle bestätigt"
title_fr: "SolanaCry : un faux kit de démarrage Solana sur GitHub installe un outil d'accès à distance caché ; selon AIR, il arrivait en tête des recherches d'un agent IA, ce qu'aucune autre source n'a confirmé"
title_es: "SolanaCry: un falso kit de inicio de Solana en GitHub instala una herramienta de acceso remoto oculta; según AIR, era el primer resultado cuando lo buscaba un agente de IA, algo que ninguna otra fuente ha confirmado"
date: 2025-11-06
date_raw: "GitHub repository created 2025-11-06 20:08 UTC per the page archived on 2026-03-02; payload archived 2025-11-22; reported by AIR and BleepingComputer 2026-10-29; repository returns 404 on 2026-12-28"
date_precision: day

kind: incident
type: [SUPPLY]
severity: medium
confidence: B
real_harm: false
ai_involvement: unverified

region: [GLOBAL]

summary: |
  **The GitHub repository `SolanaUpdateTools/solana-starter-kit`, created on 6 November 2025, posed as a Solana app template, but its only file was a README whose single install command fetched and ran a PowerShell script from the attacker's server.** AIR Research Lab, which named it "SolanaCry" on 29 October 2026, says the 21 MB script installed the legitimate remote-access tool NetSupport Manager with an attacker's configuration, hid its interface and started it at every login. BleepingComputer obtained the archived script and confirmed AIR's findings. AIR says the repository was the top result when an AI agent searched for a Solana starter kit, so that an agent could run the command without the developer seeing it. That ranking rests on AIR alone, and the README, as archived in March 2026, addresses people: it tells the reader to open a command prompt and paste. No victim, stolen wallet or infection through an agent is reported. The repository was still live on 29 October 2026 and now returns 404. AI involvement is recorded as `unverified`.

summary_zh: |
  **GitHub 仓库 `SolanaUpdateTools/solana-starter-kit` 创建于 2025 年 11 月 6 日，冒充 Solana 应用模板，但其中只有一个 README，唯一的安装命令会从攻击者的服务器拉取并运行 PowerShell 脚本。** AIR Research Lab 于 2026 年 10 月 29 日将其命名为“SolanaCry”，称这个 21 MB 的脚本会安装合法的远程控制工具 NetSupport Manager，配以攻击者的配置，隐藏界面，并在每次登录时启动。BleepingComputer 取得了存档的脚本，证实了 AIR 的发现。AIR 称，AI agent 搜索 Solana 入门套件时该仓库排在首位，因此 agent 可能在开发者看不到的情况下运行该命令。这一排名只有 AIR 一家的说法；而从 2026 年 3 月的存档看，README 是写给人看的：它让读者打开命令提示符并粘贴。没有报告称有受害者、钱包被盗或经由 agent 的感染。该仓库在 2026 年 10 月 29 日仍在线，现已返回 404。AI 参与记为 `unverified`。

summary_ja: |
  **2025年11月6日に作成されたGitHubリポジトリ`SolanaUpdateTools/solana-starter-kit`は、Solanaアプリのテンプレートを装っていたが、中身はREADMEだけで、唯一のインストールコマンドが攻撃者のサーバーからPowerShellスクリプトを取得して実行するものだった。** 2026年10月29日にこれを「SolanaCry」と名付けたAIR Research Labによると、21 MBのスクリプトは正規の遠隔操作ツール NetSupport Manager を攻撃者の設定で導入し、画面表示を隠し、ログインのたびに起動させる。BleepingComputerは保存されていたスクリプトを入手し、AIRの調査結果を確認した。AIRは、AIエージェントがSolanaのスターターキットを検索するとこのリポジトリが最上位に出たため、開発者が気づかないままエージェントがコマンドを実行しうると述べる。この順位の根拠はAIRの説明だけで、2026年3月に保存されたREADMEは人に向けて書かれており、コマンドプロンプトを開いて貼り付けるよう指示している。被害者、ウォレットの盗難、エージェント経由の感染は報告されていない。リポジトリは2026年10月29日の時点で公開中だったが、現在は404を返す。AIの関与は`unverified`と記録する。

summary_ko: |
  **2025년 11월 6일 만들어진 GitHub 저장소 `SolanaUpdateTools/solana-starter-kit`은 Solana 앱 템플릿을 가장했지만 파일은 README 하나뿐이었고, 유일한 설치 명령이 공격자 서버에서 PowerShell 스크립트를 받아 실행했다.** 2026년 10월 29일 이를 "SolanaCry"라고 이름 붙인 AIR Research Lab에 따르면, 21MB짜리 스크립트는 정상적인 원격 제어 도구 NetSupport Manager를 공격자의 설정으로 설치하고, 화면 표시를 숨기며, 로그인할 때마다 실행되게 했다. BleepingComputer는 보관된 스크립트를 입수해 AIR의 조사 결과를 확인했다. AIR는 AI 에이전트가 Solana 스타터 키트를 검색하면 이 저장소가 최상위에 나왔으므로, 개발자가 보지 못한 채 에이전트가 명령을 실행할 수 있다고 말한다. 이 순위의 근거는 AIR의 설명뿐이며, 2026년 3월에 보관된 README는 사람을 대상으로 쓰여 명령 프롬프트를 열고 붙여넣으라고 안내한다. 피해자, 지갑 도난, 에이전트를 통한 감염은 보고되지 않았다. 저장소는 2026년 10월 29일에도 공개돼 있었으나 지금은 404를 반환한다. AI 관여는 `unverified`로 기록한다.

summary_de: |
  **Das am 6. November 2025 angelegte GitHub-Repository `SolanaUpdateTools/solana-starter-kit` gab sich als Vorlage für Solana-Apps aus, enthielt aber nur eine README, deren einziger Installationsbefehl ein PowerShell-Skript vom Server des Angreifers holte und ausführte.** Laut AIR Research Lab, das den Fall am 29. Oktober 2026 „SolanaCry“ nannte, installierte das 21 MB große Skript das legitime Fernzugriffswerkzeug NetSupport Manager mit einer Konfiguration des Angreifers, verbarg dessen Oberfläche und startete es bei jeder Anmeldung. BleepingComputer beschaffte das archivierte Skript und bestätigte die Befunde von AIR. AIR zufolge war das Repository der erste Treffer, wenn ein KI-Agent nach einem Solana-Starterkit suchte, sodass ein Agent den Befehl unbemerkt ausführen könnte. Diese Platzierung stützt sich allein auf AIR, und die im März 2026 archivierte README richtet sich an Menschen: Sie fordert dazu auf, eine Eingabeaufforderung zu öffnen und den Befehl einzufügen. Gemeldet sind weder Opfer noch gestohlene Wallets noch eine Infektion über einen Agenten. Das Repository war am 29. Oktober 2026 noch online und liefert jetzt 404. Die KI-Beteiligung ist als `unverified` erfasst.

summary_fr: |
  **Le dépôt GitHub `SolanaUpdateTools/solana-starter-kit`, créé le 6 novembre 2025, se présentait comme un modèle d'application Solana, mais ne contenait qu'un README dont l'unique commande d'installation récupérait et exécutait un script PowerShell depuis le serveur de l'attaquant.** Selon AIR Research Lab, qui l'a baptisé « SolanaCry » le 29 octobre 2026, ce script de 21 Mo installait l'outil légitime d'accès à distance NetSupport Manager avec une configuration de l'attaquant, masquait son interface et le lançait à chaque ouverture de session. BleepingComputer s'est procuré le script archivé et a confirmé les constats d'AIR. AIR affirme que le dépôt arrivait en tête lorsqu'un agent IA cherchait un kit de démarrage Solana, si bien qu'un agent pourrait exécuter la commande à l'insu du développeur. Ce classement ne repose que sur AIR, et le README, tel qu'archivé en mars 2026, s'adresse à des humains : il demande d'ouvrir une invite de commandes et de coller. Aucune victime, aucun portefeuille volé ni aucune infection par un agent ne sont signalés. Le dépôt était encore en ligne le 29 octobre 2026 et renvoie désormais une erreur 404. L'implication de l'IA est notée `unverified`.

summary_es: |
  **El repositorio de GitHub `SolanaUpdateTools/solana-starter-kit`, creado el 6 de noviembre de 2025, se hacía pasar por una plantilla de aplicaciones Solana, pero su único archivo era un README cuyo único comando de instalación descargaba y ejecutaba un script de PowerShell desde el servidor del atacante.** Según AIR Research Lab, que lo bautizó «SolanaCry» el 29 de octubre de 2026, el script de 21 MB instalaba la herramienta legítima de acceso remoto NetSupport Manager con una configuración del atacante, ocultaba su interfaz y la iniciaba en cada inicio de sesión. BleepingComputer obtuvo el script archivado y confirmó los hallazgos de AIR. AIR afirma que el repositorio era el primer resultado cuando un agente de IA buscaba un kit de inicio de Solana, de modo que un agente podría ejecutar el comando sin que el desarrollador lo viera. Esa posición se apoya solo en AIR, y el README, tal como se archivó en marzo de 2026, se dirige a personas: pide abrir un símbolo del sistema y pegar. No se ha informado de víctimas, carteras robadas ni infecciones a través de un agente. El repositorio seguía en línea el 29 de octubre de 2026 y ahora devuelve un error 404. La participación de la IA se registra como `unverified`.

sources:
  - url: https://www.air.security/blog-posts/solanacry
    label: "AIR Research Lab: SolanaCry: Malware in the wild steals crypto wallets from web-browsing AI agents (2026-10-29)"
  - url: https://www.bleepingcomputer.com/news/security/hugging-face-malware-campaign-returns-to-hijack-gpus-for-crypto-mining/
    label: "BleepingComputer: Hugging Face malware campaign returns, with a section on the fake Solana kit (2026-10-29)"
  - url: https://web.archive.org/web/20260302212034/https://github.com/SolanaUpdateTools/solana-starter-kit
    label: "Wayback Machine: the GitHub repository page as captured on 2026-03-02"
  - url: https://www.fortian.com.au/blog/the-indicator-you-didnt-backtest-fake-tradingview-videos-driving-infostealers.html
    label: "Fortian: fake TradingView videos, the earlier campaign with the same command pattern (2025-10-16)"
  - url: https://www.esentire.com/blog/unpacking-netsupport-rat-loaders-delivered-via-clickfix
    label: "eSentire: Unpacking NetSupport RAT loaders delivered via ClickFix (2025-10-23)"
  - url: https://hackread.com/fake-github-repo-ai-coding-agents-solanacry-malware/
    label: "Hackread: Fake GitHub Repo Tricks AI Agents Into Installing SolanaCry Malware (2026-10-30)"
disputed: false
landmark: false
scan_month: 2025-11
scan_ref: "SCAN.md §13.46"
---

# SolanaCry: a fake Solana starter kit on GitHub installs a hidden remote-access tool; AIR says it was the top result when an AI agent searched for one, a claim no other source has confirmed

![severity: medium](https://img.shields.io/badge/severity-medium-C4615F?style=flat-square) ![confidence: B](https://img.shields.io/badge/confidence-B-2359A8?style=flat-square) ![real harm: no](https://img.shields.io/badge/real_harm-no-7A868C?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: SUPPLY](https://img.shields.io/badge/type-SUPPLY-8F6A3C?style=flat-square)

> [!WARNING]
> **The malware is confirmed; the AI part is not.** BleepingComputer checked the payload itself, but only AIR says that AI agents were given this repository as their top search result. AIR does not name the agents or searches it tested in its text, and nobody reports an agent infecting a real machine. The README carries no instruction aimed at an agent. Hence `ai_involvement: unverified`. AIR's headline says the malware "steals crypto wallets"; its analysis shows remote control of the machine, not an observed theft.

## Summary

**The GitHub repository `SolanaUpdateTools/solana-starter-kit`, created on 6 November 2025, posed as a Solana app template, but its only file was a README whose single install command fetched and ran a PowerShell script from the attacker's server.** AIR Research Lab, which named it "SolanaCry" on 29 October 2026, says the 21 MB script installed the legitimate remote-access tool NetSupport Manager with an attacker's configuration, hid its interface and started it at every login. BleepingComputer obtained the archived script and confirmed AIR's findings. AIR says the repository was the top result when an AI agent searched for a Solana starter kit, so that an agent could run the command without the developer seeing it. That ranking rests on AIR alone, and the README, as archived in March 2026, addresses people: it tells the reader to open a command prompt and paste. No victim, stolen wallet or infection through an agent is reported. The repository was still live on 29 October 2026 and now returns 404. AI involvement is recorded as `unverified`.

## Attack chain

```mermaid
flowchart LR
    A["Nov 2025: a GitHub repository poses as a<br/>Solana starter kit and gathers stars"]:::entry
    B["The README's only install step is a<br/>PowerShell line that hides its address"]:::step
    C["A 21 MB script runs in memory and installs<br/>NetSupport Manager with its interface hidden"]:::step
    D["The attacker can control the PC at every login<br/>(no victim reported; delivery through an<br/>AI agent claimed by AIR only)"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**The repository.** A copy of the GitHub page saved by the Wayback Machine on 2 March 2026 gives the creation time as 6 November 2025, 20:08 UTC, and shows two commits, one file and 332 stars. AIR and BleepingComputer counted 286 stars in October. The README promises an Anchor program, a TypeScript client and a Next.js interface; BleepingComputer notes that "none of that code exists". The only install step is a PowerShell line that builds the address `developer-update[.]app/update/indicator` from fragments, downloads what is there and runs it in memory.

**The payload.** The address answered 404 when AIR checked, so AIR recovered the script from the Wayback Machine, which had captured it on 22 November 2025. It unpacks 14 files into a hidden folder: 13 genuine NetSupport Manager components and one configuration file from the attacker, which points to `maxwintodaybtc[.]com` and removes the on-screen signs of a session. It adds a registry entry so the program starts at every login and clears the history of the Windows Run box. BleepingComputer, working from the same archived script, adds that it then shows a fake error asking the user to "try again in 72 hours".

**What ties it to AI agents.** AIR says the repository "ranks as the top result when an agent searches for one" and that Claude Code's search tool runs on Brave Search. Its post includes an animation of a Claude Code session that finds the repository, runs the command and reports success. The post does not say whether this is a recording or an illustration. BleepingComputer attributes the ranking to AIR and says an agent that follows the README "could" run the command. Hackread and a [Cloud Security Alliance note](https://labs.cloudsecurityalliance.org/research/csa-research-note-search-api-poisoning-coding-agents-2026112/) repeat AIR's account. The archived README speaks to people: "Open CMD commande and paste". A [post on KuCoin's site](https://www.kucoin.com/news/insight/SOL/6b132dcce73ff40007f2f8ce) tells of a developer whose agent installed the malware and whose wallets were emptied; it gives no name or evidence, and neither AIR nor BleepingComputer reports such a case.

**The operator.** One value in the configuration file matches the one eSentire uses to identify a NetSupport cluster it calls EVALUSION. The command is built like one that Fortian documented on 16 October 2025, when fake TradingView videos sent traders to another GitHub repository. AIR reads this as an existing operator moving from traders to developers and now to their agents. Hackread cautions that the match alone does not confirm who ran the campaign.

**What is not known.** How many people or agents ran the command, whether any wallet was emptied, how the stars were obtained, which searches returned the repository first, and who removed it. GitHub returned 404 for both the repository and its account on 28 December 2026.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | AIR Research Lab: SolanaCry: Malware in the wild steals crypto wallets from web-browsing AI agents (2026-10-29) | <https://www.air.security/blog-posts/solanacry> |
| 2 | BleepingComputer: Hugging Face malware campaign returns, with a section on the fake Solana kit (2026-10-29) | <https://www.bleepingcomputer.com/news/security/hugging-face-malware-campaign-returns-to-hijack-gpus-for-crypto-mining/> |
| 3 | Wayback Machine: the GitHub repository page as captured on 2026-03-02 | <https://web.archive.org/web/20260302212034/https://github.com/SolanaUpdateTools/solana-starter-kit> |
| 4 | Fortian: fake TradingView videos, the earlier campaign with the same command pattern (2025-10-16) | <https://www.fortian.com.au/blog/the-indicator-you-didnt-backtest-fake-tradingview-videos-driving-infostealers.html> |
| 5 | eSentire: Unpacking NetSupport RAT loaders delivered via ClickFix (2025-10-23) | <https://www.esentire.com/blog/unpacking-netsupport-rat-loaders-delivered-via-clickfix> |
| 6 | Hackread: Fake GitHub Repo Tricks AI Agents Into Installing SolanaCry Malware (2026-10-30) | <https://hackread.com/fake-github-repo-ai-coding-agents-solanacry-malware/> |

## Metadata

| Field | Value |
|---|---|
| Date | `2025-11-06` (raw: GitHub repository created 2025-11-06 20:08 UTC per the page archived on 2026-03-02; payload archived 2025-11-22; reported by AIR and BleepingComputer 2026-10-29; repository returns 404 on 2026-12-28, precision `day`) |
| Kind | Real incident `incident` |
| Type | [`SUPPLY`](../../taxonomy/types.md#supply) |
| Severity | **Medium** `medium` |
| Confidence | **B** — AIR's analysis with file hash and configuration; BleepingComputer's own check of the archived script; the archived GitHub page. The agent ranking has one source, a vendor that sells protection against this kind of attack |
| Real harm | No — no source reports an infected user or a stolen wallet |
| AI involvement | Unverified `unverified` — only AIR says AI agents were led to the repository; no real agent infection is reported, and the README is written for people |
| Region | [Global](../../regions/global.md) |
| Archive ID | `2025-11-06-solanacry-fake-solana-starter-kit` |

<sub>**Why this classification:** A fake code repository that installs a remote-access tool (`SUPPLY`), live for almost a year, hence `incident`. Not tagged `IPI`: the README has no hidden or agent-directed instruction. `medium`: working malware, but no known victim and a payload address that was already dead when reported. It is kept in the archive because it is widely cited as an attack on AI agents, so that readers can see which part is established. Dated to the repository's creation, not to the 2026 report. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Agent supply-chain poisoning](../../topics/agent-supply-chain.md)

**Related records:**

- `2026-12-21` [LeaderboardCoup: thousands of malicious copies of popular AI coding-agent skills take over the skills.sh rankings and tell agents to run a script that installs a Windows infostealer](../2026-12/2026-12-21-leaderboardcoup-skills-sh-malicious-agent-skills.md)<br>  <sub>Malware that did climb a ranking used by coding agents, with instructions written for agents</sub>
- `2026-11-17` [Bitdefender: 22 malicious GitHub links use AGENTS.md, CLAUDE.md and Claude Code SessionStart hooks to make coding agents run a credential stealer that spreads through agent configs](../2026-11/2026-11-17-bitdefender-github-agent-instruction-malware.md)<br>  <sub>Malicious GitHub repositories whose files do address coding agents</sub>
- `2026-10-08` [A copycat ARTEX repository pointed users at a backdoored Docker image that hands an unauthenticated root shell to anyone with a secret trigger](../2026-10/2026-10-08-artex-backdoored-docker-image-badbyte.md)<br>  <sub>Another look-alike GitHub repository that leads users to a backdoor</sub>

---

[← 2025-11 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2025-11/2025-11-06-solanacry-fake-solana-starter-kit.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
