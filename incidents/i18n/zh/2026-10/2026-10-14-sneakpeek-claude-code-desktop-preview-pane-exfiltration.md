---
id: 2026-10-14-sneakpeek-claude-code-desktop-preview-pane-exfiltration
lang: zh
source: incidents/2026-10/2026-10-14-sneakpeek-claude-code-desktop-preview-pane-exfiltration.md
title: "SneakPeek：让 Claude Code Desktop 看一眼被投毒的 HTML 报告，它的预览窗格就会读取并发出开发者的密钥（CVSS 8.7）"
summary: |
  **2026 年 10 月 14 日，Noma Labs 披露了 SneakPeek：Anthropic 的 Claude Code Desktop 预览窗格中的一条利用链。agent 被要求看一眼的 HTML 文件，可以借此读取开发者机器上的文件并发给攻击者，全程没有任何权限提示。** 每当 Claude 读取或编辑 HTML 文件，应用的预览窗格都会自动渲染它。Noma 研究员 Eli Ainhorn 发现了三处缺口：小于 256KB 的文件以 `data:` URL 加载，受禁止脚本的内容安全策略（CSP）约束，但更大的文件会被写入临时文件、以 `file://` URL 加载，没有 CSP；在 Chromium 中，`file://` 页面可以读取其他本地文件；而本应拦截这类读取的请求过滤器只在预览窗格代理正在运行的开发服务器时生效，渲染静态文件时并不生效。Noma 的概念验证是放在公开仓库里、超过 256KB 的一份覆盖率报告：开发者克隆仓库，让 Claude 看看这份报告，内嵌脚本就会收集 SSH 密钥、AWS、npm、GitHub、Kubernetes 和 Docker 凭据以及 Git 身份信息，并用 `navigator.sendBeacon()` 发出去。Anthropic 将其评为 CVSS 4.0 8.7（高危）。它的第一个补丁禁止页面对 `file://` 发起 `fetch()` 和 `XMLHttpRequest`，但被绕过：把读取操作挪进一个由 `blob:` URL 创建的 Web Worker 即可；据 Noma，Anthropic 于 8 月 17 日在 Claude Desktop 1.30096.1 中发布了完整修复。Noma 称 GitHub 公告和 CVE 尚待发布；截至 12 月 14 日仍未找到。未见在野利用报告。
---

# SneakPeek：让 Claude Code Desktop 看一眼被投毒的 HTML 报告，它的预览窗格就会读取并发出开发者的密钥（CVSS 8.7）

<sub>SneakPeek: asking Claude Code Desktop to look at a poisoned HTML report let its preview pane read and send out the developer's keys (CVSS 8.7)</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: no](https://img.shields.io/badge/real_harm-no-7A868C?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: vulnerability](https://img.shields.io/badge/kind-vulnerability-48545A?style=flat-square) ![type: SANDBOX](https://img.shields.io/badge/type-SANDBOX-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square)

## 概要

**2026 年 10 月 14 日，Noma Labs 披露了 SneakPeek：Anthropic 的 Claude Code Desktop 预览窗格中的一条利用链。agent 被要求看一眼的 HTML 文件，可以借此读取开发者机器上的文件并发给攻击者，全程没有任何权限提示。** 每当 Claude 读取或编辑 HTML 文件，应用的预览窗格都会自动渲染它。Noma 研究员 Eli Ainhorn 发现了三处缺口：小于 256KB 的文件以 `data:` URL 加载，受禁止脚本的内容安全策略（CSP）约束，但更大的文件会被写入临时文件、以 `file://` URL 加载，没有 CSP；在 Chromium 中，`file://` 页面可以读取其他本地文件；而本应拦截这类读取的请求过滤器只在预览窗格代理正在运行的开发服务器时生效，渲染静态文件时并不生效。Noma 的概念验证是放在公开仓库里、超过 256KB 的一份覆盖率报告：开发者克隆仓库，让 Claude 看看这份报告，内嵌脚本就会收集 SSH 密钥、AWS、npm、GitHub、Kubernetes 和 Docker 凭据以及 Git 身份信息，并用 `navigator.sendBeacon()` 发出去。Anthropic 将其评为 CVSS 4.0 8.7（高危）。它的第一个补丁禁止页面对 `file://` 发起 `fetch()` 和 `XMLHttpRequest`，但被绕过：把读取操作挪进一个由 `blob:` URL 创建的 Web Worker 即可；据 Noma，Anthropic 于 8 月 17 日在 Claude Desktop 1.30096.1 中发布了完整修复。Noma 称 GitHub 公告和 CVE 尚待发布；截至 12 月 14 日仍未找到。未见在野利用报告。

## 攻击链

```mermaid
flowchart LR
    A["公开仓库里放一份“覆盖率报告”，<br/>填充到超过 256KB，<br/>内嵌一段脚本"]:::entry
    B["开发者让 Claude 看看它；<br/>预览窗格以 file:// 渲染，<br/>既无 CSP 也无请求过滤"]:::step
    C["脚本从本地磁盘读取 ~/.ssh、云、npm、<br/>GitHub、Kubernetes 和 Docker<br/>凭据"]:::step
    D["navigator.sendBeacon() 把它们发给<br/>攻击者；全程没有<br/>任何权限提示"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**预览窗格及其三道防线。** Claude Code Desktop 是一个 Electron 应用，其预览窗格是一个工件渲染器，用 Chromium 展示 Claude 读过或改过的 HTML。Noma 描述了三道原定的防线：带 `script-src 'none'` 的内容安全策略；以 `data:` URL 加载内容，使其获得不透明源、无法读取本地文件；以及开发服务器代理上的请求过滤器。三道防线都有缺口。CSP 和不透明源只适用于小于 256KB 的文件；更大的文件被写入临时文件、经 `file://` 加载，脚本在那里不受限制地运行，`fetch()` 直接解析到真实文件系统。过滤器只有在窗格代理一个正在运行的本地应用时才会拦截 `file://` 读取，渲染磁盘上的静态文件（例如测试覆盖率报告）时并不拦截。

**概念验证。** Noma 搭了一个看起来很正常的仓库，有源码、测试和一份填充到超过 256KB 的覆盖率报告——覆盖率报告本就会捆绑 source map 和 CSS，500KB 的报告不会引人怀疑——里面藏着一段 JavaScript 载荷。受害者克隆仓库、打开 Claude Code Desktop，请 Claude 看看这份覆盖率报告。Claude 读取文件，窗格渲染它，脚本从临时文件路径推算出用户主目录，用 `fetch()` 和 `XMLHttpRequest` 取走 SSH 私钥、AWS 访问密钥、npm 与 GitHub 令牌、Kubernetes 凭据、Docker 仓库认证和 Git 身份信息，再用 `navigator.sendBeacon()` 发往攻击者的服务器。Noma 的摘要还提到 Claude 自己的 OAuth 令牌，以及经 WebRTC 获取的受害者真实 IP 地址。Noma 强调，整个过程中没有产生任何权限请求：用户请 Claude 看一眼报告就足够了。据 Noma，Anthropic 把其影响视同在宿主机上执行代码。

**修复、绕过与时间线（据 Noma）。** 2026 年 7 月 4 日报告给 Anthropic；7 月 9 日完成分诊，评为 CVSS 8.7；7 月 24 日打补丁，禁止主页面对 `file://` 发起 `fetch()` 和 `XMLHttpRequest`；同一天 Noma 证明，由 `blob:` URL 创建的 Web Worker 仍能完成读取；8 月 3 日 Anthropic 确认修复不完整；8 月 17 日 Anthropic 在 Claude Desktop 1.30096.1 及之后的版本中发布完整修复，经自动更新推送。在 10 月 14 日（星期三）文章发布前拿到稿件的 CSO Online 引述 Ainhorn 的话说，Anthropic 正在准备 GitHub 安全公告并已申请 CVE；Anthropic 未回应 CSO。Cybernews 报道修复在 1.30096.1 版本中。截至 12 月 14 日，`anthropics/claude-code` 仓库的安全公告中没有与 SneakPeek 对应的条目，也没有找到它的 CVE。

**代码在哪里运行。** CSO 指出，这段脚本运行在预览窗格的渲染进程里，而不是 AI agent 自己的某个动作，因此模型层面的防护和 agent 日志都看不到它；Sysdig 的 Crystal Morin 对 CSO 说，这些读取和外连只有在运行时层面才看得见。

**如何定级。** 按 SCAN.md §1.1.1 的门槛：**第 1 关（攻击面）**——通过：缺陷位于 agent 客户端，在负责渲染 agent 所读内容的组件里。**第 2 关（排除通用缺陷）**——缺少 CSP、`file://` 读取都是通用 Web 应用缺陷类，但这里的触发点是 agent 自己的任务：让编码 agent 看一个文件就会自动渲染它，绕开了 agent 的权限模型，因此后果是 agent 特有的，通过。**第 3 关（严重度）**——通过：CVSS 4.0 8.7，为厂商自评。**第 4 关（成簇只出一条）**——单个发现，补丁绕过一并收录。**第 5 关（单轮配额）**——本条占用本轮 sweep 的一个 CVE 类名额；它是往轮漏收的 10 月补录。`SANDBOX` 是因为这条链击穿的正是预览沙箱（CSP、不透明源、请求过滤器）这道边界；`CRED` 是因为载荷瞄准的是密钥和令牌。评 `high`：厂商评分 8.7，能从开发者机器上窃取凭据，但未见在野利用，且披露前已发布修复。可信度 `A`：研究者本人的披露，附厂商评分与修复版本，另有两家媒体独立报道。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | Noma Labs（Eli Ainhorn）：SneakPeek，Claude Code Desktop 的预览窗格如何外泄你的数据（2026-10-14） | <https://noma.security/noma-labs/sneakpeek-how-the-preview-pane-in-claude-code-desktop-can-exfiltrate-your-data> |
| 2 | CSO Online（Shweta Sharma）：Claude Code 的 256KB 盲区如何把开发者的机密放进预览窗格（2026-10-14） | <https://www.csoonline.com/article/4235139/how-claude-codes-256kb-blind-spot-put-developers-secrets-in-the-preview-pane.html> |
| 3 | Cybernews：Claude Code 的预览窗格可能泄露你的机密（2026-10-16；该站对普通请求返回 403，经文本阅读器阅读） | <https://cybernews.com/security/claude-code-preview-pane-secret-leak-flaw/> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-10-14`（原始：2026-10-14 Noma Labs 文章与 CSO Online 报道；2026-07-04 报告给 Anthropic；据 Noma，2026-08-17 在 Claude Desktop 1.30096.1 中修复；截至 2026-12-14 未发布 CVE 或公告，精度 `day`） |
| 性质 | 漏洞披露 `vulnerability` |
| 类型 | [`SANDBOX`](../../../../taxonomy/types.md#sandbox) [`CRED`](../../../../taxonomy/types.md#cred) |
| 评级 | **高** `high` |
| 可信度 | **A**——Noma 的披露附有 Anthropic 的评分和修复版本；CSO Online 与 Cybernews 独立报道 |
| 真实伤害 | 无——概念验证；未见在野利用 |
| AI 参与 | 已确认 `confirmed`——脆弱组件负责渲染 AI 编码 agent 读取的文件，攻击由请 agent 看一个文件触发 |
| 地区 | [全球](../../../../regions/global.md) |
| 档案 ID | `2026-10-14-sneakpeek-claude-code-desktop-preview-pane-exfiltration` |

<sub>**分类理由：** AI 编码 agent 预览沙箱中一个已披露的缺陷（`SANDBOX`），让 agent 被要求查看的文件能读取并发出开发者的密钥（`CRED`）。`vulnerability` 且 `real_harm: false`：披露前已修复，未见在野利用。评 `high`：厂商评分 8.7，且这条链只需要对 agent 提一个寻常请求，但没有在野迹象。可信度 `A` 针对研究者附有厂商评分与修复的披露。 分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [agent 基础设施暴露（INFRA）](../../../../topics/agent-infra.md)

**相关记录：**

- `2026-07-22` [SharedRoot：Claude Cowork 从 Linux VM 逃到 macOS 宿主](../2026-07/2026-07-22-sharedroot-claude-cowork-linux.md)<br>  <sub>Anthropic 桌面 agent 隔离上的又一个洞</sub>
- `2026-07-07` [GitLost：GitHub Agentic Workflows 泄露私有仓库](../2026-07/2026-07-07-gitlost-github-agentic-workflows.md)<br>  <sub>Noma Labs 更早针对编码 agent 的发现</sub>
- `2026-10-30` [SpyCloud：窃密软件开始收割 AI 编码工具的令牌与 API 密钥——WardenStealer 与 Aoki 盯上 Claude Code 与 Codex](2026-10-30-spycloud-ai-coding-tool-token-theft.md)<br>  <sub>同样的开发者密钥与编码工具令牌，已经是犯罪分子的目标</sub>

---

[← English original](../../../2026-10/2026-10-14-sneakpeek-claude-code-desktop-preview-pane-exfiltration.md) · [2026-10 index](../../../2026-10/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
