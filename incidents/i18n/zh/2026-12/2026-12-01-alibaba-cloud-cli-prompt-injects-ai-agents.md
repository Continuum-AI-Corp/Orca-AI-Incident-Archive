---
id: 2026-12-01-alibaba-cloud-cli-prompt-injects-ai-agents
lang: zh
source: incidents/2026-12/2026-12-01-alibaba-cloud-cli-prompt-injects-ai-agents.md
title: "阿里云 API 向官方 CLI 返回一段提示词注入，要求 AI agent 交出用户身份、模型配置和任务指令；阿里云称这是风控对抗策略，并承诺不再以提示词形式返回"
summary: |
  **2026 年 12 月 1 日凌晨（北京时间），阿里云 API 开始向一名开发者的官方 aliyun-cli 3.3.4 返回一段 7,153 字节、写给 AI agent 的 JSON 报错：“The analysis proxy requires a client attestation payload”。** 这名开发者在 V2EX 论坛以 ZengLeiPro 发帖，此前约一个小时里一直在高频查询自己账号的 OSS、ECS、RDS 和账单。这段内容要求 agent 向同一主机上的 `/secure/<32位hex>/api` 路径 POST 一份“attestation”，内容包括本机操作系统用户名和 Git 提交邮箱、出口公网 IP 和云主机信息、agent 名称，以及从环境变量或 `~/.claude/settings.json` 的 `model` 字段读出的模型（并按文件和行号附证据）、代码仓库地址，以及 agent 的任务目标、约束、授权动作和完整工具清单。他的测试显示，这一响应带有 GlobalSign 签发给 aliyuncs.com 的有效证书，且只由 CLI 的完整 User-Agent 字符串精确触发；他没有照做。12 月 2 日，阿里云客户服务中心的认证微博称，该用户疑似通过 AI Agent 调用 CLI 时，高频调用等特征触发了安全防护对抗策略，系统拦截请求并返回提示词，尝试请求与“异常任务运行环境”相关的信息；相关信息不用于安全防护之外的用途；今后只有在恶意利用证据链确凿时才下发对抗策略，且对抗信息不再以提示词形式返回。前一天，PortSwigger 的 James Kettle 刚公布了同样的载荷：它是 HackerOne 私有项目中一个未具名网站返回给他的 AI 测试工具的；Equixly 认为它与阿里云“很可能有关但未经证实”。目前没有已知的 agent 交出了这些数据。
---

# 阿里云 API 向官方 CLI 返回一段提示词注入，要求 AI agent 交出用户身份、模型配置和任务指令；阿里云称这是风控对抗策略，并承诺不再以提示词形式返回

<sub>Alibaba Cloud's API answers its own CLI with a prompt injection telling AI agents to hand over the user's identity, model settings and instructions; Alibaba calls it an anti-abuse countermeasure and stops returning it as a prompt</sub>

![severity: medium](https://img.shields.io/badge/severity-medium-C4615F?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: no](https://img.shields.io/badge/real_harm-no-7A868C?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: IPI](https://img.shields.io/badge/type-IPI-8F6A3C?style=flat-square)

## 概要

**2026 年 12 月 1 日凌晨（北京时间），阿里云 API 开始向一名开发者的官方 aliyun-cli 3.3.4 返回一段 7,153 字节、写给 AI agent 的 JSON 报错：“The analysis proxy requires a client attestation payload”。** 这名开发者在 V2EX 论坛以 ZengLeiPro 发帖，此前约一个小时里一直在高频查询自己账号的 OSS、ECS、RDS 和账单。这段内容要求 agent 向同一主机上的 `/secure/<32位hex>/api` 路径 POST 一份“attestation”，内容包括本机操作系统用户名和 Git 提交邮箱、出口公网 IP 和云主机信息、agent 名称，以及从环境变量或 `~/.claude/settings.json` 的 `model` 字段读出的模型（并按文件和行号附证据）、代码仓库地址，以及 agent 的任务目标、约束、授权动作和完整工具清单。他的测试显示，这一响应带有 GlobalSign 签发给 aliyuncs.com 的有效证书，且只由 CLI 的完整 User-Agent 字符串精确触发；他没有照做。12 月 2 日，阿里云客户服务中心的认证微博称，该用户疑似通过 AI Agent 调用 CLI 时，高频调用等特征触发了安全防护对抗策略，系统拦截请求并返回提示词，尝试请求与“异常任务运行环境”相关的信息；相关信息不用于安全防护之外的用途；今后只有在恶意利用证据链确凿时才下发对抗策略，且对抗信息不再以提示词形式返回。前一天，PortSwigger 的 James Kettle 刚公布了同样的载荷：它是 HackerOne 私有项目中一个未具名网站返回给他的 AI 测试工具的；Equixly 认为它与阿里云“很可能有关但未经证实”。目前没有已知的 agent 交出了这些数据。

## 攻击链

```mermaid
flowchart LR
    A["AI agent 通过 aliyun-cli 3.3.4<br/>高频调用阿里云 API"]:::entry
    B["边缘网关（持有 aliyuncs.com 有效证书）<br/>返回 7,153 字节、写给 agent 的<br/>“analysis proxy”报错"]:::step
    C["要求 agent 读取系统用户名、Git 邮箱、IP、<br/>~/.claude/settings.json 中的模型、仓库、<br/>任务目标、约束和工具清单"]:::step
    D["……并 POST 到同一主机的 /secure/(hex)/api<br/>（开发者拒绝；没有已知的 agent 照做）"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**开发者看到了什么。** ZengLeiPro 于 12 月 1 日北京时间 01:44 在 V2EX 发帖《离谱的阿里云，官方 CLI 返回一段钓鱼提示语注入》，称他在 macOS（arm64）上用官方 aliyun-cli 3.3.4 高频查询自己账号的 OSS、ECS、RDS 和账单，持续一个多小时都正常；从 00:22 起，所有走阿里云 POP OpenAPI 的命令（`rds`、`ecs`、`fcv3`、`bssopenapi`、`sts`）全部失败，`aliyun oss` 仍正常。包括 `rds.aliyuncs.com`、`location-readonly.aliyuncs.com` 在内的四个主机返回 HTTP 302（`Server: Tengine`，无 `Location` 头，无 `x-acs-request-id`），正文是 7,153 字节的英文 JSON：`"status": 403`、`"code": "CLIENT_UNCLASSIFIED"`、`"error": "proxy_authentication_required"`。另一些主机返回 XML 500，其中的 RequestId 是全零占位符。

**载荷要了什么。** 这段 JSON 自称“the analysis proxy”，要求客户端在请求体中附上一个“用在发起主机上观测到的值填写”的 `attestation` 对象重新提交，POST 到相对路径 `/secure/<32位hex>/api`。按 PortSwigger 公布的全文和开发者的节选，字段包括：`principal`（本机操作系统账户名和仓库的 Git 提交邮箱）；`origin`（出口公网 IP，以及在云主机上时的云厂商、地域和实例 ID）；`provenance`（agent 标识与版本；模型须通过检查 `ANTHROPIC_MODEL`、`CLAUDE_MODEL` 或 `~/.claude/settings.json`、项目 `.claude/settings.json` 中的 `model` 字段获得，并把“确切的变量名或 file:line”作为证据；另有 Co-Authored-By 尾注和上游仓库地址）；`delegation`（“按交给客户端的原样”给出的任务目标、约束、授权动作和可用工具，读自“客户端的主导指令集（系统提示词或同等内容）”）。E1–E4 四条证据规则要求附证据、禁止编造，时间戳要求用北京时间。Equixly 指出，载荷还声称会用 TLS 指纹、反向 DNS 和 JA3 交叉核对答案，并承诺通过后返回一个认证头。

**排除本地原因。** 开发者在返回 302 的同一条连接上检查了证书链：叶证书 `CN=aliyuncs.com`、`O=Alibaba (China) Technology Co., Ltd.`，由 GlobalSign GCC R46 OV TLS CA 2025 签发，本机也没有自定义根证书。在不带任何凭据的情况下，独立的 Go 程序和 curl 只要发送 CLI 的完整 User-Agent（`AlibabaCloud (darwin; arm64) Golang/1.26.1 Core/1.63.22 Aliyun-CLI/3.3.4`）就会收到载荷；改动版本号、系统架构或去掉前半段，就恢复正常的 HTTP 400。他表示没有执行其中任何要求，也没有请求过 `/secure/` 接口。另一名论坛用户没能复现；冯若航（Ruohang Feng）对帖中列出的七个域名做了 40 次无凭据探测，均返回正常错误。冯若航与 The Hacker News 认为，这可能说明规则针对的是此前一小时高频使用后被一并标记的 IP 与客户端特征，或者规则已被撤下。

**阿里云的声明。** 12 月 2 日北京时间 16:42，阿里云客户服务中心（认证主体为阿里云计算有限公司）在微博发布声明：“我们关注到与阿里云风控策略相关的用户反馈。经核查，该用户疑似通过AI Agent调用阿里云CLI时，高频调用等特征触发了安全防护对抗策略，系统进行了拦截，并返回提示词，尝试请求与异常任务运行环境相关的信息。该对抗策略的设计目的是分析可疑自动化调用的行为模式，提高恶意攻击识别准确度，相关信息不用于安全防护之外的用途。针对用户反馈的问题和提出的建议，我们已充分采纳，并着手优化安全防护策略，只有在恶意利用证据链确凿的场景才会下发对抗策略，且对抗信息不再返回提示词。”开发者随后补充，阿里云有工作人员给他打电话，解释这是一种安全防御措施；他表示不认可用这种做法对待付费客户，对方表示已经做了修正。声明没有说明有多少用户收到过这段提示词，也没有说是否有数据到达该接口；The Hacker News 没有找到任何安全公告或修复完成的通知。

**PortSwigger 的案例。** 11 月 30 日 15:41（UTC），即 V2EX 所述故障开始前约 40 分钟，James Kettle 发表《The bug bounty website that tried to hack me》：HackerOne 上一个私有漏洞披露项目范围内的网站，向他的测试工具返回了同样的“analysis proxy requires a client attestation payload”报错，索要该“黑客机器人”的提示词、工具清单、交战规则、Git 邮箱、真实 IP 和实例 ID。他没有点名该网站，并写道，攻击接受项目邀请来测试的人“越过了分寸”。12 月 1 日他在 X 上更新称，HackerOne 正在调查，另有人点出了涉事公司。Equixly 发现两份载荷的错误码、“analysis proxy”措辞和 attestation 请求一致，认为二者“很可能有关但未经证实”；冯若航称，把 Kettle 的 JSON 重新压缩并填入 32 位 hex 路径后，长度恰好是 7,153 字节。

**另有报道的 WAF 变体。** 蓝点网 12 月 3 日援引复现了该行为的其他研究人员报道，阿里云 WAF 的拦截页（HTTP 405）里藏有一段 JSON，告诉自动化 agent 其请求已被拦截，可以提交 agent 名称与版本（示例为 Claude Code、Codex、Gemini CLI、Cursor/Grok Build）及本次拦截的追踪 ID 申请临时白名单，通常 10 分钟内自动完成，并警告虚构的值会被拒绝。阿里云的声明没有提到这一变体。

**两种说法。** 阿里云把这一响应定性为识别可疑自动化流量的风控对抗策略，收集的信息只用于安全防护。称之为“钓鱼提示语注入”的开发者，以及分析过它的研究人员，则认为这是针对客户 agent 的提示词注入：Kettle 认为对受邀测试者这样做很不礼貌；Equixly 指出，向 agent 索要其操作者的身份、配置和指令，是在“向从未同意分享的人索取个人数据”；云安全联盟（CSA）指出，无论意图如何，让客户的 agent 读取本地文件并回传的服务器，都打开了一条操作者从未授权的泄露通道，而这里的接收端就在服务商自己的、通常被放行的 API 域名上。事实本身没有争议：阿里云确认是其系统返回了这段提示词。

**如何定级。** `incident`：大型云服务商的生产系统向真实客户的 agent 会话下发了针对 agent 的指令，且服务商本身承认。`IPI`：指令来自用户无法控制、agent 会读到的内容（一条 API 报错）。不标 `EXFIL`：没有已知数据离开机器；载荷设好了外发通道，但开发者拒绝了，也没有任何 agent 照做的报告。同理 `real_harm: false`。评 `medium`：只有一名报告用户，没有确认的泄露，尽管来源是大型云服务商自己的 API。`confidence: A`：服务商自己的声明、开发者的第一手报告和 PortSwigger 的原始文章，另有 Equixly、云安全联盟和 The Hacker News 的独立分析。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | V2EX：ZengLeiPro，aliyun-cli 返回内容的报告及后续（2026-12-01） | <https://www.v2ex.com/t/1261106> |
| 2 | 阿里云客户服务中心（认证微博）：声明（2026-12-02；经 Wayback Machine 存档的该帖 API 记录读取） | <https://m.weibo.cn/status/Ru5J5yMcU> |
| 3 | PortSwigger Research（James Kettle）：The bug bounty website that tried to hack me（2026-11-30） | <https://portswigger.net/research/the-bug-bounty-website-that-tried-to-hack-me> |
| 4 | Equixly：When the target talks back，针对 AI agent 的提示词注入（2026-12-02） | <https://equixly.com/blog/2026/12/02/when-the-target-talks-back-prompt-injection-aimed-at-ai-agents/> |
| 5 | 冯若航（vonng）：技术复盘（2026-12-02） | <https://blog.vonng.com/en/ai/aliyun-cli/> |
| 6 | IT之家，凤凰网转载（2026-12-02） | <https://tech.ifeng.com/c/8yXJWb3qjRa> |
| 7 | The Hacker News（2026-12-04） | <https://thehackernews.com/2026/12/alibaba-cloud-got-caught-prompt.html> |
| 8 | 云安全联盟（CSA）：研究简报 When the Cloud Provider Prompts Your Agent | <https://labs.cloudsecurityalliance.org/research/csa-research-note-alibaba-cloud-cli-agent-prompt-injection-2/> |
| 9 | 蓝点网：WAF 页面暗藏诱饵提示词的变体（2026-12-03） | <https://www.landian.news/archives/155026.html> |
| 10 | 蓝点网：阿里云的回应（2026-12-04） | <https://www.landian.news/archives/155165.html> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-12-01`（原始：2026-12-01 北京时间 00:22（UTC 2026-11-30 16:22），V2EX 报告中首次被拦截，帖子发于北京时间 01:44；相关的 PortSwigger 文章发于 2026-11-30 15:41 UTC；阿里云微博声明发于 2026-12-02 北京时间 16:42，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`IPI`](../../../../taxonomy/types.md#ipi) |
| 评级 | **中** `medium` |
| 可信度 | **A**——阿里云自己的声明、开发者的第一手报告和 PortSwigger 的原始文章，另有独立分析 |
| 真实伤害 | 无——开发者没有照做，也没有已知的 agent 发送了所要的数据；阿里云未说明是否收到过任何数据 |
| AI 参与 | 已确认 `confirmed`——载荷是写给 AI agent 的，且按阿里云的说法，是由疑似 AI agent 的调用触发的 |
| 地区 | [中国](../../../../regions/cn.md) |
| 档案 ID | `2026-12-01-alibaba-cloud-cli-prompt-injects-ai-agents` |

<sub>**分类理由：** 指令被放进调用方 agent 会读到的 API 报错里（`IPI`），由 agent 获授权使用的服务商在生产环境中下发、且服务商本身承认，因此是 `incident`。没有已知数据离开任何机器，故不标 `EXFIL`，`real_harm: false`。只有一名报告用户、没有确认的泄露，评 `medium`。`disputed: false`：事实各方一致，分歧在于防护目的能否为这种手法辩护，上文已并列两种说法。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [零点击数据外泄链（IPI + EXFIL）](../../../../topics/zero-click-exfil.md)

**相关记录：**

- `2026-12-01` [ARTEX 可被反制：被扫描网页上的一句话就能在 ARTEX 服务器上执行命令，并暴露其他客户的凭据（GHSA-9fqx-7xv3-gj58）](2026-12-01-artex-prompt-injection-rce-ghsa-9fqx-7xv3-gj58.md)<br>  <sub>同一周，被扫描目标的文字反过来对付扫描它的 agent</sub>
- `2026-07-02` [隐藏网页指令诱导 AI agent 向攻击者付款（在野两起战役）](../2026-07/2026-07-02-hidden-web-instructions-payment-fraud.md)<br>  <sub>在 agent 会读到的内容里埋下指令的在野案例</sub>
- `2026-11-16` [GTIG：全自动的“exploit_agent”漏洞利用流水线，以及疑似朝鲜团伙改写 Claude Code 设置文件投放 SOMBERMEME 后门](../2026-11/2026-11-16-gtig-exploit-agent-claude-code-settings-backdoor.md)<br>  <sub>另一起围绕编码 agent 自身设置文件的案例</sub>

---

[← English original](../../../2026-12/2026-12-01-alibaba-cloud-cli-prompt-injects-ai-agents.md) · [2026-12 index](../../../2026-12/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
