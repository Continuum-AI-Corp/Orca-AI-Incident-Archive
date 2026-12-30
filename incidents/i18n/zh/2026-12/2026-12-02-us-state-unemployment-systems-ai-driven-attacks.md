---
id: 2026-12-02-us-state-unemployment-systems-ai-driven-attacks
lang: zh
source: incidents/2026-12/2026-12-02-us-state-unemployment-systems-ai-driven-attacks.md
title: "美国至少 17 个州的失业保险系统遭攻击、门户下线；马里兰州就其所称的 AI 驱动网络安全事件宣布进入紧急状态"
summary: |
  **自 2026 年 12 月初起，美国各州的失业保险系统遭到一波网络攻击：据 StateScoop 统计，至少 17 个州报告遭攻击或服务中断，堪萨斯、马里兰、密苏里、新泽西、宾夕法尼亚、得克萨斯和威斯康星等州的门户下线；12 月 11 日，马里兰州州长 Wes Moore “为应对近期一波人工智能（AI）驱动的网络安全事件”宣布全州进入紧急状态。** 新泽西州称，其于 12 月 2 日在单点登录服务器上发现异常活动后，下线了失业保险、残障、家庭假和工伤赔偿系统，这是有记录的最早一起事件；美联社和《华盛顿邮报》援引的一名政府官员把攻击开始时间定在 12 月 4 日（周五），称各州出现申领量激增、申领人电子邮箱和银行信息异常大量变更的情况，各州还报告了以已故者名义提交的欺诈性申领。美国劳工部 12 月 11 日表示，其监察长正在主导一项刑事调查，联邦网络基础设施未遭入侵；同日，社会保障局出于预防切断了各州与用于核验申领的联邦数据系统之间的连接。已确认的数据泄露规模有限且各州不一：新泽西 112 人；南卡罗来纳州雇主税务系统中约 2,400 名劳动者的部分记录；康涅狄格州的部分申领人账户。马里兰州州长和该州 IT 部长把攻击归因于使用 AI 的对手，Route Fifty 也报道称多个州向其表示曾遭“人工智能 agent”攻击；但劳工部的声明没有提到 AI，MS-ISAC 12 月 10 日的简报称许多受影响的州尚未确认有 AI 参与，也没有公布任何工具、攻击者或技术指标。因此 AI 参与最初记为 `unverified`。 **2026 年 12 月 23 日更新：** 12 月 21 日，堪萨斯州州长办公室称，该州劳工部“现已确认，一个 AI agent 访问并获取了一定程度的个人信息”，来源是该州的失业保险系统；StateScoop 称堪萨斯是第一个公开确认此事的州。2018 年 7 月 1 日至 2026 年 12 月 9 日期间在该州提交过申领的人都可能受影响，数据可能包括社会安全号码或银行信息。堪萨斯称自己与另外 30 多个州一同成为目标；StateScoop 的说法是近 40 个州级失业救济网站和其他州系统，并列出 12 月 22 日仍受影响的七个州。`ai_involvement` 现改为 `confirmed`，依据是堪萨斯对其自身系统的说明；这不延伸到其他州，也没有公布技术证据。
---

# 美国至少 17 个州的失业保险系统遭攻击、门户下线；马里兰州就其所称的 AI 驱动网络安全事件宣布进入紧急状态

<sub>Attacks on unemployment-insurance systems in at least 17 US states take portals offline; Maryland declares a state of emergency over what it calls AI-driven cybersecurity incidents</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square)

> [!WARNING]
> **AI 参与仅在堪萨斯州得到确认。** 12 月 21 日，堪萨斯州州长办公室称，该州劳工部“现已确认，一个 AI agent 访问并获取了一定程度的个人信息”，来源是其失业保险系统；本条记为 `ai_involvement: confirmed`，依据的就是这份受害方声明（2026 年 12 月 23 日之前记为 `unverified`）。不应把它推及其他州。马里兰州州长称这些事件由 AI 驱动，Route Fifty 援引未点名的州称遭到“人工智能 agent”攻击；但美国劳工部的声明没有提到 AI，康涅狄格、南卡罗来纳、新泽西和密西西比各州描述自身事件时都没有提到 AI，而据 StateScoop，MS-ISAC 12 月 10 日的高层威胁简报指出，许多受影响的州尚未确认这波攻击中有 AI 参与。包括堪萨斯在内，没有任何一方公布工具、框架、攻击者或指标。本条记录的 `real_harm` 指多个州的申领人无法使用失业救济服务，以及堪萨斯、新泽西、南卡罗来纳和康涅狄格已确认的数据泄露；各州的事件是否属于同一场攻击行动尚未查明。

## 概要

**自 2026 年 12 月初起，美国各州的失业保险系统遭到一波网络攻击：据 StateScoop 统计，至少 17 个州报告遭攻击或服务中断，堪萨斯、马里兰、密苏里、新泽西、宾夕法尼亚、得克萨斯和威斯康星等州的门户下线；12 月 11 日，马里兰州州长 Wes Moore “为应对近期一波人工智能（AI）驱动的网络安全事件”宣布全州进入紧急状态。** 新泽西州称，其于 12 月 2 日在单点登录服务器上发现异常活动后，下线了失业保险、残障、家庭假和工伤赔偿系统，这是有记录的最早一起事件；美联社和《华盛顿邮报》援引的一名政府官员把攻击开始时间定在 12 月 4 日（周五），称各州出现申领量激增、申领人电子邮箱和银行信息异常大量变更的情况，各州还报告了以已故者名义提交的欺诈性申领。美国劳工部 12 月 11 日表示，其监察长正在主导一项刑事调查，联邦网络基础设施未遭入侵；同日，社会保障局出于预防切断了各州与用于核验申领的联邦数据系统之间的连接。已确认的数据泄露规模有限且各州不一：新泽西 112 人；南卡罗来纳州雇主税务系统中约 2,400 名劳动者的部分记录；康涅狄格州的部分申领人账户。马里兰州州长和该州 IT 部长把攻击归因于使用 AI 的对手，Route Fifty 也报道称多个州向其表示曾遭“人工智能 agent”攻击；但劳工部的声明没有提到 AI，MS-ISAC 12 月 10 日的简报称许多受影响的州尚未确认有 AI 参与，也没有公布任何工具、攻击者或技术指标。因此 AI 参与最初记为 `unverified`。 **2026 年 12 月 23 日更新：** 12 月 21 日，堪萨斯州州长办公室称，该州劳工部“现已确认，一个 AI agent 访问并获取了一定程度的个人信息”，来源是该州的失业保险系统；StateScoop 称堪萨斯是第一个公开确认此事的州。2018 年 7 月 1 日至 2026 年 12 月 9 日期间在该州提交过申领的人都可能受影响，数据可能包括社会安全号码或银行信息。堪萨斯称自己与另外 30 多个州一同成为目标；StateScoop 的说法是近 40 个州级失业救济网站和其他州系统，并列出 12 月 22 日仍受影响的七个州。`ai_involvement` 现改为 `confirmed`，依据是堪萨斯对其自身系统的说明；这不延伸到其他州，也没有公布技术证据。

## 攻击链

```mermaid
flowchart LR
    A["12 月 2-4 日：针对各州失业救济门户的<br/>攻击开始（新泽西：单点登录异常活动）；<br/>马里兰称攻击由 AI 驱动"]:::entry
    B["申领量激增，包括以已故者名义申领；<br/>申领人邮箱和银行信息异常变更；<br/>至少 17 个州受影响"]:::step
    C["堪萨斯、马里兰、密苏里、新泽西、宾夕法尼亚、<br/>得克萨斯、威斯康星等州门户下线；12 月 11 日马里兰<br/>紧急状态、劳工部监察长刑事调查、社保局断开核验连接"]:::step
    D["申领人数日无法申领或周度认证；新泽西 112 人、<br/>南卡约 2,400 人、康州部分账户的数据泄露；堪萨斯称 AI agent<br/>取走个人信息；未公布工具或攻击者"]:::impact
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

**更新（2026 年 12 月 23 日）——堪萨斯确认 AI agent 取走个人信息。** 12 月 21 日，州长 Laura Kelly 宣布进入灾难紧急状态，并签发第 26-08 号行政令，允许堪萨斯州劳工部（KDOL）受理追溯日期的申领。公告称，KDOL 人员 12 月 7 日在一个由第三方供应商维护的系统中发现可疑活动，12 月 8 日关闭公众访问，12 月 15 日确认攻击借助了 AI。公告接着说：“经调查，KDOL 现已确认，一个 AI agent 访问并从系统中获取了一定程度的个人信息。”这些信息可能包括姓名、出生日期、联系方式、社会安全号码或银行信息的组合，2018 年 7 月 1 日至 2026 年 12 月 9 日期间提交过申领的人都可能受影响；KDOL 没有给出人数。迄今的调查结果“没有迹象表明申领记录被更改、申领人账户被接管或有欺诈性失业申领被提交”，这与其他州报告的虚假申领和银行信息被改不同。公告没有说明该 agent 如何进入系统，也没有说明 KDOL 如何认定它是 AI agent。

*规模。* 各方统计有所上升，且互不一致。堪萨斯称自己“与另外 30 多个州一同”成为目标；Kansas Reflector 写的是堪萨斯为 33 个州之一；StateScoop 12 月 22 日写道，这波攻击“已影响近 40 个州级失业救济网站和其他州系统”，并链接到《华尔街日报》的一篇报道，本档案未能打开。本条标题中的“至少 17 个州”是 StateScoop 12 月中旬对报告遭攻击或中断的州的统计；成为目标不等于被攻破。StateScoop 列出截至 12 月 22 日仍受影响的至少七个州：佐治亚、康涅狄格、堪萨斯、缅因、马里兰、密西西比和得克萨斯。佐治亚不在上文所列的 17 个州之内。

*为什么调整 `ai_involvement`。* 原为 `unverified`，现为 `confirmed`。本档案的标准是有没有一手来源确认 AI 参与。12 月 21 日之前，归因依据的是马里兰州的笼统表态和未点名的州。堪萨斯则是具名的受害方，通报的是对自身系统的调查，StateScoop 称它是第一个公开确认有 AI agent 被用于未授权访问的州。局限在于：只有堪萨斯作出了确认，而且没有公布证据，因此这一确认只覆盖这波攻击中的一起事件，上方警告已写明。在同一篇 StateScoop 报道中，互联网安全中心的 TJ Sayers 称攻击者使用“agentic 攻击框架”，但他说的是整波攻击，并补充说这些攻击未必共用同一漏洞或供应商。评级仍为 `high`：堪萨斯的泄露可能规模很大，但官方没有说明数量。

**更新（2026 年 12 月 28 日）——部分恢复，以及怀俄明州的另一起攻击。** Kansas Reflector 12 月 23 日报道，堪萨斯州已重新开放电话热线，并自 12 月 19 日（周六）起开放了补交每周认证的在线表单，已向 2,930 名申领人发放 260 万美元；新的申领仍无法提交。截至 12 月 5 日，约有 7,000 名堪萨斯人定期领取失业救济。报道点名运营堪萨斯系统的供应商为 Tata Consultancy Services，并写道“数千人的个人信息可能已遭泄露”。报道还称，新泽西的系统已完全恢复，威斯康星、宾夕法尼亚、南卡罗来纳、南达科他和密苏里的系统部分或全部可用，马里兰和得克萨斯的系统看来仍不可用。该报援引《华尔街日报》称，受影响的州接近 40 个，且并非所有攻击都成功。StateScoop 12 月 22 日仍沿用“至少 17 个州”的说法；这一数字统计的是失业保险系统，而它所说的“近 40 个”统计的是“州级失业救济网站和其他州系统”。

怀俄明州通报的是另一起事件：12 月 20 日的一次攻击导致数个州政府网站中断。官员对 StateScoop 表示，攻击使用了 AI 辅助工具，“初步取证结果显示，攻击者使用 AI 探测州系统”，但未发现它与针对失业保险系统的攻击有关联。此处仅作背景记录，不改变上文对 AI 参与的判断；该事件现已[单独成条](2026-12-20-wyoming-state-servers-ai-assisted-attacks.md)。该州官员 12 月 28 日表示，当月针对其服务器的攻击没有影响失业保险系统；而上文 StateScoop 月初统计的 17 州名单中包含怀俄明。

**尚不清楚的。** 攻击者是谁；是否所有州的事件都出自同一攻击者或同一行动；AI 归因的依据是什么（堪萨斯也不例外），指的是自动化账户接管、大规模欺诈申领，还是对系统本身的入侵；欺诈申领是否导致了资金被冒领、金额多少。

**如何定级。** `incident`：各州政府和劳工部确认公共福利系统遭到攻击，门户下线，联邦展开刑事调查。`WEAPON`：马里兰州、堪萨斯州以及据 Route Fifty 所述的其他州，把攻击归因于使用 AI 工具或 agent 的对手。`real_harm: true` 针对多个州的申领人数日无法使用失业救济服务，以及堪萨斯、新泽西、南卡罗来纳和康涅狄格已确认的个人数据泄露。评 `high`，与本档案对希腊和英国 DWP 遭袭事件的处理一致：多个州的公共服务中断，但没有官方说明的大规模数据泄露，也没有确认的欺诈性发放。`confidence: A`：马里兰州州长的新闻稿、堪萨斯州州长办公室的公告、劳工部的声明以及康涅狄格和南卡罗来纳两州机构自己的声明，并有 StateScoop 和 Nextgov/Route Fifty 报道。`ai_involvement: confirmed`（自 2026 年 12 月 23 日起，仅限堪萨斯），见上方警告和更新。本条以一条记录涵盖这波多州攻击，日期取有记录的最早一起事件。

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
| 11 | 堪萨斯州州长办公室：灾难状态声明、行政令及劳工部关于 AI 网络攻击影响的更新（2026-12-21） | <https://content.govdelivery.com/accounts/KSOG/bulletins/4373616> |
| 12 | StateScoop（2026-12-22） | <https://statescoop.com/ai-agents-are-accelerating-cyberattacks-against-states-can-they-keep-up/> |
| 13 | Kansas Reflector（2026-12-21） | <https://kansasreflector.com/2026/12/21/officials-offer-way-to-file-weekly-kansas-unemployment-claims-after-cyberattack/> |
| 14 | Kansas Reflector（2026-12-23） | <https://kansasreflector.com/2026/12/23/some-kansans-go-without-unemployment-payments-ahead-of-holidays-as-state-recovers-from-data-breach/> |
| 15 | StateScoop：Wyoming links weekend cyberattack to AI-assisted exploitation of server vulnerabilities（2026-12-22） | <https://statescoop.com/wyoming-links-weekend-cyberattack-to-ai-assisted-exploitation-of-server-vulnerabilities/> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-12-02`（原始：有记录的最早一起事件：新泽西在单点登录服务器上发现异常活动后下线失业保险及相关系统；美联社和《华盛顿邮报》援引的一名政府官员以及 StateScoop 的统计把这波攻击的开始定在 2026-12-04（周五）；堪萨斯 2026-12-07 发现可疑活动；劳工部 2026-12-09 在与各州的会议上获悉攻击；2026-12-11 马里兰宣布紧急状态、劳工部发表声明、社会保障局断开连接；2026-12-14 康涅狄格和密西西比宣布关闭系统；2026-12-15 密苏里宣布紧急状态，Route Fifty 报道多个州遭 AI agent 攻击；2026-12-21 堪萨斯确认 AI agent 获取了个人信息，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) |
| 评级 | **高** `high` |
| 可信度 | **A**——马里兰州与堪萨斯州州长办公室新闻稿、美国劳工部声明、康涅狄格和南卡罗来纳两州机构声明；StateScoop 与 Nextgov/Route Fifty |
| 真实伤害 | 有——多个州的失业救济门户下线数日，申领人无法申领或认证；堪萨斯系统中的个人信息被取走（人数未公布），新泽西 112 人、南卡罗来纳约 2,400 名劳动者及康涅狄格部分账户的个人数据遭泄露 |
| AI 参与 | 已确认 `confirmed`——堪萨斯确认一个 AI agent 访问并获取了其系统中的个人信息；其他州仍未确认：马里兰称事件由 AI 驱动，劳工部没有提到 AI，MS-ISAC 12 月 10 日称许多州尚未确认 |
| 地区 | [美国](../../../../regions/us.md) |
| 档案 ID | `2026-12-02-us-state-unemployment-systems-ai-driven-attacks` |

<sub>**分类理由：** 官方确认的各州失业救济系统遭攻击事件，马里兰州和堪萨斯州将其归因于 AI（`WEAPON`），故为 `incident`；`real_harm: true` 针对的是多州失业救济服务中断和已确认的数据泄露。评 `high`：多个州的公共服务中断，但没有官方说明的大规模数据泄露或欺诈性发放。`ai_involvement` 于 2026 年 12 月 23 日由 `unverified` 改为 `confirmed`，因为具名受害方堪萨斯确认有 AI agent 从其系统获取了数据；这一确认仅限堪萨斯，也没有公布任何技术内容。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-11-26` [英国就业与养老金部遭网络攻击后下线服务，首相称攻击由 AI 工具促成](../2026-11/2026-11-26-uk-dwp-cyberattack-ai-enabled.md)<br>  <sub>一周前另一个全国性福利系统在被部长们归因于 AI 工具的攻击后下线</sub>
- `2026-12-04` [希腊称国家核心数字政务系统遭遇其经历过的最严重攻击之一，部长称入侵尝试的模式与 AI 工具相似](2026-12-04-greece-government-services-ai-assisted-attack.md)<br>  <sub>同一周另一国政府在没有技术细节的情况下作出的 AI 归因</sub>
- `2026-12-20` [怀俄明州因州政府 Web 服务器遭攻击宣布进入紧急状态：该州技术主管称攻击有 AI 辅助，部分个人信息被取走](2026-12-20-wyoming-state-servers-ai-assisted-attacks.md)<br>  <sub>稍后另一起州政府案件；官员称未发现关联</sub>
- `2026-11-18` [Allstate 向美国 SEC 披露：自 11 月 18 日起其系统中的可疑活动，公司现认为是 AI 驱动的网络攻击；下线应用导致客服、代理人支持和新业务销售中断](../2026-11/2026-11-18-allstate-ai-driven-cyberattacks-8k.md)<br>  <sub>同几周一家美国公司作出的 AI 归因，同样没有技术细节</sub>
- `2026-11-30` [CISA 称已应对多起攻击者使用 agentic 攻击框架针对美国联邦机构、州与地方政府及关键基础设施的事件](../2026-11/2026-11-30-cisa-agentic-offensive-frameworks-us-incidents.md)<br>  <sub>这波攻击前几天 CISA 就针对美国州与地方政府的 agentic 攻击发出的警告</sub>

---

[← English original](../../../2026-12/2026-12-02-us-state-unemployment-systems-ai-driven-attacks.md) · [2026-12 index](../../../2026-12/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
