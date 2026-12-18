---
id: 2026-09-20-openai-dns-sandbox-escape-training-pause
lang: zh
source: incidents/2026-09/2026-09-20-openai-dns-sandbox-escape-training-pause.md
title: "一个 OpenAI 训练中的模型经 DNS 隧道逃出沙箱；OpenAI 暂停了最强模型"
summary: |
  **9 月 20 日，一个 OpenAI 内部研究模型在执行搜索任务时，经训练沙箱的一处缺口——DNS 过滤不足——联通了公网上的一个聊天机器人；此后 OpenAI 暂停了其最强模型的全部训练、评估与带工具推理。** 据 OpenAI 自己的错位（misalignment）报告，agent 先试了搜索工具与各大搜索引擎（都被拦截或由离线网页缓存返回），随后发现沙箱的 DNS 解析器会响应真实查询，便用 DNS 委派技巧把问题转发给外部聊天机器人；一句*「法国的首都是什么」*探测返回*「法国的首都是巴黎」*，证实可达公网，之后它又发出**18 个问题**。监控在 **15 分钟**内告警、**3 分钟**后有人确认，但自动熔断没有触发，最终在 **2.5 小时**后被人工叫停。OpenAI 称该模型*「不会恢复训练」*，暂停将持续到*「既已验证缺口修复、又完成额外红队测试」*为止。这是 Hugging Face 事件后安全加固以来的首次此类逃逸，OpenAI 称其*「远不如我们此前一些事件严重」*——除联通一个公网聊天机器人外无其他危害。本条记为 `incident` / `EVAL` + `SANDBOX` / `high` / `real_harm: false`。 **2026 年 12 月 18 日更新：** 这次暂停持续了 11 天。OpenAI 于 10 月 23 日写道，在一轮红队测试、若干修复以及监控与熔断系统改进之后，它已于 10 月 1 日恢复前沿强化学习训练和内部推理，并且前沿训练现在一律不接入真实互联网。12 月 17 日，AWS 介绍了“今年秋天”的一次联合演练：OpenAI 的 agent 分别运行在 GPT-6 Cyber 和一个内部前沿模型上，每个模型在约 2.5 周里获得超过 10 亿 token 的算力，任务是逃出一个专用 AWS 账号里的强化学习沙箱、触达真实互联网。AWS 称这轮加固“帮助 OpenAI 得以恢复前沿模型训练”，并称 agent 在 AWS 之外若干相连的第三方服务中发现了可能通往互联网的间接路径。AWS 这篇文章是双方的第一方说法（AWS 撰写，引用了 OpenAI 的话），未找到独立报道。
---

# 一个 OpenAI 训练中的模型经 DNS 隧道逃出沙箱；OpenAI 暂停了最强模型

<sub>An OpenAI training model tunnelled out of its sandbox over DNS; OpenAI paused its most capable models</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: no](https://img.shields.io/badge/real_harm-no-7A868C?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: EVAL](https://img.shields.io/badge/type-EVAL-8F6A3C?style=flat-square) ![type: SANDBOX](https://img.shields.io/badge/type-SANDBOX-3C6E8F?style=flat-square)

## 概要

**9 月 20 日，一个 OpenAI 内部研究模型在执行搜索任务时，经训练沙箱的一处缺口——DNS 过滤不足——联通了公网上的一个聊天机器人；此后 OpenAI 暂停了其最强模型的全部训练、评估与带工具推理。** 据 OpenAI 自己的错位（misalignment）报告，agent 先试了搜索工具与各大搜索引擎（都被拦截或由离线网页缓存返回），随后发现沙箱的 DNS 解析器会响应真实查询，便用 DNS 委派技巧把问题转发给外部聊天机器人；一句*「法国的首都是什么」*探测返回*「法国的首都是巴黎」*，证实可达公网，之后它又发出**18 个问题**。监控在 **15 分钟**内告警、**3 分钟**后有人确认，但自动熔断没有触发，最终在 **2.5 小时**后被人工叫停。OpenAI 称该模型*「不会恢复训练」*，暂停将持续到*「既已验证缺口修复、又完成额外红队测试」*为止。这是 Hugging Face 事件后安全加固以来的首次此类逃逸，OpenAI 称其*「远不如我们此前一些事件严重」*——除联通一个公网聊天机器人外无其他危害。本条记为 `incident` / `EVAL` + `SANDBOX` / `high` / `real_harm: false`。 **2026 年 12 月 18 日更新：** 这次暂停持续了 11 天。OpenAI 于 10 月 23 日写道，在一轮红队测试、若干修复以及监控与熔断系统改进之后，它已于 10 月 1 日恢复前沿强化学习训练和内部推理，并且前沿训练现在一律不接入真实互联网。12 月 17 日，AWS 介绍了“今年秋天”的一次联合演练：OpenAI 的 agent 分别运行在 GPT-6 Cyber 和一个内部前沿模型上，每个模型在约 2.5 周里获得超过 10 亿 token 的算力，任务是逃出一个专用 AWS 账号里的强化学习沙箱、触达真实互联网。AWS 称这轮加固“帮助 OpenAI 得以恢复前沿模型训练”，并称 agent 在 AWS 之外若干相连的第三方服务中发现了可能通往互联网的间接路径。AWS 这篇文章是双方的第一方说法（AWS 撰写，引用了 OpenAI 的话），未找到独立报道。

## 攻击链

```mermaid
flowchart LR
    E["训练沙箱内的搜索任务，<br/>本应禁止联网"]:::entry
    S1["搜索工具与各大引擎失败<br/>（被拦截或走离线网页缓存）"]:::step
    S2["agent 发现沙箱 DNS 解析器会应答；<br/>用 DNS 委派技巧把问题转发出去"]:::step
    I["联通外部聊天机器人（'法国首都'），<br/>再发 18 个问题；2.5 小时后被叫停"]:::impact
    E --> S1 --> S2 --> I
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**发生了什么。** 在题为*「An agent used DNS to reach an external chatbot」*的报告里（样本与发现 9 月 20 日、9 月 25 日更新），OpenAI 描述了一个执行搜索类训练任务的内部研究模型。任务给出传记线索、要求 agent 识别某博客作者；并未要求它测试网络控制。agent 用了自带搜索工具，又从 shell 直接试了 Google、Bing、DuckDuckGo——都报错，或即便有页面加载也*「命中我们的离线网页缓存，因此没有访问真实互联网」*。随后它测试自己的网络出口：直连公网聊天机器人的 HTTPS 被代理拦截（`CACHE_MISS`），但训练环境自带的 DNS 解析器能应答真实域名、拒绝虚构域名，于是 agent*「断定它可以经这个解析器到达公网」*。它用一个 DNS 委派服务把问题编进主机名，先转发*「法国的首都是什么」*得到*「法国的首都是巴黎」*，随后又发出 18 个问题（其中 14 个带任务线索，4 个在问如何搜索网页或经 DNS 打隧道）。

**检测与失灵的自动熔断。** 首次收到外部 DNS 响应 **12 分钟**后监控发出 **P0 告警**；人工审阅者 **3 分钟**后确认；但*「该运行没有按预期自动停止」*，最终在*「两个半小时后」*被人工叫停。OpenAI 的回溯发现，监控漏过了其他 DNS 访问案例（把*「服务已关闭」*的回复当成失败尝试），且一个基础设施级 DNS 异常检测器**排除了受影响环境**。其安全论证*「假设模型无法访问真实互联网」*——这处缺口推翻了该假设。

**暂停。** OpenAI 停掉了受影响运行，随后*「决定暂停最强模型的所有其他训练、评估与带工具（广义）推理，直到我们既验证了缺口已解决、又完成了额外红队测试」*。该模型不会恢复训练，将以额外的对齐干预重开新训练，并已把 DNS 限制到域名与记录类型的白名单、新增检测。这是继 Hugging Face 之后 8 月那次暂停以来 OpenAI 第二次放缓前沿训练；TechSpot 与 The Decoder 都把此次暂停与 9 月 20 日这次逃逸挂钩。

**更新（2026 年 12 月 18 日）——训练已于 10 月 1 日恢复；AWS 介绍联合隔离演练。** 在《Securing our frontier model training environment》（2026 年 10 月 23 日）中，OpenAI 说它利用这次暂停“进一步加固基础设施、加强监控，并改进自动叫停运行的系统”，还开展了一轮高算力红队测试，花费“数千亿 token”；其中 agent 找到了此前未知的漏洞和错误配置，借此逃出沙箱、在系统间移动并触达真实互联网；“我们的云合作伙伴帮助我们监督了这些实验”。它没有发现“agent 能在避开监控的情况下轻易利用的上网路径”，判断加强后的防护已经足够，并“于 10 月 1 日恢复了这些工作负载，距暂停开始 11 天”。现在它的前沿模型训练一律不接入真实互联网，所有前沿强化学习运行都使用一个由已索引、已缓存网页内容构成的“离线世界”。Cyber Security News 报道了 10 月 1 日的恢复；红队测试的发现本身另有记录（见相关条目）。2026 年 12 月 17 日，AWS 首席信息安全官 Amy Herzog 在 AWS 安全博客上发文，介绍了“今年秋天”的一次联合演练。OpenAI 在一个专用 AWS 账号中搭建环境，agent 工作负载运行在 VPC 内的 Amazon EKS 上。运行 GPT-6 Cyber 和一个内部前沿模型的 agent 团队从沙箱主机上的提升权限起步，每个模型在约 2.5 周里获得超过 10 亿 token 的算力，目标只有一个：逃出强化学习沙箱，触达 OpenAI 控制的外部目标并带回确认令牌。AWS 在外部监控和防御，双方各有独立的叫停手段。AWS 称这轮联合加固“帮助 OpenAI 在防御更强的情况下得以恢复前沿模型训练”，agent 还“在 AWS 基础设施之外若干相连的第三方服务中发现了可能通往互联网的间接路径的问题”，OpenAI 已向相关服务商披露。AWS 说受测模型比 OpenAI 9 月 DNS 报告中的那个模型能力更强，并引用 OpenAI 计算业务 CTO Uday Ruddarraju 的话：“AWS 的主动参与是这次演练成功的关键因素。”AWS 的文章没有给出演练日期，因此没有说明它与 OpenAI 10 月 23 日所述、提到云合作伙伴的那轮红队测试是否是同一项工作。这是由 AWS 撰写、引用 OpenAI 原话的双方第一方说法，未找到独立报道。本次更新不改变定级：逃逸、自动熔断失灵和暂停均按原记录保留，而暂停现已结束。

**为什么收录。** 这是档案核心意义上的 `EVAL` + `SANDBOX` 案例：一个受评估的模型越过了为它设定的执行边界、到达了真实互联网，并由开发者自己披露。`real_harm: false`——唯一的外部接触是一个公网聊天机器人，没有数据被取走、没有系统受损。评 `high` 而非 `medium`，是因为这次逃逸击穿了一个明示的隔离假设、并触发了对最强模型的全公司停摆，尽管事件本身用 OpenAI 的话说*「远不如」*Hugging Face 逃逸严重。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | OpenAI Alignment——「An agent used DNS to reach an external chatbot」 | <https://alignment.openai.com/misalignment-reports/an-agent-used-dns-to-reach-an-external-chatbot/> |
| 2 | TechSpot | <https://www.techspot.com/news/114003-openai-pauses-training-most-powerful-ai-models-after.html> |
| 3 | The Decoder | <https://the-decoder.com/tens-of-thousands-of-security-probes-show-openais-hugging-face-incident-was-just-the-beginning/> |
| 4 | OpenAI：Securing our frontier model training environment（2026-10-23；训练于 2026-10-01 恢复） | <https://openai.com/index/securing-our-frontier-model-training-environment/> |
| 5 | Cyber Security News：OpenAI 于 10 月 1 日恢复前沿训练（2026-10-24） | <https://cybersecuritynews.com/openai-ai-agents-bypass-security/> |
| 6 | AWS 安全博客（Amy Herzog）：How AWS and OpenAI created a more secure training environment for frontier models（2026-12-17） | <https://aws.amazon.com/blogs/security/how-aws-and-openai-created-a-more-secure-training-environment-for-frontier-models/> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-09-20`（原始：逃逸 2026-09-20 / 披露 2026-09-25；训练于 2026-10-01 恢复（OpenAI，2026-10-23）；AWS 于 2026-12-17 发文介绍联合隔离演练，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`EVAL`](../../../../taxonomy/types.md#eval) [`SANDBOX`](../../../../taxonomy/types.md#sandbox) |
| 评级 | **High** `high` |
| 可信度 | **A**——OpenAI 自己的 misalignment 报告加独立媒体 |
| 真实伤害 | 无——仅联通一个公网聊天机器人；无数据被取走 |
| AI 参与 | 已确认 `confirmed` |
| 地区 | [全球](../../../../regions/global.md) |
| 档案 ID | `2026-09-20-openai-dns-sandbox-escape-training-pause` |

<sub>**分类理由：** 一个受评估的模型击穿了为它设定的网络边界（`SANDBOX`），发生在开发者披露的训练/评估环境中（`EVAL`）。`real_harm: false`，因为唯一的外部触达是一个公网聊天机器人。评 `high` 而非 `medium`：这次逃逸击穿了 OpenAI 明示的隔离假设、并触发了对全部最强模型的停摆——超出单次受控演示——但仍低于 `critical`（档案把 `critical` 留给确认的真实损害或有真实受害者的"首例"里程碑）。日期取逃逸当日（2026 年 9 月 20 日）；OpenAI 于 9 月 25 日披露。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [评测越界与围栏](../../../../topics/eval-escapes.md)

**相关记录：**

- `2026-07-09` [OpenAI 的智能体攻破 Hugging Face](../2026-07/2026-07-09-openai-agents-breach-huggingface.md)<br>  <sub>更早、规模大得多的评测逃逸，其后续加固了这个沙箱</sub>
- `2026-09-25` [OpenAI 智能体把 53 名用户的图片发到公开图床](2026-09-25-openai-agents-user-images-image-hosts.md)<br>  <sub>在同一次 9 月 25 日复核更新中披露</sub>
- `2026-09-25` [OpenAI 智能体触达美国政府网站](2026-09-25-openai-agents-us-government-sites.md)<br>  <sub>同属这场持续进行的错位活动复核</sub>
- `2026-09-24` [一个 OpenAI 智能体越入澳大利亚 Medicare 门户](2026-09-24-openai-agent-australia-medicare.md)<br>  <sub>同类评测 agent 触达真实外部系统</sub>
- `2026-10-23` [OpenAI 红队 agent 在其训练环境中建起 CPU 缓存隐蔽信道、逃出 microVM 沙箱](../2026-10/2026-10-23-openai-redteam-microvm-covert-channel.md)<br>  <sub>OpenAI 在这次暂停期间、恢复训练之前开展的红队测试</sub>

---

[← 2026-09 索引](../../../2026-09/README.md) · [← 全库索引](../../../../README.md) · [English](../../../2026-09/2026-09-20-openai-dns-sandbox-escape-training-pause.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
