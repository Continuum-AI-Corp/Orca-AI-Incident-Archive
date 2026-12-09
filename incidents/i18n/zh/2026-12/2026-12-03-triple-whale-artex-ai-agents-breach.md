---
id: 2026-12-03-triple-whale-artex-ai-agents-breach
lang: zh
source: incidents/2026-12/2026-12-03-triple-whale-artex-ai-agents-breach.md
title: "Triple Whale 称使用 ARTEX 框架的 AI agent 攻入其系统：约三分之一电商客户的消费者数据外泄，多达 7.4 万家商家的 CRM 联系信息被取走并被用于钓鱼"
summary: |
  **2026 年 12 月 3 日，美国电商数据分析公司 Triple Whale（其平台保存着 Shopify 品牌的订单与消费者数据）就其 11 月 20 日首次承认的入侵事件发布完整说明，称“攻击是由使用 ARTEX 框架的 AI agent 实施的”。** 它在 10 月 31 日发现部分内部系统遭未授权访问，11 月 1 日遏止了攻击，并吊销凭据、轮换 API 令牌和密钥。约三分之一的客户受到不同程度的影响：对这些品牌而言，攻击者可能访问了其顾客的姓名、电子邮件地址、电话号码、住址、消费金额和订单明细，但不涉及密码、银行账户或完整支付卡信息。公司自 11 月 3 日起通知受影响品牌。12 月 2 日，公司发现同一攻击者还进入了其自用 CRM 的部分内容，其中有商家的店铺名称、联系信息、内部营收数据和已接入的集成；公司认为攻击者可能掌握多达 7.4 万家商家的员工电子邮件地址，部分商家已收到攻击者发来的钓鱼邮件。欧洲和日本的下游品牌也发布了各自的公告，包括意大利设计家居品牌 Alessi 和土屋鞄製造所旗下品牌 objcts.io。Triple Whale 点名了框架，但没有公布任何指标或攻击手法，也没有说明攻击者如何进入。
---

# Triple Whale 称使用 ARTEX 框架的 AI agent 攻入其系统：约三分之一电商客户的消费者数据外泄，多达 7.4 万家商家的 CRM 联系信息被取走并被用于钓鱼

<sub>Triple Whale says AI agents using the ARTEX framework breached it: shopper data of about a third of its e-commerce clients exposed, and CRM contacts for up to 74,000 merchants taken and used for phishing</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

## 概要

**2026 年 12 月 3 日，美国电商数据分析公司 Triple Whale（其平台保存着 Shopify 品牌的订单与消费者数据）就其 11 月 20 日首次承认的入侵事件发布完整说明，称“攻击是由使用 ARTEX 框架的 AI agent 实施的”。** 它在 10 月 31 日发现部分内部系统遭未授权访问，11 月 1 日遏止了攻击，并吊销凭据、轮换 API 令牌和密钥。约三分之一的客户受到不同程度的影响：对这些品牌而言，攻击者可能访问了其顾客的姓名、电子邮件地址、电话号码、住址、消费金额和订单明细，但不涉及密码、银行账户或完整支付卡信息。公司自 11 月 3 日起通知受影响品牌。12 月 2 日，公司发现同一攻击者还进入了其自用 CRM 的部分内容，其中有商家的店铺名称、联系信息、内部营收数据和已接入的集成；公司认为攻击者可能掌握多达 7.4 万家商家的员工电子邮件地址，部分商家已收到攻击者发来的钓鱼邮件。欧洲和日本的下游品牌也发布了各自的公告，包括意大利设计家居品牌 Alessi 和土屋鞄製造所旗下品牌 objcts.io。Triple Whale 点名了框架，但没有公布任何指标或攻击手法，也没有说明攻击者如何进入。

## 攻击链

```mermaid
flowchart LR
    A["10 月 31 日：使用 ARTEX 框架的<br/>AI agent 未经授权访问<br/>Triple Whale 内部系统"]:::entry
    B["约三分之一客户的消费者数据可被访问：<br/>姓名、邮箱、电话、<br/>住址、消费金额、订单"]:::step
    C["同一攻击者还进入部分 CRM：<br/>多达 7.4 万家商家的员工邮箱、<br/>营收数据、已接入集成"]:::step
    D["11 月 1 日遏止；美国、欧洲和日本的品牌<br/>通知各自顾客；商家收到<br/>攻击者的钓鱼邮件"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**公司背景。** Triple Whale 向电商品牌提供归因、数据分析与 AI 工具。它以 Shopify 应用的形式接入这些品牌（其公告提到了自己的 Shopify API 访问和应用商店上架），平台保存着这些品牌的订单与消费者数据。

**Triple Whale 的说法。** 联合创始人 Maxx Blank 12 月 3 日的公告写道：“On October 31, we detected unauthorized access to some of our internal systems. The attack was carried out by AI agents using the ARTEX framework.”（10 月 31 日，我们发现部分内部系统遭未授权访问。攻击是由使用 ARTEX 框架的 AI agent 实施的。）公告还说，FBI 今年秋天就该框架发出过警告，Google 和微软已把它与数十个行业的入侵联系起来，“these agents try many paths at once, around the clock, much faster than a human attacker could”（这些 agent 会同时尝试多条路径，昼夜不停，速度远超人类攻击者）。攻击于 11 月 1 日被遏止；Triple Whale“revoked credentials and rotated every API token and key where possible”（吊销了凭据，并尽可能轮换了所有 API 令牌和密钥），并与外部数字取证公司合作确认哪些数据属于哪个品牌。

**消费者数据。** “About a third of our clients were affected, to different degrees.”（约三分之一的客户受到不同程度的影响。）对这些品牌而言，“the attacker could have accessed their customers' names, email addresses, phone numbers, home addresses, purchase amounts and order details”（攻击者可能访问了其顾客的姓名、电子邮件地址、电话号码、住址、消费金额和订单明细），具体字段因品牌而异。“No passwords, bank account details or full payment card details were accessed.”（密码、银行账户信息和完整支付卡信息均未被访问。）公司自 11 月 3 日起逐一通知受影响品牌；没有收到通知的品牌，其顾客个人数据未受影响。Triple Whale 尚未公布受影响消费者的总数。

**CRM 方面的发现。** 2026 年 12 月 2 日，公司发现原攻击者还访问了“limited systems we use to run our own business, including parts of our CRM”（我们自身营运所用的少数系统，包括 CRM 的部分内容），其中有店铺名称和含用户邮箱在内的联系信息、用于定价和客户分群的内部营收数据，以及各店铺接入了哪些集成。“We believe the attacker may have employee email addresses for up to 74,000 merchants … Some of you have already received these emails.”（我们认为攻击者可能掌握多达 7.4 万家商家的员工电子邮件地址……部分商家已经收到了这类邮件。）Triple Whale 称这不是一起新的攻击，正在设法下架攻击者的钓鱼网站（浏览器已对其显示钓鱼警告）并封锁发信地址，真正的邮件只会来自 `@triplewhale.com`。

**披露过程。** 公司自 11 月 3 日起通知受影响品牌，但直到 11 月 20 日才公开发声；iThome 报道该声明发在 X 上，emailexpert 指出其中没有说明攻击手法。12 月 3 日的公告是首次点名 ARTEX。事件发生后 Triple Whale 在 Shopify 应用商店的上架一直处于下架状态。

**下游公告。** 据 iThome 报道，意大利知名设计家居品牌 Alessi 和日本皮革制品商土屋鞄製造所旗下品牌 objcts.io 于 11 月 27 日发布了各自的资安事件公告。Alessi 因无法确认实际受影响的个别消费者，出于预防通知了其官方网店的全部顾客；objcts.io 则称可能涉及 80,802 笔顾客资料，实际外泄人数仍在调查。两家都已停止向 Triple Whale 提供数据，并向各自的个人数据保护主管机关通报。

**应对措施。** Triple Whale 列出的措施包括：收紧内部服务权限，加强网络边缘和构建流水线的防护，增加 SQL 注入防护与扫描，转向零信任架构，扩大部署 Wiz 产品，引入 OpenAI 的 Daybreak 发现和修补漏洞，用 AI agent 持续扫描系统和日志，强制 Google SSO 或双因素登录，以及加入速率限制。一家独立安全公司已核验了修复，另一家公司将在六周内对其进行压力测试。

**未知的部分。** 攻击者如何进入；Triple Whale 依据什么判断是 ARTEX；受影响消费者的人数；消费者数据（不同于已被用于钓鱼的商家联系信息）是否已被兜售或滥用；攻击者是谁。

**如何定级。** `incident`：公司确认遭入侵，客户品牌也在通知各自的消费者。`WEAPON`：公司把攻击归于在攻击型 agent 框架上运行的 AI agent。`EXFIL`：商家联系数据已离开公司，并已被用于钓鱼。`high`：一个服务众多品牌的平台上约三分之一客户的消费者个人数据，加上多达 7.4 万家商家的联系信息，且多个国家出现下游公告。`ai_involvement: confirmed` 依据的是受害方点名框架，与本档案收录的其他 ARTEX 案例一致；Triple Whale 没有公布任何指标。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | Triple Whale：An update on the Triple Whale security incident，Maxx Blank（2026-12-03；在线页面拦截自动读取，经 2026-12-07 的 Wayback 快照阅读） | <https://www.triplewhale.com/blog/security-incident-update> |
| 2 | iThome（2026-12-07，中文） | <https://www.ithome.com.tw/news/181081> |
| 3 | emailexpert（2026-12-04） | <https://emailexpert.com/triple-whale-breach-crm-74000-merchants/> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-12-03`（原始：Triple Whale 联合创始人 Maxx Blank 发布公告；2026-10-31 发现未授权访问，2026-11-01 遏止，2026-11-03 起通知受影响品牌，2026-11-20 首次公开声明，2026-12-02 发现 CRM 遭访问，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) [`EXFIL`](../../../../taxonomy/types.md#exfil) |
| 评级 | **高** `high` |
| 可信度 | **A**——Triple Whale 自己的公告；iThome 与 emailexpert 据此报道，iThome 另补充了两家下游品牌的公告 |
| 真实伤害 | 有——约三分之一客户的顾客个人数据可被访问；多达 7.4 万家商家的联系数据被取走并被用于钓鱼；下游品牌向顾客和监管机关通报 |
| AI 参与 | 已确认 `confirmed`——公司称攻击由使用 ARTEX 框架的 AI agent 实施；未公布指标 |
| 地区 | [美国](../../../../regions/us.md) · [全球](../../../../regions/global.md) |
| 档案 ID | `2026-12-03-triple-whale-artex-ai-agents-breach` |

<sub>**分类理由：** 一起经受害公司确认的入侵，公司将其归于在 ARTEX 框架上运行的 AI agent（`WEAPON`），商家联系数据被取走并被用于钓鱼（`EXFIL`），故为 `incident`、`real_harm: true`。评 `high`：一个多品牌平台约三分之一客户的消费者个人数据，加上多达 7.4 万家商家的联系信息，多个国家出现公告。`confidence: A`：公司自己的详细说明。ARTEX 归因出自公司本身，按此记录。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-10-03` [台湾 91APP 订单数据库遭入侵并发现 ARTEX 痕迹，最多涉及 1,329 个品牌的网店](../2026-10/2026-10-03-91app-commerce-cloud-artex-order-database-breach.md)<br>  <sub>另一家服务众多品牌、被 ARTEX 攻破的电商平台</sub>
- `2026-11-10` [Chainstack：ARTEX 驱动的入侵借一台未设认证、拥有集群管理员权限的内部 MCP 工具服务器打进生产环境](../2026-11/2026-11-10-chainstack-artex-unauthenticated-mcp-server.md)<br>  <sub>一个公布了 Triple Whale 没有公布的技术细节的受害方</sub>
- `2026-11-06` [WorkOS 将一起客户数据泄露追溯到某安全研究者逃逸的 ARTEX AI agent](../2026-11/2026-11-06-workos-escaped-artex-agent-breach.md)<br>  <sub>同一时期另一家为客户数据泄露点名 ARTEX 的公司</sub>

---

[← English original](../../../2026-12/2026-12-03-triple-whale-artex-ai-agents-breach.md) · [2026-12 index](../../../2026-12/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
