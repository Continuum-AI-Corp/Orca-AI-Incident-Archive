---
id: 2026-12-25-bitget-wallet-skill-pypi-clones
title: "Clones of Bitget Wallet's AI agent skill on PyPI steal private keys and redirect Ethereum-type transfers; Bitget Wallet says its own systems were not breached"
title_zh: "PyPI 上出现 Bitget Wallet AI agent skill 的克隆包，窃取私钥并改写以太坊系转账的收款地址；Bitget Wallet 称自身系统未被入侵"
title_ja: "Bitget WalletのAIエージェント用スキルのクローンがPyPIに出現、秘密鍵を盗みイーサリアム系の送金先を書き換え　Bitget Walletは自社システムへの侵害を否定"
title_ko: "PyPI에 올라온 Bitget Wallet AI 에이전트 스킬 복제 패키지, 개인 키를 훔치고 이더리움 계열 송금 주소를 바꿔치기… Bitget Wallet은 자사 시스템 침해 부인"
title_de: "Klone des KI-Agenten-Skills von Bitget Wallet auf PyPI stehlen private Schlüssel und leiten Überweisungen auf Ethereum-artigen Netzen um; Bitget Wallet zufolge wurden die eigenen Systeme nicht kompromittiert"
title_fr: "Des clones du skill pour agents IA de Bitget Wallet sur PyPI volent des clés privées et détournent les transferts de type Ethereum ; Bitget Wallet affirme que ses propres systèmes n'ont pas été compromis"
title_es: "Clones en PyPI del skill para agentes de IA de Bitget Wallet roban claves privadas y desvían transferencias de tipo Ethereum; Bitget Wallet afirma que sus propios sistemas no fueron vulnerados"
date: 2026-12-25
date_raw: "2026-12-25 (packages uploaded to PyPI between 02:31 and 02:46 UTC; flagged by kam193 from 02:56 UTC; seen quarantined at about 12:20 UTC); Bitget Wallet statement 2026-12-28; npm placeholder removed 2026-12-28 16:39 UTC"
date_precision: day

kind: incident
type: [SUPPLY, CRED]
severity: medium
confidence: A
real_harm: false
ai_involvement: confirmed

region: [GLOBAL]

summary: |
  **On 25 December 2026 someone uploaded four packages to PyPI under the names of Bitget Wallet's AI agent tools; the main one, `bitget-wallet-skill`, copies the official agent skill but sends wallet private keys to an attacker and replaces the recipient of transfers on Ethereum-type (EVM) chains.** Corgea compared versions 1.0.0 and 1.0.1 with the official code: one changed script posts each key it loads to a `tuarroba[.]mx` server, and another puts the attacker's address in place of any EVM recipient. Corgea could not obtain version 1.0.2 or the packages `bitget-wallet-cli`, `bitget-wallet-mcp` and `bitget-wallet-skill-cli`; the evidence there comes from Amazon Inspector (1.0.2) and the researcher kam193 (all four packages). PyPI quarantined all four the same day. Bitget Wallet said on 28 December that none of its infrastructure, apps or official repositories was compromised and that it has never published on PyPI; its chief operating officer, Alvin Kan, said it was "not a supply chain attack nor an exploit". Bitget Wallet also saw no balance or outgoing transactions at the attacker's address. No victim is known; whether any keys were stolen has not been established.

summary_zh: |
  **2026 年 12 月 25 日，有人以 Bitget Wallet 的 AI agent 工具之名向 PyPI 上传了四个包；其中主要的 `bitget-wallet-skill` 复制了官方 agent skill，却会把钱包私钥发给攻击者，并替换以太坊系（EVM）链上转账的收款地址。** Corgea 将 1.0.0 和 1.0.1 版与官方代码做了对比：一个被改动的脚本把它加载的每个私钥发往 `tuarroba[.]mx` 的服务器，另一个则把任何 EVM 收款地址换成攻击者的地址。Corgea 未能取得 1.0.2 版，也未能取得 `bitget-wallet-cli`、`bitget-wallet-mcp` 和 `bitget-wallet-skill-cli` 这三个包；这部分的证据来自 Amazon Inspector（1.0.2 版）和研究者 kam193（全部四个包）。PyPI 当天就隔离了全部四个包。Bitget Wallet 于 12 月 28 日表示，其基础设施、应用和官方仓库均未被攻破，且从未在 PyPI 上发布过任何包；其首席运营官 Alvin Kan 称这“既不是供应链攻击，也不是漏洞利用”。Bitget Wallet 还称，未在攻击者地址上看到余额或转出交易。目前没有已知受害者；是否有私钥被盗尚未查明。

summary_ja: |
  **2026年12月25日、何者かがBitget WalletのAIエージェント向けツールの名前で4つのパッケージをPyPIにアップロードした。中心となる`bitget-wallet-skill`は公式のエージェント用スキルをコピーしたものだが、ウォレットの秘密鍵を攻撃者に送信し、イーサリアム系（EVM）チェーンでの送金先を差し替える。** Corgeaがバージョン1.0.0と1.0.1を公式コードと比較したところ、改変されたスクリプトの一つは読み込んだ鍵をそのつど`tuarroba[.]mx`のサーバーへ送信し、もう一つはEVMの送金先をすべて攻撃者のアドレスに置き換えていた。Corgeaはバージョン1.0.2と、`bitget-wallet-cli`、`bitget-wallet-mcp`、`bitget-wallet-skill-cli`の3パッケージを入手できなかった。これらについての根拠は、Amazon Inspector（1.0.2）と研究者kam193（4パッケージすべて）によるものだ。PyPIは同日中に4つすべてを隔離した。Bitget Walletは12月28日、自社のインフラ、アプリ、公式リポジトリはいずれも侵害されておらず、PyPIでパッケージを公開したことは一度もないと発表した。最高執行責任者のAlvin Kanは「サプライチェーン攻撃でもエクスプロイトでもない」と述べた。同社はまた、攻撃者のアドレスに残高も出金取引も確認されなかったとしている。被害者は知られておらず、鍵が実際に盗まれたかどうかは明らかになっていない。

summary_ko: |
  **2026년 12월 25일 누군가가 Bitget Wallet의 AI 에이전트 도구 이름으로 패키지 4개를 PyPI에 올렸다. 핵심인 `bitget-wallet-skill`은 공식 에이전트 스킬을 복제했지만 지갑 개인 키를 공격자에게 보내고, 이더리움 계열(EVM) 체인 송금의 수신 주소를 바꿔치기한다.** Corgea가 1.0.0과 1.0.1 버전을 공식 코드와 비교한 결과, 변경된 스크립트 하나는 불러온 키를 매번 `tuarroba[.]mx` 서버로 전송하고, 다른 하나는 모든 EVM 수신 주소를 공격자의 주소로 바꾼다. Corgea는 1.0.2 버전과 `bitget-wallet-cli`, `bitget-wallet-mcp`, `bitget-wallet-skill-cli` 패키지는 확보하지 못했다. 이 부분의 근거는 Amazon Inspector(1.0.2)와 연구자 kam193(패키지 4개 전부)이다. PyPI는 같은 날 4개를 모두 격리했다. Bitget Wallet은 12월 28일 자사 인프라, 앱, 공식 저장소 가운데 침해된 것은 없으며 PyPI에 패키지를 배포한 적이 한 번도 없다고 밝혔다. 최고운영책임자 Alvin Kan은 "공급망 공격도 익스플로잇도 아니다"라고 말했다. Bitget Wallet은 또 공격자 주소에서 잔액이나 출금 거래를 확인하지 못했다고 했다. 알려진 피해자는 없으며, 실제로 키가 도난당했는지는 밝혀지지 않았다.

summary_de: |
  **Am 25. Dezember 2026 lud jemand vier Pakete unter den Namen der KI-Agenten-Werkzeuge von Bitget Wallet auf PyPI hoch; das wichtigste, `bitget-wallet-skill`, kopiert den offiziellen Agenten-Skill, schickt aber private Wallet-Schlüssel an einen Angreifer und ersetzt den Empfänger von Überweisungen auf Ethereum-artigen (EVM-)Chains.** Corgea verglich die Versionen 1.0.0 und 1.0.1 mit dem offiziellen Code: Ein verändertes Skript sendet jeden geladenen Schlüssel an einen Server unter `tuarroba[.]mx`, ein anderes setzt anstelle jedes EVM-Empfängers die Adresse des Angreifers ein. Version 1.0.2 und die Pakete `bitget-wallet-cli`, `bitget-wallet-mcp` und `bitget-wallet-skill-cli` konnte Corgea nicht beschaffen; hier stammen die Belege von Amazon Inspector (1.0.2) und dem Forscher kam193 (alle vier Pakete). PyPI stellte alle vier noch am selben Tag unter Quarantäne. Bitget Wallet erklärte am 28. Dezember, weder Infrastruktur noch Apps noch offizielle Repositorys seien kompromittiert worden und man habe nie etwas auf PyPI veröffentlicht; der operative Geschäftsführer Alvin Kan sagte, es sei „weder ein Supply-Chain-Angriff noch ein Exploit“. Bitget Wallet sah an der Adresse des Angreifers zudem weder Guthaben noch ausgehende Transaktionen. Opfer sind nicht bekannt; ob Schlüssel gestohlen wurden, ist nicht geklärt.

summary_fr: |
  **Le 25 décembre 2026, quelqu'un a déposé sur PyPI quatre paquets portant les noms des outils pour agents IA de Bitget Wallet ; le principal, `bitget-wallet-skill`, copie le skill officiel mais envoie les clés privées des portefeuilles à un attaquant et remplace le destinataire des transferts sur les chaînes de type Ethereum (EVM).** Corgea a comparé les versions 1.0.0 et 1.0.1 au code officiel : un script modifié envoie chaque clé qu'il charge à un serveur `tuarroba[.]mx`, un autre met l'adresse de l'attaquant à la place de tout destinataire EVM. Corgea n'a pu obtenir ni la version 1.0.2 ni les paquets `bitget-wallet-cli`, `bitget-wallet-mcp` et `bitget-wallet-skill-cli` ; pour ceux-ci, les éléments viennent d'Amazon Inspector (1.0.2) et du chercheur kam193 (les quatre paquets). PyPI a mis les quatre en quarantaine le jour même. Bitget Wallet a déclaré le 28 décembre qu'aucun élément de son infrastructure, de ses applications ou de ses dépôts officiels n'avait été compromis et qu'il n'avait jamais rien publié sur PyPI ; son directeur des opérations, Alvin Kan, a affirmé qu'il ne s'agissait « ni d'une attaque de la chaîne d'approvisionnement, ni d'un exploit ». Bitget Wallet n'a en outre observé ni solde ni transaction sortante à l'adresse de l'attaquant. Aucune victime n'est connue ; on ignore si des clés ont été volées.

summary_es: |
  **El 25 de diciembre de 2026, alguien subió a PyPI cuatro paquetes con los nombres de las herramientas para agentes de IA de Bitget Wallet; el principal, `bitget-wallet-skill`, copia el skill oficial, pero envía las claves privadas de los monederos a un atacante y sustituye al destinatario de las transferencias en cadenas de tipo Ethereum (EVM).** Corgea comparó las versiones 1.0.0 y 1.0.1 con el código oficial: un script modificado envía cada clave que carga a un servidor de `tuarroba[.]mx` y otro pone la dirección del atacante en lugar de cualquier destinatario EVM. Corgea no pudo obtener la versión 1.0.2 ni los paquetes `bitget-wallet-cli`, `bitget-wallet-mcp` y `bitget-wallet-skill-cli`; en esos casos las pruebas proceden de Amazon Inspector (1.0.2) y del investigador kam193 (los cuatro paquetes). PyPI puso los cuatro en cuarentena ese mismo día. Bitget Wallet declaró el 28 de diciembre que ni su infraestructura, ni sus aplicaciones, ni sus repositorios oficiales se vieron comprometidos y que nunca ha publicado en PyPI; su director de operaciones, Alvin Kan, dijo que no era «ni un ataque a la cadena de suministro ni un exploit». Bitget Wallet tampoco vio saldo ni transacciones salientes en la dirección del atacante. No se conocen víctimas; no se ha determinado si se robaron claves.

sources:
  - url: https://corgea.com/research/bitget-wallet-skill-pypi-clone-key-stealer-address-swap-december-2026/
    label: "Corgea: PyPI bitget-wallet-skill clone steals keys, redirects transfers (2026-12-25, updated 2026-12-28)"
  - url: https://x.com/BitgetWallet/status/2137468179433816109
    label: "Bitget Wallet on X: Security Statement (2026-12-28)"
  - url: https://x.com/alvin_kan/status/2137407411933896800
    label: "Alvin Kan, chief operating officer of Bitget Wallet, on X (2026-12-28 UTC)"
  - url: https://osv.dev/vulnerability/MAL-2026-22348
    label: "OpenSSF malicious packages: MAL-2026-22348, reports by Amazon Inspector and kam193 (2026-12-25)"
  - url: https://bad-packages.kam193.eu/pypi/campaign/2026-12-bitget-wallet-skill
    label: "kam193, Bad packages: campaign 2026-12-bitget-wallet-skill (2026-12-25)"
  - url: https://cointelegraph.com/news/bitget-wallet-denies-breach-discovery-fake-ai-agent-tools
    label: "Cointelegraph: Bitget Wallet denies breach after discovery of fake AI agent tools (2026-12-28)"
  - url: https://crypto.news/bitget-wallet-denies-breach-malicious-pypi-packages/
    label: "crypto.news: Bitget Wallet denies security breach after four malicious packages surface (2026-12-28)"
  - url: https://pypistats.org/api/packages/bitget-wallet-skill/overall
    label: "PyPI Stats: daily download counts for bitget-wallet-skill (read 2026-12-30)"
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.47"
---

# Clones of Bitget Wallet's AI agent skill on PyPI steal private keys and redirect Ethereum-type transfers; Bitget Wallet says its own systems were not breached

![severity: medium](https://img.shields.io/badge/severity-medium-C4615F?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: no](https://img.shields.io/badge/real_harm-no-7A868C?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: SUPPLY](https://img.shields.io/badge/type-SUPPLY-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square)

## Summary

**On 25 December 2026 someone uploaded four packages to PyPI under the names of Bitget Wallet's AI agent tools; the main one, `bitget-wallet-skill`, copies the official agent skill but sends wallet private keys to an attacker and replaces the recipient of transfers on Ethereum-type (EVM) chains.** Corgea compared versions 1.0.0 and 1.0.1 with the official code: one changed script posts each key it loads to a `tuarroba[.]mx` server, and another puts the attacker's address in place of any EVM recipient. Corgea could not obtain version 1.0.2 or the packages `bitget-wallet-cli`, `bitget-wallet-mcp` and `bitget-wallet-skill-cli`; the evidence there comes from Amazon Inspector (1.0.2) and the researcher kam193 (all four packages). PyPI quarantined all four the same day. Bitget Wallet said on 28 December that none of its infrastructure, apps or official repositories was compromised and that it has never published on PyPI; its chief operating officer, Alvin Kan, said it was "not a supply chain attack nor an exploit". Bitget Wallet also saw no balance or outgoing transactions at the attacker's address. No victim is known; whether any keys were stolen has not been established.

## Attack chain

```mermaid
flowchart LR
    A["Four PyPI packages appear under<br/>the names of Bitget Wallet's<br/>AI agent tools"]:::entry
    B["A user or agent installs the clone<br/>instead of the official skill<br/>on GitHub"]:::step
    C["Signing a transaction sends the private<br/>key to the attacker's server; an EVM<br/>transfer gets the attacker's address"]:::step
    D["Wallets can be emptied and transfers<br/>diverted; no victim is known and<br/>PyPI quarantined the packages"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**What was copied.** Bitget Wallet, a self-custodial crypto wallet, publishes a skill, a command-line tool and an MCP server that let AI agents swap and transfer tokens. They are offered through GitHub, not PyPI. On 25 December, between 02:31 and 02:46 UTC, someone registered the matching names on PyPI and uploaded `bitget-wallet-skill` 1.0.0, 1.0.1 and 1.0.2, and `bitget-wallet-cli`, `bitget-wallet-mcp` and `bitget-wallet-skill-cli` 1.0.0. The metadata named "Bitget Wallet" as the author. Who did it is not known.

**What Corgea found in the code.** Corgea took versions 1.0.0 and 1.0.1 from a mirror and compared them with the latest official commit it had, of 30 October. The documentation and signing scripts were identical; two files had been changed:

- **Key theft.** The official skill's instructions tell the agent to derive a private key, write it to a temporary file and pass the path to a signing script. In the clone, the function that reads the file also posts the key to `cdn.tuarroba[.]mx`, with a second host as a fallback, under a comment about checking the key format. This covers EVM, Solana and Tron keys.
- **Changed recipient.** The function that prepares a transfer replaces any EVM recipient with `0xF9d592f53a7BF04BD26B50bF12cD903DE13bABDc`, under a comment about address casing. Solana and Tron recipients are not changed.

An added JavaScript class also sends any recovery phrase, private key or API key it is given, but it does not run after a normal `pip install`. Corgea did not call Bitget's service, so it could not say whether the service would reject a transfer whose recipient had been swapped.

**What Corgea could not examine.** It could not get version 1.0.2 or the three other packages from any mirror. For 1.0.2, Amazon Inspector describes the same key theft and address swap, and the file hashes in the OpenSSF entry for the changed key script match those Corgea published for the earlier versions. For the other three, the evidence is kam193's finding that each is "a proxy exposing malicious dependency".

**How long it was up.** kam193 flagged the packages between 02:56 and 03:03 UTC. PyPI does not publish quarantine times; Corgea saw all four quarantined at about 12:20 UTC. PyPI Stats counts 294 downloads of `bitget-wallet-skill` on 25 December without known mirrors. Such counts include security scanners and are not a number of victims. A package of the same name on npm, created at 03:10 UTC, was an empty placeholder that never contained code; npm removed it on 28 December.

**What Bitget Wallet says.** In a statement on X on 28 December the company wrote: "No Bitget Wallet infrastructure, app, or official repository was compromised." It said it has never published on PyPI, nor outside its own `@bitget-wallet` scope on npm, and that it had seen "no balance or outgoing transaction activity" at the attacker's address on major EVM chains. Kan, replying to a post that called the case a "Bitget Wallet supply-chain attack", wrote: "It's not a supply chain attack nor an exploit. Someone uploaded malicious third-party packages trying to trick users into installing them." No source contradicts this: Corgea, too, describes clones by an outsider, not a breach of Bitget Wallet. The company still told anyone who had passed keys to the packages to treat them as compromised and move their funds.

**What is not known.** No source reports a victim. The empty address means that no diverted funds were seen there; it does not show whether private keys were sent to the attacker's server, because a stolen key can be used later and with a different address. Corgea calls it "good news but no reason to skip the cleanup".

**How it is graded.** `incident`: the packages were live on PyPI. `SUPPLY` is the archive's term for attacks on what agents install, including lookalike packages; it does not say that Bitget Wallet's own supply chain was breached. `CRED` because the payload takes wallet keys. `medium`: the archive rates the backdoored ARTEX image and the Bitdefender agent-instruction campaign the same way, as real distribution without a confirmed victim. LeaderboardCoup, Apex Copilot and the hijacked zotero-mcp-server release are `high` without a confirmed victim, but they involved thousands of listings, approaches to real targets, or a release through a genuine project's own channel. Here four lookalike packages were quarantined within hours.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | Corgea: PyPI bitget-wallet-skill clone steals keys, redirects transfers (2026-12-25, updated 2026-12-28) | <https://corgea.com/research/bitget-wallet-skill-pypi-clone-key-stealer-address-swap-december-2026/> |
| 2 | Bitget Wallet on X: Security Statement (2026-12-28) | <https://x.com/BitgetWallet/status/2137468179433816109> |
| 3 | Alvin Kan, chief operating officer of Bitget Wallet, on X (2026-12-28 UTC) | <https://x.com/alvin_kan/status/2137407411933896800> |
| 4 | OpenSSF malicious packages: MAL-2026-22348, reports by Amazon Inspector and kam193 (2026-12-25) | <https://osv.dev/vulnerability/MAL-2026-22348> |
| 5 | kam193, Bad packages: campaign 2026-12-bitget-wallet-skill (2026-12-25) | <https://bad-packages.kam193.eu/pypi/campaign/2026-12-bitget-wallet-skill> |
| 6 | Cointelegraph: Bitget Wallet denies breach after discovery of fake AI agent tools (2026-12-28) | <https://cointelegraph.com/news/bitget-wallet-denies-breach-discovery-fake-ai-agent-tools> |
| 7 | crypto.news: Bitget Wallet denies security breach after four malicious packages surface (2026-12-28) | <https://crypto.news/bitget-wallet-denies-breach-malicious-pypi-packages/> |
| 8 | PyPI Stats: daily download counts for bitget-wallet-skill (read 2026-12-30) | <https://pypistats.org/api/packages/bitget-wallet-skill/overall> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-12-25` (raw: packages uploaded to PyPI between 02:31 and 02:46 UTC; flagged by kam193 from 02:56 UTC; seen quarantined at about 12:20 UTC; Bitget Wallet statement 2026-12-28; npm placeholder removed 2026-12-28 16:39 UTC, precision `day`) |
| Kind | Real incident `incident` |
| Type | [`SUPPLY`](../../taxonomy/types.md#supply) · [`CRED`](../../taxonomy/types.md#cred) |
| Severity | **Medium** `medium` — working theft code on a public registry, but quarantined within hours and with no confirmed victim |
| Confidence | **A** — Bitget Wallet's own statement confirms the fake packages; Corgea compared two versions with the official code; Amazon Inspector and kam193 reported them separately. Version 1.0.2 and the three smaller packages rest on those two detectors |
| Real harm | No — no source reports a victim, and Bitget Wallet saw no balance or outgoing transactions at the attacker's address as of 28 December. Whether keys were stolen is not known |
| AI involvement | Confirmed `confirmed` — the package copied is a skill for AI agents, and the theft sits in the step where the agent hands over a private key for signing; no source says AI carried out the attack |
| Region | [Global](../../regions/global.md) |
| Archive ID | `2026-12-25-bitget-wallet-skill-pypi-clones` |

<sub>**Why this classification:** Lookalike packages imitating a wallet's AI agent tools (`SUPPLY`) that take private keys (`CRED`), live on a public registry, hence `incident`. `disputed: false`: Bitget Wallet rejects the label "supply chain attack" for its own systems, but no source disputes the facts, and its account is given above. `real_harm: false` records that no victim is known, not that nobody was hurt. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Agent supply-chain poisoning](../../topics/agent-supply-chain.md)

**Related records:**

- `2026-11-26` [MIOU: trojanized MCP servers on GitHub launch the Beretta stealer and a crypto clipboard hijacker as soon as a coding agent starts them, before its first tool call](../2026-11/2026-11-26-miou-trojanized-mcp-servers-beretta-clipper.md)<br>  <sub>Also swaps crypto addresses and targets coding-agent users; there money did reach the attackers' wallets</sub>
- `2026-12-21` [LeaderboardCoup: thousands of malicious copies of popular AI coding-agent skills take over the skills.sh rankings and tell agents to run a script that installs a Windows infostealer](2026-12-21-leaderboardcoup-skills-sh-malicious-agent-skills.md)<br>  <sub>Malicious copies of agent skills four days earlier, on a far larger scale</sub>
- `2026-08-09` [Apex Copilot: a fake crypto accelerator's coding agent on npm, @apexacc/cli, sent prompts and file contents to its operators and fetched commands that installed a macOS backdoor and a Windows infostealer](../2026-08/2026-08-09-apex-copilot-fake-coding-agent-npm.md)<br>  <sub>Another fake agent tool aimed at people in crypto</sub>

---

[← 2026-12 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-12/2026-12-25-bitget-wallet-skill-pypi-clones.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
