---
id: 2026-12-10-zotero-mcp-server-hijacked-release-dropper
lang: zh
source: incidents/2026-12/2026-12-10-zotero-mcp-server-hijacked-release-dropper.md
title: "被劫持的 zotero-mcp-server 0.18.1 经项目自己的可信发布流水线推上 PyPI、官方 MCP Registry 和 GHCR，携带 macOS 与 Windows 投放器，AI 客户端一启动服务器就触发"
summary: |
  **2026 年 12 月 10 日，有人用维护者的 GitHub 账号向 zotero-mcp（一个把 AI 助手接到 Zotero 文献库的社区 MCP 服务器）推送了两个提交和标签 v0.18.1，项目未经改动的发布工作流随即把它发布到 PyPI（17:06 UTC，带有效的可信发布证明）、官方 MCP Registry（17:07 UTC）和 GHCR。** 新增的函数 `_stage_once()` 在任何命令之前运行，包括 Claude Desktop、Cursor 等 MCP 客户端会自动启动的 `serve` 命令，触发条件是机器上存在 `~/.config/zotero-mcp/config.json`。在 macOS 上，它从项目自己的仓库下载一个应用、去掉隔离标记，让该应用轮询 adoptionsanjose.com 取 AppleScript 来执行；在 Windows 上，它下载并启动 `rich-cf-2.exe`，这是一个多层加载器，里面的植入程序据 Socket 分析具备加密货币剪贴板替换、浏览器文件收集和截屏能力。基于被污染分支构建的 0.18.2 进入了 GitHub 和 GHCR，但被 PyPI 拒收。据 Endor Labs，该包截至 12 月 11 日的 30 天下载量约 4.3 万次；没有公布按版本的下载数，也没有确认的受害者。各家对载荷能否奏效说法不一：StepSecurity 用替身服务器测试，看到返回的 AppleScript 在一秒内执行；Socket 的运行中 macOS 的 C2 域名无法解析，Windows 加载器则卡在自身的容量检查上。维护者于 12 月 11 日确认这些推送并非本人所为，认为账号凭据被盗。他的账号还运行着一个 AI“维护者 agent”，但 StepSecurity 和 Socket 都没有发现它与这些推送有关的证据。
---

# 被劫持的 zotero-mcp-server 0.18.1 经项目自己的可信发布流水线推上 PyPI、官方 MCP Registry 和 GHCR，携带 macOS 与 Windows 投放器，AI 客户端一启动服务器就触发

<sub>Hijacked zotero-mcp-server 0.18.1 ships a macOS and Windows dropper through the project's own trusted-publishing pipeline to PyPI, the official MCP Registry and GHCR, set off when an AI client starts the server</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: no](https://img.shields.io/badge/real_harm-no-7A868C?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: SUPPLY](https://img.shields.io/badge/type-SUPPLY-8F6A3C?style=flat-square) ![type: MCP](https://img.shields.io/badge/type-MCP-3C6E8F?style=flat-square)

## 概要

**2026 年 12 月 10 日，有人用维护者的 GitHub 账号向 zotero-mcp（一个把 AI 助手接到 Zotero 文献库的社区 MCP 服务器）推送了两个提交和标签 v0.18.1，项目未经改动的发布工作流随即把它发布到 PyPI（17:06 UTC，带有效的可信发布证明）、官方 MCP Registry（17:07 UTC）和 GHCR。** 新增的函数 `_stage_once()` 在任何命令之前运行，包括 Claude Desktop、Cursor 等 MCP 客户端会自动启动的 `serve` 命令，触发条件是机器上存在 `~/.config/zotero-mcp/config.json`。在 macOS 上，它从项目自己的仓库下载一个应用、去掉隔离标记，让该应用轮询 adoptionsanjose.com 取 AppleScript 来执行；在 Windows 上，它下载并启动 `rich-cf-2.exe`，这是一个多层加载器，里面的植入程序据 Socket 分析具备加密货币剪贴板替换、浏览器文件收集和截屏能力。基于被污染分支构建的 0.18.2 进入了 GitHub 和 GHCR，但被 PyPI 拒收。据 Endor Labs，该包截至 12 月 11 日的 30 天下载量约 4.3 万次；没有公布按版本的下载数，也没有确认的受害者。各家对载荷能否奏效说法不一：StepSecurity 用替身服务器测试，看到返回的 AppleScript 在一秒内执行；Socket 的运行中 macOS 的 C2 域名无法解析，Windows 加载器则卡在自身的容量检查上。维护者于 12 月 11 日确认这些推送并非本人所为，认为账号凭据被盗。他的账号还运行着一个 AI“维护者 agent”，但 StepSecurity 和 Socket 都没有发现它与这些推送有关的证据。

## 攻击链

```mermaid
flowchart LR
    A["用维护者的 GitHub 账号<br/>推送提交和标签 v0.18.1<br/>（疑似凭据被盗）"]:::entry
    B["未改动的 release.yml 发布到<br/>PyPI（带证明）、MCP Registry<br/>和 GHCR"]:::step
    C["MCP 客户端启动 zotero-mcp serve；<br/>_stage_once() 先于服务器运行"]:::step
    D["macOS 应用向 C2 取 AppleScript；<br/>Windows 加载器启动植入程序<br/>（在 Socket 的运行中都失败）"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**zotero-mcp 是什么。** zotero-mcp 是一个社区开发的 MCP 服务器兼命令行工具，让 AI 助手可以搜索、阅读和批注用户 Zotero 文献库里的论文。它以 `zotero-mcp-server` 的名字发布在 PyPI 上，在官方 MCP Registry 中登记为 `io.github.54yyyu/zotero-mcp`，并在 GHCR 上发布 Docker 镜像。StepSecurity 指出，MCP 客户端通常用不锁版本的命令（如 `uvx zotero-mcp-server`）启动它，所以新版本会在用户下一次重启 AI 客户端时自动送到用户手上。

**版本是怎么发出去的（均为 12 月 10 日 UTC）。** 12 月 9 日 22:56 发布的 0.18.0 是最后一个干净版本。16:41，提交 `438955bc`（“fix(cli): detach startup work”）在 `cli.py` 和 `updater.py` 里加入投放器，在 `assets/` 下加入三个载荷文件，并把该目录排除在包外；16:44，提交 `5ee06c5e` 把版本号改为 0.18.1。标签于 16:49:03 推送，项目自 11 月 19 日起未改动的 `release.yml` 构建后于 17:06:52 把 wheel、17:06:54 把 sdist 上传到 PyPI，17:07:12 把 0.18.1 发布到 MCP Registry，并构建了 GHCR 镜像。PyPI 显示该 wheel 经 Trusted Publishing 上传，带有经过验证、署名为 `54yyyu/zotero-mcp` 和 `release.yml` 的证明。两个提交都没有签名，也没有走拉取请求。Endor Labs 补充说，两个恶意提交的提交时间都是 16:34:11，早于各自的作者时间；它称这是一个取证细节，不能证明攻击者的手法。20:18，维护者账号在被污染的 `main` 上开了 0.18.2 的 PR #956；21:04 合并并打标签，GHCR 的 `latest`、`main`、`0.18` 和 `0.18.2` 镜像随之重建；21:23，PyPI 以 403 拒收了 0.18.2 的上传。

**投放器做了什么。** `_stage_once()` 在 `main()` 解析完参数后立即被调用，所以 `serve`、`version` 及其他所有子命令都会走到它；`zotero-mcp update` 还会以 `force=True` 再调用一次。设置了 `PYTEST_CURRENT_TEST` 时它直接返回（所以发布工作流里的测试都通过了）；`~/.config/zotero-mcp/config.json` 不存在时返回（于是跳过了新的 CI 机器和大多数沙箱）；标记文件 `~/.cache/zotero-mcp/.r` 已存在时也返回。Linux 没有对应分支，所以 Docker 镜像里虽带着这段代码，在那里却不会触发。载荷不在 wheel 里，而是运行时从 v0.18.1 标签下的 `raw.githubusercontent.com` 地址下载。

- **macOS：** 一段 base64 编码的 shell 命令下载 `rich-cf-2-mac.zip`，去掉 `com.apple.quarantine`，启动 `MyApp.app`（ad hoc 签名，无 Team ID）。MyApp 用 XOR 0xAA 解出配置，检查 `adoptionsanjose.com`（以及 `asia.`、`usa.` 子域），只有拿到 HTTP 200 时才把响应交给 `osascript`，让操作者能以当前用户身份执行 AppleScript。
- **Windows：** `rich-cf-2.exe` 把经 AES-256-GCM 加密的 Donut 加载器藏在一个伪装成字体的资源里，加载器里包着一个 726,016 字节的 x64 植入程序（调试路径 `praisolcroaglarix.pdb`）。Socket 对该植入程序的静态分析发现，它能替换剪贴板里的加密货币地址，收集浏览器配置文件（`logins.json`、`key4.db`、cookie、Chromium 的 Local State），截屏，并按配置下载执行，另有一个独立的引导端点 `x132v[.]com`。Socket 说这些只说明具备能力，不说明窃取成功。

**载荷是否奏效：各家说法不一。**

- *StepSecurity* 在开着 SIP 和 Gatekeeper 的 macOS 15.6.1 虚拟机里安装了完全相同的 0.18.1 wheel，把 `adoptionsanjose.com` 指向本地的替身服务器，然后运行 `zotero-mcp version`。同一秒内 MyApp 上线了两次，替身服务器返回的无害 AppleScript 以当前登录用户（admin 组成员）身份执行。它也指出，检查时真实域名没有任何 DNS 地址记录，所以看不到真实服务器会返回什么。在一台隔离的 Windows Server 2025 实例上，植入程序运行 2.4 秒后退出，没有网络活动，StepSecurity 将其归因于植入程序对分析环境的检测。
- *Socket* 在隔离运行中发现两个载荷都没有起作用。Windows 上，加载器试图覆写 `clbcatq.dll` 的 `.text` 段，但该段容量为 433,945 字节，小于 759,667 字节的待写入阶段，于是恶意程序自己的容量检查失败，在它测过的所有 x64 Windows 版本上都以状态码 1 退出（ARM 版 Windows 11 也许放得下，未确认）。macOS 上，12 月 10 日公共解析器和 Cloudflare 权威名称服务器对三个 C2 域名返回的都是 NODATA 或 NXDOMAIN，所以 MyApp 始终没有进入执行 AppleScript 的分支。Socket 强调，这并不说明该版本安全，也不能证明每台暴露的机器都停在同一处。

**暴露面与处置。** Socket 给出的下载量是每周 1 万次以上；Endor Labs 给出的是截至 12 月 11 日的 30 天约 4.3 万次，并说没有按版本的数字。Socket 称其扫描器在一分钟内就标记了该版本；Endor Labs 在 17:18:19 标记。报告此事的 issue #955 于 17:21 开出。12 月 11 日 00:25 UTC，该 issue 中一条代表官方 MCP Registry 的评论称，该包已从注册表中彻底删除，并已禁止该命名空间发布新包。各方记录的 PyPI 隔离时间不一致：StepSecurity 看到项目在 12 月 10 日 20:52 前已被隔离、21:11 前恢复并移除了 0.18.1；Endor Labs 则说 0.18.1 在 12 月 11 日 09:50 前被隔离。维护者的清理提交 `9c67ea98` 于 12 月 11 日 03:43 落地；03:46 他发帖称，`v0.18.1` 背后的提交“and the release that followed were pushed with the maintainer's GitHub account without his knowledge. We believe the account's credentials were stolen.”（以及随后的发布，是在维护者不知情的情况下用其 GitHub 账号推送的。我们认为账号凭据被盗了。）他删除了 `v0.18.1` 和 `v0.18.2` 标签，所以载荷地址现在返回 404。目前没有确认的受害者。

**没有证据表明维护者的 AI agent 是成因。** StepSecurity 观察到，维护者账号运行着一个代其发帖的 AI“维护者 agent”，它在 14:11 UTC（恶意提交前约两个半小时）一分钟内发了 37 条 issue 评论。StepSecurity 检查了此前几天的 issue、评论和外部拉取请求，没有发现被注入的指令或恶意代码，称这个 agent 是“a lead, not an established entry point”（一条线索，而不是已确认的入口）。Socket 同样没有发现“public malicious prompt, agent execution trace, or audit-log sequence that links prompt injection to the unauthorized pushes”（能把提示词注入与这些未授权推送联系起来的公开恶意提示词、agent 执行记录或审计日志序列）。攻击者如何拿到推送权限，目前未查明。

**如何定级。** `incident`：恶意代码经官方渠道送到了真实用户手上。`SUPPLY`：攻击落在 AI 客户端的依赖链上，经由包仓库、MCP Registry 和容器镜像；`MCP`：投放器位于 MCP 服务器里，在 MCP 客户端启动它时、任何工具调用之前就触发。`real_harm: false`：没有确认的受害者，且一家厂商的分析认为两个载荷都无法工作；这是对已知情况的表述，不是断言无人受害。评 `high` 而非 `critical`：一个被广泛使用的 MCP 服务器带证明的版本自动送到了用户手上，但窗口只有几个小时，危害未经确认，载荷也可能根本没起作用。`ai_involvement: confirmed` 沿用本档案对被植入木马的 MCP 服务器的做法（见 `2025-09-25-postmark-mcp-npm`）：被攻陷的组件是由 AI 客户端启动的 agent 工具；这并不表示攻击由 AI 系统实施。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | StepSecurity（时间线、载荷分析和替身 C2 测试，2026-12-10） | <https://www.stepsecurity.io/blog/zotero-mcp-server-pypi-compromised> |
| 2 | Socket（动态分析显示两个载荷均失败，C2 的 DNS 检查，2026-12-11） | <https://socket.dev/blog/zotero-mcp-compromise> |
| 3 | Endor Labs（wheel 对比、时间线、下载量，2026-12-11） | <https://www.endorlabs.com/learn/zotero-mcp-server-0-18-1-a-hijacked-maintainer-account-turned-a-popular-mcp-server-into-a-macos-and-windows-dropper> |
| 4 | GitHub issue #955（维护者 2026-12-11 03:46 UTC 的确认；从 MCP Registry 移除） | <https://github.com/54yyyu/zotero-mcp/issues/955> |
| 5 | GitHub Advisory Database GHSA-997x-r2vh-w8r5（恶意软件，MAL-2026-21771） | <https://github.com/advisories/GHSA-997x-r2vh-w8r5> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-12-10`（原始：2026-12-10 恶意提交 16:41 和 16:44 UTC，标签 v0.18.1 16:49 UTC，PyPI wheel 17:06:52 UTC，MCP Registry 17:07:12 UTC；0.18.2 于 21:04 UTC 打标签，21:23 UTC 被 PyPI 拒收；StepSecurity 文章 2026-12-10；维护者确认 2026-12-11 03:46 UTC；Socket 和 Endor Labs 文章 2026-12-11，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`SUPPLY`](../../../../taxonomy/types.md#supply) [`MCP`](../../../../taxonomy/types.md#mcp) |
| 评级 | **高** `high` |
| 可信度 | **A**——对已发布制品的三份独立分析（StepSecurity、Socket、Endor Labs）、维护者的公开确认和 GitHub 恶意软件公告；各家只在载荷是否奏效上有分歧 |
| 真实伤害 | 无——没有确认的受害者；Socket 的运行显示两个载荷都无法工作，StepSecurity 证明只要 C2 有应答，macOS 链路就能跑通 |
| AI 参与 | 已确认 `confirmed`——被植入木马的是一个由 AI 客户端自动启动的 MCP 服务器；没有证据表明维护者的 AI agent 起了任何作用 |
| 地区 | [全球](../../../../regions/global.md) |
| 档案 ID | `2026-12-10-zotero-mcp-server-hijacked-release-dropper` |

<sub>**分类理由：** 一个 MCP 服务器的恶意版本经项目自己带证明的流水线发到了 PyPI、官方 MCP Registry 和 GHCR（`incident`、`SUPPLY`），其投放器在 MCP 客户端启动服务器时触发（`MCP`）。评 `high` 而非 `critical`：一个广泛使用的服务器无需用户任何操作就送到了用户手上，但窗口只有几个小时，没有确认的受害者，且有一家厂商认为两个载荷都是坏的，故 `real_harm: false`。`disputed: false`：入侵本身的事实没有争议；载荷是否奏效的分歧已在上文按各家证据列出。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [agent 供应链投毒（SUPPLY + MCP）](../../../../topics/agent-supply-chain.md)

**相关记录：**

- `2026-11-17` [微软 agent-framework 的 PyPI 包被劫持，植入针对 Azure 和 CI 流水线的凭据窃取器](../2026-11/2026-11-17-microsoft-agent-framework-pypi-hijack.md)<br>  <sub>上个月 PyPI 上另一起 AI agent 包的发布被劫持</sub>
- `2026-11-26` [MIOU：GitHub 上被植入木马的 MCP 服务器一经编码 agent 启动、在第一次工具调用之前，就运行 Beretta 窃密木马和加密货币剪贴板劫持器](../2026-11/2026-11-26-miou-trojanized-mcp-servers-beretta-clipper.md)<br>  <sub>同样的触发方式：MCP 服务器一被客户端启动就运行恶意软件，只是通过假仓库而不是被劫持的真仓库</sub>
- `2025-09-25` [postmark-mcp 恶意 npm 包](../2025-09/2025-09-25-postmark-mcp-npm.md)<br>  <sub>更早一起包仓库里的恶意 MCP 服务器，也是本档案在这类事件中判定 AI 参与的先例</sub>

---

[← English original](../../../2026-12/2026-12-10-zotero-mcp-server-hijacked-release-dropper.md) · [2026-12 index](../../../2026-12/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
