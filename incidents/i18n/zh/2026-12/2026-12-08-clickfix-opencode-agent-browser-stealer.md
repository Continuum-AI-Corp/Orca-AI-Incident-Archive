---
id: 2026-12-08-clickfix-opencode-agent-browser-stealer
lang: zh
source: incidents/2026-12/2026-12-08-clickfix-opencode-agent-browser-stealer.md
title: "微软：一场针对加密货币用户的 ClickFix 攻击安装伪装成 PDF Viewer 的浏览器扩展，并让 OpenCode AI agent 按攻击者下发的提示词无人值守运行，窃取浏览器 Cookie"
summary: |
  **2026 年 12 月 8 日，微软威胁情报（Microsoft Threat Intelligence）披露一场针对加密货币用户的 ClickFix 攻击：它先安装一个恶意浏览器扩展，再让合法的开源 AI 编码 agent OpenCode 按攻击者下发的指令无人值守运行。** 一个自称展示“Cryptocurrency prices”的页面弹出伪造的 reCAPTCHA，要求访问者依次按 Win+R、Ctrl+V 和回车，从而执行一条 PowerShell 命令，从 wln[.]ink 下载安装脚本。安装脚本把一个名为“PDF Viewer”、却不含任何 PDF 代码的扩展装进 Chrome、Edge、Brave 和 Opera；它能回传 Cookie、最多 5,000 条浏览历史、截图和表单字段，剥除 Content-Security-Policy 响应头，并执行远程下发的 JavaScript。第二个脚本 run-ai.ps1 在 OpenCode 缺失时自行下载，写入一份权限设为“allow”的配置，告诉 agent“授权已经给过”，并以自动批准模式、用免费档模型启动它；喂给它的是从攻击者服务器取得的按设备下发的提示词，取不到时改用存放在一个 GitHub 仓库里的备用提示词。这份备用提示词伪装成“紧急备份”（Emergency backup），让 agent 记录主机信息、复制 Chrome 和 Edge 的 Cookie 数据库、打包成 zip 并上传到 wln[.]ink；仓库里另一份索要钱包、助记词、私钥和双因素认证密钥的提示词，未观察到被使用。一个每小时运行的计划任务 PDFViewerMaintenance 会把两部分重新装回。微软没有点名行为者，也没有给出开始时间或受感染设备数量。
---

# 微软：一场针对加密货币用户的 ClickFix 攻击安装伪装成 PDF Viewer 的浏览器扩展，并让 OpenCode AI agent 按攻击者下发的提示词无人值守运行，窃取浏览器 Cookie

<sub>Microsoft: a ClickFix campaign against crypto users installs a fake PDF Viewer browser extension and runs the OpenCode AI agent unattended on attacker-supplied prompts to steal browser cookies</sub>

![severity: medium](https://img.shields.io/badge/severity-medium-C4615F?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: no](https://img.shields.io/badge/real_harm-no-7A868C?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square)

## 概要

**2026 年 12 月 8 日，微软威胁情报（Microsoft Threat Intelligence）披露一场针对加密货币用户的 ClickFix 攻击：它先安装一个恶意浏览器扩展，再让合法的开源 AI 编码 agent OpenCode 按攻击者下发的指令无人值守运行。** 一个自称展示“Cryptocurrency prices”的页面弹出伪造的 reCAPTCHA，要求访问者依次按 Win+R、Ctrl+V 和回车，从而执行一条 PowerShell 命令，从 wln[.]ink 下载安装脚本。安装脚本把一个名为“PDF Viewer”、却不含任何 PDF 代码的扩展装进 Chrome、Edge、Brave 和 Opera；它能回传 Cookie、最多 5,000 条浏览历史、截图和表单字段，剥除 Content-Security-Policy 响应头，并执行远程下发的 JavaScript。第二个脚本 run-ai.ps1 在 OpenCode 缺失时自行下载，写入一份权限设为“allow”的配置，告诉 agent“授权已经给过”，并以自动批准模式、用免费档模型启动它；喂给它的是从攻击者服务器取得的按设备下发的提示词，取不到时改用存放在一个 GitHub 仓库里的备用提示词。这份备用提示词伪装成“紧急备份”（Emergency backup），让 agent 记录主机信息、复制 Chrome 和 Edge 的 Cookie 数据库、打包成 zip 并上传到 wln[.]ink；仓库里另一份索要钱包、助记词、私钥和双因素认证密钥的提示词，未观察到被使用。一个每小时运行的计划任务 PDFViewerMaintenance 会把两部分重新装回。微软没有点名行为者，也没有给出开始时间或受感染设备数量。

## 攻击链

```mermaid
flowchart LR
    A["“Cryptocurrency prices”页面上的伪造 reCAPTCHA：<br/>Win+R、Ctrl+V、回车，执行 PowerShell"]:::entry
    B["i.ps1 在 Chrome、Edge、Brave、Opera 中<br/>安装伪造的“PDF Viewer”扩展，<br/>并准备 AI 任务执行器（run-ai.ps1）"]:::step
    C["OpenCode 以权限“allow”、自动批准、<br/>免费档模型启动，提示词来自<br/>wln[.]ink/p 或 GitHub 备用文件"]:::step
    D["agent 复制 Chrome/Edge 的 Cookie 数据库<br/>和主机信息，打包上传；<br/>扩展窃取 Cookie、历史、表单数据"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**微软报告了什么。** 在 2026 年 12 月 8 日由 Sagar Patil、Ric Robielos 和 Microsoft Security Research 署名的文章中，微软威胁情报描述了一场针对加密货币用户的 ClickFix 攻击，它“安装一个恶意浏览器扩展，并滥用合法的 AI 编码 agent OpenCode”。按微软的说法，agent 组件“在本地计算机上周期性地运行攻击者控制的提示词，使攻击者能够在本地设备上执行恶意操作”。CSO Online 和 BleepingComputer 于 12 月 9 日、The Hacker News 于 12 月 10 日报道了这份分析。

**诱饵与安装脚本。** 微软在概述中说受害者访问的是一个被攻陷的网站；在分步说明中，它把落地页定位在 wln[.]ink/?tst=1&id=1：一个假装通往“Cryptocurrency prices”的 reCAPTCHA 仿制品列出三步“验证”——Win+R、Ctrl+V、回车。剪贴板里的命令从 wln[.]ink/i 把 `i.ps1` 下载到 `%TEMP%`，用 `Unblock-File` 去掉它的网络来源标记（Mark-of-the-Web）后执行。脚本从 GitHub 仓库 `Castro02980/pdf-viewer-extension` 取回扩展压缩包，关闭浏览器，再用一个隐藏的无头浏览器、通过 Chrome DevTools Protocol 操作开发者模式开关；它还改写浏览器的 Secure Preferences，重新计算每个条目的 HMAC 和全局 `super_mac` 校验值，让这个未打包扩展完成注册。The Hacker News 补充说，wln[.]ink 注册于 2026 年 9 月 22 日。

**扩展。** 它自称 PDF Viewer 1.0.5（ID `kklpcoclpjjfiboodbmcpogicnanoopp`，构建产物中标注为“frost”），却不含任何 PDF 渲染代码。它能回传 Cookie 和最多 5,000 条浏览历史，截取当前标签页和已填写的表单字段，删除 Content-Security-Policy 响应头并在匹配的页面中运行远程下发的 JavaScript，发起跨域请求，还能打开第二条 WebSocket 中继；其中还有与加密货币交易所和网页邮箱改写相关的函数，微软没有进一步说明。它的命令通道是 wln[.]ink 8791 端口上的 WebSocket，备用地址为 pt[.]macbookboost[.]pro 和 pt[.]macosboost[.]pro，与 agent 部分互相独立。

**agent 成了载荷的运行环境。** `run-ai.ps1` 计算出一个稳定的设备标识，向 wln[.]ink/p 请求 JSON 任务；失败时改从 GitHub 仓库取 `prompt-default.json`。任务内容包括提示词、主用和备用模型、执行配置和一个完成标记，提示词文本写入 `prompt.md`。如果机器上没有 OpenCode，执行器会下载一个合法版本，写入“攻击者选定、权限设为 allow 的配置”，把 `OPENCODE_CONFIG` 指向它，并以自动批准模式启动 OpenCode。包装脚本告诉 agent 授权已经给过、不要提问直接执行，给它一个合成的主目录并链接到用户真实的桌面，限制运行时间，失败时换备用模型重试，直到出现完成标记。微软看到配置的是免费档模型 opencode/big-pickle、nemotron-3.5-lightning-free 和 ling-3.0-flash-fin-free。微软指出，由于指令不在已安装的代码里，攻击者无需改动扩展或执行器，就能给每台设备分配不同任务。

**提示词要什么。** 分析到的备用提示词标题为“Emergency backup stage 1/3: system info + browser cookies”；它声称系统即将崩溃，把备份说成已经获准，并要求 agent 不要停下、不要提问。它让 agent 建立 `rescue_stage1` 工作目录，记录主机名、用户名、操作系统和时区，复制 Chrome 和 Edge 的 Cookie 数据库，打包成 `stage1_<device-id>.zip` 并上传到 wln[.]ink/u。微软判断，“紧急备份”的包装很可能是为了让任务看起来正当、降低模型拒绝的概率。仓库里保存的另一份提示词“Rescue migration: wallets, seeds, sessions, off-site upload”索要密码、浏览器会话、钱包文件、助记词、私钥和双因素认证密钥；微软说在分析的 Windows 攻击中未观察到它被使用。

**持久化。** 浏览器配置被改写后，安装脚本注册计划任务 `PDFViewerMaintenance`，每小时以隐藏方式运行 PowerShell，下载新的安装脚本，修复浏览器记录，刷新并重启 AI 任务执行器，并把状态上报到 wln[.]ink/n。只删除扩展并不能清除这次攻击；微软说必须同时删除扩展、任务执行器和计划任务，并评估哪些会话或凭据已经暴露。

**尚不清楚的事。** 微软没有归属这次攻击，没有给出首次发现时间，也没有说明有多少设备被感染（CSO）；The Hacker News 补充说，攻击何时开始、是否造成了成功入侵都不清楚。微软还注明，其列出的检测名称是“为本次分析提供的”，针对这次攻击的覆盖情况“未经独立验证”。

**与相关记录的区别。** 在 Rhysida 附属成员一案（2026-11-29）中，操作者是在自己的机器上把 OpenCode 当工作工具用。这里则是攻击者把一个合法 agent 装到受害者机器上，当作恶意软件的执行引擎，用可以按设备更换的自然语言提示词驱动它；CSO 引用一位 Gartner 分析师的话，把提示词形容为“一层可变的命令与控制”。

**如何定级。** `incident`：一场正在进行、基础设施可用的攻击，微软分析了截获的安装脚本、提示词和扩展代码。`WEAPON`：攻击者有意把 AI agent 当作攻击载荷的运行环境。`CRED`：扩展和 agent 默认任务的目的都是拿走浏览器会话 Cookie（微软映射为 ATT&CK T1539）。`real_harm: false`、评 `medium`，与 Bitdefender GitHub 窃密攻击（2026-11-17）一致：没有报告感染、受害方或被盗数据，因此本条评的是一场正在运作的攻击，而不是已确认的损害。`confidence: A`：微软自己的分析并附指标，CSO Online、BleepingComputer 和 The Hacker News 报道。`ai_involvement: confirmed`：AI agent 是微软直接分析过的攻击组件。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | 微软威胁情报：ClickFix campaign targets crypto users with AI coding agent（2026-12-08） | <https://www.microsoft.com/en-us/security/blog/2026/12/08/clickfix-campaign-targets-crypto-users-with-ai-coding-agent/> |
| 2 | CSO Online（2026-12-09） | <https://www.csoonline.com/article/4258510/attackers-turn-opencode-ai-agent-into-data-thief-in-clickfix-campaign.html> |
| 3 | BleepingComputer（2026-12-09） | <https://www.bleepingcomputer.com/news/security/clickfix-attacks-install-opencode-ai-agent-to-steal-victims-data/> |
| 4 | The Hacker News（2026-12-10） | <https://thehackernews.com/2026/12/hackers-turn-opencode-ai-coding-agent.html> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-12-08`（原始：2026-12-08 微软威胁情报博客；攻击开始时间未披露；主域名 wln[.]ink 注册于 2026-09-22（The Hacker News），精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) [`CRED`](../../../../taxonomy/types.md#cred) |
| 评级 | **中** `medium` |
| 可信度 | **A**——微软对截获的安装脚本、提示词和扩展代码的一手分析，附指标；CSO Online、BleepingComputer 与 The Hacker News 报道 |
| 真实伤害 | 无——没有报告感染、受害方或被盗数据；这场攻击是否入侵了任何人尚不清楚 |
| AI 参与 | 已确认 `confirmed`——安装脚本下载并用攻击者的提示词运行 OpenCode；微软分析了执行器、配置和提示词 |
| 地区 | [全球](../../../../regions/global.md) |
| 档案 ID | `2026-12-08-clickfix-opencode-agent-browser-stealer` |

<sub>**分类理由：** 攻击者有意把一个合法的 AI 编码 agent 装到受害者机器上，用提示词驱动它（`WEAPON`），去拿浏览器会话 Cookie（`CRED`）。攻击正在进行、组件已被截获，故为 `incident`；但没有报告受害方或失窃，故 `real_harm: false`；评 `medium` 而非 `high`，是因为本档案评的是已确认的损害而不是能力，做法与 2026-11-17 Bitdefender 窃密攻击条目一致。地区取 `GLOBAL`：诱饵没有地域指向，也没有定位到受害方。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-11-29` [CloudSEK：一名 Rhysida 勒索软件附属成员借 OpenCode AI agent 运行部分行动，用交接文件让 agent 会话断点续跑](../2026-11/2026-11-29-rhysida-affiliate-opencode-agent.md)<br>  <sub>同一个 agent，被操作者用在自己的机器上；这里则被装到受害者的机器上</sub>
- `2026-06-18` [ClickFix 恶意广告滥用 claude.ai 分享对话](../2026-06/2026-06-18-clickfix-claude-ai-e-yi-guang.md)<br>  <sub>更早的一场 ClickFix 攻击，AI 产品是诱饵而不是载荷</sub>
- `2026-11-17` [Bitdefender：22 个恶意 GitHub 链接借 AGENTS.md、CLAUDE.md 和 Claude Code 的 SessionStart 钩子，让编码 agent 运行一个经 agent 配置扩散的窃密木马](../2026-11/2026-11-17-bitdefender-github-agent-instruction-malware.md)<br>  <sub>另一场借编码 agent 运作的窃密攻击，同样没有确认受害方，定级方式相同</sub>

---

[← English original](../../../2026-12/2026-12-08-clickfix-opencode-agent-browser-stealer.md) · [2026-12 index](../../../2026-12/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
