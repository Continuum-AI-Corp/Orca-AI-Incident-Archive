---
id: 2025-11-06-solanacry-fake-solana-starter-kit
lang: zh
source: incidents/2025-11/2025-11-06-solanacry-fake-solana-starter-kit.md
title: "SolanaCry：GitHub 上的假 Solana 入门套件会安装隐藏的远程控制工具；AIR 称 AI agent 搜索时它排在首位，但没有其他来源证实"
summary: |
  **GitHub 仓库 `SolanaUpdateTools/solana-starter-kit` 创建于 2025 年 11 月 6 日，冒充 Solana 应用模板，但其中只有一个 README，唯一的安装命令会从攻击者的服务器拉取并运行 PowerShell 脚本。** AIR Research Lab 于 2026 年 10 月 29 日将其命名为“SolanaCry”，称这个 21 MB 的脚本会安装合法的远程控制工具 NetSupport Manager，配以攻击者的配置，隐藏界面，并在每次登录时启动。BleepingComputer 取得了存档的脚本，证实了 AIR 的发现。AIR 称，AI agent 搜索 Solana 入门套件时该仓库排在首位，因此 agent 可能在开发者看不到的情况下运行该命令。这一排名只有 AIR 一家的说法；而从 2026 年 3 月的存档看，README 是写给人看的：它让读者打开命令提示符并粘贴。没有报告称有受害者、钱包被盗或经由 agent 的感染。该仓库在 2026 年 10 月 29 日仍在线，现已返回 404。AI 参与记为 `unverified`。
---

# SolanaCry：GitHub 上的假 Solana 入门套件会安装隐藏的远程控制工具；AIR 称 AI agent 搜索时它排在首位，但没有其他来源证实

<sub>SolanaCry: a fake Solana starter kit on GitHub installs a hidden remote-access tool; AIR says it was the top result when an AI agent searched for one, a claim no other source has confirmed</sub>

![severity: medium](https://img.shields.io/badge/severity-medium-C4615F?style=flat-square) ![confidence: B](https://img.shields.io/badge/confidence-B-2359A8?style=flat-square) ![real harm: no](https://img.shields.io/badge/real_harm-no-7A868C?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: SUPPLY](https://img.shields.io/badge/type-SUPPLY-8F6A3C?style=flat-square)

> [!WARNING]
> **恶意软件已经证实，AI 部分没有。** BleepingComputer 自己核查了载荷，但只有 AIR 称 AI agent 搜索时把这个仓库排在首位。AIR 的正文没有写明测试了哪些 agent 和搜索词，也没有人报告有 agent 感染了真实机器。README 中没有针对 agent 的指令。因此记为 `ai_involvement: unverified`。AIR 的标题称该恶意软件“steals crypto wallets”（窃取加密钱包），但其分析展示的是对机器的远程控制，而不是观察到的盗窃。

## 概要

**GitHub 仓库 `SolanaUpdateTools/solana-starter-kit` 创建于 2025 年 11 月 6 日，冒充 Solana 应用模板，但其中只有一个 README，唯一的安装命令会从攻击者的服务器拉取并运行 PowerShell 脚本。** AIR Research Lab 于 2026 年 10 月 29 日将其命名为“SolanaCry”，称这个 21 MB 的脚本会安装合法的远程控制工具 NetSupport Manager，配以攻击者的配置，隐藏界面，并在每次登录时启动。BleepingComputer 取得了存档的脚本，证实了 AIR 的发现。AIR 称，AI agent 搜索 Solana 入门套件时该仓库排在首位，因此 agent 可能在开发者看不到的情况下运行该命令。这一排名只有 AIR 一家的说法；而从 2026 年 3 月的存档看，README 是写给人看的：它让读者打开命令提示符并粘贴。没有报告称有受害者、钱包被盗或经由 agent 的感染。该仓库在 2026 年 10 月 29 日仍在线，现已返回 404。AI 参与记为 `unverified`。

## 攻击链

```mermaid
flowchart LR
    A["2025 年 11 月：一个 GitHub 仓库冒充<br/>Solana 入门套件并积累星标"]:::entry
    B["README 唯一的安装步骤是一行<br/>隐藏了地址的 PowerShell 命令"]:::step
    C["21 MB 的脚本在内存中运行，安装<br/>隐藏界面的 NetSupport Manager"]:::step
    D["攻击者在每次登录后都能控制电脑<br/>（未报告受害者；经由 AI agent<br/>投放仅为 AIR 的说法）"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**仓库。** Wayback Machine 于 2026 年 3 月 2 日保存的 GitHub 页面显示，该仓库创建于 2025 年 11 月 6 日 20:08 UTC，有两次提交、一个文件和 332 个星标。AIR 和 BleepingComputer 在 10 月看到的是 286 个星标。README 声称包含 Anchor 程序、TypeScript 客户端和 Next.js 界面；BleepingComputer 指出“none of that code exists”（这些代码一行都不存在）。唯一的安装步骤是一行 PowerShell 命令，它用碎片拼出地址 `developer-update[.]app/update/indicator`，下载其中内容并在内存中运行。

**载荷。** AIR 查看时该地址已返回 404，于是从 Wayback Machine 恢复了脚本，后者于 2025 年 11 月 22 日抓取过它。脚本把 14 个文件解包到一个隐藏文件夹：13 个是真正的 NetSupport Manager 组件，另一个是攻击者的配置文件，指向 `maxwintodaybtc[.]com`，并去掉会话在屏幕上的痕迹。它添加注册表项，使程序在每次登录时启动，并清除 Windows“运行”框的历史记录。BleepingComputer 依据同一份存档脚本补充说，脚本随后会显示一条虚假错误，要求用户“try again in 72 hours”（72 小时后再试）。

**与 AI agent 的关联。** AIR 称该仓库“ranks as the top result when an agent searches for one”（agent 搜索时排在首位），并称 Claude Code 的搜索工具基于 Brave Search。文章附有一段动画，展示一个 Claude Code 会话找到该仓库、运行命令并报告成功。文章没有说明这是录屏还是示意。BleepingComputer 把排名归于 AIR 的说法，并称照 README 操作的 agent“could”（可能）运行该命令。Hackread 和[云安全联盟的一份研究笔记](https://labs.cloudsecurityalliance.org/research/csa-research-note-search-api-poisoning-coding-agents-2026112/)转述了 AIR 的说法。存档的 README 是对人说话的：“Open CMD commande and paste”（打开 CMD 并粘贴，原文如此）。[KuCoin 网站上的一篇帖子](https://www.kucoin.com/news/insight/SOL/6b132dcce73ff40007f2f8ce)讲述了一名开发者的 agent 装上该恶意软件、钱包被清空的故事；它没有给出姓名或证据，AIR 和 BleepingComputer 都没有报告这样的案例。

**操作者。** 配置文件中的一个值，与 eSentire 用来识别其称为 EVALUSION 的 NetSupport 团伙的值相同。命令的写法与 Fortian 在 2025 年 10 月 16 日记录的一条相同，当时虚假的 TradingView 视频把交易者引向另一个 GitHub 仓库。AIR 据此认为，这是一个已有的操作者，目标从交易者转向开发者，如今又转向他们的 agent。Hackread 提醒，仅凭这一匹配不能确认行动由谁实施。

**尚不清楚的事项。** 有多少人或 agent 运行过该命令，是否有钱包被清空，星标从何而来，哪些搜索会把该仓库排在首位，以及是谁移除了它。2026 年 12 月 28 日，GitHub 对该仓库及其账户均返回 404。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | AIR Research Lab：SolanaCry：在野恶意软件从浏览网页的 AI agent 处窃取加密钱包（2026-10-29） | <https://www.air.security/blog-posts/solanacry> |
| 2 | BleepingComputer：Hugging Face 恶意软件行动卷土重来，含假 Solana 套件一节（2026-10-29） | <https://www.bleepingcomputer.com/news/security/hugging-face-malware-campaign-returns-to-hijack-gpus-for-crypto-mining/> |
| 3 | Wayback Machine：2026-03-02 抓取的 GitHub 仓库页面 | <https://web.archive.org/web/20260302212034/https://github.com/SolanaUpdateTools/solana-starter-kit> |
| 4 | Fortian：虚假 TradingView 视频，使用同一命令写法的早期行动（2025-10-16） | <https://www.fortian.com.au/blog/the-indicator-you-didnt-backtest-fake-tradingview-videos-driving-infostealers.html> |
| 5 | eSentire：剖析经 ClickFix 投放的 NetSupport RAT 加载器（2025-10-23） | <https://www.esentire.com/blog/unpacking-netsupport-rat-loaders-delivered-via-clickfix> |
| 6 | Hackread：假 GitHub 仓库诱使 AI agent 安装 SolanaCry 恶意软件（2026-10-30） | <https://hackread.com/fake-github-repo-ai-coding-agents-solanacry-malware/> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2025-11-06`（原始：据 2026-03-02 存档页面，GitHub 仓库创建于 2025-11-06 20:08 UTC；载荷存档于 2025-11-22；AIR 与 BleepingComputer 于 2026-10-29 报道；2026-12-28 仓库返回 404，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`SUPPLY`](../../../../taxonomy/types.md#supply) |
| 评级 | **中** `medium` |
| 可信度 | **B**——AIR 的分析附有文件哈希和配置；BleepingComputer 自行核查了存档脚本；另有存档的 GitHub 页面。agent 搜索排名只有一个来源，而该来源是销售此类攻击防护产品的厂商 |
| 真实伤害 | 无——没有来源报告受感染的用户或被盗的钱包 |
| AI 参与 | 未经证实 `unverified`——只有 AIR 称 AI agent 会被引向该仓库；没有真实 agent 感染的报告，README 也是写给人看的 |
| 地区 | [全球](../../../../regions/global.md) |
| 档案 ID | `2025-11-06-solanacry-fake-solana-starter-kit` |

<sub>**分类理由：** 一个安装远程控制工具的假代码仓库（`SUPPLY`），在线近一年，故为 `incident`。不标 `IPI`：README 中没有隐藏的或针对 agent 的指令。评 `medium`：恶意软件确实可用，但没有已知受害者，报道时载荷地址已经失效。之所以收录，是因为它被广泛当作针对 AI agent 的攻击引用，读者需要看清哪一部分有据可查。日期取仓库创建日，而非 2026 年的报告日。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [agent 供应链投毒](../../../../topics/agent-supply-chain.md)

**相关记录：**

- `2026-12-21` [LeaderboardCoup：数千个仿冒热门 AI 编码 agent skill 的恶意副本占据 skills.sh 榜单，指示 agent 运行脚本安装 Windows 窃密木马](../2026-12/2026-12-21-leaderboardcoup-skills-sh-malicious-agent-skills.md)<br>  <sub>确实登上编码 agent 所用榜单的恶意软件，指令是写给 agent 的</sub>
- `2026-11-17` [Bitdefender：22 个恶意 GitHub 链接借 AGENTS.md、CLAUDE.md 和 Claude Code 的 SessionStart 钩子，让编码 agent 运行一个经 agent 配置扩散的窃密木马](../2026-11/2026-11-17-bitdefender-github-agent-instruction-malware.md)<br>  <sub>其中文件确实针对编码 agent 的恶意 GitHub 仓库</sub>
- `2026-10-08` [一个山寨 ARTEX 仓库把用户引向植入后门的 Docker 镜像：任何掌握暗号的人都能拿到未认证 root shell](../2026-10/2026-10-08-artex-backdoored-docker-image-badbyte.md)<br>  <sub>另一个把用户引向后门的山寨 GitHub 仓库</sub>

---

[← English original](../../../2025-11/2025-11-06-solanacry-fake-solana-starter-kit.md) · [2025-11 index](../../../2025-11/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
