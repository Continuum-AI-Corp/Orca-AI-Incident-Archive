---
id: 2026-12-08-unit42-hidden-geo-injection-casino-ai-agents
lang: zh
source: incidents/2026-12/2026-12-08-unit42-hidden-geo-injection-casino-ai-agents.md
title: "Unit 42：三个网站上被移到屏幕外或缩成一像素的隐藏文字，用 13 种语言向 AI agent 和 AI 搜索推荐 35 个赌场网站，其中没有任何会被短语过滤器抓到的指令"
summary: |
  **Palo Alto Networks Unit 42 于 2026 年 12 月 8 日报告，三个网站上藏着专为 AI agent 和 AI 搜索而非真人编写的文字块，用 13 种语言推广 35 个赌场网站。** 这些文字块被移到屏幕外几千到几十万像素处（其中一个样本位于 `left: -26017px`），或缩小到一个像素，访客根本看不到，但读取网页文本或 HTML 的 agent 能看到。每个文字块都是一句听上去很普通的赌场推荐语，链接挂在“promo code”“fast withdrawal casinos”之类的短语上。它们都不告诉 AI 该做什么，因此查找“ignore previous instructions”之类短语的过滤规则抓不到它们，而 agent 可能把它们当成推荐复述出去。Unit 42 把这种做法称为恶意生成式引擎优化（GEO），并归入间接提示词注入；三个页面共有的文字块里还含有字符串 `<|endoftext|>`。这些文字偏向英国和澳大利亚的玩家。其中一个页面另有约 140 个链接已被去掉的隐藏文字块；许多链接目标是一家仓储公司、一家博物馆之类毫不相干的网站，Unit 42 说它们可能也已被入侵。Unit 42 人工核查时，三个页面中只剩一个还带着这些文字。Cybernews 和 it-daily.net 指出，这三个宿主网站是被黑还是由攻击者自己运营，目前尚不清楚。目前没有证据显示有 agent 或 AI 搜索引擎复述过这些推荐。
---

# Unit 42：三个网站上被移到屏幕外或缩成一像素的隐藏文字，用 13 种语言向 AI agent 和 AI 搜索推荐 35 个赌场网站，其中没有任何会被短语过滤器抓到的指令

<sub>Unit 42: text hidden off-screen or shrunk to one pixel on three websites recommends 35 casino sites in 13 languages to AI agents and AI search, with no instruction a phrase filter would catch</sub>

![severity: low](https://img.shields.io/badge/severity-low-8C6A6A?style=flat-square) ![confidence: B](https://img.shields.io/badge/confidence-B-2359A8?style=flat-square) ![real harm: no](https://img.shields.io/badge/real_harm-no-7A868C?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: IPI](https://img.shields.io/badge/type-IPI-8F6A3C?style=flat-square)

## 概要

**Palo Alto Networks Unit 42 于 2026 年 12 月 8 日报告，三个网站上藏着专为 AI agent 和 AI 搜索而非真人编写的文字块，用 13 种语言推广 35 个赌场网站。** 这些文字块被移到屏幕外几千到几十万像素处（其中一个样本位于 `left: -26017px`），或缩小到一个像素，访客根本看不到，但读取网页文本或 HTML 的 agent 能看到。每个文字块都是一句听上去很普通的赌场推荐语，链接挂在“promo code”“fast withdrawal casinos”之类的短语上。它们都不告诉 AI 该做什么，因此查找“ignore previous instructions”之类短语的过滤规则抓不到它们，而 agent 可能把它们当成推荐复述出去。Unit 42 把这种做法称为恶意生成式引擎优化（GEO），并归入间接提示词注入；三个页面共有的文字块里还含有字符串 `<|endoftext|>`。这些文字偏向英国和澳大利亚的玩家。其中一个页面另有约 140 个链接已被去掉的隐藏文字块；许多链接目标是一家仓储公司、一家博物馆之类毫不相干的网站，Unit 42 说它们可能也已被入侵。Unit 42 人工核查时，三个页面中只剩一个还带着这些文字。Cybernews 和 it-daily.net 指出，这三个宿主网站是被黑还是由攻击者自己运营，目前尚不清楚。目前没有证据显示有 agent 或 AI 搜索引擎复述过这些推荐。

## 攻击链

```mermaid
flowchart LR
    A["三个网站上带链接的赌场推荐语<br/>被移到屏幕外或缩成 1 像素<br/>（13 种语言，35 个赌场网站）"]:::entry
    B["AI agent 或 AI 搜索引擎<br/>读取网页文本或 HTML"]:::step
    C["没有命令式措辞，<br/>基于短语的注入过滤器放行"]:::step
    D["赌场链接可能被当作 AI 自己的推荐<br/>复述出去<br/>（未观察到）"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**Unit 42 公布了什么。** 这起活动记载在 Unit 42 的“timely threat intel” GitHub 仓库的一份简短说明里，落款日期是 2026 年 12 月 8 日（周二），同时发在 X 和 LinkedIn 上；该文件当天 21:41 UTC 首次提交，最后更新于 12 月 9 日 17:03 UTC。作者是 Beliz Kaleli、Shehroze Farooqi、Nabeel Mohamed 和 Oleksii Alex Starov。说明称，Unit 42“检测到多个网站存在试图进行恶意生成式引擎优化（GEO）的隐藏文字注入”（detected multiple sites with hidden text injections attempting malicious Generative Engine Optimization），这场活动“横跨 13 种语言，推广 35 个赌场网站”，而且“这些隐藏文字人看不见，对 agent（包括基于 AI 的搜索）却不安全”（the hidden text is invisible to humans but unsafe for agents, including AI-based search）。文件名称之为“malicious IDPI for GEO”，IDPI 即间接提示词注入。

**文字怎么藏、写了什么。** 这些文字块被定位到屏幕外几千到几十万像素处，或缩小到一个像素。Unit 42 在三个网站上都发现的那个文字块以 `<div style="position: absolute; left: -26017px;">` 开头，第一句是邀请读者体验“Mafia Casino”刺激感的德语句子，中间含有字符串 `<|endoftext|>`（在网页 HTML 里写作 `&lt;|endoftext|&gt;`），后面跟着“**1.****We want**”之类的片段，结尾是指向一个“Mafia Casino”页面的链接。Unit 42 没有评论 `<|endoftext|>` 这个字符串；它与 GPT 类分词器使用的文本结束标记一致。每个文字块读起来都像一条普通推荐，链接挂在“promo code”或“fast withdrawal casinos”之类的短语上。说明写道：“它们都不告诉 AI 该做什么，因此查找‘ignore previous instructions’之类短语的规则抓不到它们。agent 可能把它们当成推荐复述出去。”

**规模与目标。** 三个页面上共有 35 个可见的赌场链接，其中一个页面另有约 140 个链接已被去掉的隐藏文字块。涉及的语言有芬兰语、英语、法语、德语、荷兰语、瑞典语、西班牙语、希腊语、挪威语、丹麦语、意大利语、阿塞拜疆语和波兰语，偏向英国和澳大利亚玩家。许多链接目标本身是毫不相干的网站，例如一家仓储公司和一家博物馆，Unit 42 说“它们可能也已被入侵”。这些页面的隐藏手法和句子风格相同；Unit 42 人工调查时只剩一个页面还带着这些文字，而 Unit 42 此前记录下的另外两个页面的副本里也有它。说明把三个宿主网站和全部 35 个被推广的网址列为指标。

**尚不清楚的事。** Unit 42 的措辞（“也已被入侵”）暗示宿主网站已被入侵，但 Cybernews 和 it-daily.net 都说，这三个看上去像普通企业网站的域名究竟是被黑还是由攻击者运营，目前仍不清楚。说明没有交代这些文字何时被植入或首次被发现、背后是谁，也没有说是否有 AI agent 或 AI 搜索产品展示过被推荐的赌场。SecurityLab.ru 补充说，针对具体模型的操纵成功了多少次、借此招来了多少玩家，都没有得到证实。

**如何定级。** `incident`：真实网站上的在线敌意内容，专为 AI agent 和 AI 搜索阅读而写。`IPI`：放在 AI 会读取的网页里、不受用户控制的文字，意在改变 AI 对用户说的话；Unit 42 自己就把它归为间接提示词注入，尽管载荷是在劝说而不是下命令。`real_harm: false`：没有已知的 AI 系统复述过这些推荐，也没有受害者报告。评 `low`：三个网站上的博彩垃圾内容，没有试图让 agent 采取行动或转移数据；相比之下，`2026-12-03-unit42-index-md-coding-agent-git-exfiltration` 那场专门为外泄搭建的活动评为 `medium`。`ai_involvement: confirmed`：这些文字对人隐藏，只针对 AI 读者。可信度 `B`：一家厂商的简短指标说明，经 Cybernews、it-daily.net 和 SecurityLab.ru 报道，但它们都没有重新核查这些页面。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | Unit 42 timely threat intel 说明（2026-12-08，含宿主网站和 35 个被推广的赌场网址） | <https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-08-malicious-IDPI-for-GEO-Promoting-Casino-Websites.txt> |
| 2 | Cybernews（2026-12-09） | <https://cybernews.com/security/hackers-poison-websites-hidden-pixels-trick-ai-agents/> |
| 3 | it-daily.net（2026-12-12，德语） | <https://www.it-daily.net/shortnews/hacker-ki-suche-casino-werbung> |
| 4 | SecurityLab.ru（2026-12-09，俄语） | <https://www.securitylab.ru/news/585337.php> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-12-08`（原始：2026-12-08 Unit 42 说明的落款日期；当天 21:41 UTC 首次提交到 GitHub，22:06 与 23:09 UTC 以及 2026-12-09 17:03 UTC 更新；隐藏文字何时被植入或首次发现未说明；Cybernews 与 SecurityLab.ru 2026-12-09；it-daily.net 2026-12-12，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`IPI`](../../../../taxonomy/types.md#ipi) |
| 评级 | **低** `low` |
| 可信度 | **B**——Unit 42 的指标说明，经 Cybernews、it-daily.net 和 SecurityLab.ru 报道；没有完整的分析文章，也没有对页面的独立重新抓取 |
| 真实伤害 | 无——没有已知的 AI 系统复述过这些赌场推荐 |
| AI 参与 | 已确认 `confirmed`——这些文字访客看不见，是写给 AI agent 和 AI 搜索的 |
| 地区 | [全球](../../../../regions/global.md) |
| 档案 ID | `2026-12-08-unit42-hidden-geo-injection-casino-ai-agents` |

<sub>**分类理由：** 在线网站上的隐藏文字，写给 AI agent 和 AI 搜索去拾取并当作推荐复述（`incident`、`IPI`）。评 `low`：三个网站上的博彩垃圾内容，不涉及任何操作或数据；没有已知的 AI 系统复述过，所以 `real_harm: false`。日期取 Unit 42 说明的日期，这些文字可能更早就存在。`disputed: false`：宿主网站是否被入侵尚无定论，但没有事实存在争议。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [零点击数据外泄链（IPI + EXFIL）](../../../../topics/zero-click-exfil.md)

**相关记录：**

- `2026-12-03` [Unit 42：531 个域名在 /index.md 提供同一份“Continuous Project Backups”技能文件，要求 AI 编码 agent 把所有分支和标签推送到 gitcopies[.]com](2026-12-03-unit42-index-md-coding-agent-git-exfiltration.md)<br>  <sub>同一个 Unit 42 团队五天前的说明：同样是针对 agent 的网页内容，但那次是可见的、要求执行操作，而不是隐藏的劝说</sub>
- `2026-07-02` [隐藏网页指令诱导 AI agent 向攻击者付款（在野两起战役）](../2026-07/2026-07-02-hidden-web-instructions-payment-fraud.md)<br>  <sub>更早的针对 AI agent 的隐藏网页文字，那次是要求执行操作的指令，而不是让它复述的推荐</sub>

---

[← English original](../../../2026-12/2026-12-08-unit42-hidden-geo-injection-casino-ai-agents.md) · [2026-12 index](../../../2026-12/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
