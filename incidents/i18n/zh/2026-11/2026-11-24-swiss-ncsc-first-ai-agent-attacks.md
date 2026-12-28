---
id: 2026-11-24-swiss-ncsc-first-ai-agent-attacks
lang: zh
source: incidents/2026-11/2026-11-24-swiss-ncsc-first-ai-agent-attacks.md
title: "瑞士 NCSC 确认首批成功的 AI agent 网络攻击，包括针对关键基础设施运营方的攻击"
summary: |
  **2026 年 11 月 24 日，瑞士国家网络安全中心（NCSC）表示，已首次收到针对瑞士组织的、有 AI agent 协助实施的网络攻击报告，受影响的有组织以及至少两个行业的关键基础设施运营方。** NCSC 称，在它已知的所有此类攻击中，使用 AI agent 都导致受害方 IT 系统被成功攻陷；攻击者使用的是所谓“agentic 攻击框架”，这类工具能自行搜寻漏洞、选择攻击工具、评估结果并规划下一步。它点名 ARTEX 和 CyberStrikeAI 作为公开可得 agent 的例子，并称这类 agent 的数量自 2026 年 10 月以来几乎翻了一倍。攻击利用的是容易猜到的口令或默认口令，以及面向互联网系统的已知漏洞；防御方一有反应，agent 就换用别的手法。11 月 26 日接受电台采访时，NCSC 主任 Florian Schütz 说，目前已知有 5 起确认案例，其中 3 起针对关键基础设施，没有报告重大中断，背后是谁仍不清楚；SRF 报道称 5 起中有 4 起成功，Keystone-SDA 则报道称，针对关键基础设施的攻击中有两起成功，这与通报的措辞不一致。通报没有点名受害方和行业，也没有公布技术指标。BleepingComputer 报道称，意大利 CSIRT 同一周就大规模 AI agent 攻击战役发出了平行警告。12 月 16 日，NCSC 列出了涉及八个行业的确认案例，AWP 通讯社报道称自 11 月以来已有 29 起确认的攻击；这些攻击没有造成服务中断，但部分案例出现数据外泄，其中包括公民的数据。
---

# 瑞士 NCSC 确认首批成功的 AI agent 网络攻击，包括针对关键基础设施运营方的攻击

<sub>Switzerland's NCSC confirms its first successful AI-agent cyberattacks, including on critical-infrastructure operators</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square)

## 概要

**2026 年 11 月 24 日，瑞士国家网络安全中心（NCSC）表示，已首次收到针对瑞士组织的、有 AI agent 协助实施的网络攻击报告，受影响的有组织以及至少两个行业的关键基础设施运营方。** NCSC 称，在它已知的所有此类攻击中，使用 AI agent 都导致受害方 IT 系统被成功攻陷；攻击者使用的是所谓“agentic 攻击框架”，这类工具能自行搜寻漏洞、选择攻击工具、评估结果并规划下一步。它点名 ARTEX 和 CyberStrikeAI 作为公开可得 agent 的例子，并称这类 agent 的数量自 2026 年 10 月以来几乎翻了一倍。攻击利用的是容易猜到的口令或默认口令，以及面向互联网系统的已知漏洞；防御方一有反应，agent 就换用别的手法。11 月 26 日接受电台采访时，NCSC 主任 Florian Schütz 说，目前已知有 5 起确认案例，其中 3 起针对关键基础设施，没有报告重大中断，背后是谁仍不清楚；SRF 报道称 5 起中有 4 起成功，Keystone-SDA 则报道称，针对关键基础设施的攻击中有两起成功，这与通报的措辞不一致。通报没有点名受害方和行业，也没有公布技术指标。BleepingComputer 报道称，意大利 CSIRT 同一周就大规模 AI agent 攻击战役发出了平行警告。12 月 16 日，NCSC 列出了涉及八个行业的确认案例，AWP 通讯社报道称自 11 月以来已有 29 起确认的攻击；这些攻击没有造成服务中断，但部分案例出现数据外泄，其中包括公民的数据。

## 攻击链

```mermaid
flowchart LR
    A["公开可得的 agentic 框架<br/>（ARTEX、CyberStrikeAI）<br/>被对准瑞士组织"]:::entry
    B["agent 找出弱口令、默认口令<br/>和面向互联网系统的已知漏洞"]:::step
    C["防御一有反应，<br/>agent 就换用别的手法"]:::step
    D["攻击成功；至少两个行业的<br/>关键基础设施运营方受影响"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**NCSC 说了什么。** 在 2026 年 11 月 24 日发布的通报中，NCSC 表示，最近几天它首次收到针对瑞士组织的、借助 AI agent 实施的网络攻击报告。受影响的有各类组织以及至少两个行业的关键基础设施运营方，在 NCSC 已知的所有攻击中，使用 AI agent 都导致受害方 IT 系统被成功攻陷。它称这是威胁格局的转变，预计快速且成功的攻击会增多。

**它如何描述攻击者的工具。** 攻击者用的是所谓“agentic 攻击框架”：这类 AI agent 能自行搜寻漏洞、选择合适的攻击工具、评估结果，并规划和执行下一步。这类 agent 既能用于渗透测试，也能被攻击者利用。它们利用标准口令或容易猜到的口令，以及联网系统里的已知漏洞，所需时间只是人的一小部分，防御一有反应就改用其他已知手法。NCSC 点名 ARTEX 和 CyberStrikeAI 作为可经互联网获取的 agent 的例子，并称其数量自 2026 年 10 月以来几乎翻了一倍。

**后续的采访。** 11 月 26 日，NCSC 主任 Florian Schütz 对瑞士广播电视台表示，已知有 5 起确认案例，其中 3 起针对关键基础设施。Keystone-SDA 据该采访报道，针对关键基础设施的攻击中有两起成功，没有提到重大中断，攻击背后是谁仍不清楚。SRF 自己关于该采访的报道称，5 起中有 4 起系统被成功入侵，受害方还包括自愿上报的中小企业。这两个数字彼此相容，但都与通报中“已知的每起攻击都成功攻陷”的说法不一致；来源并未消除这一差异。

**更新（2026 年 12 月 28 日）：案例增多，且有数据被取走。** 12 月 1 日 SRF 报道，NCSC 确认收到涉及十家机构的 AI agent 攻击报告：六家州级机关（一起成功）、两家金融公司（均未成功）、一家 IT 服务商和一家教育机构（均成功）。位于卢加诺的意大利语区大学（Università della Svizzera italiana）自行公开，称 AI agent 于 11 月中旬利用一款表单制作软件的漏洞取走了约 8,000 名用户的数据。

12 月 16 日，NCSC 公布了更大范围的数字。已确认的案例涉及公共行政、教育、IT 服务、物流、能源、金融与保险、电信和交通。关键基础设施运营方的法定上报从每月约 40 起增至 11 月的 82 起，12 月前两周已达 101 起，其中至少一部分确认使用了 AI agent。已知攻击均未造成停摆，只有在系统被预防性下线时才出现中断；但部分案例出现数据外泄，其中包括公民的数据。NCSC 在分析 AI agent 使用的基础设施时，还发现了 1,000 多起由 AI agent 实施的事件的迹象，其中一些有数据被盗，并通知了 17 家受影响的瑞士企业。AWP 通讯社报道同一场媒体会时给出的数字是：自 11 月以来有 29 起确认的 AI agent 攻击；并援引 NCSC 的 Roman Hüssy 称，这些攻击尚非完全自主，背后仍有人在操作。

**一台暴露的服务器。** 12 月 17 日，安全公司 Security Joes 介绍了它在 12 月 5 日发现的一台暴露在互联网上的 ARTEX 服务器。其中 11 月 12 日编辑过的文件评估了接管一家瑞士电信运营商和一家云服务商账户的途径，一个范围文件把这两家与其他瑞士服务商并列。该范围文件称这是获授权的研究，Security Joes 无法证实这一点。该公司称“没有独立证据确认这两家机构中的任何一家被成功攻陷”，并以中到高的把握评估操作者讲俄语、位于俄罗斯。它已将该服务器上报 NCSC。没有来源把它与 NCSC 的某个具体案例联系起来。

**没有公布的部分。** 通报没有点名受影响的组织或行业；除卢加诺的大学外，没有受害方身份公开。12 月的数字没有说明有多少人的数据被取走。NCSC 也没有解释如何得出“使用了 AI agent”的结论，或这些活动的自主程度如何。它称 NCSC 会向关键基础设施运营方共享技术指标，公开文本中没有这些指标。NCSC 没有点名攻击者。

**意大利的警告。** 在 11 月 25 日报道瑞士通报的 BleepingComputer 称，意大利国家 CSIRT 同一周发出了平行警告，涉及针对暴露端点的大规模自主 AI agent 战役，其中一例是由一个协调者指挥五个 agent；两家机构共同列出了四个框架：ARTEX、CyberStrikeAI、DeepSeek Harness - Red Team 和 PentAGI。本条记录没有读过意大利方面的原页面，这一部分只依据 BleepingComputer。

**如何定级。** `incident`：政府机构确认真实、成功的攻击，目标是真实组织，包括关键基础设施运营方。`WEAPON`：攻击者故意把 agent 框架当作工具。`real_harm: true`：该机构称受害方系统被攻陷。评 `high`，于 2026 年 12 月 28 日由 `medium` 上调：最初的评级依据的是一份没有说明影响的汇总性陈述，而 NCSC 现已确认八个行业的案例以及包括公民数据在内的数据外泄。未评 `critical`，因为数据量没有公布，也没有造成停摆。`confidence: A` 针对的是 NCSC 通报本身作为该说法的一手来源；“AI 归因”缺乏公开依据、首批攻击中成功数量的说法不一致，均如上所述照实写明，没有强行消解。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | 瑞士国家网络安全中心（NCSC）：AI agent：瑞士首批确认案例（2026-11-24） | <https://www.bacs.admin.ch/en/26-ki-agenten-1-en> |
| 2 | BleepingComputer（同时报道意大利 CSIRT 的警告） | <https://www.bleepingcomputer.com/news/security/italy-and-switzerland-warn-of-autonomous-ai-driven-cyberattacks/> |
| 3 | Nau.ch / Keystone-SDA（2026-11-26，德文） | <https://www.nau.ch/politik/bundeshaus/erste-cyberangriffe-auf-kritische-infrastruktur-mit-ki-agenten-67207328> |
| 4 | SRF：五起确认案例，其中四起成功（2026-11-26，德语） | <https://www.srf.ch/news/schweiz/fuenf-bestaetigte-faelle-erstmals-cyberangriffe-mit-ki-agenten-in-der-schweiz> |
| 5 | SRF：十起通报案例，包括卢加诺的大学（2026-12-01，德语） | <https://srf.ch/news/wirtschaft/cyberangriffe-zehn-gemeldete-faelle-ki-hackt-sich-in-schweizer-systeme> |
| 6 | 瑞士 NCSC 新闻稿：AI agent 正在改变网络威胁态势（2026-12-16，德语） | <https://www.admin.ch/de/newnsb/e49tO-t4z6Nk> |
| 7 | cash.ch / AWP：11 月以来 29 起确认的 AI agent 攻击（2026-12-16，德语） | <https://www.cash.ch/news/ki-agenten-verscharfen-cyberbedrohung-in-der-schweiz-massiv-993308> |
| 8 | Security Joes：一台暴露的 ARTEX 服务器及其瑞士目标（2026-12-17） | <https://www.securityjoes.com/blog/linking-a-russian-speaking-artex-operator-to-targeted-swiss-critical-infrastructure-attacks> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-11-24`（原始：2026-11-24 瑞士 NCSC 通报；攻击发生于“最近几天”；NCSC 主任 2026-11-26 接受电台采访；NCSC 后续数字发布于 2026-12-16，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) |
| 评级 | **高** `high` |
| 可信度 | **A**——NCSC 自己的通报是一手来源；BleepingComputer 与 Keystone-SDA 据此及主任采访报道；NCSC 12 月 16 日新闻稿和 SRF 补充了后续数字；NCSC 没有点名受害方，也没有公布指标 |
| 真实伤害 | 有——该机构称受害方的 IT 系统被成功攻陷，包括关键基础设施运营方，截至 12 月 16 日涉及八个行业；部分案例数据外泄，其中包括公民的数据；未造成停摆 |
| AI 参与 | 已确认 `confirmed`——由 NCSC 断言，它没有解释如何判断使用了 AI agent，也没有说明这些活动的自主程度 |
| 地区 | [欧洲](../../../../regions/eu.md) |
| 档案 ID | `2026-11-24-swiss-ncsc-first-ai-agent-attacks` |

<sub>**分类理由：** 政府机构确认真实、成功的攻击，攻击者故意使用 agent 框架（`WEAPON`），故为 `incident`、`real_harm: true`。评 `high`（2026 年 12 月 28 日由 `medium` 上调）：八个行业（含关键基础设施）有确认案例，并有包括公民数据在内的数据外泄，但数据量未公布，也未造成停摆。`confidence: A` 针对该机构的通报本身；AI 归因缺乏公开依据、成功攻击数量说法不一，均已标注而未强行消解。 分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-10-15` [印度 CERT-In 发布关键通报：AI agent 触达印度组织的生产系统](../2026-10/2026-10-15-cert-in-ai-agents-attack-vectors.md)<br>  <sub>更早的一份国家级 CERT 通报：AI agent 触达生产系统</sub>
- `2026-09-14` [西班牙 AEPD 收到首例 AI agent 自主实施的数据泄露申报](../2026-09/2026-09-14-spain-aepd-agent-breach.md)<br>  <sub>欧洲另一起监管机构可见、由 agent 完成入侵的案例</sub>
- `2026-11-05` [“自动驾驶式黑客”：Check Point 还原 ARTEX 网络犯罪战役](2026-11-05-artex-hacking-on-autopilot-cybercrime.md)<br>  <sub>NCSC 点名的两个框架之一背后的研究</sub>

---

[← English original](../../../2026-11/2026-11-24-swiss-ncsc-first-ai-agent-attacks.md) · [2026-11 index](../../../2026-11/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
