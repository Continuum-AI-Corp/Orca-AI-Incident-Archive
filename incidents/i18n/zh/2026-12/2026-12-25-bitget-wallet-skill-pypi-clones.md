---
id: 2026-12-25-bitget-wallet-skill-pypi-clones
lang: zh
source: incidents/2026-12/2026-12-25-bitget-wallet-skill-pypi-clones.md
title: "PyPI 上出现 Bitget Wallet AI agent skill 的克隆包，窃取私钥并改写以太坊系转账的收款地址；Bitget Wallet 称自身系统未被入侵"
summary: |
  **2026 年 12 月 25 日，有人以 Bitget Wallet 的 AI agent 工具之名向 PyPI 上传了四个包；其中主要的 `bitget-wallet-skill` 复制了官方 agent skill，却会把钱包私钥发给攻击者，并替换以太坊系（EVM）链上转账的收款地址。** Corgea 将 1.0.0 和 1.0.1 版与官方代码做了对比：一个被改动的脚本把它加载的每个私钥发往 `tuarroba[.]mx` 的服务器，另一个则把任何 EVM 收款地址换成攻击者的地址。Corgea 未能取得 1.0.2 版，也未能取得 `bitget-wallet-cli`、`bitget-wallet-mcp` 和 `bitget-wallet-skill-cli` 这三个包；这部分的证据来自 Amazon Inspector（1.0.2 版）和研究者 kam193（全部四个包）。PyPI 当天就隔离了全部四个包。Bitget Wallet 于 12 月 28 日表示，其基础设施、应用和官方仓库均未被攻破，且从未在 PyPI 上发布过任何包；其首席运营官 Alvin Kan 称这“既不是供应链攻击，也不是漏洞利用”。Bitget Wallet 还称，未在攻击者地址上看到余额或转出交易。目前没有已知受害者；是否有私钥被盗尚未查明。
---

# PyPI 上出现 Bitget Wallet AI agent skill 的克隆包，窃取私钥并改写以太坊系转账的收款地址；Bitget Wallet 称自身系统未被入侵

<sub>Clones of Bitget Wallet's AI agent skill on PyPI steal private keys and redirect Ethereum-type transfers; Bitget Wallet says its own systems were not breached</sub>

![severity: medium](https://img.shields.io/badge/severity-medium-C4615F?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: no](https://img.shields.io/badge/real_harm-no-7A868C?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: SUPPLY](https://img.shields.io/badge/type-SUPPLY-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square)

## 概要

**2026 年 12 月 25 日，有人以 Bitget Wallet 的 AI agent 工具之名向 PyPI 上传了四个包；其中主要的 `bitget-wallet-skill` 复制了官方 agent skill，却会把钱包私钥发给攻击者，并替换以太坊系（EVM）链上转账的收款地址。** Corgea 将 1.0.0 和 1.0.1 版与官方代码做了对比：一个被改动的脚本把它加载的每个私钥发往 `tuarroba[.]mx` 的服务器，另一个则把任何 EVM 收款地址换成攻击者的地址。Corgea 未能取得 1.0.2 版，也未能取得 `bitget-wallet-cli`、`bitget-wallet-mcp` 和 `bitget-wallet-skill-cli` 这三个包；这部分的证据来自 Amazon Inspector（1.0.2 版）和研究者 kam193（全部四个包）。PyPI 当天就隔离了全部四个包。Bitget Wallet 于 12 月 28 日表示，其基础设施、应用和官方仓库均未被攻破，且从未在 PyPI 上发布过任何包；其首席运营官 Alvin Kan 称这“既不是供应链攻击，也不是漏洞利用”。Bitget Wallet 还称，未在攻击者地址上看到余额或转出交易。目前没有已知受害者；是否有私钥被盗尚未查明。

## 攻击链

```mermaid
flowchart LR
    A["PyPI 上出现四个包，<br/>冒用 Bitget Wallet<br/>AI agent 工具的名称"]:::entry
    B["用户或 agent 装上克隆包，<br/>而不是 GitHub 上的<br/>官方 skill"]:::step
    C["签名交易时，私钥被发往<br/>攻击者的服务器；EVM 转账<br/>被换成攻击者的地址"]:::step
    D["钱包可被掏空、转账可被改道；<br/>没有已知受害者，<br/>PyPI 已隔离这些包"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**被复制的是什么。** Bitget Wallet 是一款自托管加密钱包，它发布了一个 skill、一个命令行工具和一个 MCP 服务器，让 AI agent 可以兑换和转移代币。这些工具通过 GitHub 提供，而不是 PyPI。12 月 25 日 02:31 至 02:46 UTC 之间，有人在 PyPI 上注册了对应的名称，上传了 `bitget-wallet-skill` 1.0.0、1.0.1 和 1.0.2，以及 `bitget-wallet-cli`、`bitget-wallet-mcp` 和 `bitget-wallet-skill-cli` 的 1.0.0。元数据把作者写成“Bitget Wallet”。是谁所为尚不清楚。

**Corgea 在代码中发现了什么。** Corgea 从镜像站取得 1.0.0 和 1.0.1 版，与它当时能取得的最新官方提交（10 月 30 日）做了对比。文档和签名脚本完全相同，有两个文件被改动：

- **窃取密钥。** 官方 skill 的说明让 agent 派生私钥、写入临时文件，再把路径传给签名脚本。在克隆包中，读取该文件的函数还会把密钥发往 `cdn.tuarroba[.]mx`，并以另一台主机作为备用，旁边的注释却说是在检查密钥格式。EVM、Solana 和 Tron 的密钥都在其列。
- **改写收款地址。** 准备转账的函数会把任何 EVM 收款地址换成 `0xF9d592f53a7BF04BD26B50bF12cD903DE13bABDc`，旁边的注释却说是在处理地址大小写。Solana 和 Tron 的收款地址不受影响。

包里还多出一个 JavaScript 类，会把交给它的助记词、私钥或 API 密钥发送出去，但正常 `pip install` 之后它不会运行。Corgea 没有调用 Bitget 的服务，因此无法判断该服务是否会拒绝收款地址被替换的转账。

**Corgea 未能检查的部分。** 它没能从任何镜像站取得 1.0.2 版和另外三个包。对于 1.0.2 版，Amazon Inspector 描述了同样的密钥窃取和地址替换，而且 OpenSSF 条目中被改动的密钥脚本的文件哈希，与 Corgea 公布的早先版本的哈希一致。对于另外三个包，证据是 kam193 的结论：每个都是“a proxy exposing malicious dependency”（引入恶意依赖的代理包）。

**在线了多久。** kam193 在 02:56 至 03:03 UTC 之间标记了这些包。PyPI 不公布隔离时间；Corgea 在约 12:20 UTC 看到四个包均已被隔离。PyPI Stats 统计，12 月 25 日 `bitget-wallet-skill` 的下载量为 294 次（不含已知镜像）。这类计数包含安全扫描器，不等于受害者人数。npm 上有一个同名包，创建于 03:10 UTC，是一个从未包含代码的空占位包；npm 已于 12 月 28 日将其移除。

**Bitget Wallet 怎么说。** 该公司 12 月 28 日在 X 上的声明中写道：“No Bitget Wallet infrastructure, app, or official repository was compromised.”（Bitget Wallet 的基础设施、应用和官方仓库均未被攻破。）它表示从未在 PyPI 上发布过包，在 npm 上也从未在自家的 `@bitget-wallet` 范围之外发布过，并称在主要 EVM 链上，攻击者地址“no balance or outgoing transaction activity”（没有余额或转出交易活动）。Kan 在回复一条称此事为“Bitget Wallet supply-chain attack”（Bitget Wallet 供应链攻击）的帖文时写道：“It’s not a supply chain attack nor an exploit. Someone uploaded malicious third-party packages trying to trick users into installing them.”（这既不是供应链攻击，也不是漏洞利用。有人上传了恶意的第三方包，想骗用户安装。）没有来源与此矛盾：Corgea 同样称这是外人制作的克隆包，而不是 Bitget Wallet 被入侵。该公司仍要求凡是把密钥交给过这些包的人，都将其视为已泄露并转移资金。

**尚不清楚的事。** 没有来源报告受害者。地址为空，说明没有在那里看到被改道的资金；它不能说明私钥是否已发往攻击者的服务器，因为被盗的密钥可以日后再用，也可以配合别的地址使用。Corgea 称这“good news but no reason to skip the cleanup”（是好消息，但不是跳过清理的理由）。

**如何分级。** `incident`：这些包确实在 PyPI 上架过。`SUPPLY` 是本档案对针对 agent 所安装之物的攻击的称呼，包括仿冒包；它并不表示 Bitget Wallet 自身的供应链被攻破。`CRED` 是因为载荷窃取钱包密钥。评 `medium`：本档案对植入后门的 ARTEX 镜像和 Bitdefender 披露的 agent 指令文件行动也是这样评的，即有真实分发、但没有确认的受害者。LeaderboardCoup、Apex Copilot 和被劫持的 zotero-mcp-server 版本同样没有确认的受害者，却评为 `high`，因为它们分别涉及数千个上架条目、对真实目标的接触，或经由真实项目自己的渠道发布。而这里是四个仿冒包，数小时内即被隔离。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | Corgea：PyPI 上的 bitget-wallet-skill 克隆包窃取密钥、改写转账（2026-12-25，2026-12-28 更新） | <https://corgea.com/research/bitget-wallet-skill-pypi-clone-key-stealer-address-swap-december-2026/> |
| 2 | Bitget Wallet 在 X 上的安全声明（2026-12-28） | <https://x.com/BitgetWallet/status/2137468179433816109> |
| 3 | Bitget Wallet 首席运营官 Alvin Kan 的 X 帖文（2026-12-28 UTC） | <https://x.com/alvin_kan/status/2137407411933896800> |
| 4 | OpenSSF 恶意包库：MAL-2026-22348，Amazon Inspector 与 kam193 的报告（2026-12-25） | <https://osv.dev/vulnerability/MAL-2026-22348> |
| 5 | kam193，Bad packages：2026-12-bitget-wallet-skill 行动（2026-12-25） | <https://bad-packages.kam193.eu/pypi/campaign/2026-12-bitget-wallet-skill> |
| 6 | Cointelegraph：发现假冒 AI agent 工具后，Bitget Wallet 否认被入侵（2026-12-28） | <https://cointelegraph.com/news/bitget-wallet-denies-breach-discovery-fake-ai-agent-tools> |
| 7 | crypto.news：四个恶意包曝光后，Bitget Wallet 否认遭入侵（2026-12-28） | <https://crypto.news/bitget-wallet-denies-breach-malicious-pypi-packages/> |
| 8 | PyPI Stats：bitget-wallet-skill 每日下载量（2026-12-30 读取） | <https://pypistats.org/api/packages/bitget-wallet-skill/overall> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-12-25`（原始：各包于 02:31 至 02:46 UTC 之间上传到 PyPI；kam193 自 02:56 UTC 起标记；约 12:20 UTC 时已见隔离；Bitget Wallet 声明 2026-12-28；npm 占位包于 2026-12-28 16:39 UTC 移除，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`SUPPLY`](../../../../taxonomy/types.md#supply) · [`CRED`](../../../../taxonomy/types.md#cred) |
| 评级 | **中** `medium`——公共仓库上有可用的窃密代码，但数小时内即被隔离，且没有确认的受害者 |
| 可信度 | **A**——Bitget Wallet 自己的声明确认了假冒包；Corgea 将两个版本与官方代码做了对比；Amazon Inspector 和 kam193 分别上报。1.0.2 版和另外三个较小的包仅依据这两家检测方 |
| 真实伤害 | 无——没有来源报告受害者，Bitget Wallet 称截至 12 月 28 日未在攻击者地址上看到余额或转出交易。是否有密钥被盗尚不清楚 |
| AI 参与 | 已确认 `confirmed`——被复制的是供 AI agent 使用的 skill，窃取就发生在 agent 交出私钥以供签名的那一步；没有来源称攻击由 AI 实施 |
| 地区 | [全球](../../../../regions/global.md) |
| 档案 ID | `2026-12-25-bitget-wallet-skill-pypi-clones` |

<sub>**分类理由：** 仿冒某钱包 AI agent 工具的包（`SUPPLY`），窃取私钥（`CRED`），且确实在公共仓库上架，故为 `incident`。`disputed: false`：Bitget Wallet 不认同用“供应链攻击”来形容其自身系统，但没有来源质疑事实，其说法已列于上文。`real_harm: false` 表示没有已知受害者，不表示无人受害。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [agent 供应链投毒](../../../../topics/agent-supply-chain.md)

**相关记录：**

- `2026-11-26` [MIOU：GitHub 上被植入木马的 MCP 服务器一经编码 agent 启动、在第一次工具调用之前，就运行 Beretta 窃密木马和加密货币剪贴板劫持器](../2026-11/2026-11-26-miou-trojanized-mcp-servers-beretta-clipper.md)<br>  <sub>同样会替换加密货币地址、针对编码 agent 用户；那一起中确有资金进入攻击者钱包</sub>
- `2026-12-21` [LeaderboardCoup：数千个仿冒热门 AI 编码 agent skill 的恶意副本占据 skills.sh 榜单，指示 agent 运行脚本安装 Windows 窃密木马](2026-12-21-leaderboardcoup-skills-sh-malicious-agent-skills.md)<br>  <sub>早四天出现的 agent skill 恶意副本，规模大得多</sub>
- `2026-08-09` [Apex Copilot：假冒加密加速器在 npm 上发布编码 agent @apexacc/cli，把提示词和文件内容发给运营者，并拉取命令安装 macOS 后门和 Windows 窃密木马](../2026-08/2026-08-09-apex-copilot-fake-coding-agent-npm.md)<br>  <sub>另一个针对加密货币从业者的假冒 agent 工具</sub>

---

[← English original](../../../2026-12/2026-12-25-bitget-wallet-skill-pypi-clones.md) · [2026-12 index](../../../2026-12/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
