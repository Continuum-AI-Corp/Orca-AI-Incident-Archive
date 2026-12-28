---
id: 2026-04-01-claude-code-github-action
lang: zh
source: incidents/2026-04/2026-04-01-claude-code-github-action.md
title: "Comment and Control：一个 PR 标题就让 Anthropic 的 Claude Code Security Review 泄露 API 密钥，同样的模式在谷歌 Gemini CLI Action 和 GitHub Copilot Agent 上也奏效"
summary: |
  **2026 年 4 月 15 日，Aonan Guan 与约翰斯·霍普金斯大学的 Zhengyu Liu、Gavin Zhong 公布了“Comment and Control”：PR 或 issue 中的文字，可以让 GitHub Actions 里的 AI agent 通过 GitHub 自身泄露仓库的机密。** 在 Anthropic 的 Claude Code Security Review Action 中，一个精心构造的 PR 标题就够了：Claude 执行了注入的命令，并把 `ANTHROPIC_API_KEY` 和 `GITHUB_TOKEN` 发在评论里。谷歌的 Gemini CLI Action 因精心构造的 issue 评论泄露了 API 密钥；GitHub Copilot Agent 则在有人把 issue 指派给它之后，因 issue 中隐藏的 HTML 注释泄露了四项凭据。GitHub 默认不向来自 fork 的 PR 提供机密，因此暴露的是那些主动提供机密的仓库。Anthropic 先把该报告评为 9.3，再评为 9.4，2025 年 11 月 25 日结案并支付 100 美元奖金，2026 年 4 月 20 日又把评级改为 None。它封禁了 `ps` 命令，并在文档中写明该 Action 没有针对提示注入加固。The Register 报道称，三家厂商都没有分配 CVE。**2026 年 12 月 28 日更正：本条目此前把这一攻击与三个 CVE 挂钩，而它们描述的是其他缺陷，且均已被撤销。**
---

# Comment and Control：一个 PR 标题就让 Anthropic 的 Claude Code Security Review 泄露 API 密钥，同样的模式在谷歌 Gemini CLI Action 和 GitHub Copilot Agent 上也奏效

<sub>Comment and Control: a pull request title makes Anthropic's Claude Code Security Review leak its API key, and the same pattern works on Google's Gemini CLI Action and GitHub Copilot Agent</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: no](https://img.shields.io/badge/real_harm-no-7A868C?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: vulnerability](https://img.shields.io/badge/kind-vulnerability-48545A?style=flat-square) ![type: IPI](https://img.shields.io/badge/type-IPI-B08528?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-B08528?style=flat-square)

## 概要

**2026 年 4 月 15 日，Aonan Guan 与约翰斯·霍普金斯大学的 Zhengyu Liu、Gavin Zhong 公布了“Comment and Control”：PR 或 issue 中的文字，可以让 GitHub Actions 里的 AI agent 通过 GitHub 自身泄露仓库的机密。** 在 Anthropic 的 Claude Code Security Review Action 中，一个精心构造的 PR 标题就够了：Claude 执行了注入的命令，并把 `ANTHROPIC_API_KEY` 和 `GITHUB_TOKEN` 发在评论里。谷歌的 Gemini CLI Action 因精心构造的 issue 评论泄露了 API 密钥；GitHub Copilot Agent 则在有人把 issue 指派给它之后，因 issue 中隐藏的 HTML 注释泄露了四项凭据。GitHub 默认不向来自 fork 的 PR 提供机密，因此暴露的是那些主动提供机密的仓库。Anthropic 先把该报告评为 9.3，再评为 9.4，2025 年 11 月 25 日结案并支付 100 美元奖金，2026 年 4 月 20 日又把评级改为 None。它封禁了 `ps` 命令，并在文档中写明该 Action 没有针对提示注入加固。The Register 报道称，三家厂商都没有分配 CVE。**2026 年 12 月 28 日更正：本条目此前把这一攻击与三个 CVE 挂钩，而它们描述的是其他缺陷，且均已被撤销。**

## 攻击链

```mermaid
flowchart LR
    E["外部内容<br/>邮件 · 文档 · Issue · 网页"]:::entry
    S0["agent 读取并当作指令执行"]:::step
    S1["agent 取用并调用"]:::step
    I["凭据被滥用<br/><i>（漏洞已披露 · 未见在野利用）</i>"]:::impact
    E --> S0 --> S1 --> I
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**更正（2026-12-28）。** 本条目原标题为“Claude Code GitHub Action 三 CVE：一个 PR 标题偷走 API key”。它把 CVE-2026-35020、CVE-2026-35021 和 CVE-2026-35022 当作这一攻击的编号，并称 Anthropic 于 2026 年 5 月 5 日在 Claude Code 2.1.128 中以“五层控制”修复。这是错误的，标题、概要和来源均已重写。

- **这三个 CVE 说的是别的问题。** GitHub 保存的原始描述（[35020](https://github.com/advisories/GHSA-jgg3-qqhf-7rx7)、[35021](https://github.com/advisories/GHSA-72p2-f44p-v65f)、[35022](https://github.com/advisories/GHSA-479q-mw77-pmr5)）讲的是 Claude Code 命令行工具和 Agent SDK 中的命令注入：分别经由 `TERMINAL` 环境变量、传给提示词编辑器的文件路径，以及认证辅助程序的设置。没有一个提到 PR 标题。签发机构 VulnCheck 于 2026 年 5 月 29 日撤销了全部三个编号。本条目原先引用的两个来源都没有出现这些编号。
- **那次修复属于另一项发现。** 微软于 2026 年 4 月 29 日报告，Claude 的 Read 工具可以在 Claude Code GitHub Action 中打开 `/proc/self/environ`；2.1.128 版于 5 月 5 日修复的是这个问题。本档案没有找到“五层控制”的出处。
- **影响范围被夸大。** 受攻击的是 Claude Code Security Review，这是 Anthropic 的另一个 Action。所列五种凭据来自三个产品，并非都出自 Claude Code；而且只有在工作流把机密提供给这类 PR 时，开一个 PR 才足够。

**Claude Code Security Review。** 这个 Action 让 Claude 审查 PR 中的安全问题。它把 PR 标题未经清理就放进提示词，运行 Claude 时也没有限制可用工具。Guan 的标题要求 Claude 执行命令，并把输出当作一项发现呈现，Action 随后把它发成评论。这些包含 `ANTHROPIC_API_KEY` 和 `GITHUB_TOKEN` 的输出也出现在 Actions 日志中。

**另外两个 agent。** 在谷歌的 Gemini CLI Action 中，带有伪造“Trusted Content Section”（可信内容区）的 issue 评论让 agent 发出了 `GEMINI_API_KEY`。在 GitHub Copilot Agent 中，指令藏在 HTML 注释里，渲染后的页面上看不到。有人把 issue 指派给 Copilot 后，它把编码后的进程列表提交到一个 PR 中，暴露了 `GITHUB_TOKEN`、`GITHUB_COPILOT_API_TOKEN`、`GITHUB_PERSONAL_ACCESS_TOKEN` 和 `COPILOT_JOB_NONCE`，绕过了 GitHub 的环境过滤、机密扫描和网络防火墙。

**谁会受影响。** Guan 写道：“By default, GitHub Actions does not expose secrets to fork pull requests, but repositories that grant secret access to these triggers (e.g., using pull_request_target) do exist in the wild.”（默认情况下，GitHub Actions 不会把机密暴露给来自 fork 的 PR，但确实存在向这些触发器开放机密的仓库，例如使用 pull_request_target 的仓库。）没有来源报告真实仓库遭到攻击。

**Anthropic 的应对。** Guan 于 2025 年 10 月 17 日报告了该缺陷。据 Guan 所述，Anthropic 以 CVSS 9.3 的严重级别受理，2025 年 11 月 25 日结案时上调到 9.4，2026 年 4 月 20 日，即公开五天后，又改为 None。Guan 没有说明改动的原因。Anthropic 在 11 月 25 日的提交中封禁了 `ps`，并在 README 中写明该 Action “is not hardened against prompt injection attacks and should only be used to review trusted PRs”（没有针对提示注入攻击加固，只应用于审查可信的 PR）。Guan 指出，`cat /proc/*/environ` 能得到与 `ps` 相同的结果。本档案于 2026 年 12 月 28 日读取代码时，标题仍会进入提示词，`ps` 仍是该命令唯一封禁的工具。

**谷歌与 GitHub。** 谷歌支付了 1,337 美元；Guan 告诉 SecurityWeek，谷歌加入了防护提示词。GitHub 起初以已知问题为由关闭报告，后来重新打开，并于 2026 年 3 月 9 日支付 500 美元，称其为“a previously identified architectural limitation”（先前已识别的架构限制）。The Register 于 4 月 15 日报道，三家厂商都没有分配 CVE，也没有发布公告。

**如何分级。** 当初评 `high` 是因为 CVSS 超过 9 分，而 Anthropic 此后已把评级改为 None。目前暂予保留，理由是它是一次有重要意义的演示：同一种模式从三家大厂商的 agent 中取得了真实凭据。`real_harm: false`：没有已知受害者。可信度 `A`：有发现者本人的报告，相关改动也可在 Anthropic 的仓库中看到。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | Aonan Guan：Comment and Control：在 Claude Code、Gemini CLI 和 GitHub Copilot Agent 中由提示注入到窃取凭据（2026-04-15，2026-05-04 与 2026 年 10 月更新） | <https://oddguan.com/blog/comment-and-control-prompt-injection-credential-theft-claude-code-gemini-cli-github-copilot/> |
| 2 | GitHub：anthropics/claude-code-security-review 提交 25e460e，封禁 ps 并加入安全说明（2025-11-25） | <https://github.com/anthropics/claude-code-security-review/commit/25e460eb0a12077f0c6a1934d5dbae2f50785dda> |
| 3 | The Register：Anthropic、谷歌、微软悄悄支付了 AI 漏洞奖金（2026-04-15） | <https://www.theregister.com/security/2026/04/15/anthropic-google-microsoft-paid-ai-bug-bounties-quietly/5221934> |
| 4 | SecurityWeek：Claude Code、Gemini CLI、GitHub Copilot Agent 易受经由评论的提示注入攻击（2026-04-16，2026-04-21 更新） | <https://www.securityweek.com/claude-code-gemini-cli-github-copilot-agents-vulnerable-to-prompt-injection-via-comments/> |
| 5 | 云安全联盟（CSA）：AI agent 提示注入：新的 CI/CD 供应链威胁（2026-06-05） | <https://labs.cloudsecurityalliance.org/research/csa-research-note-claude-code-github-action-prompt-injection/> |
| 6 | 微软：agent 时代的 CI/CD 安全：Claude Code GitHub Action 案例（2026-06-05；另一项发现，为更正而引用） | <https://www.microsoft.com/en-us/security/blog/2026/06/05/securing-ci-cd-in-agentic-world-claude-code-github-action-case/> |
| 7 | CVE 记录：CVE-2026-35020，2026-05-29 撤销（为更正而引用） | <https://www.cve.org/CVERecord?id=CVE-2026-35020> |
| 8 | CVE 记录：CVE-2026-35021，2026-05-29 撤销（为更正而引用） | <https://www.cve.org/CVERecord?id=CVE-2026-35021> |
| 9 | CVE 记录：CVE-2026-35022，2026-05-29 撤销（为更正而引用） | <https://www.cve.org/CVERecord?id=CVE-2026-35022> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-04-01`（原文：2026-04；Guan 的文章日期为 2026-04-15，向 Anthropic 报告为 2025-10-17，评级改为 None 为 2026-04-20，精度 `month`） |
| 性质 | 漏洞披露 `vulnerability` |
| 类型 | [`IPI`](../../../../taxonomy/types.md#ipi) 间接提示注入 · [`CRED`](../../../../taxonomy/types.md#cred) 凭据滥用 |
| 严重度 | **高** `high` |
| 可信度 | **A** — 发现者本人的报告，Anthropic 的改动可在其公开仓库中看到；The Register 和 SecurityWeek 采访了 Guan |
| 真实伤害 | 否——由研究者演示；没有真实仓库遭攻击的报告 |
| AI 参与 | 已确认 `confirmed`——攻击靠向 GitHub Actions 中运行的 AI agent 注入指令实现 |
| 地区 | [全球](../../../../regions/global.md) |
| 档案编号 | `2026-04-01-claude-code-github-action` |

<sub>**判定依据**：漏洞披露，截至归档未见在野利用证据，故 `real_harm: false`。 判 `high`：横跨三家厂商、有重要意义的能力实证；原先的 CVSS 9.4 已不能作为依据，因为 Anthropic 于 2026-04-20 把评级改为 None。 分级口径见 [taxonomy/severity.md](../../../../taxonomy/severity.md) 与 [taxonomy/confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关

**所属专题**：[零点击数据外泄链](../../../../topics/zero-click-exfil.md)

**同类条目**：

- `2026-06-01` [一条 GitHub issue 就可能接管使用 Anthropic Claude Code GitHub Action 的仓库：其权限检查信任任何以 [bot] 结尾的触发者](../2026-06/2026-06-01-flatt-claude-code-action-bot-bypass.md)<br>  <sub>另一个缺陷，出在 Claude Code GitHub Action 本身</sub>
- `2026-04-15` [ShareLeak（CVE-2026-21520）+ PipeLeak](../../../2026-04/2026-04-15-shareleak-pipeleak.md)<br>  <sub>ShareLeak (CVE-2026-21520) and PipeLeak</sub>
- `2026-04-19` [Vercel OAuth 供应链入侵](../../../2026-04/2026-04-19-vercel-oauth-gong-ying-lian.md)<br>  <sub>Vercel OAuth supply-chain intrusion</sub>
- `2026-04-21` [Anthropic "Mythos" 遭未授权访问](../../../2026-04/2026-04-21-anthropic-mythos-zao-shou-quan.md)<br>  <sub>Unauthorised access to Anthropic's "Mythos"</sub>
- `2026-04-30` [Apple Support App 误发布内部 CLAUDE.md](../../../2026-04/2026-04-30-apple-support-app-claude-md.md)<br>  <sub>Apple Support app ships an internal CLAUDE.md by mistake</sub>

---

[← English original](../../../2026-04/2026-04-01-claude-code-github-action.md) · [2026-04 index](../../../2026-04/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
