---
id: 2026-08-20-talos-uat-10147-agentic-ai-web-servers
lang: zh
source: incidents/2026-08/2026-08-20-talos-uat-10147-agentic-ai-web-servers.md
title: "Talos：讲中文的犯罪团伙 UAT-10147 在针对 Web 服务器的真实入侵中使用 PentestGPT 和 AI 编写的攻击脚本"
summary: |
  **2026 年 8 月 20 日，Cisco Talos 披露：以牟利为目的、讲中文的网络犯罪团伙 UAT-10147 在针对 Windows 和 Linux Web 服务器的真实入侵中使用了 AI 工具，其中包括 AI 渗透测试框架 PentestGPT——该团伙在自己的 C2 服务器上运行它来扫描 Web 服务器、执行漏洞利用，并成功攻破了一个网站。** AI 工具还写出了一份 ASP.NET ViewState 攻击指南，以及用于投放植入体、部署 Web shell 和外传侦察数据的 Python 脚本；指南中有一段针对真实目标的入侵记录。另一款 AI 工具 DeepAudit 只看到被安装：Talos 没有直接观察到该团伙在受害环境中利用 DeepAudit 找到的漏洞。Talos 以中到高置信度判断，该团伙属于一类正在出现的、大规模使用 agentic AI 的攻击者，并称其正走向“半自主的攻击编排”。受影响的服务器位于巴西、玻利维亚、中国、加拿大和越南，涉及政府、高校、媒体、科技和游戏行业；该团伙的营生是用 BadIIS 恶意软件做搜索引擎欺诈，以及窃取数据。其服务器上约 17 万条 URL 的清单是目标清单，不是受害者数量。**后续（2026 年 12 月 3 日）：** Talos 分析了暴露服务器上的 6,360 个文件，其中 209 个被判定为 AI 创建，目标清单和扫描活动覆盖 65 万多个系统。得到确认的入侵则少得多：例如在测试的 13,028 个 CyberPanel 端点中，只有 24 个被验证可执行命令。在针对一台越南政府服务器的行动中，该团伙下载了两个含内部信息的数据包，但 Talos 没有确认服务器被拿下。Talos 没有给出受害者总数。
---

# Talos：讲中文的犯罪团伙 UAT-10147 在针对 Web 服务器的真实入侵中使用 PentestGPT 和 AI 编写的攻击脚本

<sub>Talos: Chinese-speaking crime group UAT-10147 used PentestGPT and AI-written attack scripts in real intrusions on web servers</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square)

## 概要

**2026 年 8 月 20 日，Cisco Talos 披露：以牟利为目的、讲中文的网络犯罪团伙 UAT-10147 在针对 Windows 和 Linux Web 服务器的真实入侵中使用了 AI 工具，其中包括 AI 渗透测试框架 PentestGPT——该团伙在自己的 C2 服务器上运行它来扫描 Web 服务器、执行漏洞利用，并成功攻破了一个网站。** AI 工具还写出了一份 ASP.NET ViewState 攻击指南，以及用于投放植入体、部署 Web shell 和外传侦察数据的 Python 脚本；指南中有一段针对真实目标的入侵记录。另一款 AI 工具 DeepAudit 只看到被安装：Talos 没有直接观察到该团伙在受害环境中利用 DeepAudit 找到的漏洞。Talos 以中到高置信度判断，该团伙属于一类正在出现的、大规模使用 agentic AI 的攻击者，并称其正走向“半自主的攻击编排”。受影响的服务器位于巴西、玻利维亚、中国、加拿大和越南，涉及政府、高校、媒体、科技和游戏行业；该团伙的营生是用 BadIIS 恶意软件做搜索引擎欺诈，以及窃取数据。其服务器上约 17 万条 URL 的清单是目标清单，不是受害者数量。**后续（2026 年 12 月 3 日）：** Talos 分析了暴露服务器上的 6,360 个文件，其中 209 个被判定为 AI 创建，目标清单和扫描活动覆盖 65 万多个系统。得到确认的入侵则少得多：例如在测试的 13,028 个 CyberPanel 端点中，只有 24 个被验证可执行命令。在针对一台越南政府服务器的行动中，该团伙下载了两个含内部信息的数据包，但 Talos 没有确认服务器被拿下。Talos 没有给出受害者总数。

## 攻击链

```mermaid
flowchart LR
    A["目标清单：8 月约 17 万条 URL；<br/>12 月分析的文件覆盖<br/>65 万多个系统"]:::entry
    B["C2 服务器上的 PentestGPT 负责扫描和利用；<br/>AI 工具编写并测试<br/>ViewState 攻击脚本"]:::step
    C["利用已知漏洞、提升权限，<br/>部署 Web shell 和植入体"]:::step
    D["至少五个国家的服务器受影响：<br/>搜索引擎欺诈与数据窃取；<br/>确认的入侵只占扫描量的极小部分"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**是谁，怎么发现的。** Talos 于 2026 年初发现该团伙，以 UAT-10147 追踪。当时有一台被攻破的机器在与下载服务器 139.180.197[.]150 通信，而该服务器的目录对任何人开放，里面有恶意软件、脚本、工具和一份目标清单。该团伙主要利用已公开的漏洞进入（涉及 Zimbra、AjaxPro、Nacos、Telerik UI 等产品），提升权限后安装用于搜索引擎欺诈的 BadIIS 恶意软件或窃取数据的工具。其植入体包括 QuasarRAT、Gh0stCringe、NoodleRAT、Meterpreter，以及 Talos 在配套文章中介绍的跨平台后门 SPECTRE。

**哪些 AI 工具被使用，哪些只是存在。** Talos 的概述把 PentestGPT 和 DeepAudit 并列为该团伙使用的框架；详细章节则作了区分，本条目以详细章节为准。

- *PentestGPT：已安装并使用。* Talos 观察到该团伙把它装在 C2 服务器上，并“用它动态扫描 Web 服务器、执行相应的概念验证利用”（原文：“using it to dynamically scan web servers and execute relevant proof-of-concept exploits”）。Talos 在同一段中说，该团伙成功攻破了一个网站，并收集了受害机器的信息。
- *DeepAudit：只看到被安装。* Talos 在该团伙的管理服务器上发现了这个源代码审计框架，但“没有直接观察到攻击者在受害环境中利用 DeepAudit 发现的漏洞”（原文：“not directly observed the actor exploiting vulnerabilities discovered by DeepAudit in victim environments”）。该团伙打算用它在目标中找漏洞，是 Talos 的高置信度判断；Talos 也认为它有可能被用来审计团伙自己的基础设施。
- *未具名的 AI 工具：产出用于实战。* AI 工具生成了一份通过 ASP.NET ViewState 执行代码的分步指南，若干脚本（检查可写路径、投放 SPECTRE 植入体、部署 Web shell、把侦察数据发往外部服务），以及一份发现日志。指南第九节是“针对真实目标的一次进行中入侵的详细记录”（原文：“a detailed record of an active intrusion against a real target”），日志则记录了在一台目标服务器上得到确认的代码执行，收到 12 次以上回连。Talos 没有说明是哪个模型或产品。
- *不属于 AI：* Metasploit 和 ysoserial 是传统工具。另外，Talos 以中等置信度判断，Linux rootkit“Specter”由 AI 辅助与人的专业能力共同写成。

**自主程度有多高。** Talos 以中到高置信度判断，UAT-10147 属于一类正在出现的、以牟利为目的的攻击者，他们“利用 agentic AI 系统把攻击手法规模化地投入实战”（原文：“leveraging agentic AI systems to operationalize offensive tradecraft at scale”）。依据是反复改进漏洞利用、自适应排错、入侵后自动化、利用效果验证和自动生成文档；Talos 称这是“从 AI 辅助写脚本走向半自主的攻击编排”（原文：“from AI-assisted scripting toward semi-autonomous offensive orchestration”）。这并不是说完全自主：行动仍由人来操作。

**目标不等于受害者。** Talos 点出的受影响服务器位于巴西、玻利维亚、中国、加拿大和越南，属于政府、高校、媒体、科技和游戏行业的机构。约 17 万条 URL 是该团伙为扫描而拆成 17 个文件的清单。CyberInsider 的标题写的是攻击“17 万台服务器”；Talos 并没有说有这么多服务器遭到攻击，更没有说它们被攻破。

**更新（2026 年 12 月 3 日）：暴露服务器里的内容。** 在后续文章中，Talos 分析了该团伙开放目录中的 6,360 个文件（约 15 GB），用大语言模型协助整理，再由研究人员对照原始文件核查。其中 209 个文件被判定为 AI 创建，其余的特征混杂、无法判断或可能有 AI 辅助。文件列出了 656,857 个网络目标，其中 20,427 个是重点目标，活动集中在亚太地区。大范围扫描“得到验证的入侵相对很少”（原文：“produced relatively few verified compromises”），针对新近披露漏洞的攻击效果更好：

| 行动 | 测试量 | 日志中确认的结果 |
|---|---|---|
| CyberPanel（CVE-2024-51567） | 13,028 个端点 | 24 台主机上验证了命令执行 |
| PHP-CGI（CVE-2024-4577） | 某中国托管商的 200,000 条记录 | 18 个系统返回了支持代码执行成立的输出 |
| cPanel 与 WHM（CVE-2026-41940），利用代码经 AI 修改 | 日志中有 7,299 次和 2,951 次利用启动 | 先后有 11 个和 8 个端点通过脚本的最终检查；之后一轮再次确认 6 个端点可远程执行命令 |

针对远程桌面的口令猜测没有得到任何经验证的凭据；对 Redis 服务器的未认证访问得到确认，但没有证据表明该团伙随后站稳了脚跟。

**越南政府服务器。** Talos 还原了一次针对某台越南政府服务器的多阶段行动，该服务器运行 ArcGIS 地图软件。Talos 高置信度地认定，第一次尝试中有大语言模型被用来解读公开的概念验证代码并协助编写脚本；这条路没有走通，被放弃。后续脚本转而攻击其 Web 门户和 ArcGIS 服务。得到确认的结果是下载了两个服务定义包，其中一个暴露了 Windows 用户名、工作站名、内部路径、数据库结构和地图内容；该团伙随后用这些用户名继续尝试口令。Talos 给这一阶段的标题是“确认取得数据包，利用是否成功未确认”（原文：“confirmed package acquisition amid unconfirmed exploitation”）。The Hacker News 概括说，这次攻击最终没有成功。另有一次试图恢复 512 位 RSA 私钥的行动，运行了将近十天后失败。

**Talos 的结论。** AI“看来提高了攻击者的行动广度和速度”（原文：“appears to have increased the actor's operational breadth and speed”），但在取得认证访问、建立持久化或完全攻陷系统方面，成效“仍然有限”（原文：“remains limited”）。Talos 补充说，这并不能说明此类模型的能力存在普遍上限。

**尚未确认的部分。** 没有受害方被点名，Talos 也没有给出总数。被窃数据量和获利金额均未说明。CSO Online、CyberInsider 和 The Hacker News 都是根据 Talos 的文章报道。本库当时漏收了 8 月的报告，于 2026 年 12 月 23 日补录本条目。

**如何定级。** `incident`：Talos 自己的观测和该团伙自己的文件都表明，确有真实服务器被攻破。`WEAPON`：犯罪团伙故意用 AI 渗透测试框架和 AI 编写的工具攻击他人。`high`：多个国家出现已确认的损害，其中包括政府机构，但没有具名受害方、没有总数，确认成功的比例只占扫描量的极小部分；两个大数字都是目标数，不抬高评级。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | Cisco Talos：UAT-10147 integrates agentic AI into post-compromise operations（2026-08-20） | <https://blog.talosintelligence.com/uat-10147-chinese-speaking-adversary-integrates-agentic-ai-into-post-compromise-operations/> |
| 2 | Cisco Talos：UAT-10147 deploys SPECTRE（配套文章，2026-08-20） | <https://blog.talosintelligence.com/uat-10147-deploys-spectre-a-cross-platform-implant-with-linux-rootkit-and-byovd-capabilities/> |
| 3 | Cisco Talos：Countering AI with AI，对暴露服务器的后续分析（2026-12-03） | <https://blog.talosintelligence.com/countering-ai-with-ai-reconstructing-uat-10147s-observed-operational-attack-chain/> |
| 4 | CSO Online（2026-08-25） | <https://www.csoonline.com/article/4213622/ai-helps-chinese-speaking-hackers-speed-up-attacks-on-exposed-servers.html> |
| 5 | CyberInsider（2026-08-20） | <https://cyberinsider.com/chinese-hackers-use-ai-to-automate-attacks-on-170000-servers/> |
| 6 | The Hacker News（2026 年 8 月） | <https://thehackernews.com/2026/08/uat-10147-uses-ai-to-scale-server.html> |
| 7 | The Hacker News ThreatsDay，关于后续分析（2026 年 12 月） | <https://thehackernews.com/2026/12/threatsday-18-second-account-hijack-ai.html> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-08-20`（原始：2026-08-20 Cisco Talos 报告；Talos 于 2026 年初发现该团伙；2026-12-03 发布对暴露服务器的后续分析，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) |
| 评级 | **高** `high` |
| 可信度 | **A**——Cisco Talos 依据该团伙暴露的服务器和一台被攻破机器所做的一手报告，技术细节充分；CSO Online、CyberInsider 与 The Hacker News 据此报道；尚无受害方确认 |
| 真实伤害 | 有——巴西、玻利维亚、中国、加拿大和越南的 Web 服务器被攻破，用于搜索引擎欺诈和窃取数据；受害方未具名，总数未披露。17 万条 URL 和 656,857 个网络目标都是目标数，不是受害者数 |
| AI 参与 | 已确认 `confirmed`——Talos 观察到 PentestGPT 在 C2 服务器上被实际使用，并取得了 AI 编写的攻击指南和脚本；DeepAudit 只看到被安装 |
| 地区 | [全球](../../../../regions/global.md) |
| 档案 ID | `2026-08-20-talos-uat-10147-agentic-ai-web-servers` |

<sub>**分类理由：** 犯罪团伙在真实入侵中故意使用 AI 渗透测试框架和 AI 编写的工具（`WEAPON`），故为 `incident`、`real_harm: true`。评 `high` 而非 `critical`：多个国家出现已确认的损害，但没有具名受害方或总数，确认的入侵只占扫描量的极小部分。`confidence: A`：厂商依据攻击者自己的服务器所做的一手报告。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-08-28` [PaperCut AI agent 蜂群战役启动](2026-08-28-papercut-agent-swarm-campaign-begins.md)<br>  <sub>同月开始的另一场由 agent 驱动、针对服务器软件的大规模利用</sub>
- `2026-11-02` [CyberStrikeAI 实战：LLM 编排的入侵在拉美与非洲教育目标处拿下域管理员](../2026-11/2026-11-02-cyberstrikeai-education-latam-africa.md)<br>  <sub>后来的一起入侵，同样在攻击者服务器上运行开源 AI 渗透测试框架</sub>
- `2026-11-10` [Arctic Wolf：与 ARTEX 分支 AntiFox 相关的入侵，从被攻破的 IIS 应用一路打到 AWS 生产密钥](../2026-11/2026-11-10-antifox-artex-fork-iis-to-aws-secrets.md)<br>  <sub>另一款与 IIS 服务器入侵有关的中文 agentic 工具</sub>
- `2026-12-09` [NemesIIS（CVE-2026-142748）：微软和四家安全公司报告，ARTEX AI agent 参与了对一个 ASP.NET 严重漏洞的大规模利用，在入侵后搜寻 machine key 和云端密钥](../2026-12/2026-12-09-nemesiis-artex-agents-aspnet-mass-exploitation.md)<br>  <sub>agent 搜寻同一类 ASP.NET machine key，规模大得多</sub>

---

[← English original](../../../2026-08/2026-08-20-talos-uat-10147-agentic-ai-web-servers.md) · [2026-08 index](../../../2026-08/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
