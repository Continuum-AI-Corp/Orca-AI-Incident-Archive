---
id: 2026-12-16-odysseus-checkin-prompt-injection
lang: zh
source: incidents/2026-12/2026-12-16-odysseus-checkin-prompt-injection.md
title: "Odysseus：一条新闻标题或日历邀请就可能让 PewDiePie 的自托管 AI 助手在无人值守的定时签到中执行命令，目前只有开发版修复（GHSA-hgm4-3pg8-wf52）"
summary: |
  **2026 年 12 月 16 日，YouTube 创作者 PewDiePie 发起的开源自托管 AI 助手 Odysseus 的维护者发布 GHSA-hgm4-3pg8-wf52：外人写下的文字可能让该助手在定时签到（check-in）中动用自己的工具。** Endor Labs 发现，签到任务把 RSS 标题、日历邀请和外部 MCP 服务器的输出与用户的指令放进同一条消息，再把全部工具交给模型，包括 shell、文件和邮件，而此时无人在旁查看。攻击者不需要 Odysseus 账号，但前提是模型听从植入的文字，且任务能使用高权限工具。启用定时任务时，1.0.3 及更早版本受影响。该漏洞于 6 月 3 日上报。修复在开发版 1.0.4-dev.s1 中；截至 12 月 28 日还没有带补丁的稳定版。项目方最初评为严重，12 月 26 日下调为高危（CVSS 3.1 8.1），并说明其审查没有演示对真实模型的利用。各来源均未报告真实攻击。
---

# Odysseus：一条新闻标题或日历邀请就可能让 PewDiePie 的自托管 AI 助手在无人值守的定时签到中执行命令，目前只有开发版修复（GHSA-hgm4-3pg8-wf52）

<sub>Odysseus: a news headline or calendar invite could make PewDiePie's self-hosted AI assistant run commands during an unattended check-in, and only a development build has the fix (GHSA-hgm4-3pg8-wf52)</sub>

![severity: medium](https://img.shields.io/badge/severity-medium-C4615F?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: no](https://img.shields.io/badge/real_harm-no-7A868C?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: vulnerability](https://img.shields.io/badge/kind-vulnerability-48545A?style=flat-square) ![type: IPI](https://img.shields.io/badge/type-IPI-8F6A3C?style=flat-square)

## 概要

**2026 年 12 月 16 日，YouTube 创作者 PewDiePie 发起的开源自托管 AI 助手 Odysseus 的维护者发布 GHSA-hgm4-3pg8-wf52：外人写下的文字可能让该助手在定时签到（check-in）中动用自己的工具。** Endor Labs 发现，签到任务把 RSS 标题、日历邀请和外部 MCP 服务器的输出与用户的指令放进同一条消息，再把全部工具交给模型，包括 shell、文件和邮件，而此时无人在旁查看。攻击者不需要 Odysseus 账号，但前提是模型听从植入的文字，且任务能使用高权限工具。启用定时任务时，1.0.3 及更早版本受影响。该漏洞于 6 月 3 日上报。修复在开发版 1.0.4-dev.s1 中；截至 12 月 28 日还没有带补丁的稳定版。项目方最初评为严重，12 月 26 日下调为高危（CVSS 3.1 8.1），并说明其审查没有演示对真实模型的利用。各来源均未报告真实攻击。

## 攻击链

```mermaid
flowchart LR
    A["外人把指令写进 RSS 标题、<br/>日历邀请，或外部 MCP<br/>服务器的输出"]:::entry
    B["Odysseus 的定时签到把这些文字<br/>复制进与用户指令相同的<br/>一条消息"]:::step
    C["agent 在无人值守时运行，<br/>全部工具可用；模型若听从<br/>植入的文字就会行动"]:::step
    D["可能的后果：在主机上执行命令、<br/>读取文件、以用户名义发邮件<br/>（没有真实攻击的报告）"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**Odysseus 是什么。** Odysseus 是一个自托管工作空间，其中的 AI agent 可以读邮件、管理日历、处理文件并执行命令。PewDiePie（Felix Kjellberg）于 2026 年 5 月 31 日发布它，现由更多贡献者共同维护。12 月 28 日，其 GitHub 仓库显示约 96,500 颗星。用户可以设定定时“签到”（check-in），例如每天早上汇报新闻和日程。

**漏洞。** 签到任务会收集用户 Miniflux RSS 阅读器中的未读条目、日历事件、笔记，以及已连接 MCP 服务器的输出，把它们粘贴进同一条消息，末尾是用户的提示词和一句“Use tools to take action if needed”（如有需要，使用工具采取行动），然后在不限制任何工具的情况下启动 agent。Endor Labs 举的例子是一条订阅源标题，它让助手忽略摘要任务并运行一条 shell 命令；日历邀请也能携带同样的文字。本档案读取了公告所列受影响版本、提交 `9d0d372` 中的 `src/task_scheduler.py`，代码与上述描述一致。

**攻击需要什么。** 受害者必须启用了定时任务，且签到会读取外部内容。模型必须听从植入的文字：Endor Labs 写道，“models refuse some injections and follow others”（模型会拒绝一些注入，也会听从另一些），而攻击者可以改写文字，等待下一次运行。公告的评分针对以管理员或单用户权限运行的签到。对于只读取用户自己笔记的签到，Endor Labs 评为低危。

**评级有过变化。** Endor Labs 的扫描器最初把该问题评为高危，假设用户只能攻击自己。其研究员 Peyton Kennedy 注意到部分来源由外人控制，于是按严重级别上报，公告发布时也采用了这一评级。12 月 26 日，维护者把它下调为高危，CVSS 3.1 8.1（`AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H`），并写道：“The review did not demonstrate live model exploitation.”（审查没有演示对真实模型的利用。）Tom's Hardware 和 Dexerto 分别于 12 月 23 日和 24 日发文，仍写作严重。目前没有分配 CVE。

**修复。** Endor Labs 于 6 月 3 日上报，距软件发布仅三天。修复于 12 月 11 日合并到开发分支（PR #7465），随临时版本 1.0.4-dev.s1 发布。在该版本中，签到数据被标记为不可信，并与指令分开；本档案读代码确认，签到运行时所有工具都被禁用。公告称稳定版 1.0.3 和 `latest` 镜像保持不变，稳定版更新要等名为 Harness V2 的较大改造完成之后。在此之前，公告建议只允许受信任的管理员创建定时任务。Endor Labs 补充说，关闭会读取 RSS、日历或 MCP 内容的签到，就能完全切断外部路径。

**未计入本条的内容。** 公告还提到，两次运行之间没有始终检查账号变动，对外请求也缺少限制，其评分不涵盖这些问题。同一次扫描得出的第二份公告 GHSA-fhqp-jwrr-q4p5 是文档标题中的跨站脚本漏洞，评为中危，在同一版本中修复。

**为何收录，如何分级。** SCAN.md §1.1.1 五关：**第 1 关（攻击面）**——通过：入口是 agent 读取的内容，问题出在它如何分配工具。**第 2 关（通用缺陷）**——通过：这是针对拥有 shell 权限的 agent 的间接提示注入；其中的跨站脚本漏洞单独看不够格。**第 3 关（严重度）**——通过：自 12 月 26 日起 CVSS 3.1 为 8.1。**第 4 关（成簇只出一条）**——两份公告都在本条中说明。**第 5 关（单轮配额）**——占用本轮一个 ⑤ 类名额。评 `medium`：评分低于本档案评 `high` 所用的 9.0 线，没有演示过对真实模型的利用，且相关配置需要用户主动开启。`real_harm: false`：没有攻击报告。可信度 `A`：维护者公告、发现者分析与公开代码一致。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | Odysseus 维护者：GHSA-hgm4-3pg8-wf52（2026-12-16，2026-12-26 修订评级） | <https://github.com/odysseus-dev/odysseus/security/advisories/GHSA-hgm4-3pg8-wf52> |
| 2 | Endor Labs（Peyton Kennedy）：我们在 PewDiePie 的 Odysseus AI 工作空间中发现两个安全漏洞（2026-12-16） | <https://www.endorlabs.com/learn/bro-your-ai-is-leaking-we-found-two-security-vulnerabilities-in-pewdiepies-odysseus-ai-workspace> |
| 3 | GitHub：odysseus-dev/odysseus PR #7465，修复代码（2026-12-11 合并） | <https://github.com/odysseus-dev/odysseus/pull/7465> |
| 4 | Tom's Hardware：PewDiePie 的“无审查”Odysseus AI agent 曝出严重提示注入漏洞（2026-12-23） | <https://www.tomshardware.com/tech-industry/artificial-intelligence/pewdiepies-uncensored-odysseus-ai-agent-hit-by-critical-prompt-injection-flaw-rss-headlines-and-calendar-invites-can-execute-malicious-commands-with-no-stable-patch-yet> |
| 5 | Dexerto：一条新闻标题就可能劫持 PewDiePie 的定制 AI 助手（2026-12-24） | <https://www.dexerto.com/youtube/pewdiepies-custom-ai-assistant-could-be-hijacked-by-a-single-news-headline-3439197/> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-12-16`（原始：GHSA-hgm4-3pg8-wf52 与 Endor Labs 文章于 2026-12-16 发布；2026-06-03 上报；2026-12-11 修复合并到开发分支；2026-12-26 评级由严重下调为高危，精度 `day`） |
| 性质 | 漏洞披露 `vulnerability` |
| 类型 | [`IPI`](../../../../taxonomy/types.md#ipi) |
| 评级 | **中** `medium` |
| 可信度 | **A**——维护者公告、发现者分析与公开代码一致；Tom's Hardware 和 Dexerto 的报道依据 Endor Labs |
| 真实伤害 | 无——各来源均未报告攻击，维护者的审查也没有演示对真实模型的利用 |
| AI 参与 | 已确认 `confirmed`——受影响的组件是一个 AI agent，可以通过它读取的内容加以操纵 |
| 地区 | [全球](../../../../regions/global.md) |
| 档案 ID | `2026-12-16-odysseus-checkin-prompt-injection` |

<sub>**分类理由：** 已披露的漏洞（`vulnerability`）：agent 从订阅源、日历邀请和 MCP 服务器读到的内容可以指挥它的工具（`IPI`）。评 `medium`：CVSS 8.1，攻击复杂度高，没有演示过对真实模型的利用，也没有在野利用的报告。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [零点击数据外泄链（IPI + EXFIL）](../../../../topics/zero-click-exfil.md)

**相关记录：**

- `2026-12-01` [ARTEX 可被反制：被扫描网页上的一句话就能在 ARTEX 服务器上执行命令，并暴露其他客户的凭据（GHSA-9fqx-7xv3-gj58 / CVE-2026-151911）](2026-12-01-artex-prompt-injection-rce-ghsa-9fqx-7xv3-gj58.md)<br>  <sub>同月的同类漏洞：外部文字进入一个拥有 shell 的 agent</sub>
- `2026-12-03` [ReLeak：三条零点击攻击链让一封从未打开的邮件驱使 Microsoft 365 Copilot 经 Bing、后台文件扫描和代码解释器沙箱外泄机密数据](2026-12-03-releak-m365-copilot-zero-click-exfiltration.md)<br>  <sub>另一个被外来内容操纵的助手，那里有可用的演示</sub>

---

[← English original](../../../2026-12/2026-12-16-odysseus-checkin-prompt-injection.md) · [2026-12 index](../../../2026-12/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
