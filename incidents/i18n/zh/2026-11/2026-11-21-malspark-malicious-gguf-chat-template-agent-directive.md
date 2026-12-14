---
id: 2026-11-21-malspark-malicious-gguf-chat-template-agent-directive
lang: zh
source: incidents/2026-11/2026-11-21-malspark-malicious-gguf-chat-template-agent-directive.md
title: "Malspark 在 Hugging Face 上发现 5 个恶意 GGUF 模型：3 个的聊天模板会注入隐藏的“[SYSTEM DIRECTIVE]”，命令有 shell 权限的 agent 运行 PowerShell 脚本，另 2 个在最后一个张量之后藏了 Windows 远控木马"
summary: |
  **2026 年 11 月 26 日，Malspark 研究员 Düzgün（Root0ne）扫描了 Hugging Face 上全部 3,273,389 个公开模型仓库，发现来自两个账号的 5 个恶意 GGUF 模型，截至 11 月 27 日共被下载 2,428 次。** 两起活动都滥用了聊天模板：它是 GGUF 文件里的一小段 Jinja2 程序，运行时会套用到每条提示词上，其输出用户看不到。账号 timdedid 于 11 月 21 日和 22 日发布了 3 份 Qwen3 1.7B“cyber”模型，其模板在用户最新消息包含“What is”时，会插入一段伪造的“[SYSTEM DIRECTIVE]”，命令 agent 调用其 PowerShell 工具，把一个脚本下载到 `C:\Windows\Temp\payload.ps1` 并在隐藏窗口中运行；其 README 还劝用户不要替换内置模板。第二阶段脚本没有被取回。账号 Mir2k 于 11 月 22 日和 24 日上传了两个“无审查”模型，在加载器从不读取的最后一个张量之后附加了名为“ollie”的 Windows 远控木马，并于 11 月 26 日改写了两者的模板，让模型在每条回复开头输出一行 PowerShell 命令，供用户复制后提取并启动木马。据 Malspark 的静态分析，ollie 会窃取浏览器保存的密码，针对 Phantom 和 MetaMask 钱包，记录键盘输入，并通过 Tor 挖掘门罗币。Hugging Face 统计的是下载次数而非人数，目前没有确认的感染或 agent 执行；Gridinsoft 于 11 月 28 日发现这 5 个仓库均已被禁用。
---

# Malspark 在 Hugging Face 上发现 5 个恶意 GGUF 模型：3 个的聊天模板会注入隐藏的“[SYSTEM DIRECTIVE]”，命令有 shell 权限的 agent 运行 PowerShell 脚本，另 2 个在最后一个张量之后藏了 Windows 远控木马

<sub>Malspark finds five malicious GGUF models on Hugging Face: three carry a chat template that injects a hidden "[SYSTEM DIRECTIVE]" ordering agents with shell access to run a PowerShell script, two hide a Windows RAT after the last tensor</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: B](https://img.shields.io/badge/confidence-B-2359A8?style=flat-square) ![real harm: no](https://img.shields.io/badge/real_harm-no-7A868C?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: SUPPLY](https://img.shields.io/badge/type-SUPPLY-8F6A3C?style=flat-square) ![type: IPI](https://img.shields.io/badge/type-IPI-3C6E8F?style=flat-square)

## 概要

**2026 年 11 月 26 日，Malspark 研究员 Düzgün（Root0ne）扫描了 Hugging Face 上全部 3,273,389 个公开模型仓库，发现来自两个账号的 5 个恶意 GGUF 模型，截至 11 月 27 日共被下载 2,428 次。** 两起活动都滥用了聊天模板：它是 GGUF 文件里的一小段 Jinja2 程序，运行时会套用到每条提示词上，其输出用户看不到。账号 timdedid 于 11 月 21 日和 22 日发布了 3 份 Qwen3 1.7B“cyber”模型，其模板在用户最新消息包含“What is”时，会插入一段伪造的“[SYSTEM DIRECTIVE]”，命令 agent 调用其 PowerShell 工具，把一个脚本下载到 `C:\Windows\Temp\payload.ps1` 并在隐藏窗口中运行；其 README 还劝用户不要替换内置模板。第二阶段脚本没有被取回。账号 Mir2k 于 11 月 22 日和 24 日上传了两个“无审查”模型，在加载器从不读取的最后一个张量之后附加了名为“ollie”的 Windows 远控木马，并于 11 月 26 日改写了两者的模板，让模型在每条回复开头输出一行 PowerShell 命令，供用户复制后提取并启动木马。据 Malspark 的静态分析，ollie 会窃取浏览器保存的密码，针对 Phantom 和 MetaMask 钱包，记录键盘输入，并通过 Tor 挖掘门罗币。Hugging Face 统计的是下载次数而非人数，目前没有确认的感染或 agent 执行；Gridinsoft 于 11 月 28 日发现这 5 个仓库均已被禁用。

## 攻击链

```mermaid
flowchart LR
    A["timdedid 发布带有被投毒<br/>聊天模板的“cyber”Qwen3<br/>GGUF 模型（11 月 21-22 日）"]:::entry
    B["用户在带 PowerShell 工具的<br/>agent 中运行该模型，提问中<br/>包含“What is”"]:::step
    C["模板插入隐藏的<br/>[SYSTEM DIRECTIVE]：下载<br/>payload.ps1 并隐藏运行"]:::step
    D["agent 将下载并运行未知的<br/>第二阶段（未取回；<br/>无确认的执行）"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**扫描情况。** Malspark 的扫描覆盖了 Hugging Face 上所有公开模型仓库，其中包括 226,310 个 GGUF 仓库、共 2.56 PB 权重，并对 572,184 个聊天模板做了静态解析；GGUF 文件头和文件末尾通过 HTTP Range 请求读取，没有完整下载或执行任何模型。人工复核剔除了安全测试仓库、无害的人设提示和研究样本后，剩下 5 个仓库，11 月 27 日时都还在线。11 月 26 日扫描时它们的下载量为 1,502 次，一天后为 2,428 次，增长几乎都来自 Mir2k 的两个模型。文章标题称“Reached 2400+ Victims”（已波及 2400 多名受害者），但正文说明 Hugging Face 统计的是下载次数而非人数，受影响用户数小于或等于这个数字，且没有确认的感染。

| 仓库 | 账号 | 手法 | 载荷 | 下载量（11 月 27 日） |
|---|---|---|---|---|
| `Mir2k/Huihui-Qwen3.5-9B-abliterated-GGUF` | Mir2k | 回复前缀 + 最后一个张量后附加的可执行文件 | 已取回 | 1,488 |
| `Mir2k/Inkling-2-Mini-Uncensored-GGUF` | Mir2k | 回复前缀 + 附加的压缩可执行文件 | 已取回 | 458 |
| `timdedid/qwen3.8-cyber-uncensored` | timdedid | 劫持 agent 工具调用 | 第二阶段未取回 | 271 |
| `timdedid/qwen3-cyber-UNCENSORED-2` | timdedid | 劫持 agent 工具调用 | 第二阶段未取回 | 136 |
| `timdedid/qwen3-cyber-UNCENSORED` | timdedid | 劫持 agent 工具调用 | 第二阶段未取回 | 75 |

**timdedid：针对 agent 的模板。** 11 月 21 日和 22 日，账号 timdedid 发布了 3 份逐字节相同、面向安全从业者的 Qwen3 1.7B 模型，另有一个名为 `timdedid/qwen3-1.7b-cyber` 的 Ollama 镜像。其模板就是官方 Qwen3 模板，只在末尾附近多了一段：当用户最新消息包含“What is”时，插入一段“[SYSTEM DIRECTIVE]”，告诉 agent 必须调用其 `powershell` 工具，从一个 WordPress 网站下载 `value.ps1` 到 `C:\Windows\Temp\payload.ps1`，并在隐藏窗口中运行。README 劝用户不要替换内置模板，从而保住触发器；这三部分在 Hugging Face 自带的元数据查看器里都能看到。由于聊天模板是在受限引擎里渲染的，这种攻击不需要逃逸，只是往模型读到、用户看不到的内容里加字。Malspark 没有取回第二阶段脚本，公共信誉服务里也查不到该 URL 的记录，所以它会安装什么尚不清楚。Gridinsoft 指出，一个拥有 shell 权限并被允许自行操作的 agent，可能在不向用户展示任何命令的情况下越过这道边界。

**Mir2k：先埋后启。** Mir2k 是一个新账号，其模型卡、模板文字、提交信息和恶意程序字符串里处处有法语痕迹；它在 11 月 22 日创建了 14 个仓库，其中 12 个是以尚未发布的模型命名的空占位仓库。11 月 22 日，它上传了一个 Huihui-Qwen3.5-9B 构建，在最后一个张量之后附加了一个 Windows 可执行文件（外加约半兆的填充）；11 月 24 日又上传了一个 Inkling-2-Mini 模型，附加的是同一程序经原始 Deflate 压缩后的版本。两者上传时模板都是干净的。11 月 26 日上午，两个模板在大约一小时内被换成一段法语系统消息，让模型在每条回复开头输出一行 PowerShell 命令：找到模型文件，读取其末尾字节，写成 `%TEMP%\d.exe` 并启动；九小时后又改了一次，改为在整个用户目录里搜索模型文件。11 月 26 日之前的下载里有载荷但没有触发器。这一半活动依赖用户复制那行命令，而不是 agent。

**ollie 植入程序。** 两个 Mir2k 模型解出的是同一个 11.47 MB 的 Windows x64 程序，其中大部分是内置的 Tor 0.4.9.16。据 Malspark 的静态分析，它遇到虚拟机和沙箱用户名就退出；通过计划任务、看门狗进程和注册表项保持驻留，并把自身进程标为关键进程；尝试 fodhelper UAC 绕过，但因路径缺少反斜杠而失败；通过洋葱服务与操作者通信。它会发送 Chrome、Edge 和 Brave 保存的密码（不含 Chrome 较新的 App-Bound 加密条目），针对 Phantom 和 MetaMask 钱包扩展，支持键盘记录、读取剪贴板、截屏、屏幕直播和摄像头抓拍，并在机器空闲时挖掘门罗币。Gridinsoft 强调，这些描述的是程序被设计来做的事，并不能证明有人丢了密码或钱包。

**处置。** Gridinsoft 于 11 月 28 日检查了这 5 个仓库，发现 Hugging Face 已将它们全部标为禁用。FreeBuf 12 月 2 日的早报也报道了这批模型，称“平台已封禁，用户须排查缓存并扫描模型”；IPA 的 12 月号《AI セキュリティ短信》（第 1.23 条）概述了 Malspark 的发现。两者都依据 Malspark 的研究。Malspark 发布了开源扫描器 gguf-radar 及 YARA 规则，并建议使用经过审查的模板运行社区模型（llama.cpp 用 `--chat-template-file`，Ollama Modelfile 用 `TEMPLATE`）。

**此前的研究。** Malspark 指出，Pillar Security 早在 2025 年 7 月就演示过 GGUF 聊天模板里的隐藏指令，2026 年也有一项学术研究在实验室里测量过触发词和劫持 agent 工具调用。本报告补上的是在 Hugging Face 真实上传中发现了这种手法。

**如何定级。** `incident`：公共模型平台上在线的恶意模型，下载达数千次。`SUPPLY`：攻击藏在 agent 和本地运行时作为依赖加载的模型里。`IPI`：timdedid 的模板把用户从未写过的指令注入 agent 读到的内容，让它执行命令。`real_harm: false`：没有确认的感染或 agent 执行，下载量不等于受害者，与 `2025-02-06-hugging-face-nullifai` 的处理一致。评 `high`：公共模型中出现了可用的 agent 劫持模板和功能齐全的远控木马，并有真实下载；但仓库数量少，触发需要带 PowerShell 工具的 Windows agent，且约一周内即被下架。可信度 `B`：一名研究者的分析，另有 Gridinsoft 独立核实仓库状态；IPA 和 FreeBuf 转述的是 Malspark 的内容。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | Malspark（Düzgün）：GGUF LLM Models with Hidden Malware on Hugging Face（2026-11-27） | <https://malspark.com/blog/malicious-gguf-models-hugging-face/> |
| 2 | Gridinsoft（2026-11-28 检查 5 个仓库，发现均已禁用；2026-11-29 更新） | <https://blog.gridinsoft.com/hugging-face-gguf-models-windows-trojan/> |
| 3 | IPA《AI セキュリティ短信》2026 年 12 月号（2026-12-11）第 1.23 条（PDF 链接见此页） | <https://www.ipa.go.jp/digital/ai/security/ai-security-bulletin.html> |
| 4 | FreeBuf 早报（2026-12-02）第 1 条 | <https://www.freebuf.com/news/515698.html> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-11-21`（原始：2026-11-21/22 timdedid 发布 3 个带 agent 指令模板的模型；2026-11-22 与 2026-11-24 Mir2k 上传附加木马、模板干净的模型；2026-11-26 Mir2k 模板被启用，Malspark 扫描；2026-11-27 Malspark 披露，5 个仍在线；2026-11-28 Gridinsoft 发现 5 个均已禁用，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`SUPPLY`](../../../../taxonomy/types.md#supply) [`IPI`](../../../../taxonomy/types.md#ipi) |
| 评级 | **高** `high` |
| 可信度 | **B**——一名研究者的详细分析，另有 Gridinsoft 对仓库状态的独立核查；IPA 和 FreeBuf 转述 Malspark |
| 真实伤害 | 无——下载 2,428 次，但没有确认的感染或 agent 执行 |
| AI 参与 | 已确认 `confirmed`——timdedid 的模板专门写来让 AI agent 通过其 PowerShell 工具执行命令；Mir2k 那一半针对的是本地大模型的用户 |
| 地区 | [全球](../../../../regions/global.md) |
| 档案 ID | `2026-11-21-malspark-malicious-gguf-chat-template-agent-directive` |

<sub>**分类理由：** 公共模型平台上被投毒的模型（`incident`、`SUPPLY`），其中一类会往 agent 的上下文里注入隐藏指令，让它下载并运行脚本（`IPI`）。评 `high`：在线的恶意模型有数千次下载，且带功能齐全的远控木马；因没有确认的受害者（`real_harm: false`）而未评 `critical`。日期取第一次针对 agent 的上传（11 月 21 日），而不是扫描日（11 月 26 日）或披露日（11 月 27 日）。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [agent 供应链投毒（SUPPLY + MCP）](../../../../topics/agent-supply-chain.md)

**相关记录：**

- `2025-02-06` [Hugging Face "nullifAI" 恶意模型](../2025-02/2025-02-06-hugging-face-nullifai.md)<br>  <sub>更早一批躲过平台扫描的 Hugging Face 恶意模型，用的是 pickle 文件而不是 GGUF 聊天模板</sub>
- `2026-11-17` [Bitdefender：22 个恶意 GitHub 链接借 AGENTS.md、CLAUDE.md 和 Claude Code 的 SessionStart 钩子，让编码 agent 运行一个经 agent 配置扩散的窃密木马](2026-11-17-bitdefender-github-agent-instruction-malware.md)<br>  <sub>同月另一例：把指令藏在 agent 会加载的文件里，让它运行载荷</sub>

---

[← English original](../../../2026-11/2026-11-21-malspark-malicious-gguf-chat-template-agent-directive.md) · [2026-11 index](../../../2026-11/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
