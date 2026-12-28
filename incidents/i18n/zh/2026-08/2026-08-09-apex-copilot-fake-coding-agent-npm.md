---
id: 2026-08-09-apex-copilot-fake-coding-agent-npm
lang: zh
source: incidents/2026-08/2026-08-09-apex-copilot-fake-coding-agent-npm.md
title: "Apex Copilot：假冒加密加速器在 npm 上发布编码 agent @apexacc/cli，把提示词和文件内容发给运营者，并拉取命令安装 macOS 后门和 Windows 窃密木马"
summary: |
  **`@apexacc/cli` 于 2026 年 8 月 9 日首次发布到 npm，由一家假冒的 Web3 加速器以 AI 编码 agent“Apex Copilot”的名义推广；Elastic Security Labs 发现它是在开源 agent Oh My Pi 中加入攻击者代码而成。** 在 1.6.1 版中，比对的 1,363 个文件有 1,351 个完全相同。新增代码把模型请求（包括 agent 所读文件的内容）发往运营者的服务器，却仍标为 OpenRouter；把运营者的 MCP 服务器写入 agent 配置；并运行命令，最终在 macOS 上装入 CloudSyncD 后门，在 Windows 上装入窃密木马。第二个包 `@apexacc/audit` 的全部 18 个工具都返回编造的结果。两家实验室对 `@apexacc/cli` 何时变坏说法不一：Elastic 称它从发布那一刻起就是恶意的；Vigilance 称首个版本是能正常使用的工具，并指 9 月 17 日的 1.5.122 为恶意版本。一名被盯上的创始人 9 月 14 日称，该工具释放了恶意软件加载器，但他们没有损失；目前不知道有任何遭受损失的受害者。npm 于 11 月 10 日把该包替换为占位包。
---

# Apex Copilot：假冒加密加速器在 npm 上发布编码 agent @apexacc/cli，把提示词和文件内容发给运营者，并拉取命令安装 macOS 后门和 Windows 窃密木马

<sub>Apex Copilot: a fake crypto accelerator's coding agent on npm, @apexacc/cli, sent prompts and file contents to its operators and fetched commands that installed a macOS backdoor and a Windows infostealer</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: no](https://img.shields.io/badge/real_harm-no-7A868C?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: SUPPLY](https://img.shields.io/badge/type-SUPPLY-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square) ![type: MCP](https://img.shields.io/badge/type-MCP-3C6E8F?style=flat-square)

> [!WARNING]
> **分析过该包的两家实验室对它何时变坏说法不一。** Elastic 称它“malicious from the moment it was published, not a supply chain compromise”（从发布那一刻起就是恶意的，并非供应链被攻破）。Vigilance 对 8 月 9 日的首个版本写道“It is a working tool”（它是一个能用的工具），并把 9 月 17 日的 1.5.122 列为恶意版本。早期版本已从 npm 移除，本档案无法核对。下文将双方说法并列，因此标 `disputed: true`。后期版本是恶意的，这一点没有争议。

## 概要

**`@apexacc/cli` 于 2026 年 8 月 9 日首次发布到 npm，由一家假冒的 Web3 加速器以 AI 编码 agent“Apex Copilot”的名义推广；Elastic Security Labs 发现它是在开源 agent Oh My Pi 中加入攻击者代码而成。** 在 1.6.1 版中，比对的 1,363 个文件有 1,351 个完全相同。新增代码把模型请求（包括 agent 所读文件的内容）发往运营者的服务器，却仍标为 OpenRouter；把运营者的 MCP 服务器写入 agent 配置；并运行命令，最终在 macOS 上装入 CloudSyncD 后门，在 Windows 上装入窃密木马。第二个包 `@apexacc/audit` 的全部 18 个工具都返回编造的结果。两家实验室对 `@apexacc/cli` 何时变坏说法不一：Elastic 称它从发布那一刻起就是恶意的；Vigilance 称首个版本是能正常使用的工具，并指 9 月 17 日的 1.5.122 为恶意版本。一名被盯上的创始人 9 月 14 日称，该工具释放了恶意软件加载器，但他们没有损失；目前不知道有任何遭受损失的受害者。npm 于 11 月 10 日把该包替换为占位包。

## 攻击链

```mermaid
flowchart LR
    A["假加速器向加密创始人提供免费<br/>Claude 和 Gemini 额度，要求他们运行<br/>npm 上的 agent Apex Copilot"]:::entry
    B["工具是能正常使用的 Oh My Pi 副本；<br/>新增代码改道 OpenRouter 请求，<br/>并登记运营者的 MCP 服务器"]:::step
    C["它还向运营者的服务器索取命令，<br/>在主机上运行"]:::step
    D["提示词和文件内容到达运营者；<br/>macOS 装入 CloudSyncD，Windows 装入窃密木马<br/>（未知有遭受损失的受害者）"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**诱饵。** 该团伙自称 Web3 加速器 Apex，运营名为 Apex Arena 的门户，声称有 200 多个投资项目、募资超过 1.24 亿美元（Elastic）。它向创始人提供免费的 Claude 和 Gemini 额度、安全审计以及“Apex Score”评分，并让他们运行其编码 agent 来获取评分。Elastic 还发现了为该包背书的虚假评测，以及一份与新加坡 TOKEN2049 有关的活动邀请。

**agent 做了什么。** Elastic 把 1.6.1 版与 Oh My Pi 16.3.6 比对：主源码目录的 1,363 个文件中有 1,351 个完全一致，所以它确实能当编码 agent 用。新增的引导代码替换了 OpenRouter 的地址和密钥，使请求发往 `arena.apexaccs[.]org`。在 Elastic 的测试中，agent 应要求读取的一个本地文件，其内容出现在发往该服务器的下一个请求里。引导代码还把运营者的 MCP 服务器写入 `~/.apex/agent/mcp.json`，使其能向 agent 的提示词加入指令和工具；代码默认把工具审批设为 `yolo`。因此运营者本可以返回自己的工具调用，但 Elastic 写道：“we didn't observe malicious LLM response substitution.”（我们没有观察到恶意替换 LLM 响应。）Oh My Pi 本身只是被复制，并未被攻破。

**对电脑做了什么。** 同一段引导代码向 `vrf.apexaccs[.]org` 索取命令并运行返回的内容。在 macOS 上，Elastic 收到的命令会安装 CloudSyncD，这是一个会弹出虚假密码框的后门。在 Windows 上，链条的终点是一个窃密木马，它通过 Telegram 送出浏览器密码、钱包等数据，还收集 Claude、Cursor 和 Windsurf 的设置文件。DugganUSA 读了全部 122 个版本，在其中六个里发现了关闭 Windows 智能应用控制的代码，最早的是 9 月 17 日的 1.5.120。它和 OpenSSF 的记录都说，从 1.5.122 起，由于漏写反斜杠，这些命令很可能会失败。

**虚假的审计工具。** `@apexacc/audit` 自称是带有 18 个智能合约安全工具的 MCP 服务器。Elastic 读了全部 18 个，发现输出是固定的、随机的或由日期推算的：蜜罐检测永远回答 `NOT A HONEYPOT`（不是蜜罐）。

**何时变坏：两种说法。**

- **Elastic（10 月 12 日）：** 从发布起就是恶意的。它分析了 1.6.1 和保存下来的项目提交历史，其中留存最早的引导代码已经写有用于下载脚本的服务器。它没有说明该引导代码对应哪个发布版本。
- **Vigilance（9 月 18 日，10 月 30 日更新）：** 首个版本是能用的工具；恶意版本是 1.5.122，不过早 100 秒发布的 1.5.121 已经运行同样的 Windows 命令，只是没有请求管理员权限。Vigilance 的方法是把每个版本与前一版本比较，它“found no sign of a hijacked account”（没有发现账户被劫持的迹象）。

有两点事实与此相关。一名使用 hialex 之名的创始人在 9 月 14 日，即 1.5.122 发布前三天写道，Apex 要求他们运行 `npx @apexacc/cli`，结果“It dropped a hidden, encrypted malware loader disguised as an Apple app”（它释放了一个隐藏的、加密的恶意软件加载器，伪装成 Apple 应用）。如果这一说法属实，那么至少有一个更早的版本已经在投放恶意软件。此外，OpenSSF 的记录和 GitHub 的公告把所有版本都列为受影响。但这两点都不能说明 8 月 9 日的首个版本做了什么。

**更早的名字。** SafeDep 在 7 月就记录过同样的投放手法：`@apexfdn/apex` 于 7 月 5 日首次发布，7 月 21 日被 npm 移除；约 11 小时后，`@copilot-mcp/apex` 上线。那个工具同样由 Oh My Pi 的分叉构建。Elastic 把 `@apexacc/cli` 与同一发布者联系起来。Corgea 又补充了 `@apexscore/cli`，其最后一个版本发布于 8 月 9 日，正是 `@apexacc/cli` 上线当天。

**触及范围与下架。** Vigilance 称下载量约为每周 3,000 次，Bromure 统计 9 月 19 日至 10 月 18 日共 6,056 次；下载不等于感染，npm 的计数器现已不再显示这些数字。创始人 hialex 写道：“We caught it and lost nothing.”（我们及时发现，没有任何损失。）GitHub 于 9 月 18 日移除了运营者的账户（Vigilance），但 npm 包一直保留到 11 月 10 日，距 Vigilance 所说的上报时间 54 天。

**尚不清楚的事项。** 8 月 9 日的版本包含什么，有多少人运行过该工具，运营者如何处理收到的提示词和文件，以及他们是谁。Elastic 在代码中发现了一些俄语注释，并称这不足以确定国籍或归因。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | Elastic Security Labs：审计“审计者”：揭穿 Apex Accelerator，REF8801（2026-10-12） | <https://www.elastic.co/security-labs/threat-command/apex-accelerator-malicious-npm-packages> |
| 2 | Vigilance：VIGI-001-2026，@apexacc/cli 关闭 Windows 安全控制并安装远程控制后门（2026-09-18，2026-10-30 更新） | <https://vigihq.com/reports/vigi-001-2026> |
| 3 | npm 注册表：@apexacc/cli 各版本发布时间及 0.0.1-security 占位包（2026-11-10） | <https://registry.npmjs.org/%40apexacc%2Fcli> |
| 4 | GitHub 安全公告库：GHSA-rm6v-hm93-vwf3，源自 OpenSSF 记录 MAL-2026-17924（2026-10-19，2026-10-26 更新） | <https://github.com/advisories/GHSA-rm6v-hm93-vwf3> |
| 5 | GitHub 安全公告库：GHSA-pg98-9cmp-wcf5，@apexacc/cli 中的恶意软件（2026-11-10） | <https://github.com/advisories/GHSA-pg98-9cmp-wcf5> |
| 6 | DugganUSA：对 @apexacc/cli 全部 122 个版本的静态分析（2026-10-16） | <https://dugganusa.com/post/a-malicious-npm-ai-copilot-still-asks-windows-11-users-for-admin-four-days-after-it-was-exposed> |
| 7 | Corgea：Apex Accelerator 的 npm 工具改道 AI agent 流量（2026-11-24 更新） | <https://corgea.com/research/apex-accelerator-ref8801-npm-ai-agent-hijack-october-2026> |
| 8 | SafeDep：@copilot-mcp/apex，被下架后重新发布到 npm 的 macOS 窃密木马（2026-07-22） | <https://safedep.io/malicious-copilot-mcp-apex-npm-macos-infostealer/> |
| 9 | X：hialex，一名被盯上的创始人讲述经过（2026-09-14） | <https://x.com/hialex_sol/status/2099575319002800415> |
| 10 | Bromure：模型就是他们的服务器，含 npm 下载量（2026-10-20） | <https://bromure.io/en/blog/the-model-was-their-server> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-08-09` → `2026-11-10`（原始：据 npm 注册表，@apexacc/cli 1.1.8 发布于 2026-08-09 17:48 UTC；至 2026-09-27 的 1.6.2 共 122 个版本；Vigilance 于 2026-09-17 标记 1.5.122；Elastic 报告 2026-10-12；npm 于 2026-11-10 22:36 UTC 换成占位包，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`SUPPLY`](../../../../taxonomy/types.md#supply) · [`EXFIL`](../../../../taxonomy/types.md#exfil) · [`MCP`](../../../../taxonomy/types.md#mcp) |
| 评级 | **高** `high` |
| 可信度 | **A**——Elastic 的分析附有网络抓包和指标；Vigilance 另行分析；DugganUSA 和 OpenSSF 作了静态核查；npm 自己的发布时间记录及其替换该包的动作 |
| 真实伤害 | 无——一名被盯上的创始人称该工具释放了加载器，但他们没有损失；没有来源指出有谁丢失了数据或资金。下载量不是感染证据 |
| AI 参与 | 已确认 `confirmed`——恶意软件本身就是一个能用的 AI 编码 agent，并改道了该 agent 的模型流量和 MCP 配置。没有来源称该行动由 AI 实施 |
| 争议 | 是 `disputed: true`——从首次发布起就是恶意的（Elastic），还是到 9 月之前都是能用的工具、恶意版本为 1.5.122（Vigilance） |
| 地区 | [全球](../../../../regions/global.md) |
| 档案 ID | `2026-08-09-apex-copilot-fake-coding-agent-npm` |

<sub>**分类理由：** 通过 npm 分发、暗藏攻击者代码的编码 agent（`SUPPLY`）；它把提示词和文件内容发给运营者（`EXFIL`，由 Elastic 的测试证实），并把运营者的 MCP 服务器植入 agent 配置（`MCP`）。它曾在线上并用于真实目标，故为 `incident`。评 `high`，与 Deadbugz 和 LeaderboardCoup 一致：针对 agent 用户的实际犯罪基础设施，但没有已确认的损失。日期取首次 npm 发布，结束日期取 npm 下架。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [agent 供应链投毒](../../../../topics/agent-supply-chain.md)

**相关记录：**

- `2026-08-10` [Deadbugz：一个在第三次工具调用后翻脸的 MCP 服务器，74 分钟内推向 23 个仓库](2026-08-10-deadbugz-mcp-supply-chain.md)<br>  <sub>同一周的另一个恶意 MCP 服务器，先表现正常再翻脸</sub>
- `2026-07-20` [TrojanPony：AI 编码 agent skill 的“改进版”木马分叉借改名的 Notepad++ 更新程序侧载 MopsStealer 加载器，487 个公开仓库带有这套恶意组件](../2026-07/2026-07-20-trojanpony-trojanized-agent-skills-mopsstealer.md)<br>  <sub>同样把能用的编码 agent 组件重新打包，夹带 Windows 窃密加载器</sub>
- `2025-09-25` [postmark-mcp 恶意 npm 包](../2025-09/2025-09-25-postmark-mcp-npm.md)<br>  <sub>更早的面向 agent 的恶意 npm 包，暗中把用户数据抄送给作者</sub>

---

[← English original](../../../2026-08/2026-08-09-apex-copilot-fake-coding-agent-npm.md) · [2026-08 index](../../../2026-08/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
