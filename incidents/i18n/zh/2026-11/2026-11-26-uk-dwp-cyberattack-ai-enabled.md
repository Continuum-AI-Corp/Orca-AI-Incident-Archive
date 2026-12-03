---
id: 2026-11-26-uk-dwp-cyberattack-ai-enabled
lang: zh
source: incidents/2026-11/2026-11-26-uk-dwp-cyberattack-ai-enabled.md
title: "英国就业与养老金部遭网络攻击后下线服务，首相称攻击由 AI 工具促成"
summary: |
  **2026 年 11 月 26 日（周四），负责向数百万人发放福利和养老金的英国就业与养老金部（DWP）在其系统中发现可疑活动，并下线了面向公众的在线服务；11 月 30 日，首相 Andy Burnham 表示，从攻击的速度和性质看，这次攻击是由 AI 工具促成的。** DWP 于 11 月 27 日首次发布通告，随后表示已确认事件并非意外，而是一次网络攻击，即有人未经授权试图访问其系统，并称正与国家网络安全中心（NCSC）和政府网络协调中心（GCCC）合作调查。就业与养老金大臣 Pat McFadden 同日在下议院表示，“我们认为这是一次由 AI 工具促成的蓄意恶意攻击”，攻击者如何进入仍在查明，目前没有证据显示个人信息遭泄露。常规福利和养老金照常发放，但申领人无法在线使用 Universal Credit 账户、提交新申请等服务；DWP 调派约 1,400 名员工接听电话，并出于预防向信息专员办公室作了通报。作为分阶段恢复的一部分，Universal Credit 在线平台于 12 月 2 日恢复。政府下令紧急调查，并对各部门网络防御开展跨政府审查。AI 归因没有公布任何工具、攻击者或技术证据，因此 AI 参与记为 `unverified`；本条记录的伤害是服务中断，而非数据泄露。
---

# 英国就业与养老金部遭网络攻击后下线服务，首相称攻击由 AI 工具促成

<sub>UK's Department for Work and Pensions takes services offline after a cyberattack the Prime Minister says was enabled by AI tools</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square)

> [!WARNING]
> **AI 参与未经证实。** 依据只有两条：首相称“攻击的速度和性质表明它是由 AI 工具促成的”，以及就业与养老金大臣在下议院说“我们认为”，两者都是在调查仍在进行时作出的。没有公布任何工具、攻击者、入侵路径或技术指标。因此记为 `ai_involvement: unverified`。本条记录的 `real_harm` 指服务中断，而不是数据丢失：DWP 表示目前没有证据显示客户数据丢失。

## 概要

**2026 年 11 月 26 日（周四），负责向数百万人发放福利和养老金的英国就业与养老金部（DWP）在其系统中发现可疑活动，并下线了面向公众的在线服务；11 月 30 日，首相 Andy Burnham 表示，从攻击的速度和性质看，这次攻击是由 AI 工具促成的。** DWP 于 11 月 27 日首次发布通告，随后表示已确认事件并非意外，而是一次网络攻击，即有人未经授权试图访问其系统，并称正与国家网络安全中心（NCSC）和政府网络协调中心（GCCC）合作调查。就业与养老金大臣 Pat McFadden 同日在下议院表示，“我们认为这是一次由 AI 工具促成的蓄意恶意攻击”，攻击者如何进入仍在查明，目前没有证据显示个人信息遭泄露。常规福利和养老金照常发放，但申领人无法在线使用 Universal Credit 账户、提交新申请等服务；DWP 调派约 1,400 名员工接听电话，并出于预防向信息专员办公室作了通报。作为分阶段恢复的一部分，Universal Credit 在线平台于 12 月 2 日恢复。政府下令紧急调查，并对各部门网络防御开展跨政府审查。AI 归因没有公布任何工具、攻击者或技术证据，因此 AI 参与记为 `unverified`；本条记录的伤害是服务中断，而非数据泄露。

## 攻击链

```mermaid
flowchart LR
    A["有人未经授权试图访问 DWP 系统；<br/>政府称使用了 AI 工具"]:::entry
    B["DWP 威胁监测发现可疑活动<br/>（11 月 26 日周四）"]:::step
    C["面向公众的在线服务下线；<br/>NCSC 与 GCCC 介入调查"]:::step
    D["申领人数日无法在线办理；1,400 名员工<br/>转接电话；照常发放；目前没有<br/>数据丢失的证据"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**时间线。** McFadden 11 月 30 日在下议院表示，周四（11 月 26 日）DWP 的威胁检测监控发现了可疑活动，该部按事先演练过的预案下线了相关服务。DWP 的公开通告《部分 DWP 在线服务临时中断》于 11 月 27 日首次发布；其更新记录显示，11 月 28 日补充了关于“试图未经授权访问”的说明，11 月 29 日增加了信息，12 月 2 日宣布 Universal Credit 的在线访问已恢复，称这是“谨慎、分阶段恢复中的重要一步”。通告称，由于部分不可用的系统含有个人数据，已于“周五”出于预防向信息专员作了通报。

**AI 归因。** 首相办公室 11 月 30 日称，Burnham 在联络委员会上表示，“虽然调查仍在进行，但攻击的速度和性质表明它是由 AI 工具促成的”。TechCrunch 引述他对议员说，这些活动的速度和性质“确实表明这是一次由 AI 工具促成的攻击”。McFadden 随后在下议院说：“正如首相今天下午所确认的，我们认为这是一次由 AI 工具促成的蓄意恶意攻击。”他补充说，仍在查明攻击者如何获得访问权限、走了哪条路径。两人都没有点名任何工具或攻击者。

**影响。** DWP 表示常规福利和养老金发放不受影响，也没有迹象显示所报告的发放延迟与这次攻击有关。申领人被告知只在紧急情况下致电；据 McFadden 和 BleepingComputer，DWP 调派约 1,400 名员工接听电话，并把 Universal Credit 来电接听能力提高一倍。因这次攻击而错过预约或无法更新情况的申领人不会受到制裁。DWP 称“目前没有证据显示客户数据丢失”，是否有信息被访问或带走仍在调查。The Register 报道，部分员工使用的内部系统到 12 月 1 日已恢复，McFadden 拒绝承诺公开事件的完整范围、来源或成本。

**政府应对。** 据首相办公室，Burnham 下令紧急调查事件原因，要求 DWP 开展由专家牵头的审查、为政府其他部门总结教训，并要求内阁秘书长委托开展一次针对各部门网络防御的快速跨政府审查；政府还将提出修正案，审查政府服务是否应纳入《网络安全与韧性法案》的规则。

**如何定级。** `incident`：政府部门确认其系统遭到蓄意网络攻击。`WEAPON`：部长们将其归因于使用 AI 工具的攻击者。`real_harm: true` 针对服务中断：数百万申领人使用的在线服务数日不可用，员工被调派，尽管照常发放且未发现数据丢失。评 `high` 而非 `critical`：没有确认的数据泄露，发放未受影响；不评 `medium`，因为一个全国性福利系统的公共服务停摆了数日。`confidence: A` 针对 DWP 的通告和首相办公室的声明，并有 BleepingComputer、TechCrunch 和 The Register 佐证。`ai_involvement: unverified`，见上方警告。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | 英国就业与养老金部：部分 DWP 在线服务临时中断（2026-11-27 发布，更新至 2026-12-02） | <https://www.gov.uk/government/news/temporary-disruption-to-some-dwp-online-services> |
| 2 | 英国首相办公室（唐宁街 10 号）（2026-11-30，对 DWP 遭袭的 AI 归因） | <https://www.gov.uk/government/news/prime-minister-andy-burnham-we-need-to-draw-a-line-in-the-sand-humans-must-remain-in-control-of-ai> |
| 3 | BleepingComputer（2026-12-01） | <https://www.bleepingcomputer.com/news/security/uk-probes-suspected-ai-powered-cyberattack-on-pensions-department/> |
| 4 | TechCrunch（2026-11-30） | <https://techcrunch.com/2026/11/30/uk-says-cyberattack-on-welfare-department-was-ai-enabled/> |
| 5 | The Register（2026-12-01） | <https://www.theregister.com/public-sector/2026/12/01/uk-ministers-blame-ai-assisted-hackers-for-benefits-system-meltdown/5313605> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-11-26`（原始：2026-11-26 发现可疑活动；2026-11-27 发布通告；2026-11-30 作 AI 归因；2026-12-02 恢复 Universal Credit 在线访问，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) |
| 评级 | **高** `high` |
| 可信度 | **A**——DWP 自己的通告和首相办公室的声明；BleepingComputer、TechCrunch 与 The Register 报道了下议院和委员会上的发言 |
| 真实伤害 | 有——一个全国性福利部门的公共在线服务下线数日；约 1,400 名员工被调派；照常发放，目前没有数据丢失的证据 |
| AI 参与 | 未经证实 `unverified`——首相称攻击的速度和性质“表明”使用了 AI 工具；没有公布工具或证据 |
| 地区 | [英国](../../../../regions/uk.md) |
| 档案 ID | `2026-11-26-uk-dwp-cyberattack-ai-enabled` |

<sub>**分类理由：** 政府部门确认遭到一次蓄意网络攻击，部长们将其归因于 AI 工具（`WEAPON`），故为 `incident`；`real_harm: true` 针对的是在线服务数日中断，而不是数据丢失。评 `high`：全国规模的服务中断，但没有确认的数据泄露。`ai_involvement: unverified`，因为这一归因是部长们根据攻击速度和性质作出的推断，没有公布任何技术内容。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-11-25` [加拿大称疑似使用 AI 工具的攻击者攻破其 NEXCOL 出口许可系统，约 12.5 万份文件受影响](2026-11-25-canada-nexcol-export-permit-breach.md)<br>  <sub>同一周另一国政府把一起入侵归因于 AI 赋能工具</sub>
- `2026-10-22` [欧盟委员会确认遭 AI 辅助网络攻击：多个应用下线，EU Academy 用户数据泄露](../2026-10/2026-10-22-european-commission-ai-assisted-cyber-campaign.md)<br>  <sub>另一个同样以下线应用作为应对的欧洲公共机构</sub>
- `2026-11-24` [瑞士 NCSC 确认首批成功的 AI agent 网络攻击，包括针对关键基础设施运营方的攻击](2026-11-24-swiss-ncsc-first-ai-agent-attacks.md)<br>  <sub>两天前一国机构就 AI agent 攻击发出的警告</sub>

---

[← English original](../../../2026-11/2026-11-26-uk-dwp-cyberattack-ai-enabled.md) · [2026-11 index](../../../2026-11/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
