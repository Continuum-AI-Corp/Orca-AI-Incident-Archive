---
id: 2026-07-30-hunt-io-ai-agents-aerospace-defense-suppliers
title: "Hunt.io: exposed attacker servers show AI agents working through a list of 130 US and European aerospace and defence organisations; most of it is targeting, but the operator's report counts admin access on 138 Artifactory servers"
title_zh: "Hunt.io：暴露的攻击者服务器显示，AI agent 正按名单逐一处理 130 家美欧航空航天与国防机构；多数只是瞄准，但操作者的报告称拿到了 138 台 Artifactory 服务器的管理员权限"
title_ja: "Hunt.io：露出した攻撃者サーバーから、AIエージェントが米欧の航空宇宙・防衛関連130組織のリストを順に処理していたことが判明　大半は標的の選定段階だが、操作者の報告書はArtifactoryサーバー138台の管理者権限を取得したとしている"
title_ko: "Hunt.io: 노출된 공격자 서버에서 AI 에이전트가 미국·유럽 항공우주·방위 조직 130곳의 목록을 차례로 처리한 정황 확인… 대부분은 표적 선정 단계지만 운영자 보고서는 Artifactory 서버 138대의 관리자 권한을 얻었다고 집계"
title_de: "Hunt.io: Offene Angreiferserver zeigen KI-Agenten, die eine Liste von 130 Luft- und Raumfahrt- sowie Rüstungsorganisationen in den USA und Europa abarbeiten; das meiste ist Zielauswahl, doch der Bericht des Betreibers zählt Adminzugriff auf 138 Artifactory-Server"
title_fr: "Hunt.io : des serveurs d'attaquant exposés montrent des agents IA traitant une liste de 130 organisations américaines et européennes de l'aérospatiale et de la défense ; il s'agit surtout de ciblage, mais le rapport de l'opérateur revendique un accès administrateur à 138 serveurs Artifactory"
title_es: "Hunt.io: servidores expuestos de un atacante muestran a agentes de IA recorriendo una lista de 130 organizaciones aeroespaciales y de defensa de EE. UU. y Europa; la mayor parte es selección de objetivos, pero el informe del operador cuenta acceso de administrador a 138 servidores Artifactory"
date: 2026-07-30
date_end: 2026-11-26
date_raw: "2026-07-30→2026-11-26 (30 and 31 July: dated output of the Artifactory sweep, the earliest dated activity and the clearest compromise in Hunt.io's report; 4 August: pipeline run against a supplier to defence programmes; 19 October to 20 November: exploitation ledger; 26 November: last operator memo; servers found mid-October to late November; report published 2026-12-21)"
date_precision: day

kind: incident
type: [WEAPON]
severity: high
confidence: B
real_harm: true
ai_involvement: confirmed

region: [US, EU]

summary: |
  **On 21 December 2026 Hunt.io described four exposed attacker servers, holding nearly 30,000 files, on which AI agents ran much of a hacking operation against aerospace, defence and research organisations in the US and Europe.** Targeting: the operator's ARTEX report lists 130 organisations, 42 tested and 26 with findings. Claims: two remote-code-execution "proofs" against defence suppliers rest on a harmless arithmetic test. Compromise: for a sweep of JFrog Artifactory servers on 30 and 31 July, the operator's report counts admin access on 138 of 320, and raw output shows commands run on dozens, one of them a European aerospace manufacturer's; the sweep covered many industries. A separate exploitation tool logged 6,225 hosts, of which 386 tie to a real run. Scripts were aimed at a US defence contractor's internal AI assistant, with no evidence of access to its chats. The agents ran on DeepSeek and Grok models; a person chose the targets and overrode refusals. Hunt.io withholds the names of compromised organisations and names no culprit. Press coverage rests on its report.

summary_zh: |
  **2026 年 12 月 21 日，Hunt.io 披露了四台暴露在外的攻击者服务器，内有近 3 万个文件；AI agent 在这些服务器上承担了一场黑客行动的大部分工作，目标是美国和欧洲的航空航天、国防与科研机构。** 瞄准：操作者的 ARTEX 报告列出 130 家机构，其中 42 家被测试，26 家有发现。自称的战果：针对国防供应商的两项远程代码执行“证明”，依据只是一次无害的算术测试。入侵：7 月 30 日至 31 日对 JFrog Artifactory 服务器的扫荡中，操作者的报告称在 320 台中拿到 138 台的管理员权限，原始输出显示在其中数十台上执行了命令，有一台属于一家欧洲航空航天制造商；这次扫荡涉及许多行业。另一个漏洞利用工具记录了 6,225 台主机，其中 386 台能对应到真实的利用任务。还有脚本瞄准一家美国国防承包商的内部 AI 助手，没有证据显示其聊天内容被访问。这些 agent 使用 DeepSeek 和 Grok 模型；目标由人选定，模型拒绝时也由人推翻。Hunt.io 没有公布被入侵机构的名称，也没有指认攻击者。媒体报道均以其报告为依据。

summary_ja: |
  **2026年12月21日、Hunt.ioは、3万近いファイルを含む攻撃者のサーバー4台が露出していたと公表した。そこではAIエージェントが、米国と欧州の航空宇宙・防衛・研究機関に対するハッキング活動の多くを担っていた。** 標的：操作者のARTEX報告書は130組織を挙げ、うち42をテストし、26で何らかの発見があったとしている。自称の成果：防衛関連サプライヤーに対する二件のリモートコード実行の「証明」は、無害な算術テストだけに基づく。侵害：7月30日と31日のJFrog Artifactoryサーバーへの一斉攻撃について、操作者の報告書は320台中138台で管理者権限を得たと数え、生の出力には数十台でコマンドが実行された記録があり、うち一台は欧州の航空宇宙メーカーのものだった。この一斉攻撃は多くの業種に及んでいた。別のエクスプロイト用ツールは6,225台のホストを記録し、そのうち実際の実行に結び付くのは386台である。米国の防衛請負企業の社内AIアシスタントを狙うスクリプトもあったが、チャット内容にアクセスした証拠はない。エージェントはDeepSeekとGrokのモデルで動き、標的を選び、モデルの拒否を覆したのは人間だった。Hunt.ioは侵害された組織の名前を伏せ、犯人も特定していない。報道は同社の報告書に依拠している。

summary_ko: |
  **2026년 12월 21일 Hunt.io는 약 3만 개의 파일이 담긴 노출된 공격자 서버 4대를 공개했다. 이 서버들에서 AI 에이전트는 미국과 유럽의 항공우주·방위·연구 기관을 노린 해킹 작전의 상당 부분을 수행했다.** 표적: 운영자의 ARTEX 보고서는 130개 조직을 열거하며, 그중 42곳을 시험했고 26곳에서 발견 사항이 있었다고 한다. 주장: 방위 공급업체에 대한 원격 코드 실행 "증명" 두 건은 무해한 산술 테스트에만 근거한다. 침해: 7월 30일과 31일 JFrog Artifactory 서버를 훑은 공격에서 운영자 보고서는 320대 중 138대의 관리자 권한을 얻었다고 집계했고, 원시 출력에는 수십 대에서 명령을 실행한 기록이 있으며 그중 한 대는 유럽 항공우주 제조업체의 것이었다. 이 공격은 여러 업종에 걸쳐 있었다. 별도의 익스플로잇 도구는 호스트 6,225대를 기록했는데, 실제 실행과 연결되는 것은 386대다. 미국 방위산업체의 사내 AI 비서를 겨냥한 스크립트도 있었지만 대화 내용에 접근했다는 증거는 없다. 에이전트는 DeepSeek과 Grok 모델로 구동됐고, 표적을 고르고 모델의 거부를 뒤집은 것은 사람이었다. Hunt.io는 침해된 조직의 이름을 공개하지 않았고 배후도 지목하지 않았다. 언론 보도는 이 보고서에 근거한다.

summary_de: |
  **Am 21. Dezember 2026 beschrieb Hunt.io vier offen zugängliche Angreiferserver mit fast 30.000 Dateien, auf denen KI-Agenten einen großen Teil einer Hacking-Operation gegen Luft- und Raumfahrt-, Rüstungs- und Forschungsorganisationen in den USA und Europa ausführten.** Zielauswahl: Der ARTEX-Bericht des Betreibers nennt 130 Organisationen, davon 42 getestet und 26 mit Befunden. Behauptungen: Zwei „Belege“ für Remotecodeausführung bei Rüstungszulieferern beruhen auf einem harmlosen Rechentest. Kompromittierung: Für einen Durchlauf gegen JFrog-Artifactory-Server am 30. und 31. Juli zählt der Bericht des Betreibers Adminzugriff auf 138 von 320 Servern, und Rohausgaben zeigen Befehle auf Dutzenden davon, darunter einem Server eines europäischen Luft- und Raumfahrtherstellers; der Durchlauf betraf viele Branchen. Ein separates Exploit-Werkzeug verzeichnete 6.225 Hosts, von denen sich 386 einem echten Lauf zuordnen lassen. Skripte richteten sich gegen den internen KI-Assistenten eines US-Rüstungsunternehmens; Belege für einen Zugriff auf Chats gibt es nicht. Die Agenten liefen mit Modellen von DeepSeek und Grok; ein Mensch wählte die Ziele und setzte sich über Weigerungen hinweg. Hunt.io hält die Namen kompromittierter Organisationen zurück und benennt keinen Täter. Die Presseberichte stützen sich auf diesen Bericht.

summary_fr: |
  **Le 21 décembre 2026, Hunt.io a décrit quatre serveurs d'attaquant exposés, contenant près de 30 000 fichiers, sur lesquels des agents IA ont mené une grande partie d'une opération de piratage visant des organisations de l'aérospatiale, de la défense et de la recherche aux États-Unis et en Europe.** Ciblage : le rapport ARTEX de l'opérateur recense 130 organisations, dont 42 testées et 26 avec des résultats. Revendications : deux « preuves » d'exécution de code à distance chez des fournisseurs de la défense reposent sur un test arithmétique inoffensif. Compromission : pour un balayage de serveurs JFrog Artifactory les 30 et 31 juillet, le rapport de l'opérateur compte un accès administrateur sur 138 des 320 serveurs, et les sorties brutes montrent des commandes exécutées sur des dizaines d'entre eux, dont un appartenant à un fabricant aérospatial européen ; ce balayage touchait de nombreux secteurs. Un autre outil d'exploitation a enregistré 6 225 hôtes, dont 386 se rattachent à une exécution réelle. Des scripts visaient l'assistant IA interne d'un industriel américain de la défense, sans preuve d'accès aux conversations. Les agents utilisaient des modèles DeepSeek et Grok ; un humain choisissait les cibles et passait outre les refus. Hunt.io tait le nom des organisations compromises et ne désigne aucun responsable. La presse s'appuie sur son rapport.

summary_es: |
  **El 21 de diciembre de 2026, Hunt.io describió cuatro servidores expuestos de un atacante, con casi 30.000 archivos, en los que agentes de IA ejecutaron gran parte de una operación de hackeo contra organizaciones aeroespaciales, de defensa y de investigación de EE. UU. y Europa.** Selección de objetivos: el informe de ARTEX del operador enumera 130 organizaciones, 42 probadas y 26 con hallazgos. Afirmaciones: dos «pruebas» de ejecución remota de código contra proveedores de defensa se basan en un test aritmético inofensivo. Compromiso: en un barrido de servidores JFrog Artifactory el 30 y el 31 de julio, el informe del operador cuenta acceso de administrador a 138 de 320, y las salidas sin procesar muestran comandos ejecutados en decenas de ellos, uno de un fabricante aeroespacial europeo; el barrido abarcó muchos sectores. Otra herramienta de explotación registró 6.225 hosts, de los que 386 corresponden a una ejecución real. Hubo scripts dirigidos al asistente interno de IA de un contratista de defensa estadounidense, sin pruebas de acceso a sus chats. Los agentes funcionaban con modelos de DeepSeek y Grok; una persona elegía los objetivos y anulaba las negativas. Hunt.io no revela los nombres de las organizaciones comprometidas ni señala a un culpable. La cobertura de prensa se basa en su informe.

sources:
  - url: https://hunt.io/blog/ai-agents-targeting-aerospace-defense-suppliers
    label: "Hunt.io: AI Agents Targeted 130+ US and European Aerospace & Defense Suppliers (2026-12-21)"
  - url: https://therecord.media/ai-agents-in-hacking-campaign-targeting-defense-companies
    label: "The Record: AI agents used in hacking campaign targeting US, European defense industries (2026-12-22)"
  - url: https://www.securityweek.com/ai-assisted-campaign-targets-aerospace-and-defense-firms-in-us-europe/
    label: "SecurityWeek: AI-Assisted Campaign Targets Aerospace and Defense Firms in US, Europe (2026-12-23)"
  - url: https://securityaffairs.com/206169/hacking/ai-agents-target-over-130-defense-and-aerospace-organizations-in-hacking-campaign.html
    label: "Security Affairs: AI Agents Target Over 130 Defense and Aerospace Organizations in Hacking Campaign (2026-12-22)"
  - url: https://www.ithome.com.tw/news/181637
    label: "iThome (Taiwan, in Chinese): report on the Hunt.io findings (2026-12-24)"
disputed: false
landmark: false
scan_month: 2026-07
scan_ref: "SCAN.md §13.46"
---

# Hunt.io: exposed attacker servers show AI agents working through a list of 130 US and European aerospace and defence organisations; most of it is targeting, but the operator's report counts admin access on 138 Artifactory servers

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: B](https://img.shields.io/badge/confidence-B-2359A8?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square)

## Summary

**On 21 December 2026 Hunt.io described four exposed attacker servers, holding nearly 30,000 files, on which AI agents ran much of a hacking operation against aerospace, defence and research organisations in the US and Europe.** Targeting: the operator's ARTEX report lists 130 organisations, 42 tested and 26 with findings. Claims: two remote-code-execution "proofs" against defence suppliers rest on a harmless arithmetic test. Compromise: for a sweep of JFrog Artifactory servers on 30 and 31 July, the operator's report counts admin access on 138 of 320, and raw output shows commands run on dozens, one of them a European aerospace manufacturer's; the sweep covered many industries. A separate exploitation tool logged 6,225 hosts, of which 386 tie to a real run. Scripts were aimed at a US defence contractor's internal AI assistant, with no evidence of access to its chats. The agents ran on DeepSeek and Grok models; a person chose the targets and overrode refusals. Hunt.io withholds the names of compromised organisations and names no culprit. Press coverage rests on its report.

## Attack chain

```mermaid
flowchart LR
    A["The operator loads target lists: 130 aerospace<br/>and defence organisations, about 320 Artifactory<br/>servers, web assets of US laboratories"]:::entry
    B["Hermes and ARTEX agents on DeepSeek and<br/>Grok scan, rank, test and queue the next run;<br/>a person overrides refusals"]:::step
    C["A tool set to strike without approval logs<br/>6,225 hosts; 386 tie to a real run"]:::step
    D["Operator's report: admin on 138 Artifactory<br/>servers; raw output shows commands on dozens;<br/>no victim is named"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**What was found.** Between mid-October and late November 2026 Hunt.io's scanning found four servers with open directories, hosted in Hong Kong, Los Angeles, Toronto and Dallas. It thinks they belong to "likely one operator or a linked group, although the files contain no direct link between the servers". All four hold operator-made material in Simplified Chinese; Hunt.io calls this context and attributes the activity to no group or country. It gave CISA and national CERTs an advance copy and held the report back to allow time for fixes.

**Targeting and testing.** ARTEX's own report counts 130 organisations, 42 tested and 26 with findings (3 critical, 45 high, 64 medium). "Those are the operator's figures", Hunt.io writes. A review of eight paused tasks on 19 November recorded no objective achieved. Separately, on 4 August a scripted pipeline maintained by the Hermes agent spent 85 minutes on a network test and measurement company that serves defence programmes. It listed 457 web assets and 120 scanner findings, 110 of them informational. The staff email addresses and leaked credentials it collected came from public sources and commercial breach services, not from an intrusion. The companies Hunt.io names, among them QinetiQ, Foster-Miller and RTX, "appear only as targets".

**What the operator claims.** Two suppliers, a maker of defence accessories and a maker of connectors, are recorded as remote code execution. The proof is an uploaded PHP file that answered 3x3 with 9. For the first, the operator admits that the full request and response were not saved and that the original node was rebuilt. For the second, no access to an internal network was shown. A memo dated 26 November also claims unauthorised access or a takeover at four organisations, whose names Hunt.io withholds.

**What was compromised.** Hunt.io writes that "Much of what we found is targeting, but some of it is confirmed compromise, from exposed data and unauthorized uploads to admin access on 138 Artifactory servers". The figure of 138 out of 320 comes from the operator's report; raw output records commands run on dozens of these servers. The one belonging to a European aerospace manufacturer was a row in a list of hundreds across many industries, not a chosen target. Hunt.io does not say which flaw was used, or whether any software package was altered. In the ledger of another tool, cve-ops, 386 of 6,225 hosts carry a CVE and job number. On one CVE card, 129 of the 137 recorded hits were a single grid of honeypots.

**What the agents did, and what the person did.** The Hermes server ran agents through the Claude Code client, connected to DeepSeek and Grok models; Hunt.io found no evidence that Anthropic's models took part. ARTEX ran on DeepSeek. cve-ops was set to strike without approval. Hunt.io files the Artifactory sweep under the Hermes server but does not show which of its steps an agent decided. SecurityWeek writes more directly that the agents tested those servers. A person supplied targets and scope. Hunt.io's introduction says that person overrode a refusing model "at least once"; the body says "on several occasions", for example over a UK university host on 3 August. Later instruction files told the agents that "refusal = pipeline fault", yet four of nine persistence results still ended in a refusal. Hunt.io's conclusion is "operator-driven automation rather than a fully autonomous system".

**AI systems as targets.** One server held eleven probe scripts aimed at a major US defence contractor's internal AI assistant and a recording of its sign-in screen. Hunt.io found no sign of a login or of access to conversations, and no proof that all the scripts ran or that an agent directed them. A sweep of about 3,500 hosts for AI platforms found two real Open WebUI installations, both at one US national laboratory; Hunt.io describes this as reconnaissance, not compromise.

**Date, sources and open points.** The record is dated 30 July because the Artifactory output carries that date and is the clearest compromise in the report, although that sweep was not aimed at the defence sector. The first dated run against a supplier to defence programmes is 4 August; the ARTEX list has no start date. Everything rests on Hunt.io's reading of the files. The Record, SecurityWeek, Security Affairs and iThome add no findings of their own, and iThome notes that ARTEX's findings were not checked against the organisations concerned. No affected organisation, JFrog or CISA is quoted. What was taken from the Artifactory servers is not known. SOCRadar reported two days later on ARTEX agents run by a Chinese-language operator against US defence suppliers and think tanks from 18 to 26 November, close to the dates of the ARTEX files here. SOCRadar's public page gives no server address to compare (its full report was not read), and neither account mentions the other, so whether this is the same operator is open.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | Hunt.io: AI Agents Targeted 130+ US and European Aerospace & Defense Suppliers (2026-12-21) | <https://hunt.io/blog/ai-agents-targeting-aerospace-defense-suppliers> |
| 2 | The Record: AI agents used in hacking campaign targeting US, European defense industries (2026-12-22) | <https://therecord.media/ai-agents-in-hacking-campaign-targeting-defense-companies> |
| 3 | SecurityWeek: AI-Assisted Campaign Targets Aerospace and Defense Firms in US, Europe (2026-12-23) | <https://www.securityweek.com/ai-assisted-campaign-targets-aerospace-and-defense-firms-in-us-europe/> |
| 4 | Security Affairs: AI Agents Target Over 130 Defense and Aerospace Organizations in Hacking Campaign (2026-12-22) | <https://securityaffairs.com/206169/hacking/ai-agents-target-over-130-defense-and-aerospace-organizations-in-hacking-campaign.html> |
| 5 | iThome (Taiwan, in Chinese): report on the Hunt.io findings (2026-12-24) | <https://www.ithome.com.tw/news/181637> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-07-30` → `2026-11-26` (raw: 2026-07-30→2026-11-26 (30 and 31 July: dated output of the Artifactory sweep, the earliest dated activity and the clearest compromise in Hunt.io's report; 4 August: pipeline run against a supplier to defence programmes; 19 October to 20 November: exploitation ledger; 26 November: last operator memo; servers found mid-October to late November; report published 2026-12-21), precision `day`) |
| Kind | Real incident `incident` |
| Type | [`WEAPON`](../../taxonomy/types.md#weapon) |
| Severity | **High** `high` |
| Confidence | **B** — one research firm's detailed analysis of the attacker's own files; The Record, SecurityWeek, Security Affairs and iThome report it without findings of their own, and no victim has confirmed anything |
| Real harm | Yes — Hunt.io reports confirmed compromise: raw output shows commands run on dozens of Artifactory servers, one of them a European aerospace manufacturer's. The total of 138 is from the operator's report; what was taken is not known |
| AI involvement | Confirmed `confirmed` — session logs, agent configuration and instruction files recovered by Hunt.io show Hermes and ARTEX agents on DeepSeek and Grok models; how much of the Artifactory sweep an agent decided is not shown |
| Region | [United States](../../regions/us.md) · [Europe](../../regions/eu.md) |
| Archive ID | `2026-07-30-hunt-io-ai-agents-aerospace-defense-suppliers` |

<sub>**Why this classification:** A human operator used agents as attack tools (`WEAPON`) and real servers were entered, hence `incident` and `real_harm: true`. No `CRED`: the leaked credentials in the files came from commercial breach services, and theft from victims is not shown. No `EXFIL`: no data leaving a victim is documented. `high`, not `critical`: the servers entered are many, but the total is the operator's, no victim is named, no loss is described, and most of the defence-sector activity is targeting or testing. Region `US` and `EU` follows the target list; the location of most Artifactory servers is not given. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Offensive AI capability evolution](../../topics/offensive-ai.md)

**Related records:**

- `2026-07-30` [Hermes Agent attacks Thailand's Ministry of Finance unattended](2026-07-30-hermes-agent-thailand-finance-ministry.md)<br>  <sub>Hunt.io's earlier case of the same open-source agent, also reconstructed from an exposed attacker directory; no shared operator is claimed</sub>
- `2026-10-29` [CrowdStrike: China-nexus VAPOR PANDA used ARTEX agents against 200+ organisations in 11 days, with confirmed post-exploitation at nine; by December the campaign had targeted about 290 organisations in almost 60 countries and territories](../2026-10/2026-10-29-vapor-panda-artex-global-espionage-campaign.md)<br>  <sub>ARTEX on DeepSeek against a long target list that included defence organisations, there with post-exploitation confirmed by the vendor</sub>
- `2026-11-15` [SOCRadar: ARTEX agents attacked or probed 51 US government organisations, few of them confirmed breached, ran code at three defence suppliers and registered on a Pentagon software platform as an Air Force colonel](../2026-11/2026-11-15-socradar-artex-us-government-defense-suppliers.md)<br>  <sub>A report two days later on ARTEX agents against US defence suppliers in the same weeks of November; no source links the two</sub>
- `2026-07-30` [Unit 42: autonomous campaigns run by Chinese-speaking operators](2026-07-30-unit42-chinese-speaking-autonomous-campaigns.md)<br>  <sub>Hermes with DeepSeek against hundreds of targets, with a similar gap between attempts and successes</sub>

---

[← 2026-07 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-07/2026-07-30-hunt-io-ai-agents-aerospace-defense-suppliers.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
