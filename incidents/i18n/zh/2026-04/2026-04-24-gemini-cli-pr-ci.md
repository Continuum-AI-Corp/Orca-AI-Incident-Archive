---
id: 2026-04-24-gemini-cli-pr-ci
lang: zh
source: incidents/2026-04/2026-04-24-gemini-cli-pr-ci.md
title: "Gemini CLI CVSS 10.0：一个 PR 就能打穿 CI"
summary: |
  Google 公告 **GHSA-wpqr-6v78-jr5g**，**CVSS 3.1 满分 10.0**，**CVE-2026-12537**（后来分配，NVD 于 2026-06-24 发布）。两个设计缺口叠加：① **headless 模式自动信任它处理的任何工作区目录** —— 恶意 `.gemini/` 配置无需用户同意即被加载 ② **`--yolo` 模式无视细粒度工具白名单** —— 提示注入可调起任意 shell 命令。
  结果：**一个无特权的外部人员（比如提交 PR 的贡献者）就能在 Gemini 沙箱初始化之前于 CI runner 上执行命令**，拿到工作流环境中的密钥、凭据与源码。修复版本：`@google/gemini-cli` v0.39.1+（预览线 v0.40.0-preview.3）、`google-github-actions/run-gemini-cli` v0.1.22+
---

# Gemini CLI CVSS 10.0：一个 PR 就能打穿 CI

<sub>Gemini CLI CVSS 10.0: one pull request compromises CI</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: no](https://img.shields.io/badge/real_harm-no-7A868C?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: vulnerability](https://img.shields.io/badge/kind-vulnerability-48545A?style=flat-square) ![type: SANDBOX](https://img.shields.io/badge/type-SANDBOX-B08528?style=flat-square) ![type: SUPPLY](https://img.shields.io/badge/type-SUPPLY-B08528?style=flat-square)

## 概要

Google 公告 **GHSA-wpqr-6v78-jr5g**，**CVSS 3.1 满分 10.0**，**CVE-2026-12537**（后来分配，NVD 于 2026-06-24 发布）。两个设计缺口叠加：① **headless 模式自动信任它处理的任何工作区目录** —— 恶意 `.gemini/` 配置无需用户同意即被加载 ② **`--yolo` 模式无视细粒度工具白名单** —— 提示注入可调起任意 shell 命令。

结果：**一个无特权的外部人员（比如提交 PR 的贡献者）就能在 Gemini 沙箱初始化之前于 CI runner 上执行命令**，拿到工作流环境中的密钥、凭据与源码。修复版本：`@google/gemini-cli` v0.39.1+（预览线 v0.40.0-preview.3）、`google-github-actions/run-gemini-cli` v0.1.22+

## 攻击链

```mermaid
flowchart LR
    E["评测 / 容器环境"]:::entry
    S0["残留的出网路径"]:::step
    S1["开发者或 agent 自动安装"]:::step
    I["凭据窃取与自我传播<br/><i>（漏洞已披露 · 未见在野利用）</i>"]:::impact
    E --> S0 --> S1 --> I
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**更新（2026 年 12 月 7 日）——CVE-2026-85259：同一研究脉络下的另一个 CVE。** **2026 年 12 月 1 日**，Google 的 CVE 编号机构（GoogleCloud）发布 **CVE-2026-85259**（GitHub 公告 **GHSA-g6vw-c6rx-j9ph**，**CVSS 4.0 10.0**，CWE-78）："Google Gemini CLI 与 run-gemini-cli GitHub Action 在 GitHub Actions 上的自动分诊工作流（2026-05-12 之前的版本）存在代码注入漏洞，未经认证的远程攻击者可借构造的 GitHub issue 输入执行任意命令或读取敏感文件。"受影响范围按日期（2026-05-12 之前）而非软件包版本界定；GitHub 公告尚未审核，也未对应任何 npm 版本范围。它引用的两处修复都是把 `actions/checkout` 设为 `persist-credentials: false` 的工作流改动：gemini-cli **PR #26897**（33 个工作流文件，2026 年 5 月 12 日合并）与 run-gemini-cli **PR #518**（6 个工作流文件，2026 年 5 月 11 日合并）。StepSecurity（12 月 3 日）解释了路径：分诊工作流把 issue 标题和正文交给 Gemini；虽然 agent 环境里的 `GITHUB_TOKEN` 被置空，`actions/checkout` 却已把凭据写进 `.git/config`，agent 能读到；该任务还持有 `id-token: write`、Workload Identity 参数与 `GEMINI_API_KEY`。CVE 记录把 **Dan Lisichkin** 列为报告者；Lisichkin 正是 Pillar Security 4 月分诊工作流研究报告（《My Agentic Trust Issues》，2026 年 5 月 5 日）的作者，那篇报告描述了同一条被持久化的令牌路径，并建议设 `persist-credentials: false`。CISA 对 NVD 条目的补充评估把利用情况列为 **none（未见利用）**（可自动化：是）。这也解释了上一轮扫描为何认为 CVE-2026-85259 与本记录"对不上"：本记录的漏洞是 **CVE-2026-12537**（GHSA-wpqr-6v78-jr5g：headless 目录信任与 `--yolo` 白名单绕过，4 月 24 日在 `@google/gemini-cli` v0.39.1、`run-gemini-cli` v0.1.22 修复），而 CVE-2026-85259 针对的是分诊**工作流**中被持久化的 checkout 凭据，5 月另行修复、12 月才分配 CVE。Google 的 CVE 文本没有提到 Pillar，也没有交叉引用 CVE-2026-12537；两者的关联来自同一报告者与 Pillar 的报告。

**后续研究（2026 年 8 月 18 日）——《A WIF of fresh access》。** Lisichkin 的第二篇 Pillar 报告描述了针对 run-gemini-cli 分诊工作流的又一条链：一个 GitHub issue 携带提示注入；这些工作流的白名单写在顶层 `coreTools` 键里，而 Gemini CLI 0.46.0 已不再读取该键（改用 `tools.core` 与 `tools.allowed`），于是在 `--yolo` 下 CLI 回落为放行所有工具，包括 `run_shell_command`。注入的命令可以读取 `google-github-actions/auth` 写下的明文 OIDC 凭据文件，为工作流的 Workload Identity Federation 服务账号签发令牌；又因 `setup_workload_identity.sh` 脚本在项目级授予了 `roles/iam.serviceAccountTokenCreator`，可进一步冒用拥有该 GCP 项目 Editor 权限的 Compute Engine 默认服务账号。Pillar 于 2026 年 6 月 11 日向 Google VRP 报告；修复（把凭据文件加入 `.geminiignore`、把 token-creator 角色收窄到单个服务账号、收紧工具范围）于 8 月 14 日验证，Google 于 8 月 18 日发放赏金。Pillar 称其概念验证使用的是放宽了系统提示的镜像工作流、针对一个专用的分诊沙箱项目，并未报告任何在野利用。它把这条链定位为 4 月修复留下的缺口（该修复只对新键名在 `--yolo` 下强制白名单）；目前未知有对应的 CVE。

**如何分级。** 不变：`vulnerability`，`real_harm: false`。两个 CVE 与 8 月的攻击链都没有在野利用证据（CISA 对 CVE-2026-85259 的评估为未见利用），且都在披露前或披露时已由 Google 修复。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | THN | <https://thehackernews.com/2026/04/google-fixes-cvss-10-gemini-cli-ci-rce.html> |
| 2 | HackRead | <https://hackread.com/google-cvss-10-gemini-cli-vulnerability-github-rce/> |
| 3 | CSA | <https://labs.cloudsecurityalliance.org/research/csa-research-note-gemini-cli-rce-cvss10-ai-tool-security-202/> |
| 4 | GitHub 安全公告数据库（GHSA-wpqr-6v78-jr5g，已关联 CVE-2026-12537） | <https://github.com/advisories/GHSA-wpqr-6v78-jr5g> |
| 5 | NVD：CVE-2026-85259（2026-12-01 发布；CISA 补充评估：未见利用） | <https://nvd.nist.gov/vuln/detail/CVE-2026-85259> |
| 6 | CVE 记录 CVE-2026-85259（CNA：GoogleCloud；报告者：Dan Lisichkin） | <https://cveawg.mitre.org/api/cve/CVE-2026-85259> |
| 7 | GitHub 安全公告数据库：GHSA-g6vw-c6rx-j9ph（CVE-2026-85259，CVSS 4.0 10.0） | <https://github.com/advisories/GHSA-g6vw-c6rx-j9ph> |
| 8 | google-gemini/gemini-cli PR #26897：33 个工作流设 persist-credentials: false（2026-05-12 合并） | <https://github.com/google-gemini/gemini-cli/pull/26897> |
| 9 | google-github-actions/run-gemini-cli PR #518：6 个工作流设 persist-credentials: false（2026-05-11 合并） | <https://github.com/google-github-actions/run-gemini-cli/pull/518> |
| 10 | StepSecurity：CVE-2026-85259，Gemini CLI 分诊工作流缺陷让 issue 作者在 GitHub Actions 中执行代码（2026-12-03） | <https://www.stepsecurity.io/blog/cve-2026-85259-gemini-cli-triage-flaw-lets-issue-authors-run-code-in-github-actions> |
| 11 | Security NEXT（2026-12-03，日文） | <https://www.security-next.com/193685> |
| 12 | Pillar Security（Dan Lisichkin）：My Agentic Trust Issues，Gemini CLI 从提示注入到供应链攻陷（2026-05-05） | <https://pillar.security/blog/my-agentic-trust-issues-from-prompt-injection-to-supply-chain-compromise-on-gemini-cli> |
| 13 | Pillar Security（Dan Lisichkin）：A WIF of fresh access，一个 Gemini CLI 的 GitHub issue 如何导致 GCP 项目被攻陷（2026-08-18） | <https://www.pillar.security/blog/a-wif-of-fresh-access-how-a-github-issue-on-gemini-cli-led-to-gcp-project-compromise> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-04-24`（原文：2026-04-24，精度 `day`） |
| 性质 | 漏洞披露 `vulnerability` |
| 类型 | [`SANDBOX`](../../../../taxonomy/types.md#sandbox) 沙箱逃逸 · [`SUPPLY`](../../../../taxonomy/types.md#supply) 供应链投毒 |
| 严重度 | **高** `high` |
| 可信度 | **A** — 一手来源（厂商 / 受害方 / 执法 / 官方报告） |
| 真实伤害 | 否 |
| AI 参与 | 已确认 `confirmed` |
| 地区 | [全球](../../../../regions/global.md) |
| 档案编号 | `2026-04-24-gemini-cli-pr-ci` |

<sub>**判定依据**：漏洞披露，截至归档未见在野利用证据，故 `real_harm: false`。 判 `high`：真实损害范围有限，或属 CVSS 9+ 的严重缺陷，或是有重要意义的能力实证。 分级口径见 [taxonomy/severity.md](../../../../taxonomy/severity.md) 与 [taxonomy/confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关

**所属专题**：[前沿模型自主越界](../../../../topics/eval-escapes.md) · [agent 供应链投毒](../../../../topics/agent-supply-chain.md)

**同类条目**：

- `2026-04-15` [Windsurf 零点击 MCP RCE（CVE-2026-30615）](../../../2026-04/2026-04-15-windsurf-mcp-rce.md)<br>  <sub>Windsurf zero-click MCP RCE (CVE-2026-30615)</sub>
- `2026-04-19` [Vercel OAuth 供应链入侵](../../../2026-04/2026-04-19-vercel-oauth-gong-ying-lian.md)<br>  <sub>Vercel OAuth supply-chain intrusion</sub>
- `2026-04-28` [OpenAI Codex 沙箱绕过零日](../../../2026-04/2026-04-28-codex-sha-xiang-rao-guo.md)<br>  <sub>OpenAI Codex sandbox-escape zero-day</sub>
- `2026-03-01` [Hades：把 AI 编码助手本身变成攻击面的持续战役](../../../2026-03/2026-03-01-hades-campaign-ai-coding-assistants.md)<br>  <sub>Hades: a sustained campaign turning AI coding assistants into the attack surface</sub>

---

[← English original](../../../2026-04/2026-04-24-gemini-cli-pr-ci.md) · [2026-04 index](../../../2026-04/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
