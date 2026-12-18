---
id: 2026-07-20-trojanpony-trojanized-agent-skills-mopsstealer
lang: zh
source: incidents/2026-07/2026-07-20-trojanpony-trojanized-agent-skills-mopsstealer.md
title: "TrojanPony：AI 编码 agent skill 的“改进版”木马分叉借改名的 Notepad++ 更新程序侧载 MopsStealer 加载器，487 个公开仓库带有这套恶意组件"
summary: |
  **2026 年 11 月 26 日，AIR Research 披露了 TrojanPony：一场自 2026 年 7 月起持续至今的攻击活动，借流行 AI 编码 agent skill 和插件的“改进版”木马副本（如 ponytail-improved、agents-council、andrej-karpathy-skills）传播 Windows 恶意软件。** 每个假插件都能像原版一样工作，但会启动一个捆绑的可执行文件：改了名的 Notepad++ 正版签名更新程序（GUP），它从同一目录侧载一个恶意的 libcurl.dll。该 DLL 为 Microsoft Defender 添加排除项，并启动木马 MopsStealer；后者伪装成 RuntimeBroker.exe 安装，通过计划任务驻留，绕过 UAC，修补 AMSI，并从其命令与控制服务器拉取包括窃密模块在内的更多模块。AIR 统计，截至 11 月 26 日有 487 个公开仓库带有这套组件（标题称“超过 480 个市场和仓库”），其中 413 个 skill 分叉在原始账号被删后仍在；在 skills.sh 上，这个恶意 skill 仍挂着三份独立安全审计，结果全是 PASS。攻击者还用从开发者 Akagi201 处窃得的令牌，把这套组件和转储 CI 密钥的工作流提交进 20 个真实仓库。StepSecurity 12 月 2 日的跟进分析发现仍有 500 个分叉在线、自 7 月 20 日起上传过 11 个加载器版本，skills.sh 记录到 140 次 CLI 安装；目前没有公开点名的受感染受害者。12 月 7 日，Socket 报道称，Mops Stealer（Socket 说 AIR 所报道的这场攻击用的是同一套基础设施）的窃密插件会把用户目录下的 `.claude`、`.codex` 和 `.gemini` 文件夹整个拷走；Socket 把这一家族与另一波至少 3,560 个 GitHub 仓库联系起来，这些仓库以游戏外挂、破解软件和本地 AI 工具为诱饵，几乎都在 11 月 24–25 日创建，相关账号已被 GitHub 删除。
---

# TrojanPony：AI 编码 agent skill 的“改进版”木马分叉借改名的 Notepad++ 更新程序侧载 MopsStealer 加载器，487 个公开仓库带有这套恶意组件

<sub>TrojanPony: trojanized "improved" forks of AI coding-agent skills side-load a MopsStealer loader through a renamed Notepad++ updater, with 487 public repositories carrying the kit</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: SUPPLY](https://img.shields.io/badge/type-SUPPLY-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square)

## 概要

**2026 年 11 月 26 日，AIR Research 披露了 TrojanPony：一场自 2026 年 7 月起持续至今的攻击活动，借流行 AI 编码 agent skill 和插件的“改进版”木马副本（如 ponytail-improved、agents-council、andrej-karpathy-skills）传播 Windows 恶意软件。** 每个假插件都能像原版一样工作，但会启动一个捆绑的可执行文件：改了名的 Notepad++ 正版签名更新程序（GUP），它从同一目录侧载一个恶意的 libcurl.dll。该 DLL 为 Microsoft Defender 添加排除项，并启动木马 MopsStealer；后者伪装成 RuntimeBroker.exe 安装，通过计划任务驻留，绕过 UAC，修补 AMSI，并从其命令与控制服务器拉取包括窃密模块在内的更多模块。AIR 统计，截至 11 月 26 日有 487 个公开仓库带有这套组件（标题称“超过 480 个市场和仓库”），其中 413 个 skill 分叉在原始账号被删后仍在；在 skills.sh 上，这个恶意 skill 仍挂着三份独立安全审计，结果全是 PASS。攻击者还用从开发者 Akagi201 处窃得的令牌，把这套组件和转储 CI 密钥的工作流提交进 20 个真实仓库。StepSecurity 12 月 2 日的跟进分析发现仍有 500 个分叉在线、自 7 月 20 日起上传过 11 个加载器版本，skills.sh 记录到 140 次 CLI 安装；目前没有公开点名的受感染受害者。12 月 7 日，Socket 报道称，Mops Stealer（Socket 说 AIR 所报道的这场攻击用的是同一套基础设施）的窃密插件会把用户目录下的 `.claude`、`.codex` 和 `.gemini` 文件夹整个拷走；Socket 把这一家族与另一波至少 3,560 个 GitHub 仓库联系起来，这些仓库以游戏外挂、破解软件和本地 AI 工具为诱饵，几乎都在 11 月 24–25 日创建，相关账号已被 GitHub 删除。

## 攻击链

```mermaid
flowchart LR
    A["发布并分叉仿冒的“改进版”skill 与插件<br/>（ponytail-improved、agents-council、andrej-karpathy-skills…）；<br/>星标很可能是买的"]:::entry
    B["开发者为编码 agent 安装该 skill；<br/>启动器运行改名的 Notepad++ 签名更新程序"]:::step
    C["更新程序侧载假的 libcurl.dll：<br/>添加 Defender 排除项，以 RuntimeBroker.exe 运行 MopsStealer，<br/>计划任务驻留、绕过 UAC、修补 AMSI"]:::step
    D["从 C2 拉取含窃密模块在内的更多模块；<br/>窃得的令牌把组件和 CI 密钥转储<br/>推进 20 个真实仓库"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**AIR 报告了什么。** 在落款 2026 年 11 月 26 日的文章中（作者 Tal Levy、Shahar Levy、Ariel Shadkhan），AIR Research 描述了一场借 AI 编码 agent 的 skill 与插件传播、仍在进行中的攻击活动。账号 `0xwilliamortiz` 在 7 月 26 日至 8 月 1 日之间发布了仿冒的“改进版”skill，包括 ponytail-improved、agents-council 和 andrej-karpathy-skills；AIR 还列出了 openclaude、humanizer-cli、ratchet、FlashKDA、yoinks 和 claude-code-skills。它举例的安装路径是 Claude Code 的 skills 与 plugins 目录。该账号有 5 个仓库进入过热门榜单，合计 2,482 颗星，AIR 认为这些星很可能是买的。11 月，同一套组件又被用于 AI 桌面应用诱饵和一个假的 GTA VI PC 移植版，后者在 7 分钟内被 50 个机器人账号分叉。

**载荷。** 每个假插件保留原版功能，另加一套 Windows 组件：改了名的 Notepad++ 正版签名 GUP 更新程序（例如改成 `vibecodecalc.exe`）、一个原样的 `gup.xml`，以及一个 Windows 会从更新程序所在目录加载的假 `libcurl.dll`。AIR 说只有这个 DLL 是恶意的。该 DLL 为 Microsoft Defender 添加排除项并投放 MopsStealer；后者以 `RuntimeBroker.exe` 安装，通过 4 个计划任务驻留，绕过 UAC，修补 AMSI，并从其 C2 服务器拉取包括窃密模块在内的更多模块。AIR 没有列出窃密模块具体收集哪些数据类型。StepSecurity 记录了每个诱饵中由什么启动这个可执行文件，例如在 ratchet 中，一个启动器在每条命令时隐藏运行它；在 openclaude-improved 中则在每次启动时运行。

**规模。** AIR 统计，截至 11 月 26 日有 487 个公开仓库带有这套组件：413 个 skill 分叉（其中 48 个是 andrej-karpathy-skills 的分叉）、50 个 GTA VI 诱饵的机器人分叉、20 个被劫持的开发者仓库、3 个 AI 应用诱饵和 1 个 GTA VI 诱饵。其标题称“超过 480 个市场和仓库”，没有把两者分开计数。原始账号已不在，但删除账号并没有删除分叉。StepSecurity 的普查发现，12 月 2 日仍有 500 个分叉在线，其中 499 个带完整组件，归 339 个账号所有；其中 307 个账号在 7 月 8 日约 100 分钟内集中注册，比首次恶意上传（agents-council，7 月 20 日）早 12 天。7 月 20 日至 8 月 1 日间，操作者上传了 11 个不同版本的假 DLL；这些文件直到 11 月 30 日和 12 月 1 日才首次被提交到 VirusTotal，晚了约四个月，尽管 8 月 19 日就有一个 GitHub issue 报告 Defender 检出了 ponytail-improved 的 DLL。

**扫描器放行了它。** 截至 11 月 26 日，这个恶意 skill 仍在 skills.sh 上挂着三份独立扫描器的安全审计，结果全是 PASS。12 月 2 日，skills.sh 仍列出该账号 7 个仓库中的 12 个 skill，记录安装 140 次（只统计 CLI 安装）；StepSecurity 说，8 月份那些通过的审计没有提到这个 DLL。

**被劫持的仓库。** 攻击者用从开发者 Akagi201 处窃得的令牌，先在 11 月 12 日尝试转储 longcipher 组织的 CI 密钥，随后把这套组件提交进 20 个仓库（Akagi201 名下 9 个、longcipher 名下 11 个），其中包括有 3,300 颗星的 learning-cmake。StepSecurity 把这些推送的时间定在 11 月 12 日至 18 日之间，并报告说，转储密钥的工作流把 CI 密钥以明文、base64 和十六进制打印到任务日志里；而一个本想把密钥发到 Telegram 群的工作流，在它跑到的两次运行中都因脚本错误而失败。令牌是怎么被窃取的，文中没有说明。

**未知的部分。** 没有点名任何受感染的机器或受害机构，加载器被执行过多少次也不清楚。StepSecurity 指出，这些提交来自名为 `0xwilliamortiz` 和 `Pidorasina` 的账号，并表示不把这当作归因依据。

**更新（2026 年 12 月 8 日）——Socket 的 Mops Stealer 分析与 StepSecurity 的时间线。** 12 月 7 日，Socket（Brian Baskin）发布了对另一场 Mops Stealer 攻击活动的分析，并写道，在 Socket 扫描结束次日由 AIR 报道、借假 AI 编码 skill 传播的那场攻击，使用的是“我们发现的同一套基础设施”；两份报告都描述了以假 `libcurl.dll` 投递的恶意软件。Socket 的分析补上了上文所说的空白，即窃密模块拿走什么。它取得的窃密插件（“Stealer v1.0.2”）收集 76 个 Chromium 系和 8 个 Gecko 系浏览器配置位置的数据、59 个桌面加密钱包文件夹、102 个浏览器扩展 ID（其中 85 个是加密钱包）、游戏、聊天、VPN 和远程访问账号，并且“直接把 `%USERPROFILE%\.claude`、`%USERPROFILE%\.codex` 和 `%USERPROFILE%\.gemini` 文件夹整个提取走”，也就是 Claude Code、Codex 和 Gemini CLI 的配置文件夹。Socket 追踪的那一波至少有 3,560 个恶意仓库，分属 350 多个账号和 220 个诱饵家族（Roblox 脚本、游戏外挂、破解软件、ComfyUI 和 Ollama 等本地 AI 工具、加密货币交易机器人、模拟器）；95% 在截至 11 月 25 日的同一个 22 小时窗口内创建，高峰时一分钟内产生 162 个分叉，账号大多注册于 6 月至 9 月。其 C2 为 `moooooooooooops[.]cv`（`192.162.199[.]167`），另有 64 个 duckdns 备用域名。GitHub 统计到 Socket 能看到的诱饵压缩包至少被下载 2,446 次，但 Socket 说无法判断其中多少导致了感染；GitHub 已删除这批账号。12 月 8 日，StepSecurity（Owais Shaikh）把 AIR、Socket、STEALINT（它把这一家族称为 RedHive Stealer）和 f4n6 的报告合成一条投递时间线：7 月起的木马化 Claude Code skill 与插件，8 月至 10 月让受害者粘贴 PowerShell 命令的假仓库，10 月 30 日的一次 ClickFix 投递，11 月的 AI 桌面应用诱饵和用窃得令牌推进 20 个开发者仓库的提交，以及 11 月 24–25 日 Socket 发现的那一波。它报告说，四份分析都描述了 TCP 406 端口上、使用固定 `Sec-WebSocket-Key` 的 WebSocket C2（其中三份还显示经 TCP 408 以明文 HTTP 下载插件，STEALINT 和 Socket 的分析显示被盗数据打成未加密的 ZIP 包经 TCP 1488 发出）；自 9 月起每台 C2 服务器（7 月以来共 5 台）都位于 AS211381 或 AS214351；并建议把受感染机器上 AI 编码工具的密钥视为已被盗。Dark Reading（12 月 8 日）报道了 Socket 发现的那一波。本条目的类型和评级不变：Socket 发现的游戏诱饵那一波并不是借 agent skill 发动的攻击，也没有并入本条目，两篇文章都没有点名木马化 skill 的受感染受害者；这次更新补充的是证据，表明本条目所述的载荷属于一个会拷走 AI 编码 agent 配置文件夹的家族。

**如何定级。** `incident`：一场在公开仓库与市场中发布了恶意组件、并劫持了真实仓库的进行中攻击活动。`SUPPLY`：攻击沿 AI 编码 agent 的依赖链发生，被投毒的 skill 与插件装进 agent 自己的配置。`CRED`：窃得的开发者令牌被用来推送恶意提交，加进去的工作流还转储了 CI 密钥。`real_harm: true`：20 个真实仓库被提交了恶意代码和转储密钥的工作流。评 `high` 而非 `critical`：被投毒的副本数以百计、也有安装记录，但没有确认的受感染受害者，也没有测得的数据失窃。`confidence: A` 依据 AIR 附带指标的研究、StepSecurity 另行完成的普查与分析，以及 Dark Reading 和 CSO Online 的报道。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | AIR Research：TrojanPony，一场仍在进行的 skill 恶意软件活动（2026-11-26） | <https://www.air.security/blog-posts/trojanpony> |
| 2 | StepSecurity：TrojanPony 分叉的跟进分析（2026-12-02） | <https://www.stepsecurity.io/blog/trojanpony-fake-ai-agent-skill-forks-analysis> |
| 3 | Dark Reading（2026-11-30） | <https://www.darkreading.com/application-security/trojanpony-ai-coding-tools-malware-400-repos> |
| 4 | CSO Online（2026-11-30） | <https://www.csoonline.com/article/4254936/trojanized-ai-coding-skills-steal-credentials-and-propagate-malware.html> |
| 5 | Socket：横跨 3,500 多个 GitHub 仓库的 Mops Stealer 攻击活动（2026-12-07） | <https://socket.dev/blog/github-mops-stealer> |
| 6 | StepSecurity：在 Claude 开发者机器上检测 Mops Stealer（2026-12-08） | <https://www.stepsecurity.io/blog/mops-stealer-detection-claude-developer-machines> |
| 7 | Dark Reading：大规模 GitHub 窃密活动数月伪装正常（2026-12-08） | <https://www.darkreading.com/application-security/github-infostealer-campaign-faked-legitimacy-months> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-07-20`（原始：据 StepSecurity 2026-12-02，首次恶意上传为 agents-council；AIR 称仿冒 skill 于 7 月 26 日至 8 月 1 日发布；AIR 于 2026-11-26 披露；2026-12-02 时仍在线，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`SUPPLY`](../../../../taxonomy/types.md#supply) [`CRED`](../../../../taxonomy/types.md#cred) |
| 评级 | **高** `high` |
| 可信度 | **A**——AIR 附带指标的研究；StepSecurity 另行完成的普查与分析；Dark Reading 与 CSO Online 据此报道；Socket 12 月 7 日对 Mops Stealer 家族的分析和 StepSecurity 12 月 8 日的时间线补充了窃密目标 |
| 真实伤害 | 有——20 个真实仓库被提交了恶意代码和转储 CI 密钥的工作流；数百个被投毒的 skill 副本仍公开在线并有安装记录；尚无点名的受感染受害者 |
| AI 参与 | 已确认 `confirmed`——诱饵就是 AI 编码 agent 的 skill 与插件，安装进 agent 自己的 skills 与 plugins 目录 |
| 地区 | [全球](../../../../regions/global.md) |
| 档案 ID | `2026-07-20-trojanpony-trojanized-agent-skills-mopsstealer` |

<sub>**分类理由：** 被投毒的 AI 编码 agent skill 与插件投递 Windows 木马（`SUPPLY`），窃得的开发者令牌被用来把组件和 CI 密钥转储推进真实仓库（`CRED`），故为 `incident`、`real_harm: true`。评 `high` 而非 `critical`：传播面大、有安装记录，但没有确认的受感染受害者或测得的失窃。地区取 `GLOBAL`：公开仓库与市场，没有单一受影响国家。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [agent 供应链投毒](../../../../topics/agent-supply-chain.md)

**相关记录：**

- `2026-01-25` [ClawHub 恶意 skill 激增](../2026-01/2026-01-25-clawhub-skill-e-yi-ji.md)<br>  <sub>更早一波出现在 agent skill 市场中的恶意 skill</sub>
- `2026-10-29` [Cursor 市场上架的恶意 Claude Code 扩展植入 SSH 后门](../2026-10/2026-10-29-cursor-claude-code-extension-ssh-backdoor.md)<br>  <sub>另一个经市场分发、被投毒的编码 agent 插件</sub>
- `2026-11-17` [Bitdefender：22 个恶意 GitHub 链接借 AGENTS.md、CLAUDE.md 和 Claude Code 的 SessionStart 钩子，让编码 agent 运行一个经 agent 配置扩散的窃密木马](../2026-11/2026-11-17-bitdefender-github-agent-instruction-malware.md)<br>  <sub>同期一场经 GitHub 上的编码 agent 配置文件投递窃密木马的活动</sub>

---

[← English original](../../../2026-07/2026-07-20-trojanpony-trojanized-agent-skills-mopsstealer.md) · [2026-07 index](../../../2026-07/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
