---
id: 2026-12-04-greece-government-services-ai-assisted-attack
lang: zh
source: incidents/2026-12/2026-12-04-greece-government-services-ai-assisted-attack.md
title: "希腊称国家核心数字政务系统遭遇其经历过的最严重攻击之一，部长称入侵尝试的模式与 AI 工具相似"
summary: |
  **希腊数字治理部于 2026 年 12 月 4 日（周五）表示，攻击者把目标对准了其信息系统与数字治理总秘书处的系统，即支撑 TAXISnet、在线税务服务及数百项其他政务应用的国家 IT 基础设施；12 月 10 日的新闻发布会上，部长 Dimitris Papastergiou 称这是“我们所面对的最严重事件之一”，并表示目前记录到的入侵尝试的模式“与人工智能工具相似”。** 总秘书 Dimosthenis Anagnostopoulos 称，当时系统内部未再记录到活动，但外部入侵尝试仍在持续：仅 12 月 9 日（周三）就在 10 至 15 分钟内记录到约 2 万次尝试，来自约 1,300 台计算机。该部称未发现公民个人数据泄露，服务也一直在运行，但应对措施带来了被其称为“升级”的停服：myAADE 税务门户 12 月 5 日停摆近三小时；12 月 9 日晚 9 点至午夜，TAXISnet 登录及税务、海关系统下线。政府宣布了 3.2 亿欧元的网络安全计划，并规定自 2027 年初起 TAXISnet 密码须每六个月强制更换。官方没有点名任何攻击者，并称没有证据支持与朝鲜有关的报道。此前在 11 月 30 日，外交部的非涉密电子邮件系统和司法部曾遭攻击，希腊媒体援引匿名消息人士称那次攻击使用了“先进的人工智能工具”；两者之间的关联未获证实。AI 判断没有附带任何公开的技术细节，因此 AI 参与记为 `unverified`。
---

# 希腊称国家核心数字政务系统遭遇其经历过的最严重攻击之一，部长称入侵尝试的模式与 AI 工具相似

<sub>Greece calls an attack on the state's core digital-government systems one of the most serious it has faced; the minister says the pattern of intrusion attempts resembles AI tools</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square)

> [!WARNING]
> **AI 参与未经证实。** 数字治理部自己的说法是，记录到的入侵尝试的模式“与人工智能工具相似”（希腊语原文：“προσιδιάζει σε εργαλεία Τεχνητής Νοημοσύνης”）；总秘书 Anagnostopoulos 拒绝透露攻击细节。没有公布任何工具、框架、攻击者、入侵入口或技术指标。美联社所说的“AI 辅助网络攻击”依据的是同一批官方表态；此前关于外交部和司法部遭袭时使用了“先进的人工智能工具”的说法，出自 Protothema 援引的匿名消息人士。因此记为 `ai_involvement: unverified`。本条记录的 `real_harm` 指应对期间公共服务的中断，而不是数据丢失：该部称未发现个人数据泄露。

## 概要

**希腊数字治理部于 2026 年 12 月 4 日（周五）表示，攻击者把目标对准了其信息系统与数字治理总秘书处的系统，即支撑 TAXISnet、在线税务服务及数百项其他政务应用的国家 IT 基础设施；12 月 10 日的新闻发布会上，部长 Dimitris Papastergiou 称这是“我们所面对的最严重事件之一”，并表示目前记录到的入侵尝试的模式“与人工智能工具相似”。** 总秘书 Dimosthenis Anagnostopoulos 称，当时系统内部未再记录到活动，但外部入侵尝试仍在持续：仅 12 月 9 日（周三）就在 10 至 15 分钟内记录到约 2 万次尝试，来自约 1,300 台计算机。该部称未发现公民个人数据泄露，服务也一直在运行，但应对措施带来了被其称为“升级”的停服：myAADE 税务门户 12 月 5 日停摆近三小时；12 月 9 日晚 9 点至午夜，TAXISnet 登录及税务、海关系统下线。政府宣布了 3.2 亿欧元的网络安全计划，并规定自 2027 年初起 TAXISnet 密码须每六个月强制更换。官方没有点名任何攻击者，并称没有证据支持与朝鲜有关的报道。此前在 11 月 30 日，外交部的非涉密电子邮件系统和司法部曾遭攻击，希腊媒体援引匿名消息人士称那次攻击使用了“先进的人工智能工具”；两者之间的关联未获证实。AI 判断没有附带任何公开的技术细节，因此 AI 参与记为 `unverified`。

## 攻击链

```mermaid
flowchart LR
    A["11 月 30 日：外交部非涉密邮件与<br/>司法部遭攻击（匿名消息人士称用了<br/>“先进 AI 工具”；关联未证实）"]:::entry
    B["12 月 4 日：发现针对总秘书处系统的攻击，<br/>这些系统支撑 TAXISnet 和数百项服务；<br/>据报攻击者此前几天已进入"]:::step
    C["12 月 5 日：myAADE 下线约 3 小时；12 月 9 日：<br/>10–15 分钟内约 2 万次尝试，来自约 1,300 台<br/>计算机；晚 9 点至午夜服务下线"]:::step
    D["12 月 10 日：部长称模式“与 AI 工具相似”；<br/>未发现数据泄露；3.2 亿欧元计划，<br/>TAXISnet 密码每六个月更换"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**发现与最初表态（12 月 4 日至 7 日）。** The Record 报道，针对支撑在线税务服务“及数百项其他政务应用”的国家 IT 基础设施的攻击于 12 月 4 日（周五）被发现，数字治理部当天表示正与国家网络安全局及其他机构合作，查明事件的性质和范围。Security Affairs 援引 BBC 称，攻击在周四或周五被发现，但据报攻击者在此前几天就已进入系统。12 月 5 日（周六），myAADE 税务门户下线近三小时；总秘书处将此归因于基础设施升级，没有把它与攻击联系起来。12 月 6 日（周日），Anagnostopoulos 在接受 ERT 采访时表示攻击仍在持续，敦促公民更改 TAXISnet 密码；被问及与朝鲜有关的报道时他说：“我们没有能确定攻击者是谁的信息。”他把防御 AI 辅助攻击比作“和电脑下一盘棋”。

**12 月 9 日的停服。** Protothema 报道，总秘书处将于 12 月 9 日（周三）晚 9 点至午夜对“其基础设施进行重大升级”，“目的是在近日总秘书处系统遭网络攻击之后确保服务正常运行”；期间不可用的包括 gov.gr 等服务的 TAXISnet 身份验证、总秘书处的互操作服务，以及 AADE 和财政部的 TAXISnet、ICISnet、ICIS 和 TAXIS 系统。BleepingComputer 补充了 12 月 12 日（周六）当地时间 06:30 至 09:30 的又一个停服窗口。

**数字治理部的说法（12 月 10 日）。** 该部关于新闻发布会的通稿称，两大优先事项是保持国家数字系统运行和防止任何个人数据泄露；根据目前的调查结果，未确认有公民个人数据泄露，数字服务也一直在运行。Anagnostopoulos 表示，虽然系统内部目前未记录到活动，但外部入侵尝试仍在继续，他举例说仅 12 月 9 日（周三）就在 10 至 15 分钟内记录到约 2 万次尝试，来自约 1,300 台计算机。Papastergiou 表示，随着 AI 自动化改变攻击的速度和复杂度，网络安全正进入新时代，“记录到的尝试的模式与 AI 工具相似”，新的漏洞可能在极短时间内出现并被利用。他说评估事件需要分析数百万份日志文件，从第一天起事件就被定性为非常严重。调查由国家网络安全局和一家专业网络防御公司参与。该部公布了 3.2 亿欧元的一揽子项目（政府 SOC 及其扩展、DDoS 防护、新的数据中心和灾备基础设施、若干机构的 SOC 服务和市政项目），规定自 2027 年初起 TAXISnet 密码须每六个月强制更换、分三个月逐步实施，并为财产申报服务及其他应用引入一次性密码验证。该部称财产申报服务的临时停用与计划中的升级工作有关。

**美联社的说法。** 美联社同日报道，希腊宣布了新的措施，“此前发生了一次被描述为该国历史上最严重之一的 AI 辅助网络攻击”，攻击“于上周被发现”，并“促使政府在周三深夜将其数字服务下线数小时”。Anagnostopoulos 拒绝透露细节，但表示“他们试图控制系统这一事实让我们相信，这是一次针对我们整个系统、针对我们所有人、针对我们国家的攻击”。Papastergiou 称当下是一个“完全不同”的时期，并表示这次攻击与近期关于加密保护日益脆弱的警告无关。希腊官员没有公开点名任何团伙或国家。

**11 月 30 日的部委遭袭。** Protothema 于 12 月 1 日报道，外交部和司法部在前一天遭到攻击；在外交部，攻击者只接触到了非涉密电子邮件系统，政府消息人士称这些事件“即便有意义也很小”。报道称官员担心一种“机器发动攻击”的模式，并称“据 protothema.gr 获得的信息，攻击者使用了先进的人工智能工具获取访问权限”。The Record 称希腊网络安全机构负责人暗示，一个已知的中国黑客组织可能是那几次攻击的幕后黑手；Security Affairs 援引一名匿名消息人士对路透社的说法称，中国黑客有嫌疑。当局没有说明部委遭袭与总秘书处遭袭是否有关联。

**各方说法的出入。** 该部称数字服务一直在运行，而美联社称攻击促使政府将其下线数小时；官方通告把每次停服都说成升级。美联社称新的密码和多因素认证规则自 1 月 1 日起实施；该部称每六个月强制更换密码从 2027 年初开始、分三个月逐步实施。BleepingComputer 称 12 月 9 日的数字是“仅仅 15 分钟内”2 万次尝试；该部说的是 10 至 15 分钟。发现时间分别被说成周四或周五（Security Affairs 援引 BBC）、周五（The Record）和“上周”（美联社）。

**尚不清楚的事项。** 除尝试的模式之外，AI 判断还依据了什么；入侵入口是什么、攻击者在被发现前走到了哪一步；11 月 30 日的部委遭袭和 12 月 9 日的入侵尝试是否属于同一行动；攻击者是谁。

**如何分级。** `incident`：政府确认其核心数字政务基础设施遭到攻击，称之为所经历过的最严重事件之一，并在应对期间将全国性的税务和身份验证服务下线。`WEAPON`，因为部长把攻击模式归于 AI 工具。`real_harm: true` 针对公共服务中断；未发现数据泄露。`high`：国家层面的政府基础设施遭攻击，服务中断，但没有确认的数据泄露。可信度 `A`：该部自己的通稿，以及美联社、The Record、Security Affairs、Protothema 和 BleepingComputer。`ai_involvement: unverified`，见上方警告。本条涵盖 12 月 4 日的发现及至 12 月 10 日的应对，11 月 30 日的部委遭袭作为可能相关但未证实的早前事件一并记录。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | 希腊数字治理与人工智能部：关于网络攻击的新闻发布会通稿（2026-12-10，希腊语） | <https://www.mindigital.gr/archives/9475> |
| 2 | 美联社，经 NY1 转载（2026-12-10） | <https://ny1.com/nyc/all-boroughs/ap-top-news/2026/12/10/greece-tightens-cybersecurity-after-major-ai-assisted-attack-on-government-services> |
| 3 | The Record（2026-12-07） | <https://therecord.media/greece-tax-portal-myaade-disruption> |
| 4 | Security Affairs（2026-12-06） | <https://securityaffairs.com/204752/intelligence/greece-takes-tax-portal-offline-after-cyberattack-on-government-systems.html> |
| 5 | Protothema（2026-12-01） | <https://en.protothema.gr/2026/12/01/greece-reviews-cyber-defences-after-attacks-on-foreign-and-justice-ministries/> |
| 6 | Protothema（2026-12-06） | <https://en.protothema.gr/2026/12/06/cyberattack-on-greek-government-systems-ongoing-as-official-urges-users-to-change-taxisnet-passwords/> |
| 7 | Protothema（2026-12-09） | <https://en.protothema.gr/2026/12/09/government-digital-services-to-go-offline-from-9pm-to-midnight-after-cyberattack/> |
| 8 | BleepingComputer（2026-12-11；报道捷克政府遭袭，其中一节关于希腊） | <https://www.bleepingcomputer.com/news/security/czech-government-shuts-down-it-systems-to-contain-cyberattack/> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-12-04`（原始：数字治理部发现并首次通报对信息系统与数字治理总秘书处的攻击，当天为周五；据报攻击者此前几天已进入。相关：2026-11-30 外交部和司法部遭袭；2026-12-05 myAADE 税务门户下线约 3 小时；2026-12-09 21:00–24:00 依赖 TAXISnet 的服务下线，当天记录到来自约 1,300 台计算机的约 2 万次入侵尝试；2026-12-10 新闻发布会作出 AI 判断；2026-12-12 又一个升级窗口，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) |
| 评级 | **高** `high` |
| 可信度 | **A**——数字治理部自己的通稿；美联社、The Record、Security Affairs、Protothema 和 BleepingComputer |
| 真实伤害 | 有——应对期间全国性的税务、海关和身份验证服务下线数小时；据该部称未发现个人数据泄露 |
| AI 参与 | 未经证实 `unverified`——部长称尝试的模式“与 AI 工具相似”；没有公布工具或证据 |
| 地区 | [欧洲](../../../../regions/eu.md) |
| 档案 ID | `2026-12-04-greece-government-services-ai-assisted-attack` |

<sub>**分类理由：** 政府确认其全国性数字政务基础设施遭到攻击，部长把攻击模式归于 AI 工具（`WEAPON`），故为 `incident`；`real_harm: true` 针对的是服务中断，而不是数据丢失。评 `high`：国家层面的基础设施遭攻击，有停服，但没有确认的数据泄露。`ai_involvement: unverified`，因为这一归因是官方根据攻击模式作出的推断，没有公布任何技术内容。本档案没有希腊单独的地区代码，因此与其他单一欧洲国家的记录一样归入欧洲。分级标准见 [severity.md](../../../../taxonomy/severity.md) 和 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-11-26` [英国就业与养老金部遭网络攻击后下线服务，首相称攻击由 AI 工具促成](../2026-11/2026-11-26-uk-dwp-cyberattack-ai-enabled.md)<br>  <sub>另一国政府在部长们归因于 AI 工具的攻击后下线服务</sub>
- `2026-11-25` [加拿大称疑似使用 AI 工具的攻击者攻破其 NEXCOL 出口许可系统，约 12.5 万份文件受影响](../2026-11/2026-11-25-canada-nexcol-export-permit-breach.md)<br>  <sub>几天前另一国政府作出的 AI 归因</sub>
- `2026-10-22` [欧盟委员会确认遭 AI 辅助网络攻击：多个应用下线，EU Academy 用户数据泄露](../2026-10/2026-10-22-european-commission-ai-assisted-cyber-campaign.md)<br>  <sub>另一个同样以下线应用作为应对的欧洲公共机构</sub>
- `2026-10-29` [CrowdStrike：中国关联团伙 VAPOR PANDA 用 ARTEX agent 在 11 天内攻击 200 多家机构，9 家确认进入后渗透阶段；到 12 月，被瞄准的机构增至近 60 个国家和地区的约 290 家](../2026-10/2026-10-29-vapor-panda-artex-global-espionage-campaign.md)<br>  <sub>记述了一次对希腊政府机构的 ARTEX 入侵；官方没有把它与本次事件联系起来</sub>

---

[← English original](../../../2026-12/2026-12-04-greece-government-services-ai-assisted-attack.md) · [2026-12 index](../../../2026-12/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
