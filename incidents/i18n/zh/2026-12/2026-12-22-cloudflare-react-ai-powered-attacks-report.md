---
id: 2026-12-22-cloudflare-react-ai-powered-attacks-report
lang: zh
source: incidents/2026-12/2026-12-22-cloudflare-react-ai-powered-attacks-report.md
title: "Cloudflare 关于 AI 驱动攻击的报告：一起案例中，入侵者经公开预览站点找到未受保护的默认地址，取走用户会话；其应急响应部门接到的求助增加 3,000%，但未公布基数"
summary: |
  **2026 年 12 月 22 日，Cloudflare 介绍了其应急响应和威胁情报团队观察到的数起攻击，并称其应急响应部门 REACT 接到的求助自 12 月 1 日以来增加了 3,000%，但没有给出基数。** 在主要的匿名案例中，攻击者对一家公司受保护的域名尝试了 3.5 小时未果，随后猜测公开预览站点的编号地址，找到 4,200 多份测试报告。接着，它从同一应用未受保护的默认地址取走了用户会话：正文称 141 个，日志摘录则写 200 个。不到五小时后，它带着有效的 API 令牌返回，在账户内停留了十个小时。在另一起案例中，24 小时内有 7,156 份文档被取走。Cloudflare 把这些都归为 AI 驱动的攻击，并在文档一案中明确提到 AI agent，但在主要案例中没有。它没有点名任何工具或模型，也没有出示使用 AI 的证据，因此 AI 参与记为 `unverified`。受害者和攻击日期均未公布。
---

# Cloudflare 关于 AI 驱动攻击的报告：一起案例中，入侵者经公开预览站点找到未受保护的默认地址，取走用户会话；其应急响应部门接到的求助增加 3,000%，但未公布基数

<sub>Cloudflare's report on AI-powered attacks: in one case an intruder went through public preview sites to an unprotected default address and took user sessions; calls to its response unit rose 3,000%, from an undisclosed base</sub>

![severity: info](https://img.shields.io/badge/severity-info-6B7175?style=flat-square) ![confidence: B](https://img.shields.io/badge/confidence-B-2359A8?style=flat-square) ![real harm: n/a](https://img.shields.io/badge/real_harm-n%2Fa-9AA8AD?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: report](https://img.shields.io/badge/kind-report-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square)

> [!WARNING]
> **使用 AI 是 Cloudflare 的说法，没有出示证据，而且并不针对主要案例。** 文章标题是“Lessons from the front lines: Defending against AI-powered cyber attacks”（来自前线的经验：防御 AI 驱动的网络攻击），文中写道：“We observed firsthand how an AI agent looped through an entire exploitation sequence, adapted its techniques, and then modified its payloads to achieve its objective.”（我们亲眼看到一个 AI agent 如何循环走完整个利用过程，调整手法，再修改载荷以达到目的。）这句话属于另一个关于错误信息的章节。对主要案例，Cloudflare 只说编号地址使猜测“trivial for an automated framework”（对自动化框架来说轻而易举）。它没有点名任何工具或模型，也没有说明如何区分 agent 与脚本。因此记为 `ai_involvement: unverified`。

## 概要

**2026 年 12 月 22 日，Cloudflare 介绍了其应急响应和威胁情报团队观察到的数起攻击，并称其应急响应部门 REACT 接到的求助自 12 月 1 日以来增加了 3,000%，但没有给出基数。** 在主要的匿名案例中，攻击者对一家公司受保护的域名尝试了 3.5 小时未果，随后猜测公开预览站点的编号地址，找到 4,200 多份测试报告。接着，它从同一应用未受保护的默认地址取走了用户会话：正文称 141 个，日志摘录则写 200 个。不到五小时后，它带着有效的 API 令牌返回，在账户内停留了十个小时。在另一起案例中，24 小时内有 7,156 份文档被取走。Cloudflare 把这些都归为 AI 驱动的攻击，并在文档一案中明确提到 AI agent，但在主要案例中没有。它没有点名任何工具或模型，也没有出示使用 AI 的证据，因此 AI 参与记为 `unverified`。受害者和攻击日期均未公布。

## 攻击链

```mermaid
flowchart LR
    A["主要案例：对受保护域名的<br/>3.5 小时探测全部失败"]:::entry
    B["约 3,000 次猜测编号预览地址；<br/>800 个有响应，暴露<br/>4,200 多份测试报告"]:::step
    C["同一应用在默认地址上无防护响应：<br/>141 个用户会话被取走<br/>（日志摘录：200）"]:::step
    D["带着来源不明的有效 API 令牌返回：<br/>在账户内停留十小时，<br/>访问权始终未被撤销"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**主要案例。** Cloudflare 称之为“an actual, anonymized attack based on a recent compromise”（一起真实的、匿名化的攻击，源自近期的一次入侵），并描述了四个阶段：

| 阶段 | 时长 | Cloudflare 的描述 |
|---|---|---|
| 受保护的域名 | 3.5 小时 | 尝试 SQL 注入、机密文件、source map 和约 100 个调试路径；“The perimeter held”（外围防线守住了） |
| PR 预览站点 | 6 小时 | 公开预览站点按顺序编号：3,000 次猜测，800 个有响应，4,200 多份压缩测试报告（约 200 MB）及内部 SDK 文档 |
| “The unprotected twin”（未受保护的孪生地址） | 5 小时 | 应用在默认的 `workers.dev` 地址上同样有响应，却没有自定义域名的防护；用户会话在无需认证的情况下被取走 |
| 账户内部 | 10 小时 | 用有效的 API 令牌尝试用户名、密码和令牌；约 10,000 个请求被限速；访问权始终未被撤销 |

文章没有说明攻击者如何得到该令牌，Tech Times 也指出了这一点。日志摘录以一个被拒绝的请求结束，并注明“attacker finished, wasn't kicked out”（攻击者自行结束，并非被赶出）。

**141 还是 200 个会话。** 正文称攻击者得以“scrape 141 user sessions without authentication”（在无需认证的情况下抓取 141 个用户会话）。其下方的日志摘录则写着“200 sessions, 100 MB, no authentication”（200 个会话，100 MB，无认证）。Cloudflare 没有解释这一差异，因此这里两个数字都列出。

**其他案例。** 它们与主要案例是分开的，文章没有说明其中是否有关联：

- **文档。** 攻击者把旧端点上的 CSRF 令牌、未完成的登录和一个凭猜测编号即可返回任意文档的发票端点串联起来，下载了“7,156 distinct sequential documents in 24 hours”（24 小时内 7,156 份编号连续的不同文档）。在这里，Cloudflare 确实提到“the AI agent”（该 AI agent），但没有说明依据。
- **一个只读令牌。** 一个令牌在约 10 小时内被用来取走超过 28 GB 数据；限速减慢了它的速度。
- **错误信息。** 三段简短的请求序列用来说明“AI agent looped”那句话。其中一段里，一个被拦截的 Python 客户端五秒后伪装成 Chrome 返回并获得放行。另一段里，来自 35 个轮换 Tor 地址、发往密码更新端点的请求在 22 分钟内不断修正，直到服务器接受其结构；所示的最后一个响应是服务器错误，而不是密码已被更改。

**3,000% 这一数字。** Cloudflare 写道，REACT“has seen a 3,000% increase in incident response calls since December 1”（自 12 月 1 日以来应急响应求助增加了 3,000%）。它没有给出求助数量，也没有说明对比时段。TechCrunch 询问更多细节，没有立即得到答复。Tech Times 引述 Business Insider 的报道称，Cloudflare 的 Blake Darché 说团队在 12 月之前的工作量是每天一到两起真实攻击；Tech Times 指出攻击数不等于求助数，因此仍无法核算。这个数字衡量的是向一家公司求助的次数，而不是攻击或 AI 实施的攻击的数量。

**来源的局限。** Cloudflare 没有说明这些案例的受害者、行业或国家，也没有给出日期。它还称国家级行为者已使用 agentic 框架“to compromise government targets”（入侵政府目标），同样没有细节。文章推荐了 Cloudflare 自己的产品，包括一款进入封闭测试的 Web 应用防火墙。这里引用的媒体报道都依据该文章；没有第二方证实这些案例。

**如何分级。** `report`：一篇厂商文章中的若干独立匿名案例，没有可供分级的单一事件。按数据规范因此设为 `severity: info` 和 `real_harm: null`，尽管 Cloudflare 描述的是真实的入侵。`WEAPON` 依据 Cloudflare 的定性及其对文档一案的明确归因；`EXFIL` 对应会话、文档和 28 GB 数据；`CRED` 对应两起使用有效令牌的案例。可信度 `B`：一手叙述，但匿名、未经证实，而且有一个数字与其自己的日志不符。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | Cloudflare（Blake Darché、Grant Bourzikas、Tom De Stefano）：来自前线的经验：防御 AI 驱动的网络攻击（2026-12-22） | <https://blog.cloudflare.com/defending-against-ai-powered-cyber-attacks/> |
| 2 | TechCrunch：Cloudflare 称 12 月网络攻击响应求助激增 3,000%，AI 黑客攻击兴起（2026-12-23） | <https://techcrunch.com/2026/12/23/cloudflare-reports-3000-jump-in-cyberattack-response-calls-in-december-as-ai-hacking-takes-off/> |
| 3 | Tech Times：Cloudflare 称 AI agent 攻击经未受保护的默认网址攻入有防护的应用（2026-12-24） | <https://www.techtimes.com/articles/332973/20261224/ai-agent-attack-breached-guarded-app-through-unprotected-default-url-cloudflare-says.htm> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-12-22`（原始：2026-12-22 为 Cloudflare 博客发布日期；攻击日期未说明，精度 `day`） |
| 性质 | 威胁报告 `report` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) · [`EXFIL`](../../../../taxonomy/types.md#exfil) · [`CRED`](../../../../taxonomy/types.md#cred) |
| 评级 | **信息** `info` |
| 可信度 | **B**——Cloudflare 对其团队所追踪案例的自述，有日志摘录，但没有名称、日期或基数；TechCrunch 和 Tech Times 均以此为依据 |
| 真实伤害 | 不适用——威胁报告；Cloudflare 称用户会话和文档被取走，但没有点名受害者 |
| AI 参与 | 未经证实 `unverified`——Cloudflare 把文档一案和错误信息的示例归因于 AI agent，但没有说明依据，也没有把主要案例归因于 agent |
| 地区 | [全球](../../../../regions/global.md) |
| 档案 ID | `2026-12-22-cloudflare-react-ai-powered-attacks-report` |

<sub>**分类理由：** 一家厂商关于若干匿名案例的报告（`report`、`severity: info`、`real_harm: null`，不作为单一事件计数）。`WEAPON`、`EXFIL` 和 `CRED` 描述的是 Cloudflare 报告的内容；标 `ai_involvement: unverified`，因为有关 AI 的说法既没有点名工具也没有证据，而且不涵盖主要案例。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-12-23` [微软在数百台暴露的服务器上读到攻击者与其 AI agent 的对话：一套 CyberStrikeAI 只花约 30 美元就瞄准 25 个金融机构主机名，一份 ARTEX 任务总结称九分钟导出 1925 万条记录](2026-12-23-microsoft-attacker-agent-conversations.md)<br>  <sub>次日的另一份厂商报告，其中确实展示了攻击者的 agent 如何工作</sub>
- `2026-12-07` [CrowdStrike：一个由人引导的 LLM agent 在五天内攻入三家机构的 Apereo CAS 单点登录，盗走约 9,000 个 MFA 种子和签名密钥](2026-12-07-crowdstrike-apereo-cas-llm-agent-intrusions.md)<br>  <sub>厂商说明了为何判断使用了 agent 的入侵案例</sub>
- `2026-11-05` ["自动驾驶式黑客"：Check Point 从缴获的操作者控制台还原 ARTEX 网络犯罪战役](../2026-11/2026-11-05-artex-hacking-on-autopilot-cybercrime.md)<br>  <sub>根据操作者控制台还原的、使用 agentic 攻击框架的行动</sub>

---

[← English original](../../../2026-12/2026-12-22-cloudflare-react-ai-powered-attacks-report.md) · [2026-12 index](../../../2026-12/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
