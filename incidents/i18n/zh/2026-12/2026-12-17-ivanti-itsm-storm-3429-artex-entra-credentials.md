---
id: 2026-12-17-ivanti-itsm-storm-3429-artex-entra-credentials
lang: zh
source: incidents/2026-12/2026-12-17-ivanti-itsm-storm-3429-artex-entra-credentials.md
title: "Ivanti 将整个 ITSM 云下线，称遭到源自 AI 工具（至少包括 ARTEX）的自动化攻击；Storm-3429 用其中存放的客户凭据进入 Microsoft Entra 租户并读取邮箱"
summary: |
  **2026 年 12 月 21 日，Ivanti 暂停了其 IT 服务管理（ITSM）产品的全部云环境，此前入侵者访问了一个存放客户共享给该服务的凭据的数据库。** Ivanti 的公告需要登录才能查看，本条通过媒体转引，其中称：“这是一次源自 AI 工具（至少包括 ARTEX）的自动化攻击，滥用了合法功能”，并表示不认为攻击使用了零日漏洞。Microsoft 将该攻击者追踪为 Storm-3429，对 AI 部分的措辞是评估：“我们评估认为，该攻击者使用了 agentic 攻击框架（AOF）来实现自动化”，并未点名 ARTEX 就是所用工具。Microsoft 观察到，被盗的应用密钥被用来登录客户的 Entra ID 租户，通过 Microsoft Graph 摸清租户情况，搜索邮箱并取回邮件；在部分租户中，攻击者添加了自己的客户端密钥和证书，在其中一小部分租户中还取走了 Azure 存储密钥和 Kubernetes 集群管理员凭据。“尝试利用”与“确认受害”是两个不同的数字：Ivanti 称有数百家客户报告遭到利用尝试，但数据可能受影响的只有“少数几家客户”，工单数据确认遭入侵的只有一家。两家公司都没有说明实际有多少租户被进入。关于最早的活动，Ivanti 给出的是 12 月 17 日（在其自己的云中），Microsoft 给出的是 12 月 18 日（在客户租户中）。攻击者如何访问到该数据库尚未公开，截至 12 月 27 日服务仍处于暂停状态。
---

# Ivanti 将整个 ITSM 云下线，称遭到源自 AI 工具（至少包括 ARTEX）的自动化攻击；Storm-3429 用其中存放的客户凭据进入 Microsoft Entra 租户并读取邮箱

<sub>Ivanti takes its whole ITSM cloud offline after an automated attack it attributes to AI tooling including ARTEX; Storm-3429 used the customer credentials stored there to enter Microsoft Entra tenants and read mailboxes</sub>

![severity: critical](https://img.shields.io/badge/severity-critical-88091D?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

## 概要

**2026 年 12 月 21 日，Ivanti 暂停了其 IT 服务管理（ITSM）产品的全部云环境，此前入侵者访问了一个存放客户共享给该服务的凭据的数据库。** Ivanti 的公告需要登录才能查看，本条通过媒体转引，其中称：“这是一次源自 AI 工具（至少包括 ARTEX）的自动化攻击，滥用了合法功能”，并表示不认为攻击使用了零日漏洞。Microsoft 将该攻击者追踪为 Storm-3429，对 AI 部分的措辞是评估：“我们评估认为，该攻击者使用了 agentic 攻击框架（AOF）来实现自动化”，并未点名 ARTEX 就是所用工具。Microsoft 观察到，被盗的应用密钥被用来登录客户的 Entra ID 租户，通过 Microsoft Graph 摸清租户情况，搜索邮箱并取回邮件；在部分租户中，攻击者添加了自己的客户端密钥和证书，在其中一小部分租户中还取走了 Azure 存储密钥和 Kubernetes 集群管理员凭据。“尝试利用”与“确认受害”是两个不同的数字：Ivanti 称有数百家客户报告遭到利用尝试，但数据可能受影响的只有“少数几家客户”，工单数据确认遭入侵的只有一家。两家公司都没有说明实际有多少租户被进入。关于最早的活动，Ivanti 给出的是 12 月 17 日（在其自己的云中），Microsoft 给出的是 12 月 18 日（在客户租户中）。攻击者如何访问到该数据库尚未公开，截至 12 月 27 日服务仍处于暂停状态。

## 攻击链

```mermaid
flowchart LR
    A["“源自 AI 工具（至少包括 ARTEX）”的<br/>自动化攻击（Ivanti 语），<br/>滥用 ITSM 的合法功能"]:::entry
    B["存放客户共享凭据的<br/>Ivanti ITSM 数据库被访问<br/>（如何访问到尚未公开）"]:::step
    C["Storm-3429 以客户自己的 Ivanti 集成<br/>身份登录其 Entra 租户；<br/>无用户登录，无 MFA 提示"]:::step
    D["Graph 侦察、搜索邮箱并取回邮件；<br/>部分租户被添加新密钥；<br/>少数租户的 Azure 存储与 AKS 密钥被取走"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**Ivanti 这边发生了什么。** Ivanti ITSM（原名 Neurons for ITSM）是一个云端服务台平台。据 CyberScoop、BleepingComputer 和 Nomios 转述的公告，首次可疑活动于 12 月 17 日出现在 Ivanti 的华盛顿（WAZ）区域。Ivanti 随后停用了 VPN、BIDS 和匿名用户服务；到 12 月 20 日，更多环境中出现可疑登录，最初来自香港、中国和新加坡，Ivanti 于 12 月 21 日暂停了全部 ITSM 云环境。其状态页在当天 03:22 UTC 开立该事件，到 12 月 23 日仍写着 Ivanti“已主动暂停 ITSM 服务”。12 月 27 日（19:33 UTC）的后续通知称“最初的服务中断仍在持续”，列出 13 个受影响环境，除 ITSM 外还包括 IT 资产管理（IT Asset Management）；Ivanti 表示今后会减少主动发布，有变化时请客户查看其知识库文章。据 The Hacker News 报道，独立的 FedRAMP 环境保持在线，未观察到影响。Ivanti 没有给出恢复日期；据 The Register 报道，Ivanti 称这次攻击的性质使其无法把客户切换到灾备基础设施。客户之一威斯康星大学密尔沃基分校 12 月 23 日写道，“Ivanti confirmed that a rebuild of its core infrastructure is required”（Ivanti 确认需要重建其核心基础设施），12 月 28 日又称恢复和重建工作将延续到 2027 年 1 月，没有确定的日期。该校 12 月 28 日的条目还称，取证分析显示客户数据“has not been impacted”（未受影响），这与下文 Ivanti 所说的可能受影响和已确认的案例不一致。12 月 30 日，Ivanti 的状态页仍显示全部 13 个环境处于重大中断，没有提到重建。

**被取走的是什么。** Ivanti 称，一个存放客户共享给 ITSM 的凭据的数据库遭到访问。The Hacker News 转载了要求客户轮换的凭据种类清单：Exchange 与 Microsoft Graph 客户端密钥、Entra ID 与 SSO 密钥、LDAP 与 SAML 材料、数据库密码、所连接产品的 API 密钥等。12 月 22 日 Ivanti 澄清，对所有商业版 ITSM 客户而言，这些凭据“应视为已泄露并应轮换”。Ivanti 没有说明攻击者如何访问到该数据库。

**AI 归因，按说话方区分。** *Ivanti* 作为被入侵的厂商，说得很直接：“这是一次源自 AI 工具（至少包括 ARTEX）的自动化攻击，滥用了合法功能”，以及“目前我们不认为这些攻击使用了零日漏洞”（The Register 引用）。*Microsoft* 用的是评估措辞：“我们评估认为，该攻击者使用了 agentic 攻击框架（AOF）来实现自动化”。其关于 Storm-3429 的文章只在通用产品指引中提到 ARTEX，没有说 Storm-3429 运行了它。部分报道模糊了二者的区别：BleepingComputer 写成 Microsoft“确认”使用了 AOF，SecurityWeek 则写成攻击“很可能”使用了 ARTEX。本条读到的来源都没有给出把 ARTEX 与这次入侵联系起来的技术证据；Microsoft 描述的是脚本化客户端、均匀轮换的 IP 地址，以及“符合自动化工作流”的先搜索后取回的操作顺序。

**Microsoft 在客户租户中看到了什么。** 攻击者以各机构自己的 Ivanti 集成身份、用客户端密钥登录，因此不涉及用户登录，也没有 MFA 提示；大多数尝试都成功了，Microsoft 认为这强烈表明密钥事先已在其手中。主要一波来自同一自治系统的 23 个 IP 地址，地理定位均为香港，每个地址针对 13 至 24 个租户。攻击者通常在登录后几分钟内就开始侦察：列出用户、组、角色和应用，用“password”“secret”“VPN”等词搜索邮箱，并取回选中邮件的完整内容。在多个租户中，它向*其他*应用添加了客户端密钥（Microsoft 能核实的那些到期时间为 2028 年 12 月）和证书（2027 年 1 月到期），不过这类请求大多失败；之后它又用其中几个新凭据登录。在一小部分租户中，它取得了存储账户密钥和 AKS 集群管理员凭据。Azure 还接受了一个在虚拟机上运行命令的请求；Microsoft 无法确认该命令是否执行。

**两个独立视角。** Nomios 英国安全运营中心在自己的监测中看到了相符的活动：两个与 Ivanti 关联的应用从香港的托管基础设施完成认证，随后侦察租户、尝试列出全局管理员但失败（HTTP 403），并搜索一个共享邮箱，再逐封打开搜到的邮件。在那次调查中，所有请求都是读取操作，没有新增凭据、所有者或权限，可见持久化并非在每个租户都发生。

Obsidian Security 在其客户日志中记录到了同一时刻的活动。12 月 20 日 01:36:28 至 01:37:27（UTC），三家机构中与 Ivanti 相关的应用遭到使用客户端密钥的登录，每家的 Entra ID 都接受了密钥并签发令牌；第四家机构只有失败的尝试。九个来源地址全部位于同一网络（ASN 132203，Aceville 与腾讯云托管）。约 17 小时后同一客户端再次出现，但此时三家机构都已停用该应用，所有尝试均被拒绝。

**尝试与确认的区别。** 流传的几个数字衡量的是不同的事情：

| 说法 | 出自谁 | 衡量的是什么 |
|---|---|---|
| “收到数百家客户的报告，称看到有人尝试用这些泄露的凭据进行利用” | Ivanti，12 月 22 日更新，The Hacker News 引用 | **尝试**，而非入侵 |
| 凭据被用于“数量有限的客户环境” | Ivanti，The Hacker News 引用 | 报告的凭据使用情况，未给数字 |
| “少数几家客户的数据可能受到影响” | Ivanti，BleepingComputer 与 The Hacker News 引用 | 可能的数据影响 |
| 除一家客户外，未发现 ITSM 内工单数据遭入侵 | Ivanti，12 月 22 日，The Hacker News 报道 | 一家客户的工单数据 |
| 23 个地址各针对 13 至 24 个租户；“在部分租户中”取回邮件、添加凭据 | Microsoft | 观察到的攻击目标与访问；未给出被进入租户的总数 |

因此，本条不说有数百家机构被攻破。可以确认的是：Ivanti 的凭据数据库遭到未授权访问，多个客户租户被进入。

**从什么时候开始。** 各方给出的日期不同，因为观察位置不同：

| 日期（UTC） | 事件 | 来源 |
|---|---|---|
| 12 月 17 日 | Ivanti 自己的 WAZ 环境首次出现可疑活动 | Ivanti，经 CyberScoop、The Register 和 Nomios 转述 |
| 12 月 18 日 08:13 | Microsoft 观察到的客户租户最早一次成功登录；其博客称“自 2026 年 12 月 18 日起”调查该行动 | Microsoft 博客，12 月 22 日 |
| 12 月 19 日 | “自 12 月 19 日起，Microsoft 检测到一场行动” | Microsoft 更早在 X 上的帖子，BleepingComputer 引用 |
| 12 月 19 日 22:16 | 大范围登录潮开始，持续约七个半小时，12 月 20 日 01:35 至 01:40 最为集中 | Microsoft 博客 |
| 12 月 20 日约 01:30 至 01:38 | Nomios 监测到的首次活动；Obsidian 监测的三家机构出现成功登录 | Nomios，12 月 21 日和 22 日；Obsidian，12 月 21 日 |
| 12 月 20 日 | Ivanti 在更多环境中看到活动 | Ivanti，经 BleepingComputer 转述 |
| 12 月 21 日 03:20 | 公告发布；全部 ITSM 云环境暂停 | Microsoft 时间线；Ivanti 状态页（03:22） |

本条日期取 12 月 17 日，即被入侵厂商给出的最早日期。Microsoft 同样要求客户从 12 月 17 日起检查日志。

**Ivanti 公告是怎么读到的。** 该公告（`hub.ivanti.com`，“Ivanti IT Service Management Security Incident”）是由脚本渲染的页面，Ivanti 状态页注明“需要登录”。撰写本条时，无论直接访问还是通过文本代理都未能打开。除状态页文字外，本条所有 Ivanti 引语都来自下列媒体和 Nomios 的报道。“数百家客户”这句话只在 The Hacker News 中找到。

**尚不清楚的。** 攻击者如何访问到数据库；多少租户被进入；受害者是谁；Storm-3429 是谁（Microsoft 称其为“新出现的活动集群”，未提国家或动机）；以及把 ARTEX 与这次入侵联系起来的证据是什么。BleepingComputer 指出，Ivanti 不久前修补过一个最高严重等级的 ITSM 漏洞；本条读到的来源都没有把该漏洞与本次事件联系起来，Ivanti 也认为没有涉及零日漏洞。

**如何评级。** `incident`：厂商承认、Microsoft 和第三方安全运营中心都观察到的真实入侵。`WEAPON`：攻击者用 agentic 工具实现自动化。`CRED`：得手的是客户的集成凭据，随后又被用来获取更多凭据。`EXFIL`：Microsoft 看到邮件内容和 Azure 密钥被取回。`critical` 依据触发条件 ①：通过同一家供应商对多个机构造成确认的损害，外加整个云服务停摆；这一评级不依赖“尝试利用”的数字。`confidence: A`：被入侵厂商和 Microsoft 的陈述，加上 Nomios 和 Obsidian 的独立监测数据。`ai_involvement: confirmed` 依据的是 Ivanti 自己未加保留的陈述；Microsoft 的结论是评估，按原样记录。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | Microsoft Security Blog：Storm-3429 uses AOFs and targets Ivanti integration credentials for Microsoft Graph reconnaissance and mailbox access（2026-12-22） | <https://www.microsoft.com/en-us/security/blog/2026/12/22/storm-3429-aofs-targets-ivanti-integration-credentials-microsoft-graph-reconnaissance-mailbox-access/> |
| 2 | Ivanti Cloud Status：Ivanti IT Service Management Down（2026-12-21 03:22 UTC 开立；2026-12-23 仍未关闭） | <https://status.ivanticloud.com/incidents/7s1snlgcr914> |
| 3 | The Register：Ivanti down and out: Pulls IT service management cloud offline after AI-powered attack（2026-12-22；引用 Ivanti 公告原文） | <https://www.theregister.com/security/2026/12/22/ivanti-down-and-out-pulls-it-service-management-cloud-offline-after-ai-powered-attack/5318108> |
| 4 | The Hacker News：Microsoft Links Ivanti Credential Abuse to Suspected AI-Assisted Storm-3429 Campaign（2026-12-22；引用公告 12 月 22 日的更新） | <https://thehackernews.com/2026/12/microsoft-links-ivanti-credential-abuse.html> |
| 5 | BleepingComputer：Ivanti shuts down ITSM cloud services after AI-driven cyberattack（2026-12-22） | <https://www.bleepingcomputer.com/news/security/ivanti-suspends-itsm-cloud-environments-after-ai-powered-cyberattack/> |
| 6 | CyberScoop：Ivanti takes ITSM cloud offline after automated attack using AI tools（2026-12-22） | <https://cyberscoop.com/ivanti-itsm-cloud-offline-artex-ai-attack-storm-3429/> |
| 7 | Nomios UK CDOC：Ivanti ITSM incident: Nomios SOC findings and guidance（2026-12-21；自有监测数据） | <https://www.nomios.co.uk/news-blog/ivanti-itsm-incident-nomios-soc-findings-guidance/> |
| 8 | Nomios UK CDOC：Ivanti ITSM incident: Technical analysis, Microsoft 365 threat hunting and remediation guidance（2026-12-22） | <https://www.nomios.co.uk/news-blog/ivanti-itsm-incident-technical-analysis/> |
| 9 | SecurityWeek：Ivanti Halts ITSM Cloud in Response to AI-Assisted Cyberattack（2026-12-22） | <https://www.securityweek.com/ivanti-halts-itsm-cloud-in-response-to-ai-assisted-cyberattack/> |
| 10 | Ivanti Cloud Status：关于 ITSM 与 IT 资产管理服务中断的后续通知（2026-12-27 19:33 UTC；“最初的服务中断仍在持续”） | <https://status.ivanticloud.com/incidents/zjskqxlv6tcq> |
| 11 | Obsidian Security：多个客户租户中针对 Ivanti 集成应用的可疑客户端密钥登录（2026-12-21；自有监测数据） | <https://www.obsidiansecurity.com/incident-watch/ivanti-integration-suspicious-client-secret-sign-ins-in-multiple-customer-tenants> |
| 12 | The Hacker News：Hackers Behind Ivanti Breach Signed In to Microsoft Tenants Using App Secrets They Created（2026-12-23；FedRAMP 环境状态） | <https://thehackernews.com/2026/12/hackers-behind-ivanti-breach-signed-in.html> |
| 13 | 威斯康星大学密尔沃基分校：Ivanti Neurons 全球中断，客户通告（2026-12-23 和 2026-12-28 的条目，英文） | <https://uwm.edu/outages/list/ivanti-neurons-global-outage/> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-12-17` → `2026-12-21`（原始：2026-12-17（Ivanti：WAZ 环境首次出现可疑活动）至 2026-12-21（全部 ITSM 云环境暂停；Microsoft 描述的攻击者活动的最后一天）；Microsoft 观察到的客户租户最早登录为 2026-12-18 08:13 UTC，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) [`CRED`](../../../../taxonomy/types.md#cred) [`EXFIL`](../../../../taxonomy/types.md#exfil) |
| 评级 | **严重** `critical` |
| 可信度 | **A**——Microsoft 自己的报告与 Ivanti 状态页；多家媒体引用的 Ivanti 公告；Nomios 和 Obsidian 的独立监测数据 |
| 真实伤害 | 有——Ivanti 的凭据数据库遭访问，多个客户租户被进入，邮件被取回，整个 ITSM 云下线；“数百家”只指尝试 |
| AI 参与 | 已确认 `confirmed`——Ivanti：“AI 工具，至少包括 ARTEX”；Microsoft：“评估认为”使用了 agentic 攻击框架，未点名工具 |
| 地区 | [全球](../../../../regions/global.md) |
| 档案 ID | `2026-12-17-ivanti-itsm-storm-3429-artex-entra-credentials` |

<sub>**分类理由：** 一家供应商的凭据库在一次攻击中被攻破，供应商自己把攻击归因于包括 ARTEX 在内的 AI 工具（`WEAPON`）；被盗的集成凭据被用于攻击客户的 Entra 租户（`CRED`）；邮件和 Azure 密钥被取回（`EXFIL`）。评 `critical` 是因为经由一家供应商对多个机构造成了确认的损害，而不是因为“尝试利用”的数量。`confidence: A`：厂商与 Microsoft 的陈述，加上独立安全运营中心的监测数据。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-10-21` [微软将 ConnectWise 供应链入侵归因于用 ARTEX agentic AI 框架驱动攻击的 Storm-0940](../2026-10/2026-10-21-storm-0940-artex-connectwise-supply-chain.md)<br>  <sub>最接近的先例：用供应商的应用凭据绕过 MFA 进入客户的 Microsoft 365 租户，再添加新凭据以持久化；攻击者不同</sub>
- `2026-11-05` [Microsoft：ARTEX agent 在公开 GitHub 上搜刮泄露的应用密钥并以服务主体身份登录；其中一例从搜索到窃取 Key Vault 数据只用了 5 分钟](../2026-11/2026-11-05-microsoft-agentic-ai-tooling-exposed-secrets.md)<br>  <sub>同样以服务主体身份登录，只是密钥来自 GitHub，而不是供应商的数据库</sub>
- `2026-12-03` [Triple Whale 称使用 ARTEX 框架的 AI agent 攻入其系统：约三分之一电商客户的消费者数据外泄，多达 7.4 万家商家的 CRM 联系信息被取走并被用于钓鱼](2026-12-03-triple-whale-artex-ai-agents-breach.md)<br>  <sub>另一家自己点名 ARTEX 的厂商，受害的同样是它的客户</sub>

---

[← English original](../../../2026-12/2026-12-17-ivanti-itsm-storm-3429-artex-entra-credentials.md) · [2026-12 index](../../../2026-12/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
