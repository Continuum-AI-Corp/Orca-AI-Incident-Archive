---
id: 2026-12-15-unit42-inception-com-extortion-artex
lang: zh
source: incidents/2026-12/2026-12-15-unit42-inception-com-extortion-artex.md
title: "Unit 42 将 ARTEX 与 Com 关联的勒索品牌 Inception 挂钩：该 agentic 框架被用来获取数据，Inception 随后用这些数据勒索了至少一名受害者"
summary: |
  **2026 年 12 月 15 日，Palo Alto Networks 旗下 Unit 42 发布威胁简报，把 ARTEX agentic 攻击框架的使用与 Inception（追踪编号 CL-CRI-1331）挂钩。Inception 是与 Com 关联的数据勒索品牌，通常靠语音钓鱼和仿冒受害者登录门户的钓鱼工具包进入目标。** 在 Unit 42 调查的一起 Inception 勒索事件中，攻击者用 ARTEX 的 api-recon 技能枚举了受害者的基础设施；攻击来源 IP 曾短暂暴露一个开在 8787 端口的 ARTEX 控制台，攻击者还留下了以 i#### 命名的目录、带 artex<n>@ 前缀的临时邮箱和任务文件。Unit 42 研究员 Matt Brady 对 The Register 表示，至少在一次调查中，Unit 42 确认 ARTEX 被用来获取数据，Inception 随后用这些数据勒索了至少一名受害者；他还说这场攻击很可能波及医疗、制造、科技和零售行业的机构。Unit 42 无法判断是 Inception 自己的成员在运行 ARTEX，还是像找初始访问经纪人那样从 ARTEX 操作者手里买来访问权限。Brady 称，这是 Unit 42 首次看到 agentic 攻击框架与 Com 关联的攻击者之间存在联系。被勒索的受害者未被披露。
---

# Unit 42 将 ARTEX 与 Com 关联的勒索品牌 Inception 挂钩：该 agentic 框架被用来获取数据，Inception 随后用这些数据勒索了至少一名受害者

<sub>Unit 42 ties ARTEX to Inception, a Com-affiliated extortion brand: the agentic framework was used to obtain data that Inception then used to extort at least one victim</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: B](https://img.shields.io/badge/confidence-B-2359A8?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

## 概要

**2026 年 12 月 15 日，Palo Alto Networks 旗下 Unit 42 发布威胁简报，把 ARTEX agentic 攻击框架的使用与 Inception（追踪编号 CL-CRI-1331）挂钩。Inception 是与 Com 关联的数据勒索品牌，通常靠语音钓鱼和仿冒受害者登录门户的钓鱼工具包进入目标。** 在 Unit 42 调查的一起 Inception 勒索事件中，攻击者用 ARTEX 的 api-recon 技能枚举了受害者的基础设施；攻击来源 IP 曾短暂暴露一个开在 8787 端口的 ARTEX 控制台，攻击者还留下了以 i#### 命名的目录、带 artex<n>@ 前缀的临时邮箱和任务文件。Unit 42 研究员 Matt Brady 对 The Register 表示，至少在一次调查中，Unit 42 确认 ARTEX 被用来获取数据，Inception 随后用这些数据勒索了至少一名受害者；他还说这场攻击很可能波及医疗、制造、科技和零售行业的机构。Unit 42 无法判断是 Inception 自己的成员在运行 ARTEX，还是像找初始访问经纪人那样从 ARTEX 操作者手里买来访问权限。Brady 称，这是 Unit 42 首次看到 agentic 攻击框架与 Com 关联的攻击者之间存在联系。被勒索的受害者未被披露。

## 攻击链

```mermaid
flowchart LR
    A["Inception（CL-CRI-1331）：与 Com 关联的<br/>勒索品牌，通常靠语音钓鱼和<br/>仿冒登录门户的钓鱼工具包进入"]:::entry
    B["ARTEX 的 api-recon 技能枚举受害者<br/>基础设施；来源 IP 短暂暴露<br/>8787 端口上的 ARTEX 控制台"]:::step
    C["用 ARTEX 取得数据：由 Inception 自己操作，<br/>还是向出售访问权限的<br/>ARTEX 操作者购买（尚无定论）"]:::step
    D["数据发布到 Inception 泄露站点，<br/>并被用来勒索至少一名受害者；<br/>攻击范围波及四个行业"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**简报内容。** Unit 42 于 12 月 15 日发布的 timely threat intel 简报由 Reese Lewis 和 Matt Brady 撰写，称 Unit 42 将 Inception（CL-CRI-1331）作为“与 Com 关联的勒索品牌”追踪，与 Com 关联的攻击集群背后的攻击者“通常通过语音钓鱼和针对受害者登录门户定制的钓鱼工具包获得初始访问”。简报说，CL-CRI-1331 背后的团伙，“或与该团伙合作的攻击者，代表了常规打法的变化，也意味着在自身环境中发现 ARTEX 的防守方，面对的可能是与 Com 关联的勒索攻击者”。

**证据。** 在 Unit 42 调查的那起 Inception 勒索事件中，“攻击者用 api-recon 技能枚举了基础设施”。“来源 IP 地址曾短暂暴露一个开在 8787 端口的 ARTEX 控制台”，攻击者还“无意中暴露了 ARTEX 的证据，包括以 i#### 开头的目录、带 artex<n>@ 前缀的临时邮箱和任务文件”。简报列出四个与 ARTEX 相关的 User-Agent 字符串作为指标：`Mozilla/5.0 (spa-api-recon)`、`Mozilla/5.0 (spa-api-recon spider)`、`Mozilla/5.0 (artex-recon)` 和 `python-requests/2.34.2`。简报还说，初步调查“发现了对医疗、制造、高科技和零售行业机构更广泛的攻击”。

**造成的伤害。** Brady 对 The Register 表示，Unit 42 是根据发布在 Inception 数据泄露站点、同时也发给受害机构的被盗数据建立这一关联的，其中的痕迹包括与 ARTEX 使用相符的 User-Agent 字符串。“至少在一次调查中，我们能够确认 ARTEX 被用来获取数据，而这些数据最终被 Inception 用来勒索至少一名受害者。”CyberScoop 报道称，Unit 42 认为新一批数据很可能是用 ARTEX 获取的，其副标题称这一结论具有“中到高的可信度”；简报本身并没有这一说法。

**谁在运行 ARTEX。** Unit 42 不知道。Brady 对 The Register 说：“要么与 Inception 相关的攻击者如今正利用 ARTEX 这类 agentic 攻击框架建立初始访问，并把攻击生命周期中比以往任何时候都多的环节自动化；要么他们在与其他 ARTEX 操作者合作——我此前没听说过这种情况。”第二种可能类似初始访问经纪人的合作模式。调查仍在进行，Unit 42 尚不清楚入侵者是像该团伙惯常那样冒充 IT 服务台打电话进入，还是用该框架寻找并利用了漏洞。Brady 对 CyberScoop 表示，Inception 并没有放弃惯用手法：“我们仍然看到 Inception 等与 Com 关联的攻击者搭建仿冒企业登录页面的钓鱼网站，以窃取用户凭据获得初始访问。”

**这个团伙。** CyberScoop 报道，Inception 于 11 月出现，并公布了一份首批受害者名单，其中包括 AMD、Cigna Healthcare、Paychex 和 Henry Schein；这些是该团伙自己的说法，来源中没有把其中任何一家与 ARTEX 联系起来。The Register 指出，一些研究人员推测 Inception 是 ShinyHunters 改头换面后的品牌，或至少包括该团伙的前成员。Com 是一个松散的线上团体网络，其成员从事黑客攻击、虚假报警（swatting）、勒索和暴力活动。

**“首次”。** Brady 对 CyberScoop 说：“这是我们第一次看到像 ARTEX 这样的 agentic 攻击框架（AOF）与 Inception 这类与 Com 关联的攻击者之间存在联系。”The Hacker News 也称，这是该群体的关联攻击者首次使用此类工具。本条是本档案中第一条关于 Inception 或与 Com 关联团伙的记录。

**尚不清楚的。** 被勒索的受害者是谁；入侵发生在何时；攻击者如何进入；是 Inception 成员自己运行 ARTEX，还是买来了访问权限或数据；以及四个行业中还有哪些机构遭到攻击。

**如何评级。** `incident`：Unit 42 调查了一起真实的勒索案，称 ARTEX 被用来获取勒索受害者所用的数据。`WEAPON`：agentic 攻击框架被用于攻击受害者的基础设施；`EXFIL`：数据离开受害者并被发布到泄露站点。`high`：已确认至少一家机构遭勒索，并报告了更大范围的攻击，但只确认了一名受害者，且未披露名称。`confidence: B`：安全厂商带可核验指标的研究简报，CyberScoop 和 The Register 分别独立报道，且各自采访了研究员；没有受害方披露。`ai_involvement: confirmed`：Unit 42 在事件中发现了 ARTEX 控制台、技能和 User-Agent 痕迹；未解决的是谁在操作，而不是是否使用了它。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | Unit 42 timely threat intel：ARTEX Agentic Offensive Framework (AOF) Use Tied to CL-CRI-1331 (Inception Extortion Brand)，Reese Lewis、Matt Brady（2026-12-15） | <https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-15-ARTEX-use-in-CL-CRI-1331-activity.txt> |
| 2 | CyberScoop：Com-linked extortion group shows signs of using ARTEX（2026-12-16；采访 Matt Brady） | <https://cyberscoop.com/unit-42-com-extortion-group-inception-artex-ai-framework/> |
| 3 | The Register：Inception joins the ARTEX hacking party（2026-12-17；采访 Matt Brady） | <https://www.theregister.com/cyber-crime/2026/12/17/inception-joins-the-artex-hacking-party/5317534> |
| 4 | The Hacker News：ThreatsDay 简报（2026-12-18） | <https://thehackernews.com/2026/12/threatsday-18-second-account-hijack-ai.html> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-12-15`（原始：Unit 42 timely threat intel 简报的日期；事件本身的日期未披露；CyberScoop 采访 2026-12-16 发表，The Register 采访 2026-12-17 发表，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) [`EXFIL`](../../../../taxonomy/types.md#exfil) |
| 评级 | **高** `high` |
| 可信度 | **B**——Unit 42 带指标的研究简报；CyberScoop 与 The Register 分别采访了研究员；没有受害方披露 |
| 真实伤害 | 有——Unit 42 确认 ARTEX 被用来获取数据，Inception 用这些数据勒索了至少一名受害者 |
| AI 参与 | 已确认 `confirmed`——事件中发现了 ARTEX 的 api-recon 技能、暴露的 ARTEX 控制台和 ARTEX User-Agent 字符串；谁在操作尚无定论 |
| 地区 | [全球](../../../../regions/global.md) |
| 档案 ID | `2026-12-15-unit42-inception-com-extortion-artex` |

<sub>**分类理由：** Unit 42 调查的一起真实勒索案，agentic 攻击框架 ARTEX 被用来获取数据（`WEAPON`），这些数据随后被发布到泄露站点并用于勒索受害者（`EXFIL`），故为 `incident`、`real_harm: true`。评 `high`：确认一名遭勒索的受害者，并报告了更大范围的攻击，均未披露名称。`confidence: B`：带指标的厂商研究简报，经独立媒体报道并采访研究员。Inception 是自己运行 ARTEX 还是购买访问权限尚无定论，按此记录。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-11-05` ["自动驾驶式黑客"：Check Point 从缴获的操作者控制台还原 ARTEX 网络犯罪战役](../2026-11/2026-11-05-artex-hacking-on-autopilot-cybercrime.md)<br>  <sub>此前同样通过暴露的控制台发现的、以牟利为目的的团伙运行 ARTEX 的证据</sub>
- `2026-12-03` [Triple Whale 称使用 ARTEX 框架的 AI agent 攻入其系统](2026-12-03-triple-whale-artex-ai-agents-breach.md)<br>  <sub>另一起以客户数据被盗告终、由受害方自己点名的 ARTEX 入侵</sub>
- `2026-11-27` [College Board 称攻击者借“先进 AI 工具”侵入其账户创建与 CSS Profile 系统](../2026-11/2026-11-27-college-board-ai-tools-account-breach.md)<br>  <sub>CyberScoop 同样将其与 ARTEX 使用联系起来的一起数据泄露</sub>

---

[← English original](../../../2026-12/2026-12-15-unit42-inception-com-extortion-artex.md) · [2026-12 index](../../../2026-12/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
