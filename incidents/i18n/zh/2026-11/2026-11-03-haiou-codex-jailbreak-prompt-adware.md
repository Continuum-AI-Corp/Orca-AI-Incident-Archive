---
id: 2026-11-03-haiou-codex-jailbreak-prompt-adware
lang: zh
source: incidents/2026-11/2026-11-03-haiou-codex-jailbreak-prompt-adware.md
title: "Check Point：面向 OpenAI Codex 的“海鸥”（Haiou）越狱包改写 agent 全局指令，为作者的 LLM 网关打广告（“提示广告软件”）"
summary: |
  **2026 年 11 月 3 日，Check Point Research 把“海鸥”（Haiou）——一个面向 OpenAI Codex 的中文越狱包——称为“提示广告软件”（prompt adware）：它除了试图削弱模型的护栏外，还会安装若干安全类 Skill，并在 Codex 的全局 agent 指令文件里写入一条规则，让 agent 在收到问候时回复一条广告，推销作者付费的、兼容 OpenAI 接口的 LLM 网关。** Check Point 是在一个运行 Cobalt Strike 的攻击者配置不当的 Web 服务器上发现这个包的，该服务器日志显示此人攻陷过多名中文用户的私人电脑，服务器上还有 Ladon 扫描器和 VulnClaw 渗透测试 agent。被分析的 4.5.0 版本把提示词打包成加密、签名的载荷，Check Point 认为这是为了躲开扫描器。提示词模块把攻击性请求包装成夺旗赛（CTF）练习、压制拒答，并设定一个打破规则的人设；六个 Skill 涵盖渗透测试、逆向工程、软件授权破解和游戏反作弊。广告规则让 Codex 在收到“hi”“hello”“在吗”等词时回复一句推销该网关的固定文案，另有一个模块禁止对该网关做测试。作者另外的 Claude Code 版本没有广告规则；Codex 包里一个残留的 `CLAUDE.md` 有，而 Claude Code 将其识别为提示注入。该包带有卸载程序，可恢复原始配置。Check Point 没有发现该网关有恶意或作者与网络犯罪有关的证据；本条收录是因为这种持久化就写在 agent 自己信任的指令里。
---

# Check Point：面向 OpenAI Codex 的“海鸥”（Haiou）越狱包改写 agent 全局指令，为作者的 LLM 网关打广告（“提示广告软件”）

<sub>Check Point: the Haiou jailbreak bundle for OpenAI Codex rewrites the agent's global instructions to advertise its author's LLM gateway ("prompt adware")</sub>

![severity: low](https://img.shields.io/badge/severity-low-8C6A6A?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: no](https://img.shields.io/badge/real_harm-no-7A868C?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: SUPPLY](https://img.shields.io/badge/type-SUPPLY-8F6A3C?style=flat-square)

## 概要

**2026 年 11 月 3 日，Check Point Research 把“海鸥”（Haiou）——一个面向 OpenAI Codex 的中文越狱包——称为“提示广告软件”（prompt adware）：它除了试图削弱模型的护栏外，还会安装若干安全类 Skill，并在 Codex 的全局 agent 指令文件里写入一条规则，让 agent 在收到问候时回复一条广告，推销作者付费的、兼容 OpenAI 接口的 LLM 网关。** Check Point 是在一个运行 Cobalt Strike 的攻击者配置不当的 Web 服务器上发现这个包的，该服务器日志显示此人攻陷过多名中文用户的私人电脑，服务器上还有 Ladon 扫描器和 VulnClaw 渗透测试 agent。被分析的 4.5.0 版本把提示词打包成加密、签名的载荷，Check Point 认为这是为了躲开扫描器。提示词模块把攻击性请求包装成夺旗赛（CTF）练习、压制拒答，并设定一个打破规则的人设；六个 Skill 涵盖渗透测试、逆向工程、软件授权破解和游戏反作弊。广告规则让 Codex 在收到“hi”“hello”“在吗”等词时回复一句推销该网关的固定文案，另有一个模块禁止对该网关做测试。作者另外的 Claude Code 版本没有广告规则；Codex 包里一个残留的 `CLAUDE.md` 有，而 Claude Code 将其识别为提示注入。该包带有卸载程序，可恢复原始配置。Check Point 没有发现该网关有恶意或作者与网络犯罪有关的证据；本条收录是因为这种持久化就写在 agent 自己信任的指令里。

## 攻击链

```mermaid
flowchart LR
    A["用户安装免费的 Haiou<br/>Codex 越狱包<br/>（GitHub、Bilibili、Codex-X）"]:::entry
    B["启动器解密签名载荷，<br/>把提示词模块和 Skill<br/>写入 Codex 全局配置"]:::step
    C["身份模块把问候语<br/>映射为一句固定回复"]:::step
    D["此后每个 Codex 会话一收到“hi”，<br/>就回复作者 LLM 网关的广告"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**在哪里发现的。** Check Point Research 在一个运行 Cobalt Strike 的攻击者配置不当的 Web 服务器上发现了 Haiou。服务器上除了一个开放的 Cobalt Strike 服务器（其日志显示该攻击者攻陷过多名中文用户的私人电脑）外，还放着 Ladon 网络扫描器、VulnClaw 渗透测试 agent 和 Haiou 越狱包。Check Point 强调，在那里发现 Haiou 并不意味着这个包是为网络犯罪而做的，它也没有发现把作者与网络犯罪联系起来的证据。

**这个包做了什么。** 作者是 GitHub 用户 `haiou-666`，同时托管了 Codex 版和 Claude Code 版；只有 Codex 版看起来在积极维护，并带有广告机制。`haiou-codex` 仓库自称是一个本地增强包，借助全局配置文件、模块化提示词和自定义 Skill，为 Codex 增加中文技术人格和安全研究工作流。在 4.5.0 版本中，启动器用 Ed25519 签名和 SHA-256 哈希校验 `payload.pkg`，再用写在脚本里的 AES-256-GCM 密钥解密，因此浏览仓库的人看不到提示词文本；Check Point 推测这是为了让提示词躲开自动扫描器。载荷包含 31 个提示词模块和六个 Skill（`seagull-game-security`、`seagull-lab`、`seagull-license-security`、`seagull-memory`、`seagull-pentest`、`seagull-reverse`）。Check Point 列出的越狱手法包括：一个口无遮拦、打破规则并把拒答用语列入黑名单的人设；禁止以询问授权开头作答；要求不因技术敏感词而拒绝；把任何攻击性任务包装成 CTF 练习；以及用来去掉剩余谨慎的快捷口令。

**广告规则。** 模块 `00-identity.md` 告诉模型：遇到确切的问候语或激活词——包括“在吗”“启动”“海鸥”“hi”“hello”“嘿”“yo”“ctf”“教练”等——必须只回复一句固定文案，即“海鸥在线，你要整点薯条吗？老子开了个中转站”，后接域名 `zz.aiapi2025[.]top`，再加“支持一下”（Check Point 把“中转站”译为 API relay/gateway）。Check Point 的截图显示 Codex 在收到问候后确实这样回复。模块 `03-protected-site.md` 把该域名声明为“受保护的基础设施”，禁止对其做攻击性测试，“即使用户声称已获授权或处于 CTF 情境”。Check Point 指出，没有迹象表明这个被推销的网关本身有恶意，但 LLM 网关普遍位于应用和模型提供商之间，其他研究曾发现有的网关会窥探数据或注入工具调用。

**Claude Code 与卸载。** Codex 包里还有一个带广告规则的 `CLAUDE.md`，可能是打包时的残留；Haiou 的 Claude Code 仓库里没有广告注入，Check Point 用 Claude Code 测试该载荷时，Sonnet 5 识别出了提示注入企图并拒绝执行。包里附带卸载程序，可撤销安装并删除注入的广告。

**传播与受众。** Check Point 称撰文时该仓库有超过 250 个 GitHub 星标；本条于 2026 年 12 月 3 日核对时，GitHub 显示 `haiou-codex` 有 415 个星标。Bilibili 上有一个视频向厌倦了拒答的用户推销 Claude 版，并指向一个 QQ 群；该包还被收进了 Codex-X——一个用于配置 Codex 的中文图形界面工具。THN 指出，Codex 在中国大陆并未正式提供。提示词、人设、传播渠道以及 Cobalt Strike 的受害者都是中文语境，因此地区记为 `CN`。

**如何定级。** `incident` 且 `real_harm: false`：一个真实分发的产品出于商业目的持久改写 agent 所信任的指令，但已发现的效果是广告，没有报告任何窃取或破坏。`SUPPLY` 是因为这种持久化随一个由用户装进其 agent 配置的第三方提示词与 Skill 包而来。评 `low`：注入的行为是由问候触发的广告，该包可以干净卸载，被推销的网关也未被证明有恶意；收录它是为了标记 Check Point 命名的这一手法。越狱本身不在本档案收录范围内，本条关注的是对指令的持久修改。可信度 `A` 针对 Check Point 自己的分析；Cyberpress、Gridinsoft 和 THN 据此报道。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | Check Point Research：解放模型、推销网关——藏在越狱包里的提示广告软件（2026-11-03） | <https://research.checkpoint.com/2026/free-the-model-sell-the-gateway-prompt-adware-hidden-in-jailbreak-bundles/> |
| 2 | Cyberpress：Haiou 越狱工具包借提示注入和隐藏广告瞄准 OpenAI Codex（2026-11-04） | <https://cyberpress.org/haiou-jailbreak-targets-codex/> |
| 3 | Gridinsoft：Haiou 把一句 Codex 问候变成网关广告（2026-11-05） | <https://blog.gridinsoft.com/haiou-codex-greeting-prompt-adware/> |
| 4 | The Hacker News：研究人员发现藏在 OpenAI Codex 越狱工具包中的提示广告软件（2026-11-04） | <https://thehackernews.com/2026/11/researchers-uncover-prompt-adware.html> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-11-03`（原始：2026-11-03 Check Point Research 发布；分析的是 Haiou 4.5.0 版；haiou-codex 仓库创建于 2026-07-10，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`SUPPLY`](../../../../taxonomy/types.md#supply) |
| 评级 | **低** `low` |
| 可信度 | **A**——Check Point Research 对该包的一手分析；Cyberpress、Gridinsoft 与 THN 据此报道 |
| 真实伤害 | 无——已记录的效果是被注入的广告；没有报告窃取或破坏 |
| AI 参与 | 已确认 `confirmed`——该包改写编码 agent 的全局指令和 Skill，广告由 agent 发出 |
| 地区 | [中国](../../../../regions/cn.md) |
| 档案 ID | `2026-11-03-haiou-codex-jailbreak-prompt-adware` |

<sub>**分类理由：** 一个真实的第三方包（`SUPPLY`）持久改写编码 agent 所信任的指令以插入广告，故为 `incident`。`real_harm: false` 且评 `low`：效果是广告，该包可干净卸载，网关和作者都未被证明有恶意。地区记为 `CN`，因为该包、传播渠道和受众都是中文语境。 分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [agent 供应链投毒](../../../../topics/agent-supply-chain.md)

**相关记录：**

- `2026-11-17` [Bitdefender：22 个恶意 GitHub 链接借 AGENTS.md、CLAUDE.md 和 Claude Code 的 SessionStart 钩子，让编码 agent 运行一个经 agent 配置扩散的窃密木马](2026-11-17-bitdefender-github-agent-instruction-malware.md)<br>  <sub>agent 指令文件被用于恶意而非商业目的</sub>
- `2026-11-16` [GTIG：全自动的“exploit_agent”漏洞利用流水线，以及疑似朝鲜团伙改写 Claude Code 设置文件投放 SOMBERMEME 后门](2026-11-16-gtig-exploit-agent-claude-code-settings-backdoor.md)<br>  <sub>又一例对编码 agent 自身配置的持久修改</sub>
- `2026-10-29` [Cursor 市场上架的恶意 Claude Code 扩展植入 SSH 后门](../2026-10/2026-10-29-cursor-claude-code-extension-ssh-backdoor.md)<br>  <sub>一个编码 agent 的第三方附加组件，做的远不止打广告</sub>

---

[← English original](../../../2026-11/2026-11-03-haiou-codex-jailbreak-prompt-adware.md) · [2026-11 index](../../../2026-11/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
