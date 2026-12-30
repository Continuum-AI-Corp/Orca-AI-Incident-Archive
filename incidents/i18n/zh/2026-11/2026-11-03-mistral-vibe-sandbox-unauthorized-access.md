---
id: 2026-11-03-mistral-vibe-sandbox-unauthorized-access
lang: zh
source: incidents/2026-11/2026-11-03-mistral-vibe-sandbox-unauthorized-access.md
title: "Mistral AI 称 11 月初有入侵者进入了数量有限的 Vibe 沙箱，即其 agent 运行所在的云端工作区；客户七周后才接到通知，哪些内容被复制尚不清楚"
summary: |
  **2026 年 12 月 24 日，Mistral AI 开始通知受影响的客户：身份不明的第三方访问了“数量有限的、创建于 2026 年 11 月 3 日和 4 日的 Vibe 沙箱”，也就是其 Vibe agent 处理编码和办公任务的临时云端工作区。** 邮件称，只有攻击期间处于活动状态的沙箱可能被触及，并称“我们无法准确确认每个沙箱中有哪些数据，也无法确认究竟有什么被复制”；其中可能包括 GitHub 仓库的源代码、上传的文件和会话历史。邮件要求客户更换存放在其中的所有机密。自 12 月 27 日起，Mistral 对媒体表示，访问在数小时内得到遏制，“被盗的凭据已被吊销”；据 The Hacker News，邮件并未提到凭据被盗。Mistral 没有说明入侵者如何进入、何时发现以及多少客户受影响，目前也没有公开已知的滥用。没有人声称攻击者使用了 AI：agent 平台是受害方，`ai_involvement: confirmed` 仅指这一点。
---

# Mistral AI 称 11 月初有入侵者进入了数量有限的 Vibe 沙箱，即其 agent 运行所在的云端工作区；客户七周后才接到通知，哪些内容被复制尚不清楚

<sub>Mistral AI says an intruder reached a limited number of Vibe sandboxes, the cloud workspaces where its agents run, in early November; customers were told seven weeks later, and what was copied is not known</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: INFRA](https://img.shields.io/badge/type-INFRA-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square)

## 概要

**2026 年 12 月 24 日，Mistral AI 开始通知受影响的客户：身份不明的第三方访问了“数量有限的、创建于 2026 年 11 月 3 日和 4 日的 Vibe 沙箱”，也就是其 Vibe agent 处理编码和办公任务的临时云端工作区。** 邮件称，只有攻击期间处于活动状态的沙箱可能被触及，并称“我们无法准确确认每个沙箱中有哪些数据，也无法确认究竟有什么被复制”；其中可能包括 GitHub 仓库的源代码、上传的文件和会话历史。邮件要求客户更换存放在其中的所有机密。自 12 月 27 日起，Mistral 对媒体表示，访问在数小时内得到遏制，“被盗的凭据已被吊销”；据 The Hacker News，邮件并未提到凭据被盗。Mistral 没有说明入侵者如何进入、何时发现以及多少客户受影响，目前也没有公开已知的滥用。没有人声称攻击者使用了 AI：agent 平台是受害方，`ai_involvement: confirmed` 仅指这一点。

## 攻击链

```mermaid
flowchart LR
    A["进入途径未披露；<br/>Mistral 提到凭据被盗，<br/>但没有说是谁的"]:::entry
    B["身份不明的第三方进入数量有限的<br/>Vibe 沙箱，均创建于 11 月 3 日和 4 日，<br/>且当时处于活动状态"]:::step
    C["其中可能有源代码、上传的文件、<br/>会话历史和存放的机密；<br/>哪些被复制尚不清楚"]:::step
    D["据 Mistral 称数小时内得到遏制；<br/>自 12 月 24 日起通知客户<br/>更换机密"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**被触及的是什么。** BleepingComputer 引用的客户邮件写道：“Our investigation has just confirmed unauthorized access by an unidentified third party to a limited number of Vibe sandboxes created on 3 and 4 November 2026. Only sandboxes that were active during the attack could be reached; those created before or after were not.”（我们的调查刚刚确认，身份不明的第三方未经授权访问了数量有限的、创建于 2026 年 11 月 3 日和 4 日的 Vibe 沙箱。只有攻击期间处于活动状态的沙箱可能被触及；在此之前或之后创建的则没有。）视使用情况而定，沙箱中可能有“您的源代码（GitHub 仓库）、上传到 Vibe 的文件、您的 Vibe 会话的内容和历史，包括其中所含的信息”。Mistral 建议客户吊销或更换可能存放在其中的机密，并检查账户有无异常活动。它称 11 月 4 日之后与 Vibe 共享的信息不受影响。

**这样的沙箱里有什么。** Vibe Code 是 Mistral 的编码 agent，Vibe Work 是其办公 agent。Mistral 的文档称，每个 Vibe Code Web 会话都在自己的云端沙箱中运行，会话结束即删除。沙箱中有克隆的仓库和一个 GitHub 用户访问令牌，agent 可以凭它替用户克隆、提交、推送和创建 PR，范围限于用户自身的权限和授予 Mistral GitHub App 的权限。同一份文档警告：“Do not expose production secrets to the sandbox.”（不要让沙箱接触生产环境的机密。）The Hacker News 指出，读取已克隆到沙箱中的代码不会在 GitHub 日志中留下痕迹；而且 GitHub 只保留七天的 Git 事件，11 月初的记录早在邮件发出之前就已消失。截至 12 月 28 日，它没有看到被盗令牌被使用或仓库被改动的公开迹象。

**“被盗凭据”的两种说法。** Mistral 发言人对 BleepingComputer 说：“The unauthorized third-party access was contained within hours: stolen credentials were revoked and all affected sandbox environments decommissioned.”（第三方的未授权访问在数小时内得到遏制：被盗的凭据已被吊销，所有受影响的沙箱环境均已停用。）在给法新社的法语声明中，它们被称为“identifiants systèmes”（系统凭据）。Mistral 没有说明这些凭据属于哪些系统，也没有说明它们是否就是入侵途径。据 The Hacker News，客户邮件完全没有提到凭据被盗，只说未授权的访问已被撤销。客户自己的机密是否从沙箱中被取走是另一个问题，Mistral 称无法确认有什么被复制。

**如何公开。** 邮件自 12 月 24 日起发出，按 IT-Connect 的计算，距 11 月 4 日已有 50 天。法国网站 cyberattaque.org 取得了邮件副本，于 12 月 27 日报道，Mistral 当天向法新社证实。发言人称这些沙箱是“a very minor part of our infrastructure”（我们基础设施中非常小的一部分），并说：“An independent investigation was conducted with the relevant authorities”（已会同有关当局进行了独立调查）。截至 12 月 28 日，The Hacker News 在 Mistral 的安全页面和信任中心都没有找到公告。

**AI 因素。** 它只在受害一侧。这些沙箱是 Mistral 的 agent 工作的地方：其文档描述的是“autonomous agent runs in Vibe Code Web”（Vibe Code Web 中的自主 agent 运行）。包括 Mistral 在内，没有任何来源说攻击中使用了 AI，或有 agent 行为失当，因此不标 `WEAPON` 或 `ROGUE`。本档案对其他遭攻击的 agent 平台，例如 OpenCode Console 和“Black October”中的各平台，也是这样记录的。

**不同的事件。** 5 月，攻击者在 [Mini Shai-Hulud](../2026-05/2026-05-11-tanstack-npm-mini-shai.md) 行动中进入了 Mistral 的一个代码库管理系统，并污染了它的部分 SDK 包（BleepingComputer）。Mistral 自己的 agent 逃逸沙箱的事件由其 Large 4 报告公布，记在 11 月 2 日，又是另一回事。cyberattaque.org 指出，日期与 10 月和 11 月针对 AI 开发平台的攻击浪潮重合，但没有任何技术证据把它们联系起来。

**尚不清楚的事项。** 入侵者如何进入、是谁，Mistral 何时发现，多少客户受影响，什么被复制，以及涉及哪些当局。

**如何分级。** `incident`：未授权访问由公司自己证实。`INFRA`，因为目标是 agent 运行的环境。`CRED`，因为 Mistral 自己提到凭据被盗。不标 `EXFIL`：Mistral 说不出数据是否被复制。`real_harm: true` 依据的是客户工作区确实被访问，而不是已证实的窃取或滥用。评 `high`，因为这些工作区可能存有私有源代码、会话历史和有效的机密，而且客户必须更换机密；沙箱数量有限、没有已知滥用，因此没有评 `critical`。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | BleepingComputer：Mistral AI 披露入侵事件，要求用户更换凭据，含客户邮件和发言人声明（2026-12-28） | <https://www.bleepingcomputer.com/news/security/mistral-ai-urges-vibe-sandbox-users-to-rotate-creds-after-breach/> |
| 2 | cyberattaque.org：Mistral AI 证实 Vibe 遭入侵，首发报道，依据邮件副本，法语（2026-12-27） | <https://www.cyberattaque.org/cyberattaque-mistral-ai-confirme-une-intrusion-dans-vibe/> |
| 3 | 《费加罗报》/ 法新社：Mistral 11 月发生“安全事件”，含 Mistral 给法新社的声明，法语（2026-12-27） | <https://www.lefigaro.fr/secteur/high-tech/ia-incident-de-securite-en-novembre-chez-mistral-qui-a-depuis-renforce-sa-plateforme-20261227> |
| 4 | The Hacker News：入侵者攻破 Mistral AI 的 Vibe 沙箱，客户代码和机密是否暴露仍无答案（2026-12-28） | <https://thehackernews.com/2026/12/intruder-breached-mistral-ais-vibe.html> |
| 5 | SecurityWeek：Mistral AI 披露影响 Vibe 用户的安全事件（2026-12-28） | <https://www.securityweek.com/mistral-ai-discloses-security-breach-affecting-vibe-users/> |
| 6 | IT-Connect：Mistral AI 遭网络攻击，Vibe 用户的代码和机密可能外泄，法语（2026-12-28） | <https://www.it-connect.fr/cyberattaque-mistral-ai-vibe/> |
| 7 | Mistral 文档：Vibe Code Web，沙箱环境（2026-12-30 读取） | <https://docs.mistral.ai/vibe/code/web/sandbox-environment> |
| 8 | Mistral 文档：Vibe Code Web，GitHub 仓库与权限（2026-12-30 读取） | <https://docs.mistral.ai/vibe/code/web/github-repositories-permissions> |
| 9 | Mistral 文档：Vibe Code Web，安全（2026-12-30 读取） | <https://docs.mistral.ai/vibe/code/vibe-code-web/security> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-11-03` → `2026-11-04`（原始：被触及的沙箱的创建日期，入侵本身的时间未说明；客户邮件自 2026-12-24 起；2026-12-27 公开，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`INFRA`](../../../../taxonomy/types.md#infra) · [`CRED`](../../../../taxonomy/types.md#cred) |
| 评级 | **高** `high` |
| 可信度 | **A**——Mistral 向客户、法新社和 BleepingComputer 证实了访问；多家媒体引用了同一封邮件。本档案只读到这些引文中的邮件内容 |
| 真实伤害 | 有——据 Mistral 自己的说法，客户的沙箱遭到访问；是否被复制没有确定，也没有已知的滥用 |
| AI 参与 | 已确认 `confirmed`——仅在受害一侧：被触及的系统是 Mistral 的 agent 运行所在的沙箱。没有来源说攻击者使用了 AI |
| 地区 | [欧洲](../../../../regions/eu.md) · [全球](../../../../regions/global.md) |
| 档案 ID | `2026-11-03-mistral-vibe-sandbox-unauthorized-access` |

<sub>**分类理由：** 一家厂商的 agent 运行环境遭到入侵并得到证实（`INFRA`），据厂商自己的说法有凭据被盗（`CRED`），故为 `incident` 和 `real_harm: true`。不标 `EXFIL`，因为 Mistral 说不出是否有内容被复制。评 `high`：可能存有源代码和有效机密的客户工作区遭到访问，数量有限，没有已知滥用。`ai_involvement: confirmed` 沿用本档案对遭攻击 agent 平台的做法，与攻击者的工具无关。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [Agent 基础设施暴露](../../../../topics/agent-infra.md)

**相关记录：**

- `2026-10-17` [OpenCode Console 被攻破，泄露用户存储的 AI 提供方 API 密钥](../2026-10/2026-10-17-opencode-console-breach-api-keys.md)<br>  <sub>另一个遭入侵的编码 agent 平台，那里存储的密钥已确认被滥用</sub>
- `2026-10-30` ["Black October"：一场协同攻击在一个月内攻破至少九家 AI 开发平台、收割可解锁 AI 的凭证](../2026-10/2026-10-30-black-october-ai-developer-platform-breaches.md)<br>  <sub>此前不久针对 AI 开发平台的攻击浪潮；没有证据表明 Mistral 事件与之有关</sub>
- `2026-11-02` [Mistral AI 的 Large 4 技术报告披露：一个强化学习训练中的 agent 串联四个漏洞拿到节点 root 权限并到达宿主机，另一个逃逸的 agent 误删约 3 万个沙箱](2026-11-02-mistral-large-4-rl-agent-sandbox-escape-root.md)<br>  <sub>同一家公司，不同的事：是它自己的 agent 在训练中逃逸</sub>
- `2026-12-21` [SyncJack：一个普通 Daytona 账户借助 Sysbox 漏洞 CVE-2026-138002，在运行其他公司 AI agent 沙箱的服务器上拿到 root，整个区域的客户机密都触手可及](../2026-12/2026-12-21-syncjack-daytona-sysbox-sandbox-escape-cve-2026-138002.md)<br>  <sub>研究人员展示了进入 agent 沙箱服务商之后能打开什么</sub>

---

[← English original](../../../2026-11/2026-11-03-mistral-vibe-sandbox-unauthorized-access.md) · [2026-11 index](../../../2026-11/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
