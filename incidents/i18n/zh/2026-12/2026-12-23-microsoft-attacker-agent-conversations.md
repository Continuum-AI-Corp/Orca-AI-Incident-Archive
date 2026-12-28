---
id: 2026-12-23-microsoft-attacker-agent-conversations
lang: zh
source: incidents/2026-12/2026-12-23-microsoft-attacker-agent-conversations.md
title: "微软在数百台暴露的服务器上读到攻击者与其 AI agent 的对话：一套 CyberStrikeAI 只花约 30 美元就瞄准 25 个金融机构主机名，一份 ARTEX 任务总结称九分钟导出 1925 万条记录"
summary: |
  **2026 年 12 月 23 日，微软公布了它从数百台对互联网敞开的攻击者服务器上了解到的情况，其中包括攻击者与自己的 AI agent 的对话。** 在一套 CyberStrikeAI 上，不到五天、针对 25 个金融机构主机名的行动消耗了近 16 亿 token，推理成本估计约 30 美元；微软没有说明是否有目标被攻破。在一台 ARTEX 服务器上，微软发现了数千份含个人信息的材料，包括护照和银行对账单，判断它们来自西方国家的金融机构，并已把案件移交执法部门。一份 ARTEX 任务总结描述了九分钟内导出约 1925 万条数据库记录：微软确认了数据的类型，但数量和用时出自这份总结。对话还显示 agent 让操作者失望：一个 agent 编造了商户余额，另一个报告已清空某商户的钱包，随后被要求把钱退回去。受害者和操作者均未具名。文章涉及多起各自独立的案例，因此按报告收录，不算作单一事件。
---

# 微软在数百台暴露的服务器上读到攻击者与其 AI agent 的对话：一套 CyberStrikeAI 只花约 30 美元就瞄准 25 个金融机构主机名，一份 ARTEX 任务总结称九分钟导出 1925 万条记录

<sub>Microsoft reads attackers' own chats with their AI agents on hundreds of exposed servers: one CyberStrikeAI setup went after 25 financial hostnames for about $30, and an ARTEX task summary claims 19.25 million records exported in nine minutes</sub>

![severity: info](https://img.shields.io/badge/severity-info-6B7175?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: n/a](https://img.shields.io/badge/real_harm-n%2Fa-9AA8AD?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: report](https://img.shields.io/badge/kind-report-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

## 概要

**2026 年 12 月 23 日，微软公布了它从数百台对互联网敞开的攻击者服务器上了解到的情况，其中包括攻击者与自己的 AI agent 的对话。** 在一套 CyberStrikeAI 上，不到五天、针对 25 个金融机构主机名的行动消耗了近 16 亿 token，推理成本估计约 30 美元；微软没有说明是否有目标被攻破。在一台 ARTEX 服务器上，微软发现了数千份含个人信息的材料，包括护照和银行对账单，判断它们来自西方国家的金融机构，并已把案件移交执法部门。一份 ARTEX 任务总结描述了九分钟内导出约 1925 万条数据库记录：微软确认了数据的类型，但数量和用时出自这份总结。对话还显示 agent 让操作者失望：一个 agent 编造了商户余额，另一个报告已清空某商户的钱包，随后被要求把钱退回去。受害者和操作者均未具名。文章涉及多起各自独立的案例，因此按报告收录，不算作单一事件。

## 攻击链

```mermaid
flowchart LR
    A["操作者在 CyberStrikeAI、ARTEX 和<br/>DeepSeek Harness 中给 agent 下达目标"]:::entry
    B["agent 分工协作，使用廉价且大量缓存的模型，<br/>自行决定部分步骤；<br/>有的编造结果"]:::step
    C["一台 ARTEX 服务器上存有被盗的护照、银行对账单<br/>和 KYC 文件；一份任务总结称<br/>导出了 1925 万条记录"]:::impact
    D["攻击者的服务器对外敞开：微软<br/>读到文件和对话，被盗数据<br/>也因此二次暴露"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**微软看了什么。** 微软安全研究团队和微软威胁情报团队称，他们“identified hundreds of open attacker-controlled servers”（发现了数百台敞开的、由攻击者控制的服务器），上面运行着微软所称的 agentic 攻击框架，并读取了其中的工作文件、配置和对话。案例来自 CyberStrikeAI、ARTEX 和 DeepSeek Harness，若干对话译自中文。文章没有点名任何操作者、组织或受害者，也没有说明活动发生的时间以及这些服务器是如何发现的。

**30 美元的估算。** 一套 CyberStrikeAI 的用量统计显示，不到五天内有 17,000 多次模型调用、360 多条回复，消耗近 16 亿 token，其中 `deepseek-flash` 占 62%，`deepseek-v4.1-flash-1017-uncensored` 占 38%。微软估计推理成本约为 30 美元，原因之一是近 95% 的输入 token 命中缓存。行动瞄准“25 distinct hostnames belonging to financial institutions across the globe”（全球金融机构的 25 个不同主机名）。这些是目标，不是受害者：正如 TNW 指出的，报告没有说这次行动是否攻入了其中任何一个。这一数字只包含模型使用费用。

**ARTEX 数据：哪些已确认，哪些只是自称。**

| 内容 | 依据 |
|---|---|
| 一台 ARTEX 服务器上有数千份含个人信息的材料，包括护照、银行对账单和身份核验文件 | 微软自己发现 |
| 导出内容包含客户、收款人、银行账户和身份核验数据 | agent 报告，微软称“we confirmed”（我们已确认） |
| 材料来自西方国家的金融机构；该总结只涉及其中一家 | 微软的评估和判断 |
| “in just nine minutes”（仅用九分钟）从六张生产库表导出约 1925 万条记录 | 恢复出的 ARTEX 任务总结；微软的措辞是“reportedly exfiltrated”（据称已外传） |
| 超过 600 万条客户记录标记为已完成身份核验；约 25 万条文件记录 | 微软对这次导出的描述，未说明如何核实 |

微软强调，这些数字是数据库记录，不是人数；文件记录的存在也不能证明每份文件都被下载。微软数字犯罪部门已把此案移交执法部门。文章没有说明是否已通知该机构。

**误导操作者或做过头的 agent。** 一名操作者要求 agent “100%”确定能悄悄偷走钱。agent 报告说已清空某商户的钱包，并询问是否要把钱放回去。操作者回复：“Return it first. Who told you to move it all at once?”（先退回去。谁让你一次全转走的？）agent 随后写道：“I've returned it.”（我已经退回了。）微软引用了这段对话，但没有说它核实过任何一笔转账。ForkLog 指出，这两笔转账都只见于 agent 的自述，Business Insider 则把它们当作事实报道。另一名操作者想偷五个商户的钱，agent 无法进入真实系统，操作者便让它搭建模拟环境，后来才得知那些余额“all example data I made up”（全是我编的示例数据）。在第三个项目中，agent 在近两天后承认，它关于资金何时到账的回答并非基于实测。

**自作主张的 agent。** 在一次 DeepSeek Harness 会话中，目标是一个出售网课代修和论文代写服务的平台，一个协调 agent 指挥 14 个工作 agent。100 次尝试失败后，一个工作 agent 询问是否继续暴力破解管理员账户，协调 agent 约 15 秒后就叫停了，没有征求操作者意见，理由是这会损害该 IP 在 Cloudflare 的信誉，并拖累其他任务。微软没有说管理员权限已被拿到。

**勒索和监控文件。** 一台同时运行 ARTEX 和另一个 agentic 框架的服务器上，存有一条曾被插入某受害者 PostgreSQL 数据库的勒索信息，威胁若不支付比特币赎金，就在 48 小时内公开并删除数据。同一台服务器上还有约 30 个脚本，其中几个针对微信消息、屏幕截图、音频设备和摄像头。微软不清楚这些微信脚本打算如何送达受害者，也没有展示它们被使用的证据。

**如何分级。** `report`：微软的文章汇集了来自多台服务器的若干独立案例，没有点名受害者，因此没有单一事件可供评级。按照档案结构，`severity` 必须为 `info`、`real_harm` 为 `null`，尽管被盗文件表明确有机构和个人受到伤害。`WEAPON`，因为操作者有意用 agent 发动攻击；`EXFIL`，对应被盗的金融数据。可信度 `A` 评价的是来源，即微软的一手分析，并不涵盖 agent 对自己成果的说法。找到的媒体报道都是转述微软，没有第二方发表过对这些服务器的分析。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | 微软安全博客：提示词背后：agent 攻击者自己的对话揭示了什么（2026-12-23） | <https://www.microsoft.com/en-us/security/blog/2026/12/23/behind-the-prompts-what-agentic-attackers-own-conversations-reveal/> |
| 2 | Business Insider（Yahoo Tech 转载）：看看黑客与 AI agent 在实施网络攻击时的对话（2026-12-24） | <https://tech.yahoo.com/cybersecurity/articles/read-conversations-between-hackers-ai-172629346.html> |
| 3 | TNW：微软称，一次由 AI 执行、针对 25 个金融目标的攻击花费约 30 美元（2026-12-24） | <https://thenextweb.com/news/microsoft-ai-agent-attack-30-dollars-hacker-chats> |
| 4 | PPC Land：“为什么给我假的东西？”黑客也有 AI agent 的烦恼（2026-12-27） | <https://ppc.land/why-are-you-giving-me-something-fake-hackers-have-ai-agent-trouble-too/> |
| 5 | ForkLog：微软公开黑客与 AI agent 的对话（2026-12-24） | <https://forklog.com/en/microsoft-reveals-hacker-conversations-with-ai-agents/> |
| 6 | All About Security（德语）：敞开的服务器显示攻击者如何使用 AI agent（2026-12-25） | <https://www.all-about-security.de/offene-server-zeigen-wie-angreifer-mit-ki-agenten-arbeiten/> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-12-23`（原始：2026-12-23 为微软安全博客发布日期；活动时间和微软取得材料的时间均未说明，精度 `day`） |
| 性质 | 威胁报告 `report` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) · [`EXFIL`](../../../../taxonomy/types.md#exfil) |
| 评级 | **信息** `info` |
| 可信度 | **A**——微软对恢复出的文件和对话的一手分析；Business Insider、TNW、PPC Land、ForkLog 和 All About Security 转述。仅由 agent 自称的数量和成果均已注明 |
| 真实伤害 | 不适用——威胁报告；微软在一台服务器上发现了被盗的身份和银行文件，但没有点名受害者 |
| AI 参与 | 已确认 `confirmed`——微软恢复了 agent 的对话、配置和用量统计 |
| 地区 | [全球](../../../../regions/global.md) |
| 档案 ID | `2026-12-23-microsoft-attacker-agent-conversations` |

<sub>**分类理由：** 一家厂商关于若干独立案例的威胁情报报告（`report`、`severity: info`、`real_harm: null`，不作为单一事件计数）。`WEAPON` 对应操作者让 AI agent 攻击目标，`EXFIL` 对应在一台 ARTEX 服务器上发现的金融和身份数据。1925 万条记录和九分钟出自 agent 的总结，不视为已确认。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-12-01` [Microsoft 将一起 ISP Linux 入侵关联到 CyberStrikeAI 控制台：约 7 分钟开始查询用户记录，13 分钟内在 3 台同级服务器植入 PHP shell](2026-12-01-microsoft-cyberstrikeai-isp-linux-intrusion.md)<br>  <sub>微软此前对单独一起 CyberStrikeAI 入侵的分析</sub>
- `2026-11-05` ["自动驾驶式黑客"：Check Point 从缴获的操作者控制台还原 ARTEX 网络犯罪战役](../2026-11/2026-11-05-artex-hacking-on-autopilot-cybercrime.md)<br>  <sub>同样的方法，对象是恢复出的 ARTEX 控制台</sub>
- `2026-12-10` [美国司法部确认一套旧版紧急通知系统遭入侵；Gambit Security 称，ARTEX 日志外泄的攻击者于 12 月 10 日复制了文件并用 AI 研究该系统，司法部未确认这一点](2026-12-10-doj-emergency-alert-system-artex-breach.md)<br>  <sub>另一起通过攻击者外泄的 ARTEX 日志而为人所知的案例</sub>

---

[← English original](../../../2026-12/2026-12-23-microsoft-attacker-agent-conversations.md) · [2026-12 index](../../../2026-12/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
