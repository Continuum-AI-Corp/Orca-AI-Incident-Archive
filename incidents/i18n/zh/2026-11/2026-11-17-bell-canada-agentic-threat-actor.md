---
id: 2026-11-17-bell-canada-agentic-threat-actor
lang: zh
source: incidents/2026-11/2026-11-17-bell-canada-agentic-threat-actor.md
title: "加拿大电信公司 Bell 称“agentic 威胁行为者”侵入其系统并窃走企业客户数据，住宅客户的联系方式和账户信息也可能外泄"
summary: |
  **加拿大电信公司 Bell 称，2026 年 11 月 17 日，“一个 agentic 威胁行为者访问了我们的部分系统，包括一个用于订购和开通电路的系统，并外传了部分企业客户数据”（向 BleepingComputer 发表的声明）。** BleepingComputer 看到的一份企业客户通知点名 Bell 的 Maximo 系统的一个预生产环境，列出的数据包括业务联系人、工单标题和部分网络 IP 地址，但不含凭据。11 月 23 日，Bell 又向客户发邮件，称姓名、地址、电话号码、电子邮件地址、账号和最近一次付款信息可能受影响；Bell Aliant、Bell MTS、Virgin Plus 和 Lucky Mobile 也在其列（BetaKit）。Bell 称服务未受影响，已请加拿大皇家骑警（RCMP）介入，但没有说明涉及多少客户。12 月，勒索团伙 The Cabal 认领此次攻击，声称拿到 4,760 万行数据库记录；Bell 只表示它认为“一个威胁行为者发布了数据样本”。加拿大隐私专员于 12 月 17 日宣布展开调查。Bell 没有说明“agentic”的依据，其公开通知也没有使用这个词，因此 AI 参与记为 `unverified`。
---

# 加拿大电信公司 Bell 称“agentic 威胁行为者”侵入其系统并窃走企业客户数据，住宅客户的联系方式和账户信息也可能外泄

<sub>Bell Canada says an "agentic threat actor" broke into its systems and took enterprise customer data; residential customers' contact and account details may also have been exposed</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

> [!WARNING]
> **AI 参与未经证实。** Bell 告诉 BleepingComputer 和 BetaKit，入侵者是一个“agentic 威胁行为者”（agentic threat actor），但没有解释这个说法，没有点名工具，也没有公布技术证据。其公开通知和客户邮件只说是“一个未知方”。隐私专员称该行为者“据报使用了人工智能工具”，并未提供自己的证据。因此记为 `ai_involvement: unverified`，与本档案对其他受害方未加解释的 AI 说法的处理一致。下文 The Cabal 的数字均为该团伙自己的说法。

## 概要

**加拿大电信公司 Bell 称，2026 年 11 月 17 日，“一个 agentic 威胁行为者访问了我们的部分系统，包括一个用于订购和开通电路的系统，并外传了部分企业客户数据”（向 BleepingComputer 发表的声明）。** BleepingComputer 看到的一份企业客户通知点名 Bell 的 Maximo 系统的一个预生产环境，列出的数据包括业务联系人、工单标题和部分网络 IP 地址，但不含凭据。11 月 23 日，Bell 又向客户发邮件，称姓名、地址、电话号码、电子邮件地址、账号和最近一次付款信息可能受影响；Bell Aliant、Bell MTS、Virgin Plus 和 Lucky Mobile 也在其列（BetaKit）。Bell 称服务未受影响，已请加拿大皇家骑警（RCMP）介入，但没有说明涉及多少客户。12 月，勒索团伙 The Cabal 认领此次攻击，声称拿到 4,760 万行数据库记录；Bell 只表示它认为“一个威胁行为者发布了数据样本”。加拿大隐私专员于 12 月 17 日宣布展开调查。Bell 没有说明“agentic”的依据，其公开通知也没有使用这个词，因此 AI 参与记为 `unverified`。

## 攻击链

```mermaid
flowchart LR
    A["Bell 所称的<br/>“agentic 威胁行为者”<br/>（依据未说明）"]:::entry
    B["11 月 17 日：访问 Bell 部分系统，<br/>包括一个用于订购和<br/>开通电路的系统"]:::step
    C["企业客户数据被外传；<br/>住宅客户联系方式和<br/>账户信息可能受影响"]:::step
    D["Bell 清除入侵者并请 RCMP 介入；<br/>The Cabal 认领攻击；<br/>隐私专员展开调查"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**Bell 如何描述入侵者。** 一名客户向 BleepingComputer 提供了 Bell 信息安全团队的通知，该网站于 11 月 20 日报道了此事。Bell 在答复中称，它“正在调查 11 月 17 日发生的一起网络安全事件，其中一个 agentic 威胁行为者访问了我们的部分系统，包括一个用于订购和开通电路的系统，并外传了部分企业客户数据”，并补充说：“我们目前不知道归因。”11 月 23 日，BetaKit 得到了同样的描述。BleepingComputer 认为这个词暗示使用了 AI 驱动的工具；Bell 没有给出更详细的说明。

**企业客户。** BleepingComputer 看到的通知称，未经授权的一方访问了 Maximo 的一个预生产环境，Bell 用该系统订购和开通网络连接。数据可能包括姓名、职位、公司邮箱、电话号码和办公地址，以及工单标题、部分网络设备或系统的 IP 地址和有限的背景信息。Bell 称该数据集不含凭据、高度敏感的个人信息、PDF 或附件。Bell 向企业客户和加拿大网络安全中心提供了入侵指标，但没有答复 BleepingComputer 索取这些指标的请求。

**住宅及其他客户。** 11 月 23 日，Bell 向客户发送邮件并发布通知，称有人“未经授权访问了 Bell 的一个内部系统”。通知列出姓名、邮寄地址、电话号码、电子邮件地址、账号、产品信息、企业名称（如适用），以及最近一次付款的日期和金额，并称信用卡号和银行账号未受影响。BetaKit 报道，Bell Aliant、Bell MTS、Virgin Plus 和 Lucky Mobile 也受影响。12 月，Bell 称已“直接联系受影响的住宅和企业客户”。

**The Cabal 的认领。** 12 月 11 日，MobileSyrup 援引 X 账户 Dark Web Informer 报道，一周前认领 DoorDash 泄露的 The Cabal 声称，它从 Bell 的 13 个内部来源拿到 4,760 万行数据库记录，其中 436 万行为客户信息，压缩包为 33.4 GB。它还声称有 283 个文件含凭据、私钥和连接字符串，并有 Bell Media 的数据。MobileSyrup 指出，Bell 既没有报告凭据被盗，也没有提到 Bell Media 的数据，而且行数不等于人数。Bell 称它“认为一个威胁行为者发布了非法获取的数据样本”，但没有说是不是 The Cabal。KELA 所转述的该团伙使用 ARTEX 框架的说法，针对的是 DoorDash，不是 Bell。

**应对。** Bell 称它“立即清除了威胁行为者并启动了应急程序”，客户服务未受影响，RCMP 的网络犯罪部门正在调查。隐私专员办公室称，Bell 于 11 月 23 日（入侵发生六天后）向其通报。该办公室于 12 月 17 日宣布自行展开调查，没有提供更多细节。

**尚不清楚的。** Bell 为何称该行为者为“agentic”、用了哪些工具；入侵者如何进入、停留了多久；多少企业和住宅客户受影响；此事是否为 The Cabal 所为、其数字是否属实。

**如何定级。** `incident`：Bell 确认了入侵和数据失窃。`WEAPON`：Bell 将其归因于 agentic 攻击者。`EXFIL`：Bell 称企业客户数据被外传。`real_harm: true`：客户数据被取走，客户已收到通知。评 `high`：只涉及一家公司，但它是加拿大最大的电信运营商之一，多个品牌的企业和住宅客户受影响，且一个网络电路系统被触及；不评 `critical`，因为没有已知的服务中断、支付数据外泄或已确认的滥用。可信度 `A` 依据 Bell 自己的通知和声明。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | Bell：网络安全事件通知（2026-11-23） | <https://www.bell.ca/Residential_services/cybernotice> |
| 2 | BleepingComputer：Bell Canada 称“agentic”黑客窃取企业客户数据（2026-11-20，含 Bell 声明） | <https://www.bleepingcomputer.com/news/security/bell-canada-says-agentic-hacker-stole-enterprise-customer-data/> |
| 3 | BetaKit（2026-11-23，含 Bell 声明） | <https://betakit.com/telecom-giant-bell-says-agentic-threat-actor-accessed-customer-information/> |
| 4 | 加拿大通讯社，经 MoneySense 刊载（2026-11-23） | <https://www.moneysense.ca/news/bell-cyberattack-exposed-customer-information/> |
| 5 | iPhone in Canada：Bell 客户邮件全文（2026-11-24） | <https://www.iphoneincanada.ca/2026/11/24/bell-cybersecurity-incident-full-customer-email/> |
| 6 | MobileSyrup：黑客团伙认领 Bell 数据泄露（2026-12-11，含 Bell 回应） | <https://mobilesyrup.com/2026/12/11/hacker-group-claims-responsibility-bell-data-breach> |
| 7 | 加拿大隐私专员办公室：对 Bell Canada 泄露展开调查（2026-12-17） | <https://www.priv.gc.ca/en/opc-news/news-and-announcements/2026/nr-c_261217/> |
| 8 | KELA：The Cabal 团伙分析（2026-12-22） | <https://www.kelacyber.com/blog/the-cabal-teenage-hackers-ai/> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-11-17`（原始：Bell 所称的入侵日期；2026-11-20 见报，2026-11-23 通知客户，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) [`EXFIL`](../../../../taxonomy/types.md#exfil) |
| 评级 | **高** `high` |
| 可信度 | **A**——Bell 自己的通知及其对 BleepingComputer、BetaKit 和 MobileSyrup 的声明；隐私专员确认收到 Bell 通报并已展开调查 |
| 真实伤害 | 有——Bell 称企业客户数据被外传，并告知客户其联系方式和账户信息可能受影响；人数未公布 |
| AI 参与 | 未经证实 `unverified`——Bell 称入侵者为“agentic 威胁行为者”，但没有给出工具、证据或判断依据 |
| 地区 | 加拿大 |
| 档案 ID | `2026-11-17-bell-canada-agentic-threat-actor` |

<sub>**分类理由：** 一起经公司确认的入侵和数据失窃，受害方将其归因于 agentic 攻击者（`WEAPON` + `EXFIL`），故为 `incident`、`real_harm: true`。评 `high` 而非 `critical`：只涉及一家公司，没有服务中断、支付数据外泄或已确认的滥用。`ai_involvement: unverified`，因为 AI 归因只是一个未加解释的说法，与本档案中 DoorDash、Interac 等受害方的处理一致。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-10-22` [DoorDash 称入侵者借助“自动化 AI 工具”获取用户联系信息及部分骑手配送记录](../2026-10/2026-10-22-doordash-automated-ai-tools-user-data-breach.md)<br>  <sub>由同一团伙 The Cabal 认领，受害方同样归因于 AI 工具而未给出证据</sub>
- `2026-11-23` [Interac 称入侵者借“AI 辅助手段”进入其报告工具，一封保密信函称外泄数据属“个人或敏感信息”](2026-11-23-interac-ai-assisted-reporting-tools-breach.md)<br>  <sub>同一周另一家将泄露归因于 AI 辅助手段的加拿大公司</sub>
- `2026-11-25` [加拿大称疑似使用 AI 工具的攻击者攻破其 NEXCOL 出口许可系统，约 12.5 万份文件受影响](2026-11-25-canada-nexcol-export-permit-breach.md)<br>  <sub>随后一周被攻破的加拿大联邦系统，AI 归因同样有所保留</sub>

---

[← English original](../../../2026-11/2026-11-17-bell-canada-agentic-threat-actor.md) · [2026-11 index](../../../2026-11/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
