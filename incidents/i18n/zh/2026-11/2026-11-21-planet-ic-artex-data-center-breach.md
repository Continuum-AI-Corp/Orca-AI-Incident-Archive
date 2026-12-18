---
id: 2026-11-21-planet-ic-artex-data-center-breach
lang: zh
source: incidents/2026-11/2026-11-21-planet-ic-artex-data-center-breach.md
title: "德国 IT 服务商 Planet IC 称攻击者在 11 月入侵其什未林数据中心时使用了 ARTEX AI 框架，梅克伦堡-前波美拉尼亚州多个市镇网站因此停摆数周"
summary: |
  **2026 年 11 月 21 日晚，攻击者未经授权访问了 Planet IC 数据中心的服务器。Planet IC 是位于什未林的 IT 服务商，客户包括德国梅克伦堡-前波美拉尼亚州的市镇、协会和企业；12 月 10 日，该公司称取证调查已查明攻击中使用的工具是“KI-Framework ARTEX”（AI 框架 ARTEX）。** Planet IC 预防性地关停了多台 Web 服务器和多项服务。12 月 1 日，Tagesschau（NDR）报道称，什未林、格赖夫斯瓦尔德和瓦伦三市以及克里维茨、楚索、罗斯托克海德三个行政共同体（Amt）的网站仍无法访问，能源供应商 WEMAG 的客户门户和一家住房公司的网站也是如此；到 12 月 16 日，什未林市网站仍在应急模式下运行。Planet IC 表示，取证分析发现个别客户的系统遭到未授权访问，攻击者的重点是探查其网络与系统基础设施、收集用于访问其他系统的信息，目前仍没有个人数据外泄的具体证据。NDR 此前报道 WEMAG 的客户数据已外泄；WEMAG 在 12 月 1 日表示尚无法确定客户数据是否受影响。罗斯托克检察院已立案调查，州数据保护专员要求客户轮换凭据，Planet IC 未公布任何指标。
---

# 德国 IT 服务商 Planet IC 称攻击者在 11 月入侵其什未林数据中心时使用了 ARTEX AI 框架，梅克伦堡-前波美拉尼亚州多个市镇网站因此停摆数周

<sub>German IT provider Planet IC says attackers used the ARTEX AI framework in the November breach of its Schwerin data centre, which kept municipal websites in Mecklenburg-Western Pomerania offline for weeks</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square)

## 概要

**2026 年 11 月 21 日晚，攻击者未经授权访问了 Planet IC 数据中心的服务器。Planet IC 是位于什未林的 IT 服务商，客户包括德国梅克伦堡-前波美拉尼亚州的市镇、协会和企业；12 月 10 日，该公司称取证调查已查明攻击中使用的工具是“KI-Framework ARTEX”（AI 框架 ARTEX）。** Planet IC 预防性地关停了多台 Web 服务器和多项服务。12 月 1 日，Tagesschau（NDR）报道称，什未林、格赖夫斯瓦尔德和瓦伦三市以及克里维茨、楚索、罗斯托克海德三个行政共同体（Amt）的网站仍无法访问，能源供应商 WEMAG 的客户门户和一家住房公司的网站也是如此；到 12 月 16 日，什未林市网站仍在应急模式下运行。Planet IC 表示，取证分析发现个别客户的系统遭到未授权访问，攻击者的重点是探查其网络与系统基础设施、收集用于访问其他系统的信息，目前仍没有个人数据外泄的具体证据。NDR 此前报道 WEMAG 的客户数据已外泄；WEMAG 在 12 月 1 日表示尚无法确定客户数据是否受影响。罗斯托克检察院已立案调查，州数据保护专员要求客户轮换凭据，Planet IC 未公布任何指标。

## 攻击链

```mermaid
flowchart LR
    A["11 月 21 日晚：使用 ARTEX AI 框架的<br/>攻击者未经授权访问<br/>Planet IC 数据中心服务器"]:::entry
    B["探查网络与系统基础设施；收集<br/>访问其他系统所需的信息；<br/>个别客户的系统遭访问"]:::step
    C["Planet IC 关停 Web 服务器和服务，<br/>搭建新的系统环境<br/>以便受控重启"]:::step
    D["三个城市、三个 Amt 的网站、WEMAG<br/>门户及其他客户停摆数周；<br/>检察院立案调查"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**这家公司。** Planet IC GmbH 是梅克伦堡-前波美拉尼亚州首府什未林的一家 IT 服务商、系统集成商和数据中心运营商。据德新社（dpa）报道，其客户包括市镇、协会和企业；当局点名能源供应商 WEMAG 是其客户之一。

**Planet IC 自己的时间线。** 该公司的状态页记录了每一步。11 月 21 日 23:45：“因怀疑遭到入侵”，部分网站被封锁访问。11 月 24 日：“11 月 21 日（周六）晚，我们数据中心的服务器遭到未授权访问”；已请外部取证专家和州刑事警察局（LKA）介入，并已通知州数据保护专员和联邦信息安全办公室（BSI）。12 月 2 日：取证分析“表明个别客户的系统遭到未授权访问”，同时正在准备新的系统环境。12 月 6 日：攻击“尤其旨在获取用于访问其他系统的信息。攻击中也使用了人工智能。”12 月 10 日：“在取证调查过程中，攻击我们数据中心时所用的 AI 框架 ARTEX 现已被识别出来。”同一份公告称，攻击者的活动主要集中在探查 Planet IC 的网络与系统基础设施，并非每个被下线的系统本身都遭到访问；部分限制是预防性关停造成的。

**受影响的对象。** Security-Insider（11 月 27 日）列出的网站无法访问的客户包括什未林、瓦伦和格赖夫斯瓦尔德三市，罗斯托克海德和楚索两个 Amt，Wobau Wismar、DKB Grund 和 Ehrenamtsstiftung MV；报道还说 WEMAG 已将受入侵的系统下线，导致无法在线签订电价套餐；北莱茵-威斯特法伦州的开发银行 NRW.Bank 也预防性地关闭了网站。12 月 1 日，Tagesschau（NDR）报道，什未林、格赖夫斯瓦尔德和瓦伦三市以及克里维茨、楚索、罗斯托克海德三个 Amt 的网站仍处于离线状态，WEMAG 的客户门户和什未林住房公司 Wobau 的网站也是如此。什未林和格赖夫斯瓦尔德搭建了替代网站供市民在线预约，什未林市政府预计停摆将持续较长时间，因为其 IT 系统必须重建。12 月 16 日，什未林市网站仍处于应急模式；该市表示将以新设计、新服务商重新上线，这本是既定计划，因这次攻击而提前。

**数据是否外泄。** 各方说法不一，本条并列记录。Security-Insider 援引 NDR 于 11 月 27 日报道称 WEMAG 的客户数据已外泄。WEMAG 在 12 月 1 日对 Tagesschau 表示，客户数据是否受影响、涉及多少仍不清楚，将单独通知受影响的客户。Planet IC 自 11 月 27 日以来的每份公告都称没有个人数据外泄的迹象，并在 12 月 10 日表示，调查机关和其聘请的取证人员都没有这方面的具体证据。据 12 月 1 日的报道，检察院当时表示尚未发现数据确实被窃取。

**当局。** 罗斯托克网络犯罪重点检察院以“窥探数据”（Ausspähen von Daten）立案调查。据德新社（12 月 7 日）报道，检察官在此前的周五（12 月 4 日）表示，尚无关于作案者或其国籍的可查证线索；州数据保护机构则在此前的周四到 Planet IC 什未林总部进行了检查。12 月 2 日，州数据保护专员（LfDI MV）要求 Planet IC 的客户评估自身受影响情况，并列出八项立即措施，包括向监管机关报告，轮换密码、令牌、API 密钥、证书和共享密钥，检查多因素认证和网络分段，以及保全并分析日志。12 月 16 日，该专员表示这次攻击代表了当前形势，今年的数据泄露通报可能创下新高，部分原因是攻击者越来越多地使用 AI。

**AI 归因。** ARTEX 的归因出自 Planet IC 本身，是其取证调查的结论；iThome 在 12 月 17 日按此报道。Tagesschau 12 月 16 日的报道将该公司的说法转述为攻击中使用了 AI，“一个已在多起攻击中使用过的程序”。Planet IC 没有公布任何指标、手法或初始访问途径。

**尚不清楚的。** 攻击者如何进入；凭什么证据识别出 ARTEX；是否有数据（个人数据或其他数据）从 Planet IC 或其客户处外泄；总共有多少客户受影响；以及攻击者是谁。

**如何评级。** `incident`：服务商确认的入侵，个别客户的系统遭未授权访问，市镇和公用事业网站停摆数周。`WEAPON`：服务商将攻击归于 ARTEX 攻击性 AI 框架。`high`：一家承载公共部门托管的地区服务商出现真实的多客户损害，市镇服务靠替代网站撑了数周，但没有确认的数据窃取，许多停摆属于预防性措施，因此低于 `critical`。`confidence: A`：受害公司自己的公告，加上州数据保护专员的公告和德国、台湾媒体的独立报道。`ai_involvement: confirmed` 依据的是受害方点名该框架的取证结论，与本档案记录的其他 ARTEX 案例一致。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | Planet IC：Status Rechenzentrum & Backbone，2026-11-21 至 2026-12-10 的事件公告（德文） | <https://planet-ic.de/status> |
| 2 | LfDI MV（梅克伦堡-前波美拉尼亚州数据保护专员）：Sicherheitsvorfall bei IT-Dienstleister Planet IC（2026-12-02，德文） | <https://www.datenschutz-mv.de/datenschutz/publikationen/Planet-IC> |
| 3 | Tagesschau / NDR：Nach Cyberangriff weiter viele Internetseiten in MV offline（2026-12-01，德文） | <https://www.tagesschau.de/inland/regional/mecklenburgvorpommern/nach-cyberangriff-weiter-viele-internetseiten-in-mv-offline,cyberangriff-172.html> |
| 4 | Tagesschau / NDR：Cyberangriff: Schwerins Internetseite weiter im Notmodus（2026-12-16，德文） | <https://www.tagesschau.de/inland/regional/mecklenburgvorpommern/cyberangriff-schwerins-internetseite-weiter-im-notmodus,mvregioschwerin-6952.html> |
| 5 | Security-Insider：Cyberangriff auf Planet IC: Viele Kunden-Websites offline（2026-11-27，德文） | <https://www.security-insider.de/cyberangriff-planet-ic-kunden-websites-offline-wemag-datenabfluss-a-a12ee7057dc60704e62f5d5203418ffd/> |
| 6 | it-daily.net（dpa）：Planet IC: Bei Hacker-Attacke war auch KI im Einsatz（2026-12-07，德文） | <https://www.it-daily.net/shortnews/planet-ic-hacker-attacke-ki-einsatz> |
| 7 | iThome（2026-12-17，中文） | <https://www.ithome.com.tw/news/181416> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-11-21`（原始：据 Planet IC，11 月 21 日（周六）晚数据中心服务器遭未授权访问；2026-11-21 23:45 首次发布状态公告；2026-11-24 确认入侵；2026-11-26 公开；2026-12-06 披露使用 AI；2026-12-10 点名 ARTEX，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) |
| 评级 | **高** `high` |
| 可信度 | **A**——Planet IC 自己的状态公告和州数据保护专员的公告；Tagesschau/NDR、Security-Insider、dpa 和 iThome 独立报道 |
| 真实伤害 | 有——个别客户的系统遭未授权访问；三个城市、三个 Amt 的网站、一家公用事业门户及其他客户停摆数周；数据是否外泄，NDR 的报道与公司说法不一 |
| AI 参与 | 已确认 `confirmed`——公司的取证调查识别出 ARTEX AI 框架；未公布指标 |
| 地区 | [欧洲](../../../../regions/eu.md) |
| 档案 ID | `2026-11-21-planet-ic-artex-data-center-breach` |

<sub>**分类理由：** 一起经受害服务商确认的入侵，服务商将其归于 ARTEX AI 框架（`WEAPON`），个别客户遭未授权访问，市镇和公用事业服务停摆数周，故为 `incident`、`real_harm: true`。评 `high`：一家地区公共部门托管商出现多客户损害，但没有确认的数据窃取，许多停摆属预防性措施。`confidence: A`：公司自己的公告加上官方监管机构的公告。ARTEX 归因出自公司本身，按此记录。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-11-07` [德国主机商 Mittwald 因自家 MCP 服务器的 shell 注入漏洞被入侵，56 个客户项目被攻陷](2026-11-07-mittwald-mcp-server-breach.md)<br>  <sub>同月另一家被入侵、客户项目受影响的德国托管服务商</sub>
- `2026-11-24` [瑞士 NCSC 确认首批成功的 AI agent 网络攻击，包括针对关键基础设施运营方的攻击](2026-11-24-swiss-ncsc-first-ai-agent-attacks.md)<br>  <sub>同一时期报告 AI agent 入侵的欧洲官方机构</sub>
- `2026-12-03` [Triple Whale 称使用 ARTEX 框架的 AI agent 攻入其系统](../2026-12/2026-12-03-triple-whale-artex-ai-agents-breach.md)<br>  <sub>另一家点名 ARTEX 但未公布指标的受害方</sub>

---

[← English original](../../../2026-11/2026-11-21-planet-ic-artex-data-center-breach.md) · [2026-11 index](../../../2026-11/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
