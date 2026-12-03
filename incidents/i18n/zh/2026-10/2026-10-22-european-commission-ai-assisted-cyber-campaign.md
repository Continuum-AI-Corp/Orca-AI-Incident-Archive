---
id: 2026-10-22-european-commission-ai-assisted-cyber-campaign
lang: zh
source: incidents/2026-10/2026-10-22-european-commission-ai-assisted-cyber-campaign.md
title: "欧盟委员会确认遭 AI 辅助网络攻击：多个应用下线，EU Academy 用户数据泄露"
summary: |
  **2026 年 11 月 19 日，欧盟委员会确认遭到一场网络攻击活动，该活动于 10 月 22 日首次被发现、10 月 26 日得到确认；委员会发言人 Thomas Regnier 表示，“根据我们的调查，可以确认这是一场由 AI 生成的网络攻击活动”，使用的是“一款公开可得的 AI 工具”。** 作为防护措施，委员会临时下线了多个应用，截至 11 月 19 日大部分已恢复；委员会称正与 CERT-EU 和欧洲数据保护监督官（EDPS）保持密切联系，没有发现影响委员会全体员工的数据泄露证据，也不知道有任何勒索要求。这一确认是在 Politico 当天的报道之后作出的；据 SecurityWeek 和 Infosecurity Magazine 转述，Politico 称人事平台 Sysper、医疗报销系统和翻译系统受到干扰，并称攻击使用了 ARTEX 工具，委员会则没有点名工具。11 月 23 日，Regnier 表示 EU Academy 学习平台受到影响，这场攻击“导致 EU Academy 用户的个人数据泄露”，包括外部用户的姓名和电子邮件地址；平台的公开访问已被关闭，用户是通过网站上的通告而非逐一通知获悉的，EDPS 已获通报，泄露规模仍在调查。尚未作出攻击者归属。
---

# 欧盟委员会确认遭 AI 辅助网络攻击：多个应用下线，EU Academy 用户数据泄露

<sub>European Commission confirms an AI-assisted cyber campaign that took applications offline and leaked EU Academy users' data</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

## 概要

**2026 年 11 月 19 日，欧盟委员会确认遭到一场网络攻击活动，该活动于 10 月 22 日首次被发现、10 月 26 日得到确认；委员会发言人 Thomas Regnier 表示，“根据我们的调查，可以确认这是一场由 AI 生成的网络攻击活动”，使用的是“一款公开可得的 AI 工具”。** 作为防护措施，委员会临时下线了多个应用，截至 11 月 19 日大部分已恢复；委员会称正与 CERT-EU 和欧洲数据保护监督官（EDPS）保持密切联系，没有发现影响委员会全体员工的数据泄露证据，也不知道有任何勒索要求。这一确认是在 Politico 当天的报道之后作出的；据 SecurityWeek 和 Infosecurity Magazine 转述，Politico 称人事平台 Sysper、医疗报销系统和翻译系统受到干扰，并称攻击使用了 ARTEX 工具，委员会则没有点名工具。11 月 23 日，Regnier 表示 EU Academy 学习平台受到影响，这场攻击“导致 EU Academy 用户的个人数据泄露”，包括外部用户的姓名和电子邮件地址；平台的公开访问已被关闭，用户是通过网站上的通告而非逐一通知获悉的，EDPS 已获通报，泄露规模仍在调查。尚未作出攻击者归属。

## 攻击链

```mermaid
flowchart LR
    A["据委员会称，一场使用<br/>公开可得 AI 工具的网络攻击活动"]:::entry
    B["10 月 22 日发现，10 月 26 日确认；<br/>是一系列事件"]:::step
    C["出于预防下线多个应用；<br/>到 11 月 19 日大部分恢复"]:::step
    D["EU Academy 受影响：外部用户的<br/>姓名和电子邮件地址泄露；<br/>平台访问被关闭"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**11 月 19 日的发布会。** 在委员会午间发布会上被问及 Politico 的报道时，发言人 Thomas Regnier 表示，委员会“最近已针对一场被发现的网络攻击活动采取了必要措施。作为防护和预防措施，我们临时下线了多个应用，其中大部分此后已恢复。”他说，事件“于 10 月 22 日被发现，经初步调查于 10 月 26 日得到确认”，委员会与 CERT-EU 和 EDPS 保持密切联系，“我们没有发现任何影响委员会全体员工的数据泄露证据”。他表示不知道有任何勒索要求，并拒绝谈论攻击者归属或目的。被问到是否使用了 AI 工具时，他说：“根据我们的调查，可以确认这是一场由 AI 生成的网络攻击活动。是的，确实如此。也就是滥用了一款 AI 工具”，随后又说“这是一款公开可得的 AI 工具”，“我们可以确认这是用 AI 工具做的。”他称这是“一场攻击活动，所以是一系列事件”，并拒绝评价其规模。

**媒体报道了什么。** SecurityWeek 和 Infosecurity Magazine 转述 Politico 的报道称，这次攻击可能导致大量数据被窃、造成持续十余天的中断，影响了人事平台 Sysper、医疗报销系统 MyPMO 和翻译系统，并使用了 ARTEX AI 渗透测试工具。本条记录无法读取 Politico 原文，委员会也没有确认受影响的系统或点名 ARTEX。Infosecurity 还引述委员会的一份声明，称攻击针对的是“个别系统”。SecurityWeek 指出，约两周前 CERT-EU 曾警告有威胁行为者利用 ARTEX 攻击其服务对象。

**EU Academy 数据泄露。** 在 11 月 23 日的发布会上，Regnier 表示：“我们可以确认，EU Academy 平台受到了针对委员会的这场网络攻击活动的影响。这导致了 EU Academy 用户的个人数据泄露。”他说，受影响的是该平台的外部用户（该平台提供欧盟政策课程），已确认泄露的数据包括姓名和电子邮件地址；平台的公开访问已被关闭，用户是通过 EU Academy 网站上的一则通用通告而非逐个发邮件得知的；EDPS 已获通报，确切规模仍在调查。The Register 补充称，EDPS 确认已“分阶段获得告知和通报”；另一则通告称，平台将于 2026 年 11 月 11 日至 2027 年 1 月 14 日下线重建，所有用户须重新注册。

**如何定级。** `incident`：一个欧盟机构确认其系统遭到真实的网络攻击活动，并有个人数据泄露。`WEAPON`：委员会称该活动使用了一款公开可得的 AI 工具。`EXFIL`：EU Academy 用户的个人数据（包括姓名和电子邮件地址）泄露。`real_harm: true`。评 `high` 而非 `critical`：已确认的数据损失是外部平台用户的姓名和电子邮件地址，没有发现波及全体员工的泄露，大部分应用已恢复；规模仍在调查。`confidence: A` 针对委员会自己的发布会录像中发言人的陈述。`ai_involvement: confirmed`，因为受害机构在调查后表示该活动使用了 AI 工具；它没有解释如何得出这一结论，也没有点名工具。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | 欧盟委员会视听服务：2026-11-19 午间发布会，“针对欧盟委员会的网络攻击活动：问答”（I-298222，附文字记录） | <https://audiovisual.ec.europa.eu/en/media/video/I-298222> |
| 2 | 欧盟委员会视听服务：2026-11-23 午间发布会，EU Academy 数据泄露（I-298395，附文字记录） | <https://audiovisual.ec.europa.eu/en/media/video/I-298395> |
| 3 | SecurityWeek（2026-11-20） | <https://www.securityweek.com/european-commission-confirms-ai-assisted-cyberattack-disrupted-services/> |
| 4 | Infosecurity Magazine（2026-11-19） | <https://www.infosecurity-magazine.com/news/commission-ai-attack-systems/> |
| 5 | The Register（2026-11-24，EU Academy 数据与 EDPS 回应） | <https://www.theregister.com/cyber-crime/2026/11/24/european-commission-confirms-personal-data-stolen-in-ai-assisted-cyberattack/5311834> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-10-22`（原始：2026-10-22 发现，2026-10-26 确认；2026-11-19 公开确认；2026-11-23 确认 EU Academy 数据泄露，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) [`EXFIL`](../../../../taxonomy/types.md#exfil) |
| 评级 | **高** `high` |
| 可信度 | **A**——委员会自己的发布会录像中发言人的陈述；SecurityWeek、Infosecurity Magazine 与 The Register 据此报道 |
| 真实伤害 | 有——多个应用下线；EU Academy 用户的姓名和电子邮件地址泄露；平台访问被关闭 |
| AI 参与 | 已确认 `confirmed`——委员会在调查后作出陈述（“一款公开可得的” AI 工具）；没有点名工具，也没有解释依据 |
| 地区 | [欧洲](../../../../regions/eu.md) |
| 档案 ID | `2026-10-22-european-commission-ai-assisted-cyber-campaign` |

<sub>**分类理由：** 一个欧盟机构确认遭到一场真实的网络攻击活动，按其自述使用了 AI 工具（`WEAPON`），并导致用户个人数据泄露（`EXFIL`），故为 `incident`、`real_harm: true`。评 `high`：目前确认的损失限于外部用户的姓名和电子邮件地址，没有发现波及全体员工的泄露，大部分应用已恢复。`ai_involvement: confirmed` 依据的是该机构调查后的陈述；未点名的工具与 Politico 的 ARTEX 说法分开记录。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-11-24` [瑞士 NCSC 确认首批成功的 AI agent 网络攻击，包括针对关键基础设施运营方的攻击](../2026-11/2026-11-24-swiss-ncsc-first-ai-agent-attacks.md)<br>  <sub>同月另一个确认 AI agent 攻击得手的欧洲公共机构</sub>
- `2026-11-25` [加拿大称疑似使用 AI 工具的攻击者攻破其 NEXCOL 出口许可系统，约 12.5 万份文件受影响](../2026-11/2026-11-25-canada-nexcol-export-permit-breach.md)<br>  <sub>一个月后另一国政府遭入侵，同样被归因于 AI 赋能工具</sub>
- `2026-11-05` ["自动驾驶式黑客"：Check Point 从缴获的操作者控制台还原 ARTEX 网络犯罪战役](../2026-11/2026-11-05-artex-hacking-on-autopilot-cybercrime.md)<br>  <sub>关于 Politico 所称被使用之框架的研究</sub>

---

[← English original](../../../2026-10/2026-10-22-european-commission-ai-assisted-cyber-campaign.md) · [2026-10 index](../../../2026-10/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
