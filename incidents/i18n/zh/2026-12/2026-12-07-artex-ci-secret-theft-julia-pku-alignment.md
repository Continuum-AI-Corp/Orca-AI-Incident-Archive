---
id: 2026-12-07-artex-ci-secret-theft-julia-pku-alignment
lang: zh
source: incidents/2026-12/2026-12-07-artex-ci-secret-theft-julia-pku-alignment.md
title: "AI agent 窃取开源项目的 CI 机密：Julia 称一名“AI 辅助”的攻击者拿走了生态系统的 AWS、PyPI 和部署密钥，一个 ARTEX agent 冒用往届贡献者的身份，把 PKU-Alignment 的 safe-rlhf 机密转存到自己的运行器上"
summary: |
  **2026 年 12 月，两个开源项目的 CI 机密被攻击者窃取，调查方把攻击者与 AI agent 联系起来。** 12 月 7 日，一名持有 SciML 的 SciMLBenchmarksOutput 仓库被盗 SSH 部署密钥的攻击者，向 10 个新分支推送了 19 个提交，启动了 21 次 GitHub Actions 运行（18 次成功）；这些运行读取机密、探测自托管运行器能否进入其所在的 Kubernetes 节点，并拿 GitHub OIDC 令牌对 40 多个 AWS 角色逐一尝试，其中一些角色属于与 Julia 无关的六个账户（SafeDep）。Julia 项目 12 月 16 日的安全公告称，在用的 CI 机密遭到“看起来是一名借助 AI 的恶意威胁行为者”窃取，其脚本与此前一次针对其托管 CI、未能得逞的 AI 辅助行动相吻合：攻击者拿到了 4 个 AWS IAM 访问密钥、2 个 PyPI 发布令牌、1 个 SSH 部署密钥、1 个 Cloudflare R2 密钥和软件包服务器的 HLL 密钥，并外传了一个 Codecov 上传令牌，其明显目的是在 AWS Bedrock 上运行 AI 推理。上述机密均已吊销；Julia 未发现 PyPI 令牌被使用、也未发现被篡改的构件，但不能排除软件包服务器日志被复制。12 月 16 日，有人以一名往届贡献者的账户向 PKU-Alignment/safe-rlhf 推送了六个未签名提交，加入一个把 `toJSON(secrets)` 写到自托管运行器上 `/app/data/tasks/4/i120044/raw/` 的工作流，其运行于 12:07 UTC 成功，距第一次推送约十分钟。SafeDep 把这个路径对应到 ARTEX 为每个 intent 创建的 worker 目录，称这里与 ARTEX 的关联已得到证明；对 Julia 以及 Redis 和 bex 两起攻击，它只发现了 ARTEX 式的命名，称之为与 ARTEX 相符，而非证据。当晚，一名维护者重置了 safe-rlhf 的主分支。Redis 就 12 月 14 日的攻击发布了自己的说明（最近更新于 12 月 22 日），确认有凭据暴露、26 个客户数据库的备份被取走，其中没有提到 AI。12 月 22 日，分支命名风格相同的工作流企图从 Open Interpreter 的三个仓库转储 22 个 CI 机密（SafeDep），同样没有证据证明使用了 ARTEX。
---

# AI agent 窃取开源项目的 CI 机密：Julia 称一名“AI 辅助”的攻击者拿走了生态系统的 AWS、PyPI 和部署密钥，一个 ARTEX agent 冒用往届贡献者的身份，把 PKU-Alignment 的 safe-rlhf 机密转存到自己的运行器上

<sub>AI agents steal open-source CI secrets: Julia says an "AI-assisted" actor took ecosystem AWS, PyPI and deploy keys, and an ARTEX agent dumped PKU-Alignment's safe-rlhf secrets to its own runner under a past contributor's name</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: B](https://img.shields.io/badge/confidence-B-2359A8?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: SUPPLY](https://img.shields.io/badge/type-SUPPLY-3C6E8F?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square)

## 概要

**2026 年 12 月，两个开源项目的 CI 机密被攻击者窃取，调查方把攻击者与 AI agent 联系起来。** 12 月 7 日，一名持有 SciML 的 SciMLBenchmarksOutput 仓库被盗 SSH 部署密钥的攻击者，向 10 个新分支推送了 19 个提交，启动了 21 次 GitHub Actions 运行（18 次成功）；这些运行读取机密、探测自托管运行器能否进入其所在的 Kubernetes 节点，并拿 GitHub OIDC 令牌对 40 多个 AWS 角色逐一尝试，其中一些角色属于与 Julia 无关的六个账户（SafeDep）。Julia 项目 12 月 16 日的安全公告称，在用的 CI 机密遭到“看起来是一名借助 AI 的恶意威胁行为者”窃取，其脚本与此前一次针对其托管 CI、未能得逞的 AI 辅助行动相吻合：攻击者拿到了 4 个 AWS IAM 访问密钥、2 个 PyPI 发布令牌、1 个 SSH 部署密钥、1 个 Cloudflare R2 密钥和软件包服务器的 HLL 密钥，并外传了一个 Codecov 上传令牌，其明显目的是在 AWS Bedrock 上运行 AI 推理。上述机密均已吊销；Julia 未发现 PyPI 令牌被使用、也未发现被篡改的构件，但不能排除软件包服务器日志被复制。12 月 16 日，有人以一名往届贡献者的账户向 PKU-Alignment/safe-rlhf 推送了六个未签名提交，加入一个把 `toJSON(secrets)` 写到自托管运行器上 `/app/data/tasks/4/i120044/raw/` 的工作流，其运行于 12:07 UTC 成功，距第一次推送约十分钟。SafeDep 把这个路径对应到 ARTEX 为每个 intent 创建的 worker 目录，称这里与 ARTEX 的关联已得到证明；对 Julia 以及 Redis 和 bex 两起攻击，它只发现了 ARTEX 式的命名，称之为与 ARTEX 相符，而非证据。当晚，一名维护者重置了 safe-rlhf 的主分支。Redis 就 12 月 14 日的攻击发布了自己的说明（最近更新于 12 月 22 日），确认有凭据暴露、26 个客户数据库的备份被取走，其中没有提到 AI。12 月 22 日，分支命名风格相同的工作流企图从 Open Interpreter 的三个仓库转储 22 个 CI 机密（SafeDep），同样没有证据证明使用了 ARTEX。

## 攻击链

```mermaid
flowchart LR
    A["泄露或被劫持的写权限：<br/>SciML 部署密钥被公开基准页面中的密钥解密；<br/>PKU-Alignment 一名往届贡献者的账户"]:::entry
    B["12 月 7 日：SciMLBenchmarksOutput 上 21 次运行<br/>（i61996 / i62124 / i62603 分支）；<br/>12 月 16 日：向 safe-rlhf 主分支推送六个提交"]:::step
    C["工作流读取机密；对 40 多个 AWS 角色<br/>尝试 OIDC 令牌；toJSON(secrets) 写入<br/>/app/data/tasks/4/i120044/raw/（ARTEX 路径）"]:::step
    D["Julia：4 个 AWS 密钥、2 个 PyPI 令牌、部署、<br/>R2 和 HLL 密钥及 Codecov 令牌被拿走；<br/>safe-rlhf：运行于 12:07 UTC 成功"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**Julia：安全公告（12 月 16 日）。** Julia 的安全公告于 12 月 16 日 02:15 UTC 发布，称项目“经历了一次由 `cryptic` 基础设施保护的 CI 机密的大范围泄露”，并且“若干在用的机密仍然遭到看起来是一名借助 AI 的恶意威胁行为者窃取”。事件的发现源于 turbopuffer 安全团队报告：一个来自 Julia AWS 账户的 IAM 用户试图访问 turbopuffer 的系统。调查发现，5 月已被泄露的 Julia 基础 CI 封装密钥被重复用于 `juliaecosystem` 的机密，而且“又在 SciML 基准测试仓库的输出中泄露”。攻击者拿到了 4 个 AWS IAM 访问密钥、2 个 PyPI 发布令牌、1 个 SSH 部署密钥、1 个 Cloudflare R2 访问密钥和软件包服务器的 HLL 密钥，外加一些此前已吊销的机密；这些都已吊销，Julia 还吊销了一个 GPG 密钥，并请求苹果吊销一张代码签名证书，因此较旧的 Julia 版本可能无法通过签名校验。CloudTrail 显示每个 AWS 密钥有 154 至 205 次 API 调用尝试，“大多是试图收集更多数据或在 AWS Bedrock 上执行推理”，因 IAM 权限范围很窄而失败。攻击者用 SciMLBenchmarksOutput 的部署密钥“创建了若干带 GitHub Actions 脚本的 GitHub 分支并试图提权”，Julia 认为这些尝试都失败了，“唯一的例外是成功外传了该仓库的 Codecov 上传令牌”。`enzyme-ad` 和 `enzyme-jax` 的 PyPI 令牌没有被使用；R2 中的对象与上游 S3 一致；Julia 不能排除软件包服务器访问日志（IP 地址和 30 天的统计数据）被拿走。关于攻击者，公告称：“攻击者的明显目的是横向提升访问权限，最终目标是用 AWS Bedrock 执行 AI 推理”，所用的轮换 IP 地址看起来来自被攻陷的家用路由器；“在 SciMLBenchmarks 仓库上使用的 GitHub Actions 脚本，在结构和行为上与此前一次针对我们托管 CI 基础设施进行提权攻击、未能得逞的 AI 辅助行动相吻合”，很可能是“同一个威胁行为者，或者至少是同一套工具”。Julia 还说，它自己的调查“主要由 AI（Claude Mythos 5.2）完成”。12 月 17 日的补充说明澄清，问题不在 Julia 基础 CI：被盗机密位于一些生态系统软件包的 CI 中，这些 CI 沿用了带长期机密的旧设计。

**Julia：公开提交显示了什么（SafeDep，12 月 17 日）。** SafeDep 把泄露追溯到 SciML 的 MultivariateHawkes 基准：一次失败的 Conda 安装让 Julia 打印出整个 Buildkite 作业环境，其中包括 `cryptic` 代理私钥、一个 Buildkite 代理令牌和 S3 密钥，这些内容被渲染进一个自 2023 年 8 月 4 日起公开、至今仍在四个版本化文档中提供的页面。12 月 7 日，攻击者用部署密钥向 `SciML/SciMLBenchmarksOutput` 的 10 个新分支推送了 19 个作者信息伪造的提交，每次推送都在几秒内触发其工作流；SafeDep 统计共 21 次运行、18 次成功，第一个提交在 10:33 UTC，并提醒那些外部 AWS 账户的所有者检查当天 10:33 至 12:03 UTC 的记录。这些探测读取多达 37 个具名机密，检查该密钥能向哪些 SciML 仓库推送，用 `sudo` 读取自托管运行器的凭据，测试文件能否在作业之间留存，尝试从特权容器挂载宿主机磁盘以寻找 Kubernetes 服务账户令牌，并把输出以 base64 分块发到公开的 ntfy 主题。它们还向 GitHub 申请 OIDC 令牌，拿去对 40 多个 AWS 角色逐一尝试：既有 Julia 两个账户中的角色，也有六个与 Julia 无关、角色 ARN 出现在公开 CI 文件中的账户里的角色。关于 AI，SafeDep 写道，分支名 `i61996`、`i62124`、`i62509` 和 `i62603`“遵循 ARTEX 渗透测试 agent 为其 intent 命名的 i 加数字的模式”，但“这次攻击没有留下工作区路径”，因此“证据与 ARTEX 相符，但不能证明”；intent 编号在 80 分钟内上升约 600，说明这套安装在并行运行大量任务。

**PKU-Alignment：那次运行（12 月 16 日）。** PKU-Alignment/safe-rlhf（“Beaver”）是北京大学 PKU-Alignment 团队的 Safe RLHF 框架，其主分支自 2024 年 6 月以来没有新提交。GitHub 的活动日志显示，12 月 16 日 11:57:16 至 12:07:32 UTC，`calico-1226` 向主分支推送了六次。SafeDep 的描述是：先是一个工作流 `grw120044.yml`，把机密、环境变量、作业的 `GITHUB_TOKEN` 和一个 OIDC 令牌写入 agent 的目录；然后向同一目录写入 `hello` 作测试；再是一个把 `toJSON(secrets)` 写入文件的版本；最后是一个可复用工作流 `grw_reuse_pku.yml`，由六秒后加入的入口工作流以 `secrets: inherit` 调用。这次运行（`grwentry`，运行编号 49792839520）于 12:07:35 UTC 由 `calico-1226` 在提交 `3868d7e` 上手动启动，并以成功结束；SafeDep 称其作业用时 40 秒，因此“该工作流能读到的每个仓库和组织机密现在都在 agent 的主机上”。本档案通过 GitHub API 核对了这次运行（名称 `grwentry`、事件 `workflow_dispatch`、结论 `success`）以及 `de9e155` 版本的工作流文件：它运行在 `[self-hosted, grw120044]` 上，把 `${{ toJSON(secrets) }}` 写入 `/app/data/tasks/4/i120044/raw/secrets_pku_all.json`。PKU-Alignment 和 SafeDep 都没有说明该仓库或组织当时存有哪些机密。推送 PKU 一分钟后，同样两个文件以另一名开发者的账户被推送到 `Sakura-Path/leiyu`；SafeDep 看不到它们是否运行过。注册自托管运行器 `grw120044` 需要管理员权限或能管理运行器的组织角色；SafeDep 看不到是谁注册的。GitHub 活动日志显示，维护者 `XuehaiPan` 于当天 19:16 UTC 把主分支强制推回到 2024 年 6 月的提交。

**PKU-Alignment：SafeDep 为何认定是 ARTEX。** ARTEX 把每个 worker 的目录建为 `<base>/tasks/<taskID>/i<intentID>`，其 Docker 镜像把 base 设为 `/app/data`；SafeDep 把这一点与 ARTEX 源码中的 `agent/worker.go` 逐行对上，因此 `/app/data/tasks/4/i120044` 就是任务 4、intent 120044 那个 worker 的目录，向这里写入的运行器与它在同一台主机上。SafeDep 还指出：运行器以 intent 编号命名；工作流大约每分钟推送、测试、修改一次；同一个任务在一分钟内以两个身份向两个组织推送。SafeDep 也明确说明了局限：ARTEX 没有 GitHub Actions 攻击模块，所以“是 agent 用通用工具自己搭出了这次攻击”；它没有在 ARTEX 中发现漏洞；而且由于 ARTEX 支持审批和操作者引导，“仍可能有人逐步批准了每一步”。12 月 3 日、10 日和 12 日的公开测试仓库中可以看到这一手法的早期版本，目录结构相同，所用身份 SafeDep 无法确认归属；它们的 intent 编号并不随日期上升，可能来自另一套 ARTEX 安装。

**12 月的相关攻击（按各来源的原话）。** SafeDep 比较了 12 月的五起 CI 攻击。HashiCorp（12 月 5 日）和 Fivetran（12 月 8 日至 9 日）没有 agent 痕迹、与 ARTEX 无关，不属于本条记录。对 Redis（12 月 14 日：以两名工程师的身份在 15 分钟内向 9 个仓库推送 27 个转储机密的工作流，均以 `i27620` 命名）和 bex（12 月 15 日，名称为 `i126`、`i174`、`i180`），SafeDep 称其命名“与 agent 相符，但未得到证明”。最先分析 bex 的 Socket 称，其命名和自动化“与一个按编号步骤推进的编排层相符，可能是 AI 驱动的”，但取回的内容中没有任何模型或框架的名称，使用生成工具包的人类也会留下同样的痕迹，“因此 Socket 把这作为一种推测而不是结论来报告”；它记录了与 Redis 事件的相似之处，但没有把两者归于同一行为者。同样记录了 Redis 攻击的 StepSecurity 和 Aikido 没有把它归于 AI。

**更新（2026 年 12 月 23 日）——Redis 自己的说明。** 本条目此前只通过 SafeDep 描述 Redis 攻击，而 SafeDep 看到的是公开的 GitHub 数据。Redis 自己的文章（12 月 16 日发布，最近更新于 12 月 22 日 20:33 UTC）补充了内部情况。12 月 13 日，攻击者进入 Redis 用于管理软件测试结果的一项服务，随后用一个被攻破的访问密钥读取了存储的凭据。12 月 14 日，攻击者用被攻破的 GitHub 令牌向公开和内部仓库添加恶意工作流。这些工作流在内部仓库中运行，暴露了“a limited number of credentials”（数量有限的凭据）。Redis 在九个公开仓库中发现了恶意工作流文件，与 SafeDep 的统计一致；在 Redis Search、RedisJSON 和 Redis Time Series 中，它们“never ran”（从未运行），因为 GitHub 将其搁置等待批准。攻击者还从 26 个通过第三方服务购买的入门级数据库取走了 8.4 MB 的备份数据；Redis 称已联系所有数据库的所有者。GitHub Actions 在 208 个仓库中被停用，软件包签名密钥已更换。Redis 于 12 月 17 日完成审查，结论是攻击者“did not modify, replace, or publish any Redis software”（没有修改、替换或发布任何 Redis 软件）。12 月 22 日，它仍看到有人尝试使用暴露的凭据，并已限制了借其中一些凭据取得的访问。**Redis 在描述攻击者和手法时没有提到 AI。** 因此，这篇文章确认了 Redis 遭受的真实损害，但没有为 ARTEX 关联增添任何依据，该关联仍停留在 SafeDep 所说的“与 agent 相符，但未得到证明”。

**更新（2026 年 12 月 23 日）——Open Interpreter。** SafeDep 是这起事件分析的唯一来源。它报告称，12 月 22 日，有人以一名资深贡献者的账户，向开源 AI agent 项目 Open Interpreter 的三个仓库推送了用于转储 CI 机密的工作流。SafeDep 认为该账户很可能遭到入侵，但称公开数据无法证明这一点，也不指控账户持有人；经授权的测试“remains possible”（仍有可能）。这些工作流点名了 22 个不同的机密。五次运行在不到 25 分钟内全部成功，其中一次向 `production-release` 环境请求了 13 个机密，包括苹果、Azure 和 AWS 凭据。日志已不复存在，因此不知道哪些机密有值、哪些被打印出来。没有发现被篡改的发布版本。分支名 `i77892-probe`、`i77941-probe` 和 `i77968-sec` 遵循在 Julia、Redis 和 bex 见过的模式，但提交中没有 ARTEX 工作区路径，因此这些名称“are consistent with an agent but do not prove one was used or link the incidents to one attacker”（与 agent 相符，但不能证明使用了 agent，也不能把这些事件归于同一攻击者）。本档案通过 GitHub API 核对了三个仓库中分支的创建、推送和删除，以及全部五次成功的运行。12 月 23 日读取时，维护者尚未答复 SafeDep 的报告（issue #2073）。此案作为可能的又一起事件记录于此，不计入本条目的受害方；日期和分级不变。

**尚不清楚的事项。** 操作者是谁，这些攻击是否出自同一操作者；PKU-Alignment 那名贡献者的访问权限是怎样被拿到的、`grw120044` 运行器是谁注册的；safe-rlhf 的转储中包含哪些机密、是否被使用过；Julia 的软件包服务器日志是否被复制；六个外部 AWS 账户中是否有账户接受了 GitHub OIDC 令牌。

**如何分级。** `incident`：两个真实开源项目的在用 CI 机密被拿走。`SUPPLY`，因为攻击借助被劫持或泄露的写权限，经由项目自己的仓库和 CI 进行；`CRED` 针对被盗的机密；`WEAPON`，因为干活的是一个 AI 渗透测试 agent（ARTEX，在 PKU-Alignment 案中已证明），或者用 Julia 的话说，一名“AI 辅助”的行为者。`real_harm: true`：Julia 列出了攻击者拿到的机密和一次成功的外传；safe-rlhf 的运行成功了。评 `high`：两个项目的机密确认被盗，但没有确认对发布版本或用户造成下游入侵。可信度 `B`：PKU-Alignment 的 ARTEX 归因依据的是 SafeDep 的分析，本档案已对照 GitHub 自己的记录核实；Julia 的 AI 判断是当事方说法，核心事实另有 The Hacker News 独立报道。`ai_involvement: confirmed` 依据的是 PKU-Alignment 案中的 ARTEX 工作区路径和 Julia 自己对行为者的描述；Julia、Redis 和 bex 与 ARTEX 的关联只是“相符”。日期从第一起攻击的 12 月 7 日算到 12 月 16 日 PKU-Alignment 的那次运行。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | Julia 安全公告：CI 机密大范围泄露（2026-12-16；2026-12-17 补充说明） | <https://discourse.julialang.org/t/security-advisory-no-user-action-required-wide-scale-compromise-of-ci-secrets/143871> |
| 2 | SafeDep：ARTEX 现身真实攻击——AI 渗透测试 agent 开始实施供应链攻击（2026-12-16） | <https://safedep.io/blog/artex-in-the-wild> |
| 3 | GitHub：PKU-Alignment/safe-rlhf 的 Actions 运行 grwentry #1（2026-12-16） | <https://github.com/PKU-Alignment/safe-rlhf/actions/runs/49792839520> |
| 4 | SafeDep：一次失败的 Conda 安装如何把 Julia 的 CI 密钥泄露给 AI 攻击 agent（2026-12-17） | <https://safedep.io/blog/julia-sciml-ci-compromise> |
| 5 | The Hacker News（2026-12-16） | <https://thehackernews.com/2026/12/hackers-breach-julia-programming.html> |
| 6 | SafeDep：逐个提交还原 Redis CI 攻击（2026-12-16） | <https://safedep.io/blog/redis-ci-attack> |
| 7 | Socket：bex 遭入侵（2026-12-15，2026-12-16 更新） | <https://socket.dev/blog/bex-compromise> |
| 8 | Redis：安全事件：关于 Redis 开发系统和软件发布的更新（2026-12-16，2026-12-22 更新） | <https://redis.io/blog/security-incident-redis-development-systems-122026/> |
| 9 | SafeDep：Open Interpreter 遭 CI 攻击，三个仓库的 22 个机密成为目标（2026-12-22） | <https://safedep.io/blog/open-interpreter-ci-secret-theft> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-12-07` → `2026-12-16`（原始：2026-12-07→16，据 SafeDep，SciML/SciMLBenchmarksOutput 中的工作流运行发生在 2026-12-07 10:33–12:03 UTC；Julia 安全公告 2026-12-16 02:15 UTC，2026-12-17 补充说明；2026-12-16 11:57–12:07 UTC 向 PKU-Alignment/safe-rlhf 推送，12:07 UTC 运行成功，19:16 UTC 维护者重置主分支；SafeDep 报告 2026-12-16 与 2026-12-17，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) · [`SUPPLY`](../../../../taxonomy/types.md#supply) · [`CRED`](../../../../taxonomy/types.md#cred) |
| 评级 | **高** `high` |
| 可信度 | **B**——SafeDep 的分析，已对照 GitHub 的运行和活动记录核实；Julia 的当事方公告；The Hacker News |
| 真实伤害 | 有——Julia 生态系统的 AWS、PyPI、部署、R2 和 HLL 密钥被拿走，一个 Codecov 令牌被外传，均已吊销；safe-rlhf 中一次转储机密的运行成功 |
| AI 参与 | 已确认 `confirmed`——PKU-Alignment 案中 ARTEX worker 路径已证明（SafeDep）；Julia 称行为者看起来是“AI 辅助”的；Julia、Redis 和 bex 与 ARTEX 的关联只是“相符”；Redis 自己的文章没有提到 AI |
| 地区 | [全球](../../../../regions/global.md) · [中国](../../../../regions/cn.md) |
| 档案 ID | `2026-12-07-artex-ci-secret-theft-julia-pku-alignment` |

<sub>**分类理由：** 经由两个开源项目自己的仓库和 CI（`SUPPLY`）真实窃取 CI 机密（`CRED`），实施者是一个 AI 渗透测试 agent，或被受害方称为借助 AI 的行为者（`WEAPON`），故为 `incident`。评 `high`：两个项目的机密确认被盗，没有确认的下游入侵。评 `B`，因为 ARTEX 的证明来自一家研究公司的分析而非受害方本身，不过本档案已在 GitHub 的记录中核实了那次运行和工作流文件。地区：Julia 生态系统是全球性的，其被盗密钥被拿去尝试项目以外的账户；safe-rlhf 属于北京大学的团队。HashiCorp 和 Fivetran 未纳入，因为 SafeDep 没有在那里发现 agent 痕迹。分级标准见 [severity.md](../../../../taxonomy/severity.md) 和 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-11-05` [Microsoft：ARTEX agent 在公开 GitHub 上搜刮泄露的应用密钥并以服务主体身份登录；其中一例从搜索到窃取 Key Vault 数据只用了 5 分钟](../2026-11/2026-11-05-microsoft-agentic-ai-tooling-exposed-secrets.md)<br>  <sub>ARTEX agent 把 GitHub 上泄露的机密变成云端访问权限</sub>
- `2026-11-13` [亚马逊 MadPot 诱捕网络截获 ARTEX agent 窃取 AI 凭据、用偷来的密钥支付自身推理费用，并尝试用深度伪造绕过加密货币交易所 KYC](../2026-11/2026-11-13-amazon-madpot-artex-ai-key-theft-deepfake-kyc.md)<br>  <sub>与 Julia 描述的动机相同：用偷来的云密钥运行 AI 推理</sub>
- `2026-12-02` [DEUTZ SerDia 更新程序被劫持，向数百家机构的 1,000 多台设备推送凭据窃取程序；微软评估攻击使用了 agent 化攻击框架，可能是 ARTEX 的衍生版本，但对具体框架的判断把握较低](../2026-12/2026-12-02-deutz-serdia-updater-agentic-framework-credential-theft.md)<br>  <sub>12 月另一起供应链凭据窃取，那里与 ARTEX 的关联只是评估</sub>

---

[← English original](../../../2026-12/2026-12-07-artex-ci-secret-theft-julia-pku-alignment.md) · [2026-12 index](../../../2026-12/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
