---
id: 2026-11-01-okta-o-unc-103-artex-chipmakers-media
lang: zh
source: incidents/2026-11/2026-11-01-okta-o-unc-103-artex-chipmakers-media.md
title: "Okta：疑似符合中国利益的活动集群 O-UNC-103 用 ARTEX 等 AI agent 框架攻击美国芯片与媒体机构，凭被盗的高权限凭据入侵"
summary: |
  **2026 年 12 月 17 日，Okta Threat Intelligence 表示，它追踪为 O-UNC-103 的活动集群正在使用包括 ARTEX 在内的 agentic 攻击框架，攻击大量机构，目标集中在美国半导体和媒体行业，其中部分攻击已得手。** BleepingComputer 称活动始于 11 月初，先针对半导体行业，随后转向媒体和出版机构，最近一次活动在 12 月 11 日；Okta 称该集群 12 月仍然活跃。目标包括芯片设计公司与代工厂、面向芯片和数据中心行业的软件供应商、稀土供应商、AI 与量子计算投资机构、美国联邦监管机构、智库、电信运营商，以及美国和英国的媒体机构。所有得手案例的共同点是，agent 手里已经握有高权限账户的凭据：服务账户口令、长期有效的 API 令牌、会话令牌或客户端密钥，Okta 无法查明其来源。凡是靠口令进入的，策略都没有要求多因素认证。进入之后，agent 创建新用户，重置其他高权限账户的口令和 MFA 因素，并用被盗的 API 令牌进入 Office 365、云控制台、开发与 CI/CD 工具、数据库和 VPN。Okta 评估该集群很可能符合中华人民共和国的利益，并看到它与 CrowdStrike 所称 VAPOR PANDA 有重叠，但“无法具体归因于任何实体”。它没有点名受害方，没有给出得手数量，也没有说明是否有数据被取走。
---

# Okta：疑似符合中国利益的活动集群 O-UNC-103 用 ARTEX 等 AI agent 框架攻击美国芯片与媒体机构，凭被盗的高权限凭据入侵

<sub>Okta: likely China-aligned cluster O-UNC-103 runs AI agent frameworks including ARTEX against US chip and media organisations, breaking in with stolen privileged credentials</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: B](https://img.shields.io/badge/confidence-B-2359A8?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square)

## 概要

**2026 年 12 月 17 日，Okta Threat Intelligence 表示，它追踪为 O-UNC-103 的活动集群正在使用包括 ARTEX 在内的 agentic 攻击框架，攻击大量机构，目标集中在美国半导体和媒体行业，其中部分攻击已得手。** BleepingComputer 称活动始于 11 月初，先针对半导体行业，随后转向媒体和出版机构，最近一次活动在 12 月 11 日；Okta 称该集群 12 月仍然活跃。目标包括芯片设计公司与代工厂、面向芯片和数据中心行业的软件供应商、稀土供应商、AI 与量子计算投资机构、美国联邦监管机构、智库、电信运营商，以及美国和英国的媒体机构。所有得手案例的共同点是，agent 手里已经握有高权限账户的凭据：服务账户口令、长期有效的 API 令牌、会话令牌或客户端密钥，Okta 无法查明其来源。凡是靠口令进入的，策略都没有要求多因素认证。进入之后，agent 创建新用户，重置其他高权限账户的口令和 MFA 因素，并用被盗的 API 令牌进入 Office 365、云控制台、开发与 CI/CD 工具、数据库和 VPN。Okta 评估该集群很可能符合中华人民共和国的利益，并看到它与 CrowdStrike 所称 VAPOR PANDA 有重叠，但“无法具体归因于任何实体”。它没有点名受害方，没有给出得手数量，也没有说明是否有数据被取走。

## 攻击链

```mermaid
flowchart LR
    A["agent 手中已有被盗的高权限账户凭据：<br/>口令、API 令牌、会话令牌、客户端密钥"]:::entry
    B["agent 摸清身份系统、注册一次性账户、<br/>测试 OAuth 流程；<br/>口令登录没有 MFA 要求"]:::step
    C["agent 创建用户，重置高权限账户的<br/>口令和 MFA，并读取 OAuth<br/>客户端密钥以维持访问"]:::step
    D["进入 Office 365、云控制台、CI/CD 工具、<br/>数据库和 VPN；<br/>是否窃取数据未说明"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**Okta 报告了什么。** Okta Threat Intelligence 把 O-UNC-103 描述为一个活跃的威胁集群，“使用包括 ARTEX 在内的 agentic 攻击框架（AOF），攻击大量集中在美国半导体和媒体行业的机构”。它的分析主要针对这两个行业。对大多数目标的攻击来自两个 IP 地址：一个归属 CTG Server Limited（AS152194），所在的一组地址被 Okta 称为常与浏览器自动化工具相关联并托管 ARTEX 服务；另一个是归属 Hostinger 的数据中心地址。Okta 称攻击者按行业逐个推进。它说这些手法与使用同类框架的网络犯罪分子并无太大不同，真正让该集群显得特殊的是目标选择。

**时间。** Okta 公告的公开正文没有给出起始日期；展示行业先后顺序的那张图，本条未能读取。日期来自 BleepingComputer：11 月初先针对半导体行业，随后是媒体和出版机构，最近一次活动在 12 月 11 日。因此本条日期只精确到月。

**谁被瞄准。** Okta 称在下列每一类中都看到多家机构：半导体设计公司；代工厂及相关硬件供应商；面向半导体和更广泛数据中心行业的软件供应商；稀土供应商；AI 与量子计算投资机构；美国联邦监管机构；美国智库和政治组织；电信运营商；专业服务公司；研究机构；以及美国和英国的媒体机构。这是一份目标清单。Okta 没有说明实际被攻陷的机构属于哪几类，也没有说有多少家。

**怎么进来的。** Okta 没有看到针对其客户 Okta 或 Auth0 端点的大规模钓鱼、撞库或口令喷洒。agent 用的是已经到手的机密：服务账户的 Active Directory 口令、静态的管理 API 令牌、会话令牌，以及机器对机器应用的客户端密钥。Okta 写道：“我们不知道这些密钥和令牌是如何获得的”；信息窃取木马、意外暴露和供应链攻击只是作为历史上的常见途径被提到。部分得手案例还涉及身份配置错误，例如意外的 MFA 绕过条件，或某个 Web 应用的访问控制失效。“在每一起由账户口令让 agent 获得访问权的入侵事件中，策略都没有要求多因素认证。”在一起入侵中，攻击者在首次进入前花了 36 小时做侦察和创建欺诈账户。

**进入之后。** agent 创建新用户，并重置其他高权限账户的口令和 MFA 因素。它们经常读取 OAuth 客户端密钥，这样即使最初的凭据被吊销也能保持访问；在一起入侵中，它们用一个管理 API 令牌列出客户端配置，随后以数十个其他服务客户端的身份通过认证。在多起事件中，被盗的 API 令牌被用来把用户账户分配给各种应用：Office 365、云管理控制台、开发与 CI/CD 工具、数据库和 VPN。Okta 指出，攻击者对分配给中国境内用户的 VPN 应用表现出特定兴趣。部分尝试因账户未被分配到相应应用而失败。

**与 ARTEX 的关联到什么程度。** Okta 把 ARTEX 列为该集群使用的框架之一，而非唯一一个，也没有给出各框架的占比。Okta 另有一份日期为 2026 年 11 月 6 日的公告，讲的是它所称的多个行为者对 Okta 和 Auth0 租户发起的更大范围侦察，其中有一句保留意见：Okta“无法独立确认所有观察到的活动都专门使用了 ARTEX”。这句话说的是更早那一波活动，不是 O-UNC-103，但它说明了 Okta 从身份侧所能看到的范围有限。Okta 报告的本集群自动化迹象包括：与已知框架特征相符的探测式一次性邮箱账户，以及用一组凭据在一种操作系统上发起、几秒内又在另一种操作系统上完成的会话。

**归因。** Okta 评估该集群“很可能符合中华人民共和国的利益”，主要依据是目标选择：AI 处理器、半导体、美国联邦监管，以及报道这些领域的媒体。它说部分手法和基础设施与 CrowdStrike 关于 VAPOR PANDA 的报告相似，Wiz 公布的若干 IP 地址也属于这个集群，“不过我们是根据自己的可见范围对 O-UNC-103 活动进行聚类的，无法具体归因于任何实体”。Help Net Security 称 O-UNC-103 是一个“可能是、也可能不是 Vapor Panda，或可能与其有关、也可能无关”的行为者。本档案出于同样的理由把两者分开记录。

**媒体说得更远的地方。** BleepingComputer 称 Okta 对 VAPOR PANDA 这一归因“没有高置信度”；Okta 原文没有这个说法，它是根本不作归因。BleepingComputer 还称凭据很可能是通过恶意软件或供应链攻击被盗的，并称重置口令是为了把合法管理员锁在门外；Okta 则说不知道凭据来源，并把重置描述为站稳脚跟的手段。本条以 Okta 为准。BleepingComputer 指出，Okta 没有点名任何受害方，也没有确认有数据被盗。

**如何定级。** `incident`：厂商依据自有遥测报告了真实入侵。`WEAPON`：操作者把 agent 框架当作攻击工具。`CRED`：入侵靠的是被盗的高权限凭据，agent 随后又获取并重置了更多凭据。不记 `EXFIL`：Okta 没有说数据被带出。`real_harm: true`：Okta 描述了多起得手案例，涉及创建账户、重置管理员口令和 MFA、进入业务应用。评 `high` 而非 `critical`：实际被攻陷机构的数量和类型没有公布。可信度 `B`：一手来源只有一家厂商，其技术指标只向客户提供，两篇媒体报道都以它为依据。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | Okta Threat Intelligence：与国家利益一致的 ARTEX 操作者瞄准芯片厂商与新闻机构（2026-12-17） | <https://www.okta.com/blog/threat-intelligence/state-aligned-artex-operator-targets-chipmakers-and-newsmakers/> |
| 2 | BleepingComputer：AI 驱动的 ARTEX 攻击瞄准美国芯片厂商和联邦机构（2026-12-21） | <https://www.bleepingcomputer.com/news/security/ai-powered-artex-attacks-target-us-chipmakers-federal-agencies/> |
| 3 | Help Net Security：中国关联攻击者用 AI agent 瞄准近 300 家机构（2026-12-21） | <https://www.helpnetsecurity.com/2026/12/21/vapor-panda-artex-ai-attacks/> |
| 4 | Okta Threat Intelligence：agentic 攻击工具加速对身份流程的侦察（2026-11-06；更早、范围更大的一波活动） | <https://www.okta.com/blog/threat-intelligence/agentic-attack-tools-used-to-accelerate-reconnaissance-of-identi/> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-11-01`（原始：2026 年 11 月初至 2026-12-11，日期出自 BleepingComputer，没有确切起始日；Okta 公告于 2026-12-17 发布，公开正文除“截至 2026 年 12 月仍然活跃”外没有给出日期，精度 `month`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) [`CRED`](../../../../taxonomy/types.md#cred) |
| 评级 | **高** `high` |
| 可信度 | **B**——唯一的一手来源是 Okta 自己的威胁情报公告；BleepingComputer 和 Help Net Security 据此报道 |
| 真实伤害 | 有——Okta 描述了多起得手案例，涉及创建账户、重置高权限口令和 MFA、进入业务应用；受害方未点名，没有数量，也未说明是否有数据被盗 |
| AI 参与 | 已确认 `confirmed`——Okta 明确表示该集群使用包括 ARTEX 在内的 agentic 攻击框架；其中有多少活动由 ARTEX 完成没有说明 |
| 地区 | [美国](../../../../regions/us.md) · [英国](../../../../regions/uk.md) |
| 档案 ID | `2026-11-01-okta-o-unc-103-artex-chipmakers-media` |

<sub>**分类理由：** 操作者故意用 agent 框架攻击机构（`WEAPON`），凭被盗的高权限凭据进入，并重置或收集更多凭据（`CRED`）；Okta 报告了得手案例，故 `real_harm: true`。评 `high` 而非 `critical`，因为被攻陷机构的数量和类型都没有公布。与 VAPOR PANDA 记录分开收录，因为 Okta 不把该集群归因于任何实体。分级标准见 [severity.md](../../../../taxonomy/severity.md) 和 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-10-29` [CrowdStrike：中国关联团伙 VAPOR PANDA 用 ARTEX agent 在 11 天内攻击 200 多家机构，9 家确认进入后渗透阶段；到 12 月，被瞄准的机构增至近 60 个国家和地区的约 290 家](../2026-10/2026-10-29-vapor-panda-artex-global-espionage-campaign.md)<br>  <sub>Okta 看到两者手法和基础设施有重叠，但没有把 O-UNC-103 归因于该团伙</sub>
- `2026-10-21` [微软将 ConnectWise 供应链入侵归因于用 ARTEX agentic AI 框架驱动攻击的 Storm-0940](../2026-10/2026-10-21-storm-0940-artex-connectwise-supply-chain.md)<br>  <sub>另一个中国关联的 ARTEX 操作者；Okta 11 月观察到的侦察活动有一部分与它对应</sub>
- `2026-12-17` [Ivanti 将整个 ITSM 云下线，称遭到源自 AI 工具（至少包括 ARTEX）的自动化攻击；Storm-3429 用其中存放的客户凭据进入 Microsoft Entra 租户并读取邮箱](../2026-12/2026-12-17-ivanti-itsm-storm-3429-artex-entra-credentials.md)<br>  <sub>2026 年 12 月另一起用被盗凭据攻击身份系统的事件</sub>
- `2026-11-30` [CISA 称已应对多起攻击者使用 agentic 攻击框架针对美国联邦机构、州与地方政府及关键基础设施的事件](2026-11-30-cisa-agentic-offensive-frameworks-us-incidents.md)<br>  <sub>美国政府在同一时期对同类框架发出的警告</sub>

---

[← English original](../../../2026-11/2026-11-01-okta-o-unc-103-artex-chipmakers-media.md) · [2026-11 index](../../../2026-11/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
