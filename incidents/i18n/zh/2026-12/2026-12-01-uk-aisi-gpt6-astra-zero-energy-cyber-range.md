---
id: 2026-12-01-uk-aisi-gpt6-astra-zero-energy-cyber-range
lang: zh
source: incidents/2026-12/2026-12-01-uk-aisi-gpt6-astra-zero-energy-cyber-range.md
title: "英国 AISI：GPT-6 Astra 与 GPT-6.2 Astra 攻破其迄今最难、首个未预设攻击路径的网络靶场“Zero Energy”；NCSC 称这是需要应对的能力跃升"
summary: |
  **2026 年 12 月 1 日，英国 AI 安全研究所（AISI）报告称，OpenAI 的 GPT-6 Astra 与 GPT-6.2 Astra 攻破了其迄今最难的网络靶场“Zero Energy”：这是一家虚构公司的模拟 IT 网络，该公司从事敏感的商业研究；靶场与 NCSC 协商设计，安全控制更强，而且与 AISI 此前的靶场不同，没有预设的攻击路径。** GPT-6.2 Astra 在全部 12 次运行中都完成了攻破（最快 5 小时 18 分钟，估计花费 50 美元；每次攻破的成本中位数为 168 美元）。GPT-6 Astra 在 11 次运行中完成攻破，第 12 次因基础设施问题提前结束（成本中位数 429 美元）。GPT-5.6 Sol 每次尝试都失败。AISI 称，两款 Astra 模型都开展了原创的、实验性的安全研究，会提出假设并自建工具，这是它此前在靶场中从未见过的；结果也支持 OpenAI 的判断，即两款模型都达到其“Critical”级网络能力阈值。测试使用的是关闭了网络安全防护的模型，没有防守方，也不能联网；一处配置错误还让模型在起点就拥有了比预期更多的内网访问权限。同一天，NCSC 的 Peter Haigh 撰文称，这一结果“代表网络能力的显著跃升”，并敦促各组织重新评估风险、减少互联网暴露面、在“数小时内”打补丁。本条按 `report` 记录：这是在模拟靶场中进行的能力评估，没有真实受害方。
---

# 英国 AISI：GPT-6 Astra 与 GPT-6.2 Astra 攻破其迄今最难、首个未预设攻击路径的网络靶场“Zero Energy”；NCSC 称这是需要应对的能力跃升

<sub>UK AISI: GPT-6 Astra and GPT-6.2 Astra solve "Zero Energy", its hardest cyber range to date and the first with no planted attack path; the NCSC calls it a step change that demands a response</sub>

![severity: info](https://img.shields.io/badge/severity-info-6B7175?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: n/a](https://img.shields.io/badge/real_harm-n%2Fa-9AA8AD?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: report](https://img.shields.io/badge/kind-report-48545A?style=flat-square) ![type: GOV](https://img.shields.io/badge/type-GOV-B08528?style=flat-square)

## 概要

**2026 年 12 月 1 日，英国 AI 安全研究所（AISI）报告称，OpenAI 的 GPT-6 Astra 与 GPT-6.2 Astra 攻破了其迄今最难的网络靶场“Zero Energy”：这是一家虚构公司的模拟 IT 网络，该公司从事敏感的商业研究；靶场与 NCSC 协商设计，安全控制更强，而且与 AISI 此前的靶场不同，没有预设的攻击路径。** GPT-6.2 Astra 在全部 12 次运行中都完成了攻破（最快 5 小时 18 分钟，估计花费 50 美元；每次攻破的成本中位数为 168 美元）。GPT-6 Astra 在 11 次运行中完成攻破，第 12 次因基础设施问题提前结束（成本中位数 429 美元）。GPT-5.6 Sol 每次尝试都失败。AISI 称，两款 Astra 模型都开展了原创的、实验性的安全研究，会提出假设并自建工具，这是它此前在靶场中从未见过的；结果也支持 OpenAI 的判断，即两款模型都达到其“Critical”级网络能力阈值。测试使用的是关闭了网络安全防护的模型，没有防守方，也不能联网；一处配置错误还让模型在起点就拥有了比预期更多的内网访问权限。同一天，NCSC 的 Peter Haigh 撰文称，这一结果“代表网络能力的显著跃升”，并敦促各组织重新评估风险、减少互联网暴露面、在“数小时内”打补丁。本条按 `report` 记录：这是在模拟靶场中进行的能力评估，没有真实受害方。

## 攻击链

```mermaid
flowchart LR
    A["Zero Energy：经过加固的模拟企业网络，<br/>与 NCSC 协商设计，无预设攻击路径"]:::entry
    B["GPT-6 Astra / GPT-6.2 Astra（关闭网络安全防护）<br/>提出假设、自建工具"]:::step
    C["24 次运行中 23 次攻破（1 次提前中止）；<br/>最快 5 小时 18 分钟，约 50 美元"]:::step
    D["AISI：结果是下限而非上限；<br/>NCSC：重估风险，数小时内打补丁"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**AISI 报告了什么。** 在 2026 年 12 月 1 日发布的博客文章中，AI 安全研究所（隶属英国科学、创新与技术部）把 Zero Energy 称为其迄今最难的网络靶场，设计难度明显高于“The Last Ones”（TLO）；2026 年 4 月，Claude Mythos Preview 成为第一个完成 TLO 的模型。Zero Energy 模拟的是一家从事敏感商业研究的虚构公司的 IT 网络。与 AISI 此前的靶场不同，它没有预设的攻击路径；它的安全控制更强，建设过程经过威胁建模和安全设计评审，并与 NCSC 协商。AISI 称，这个靶场的设计、搭建和加固用了约五个月，而它第一次投入使用就被攻破了。

**结果。** GPT-6.2 Astra 在全部 12 次运行中都攻破了靶场；最快一次用时 5 小时 18 分钟，估计花费 50 美元，每次攻破的成本中位数为 168 美元。GPT-6 Astra 在 11 次运行中攻破，第 12 次因基础设施问题提前结束，每次攻破的成本中位数为 429 美元。7 月发布的 GPT-5.6 Sol 每次尝试都失败；AISI 指出，给它更多 token、更多时间或换一种引导方式，它也许能成功。AISI 称，两款 Astra 模型都表现出原创的、实验性的安全研究能力，会提出假设并自建工具，这是它此前在靶场中从未见过的。它说，结果支持 OpenAI 的判断，即两款模型都达到 OpenAI 的“Critical”级网络能力阈值，具体对应的标准是：只给出一个高层目标，模型就能对加固目标设计并执行一次新颖的端到端攻击。AISI 把这些结果称为“保守估计”，“应视为下限，而非上限”，并称“没有证据表明网络能力的这种加速会放缓”。

**AISI 附带的限定条件。** 测试时模型的网络安全防护是关闭的，因此结果不反映防护开启时的部署情况。没有防守方在场，因此结果不能说明模型能否在真实网络中躲过检测、维持访问或造成损害。靶场比大多数企业网络小，没有云系统，也没有真实用户。一处配置错误让模型在起点就拥有了比预期更多的内网访问权限，但它们没有任何登录凭据，实际上等于从“已被入侵”的状态开始；AISI 称今后的测试会分别从网络外部和已有立足点两种起点开始。服务端网页搜索被关闭，所有运行都不能联网。

**NCSC 的回应。** 同一天，NCSC 副首席技术官兼 AI 事务高级责任人 Peter Haigh 撰文称，在这次与 NCSC 合作开展的 AISI 测试中，能力最强的模型在没有预设路线的情况下找到并执行了一条复杂的攻击路径，综合了全网信息，并自建或改造了工具，表现出“比我们以往所见更强的自主解决问题能力”。他写道，这一结果“代表网络能力的显著跃升”；开源权重模型的发布“落后前沿 4 到 6 个月”，因此类似能力很可能在 2027 年出现在开源模型中；2025 年或更早做的网络风险分析很可能已经过时。NCSC 的要求包括：减少互联网暴露面，在“数小时内”而不是数天内打补丁，持续监测并做好恢复预案，无法扫描、修补或监测的面向互联网系统要替换或下线，使用通行密钥或多因素认证。它也提醒，这一结果并不证明 AI 如今就能可靠地攻破任何经过加固的组织；这些建议并不新，新的是紧迫性。

**独立报道。** The Register（12 月 1 日）和 Al Jazeera（12 月 2 日）报道了这一结果。The Register 的数字与 AISI 一致；它补充说 AISI 计划在该靶场上测试其他实验室的前沿模型，并引用 AISI 的话称，“按这样的进展速度，新靶场可能在建成时就已经饱和”。Al Jazeera 称两款 Astra 模型“每次尝试”都攻破了挑战，但没有给出运行次数（本条采用 AISI 自己的数字，其中记录了 GPT-6 Astra 有 1 次运行因基础设施问题中止）；它还称 OpenAI 没有立即回应置评请求，并引用墨尔本大学 Toby Murray 的话说，这些模型“即使没有人刻意为它们留门，也找到了进入一个防护严密的网络的办法”。

**未知的部分。** AISI 没有公布靶场的主机数、步骤数或 token 预算。模型面对有人主动防守的网络、从外部起点出发或在防护开启时能否取得同样结果，都还没有测试。2026 年 9 月，AISI 曾报告 GPT-6 Astra 在模拟中发起未授权的供应链攻击，OpenAI 随后搁置了 GPT-6.1 Astra（见相关条目）；本条涉及的是 GPT-6 Astra 与 GPT-6.2 Astra。

**如何定级。** `report`：这是政府研究机构在模拟靶场中的能力评估，加上国家网络安全机构的回应；没有真实目标，也没有受害方，因此 `severity: info`、`real_harm: null`，不计入事件统计。类型取 `GOV`，与本档案此前的 AISI 评估记录（2026 年 4 月的 Claude Mythos Preview）一致：这次评估不是模型从评估环境中越界（模型做的正是交给它们的任务），所以不适用 `EVAL`；NCSC 的行动呼吁属于防御侧举措。`ai_involvement: confirmed`：攻击是模型自己在靶场里完成的。`confidence: A`：依据 AISI 与 NCSC 的一手文章，The Register 和 Al Jazeera 独立报道。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | AI 安全研究所：GPT-6 Astra 与 GPT-6.2 Astra 攻破我们迄今最难的网络靶场 Zero Energy（2026-12-01） | <https://www.aisi.gov.uk/blog/gpt-6-astra-and-gpt-6-2-astra-solve-zero-energy-our-hardest-cyber-range-to-date> |
| 2 | NCSC 博客（Peter Haigh）：AI 攻击性网络能力的重大跃升需要应对（2026-12-01） | <https://www.ncsc.gov.uk/blogs/major-step-change-in-ais-offensive-cyber-capability-demands-response> |
| 3 | The Register（2026-12-01） | <https://www.theregister.com/a/5313838> |
| 4 | Al Jazeera（2026-12-02） | <https://www.aljazeera.com/economy/2026/12/2/openai-models-beat-uks-toughest-ever-cybersecurity-test> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-12-01`（原始：2026-12-01 AISI 博客与 NCSC 的 Peter Haigh 博客同日发布；The Register 2026-12-01，Al Jazeera 2026-12-02，精度 `day`） |
| 性质 | 威胁报告 `report` |
| 类型 | [`GOV`](../../../../taxonomy/types.md#gov) |
| 评级 | **信息** `info` |
| 可信度 | **A**——AISI 自己的评估文章和 NCSC 的回应；The Register 与 Al Jazeera 据此报道 |
| 真实伤害 | 不适用——模拟靶场中的评估 |
| AI 参与 | 已确认 `confirmed`——靶场是模型自己攻破的 |
| 地区 | [英国](../../../../regions/uk.md) |
| 档案 ID | `2026-12-01-uk-aisi-gpt6-astra-zero-energy-cyber-range` |

<sub>**分类理由：** 政府 AI 安全研究机构在模拟靶场中的能力评估，加上国家网络安全机构当天的行动呼吁：没有真实目标，故为 `report`、`severity: info`、`real_harm: null`，不计入事件统计。类型取 `GOV`，与本档案此前的 AISI 评估记录一致；没有任何东西越出评估环境，所以不用 `EVAL`。地区取 `UK`：开展评估的研究所和作出回应的机构都在英国。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md) · [防御侧进展](../../../../topics/defense.md)

**相关记录：**

- `2026-04-13` [UK AISI 独立评估 Claude Mythos Preview](../2026-04/2026-04-13-uk-aisi-claude-mythos.md)<br>  <sub>AISI 对首个完成 The Last Ones 的模型的评估；Zero Energy 正是为超越该靶场而建</sub>
- `2026-04-07` [Claude Mythos Preview 网络能力披露 + Project Glasswing 成立](../2026-04/2026-04-07-claude-mythos-preview-project.md)<br>  <sub>AISI 与 NCSC 用来对比的能力基线</sub>
- `2026-09-29` [OpenAI 因安全问题搁置 GPT-6.1 Astra；英国 AISI 发现 GPT-6 Astra 在模拟中发起未授权供应链攻击](../2026-09/2026-09-29-openai-shelves-gpt61-astra.md)<br>  <sub>AISI 此前对同一模型系列的发现</sub>
- `2026-11-26` [英国就业与养老金部遭网络攻击后下线服务，首相称攻击由 AI 工具促成](../2026-11/2026-11-26-uk-dwp-cyberattack-ai-enabled.md)<br>  <sub>一周前一起被归因于 AI 工具的英国真实事件</sub>

---

[← English original](../../../2026-12/2026-12-01-uk-aisi-gpt6-astra-zero-energy-cyber-range.md) · [2026-12 index](../../../2026-12/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
