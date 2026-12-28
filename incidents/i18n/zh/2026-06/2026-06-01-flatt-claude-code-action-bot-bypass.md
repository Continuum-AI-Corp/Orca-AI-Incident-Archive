---
id: 2026-06-01-flatt-claude-code-action-bot-bypass
lang: zh
source: incidents/2026-06/2026-06-01-flatt-claude-code-action-bot-bypass.md
title: "一条 GitHub issue 就可能接管使用 Anthropic Claude Code GitHub Action 的仓库：其权限检查信任任何以 [bot] 结尾的触发者"
summary: |
  **2026 年 6 月 1 日，GMO Flatt Security 的 RyotaK 公开说明，外部人员如何从一条 GitHub issue 入手，接管运行 Anthropic Claude Code GitHub Action 的公开仓库。** 该 Action 的权限检查会放行任何名称以 `[bot]` 结尾的触发者，而任何人都能注册一个 GitHub App，并用它在公开仓库中开 issue。agent 模式缺少第二道检查，issue 中的提示注入可以让 Claude 读取工作流的环境变量，再写回该 issue。其中包括可以换取 Claude GitHub App 令牌的凭据，该令牌对仓库有写权限。Anthropic 自己的 Action 仓库也运行着类似的工作流，因此下游用户同样在波及范围内。Anthropic 在 1 月 12 日收到报告后四天内修复了绕过；RyotaK 称 v1.0.94 包含全部修复。这一攻击只在 RyotaK 自己的测试仓库中演示过，但 Flatt 称，相关错误配置的变体已在野外被利用。12 月 16 日，Anthropic 就该 Action 发布了另一份公告 GHSA-3p87-cmgv-85j2，没有说明两者是否有关。
---

# 一条 GitHub issue 就可能接管使用 Anthropic Claude Code GitHub Action 的仓库：其权限检查信任任何以 [bot] 结尾的触发者

<sub>One GitHub issue could take over repositories running Anthropic's Claude Code GitHub Action: its permission check trusted any actor name ending in [bot]</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: no](https://img.shields.io/badge/real_harm-no-7A868C?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: vulnerability](https://img.shields.io/badge/kind-vulnerability-48545A?style=flat-square) ![type: IPI](https://img.shields.io/badge/type-IPI-B08528?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square) ![type: SUPPLY](https://img.shields.io/badge/type-SUPPLY-8F6A3C?style=flat-square)

## 概要

**2026 年 6 月 1 日，GMO Flatt Security 的 RyotaK 公开说明，外部人员如何从一条 GitHub issue 入手，接管运行 Anthropic Claude Code GitHub Action 的公开仓库。** 该 Action 的权限检查会放行任何名称以 `[bot]` 结尾的触发者，而任何人都能注册一个 GitHub App，并用它在公开仓库中开 issue。agent 模式缺少第二道检查，issue 中的提示注入可以让 Claude 读取工作流的环境变量，再写回该 issue。其中包括可以换取 Claude GitHub App 令牌的凭据，该令牌对仓库有写权限。Anthropic 自己的 Action 仓库也运行着类似的工作流，因此下游用户同样在波及范围内。Anthropic 在 1 月 12 日收到报告后四天内修复了绕过；RyotaK 称 v1.0.94 包含全部修复。这一攻击只在 RyotaK 自己的测试仓库中演示过，但 Flatt 称，相关错误配置的变体已在野外被利用。12 月 16 日，Anthropic 就该 Action 发布了另一份公告 GHSA-3p87-cmgv-85j2，没有说明两者是否有关。

## 攻击链

```mermaid
flowchart LR
    A["攻击者注册一个 GitHub App，<br/>用它在公开仓库中开 issue"]:::entry
    B["Action 的权限检查放行<br/>任何以 [bot] 结尾的触发者；<br/>agent 模式没有第二道检查"]:::step
    C["注入的文字让 Claude 读取<br/>/proc/self/environ，<br/>并把内容写回 issue"]:::step
    D["用 OIDC 凭据换得对仓库<br/>有写权限的令牌<br/><i>（仅在测试仓库中演示）</i>"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**权限检查。** Anthropic 的 `claude-code-action` 在 GitHub 工作流中运行 Claude Code，例如分诊 issue 或审查 PR。它的 GitHub App 默认可以读写代码、issue、PR 和工作流文件，因此按设计只有对仓库有写权限的用户才能触发。RyotaK 发现，负责这条规则的函数 `checkWritePermissions` 对任何名称以 `[bot]` 结尾的触发者都返回 true。而 GitHub App 可以在任何公开仓库中开 issue 和 PR，即使它没有安装在那里。由 `@claude` 提及触发的 tag 模式还会核实触发者是真人；由预设提示词触发的 agent 模式则没有这一步。

**从 issue 到写权限。** RyotaK 以 `anthropics/claude-code` 的 issue 分诊工作流为例。一段伪装成报错信息的 issue 正文，让 Claude 执行了藏在其中的命令，读取 `/proc/self/environ`，再用工作流允许的 GitHub 工具把内容写回去。RyotaK 说明，Claude Code 会拦截对该文件的简单读取，而且仅凭公开的那段文字并不能稳定奏效。其中最有价值的是用来申请 OIDC 令牌的两个值，Anthropic 的服务器会用 OIDC 令牌换发 Claude GitHub App 令牌，后者可以写入代码、issue 和工作流。由于 `claude-code-action` 自己也运行着类似的工作流，RyotaK 认为攻击者本可以改动该 Action 的源代码，从而触及每一个使用它的仓库。

**第二条路径。** Anthropic 的分诊示例工作流设置了 `allowed_non_write_users: "*"`，允许任何人触发；其文档早已注明该选项有风险。Claude 的任务总结随后会显示在工作流运行的公开页面上，令牌可能由此泄露。攻击者拿到这个令牌后，可以在可信用户的 issue 已触发主工作流、而 Claude 尚未读取之前改动它。RyotaK 称，许多仓库从示例中继承了这一设置。

**修复与评级。** RyotaK 于 2026 年 1 月 12 日报告绕过，1 月 17 日报告错误配置，并称绕过于 1 月 16 日修复。对应的提交日期为 1 月 15 日，它在 agent 模式中加入了真人检查；提交说明给出的理由是自动触发的重复运行，没有提到安全报告。2 月至 4 月的后续几轮改动默认关闭了运行总结，限制了 `gh` 命令，清除了子进程环境中的机密，并让 Action 忽略触发之后被编辑过的 issue 和评论。RyotaK 给出的包含修复的版本是 4 月 13 日发布的 v1.0.94。Anthropic 按 CVSS 4.0 把这些发现评为 7.8，并支付了 3,800 美元外加 1,000 美元奖金。

**是否被利用？** RyotaK 写道：“I didn't compromise any of Anthropic's repositories during my research. All findings were validated in my own test repositories”（研究期间我没有入侵 Anthropic 的任何仓库，所有发现都在我自己的测试仓库中验证）。The Hacker News 称，“no public sign”（没有公开迹象）表明经由 Anthropic 自己的 Action 的这条路径被用于攻击真实目标。不过 Flatt 的文章也写道，“Variants of the misconfiguration issues described in this article were actively exploited in the wild before this article was published.”（本文所述错误配置问题的变体在本文发表前已在野外被积极利用。）其时间线指向 2 月针对 Cline 的攻击，本档案对此另有记录。

**同一 Action 后来的发现。** 6 月 5 日，微软说明了环境清理的一处缺口：清理覆盖了 Bash，但 Claude 的 Read 工具仍能打开 `/proc/self/environ` 并返回 Anthropic API 密钥。微软于 4 月 29 日报告此事，称 5 月 5 日的 Claude Code 2.1.128 已修复。12 月 16 日，Anthropic 针对 1.0.298 之前的版本发布了评级为 high 的 GHSA-3p87-cmgv-85j2：“An attacker without write access to the repository may be able to run commands in a workflow's job or access its credentials.”（对仓库没有写权限的攻击者，可能得以在工作流的作业中运行命令或访问其凭据。）公告建议曾用受影响版本处理不受信任内容的用户考虑轮换机密，并称 `@beta` 和 `@v0` 标签没有这些修复。公告没有给出成因、CVE 或致谢，因此本条目不把它当作同一个缺陷。

**编号。** 本条目不列 CVE。[云安全联盟（CSA）的一份研究说明](https://labs.cloudsecurityalliance.org/research/csa-research-note-claude-code-github-action-prompt-injection/)给这条攻击链标了一个 CVE，但[该 CVE 的公告](https://github.com/advisories/GHSA-xq4m-mc3c-vvg3)描述的是 2025 年 12 月公布的另一个 Claude Code 缺陷，出在 shell 命令的解析上。本档案于 2026 年 12 月 28 日核对时，该 Action 仓库发布的两份公告都没有描述这一绕过。

**如何分级。** `IPI`：指令藏在 issue 中；`CRED`：工作流凭据被窃取；`SUPPLY`：该 Action 自己的仓库也暴露在外。评 `high`：单凭厂商的 7.8 分达不到这一级，但研究演示了从一条公开 issue 到写权限的路径，而且对象是其他项目会自动运行的 Action。`real_harm: false`，因为这条路径目前只见于测试仓库。可信度 `A`：有发现者的完整报告，核心修复也可以在 Anthropic 的公开代码中看到。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | GMO Flatt Security（RyotaK）：毒化 Claude Code：一条 GitHub issue 攻破供应链（2026-06-01） | <https://flatt.tech/research/posts/poisoning-claude-code-one-github-issue-to-break-the-supply-chain/> |
| 2 | GitHub：anthropics/claude-code-action 提交 1bbc9e7，在 agent 模式中加入真人检查（2026-01-15） | <https://github.com/anthropics/claude-code-action/commit/1bbc9e7ff7d48e1299f7fa9698273d248e0cafea> |
| 3 | The Hacker News：Claude Code GitHub Action 缺陷让一条恶意 issue 即可劫持仓库（2026-06-04） | <https://thehackernews.com/2026/06/claude-code-github-action-flaw-let-one.html> |
| 4 | TNW：一条 GitHub issue 本可劫持 Anthropic 自己的 Claude Code Action（2026-06-04） | <https://thenextweb.com/news/claude-code-github-action-prompt-injection-flaw> |
| 5 | iThome（台湾）：Anthropic 修补 Claude Code Actions 权限绕过，降低令牌外泄风险（2026-06-03） | <https://www.ithome.com.tw/news/176319> |
| 6 | 微软：agent 时代的 CI/CD 安全：Claude Code GitHub Action 案例（2026-06-05） | <https://www.microsoft.com/en-us/security/blog/2026/06/05/securing-ci-cd-in-agentic-world-claude-code-github-action-case/> |
| 7 | Anthropic：GHSA-3p87-cmgv-85j2，Claude Code Action 处理不受信任内容的多个问题（2026-12-16） | <https://github.com/anthropics/claude-code-action/security/advisories/GHSA-3p87-cmgv-85j2> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-06-01`（原始：Flatt 发表日；2026-01-12 报告给 Anthropic，2026-01-16 修复绕过；2026-12-16 另发公告 GHSA-3p87-cmgv-85j2，精度 `day`） |
| 性质 | 漏洞披露 `vulnerability` |
| 类型 | [`IPI`](../../../../taxonomy/types.md#ipi) · [`CRED`](../../../../taxonomy/types.md#cred) · [`SUPPLY`](../../../../taxonomy/types.md#supply) |
| 评级 | **高** `high` |
| 可信度 | **A**——发现者的完整技术报告，核心修复可在 Anthropic 的仓库中看到；The Hacker News、TNW 和 iThome 报道了相同事实，主要依据该文 |
| 真实伤害 | 无——仅在研究者的测试仓库中演示；相关错误配置被利用的变体另有记录 |
| AI 参与 | 已确认 `confirmed`——攻击靠向工作流中运行的 Claude Code 注入指令实现 |
| 地区 | [全球](../../../../regions/global.md) |
| 档案 ID | `2026-06-01-flatt-claude-code-action-bot-bypass` |

<sub>**分类理由：** 这是一个已披露的缺陷，让不受信任的文字得以进入一个持有仓库凭据的编码 agent，故为 `vulnerability`，类型为 `IPI`、`CRED` 和 `SUPPLY`。这条路径没有已知受害者，故 `real_harm: false`。评 `high` 是因为演示了从一条公开 issue 到写权限的路径，并可能波及该 Action 的下游用户，而不是因为 CVSS 分数。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [agent 供应链投毒](../../../../topics/agent-supply-chain.md)

**相关记录：**

- `2026-02-09` [Clinejection](../2026-02/2026-02-09-clinejection.md)<br>  <sub>一次真实攻击，经由基于同一 Action 的 issue 分诊工作流</sub>
- `2026-04-01` [Comment and Control：一个 PR 标题就让 Anthropic 的 Claude Code Security Review 泄露 API 密钥，同样的模式在谷歌 Gemini CLI Action 和 GitHub Copilot Agent 上也奏效](../2026-04/2026-04-01-claude-code-github-action.md)<br>  <sub>同样的模式，出现在 Anthropic 的另一个 Action 以及谷歌和 GitHub 的 agent 中</sub>
- `2026-04-24` [Gemini CLI CVSS 10.0：一个 PR 就能打穿 CI](../2026-04/2026-04-24-gemini-cli-pr-ci.md)<br>  <sub>另一个编码 agent，其 CI 集成同样信任了外部输入</sub>

---

[← English original](../../../2026-06/2026-06-01-flatt-claude-code-action-bot-bypass.md) · [2026-06 index](../../../2026-06/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
