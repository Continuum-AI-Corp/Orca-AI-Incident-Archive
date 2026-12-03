---
id: 2026-10-03-91app-commerce-cloud-artex-order-database-breach
lang: zh
source: incidents/2026-10/2026-10-03-91app-commerce-cloud-artex-order-database-breach.md
title: "台湾 91APP 订单数据库遭入侵并发现 ARTEX 痕迹，最多涉及 1,329 个品牌的网店"
summary: |
  **为零售品牌搭建和运营网店与 App 的台湾公司 91APP 表示，其 Commerce Cloud 平台中的一座订单数据库于 2026 年 10 月 3 日 11 时遭 AI 自动化渗透工具攻击、被非法存取，调查在系统内发现了 ARTEX 的痕迹。** 根据它 10 月 22 日公布的 18 天调查报告，破口是一个内部工具 Appsmith：其漏洞 91APP 未及时修补，攻击者由此进入内网，在内部 GitLab 上找到其中一座订单数据库的金钥，进而读取订单数据。91APP 于 10 月 4 日首次接到品牌客户通报消费者收到诈骗讯息，因诈骗内容与自家数据对不上，起初怀疑是该客户的 ERP 厂商；10 月 8 日成立紧急应变小组并引入外部团队，之后发现一台 CI 主机在 10 月 3 日有一支未授权的执行绪，于 10 月 14 日 23 时完全阻断入侵；10 月 15 日通报数位发展部，10 月 16 日发布重大讯息。10 月 29 日它公布最大可能影响范围为 1,329 个品牌、约 480 万名消费者——凡在 2025 年 4 月 4 日至 2026 年 10 月 14 日间在使用 91APP 系统的品牌官网或 App 下过单者均在其内——外泄的是姓名、电话、配送地址、电子邮件和订单记录，不含信用卡资料和会员密码。此前消费者已陆续收到冒用品牌名义、带有真实订单内容的诈骗讯息。91APP 董事长为延误提醒品牌致歉，公司承诺赔偿。记为 `incident` / `WEAPON` + `EXFIL` + `CRED` / `high` / `real_harm: true`。
---

# 台湾 91APP 订单数据库遭入侵并发现 ARTEX 痕迹，最多涉及 1,329 个品牌的网店

<sub>Taiwan's 91APP finds ARTEX traces after attackers took an order database behind up to 1,329 brands' online shops</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square)

## 概要

**为零售品牌搭建和运营网店与 App 的台湾公司 91APP 表示，其 Commerce Cloud 平台中的一座订单数据库于 2026 年 10 月 3 日 11 时遭 AI 自动化渗透工具攻击、被非法存取，调查在系统内发现了 ARTEX 的痕迹。** 根据它 10 月 22 日公布的 18 天调查报告，破口是一个内部工具 Appsmith：其漏洞 91APP 未及时修补，攻击者由此进入内网，在内部 GitLab 上找到其中一座订单数据库的金钥，进而读取订单数据。91APP 于 10 月 4 日首次接到品牌客户通报消费者收到诈骗讯息，因诈骗内容与自家数据对不上，起初怀疑是该客户的 ERP 厂商；10 月 8 日成立紧急应变小组并引入外部团队，之后发现一台 CI 主机在 10 月 3 日有一支未授权的执行绪，于 10 月 14 日 23 时完全阻断入侵；10 月 15 日通报数位发展部，10 月 16 日发布重大讯息。10 月 29 日它公布最大可能影响范围为 1,329 个品牌、约 480 万名消费者——凡在 2025 年 4 月 4 日至 2026 年 10 月 14 日间在使用 91APP 系统的品牌官网或 App 下过单者均在其内——外泄的是姓名、电话、配送地址、电子邮件和订单记录，不含信用卡资料和会员密码。此前消费者已陆续收到冒用品牌名义、带有真实订单内容的诈骗讯息。91APP 董事长为延误提醒品牌致歉，公司承诺赔偿。记为 `incident` / `WEAPON` + `EXFIL` + `CRED` / `high` / `real_harm: true`。

## 攻击链

```mermaid
flowchart LR
    A["AI 自动化渗透工具<br/>（发现 ARTEX 痕迹）<br/>打进未修补的内部工具 Appsmith"]:::entry
    B["攻击者进入内网；<br/>一台 CI 主机上运行了<br/>未授权执行绪（10/3）"]:::step
    C["在内部 GitLab 找到订单数据库金钥，<br/>用来存取 Commerce Cloud<br/>的一座订单数据库"]:::step
    D["最多 1,329 个品牌、约 480 万消费者的<br/>订单资料外泄；诈骗讯息<br/>引用真实订单"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**91APP 是谁。** 91APP（在台湾上柜，代号 6741）为品牌提供电商技术：品牌官网和 App 跑在它的 Commerce Cloud 平台上。这里一旦被攻破，平台上每个品牌的顾客都会受影响，所以影响范围既按人数算，也按品牌数算。

**91APP 讲述的时间线。** 10 月 4 日，一家品牌客户首次通报消费者收到诈骗讯息。第一次内部盘查没发现大规模外泄证据；诈骗讯息里的个资与 91APP 的数据对不上（名字、地址或订单内容不符），而通报的几家品牌用的是同一家 ERP 厂商，诈骗邮件中的个资又与其对得上，于是 91APP 先协助调查该 ERP 系统。10 月 7 日单日又有 5 家品牌通报，非 91APP 客户的品牌也收到类似讯息。10 月 8 日 91APP 成立紧急应变小组并决定委聘外部团队，10 月 9 日确认由奥义智慧科技（CyCraft）协助；连假期间大规模分析日志。10 月 14 日上午外部团队进驻，当晚发现一台 CI 主机在 10 月 3 日运行过一支未授权执行绪，确认 Commerce Cloud 的一座订单数据库遭存取。91APP 将遭入侵的工具下线、隔离网络、关闭数据库对外连线、停用遭冒用的账号并更换金钥，于 23 时确认入侵完全阻断。10 月 15 日依个资法通报数位发展部，并开始向客户说明。它 10 月 16 日在公开资讯观测站发布的重大讯息称 Commerce Cloud 数据库遭“自动化攻击”、部分资讯遭非法撷取、已报警、评估对营运无重大影响；当时尚未提及 AI 或 ARTEX。

**根因与 AI 关联。** 10 月 22 日的 18 天调查报告称攻击型态是 ARTEX 攻击：在系统内发现了 ARTEX 的痕迹——91APP 将其描述为一种 AI 自主渗透测试系统，能自动寻找漏洞、规划入侵路径、执行攻击和窃取资料；同日的新闻稿说发现的是“ARTEX 等工具痕迹”。主要破口是一个未更新的第三方内部工具 Appsmith，攻击者由此进入内网，在内部 GitLab 上找到一座订单数据库的金钥并成功入侵。91APP 已移除 Appsmith，更换内部系统权杖和数据库账号密码，重建 GitLab 权限，隔离测试与正式环境，限制 CI 主机与数据库网段的连线，并保留受骇主机轨迹供调查。它表示攻击工具的新颖不改变公司的责任。它还称 2026 年 9 至 10 月间，韩国多家银行、日本约 20 家企业和美国逾百家企业网站都遭同类工具攻击；这是 91APP 的说法，不属于它自己的取证结果。

**影响范围。** 10 月 29 日，91APP 公布最大可能影响范围：2025 年 4 月 4 日至 2026 年 10 月 14 日间在使用 91APP 系统的品牌官网或 App 下的线上订单，涉及 1,329 个品牌（含已结束营业的品牌）、约 480 万名消费者；数位时代报道的数字是 479 万。可能外泄的是姓名、电话号码、配送地址、电子邮件（如有填写）和订单记录；信用卡资讯和会员登入密码都不在被存取的数据库中，超商取货的订单也没有配送地址。91APP 表示无法判定哪些人的资料实际被取走，因此把整个范围都视为受影响。Marketing Cloud、91APP Payments 和 iCHEF 未受影响。

**后果。** 数位时代报道，消费者陆续收到冒用品牌名义、含有真实订单资讯的诈骗信。91APP 承诺补偿因本事件遭诈骗而有财产损失的消费者，也开放了个资损害补偿登记，并自 11 月 2 日起在取得品牌授权后，以电子邮件或简讯通知受影响消费者。董事长何英圻致歉，称 10 月 8 日成立紧急小组时就应同时提醒品牌。NOWnews 11 月 12 日报道，数位发展部表示台湾已有十多家企业和网络平台遭攻击、累计逾百万份个资受影响、近半数攻击事件与 AI 有关，并以 91APP 为例。

**如何定级。** `incident`：受害公司在监管申报和自有报告中承认的确认入侵。`WEAPON`：攻击工具是 AI 自动化渗透框架。`CRED`：决定性一步是从内部 GitLab 拿到数据库金钥。`EXFIL`：订单资料离开了公司并被用于诈骗。`real_harm: true`。评 `high` 而非 `critical`：被攻破的是一家公司，尽管它是承载众多品牌和数百万消费者的平台；不涉及支付资料和密码，480 万是最大可能范围而非确认损失。`confidence: A` 依据 91APP 自己的报告与申报。`ai_involvement: confirmed` 依据 91APP 关于发现 ARTEX 痕迹的说法；它没有公布这次入侵有多大比例由该工具完成。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | 91APP：遭受骇客攻击事件说明与后续补偿计划，18 天调查报告（2026-10-22，中文） | <https://91app.com/91app-202610-security-incident/> |
| 2 | 91APP：消费者个资损害补偿与通知说明，最大可能影响范围（2026-10-29 公布，2026-11-02 更新，中文） | <https://91app.com/91app-202610-security-incident-compensation/> |
| 3 | 91APP 新闻中心：91APP 公布《2026 遭受骇客攻击事件 18 天调查报告》（2026-10-22，中文） | <https://91app.com/blog/91app-202610-security-incident/> |
| 4 | iThome：91APP 遭骇事件查出 ARTEX 攻击痕迹（2026-10-22，中文） | <https://www.ithome.com.tw/news/179923> |
| 5 | 数位时代：91APP 最新调查，1329 家品牌、479 万名消费者受影响（2026-10-29，中文） | <https://www.bnext.com.tw/article/92753/91app-data-breach-compensation-security-measures> |
| 6 | NOWnews：数发部谈 AI 骇客攻击台湾企业，提及 91APP 案（2026-11-12，中文） | <https://www.nownews.com/news/6891817> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-10-03` → `2026-10-14`（原文：据 91APP，订单数据库于 2026-10-03 11:00 遭存取，2026-10-14 23:00 阻断入侵；2026-10-16 公开资讯观测站重大讯息；2026-10-22 18 天调查报告点名 ARTEX；2026-10-29 公布影响范围，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) [`EXFIL`](../../../../taxonomy/types.md#exfil) [`CRED`](../../../../taxonomy/types.md#cred) |
| 评级 | **高** `high` |
| 可信度 | **A**——受害公司自己的调查报告、影响范围公告和证交所申报；iThome、数位时代和 NOWnews 据此报道 |
| 真实伤害 | 有——最多 1,329 个品牌、约 480 万名消费者的订单资料外泄并被用于诈骗讯息；不含卡号和密码 |
| AI 参与 | 已确认 `confirmed`——91APP 称在系统内发现 ARTEX 痕迹；该工具完成了多大比例的入侵未公布 |
| 地区 | [台湾](../../../../regions/tw.md) |
| 档案 ID | `2026-10-03-91app-commerce-cloud-artex-order-database-breach` |

<sub>**分类理由：** 受害方确认的入侵：AI 自动化渗透框架（`WEAPON`）经未修补的内部工具进入，从 GitLab 拿到数据库金钥（`CRED`），读取订单数据库，其内容随后被用于诈骗（`EXFIL`），故 `real_harm: true`。评 `high` 而非 `critical`：被攻破的是单一公司，480 万为最大可能范围而非确认损失，且不涉及支付资料。 分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-10-06` [一款开源 agentic 渗透测试工具（ARTEX）被关联到韩国七家银行的入侵](2026-10-06-artex-ai-south-korea-banks.md)<br>  <sub>91APP 自己提到的韩国 ARTEX 入侵</sub>
- `2026-09-01` [JPCERT/CC 与 GMO Cybersecurity 将日本接连发生的网络服务入侵与 AI agent（包括 ARTEX）挂钩](../2026-09/2026-09-01-japan-serial-breaches-ai-agents-artex.md)<br>  <sub>91APP 引述的日本这波攻击，攻击基础设施上发现了 ARTEX</sub>
- `2026-08-12` [台湾 agent 蜂群入侵公开](../2026-08/2026-08-12-agent-tai-wan-feng-qun.md)<br>  <sub>更早一起发生在台湾的 agent 驱动入侵</sub>
- `2026-11-06` [WorkOS 将一起客户数据泄露追溯到某安全研究者逃逸的 ARTEX AI agent](../2026-11/2026-11-06-workos-escaped-artex-agent-breach.md)<br>  <sub>另一起公司确认、与 ARTEX 有关的客户数据泄露</sub>

---

[← English original](../../../2026-10/2026-10-03-91app-commerce-cloud-artex-order-database-breach.md) · [2026-10 index](../../../2026-10/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
