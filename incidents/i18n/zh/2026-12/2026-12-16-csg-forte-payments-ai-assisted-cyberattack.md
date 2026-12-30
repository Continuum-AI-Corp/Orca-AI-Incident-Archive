---
id: 2026-12-16-csg-forte-payments-ai-assisted-cyberattack
lang: zh
source: incidents/2026-12/2026-12-16-csg-forte-payments-ai-assisted-cyberattack.md
title: "CSG 因其认为是“AI 辅助网络攻击”的事件下线计费系统与 CSG Forte 支付系统，美国多个县、公用事业公司和租金平台的支付与账单服务中断"
summary: |
  **2026 年 12 月 18 日，美国计费与支付公司 CSG 表示，它遭到了“我们认为是一次复杂的、AI 辅助的网络攻击”，并“鉴于攻击的性质和速度”立即将系统下线。** 其支付平台 CSG Forte 已在太平洋时间 12 月 16 日深夜报告异常，并于次日确认为安全事件。12 月 19 日，Forte 状态页的 30 个组件中有 26 个处于降级状态，包括银行卡授权、ACH 处理、在线账单支付和结算；到 12 月 22 日深夜，页面上仍是这个数字，到 12 月 27 日降为 7 个。北卡罗来纳州 Buncombe 县的多个部门只能收现金或支票，Mecklenburg 县和纽约州 Southold 镇的部分支付服务中断，租金平台 Rentvine 和 Buildium 报告支付中断，DC Water 无法打印和寄送账单。CSG 于 12 月 19 日称正与 FBI 及其他联邦机构合作，并称服务从 12 月 20 日下午起分阶段恢复；12 月 27 日它仍在让客户陆续恢复上线，并称并非所有客户都受影响。它没有说明攻击者如何进入、是谁、是否有数据被取走，也没有解释“AI 辅助”这一说法，因此 AI 参与记为 `unverified`。
---

# CSG 因其认为是“AI 辅助网络攻击”的事件下线计费系统与 CSG Forte 支付系统，美国多个县、公用事业公司和租金平台的支付与账单服务中断

<sub>CSG takes its billing and CSG Forte payment systems offline after what it believes was an "AI-assisted cyberattack"; US counties, utilities and rent platforms lose payment and billing services</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: B](https://img.shields.io/badge/confidence-B-2359A8?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square)

> [!WARNING]
> **AI 参与未经证实。** 依据只有 CSG 在 12 月 18 日的一句话：“CSG 近期遭到了我们认为是一次复杂的、AI 辅助的网络攻击。”CSG 没有说明 AI 做了什么、这一判断依据什么、攻击者如何进入以及是谁，也没有公布任何工具或技术指标。CSG 此后已在更新页面上替换了这份声明，也没有找到它的存档副本，因此本条转引自 Village News 和 ForeThreat；CSG 后来的更新只说“这次网络攻击”。因此记为 `ai_involvement: unverified`。本条记录的 `real_harm` 指支付和账单服务中断，而不是数据丢失：CSG 尚未就数据是否受影响得出结论。

## 概要

**2026 年 12 月 18 日，美国计费与支付公司 CSG 表示，它遭到了“我们认为是一次复杂的、AI 辅助的网络攻击”，并“鉴于攻击的性质和速度”立即将系统下线。** 其支付平台 CSG Forte 已在太平洋时间 12 月 16 日深夜报告异常，并于次日确认为安全事件。12 月 19 日，Forte 状态页的 30 个组件中有 26 个处于降级状态，包括银行卡授权、ACH 处理、在线账单支付和结算；到 12 月 22 日深夜，页面上仍是这个数字，到 12 月 27 日降为 7 个。北卡罗来纳州 Buncombe 县的多个部门只能收现金或支票，Mecklenburg 县和纽约州 Southold 镇的部分支付服务中断，租金平台 Rentvine 和 Buildium 报告支付中断，DC Water 无法打印和寄送账单。CSG 于 12 月 19 日称正与 FBI 及其他联邦机构合作，并称服务从 12 月 20 日下午起分阶段恢复；12 月 27 日它仍在让客户陆续恢复上线，并称并非所有客户都受影响。它没有说明攻击者如何进入、是谁、是否有数据被取走，也没有解释“AI 辅助”这一说法，因此 AI 参与记为 `unverified`。

## 攻击链

```mermaid
flowchart LR
    A["太平洋时间 12 月 16 日深夜：CSG Forte<br/>报告异常；入口和攻击者未披露"]:::entry
    B["12 月 17–18 日：确认安全事件；<br/>CSG 将系统下线，称之为<br/>“AI 辅助网络攻击”（未经证实）"]:::step
    C["Forte 30 个组件中 26 个降级：<br/>银行卡、ACH、在线缴费、结算；<br/>12 月 19 日起 FBI 介入"]:::step
    D["县、镇、公用事业公司和租金平台<br/>的支付或账单中断；<br/>12 月 20 日起分阶段恢复"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**时间线。** CSG 旗下支付平台 CSG Forte 在太平洋时间 12 月 16 日 22:25（东部时间 12 月 17 日 01:25）发布第一条通告，称获悉“一个可能影响部分服务可用性或性能的问题”。12 月 17 日下午，它表示正在“积极应对一起安全事件”，已聘请外部网络安全公司，并只会在完成安全检查后分阶段恢复服务。东部时间 12 月 18 日 18:00，母公司在自己的更新页面上发布了“AI 辅助”声明。东部时间 12 月 19 日 18:30，它补充说“正与 FBI 及其他联邦机构合作应对这次网络攻击”。12 月 20 日，它称服务已从当天下午起分阶段恢复。东部时间 12 月 22 日 17:15 的更新称恢复仍在继续，时间因客户和平台而异，并称“这起事件并未影响所有 CSG 客户”。东部时间 12 月 27 日 18:45 的更新重申了这几点，预计未来一周会有更多客户恢复上线，文中既没有提到 AI，也没有提到数据。东部时间 12 月 29 日 17:45 的更新称“additional customers being brought back online each day”（每天都有更多客户恢复上线），同样没有提到 AI 或数据；12 月 30 日，Forte 的 30 个组件中仍是那 7 个处于降级状态。

**“AI 辅助”声明。** 据 ForeThreat 引述，12 月 18 日的原文为：“CSG 近期遭到了我们认为是一次复杂的、AI 辅助的网络攻击。鉴于攻击的性质和速度，我们作出了艰难的决定，立即将系统下线，以保护我们的客户以及他们的客户的利益。”关于数据，声明称：“我们仍在评估事件的性质、范围和潜在影响，目前无法就数据可能受到的影响得出结论。”加州地方报纸 Village News 在 12 月 19 日的更新中引用了同一关键短语和同一发布时间。DysruptionHub 于 12 月 19 日收录了 CSG 的声明页面，它记载 CSG 将事件描述为“其认为的 AI 辅助网络攻击”，且没有解释如何判断 AI 参与。Cord Cutters News 的说法更强，称之为“一次 AI 驱动的网络攻击”；CSG 自己的措辞只是一种判断，用的是“辅助”。CSG 的页面只保留最新一条更新；所查的 12 月 20 日和 21 日存档副本中已没有这份声明。

**哪些服务停了。** 12 月 19 日，Forte 状态页 30 个组件中有 26 个显示性能降级，包括在线账单支付、刷卡终端、银行卡授权、ACH 处理与拨款、银行卡结算、Forte Checkout、电话支付系统以及 REST 和 SOAP 服务。只有支持服务、支持电话和邮件系统以及 E2EE Service 正常。尽管 CSG 称服务自 12 月 20 日起陆续恢复，12 月 22 日深夜页面上仍是 30 个中的 26 个。12 月 21 日，Forte 告知客户，在他们完成恢复三个接口访问权限的步骤之前，所有提交的交易都会被拒绝。Forte 称自己服务约 17.5 万家商户，每年处理超过 1,950 亿美元；两家公司都没有说明有多少客户或交易受影响。

**哪些服务恢复了。** Forte 12 月 24 日的更新按日列出恢复情况：12 月 21 日为 REST、AGI 和 DEX 门户；12 月 22 日为账单支付、Forte Checkout、Forte.js 和批量文件；12 月 23 日为 Secure Web Pay 页面和电话支付系统。12 月 27 日，30 个组件中有 23 个正常、7 个仍处于降级状态：SOAP 网络服务、应用 API、信用卡终端、虚拟终端、在线申请、直接追收（Direct Recovery）和自定义活动文件。该事件仍未关闭，状态为“已定位”（Identified）。

**谁受了影响。** *地方政府：* 北卡罗来纳州 Buncombe 县称，包括许可证、图书馆、卫生部门和垃圾填埋场在内的多个部门只能当面收取现金和支票；Mecklenburg 县的回收中心和 Foxhole 垃圾填埋场无法刷卡；纽约州 Southold 镇暂停了在线缴纳房产税。Newsweek 于 12 月 24 日援引 News 12 报道，长岛的 Huntington、North Hempstead 和 Riverhead 也无法在线缴纳房产税，而北卡罗来纳州 Henderson 县已在前一天恢复在线缴税。*公用事业：* DC Water 无法打印和发送账单，并称没有迹象表明其客户数据或支付信息遭到泄露；佛罗里达州 Orange County Utilities 于 12 月 21 日表示，在线、自助机、电话和自动扣款自 12 月 17 日起一直不可用；奥马哈的 Metropolitan Utilities District 称账单延迟是其计费供应商 CSG 遭攻击所致，没有迹象表明客户信息遭泄露，并在 1 月 18 日前暂停因欠费停供。*租金：* Rentvine 在通报故障时点名 Forte 是其支付合作方，12 月 22 日恢复银行卡和 ACH 支付，并称 12 月 17 日至 21 日之间发起的支付均已失败，必须重新提交；Buildium 暂停了在线支付，称恢复取决于“我们的 Forte 服务”，12 月 23 日恢复支付，12 月 24 日通报服务恢复正常，并称没有理由认为客户或住户数据面临风险。*有线电视：* Cord Cutters News 把 Comcast、Spectrum 和 DISH 的账户与账单问题与 CSG 联系起来，但 DysruptionHub 指出，这些运营商自己的通告没有点名 Forte，并认为这一关联尚未成立。

**尚不清楚的事项。** 攻击者如何进入、是谁、是否使用了勒索软件、是否访问了数据，以及 CSG 所说的“AI 辅助”究竟指什么。Village News 援引追踪方 Prompt IT Intel 称，Falcon 勒索软件团伙曾于 11 月 25 日声称将 CSG 列入名单，并补充说没有任何信息证实它与这次中断有关；本条仅将其作为未经证实的说法记录。

**关于来源。** CSG 自己的页面直接证实了网络攻击、FBI 介入和分阶段恢复，但有关 AI 的措辞只剩他人的引述。引文最完整的 ForeThreat 自称其新闻由 AI 辅助完成；其中的关键短语由 Village News 印证。Merchant Fraud Journal 也刊载了这份声明，但说明引自 ForeThreat，因此不计为独立来源。

**如何定级。** `incident`：公司确认遭到网络攻击，并因此将生产系统下线。`WEAPON`，因为公司称攻击有 AI 辅助；这一标签与 AI 说法本身同样不确定。`real_harm: true` 针对公共机构和企业连续多日失去支付与账单服务；没有确认的数据丢失。`high`：一家共用的支付服务商中断，影响波及美国多地，但没有报告 CSG 以外的机构被攻陷。可信度 `B`：攻击本身由 CSG 确认，而 AI 声明只有二手引述。`ai_involvement: unverified`，见上方警告。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | CSG：服务中断事件更新（页面只显示最新一条；所读为 2026-12-22 17:15 EST、2026-12-27 18:45 EST 和 2026-12-29 17:45 EST 版本） | <https://www.csgi.com/csg-service-update> |
| 2 | CSG：2026-12-19 18:30 EST 关于 FBI 介入的更新（Wayback Machine 存档） | <https://web.archive.org/web/20261220074302/https://www.csgi.com/csg-service-update> |
| 3 | CSG Forte 状态页：“Forte Degraded Performance”（自 2026-12-16 22:25 PST 起） | <https://status.forte.net/> |
| 4 | Village News（2026-12-19 更新；引用 12 月 18 日声明） | <https://www.villagenews.com/story/2026/12/17/news/security-incident-at-major-payment-vendor-disrupts-isp-billing-equipment-activations-and-online-portals/83438.html> |
| 5 | ForeThreat（2026-12-19，2026-12-21 更新；12 月 18 日声明引文最完整） | <https://forethreat.com/news/csg-forte-security-outage-dec-2026/> |
| 6 | DysruptionHub：CSG Forte 支付处理安全事件（事件档案） | <https://dysruptionhub.com/incidents/profiles/csg-forte-2026-01/> |
| 7 | Cord Cutters News（2026-12-21） | <https://cordcuttersnews.com/massive-cyberattack-that-hit-comcast-dish-spectrum-is-still-causing-issues-even-as-systems-come-back-online/> |
| 8 | DC Water：全国性账单服务中断更新（2026-12-18） | <https://www.dcwater.com/about-dc-water/media/news/dc-water-update-nationwide-billing-services-disruption> |
| 9 | WLOS：Buncombe 县各部门（2026-12-18，2026-12-22 更新） | <https://wlos.com/news/local/buncombe-county-electronic-payment-outage-security-incident-forte-affected-departments> |
| 10 | Rentvine 状态页（CSG Forte 中断，12 月 17 日至 23 日；2026-12-28 读取） | <https://status.rentvine.com/> |
| 11 | Buildium 状态页（支付中断，12 月 17 日至 24 日；点名 Forte；2026-12-28 读取） | <https://status.buildium.com/> |
| 12 | Newsweek：CSG Forte Cyberattack Leaves Bill Payments Disrupted Over Christmas（2026-12-24） | <https://newsweek.com/csg-forte-cyberattack-christmas-12868184> |
| 13 | WOWT：M.U.D. says cyberattack on vendor causing billing problems（2026-12-22） | <https://wowt.com/2026/12/22/mud-says-billing-problems-caused-by-cyberattack-vendor> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-12-16`（原始：CSG Forte 首条状态通告 2026-12-16 22:25 PST，即 2026-12-17 01:25 EST；入侵本身的开始时间未披露。2026-12-17 确认为安全事件；2026-12-18 18:00 EST 发表“AI 辅助网络攻击”声明；2026-12-19 称 FBI 介入；2026-12-20 下午起服务分阶段恢复；本条读到的最新 CSG 更新为 2026-12-29 17:45 EST，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) |
| 评级 | **高** `high` |
| 可信度 | **B**——CSG 与 CSG Forte 在自己的页面上确认了网络攻击和服务中断；AI 声明已不在 CSG 页面上，转引自 Village News 和 ForeThreat，DysruptionHub 与 Cord Cutters News 也作了报道 |
| 真实伤害 | 有——县、镇、公用事业公司和租金平台连续多日失去银行卡、ACH、在线支付和账单服务；没有确认的数据泄露 |
| AI 参与 | 未经证实 `unverified`——CSG“认为”攻击有 AI 辅助；没有公布解释、工具或证据 |
| 地区 | [美国](../../../../regions/us.md) |
| 档案 ID | `2026-12-16-csg-forte-payments-ai-assisted-cyberattack` |

<sub>**分类理由：** 公司确认遭到网络攻击，并认为其有 AI 辅助（`WEAPON`），因此将计费和支付系统下线，故为 `incident`；`real_harm: true` 针对服务中断，而不是数据丢失。评 `high`：一家共用的支付服务商停摆多日、影响波及美国多地，但没有确认的数据泄露。`ai_involvement: unverified`，因为 AI 标签只是公司的判断，没有公布任何技术内容。分级标准见 [severity.md](../../../../taxonomy/severity.md) 和 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-11-18` [Allstate 向美国 SEC 披露：自 11 月 18 日起其系统中的可疑活动，公司现认为是 AI 驱动的网络攻击；下线应用导致客服、代理人支持和新业务销售中断](../2026-11/2026-11-18-allstate-ai-driven-cyberattacks-8k.md)<br>  <sub>另一家因其认为由 AI 驱动的攻击而下线系统、但没有给出技术细节的美国公司</sub>
- `2026-12-07` [Fortra 称一起“AI 驱动的网络安全事件”迫使其下线 Cobalt Strike、Brand Protection 和邮件安全服务，并吊销全部 Cobalt Strike 许可证密钥](2026-12-07-fortra-cobalt-strike-ai-driven-event.md)<br>  <sub>九天前另一家厂商因“AI 驱动”事件下线面向客户的服务</sub>
- `2026-11-17` [SOCRadar：Strix 以及（据其评估）Cairn agent 攻破三家支付处理商，得到 737,793 个卡号，每个目标的模型成本约 3 美元](../2026-11/2026-11-17-strix-cairn-payment-processor-card-theft.md)<br>  <sub>针对支付处理商、且有据可查使用了 AI agent 的攻击；目前不知与 CSG 有何关联</sub>
- `2026-12-02` [美国至少 17 个州的失业保险系统遭攻击、门户下线；马里兰州就其所称的 AI 驱动网络安全事件宣布进入紧急状态](2026-12-02-us-state-unemployment-systems-ai-driven-attacks.md)<br>  <sub>同在 12 月、被归因于 AI 并同样中断美国公共服务的攻击</sub>

---

[← English original](../../../2026-12/2026-12-16-csg-forte-payments-ai-assisted-cyberattack.md) · [2026-12 index](../../../2026-12/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
