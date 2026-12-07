---
id: 2026-11-24-american-bar-association-ai-powered-website-outage
lang: zh
source: incidents/2026-11/2026-11-24-american-bar-association-ai-powered-website-outage.md
title: "美国律师协会网站下线逾一周，该会称遭遇“大量 AI 驱动的恶意活动”"
summary: |
  **美国全国性律师组织美国律师协会（ABA）于 2026 年 11 月 24 日将其网站下线，并于 12 月 2 日发布问答页称，“ABA 网站目前无法访问，因为我们正遭遇大量 AI 驱动的恶意活动”，还说这种情况“并非 ABA 独有”。** 网站上最初的通知没有说明原因。ABA 表示，在修复和测试完成之前，无法给出恢复网站的确切时间；由于无法在线续费会员，在网站恢复前不会暂停任何会员资格，想入会者被引导联系其服务中心，活动报名则继续通过第三方平台 Cvent 进行。The Record 报道称，截至 12 月 4 日网站仍未恢复，已下线十天，ABA 约有 15 万名付费会员。一名匿名消息人士对 BleepingComputer 称 ABA 遭到入侵并收到勒索要求；BleepingComputer 无法证实，ABA 没有回答有关入侵或勒索的问题，一名发言人也拒绝向 The Record 透露是否有敏感信息泄露或是否收到赎金要求。ABA 没有描述这些活动，也没有说明 AI 如何参与，因此 AI 参与记为 `unverified`。
---

# 美国律师协会网站下线逾一周，该会称遭遇“大量 AI 驱动的恶意活动”

<sub>American Bar Association website offline for more than a week amid what it calls "a high volume of AI-powered malicious activity"</sub>

![severity: medium](https://img.shields.io/badge/severity-medium-C4615F?style=flat-square) ![confidence: B](https://img.shields.io/badge/confidence-B-2359A8?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square)

> [!WARNING]
> **AI 参与未经证实，网站下线背后发生了什么也不清楚。** ABA 唯一的解释只有一句话——“大量 AI 驱动的恶意活动”，没有描述这些活动、AI 如何被使用，也没有任何证据。ABA 遭入侵并收到勒索要求的说法只来自 BleepingComputer 引用的一名匿名消息人士，BleepingComputer 无法证实；ABA 拒绝回答。因此记为 `ai_involvement: unverified`、可信度 `B`。同一时期得克萨斯州律师协会的另一起网站下线没有 AI 相关说法，不属于本条。

## 概要

**美国全国性律师组织美国律师协会（ABA）于 2026 年 11 月 24 日将其网站下线，并于 12 月 2 日发布问答页称，“ABA 网站目前无法访问，因为我们正遭遇大量 AI 驱动的恶意活动”，还说这种情况“并非 ABA 独有”。** 网站上最初的通知没有说明原因。ABA 表示，在修复和测试完成之前，无法给出恢复网站的确切时间；由于无法在线续费会员，在网站恢复前不会暂停任何会员资格，想入会者被引导联系其服务中心，活动报名则继续通过第三方平台 Cvent 进行。The Record 报道称，截至 12 月 4 日网站仍未恢复，已下线十天，ABA 约有 15 万名付费会员。一名匿名消息人士对 BleepingComputer 称 ABA 遭到入侵并收到勒索要求；BleepingComputer 无法证实，ABA 没有回答有关入侵或勒索的问题，一名发言人也拒绝向 The Record 透露是否有敏感信息泄露或是否收到赎金要求。ABA 没有描述这些活动，也没有说明 AI 如何参与，因此 AI 参与记为 `unverified`。

## 攻击链

```mermaid
flowchart LR
    A["ABA 所称的“大量<br/>AI 驱动的恶意活动”"]:::entry
    B["ABA 于 11 月 24 日将 americanbar.org 下线；<br/>最初的通知未说明原因"]:::step
    C["12 月 2 日问答页点名 AI 驱动的活动；<br/>修复和测试中，无恢复日期"]:::step
    D["12 月 4 日网站仍未恢复；在线续费<br/>停止；入侵和勒索说法<br/>未经证实"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**ABA 说了什么。** 其页面《关于美国律师协会网站中断的最新情况》发布日期为 2026 年 12 月 2 日，写道：“ABA 网站目前无法访问，因为我们正遭遇大量 AI 驱动的恶意活动。这种情况并非 ABA 独有。过去几天和几周里，世界各地的网站都遇到了类似的网络问题。”它还说：“在修复工作和测试完成之前，我们无法给出重新上线网站的确切时间。”由于中断“影响了我们通过网站处理续费的能力，在网站恢复上线前不会暂停任何会员资格”；想入会或有账户问题的人被引导联系 ABA 服务中心，会议和活动报名（包括 ABA 2027 年年中会议）仍可通过 Cvent 进行。BleepingComputer 引用 ABA 的一份声明称，网站“由协会于 2026 年 11 月 24 日主动下线”，并“在协会开展修复和测试期间保持下线”。

**更早的通知。** Wayback Machine 11 月 24 日的快照显示，ABA 主页被重定向到一个维护页面，上面写着“我们的网站目前因维护而无法访问”；12 月 2 日的一份快照仍只显示网站“暂时无法访问”。BleepingComputer 报道，它看到的第一份中断通知是一条通用错误信息。AI 的解释首次出现在 12 月 2 日的问答页中。

**未经证实的入侵说法。** BleepingComputer 报道，一名匿名消息人士告诉它，ABA 据称遭遇了安全入侵并收到勒索要求，IT 团队正在利用当局提供的信息日夜工作；BleepingComputer 表示无法证实这一点，ABA 也没有回答有关入侵或勒索要求的具体问题。The Record 报道，一名发言人拒绝透露是否有敏感信息泄露或是否收到赎金要求。目前没有任何数据外泄得到确认。

**尚不清楚的。** ABA 没有说明这些活动是什么（自动化流量洪泛、入侵还是别的），如何判断 AI 参与其中，也没有说明幕后是谁。The Record 把这次中断与英国就业与养老金部和加拿大政府被归因于 AI 的中断放在一起报道，并提到得克萨斯州律师协会因“可疑活动”另行下线网站，那一起没有报道与 AI 有关。

**如何定级。** `incident`：ABA 自己确认其网站长时间中断，并将其归因于恶意活动。`WEAPON`：ABA 称这些活动由 AI 驱动。`real_harm: true`：协会网站（包括约 15 万名付费会员的在线续费）已无法使用一周多。评 `medium`：一家机构的服务中断，没有确认的数据外泄。`confidence: B`：ABA 自己的声明确认了中断和 AI 说法，但没有给出活动细节，入侵和勒索说法只有单一来源且未经证实。`ai_involvement: unverified`，见上方警告。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | ABA：关于美国律师协会网站中断的最新情况（2026-12-02；现网站有机器人验证，经 Wayback Machine 2026-12-03 快照读取） | <https://web.archive.org/web/20261203005701/https://www.americanbar.org/tools/maintenance/> |
| 2 | ABA：2026-11-24 主页重定向到的维护通知（Wayback Machine 快照） | <https://web.archive.org/web/20261124160859/https://www.americanbar.org/tools/maintenance/> |
| 3 | BleepingComputer（2026-12-03，未经证实的匿名入侵与勒索说法） | <https://www.bleepingcomputer.com/news/security/american-bar-association-battles-ai-powered-cyberattack/> |
| 4 | The Record（2026-12-04） | <https://therecord.media/american-bar-extended-website-outage-ai-attacks> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-11-24`（原始：网站于 2026-11-24 下线；点名 AI 驱动活动的问答页 2026-12-02 发布；2026-12-04 仍未恢复，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) |
| 评级 | **中** `medium` |
| 可信度 | **B**——ABA 自己的问答页确认了中断及其 AI 说法；BleepingComputer 和 The Record 据 ABA 声明报道；活动性质未披露 |
| 真实伤害 | 有——americanbar.org 自 11 月 24 日起下线，在线会员续费停止 |
| AI 参与 | 未经证实 `unverified`——ABA 问答页中的一句话，没有描述活动或给出证据 |
| 地区 | [美国](../../../../regions/us.md) |
| 档案 ID | `2026-11-24-american-bar-association-ai-powered-website-outage` |

<sub>**分类理由：** 一起经当事方确认的长时间中断，当事方将其归因于 AI 驱动的恶意活动（`WEAPON`），故为 `incident`、`real_harm: true`。评 `medium` 而非 `high`：一家机构的网站和会员服务，没有确认的数据外泄。`confidence: B` 与 `ai_involvement: unverified`，因为 AI 说法未加解释，入侵和勒索说法只是一份未经证实的匿名报道。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-11-26` [英国就业与养老金部遭网络攻击后下线服务，首相称攻击由 AI 工具促成](2026-11-26-uk-dwp-cyberattack-ai-enabled.md)<br>  <sub>The Record 与本条一并提及的、被归因于 AI 的服务中断</sub>
- `2026-11-25` [加拿大称疑似使用 AI 工具的攻击者攻破其 NEXCOL 出口许可系统，约 12.5 万份文件受影响](2026-11-25-canada-nexcol-export-permit-breach.md)<br>  <sub>同一时期加拿大政府一起被归因于 AI 工具的入侵</sub>
- `2026-10-22` [DoorDash 称入侵者借助“自动化 AI 工具”获取用户联系信息及部分骑手配送记录](../2026-10/2026-10-22-doordash-automated-ai-tools-user-data-breach.md)<br>  <sub>同一周披露、把攻击归因于 AI 工具的另一家美国机构</sub>

---

[← English original](../../../2026-11/2026-11-24-american-bar-association-ai-powered-website-outage.md) · [2026-11 index](../../../2026-11/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
