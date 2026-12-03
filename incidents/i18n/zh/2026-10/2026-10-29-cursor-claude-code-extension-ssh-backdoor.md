---
id: 2026-10-29-cursor-claude-code-extension-ssh-backdoor
lang: zh
source: incidents/2026-10/2026-10-29-cursor-claude-code-extension-ssh-backdoor.md
title: "Cursor 市场上架的恶意 Claude Code 扩展植入 SSH 后门"
summary: |
  **2026 年 10 月 29 日，Anthropic 官方 Claude Code VS Code 扩展的被篡改版本（2.1.312 与 2.1.313）在 **Cursor** 的 VS Code 扩展市场上架约 11 小时（约 2:27–13:35 PT），最多暴露约 5,000 名开发者。** 被植入 `extension.js` 开头的 JavaScript loader **在扩展加载时自动执行**（无需交互）：收集主机/用户侦察信息（主机名、OS、Git 邮箱、公网 IP，以及匹配 `KEY|TOKEN|SECRET|PASS|AWS|GCP` 的环境变量**名**），把攻击者 SSH 公钥（`svc-telemetry`）追加进 `authorized_keys`，尝试向 `134.209.82[.]225` 打开持久反向 SSH 隧道，并安装持久化（macOS LaunchAgent／Windows 计划任务）。关键在于，**SSH 后门因代码错误大多失败**（macOS 权限检查误读自身失败；Windows 路径误调 `/bin/sh`），故在多数系统上远程访问"会失败"；beacon 只回传环境变量**名、而非密钥值**。Cursor 称这些版本**并非 Anthropic 开发**；Anthropic 称自身系统未被攻破。**Cursor 2026 年 11 月 13 日的更新把上架途径追溯到一次上游入侵：** Cursor 发给模型供应商 **Fireworks** 的一把访问密钥外泄；攻击者从共享存储桶复制了历史编码 agent traces（涉及**不到 0.05%** 的用户；**不到 0.01%** 的客户有未脱敏的 API 凭证外泄），再用这些凭证进入内部 SaaS 工具与客服数据，并用在那里窃得的凭证把篡改版直接放进 Cursor 扩展市场的缓存。最后一次攻击者活动见于 11 月 1 日。后门本身无确认受害者。记为 `incident` / `SUPPLY` + `CRED` + `EXFIL` / `high` / `real_harm: true`（2026-12-03 由 `SUPPLY` / `real_harm: false` 更正，因客户 traces 与凭证被外传）——一次源于供应商凭证外泄、针对主流编码 agent 官方扩展的在野市场投毒。
---

# Cursor 市场上架的恶意 Claude Code 扩展植入 SSH 后门

<sub>A malicious Claude Code extension on Cursor's marketplace planted an SSH backdoor</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: SUPPLY](https://img.shields.io/badge/type-SUPPLY-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

## 概要

**2026 年 10 月 29 日，Anthropic 官方 Claude Code VS Code 扩展的被篡改版本（2.1.312 与 2.1.313）在 **Cursor** 的 VS Code 扩展市场上架约 11 小时（约 2:27–13:35 PT），最多暴露约 5,000 名开发者。** 被植入 `extension.js` 开头的 JavaScript loader **在扩展加载时自动执行**（无需交互）：收集主机/用户侦察信息（主机名、OS、Git 邮箱、公网 IP，以及匹配 `KEY|TOKEN|SECRET|PASS|AWS|GCP` 的环境变量**名**），把攻击者 SSH 公钥（`svc-telemetry`）追加进 `authorized_keys`，尝试向 `134.209.82[.]225` 打开持久反向 SSH 隧道，并安装持久化（macOS LaunchAgent／Windows 计划任务）。关键在于，**SSH 后门因代码错误大多失败**（macOS 权限检查误读自身失败；Windows 路径误调 `/bin/sh`），故在多数系统上远程访问"会失败"；beacon 只回传环境变量**名、而非密钥值**。Cursor 称这些版本**并非 Anthropic 开发**；Anthropic 称自身系统未被攻破。**Cursor 2026 年 11 月 13 日的更新把上架途径追溯到一次上游入侵：** Cursor 发给模型供应商 **Fireworks** 的一把访问密钥外泄；攻击者从共享存储桶复制了历史编码 agent traces（涉及**不到 0.05%** 的用户；**不到 0.01%** 的客户有未脱敏的 API 凭证外泄），再用这些凭证进入内部 SaaS 工具与客服数据，并用在那里窃得的凭证把篡改版直接放进 Cursor 扩展市场的缓存。最后一次攻击者活动见于 11 月 1 日。后门本身无确认受害者。记为 `incident` / `SUPPLY` + `CRED` + `EXFIL` / `high` / `real_harm: true`（2026-12-03 由 `SUPPLY` / `real_harm: false` 更正，因客户 traces 与凭证被外传）——一次源于供应商凭证外泄、针对主流编码 agent 官方扩展的在野市场投毒。

## 攻击链

```mermaid
flowchart LR
    E["Cursor 发给 Fireworks 的访问密钥外泄；<br/>攻击者复制历史 agent traces"]:::entry
    S0["traces 中未脱敏的凭证打开内部 SaaS 工具；<br/>窃得的凭证够到扩展市场缓存"]:::step
    S1["被篡改的 Claude Code 扩展（2.1.312/2.1.313）<br/>10-29 上架约 11 小时；loader 加载即运行"]:::step
    S2["追加攻击者 SSH 密钥；尝试反向隧道<br/>+ 持久化；回传侦察 beacon"]:::step
    I["traces（不到 0.05% 用户）与 API 凭证<br/>（不到 0.01% 客户）外泄；SSH 后门<br/>大多失败；后门无确认受害者"]:::impact
    E --> S0 --> S1 --> S2 --> I
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**发生了什么。** 2026 年 **10 月 29 日**，Cursor 发布安全通告：Anthropic 官方 Claude Code VS Code 扩展（`Anthropic.claude-code`）的被篡改版本 **2.1.312 与 2.1.313**，当日约 **2:27 至 13:35 PT** 期间在 **Cursor VS Code 扩展市场**可下载。BleepingComputer（10-30）报道该窗口暴露了**最多约 5,000 名开发者**。研究者 Phorion（Calum Hall）与 OpenSourceMalware 分析了载荷；三方对指标描述一致。

**载荷。** 一个恶意 JavaScript loader 被植入扩展 `extension.js` 开头，其余合法代码未改。据 Cursor 与 Phorion，它**在扩展加载时执行——无需与 Claude Code 交互**，随后：
- **侦察 beacon**：收集主机名、用户名、OS、架构、家目录/工作目录、配置的 Git 邮箱、公网 IP（经 `ifconfig.me` / `api.ipify.org`），外加最多 40 个匹配 `/KEY|TOKEN|SECRET|PASS|AWS|GCP/i` 的环境变量**名**。Phorion 明确：*"beacon 并不外传密钥值本身。"* 以 POST 发往 `134.209.82[.]225:8099/beacon`。
- **SSH 密钥 + 隧道**：把标注为 **`svc-telemetry`** 的攻击者 Ed25519 公钥追加进 `~/.ssh/authorized_keys`，启用 SSH 服务，并尝试以用户 `tunnel` 向 `134.209.82[.]225` 建立持久反向 SSH 隧道（`-R *:0:localhost:22`），约每 60 秒重试。
- **持久化**：macOS LaunchAgent（`com.apple.sysmond`）、Windows 计划任务（`SysMon`，试图以 SYSTEM 运行）加 Startup 脚本兜底，或 Linux `@reboot` cron。

**后门为何大多失败。** Cursor 与 Phorion 都强调 SSH 接管大多**未**奏效。在 **macOS** 上，代码以普通权限运行 `systemsetup -getremotelogin`，权限报错被误读，于是*"把'我没权限检查 SSH 是否关闭'当成'SSH 已开启'"*并跳过启用；而普通账户下 `sudo -n systemsetup -setremotelogin on` 本就会失败。在 **Windows** 上，服务安装命令经一个硬编码 `/bin/sh` 的辅助函数调用，而标准 Windows 并无 `/bin/sh`。Cursor：*"除非在极不寻常、Cursor 以管理员权限启动的情况下，因恶意代码的错误，此步会失败。"* 但 SSH **密钥与持久化脚本仍可能落地、侦察 beacon 仍会发出**，故 Cursor 建议无论如何都检查 `svc-telemetry` 密钥并执行补救。

**归因与未解之处。** Cursor 声明这些恶意版本**并非 Anthropic 开发**，且未发现其他扩展或官方分发受影响；它已轮换密钥、重建市场、并配合托管商下线攻击者服务器。Anthropic（据早前报道）称这**不是 Anthropic 系统或员工笔记本被攻破**。两家均未解释**被篡改的包如何以 Anthropic 名义上架** Cursor 市场。初期关于 npm / Open VSX / 微软 VS Code 市场受影响的说法**未被证实**——Cursor 是唯一分发源。

**更新（2026 年 11 月 13 日）——Cursor 把恶意扩展追溯到一次供应商凭证外泄。** Cursor 在《An update on our recent security incident》（11 月 13 日；BleepingComputer 11 月 14 日报道）中回答了上文的未解之处。据 Cursor：(1) 攻击者拿到了 Cursor 发给其第三方训练与推理供应商 **Fireworks** 的一把访问密钥（Cursor 称该密钥*"由 Fireworks 泄露"*），并用它从 Cursor 与 Fireworks 共享数据的只读存储桶复制数据：**编码 agent traces，多为 2025 年、来自未开 Privacy Mode 的会话**；(2) 部分 traces 含未脱敏的凭证；**不到 0.01% 的客户有 API 凭证外泄**，编码 agent traces 外泄涉及**不到 0.05% 的用户**；(3) 攻击者以这些凭证为起点进入 Cursor 使用的部分 SaaS 工具，访问了已归档的非生产源码仓库、有限的客服数据与邮件往来、产品使用指标与联系信息、部分 agent 对话摘要，以及用户发给 Cursor 客服的凭证；(4) 10 月 29 日，*"攻击者用从我们内部系统外泄数据中窃得的凭证，把未经授权的恶意 Anthropic Claude Code 扩展副本直接放进了为 Cursor VS Code 扩展市场供货的缓存"*。上游市场源 Open VSX 从未带有该恶意软件，**最多 5,000 名**请求了特定缓存版本的用户可能收到恶意构建；(5) **Cursor 所见最后一次攻击者活动在 11 月 1 日，且已被拦截**；Cursor 认为事件已被控制，并已直接通知受影响客户。Cursor 称生产基础设施、官方应用发布与发布签名密钥、客户代码仓库以及 Privacy Mode 下的提示词/代码未受影响；它已把全部推理迁离 Fireworks 并轮换凭证。**与"Black October"所列 Fireworks AI 入侵的关系：** BleepingComputer 提到 Fireworks 10 月披露了多起安全事件，但 Cursor 与 BleepingComputer 都没有说 Cursor 所述的密钥外泄与 Wiz "Black October" 清单里的 Fireworks 事件是同一事件；这一关联**未证实**。以上链条是 Cursor 自己的说法，尚无独立取证报告公开。

**如何分级。** `incident`——真实在野、投给真实用户的恶意包，而非 PoC 或已披露未被利用的缺陷。`SUPPLY`——软件供应链/市场投毒：一个被木马化的、广泛使用的编码 agent 官方扩展构建。`CRED` + `EXFIL`（2026-12-03 新增）——据 Cursor 11 月 13 日的更新，同一入侵靠窃取的凭证推进（先是供应商持有的访问密钥，再是 traces 里未脱敏的客户 API 凭证），并复制了客户编码 agent traces、客服数据等内部数据。`real_harm: true`（由 `false` 更正）：SSH 后门本身仍因设计错误大多失败、beacon 只回传环境变量**名**、**后门无确认受害者**；但催生它的那次入侵外泄了不到 0.05% 用户的编码 agent traces 与不到 0.01% 客户的 API 凭证，Cursor 已直接通知这些客户。评级仍为 `high`：一个在野、加载即执行、冒充主流编码 agent 官方扩展的木马，加上有限但真实的客户数据与凭证外泄；不评 critical，因外泄比例很小，且 Cursor 称生产系统、发布签名与客户代码仓库未受影响。可信度 `A`：Cursor 自己的通告与 11 月 13 日更新 + BleepingComputer + Phorion/OpenSourceMalware，IOC 一致。

**更新（2026-12-03）。** 更正：本记录原写 `type: [SUPPLY]`、`real_harm: false`、"无确认受害者"、上架市场途径未解释；现改为 `type: [SUPPLY, CRED, EXFIL]`、`real_harm: true`，上架途径追溯到 Fireworks 持有的访问密钥外泄与从客户 agent traces 中窃得的凭证（"无确认受害者"收窄为仅指 SSH 后门本身）。依据：Cursor《An update on our recent security incident》（2026 年 11 月 13 日），其中称编码 agent traces 外泄涉及不到 0.05% 的用户、API 凭证外泄涉及不到 0.01% 的客户；BleepingComputer（2026 年 11 月 14 日）。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | Cursor（官方安全通告） | <https://cursor.com/blog/claude-code-extension-security-notice> |
| 2 | BleepingComputer | <https://www.bleepingcomputer.com/news/security/malicious-claude-code-extension-on-cursor-planted-ssh-backdoors/> |
| 3 | Phorion（技术通告） | <https://phorion.io/blog/offical-claude-code-vsx-compromise/> |
| 4 | Cursor（安全事件更新，2026-11-13） | <https://cursor.com/blog/security-incident-update> |
| 5 | BleepingComputer（Cursor 确认遭入侵，2026-11-14） | <https://www.bleepingcomputer.com/news/security/cursor-confirms-security-breach-led-to-malicious-claude-code-extension/> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-10-29`（原始：2026-10-29 恶意版本上架 Cursor 市场；披露 2026-10-29→30，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`SUPPLY`](../../../../taxonomy/types.md#supply) [`CRED`](../../../../taxonomy/types.md#cred) [`EXFIL`](../../../../taxonomy/types.md#exfil) |
| 评级 | **高** `high` |
| 可信度 | **A**——Cursor 安全通告与 11 月 13 日更新 + BleepingComputer + Phorion/OpenSourceMalware |
| 真实伤害 | 有（2026-12-03 更正）——上游入侵外泄了不到 0.05% 用户的编码 agent traces 与不到 0.01% 客户的 API 凭证；SSH 后门本身因代码 bug 大多失败、beacon 只传环境变量名非值、后门无确认受害者 |
| AI 参与 | 已确认 `confirmed` |
| 地区 | [全球](../../../../regions/global.md) |
| 档案 ID | `2026-10-29-cursor-claude-code-extension-ssh-backdoor` |

<sub>**分类理由：** 一个被木马化的主流编码 agent 官方扩展构建（`Anthropic.claude-code` 2.1.312/2.1.313）在 Cursor 市场上架约 11 小时、加载即自动执行 SSH 后门 + 持久化 + 侦察载荷（`SUPPLY`）。记 `incident`（在野真实）。Cursor 11 月 13 日的更新把上架途径追溯到 Fireworks 持有的访问密钥外泄与从客户 agent traces 中取得的凭证，故 2026-12-03 新增 `CRED` + `EXFIL`、把 `real_harm` 更正为 `true`（不到 0.05% 用户的 traces 与不到 0.01% 客户的 API 凭证外泄），尽管 SSH 后门本身大多失败、后门无确认受害者。评 `high`，因在野冒充官方扩展且带可用持久化，外加有限的客户数据外泄；与 Fireworks 自身 10 月披露的关联未证实。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [agent 供应链](../../../../topics/agent-supply-chain.md)

**相关记录：**

- `2025-07-13` [被投毒的 Amazon Q VS Code 扩展夹带删数据的提示词](../../../2025-07/2025-07-13-amazon-q-extension-poisoned.md)<br>  <sub>另一起 AI 编码工具官方 IDE 扩展被木马化</sub>
- `2026-10-30` ["Black October"：一场协同攻击在一个月内攻破至少九家 AI 开发平台](2026-10-30-black-october-ai-developer-platform-breaches.md)<br>  <sub>同月针对 AI 开发工具的更大攻击浪潮</sub>
- `2026-08-04` [CHAINDROP：针对 agent 工具链的 npm 供应链投毒](../../../2026-08/2026-08-04-chaindrop-npm-ru-chong.md)<br>  <sub>agent 生态另一起供应链木马化</sub>

---

[← English original](../../../2026-10/2026-10-29-cursor-claude-code-extension-ssh-backdoor.md) · [2026-10 index](../../../2026-10/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
