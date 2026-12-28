---
id: 2026-12-18-carnegie-mellon-ai-assisted-attack
lang: zh
source: incidents/2026-12/2026-12-18-carnegie-mellon-ai-assisted-attack.md
title: "卡内基梅隆大学称遭“AI 辅助攻击”，限制校园计算服务的远程访问；校方依据攻击速度和持久化手法推断使用了 AI，称没有证据显示数据被窃"
summary: |
  **卡内基梅隆大学（CMU）首席信息官在 12 月 21 日致全校的信中写道，2026 年 12 月 18 日美国东部时间中午，学校“检测到针对我们计算系统的 AI 辅助攻击”。** 为控制攻击，这所位于匹兹堡的大学限制了对计算服务和部分网站的远程访问。Gmail、Canvas 和 Workday 等云服务未受影响。CMU 称已在周末确认攻击得到控制，设置了新的 VPN，并开始分阶段恢复远程访问；它“没有证据表明个人或机构数据被外传”。校方提到 AI 的理由是推断：据 Infosecurity Magazine 引述的声明，攻陷和扩散的速度、利用“最细微漏洞”的能力以及“新颖的持久化机制”是“强有力的迹象”。校方没有点名任何工具或攻击者，也没有说明入侵者如何进入、触及哪些系统，因此 AI 参与记为 `unverified`。杜克大学同一周在另外几起事件后收紧了网络访问；它没有把这些事件归因于 AI，也没有来源把两校的事件联系起来。
---

# 卡内基梅隆大学称遭“AI 辅助攻击”，限制校园计算服务的远程访问；校方依据攻击速度和持久化手法推断使用了 AI，称没有证据显示数据被窃

<sub>Carnegie Mellon University restricts remote access to campus computing after what it calls an "AI-assisted attack"; it infers AI use from the attack's speed and persistence methods and reports no evidence of data theft</sub>

![severity: medium](https://img.shields.io/badge/severity-medium-C4615F?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square)

> [!WARNING]
> **AI 参与未经证实。** CMU 把它当作事实陈述（“an AI-assisted attack”，一次 AI 辅助攻击），但给出的唯一依据是攻击的表现。Infosecurity Magazine 引述其说法：“The speed of compromise and spread, the ability to find and exploit the tiniest of vulnerabilities, and the innovative persistence mechanisms are strong indicators.”（攻陷和扩散的速度、发现并利用最细微漏洞的能力，以及新颖的持久化机制，都是强有力的迹象。）校方没有公布工具、日志或技术报告。因此记为 `ai_involvement: unverified`。本条记录的 `real_harm` 指入侵本身和远程访问中断，而不是数据丢失。

## 概要

**卡内基梅隆大学（CMU）首席信息官在 12 月 21 日致全校的信中写道，2026 年 12 月 18 日美国东部时间中午，学校“检测到针对我们计算系统的 AI 辅助攻击”。** 为控制攻击，这所位于匹兹堡的大学限制了对计算服务和部分网站的远程访问。Gmail、Canvas 和 Workday 等云服务未受影响。CMU 称已在周末确认攻击得到控制，设置了新的 VPN，并开始分阶段恢复远程访问；它“没有证据表明个人或机构数据被外传”。校方提到 AI 的理由是推断：据 Infosecurity Magazine 引述的声明，攻陷和扩散的速度、利用“最细微漏洞”的能力以及“新颖的持久化机制”是“强有力的迹象”。校方没有点名任何工具或攻击者，也没有说明入侵者如何进入、触及哪些系统，因此 AI 参与记为 `unverified`。杜克大学同一周在另外几起事件后收紧了网络访问；它没有把这些事件归因于 AI，也没有来源把两校的事件联系起来。

## 攻击链

```mermaid
flowchart LR
    A["入口和攻击者<br/>均未披露"]:::entry
    B["12 月 18 日中午（美东）：CMU 检测到<br/>其所称的“AI 辅助攻击”<br/>（推断，未经证实）"]:::step
    C["限制对计算服务和部分网站的<br/>远程访问；云服务未受影响"]:::step
    D["周末确认已控制；<br/>分阶段恢复远程访问；<br/>没有数据被窃的证据"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**CMU 的说法。** 首席信息官 Stan Waddell 在 12 月 21 日致全体师生员工的信中写道：“At noon, ET, the university detected an AI-assisted attack on our computing systems. We immediately worked to contain the attack by restricting remote access to university computing services and some websites, which allowed us to assess its impact.”（美国东部时间中午，学校检测到针对我们计算系统的 AI 辅助攻击。我们立即着手控制，限制了对学校计算服务和部分网站的远程访问，从而得以评估其影响。）他把这次事件称为入侵，称评估“接近完成”，并写道：“we have no evidence that personal or institutional data was exfiltrated.”（我们没有证据表明个人或机构数据被外传。）CBS Pittsburgh 把发现时间写为“12 月 18 日上午”，校方自己的信中写的是中午。

**为什么说是 AI。** 信中没有给出理由，只说 AI 辅助攻击“行动可以异常迅速，并快速扩散”。Infosecurity Magazine 引述了校方的解释：速度、发现并利用极小漏洞的能力，以及新型持久化手法是“强有力的迹象”。这是根据行为作出的判断，而不是识别出了某个工具。CMU 没有公布任何指标。安全公司 Approov 的 Ted Miracco 在 Dark Reading 中泛泛谈到这类说法时提醒：“'AI did it' should be a finding, not an explanation for being caught off guard”（“是 AI 干的”应当是调查结论，而不是措手不及的借口）。

**新的访问规则早有计划。** 当天上午 8 点，即检测到攻击前四小时，CMU 已转入“默认保护”（default-protect）模式，取消了对某些服务的远程访问。Waddell 写明这是“按原计划”进行，校方的官方邮件列表中也有一封 12 月 7 日的通知，标题为“VPN Required for Off-Campus Access Beginning Dec. 18”（12 月 18 日起校外访问须使用 VPN）。Dark Reading 把这一转变写成对攻击的反应，CMU 自己的文件不支持这种说法。中午之后追加的限制才是对攻击的反应。

**影响与恢复。** 院系网站和校园网上的其他服务无法从校外访问，校内服务则照常运行。Gmail、Google Calendar、Canvas、Slate 和 Workday 运行在云端，没有中断。周末期间，CMU 确认攻击得到控制，增设新的 VPN，并在安全审查后逐个系统恢复远程访问。Waddell 指出“旧软件尤其脆弱”，但没有说旧软件就是入口。

**杜克大学，仅作背景。** 同一周，杜克大学通报 Duke Stores、福库商学院、三一文理学院和其 GitLab 实例受事件影响，并把原定 2027 年实施的“默认拒绝”网络策略提前。其首席信息安全官 Nick Tripp 说，“attacks, increasingly powered by AI tools, are ongoing and constant”（越来越多由 AI 工具驱动的攻击持续不断）。这是泛指。杜克大学没有把自己的事件归因于 AI，WRAL 报道它“没有说明是否认为涉及人工智能”。Infosecurity Magazine 和 Dark Reading 的标题却把两校都写成 AI 攻击的受害者。所读来源均未把两校的事件联系起来，杜克大学的事件不计入本条的分类。

**尚不清楚的事项。** 攻击者是谁、如何进入；哪些系统、多少系统被攻陷；入侵何时开始；如果用了 AI 工具，是哪一种。CMU 承诺寒假后公布后续措施，但没有承诺发布技术报告。

**如何分级。** `incident`：校方确认其生产系统遭到入侵。标 `WEAPON`，因为校方把攻击归因于 AI 辅助；该标签与这一说法带有同样的不确定性。`real_harm: true` 针对入侵本身和多日的远程访问受限。评 `medium`：只涉及一所机构，数日内得到控制，云服务未受影响，没有数据被窃的证据，与美国律师协会条目一致。可信度 `A`：受害方自己的信件确认了事件；AI 说法的理由只见于 Infosecurity Magazine 的引述。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | 卡内基梅隆大学：关于 CMU 网络安全事件与服务恢复的更新，首席信息官致全校信（PDF，2026-12-21） | <https://www.cmu.edu/computing/verify/12.21.26_campus_update.pdf> |
| 2 | 卡内基梅隆大学：邮件核验页，官方全校邮件列表 | <https://www.cmu.edu/computing/verify/> |
| 3 | Infosecurity Magazine：杜克大学与 CMU 限制在线访问（2026-12-23） | <https://www.infosecurity-magazine.com/news/duke-university-cmu-restrict/> |
| 4 | CBS Pittsburgh：卡内基梅隆大学遭 AI 辅助网络攻击 | <https://www.cbsnews.com/pittsburgh/news/carnegie-mellon-ai-assisted-cyberattack> |
| 5 | Dark Reading（2026-12-23；通过 Wayback Machine 2026-12-24 的存档阅读） | <https://www.darkreading.com/cyberattacks-data-breaches/carnegie-mellon-duke-ai-assisted-cyberattacks> |
| 6 | WRAL：杜克大学与卡内基梅隆大学遭攻击 | <https://www.wral.com/news/local/duke-carnegie-mellon-cyber-attack-december-2026/> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-12-18`（原始：据 CMU，2026-12-18 美国东部时间中午检测到攻击；2026-12-19/20 周末确认得到控制；2026-12-21 正分阶段恢复；入侵开始时间未披露，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) |
| 评级 | **中** `medium` |
| 可信度 | **A**——CMU 自己致全校的信；CBS Pittsburgh、Infosecurity Magazine、Dark Reading 和 WRAL 作了报道。AI 说法的理由只有 Infosecurity Magazine 引述 |
| 真实伤害 | 有——大学系统遭入侵，对计算服务和网站的远程访问受限多日；据 CMU，没有数据被窃的证据 |
| AI 参与 | 未经证实 `unverified`——CMU 根据速度、对细微漏洞的利用和持久化手法推断有 AI 辅助；没有公布工具或证据 |
| 地区 | [美国](../../../../regions/us.md) |
| 档案 ID | `2026-12-18-carnegie-mellon-ai-assisted-attack` |

<sub>**分类理由：** 校方确认遭到入侵，并称其有 AI 辅助（`WEAPON`），因此切断远程访问，故为 `incident`；`real_harm: true` 针对入侵和服务受限，而不是数据丢失。评 `medium`：只涉及一所机构，数日内得到控制，没有数据被窃的证据。`ai_involvement: unverified`，因为 AI 标签是根据攻击行为作出的推断。杜克大学的事件仅作背景。分级标准见 [severity.md](../../../../taxonomy/severity.md) 和 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-11-24` [美国律师协会网站下线逾一周，该会称遭遇“大量 AI 驱动的恶意活动”](../2026-11/2026-11-24-american-bar-association-ai-powered-website-outage.md)<br>  <sub>另一家因其所称的 AI 驱动活动而中断服务、但未给出证据的美国机构</sub>
- `2026-12-16` [CSG 因其认为是“AI 辅助网络攻击”的事件下线计费系统与 CSG Forte 支付系统，美国多个县、公用事业公司和租金平台的支付与账单服务中断](2026-12-16-csg-forte-payments-ai-assisted-cyberattack.md)<br>  <sub>两天前使用同样“AI 辅助”说法、同样提到速度的公司</sub>
- `2026-12-04` [希腊称国家核心数字政务系统遭遇其经历过的最严重攻击之一，部长称入侵尝试的模式与 AI 工具相似](2026-12-04-greece-government-services-ai-assisted-attack.md)<br>  <sub>另一起由官方根据攻击模式推断使用了 AI 的事件</sub>
- `2026-11-12` [“KimJEN”公开韩国多所大学数据：S2W 在文件中发现 ARTEX 和 Prtseek 痕迹，行为者否认使用 ARTEX，其关联者称痕迹是故意留下的](../2026-11/2026-11-12-kimjen-korean-universities-artex-prtseek.md)<br>  <sub>针对大学的攻击，其中发现了 AI 攻击工具的痕迹，但存在争议</sub>

---

[← English original](../../../2026-12/2026-12-18-carnegie-mellon-ai-assisted-attack.md) · [2026-12 index](../../../2026-12/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
