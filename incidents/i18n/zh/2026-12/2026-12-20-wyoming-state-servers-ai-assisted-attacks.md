---
id: 2026-12-20-wyoming-state-servers-ai-assisted-attacks
lang: zh
source: incidents/2026-12/2026-12-20-wyoming-state-servers-ai-assisted-attacks.md
title: "怀俄明州因州政府 Web 服务器遭攻击宣布进入紧急状态：该州技术主管称攻击有 AI 辅助，部分个人信息被取走"
summary: |
  **2026 年 12 月 28 日，怀俄明州州长就当月四起网络事件宣布进入紧急状态，并称“部分个人信息已被取走”。** 该州首席信息官 Jeff Clines 称 12 月 25 日的攻击有 AI 辅助，理由是入侵者行动之快，并称它与 12 月 20 日的攻击非常相似；该州技术机构的发言人此前已表示，初步取证结果显示前一次攻击用到了 AI。两次攻击都针对州政府 Web 服务器，Clines 称攻击者的目标是 machine key。该州认为数据失窃主要与 12 月 25 日有关，但尚未定论。受影响的既有州雇员，也有普通公众；人数和被取走的内容都不清楚。截至 12 月 29 日，州长网站和州务卿办公室部分系统等多项服务仍被列为下线。关于 AI 的说法不涵盖更早的两起事件：12 月 8 日财务系统供应商 CGI 的中断，以及 12 月 9 日 Clines 指为 NemesIIS 的大规模漏洞利用。官方没有公布任何工具、攻击者或技术证据，因此 AI 参与记为 `unverified`。
---

# 怀俄明州因州政府 Web 服务器遭攻击宣布进入紧急状态：该州技术主管称攻击有 AI 辅助，部分个人信息被取走

<sub>Wyoming declares a state of emergency after attacks on state web servers that its technology chief says were AI-assisted; some personal information was taken</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

> [!WARNING]
> **AI 参与未经证实。** 它依据的是州政府的几次表态，都没有公布证据。关于 12 月 20 日的攻击，该州技术机构的发言人告诉 StateScoop，“初步取证结果”表明攻击者用 AI 探测了州政府系统。关于 12 月 25 日的攻击，首席信息官 Jeff Clines 称，州方认为它有 AI 辅助，“because they were in so quickly and looking at things”（因为他们进来得非常快，并且在到处查看）。没有点名任何工具、模型、日志或指标，因此记为 `ai_involvement: unverified`。两次表态都不涵盖 12 月 8 日和 9 日的事件。

## 概要

**2026 年 12 月 28 日，怀俄明州州长就当月四起网络事件宣布进入紧急状态，并称“部分个人信息已被取走”。** 该州首席信息官 Jeff Clines 称 12 月 25 日的攻击有 AI 辅助，理由是入侵者行动之快，并称它与 12 月 20 日的攻击非常相似；该州技术机构的发言人此前已表示，初步取证结果显示前一次攻击用到了 AI。两次攻击都针对州政府 Web 服务器，Clines 称攻击者的目标是 machine key。该州认为数据失窃主要与 12 月 25 日有关，但尚未定论。受影响的既有州雇员，也有普通公众；人数和被取走的内容都不清楚。截至 12 月 29 日，州长网站和州务卿办公室部分系统等多项服务仍被列为下线。关于 AI 的说法不涵盖更早的两起事件：12 月 8 日财务系统供应商 CGI 的中断，以及 12 月 9 日 Clines 指为 NemesIIS 的大规模漏洞利用。官方没有公布任何工具、攻击者或技术证据，因此 AI 参与记为 `unverified`。

## 攻击链

```mermaid
flowchart LR
    A["12 月 8–9 日：CGI 财务系统下线；<br/>NemesIIS 大规模利用波及州服务器<br/>（AI 说法不涵盖这两起）"]:::entry
    B["12 月 20 日：州 Web 服务器遭攻击并被下线；<br/>州方随后称初步结果显示<br/>使用了 AI（未经证实）"]:::step
    C["12 月 25 日 2:00：针对 Web 基础设施的<br/>类似攻击，目标是 machine key；<br/>首席信息官称有 AI 辅助（未经证实）"]:::step
    D["12 月 28 日：确认部分个人信息被取走；<br/>宣布紧急状态；服务在<br/>干净的服务器上重建"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**一份行政令，四起事件。** 州长 Mark Gordon 于 12 月 28 日签署第 2026-13 号行政令，列出四起事件。12 月 8 日前后，该州财务系统供应商 CGI 因数据中心出现可疑活动而下线系统。12 月 9 日前后，该州接到通知，得知“a mass exploitation event through Crowdstrike which affected servers on the state system”（经 Crowdstrike 通报的一起大规模漏洞利用事件，影响了州系统中的服务器）。12 月 20 日和 25 日前后，该州又遭到“exploited web servers and application vulnerabilities”（利用 Web 服务器和应用漏洞）的攻击。行政令本身没有提到 AI，也没有提到数据被窃。Clines 主管该州企业技术服务局（ETS），称 CGI 的中断是完全独立的问题，并称供应商已确认该系统中的怀俄明州数据未受影响。

**AI 说法涵盖哪些攻击。** 只涉及最后两起。12 月 22 日，StateScoop 报道了发言人对 12 月 20 日攻击的说法。在 12 月 28 日的新闻发布会上，Clines 被问到 12 月 25 日的攻击时回答：“it was very sophisticated”（非常复杂），并说“because they were in so quickly and looking at things”，州方认为“this was an AI assisted attack as well”（这同样是一次 AI 辅助的攻击），而且“very similar to the December 20th”（与 12 月 20 日的非常相似）。（发布会引文取自视频的自动字幕，略去了口头填充词。）WyoFile 把这一说法对应到 12 月 25 日；Wyoming Public Media、The Record、BleepingComputer 和 SecurityWeek 则对应到两个日期。Clines 称攻击者试图窃取 machine key，即 Web 服务器用来保护会话数据的密钥；SecurityWeek 指出，官员没有说明是否得手。

**12 月 9 日的事件就是 NemesIIS。** 行政令没有点名漏洞，Clines 点了名：字幕写作“the nemesis attack which was the December 9th”，并说微软 8 日发布补丁，9 日出现大范围利用，攻击针对微软 IIS 服务器、寻找 machine key。这与 [NemesIIS](2026-12-09-nemesiis-artex-agents-aspnet-mass-exploitation.md) 相符。Clines 用它说明如今漏洞被利用得有多快，并没有说当天针对怀俄明州的攻击用了 AI。没有人公布过怀俄明州与[那名工作文件显示在美国政府服务器上植入 Web shell 的攻击者](2026-12-09-artex-nemesiis-us-government-servers.md)之间的关联，州方也没有说明 12 月 20 日和 25 日被利用的是哪些漏洞。

**个人信息是在哪次攻击中被取走的？** 12 月 20 日，州长办公室称“no indication that personal information was taken”（没有迹象表明个人信息被取走）。12 月 28 日，Gordon 说：“Since the first wave of attacks in early December, we can now confirm that some personal information has been taken.”（自 12 月初第一波攻击以来，我们现在可以确认部分个人信息已被取走。）The Record 引用了这句话，没有把失窃对应到某一次攻击；Cowboy State Daily 写的是数据在始于 12 月 8 日的“一系列网络攻击”中被窃。BleepingComputer 称数据是在圣诞节当天的攻击中被窃的。Clines 本人的回答更谨慎：仍在查明，“primarily with the December 25th”（主要与 12 月 25 日有关），要等完整的日志分析。Wyoming Public Media 和 SecurityWeek 就是这样报道的。Clines 称州雇员和普通公众都有人受影响，但不愿给出人数。受影响者将逐一收到通知。

**服务与应对。** 12 月 20 日的攻击后，服务器被断网；Gordon 称 12 月 25 日的攻击发生在凌晨 2 点，“within moments”（片刻之间）就被切断。该州的事件页面在读取时最后更新于 12 月 29 日，列出的受影响服务包括州长网站、卫生部部分系统、劳动力服务，以及州务卿办公室的企业登记系统，并称应用正在干净的服务器上重建。Clines 提醒，网站下线并不等于被攻破。官员称薪资、退休金和失业保险系统未受影响。五名国民警卫队员和约六名美国网络安全机构 CISA 的人员正在协助。州务卿 Chuck Gray 称，其办公室希望在下一周开始时恢复网站。

**尚不清楚的事项。** 攻击者是谁（州副官长 Greg Porter 称现在归因为时过早）、意图何在；Clines 称没有发现勒索软件。此外还不清楚：多少人受影响、哪些数据被取走，machine key 是否被窃，以及除速度和未公布的初步结果之外，AI 判断还依据什么。该州页面称这些活动是“part of a sustained nationwide campaign targeting state web applications”（针对各州 Web 应用的持续性全国攻击行动的一部分），但没有给出证据。

**如何分级。** `incident`：州政府确认其服务器多次遭入侵。`WEAPON`：州方把 12 月下旬的两次攻击归于有 AI 辅助的攻击者，其不确定性见上文。`EXFIL`：州长称个人信息被取走。`real_harm: true`：依据是数据失窃和公共服务中断。评 `high`，与本档案关于各州失业保险系统和希腊的记录一致：受害的是一个州政府，服务中断，而且与希腊不同，有数据被取走，但范围不明。评为 `critical` 的 NemesIIS 记录涉及数十个政府机构。可信度 `A` 依据州政府自己的行政令、发布会和事件页面，并不延伸到 AI 说法。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | 怀俄明州：第 2026-13 号行政令，就多起网络事件宣布紧急状态（2026-12-28 签署，英文） | <https://drive.google.com/file/d/1-USaqCjHEHvn0XQV80s5YldtUjahpDMp/view> |
| 2 | 怀俄明州：紧急状态新闻发布会（2026-12-28；引文取自视频的自动字幕，英文） | <https://www.youtube.com/watch?v=0eOe37ZyGRE> |
| 3 | 怀俄明州企业技术服务局：2026 年网络事件更新（最新一条为 2026-12-29 16:20 MST，英文） | <https://ets.wyo.gov/cybersecurity/2026-cyber-incident-update> |
| 4 | 怀俄明州州长：关于州政府服务器遭网络攻击的通报（2026-12-20，英文） | <https://content.govdelivery.com/accounts/WYGOV/bulletins/43719bf> |
| 5 | StateScoop：Wyoming links weekend cyberattack to AI-assisted exploitation of server vulnerabilities（2026-12-22） | <https://statescoop.com/wyoming-links-weekend-cyberattack-to-ai-assisted-exploitation-of-server-vulnerabilities/> |
| 6 | Wyoming Public Media：Gordon declares state of emergency over cyberattacks（2026-12-28） | <https://www.wyomingpublicmedia.org/politics-government/2026-12-28/gordon-declares-state-of-emergency-over-cyberattacks> |
| 7 | WyoFile：Personal data compromised in recent cyberattacks on Wyoming's state servers（2026-12-28） | <https://wyofile.com/wyoming-governor-readies-national-guard-under-cyberattack-state-of-emergency/> |
| 8 | Cowboy State Daily：Personal Information Stolen In Wyoming Cyberattacks, State Braces For More（2026-12-28） | <https://cowboystatedaily.com/2026/12/28/personal-data-breached-in-wyo-cyber-attacks-national-guard-activates/> |
| 9 | The Record：Wyoming latest state to declare state of emergency after series of cyber intrusions（2026-12-29） | <https://therecord.media/wyoming-state-government-cyberattacks> |
| 10 | BleepingComputer：Wyoming declares state of emergency after flood of cyberattacks（2026-12-29） | <https://www.bleepingcomputer.com/news/security/wyoming-declares-state-of-emergency-after-flood-of-cyberattacks/> |
| 11 | SecurityWeek：Wyoming Becomes Fourth State to Declare Cyber Emergency in December（2026-12-30） | <https://www.securityweek.com/wyoming-becomes-fourth-state-to-declare-cyber-emergency-in-december/> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-12-20` → `2026-12-25`（原始：2026-12-20（周日）凌晨在州 Web 服务器上发现未授权活动；第二次攻击在 2026-12-25 02:00。同一行政令列出但 AI 说法不涵盖的事件：2026-12-08 CGI 中断、2026-12-09 NemesIIS 大规模利用。2026-12-22 报道对第一次攻击的 AI 判断；2026-12-28 宣布紧急状态并确认数据失窃，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) · [`EXFIL`](../../../../taxonomy/types.md#exfil) |
| 评级 | **高** `high` |
| 可信度 | **A**——州长的行政令和通报、州政府新闻发布会及事件页面；Wyoming Public Media、WyoFile、Cowboy State Daily、The Record 和 StateScoop 的自主报道 |
| 真实伤害 | 有——州长确认部分个人信息被取走；多项州在线服务下线数日 |
| AI 参与 | 未经证实 `unverified`——州方称 12 月 20 日和 25 日的攻击有 AI 辅助，依据是初步结果和速度；没有公布工具或证据 |
| 地区 | [美国](../../../../regions/us.md) |
| 档案 ID | `2026-12-20-wyoming-state-servers-ai-assisted-attacks` |

<sub>**分类理由：** 一个州政府确认其 Web 服务器遭攻击，称最后两次有 AI 辅助（`WEAPON`），并称个人信息被取走（`EXFIL`），故为 `incident`、`real_harm: true`。评 `high`：一个州政府受到确认的损害，范围不明。`ai_involvement: unverified`，因为这一说法是官方判断，没有公布任何技术内容。本条的日期取 AI 说法所涵盖的两次攻击；12 月 8 日和 9 日的事件作为背景。分级标准见 [severity.md](../../../../taxonomy/severity.md) 和 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-12-02` [美国至少 17 个州的失业保险系统遭攻击、门户下线；马里兰州就其所称的 AI 驱动网络安全事件宣布进入紧急状态](2026-12-02-us-state-unemployment-systems-ai-driven-attacks.md)<br>  <sub>同月更早的多州攻击浪潮，马里兰、密苏里和堪萨斯因此宣布紧急状态；怀俄明州官员称没有发现关联</sub>
- `2026-12-09` [NemesIIS（CVE-2026-142748）：微软和四家安全公司报告，ARTEX AI agent 参与了对一个 ASP.NET 严重漏洞的大规模利用，在入侵后搜寻 machine key 和云端密钥](2026-12-09-nemesiis-artex-agents-aspnet-mass-exploitation.md)<br>  <sub>怀俄明州首席信息官指明的该州 12 月 9 日事件所属的大规模利用</sub>
- `2026-12-09` [NemesIIS：一名讲中文的攻击者暴露的工作文件显示，补丁发布一天之内数十台美国政府服务器被植入 Web shell；InfraWatch 称其几乎可以肯定使用了 ARTEX，SOCRadar 和 Hudson Rock 无法确认所用工具](2026-12-09-artex-nemesiis-us-government-servers.md)<br>  <sub>一名攻击者利用 NemesIIS 针对美国政府服务器的行动；没有公开信息把怀俄明州与该攻击者联系起来</sub>
- `2026-12-04` [希腊称国家核心数字政务系统遭遇其经历过的最严重攻击之一，部长称入侵尝试的模式与 AI 工具相似](2026-12-04-greece-government-services-ai-assisted-attack.md)<br>  <sub>另一个根据攻击表现推断使用了 AI、但未公布证据的政府</sub>

---

[← English original](../../../2026-12/2026-12-20-wyoming-state-servers-ai-assisted-attacks.md) · [2026-12 index](../../../2026-12/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
