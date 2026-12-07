---
id: 2026-11-30-chunghwa-telecom-ai-automated-tools-attack
lang: zh
source: incidents/2026-11/2026-11-30-chunghwa-telecom-ai-automated-tools-attack.md
title: "中华电信称外部黑客利用 AI 自动化工具攻击其非关键基础设施系统，约 4.6 万笔往年抽奖与赠奖资料（含姓名、身份证号、电话）疑遭未授权存取"
summary: |
  **2026 年 11 月 30 日，台湾最大电信运营商中华电信发布重大讯息，称其主动监测发现一个非属关键基础设施的系统“遭受外部駭客利用AI攻擊”，并称依第三方资安机构的鉴识结果，约 4.6 万笔往年活动的抽奖及赠奖资料“疑似遭未授權存取”。** 受影响字段可能包括姓名、身份证号和联系电话，不涉及客户账号密码、信用卡号或其他付款信息。公司同日在官网发布的说明则称攻击者使用的是“AI 自動化工具”。中华电信已采取阻断与安全强化措施、完成主管机关通报，正以短信通知受影响客户并对其证号做风险注记，并表示截至目前“尚無具體事證顯示相關個人資料已遭外洩不當利用”。核心电信网络、移动与固网通信等主要营运系统和对外服务未受影响。公司没有点名任何工具，也没有公布 AI 如何被使用的证据；公视报道中一位专家提到 ARTEX 只是一般性举例，并非归因。因此 AI 参与记为 `unverified`。
---

# 中华电信称外部黑客利用 AI 自动化工具攻击其非关键基础设施系统，约 4.6 万笔往年抽奖与赠奖资料（含姓名、身份证号、电话）疑遭未授权存取

<sub>Chunghwa Telecom says outside hackers using AI automation tools attacked a non-critical system; about 46,000 past prize-draw records with names, ID numbers and phone numbers suspected of unauthorized access</sub>

![severity: medium](https://img.shields.io/badge/severity-medium-C4615F?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square)

> [!WARNING]
> **AI 参与未经证实。** 中华电信的重大讯息称该系统“遭受外部駭客利用AI攻擊”，官网说明则写作“AI 自動化工具”，但公司没有点名任何工具，也没有公布 AI 如何被使用的证据。公视报道中提到的 ARTEX 来自一位外部专家对 AI 攻击工具的一般性评论，并非出自公司或调查人员。因此记为 `ai_involvement: unverified`。

## 概要

**2026 年 11 月 30 日，台湾最大电信运营商中华电信发布重大讯息，称其主动监测发现一个非属关键基础设施的系统“遭受外部駭客利用AI攻擊”，并称依第三方资安机构的鉴识结果，约 4.6 万笔往年活动的抽奖及赠奖资料“疑似遭未授權存取”。** 受影响字段可能包括姓名、身份证号和联系电话，不涉及客户账号密码、信用卡号或其他付款信息。公司同日在官网发布的说明则称攻击者使用的是“AI 自動化工具”。中华电信已采取阻断与安全强化措施、完成主管机关通报，正以短信通知受影响客户并对其证号做风险注记，并表示截至目前“尚無具體事證顯示相關個人資料已遭外洩不當利用”。核心电信网络、移动与固网通信等主要营运系统和对外服务未受影响。公司没有点名任何工具，也没有公布 AI 如何被使用的证据；公视报道中一位专家提到 ARTEX 只是一般性举例，并非归因。因此 AI 参与记为 `unverified`。

## 攻击链

```mermaid
flowchart LR
    A["据称使用 AI 自动化工具的外部攻击者<br/>攻击中华电信关键基础设施以外的系统"]:::entry
    B["中华电信主动监测发现异常；<br/>阻断访问、强化系统、<br/>委托第三方鉴识"]:::step
    C["鉴识：约 4.6 万笔往年抽奖与赠奖资料<br/>疑遭未授权存取<br/>（姓名、身份证号、电话）"]:::step
    D["短信通知客户、证号风险注记；<br/>尚无外泄或滥用证据；<br/>核心网络未受影响"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**重大讯息。** 2026 年 11 月 30 日台湾时间 17:15:52，中华电信（台股代号 2412）在公开资讯观测站发布重大讯息，主旨为“本公司部分個資疑似遭未授權存取事件說明”，符合条款为第 26 款（资安事件），发言人为执行副总经理兼财务长，事实发生日为 11 月 30 日。讯息称，公司主动监测发现一个非属关键基础设施的系统“遭受外部駭客利用AI攻擊”；依公司委托的第三方资安专业机构的鉴识调查结果，约 4.6 万笔非本年度活动的抽奖及赠奖资料疑似遭未授权存取，初步评估受影响资料可能包含姓名、身份证号和联系电话，不涉及客户账号密码、信用卡号或其他付款信息。公司发现异常后随即启动资安事件应变机制，采取阻断及安全强化措施，已依规定完成主管机关通报，并将以短信通知受影响客户。“截至目前，尚無具體事證顯示相關個人資料已遭外洩不當利用。”讯息称事件未影响公司主要营运及对外服务，评估对财务业务暂无重大影响，目前没有可能获得的保险理赔。

**公司官网说明。** 中华电信同日在官网发布的说明使用了“遭外部駭客利用 AI 自動化工具攻擊”的措辞，并补充说核心电信网络、移动与固网通信未受影响。说明致歉，公布了用于通知的官方短信特码（123262）和网外代表号，以及 24 小时免付费客服专线（0800-080-123），称会对受影响客户的证号做风险注记、在门号申办和异动时加强核证，并宣布推动“以 AI 对抗 AI”行动方案，把 AI 全面导入安全程序开发、组态检视、漏洞修补、渗透测试与实战演练，理由是近期国内外频传“新型態 AI 高速自動化網路攻擊”。中央社和自由时报当晚报道了相同的数字和措辞。

**背景。** iThome 指出，这是继 91APP 之后台湾上市柜公司罕见公开揭露遭黑客利用 AI 攻击的案例，也是首度有公司在重大讯息中揭露遭 AI 攻击。公视援引台湾数位安全发展协会理事长刘彦伯的话称，“像Artex這樣的AI的工具”在年中就大量散布出去；这是对 AI 攻击工具的一般性评论，公视和中华电信都没有说本案使用了 ARTEX。

**未知的部分。** 入侵发生的日期、该系统除存放往年抽奖资料外的用途、入侵点、所用工具和攻击者都没有披露，也不清楚是否有资料实际离开公司。

**如何定级。** `incident`：公司自己确认遭到外部攻击，客户个人资料疑遭未授权存取。`WEAPON`：公司把攻击归于利用 AI 自动化工具的外部黑客。`real_harm: true`：第三方鉴识认定约 4.6 万笔含身份证号的资料疑遭未授权存取，公司因此通知这些客户并对其证号做防冒用注记；后续外泄或滥用尚未确立。评 `medium` 而非 `high`：只涉及一个非关键系统、有限的一批往年活动资料，不含付款信息，也没有影响服务。不标 `EXFIL`，因为没有确立数据外传。`confidence: A`：公司自己的重大讯息和官网说明，中央社、自由时报、iThome 和公视均有报道。`ai_involvement: unverified` 见上方警告。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | 台湾证交所公开资讯观测站：中华电信（2412）重大讯息《本公司部分個資疑似遭未授權存取事件說明》（2026-11-30 17:15:52） | <https://mops.twse.com.tw/mops/#/web/t05st01> |
| 2 | 中华电信：《中華電信針對部分個資遭受未授權存取事件說明》（2026-11-30） | <https://www.cht.com.tw/home/enterprise/news/latest-news/2026/1130-1730> |
| 3 | 中央社（2026-11-30，中文） | <https://www.cna.com.tw/news/afe/202611300250.aspx> |
| 4 | 自由时报（2026-11-30，中文） | <https://ec.ltn.com.tw/article/breakingnews/5658633> |
| 5 | iThome（2026-12-01，中文） | <https://www.ithome.com.tw/news/180911> |
| 6 | 公视新闻网（2026-12-01，中文） | <https://news.pts.org.tw/article/838091> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-11-30`（原始：台湾证交所公开资讯观测站重大讯息，台湾时间 17:15:52 发布，事实发生日 115/11/30；入侵本身的日期未披露，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) |
| 评级 | **中** `medium` |
| 可信度 | **A**——中华电信自己的重大讯息与官网说明；中央社、自由时报、iThome 与公视据此报道 |
| 真实伤害 | 有——据第三方鉴识，约 4.6 万笔含姓名、身份证号和电话的资料疑遭未授权存取；客户已获通知、证号已做注记；尚无外泄或滥用的证据 |
| AI 参与 | 未经证实 `unverified`——公司称攻击者利用了 AI（自动化工具），但没有点名工具，也没有公布证据 |
| 地区 | [台湾](../../../../regions/tw.md) |
| 档案 ID | `2026-11-30-chunghwa-telecom-ai-automated-tools-attack` |

<sub>**分类理由：** 一起经公司确认、针对存有客户个人资料系统的外部攻击，公司将其归于 AI 自动化工具（`WEAPON`），故为 `incident`；`real_harm: true` 依据的是鉴识认定含身份证号的资料疑遭未授权存取以及随后的客户通知，后续外泄未确立（因此不标 `EXFIL`）。评 `medium` 而非 `high`：一个非关键系统、约 4.6 万笔往年活动资料、不含付款信息、未影响服务。`ai_involvement: unverified`：AI 归因没有点名工具，也没有证据。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-10-03` [台湾 91APP 订单数据库遭入侵并发现 ARTEX 痕迹，最多涉及 1,329 个品牌的网店](../2026-10/2026-10-03-91app-commerce-cloud-artex-order-database-breach.md)<br>  <sub>iThome 提到的、更早揭露遭 AI 攻击的台湾上市柜公司</sub>
- `2026-11-27` [College Board 称攻击者借“先进 AI 工具”侵入其账户创建与 CSS Profile 系统，部分用户基本账户信息外泄](2026-11-27-college-board-ai-tools-account-breach.md)<br>  <sub>同一周另一家把个人资料外泄归于 AI 工具、但未点名工具的受害方</sub>
- `2026-08-12` [台湾 agent 蜂群入侵公开](../2026-08/2026-08-12-agent-tai-wan-feng-qun.md)<br>  <sub>更早一起发生在台湾的 agent 驱动入侵</sub>

---

[← English original](../../../2026-11/2026-11-30-chunghwa-telecom-ai-automated-tools-attack.md) · [2026-11 index](../../../2026-11/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
