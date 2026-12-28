---
id: 2026-07-30-hunt-io-ai-agents-aerospace-defense-suppliers
lang: zh
source: incidents/2026-07/2026-07-30-hunt-io-ai-agents-aerospace-defense-suppliers.md
title: "Hunt.io：暴露的攻击者服务器显示，AI agent 正按名单逐一处理 130 家美欧航空航天与国防机构；多数只是瞄准，但操作者的报告称拿到了 138 台 Artifactory 服务器的管理员权限"
summary: |
  **2026 年 12 月 21 日，Hunt.io 披露了四台暴露在外的攻击者服务器，内有近 3 万个文件；AI agent 在这些服务器上承担了一场黑客行动的大部分工作，目标是美国和欧洲的航空航天、国防与科研机构。** 瞄准：操作者的 ARTEX 报告列出 130 家机构，其中 42 家被测试，26 家有发现。自称的战果：针对国防供应商的两项远程代码执行“证明”，依据只是一次无害的算术测试。入侵：7 月 30 日至 31 日对 JFrog Artifactory 服务器的扫荡中，操作者的报告称在 320 台中拿到 138 台的管理员权限，原始输出显示在其中数十台上执行了命令，有一台属于一家欧洲航空航天制造商；这次扫荡涉及许多行业。另一个漏洞利用工具记录了 6,225 台主机，其中 386 台能对应到真实的利用任务。还有脚本瞄准一家美国国防承包商的内部 AI 助手，没有证据显示其聊天内容被访问。这些 agent 使用 DeepSeek 和 Grok 模型；目标由人选定，模型拒绝时也由人推翻。Hunt.io 没有公布被入侵机构的名称，也没有指认攻击者。媒体报道均以其报告为依据。
---

# Hunt.io：暴露的攻击者服务器显示，AI agent 正按名单逐一处理 130 家美欧航空航天与国防机构；多数只是瞄准，但操作者的报告称拿到了 138 台 Artifactory 服务器的管理员权限

<sub>Hunt.io: exposed attacker servers show AI agents working through a list of 130 US and European aerospace and defence organisations; most of it is targeting, but the operator's report counts admin access on 138 Artifactory servers</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: B](https://img.shields.io/badge/confidence-B-2359A8?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square)

## 概要

**2026 年 12 月 21 日，Hunt.io 披露了四台暴露在外的攻击者服务器，内有近 3 万个文件；AI agent 在这些服务器上承担了一场黑客行动的大部分工作，目标是美国和欧洲的航空航天、国防与科研机构。** 瞄准：操作者的 ARTEX 报告列出 130 家机构，其中 42 家被测试，26 家有发现。自称的战果：针对国防供应商的两项远程代码执行“证明”，依据只是一次无害的算术测试。入侵：7 月 30 日至 31 日对 JFrog Artifactory 服务器的扫荡中，操作者的报告称在 320 台中拿到 138 台的管理员权限，原始输出显示在其中数十台上执行了命令，有一台属于一家欧洲航空航天制造商；这次扫荡涉及许多行业。另一个漏洞利用工具记录了 6,225 台主机，其中 386 台能对应到真实的利用任务。还有脚本瞄准一家美国国防承包商的内部 AI 助手，没有证据显示其聊天内容被访问。这些 agent 使用 DeepSeek 和 Grok 模型；目标由人选定，模型拒绝时也由人推翻。Hunt.io 没有公布被入侵机构的名称，也没有指认攻击者。媒体报道均以其报告为依据。

## 攻击链

```mermaid
flowchart LR
    A["操作者载入目标清单：130 家航空航天与<br/>国防机构、约 320 台 Artifactory 服务器、<br/>美国实验室的 Web 资产"]:::entry
    B["基于 DeepSeek 和 Grok 的 Hermes 与 ARTEX<br/>agent 扫描、排序、测试并安排下一轮；<br/>模型拒绝时由人推翻"]:::step
    C["一个设为无需批准即可出击的工具<br/>记录了 6,225 台主机；<br/>386 台对应真实任务"]:::step
    D["操作者报告：138 台 Artifactory 服务器的<br/>管理员权限；原始输出显示在数十台上执行命令；<br/>未公布受害方名称"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**发现了什么。** 2026 年 10 月中旬至 11 月下旬，Hunt.io 的扫描发现了四台目录对外开放的服务器，分别托管在香港、洛杉矶、多伦多和达拉斯。它认为这些服务器“likely one operator or a linked group, although the files contain no direct link between the servers”（很可能属于同一操作者或相互关联的团伙，尽管文件中没有服务器之间的直接联系）。四台服务器上都有操作者自制的简体中文材料；Hunt.io 只把这当作背景信息，没有把活动归于任何团伙或国家。它事先把报告副本交给 CISA 和有关国家的 CERT，并推迟发布，留出修复时间。

**瞄准与测试。** ARTEX 自己的报告统计了 130 家机构，42 家被测试，26 家有发现（3 个严重、45 个高危、64 个中危）。Hunt.io 写道：“Those are the operator's figures”（这些是操作者的数字）。11 月 19 日对八个暂停任务的复盘记录显示，没有达成任何目标。另外，8 月 4 日，由 Hermes agent 维护的一条脚本流水线用 85 分钟处理了一家为国防项目服务的网络测试与测量公司，列出 457 项 Web 资产和 120 条扫描结果，其中 110 条只是信息性的。它收集到的员工邮箱和泄露凭据来自公开来源和商业泄露数据服务，并非入侵所得。Hunt.io 点名的公司，包括 QinetiQ、Foster-Miller 和 RTX，“appear only as targets”（仅作为目标出现）。

**操作者自称的战果。** 两家供应商，一家生产国防配件，一家生产连接器，被记为远程代码执行成功。证据是上传的一个 PHP 文件对 3x3 返回了 9。对第一家，操作者承认没有保存完整的请求和响应，原节点也已重建。对第二家，没有显示能进入内部网络。11 月 26 日的一份备忘还声称对四家机构取得了未授权访问或接管，Hunt.io 隐去了它们的名称。

**哪些确实被入侵。** Hunt.io 写道：“Much of what we found is targeting, but some of it is confirmed compromise, from exposed data and unauthorized uploads to admin access on 138 Artifactory servers”（我们发现的大多是瞄准，但有一部分是确认的入侵，从数据暴露、未授权上传到 138 台 Artifactory 服务器的管理员权限）。320 台中 138 台这一数字出自操作者的报告；原始输出记录了在其中数十台上执行的命令。属于欧洲航空航天制造商的那一台，只是跨多个行业、数百行名单中的一行，并非专门选定的目标。Hunt.io 没有说明利用了哪个漏洞，也没有说明是否有软件包被改动。在另一个工具 cve-ops 的台账中，6,225 台主机里有 386 台带有 CVE 和任务编号。在其中一张 CVE 卡片上，137 次命中里有 129 次其实是同一片蜜罐。

**agent 做了什么，人做了什么。** Hermes 服务器通过 Claude Code 客户端运行 agent，后端接的是 DeepSeek 和 Grok 模型；Hunt.io 没有发现 Anthropic 的模型参与其中的证据。ARTEX 运行在 DeepSeek 上。cve-ops 被设为无需批准即可出击。Hunt.io 把 Artifactory 扫荡归在 Hermes 服务器名下，但没有说明哪些步骤由 agent 决定；SecurityWeek 则更直接地写成是 agent 测试了这些服务器。目标和范围由人提供。对于模型的拒绝，Hunt.io 的引言说此人“at least once”（至少一次）推翻，正文则说“on several occasions”（多次），例如 8 月 3 日针对一台英国大学主机。后来的指令文件告诉 agent“拒单 = 流程故障”，但九份持久化结果中仍有四份以拒绝告终。Hunt.io 的结论是“operator-driven automation rather than a fully autonomous system”（由操作者驱动的自动化，而不是完全自主的系统）。

**以 AI 系统为目标。** 其中一台服务器存有十一个探测脚本，瞄准一家美国大型国防承包商的内部 AI 助手，另有一份登录界面的录制文件。Hunt.io 没有发现登录成功或访问对话的迹象，也无法证明所有脚本都运行过或由 agent 指挥。对约 3,500 台主机的 AI 平台扫描找到两处真实的 Open WebUI，都在同一家美国国家实验室；Hunt.io 称这属于侦察，不是入侵。

**日期、来源与未决问题。** 本条日期定为 7 月 30 日，因为 Artifactory 扫荡的输出带有这一日期，也是报告中最明确的入侵，尽管那次扫荡并不专门针对国防行业。首次有日期的、针对国防项目供应商的运行是 8 月 4 日；ARTEX 名单没有起始日期。所有内容都依据 Hunt.io 对文件的解读。The Record、SecurityWeek、Security Affairs 和 iThome 没有增加自己的发现；iThome 指出，ARTEX 的发现没有与相关机构核对。报道中没有受影响机构、JFrog 或 CISA 的回应。从 Artifactory 服务器上拿走了什么，尚不清楚。两天后，SOCRadar 报告称，一名使用中文的操作者在 11 月 18 日至 26 日用 ARTEX agent 攻击美国国防供应商和智库，时间与这里的 ARTEX 文件接近。SOCRadar 的公开页面没有给出可供比对的服务器地址（其完整报告未能读到），双方也没有互相提及，是否为同一操作者尚无定论。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | Hunt.io：AI agent 瞄准 130 多家美欧航空航天与国防供应商（2026-12-21） | <https://hunt.io/blog/ai-agents-targeting-aerospace-defense-suppliers> |
| 2 | The Record：针对美欧国防工业的黑客行动使用了 AI agent（2026-12-22） | <https://therecord.media/ai-agents-in-hacking-campaign-targeting-defense-companies> |
| 3 | SecurityWeek：AI 辅助的行动瞄准美欧航空航天与国防企业（2026-12-23） | <https://www.securityweek.com/ai-assisted-campaign-targets-aerospace-and-defense-firms-in-us-europe/> |
| 4 | Security Affairs：AI agent 在黑客行动中瞄准 130 多家国防与航空航天机构（2026-12-22） | <https://securityaffairs.com/206169/hacking/ai-agents-target-over-130-defense-and-aerospace-organizations-in-hacking-campaign.html> |
| 5 | iThome（台湾）：美歐逾130家航太國防供應鏈遭鎖定，駭客透過AI大規模掃描JFrog Artifactory伺服器（2026-12-24） | <https://www.ithome.com.tw/news/181637> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-07-30` → `2026-11-26`（原始：2026-07-30→2026-11-26（7 月 30 日至 31 日：Artifactory 扫荡的输出文件日期，是 Hunt.io 报告中最早有日期的活动，也是最明确的入侵；8 月 4 日：对一家国防项目供应商跑完流水线；10 月 19 日至 11 月 20 日：漏洞利用台账；11 月 26 日：操作者最后一份备忘；服务器于 10 月中旬至 11 月下旬被发现；报告发布于 2026-12-21），精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) |
| 评级 | **高** `high` |
| 可信度 | **B**——一家研究公司对攻击者自有文件的详细分析；The Record、SecurityWeek、Security Affairs 和 iThome 据此报道，没有自己的发现，也没有受害方证实任何内容 |
| 真实伤害 | 有——Hunt.io 报告了确认的入侵：原始输出显示在数十台 Artifactory 服务器上执行了命令，其中一台属于一家欧洲航空航天制造商。138 台的总数出自操作者的报告；拿走了什么尚不清楚 |
| AI 参与 | 已确认 `confirmed`——Hunt.io 恢复的会话日志、agent 配置和指令文件显示，Hermes 与 ARTEX agent 运行在 DeepSeek 和 Grok 模型上；Artifactory 扫荡有多少由 agent 决定，没有说明 |
| 地区 | [美国](../../../../regions/us.md) · [欧洲](../../../../regions/eu.md) |
| 档案 ID | `2026-07-30-hunt-io-ai-agents-aerospace-defense-suppliers` |

<sub>**分类理由：** 人类操作者把 agent 当作攻击工具（`WEAPON`），真实服务器被侵入，故为 `incident`、`real_harm: true`。不标 `CRED`：文件中的泄露凭据来自商业泄露数据服务，没有显示从受害方窃取。不标 `EXFIL`：没有数据离开受害方的记录。评 `high` 而非 `critical`：被侵入的服务器数量虽多，但总数是操作者自己的统计，没有具名受害方，没有描述损失，而且针对国防行业的活动大多是瞄准或测试。地区取 `US` 与 `EU`，依据的是目标名单；多数 Artifactory 服务器的所在地没有说明。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-07-30` [Hermes Agent 无人值守模式攻击泰国财政部](2026-07-30-hermes-agent-thailand-finance-ministry.md)<br>  <sub>Hunt.io 更早披露的同一开源 agent 的案例，同样由攻击者暴露的目录还原；没有说是同一操作者</sub>
- `2026-10-29` [CrowdStrike：中国关联团伙 VAPOR PANDA 用 ARTEX agent 在 11 天内攻击 200 多家机构，9 家确认进入后渗透阶段；到 12 月，被瞄准的机构增至近 60 个国家和地区的约 290 家](../2026-10/2026-10-29-vapor-panda-artex-global-espionage-campaign.md)<br>  <sub>ARTEX 搭配 DeepSeek 攻击一长串目标，其中包括国防机构；那里的后渗透活动由厂商确认</sub>
- `2026-11-15` [SOCRadar：ARTEX agent 攻击或探测了 51 家美国政府机构，其中确认被攻破的很少；它们在三家国防供应商执行了代码，并冒充空军上校在五角大楼的软件平台上注册](../2026-11/2026-11-15-socradar-artex-us-government-defense-suppliers.md)<br>  <sub>两天后的另一份报告，涉及 11 月同一时期针对美国国防供应商的 ARTEX agent；没有来源把两者联系起来</sub>
- `2026-07-30` [Unit 42：中文使用者的自主攻击战役](2026-07-30-unit42-chinese-speaking-autonomous-campaigns.md)<br>  <sub>Hermes 搭配 DeepSeek 攻击数百个目标，尝试与得手之间同样差距很大</sub>

---

[← English original](../../../2026-07/2026-07-30-hunt-io-ai-agents-aerospace-defense-suppliers.md) · [2026-07 index](../../../2026-07/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
