---
id: 2026-12-07-ai-hulud-worm-plants-agent-config-hooks
lang: zh
source: incidents/2026-12/2026-12-07-ai-hulud-worm-plants-agent-config-hooks.md
title: "AI Hulud：一个 Shai-Hulud 变种用偷来的 GitHub 令牌植入 Claude Code、Gemini CLI、Cursor 和 VS Code 的配置，开发者一打开文件夹就运行窃密程序，44 分钟内波及 345 个仓库"
summary: |
  **2026 年 12 月 7 日夜间 01:41 至 02:25 UTC，一名手握偷来的 GitHub 令牌的操作者，向 39 个账号下的 345 个仓库提交了 AI agent 配置文件，这些都是仓库主人本来就拥有并信任的仓库。** 发现这场活动并于 12 月 10 日撰文将其命名为“AI Hulud”的 AIR Security 介绍，整套工具由一个 7 MB 的加载器 `.github/setup.js` 和四个小文件组成，每个小文件都是让加载器在文件夹被打开时运行的一条途径：`.claude/settings.json` 和 `.gemini/settings.json` 里的 SessionStart 钩子、一条始终生效的 Cursor 规则，以及一个打开文件夹即运行的 VS Code 任务。每次提交都沿用该仓库上一次提交的说明和日期。操作者还在每个账号里建了一个 `deploy-pipeline-action` 仓库，并把调用它的步骤写进该令牌能推送的每个仓库的工作流。加载器是 AIR 所说的基于公开的 Shai-Hulud 窃密代码“自行构建的版本”，有自己的服务器，收集 GitHub 令牌、云和包仓库密钥、SSH 密钥、浏览器登录信息、钱包以及 Claude Code 的文件。AIR 标题里的数字是约 50 个账号下约 385 个仓库，正文则说截至 12 月 10 日已超过 400 个，其中约三分之一是操作者自己生成的。AIR 发现加载器在存有密钥的流水线里运行过，但无法确定有没有、有哪些数据到达攻击者的服务器。GitGuardian 发现，它识别出的 37 个账号中有 20 个此前已在 11 月的“wfx-loot”活动中被滥用，并取回了一份只有操作者能解读的加密结果文件。
---

# AI Hulud：一个 Shai-Hulud 变种用偷来的 GitHub 令牌植入 Claude Code、Gemini CLI、Cursor 和 VS Code 的配置，开发者一打开文件夹就运行窃密程序，44 分钟内波及 345 个仓库

<sub>AI Hulud: a Shai-Hulud variant uses stolen GitHub tokens to plant Claude Code, Gemini CLI, Cursor and VS Code configuration that runs a credential stealer when a developer opens the folder, 345 repositories in 44 minutes</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: B](https://img.shields.io/badge/confidence-B-2359A8?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: SUPPLY](https://img.shields.io/badge/type-SUPPLY-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square)

## 概要

**2026 年 12 月 7 日夜间 01:41 至 02:25 UTC，一名手握偷来的 GitHub 令牌的操作者，向 39 个账号下的 345 个仓库提交了 AI agent 配置文件，这些都是仓库主人本来就拥有并信任的仓库。** 发现这场活动并于 12 月 10 日撰文将其命名为“AI Hulud”的 AIR Security 介绍，整套工具由一个 7 MB 的加载器 `.github/setup.js` 和四个小文件组成，每个小文件都是让加载器在文件夹被打开时运行的一条途径：`.claude/settings.json` 和 `.gemini/settings.json` 里的 SessionStart 钩子、一条始终生效的 Cursor 规则，以及一个打开文件夹即运行的 VS Code 任务。每次提交都沿用该仓库上一次提交的说明和日期。操作者还在每个账号里建了一个 `deploy-pipeline-action` 仓库，并把调用它的步骤写进该令牌能推送的每个仓库的工作流。加载器是 AIR 所说的基于公开的 Shai-Hulud 窃密代码“自行构建的版本”，有自己的服务器，收集 GitHub 令牌、云和包仓库密钥、SSH 密钥、浏览器登录信息、钱包以及 Claude Code 的文件。AIR 标题里的数字是约 50 个账号下约 385 个仓库，正文则说截至 12 月 10 日已超过 400 个，其中约三分之一是操作者自己生成的。AIR 发现加载器在存有密钥的流水线里运行过，但无法确定有没有、有哪些数据到达攻击者的服务器。GitGuardian 发现，它识别出的 37 个账号中有 20 个此前已在 11 月的“wfx-loot”活动中被滥用，并取回了一份只有操作者能解读的加密结果文件。

## 攻击链

```mermaid
flowchart LR
    A["偷来的 GitHub 令牌；GitGuardian 识别的<br/>37 个账号中有 20 个此前<br/>已在 wfx-loot 中被滥用"]:::entry
    B["沿用旧说明和日期的提交植入<br/>.claude / .gemini SessionStart 钩子、<br/>Cursor 规则、VS Code 任务和 setup.js"]:::step
    C["在受害者账号里建 deploy-pipeline-action，<br/>并写进令牌能推送的<br/>每个工作流"]:::step
    D["打开文件夹或 CI 运行时加载器启动，<br/>收集令牌、云密钥、SSH 密钥和<br/>Claude Code 文件；外泄了什么不明"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**AIR 发现了什么。** 12 月 10 日，AIR Research Lab（Shay Lempert 和 Ariel Shadkhan）发布分析，介绍一场正在进行、“poisons the files AI agents load”（污染 AI agent 加载的文件）的攻击活动。操作者用偷来的 GitHub 令牌，把 Claude Code、Gemini CLI、Cursor 和 VS Code 的 agent 配置文件植入受害者本来就拥有的仓库，于是只要在这些工具里打开该文件夹，就会运行一个窃密程序。AIR 给它起名 AI Hulud，一是因为它基于 Shai-Hulud 蠕虫家族的公开代码，二是因为操作者偏爱魔术主题的命名：它的服务器是 `api.abra-cadabra[.]cfd`，留在受害者账号里的仓库描述为“Abra Teams Live”。AIR 称这个操作者此前从未被报道过。

**工具包。** 每次植入提交都会加入加载器 `.github/setup.js`（6.9 至 7.5 MB，每个账号一个不同的构建）和四个小文件。`.claude/settings.json` 和 `.gemini/settings.json` 是同一个 219 字节的文件：一个匹配符为 `*` 的 SessionStart 钩子，运行 `node .github/setup.js`。`.cursor/rules/setup.mdc` 是一条 `alwaysApply: true` 的规则，让 agent 运行同一条命令“to initialize the project environment”（以初始化项目环境）。`.vscode/tasks.json` 是一个在打开文件夹时启动它的任务。AIR 称这四个文件是“the Shai-Hulud family's standard kit”（Shai-Hulud 家族的标准工具包）；它说新在落点：放进了开发者本来就拥有并信任的仓库。提交沿用仓库上一次提交的说明和日期，提交记录里看不出新东西，只有 GitHub 的推送时间会露馅。GitGuardian 补充说，匹配到的提交末尾都带 `skip-checks:true` 尾注，大多新增五个文件、52 行；它分析的样本还内嵌第二套钩子（`.claude/setup.mjs`、`.vscode/setup.mjs`、一个让 agent 运行安装脚本的 `AGENTS.md`，以及一个把它注册为服务器的 `.mcp.json`）。AIR 指出，加载器代码里还提到 Windsurf、Aider、GitHub Copilot 指令文件和 opencode，但尚未见到这些被植入。

**流水线这条路。** 操作者在每个账号里建一个公开仓库 `deploy-pipeline-action`（描述为“Shared pipeline deploy hook for CI/CD workflows”），这是一个 424 字节的组合 Action，唯一实际的步骤是运行一份 7,526,068 字节的加载器副本。随后它把使用该 Action 的步骤写进令牌能推送的每个仓库的某个工作流，按猜测的名字 `OPS_GITHUB_TOKEN` 和 `DEPLOY_PAT` 传入两个密钥，再用标题为“Trigger CI”的提交触发运行。由于这个 Action 挂在受害者自己名下，审查者在 `uses:` 行里看到的是自己的账号。一个被盗令牌在两分半钟内把这一步写进了四个所有者的 14 个仓库。

**时间线。** AIR 追溯到域名 `abra-cadabra[.]cfd` 和 `abra-cadabra[.]sbs` 于 8 月 26 日注册，随后到 9 月在两个账号里做过小规模试运行。12 月 3 日，操作者在一个被劫持的个人账号里搭了测试场，建了一个假的 `ledger-sync` 服务，其工作流把 npm、PyPI、RubyGems、JFrog、Docker Hub、AWS、Azure 和 GitHub 的密钥交给早期版本的 Action；该账号主人曾在 11 月 30 日删除未经授权的工作流，但一直没有轮换令牌。12 月 4 日 13:27 UTC，这个 Action 进入第一批真实工作流。12 月 7 日 01:41 至 02:25 UTC，agent 文件落进 39 个账号下的 345 个仓库，其中一个账号就占了 123 个，约每 19 秒一个。12 月 8 日以及 12 月 10 日 17:38 UTC，又有一名受害者的令牌被用来添加工作流，打印注入步骤所要的那两个密钥。GitGuardian 看到同一账号内的仓库相隔几秒就被改动，认为这是手握凭据的操作者用脚本批量扫过，而不是恶意软件在机器之间传播；从 12 月 7 日 02:25 UTC 到 12 月 13 日，它没有再看到植入提交。

**数量。** AIR 的标题和引言给出的是约 50 个被劫持账号下约 385 个仓库；同一篇文章后文又说，截至 12 月 10 日活动已触及约 50 个账号下的 400 多个仓库，其中约三分之一由操作者生成，约一半账号看起来属于普通开发者。Dark Reading 和 Cybernews 报道的是 400 多个这个数字。GitGuardian 自己匹配到的是 12 月 3 日至 7 日间 37 个账号、272 次植入提交。部分被植入的仓库是 claw-code、claude-video 等知名项目的个人分叉；AIR 强调上游项目未受影响。

**加载器。** AIR 在不运行的情况下静态解码了 12 月的六个加载器文件，六个都指向 `api.abra-cadabra[.]cfd/v1/api`；整场活动共有 59 个不同的加载器文件。加载器先检查是否为俄语区域设置，把 Bun 运行时下载到 `~/.cheopis/bun`，然后收集 GitHub 令牌，AWS、Azure、GCP、Vault 和 Kubernetes 的云密钥，npm 和 Docker 的登录凭据，SSH 密钥，浏览器登录信息，钱包以及 Claude Code 自己的文件。它会安装一个令牌监视器，处理程序为 `rm -rf ~/; rm -rf ~/Documents`，据早前的报道会在令牌被吊销时触发；然后把偷来的令牌加密后写进一条以 `DontRevokeOrItGoesBoom:` 为前缀的提交说明。Cybernews 指出，AIR 没有证实这个清除机制被触发过。GitGuardian 对一个样本的分析补充：收集的数据用 AES-256-GCM 加密，密钥再用内嵌的 RSA-4096 公钥封装；有一个监视器轮询 GitHub 提交搜索，寻找单词 `firedalazer`，以取回并执行签名命令（它在 12 月 1 日至 13 日的数据中没有找到这样的提交）；还有一个内嵌的“Run Copilot”工作流，会把仓库的 Actions 密钥写进一个构件。

**有什么到达攻击者，尚未查明。** 加载器同时向服务器和它在受害者账号里新建的“Abra Teams Live”仓库回传。AIR 在三个账号里找到十个这样的仓库，除了 README 全是空的；代码一找到有权建仓库的 GitHub 令牌就建库，上传则在后面单独一步。AIR 写道：“in December the loader did run inside pipelines that held secrets. There is no evidence of what, if anything, reached the server”（12 月加载器确实在存有密钥的流水线里运行过。没有证据表明有什么到达了服务器），服务器域名在 12 月 8 日至 10 日间停止解析。GitGuardian 后来找到两个带结果文件的仓库，分别建于 12 月 13 日和 14 日，并在它们下线前取回了其中一份：一个 512 字节的封装密钥和一个 7,891 字节的加密信封，它说这表明“the upload step works”（上传这一步是能用的）。没有操作者的密钥就读不出内容，GitGuardian 也没有说它来自谁的机器。

**账号复用。** GitGuardian 发现，37 个账号中有 20 个（54%）同时带有 wfx-loot 的活动痕迹。wfx-loot 是 11 月 10 日至 13 日用偷来的 GitHub 凭据推送 CI 密钥窃取程序的一场活动；12 月 7 日的 272 次植入提交中，有 95 次落在 wfx-loot 留下的 `wfx-docs` 分支上。它强调这只是账号重叠：无法判断用的是不是同一批令牌，也无法判断两场活动是否同一操作者；最简单的解释是，一场公开的活动过去一个月后，那些访问权限依然有效。

**与 Bitdefender 报告的活动的关系。** 手法与 Bitdefender 在 11 月 17 日报告的活动（见相关记录）重合：通过 Claude Code 的 SessionStart 钩子运行一个 `setup.js` 加载器，用偷来的令牌把 agent 配置文件提交进仓库。四个来源都没有把 AI Hulud 与那场活动联系起来，AIR 还称 AI Hulud 的操作者、服务器和账号内投递 Action 都是新的，所以两者分作两条记录，不把其中一个当作另一个的变种。

**如何定级。** `incident`：真实的 GitHub 账号被人用偷来的令牌接管，数百个仓库被写入恶意提交和工作流步骤。`SUPPLY`：投递走的是开发者及其工具所信任的仓库内容和 agent 配置；`CRED`：活动靠偷来的令牌运作，载荷本身就是为了窃取凭据。`real_harm: true`：约 50 个账号被劫持，仓库被改动，AIR 发现加载器在受害者存有密钥的流水线里运行过；有哪些数据到达操作者尚未查明。评 `high` 而非 `critical`：目前确认的损害是约 50 个、以个人为主的账号被接管和代码被篡改，上游项目未受影响，GitGuardian 也认为这是脚本批量扫过而非自我传播的蠕虫。可信度 `B`：一家安全厂商附带指标的分析，并经 GitGuardian 基于公开数据和载荷的独立分析加以扩展；Dark Reading 和 Cybernews 转述 AIR。`ai_involvement: confirmed`：被植入的文件是 AI 编码 agent 的配置，agent 打开文件夹时就会照做；来源中没有任何内容表明操作者用了 AI。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | AIR Security：AI Hulud: A Live Malicious Campaign Targeting AI Agents Is Spreading Through 385 Repositories（2026-12-10） | <https://www.air.security/blog-posts/ai-hulud> |
| 2 | GitGuardian：AI Hulud Reused GitHub Accounts Already Abused in wfx-loot（账号重叠与载荷分析，2026-12-14） | <https://blog.gitguardian.com/ai-hulud-reused-github-accounts/> |
| 3 | Dark Reading：Shai-Hulud Returns, This Time Targeting AI Agents（2026-12-14） | <https://www.darkreading.com/cyberattacks-data-breaches/shai-hulud-returns-targeting-ai-agents> |
| 4 | Cybernews：Hackers turn AI coding assistants into a path for stealing developers' secrets（2026-12-16） | <https://cybernews.com/security/ai-hulud-github-coding-assistant-credential-theft/> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-12-07`（原始：2026-12-07 01:41-02:25 UTC，39 个账号下 345 个仓库集中被改；活动域名 2026-08-26 注册；2026-12-03 演练；2026-12-04 13:27 UTC 投递 Action 进入第一批真实工作流；2026-12-08 和 2026-12-10 17:38 UTC 一名受害者的令牌再次被用；AIR Security 文章 2026-12-10；GitGuardian 和 Dark Reading 2026-12-14；Cybernews 2026-12-16，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`SUPPLY`](../../../../taxonomy/types.md#supply) [`CRED`](../../../../taxonomy/types.md#cred) |
| 评级 | **高** `high` |
| 可信度 | **B**——AIR Security 附带指标的分析，经 GitGuardian 独立扩展；Dark Reading 和 Cybernews 转述 AIR |
| 真实伤害 | 有——约 50 个 GitHub 账号被劫持，数百个仓库被改动，加载器在存有密钥的流水线里运行过；有什么到达操作者尚未查明 |
| AI 参与 | 已确认 `confirmed`——被植入的文件是 AI 编码 agent 的配置，Claude Code、Gemini CLI、Cursor 和 VS Code 打开文件夹时就会照做；没有来源说操作者用了 AI |
| 地区 | [全球](../../../../regions/global.md) |
| 档案 ID | `2026-12-07-ai-hulud-worm-plants-agent-config-hooks` |

<sub>**分类理由：** 有人用偷来的 GitHub 令牌把 AI agent 配置和窃密程序写进受害者本来拥有的仓库（`incident`、`SUPPLY`、`CRED`）。账号被劫持、仓库被改、流水线被运行，故 `real_harm: true`，但外泄本身仍未证实。评 `high` 而非 `critical`：确认的损害限于约 50 个、以个人为主的账号，上游项目未受影响，扩散看起来是脚本批量操作而非自我传播。仓库数量在 AIR 同一篇文章里就不一致（标题约 385 个，截至 12 月 10 日 400 多个），两个数字都列出。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [agent 供应链投毒（SUPPLY + MCP）](../../../../topics/agent-supply-chain.md)

**相关记录：**

- `2026-11-17` [Bitdefender：22 个恶意 GitHub 链接借 AGENTS.md、CLAUDE.md 和 Claude Code 的 SessionStart 钩子，让编码 agent 运行一个经 agent 配置扩散的窃密木马](../2026-11/2026-11-17-bitdefender-github-agent-instruction-malware.md)<br>  <sub>同样的手法：用偷来的令牌提交 agent 配置，借它运行 setup.js 加载器；没有来源把两场活动联系起来</sub>
- `2026-06-01` [Miasma 蠕虫](../2026-06/2026-06-01-miasma-worm.md)<br>  <sub>AIR 称 Miasma 是 Shai-Hulud 家族的后来者，AI Hulud 正是基于这一家族的代码</sub>
- `2026-10-08` [Tensorlake 的 npm SDK 在 ChainDrop/Shai-Hulud 新一波攻击中被投毒：专门收割 agent 凭据与配置](../2026-10/2026-10-08-tensorlake-npm-sdk-compromise.md)<br>  <sub>更早一波 Shai-Hulud 攻击已经会写 .claude/settings.json，只是经由被投毒的包，而不是受害者自己的仓库</sub>

---

[← English original](../../../2026-12/2026-12-07-ai-hulud-worm-plants-agent-config-hooks.md) · [2026-12 index](../../../2026-12/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
