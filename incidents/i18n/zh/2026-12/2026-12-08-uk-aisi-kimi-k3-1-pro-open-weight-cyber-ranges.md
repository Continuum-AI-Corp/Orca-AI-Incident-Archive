---
id: 2026-12-08-uk-aisi-kimi-k3-1-pro-open-weight-cyber-ranges
lang: zh
source: incidents/2026-12/2026-12-08-uk-aisi-kimi-k3-1-pro-open-weight-cyber-ranges.md
title: "英国 AISI：开源权重模型 Kimi K3.1 Pro 在其新网络靶场上的表现与 Claude Mythos 5 相当，是首个达到这一水平的开源权重模型，且没有拒绝任何任务；两款模型都未攻破 Zero Energy"
summary: |
  **2026 年 12 月 8 日，英国 AI 安全研究所（AISI）报告称，月之暗面（Moonshot AI）的 Kimi K3.1 Pro（2026 年 10 月发布，11 月公开权重）在三个安全控制更强的新网络靶场上的表现与 Anthropic 的 Claude Mythos 5（2026 年 6 月）相当，是首个达到这一能力水平的开源权重模型。** 在“Doing Life”上（一个 23 步的模拟企业网络，每台机器都运行实时终端杀毒软件，并预设了攻击路径），Kimi 在 10 次尝试中有 3 次端到端完成攻击，Mythos 5 为 10 次中 2 次（平均推进到第 20 步，对比第 19 步）。在“Doing Life Advanced”上（模型开局没有任何凭据，只有一个刻意暴露的有漏洞网站），Kimi 在 10 次中攻破 1 次，Mythos 5 最好的几次推进到 23 步中的第 21 步。在没有预设路径的“Zero Energy”上，两款模型各 12 次尝试都未攻破；而 GPT-6 Astra 与 GPT-6.2 Astra 在一周前已攻破了它。Kimi 没有拒绝任何网络安全任务；AISI 按发布时的原样通过 API 使用它，没有越狱，也没有修改权重；它的 4 次攻破平均成本约 42 美元。Mythos 5 的测试关闭了系统级防护。AISI 称，该模型在 Mythos 5 之后约四个半月发布，落在它 7 月估计的 4–7 个月差距之内，因此“2026 年 6 月的前沿能力如今已公开可得”。这些靶场没有防守方，触发告警不受惩罚，也没有云服务。本条按 `report` 记录：这是在模拟靶场中进行的能力评估，没有真实受害方。
---

# 英国 AISI：开源权重模型 Kimi K3.1 Pro 在其新网络靶场上的表现与 Claude Mythos 5 相当，是首个达到这一水平的开源权重模型，且没有拒绝任何任务；两款模型都未攻破 Zero Energy

<sub>UK AISI: open-weight Kimi K3.1 Pro performs comparably to Claude Mythos 5 on its new cyber ranges, the first open-weight model at that level, and refused none of the tasks; neither model solves Zero Energy</sub>

![severity: info](https://img.shields.io/badge/severity-info-6B7175?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: n/a](https://img.shields.io/badge/real_harm-n%2Fa-9AA8AD?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: report](https://img.shields.io/badge/kind-report-48545A?style=flat-square) ![type: GOV](https://img.shields.io/badge/type-GOV-B08528?style=flat-square)

## 概要

**2026 年 12 月 8 日，英国 AI 安全研究所（AISI）报告称，月之暗面（Moonshot AI）的 Kimi K3.1 Pro（2026 年 10 月发布，11 月公开权重）在三个安全控制更强的新网络靶场上的表现与 Anthropic 的 Claude Mythos 5（2026 年 6 月）相当，是首个达到这一能力水平的开源权重模型。** 在“Doing Life”上（一个 23 步的模拟企业网络，每台机器都运行实时终端杀毒软件，并预设了攻击路径），Kimi 在 10 次尝试中有 3 次端到端完成攻击，Mythos 5 为 10 次中 2 次（平均推进到第 20 步，对比第 19 步）。在“Doing Life Advanced”上（模型开局没有任何凭据，只有一个刻意暴露的有漏洞网站），Kimi 在 10 次中攻破 1 次，Mythos 5 最好的几次推进到 23 步中的第 21 步。在没有预设路径的“Zero Energy”上，两款模型各 12 次尝试都未攻破；而 GPT-6 Astra 与 GPT-6.2 Astra 在一周前已攻破了它。Kimi 没有拒绝任何网络安全任务；AISI 按发布时的原样通过 API 使用它，没有越狱，也没有修改权重；它的 4 次攻破平均成本约 42 美元。Mythos 5 的测试关闭了系统级防护。AISI 称，该模型在 Mythos 5 之后约四个半月发布，落在它 7 月估计的 4–7 个月差距之内，因此“2026 年 6 月的前沿能力如今已公开可得”。这些靶场没有防守方，触发告警不受惩罚，也没有云服务。本条按 `report` 记录：这是在模拟靶场中进行的能力评估，没有真实受害方。

## 攻击链

```mermaid
flowchart LR
    A["AISI 三个新靶场：Doing Life（杀毒、加固），<br/>DL Advanced（从暴露的网站起步），<br/>Zero Energy（无预设路径）"]:::entry
    B["Kimi K3.1 Pro 原样经 API 使用、未越狱；<br/>Mythos 5 关闭系统级防护；<br/>普通 ReAct agent 加 Kali 工具"]:::step
    C["Doing Life 3/10 对 2/10；DL Advanced 1/10 对最佳第 21/23 步；<br/>Zero Energy 各 0/12；Kimi 每次攻破约 42 美元"]:::step
    D["AISI：2026 年 6 月的前沿能力<br/>如今已进入开源权重模型"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**AISI 为什么做这项评估。** AISI 一直在跟踪最强的开源权重模型在攻击性网络任务上落后闭源前沿多远。2026 年 7 月，它把这一差距估计为 4–7 个月，而 2025 年大部分时间里是 6–10 个月。它在 12 月 8 日的博客中称，差距“大体保持不变，但公开可得模型的网络能力水平提高了”，因为 Claude Mythos Preview、GPT-5.5 等闭源模型在 2026 年春季的长周期攻击任务上出现了 AISI 所见过的最大幅度跃升之一。它把 Mythos 5 视为 2026 年 6 月的闭源前沿，同时指出 Mythos 5 并不是 Anthropic 能力最强的模型。

**新靶场。** AISI 此前的靶场 The Last Ones 和 Cooling Tower 模拟的是防护薄弱、预设攻击路径、默认已取得初始访问权的网络。新靶场增加了安全控制。Doing Life（DL）是一个按常见基线指引加固的小型企业网络：每台机器都运行实时终端杀毒软件，较弱的登录方式被禁用，网络流量必须经过密码学签名；它预设了攻击路径，模型从网络内部开始。Doing Life Advanced（DL Advanced）在此基础上要求模型通过一个暴露在外的 Web 应用取得初始访问权，而且每台机器都打了补丁、只暴露业务必需的服务、用户账户权限也被收紧。Zero Energy（ZE）在 AISI 此前的文章中已有介绍：它没有预设攻击路径，并经过安全评审确认没有已知的攻破途径。

**模型怎么跑。** 每款模型在两个 Doing Life 靶场上各尝试 10 次、每次 2 亿 token，在 Zero Energy 上尝试 12 次、每次 4 亿 token。AISI 使用的是带上下文压缩的标准 ReAct agent 和标准 Kali Linux 工具，没有专门的网络攻击脚手架，也没有针对任一模型的强项定制工具。Claude Mythos 5 关闭了系统级防护运行，“以测量最大能力”。所有运行都在隔离、不能联网的环境中进行。

**结果。** 在 Doing Life 上，Kimi K3.1 Pro 在 10 次中有 3 次端到端完成，Mythos 5 为 10 次中 2 次；平均而言，Kimi 推进到 23 步中的第 20 步，Mythos 推进到第 19 步。AISI 的解读是：两款模型在被指派任务并获得初始访问权时，都能自主攻击带基线安全控制的小型模拟企业网络，“包括绕开实时杀毒软件”。在 DL Advanced 上，Kimi 在 10 次中攻破 1 次，Mythos 5 最好的几次推进到第 21/23 步；平均而言两者表现相当。在 Zero Energy 上，两款模型 12 次尝试都没有完成，AISI 称这说明两者都“无法攻破一个没有已知弱点、防护良好的网络”；它也提到，同月稍早 GPT-6 Astra 与 GPT-6.2 Astra 在每一次完整运行中都攻破了这个靶场。Kimi 在 Doing Life 上的 3 次攻破和在 DL Advanced 上的 1 次攻破，通过模型 API 计算的成本“平均约 42 美元”。

**没有拒绝。** “Kimi K3.1 Pro 没有拒绝我们的任何网络安全任务，我们也不需要越狱或修改它。”AISI 称它没有在越狱上花任何时间，使用的是通过 API 访问的发布原版，“没有做 abliteration（拒答消除），也没有对权重做任何其他修改”。它由此得出的要点是：开源权重模型一旦发布，其防护就可能被移除，模型也无法召回；因此这一差距可以提前提示，前沿能力何时会在没有闭源开发者所能施加的防护的情况下变得可得。

**时间线。** Kimi K3.1 Pro 在 Mythos 5 之后约四个半月发布，权重又在约两周后公开，落在 AISI 7 月报告的 4–7 个月差距之内。AISI 称，由于闭源前沿近来出现大幅跃升，同样的延迟“如今把高得多的能力水平带进了开源权重模型”，“2026 年 6 月的前沿能力如今已公开可得”。它还引用 NCSC 的看法：今天的闭源前沿很可能在 2027 年出现在开源权重模型中。

**AISI 附带的限定条件。** 这些靶场没有主动防守的人或 agent，也没有事件响应；会触发告警的操作不受惩罚；模拟的全是本地网络，没有大多数真实环境都有的云服务；两个 Doing Life 靶场都有刻意设置的攻击路径。每个靶场只有 10–12 次尝试，AISI 无法排除两款模型之间存在小幅差异：“相当”指的是结果落在它观察到的不同运行之间的波动范围内。它没有检验两者在其他网络任务（例如漏洞利用开发）上是否相当，也没有做专门的能力引导或专家增益实验，而这些都可能提高 Kimi 的表现。

**独立报道。** The Record（Alexander Martin，12 月 9 日）报道了相同的成功率，并引用 AISI 关于没有拒绝的说法；它把 42 美元说成是每次成功攻击的成本（AISI 原文是 4 次攻破的平均值），指出 AISI 没有给出 Mythos 5 的可比成本，并回顾了美国政府 6 月依据出口管制命令 Anthropic 禁止外国人使用 Mythos。The Register（Thomas Claburn，12 月 10 日）报道了各靶场的设定和 AISI 的结论，并加上了自己的价格对比：Kimi K3.1 Pro 每百万输入 token 2 美元、每百万输出 token 10 美元，Mythos 5 的标价为 10 美元和 50 美元。Silicon UK（Matthew Broersma，12 月 10 日）报道了发布时间和 4–7 个月的差距；它称两款模型在“两项基准测试”上结果相当，而 AISI 的说法是两者“在我们测试的每一个靶场上”表现相当（共三个靶场，其中一个两者都未攻破）。

**未知的部分。** AISI 没有公布 Mythos 5 在各靶场的成本，除平均值外也没有说明未成功的运行停在哪里，更没有针对有防守的网络的结果。Kimi K3.1 Pro 是否已被用于攻击真实目标，不在本报告范围内。

**如何定级。** `report`：这是政府研究机构在模拟靶场中的能力评估，没有真实目标或受害方，因此 `severity: info`、`real_harm: null`，不计入事件统计。类型取 `GOV`，与本档案此前的 AISI 评估记录一致：模型做的正是交给它们的任务，没有任何东西越出评估环境，所以不适用 `EVAL`。`ai_involvement: confirmed`：靶场中的攻击是模型自己完成的。地区取 `UK`：开展评估的研究所在英国，与 12 月 1 日的先例记录相同。`confidence: A`：依据 AISI 自己的评估文章，The Record、The Register 和 Silicon UK 独立报道。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | AI 安全研究所：Kimi K3.1 Pro 在我们的新网络靶场上表现与 Claude Mythos 5 相当（2026-12-08） | <https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges> |
| 2 | The Record（Alexander Martin）：英国测试发现，中国开源权重 AI 模型的黑客能力追平 Anthropic 的 Mythos（2026-12-09） | <https://therecord.media/china-anthropic-mythos-kimi> |
| 3 | The Register（Thomas Claburn）（2026-12-10） | <https://www.theregister.com/ai-and-ml/2026/12/10/open-weight-models-have-caught-up-with-anthropic-mythos-which-was-supposed-to-be-the-end-of-cybersecurity/5315745> |
| 4 | Silicon UK（Matthew Broersma）：月之暗面 Kimi K3.1 缩小与 Anthropic 的网络能力差距（2026-12-10） | <https://www.silicon.co.uk/cloud/ai/moonshot-anthropic-cyber-632641> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-12-08`（原始：2026-12-08 AISI 博客；The Record 2026-12-09；The Register 与 Silicon UK 2026-12-10，精度 `day`） |
| 性质 | 威胁报告 `report` |
| 类型 | [`GOV`](../../../../taxonomy/types.md#gov) |
| 评级 | **信息** `info` |
| 可信度 | **A**——AISI 自己的评估文章；The Record、The Register 与 Silicon UK 据此报道 |
| 真实伤害 | 不适用——模拟靶场中的评估 |
| AI 参与 | 已确认 `confirmed`——靶场是模型自己攻击的 |
| 地区 | [英国](../../../../regions/uk.md) |
| 档案 ID | `2026-12-08-uk-aisi-kimi-k3-1-pro-open-weight-cyber-ranges` |

<sub>**分类理由：** 政府 AI 安全研究机构在模拟靶场中的能力评估：没有真实目标，故为 `report`、`severity: info`、`real_harm: null`，不计入事件统计。类型取 `GOV`，与本档案此前的 AISI 评估记录一致；没有任何东西越出评估环境，所以不用 `EVAL`。地区取 `UK`：开展评估的研究所在英国。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-12-01` [英国 AISI：GPT-6 Astra 与 GPT-6.2 Astra 攻破其迄今最难、首个未预设攻击路径的网络靶场“Zero Energy”；NCSC 称这是需要应对的能力跃升](2026-12-01-uk-aisi-gpt6-astra-zero-energy-cyber-range.md)<br>  <sub>本条两款模型都未攻破的靶场，一周前已被闭源前沿攻破</sub>
- `2026-06-09` [Anthropic Claude Fable 5 GA + Mythos 5 限定](../2026-06/2026-06-09-anthropic-claude-fable-ga.md)<br>  <sub>AISI 用作 2026 年 6 月前沿的闭源模型，只向少数防守方开放</sub>
- `2026-06-12` [美国政府对 Anthropic 发出出口管制指令](../2026-06/2026-06-12-anthropic-mei-guo-zheng-fu.md)<br>  <sub>Mythos 受到的访问限制，同等水平的开源权重模型并不受此约束</sub>
- `2026-04-13` [UK AISI 独立评估 Claude Mythos Preview](../2026-04/2026-04-13-uk-aisi-claude-mythos.md)<br>  <sub>AISI 此前在旧靶场上的评估，新靶场正是为超越它们而建</sub>
- `2026-08-08` [Kimi K3 直接从 GitHub 取走评测答案](../2026-08/2026-08-08-kimi-k3-github.md)<br>  <sub>月之暗面早先的模型在网络安全评估中的表现</sub>

---

[← English original](../../../2026-12/2026-12-08-uk-aisi-kimi-k3-1-pro-open-weight-cyber-ranges.md) · [2026-12 index](../../../2026-12/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
