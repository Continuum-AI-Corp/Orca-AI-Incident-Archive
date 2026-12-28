---
id: 2026-12-21-hellofresh-ai-powered-breach
lang: zh
source: incidents/2026-12/2026-12-21-hellofresh-ai-powered-breach.md
title: "HelloFresh 称入侵者使用“AI 驱动的方法”获取旗下各品牌的客户信息；姓名、地址和订单信息可能外泄，受影响人数未披露"
summary: |
  **2026 年 12 月 24 日，总部位于柏林的食材配送公司 HelloFresh 表示，“未经授权的行为者使用 AI 驱动的方法，获取了我们各品牌客户的部分信息”。** 据 Global News 报道，公司在 12 月 21 日得知此事。Global News 引述的一封客户邮件称，可能外泄的信息包括姓名、订单信息、电子邮件地址、电话号码以及邮寄和账单地址。HelloFresh 称，完整的支付信息和密码没有外泄，业务运营不受影响。公司称已采取措施保护系统，正与网络安全专家一起调查，并直接通知受影响的客户。比利时《自由比利时报》（La Libre）报道，法国有客户受影响。公司没有说明涉及多少人、哪些品牌和哪些国家，也没有说明入侵者如何进入、是谁。它没有解释“AI 驱动的方法”指什么，也没有点名任何工具，因此 AI 参与记为 `unverified`。
---

# HelloFresh 称入侵者使用“AI 驱动的方法”获取旗下各品牌的客户信息；姓名、地址和订单信息可能外泄，受影响人数未披露

<sub>HelloFresh says intruders used "AI powered methods" to reach customer information across its brands; names, addresses and order details may be exposed, and the number of people is not disclosed</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

> [!WARNING]
> **AI 参与未经证实。** 依据只有 HelloFresh 声明中的一句话：“unauthorized actors used AI powered methods”（未经授权的行为者使用了 AI 驱动的方法）。公司没有说明 AI 做了什么、它如何得知、入侵者如何进入以及使用了什么工具，也没有研究者或主管部门就此次攻击公布任何内容。因此记为 `ai_involvement: unverified`，与 DoorDash 和 CSG 条目的处理相同。

## 概要

**2026 年 12 月 24 日，总部位于柏林的食材配送公司 HelloFresh 表示，“未经授权的行为者使用 AI 驱动的方法，获取了我们各品牌客户的部分信息”。** 据 Global News 报道，公司在 12 月 21 日得知此事。Global News 引述的一封客户邮件称，可能外泄的信息包括姓名、订单信息、电子邮件地址、电话号码以及邮寄和账单地址。HelloFresh 称，完整的支付信息和密码没有外泄，业务运营不受影响。公司称已采取措施保护系统，正与网络安全专家一起调查，并直接通知受影响的客户。比利时《自由比利时报》（La Libre）报道，法国有客户受影响。公司没有说明涉及多少人、哪些品牌和哪些国家，也没有说明入侵者如何进入、是谁。它没有解释“AI 驱动的方法”指什么，也没有点名任何工具，因此 AI 参与记为 `unverified`。

## 攻击链

```mermaid
flowchart LR
    A["HelloFresh 称入侵者使用<br/>“AI 驱动的方法”<br/>（未作解释，未经证实）"]:::entry
    B["获取旗下各品牌的部分客户信息；<br/>入口和持续时间未披露"]:::step
    C["12 月 21 日：HelloFresh 得知此事，<br/>保护系统并展开调查"]:::step
    D["姓名、联系方式、地址和订单可能外泄；<br/>不含完整支付数据或密码；<br/>人数未披露"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**HelloFresh 的说法。** 这份一页的声明注明柏林，2026 年 12 月 24 日，写道：“The HelloFresh Group has identified that unauthorized actors used AI powered methods to gain access to some information about our customers across our brands. We can confirm that full payment information or customers' passwords were not exposed.”（HelloFresh 集团发现，未经授权的行为者使用 AI 驱动的方法，获取了我们各品牌客户的部分信息。我们可以确认，完整的支付信息和客户密码没有外泄。）声明称公司立即采取措施保护系统，并与网络安全专家展开调查，调查“仍在进行”；“我们的业务运营以及服务客户和消费者的能力不受影响”。受影响的客户会直接收到通知。

**哪些信息外泄。** 公开声明没有列出数据种类。Global News 引述一封致客户的邮件，称外泄信息“可能包括”姓名、订单信息、电子邮件地址、电话号码、邮寄地址和账单地址。La Libre 列出的种类相同。公司排除的是“完整”支付信息，没有说明是否涉及部分支付数据。

**时间与地点。** Global News 报道 HelloFresh 在 12 月 21 日得知此事，La Libre 给出的日期相同；公开声明没有写明发现日期。因此本条的日期是发现日，而不是入侵日。HelloFresh 只说“我们各品牌”，没有列出名称。La Libre 报道法国客户受影响，并称截稿时没有迹象显示比利时客户受影响。

**关于 AI 的说法。** HelloFresh 只给了一个短语，没有解释。Global News 复述了公司的措辞。La Libre 把使用 AI 工具的说法归于专业网站 FrenchBreaches，并使用了条件式。两者都没有增加证据。

**尚不清楚的事项。** 涉及多少人、哪些品牌和国家；入侵者如何进入、访问持续了多久；他们是谁；数据是否已被公开或滥用；“AI 驱动的方法”指什么。所读来源中没有出现认领。

**如何分级。** `incident`：公司确认客户数据遭到未授权访问。`WEAPON`：公司把访问归因于使用 AI 方法的行为者；该标签与这一说法带有同样的不确定性。`EXFIL`：外部人员获得了个人数据的访问权，标法与 DoorDash 条目一致；HelloFresh 没有描述数据被复制或公开。`real_harm: true`：客户个人数据被访问，且客户正在收到通知。评 `high` 而非 `critical`：只涉及联系方式和订单数据，没有完整支付数据或密码，也没有已知滥用，但波及一家大型消费平台的各个品牌，人数未披露。这与 DoorDash 条目的理由相同；如果日后公布的人数很少，就有理由像中华电信条目那样改为 `medium`。可信度 `A` 依据公司自己的声明；数据种类和发现日期来自媒体报道。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | HelloFresh 集团：关于近期安全事件的更新（PDF，2026-12-24） | <https://assets.ctfassets.net/irplh84t0tdt/5IqvmwH3znoiuCm2Vc7ynj/5ff6ce674dfc5f5de3d575637c4a8c01/Security_Incident_-_Group_Page__3_.pdf> |
| 2 | HelloFresh 集团新闻中心，载有该声明的链接 | <https://www.hellofreshgroup.com/en/newsroom/> |
| 3 | Global News，加拿大（2026-12-24；引述致客户的邮件） | <https://globalnews.ca/news/12205710/hellofresh-ai-security-incident-customer-info/> |
| 4 | La Libre Belgique，法语（2026-12-24；法国客户受影响） | <https://www.lalibre.be/economie/entreprises-startup/2026/12/24/les-clients-francais-dhellofresh-cibles-par-une-cyberattaque-et-les-clients-belges-VGWWHNM2BZBZZCKVJPDDI7JUII> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-12-21`（原始：HelloFresh 得知此事的日期，据 Global News 和 La Libre；公开声明 2026-12-24；访问开始时间未披露，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) [`EXFIL`](../../../../taxonomy/types.md#exfil) |
| 评级 | **高** `high` |
| 可信度 | **A**——HelloFresh 自己的声明；Global News 引述致客户的邮件，La Libre 报道了受影响的法国客户 |
| 真实伤害 | 有——HelloFresh 各品牌客户的个人信息被访问，姓名、联系方式、地址和订单信息可能外泄；人数未披露 |
| AI 参与 | 未经证实 `unverified`——HelloFresh 称入侵者“使用 AI 驱动的方法”；没有公布解释、工具或证据 |
| 地区 | [欧洲](../../../../regions/eu.md) · [全球](../../../../regions/global.md) |
| 档案 ID | `2026-12-21-hellofresh-ai-powered-breach` |

<sub>**分类理由：** 公司确认客户数据泄露，并将其归因于“AI 驱动的方法”（`WEAPON` + `EXFIL`），故为 `incident` 且 `real_harm: true`。评 `high` 而非 `critical`：只涉及联系方式和订单数据，没有完整支付数据或密码，没有已知滥用，但涉及大型消费平台且人数未披露，分级与 DoorDash 一致。`ai_involvement: unverified`，因为 AI 标签只是公司自己未作解释的措辞。地区：公司为德国企业（归入欧洲），其声明涵盖旗下各品牌，没有把事件限定在某个国家。分级标准见 [severity.md](../../../../taxonomy/severity.md) 和 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-10-22` [DoorDash 称入侵者借助“自动化 AI 工具”获取用户联系信息及部分骑手配送记录](../2026-10/2026-10-22-doordash-automated-ai-tools-user-data-breach.md)<br>  <sub>最接近的先例：同为食品配送公司，涉及联系信息，AI 说法同样没有细节</sub>
- `2026-11-23` [Interac 称入侵者借“AI 辅助手段”进入其报告工具，一封保密信函称外泄数据属“个人或敏感信息”](../2026-11/2026-11-23-interac-ai-assisted-reporting-tools-breach.md)<br>  <sub>另一家归咎于“AI 辅助手段”而未作解释的公司</sub>
- `2026-11-30` [中华电信称外部黑客利用 AI 自动化工具攻击其非关键基础设施系统，约 4.6 万笔往年抽奖与赠奖资料（含姓名、身份证号、电话）疑遭未授权存取](../2026-11/2026-11-30-chunghwa-telecom-ai-automated-tools-attack.md)<br>  <sub>AI 说法性质相同、但人数已知且较少的客户数据事件</sub>
- `2026-12-16` [CSG 因其认为是“AI 辅助网络攻击”的事件下线计费系统与 CSG Forte 支付系统，美国多个县、公用事业公司和租金平台的支付与账单服务中断](2026-12-16-csg-forte-payments-ai-assisted-cyberattack.md)<br>  <sub>数日前另一家公司声称的“AI 辅助”攻击，同样没有证据</sub>

---

[← English original](../../../2026-12/2026-12-21-hellofresh-ai-powered-breach.md) · [2026-12 index](../../../2026-12/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
