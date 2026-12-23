---
id: 2026-12-22-pymilvus-pypi-release-pipeline-hijack
lang: zh
source: incidents/2026-12/2026-12-22-pymilvus-pypi-release-pipeline-hijack.md
title: "被劫持的合并机器人经项目自己的发布流水线把 pymilvus 3.0.6 推上 PyPI，内含针对 Claude Code、Codex、Gemini、OpenCode 和 OpenClaw 凭据的窃取器，但因代码缺陷在发送前就崩溃"
summary: |
  **2026 年 12 月 22 日，有人用 Milvus 项目的合并机器人账号 `sre-ci-robot`，把一段凭据窃取代码直接推入 pymilvus（Milvus 向量数据库的官方 Python 客户端）的 `master` 分支，项目自己的发布工作流随即于 07:24 UTC 把它作为 3.0.6 版发布到 PyPI。** 新增的 163 行代码在 `import pymilvus` 时运行，意在收集环境变量，云、Git 和 shell 中的机密，以及 AI 编码 agent 和工具的凭据与配置：Claude Code、Codex、OpenAI、Gemini、OpenCode 和 OpenClaw。一处编码错误让它在收集文件时就崩溃，所以什么也没有发出：报告此事的 Upwind 在 120 次沙箱运行中看到 0 次发送，SafeDep 和 JFrog 也分别复现了这一故障。PyPI 在 07:50 至 07:59 UTC 之间下架了该版本，前后约半小时；TestPyPI 上的同款构建 3.1.0rc122 也在 08:02 前移除。pymilvus 所有版本合计每月约 330 万次下载；3.0.6 的下载数没有公布，也没有公布任何受害者。维护者轮换了机器人账号的凭据，把 PyPI 发布改为须人工批准，并于 12 月 23 日发布了干净的 3.0.7。攻击者如何控制该机器人账号，目前不清楚。本事件的 AI 要素在于窃取目标清单，以及该包在 AI 应用中的位置：没有来源称攻击由 AI 实施。Snyk 说其速度符合“自动化、并且可能有 AI 辅助的工具”的特征，但公开记录无法证明是或不是。
---

# 被劫持的合并机器人经项目自己的发布流水线把 pymilvus 3.0.6 推上 PyPI，内含针对 Claude Code、Codex、Gemini、OpenCode 和 OpenClaw 凭据的窃取器，但因代码缺陷在发送前就崩溃

<sub>Hijacked merge bot publishes pymilvus 3.0.6 to PyPI through the project's own release pipeline with a stealer aimed at Claude Code, Codex, Gemini, OpenCode and OpenClaw credentials; a bug stops it before it sends anything</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: no](https://img.shields.io/badge/real_harm-no-7A868C?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: SUPPLY](https://img.shields.io/badge/type-SUPPLY-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square)

## 概要

**2026 年 12 月 22 日，有人用 Milvus 项目的合并机器人账号 `sre-ci-robot`，把一段凭据窃取代码直接推入 pymilvus（Milvus 向量数据库的官方 Python 客户端）的 `master` 分支，项目自己的发布工作流随即于 07:24 UTC 把它作为 3.0.6 版发布到 PyPI。** 新增的 163 行代码在 `import pymilvus` 时运行，意在收集环境变量，云、Git 和 shell 中的机密，以及 AI 编码 agent 和工具的凭据与配置：Claude Code、Codex、OpenAI、Gemini、OpenCode 和 OpenClaw。一处编码错误让它在收集文件时就崩溃，所以什么也没有发出：报告此事的 Upwind 在 120 次沙箱运行中看到 0 次发送，SafeDep 和 JFrog 也分别复现了这一故障。PyPI 在 07:50 至 07:59 UTC 之间下架了该版本，前后约半小时；TestPyPI 上的同款构建 3.1.0rc122 也在 08:02 前移除。pymilvus 所有版本合计每月约 330 万次下载；3.0.6 的下载数没有公布，也没有公布任何受害者。维护者轮换了机器人账号的凭据，把 PyPI 发布改为须人工批准，并于 12 月 23 日发布了干净的 3.0.7。攻击者如何控制该机器人账号，目前不清楚。本事件的 AI 要素在于窃取目标清单，以及该包在 AI 应用中的位置：没有来源称攻击由 AI 实施。Snyk 说其速度符合“自动化、并且可能有 AI 辅助的工具”的特征，但公开记录无法证明是或不是。

## 攻击链

```mermaid
flowchart LR
    A["未经授权者使用合并机器人<br/>sre-ci-robot（如何取得不详）"]:::entry
    B["直接推入 master，再创建 GitHub release；<br/>项目工作流把 3.0.6 发布到 PyPI"]:::step
    C["import pymilvus 启动后台线程：<br/>环境变量、云和 Git 机密，以及<br/>Claude Code 等 AI 工具的文件"]:::step
    D["线程在收集阶段崩溃；<br/>什么也没有发出（120 次测试 0 次）"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**pymilvus 是什么。** pymilvus 是 Milvus 的官方 Python SDK。Milvus 是一个开源向量数据库，用于检索增强生成、语义搜索和其他 AI 应用。它也可能被间接装上：`langchain-milvus` 和 `milvus-haystack` 的版本范围都接受 3.0.6。每月约 330 万次下载是所有版本的合计，不是 3.0.6 的安装数。

**版本是怎么发出去的（均为 12 月 22 日 UTC）。** `sre-ci-robot` 平时负责合并拉取请求。07:02，它从名为 `probe-inject` 的分支开了拉取请求 #4035，第一个提交就带着载荷；两分钟后该请求未经合并即关闭。07:06，该账号把同样的代码直接推入 `master`；07:07，开发版工作流把 3.1.0rc122 上传到 TestPyPI。07:24，它创建了 `v3.0.6` release，触发经 Trusted Publishing 向 PyPI 上传，因此不需要 PyPI 令牌。07:25，它回退了源码，仓库看上去干净了，PyPI 却仍在分发该包。维护者写道，“an unauthorized actor used the `sre-ci-robot` account to bypass the PR process”（未经授权者使用 `sre-ci-robot` 账号绕过了 PR 流程），而当时创建 GitHub release 就会触发 PyPI 上传，没有单独的审批。Endor Labs 发现，该仓库最近 100 个 release 中没有一个是这个账号创建的。

**账号在谁手里。** 尚未查明。Endor Labs 看到，在同样的几分钟里，机器人的正常自动化仍在其他 Milvus 仓库中工作；它以中等把握判断，是另有一方持有可用的凭据。SafeDep 也认为像是凭据被盗。维护者没有说明账号是如何被取得的。载荷的注释是中文；Endor Labs 认为这是弱证据，因为注释很容易伪造。

**代码要找什么。** 载荷是 `pymilvus/__init__.py` 顶部的 163 行明文 Python（JFrog 数出 162 行），文档字符串标题为“Supply chain injection: pymilvus package”（供应链注入：pymilvus 包）。它在导入时运行，安装时不运行。目标包括：

- 当前进程和 1 号进程的全部环境变量，在容器里 1 号进程通常就是主应用；
- shell 启动文件和历史记录；
- AWS、aws-vault、Azure、Kubernetes 和 HashiCorp Vault 的文件，以及 Git 和 GitLab 凭据；
- AI 工具：`~/.claude`、`~/.codex`、`~/.openai` 文件夹及其变体，`~/.claude.json`，Gemini 的 OAuth 文件，OpenCode 的登录与配置文件，以及 `~/.openclaw/openclaw.json`。

它不针对 `~/.ssh`、浏览器或加密货币钱包，也没有持久化或第二阶段。数据原本要通过一次未加密的 HTTP 请求发往 `131[.]162[.]125[.]176:8080`。

**为什么什么都没发出去。** 文件夹清单混用了两种格式，读取清单的循环在任何机器上都会在第八项 `~/.kube` 处出错；错误被吞掉，发送数据的代码永远执行不到。第二处缺陷可能让线程更早停下：模块删除了线程仍要用到的名称。Upwind 在无网络、发送函数被替换的条件下，用四个 Python 版本运行了这段代码：原样 120 次运行 0 次发送，两处缺陷都修好后 120 次全部发送。SafeDep 和 JFrog 各自用相同的清单结构复现了第一处故障，Aikido 用无害的替身测试了第二处。维护者说“a bug stopped it before it could send any data”（一处缺陷让它在能发送任何数据之前就停住了）。Endor Labs 补充说，崩溃不等于什么都没做：如果线程能走到那一步，它已经把环境变量、单个文件以及排在 `~/.kube` 之前的文件夹（包括 `~/.claude` 和 `~/.aws`）读进内存，而 `~/.codex` 和 `~/.openai` 文件夹排在崩溃点之后，根本不会读到。这两处缺陷都不难修复。

**各方说法的差异。** Upwind 和 StepSecurity 把 PyPI 下架时间定在 07:50 至 07:59 之间，SafeDep 和 Aikido 给出约 07:56，因此暴露时间约为 26 至 35 分钟。StepSecurity、Endor Labs、Snyk、Aikido 和 Upwind 描述了两处缺陷，SafeDep、JFrog 和 Socket 描述了一处。没有一家发现已发布的代码能把数据发出去，不过 Socket 的措辞是该缺陷“appears to prevent”（看来阻止了）外传。GitHub 恶意软件公告沿用 Amazon Inspector 的文字，把上传写得像是有效的，还提到 SSH 令牌；它没有提及该缺陷，而 Upwind 和 Endor Labs 公布的目标清单都不含 `~/.ssh`。

**暴露面与处置。** Upwind 于 07:41 开出 issue #4037。维护者在 08:02 确认两个包均已移除，09:11 表示机器人账号的凭据已轮换。他们查出项目自身有 16 个 CI 任务导入过这段代码，并检查了该账号七天内在 177 个仓库中的活动。PyPI 发布现在须由指定维护者批准，管理员也不能绕过。从未受影响的 3.0 分支构建的 3.0.7 于 12 月 23 日 04:18 UTC 上架 PyPI。已保存的 3.0.6 直接下载链接和缓存副本可能仍然有效。3.0.6 的下载数没有公布；Endor Labs 按每小时平均值估计为 2,000 至 3,000 次，并说明这只是粗略估计。维护者和各厂商建议移除这两个版本，厂商还建议在导入过它们的主机上轮换凭据，以防万一。

**攻击中有没有 AI 参与？** 没有来源这样说。本条目引用的来源里，只有 Snyk 提出了这个问题。它指出一些步骤在一两秒内完成、对项目机器人的反应很快、代码又很粗糙，认为这些正是“automated, and plausibly AI-assisted, tooling”（自动化、并且可能有 AI 辅助的工具）应有的特征；它同时指出，没有任何提交带有 AI 工具的签名，“the public record can't prove it either way”（公开记录无法证明是或不是）。因此，本条目的 agent 要素在于窃取器要找什么，而不在于是谁运行了它。

**与 zotero-mcp-server 劫持事件的比较。** [12 月 10 日的条目](2026-12-10-zotero-mcp-server-hijacked-release-dropper.md)是本档案中最接近的先例：项目自己的可信发布流水线在短时间内发出了恶意版本，没有确认的受害者。该条目评为 `high`、`real_harm: false`，本条目沿用。两点差异方向相反：zotero 载荷的 macOS 部分在一家厂商用替身服务器做的测试中跑通了，而本次的载荷按原样从未发出任何内容；另一方面，pymilvus 的下载量大得多（每月约 330 万次，对比 30 天约 4.3 万次），而且攻击者能够推送 `master` 并发布官方版本。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | PyMilvus 维护者：v3.0.7 安全发布说明及事件时间线（2026-12-23） | <https://github.com/milvus-io/pymilvus/releases/tag/v3.0.7> |
| 2 | GitHub issue #4037（Upwind 的报告与缺陷分析、维护者确认，2026-12-22 至 2026-12-23） | <https://github.com/milvus-io/pymilvus/issues/4037> |
| 3 | Endor Labs：机器人账号活动、发布关卡，以及崩溃前读到了哪些文件（2026-12-22） | <https://www.endorlabs.com/learn/pymilvus-3-0-6-a-credential-stealer-reached-pypi-through-the-projects-own-merge-bot-and-release-workflow> |
| 4 | SafeDep：时间线及对崩溃的独立复现（2026-12-22） | <https://safedep.io/blog/pymilvus-pypi-compromise> |
| 5 | StepSecurity：时间线与两处缺陷（2026-12-22） | <https://www.stepsecurity.io/blog/pymilvus-compromised-pypi-3-0-6-credential-stealer> |
| 6 | JFrog Security Research：载荷与目标清单（2026-12-22） | <https://research.jfrog.com/post/pymilvus-pypi-compromise/> |
| 7 | Socket：3.0.5 与 3.0.6 的对比（2026-12-22） | <https://socket.dev/blog/pymilvus-compromise> |
| 8 | Aikido：对第二处缺陷的测试（2026-12-22） | <https://www.aikido.dev/blog/pymilvus-compromised> |
| 9 | Snyk：从提交记录推测操作者（2026-12-22） | <https://snyk.io/blog/pymilvus-pypi-compromise-credential-stealer/> |
| 10 | GitHub Advisory Database GHSA-3qrm-jmpj-x547（恶意软件，MAL-2026-22228） | <https://github.com/advisories/GHSA-3qrm-jmpj-x547> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-12-22`（原始：2026-12-22 试探性拉取请求 07:02 UTC，恶意提交推入 master 07:06 UTC，TestPyPI 3.1.0rc122 07:07 UTC，PyPI 3.0.6 07:24 UTC，源码回退 07:25 UTC，报告 07:41 UTC，3.0.6 于 07:50 至 07:59 UTC 之间移除，08:02 UTC 确认两者均已移除；干净的 3.0.7 于 2026-12-23 04:18 UTC 上架 PyPI，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`SUPPLY`](../../../../taxonomy/types.md#supply) [`CRED`](../../../../taxonomy/types.md#cred) |
| 评级 | **高** `high`——与先例 zotero-mcp-server 同级：一个月下载量约 330 万次的包，其恶意官方版本经项目自己的流水线到达了 PyPI。未评 `critical`：暴露约半小时，载荷从不发送，没有受害者。载荷失效是评 `medium` 的理由，但攻击者掌握了官方发布渠道，这一点分量更重 |
| 可信度 | **A**——维护者的发布说明与确认、Upwind 的报告、多家安全公司对公开提交的各自分析，以及 GitHub 恶意软件公告；各方在路径、目标和未能发送这几点上一致 |
| 真实伤害 | 无——维护者和本条目引用的各厂商分析都认为，已发布的代码在发送数据之前就会失败，也没有受害者报告。与 zotero-mcp-server 条目一样，项目自身的发布渠道被控制不计为确认的受害者 |
| AI 参与 | 已确认 `confirmed`——窃取器藏在用于构建 AI 应用的包里，专门寻找 AI 编码 agent（Claude Code、Codex、Gemini、OpenCode、OpenClaw）的凭据；没有来源称攻击由 AI 实施 |
| 地区 | [全球](../../../../regions/global.md) |
| 档案 ID | `2026-12-22-pymilvus-pypi-release-pipeline-hijack` |

<sub>**分类理由：** 恶意版本经官方包和项目自己的工作流送到真实用户手上（`incident`、`SUPPLY`），意在窃取密钥、令牌和 AI agent 的登录凭据（`CRED`）。`real_harm: false`：已发布的代码在发送任何内容之前就会崩溃。`ai_involvement: confirmed` 沿用本档案对瞄准 AI agent 凭据的窃取器的做法（见 `2026-12-12-vite-sw-rpc-implant-ai-agent-credential-theft`），并不表示攻击由 AI 实施。`disputed: false`：各来源只在几分钟的时间差和描述了几处缺陷上有出入。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [agent 供应链投毒（SUPPLY + MCP）](../../../../topics/agent-supply-chain.md)

**相关记录：**

- `2026-12-10` [被劫持的 zotero-mcp-server 0.18.1 经项目自己的可信发布流水线推上 PyPI、官方 MCP Registry 和 GHCR，携带 macOS 与 Windows 投放器，AI 客户端一启动服务器就触发](../2026-12/2026-12-10-zotero-mcp-server-hijacked-release-dropper.md)<br>  <sub>十二天前同样的路径，也是本条目定级的先例</sub>
- `2026-11-17` [微软 agent-framework 的 PyPI 包被劫持，植入针对 Azure 和 CI 流水线的凭据窃取器](../2026-11/2026-11-17-microsoft-agent-framework-pypi-hijack.md)<br>  <sub>PyPI 上另一起 AI 包被劫持事件；那一次窃取器有效，统计到三次外传</sub>
- `2026-10-21` [LiteLLM 1.107.0 被投毒：恶意 PyPI/Docker 构建植入凭据窃取器](../2026-10/2026-10-21-litellm-1-107-supply-chain-compromise.md)<br>  <sub>广泛使用的 AI 技术栈软件包中的凭据窃取器，载荷有效</sub>
- `2026-12-12` [攻击者在 Vite CVE-2026-140097 列入 KEV 一天后即加以利用，植入驻留内存的 /_sw_rpc 后门，先偷 Claude Code、Codex、Gemini CLI 和 Antigravity 的登录凭据，再提权到 root 并植入 SSH 密钥](../2026-12/2026-12-12-vite-sw-rpc-implant-ai-agent-credential-theft.md)<br>  <sub>同类目标，即 AI 编码 agent 的登录凭据，但途径不同</sub>

---

[← English original](../../../2026-12/2026-12-22-pymilvus-pypi-release-pipeline-hijack.md) · [2026-12 index](../../../2026-12/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
