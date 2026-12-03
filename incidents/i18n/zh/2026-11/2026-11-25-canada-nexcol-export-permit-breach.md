---
id: 2026-11-25-canada-nexcol-export-permit-breach
lang: zh
source: incidents/2026-11/2026-11-25-canada-nexcol-export-permit-breach.md
title: "加拿大称疑似使用 AI 工具的攻击者攻破其 NEXCOL 出口许可系统，约 12.5 万份文件受影响"
summary: |
  **2026 年 11 月 30 日，加拿大外交部长 Anita Anand 表示，加拿大全球事务部（Global Affairs Canada）于 11 月 25 日获悉其“新出口管制在线”（NEXCOL）系统发生网络安全入侵；NEXCOL 是出口商申请出口许可所用的门户。** 她说，这次入侵是在加拿大政府网络中检测到未经授权的活动之后发现的，这些活动“看来是恶意网络威胁行为者使用 AI 赋能工具所致”。政府首席信息官办公室同日发表声明称，相关活动是在过去数周内检测到的，加拿大国内外其他组织也发现了类似事件，政府在打补丁期间可能临时下线部分面向公众的网页和服务。NEXCOL 曾被下线，11 月 28 日所有服务恢复。据 Infosecurity Magazine 和美联社报道，Anand 于 12 月 1 日表示约 12.5 万份文件受影响，已通知认定受影响的约 4,600 个个人和机构；美联社还报道，国防部长 David McGuinty 称政府网络遭攻击时有数据被窃。政府没有点名攻击者、入侵入口或任何 AI 工具，也没有说明如何得出“使用了 AI 赋能工具”的结论，因此 AI 参与记为 `unverified`。
---

# 加拿大称疑似使用 AI 工具的攻击者攻破其 NEXCOL 出口许可系统，约 12.5 万份文件受影响

<sub>Canada says attackers apparently using AI-enabled tools breached its NEXCOL export-permit system, affecting about 125,000 documents</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

> [!WARNING]
> **AI 参与未经证实。** 唯一依据是加拿大政府自己的措辞：未经授权的活动“看来是恶意网络威胁行为者使用 AI 赋能工具所致”。没有公布任何工具、模型或技术指标；加拿大网络安全中心另行发布的关于 ARTEX、CyberStrikeAI 和 PentAGI 的报告，也没有把这些工具与此次入侵联系起来。因此记为 `ai_involvement: unverified`。

## 概要

**2026 年 11 月 30 日，加拿大外交部长 Anita Anand 表示，加拿大全球事务部（Global Affairs Canada）于 11 月 25 日获悉其“新出口管制在线”（NEXCOL）系统发生网络安全入侵；NEXCOL 是出口商申请出口许可所用的门户。** 她说，这次入侵是在加拿大政府网络中检测到未经授权的活动之后发现的，这些活动“看来是恶意网络威胁行为者使用 AI 赋能工具所致”。政府首席信息官办公室同日发表声明称，相关活动是在过去数周内检测到的，加拿大国内外其他组织也发现了类似事件，政府在打补丁期间可能临时下线部分面向公众的网页和服务。NEXCOL 曾被下线，11 月 28 日所有服务恢复。据 Infosecurity Magazine 和美联社报道，Anand 于 12 月 1 日表示约 12.5 万份文件受影响，已通知认定受影响的约 4,600 个个人和机构；美联社还报道，国防部长 David McGuinty 称政府网络遭攻击时有数据被窃。政府没有点名攻击者、入侵入口或任何 AI 工具，也没有说明如何得出“使用了 AI 赋能工具”的结论，因此 AI 参与记为 `unverified`。

## 攻击链

```mermaid
flowchart LR
    A["加拿大政府网络中数周的未授权活动，<br/>政府称疑似攻击者<br/>“使用 AI 赋能工具”"]:::entry
    B["NEXCOL 出口许可门户被攻破；<br/>全球事务部 11 月 25 日获悉"]:::step
    C["NEXCOL 下线；<br/>11 月 28 日服务恢复"]:::step
    D["约 12.5 万份文件受影响；<br/>约 4,600 个个人和机构获通知"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**政府说了什么。** 在 2026 年 11 月 30 日的声明中，外交部长 Anita Anand 表示，加拿大全球事务部（GAC）于 11 月 25 日获悉“新出口管制在线”（NEXCOL）网络系统发生网络安全入侵。这次入侵“是在加拿大政府网络中检测到未经授权的活动之后发现的，这些活动看来是恶意网络威胁行为者使用 AI 赋能工具所致”。GAC 与加拿大网络安全中心及其他伙伴合作加以遏制；NEXCOL 服务在实施防护措施并完成测试期间暂时下线，11 月 28 日所有服务恢复。Anand 说她已指示官员联系受影响的用户。

**更大范围的政府声明。** 加拿大政府首席信息官办公室同日表示，“在过去数周里”，政府在其网络中检测到未经授权的活动，看来是行为者使用 AI 赋能工具所致；加拿大国内及全球其他组织也检测到类似事件；政府在打安全补丁期间可能临时下线部分面向公众的网页和服务。声明称，若有个人或机构的信息受影响，由负责部门予以通知。

**相关数字。** Infosecurity Magazine 报道，Anand 在 12 月 1 日于 X 上发布的更新中表示，约 12.5 万份文件、约 4,600 个个人或机构受影响，GAC 已直接联系所有被认定受影响的对象；SecurityWeek 转载的美联社报道给出了同样的数字。美联社还报道，国防部长 David McGuinty 称政府网络遭攻击时有数据被窃，包括一个军队征兵网站在内的多个网站被临时关闭；总理 Mark Carney 警告 AI 驱动的威胁会不断增加。Infosecurity 指出，Anand 的更新没有说明这些文件的内容，也没有说明攻击者如何进入。

**尚不清楚的部分。** 除 GAC 外，没有其他部门被点名遭入侵；入侵入口没有说明，攻击者也未被认定。政府的 AI 归因只建立在“看来是”这一措辞上，没有点名任何工具。据 BleepingComputer，NEXCOL 存放出口许可申请人提交的文件以及签发给他们的许可证。

**如何定级。** `incident`：政府确认一个具名系统遭真实入侵，有受影响的文件和已通知的对象。`WEAPON`：政府将这些活动归因于使用 AI 赋能工具的攻击者。`EXFIL`：约 12.5 万份文件受影响，美联社报道部长称政府数据被窃。`real_harm: true`。评 `high` 而非 `critical`：只涉及一个具名系统、受影响对象数量有限，系统在数日内恢复，且 AI 的作用未经证实。`confidence: A` 针对政府自己的声明，并有 BleepingComputer、美联社、Infosecurity Magazine 和 TechCrunch 佐证。`ai_involvement: unverified`，见上方警告。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | 加拿大全球事务部：外交部长关于网络安全入侵的声明（2026-11-30；canada.ca 的 Wayback 快照） | <https://web.archive.org/web/20261201154218/https://www.canada.ca/en/global-affairs/news/2026/11/statement-by-minister-of-foreign-affairs-on-cyber-security-breach.html> |
| 2 | 加拿大国库委员会秘书处：政府首席信息官办公室关于网络威胁活动的声明（2026-11-30；canada.ca 的 Wayback 快照） | <https://web.archive.org/web/20261202141317/https://www.canada.ca/en/treasury-board-secretariat/news/2026/11/statement-from-the-office-of-the-chief-information-officer-of-the-government-of-canada-on-cyber-threat-activity.html> |
| 3 | BleepingComputer（2026-12-01） | <https://www.bleepingcomputer.com/news/security/canada-says-ai-driven-attack-breached-its-export-permit-system/> |
| 4 | SecurityWeek / 美联社（2026-12-02） | <https://www.securityweek.com/canada-confirms-government-data-stolen-in-cyberattack-as-carney-warns-of-ai-threat/> |
| 5 | Infosecurity Magazine（2026-12-02，12.5 万份文件与 4,600 个对象） | <https://www.infosecurity-magazine.com/news/canada-nexcol-breach-125000-docs/> |
| 6 | TechCrunch（2026-12-01） | <https://techcrunch.com/2026/12/01/canada-may-take-some-public-services-offline-following-ai-powered-hacks-on-government-departments/> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-11-25`（原始：全球事务部 2026-11-25 获悉 NEXCOL 入侵；此前数周已有活动；2026-11-30 披露；2026-12-01 公布数字，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) [`EXFIL`](../../../../taxonomy/types.md#exfil) |
| 评级 | **高** `high` |
| 可信度 | **A**——部长和首席信息官办公室自己的声明；BleepingComputer、美联社、Infosecurity Magazine 与 TechCrunch 据此报道 |
| 真实伤害 | 有——约 12.5 万份文件受影响，约 4,600 个个人和机构获通知，NEXCOL 下线至 11 月 28 日 |
| AI 参与 | 未经证实 `unverified`——政府称这些活动“看来是”使用 AI 赋能工具的行为者所为，但没有点名工具，也没有给出依据 |
| 地区 | 加拿大 |
| 档案 ID | `2026-11-25-canada-nexcol-export-permit-breach` |

<sub>**分类理由：** 政府确认一个具名联邦系统遭入侵，有受影响的文件和已通知的对象，政府将其归因于使用 AI 赋能工具的攻击者（`WEAPON` + `EXFIL`），故为 `incident`、`real_harm: true`。评 `high` 而非 `critical`：只涉及一个具名系统，受影响对象数量有限，数日内恢复。`ai_involvement: unverified`，因为 AI 归因是一种留有余地的官方判断，没有公布工具或证据。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-11-26` [英国就业与养老金部遭网络攻击后下线服务，首相称攻击由 AI 工具促成](2026-11-26-uk-dwp-cyberattack-ai-enabled.md)<br>  <sub>同一周另一起被归因于 AI 工具的政府遭袭事件，同样没有点名工具</sub>
- `2026-10-22` [欧盟委员会确认遭 AI 辅助网络攻击：多个应用下线，EU Academy 用户数据泄露](../2026-10/2026-10-22-european-commission-ai-assisted-cyber-campaign.md)<br>  <sub>今年秋天另一个确认遭 AI 辅助入侵的政府机构</sub>
- `2026-09-30` [AI agent 两次尝试入侵加拿大国家图书档案馆，均告失败](../2026-09/2026-09-30-library-archives-canada-agent-probe.md)<br>  <sub>更早一次针对加拿大联邦机构、未成功的 AI agent 试探</sub>

---

[← English original](../../../2026-11/2026-11-25-canada-nexcol-export-permit-breach.md) · [2026-11 index](../../../2026-11/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
