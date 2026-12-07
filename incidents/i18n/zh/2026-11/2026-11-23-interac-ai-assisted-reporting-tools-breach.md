---
id: 2026-11-23-interac-ai-assisted-reporting-tools-breach
lang: zh
source: incidents/2026-11/2026-11-23-interac-ai-assisted-reporting-tools-breach.md
title: "Interac 称入侵者借“AI 辅助手段”进入其报告工具，一封保密信函称外泄数据属“个人或敏感信息”"
summary: |
  **2026 年 12 月 5 日，运营加拿大全国银行间支付网络的 Interac 表示，“一名未经授权的人员借助 AI 辅助手段，访问了非关键的行政报告工具”，这些工具供部分金融机构做日常后台报告；它于 11 月 23 日发现这一活动，并在 24 小时内加以遏制。** Interac 在公开声明中称，涉及的信息关系到不足 3,600 名金融机构客户和不足 4,300 名金融机构员工：包括姓名和电子邮件地址，以及部分支付卡号，这些卡号不与任何姓名或其他个人信息关联，也缺少完成支付所需的信息；“鉴于这些信息不属于敏感信息，无需采取特别行动”。《环球邮报》拿到了 Interac 于 12 月 4 日发给受影响参与方的一封保密信函，信中对同一事件的描述不同：“我们认为，Interac 报告工具中包含的个人或敏感信息被未经授权的一方访问”，涉及不足 8,000 人，大部分是业务联系信息，数据取自两个面向客户的门户：一个欺诈警报系统和一个用于获取 Interac 文件的单点登录门户。两边的人数一致，但对数据和系统的描述不一致，本条将两种说法并列。Interac 表示 Interac Debit、e-Transfer、Verified 及其他支付服务未受影响。它没有点名工具，也没有给出 AI 归因的依据，因此 AI 参与记为 `unverified`。
---

# Interac 称入侵者借“AI 辅助手段”进入其报告工具，一封保密信函称外泄数据属“个人或敏感信息”

<sub>Interac says an intruder using "AI-assisted methods" reached reporting tools; a confidential letter calls the exposed data "personal or sensitive"</sub>

![severity: medium](https://img.shields.io/badge/severity-medium-C4615F?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

> [!WARNING]
> **Interac 对这次泄露有两种说法，AI 归因也未经证实。** 其公开声明说的是“非关键的行政报告工具”、信息“不属于敏感信息”、“无需采取特别行动”。据《环球邮报》报道，发给受影响参与方的保密信函则称“个人或敏感信息”被访问，数据来自两个面向客户的门户（一个欺诈警报系统和一个单点登录的文件门户）。两边的人数一致（公开声明为不足 3,600 名客户加不足 4,300 名员工；信函为不足 8,000 人），但对数据和系统的定性不一致。《环球邮报》报道了这一反差，但没有称之为矛盾。下文将两种说法并列。“AI 辅助手段”的说法出现在公开声明中，没有点名工具或给出证据，因此记为 `ai_involvement: unverified`。

## 概要

**2026 年 12 月 5 日，运营加拿大全国银行间支付网络的 Interac 表示，“一名未经授权的人员借助 AI 辅助手段，访问了非关键的行政报告工具”，这些工具供部分金融机构做日常后台报告；它于 11 月 23 日发现这一活动，并在 24 小时内加以遏制。** Interac 在公开声明中称，涉及的信息关系到不足 3,600 名金融机构客户和不足 4,300 名金融机构员工：包括姓名和电子邮件地址，以及部分支付卡号，这些卡号不与任何姓名或其他个人信息关联，也缺少完成支付所需的信息；“鉴于这些信息不属于敏感信息，无需采取特别行动”。《环球邮报》拿到了 Interac 于 12 月 4 日发给受影响参与方的一封保密信函，信中对同一事件的描述不同：“我们认为，Interac 报告工具中包含的个人或敏感信息被未经授权的一方访问”，涉及不足 8,000 人，大部分是业务联系信息，数据取自两个面向客户的门户：一个欺诈警报系统和一个用于获取 Interac 文件的单点登录门户。两边的人数一致，但对数据和系统的描述不一致，本条将两种说法并列。Interac 表示 Interac Debit、e-Transfer、Verified 及其他支付服务未受影响。它没有点名工具，也没有给出 AI 归因的依据，因此 AI 参与记为 `unverified`。

## 攻击链

```mermaid
flowchart LR
    A["Interac 称使用了<br/>“AI 辅助手段”的未经授权人员"]:::entry
    B["进入报告工具：“非关键的行政工具”（声明）/<br/>欺诈警报系统和单点登录门户（信函）"]:::step
    C["11 月 23 日发现；<br/>24 小时内遏制"]:::step
    D["姓名、电子邮件、无关联的卡号；<br/>不足 3,600 名客户 + 不足 4,300 名员工；<br/>“非敏感” vs “个人或敏感”"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**公开声明。** Interac 12 月 5 日的声明称，它于 11 月 23 日发现事件，一家独立的第三方网络安全公司确认事件在发现后 24 小时内得到遏制。“一名未经授权的人员借助 AI 辅助手段，访问了非关键的行政报告工具”，这些工具供部分提供 Interac 服务的金融机构做日常后台报告。涉及的信息包括使用这些工具的金融机构员工以及部分金融机构客户的基本联系信息（姓名和电子邮件地址），关系到不足 3,600 名客户和不足 4,300 名员工；另有少量支付卡号，这些卡号不与任何人的姓名或其他个人信息关联，也不含完成购买或支付所需的额外信息。“鉴于这些信息不属于敏感信息，无需采取特别行动。”Interac Debit、Interac e-Transfer、Interac Verified、Konek、Interac Direct、金融机构系统和实时支付系统（Real-Time Rail）均未受影响。Interac 表示已增加防护、加强监控，并加快既有安全项目，“以跟上 AI 辅助攻击的步伐”。

**保密信函。** 《环球邮报》报道了一封于 12 月 4 日（星期五）发给受影响参与方的保密信函；Interac 所说的参与方包括金融机构、受理卡的设备运营商和结算代理。据该报，信中称 Interac 于 11 月 23 日发现“其部分环境中的未经授权活动”，并称“我们认为，Interac 报告工具中包含的个人或敏感信息被未经授权的一方访问”；被访问的是不足 8,000 人的个人信息，大部分是业务联系信息。数据来自两个面向客户的门户：一个用于欺诈报告、运营支持和证书相关请求的欺诈警报系统，以及一个让授权用户通过单点登录获取 Interac 相关信息和文件的在线门户。信中称第三方公司没有发现面向客户的支付或验证系统受到影响，并且“目前不存在与此事件相关的威胁”。《环球邮报》称，Interac 原定周一发布公开声明，在该报询问此事后提前到了周六。

**两种说法并列。** 规模：不足 3,600 名客户和不足 4,300 名员工（声明），对比不足 8,000 人（信函），两者一致。数据：“不属于敏感信息”“无需采取特别行动”（声明），对比“个人或敏感信息”（信函）。系统：供后台报告用的“非关键的行政报告工具”（声明），对比包括欺诈警报系统在内的两个面向客户的门户（信函）。CBC 报道公开声明时把数字取整为“约 3,600 名客户和 4,300 名员工”，并指出声明发布时距事件已近两周。

**尚不清楚的。** Interac 没有说明用了哪些 AI 辅助手段、如何得出这一结论、入侵者如何进入，也没有说明幕后是谁。《环球邮报》没有报道信函本身是否提到 AI。该报指出，这是 Interac 两年内第二次遭遇网络安全事件，上一次是 2025 年 8 月其子公司 2Keys Corp. 的事件。

**如何定级。** `incident`：Interac 自己确认其系统和数据遭未经授权访问。`WEAPON`：Interac 将访问归因于使用 AI 辅助手段的一方。`EXFIL`：个人和业务联系信息以及部分卡号被外部人员访问。`real_harm: true`：按 Interac 自己的说法，数千人的数据被访问。评 `medium`：人数有限，只是联系信息和无关联的卡号，支付服务未受影响，尽管信函称这些数据属个人或敏感信息。`confidence: A` 针对 Interac 自己的声明，信函由《环球邮报》报道，声明由 CBC 报道。`disputed: true`：Interac 对数据和系统的公开描述与私下描述不同。`ai_involvement: unverified`，见上方警告。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | Interac：关于数据安全事件的声明，支付和验证服务未受影响（2026-12-05） | <https://www.interac.ca/en/content/news/interac-statement-on-data-security-incident-payment-and-verification-services-not-affected/> |
| 2 | 《环球邮报》The Globe and Mail（2026-12-05，致参与方的保密信函） | <https://www.theglobeandmail.com/business/article-interac-ai-assisted-cyberattack-exposed-personal-or-sensitive/> |
| 3 | CBC News（2026-12-06） | <https://www.cbc.ca/news/canada/interac-data-security-9.7450260> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-11-23`（原始：2026-11-23 发现并在 24 小时内遏制；2026-12-04 致参与方信函；2026-12-05 公开声明，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) [`EXFIL`](../../../../taxonomy/types.md#exfil) |
| 评级 | **中** `medium` |
| 可信度 | **A**——Interac 自己的声明；《环球邮报》报道 Interac 的保密信函；CBC 报道该声明 |
| 真实伤害 | 有——不足 3,600 名金融机构客户和不足 4,300 名员工的姓名、电子邮件和部分无关联卡号被访问 |
| AI 参与 | 未经证实 `unverified`——Interac 称使用了“AI 辅助手段”，没有点名工具或给出依据 |
| 争议 | 是 `disputed: true`——公开声明称数据不敏感、系统是非关键的报告工具；保密信函称两个面向客户的门户中的个人或敏感信息被访问 |
| 地区 | 加拿大 |
| 档案 ID | `2026-11-23-interac-ai-assisted-reporting-tools-breach` |

<sub>**分类理由：** 一起经当事方确认、针对支付网络报告工具的入侵，当事方将其归因于 AI 辅助手段（`WEAPON` + `EXFIL`），故为 `incident`、`real_harm: true`。评 `medium` 而非 `high`：不足 8,000 人，只是联系信息和无法用于支付的卡号，支付服务未受影响。`disputed: true` 并加警告块，因为 Interac 对数据的公开描述与私下描述不同。`ai_involvement: unverified`，因为 AI 说法没有附带工具或证据。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-11-25` [加拿大称疑似使用 AI 工具的攻击者攻破其 NEXCOL 出口许可系统，约 12.5 万份文件受影响](2026-11-25-canada-nexcol-export-permit-breach.md)<br>  <sub>同一时期另一起被归因于 AI 工具的加拿大入侵</sub>
- `2026-10-22` [DoorDash 称入侵者借助“自动化 AI 工具”获取用户联系信息及部分骑手配送记录](../2026-10/2026-10-22-doordash-automated-ai-tools-user-data-breach.md)<br>  <sub>同一周披露、被归因于 AI 工具的企业数据泄露</sub>
- `2026-11-27` [College Board 称攻击者借“先进 AI 工具”侵入其账户创建与 CSS Profile 系统，部分用户基本账户信息外泄](2026-11-27-college-board-ai-tools-account-breach.md)<br>  <sub>另一起由受害方自述、未点名工具的 AI 归因</sub>

---

[← English original](../../../2026-11/2026-11-23-interac-ai-assisted-reporting-tools-breach.md) · [2026-11 index](../../../2026-11/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
