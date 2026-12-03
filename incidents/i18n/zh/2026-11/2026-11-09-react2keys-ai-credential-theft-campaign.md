---
id: 2026-11-09-react2keys-ai-credential-theft-campaign
lang: zh
source: incidents/2026-11/2026-11-09-react2keys-ai-credential-theft-campaign.md
title: "React2Keys：CloudSEK 记录一场 React2Shell 攻击活动窃取 5 万多份凭据，包括 AI 密钥与 Claude Code 令牌"
summary: |
  **2026 年 11 月 30 日，CloudSEK 发布基于攻击者自身基础设施的调查《React2Keys》：一场利用 React2Shell（CVE-2025-55182，React Server Components 与 Next.js Server Actions 中的未认证远程代码执行）的攻击活动，在 11 月 9 日至 19 日间从 19,000 多台主机窃取了 5 万多份凭据，触及 400 多家组织的 CI/CD、云和 AI 基础设施。** 该行动每三分钟轮询六个证书透明度日志寻找新目标，从存在漏洞的 Next.js 服务器上收割环境变量和密钥文件，进而横向到云身份、数据库、Git 仓库和一个密钥管理系统，植入 SSH 密钥维持访问，并按估计的变现价值给每份被盗密钥排序后逐一实时验证。AI 服务是变现环节的一部分：收割到的密钥被拿去约十家大模型服务商和 OpenRouter 验证，攻击者还窃取受害者的 Claude Code 登录令牌、刷新后用来跑推理，费用记在受害者的订阅上。CloudSEK 称，从发现目标到凭据分拣的整个流程“在 AI 协助下实现了自动化”，并指出一个扫描器从 `.hermes/skills` 路径导入代码；关于 AI 如何驱动行动，它没有公布更多细节。受害方遍布数十个国家，CloudSEK 没有点名。
---

# React2Keys：CloudSEK 记录一场 React2Shell 攻击活动窃取 5 万多份凭据，包括 AI 密钥与 Claude Code 令牌

<sub>React2Keys: CloudSEK documents a React2Shell campaign that stole 50,000+ credentials, including AI keys and Claude Code tokens</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-8F6A3C?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-3C6E8F?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

## 概要

**2026 年 11 月 30 日，CloudSEK 发布基于攻击者自身基础设施的调查《React2Keys》：一场利用 React2Shell（CVE-2025-55182，React Server Components 与 Next.js Server Actions 中的未认证远程代码执行）的攻击活动，在 11 月 9 日至 19 日间从 19,000 多台主机窃取了 5 万多份凭据，触及 400 多家组织的 CI/CD、云和 AI 基础设施。** 该行动每三分钟轮询六个证书透明度日志寻找新目标，从存在漏洞的 Next.js 服务器上收割环境变量和密钥文件，进而横向到云身份、数据库、Git 仓库和一个密钥管理系统，植入 SSH 密钥维持访问，并按估计的变现价值给每份被盗密钥排序后逐一实时验证。AI 服务是变现环节的一部分：收割到的密钥被拿去约十家大模型服务商和 OpenRouter 验证，攻击者还窃取受害者的 Claude Code 登录令牌、刷新后用来跑推理，费用记在受害者的订阅上。CloudSEK 称，从发现目标到凭据分拣的整个流程“在 AI 协助下实现了自动化”，并指出一个扫描器从 `.hermes/skills` 路径导入代码；关于 AI 如何驱动行动，它没有公布更多细节。受害方遍布数十个国家，CloudSEK 没有点名。

## 攻击链

```mermaid
flowchart LR
    A["每 3 分钟轮询六个 CT 日志中的<br/>新 TLS 证书；约 3% 被识别<br/>为 Next.js"]:::entry
    B["React2Shell（CVE-2025-55182）RCE：<br/>收割环境变量、.env 文件、云与 SSH 密钥、<br/>K8s 令牌"]:::step
    C["横向到云身份、数据库、<br/>Git 仓库、密钥管理系统；<br/>植入 SSH 密钥维持访问"]:::step
    D["400 多家组织的 19,000 多台主机被盗 5 万多份凭据；<br/>AI 密钥被验证，受害者的 Claude Code<br/>令牌被用来跑推理"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**CloudSEK 如何看到这一切。** CloudSEK 全球威胁情报团队称，它“在与攻击者及其基础设施接触后”还原了攻击的完整生命周期，并取得了一份 190 万行的外传日志、按受害方分开的结果文件夹、一个包含 90 多万个文件的工具包，以及扫描台账和资产清单数据库。它描述的是一场针对暴露于 React2Shell（CVE-2025-55182）的服务器、完全自动化的凭据收割行动；该漏洞是 Next.js Server Actions 中一个严重的未认证远程代码执行漏洞，自 2025 年 12 月起已遭在野利用。CloudSEK 于 2026 年 11 月 30 日发布报告，并上线了一个供组织自查暴露情况的工具。

**流水线。** 攻击者每三分钟轮询六个公开的证书透明度日志，新签发的证书几分钟内就可能成为目标；域名经去重后，从一台此前已被攻陷的服务器所在网络做 Next.js 指纹识别，只有约 3% 能通过。一次携带特制 React Flight 对象的未认证 POST 请求，就能在运行中的 Node.js 进程里执行攻击者的 JavaScript，输出则借 Next.js 自身的错误处理返回。载荷先识别运行环境（Kubernetes pod、Lambda、ECS Fargate 等），用凭据模式匹配每一个环境变量，并读取已知的密钥文件（`.env*`、云凭据文件、SSH 密钥、Kubernetes 服务账户令牌）。后续载荷把 Kubernetes 令牌换成临时 AWS 凭据，窃取 Azure 托管身份令牌，用服务账户密钥签发 Google OAuth 令牌，与受害方的 PostgreSQL、Redis 和 MongoDB 数据库建立实时连接，连同历史一起外传完整的 Git 归档，用偷来的令牌在受害方组织范围内做 GitHub 代码搜索，还用在某个环境变量中找到的网关凭据把一个第三方密钥管理系统里的所有密钥全部拉走。攻击者把自己的 SSH 公钥（“bluelocale-foothold”）追加到 `authorized_keys`，所以只打补丁并不能清除访问。每一份密钥都按估计的变现价值打分，并被实时验证为有效、无余额、配额受限等状态；带交易或提现权限的交易所密钥被标为“可动用”。偷来的云令牌随后又被用来支撑更多扫描。

**与 AI 的关系。** 有两点把这场攻击活动与 AI agent 联系起来。其一是战利品：CloudSEK 的“攻击者如何使用 AI”一表显示，攻击者窃取受害者的 Claude Code 登录令牌、刷新后用来跑推理，费用记在受害者的订阅上；通过 OpenAI Codex 从受害方自己的网络内部发出流式请求来验证偷来的密钥；拿 OpenRouter 密钥测试四个 Claude 模型，并测试 Azure AI Foundry 端点、OpenCode Zen 网关和 Gemini；在偷来的 AWS 账户受限时，用偷来的凭据提交 Bedrock 用途申请表。其二是工具：CloudSEK 称整个生命周期“在 AI 协助下实现了自动化”，并指出扫描器从 `.hermes/skills` 路径导入代码，“暗示使用了某个 AI agent 框架”。公开报告没有展示 agent 会话日志或提示，因此 agent 实际执行了多少行动并未确立；BleepingComputer 和 SecurityWeek 沿用了 CloudSEK 的定性。

**规模与受害方。** CloudSEK 统计，5 万多份凭据来自 19,000 多台受害主机、400 多家组织，分布在数十个国家和多家云服务商，从大企业到小企业都有。BleepingComputer 和 SecurityWeek 报道的攻击窗口为 11 月 9 日至 19 日；SecurityWeek 补充称，大规模利用发生在 11 月 9 日至 18 日，最后一次外传出现在 11 月 19 日，受影响最多的国家是巴西，其次是印度、德国、俄罗斯和法国。5 万这一数字是被收割的凭据数，不是确认仍然有效的密钥数。

**如何定级。** `incident`：真实组织的真实凭据被盗。`CRED` 排在首位，因为最核心的损失是密钥和令牌，其中包括 AI agent 凭据。`WEAPON`：这是一条自动化攻击流水线，CloudSEK 称其在 AI 协助下构建和运行。`EXFIL`：环境中的密钥、数据库内容和 Git 归档离开了受害方系统。`real_harm: true`。评 `high` 而非 `critical`：范围广，但集中在凭据窃取，没有披露盗取资金或破坏性操作等下游损害。`confidence: A`：CloudSEK 对攻击者基础设施的一手调查，BleepingComputer 与 SecurityWeek 独立报道。`ai_involvement: confirmed`：被盗和被滥用的资产正是 AI agent 凭据（Claude Code 令牌、AI 服务商密钥）；至于入侵在多大程度上由 AI agent 执行，CloudSEK 有此说法，但公开证据很薄。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | CloudSEK：React2Keys：AI 驱动的 React2Shell 攻击活动从 1.9 万多名受害者处窃取 5 万多份 AI、云、数据库、支付、域名注册与加密货币密钥（2026-11-30） | <https://www.cloudsek.com/blog/react2keys-react2shell-ai-powered-credential-theft> |
| 2 | BleepingComputer | <https://www.bleepingcomputer.com/news/security/ai-powered-react2keys-campaign-steals-secrets-from-400-organizations/> |
| 3 | SecurityWeek | <https://www.securityweek.com/react2keys-campaign-steals-50000-credentials-via-react2shell-exploitation/> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-11-09` → `2026-11-19`（原始：2026-11-09→19，为 BleepingComputer 与 SecurityWeek 转述的 CloudSEK 攻击窗口；CloudSEK 报告 2026-11-30，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`CRED`](../../../../taxonomy/types.md#cred) [`WEAPON`](../../../../taxonomy/types.md#weapon) [`EXFIL`](../../../../taxonomy/types.md#exfil) |
| 评级 | **高** `high` |
| 可信度 | **A**——CloudSEK 对攻击者基础设施的一手调查；BleepingComputer 与 SecurityWeek 报道 |
| 真实伤害 | 有——400 多家组织的 5 万多份凭据被盗，受害者的 AI 订阅被用来跑推理 |
| AI 参与 | 已确认 `confirmed`——AI agent 凭据（Claude Code 登录令牌、AI 服务商密钥）被盗并被滥用；CloudSEK 关于流水线由 AI 协助的说法，公开依据只是一个 `.hermes/skills` 导入路径 |
| 地区 | [全球](../../../../regions/global.md) |
| 档案 ID | `2026-11-09-react2keys-ai-credential-theft-campaign` |

<sub>**分类理由：** 一场真实的大规模凭据窃取活动，核心损失是密钥和令牌（`CRED`），其中 AI agent 凭据被滥用、推理费用记在受害者头上；行动是一条 CloudSEK 称由 AI 协助的自动化攻击流水线（`WEAPON`），密钥、数据库内容和源代码被带走（`EXFIL`）；故为 `incident`、`real_harm: true`。评 `high` 而非 `critical`：除凭据窃取本身外，没有披露下游损害。`confidence: A` 针对厂商的一手调查。入侵中 AI 的自主程度没有被公开材料确立，按 CloudSEK 的定性照实写明。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [agent 基础设施暴露（INFRA）](../../../../topics/agent-infra.md) · [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-10-30` [SpyCloud：窃密软件开始收割 AI 编码工具的令牌与 API 密钥——WardenStealer 与 Aoki 盯上 Claude Code 与 Codex](../2026-10/2026-10-30-spycloud-ai-coding-tool-token-theft.md)<br>  <sub>同一类战利品（Claude Code 令牌），由窃密软件而非服务器漏洞收割</sub>
- `2026-10-30` ["Black October"：一场协同攻击在一个月内攻破至少九家 AI 开发平台、收割可解锁 AI 的凭证](../2026-10/2026-10-30-black-october-ai-developer-platform-breaches.md)<br>  <sub>另一场瞄准 AI 访问凭据的攻击活动</sub>
- `2026-11-17` [SOCRadar：Strix 以及（据其评估）Cairn agent 攻破三家支付处理商](2026-11-17-strix-cairn-payment-processor-card-theft.md)<br>  <sub>该案中规模最大的一次盗卡，agent 也是以 React2Shell 为入口</sub>

---

[← English original](../../../2026-11/2026-11-09-react2keys-ai-credential-theft-campaign.md) · [2026-11 index](../../../2026-11/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
