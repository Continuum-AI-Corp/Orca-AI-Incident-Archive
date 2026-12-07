---
id: 2026-11-05-microsoft-agentic-ai-tooling-exposed-secrets
lang: zh
source: incidents/2026-11/2026-11-05-microsoft-agentic-ai-tooling-exposed-secrets.md
title: "Microsoft：ARTEX agent 在公开 GitHub 上搜刮泄露的应用密钥并以服务主体身份登录；其中一例从搜索到窃取 Key Vault 数据只用了 5 分钟"
summary: |
  **2026 年 11 月 5 日，Microsoft Threat Intelligence 与 Microsoft Security Research 报告称：从 2026 年 8 月起，威胁行为者使用 agentic AI 攻击框架 ARTEX 向 GitHub 提交大量搜索，寻找泄露的密钥，查询词常把目标组织名称与密钥、云服务或其他 AI 服务商的关键词组合在一起；随后用找到的 OAuth 应用密钥，以这些应用的服务主体身份登录。** 最早从 10 月 28 日起，Microsoft 观察到在多个租户的数十个应用上服务主体登录成功，其中包括一个在供应商一侧凭据就已失陷的多租户应用，它被用来访问多个下游租户。这些 agent 枚举 Azure 资源，拉取凭据（存储账户密钥、App Service 设置、连接字符串、AKS 用户凭据），从 Azure Key Vault 和存储账户窃取密钥与数据，经 SharePoint、OneDrive 和 Microsoft Graph 下载文件、访问邮箱条目，搜索 Azure DevOps，并通过 Run Command 在虚拟机上运行脚本。在观察到的一例中，agent 从在 GitHub 上搜索客户端密钥到窃取 Key Vault 数据只用了 5 分钟。Microsoft 依据机器速度的请求爆发、API 调用失败后很快以修正后的请求重试（约 28、60、80 秒后）以及 ARTEX 的默认工具识别出这类 agentic 工具。它没有点名行为者，也没有给出受害方数量。
---

# Microsoft：ARTEX agent 在公开 GitHub 上搜刮泄露的应用密钥并以服务主体身份登录；其中一例从搜索到窃取 Key Vault 数据只用了 5 分钟

<sub>Microsoft: ARTEX agents mine public GitHub for leaked application secrets and sign in as service principals; in one case, five minutes from search to Key Vault exfiltration</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

## 概要

**2026 年 11 月 5 日，Microsoft Threat Intelligence 与 Microsoft Security Research 报告称：从 2026 年 8 月起，威胁行为者使用 agentic AI 攻击框架 ARTEX 向 GitHub 提交大量搜索，寻找泄露的密钥，查询词常把目标组织名称与密钥、云服务或其他 AI 服务商的关键词组合在一起；随后用找到的 OAuth 应用密钥，以这些应用的服务主体身份登录。** 最早从 10 月 28 日起，Microsoft 观察到在多个租户的数十个应用上服务主体登录成功，其中包括一个在供应商一侧凭据就已失陷的多租户应用，它被用来访问多个下游租户。这些 agent 枚举 Azure 资源，拉取凭据（存储账户密钥、App Service 设置、连接字符串、AKS 用户凭据），从 Azure Key Vault 和存储账户窃取密钥与数据，经 SharePoint、OneDrive 和 Microsoft Graph 下载文件、访问邮箱条目，搜索 Azure DevOps，并通过 Run Command 在虚拟机上运行脚本。在观察到的一例中，agent 从在 GitHub 上搜索客户端密钥到窃取 Key Vault 数据只用了 5 分钟。Microsoft 依据机器速度的请求爆发、API 调用失败后很快以修正后的请求重试（约 28、60、80 秒后）以及 ARTEX 的默认工具识别出这类 agentic 工具。它没有点名行为者，也没有给出受害方数量。

## 攻击链

```mermaid
flowchart LR
    A["ARTEX agent 向 GitHub 批量搜索：<br/>目标名称 + 密钥 / 云 / AI 服务商关键词"]:::entry
    B["用泄露的 OAuth 应用密钥<br/>以服务主体身份登录（10 月 28 日起；数十个应用）"]:::step
    C["枚举 Azure；拉取存储密钥、App Service 设置、<br/>连接字符串、AKS 凭据；在虚拟机上执行 Run Command"]:::step
    D["从 Key Vault 和存储账户窃取密钥与数据；<br/>SharePoint/OneDrive 文件、邮箱条目（一例仅 5 分钟）"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**Microsoft 报告了什么。** 在 Microsoft Threat Intelligence 与 Microsoft Security Research 于 2026 年 11 月 5 日发布（12 月 2 日修改）的 Microsoft Security Blog 文章中，Microsoft 称从 2026 年 8 月起，它观察到威胁行为者使用 agentic AI 攻击框架 ARTEX 向 GitHub 提交大量查询，搜寻密钥。查询词常包含目标组织名称、密钥类关键词、与云服务相关的关键词或与其他 AI 服务商相关的关键词。被搜寻的密钥包括应用凭据和 AI 推理 API 密钥。Microsoft 的建议说得很直白：“发现自己的密钥暴露在公开仓库中的组织，必须假定这些暴露的密钥及相关应用已经失陷”，因为泄露的凭据在被吊销或轮换之前一直可用。

**后续入侵。** 最早从 2026 年 10 月 28 日起，Microsoft 开始观察到来自 199.19.77[.]84 的服务主体登录成功，涉及部分受影响客户的多个应用 ID，其中包括“一个多租户应用的凭据在源头（供应商自有的应用）就已失陷，并被用来访问多个下游租户”的情况。该 agent“在多个租户的数十个相关应用上成功完成了服务主体登录”。Microsoft 称，失陷的凭据被用于云资源发现，以及“凭据与数据外泄，包括从 Azure Key Vault 和存储账户外泄”，并称“在一些案例中，agent 从组织的 Azure Key Vault 中窃取了密钥”。这些 agent 枚举了订阅、资源组、权限和 AI 模型部署；调用了会返回凭据的操作（存储账户密钥、App Service 设置与发布凭据、连接字符串、AKS 用户凭据、AI/ML 连接）；访问 SharePoint 和 OneDrive，下载文件并访问邮箱条目；通过 Microsoft Graph 搜索内容，在 Azure DevOps 中搜索密钥；并使用 Run Command 在 Azure 虚拟机上运行脚本。它们对 AI 服务的凭据格外关注，例如主要 AI 服务商的 API 密钥，以及能访问 Foundry Tools 的 OAuth 应用。此外，Microsoft 还看到来自 65.87.223[.]26 的活动在 user agent 中嵌入 shell 命令并尝试获取 App Service 令牌（Todyl 也报告过同一批 IP 的类似活动），以及来自 157.22.126[.]128、针对 Azure AI 服务上 AI 工作负载的侦察。

**5 分钟的案例。** “在观察到的一个案例中，一个 AI agent 从在 GitHub 上搜索客户端密钥，到从 Azure Key Vault 外泄数据，只用了 5 分钟。”

**Microsoft 为什么说这是 agentic 的。** Microsoft 指出：短时间内请求种类繁多；以机器速度对同一技术做变体重试，或转入下一阶段；以及自适应排错——Azure Resource Manager 请求失败（HTTP 400，例如把数据平面的 API 版本用于控制平面端点）后，紧接着发出修正后的请求并成功，重试大约发生在失败后 28、60 和 80 秒。它还指出 ARTEX 默认使用 Nmap、curl、wget、Python HTTP 客户端和通过 Playwright 驱动的无头 Chromium 等工具，可能留下有辨识度的流量；同时提醒行为者可以更改这些特征。

**独立报道。** GitGuardian（11 月 6 日）和 Cyber Security News（11 月 9 日）报道了 Microsoft 的发现，包括从 GitHub 到 Key Vault 的 5 分钟案例；Cyber Security News 还报道了 8 月开始的搜索、10 月 28 日的登录和相关指标。GitGuardian 补充了它自己关于密钥泛滥的研究背景（引用其 State of Secrets Sprawl 报告称 2025 年新增 2,865 万个硬编码密钥，2025 年泄露的 AI 服务密钥增长 81%），但没有提供针对 ARTEX 的遥测数据。

**未知的部分。** Microsoft 没有把这次活动归于某个具名行为者，没有给出受影响组织的数量、行业或国家，除资源类型外也没有说明被拿走了哪些数据。它没有点名多租户应用凭据失陷的那家供应商；它把自己 10 月 21 日关于 Storm-0940 与 ConnectWise 供应链入侵的报告列为相关的 ARTEX 活动，但没有把那次行动与本次关联起来，因此本档案分开记录。Cyber Security News 把一些按受害方统计的数字（应用注册数、组织数、文件数和邮箱条目数）归于 Todyl；本条未能把这些数字追溯到 Todyl 的发布内容，因此不予采用。

**如何定级。** `incident`：Microsoft 描述的是真实客户租户中的真实登录和外泄。`WEAPON`：攻击者有意运行 agentic 攻击框架来搜寻密钥并加以利用。`CRED`：入口是被当作服务主体身份滥用的泄露应用凭据（OAuth 客户端密钥），agent 随后又收割了更多凭据。`EXFIL`：Microsoft 明确称密钥和数据从 Key Vault 和存储账户被外泄。`real_harm: true`。评 `high` 而非 `critical`：Microsoft 确认了不止一个租户发生外泄，但没有给出受害方数量、行业，也没有说明拿走了什么，因此无法确认其规模达到本档案中 `critical` 战役的多组织触发条件。`confidence: A`：依据 Microsoft 自己的调查，GitGuardian 与 Cyber Security News 独立报道。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | Microsoft Security Blog：威胁行为者使用 agentic AI 工具寻找并滥用暴露的密钥（2026-11-05） | <https://www.microsoft.com/en-us/security/blog/2026/11/05/threat-actors-use-agentic-ai-tooling-to-find-and-abuse-exposed-secrets/> |
| 2 | GitGuardian 博客（2026-11-06） | <https://blog.gitguardian.com/the-agents-have-now-found-your-secrets-on-github-artex-is-abusing-public-secrets-right-now/> |
| 3 | Cyber Security News（2026-11-09） | <https://cybersecuritynews.com/artex-ai-azure-key-vault-secrets/> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-11-05`（原始：2026-11-05 Microsoft Security Blog，datePublished 2026-11-05T23:46Z，2026-12-02 修改；GitHub 密钥搜索自 2026 年 8 月起被观察到；服务主体登录成功自 2026-10-28 起，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) [`CRED`](../../../../taxonomy/types.md#cred) [`EXFIL`](../../../../taxonomy/types.md#exfil) |
| 评级 | **高** `high` |
| 可信度 | **A**——Microsoft 自己的调查，附指标；GitGuardian 与 Cyber Security News 据此报道 |
| 真实伤害 | 有——Microsoft 称受影响租户的 Key Vault 和存储账户中的密钥与数据被外泄；受害方未具名、未计数 |
| AI 参与 | 已确认 `confirmed`——Microsoft 点名 ARTEX agentic 框架，并描述了由 AI agent 执行的搜索与后续动作 |
| 地区 | [全球](../../../../regions/global.md) |
| 档案 ID | `2026-11-05-microsoft-agentic-ai-tooling-exposed-secrets` |

<sub>**分类理由：** 攻击者运行 agentic 攻击框架（`WEAPON`）寻找泄露的应用密钥，并把它们当作服务主体身份使用（`CRED`），随后从 Key Vault 和存储账户外泄密钥与数据（`EXFIL`），故为 `incident`、`real_harm: true`。评 `high` 而非 `critical`：已确认不止一个租户发生外泄，但没有受害方数量、行业或数据说明。与 Storm-0940 / ConnectWise 记录分开，因为 Microsoft 没有把两者关联起来。日期取 Microsoft 的披露日；8 月开始的搜索和 10 月 28 日的登录保留在 `date_raw`。地区取 `GLOBAL`，因为受害方所在国家未披露。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-10-21` [微软将 ConnectWise 供应链入侵归因于用 ARTEX agentic AI 框架驱动攻击的 Storm-0940](../2026-10/2026-10-21-storm-0940-artex-connectwise-supply-chain.md)<br>  <sub>Microsoft 此前的 ARTEX 战役报告，同样建立在被滥用的多租户应用凭据之上</sub>
- `2026-11-11` [Barracuda：一起与 ARTEX 特征吻合的入侵，靠留在某 AI 供应商处的过期未回收密钥，44 小时内横穿约 10 个云账号](2026-11-11-barracuda-artex-stale-ai-vendor-key.md)<br>  <sub>另一起靠遗留凭据推进的 ARTEX 相关入侵</sub>
- `2026-11-13` [亚马逊 MadPot 诱捕网络截获 ARTEX agent 窃取 AI 凭据、用偷来的密钥支付自身推理费用，并尝试用深度伪造绕过加密货币交易所 KYC](2026-11-13-amazon-madpot-artex-ai-key-theft-deepfake-kyc.md)<br>  <sub>从 AWS 蜜罐看到的、对 AI 服务密钥的同样偏好</sub>
- `2026-11-05` ["自动驾驶式黑客"：Check Point 从缴获的操作者控制台还原 ARTEX 网络犯罪战役](2026-11-05-artex-hacking-on-autopilot-cybercrime.md)<br>  <sub>同日发布的 Check Point 对 ARTEX 操作者的观察</sub>

---

[← English original](../../../2026-11/2026-11-05-microsoft-agentic-ai-tooling-exposed-secrets.md) · [2026-11 index](../../../2026-11/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
