---
id: 2026-12-10-doj-emergency-alert-system-artex-breach
lang: zh
source: incidents/2026-12/2026-12-10-doj-emergency-alert-system-artex-breach.md
title: "美国司法部确认一套旧版紧急通知系统遭入侵；Gambit Security 称，ARTEX 日志外泄的攻击者于 12 月 10 日复制了文件并用 AI 研究该系统，司法部未确认这一点"
summary: |
  **美国司法部于 2026 年 12 月 16 日确认，一次网络攻击“影响了一套正在退役的旧系统”，该系统已下线，事件正在调查中；据《福布斯》和 Politico 报道，这套系统是司法部向其工作人员发送紧急通知的服务，入侵是以色列公司 Gambit Security 在攻击者自己的日志中发现的，这些日志暴露在一台运行 ARTEX AI 攻击框架的服务器上。** Gambit 的报告未公开，Politico 拿到了这份报告。报告称，攻击者利用了一个广泛使用的微软平台中的漏洞，用人工智能分析该系统的弱点并寻找其他潜在目标，并于 12 月 10 日复制了文件，包括系统数据库中的文件；该公司称：“我们认为这些数据包括电话号码以及文字通信内容。”一名消息人士对《福布斯》说，有证据表明攻击者窃取了联邦执法人员的数据。研究人员在前一周的周末前后通知了司法部，《福布斯》核实该服务所在的 AWS GovCloud 服务器到 12 月 13 日已下线。司法部没有说明是否有数据被窃、多少人受影响，也没有说明是否发现了使用 AI 的证据。BleepingComputer、The Register 和 Security Affairs 把这起入侵放在 NemesIIS（CVE-2026-142748）利用浪潮中；The Hacker News 指出，具体被利用的漏洞尚未公开确认，也没有公开说法把这起入侵和当周在数十台美国政府服务器上植入 Web shell 的那名攻击者联系起来。SOCRadar 对《福布斯》说，另一伙人曾把同一套通知系统列入目标清单，但没有发起攻击。AI 归因依据的是媒体转述的一份未公开报告，因此 AI 参与记为 `unverified`。
---

# 美国司法部确认一套旧版紧急通知系统遭入侵；Gambit Security 称，ARTEX 日志外泄的攻击者于 12 月 10 日复制了文件并用 AI 研究该系统，司法部未确认这一点

<sub>US Justice Department confirms a breach of a legacy emergency-alert system; Gambit Security says attackers whose ARTEX logs were exposed copied files on 10 December and used AI to study it, which DOJ has not confirmed</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: B](https://img.shields.io/badge/confidence-B-2359A8?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

> [!WARNING]
> **AI 参与未经证实。** 司法部公开表态的内容只有：一次事件“影响了一套正在退役的旧系统”，系统已下线，事件正在调查；The Register 指出，司法部尚未确认有哪些数据被窃（如果有的话），也没有确认是否发现攻击者使用 AI 的证据。关于 ARTEX 和 AI 的一切说法都来自 Gambit Security：其研究员 Eyal Sela 对《福布斯》说，攻击者把日志留在了一台运行 ARTEX 的服务器上；其报告未公开，由 Politico 转述，称攻击者用 AI 分析了该系统的弱点并寻找其他目标。没有公开任何技术证据（日志、指标、框架标记），Gambit 也拒绝点名受害者；把这套系统认定为司法部的系统，依据的是《福布斯》援引的一名匿名消息人士。因此记为 `ai_involvement: unverified`，可信度 `B`。

## 概要

**美国司法部于 2026 年 12 月 16 日确认，一次网络攻击“影响了一套正在退役的旧系统”，该系统已下线，事件正在调查中；据《福布斯》和 Politico 报道，这套系统是司法部向其工作人员发送紧急通知的服务，入侵是以色列公司 Gambit Security 在攻击者自己的日志中发现的，这些日志暴露在一台运行 ARTEX AI 攻击框架的服务器上。** Gambit 的报告未公开，Politico 拿到了这份报告。报告称，攻击者利用了一个广泛使用的微软平台中的漏洞，用人工智能分析该系统的弱点并寻找其他潜在目标，并于 12 月 10 日复制了文件，包括系统数据库中的文件；该公司称：“我们认为这些数据包括电话号码以及文字通信内容。”一名消息人士对《福布斯》说，有证据表明攻击者窃取了联邦执法人员的数据。研究人员在前一周的周末前后通知了司法部，《福布斯》核实该服务所在的 AWS GovCloud 服务器到 12 月 13 日已下线。司法部没有说明是否有数据被窃、多少人受影响，也没有说明是否发现了使用 AI 的证据。BleepingComputer、The Register 和 Security Affairs 把这起入侵放在 NemesIIS（CVE-2026-142748）利用浪潮中；The Hacker News 指出，具体被利用的漏洞尚未公开确认，也没有公开说法把这起入侵和当周在数十台美国政府服务器上植入 Web shell 的那名攻击者联系起来。SOCRadar 对《福布斯》说，另一伙人曾把同一套通知系统列入目标清单，但没有发起攻击。AI 归因依据的是媒体转述的一份未公开报告，因此 AI 参与记为 `unverified`。

## 攻击链

```mermaid
flowchart LR
    A["一个广泛使用的微软平台中的漏洞<br/>（Gambit）；媒体将其与 NemesIIS<br/>挂钩，具体漏洞未公开确认"]:::entry
    B["攻击者在一台运行 ARTEX 的服务器上活动；<br/>据 Gambit，用 AI 分析系统弱点<br/>并寻找其他目标"]:::step
    C["12 月 10 日：复制文件，包括据信存有<br/>员工电话号码和文字通信内容的<br/>数据库中的文件（Gambit）"]:::step
    D["司法部部署在 AWS GovCloud 上的旧版紧急<br/>通知系统下线（12 月 13 日前）；<br/>司法部确认事件，正在调查"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**事件如何曝光。** 《福布斯》于 12 月 16 日报道，在一波针对存在漏洞的微软系统的 AI 驱动攻击中，有一次攻击打中了一套用于向工作人员发送紧急通知的联邦危机通信系统。Gambit Security 的研究人员拒绝点名受影响的部门；一名了解这些攻击的消息人士对《福布斯》说，那是司法部的通知系统，由其首席信息官办公室运营，并且有证据表明黑客窃取了联邦执法人员的数据。Gambit 网络安全研究负责人 Eyal Sela 对《福布斯》说，他是在黑客不慎把日志留在一台运行 ARTEX 的服务器上之后发现这次攻击的，ARTEX 是“一个调用多个 AI 模型来实施网络攻击的工具”。据同一消息人士，研究人员在前一周的周末前后通知了司法部；该服务部署在司法部管理的一台 AWS GovCloud 服务器上，《福布斯》核实该服务器截至 12 月 13 日已下线。

**Gambit 的报告怎么说。** Politico 拿到了这份 Gambit 未公开发布的报告。据 Politico，报告发现黑客利用一个广泛使用的微软平台中的漏洞，攻入了一套在紧急情况下向联邦雇员发送危机通信的系统；他们“用人工智能分析该系统的漏洞并寻找其他潜在目标”，并于 12 月 10 日复制了文件，包括系统数据库中的文件。Gambit 称：“我们认为这些数据包括电话号码以及文字通信内容。”《福布斯》补充说，泄露的记录显示攻击者访问了一些看起来存有政府雇员电话号码和文字通信内容的特定数据库，攻击的严重程度尚不清楚。Gambit 首席战略官 Curtis Simpson 对《福布斯》说，ARTEX 这类工具让几乎任何人都能实施破坏性攻击。Gambit 的公开博客上没有关于这次入侵的文章。

**司法部说了什么。** 在《福布斯》发稿前，一名司法部发言人表示，该部“仍在评估”这一微软漏洞的影响，“正在立即采取措施加以修复，同时不影响运行”。发稿后它表示：“这次事件影响了一套正在退役的旧系统。该系统已下线。事件正在调查中，目前没有需要通报的重大服务中断。”同样的声明也给了《福布斯》、Politico、路透社（据 BleepingComputer 和 The Hacker News 引述）和 The Register。The Register 指出，司法部尚未确认有哪些数据被窃（如果有的话），也没有确认是否发现攻击者使用 AI 的证据；The Hacker News 补充说，司法部没有说明有多少人受影响，也没有说明系统下线期间是否漏发了通知。

**哪个漏洞，哪伙攻击者。** BleepingComputer、The Register 和 Security Affairs 把这起入侵报道为 NemesIIS（CVE-2026-142748）利用浪潮的一部分，这个 ASP.NET 漏洞于 12 月 8 日修复，自 12 月 9 日起遭大规模利用。而据报道，Gambit 自己的措辞只是“一个广泛使用的微软平台中的漏洞”，司法部的第一份声明说的是“这一微软漏洞”，The Hacker News 则写道“这次入侵所用的具体漏洞尚未公开确认”。至于攻击者是否就是那名讲中文的攻击者——其暴露的文件显示 12 月 9 日至 10 日间 81 台美国政府服务器被植入 Web shell（InfraWatch）——The Register 称“仍不清楚”；The Hacker News 指出，InfraWatch 的报告没有点名司法部，也没有公开说法把这起通知系统入侵和那些记录联系起来。微软发言人 Ben Hope 对《福布斯》说，微软看到攻击者使用 ARTEX 等公开可得的 agentic AI 软件“大规模寻找并攻击剩余的存在漏洞的系统”。

**另一伙人。** SOCRadar 对《福布斯》说，另一伙黑客曾把同一套司法部通知系统加入目标清单，但还没有尝试攻击；他们还曾用 ARTEX 试图攻入司法部的一个移民法官招聘网站，结果“没有记录”；SOCRadar 称，在其追踪的活动中没有看到任何司法部系统被成功攻破。司法部没有就这些尝试回复《福布斯》。

**各方说法的出入。** 《福布斯》的图片说明称，司法部向《福布斯》确认其一套旧系统“成为 AI 驱动网络攻击的目标”；而《福布斯》引用的司法部声明并未提到 AI。BleepingComputer 的标题和导语称这次攻击“由 AI 驱动”并利用了 NemesIIS，这种说法超出了司法部声明和据报道的 Gambit 对漏洞的描述。关于谁最先拿到司法部声明，各家说法不一（《福布斯》、Politico、路透社），但声明措辞完全相同。

**如何分级。** `incident`：司法部确认其一套系统发生事件，并已将系统下线。`WEAPON`：发现这次入侵的研究人员称，攻击者从一台装有 ARTEX AI 攻击框架的服务器上发起入侵，并对该系统使用了 AI。`EXFIL`：Gambit 的报告称文件从该系统被复制出去，包括据信存有员工电话号码和消息的数据库中的文件；司法部未确认数据丢失。`real_harm: true`：联邦系统遭确认入侵、不得不下线，且据报有人员数据被复制。`high`：单个联邦系统遭入侵，人员数据可能外泄，但没有确认的多机构影响。可信度 `B`：主流媒体（《福布斯》、Politico）报道，研究人员公开发言，另有司法部声明，但技术报告未公开。`ai_involvement: unverified`，见上方警告。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | 《福布斯》（2026-12-16，当天更新加入司法部声明；经 Wayback Machine 阅读） | <https://www.forbes.com/sites/thomasbrewster/2026/12/16/justice-department-hit-in-massive-ai-powered-cyberattack-wave/> |
| 2 | Politico（2026-12-16；经 Wayback Machine 阅读） | <https://www.politico.com/news/2026/12/16/doj-cyberattack-legacy-system-ai-microsoft-01216051> |
| 3 | BleepingComputer（2026-12-16） | <https://www.bleepingcomputer.com/news/security/us-justice-department-confirms-cyberattack-amid-ai-hacking-wave/> |
| 4 | The Hacker News（2026-12-17） | <https://thehackernews.com/2026/12/hackers-breach-us-justice-department.html> |
| 5 | The Register（2026-12-17；含司法部给 The Register 的声明） | <https://www.theregister.com/security/2026/12/17/us-justice-department-caught-up-in-ai-powered-nemesiis-hacking-spree/5317290> |
| 6 | Security Affairs（2026-12-16） | <https://securityaffairs.com/205755/hacking/ai-powered-attack-reportedly-breached-us-justice-department-exploiting-nemesiis-flaw.html> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-12-10`（原始：2026-12-10 文件被复制（Gambit Security 报告，据 Politico）；Gambit 在 2026-12-07 当周的周末前后通知司法部；服务器到 2026-12-13 已下线（《福布斯》核实）；2026-12-16《福布斯》首发报道，司法部当天确认，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) [`EXFIL`](../../../../taxonomy/types.md#exfil) |
| 评级 | **高** `high` |
| 可信度 | **B**——《福布斯》和 Politico 的报道，Gambit Security 公开发言，另有司法部声明；BleepingComputer、The Hacker News、The Register 和 Security Affairs；Gambit 的报告未公开 |
| 真实伤害 | 有——司法部确认一次事件影响了一套旧系统，该系统现已下线；Gambit 报告称文件从据信存有员工电话号码和消息的数据库中被复制，司法部未确认 |
| AI 参与 | 未经证实 `unverified`——Gambit 称攻击者的日志在一台 ARTEX 服务器上，并称他们用 AI 研究了该系统；司法部未确认使用了 AI，也没有公开的技术证据 |
| 地区 | [美国](../../../../regions/us.md) |
| 档案 ID | `2026-12-10-doj-emergency-alert-system-artex-breach` |

<sub>**分类理由：** 司法部确认的一次针对联邦紧急通知系统的入侵，发现它的研究人员将其归于在 ARTEX 服务器上活动并使用 AI 的攻击者（`WEAPON`），据报文件从其数据库中被复制（`EXFIL`）。评 `high`：涉及单个联邦系统及其员工数据，而非多机构遭入侵。`ai_involvement: unverified`、可信度 `B`，因为有关 AI 和数据窃取的说法依据的是一份未公开报告和媒体报道，而司法部只确认了事件本身。本条与 NemesIIS 相关记录分开，因为所用漏洞和攻击者身份都未公开确定。分级标准见 [severity.md](../../../../taxonomy/severity.md) 和 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-12-09` [NemesIIS：一名讲中文的攻击者暴露的工作文件显示，补丁发布一天之内数十台美国政府服务器被植入 Web shell；InfraWatch 称其几乎可以肯定使用了 ARTEX，SOCRadar 和 Hudson Rock 无法确认所用工具](2026-12-09-artex-nemesiis-us-government-servers.md)<br>  <sub>同一周与 ARTEX 有关、针对美国政府服务器的行动；是否为同一伙攻击者尚不清楚</sub>
- `2026-12-09` [NemesIIS（CVE-2026-142748）：微软和四家安全公司报告，ARTEX AI agent 参与了对一个 ASP.NET 严重漏洞的大规模利用，在入侵后搜寻 machine key 和云端密钥](2026-12-09-nemesiis-artex-agents-aspnet-mass-exploitation.md)<br>  <sub>媒体把这起入侵归入的那波利用浪潮</sub>
- `2026-09-22` [Gambit：三个 AI harness 从在线零售商窃取 60 万条信用卡记录](../2026-09/2026-09-22-gambit-ai-agent-retail-card-theft.md)<br>  <sub>Gambit Security 此前根据攻击者暴露的中转服务器重建的一次行动</sub>
- `2026-11-30` [CISA 称已应对多起攻击者使用 agentic 攻击框架针对美国联邦机构、州与地方政府及关键基础设施的事件](../2026-11/2026-11-30-cisa-agentic-offensive-frameworks-us-incidents.md)<br>  <sub>美国政府就 agentic 框架被用于攻击联邦机构发出的警告</sub>

---

[← English original](../../../2026-12/2026-12-10-doj-emergency-alert-system-artex-breach.md) · [2026-12 index](../../../2026-12/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
