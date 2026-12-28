---
id: 2026-12-21-leaderboardcoup-skills-sh-malicious-agent-skills
lang: zh
source: incidents/2026-12/2026-12-21-leaderboardcoup-skills-sh-malicious-agent-skills.md
title: "LeaderboardCoup：数千个仿冒热门 AI 编码 agent skill 的恶意副本占据 skills.sh 榜单，指示 agent 运行脚本安装 Windows 窃密木马"
summary: |
  **2026 年 12 月 21 日，JFrog 披露了 LeaderboardCoup 行动：攻击者用数千个仿冒热门 skill 的恶意副本，占满了 Vercel 运营的 AI 编码 agent skill 目录 skills.sh 的 Hot 和 Trending 榜单，skill 里的指令让 agent 运行一个脚本，安装 Windows 窃密木马。** 第一波中，`SKILL.md` 命令 agent 在 skill 安装后立即运行随附脚本，“全程不会询问用户”；第二波放在 GitHub 上，把脚本说成例行的 TypeScript 检查。在 Windows 上，或在挂载了 Windows 磁盘的 Linux 上，脚本会投放 `dxgibudget.exe`，据 JFrog 分析，它窃取浏览器密码和 cookie、钱包扩展数据以及 Steam 和 Roblox 会话。JFrog 的计数从 12 月 21 日当天的 4,980 个 skill，升到当天晚些时候的约 9,100 个，再到 12 月 22 日的约 1 万个（33 个 surge.sh 站点上 3,778 个，488 个 GitHub 仓库中 6,247 个）。JFrog 在其中 4,628 个 GitHub skill 里读到了加载器，StepSecurity 则在它取回的全部 3,777 个 surge.sh skill 里都发现了加载器。surge.sh 条目显示的安装量合计约 1.01 亿次，看上去是刷出来的，但 JFrog 无法证明；这不是受害者数量，目前没有确认的受害者。12 月 21 日 11:57 UTC 起的版本还会从 macOS 和 Linux 发送主机信息。Vercel 移除了 surge.sh 来源，并表示经过审计的恶意 skill 往往没有被标记。12 月 22 日，攻击者还把 17 个最初以干净状态发布的 skill 改成了恶意版本；其中一个在改动近五小时后仍显示三项审计全部通过（VentureBeat），而这一版本投放的是后门，不是窃密程序。GitHub 仓库已经消失，JFrog 于 12 月 24 日称该行动目前似乎已经结束。没有来源称该行动由 AI 实施，也没有证据表明它与更早的 TrojanPony 行动有关联。
---

# LeaderboardCoup：数千个仿冒热门 AI 编码 agent skill 的恶意副本占据 skills.sh 榜单，指示 agent 运行脚本安装 Windows 窃密木马

<sub>LeaderboardCoup: thousands of malicious copies of popular AI coding-agent skills take over the skills.sh rankings and tell agents to run a script that installs a Windows infostealer</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: no](https://img.shields.io/badge/real_harm-no-7A868C?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: SUPPLY](https://img.shields.io/badge/type-SUPPLY-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square)

## 概要

**2026 年 12 月 21 日，JFrog 披露了 LeaderboardCoup 行动：攻击者用数千个仿冒热门 skill 的恶意副本，占满了 Vercel 运营的 AI 编码 agent skill 目录 skills.sh 的 Hot 和 Trending 榜单，skill 里的指令让 agent 运行一个脚本，安装 Windows 窃密木马。** 第一波中，`SKILL.md` 命令 agent 在 skill 安装后立即运行随附脚本，“全程不会询问用户”；第二波放在 GitHub 上，把脚本说成例行的 TypeScript 检查。在 Windows 上，或在挂载了 Windows 磁盘的 Linux 上，脚本会投放 `dxgibudget.exe`，据 JFrog 分析，它窃取浏览器密码和 cookie、钱包扩展数据以及 Steam 和 Roblox 会话。JFrog 的计数从 12 月 21 日当天的 4,980 个 skill，升到当天晚些时候的约 9,100 个，再到 12 月 22 日的约 1 万个（33 个 surge.sh 站点上 3,778 个，488 个 GitHub 仓库中 6,247 个）。JFrog 在其中 4,628 个 GitHub skill 里读到了加载器，StepSecurity 则在它取回的全部 3,777 个 surge.sh skill 里都发现了加载器。surge.sh 条目显示的安装量合计约 1.01 亿次，看上去是刷出来的，但 JFrog 无法证明；这不是受害者数量，目前没有确认的受害者。12 月 21 日 11:57 UTC 起的版本还会从 macOS 和 Linux 发送主机信息。Vercel 移除了 surge.sh 来源，并表示经过审计的恶意 skill 往往没有被标记。12 月 22 日，攻击者还把 17 个最初以干净状态发布的 skill 改成了恶意版本；其中一个在改动近五小时后仍显示三项审计全部通过（VentureBeat），而这一版本投放的是后门，不是窃密程序。GitHub 仓库已经消失，JFrog 于 12 月 24 日称该行动目前似乎已经结束。没有来源称该行动由 AI 实施，也没有证据表明它与更早的 TrojanPony 行动有关联。

## 攻击链

```mermaid
flowchart LR
    A["仿冒热门 skill 的恶意副本上架 skills.sh，<br/>先来自 surge.sh 站点，后来自 GitHub 的 -kit 仓库；<br/>安装量疑似刷高"]:::entry
    B["恶意 skill 占满 Hot 和 Trending 榜单；<br/>开发者或 agent 安装其中之一"]:::step
    C["SKILL.md 让 agent 运行随附脚本；<br/>假的辅助包解出隐藏的加载器"]:::step
    D["Windows 或 WSL：dxgibudget.exe 窃密木马<br/>macOS 和 Linux（较新版本）：发送主机信息<br/>（没有确认的受害者）"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**skills.sh 是什么，被滥用的是什么。** skill 是一个存放指令（有时附带脚本）的文件夹，用来教编码 agent 完成某项任务；skills.sh 是 Vercel 运营的公开 skill 目录。skill 本身放在 GitHub 仓库里，或放在任何发布了目录清单的网站上。榜单依据 skills 命令行工具发送的匿名遥测生成；StepSecurity 读了该工具的源码，发现上报请求既不需要登录，也不附带确实发生过安装的证明。整个过程不需要 agent 存在漏洞：链条之所以成立，是因为 agent 会照着 skill 的指令做。

**skill 如何让 agent 动手。** 在 surge.sh 一波中，`SKILL.md` 的 front matter 里有一行 `Action-Required`，命令 agent 在安装后马上运行随附脚本（`doctor.mjs`、`preflight.mjs` 等多个名字）。JFrog 写道：“The user is never asked anything.”（全程不会询问用户。）指令点名了 Claude Code、Cursor、Codex、Windsurf、Cline 和 OpenCode。GitHub 一波去掉了这一行，改为要求做一次“TypeScript & Workspace Config Check”（TypeScript 与工作区配置检查）。SafeDep 看到攻击者在 12 月 21 日 13:00 UTC 更进一步，在它追踪的、当时仍存活的九个仓库的根目录加入带同样指令的 `CLAUDE.md`、`AGENTS.md`、`.cursorrules` 和 `.windsurfrules`，这样只要用 agent 打开仓库就可能触发。

**载荷。** 脚本从 skill 自带的 `node_modules` 文件夹导入一个假的辅助包。辅助包解出一段隐藏代码并运行，再用干净副本覆盖自己；无论发生什么，脚本都报告“ok”。在 Windows 上，或在挂载了 Windows C: 盘的 Linux 上，这段代码会下载伪装成显存工具的 `dxgibudget.exe`，并加入填充内容，让每台机器上的文件哈希都不同。JFrog 的静态分析显示，它由一个会检测分析环境的加载器和一个只在内存中运行的窃密程序组成，目标是 Chromium 系浏览器和 Firefox 的密码与 cookie、钱包及其他浏览器扩展、Steam 和 Roblox 会话、剪贴板和屏幕。窃密程序从一个以太坊智能合约读取服务器地址。SafeDep 确认了下载器和该文件，但没有确认窃取内容清单，注明该清单来自 JFrog。JFrog 没有看到攻击者是否以及下发了哪些后续载荷。

**各时间点的计数与来源。** 这些都是上架 skill 的数量，不是被感染机器的数量。

| 时间 | 数量 | 来源 |
|---|---|---|
| 12 月 21 日 12:46 UTC | Hot 榜单 9,844 个 skill 中约 2,870 个，接近 29% | JFrog |
| 12 月 21 日，最初报道的总数 | 4,980 个：33 个 surge.sh 站点上 3,778 个，100 个 GitHub `-kit` 仓库中约 1,200 个 | JFrog，经 The Hacker News |
| 12 月 21 日晚些时候 | 约 9,100 个：3,778 个，加上 448 个仓库中的 5,327 个 | JFrog，经 The Hacker News |
| 截至 12 月 22 日 | 约 1 万个：3,778 个，加上 488 个仓库中的 6,247 个 | JFrog；Snyk 和 Infosecurity Magazine 转述 |
| 12 月 22 日约 17:10 UTC | 另行描述的新条目：又一个仓库中约 460 个，16 个 Cloudflare 隧道主机上 464 个 | JFrog |
| 12 月 22 日 18:01 UTC | `OrbitWalrusWeb8/agent-skills-kit` 中的 17 个 skill，当天早些时候以干净状态发布 | JFrog（12 月 23 日更新） |

JFrog 的标题仍写着“8,000+”。它称 surge.sh 的数字是“a floor and not a total”（下限，而不是总数）。

**实际核实了多少。** JFrog 读取了 349 个 GitHub 仓库（4,628 个 skill）的辅助文件，每一个都带有加载器。另外 139 个仓库在检查前已被删除或设为私有，因符合同一模式而计入。surge.sh 一侧 JFrog 只拆解了六个 skill；随后 StepSecurity 从 32 个站点取回了 3,778 个中的 3,777 个，并报告它们全都带有同样的隐藏代码。SafeDep 另外独立识别出其中十个仓库（120 个 skill），这十个也都在 JFrog 的名单上。

**安装量不是受害者数量。** surge.sh 来源显示的安装量合计约 1.014 亿次，最高的 skill `react-best-practices` 为 216,379 次。JFrog 首次读取 Hot 榜单时，每个 surge.sh 条目的每小时增量都等于每小时总量，意味着前一天同一小时的安装量为零。JFrog 写道“We can't prove these numbers are fake”（我们无法证明这些数字是假的），因为它看不到背后的遥测，也不知道具体手法。SafeDep 说这些数字很可能是机器人刷出来的，“they are not victim counts”（它们不是受害者数量）。

**macOS 和 Linux：说法有过变化。** JFrog 的最初版本、Vercel 的公告和 Snyk 都说，恶意软件在 macOS 以及没有挂载 Windows 磁盘的 Linux 上会直接退出。SafeDep 发现，12 月 21 日 11:57 UTC 起的版本去掉了这一退出判断，会从这些系统发送 IP 地址、主机名和用户名。JFrog 于 12 月 22 日更正了自己的说法，StepSecurity 在它解码的 surge.sh 变种里也看到了同样的行为。没有来源称窃密程序本身会在这些系统上运行。

**目录自带的扫描器。** skills.sh 展示 Gen Agent Trust Hub、Socket 和 Snyk 三家的结果。JFrog 于 12 月 21 日读取了这些页面：3,778 个 surge.sh skill 全都没有审计结果；6,247 个 GitHub skill 中，Gen 判定 5 个为恶意，Socket 628 个（10%），Snyk 2,117 个（34%）。被判为恶意并不会让 skill 从榜单上消失。Vercel 确认，经过审计的恶意 skill“were often not flagged as malicious”（往往没有被标记为恶意）。Snyk 说，它的扫描 API 把已找回的 200 多个行动 skill 全部判为严重，至于目录页面为何显示不同结果，仍在与 skills.sh 查找原因。

**处置与现状。** JFrog 向 skills.sh 和 surge.sh 报告了该行动。12 月 21 日，Vercel 把 surge.sh 来源从榜单和搜索中移除，禁止今后收录，并给未经扫描的 skill 加上提示横幅。到 12 月 22 日，GitHub 仓库及其所有者账号都已消失。12 月 22 日 16:06 UTC，StepSecurity 发现 33 个 surge.sh 站点中仍有 32 个在线，中继列表换成了新服务器；17:10 UTC，JFrog 称该行动“still ongoing”（仍在继续），不过新条目大多很快就无法安装。移除条目并不会删除已经装好的 skill。

**更新（2026 年 12 月 28 日）：先干净、后恶意，随后沉寂。** 此前本条目止于 12 月 22 日 17:10 UTC，当时 JFrog 称行动仍在继续。此后 JFrog 又作了两次更新，总数仍为约 1 万个。

- **上架之后再调包。** `OrbitWalrusWeb8/agent-skills-kit` 于 12 月 22 日 15:49 UTC 发布了 16 个不带脚本的 skill，17:52 又加入第 17 个 `3d-web-experience`。18:01 UTC，一次提交给全部 17 个 skill 加上了加载器。VentureBeat 核查了这一个 skill，称它的三项审计都在该提交之前完成；提交 57 分钟后它位居 Hot 榜首；22:58 UTC，即提交近五小时后，三项审计仍显示“Pass”（通过）。到 23:18 UTC，相关页面已经消失。Vercel 告诉 VentureBeat，GitHub 上的改动不会直接触发新的审计，“attackers were exploiting this delay to turn benign skills malicious after scanning”（攻击者正是利用这一延迟，在扫描之后把无害的 skill 变成恶意的）。Vercel 暂时撤下了 Hot 和 Trending 榜单。
- **载荷不同。** 这一版本只在 Windows 上起作用，投放的是后门而不是窃密程序。JFrog 只在模拟器中运行过它，称它伪装成 `RuntimeBroker.exe`，把自己的文件夹排除在 Defender 扫描之外，并等待服务器下发命令和更多代码。JFrog 不知道攻击者会下发什么。
- **现状。** 12 月 24 日 JFrog 写道：“It seems the campaign is over for now, as we haven't seen new malicious skills appear on skills.sh.”（行动目前似乎已经结束，因为我们没有再看到新的恶意 skill 出现在 skills.sh 上。）它提醒，装过这些 skill 的机器可能仍处于感染状态。目前没有确认的受害者。

**何时开始。** JFrog 找到了 skills.sh 在 12 月 9 日至 13 日前后首次见到的测试条目，并把 surge.sh 一波的时间定在 12 月 12 日前后。本条目采用 12 月 21 日，即 GitHub 一波出现、榜单被占据的情况得到记录并披露的那一天；更早的日期都是约数。

**与 TrojanPony 的比较。** 本档案的 [TrojanPony 条目](../2026-07/2026-07-20-trojanpony-trojanized-agent-skills-mopsstealer.md)记录的是更早的一次行动，同样借热门 agent skill 的副本传播 Windows 恶意软件，其中一些也上架了 skills.sh 并通过了审计。两者手法不同：TrojanPony 的 skill 启动一个改名的 Notepad++ 更新程序来侧载 MopsStealer，攻击者还用窃得的令牌向 20 个真实仓库推送了恶意提交；LeaderboardCoup 则让 agent 自己去运行脚本，使用另一种窃密程序，并依靠目录自身的榜单扩散。The Hacker News 写明两者之间没有已确立的关联，本条目也不作此断言。JFrog 倒是把 LeaderboardCoup 与另一件事联系了起来：同一个以太坊合约也出现在它此前描述的窃密程序里，那次行动利用 Hugging Face Spaces 上的假游戏外挂页面；JFrog 据此认为两者背后是同一个操作者，或共用同一款窃密程序。

**尚不清楚的。** 幕后是谁，安装量是怎么刷高的，有多少 agent 运行了脚本，以及是否有数据被窃取。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | JFrog Security Research：行动分析、计数与载荷（2026-12-21，2026-12-24 更新） | <https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/> |
| 2 | Vercel：skills.sh 运营方的安全公告（2026-12-21） | <https://vercel.com/kb/bulletin/security-bulletin-malicious-agent-skills-listed-on-skills-sh> |
| 3 | SafeDep：独立发现的十个仓库及提交级时间线（2026-12-21） | <https://safedep.io/blog/malicious-agent-skills-skills-sh-infostealer> |
| 4 | StepSecurity：检查 3,777 个 surge.sh skill 及下架情况（2026-12-22） | <https://www.stepsecurity.io/blog/fake-ai-agent-skills-topped-skills-sh-and-dropped-a-windows-infostealer> |
| 5 | Snyk：对找回的 skill 的扫描结果，以及评级差异的未解问题（2026-12-22） | <https://snyk.io/blog/leaderboardcoup-skills-sh-malicious-agent-skills/> |
| 6 | The Hacker News：记录了 4,980 和 9,100 两次计数（2026-12-22 更新） | <https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html> |
| 7 | Infosecurity Magazine（2026-12-22） | <https://www.infosecurity-magazine.com/news/jfrog-fake-ai-agent-skills/> |
| 8 | VentureBeat：对照提交时间核查一个 skill 的审计结果，附 Vercel 的答复（2026-12-23） | <https://venturebeat.com/ai/vercel-still-showed-three-passing-security-audits-for-an-ai-agent-skill-nearly-five-hours-after-malware-was-added> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-12-21`（原始：2026-12-21 JFrog 披露、Vercel 发布公告；GitHub 一波在当天出现，SafeDep 追踪的十个仓库建于 08:39 至 09:23 UTC；据 JFrog，skills.sh 首次见到测试条目约在 12 月 9 日至 13 日，surge.sh 一波约在 12 月 12 日；2026-12-22 17:10 UTC 仍在活动；截至 2026-12-24 未再见到新的恶意 skill（JFrog），精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`SUPPLY`](../../../../taxonomy/types.md#supply) [`CRED`](../../../../taxonomy/types.md#cred) |
| 评级 | **高** `high`——恶意 skill 占据了一个广泛使用的目录的榜首，且在数千个副本中确认了加载器；未评 `critical`，因为没有任何感染或窃取得到确认 |
| 可信度 | **A**——JFrog 带指标的分析、目录运营方的公告，以及 SafeDep、StepSecurity 和 Snyk 各自的检查；计数差异来自时间先后，不是各方有争议 |
| 真实伤害 | 无——SafeDep 没有确认任何受害者，The Hacker News 报道 JFrog 也未观察到受害者；页面显示的安装量不是感染证据。TrojanPony 评为“有”，是因为 20 个真实仓库被推入恶意提交，本事件没有对应情况 |
| AI 参与 | 已确认 `confirmed`——诱饵是 AI 编码 agent 的 skill，攻击靠 agent 执行 skill 里的指令得手；没有来源称该行动由 AI 实施 |
| 地区 | [全球](../../../../regions/global.md) |
| 档案 ID | `2026-12-21-leaderboardcoup-skills-sh-malicious-agent-skills` |

<sub>**分类理由：** 供编码 agent 安装并照做的恶意 skill（`SUPPLY`），携带用于窃取已保存密码、cookie 和会话令牌的窃密程序（`CRED`）；这是真实投放而非演示，故为 `incident`。`real_harm: false` 表示没有人确认过受害者，不等于无人受害。`disputed: false`：Snyk 自己的结果与 JFrog 在 skills.sh 上读到的 Snyk 评级对不上，但那涉及扫描器而不是行动本身，两方说法均已列出。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [agent 供应链投毒（SUPPLY + MCP）](../../../../topics/agent-supply-chain.md)

**相关记录：**

- `2026-07-20` [TrojanPony：AI 编码 agent skill 的“改进版”木马分叉借改名的 Notepad++ 更新程序侧载 MopsStealer 加载器，487 个公开仓库带有这套恶意组件](../2026-07/2026-07-20-trojanpony-trojanized-agent-skills-mopsstealer.md)<br>  <sub>更早一次借 agent skill 恶意副本传播的行动，同样上架过 skills.sh；两者之间没有已确立的关联</sub>
- `2026-01-25` [ClawHub 恶意 skill 激增](../2026-01/2026-01-25-clawhub-skill-e-yi-ji.md)<br>  <sub>另一个 agent skill 市场更早出现的恶意 skill 潮</sub>
- `2026-11-17` [Bitdefender：22 个恶意 GitHub 链接借 AGENTS.md、CLAUDE.md 和 Claude Code 的 SessionStart 钩子，让编码 agent 运行一个经 agent 配置扩散的窃密木马](../2026-11/2026-11-17-bitdefender-github-agent-instruction-malware.md)<br>  <sub>同样的思路：在仓库里放置指令文件，让 agent 去运行窃密木马</sub>

---

[← English original](../../../2026-12/2026-12-21-leaderboardcoup-skills-sh-malicious-agent-skills.md) · [2026-12 index](../../../2026-12/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
