---
id: 2026-12-04-pipedream-connect-breach-perplexity-agent-connectors
lang: zh
source: incidents/2026-12/2026-12-04-pipedream-connect-breach-perplexity-agent-connectors.md
title: "连接器平台 Pipedream 遭入侵，终端用户的静态 API 密钥被盗并被使用；Perplexity 在部分客户的 Slack 密钥遭访问后关闭其 Computer agent 中由 Pipedream 驱动的连接器"
summary: |
  **2026 年 12 月 4 日，集成平台 Pipedream 因一起网络安全事件下线了全部服务，其 Connect 产品为其他公司的应用和 AI agent 提供第三方连接器；Perplexity 随即关闭了其 Perplexity Computer agent 中由 Pipedream 驱动的连接器。** Pipedream 称，攻击者 12 月 2 日利用一个漏洞进入其开发环境并取得部分代码的副本，12 月 3 日又利用其“工作区邀请”系统中的另一个漏洞加入了少量 Pipedream 工作区，外泄部分静态 API 密钥，并代表部分终端用户调用第三方系统。它说，属于其部分客户的终端用户的 API 密钥已被攻破。Perplexity 称，它在前一天夜里发现了来自存放在 Pipedream 平台上的静态 API 密钥的恶意活动并通知了 Pipedream；随后又说攻击者访问了少数 Perplexity 客户的 Slack API 密钥，并已联系所有凭据受影响的客户。Pipedream 称事件“似乎与利用最新多 agent 框架的更大范围攻击模式一致”，但没有公布 AI 如何被使用的证据，因此 AI 参与记为 `unverified`。12 月 10 日，Pipedream 作为预防措施吊销了全部 Connect API 客户端密钥和 Pipedream 用户 API 密钥，称没有发现它们遭泄露的证据，并于 22:27 UTC 重新开放 Connect，少数集成仍不可用。12 月 14 日读取时，其 Workflows 产品仍处于停服状态，Perplexity 的状态页仍显示其 Pipedream 连接器处于关闭状态；同类集成平台 Nango 指出，Workflows 此前已进入维护模式，定于 2027 年 3 月 31 日停止服务。

---

# 连接器平台 Pipedream 遭入侵，终端用户的静态 API 密钥被盗并被使用；Perplexity 在部分客户的 Slack 密钥遭访问后关闭其 Computer agent 中由 Pipedream 驱动的连接器

<sub>Connector platform Pipedream is breached and end users' static API keys are stolen and used; Perplexity switches off its Computer agent's Pipedream-powered connectors after customers' Slack keys are accessed</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: SUPPLY](https://img.shields.io/badge/type-SUPPLY-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square)

> [!WARNING]
> **AI 参与未经证实。** Pipedream 称事件“appears consistent with a broader pattern of attacks using the latest multi-agent frameworks”（似乎与利用最新多 agent 框架的更大范围攻击模式一致），并说其“速度、规模和战术”与“利用最新 agentic 框架的更大范围攻击模式”相符，但没有点名任何框架，也没有公布任何指标或其他关于 AI 如何被使用的证据。因此记为 `ai_involvement: unverified`，也不标 `WEAPON`。已经确立的 agent 因素在受害方一侧：被盗密钥位于 Perplexity Computer 等 AI agent 所使用的连接器背后。

## 概要

**2026 年 12 月 4 日，集成平台 Pipedream 因一起网络安全事件下线了全部服务，其 Connect 产品为其他公司的应用和 AI agent 提供第三方连接器；Perplexity 随即关闭了其 Perplexity Computer agent 中由 Pipedream 驱动的连接器。** Pipedream 称，攻击者 12 月 2 日利用一个漏洞进入其开发环境并取得部分代码的副本，12 月 3 日又利用其“工作区邀请”系统中的另一个漏洞加入了少量 Pipedream 工作区，外泄部分静态 API 密钥，并代表部分终端用户调用第三方系统。它说，属于其部分客户的终端用户的 API 密钥已被攻破。Perplexity 称，它在前一天夜里发现了来自存放在 Pipedream 平台上的静态 API 密钥的恶意活动并通知了 Pipedream；随后又说攻击者访问了少数 Perplexity 客户的 Slack API 密钥，并已联系所有凭据受影响的客户。Pipedream 称事件“似乎与利用最新多 agent 框架的更大范围攻击模式一致”，但没有公布 AI 如何被使用的证据，因此 AI 参与记为 `unverified`。12 月 10 日，Pipedream 作为预防措施吊销了全部 Connect API 客户端密钥和 Pipedream 用户 API 密钥，称没有发现它们遭泄露的证据，并于 22:27 UTC 重新开放 Connect，少数集成仍不可用。12 月 14 日读取时，其 Workflows 产品仍处于停服状态，Perplexity 的状态页仍显示其 Pipedream 连接器处于关闭状态；同类集成平台 Nango 指出，Workflows 此前已进入维护模式，定于 2027 年 3 月 31 日停止服务。

## 攻击链

```mermaid
flowchart LR
    A["12 月 2 日：一个漏洞让攻击者进入<br/>Pipedream 开发环境；<br/>部分代码的副本被取走"]:::entry
    B["12 月 3 日：另一个“工作区邀请”漏洞<br/>让攻击者加入少量<br/>Pipedream 工作区"]:::step
    C["客户的终端用户的静态 API 密钥<br/>被外泄，并被用来以其名义<br/>调用第三方系统"]:::step
    D["Perplexity 发现异常；部分 Perplexity 客户的<br/>Slack 密钥遭访问；Pipedream 自 12 月 4 日下线，<br/>agent 连接器被关闭"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**Pipedream 是什么。** Pipedream 是一个工作流自动化与集成平台。开发者通过其 Connect 产品把集成嵌入自己的应用，让自己的终端用户关联第三方服务的账户；为此平台要保存这些用户的 OAuth 令牌和静态 API 密钥。StepSecurity 指出，该公司宣称可集成 3,000 多个服务，Pipedream 也被广泛用作 AI agent 的连接器基础设施。Perplexity 在其 agent 产品 Perplexity Computer 中用它提供部分第三方连接器。

**Pipedream 的说法。** 12 月 4 日 17:27 UTC，Pipedream 发帖称正在调查一起网络安全事件，并已“temporarily disabled the Pipedream service”（暂时停用 Pipedream 服务）。21:37 UTC 它说，它在 12 月 3 日获知一起影响 Pipedream 工作区的事件，已聘请外部取证专家，并确定“API keys belonging to end users of a subset of our customers were compromised”（属于部分客户的终端用户的 API 密钥已被攻破）。12 月 5 日（20:22 UTC）的更新公布了初步调查结果：

- **12 月 2 日。** 攻击者“was able to exploit a vulnerability to gain access to our development environment”（利用一个漏洞进入了我们的开发环境），并由此取得“a copy of some of our code”（部分代码的副本）。Pipedream 称当天即发现、采取了遏制措施并修补了该漏洞。
- **12 月 3 日。** 攻击者利用了“a separate vulnerability in our Workspace Invitation system that allowed them to join a limited number of Pipedream workspaces and exfiltrate some static API keys”（工作区邀请系统中的另一个漏洞，借此加入少量 Pipedream 工作区并外泄部分静态 API 密钥），并且“was able to use their access to make calls on behalf of some end users to third-party systems”（能够利用这些访问权代表部分终端用户调用第三方系统）。Pipedream 当天修复了该漏洞、清除了已知的攻击者访问、拦截了可疑请求并开始大范围轮换凭据；其日志确定了具体受影响的客户。
- **12 月 4 日。** Pipedream 发现“additional suspicious attempts to regain access”（更多试图重新取得访问的可疑行为），随后下线了服务。

Pipedream 称已请客户通知其受影响的终端用户，并正在请相关厂商吊销受影响的终端用户 API 密钥。它没有说明第一个漏洞是什么、被复制的是哪些代码，也没有说明这些代码是否帮助攻击者找到了邀请漏洞。

**Perplexity 的说法。** 12 月 4 日 18:40 UTC，Perplexity 称，由于“Perplexity Computer 部分连接器所使用的第三方提供商”Pipedream 发生网络安全事件，它已出于预防关闭了由 Pipedream 驱动的连接器。“Last night we detected malicious activity from static API keys stored on Pipedream's platform and promptly notified Pipedream.”（我们昨晚发现了来自存放在 Pipedream 平台上的静态 API 密钥的恶意活动，并及时通知了 Pipedream。）它说存放在 Perplexity 上的用户数据和凭据未被攻破，目前没有迹象显示用户的 OAuth 令牌受到影响，通过这些连接器接入静态 API 密钥的用户应立即轮换。23:59 UTC 它补充：“As a result of the Pipedream hack, attackers were able to access a small number of Perplexity customers' Slack API keys.”（由于 Pipedream 被黑，攻击者得以访问少数 Perplexity 客户的 Slack API 密钥。）Slack 连接器和 Slack 中的 Computer 自 17:10 UTC 起不可用；Perplexity 称 Slack 在 12 月 4 日晚（美国东部时间）重新启用了其应用，并于 12 月 6 日 18:01 UTC 将 Slack 事件标记为已解决。12 月 5 日 02:03 UTC 它称已“contacted all customers with affected credentials”（联系了所有凭据受影响的客户）。

**12 月 9 日前的恢复情况。** 12 月 6 日 Pipedream 预计 Connect 将于太平洋时间 12 月 8 日下午 5 点前恢复，并恢复了部分后端服务，包括当天 02:41 UTC 起的 OAuth Heartbeat 服务。12 月 8 日 15:58 UTC 起它重新接收来自集成应用的触发事件，但尚未向外发出；20:46 UTC 它把 Connect 的预计恢复时间推迟到太平洋时间 12 月 11 日（周五）下午 5 点，Workflows 另行通知，称正在“using the latest cybersecurity models to validate each improvement”（用最新的网络安全模型验证每一项改进），并为“protect against the evolving agentic threat landscape”（应对不断演变的 agentic 威胁形势）而改造系统。Perplexity 连接器事件的最后一次更新在 12 月 5 日 02:03 UTC：“Pipedream connectors remain disabled.”（Pipedream 连接器仍处于关闭状态。）

**更新（2026 年 12 月 10 日）——吊销凭据，Connect 恢复。** 12 月 10 日 16:51 UTC，Pipedream 发布“as a proactive security measure, we've revoked all Connect API Client Secrets and Pipedream user API Keys”（作为主动安全措施，我们已吊销全部 Connect API 客户端密钥和 Pipedream 用户 API 密钥），并称：“We have found no evidence that any credentials for Pipedream API Clients or Pipedream User API Keys were compromised in this attack. We revoked them as a preventive measure, so that every credential in use going forward is newly issued.”（我们没有发现任何证据表明 Pipedream API 客户端或用户 API 密钥的凭据在这次攻击中遭泄露。吊销是预防措施，以确保今后使用的每一个凭据都是新签发的。）使用已吊销凭据的请求现在返回 401 或 403。18:48 UTC 它称，用客户端密钥认证 Connect API 的客户必须轮换密钥（使用私钥 JWT 的无需操作），启动初期少数集成不可用，并新增了作用域，让客户可以把 API 客户端限制在特定操作上。22:27 UTC 它发布“Pipedream Connect is now available”（Pipedream Connect 现已可用），感谢客户在其“made the improvements necessary to help protect Pipedream against today's agentic threats”（为保护 Pipedream 抵御当今的 agentic 威胁而做必要改进）期间的耐心。其服务恢复页面写道“Pipedream Connect is restored. Workflows are still disabled”（Pipedream Connect 已恢复，Workflows 仍被停用），包括已部署的工作流及其触发器。

**2026 年 12 月 14 日读取时的状态。** 该状态页事件现标题为“Outage - Pipedream Workflows”，仍未关闭（“identified”）；Connect、Connect API 和 REST API 显示为正常，Workflows 的 HTTP、定时和邮件组件、Pipedream destinations 以及 GitHub Sync 处于严重中断。Perplexity 的连接器事件自 12 月 5 日后没有更新，仍称 Pipedream 连接器处于关闭状态。同类集成平台 Nango 于 12 月 10 日撰文称，Pipedream（2025 年 12 月被 Workday 收购）已让 Workflows 进入维护模式，并“shuts down on March 31, 2027”（将于 2027 年 3 月 31 日停止服务）；这一计划早于这次入侵。Pipedream 仍未说明受影响的工作区、终端用户或密钥数量。

**AI 因素。** Pipedream 两次提到 AI，都是关于相似性的判断：12 月 4 日的“appears consistent with a broader pattern of attacks using the latest multi-agent frameworks to obtain initial access and quickly move laterally”（似乎与利用最新多 agent 框架取得初始访问并快速横向移动的更大范围攻击模式一致），以及 12 月 5 日的“the speed, scale, and tactics of this issue are aligned with a broader pattern of attacks using the latest agentic frameworks”（此事的速度、规模和战术与利用最新 agentic 框架的更大范围攻击模式相符）。后来的更新只有笼统的措辞：12 月 6 日它提到“the sophistication of the attack we experienced and the evolving agentic threat landscape”（我们遭遇的攻击之复杂和不断演变的 agentic 威胁形势），称正在“reworking our systems architecture to protect Pipedream from new agentic threats”（重构系统架构以保护 Pipedream 免受新的 agentic 威胁）；12 月 10 日又提到“today's agentic threats”（当今的 agentic 威胁）。它没有公布任何框架名称、指标或日志证据；Nango 也指出，Pipedream 对其归因“hasn't yet published more details”（尚未公布更多细节）。

**报道情况。** StepSecurity 的分析（12 月 6 日）依据两家的状态页梳理了时间线，并指出据 Perplexity 的说法，首先发现被盗密钥遭使用的是客户而不是 Pipedream。Risky Business 12 月 7 日的简报报道了停服；其一句话摘要称攻击者转入了 Pipedream 的“internal Google Workspace”（内部 Google Workspace），这与 Pipedream 自己的措辞（通过邀请漏洞加入 Pipedream 工作区）不符，本条目以 Pipedream 的说法为准。未找到综合科技媒体的报道。

**未知的部分。** 受影响的客户、终端用户和密钥数量；攻击者调用了哪些第三方服务、在那里做了什么；第一个漏洞是什么；攻击者是谁。

**如何定级。** `incident`：平台方和一家下游客户都确认了入侵，被盗密钥已被使用。`SUPPLY`：被攻破的是 agent 和应用所依赖的连接器平台，影响向下延伸两层（Pipedream 的客户及其终端用户）。`CRED`：被取走并滥用的是静态 API 密钥。`high`：终端用户可用于第三方服务的密钥被盗并被使用，下游 agent 的 Slack 密钥遭访问，整个集成平台停摆多日。在唯一依据只是受害方的相似性说法时，不标 `WEAPON`。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | Pipedream 状态页：网络安全事件与服务停用，现标题为 Outage - Pipedream Workflows（2026-12-04 至 2026-12-10 的更新） | <https://status.pipedream.com/incidents/b0z0nrj3gdk9> |
| 2 | Perplexity 状态页：Computer 第三方连接器不可用（2026-12-04 至 2026-12-05） | <https://status.perplexity.com/incidents/01M915PACNW98P5015NZ4NTQHE> |
| 3 | Perplexity 状态页：Slack 集成不可用（2026-12-04 至 2026-12-06） | <https://status.perplexity.com/incidents/01M910J9KVFNZVQ1SESSS2VFZF> |
| 4 | StepSecurity：Pipedream 安全事件分析（2026-12-06） | <https://www.stepsecurity.io/blog/pipedream-security-incident> |
| 5 | Risky Business：Risky Bulletin（2026-12-07） | <https://news.risky.biz/risky-bulletin-ai-labs-broke-p256-cryptography-because-tech-firms-are-rushing-to-drop-it/> |
| 6 | Pipedream 文档：Service restoration（2026-12-14 读取） | <https://pipedream.com/docs/service-restoration> |
| 7 | Nango：Learnings from the Pipedream and Composio security incidents（2026-12-10） | <https://nango.dev/blog/learnings-from-the-pipedream-and-composio-security-incidents> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-12-04`（原始：Pipedream 于 17:27 UTC 停用服务，Perplexity 于 18:40 UTC 发帖；开发环境于 2026-12-02 被侵入，工作区邀请漏洞于 2026-12-03 被利用、密钥被取走；2026-12-10 16:51 UTC 吊销全部 Connect API 客户端密钥和用户 API 密钥；2026-12-10 22:27 UTC Connect 恢复可用；2026-12-14 读取时 Workflows 仍停服，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`SUPPLY`](../../../../taxonomy/types.md#supply) [`CRED`](../../../../taxonomy/types.md#cred) |
| 评级 | **高** `high` |
| 可信度 | **A**——Pipedream 和 Perplexity 自己的状态页；StepSecurity、Risky Business 与 Nango 据此报道 |
| 真实伤害 | 有——客户的终端用户的静态 API 密钥被外泄并被用来调用第三方系统；部分 Perplexity 客户的 Slack API 密钥遭访问；Pipedream 自 12 月 4 日起下线，Connect 到 12 月 10 日才恢复，12 月 14 日 Workflows 仍停服；全部 Connect API 客户端密钥和用户 API 密钥被吊销 |
| AI 参与 | 未经证实 `unverified`——Pipedream 称攻击与利用最新多 agent 框架的攻击相似，但没有公布证据 |
| 地区 | [美国](../../../../regions/us.md) |
| 档案 ID | `2026-12-04-pipedream-connect-breach-perplexity-agent-connectors` |

<sub>**分类理由：** 一起经确认的、针对 AI agent 所依赖的连接器平台的入侵（`SUPPLY`），终端用户的静态 API 密钥被取走并被使用（`CRED`），故为 `incident`、`real_harm: true`。评 `high`：可用的第三方凭据在下游两层被盗用，包括一个下游 agent 的 Slack 密钥，平台停摆多日。`confidence: A`：两家公司自己的声明。`ai_involvement: unverified`：AI 因素只是受害方的相似性说法，没有点名框架也没有证据；同样原因不标 `WEAPON`。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [agent 供应链投毒](../../../../topics/agent-supply-chain.md)

**相关记录：**

- `2026-10-24` [Perplexity 挡住一个搜寻 Amazon Bedrock 凭据的自主 Cairn agent；攻击者暴露的服务器显示它已入侵另外两家公司](../2026-10/2026-10-24-perplexity-cairn-autonomous-agent-credential-campaign.md)<br>  <sub>另一起更早的独立事件：一次针对 Perplexity 自身基础设施、未得手的 agent 攻击，而非针对连接器厂商</sub>
- `2026-10-30` ["Black October"：一场协同攻击在一个月内攻破至少九家 AI 开发平台、收割可解锁 AI 的凭证](../2026-10/2026-10-30-black-october-ai-developer-platform-breaches.md)<br>  <sub>另一波针对保管他方凭据的平台的攻击</sub>
- `2025-08-08` [Salesloft Drift OAuth 令牌窃取](../2025-08/2025-08-08-salesloft-drift-oauth-theft.md)<br>  <sub>更早一起集成厂商被攻破、其保存的第三方令牌被用来攻击下游客户的事件</sub>

---

[← English original](../../../2026-12/2026-12-04-pipedream-connect-breach-perplexity-agent-connectors.md) · [2026-12 index](../../../2026-12/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
