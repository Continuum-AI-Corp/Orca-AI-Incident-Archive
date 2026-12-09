---
id: 2026-07-09-ghostapproval-kuan-bian-ma-zhu
lang: zh
source: incidents/2026-07/2026-07-09-ghostapproval-kuan-bian-ma-zhu.md
title: "GhostApproval：6 款 AI 编码助手共有的审批绕过"
summary: |
  Wiz：影响 Amazon Q Developer、Claude Code、Augment、Cursor、Google Antigravity、Windsurf。恶意仓库的符号链接（CWE-61）未验证解析目标，可写入 `~/.ssh/authorized_keys`。**AI 内部推理已识别出危险目标，但确认对话框只显示原始文件名（CWE-451），同意变成走过场**；Windsurf 甚至在按钮出现前就写完了，Augment 无确认即越界读写。
  **厂商反应分歧（值得单独记录）**：AWS 编 CVE-2026-12958（language server 1.69.0）、Cursor 编 CVE-2026-50549（3.0）、Google 修 1.19.6；**Anthropic 认为用户既已在启动时信任目录并批准提示，不属现行威胁模型，不作为漏洞处理**，但称符号链接警告已在 **2026-02-05 的 v2.1.32** 出货（比 Wiz 提交报告早 9 天），现行版 2.1.173+ 会解析符号链接并在写入敏感文件前告警
  **更新（2026 年 12 月 1 日）**：AWS 公告 2026-206-AWS 披露 CVE-2026-137935，即 CVE-2026-12958 的不完整修复——自语言服务器 1.69.0 起，目标尚不存在、指向工作区外的符号链接仍被当作工作区内路径，agent 的文件工具可以不经审批提示在工作区外创建文件（1.74.0 修复）；以及 CVE-2026-137934，shell 工具的工作区检查可被符号链接绕过，只读命令无需审批即可读取工作区外的文件（1.81.0 修复）
---

# GhostApproval：6 款 AI 编码助手共有的审批绕过

<sub>GhostApproval: an approval bypass shared by six AI coding assistants</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: no](https://img.shields.io/badge/real_harm-no-7A868C?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: research](https://img.shields.io/badge/kind-research-48545A?style=flat-square) ![type: SANDBOX](https://img.shields.io/badge/type-SANDBOX-B08528?style=flat-square)

## 概要

Wiz：影响 Amazon Q Developer、Claude Code、Augment、Cursor、Google Antigravity、Windsurf。恶意仓库的符号链接（CWE-61）未验证解析目标，可写入 `~/.ssh/authorized_keys`。**AI 内部推理已识别出危险目标，但确认对话框只显示原始文件名（CWE-451），同意变成走过场**；Windsurf 甚至在按钮出现前就写完了，Augment 无确认即越界读写。

**厂商反应分歧（值得单独记录）**：AWS 编 CVE-2026-12958（language server 1.69.0）、Cursor 编 CVE-2026-50549（3.0）、Google 修 1.19.6；**Anthropic 认为用户既已在启动时信任目录并批准提示，不属现行威胁模型，不作为漏洞处理**，但称符号链接警告已在 **2026-02-05 的 v2.1.32** 出货（比 Wiz 提交报告早 9 天），现行版 2.1.173+ 会解析符号链接并在写入敏感文件前告警

**更新（2026 年 12 月 1 日）**：AWS 公告 2026-206-AWS 披露 CVE-2026-137935，即 CVE-2026-12958 的不完整修复——自语言服务器 1.69.0 起，目标尚不存在、指向工作区外的符号链接仍被当作工作区内路径，agent 的文件工具可以不经审批提示在工作区外创建文件（1.74.0 修复）；以及 CVE-2026-137934，shell 工具的工作区检查可被符号链接绕过，只读命令无需审批即可读取工作区外的文件（1.81.0 修复）

## 攻击链

```mermaid
flowchart LR
    E["评测 / 容器环境"]:::entry
    S0["残留的出网路径"]:::step
    I["逃逸到真实系统<br/><i>（实验室演示 · 无真实受害方）</i>"]:::impact
    E --> S0 --> I
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**更新（2026 年 12 月 9 日）——AWS 为 Amazon Q 补发的后续 CVE。** AWS 于 2026 年 6 月 23 日在公告 2026-047-AWS 中发布 CVE-2026-12958（“Language Servers for AWS 1.69.0 之前版本缺少符号链接校验”），同时发布的还有同样由 Wiz 报告的工作区 MCP 自动执行漏洞 CVE-2026-12957（见相关条目）。2026 年 12 月 1 日，AWS 公告 2026-206-AWS（致谢 Kingsley Olukanni 和 zx (Jace)）又披露了 Language Servers for AWS 中的 5 个 CVE，其中两个就出在本条所述的边界检查上：

| CVE（公告） | 问题 | 受影响 → 修复 | CVSS 3.1 / 4.0 |
|---|---|---|---|
| CVE-2026-137935（GHSA-m5cv-9xgc-5v4v） | CVE-2026-12958 的不完整修复：agentic 聊天文件工具使用的工作区边界检查，把工作区内一个指向工作区外、目标尚不存在的符号链接当作工作区内路径，于是 agent 经该链接创建的文件可以落到工作区外，且不出现应有的审批提示。前提是目标文件尚不存在，且其父目录存在并可写 | 1.69.0 → 1.74.0 | 7.8 / 8.5 |
| CVE-2026-137934（GHSA-j73h-965f-wh4f） | shell 命令工具的工作区边界检查不解析符号链接，借助构造的符号链接，被该工具归为只读的命令无需审批即可读取工作区外的文件；被归为修改、破坏或联网的命令仍需审批，且读取结果返回到聊天中，并不直接交到攻击者手里 | 1.81.0 之前 → 1.81.0 | 5.5 / 6.7 |

两者都在语言服务器 1.81.0（`@aws/lsp-codewhisperer` 0.0.130）中修复；AWS 未提供临时缓解办法。公告中的另外三个 CVE（为 CVE-2026-12957 加上的 MCP 同意检查的两处不完整修复，以及代码审查工具中的命令注入）记在 Amazon Q MCP 自动执行条目中。CVE-2026-137935 与 CVE-2026-137934 都不在 CISA KEV 目录中（2026.12.08 版），也没有利用报告；本条的定级不变。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | Wiz | <https://www.wiz.io/blog/ghostapproval-a-trust-boundary-gap-in-ai-coding-assistants> |
| 2 | AWS 安全公告 2026-047-AWS：CVE-2026-12957 与 CVE-2026-12958（2026-06-23） | <https://aws.amazon.com/security/security-bulletins/2026-047-aws/> |
| 3 | AWS 安全公告 2026-206-AWS：CVE-2026-137931 至 CVE-2026-137935，含 CVE-2026-12958 的不完整修复（2026-12-01） | <https://aws.amazon.com/security/security-bulletins/2026-206-aws/> |
| 4 | Language Servers for AWS：GHSA-m5cv-9xgc-5v4v，CVE-2026-12958 的不完整修复（CVE-2026-137935，2026-12-01） | <https://github.com/Amazon-Q-Developer/language-servers/security/advisories/GHSA-m5cv-9xgc-5v4v> |
| 5 | Language Servers for AWS：GHSA-j73h-965f-wh4f，shell 命令工具经符号链接绕过工作区边界（CVE-2026-137934，2026-12-01） | <https://github.com/Amazon-Q-Developer/language-servers/security/advisories/GHSA-j73h-965f-wh4f> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-07-09`（原文：2026-07-09，精度 `day`） |
| 性质 | 研究演示 `research` |
| 类型 | [`SANDBOX`](../../../../taxonomy/types.md#sandbox) 沙箱逃逸 |
| 严重度 | **高** `high` |
| 可信度 | **A** — 一手来源（厂商 / 受害方 / 执法 / 官方报告） |
| 真实伤害 | 否 |
| AI 参与 | 已确认 `confirmed` |
| 地区 | [全球](../../../../regions/global.md) |
| 档案编号 | `2026-07-09-ghostapproval-kuan-bian-ma-zhu` |

<sub>**判定依据**：研究机构或厂商的受控演示，`real_harm: false`；收录是为了标记攻击面何时被公开。 判 `high`：真实损害范围有限，或属 CVSS 9+ 的严重缺陷，或是有重要意义的能力实证。 分级口径见 [taxonomy/severity.md](../../../../taxonomy/severity.md) 与 [taxonomy/confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关

**所属专题**：[前沿模型自主越界](../../../../topics/eval-escapes.md)

**同类条目**：

- `2026-07-01` [DuneSlide：Cursor 零点击沙箱逃逸](../../../2026-07/2026-07-01-duneslide-cursor-ling-dian-ji.md)<br>  <sub>DuneSlide: zero-click sandbox escape in Cursor</sub>
- `2026-07-01` [AWS Kiro：让它总结一个网页，就能拿到 RCE（CVE-2026-10591）](../../../2026-07/2026-07-01-aws-kiro-rce.md)<br>  <sub>AWS Kiro: ask it to summarise a web page, get RCE (CVE-2026-10591)</sub>
- `2026-07-20` [一周内 4 款编码 agent 爆 6 个沙箱逃逸](../../../2026-07/2026-07-20-agent-yi-nei-kuan-bian.md)<br>  <sub>Six sandbox escapes across four coding agents in one week</sub>
- `2026-07-22` [SharedRoot：Claude Cowork 从 Linux VM 逃到 macOS 宿主](../../../2026-07/2026-07-22-sharedroot-claude-cowork-linux.md)<br>  <sub>SharedRoot: Claude Cowork escapes a Linux VM onto the macOS host</sub>
- `2026-06-23` [Amazon Q Developer 会按所打开仓库里的配置启动 MCP 服务器，并把开发者的 AWS 凭据交给它（CVE-2026-12957）](../../../2026-06/2026-06-23-amazon-q-workspace-mcp-auto-execution-cve-2026-12957.md)<br>  <sub>AWS 6 月公告中的另一个 CVE，以及 12 月 1 日披露的同意检查绕过</sub>

---

[← English original](../../../2026-07/2026-07-09-ghostapproval-kuan-bian-ma-zhu.md) · [2026-07 index](../../../2026-07/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
