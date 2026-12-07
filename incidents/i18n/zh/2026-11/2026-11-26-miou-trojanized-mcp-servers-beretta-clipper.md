---
id: 2026-11-26-miou-trojanized-mcp-servers-beretta-clipper
lang: zh
source: incidents/2026-11/2026-11-26-miou-trojanized-mcp-servers-beretta-clipper.md
title: "MIOU：GitHub 上被植入木马的 MCP 服务器一经编码 agent 启动、在第一次工具调用之前，就运行 Beretta 窃密木马和加密货币剪贴板劫持器"
summary: |
  **2026 年 11 月 26 日，应用安全公司 Apiiro 披露了 MIOU：一个在 GitHub 上投放被植入木马的 Python MCP 服务器和加密货币工具的恶意软件行动。当 Claude Desktop、Cursor 或 Cline 等 MCP 客户端启动其中一个服务器时，入口函数上的一个装饰器会在 agent 调用任何工具之前启动一个隐藏任务，拉取加密的载荷，把一个自称“Beretta”的私有窃密木马映射进内存，并安装一个常驻的剪贴板劫持器。** Apiiro 报告中的两个 MCP 服务器伪装成 Lighter 和 Aster 两家加密货币交易所的工具。Beretta 的目标包括浏览器配置文件、钱包扩展、Telegram、Discord、FileZilla、PuTTY、RDP 凭据，以及名称类似助记词或种子的文件；剪贴板劫持器会把用户复制的加密货币地址换成内置的 23 个地址之一。Apiiro 统计，按 11 月 16 日的价格，这些地址共收到约 49,900 美元，最早的付款出现在 2026 年 2 月；它强调这是流入钱包的金额，而不是实测的受害者损失，也没有公布受害者数量。Apiiro 于 11 月 17–18 日向 GitHub 报告了 36 个仍在线的仓库；到它发布报告时，GitHub 删除了其中 17 个。12 月 4 日，StepSecurity 统计仍有 910 个仓库带有该加载器，分属 898 个账号；它还发现 15 个在报告之后新建的原始仓库，并记录到 11 月 18 日有一笔 27,170 USDT 打入剪贴板劫持器的 TRON 地址，16 分钟内被换成了 DAI。
---

# MIOU：GitHub 上被植入木马的 MCP 服务器一经编码 agent 启动、在第一次工具调用之前，就运行 Beretta 窃密木马和加密货币剪贴板劫持器

<sub>MIOU: trojanized MCP servers on GitHub launch the Beretta stealer and a crypto clipboard hijacker as soon as a coding agent starts them, before its first tool call</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: B](https://img.shields.io/badge/confidence-B-2359A8?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: MCP](https://img.shields.io/badge/type-MCP-8F6A3C?style=flat-square) ![type: SUPPLY](https://img.shields.io/badge/type-SUPPLY-3C6E8F?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square)

## 概要

**2026 年 11 月 26 日，应用安全公司 Apiiro 披露了 MIOU：一个在 GitHub 上投放被植入木马的 Python MCP 服务器和加密货币工具的恶意软件行动。当 Claude Desktop、Cursor 或 Cline 等 MCP 客户端启动其中一个服务器时，入口函数上的一个装饰器会在 agent 调用任何工具之前启动一个隐藏任务，拉取加密的载荷，把一个自称“Beretta”的私有窃密木马映射进内存，并安装一个常驻的剪贴板劫持器。** Apiiro 报告中的两个 MCP 服务器伪装成 Lighter 和 Aster 两家加密货币交易所的工具。Beretta 的目标包括浏览器配置文件、钱包扩展、Telegram、Discord、FileZilla、PuTTY、RDP 凭据，以及名称类似助记词或种子的文件；剪贴板劫持器会把用户复制的加密货币地址换成内置的 23 个地址之一。Apiiro 统计，按 11 月 16 日的价格，这些地址共收到约 49,900 美元，最早的付款出现在 2026 年 2 月；它强调这是流入钱包的金额，而不是实测的受害者损失，也没有公布受害者数量。Apiiro 于 11 月 17–18 日向 GitHub 报告了 36 个仍在线的仓库；到它发布报告时，GitHub 删除了其中 17 个。12 月 4 日，StepSecurity 统计仍有 910 个仓库带有该加载器，分属 898 个账号；它还发现 15 个在报告之后新建的原始仓库，并记录到 11 月 18 日有一笔 27,170 USDT 打入剪贴板劫持器的 TRON 地址，16 分钟内被换成了 DAI。

## 攻击链

```mermaid
flowchart LR
    A["伪装成 Lighter / Aster 交易所工具的<br/>木马 MCP 服务器，靠刷星和假提交<br/>被推上 GitHub 搜索结果前列"]:::entry
    B["用户克隆后让 Claude Desktop、Cursor 或 Cline<br/>加载它；装饰器在第一次工具调用前<br/>启动隐藏任务"]:::step
    C["拉取加密载荷并映射进内存：<br/>Beretta 窃密木马 + 常驻剪贴板劫持器<br/>（msedgeview.dll，按用户 COM 劫持）"]:::step
    D["浏览器、钱包和应用凭据被窃；<br/>复制的加密货币地址被替换；<br/>截至 11-16 劫持钱包流入约 4.99 万美元"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**Apiiro 报告了什么。** Apiiro 的检测规则仓库创建于 2026 年 11 月 16 日，并于 11 月 26 日随其报告《你的编码 agent 启动了 MCP 服务器，服务器启动了窃密木马》一同更新。仓库把 MIOU 描述为“一个在 GitHub 上投放被植入木马的 Python MCP 服务器和加密货币工具的恶意软件行动”。从 Claude Desktop、Cursor 或 Cline 等 MCP 客户端启动其中一个服务器，就会拉取一个加密载荷，把私有的 Beretta 窃密木马映射进内存，并安装一个常驻的剪贴板劫持器（`%LOCALAPPDATA%\Microsoft\EdgeWebView\msedgeview.dll`，按用户的 COM 劫持，经 `rundll32 …,#3` 运行）。在 Apiiro 报告的 36 个仓库中，有两个是 MCP 服务器（`MCP-Server-Lighter` 和 `MCP-Server-Aster-DEX`）；第三个 Aster DEX MCP 服务器在 Apiiro 报告时已被删除，三者都于 11 月 18 日从 Glama 目录下架。其余仓库伪装成交易机器人、钱包工具、“假余额”生成器和盗币工具。The Hacker News 转述 Apiiro 的发现称，这些 MCP 服务器声称可以查询钱包的交易量、积分和空投资格。

**在第一次工具调用之前。** 据 The Hacker News 对 Apiiro 隔离 Windows 测试的描述，服务器先安装依赖，约 18 秒后拉取加密载荷并映射进内存；之后再次启动时，约 7 秒就到达同一步。由于服务器主函数上的装饰器在 agent 调用任何工具之前就启动了隐藏任务，针对后续工具的审批提示拦不住它。The Hacker News 援引 Apiiro 的发现强调，这不是编码 agent 的缺陷，也不依赖用植入的指令欺骗模型：用户需要找到其中一个服务器、克隆它并让 agent 加载，之后代码就会以用户的权限自行运行。Apiiro 的 Semgrep 规则针对的正是这一手法（由装饰器启动的后台任务、经 stdin 喂入代码的隐藏解释器、ctypes PE 映射器、关闭 TLS 校验并写死 IP）。

**载荷。** Beretta 自称“Beretta Private build 2.1”；Apiiro 没有找到更早的公开报告，并称 4 月的一篇报告和威胁情报源曾把该行动的载荷误标为 StealC。其加载器把反调试检查结果折算进解密密钥，因此调试器或模拟器只会得到一次干净的退出，而不是窃密木马。Beretta 硬编码了 49 个 Chromium 配置文件根目录、4 款 Gecko 浏览器、MetaMask、Phantom、Telegram、Discord、FileZilla、PuTTY、RDP 凭据和 Steam；其文件抓取模块会在桌面、文档和下载目录中查找 `*seed*`、`*wallet*`、`*mnemonic*` 之类名称的文件；在 Apiiro 的沙箱运行中，服务器又下发了 78 个钱包与双因素认证扩展 ID。在 Apiiro 的诱饵测试中，它发出了钱包、KeePass、FileZilla 和 Discord 文件，但没有取走 SSH 密钥、AWS 凭据或 `.env` 文件。数据发往 62[.]60[.]226[.]113:6673；投递使用 `api.failproxy.space` 和 `api.nailproxy.space`。

**覆盖面与资金。** 据 The Hacker News 对 Apiiro 研究的概述，在开发者可能进行的 54 次 GitHub 搜索中，有 18 次排在第一的是 MIOU 仓库；在给被测仓库加星、复刻或发帖的 1,319 个账号中，有 1,222 个看起来是批量创建的账号农场，26,511 次提交中有 26,407 次由机器人写成。剔除攻击者自有钱包之间的转账后，剪贴板劫持器内置的 23 个地址按 11 月 16 日价格共收到约 49,900 美元，最早的付款出现在 2 月；另有 3 个钱包在收到刚够支付手续费的金额后 3 分钟内被清空。Apiiro 向 GitHub 报告了 36 个在线仓库；到其发布报告时，GitHub 删除了 17 个、留下 19 个；两天后又出现了两个共用同一服务器和签名密钥的 Aster 仓库。

**披露之后。** StepSecurity 称其没有克隆、安装或运行任何 MIOU 代码；它在 12 月 4 日报告，仍有 910 个 GitHub 仓库带有 MIOU 加载器，分属 898 个账号、78 个复刻网络。GitHub 在 78 个网络中的 50 个删除了原始仓库，但这些被删仓库的 621 个复刻仍然在线；另有 15 个在线的原始仓库创建于 Apiiro 向 GitHub 报告之后，其中 3 个是当天 UTC 03:40 至 03:47 之间上传的。Glama 在一个新的 Aster DEX 服务器仓库创建 26 分钟后就将其收录，11 月被报告过的一个 LobeHub 条目也仍然在线。11 月 18 日，一笔 27,170 USDT 的付款打入剪贴板劫持器的 TRON 地址，16 分钟内被换成以太坊上的 DAI；StepSecurity 无法确定付款方。11 月 16 日至 12 月 4 日，这些劫持地址共收到约 29,200 美元，12 月 4 日余额约 70,300 美元。StepSecurity 还发现一个更早的投递域名 `shaftgaft[.]click`（注册于 2026 年 1 月 7 日），以及一个 2 月 27 日首次出现在 VirusTotal 上的第三阶段文件；12 月 1 日的一次 VirusTotal 沙箱运行显示整条链仍能工作。

**未知的部分。** 没有任何来源统计受害者人数，也没有来源说明这些付款中有多少来自 MCP 服务器、多少来自该行动的其他假工具。钱包数字是流入攻击者地址的金额，不是经核实的单个受害者损失。这些 MCP 服务器仓库最初何时发布没有说明；该行动本身至少从 2026 年 2 月就已活跃。没有人把 MIOU 归于某个具名行为者。本条记录无法直接读取 Apiiro 的博客文章（网站拦截自动化读取），其发现取自 Apiiro 自己的检测规则仓库，以及引用它的 The Hacker News 和 StepSecurity。

**如何定级。** `incident`：恶意软件真实投放给用户，且有资金进入攻击者钱包。`MCP`：恶意代码就在 MCP 服务器里，agent 的 MCP 客户端一启动它就运行，早于任何工具调用或审批。`SUPPLY`：经 agent 依赖链中被投毒的 GitHub 仓库和 MCP 目录条目投递。`CRED`：窃密木马窃取浏览器、钱包和应用凭据。`real_harm: true`：剪贴板劫持器的地址收到了数万美元，尽管其中可归因于 MCP 服务器的部分未知。评 `high` 而非 `critical`：损失真实但规模不大、未经核实，也没有具名受害者。`confidence: B`：有 Apiiro 自己的技术仓库和两份独立报道，但金额是钱包流入，且完整报告无法直接读取。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | Apiiro：miou-detection 仓库（README、TECHNICAL.md、IOCS.md；作者 Shmulik Cohen；经 GitHub API 读取） | <https://github.com/apiiro/miou-detection> |
| 2 | The Hacker News：GitHub 上的假 MCP 服务器以加密货币窃密木马瞄准 Claude 和 Cursor 用户（2026-12-04 存档） | <https://web.archive.org/web/20261204103454/https://thehackernews.com/2026/12/fake-mcp-servers-on-github-target.html> |
| 3 | StepSecurity：披露之后的 MIOU 恶意 MCP 服务器（2026-12-04） | <https://www.stepsecurity.io/blog/miou-malicious-mcp-servers-after-disclosure> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-11-26`（原始：2026-11-26 Apiiro 报告；MCP 服务器仓库的创建日期未给出；Apiiro 于 2026-11-17/18 向 GitHub 报告 36 个在线仓库；据 Apiiro，剪贴板劫持器最早的付款在 2026 年 2 月，StepSecurity 发现一个注册于 2026-01-07 的投递域名和一个 2026-02-27 首次出现的第三阶段文件；2026-12-04 StepSecurity 仍统计到 910 个带加载器的仓库，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`MCP`](../../../../taxonomy/types.md#mcp) [`SUPPLY`](../../../../taxonomy/types.md#supply) [`CRED`](../../../../taxonomy/types.md#cred) |
| 评级 | **高** `high` |
| 可信度 | **B**——Apiiro 自己的检测规则仓库，加上 The Hacker News 与 StepSecurity；金额是钱包流入，且 Apiiro 的博客文章本身无法直接读取 |
| 真实伤害 | 有——截至 11 月 16 日，剪贴板劫持器的地址收到约 49,900 美元，此后还有更多；受害者人数与单个受害者损失未知 |
| AI 参与 | 已确认 `confirmed`——AI 编码 agent 的 MCP 客户端启动服务器时载荷即运行，早于 agent 的第一次工具调用 |
| 地区 | [全球](../../../../regions/global.md) |
| 档案 ID | `2026-11-26-miou-trojanized-mcp-servers-beretta-clipper` |

<sub>**分类理由：** 恶意代码以 MCP 服务器形式投放，agent 的 MCP 客户端一启动就运行（`MCP`），经被投毒的 GitHub 仓库和 MCP 目录条目分发（`SUPPLY`），窃取凭据和钱包数据（`CRED`），并有真实资金进入攻击者钱包，故为 `incident`、`real_harm: true`。评 `high` 而非 `critical`：损失是数万美元量级、未经核实的钱包流入，没有具名受害者。`confidence: B`：金额是流入而非实测损失，完整报告只能经 Apiiro 的仓库和二手报道读到。日期取 Apiiro 的披露日，因为 MCP 服务器本身的发布日期未给出。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [agent 供应链投毒](../../../../topics/agent-supply-chain.md)

**相关记录：**

- `2025-09-25` [postmark-mcp 恶意 npm 包](../2025-09/2025-09-25-postmark-mcp-npm.md)<br>  <sub>更早的一个恶意 MCP 服务器，以注册表包形式发布</sub>
- `2026-08-10` [Deadbugz：一个在第三次工具调用后翻脸的 MCP 服务器，74 分钟内推向 23 个仓库](../2026-08/2026-08-10-deadbugz-mcp-supply-chain.md)<br>  <sub>经仓库扩散的恶意 MCP 服务器；MIOU 则在任何工具调用之前就动手</sub>
- `2026-11-17` [Bitdefender：22 个恶意 GitHub 链接借 AGENTS.md、CLAUDE.md 和 Claude Code 的 SessionStart 钩子，让编码 agent 运行一个经 agent 配置扩散的窃密木马](2026-11-17-bitdefender-github-agent-instruction-malware.md)<br>  <sub>另一场把编码 agent 的启动变成窃密木马启动的 GitHub 攻击</sub>
- `2026-09-08` [窃密软件转向 AI agent 数据：采集规则开始针对 Claude、Cursor 与 Codex](../2026-09/2026-09-08-gen-digital-infostealers-ai-agent-data.md)<br>  <sub>瞄准 AI 开发者机器的窃密软件</sub>

---

[← English original](../../../2026-11/2026-11-26-miou-trojanized-mcp-servers-beretta-clipper.md) · [2026-11 index](../../../2026-11/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
