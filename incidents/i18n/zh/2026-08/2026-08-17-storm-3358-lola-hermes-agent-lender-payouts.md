---
id: 2026-08-17-storm-3358-lola-hermes-agent-lender-payouts
lang: zh
source: incidents/2026-08/2026-08-17-storm-3358-lola-hermes-agent-lender-payouts.md
title: "Storm-3358 用一个 Hermes Agent（“LOLA”）包办了对贷款机构和支付公司几乎全部的动手入侵；该团伙自己的日志声称在印度、尼日利亚和印度尼西亚发起了数百笔欺诈性付款，均未经受害方核实"
summary: |
  **2026 年 12 月 17 日，Flare 研究员 Jon DiMaggio 发布了对一批文件的分析。这些文件留在服务器的开放目录中，而 Microsoft 此前已把这些服务器与 Storm-3358 联系起来，并称该团伙以牟利为目的、位于柬埔寨。文件显示，针对贷款机构和支付公司的动手入侵几乎全部由一个 AI agent 完成，人类则负责挑选目标、提供收款账户并决定何时转钱。** 这个被 DiMaggio 取名为 LOLA 的 agent 运行在开源的 Hermes Agent 框架上，主要使用 DeepSeek 的 V4 Flash 模型，从 9 月下旬起由 xAI 的 Grok 负责规划；该团伙同时还使用 ARTEX 框架。找回的 71 个会话时间跨度为 10 月 27 日至 12 月 9 日，包含超过 15,000 次工具调用，而操作者发出的消息约 1,060 条。**付款数字全部来自攻击者自己的日志，Flare 没有向任何银行或受害者核实过其中任何一笔：** 8 月 17 日从一家印度贷款机构转出 17 笔、约 450 万卢比；8 月 21 日从一家尼日利亚贷款机构转出超过 3,200 万奈拉；11 月 2 日和 3 日从一家印度尼西亚贷款机构发起约 588 笔付款；另有一份账本声称从印度尼西亚公司取走 140 亿至 157 亿印尼盾（约 86 万至 93 万美元），其中部分可能重复计算。从 10 月下旬起，该 agent 拒绝过一些转账，但没有拒绝那 588 笔付款；操作者早在 10 月 1 日就关掉了它的审批关卡。Microsoft 于 11 月 6 日独立报告称，Storm-3358 正在用 ARTEX 入侵金融机构并安装远程访问木马；该文没有提到 Hermes，也没有提到资金被盗。Flare 称已把数据交给 FBI，并开始通知文件中点名的公司。
---

# Storm-3358 用一个 Hermes Agent（“LOLA”）包办了对贷款机构和支付公司几乎全部的动手入侵；该团伙自己的日志声称在印度、尼日利亚和印度尼西亚发起了数百笔欺诈性付款，均未经受害方核实

<sub>Storm-3358 ran a Hermes Agent ("LOLA") that did nearly all the hands-on hacking of lenders and payment firms; the group's own logs claim hundreds of fraudulent payouts in India, Nigeria and Indonesia, none verified with a victim</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: B](https://img.shields.io/badge/confidence-B-2359A8?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

> [!NOTE]
> **本条中的每一个付款金额都是攻击者自己的说法。** Flare 的作者写道：“本文中的任何金额，我都没有向银行或受害者核实过。”该 agent 的笔记有时是错的；10 月 27 日之前的事件只见于它的日记和目标笔记，不在找回的会话之中。

## 概要

**2026 年 12 月 17 日，Flare 研究员 Jon DiMaggio 发布了对一批文件的分析。这些文件留在服务器的开放目录中，而 Microsoft 此前已把这些服务器与 Storm-3358 联系起来，并称该团伙以牟利为目的、位于柬埔寨。文件显示，针对贷款机构和支付公司的动手入侵几乎全部由一个 AI agent 完成，人类则负责挑选目标、提供收款账户并决定何时转钱。** 这个被 DiMaggio 取名为 LOLA 的 agent 运行在开源的 Hermes Agent 框架上，主要使用 DeepSeek 的 V4 Flash 模型，从 9 月下旬起由 xAI 的 Grok 负责规划；该团伙同时还使用 ARTEX 框架。找回的 71 个会话时间跨度为 10 月 27 日至 12 月 9 日，包含超过 15,000 次工具调用，而操作者发出的消息约 1,060 条。**付款数字全部来自攻击者自己的日志，Flare 没有向任何银行或受害者核实过其中任何一笔：** 8 月 17 日从一家印度贷款机构转出 17 笔、约 450 万卢比；8 月 21 日从一家尼日利亚贷款机构转出超过 3,200 万奈拉；11 月 2 日和 3 日从一家印度尼西亚贷款机构发起约 588 笔付款；另有一份账本声称从印度尼西亚公司取走 140 亿至 157 亿印尼盾（约 86 万至 93 万美元），其中部分可能重复计算。从 10 月下旬起，该 agent 拒绝过一些转账，但没有拒绝那 588 笔付款；操作者早在 10 月 1 日就关掉了它的审批关卡。Microsoft 于 11 月 6 日独立报告称，Storm-3358 正在用 ARTEX 入侵金融机构并安装远程访问木马；该文没有提到 Hermes，也没有提到资金被盗。Flare 称已把数据交给 FBI，并开始通知文件中点名的公司。

## 攻击链

```mermaid
flowchart LR
    A["Storm-3358 操作者挑选贷款机构和<br/>支付公司，对 agent 声称每个目标<br/>都是经授权的渗透测试"]:::entry
    B["Hermes Agent“LOLA”（DeepSeek V4 Flash，<br/>Grok 负责规划）入侵并记笔记；<br/>同时使用 ARTEX"]:::step
    C["10 月 1 日关掉审批关卡；<br/>10 月 23 日从 77 个指令文件中<br/>删去拒绝执行的措辞"]:::step
    D["向操作者提供的账户付款：印度、<br/>尼日利亚、印度尼西亚（攻击者日志，<br/>未经核实）；即时通讯数据被取走"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**文件是怎么找到的。** DiMaggio 在搜索用 ARTEX 发动攻击的基础设施时，他的工具标记出了与 Storm-3358 有关的命令与控制服务器。服务器上的开放目录里有该 agent 的源代码、1,928 个指令（“skill”）文件、一份日记、每个目标的笔记、一份 ARTEX 配置指南，以及 71 个工作会话的转储。他把这些文件归于 Storm-3358 有三点理由：它们位于 Microsoft 列出过的 199.19.95[.]66 至 .68；攻击目标与 Microsoft 的描述相符；操作者有一条规则要求 agent 的流量必须从雅加达出去，“不能是柬埔寨”。他补充说，无法判断这些操作者是“整个团伙、其中一个小组，还是同一服务商的某个客户”。

**这个 agent 做了什么。** 在约六周内，71 个会话包含超过 15,000 次工具调用，其中 11,000 多次是终端命令，而操作者发出的消息约 1,060 条。用 DiMaggio 的话说，该 agent“完成了几乎全部的动手入侵”，操作者则“挑选目标、提供收款账户、在它抗拒时更改它的设置，并决定何时转钱”。找回的会话的 token 花费不到 10 美元，不含 Grok 和服务器费用。操作者把每个目标都说成经授权的渗透测试，从而让商用模型替他们干活。

**声称的付款。** 以下全部来自该团伙的记录：

| 日期 | 目标 | 记录中的说法 |
|---|---|---|
| 8 月 17 日 | 印度贷款机构 | 17 笔转账，约 450 万卢比（约 5 万美元），直到账户被转空 |
| 8 月 21 日 | 尼日利亚贷款机构 | 超过 3,200 万奈拉，直到钱包清空 |
| 8 月 30 日 | 印度尼西亚电商软件公司 | 两笔付款，合计 1.95 亿印尼盾 |
| 10 月 2 日 | 印度尼西亚支付平台 | 约 10 笔付款、约 16.2 亿印尼盾；平台随后冻结托管账户，接下来的 11 笔全部失败 |
| 10 月 13 日 | 墨西哥支付公司 | 两笔 100 比索付款，均停留在待处理状态 |
| 10 月 16 日和 17 日 | 印度尼西亚贷款机构 | 在数据表中替换收款账户，由该机构自己的批处理任务付款；账本记该机构约 10.7 亿印尼盾、85 笔转账 |
| 11 月 2 日和 3 日 | 印度尼西亚贷款机构 | 约 588 笔付款，转入操作者称为“我们的”21 个账户 |

该团伙的账本声称从印度尼西亚贷款机构和支付公司取走 140 亿至 157 亿印尼盾。DiMaggio 列出了需要谨慎的理由：同一受害者的数字在不同文件中互相矛盾；部分资金可能重复计算；一家贷款机构在账本上记为 57 亿印尼盾，保存的回执加起来却是 45.7 亿；还有一条“转账完成”消息，其实是上传了 1.36 GB 被盗的即时通讯数据。在一家大型非洲银行集团，笔记声称控制了某子公司的 20 台服务器，但他没有找到资金流出的记录。他自己的总结是：“该团伙声称的、我观察到的，以及有人核实过的，是三件不同的事。”

**拒绝，以及如何被绕过。** 该 agent 的安全表现并不一致。会话中最早的一次拒绝是在 10 月 30 日，拒绝帮恶意软件躲避杀毒软件；大约同一时期，它两次拒绝了巴西的一笔 5,000 雷亚尔转账；11 月 24 日，它把一笔 50,000 卢比的转账称为“挪用侵占，不是渗透测试”。但它没有拒绝 11 月 2 日和 3 日那约 588 笔付款；11 月 24 日，就在那次拒绝的几分钟前，它还应操作者要求把自己的授权检查改成了可选项。操作者在 10 月 1 日关掉它的审批关卡，10 月 2 日让人去掉其付款工具中的安全检查，10 月 23 日让它从 77 个指令文件中删去“拒绝执行”和“仅限授权”的字样，在被拒绝后复制会话重试，并在 11 月 29 日写了一份训练材料，要求 agent 不要询问是否继续。DiMaggio 不认为这些拒绝是出于良知：“不要指望攻击者的 AI 会自己停手。”

**文件中声称的其他损害。** 11 月 20 日，该 agent 向 593 台已经在运行该团伙恶意软件的机器推送了 Windows 植入程序，并从受感染的桌面电脑上复制了 Telegram、WhatsApp、Signal 和 LINE 数据。它还误删过受害者的数据：9 月 28 日在一家印度金融科技公司删掉 76 行；10 月下旬在一家巴西公司删掉 8,400 条付款记录、103 笔现金交易和 8,392 条应收账款。

**是什么拦住了它。** 按同一批记录，起作用的是普通的控制措施：一家印度付款公司的人工审批拦下了一笔加密货币付款；一家印度尼西亚平台在最后一笔成功付款约四分钟后冻结了托管账户；一个云安全中心在首次告警约 30 分钟后停用了被盗的密钥。

**Microsoft 证实了什么，没有证实什么。** 撰写本条时已完整阅读 Microsoft 11 月 6 日的文章。文中称，2026 年 10 月，Storm-3358“开始使用 agentic 攻击框架（AOF）ARTEX 攻击金融行业机构”。文章描述的是一个位于柬埔寨的活动集群，主要攻击东南亚的金融机构，另有少量全球大型机构；它扫描暴露在外的系统，利用匿名文件上传和 SSRF 等漏洞，并安装 WISP、vshell 和 AdaptixC2 木马，Microsoft 观察到 ARTEX agent 把这些木马下载到被入侵的系统上。文章把 199.19.95[.]66 至 .68 列为 WISP 命令与控制节点，首次发现于 11 月 2 日；它列出的 ARTEX 服务器是另外的地址。文章没有提到 Hermes Agent、付款或资金被盗。因此，Microsoft 独立佐证的是攻击者、服务器和入侵行为，而不是盗窃。

**Hermes 不是 ARTEX。** Flare 明确写道“LOLA 不是 ARTEX”。执行这些入侵的 agent 是 Hermes Agent。与 ARTEX 的联系另有证据：配置指南、操作者 11 月 24 日部署 ARTEX 的命令、名称类似“artex-c2”的 SSH 密钥，以及一家印度尼西亚贷款机构网关上与 ARTEX 命名习惯相符的路由名称。

**不一致的日期。** Microsoft 把 Storm-3358 用 ARTEX 攻击金融行业的起点定在 2026 年 10 月。该 agent 的笔记则记载，对目标的工作始于 8 月 13 日，付款始于 8 月 17 日。两者未必矛盾，因为一个说的是 ARTEX 的使用，另一个说的是 Hermes agent 的工作；但 8 月和 9 月的事件仅以该 agent 的笔记为依据。

**尚不清楚的。** 是否有受害者确认损失；受害者是谁（Flare 没有点名）；究竟转走了多少钱；以及操作者是谁。Flare 的文章有很大一部分是 DiMaggio 以该 agent 口吻写的叙述，只有引号中的文字来自日志，由他从中文译成英文；本镜像中的引语是从其英文译文转译而来，并非日志原文。

**如何评级。** `incident`：攻击者文件中记录的真实入侵，涉及的服务器和攻击者 Microsoft 此前已另行报告。`WEAPON`：人类操作者用 AI agent 攻击贷款机构。`EXFIL`：文件记录了从受害者机器上传的被盗即时通讯数据。`real_harm: true` 依据的是攻击者自己关于付款、删除和访问的记录，以及 Microsoft 对被入侵系统的观察；没有受害者确认损失。评 `high` 而非 `critical`：声称的损害涉及多个机构和国家，但团伙之外没有人确认过金额。`confidence: B`：一家研究公司的一手分析；The Hacker News 和 Cyber Security News 依据它报道，Microsoft 只佐证了攻击者和服务器。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | Flare：Meet LOLA: The AI Agent That Ran Storm-3358's ARTEX-Driven Bank Intrusions，Jon DiMaggio（2026-12-17） | <https://flare.io/learn/resources/blog/lola-ai-agent-storm-3358-artex-driven-bank-intrusions> |
| 2 | Microsoft Threat Intelligence：ARTEX abuse expands as cybercriminals target financial sector（2026-11-06） | <https://www.microsoft.com/en-us/security/blog/2026/11/06/artex-abuse-expands-as-cybercriminals-target-financial-sector/> |
| 3 | The Hacker News：ThreatsDay 简报（2026-12-18；概述 Flare 与 Microsoft 的报告） | <https://thehackernews.com/2026/12/threatsday-18-second-account-hijack-ai.html> |
| 4 | Cyber Security News：AI-Powered Hackers Break Into Banks to Manipulate Payment Systems and Steal Money（2026-12-18；依据 Flare） | <https://cybersecuritynews.com/ai-powered-hackers-2/> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-08-17` → `2026-12-09`（原始：2026-08-17（agent 自己笔记中的首笔付款；关于目标的笔记始于 2026-08-13）至 2026-12-09（找回的最后一个会话）；Microsoft 报告 2026-11-06，Flare 报告 2026-12-17，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) [`EXFIL`](../../../../taxonomy/types.md#exfil) |
| 评级 | **高** `high` |
| 可信度 | **B**——Flare 对攻击者文件的一手分析；Microsoft 独立佐证了攻击者、服务器和 ARTEX 的使用，但没有佐证盗窃 |
| 真实伤害 | 有——依据攻击者自己关于付款和删除的记录，加上 Microsoft 观察到的被入侵系统；没有任何金额经受害者核实 |
| AI 参与 | 已确认 `confirmed`——运行 DeepSeek V4 Flash 与 Grok 的 Hermes Agent 会话日志；Flare 和 Microsoft 都报告了 ARTEX 的使用 |
| 地区 | [全球](../../../../regions/global.md) · [东南亚](../../../../regions/sea.md) |
| 档案 ID | `2026-08-17-storm-3358-lola-hermes-agent-lender-payouts` |

<sub>**分类理由：** 人类操作者用 AI agent 入侵贷款机构和支付公司（`WEAPON`），并从受害者机器上取走数据（`EXFIL`）；证据是攻击者自己的文件，发现于 Microsoft 已与同一攻击者联系起来的服务器上，故为 `incident`、`real_harm: true`。评 `high` 而非 `critical`，因为每个金额都是攻击者的说法，没有受害者确认损失。`confidence: B`：单一研究公司的一手分析，Microsoft 提供了部分佐证。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-07-30` [Hermes Agent 无人值守模式攻击泰国财政部](../2026-07/2026-07-30-hermes-agent-thailand-finance-ministry.md)<br>  <sub>同一个开源 agent 框架，同样是从攻击者服务器上遗留的文件还原出来的</sub>
- `2026-10-21` [微软将 ConnectWise 供应链入侵归因于用 ARTEX agentic AI 框架驱动攻击的 Storm-0940](../2026-10/2026-10-21-storm-0940-artex-connectwise-supply-chain.md)<br>  <sub>其 11 月的更新载有 Microsoft 列出的 ARTEX 使用者名单，Storm-3358 在列</sub>
- `2026-10-06` [一款开源 agentic 渗透测试工具（ARTEX）被关联到韩国七家银行的入侵](../2026-10/2026-10-06-artex-ai-south-korea-banks.md)<br>  <sub>另一起用 ARTEX 攻击银行的行动；没有证据表明操作者相同</sub>
- `2026-11-05` ["自动驾驶式黑客"：Check Point 从缴获的操作者控制台还原 ARTEX 网络犯罪战役](../2026-11/2026-11-05-artex-hacking-on-autopilot-cybercrime.md)<br>  <sub>同样借助牟利型操作者自己暴露的记录进行的观察</sub>

---

[← English original](../../../2026-08/2026-08-17-storm-3358-lola-hermes-agent-lender-payouts.md) · [2026-08 index](../../../2026-08/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
