---
id: 2026-11-11-autopay-poland-ai-assisted-breach
lang: zh
source: incidents/2026-11/2026-11-11-autopay-poland-ai-assisted-breach.md
title: "波兰支付公司 Autopay 称入侵者借助 AI 支持的自动化访问了支付数据，多家银行冻结并更换客户银行卡"
summary: |
  **2026 年 11 月 11 日，波兰支付公司 Autopay 发现其基础设施以及部分已处理支付的数据遭到未授权访问，并称这次攻击由 AI 支持的自动化推动。** 两天后公司公开了此事。其安全经理对安全网站 Sekurak 表示：“我们有证据表明，攻击者使用了由 AI 支持的自动化”，并描述了数秒内对数十个资源的连续操作、每次被拦截后立即更换路径，以及现场编写、带有 AI 生成代码特征的工具。Autopay 没有公布这些证据，也没有点名任何工具。发给客户的通知列出了电子邮箱、充值所用的电话号码、IP 地址和支付卡数据。公司称尚未确认数据被复制或使用，但不能排除，也没有说明有多少人受影响。多家银行冻结并补发银行卡，或加强了验证。12 月 21 日，金融监管机构 KNF 对记者表示，包括 ARTEX 在内的 AI 工具正在助长针对该行业的攻击；没有来源把 ARTEX 与 Autopay 联系起来。12 月下旬，KNF 称没有收到与此次入侵直接相关的未授权交易报告。
---

# 波兰支付公司 Autopay 称入侵者借助 AI 支持的自动化访问了支付数据，多家银行冻结并更换客户银行卡

<sub>Polish payment company Autopay says intruders using AI-supported automation reached payment data; banks block and replace customers' cards</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: B](https://img.shields.io/badge/confidence-B-2359A8?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square)

> [!WARNING]
> **AI 参与未获独立证实。** 依据只有 Autopay 自己的说法：“我们有证据表明，攻击者使用了由 AI 支持的自动化”。公司没有公布这些证据，也没有点名任何工具、模型或 agent，也没有研究者或主管部门就此次攻击予以证实。因此记为 `ai_involvement: unverified`，与 Bell Canada 和 HelloFresh 条目的处理相同。

## 概要

**2026 年 11 月 11 日，波兰支付公司 Autopay 发现其基础设施以及部分已处理支付的数据遭到未授权访问，并称这次攻击由 AI 支持的自动化推动。** 两天后公司公开了此事。其安全经理对安全网站 Sekurak 表示：“我们有证据表明，攻击者使用了由 AI 支持的自动化”，并描述了数秒内对数十个资源的连续操作、每次被拦截后立即更换路径，以及现场编写、带有 AI 生成代码特征的工具。Autopay 没有公布这些证据，也没有点名任何工具。发给客户的通知列出了电子邮箱、充值所用的电话号码、IP 地址和支付卡数据。公司称尚未确认数据被复制或使用，但不能排除，也没有说明有多少人受影响。多家银行冻结并补发银行卡，或加强了验证。12 月 21 日，金融监管机构 KNF 对记者表示，包括 ARTEX 在内的 AI 工具正在助长针对该行业的攻击；没有来源把 ARTEX 与 Autopay 联系起来。12 月下旬，KNF 称没有收到与此次入侵直接相关的未授权交易报告。

## 攻击链

```mermaid
flowchart LR
    A["进入 Autopay；<br/>根本原因和起始时间<br/>均未披露"]:::entry
    B["据 Autopay 称，AI 支持的自动化：<br/>数秒内操作数十个资源，<br/>每次被拦截后立即换路径"]:::step
    C["经由监控、CI/CD、部署<br/>和密码管理系统移动，<br/>多用合法凭据"]:::step
    D["访问到部分支付数据，<br/>包括卡数据；复制未获确认；<br/>银行更换银行卡"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**Autopay 披露了什么。** 据 Sekurak 引用的 11 月 13 日公开通告，Autopay 称其于 11 月 11 日发现基础设施以及部分已处理支付的数据遭到未授权访问。公司封堵了访问、加固了系统，并正在直接通知相关客户。通告还说：“到目前为止，我们没有确认数据被复制或使用，但不能完全排除这种可能”（“Do tej pory nie potwierdziliśmy skopiowania czy wykorzystania danych, ale nie możemy tego całkowicie wykluczyć”）。Autopay 处理在线支付，受 KNF 监管。发言人对 RMF24 表示，交易未受影响，已通报个人数据保护局（UODO）、警方和 CSIRT KNF。

**AI 说法的依据。** 最完整的说明是公司安全经理发给 Sekurak 的消息，于 11 月 13 日晚间发布。消息称，在“潜伏期”之后，活动急剧加速：“数秒内对数十个资源进行一系列操作，每次被拦截后立即更换路径，以及针对我们的环境临时编写的工具”，其中一些内容带有 AI 生成代码的特征。随后写道：“我们有证据表明，攻击者使用了由 AI 支持的自动化。”（“Mamy dowody, że sprawcy korzystali z automatyzacji wspieranej przez AI.”）Sekurak 将该消息概括为：极有可能使用了 LLM。发言人称这是“一种全新类型的攻击，大规模使用了人工智能工具”。两人都没有点名工具、模型或 agent 框架，也没有说明有多少决策是攻击者自己作出的。

**入侵者如何移动。** 据同一消息，他们借助环境默认信任的系统在各区域之间穿行：监控、CI/CD、自动化部署和密码管理。大多数操作使用合法凭据和管理工具，因此每一步单独看都像普通的管理员工作，没有触发常规告警。工作站没有遭到攻击，公司称没有使用恶意软件或钓鱼。公司已吊销凭据，隔离并重建了被攻击的服务器。

**哪些数据。** 客户通知列出了电子邮箱、电话号码（如付款是为手机充值）、IP 地址以及所用支付卡的数据。新闻网站 money.pl 援引 Niebezpiecznik 称，Autopay 告诉一名读者，涉及的内容包括卡号、有效期和 CVV2 码。被问及此事时，Autopay 对波兰通讯社 PAP 表示，不会公开说明涉及哪些卡片信息。公司没有披露有多少人收到通知。

**银行与主管机构的反应。** 国有银行 BGK 冻结并更换了可能受影响用户的银行卡，Allegro 冻结了 Visa 指出的 Allegro Pay 卡，其他银行增加了验证或监控。11 月 17 日，Autopay 在 CSIRT KNF 召集的会议上向 350 多名金融机构安全人员作了通报，并警告“这种攻击模式可能会在其他机构身上重演”。格但斯克地区检察院正在调查。12 月下旬，KNF 称没有收到与此事直接相关的已完成未授权交易的报告，Autopay 仍未确认数据被复制。

**KNF 更广泛的警告。** 12 月 21 日，KNF 主席 Jacek Jastrzębski 对记者表示，仅 11 月的攻击数量就超过了此前两年的总和（money.pl）。Insurance Journal 转载的 Bloomberg 报道则把这一数字表述为“11 月和 12 月初”针对波兰金融业的入侵尝试，并称据该监管机构说，攻击增多是由 AI 工具推动的，“包括黑客框架 ARTEX”。这一说法针对的是整个行业。本条读到的来源都没有说 Autopay 遭到的攻击使用了 ARTEX。

**尚不清楚的。** 攻击者最初如何、何时进入；他们是谁（对于是否有迹象指向特定国家或团伙，Autopay 既不证实也不否认）；用了什么工具；数据是否被复制；有多少人受影响。Autopay 称，完整的时间线和根本原因仍在分析中。其官网拒绝自动访问，因此本条的通告内容转引自 Sekurak 和媒体。

**如何定级。** `incident`：公司确认遭到入侵。`WEAPON`：公司称攻击者使用了 AI 支持的自动化。由于复制未获确认，不使用 `EXFIL`。`real_harm: true` 针对已确认的支付数据未授权访问，以及银行卡被冻结和更换。`high`：涉及一家支付服务商的卡数据，并引发多家银行应对，但没有公布人数，也没有确认的欺诈。`ai_involvement: unverified`，因为这只是受害方自己的说法：它称掌握证据，但证据没有公开，也没有点名工具，工具的自主程度不清楚。可信度 `B`：公司的说法经媒体转引，且没有任何技术内容可供独立核实。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | Sekurak（2026-11-13，后有更新，波兰语；引用公司通告、客户通知和安全经理的说明） | <https://sekurak.pl/autopay-zhackowane-mozliwy-wyciek-danych-finansowych/> |
| 2 | RMF24（2026-11-15，波兰语；公司发言人） | <https://www.rmf24.pl/zdrowie/news-cyberatak-na-autopay-mogly-wyciec-dane-klientow,nIdn,1026190> |
| 3 | XYZ / PAP（2026-11-22，波兰语；行业通报会与银行措施） | <https://xyz.pl/dzieje-sie/banki-reaguje-na-cyberatak-na-autopay-model-ataku-moze-zostac-powtorzony-wobec-innych-3898> |
| 4 | money.pl（2026-11-28，波兰语；卡号与 CVV2，援引 Niebezpiecznik） | <https://www.money.pl/finanse/hakerzy-mogli-przejac-numery-kart-i-kody-cvv2-nowe-informacje-po-wycieku-7355814187948128a.html> |
| 5 | money.pl（2026-12-21，波兰语；KNF 主席谈攻击增多） | <https://www.money.pl/gielda/lawinowy-przyrost-cyberatakow-knf-klientow-bankow-czeka-duza-zmiana-7364034967525856a.html> |
| 6 | Insurance Journal / Bloomberg（2026-12-22；KNF 谈 AI 工具与 ARTEX） | <https://www.insurancejournal.com/news/international/2026/12/22/896756.htm> |
| 7 | XYZ / PAP（2026-12-25，波兰语；KNF 未收到未授权交易报告，检方调查） | <https://xyz.pl/dzieje-sie/knf-nie-ma-sygnalow-o-nieautoryzowanych-transakcjach-po-cyberataku-na-autopay-1085> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-11-11`（原始：2026-11-11（Autopay 发现未授权访问；起始时间未披露）；2026-11-13 公开通告；2026-11-17 向金融业通报；2026-12-21 KNF 对记者讲话；2026-12-25 媒体报道 KNF 关于未授权交易的说法，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) |
| 评级 | **高** `high` |
| 可信度 | **B**——Autopay 自己的说法（由 Sekurak、RMF24 和 PAP 引用）以及 KNF 的表态；AI 使用的证据没有公开 |
| 真实伤害 | 有——支付数据（包括卡数据）遭未授权访问；银行冻结并更换银行卡；复制和欺诈均未获确认 |
| AI 参与 | 未经证实 `unverified`——Autopay 称有证据表明攻击使用了 AI 支持的自动化；没有点名工具，证据未公布 |
| 地区 | [欧洲](../../../../regions/eu.md)（波兰） |
| 档案 ID | `2026-11-11-autopay-poland-ai-assisted-breach` |

<sub>**分类理由：** 一家支付公司确认遭到入侵，并称攻击者使用了 AI 支持的自动化（`WEAPON`）。`real_harm: true` 针对支付数据遭访问和银行卡被更换。评 `high`：涉及卡数据并引发多家银行应对，但没有公布人数，也没有确认的欺诈。`ai_involvement: unverified`，因为受害方所称的证据没有公开。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-11-17` [SOCRadar：Strix 以及（据其评估）Cairn agent 攻破三家支付处理商，得到 737,793 个卡号，每个目标的模型成本约 3 美元](2026-11-17-strix-cairn-payment-processor-card-theft.md)<br>  <sub>数天后针对支付处理商的 AI agent 攻击，工具由研究人员记录在案；目前不知与 Autopay 有何关联</sub>
- `2026-10-06` [一款开源 agentic 渗透测试工具（ARTEX）被关联到韩国七家银行的入侵](../2026-10/2026-10-06-artex-ai-south-korea-banks.md)<br>  <sub>ARTEX 被关联到具体入侵的金融业案例；Autopay 一案尚无此类关联</sub>
- `2026-12-16` [CSG 因其认为是“AI 辅助网络攻击”的事件下线计费系统与 CSG Forte 支付系统，美国多个县、公用事业公司和租金平台的支付与账单服务中断](../2026-12/2026-12-16-csg-forte-payments-ai-assisted-cyberattack.md)<br>  <sub>另一家称自己遭到 AI 辅助攻击的支付公司</sub>

---

[← English original](../../../2026-11/2026-11-11-autopay-poland-ai-assisted-breach.md) · [2026-11 index](../../../2026-11/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
