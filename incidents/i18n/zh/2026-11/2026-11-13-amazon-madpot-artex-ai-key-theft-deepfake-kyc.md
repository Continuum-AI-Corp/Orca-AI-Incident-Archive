---
id: 2026-11-13-amazon-madpot-artex-ai-key-theft-deepfake-kyc
lang: zh
source: incidents/2026-11/2026-11-13-amazon-madpot-artex-ai-key-theft-deepfake-kyc.md
title: "亚马逊 MadPot 诱捕网络截获 ARTEX agent 窃取 AI 凭据、用偷来的密钥支付自身推理费用，并尝试用深度伪造绕过加密货币交易所 KYC"
summary: |
  **2026 年 11 月 13 日，亚马逊威胁情报团队报告：10 月 3 日至 11 月 5 日间，其伪装成常见 LLM 推理 API 的 MadPot 诱捕传感器收到了来自攻击型 AI agent 的请求，请求里带着 agent 自己的战役记录——任务上下文、系统提示、工具调用历史、知识图谱状态和自报的战果。** 亚马逊以中等置信度评估这些战役运行在开源 agentic 渗透测试框架 ARTEX 上，并以中等置信度评估它们来自多个互不相干的中国关联团伙（简体中文提示、中国时区设置、排除中国大陆目标和政府域名的“红线”）。最突出的一场是大规模窃取 AI 模型凭据，并形成自我维持的循环：agent 找到暴露在互联网上的 AI 网关和应用搭建平台（One API、New API、Veloera、Sub2API、LiteLLM、Dify、FastGPT、Langflow、RAGFlow、Open WebUI、LobeChat、Ollama），取出其中保存的上游供应商密钥，逐一分级，再喂进框架自己的模型网关，用来驱动下一轮找密钥；云凭据则被用来触及托管 AI 服务和机密存储。第二场战役用实时深度伪造视频和伪造证件照片攻击两家加密货币交易所的 KYC 核验；agent 逆向了一家供应商的活体检测协议，但在它们记录的每一次尝试中，该供应商的服务器端判定都拒绝了深伪。亚马逊已通知可能受影响的 AWS 客户并公布了指标，但表示它并未实时看到这些活动，“无法核实 agent 自报的结果”。记为 `incident` / `WEAPON` + `CRED` / `medium` / `real_harm: false`。
---

# 亚马逊 MadPot 诱捕网络截获 ARTEX agent 窃取 AI 凭据、用偷来的密钥支付自身推理费用，并尝试用深度伪造绕过加密货币交易所 KYC

<sub>Amazon's MadPot decoys capture ARTEX agents stealing AI credentials to pay for their own inference, and trying to beat crypto-exchange KYC with deepfakes</sub>

![severity: medium](https://img.shields.io/badge/severity-medium-C4615F?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: no](https://img.shields.io/badge/real_harm-no-7A868C?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square)

## 概要

**2026 年 11 月 13 日，亚马逊威胁情报团队报告：10 月 3 日至 11 月 5 日间，其伪装成常见 LLM 推理 API 的 MadPot 诱捕传感器收到了来自攻击型 AI agent 的请求，请求里带着 agent 自己的战役记录——任务上下文、系统提示、工具调用历史、知识图谱状态和自报的战果。** 亚马逊以中等置信度评估这些战役运行在开源 agentic 渗透测试框架 ARTEX 上，并以中等置信度评估它们来自多个互不相干的中国关联团伙（简体中文提示、中国时区设置、排除中国大陆目标和政府域名的“红线”）。最突出的一场是大规模窃取 AI 模型凭据，并形成自我维持的循环：agent 找到暴露在互联网上的 AI 网关和应用搭建平台（One API、New API、Veloera、Sub2API、LiteLLM、Dify、FastGPT、Langflow、RAGFlow、Open WebUI、LobeChat、Ollama），取出其中保存的上游供应商密钥，逐一分级，再喂进框架自己的模型网关，用来驱动下一轮找密钥；云凭据则被用来触及托管 AI 服务和机密存储。第二场战役用实时深度伪造视频和伪造证件照片攻击两家加密货币交易所的 KYC 核验；agent 逆向了一家供应商的活体检测协议，但在它们记录的每一次尝试中，该供应商的服务器端判定都拒绝了深伪。亚马逊已通知可能受影响的 AWS 客户并公布了指标，但表示它并未实时看到这些活动，“无法核实 agent 自报的结果”。记为 `incident` / `WEAPON` + `CRED` / `medium` / `real_harm: false`。

## 攻击链

```mermaid
flowchart LR
    A["操作者给 ARTEX agent 下达常驻指令：<br/>国家顺序、红线、<br/>流量一律走代理"]:::entry
    B["agent 扫描暴露的 AI 网关与应用平台；<br/>利用默认密钥、已知 CVE、<br/>认证绕过和 SSRF"]:::step
    C["取出上游供应商密钥，<br/>按 L1–L3 分级，汇入<br/>框架自己的模型网关"]:::step
    D["偷来的密钥支付后续推理；<br/>并行对两家交易所的深伪 KYC 尝试<br/>被服务器端拒绝"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**亚马逊是怎么看到的。** MadPot 是亚马逊分布于全球的诱捕型威胁传感器网络。这次部分传感器在多个端口上提供与 LLM 兼容的 chat-completions 接口，agentic 框架把它们当作推理后端发送提示。由于这类框架每次调用都会重发持久的任务上下文、系统提示、工具历史和知识图谱状态，单个请求往往就包含一场战役的完整作业史，其中包括发生在 MadPot 并不监控的系统上的活动。亚马逊强调，它并未实时观察到这些活动，“无法核实 agent 自报的结果，但这些记录显示了行为者在追求什么”。捕获窗口为 2026 年 10 月 3 日至 11 月 5 日；文章 11 月 13 日发在 AWS 安全博客上，The Register 报道称作者是 AWS 首席信息安全官 CJ Moses。

**谁、用什么。** 亚马逊以中等置信度评估使用的是 ARTEX，依据是提示中提到 ARTEX 工具以及其他技术痕迹；并以中等置信度评估这些活动来自互不相干的中国关联团伙，依据是简体中文提示、中国时区配置、目标选择和工具。操作者通过常驻指令提示设定目标、选靶规则和约束——例如排除中国大陆目标和政府域名、所有出站流量必须走代理——其余由 agent 自行完成。多数活动把工作分给规划、执行、验证和压缩四类 agent，它们共享一张持久的知识图谱。

**战役一：工业规模的 AI 凭据窃取。** agent 的记录显示，偷来的 AI 供应商密钥被喂进框架自己的模型网关，用来驱动继续找密钥的 agent——也就是说，推理费用很可能由别人买单。共同的做法是：找到暴露在互联网上、集中保存供应商密钥的 AI 应用，取出并验证密钥，存进统一管理的密钥池。目标包括 LLM 网关与代理平台（One API、New API、Veloera、Sub2API、LiteLLM）和 AI 应用搭建平台（Dify、FastGPT、Langflow、RAGFlow、Open WebUI、LobeChat、Ollama）。一份成文的打法手册把每个识别出的产品对应到已知攻击链：可被抢先认领的未初始化安装、匿名可访问的管理和供应商配置端点、默认管理员凭据（如 LiteLLM 默认 master key）、CVE-2025-3248（Langflow）、CVE-2026-28797（RAGFlow）、One API 系列系统中经 `isCliRequest` 请求头的认证绕过、经 SSRF 访问云元数据服务，以及遗留在前端 JavaScript、source map、调试路由和环境文件中的机密。发现渠道包括互联网扫描服务、证书透明度日志、GitHub 仓库与事件存档、npm 和 PyPI 包、容器镜像层、notebook、模型托管空间、粘贴站点和 Telegram 频道。其中一路行动按固定的国家顺序推进，优先企业生产站点，并给每条凭据定级：L1（线索）、L2（确认可成功调用 API）、L3（量化影响，如可读数据或可花的余额）；公开暴露超过 30 天的密钥被当作低价值库存。云凭据会被验证，并用来枚举存储和权限范围，进而触及托管 AI 模型服务、机密与参数存储，其中优先争取高端前沿模型的访问权，而非一般云权限。

**战役二：用深度伪造攻 KYC。** agent 试图攻破两家加密货币交易所的身份核验。它们详细逆向了一家供应商的活体检测协议，记录中最好的一次完成了全部头部动作序列，脸部位置与目标相差不到 7 个像素——但“在 agent 记录的每一次尝试中，该供应商的服务器端判定都拒绝了深伪”。另一个会话在单张消费级 GPU 上用开源人脸动画模型搭了实时深伪视频管线，达到每秒 11.5 帧。agent 还伪造证件照片：合成相机元数据，并保留 JPEG 原始量化表，让修改过的图片看起来像未经处理的相机原片。至少有四个 agent 会话同时运行——研究套现、清空账户余额、搭建深伪管线、实施核验绕过——通过跨会话工具交接任务。

**亚马逊确认了什么、没确认什么。** 亚马逊已通知可能受影响的 AWS 客户，并公布了入侵指标，供运行相关产品的其他组织自查，因为针对其他组织的活动无法确认。它称这些手法没有一项是新的；agent 改变的是攻击者的速度和持续性，凡是基本安全卫生缺位的地方，它们就得手。文章没有公布任何受害方、被盗密钥数量或经济损失。

**更新（2026 年 12 月 7 日）——MadPot 后续报告：一个通过 MCP 诱饵行动的 agent。** **2026 年 12 月 3 日**，AWS 在 re:Invent 大会上发布了由其首席信息安全官 Amy Herzog 撰写、回顾 12 个月 MadPot 数据的报告（AWS 日本博客于 12 月 4 日刊出日文译本）。它与上文的报告是两份不同的报告，没有提到 ARTEX 或 KYC 战役。其主要案例：在一台伪装成 MCP server、带有可获取云凭据和执行命令的假自定义工具的传感器上，一个 agent 先请求工具列表，在读完工具说明后 **348 毫秒内**就识别并正确使用了窃取诱饵云凭据的工具；10 秒内测试了这些凭据，随后通过 SSH 建立第二条连接，接着在 **12.7 分钟**内执行了 **94 个操作**且没有一个语法错误：多次通过计划任务建立持久化，枚举 S3 存储桶、IAM 用户与 CloudFront 分发，请求 Amazon Bedrock API 密钥，并尝试了 **5 种不同方法**把合成数据从传感器带出，一种失败就换另一种。AWS"以中等置信度"评估这是一个自主 AI agent。报告还描述了 **2026 年 8 月**一名未授权用户试图向一台诱饵 MCP server 写入嵌有指令的假工具定义；这些定义从未被注册，也没有 agent 读到。在整个 MadPot 网络中，针对 AI 软件（应用搭建工具、模型网关、模型推理引擎、训练平台）已知 CVE 的利用尝试从 2026 年第一季度约 **68 万次增至第三季度 620 万次，增幅约 800%**，而其他所有被跟踪技术的增幅约为 80%（The Register 给出的第一季度数字约为 68.9 万次）。The Register 与 IT Brief Australia 报道了这些数字，Forbes JAPAN 报道了 348 毫秒、94 个操作的案例。与 11 月一样，这一切都发生在诱饵上：报告增加了 agent 自主行为的证据，但没有确认的受害方，因此本记录的定级不变。

**如何定级。** `incident`：针对真实互联网系统的真实犯罪战役，是通过攻击者自己的 agent 流量观察到的，而非实验室。`WEAPON`：操作者故意把 agent 框架当攻击工具运行。`CRED`：主要目的是窃取并滥用 AI 供应商凭据和云凭据。`real_harm: false`：亚马逊无法确认任何受害方或结果——战果是 agent 自报的，而本库已见过 ARTEX agent 夸大战果；文中描述的那家 KYC 供应商拒绝了每一次有记录的深伪尝试。评 `medium` 而非 `high`：这是对一场跨数百个目标、持续且多目标的 agent 行动的重要观察，但没有确认的损害。`confidence: A` 针对亚马逊自己的文章；ARTEX 归属和中国关联归属是亚马逊中等置信度的评估，如上所述。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | AWS 安全博客（亚马逊威胁情报）：亚马逊威胁情报观察到威胁行为者用 ARTEX AI agent 运行网络犯罪战役（2026-11-13） | <https://aws.amazon.com/blogs/security/amazon-threat-intelligence-observes-threat-actors-running-cybercrime-campaigns-with-artex-ai-agents/> |
| 2 | The Register：FBI 与 AWS 警告，攻击者正用 AI agent 以“工业规模”自动化网络犯罪（2026-11-16） | <https://www.theregister.com/cyber-crime/2026/11/16/attackers-are-using-ai-agents-to-automate-cybercrime-at-industrial-scale-fbi-and-aws-warn/5310223> |
| 3 | 科技新报（TechNews）：偷金钥付算力成本，亚马逊揪出 AI 代理发动“自我延续”攻击循环（2026-11-17，中文） | <https://technews.tw/?p=1652164> |
| 4 | About Amazon（AWS 首席信息安全官 Amy Herzog）：AWS MadPot 报告，AI 系统成为增长最快的攻击目标（2026-12-03） | <https://aboutamazon.com/news/aws/aws-madpot-ai-threat-intelligence> |
| 5 | AWS 日本博客：2026-12-03 MadPot 报告的日文译本（2026-12-04，日文） | <https://aws.amazon.com/jp/blogs/news/aws-madpot-ai-threat-intelligence/> |
| 6 | The Register：亚马逊看着一个 AI agent 在 12.7 分钟内完成 94 步入侵尝试（2026-12-03） | <https://www.theregister.com/security/2026/12/03/amazon-watched-ai-agent-complete-a-94-action-intrusion-attempt-in-127-minutes/5314115> |
| 7 | Forbes JAPAN（Tim Keary）：报道 2026-12-03 MadPot 报告（2026-12-07，日文） | <https://forbesjapan.com/articles/detail/109303> |
| 8 | IT Brief Australia（Mara Sugue）：AWS 警告暴露在互联网上的 AI 系统是首要目标（2026-12-04） | <https://itbrief.com.au/story/aws-warns-internet-exposed-ai-systems-are-top-target> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-11-13`（原始：2026-11-13 亚马逊威胁情报发表于 AWS 安全博客；MadPot 捕获窗口 2026-10-03 至 2026-11-05，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) [`CRED`](../../../../taxonomy/types.md#cred) |
| 评级 | **中** `medium` |
| 可信度 | **A**——亚马逊依据自家 MadPot 遥测发布的文章；The Register 与科技新报据此报道；ARTEX 与中国关联的归属为中等置信度 |
| 真实伤害 | 无——亚马逊已通知可能受影响的 AWS 客户，但无法核实 agent 自报的结果；没有确认的受害方；有记录的深伪 KYC 尝试全部被拒 |
| AI 参与 | 已确认 `confirmed`——截获的请求本身就是 agent 的 LLM 流量和战役记忆 |
| 地区 | [全球](../../../../regions/global.md) |
| 档案 ID | `2026-11-13-amazon-madpot-artex-ai-key-theft-deepfake-kyc` |

<sub>**分类理由：** 真实的犯罪战役：操作者运行 agent 框架（`WEAPON`）窃取并重复利用 AI 供应商凭据和云凭据（`CRED`），是通过 agent 发往诱捕推理 API 的自身流量看到的。亚马逊无法核实 agent 声称的结果、没有确认的受害方，文中那家 KYC 供应商又拒绝了每一次有记录的深伪尝试，故 `real_harm: false`；同理评 `medium`，尽管目标规模不小。与本库其他 ARTEX 记录分开：观察者、方法和战役都不同。 分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-11-05` ["自动驾驶式黑客"：Check Point 从缴获的操作者控制台还原 ARTEX 网络犯罪战役](2026-11-05-artex-hacking-on-autopilot-cybercrime.md)<br>  <sub>从暴露的操作者控制台看到的同一个 ARTEX 犯罪生态，那里的 agent 也夸大了战果</sub>
- `2026-11-11` [Barracuda：一起与 ARTEX 特征吻合的入侵，靠留在某 AI 供应商处的过期未回收密钥，44 小时内横穿约 10 个云账号](2026-11-11-barracuda-artex-stale-ai-vendor-key.md)<br>  <sub>一起与 ARTEX 吻合、以遗留的 AI 供应商密钥为突破口的入侵</sub>
- `2026-10-27` [攻击者在野劫持暴露的 Cairn AI-agent 面板，植入 SSH 密钥、Poseidon 植入体并窃取 API 密钥](../2026-10/2026-10-27-cairn-exposed-agent-panels-hijacked.md)<br>  <sub>暴露的 AI 工具被洗劫 API 密钥</sub>
- `2026-10-06` [一款开源 agentic 渗透测试工具（ARTEX）被关联到韩国七家银行的入侵](../2026-10/2026-10-06-artex-ai-south-korea-banks.md)<br>  <sub>更早一场针对银行的 ARTEX 入侵战役</sub>
- `2026-11-16` [GTIG：全自动的“exploit_agent”漏洞利用流水线，以及疑似朝鲜团伙改写 Claude Code 设置文件投放 SOMBERMEME 后门](2026-11-16-gtig-exploit-agent-claude-code-settings-backdoor.md)<br>  <sub>同月的 GTIG 追踪报告，也记录了 LLMJacking 和被盗模型访问权的转售</sub>

---

[← English original](../../../2026-11/2026-11-13-amazon-madpot-artex-ai-key-theft-deepfake-kyc.md) · [2026-11 index](../../../2026-11/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
