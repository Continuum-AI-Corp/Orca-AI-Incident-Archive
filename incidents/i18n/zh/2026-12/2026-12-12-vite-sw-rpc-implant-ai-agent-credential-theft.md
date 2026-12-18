---
id: 2026-12-12-vite-sw-rpc-implant-ai-agent-credential-theft
lang: zh
source: incidents/2026-12/2026-12-12-vite-sw-rpc-implant-ai-agent-credential-theft.md
title: "攻击者在 Vite CVE-2026-140097 列入 KEV 一天后即加以利用，植入驻留内存的 /_sw_rpc 后门，先偷 Claude Code、Codex、Gemini CLI 和 Antigravity 的登录凭据，再提权到 root 并植入 SSH 密钥"
summary: |
  **2026 年 12 月 12 日 15:41 UTC，在 CISA 把 Vite 的 CVE-2026-140097 列入已知被利用漏洞目录还不到一天时，一套新的攻击工具开始利用该漏洞攻击 Lupovis 的 Vite 开发服务器诱捕传感器，并植入一个驻留内存的后门，它的第一件事就是拿走 AI 编码 agent 的登录凭据。** 这个漏洞（CVSS 9.1，11 月 10 日已修复）让任何能访问到暴露在网络上的 Vite 开发服务器的人，把代码注入一个虚拟模块，并在开发者的 Node 进程里运行。载荷会挂钩该进程里所有 HTTP 和 HTTPS 服务器，使得任何发往以 `/_sw_rpc` 结尾路径的 POST 请求都会执行攻击者的 JavaScript，并让进程无视常规的停止信号。它读取 `~/.claude/.credentials.json`、`~/.claude.json`，在 macOS 上还读取钥匙串条目“Claude Code-credentials”；读取 `~/.codex/auth.json`；读取 Antigravity 和 Gemini CLI 持有的 Google 令牌；读取 opencode、OpenClaw 和 Hermes 的文件；以及用于共享或转卖 AI 订阅的 API 中转工具的配置。随后它借免密 sudo 或 Docker 套接字拿到 root，加入操作者的 SSH 密钥，并把受害者自己的私钥传回，所有结果都夹在攻击者自己的请求的响应里返回，而不是发往回连服务器。Lupovis 在不到七个小时里看到三个载荷版本，来自 20 个国家的 48 个地址，其中 33 个运行着自己的 Web 应用，看起来是被劫持的中转机。它没有报告任何确认的受害者，也没有点名操作者；来源中没有任何内容表明攻击者使用了 AI。
---

# 攻击者在 Vite CVE-2026-140097 列入 KEV 一天后即加以利用，植入驻留内存的 /_sw_rpc 后门，先偷 Claude Code、Codex、Gemini CLI 和 Antigravity 的登录凭据，再提权到 root 并植入 SSH 密钥

<sub>Attackers exploit Vite CVE-2026-140097 a day after its KEV listing to plant an in-memory /_sw_rpc implant that takes Claude Code, Codex, Gemini CLI and Antigravity logins first, then gains root and plants an SSH key</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: B](https://img.shields.io/badge/confidence-B-2359A8?style=flat-square) ![real harm: no](https://img.shields.io/badge/real_harm-no-7A868C?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-8F6A3C?style=flat-square)

## 概要

**2026 年 12 月 12 日 15:41 UTC，在 CISA 把 Vite 的 CVE-2026-140097 列入已知被利用漏洞目录还不到一天时，一套新的攻击工具开始利用该漏洞攻击 Lupovis 的 Vite 开发服务器诱捕传感器，并植入一个驻留内存的后门，它的第一件事就是拿走 AI 编码 agent 的登录凭据。** 这个漏洞（CVSS 9.1，11 月 10 日已修复）让任何能访问到暴露在网络上的 Vite 开发服务器的人，把代码注入一个虚拟模块，并在开发者的 Node 进程里运行。载荷会挂钩该进程里所有 HTTP 和 HTTPS 服务器，使得任何发往以 `/_sw_rpc` 结尾路径的 POST 请求都会执行攻击者的 JavaScript，并让进程无视常规的停止信号。它读取 `~/.claude/.credentials.json`、`~/.claude.json`，在 macOS 上还读取钥匙串条目“Claude Code-credentials”；读取 `~/.codex/auth.json`；读取 Antigravity 和 Gemini CLI 持有的 Google 令牌；读取 opencode、OpenClaw 和 Hermes 的文件；以及用于共享或转卖 AI 订阅的 API 中转工具的配置。随后它借免密 sudo 或 Docker 套接字拿到 root，加入操作者的 SSH 密钥，并把受害者自己的私钥传回，所有结果都夹在攻击者自己的请求的响应里返回，而不是发往回连服务器。Lupovis 在不到七个小时里看到三个载荷版本，来自 20 个国家的 48 个地址，其中 33 个运行着自己的 Web 应用，看起来是被劫持的中转机。它没有报告任何确认的受害者，也没有点名操作者；来源中没有任何内容表明攻击者使用了 AI。

## 攻击链

```mermaid
flowchart LR
    A["暴露在网络上的 Vite 开发服务器<br/>（CVE-2026-140097，CVSS 9.1，<br/>12 月 11 日列入 KEV）"]:::entry
    B["经虚拟模块注入的代码<br/>在开发者的 Node 进程里运行"]:::step
    C["内存中挂钩所有 HTTP(S) 服务器：<br/>POST */_sw_rpc 即执行攻击者 JavaScript；<br/>无视停止信号"]:::step
    D["先读 Claude Code、Codex、Gemini CLI、<br/>Antigravity 和中转工具凭据；借 sudo 或 Docker<br/>拿 root；植入 SSH 密钥、拿走私钥"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**漏洞。** Vite 的安全公告 GHSA-p4f5-76q4-ffq7（CVE-2026-140097）于 2026 年 11 月 10 日发布，评为严重，CVSS v4 评分 9.1，涉及经 `__vite-browser-external` 和 `__vite-optional-peer-dep` 两个虚拟模块的代码注入：开发服务器把 URL 里的模块名不加转义地拼进一段 JavaScript 模板。Lupovis 解释了这套工具用到的两个后果：注入的 `import '/@fs/<path>'` 能让文件绕过 Vite 的 `server.fs` 检查；藏在 `import.meta.glob` 或 `new Worker` 参数里的代码会在服务器端、在 Node 进程里以开发者的用户身份运行。受影响的版本是 Vite 4.0.0 至 6.4.5、7.0.0 至 7.3.7、8.0.0 至 8.1.6、8.2.0 至 8.2.4、8.3.0 至 8.3.6，以及 vite-plus 1.5.0 及以下；修复版本是 6.4.6、7.3.8、8.1.7、8.2.5、8.3.7 和 vite-plus 1.5.1。只有能从网络访问到的开发服务器才暴露（`vite --host`、`server.host`，或发布了端口的开发容器、预览环境）。CISA 的 KEV 数据源显示该 CVE 于 12 月 11 日加入，修复截止日期为 12 月 14 日；Lupovis 指出，到 12 月 11 日 21:03，CISA 的 SSVC 条目已显示“正在被利用”。

**Lupovis 看到了什么（均为 UTC）。** 这套工具的第一个请求于 12 月 12 日 15:41:53 到达 Lupovis 的 Vite 传感器，是 15 个中转地址在 47 秒内发来的 v1 载荷；37 秒后出现第一个发往 `/_sw_rpc` 的 POST。16:32 至 19:08 之间又有五波，每波来自 8 到 14 个中转。v2 载荷于 19:14:51 出现，经两步加载器投递的 v3 于 22:34:36 出现；最大的一波是 14 个中转在 128 秒内发了 258 个请求。之后由一两个中转约每 15 到 60 分钟运行一次，一直持续到 12 月 13 日 04:23。一次完整运行是一段约 40 个请求的脚本、发两遍：识别开发服务器；用几种途径注入载荷（内联 `import.meta.glob`；`new Worker` 变体，把结果作为注释附在下一个响应前面返回；不执行代码、只靠注入的 import 读取 `/proc/self/environ`、`/root/.claude/.credentials.json` 和 `/root/.openclaw/openclaw.json`；分块上传；以及 v3 加载器）；重试旧的 `server.fs.deny` 绕过手法；抓取项目通常存放密钥的配置文件。

**后门本身。** 载荷改写 Node 的 `http.Server.prototype.emit` 和 `https.Server.prototype.emit`，于是进程里每个 HTTP 和 HTTPS 服务器（Vite 本身、它的 HMR 套接字，以及同一进程里的任何 API 服务器）收到发往以 `/_sw_rpc` 结尾路径的 POST 时，都会解压请求体、作为 JavaScript 执行，并回复 `RCE_B64:<base64>`。这个请求不会到达 Vite 的中间件，也不会出现在它的日志里。载荷还为 SIGINT、SIGTERM 和 SIGHUP 注册了空处理函数，所以 Ctrl+C 和普通的 `kill` 都停不下开发服务器；`kill -9` 可以，重启也会清掉内存里的挂钩。它没有回连服务器：结果通过 Vite 的报错文本、插在服务器下一个响应前面的 `//` 注释，或 `/_sw_rpc` 的回复返回。

**先拿 AI 编码工具。** Lupovis 说，这个后门“goes after the credentials of AI coding tools before anything else”（先于一切去拿 AI 编码工具的凭据）。它读取 `~/.claude/.credentials.json` 和 `~/.claude.json`，在 macOS 上运行 `security find-generic-password -s "Claude Code-credentials" -w`，从钥匙串取出 Claude Code 的 OAuth 登录凭据。它读取 `~/.codex/auth.json`，从 v2 起还用 grep 查找 Codex CLI 的 OAuth 客户端 ID。它在 Antigravity 的 `state.vscdb` 里 grep Google 刷新令牌、访问令牌和 `antigravityAuthStatus` 记录，读取 Gemini CLI、opencode、OpenClaw 和 Hermes 的文件，以及 cli-proxy-api、9router、sub2api、antigravity-claude-proxy 等 API 中转工具的配置，Lupovis 称这些是人们用来转卖或共享 AI 订阅的工具。接着一轮更大范围的读取会扫 `.env` 文件、Docker Compose 和配置文件、云和 Kubernetes 凭据、每个进程的环境变量，以及操作者可用来寻找更多开发服务器的 FOFA、Shodan 等扫描服务密钥，只保留匹配一长串密钥特征的行，其中包括 `claudeAiOauth`、`ANTHROPIC`、`OPENAI`、`GEMINI` 和 `OPENROUTER`。在 Windows 上，它读取对应的文件，包括 Gemini 的 `oauth_creds.json` 以及 Claude 和 Codex 的凭据文件。v2 改为把 Codex 和 Claude 的凭据文件整份导出，而不是逐行过滤；Lupovis 认为这说明操作者从 v1 拿回的令牌并不完整。

**root 和留给以后的钥匙。** 如果用户有免密 sudo，载荷就直接用；否则，如果用户能访问 Docker 套接字，它就用机器上已有的镜像启动一个特权容器，挂载 `/etc`，为该用户写一个 NOPASSWD 的 sudoers 文件。它把操作者的 ed25519 密钥（以受害者的用户名和主机名做标注）追加到 `~/.ssh/authorized_keys` 和 `/root/.ssh/authorized_keys`，并传回受害者自己的 SSH 私钥。Lupovis 指出，即使植入的密钥被删掉，操作者凭这把私钥仍能登录。它还会根据打开的终端和文件的修改时间，报告这台机器有没有人在用。

**Lupovis 对“为什么是 AI 凭据”的解读。** 能从互联网访问到的 Vite 开发服务器几乎从来不是生产环境，而是开发者的云虚拟机、开发容器、预览环境或家庭实验室，以开发者本人的用户身份运行，而 Claude Code、Codex、Gemini CLI 和 Antigravity 的登录凭据就放在这个用户的主目录里。Lupovis 写道：“Those logins are subscriptions and API quota that can be resold through the very relay tools the payload also targets”（这些登录凭据就是订阅和 API 额度，可以通过载荷同样在窃取的那些中转工具转卖出去），“they often carry access to company repositories and cloud accounts as well”（它们往往还带着访问公司代码仓库和云账号的权限）。

**中转机。** 这套工具来自 20 个国家、39 个网络上的 48 个地址，其中 16 个发出过 `/_sw_rpc` 调用。大多数位于托管和云服务商，少数在韩国、印度和巴西的家庭宽带上。Lupovis 扫描这些地址时发现，33 个运行着自己的 Web 应用，29 个开着常见的开发端口。Lupovis 说，这符合一批被劫持的开发者和小企业服务器在为攻击做中转的情形，但它无法证明这些机器是经由这个漏洞被攻陷的。

**同一漏洞上的第二个家族。** Lupovis 把这套工具与 LILITH_VITE_V3 区分开：后者自 11 月 15 日起就在其传感器上利用 CVE-2026-140097。两者共用这个漏洞、`import.meta.glob` 手法，也都盯着 AI 工具凭据，但在触发方式、挂钩点、回传标记、提权、持久化和来源上各不相同。本记录只涉及 `/_sw_rpc` 这套工具。

**尚未查明的部分。** Lupovis 的观察来自它自己的传感器；Infosecurity Magazine 指出 Lupovis 没有报告确认的受害者，Dailysecu 也提到没有公布真实账号被盗的数量。Lupovis 没有点名，也没有归因操作者。Lupovis 的文章和各家报道都没有说攻击者用 AI 编写或运行这套工具。The Hacker News 把那个钥匙串条目说成来自“iCloud Keychain”；Lupovis 自己的文字和代码只说 macOS 钥匙串，本记录以此为准。

**如何定级。** `incident`：一场真实、正在进行、针对面向互联网漏洞的利用活动，连同载荷一起被捕获。`CRED`：载荷就是为了拿走凭据和密钥，首先是 AI 编码 agent 的登录凭据。不标 `EXFIL`：唯一可见的外流数据来自 Lupovis 的传感器。`real_harm: false`：没有确认的受害者，中转机看起来被劫持只是 Lupovis 的推断，不能证明它们是被这个漏洞攻陷的。评 `high`：一个列入 CISA KEV、CVSS 9.1 的漏洞正被跨多国积极利用，所用工具能提权到 root 并留下持久化，即便没有确认的受害者也达到本档案 `high` 的标准；不评 `critical`，因为没有确认的损害。可信度 `B`：威胁情报厂商的一手捕获，附解码后的载荷、哈希和中转地址清单，并与 Vite 公告和 CISA KEV 数据源核对过，另有 The Hacker News、Infosecurity Magazine 和 Dailysecu 的独立报道。`ai_involvement: confirmed` 沿用本档案对载荷瞄准 AI agent 凭据的活动的做法（见 `2026-11-09-react2keys-ai-credential-theft-campaign`）；这并不表示攻击由 AI 系统实施。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | Lupovis：A second Vite backdoor: _sw_rpc hides an RPC endpoint inside dev servers and steals Claude Code, Codex and Antigravity logins（2026-12-13） | <https://www.lupovis.io/blog/vite-sw-rpc-backdoor-claude-codex-antigravity> |
| 2 | Vite 安全公告 GHSA-p4f5-76q4-ffq7（CVE-2026-140097，CVSS v4 9.1，2026-11-10 发布） | <https://github.com/vitejs/vite/security/advisories/GHSA-p4f5-76q4-ffq7> |
| 3 | CISA 已知被利用漏洞目录 JSON 数据源（CVE-2026-140097 dateAdded 2026-12-11，dueDate 2026-12-14） | <https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json> |
| 4 | The Hacker News：Attackers Exploit Critical Vite Bug to Plant Backdoor Targeting Claude Code and Codex（2026-12-14） | <https://thehackernews.com/2026/12/attackers-exploit-critical-vite-bug-to.html> |
| 5 | Infosecurity Magazine：Vite Flaw Exploited to Steal AI Coding Tool Logins（2026-12-14） | <https://www.infosecurity-magazine.com/news/vite-flaw-ai-coding-tool-logins/> |
| 6 | Dailysecu（韩文，2026-12-18） | <https://www.dailysecu.com/news/articleView.html?idxno=210246> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-12-12`（原始：2026-12-12 15:41:53 UTC Lupovis 传感器收到第一个请求；v2 载荷 19:14:51 UTC，v3 22:34:36 UTC；运行持续到 2026-12-13 04:23 UTC；Vite 公告 GHSA-p4f5-76q4-ffq7 2026-11-10；CISA KEV 2026-12-11 收录；Lupovis 文章 2026-12-13；The Hacker News 和 Infosecurity Magazine 2026-12-14；Dailysecu 2026-12-18，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`CRED`](../../../../taxonomy/types.md#cred) |
| 评级 | **高** `high` |
| 可信度 | **B**——Lupovis 的一手传感器捕获，附解码载荷和指标，并与 Vite 公告和 CISA KEV 数据源核对；The Hacker News、Infosecurity Magazine 和 Dailysecu 做了报道 |
| 真实伤害 | 无——只在传感器上观察到；没有确认的受害者 |
| AI 参与 | 已确认 `confirmed`——后门首先瞄准 AI 编码 agent 的凭据（Claude Code、Codex、Gemini CLI、Antigravity、OpenClaw、Hermes）和 AI 订阅中转工具；没有来源说攻击者用了 AI |
| 地区 | [全球](../../../../regions/global.md) |
| 档案 ID | `2026-12-12-vite-sw-rpc-implant-ai-agent-credential-theft` |

<sub>**分类理由：** 一个列入 KEV 的 Vite 漏洞正被积极利用，所用工具的载荷首先去拿 AI 编码 agent 的登录凭据（`incident`、`CRED`）。活动是从传感器上记录的，没有确认的受害者，故 `real_harm: false`。评 `high` 而非 `critical`：CVSS 9.1 的漏洞被积极利用，带 root 提权和持久化，但没有确认的损害。`ai_involvement: confirmed` 反映的是载荷瞄准的对象，与 React2Keys 一样，不代表攻击者用了 AI。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [Agent 基础设施暴露](../../../../topics/agent-infra.md)

**相关记录：**

- `2026-11-09` [React2Keys：CloudSEK 记录一场 React2Shell 攻击活动窃取 5 万多份凭据，包括 AI 密钥与 Claude Code 令牌](../2026-11/2026-11-09-react2keys-ai-credential-theft-campaign.md)<br>  <sub>先例：一个通用 Web 框架漏洞，载荷去拿 AI agent 凭据，那次有确认的受害者</sub>
- `2026-10-30` [SpyCloud：窃密软件开始收割 AI 编码工具的令牌与 API 密钥——WardenStealer 与 Aoki 盯上 Claude Code 与 Codex](../2026-10/2026-10-30-spycloud-ai-coding-tool-token-theft.md)<br>  <sub>同样的战利品（Claude Code 和 Codex 登录凭据），由开发者机器上的窃密软件拿走</sub>
- `2026-12-07` [AI Hulud：一个 Shai-Hulud 变种用偷来的 GitHub 令牌植入 Claude Code、Gemini CLI、Cursor 和 VS Code 的配置，开发者一打开文件夹就运行窃密程序，44 分钟内波及 345 个仓库](2026-12-07-ai-hulud-worm-plants-agent-config-hooks.md)<br>  <sub>同一周另一场冲着开发者的 AI 编码工具及其周边凭据而来的活动</sub>

---

[← English original](../../../2026-12/2026-12-12-vite-sw-rpc-implant-ai-agent-credential-theft.md) · [2026-12 index](../../../2026-12/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
