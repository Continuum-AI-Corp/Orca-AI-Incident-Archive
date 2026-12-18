---
id: 2026-12-02-us-state-unemployment-systems-ai-driven-attacks
lang: zh
source: incidents/2026-12/2026-12-02-us-state-unemployment-systems-ai-driven-attacks.md
title: "美国至少 17 个州的失业保险系统遭攻击、门户下线；马里兰州就其所称的 AI 驱动网络安全事件宣布进入紧急状态"
summary: |
  **自 2026 年 12 月初起，美国各州的失业保险系统遭到一波网络攻击：据 StateScoop 统计，至少 17 个州报告遭攻击或服务中断，堪萨斯、马里兰、密苏里、新泽西、宾夕法尼亚、得克萨斯和威斯康星等州的门户下线；12 月 11 日，马里兰州州长 Wes Moore “为应对近期一波人工智能（AI）驱动的网络安全事件”宣布全州进入紧急状态。** 新泽西州称，其于 12 月 2 日在单点登录服务器上发现异常活动后，下线了失业保险、残障、家庭假和工伤赔偿系统，这是有记录的最早一起事件；美联社和《华盛顿邮报》援引的一名政府官员把攻击开始时间定在 12 月 4 日（周五），称各州出现申领量激增、申领人电子邮箱和银行信息异常大量变更的情况，各州还报告了以已故者名义提交的欺诈性申领。美国劳工部 12 月 11 日表示，其监察长正在主导一项刑事调查，联邦网络基础设施未遭入侵；同日，社会保障局出于预防切断了各州与用于核验申领的联邦数据系统之间的连接。已确认的数据泄露规模有限且各州不一：新泽西 112 人；南卡罗来纳州雇主税务系统中约 2,400 名劳动者的部分记录；康涅狄格州的部分申领人账户。马里兰州州长和该州 IT 部长把攻击归因于使用 AI 的对手，Route Fifty 也报道称多个州向其表示曾遭“人工智能 agent”攻击；但劳工部的声明没有提到 AI，MS-ISAC 12 月 10 日的简报称许多受影响的州尚未确认有 AI 参与，也没有公布任何工具、攻击者或技术指标。因此 AI 参与记为 `unverified`。
---

# 美国至少 17 个州的失业保险系统遭攻击、门户下线；马里兰州就其所称的 AI 驱动网络安全事件宣布进入紧急状态

<sub>Attacks on unemployment-insurance systems in at least 17 US states take portals offline; Maryland declares a state of emergency over what it calls AI-driven cybersecurity incidents</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square)

> [!WARNING]
> **AI 参与未经证实。** 公开署名的归因来自马里兰州：州长 Moore 宣布紧急状态的新闻稿称这是“近期一波人工智能（AI）驱动的网络安全事件”，他后来又说攻击者利用了 AI 工具。Route Fifty 报道称“多个州”向其确认曾遭“人工智能 agent”攻击，但没有点名。另一方面，美国劳工部的声明没有提到 AI；康涅狄格、南卡罗来纳、新泽西和密西西比各州描述的是被盗身份、供应商漏洞、异常登录活动或一次“协同网络攻击”，都没有提到 AI；据 StateScoop，MS-ISAC 12 月 10 日的高层威胁简报指出，许多受影响的州尚未确认这波攻击中有 AI 参与。没有公布任何工具、框架、攻击者或指标。因此记为 `ai_involvement: unverified`。本条记录的 `real_harm` 指多个州的申领人无法使用失业救济服务，以及新泽西、南卡罗来纳和康涅狄格已确认的有限数据泄露；各州的事件是否属于同一场攻击行动尚未查明。

## 概要

**自 2026 年 12 月初起，美国各州的失业保险系统遭到一波网络攻击：据 StateScoop 统计，至少 17 个州报告遭攻击或服务中断，堪萨斯、马里兰、密苏里、新泽西、宾夕法尼亚、得克萨斯和威斯康星等州的门户下线；12 月 11 日，马里兰州州长 Wes Moore “为应对近期一波人工智能（AI）驱动的网络安全事件”宣布全州进入紧急状态。** 新泽西州称，其于 12 月 2 日在单点登录服务器上发现异常活动后，下线了失业保险、残障、家庭假和工伤赔偿系统，这是有记录的最早一起事件；美联社和《华盛顿邮报》援引的一名政府官员把攻击开始时间定在 12 月 4 日（周五），称各州出现申领量激增、申领人电子邮箱和银行信息异常大量变更的情况，各州还报告了以已故者名义提交的欺诈性申领。美国劳工部 12 月 11 日表示，其监察长正在主导一项刑事调查，联邦网络基础设施未遭入侵；同日，社会保障局出于预防切断了各州与用于核验申领的联邦数据系统之间的连接。已确认的数据泄露规模有限且各州不一：新泽西 112 人；南卡罗来纳州雇主税务系统中约 2,400 名劳动者的部分记录；康涅狄格州的部分申领人账户。马里兰州州长和该州 IT 部长把攻击归因于使用 AI 的对手，Route Fifty 也报道称多个州向其表示曾遭“人工智能 agent”攻击；但劳工部的声明没有提到 AI，MS-ISAC 12 月 10 日的简报称许多受影响的州尚未确认有 AI 参与，也没有公布任何工具、攻击者或技术指标。因此 AI 参与记为 `unverified`。

## 攻击链

```mermaid
flowchart LR
    A["12 月 2-4 日：针对各州失业救济门户的<br/>攻击开始（新泽西：单点登录异常活动）；<br/>马里兰称攻击由 AI 驱动"]:::entry
    B["申领量激增，包括以已故者名义申领；<br/>申领人邮箱和银行信息异常变更；<br/>至少 17 个州受影响"]:::step
    C["堪萨斯、马里兰、密苏里、新泽西、宾夕法尼亚、<br/>得克萨斯、威斯康星等州门户下线；12 月 11 日马里兰<br/>紧急状态、劳工部监察长刑事调查、社保局断开核验连接"]:::step
    D["申领人数日无法申领或周度认证；新泽西 112 人、<br/>南卡约 2,400 人、康州部分账户的数据泄露；<br/>未公布工具或攻击者"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**时间线。** 新泽西州劳动力发展部称，其于 12 月 2 日在单点登录服务器上发现异常活动后，下线了失业保险、临时残障、家庭假和工伤赔偿系统（StateScoop，12 月 10 日）；这是报道中有明确日期的最早一起事件，但它是否与后来的攻击属于同一行动尚未查明。据 Nextgov/Route Fifty 援引美联社和《华盛顿邮报》，一名政府官员称劳工部是在与各州的一次会议上（据 StateScoop 转述美联社的消息来源，为 12 月 9 日周三）获悉这些攻击的，攻击“据报从上周五开始”，即 12 月 4 日；StateScoop 12 月 15 日的统计同样从“12 月 4 日以来”计算受攻击的州。堪萨斯州称其于 12 月 7 日发现可疑活动，失业保险系统自 12 月 8 日起一直下线。到 12 月 9 日（周三）晚，美联社发现九个州（堪萨斯、马里兰、密苏里、新泽西、宾夕法尼亚、南卡罗来纳、南达科他、得克萨斯和威斯康星）的网站已下线，但不清楚每次下线是否都与攻击有关；StateScoop 独立核实其中七个州（堪萨斯、密苏里、新泽西、宾夕法尼亚、威斯康星、得克萨斯和马里兰）在 12 月 10 日仍处于下线状态。12 月 11 日（周五），马里兰州宣布紧急状态，劳工部发表声明，社会保障局断开了各州与其核验系统的连接。12 月 14 日（周一），康涅狄格州和密西西比州宣布在遭攻击后下线了各自的系统；12 月 15 日，密苏里州州长宣布紧急状态。

**各州的说法。** 马里兰州的新闻稿称，其失业保险系统 BEACON“仍暂时下线”，申领人无法提交申领或进行每周认证，并称“威胁行为者利用先进的 AI 工具，以快于防御方反应的速度发现并利用系统弱点”；Moore 说：“随着包括马里兰在内的全国各州面临协同的 AI 驱动网络安全事件，我们正在采取果断的全政府行动。”该行政令将马里兰国民警卫队征召为州服役，州政府还提到网络安全供应商的工作积压；Moore 称约 90% 的申领人在系统下线前已完成每周认证（StateScoop，12 月 11 日）。他在 12 月 14 日的一段视频中说，攻击者利用 AI 工具快速行动，马里兰正与 FBI 合作调查（StateScoop，12 月 14 日）。密苏里州首席信息官 John Laurent 对 StateScoop 说，“密苏里似乎正遭受其他州正在经历的同样攻击”，但尚未被攻破。威斯康星州预防性地下线了门户。康涅狄格州劳工部称，周末出现可疑活动后关闭了 ReEmployCT，正在调查“一起利用被盗身份实施欺诈的网络攻击的可能性”；关闭系统阻止了资金被盗，但部分申领人账户被访问，个人信息“可能已遭泄露”，系统下线期间不会发放失业救济金。密西西比州称已发现“一次针对其失业保险系统的协同网络攻击，属于影响全国失业救济系统的更大范围网络活动的一部分”。StateScoop 列出的报告服务中断或受影响的至少 17 个州为：康涅狄格、堪萨斯、缅因、马里兰、密歇根、密西西比、密苏里、新泽西、俄亥俄、宾夕法尼亚、南卡罗来纳、南达科他、得克萨斯、犹他、弗吉尼亚、威斯康星和怀俄明。有几个州只把下线描述为维护或“技术事件”。

**数据泄露。** 新泽西州称，其安全措施阻止了攻击者从系统中导出数据，但有 112 人的个人信息遭泄露，没有银行账户信息外泄。南卡罗来纳州就业与劳动力部称，一名未经授权的用户利用供应商的州失业保险税务系统（SUITS）中一个此前未知的漏洞，下载了包含约 2,400 名劳动者全名、单季度工资和社会安全号码后四位的文件；其救济金发放系统未受影响；在供应商发现另一个“正在另一个州被利用”的漏洞后，该部再次下线了 SUITS。康涅狄格州称部分账户被访问。

**联邦层面的应对。** 劳工部称，其与监察长办公室正在与各州劳动力机构和联邦执法部门协调，“没有任何联邦网络基础设施遭入侵或变得易受攻击”，“监察长办公室目前正在主导一项正在进行的刑事调查”；劳工部长 Keith Sonderling 敦促各州充分利用该部提供的网络安全资源。社会保障局对 StateScoop 表示，其暂时停用了各州与用于核验身份、资格和居住地的数据系统之间的连接，“以确保任何网络事件都不能越出其发源地”，并正在为未遭攻击或已“确认安全”的州恢复访问。

**AI 归因及其局限。** Route Fifty 12 月 15 日报道，“多个州向 Route Fifty 确认，它们近期遭到人工智能 agent 攻击，这些 agent 使失业保险申领量大幅增加，并对申领人的电子邮箱和银行信息进行了异常大量的变更”；报道没有点名这些州。Illumio 的 Gary Barlet 对其表示：“攻击者并没有闯进这些失业救济系统。他们是从各州为公众修建的同一扇前门登录进去的，而 AI 让他们能以比任何人快数千倍的速度这么做。”运营 MS-ISAC 的互联网安全中心（CIS）对 StateScoop 说，预计此类攻击将更加频繁，“尤其是 AI 让恶意行为者能够更快地发现漏洞并发起攻击”。但据 StateScoop，MS-ISAC 12 月 10 日的高层威胁简报指出，许多受影响的州尚未确认这波攻击中有 AI 参与，劳工部的声明也对 AI 只字未提。

**说法之间的差异。** 政府官员和 StateScoop 把这波攻击的开始定在 12 月 4 日，而新泽西把其自身发现异常的时间定在 12 月 2 日。美联社统计到 12 月 9 日有九个州下线网站，并称不清楚是否都与攻击有关；StateScoop 次日核实了七个仍处于下线状态。劳工部的声明谈的是对“网络攻击”的刑事调查，没有提到 AI；马里兰州则称这些事件由 AI 驱动。

**尚不清楚的。** 攻击者是谁；是否所有州的事件都出自同一攻击者或同一行动；AI 归因的依据是什么，指的是自动化账户接管、大规模欺诈申领，还是对系统本身的入侵；欺诈申领是否导致了资金被冒领、金额多少。

**如何定级。** `incident`：各州政府和劳工部确认公共福利系统遭到攻击，门户下线，联邦展开刑事调查。`WEAPON`：马里兰州以及据 Route Fifty 所述的其他州，把攻击归因于使用 AI 工具或 agent 的对手。`real_harm: true` 针对多个州的申领人数日无法使用失业救济服务，以及新泽西、南卡罗来纳和康涅狄格已确认的个人数据泄露。评 `high`，与本档案对希腊和英国 DWP 遭袭事件的处理一致：多个州的公共服务中断，但已确认的数据泄露有限，也没有确认的欺诈性发放。`confidence: A`：马里兰州州长的新闻稿、劳工部的声明以及康涅狄格和南卡罗来纳两州机构自己的声明，并有 StateScoop 和 Nextgov/Route Fifty 报道。`ai_involvement: unverified`，见上方警告。本条以一条记录涵盖这波多州攻击，日期取有记录的最早一起事件。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | 马里兰州州长 Wes Moore 办公室：就 AI 驱动网络事件宣布紧急状态（2026-12-11） | <https://governor.maryland.gov/news/press-releases/governor-moore-declares-state-emergency-protect-marylanders-against-recent-ai-driven-cyber-inc> |
| 2 | 美国劳工部：关于针对各州失业保险系统的网络事件的声明（2026-12-11） | <https://www.dol.gov/newsroom/releases/osec/osec20261211-0> |
| 3 | 康涅狄格州劳工部：因系统中出现可疑活动关闭 ReEmployCT | <https://portal.ct.gov/dol/communications/press-room/2026/ct-dept-of-labor-shuts-down-reemployct?language=en_US> |
| 4 | 南卡罗来纳州就业与劳动力部：就近期网络事件的回应 | <https://www.dew.sc.gov/news/2026-12/south-carolina-department-employment-and-workforce-responds-recent-cyber-incident> |
| 5 | StateScoop（2026-12-10） | <https://statescoop.com/at-least-7-state-unemployment-systems-remain-offline-after-cyberattacks-leveraged-by-ai/> |
| 6 | StateScoop（2026-12-11） | <https://statescoop.com/maryland-gov-wes-moore-declares-state-of-emergency-following-cyberattack-on-states-unemployment-system/> |
| 7 | StateScoop（2026-12-14） | <https://statescoop.com/social-security-disables-connections-with-state-unemployment-insurance-systems-following-slew-of-cyberattacks/> |
| 8 | StateScoop（2026-12-15） | <https://statescoop.com/two-more-states-report-unemployment-system-cyberattacks-as-others-ramp-up-defenses-amid-barrage/> |
| 9 | Nextgov/Route Fifty（2026-12-10） | <https://www.nextgov.com/cybersecurity/2026/12/state-unemployment-websites-hit-ai-driven-cyberattacks/417703/> |
| 10 | Nextgov/Route Fifty（2026-12-15） | <https://www.nextgov.com/cybersecurity/2026/12/business-leaders-say-state-unemployment-hacks-should-be-cyber-wake-call/417817/> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-12-02`（原始：有记录的最早一起事件：新泽西在单点登录服务器上发现异常活动后下线失业保险及相关系统；美联社和《华盛顿邮报》援引的一名政府官员以及 StateScoop 的统计把这波攻击的开始定在 2026-12-04（周五）；堪萨斯 2026-12-07 发现可疑活动；劳工部 2026-12-09 在与各州的会议上获悉攻击；2026-12-11 马里兰宣布紧急状态、劳工部发表声明、社会保障局断开连接；2026-12-14 康涅狄格和密西西比宣布关闭系统；2026-12-15 密苏里宣布紧急状态，Route Fifty 报道多个州遭 AI agent 攻击，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) |
| 评级 | **高** `high` |
| 可信度 | **A**——马里兰州州长新闻稿、美国劳工部声明、康涅狄格和南卡罗来纳两州机构声明；StateScoop 与 Nextgov/Route Fifty |
| 真实伤害 | 有——多个州的失业救济门户下线数日，申领人无法申领或认证；新泽西 112 人、南卡罗来纳约 2,400 名劳动者及康涅狄格部分账户的个人数据遭泄露 |
| AI 参与 | 未经证实 `unverified`——马里兰称事件由 AI 驱动，Route Fifty 援引未点名的州；劳工部没有提到 AI，MS-ISAC 称许多州尚未确认 |
| 地区 | [美国](../../../../regions/us.md) |
| 档案 ID | `2026-12-02-us-state-unemployment-systems-ai-driven-attacks` |

<sub>**分类理由：** 官方确认的各州失业救济系统遭攻击事件，马里兰州将其归因于 AI（`WEAPON`），故为 `incident`；`real_harm: true` 针对的是多州失业救济服务中断和已确认的有限数据泄露。评 `high`：多个州的公共服务中断，但没有确认的大规模数据泄露或欺诈性发放。`ai_involvement: unverified`，因为这一归因依据的是一位州长的表态和未点名的州，没有公布任何技术内容，其他官方也未予确认。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-11-26` [英国就业与养老金部遭网络攻击后下线服务，首相称攻击由 AI 工具促成](../2026-11/2026-11-26-uk-dwp-cyberattack-ai-enabled.md)<br>  <sub>一周前另一个全国性福利系统在被部长们归因于 AI 工具的攻击后下线</sub>
- `2026-12-04` [希腊称国家核心数字政务系统遭遇其经历过的最严重攻击之一，部长称入侵尝试的模式与 AI 工具相似](2026-12-04-greece-government-services-ai-assisted-attack.md)<br>  <sub>同一周另一国政府在没有技术细节的情况下作出的 AI 归因</sub>
- `2026-11-18` [Allstate 向美国 SEC 披露：自 11 月 18 日起其系统中的可疑活动，公司现认为是 AI 驱动的网络攻击；下线应用导致客服、代理人支持和新业务销售中断](../2026-11/2026-11-18-allstate-ai-driven-cyberattacks-8k.md)<br>  <sub>同几周一家美国公司作出的 AI 归因，同样没有技术细节</sub>
- `2026-11-30` [CISA 称已应对多起攻击者使用 agentic 攻击框架针对美国联邦机构、州与地方政府及关键基础设施的事件](../2026-11/2026-11-30-cisa-agentic-offensive-frameworks-us-incidents.md)<br>  <sub>这波攻击前几天 CISA 就针对美国州与地方政府的 agentic 攻击发出的警告</sub>

---

[← English original](../../../2026-12/2026-12-02-us-state-unemployment-systems-ai-driven-attacks.md) · [2026-12 index](../../../2026-12/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
