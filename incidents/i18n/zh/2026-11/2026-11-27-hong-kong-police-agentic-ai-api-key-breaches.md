---
id: 2026-11-27-hong-kong-police-agentic-ai-api-key-breaches
lang: zh
source: incidents/2026-11/2026-11-27-hong-kong-police-agentic-ai-api-key-breaches.md
title: "香港警方称不足两个月处理 30 宗网络安全事故、以零售业为主，指黑客利用自动化工具和代理式 AI 扫描硬编码 API 密钥等漏洞；一间连锁零售店约百万客户资料外泄"
summary: |
  **2026 年 11 月 27 日，香港警务处在联合记者会上表示，10 月 1 日至 11 月 24 日期间共处理 30 宗网络安全个案，主要涉及零售业，并指黑客利用自动化工具和人工智能扫描系统漏洞。** 30 宗个案中，14 宗涉及勒索软件，起因是系统未及时更新、远程登录被利用或登录凭证泄露；其余 16 宗为入侵，其中 11 宗经应用程序接口（API）漏洞入侵；据香港01报道，另有 5 宗涉及网络钓鱼等。网络安全及科技罪案调查科一名警司指出，不少企业把 API 密钥直接写在应用程序和网站的原始码里，包括黑客在内的任何人都能查阅并扫描漏洞，黑客再“透过自动化人工智能”大规模扫描不同网站，所用的扫描程序在 GitHub 等平台随手可得。unwire 援引《文汇报》报道，警方提到了能自行执行任务的代理式 AI，并称近日有连锁零售店的网站及应用程序遭入侵，黑客在短时间内取得逾 100 万项资料；香港01则报道，影响最大的一宗个案约有 100 万名客户的个人资料外泄。涉事连锁店和所用工具均未点名。个人资料私隐专员公署表示，截至 11 月 25 日共接获 330 宗资料外泄通报，去年同期为 223 宗，其中 156 宗涉及黑客入侵。次日，数字政策办公室以利用人工智能的网络攻击呈上升趋势为由，要求各政府部门优先检视系统安全。目前没有公布任何 AI 被使用的技术证据，因此 AI 参与记为 `unverified`。
---

# 香港警方称不足两个月处理 30 宗网络安全事故、以零售业为主，指黑客利用自动化工具和代理式 AI 扫描硬编码 API 密钥等漏洞；一间连锁零售店约百万客户资料外泄

<sub>Hong Kong police report 30 cyber incidents in under two months, mostly at retailers, and say attackers use automated tools and agentic AI to scan for flaws such as hard-coded API keys; one retail chain lost about a million customers' records</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: B](https://img.shields.io/badge/confidence-B-2359A8?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

> [!WARNING]
> **AI 参与未经证实。** 黑客“透过自动化人工智能”和代理式 AI 扫描漏洞的说法，来自警方在记者会上的发言，经香港01以及援引《文汇报》的 unwire 报道。警方没有点名任何工具、框架或技术证据，没有说明 30 宗个案中哪些涉及 AI，也没有找到警方或私隐专员公署就此发布的书面新闻稿。约百万笔资料外泄的连锁零售店未被点名，它与 AI 扫描的关联也只来自所报道的发言。因此记为 `ai_involvement: unverified`。

## 概要

**2026 年 11 月 27 日，香港警务处在联合记者会上表示，10 月 1 日至 11 月 24 日期间共处理 30 宗网络安全个案，主要涉及零售业，并指黑客利用自动化工具和人工智能扫描系统漏洞。** 30 宗个案中，14 宗涉及勒索软件，起因是系统未及时更新、远程登录被利用或登录凭证泄露；其余 16 宗为入侵，其中 11 宗经应用程序接口（API）漏洞入侵；据香港01报道，另有 5 宗涉及网络钓鱼等。网络安全及科技罪案调查科一名警司指出，不少企业把 API 密钥直接写在应用程序和网站的原始码里，包括黑客在内的任何人都能查阅并扫描漏洞，黑客再“透过自动化人工智能”大规模扫描不同网站，所用的扫描程序在 GitHub 等平台随手可得。unwire 援引《文汇报》报道，警方提到了能自行执行任务的代理式 AI，并称近日有连锁零售店的网站及应用程序遭入侵，黑客在短时间内取得逾 100 万项资料；香港01则报道，影响最大的一宗个案约有 100 万名客户的个人资料外泄。涉事连锁店和所用工具均未点名。个人资料私隐专员公署表示，截至 11 月 25 日共接获 330 宗资料外泄通报，去年同期为 223 宗，其中 156 宗涉及黑客入侵。次日，数字政策办公室以利用人工智能的网络攻击呈上升趋势为由，要求各政府部门优先检视系统安全。目前没有公布任何 AI 被使用的技术证据，因此 AI 参与记为 `unverified`。

## 攻击链

```mermaid
flowchart LR
    A["API 密钥硬编码在应用和网站原始码中；<br/>系统未更新、远程登录暴露、<br/>登录凭证泄露"]:::entry
    B["黑客用自动化工具大规模扫描网站，<br/>据警方称还有代理式 AI<br/>（未点名工具）"]:::step
    C["10 月 1 日至 11 月 24 日共 30 宗：<br/>14 宗勒索软件，16 宗入侵<br/>（11 宗经 API 漏洞），以零售业为主"]:::step
    D["一间连锁零售店约百万客户资料被取走；<br/>私隐专员公署接获 330 宗外泄通报"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**记者会。** 2026 年 11 月 27 日，香港警务处与个人资料私隐专员公署（私隐专员公署）举行记者会；香港01 引述了香港网络安全事故协调中心（HKCERT）资讯保安顾问吴宇安和香港零售管理协会执委会主席谢邱安仪的发言，unwire 也报道 HKCERT 参与了记者会。据香港01报道，警方公布今年 1 月至 10 月香港面对的网络安全威胁为 148 万宗，较去年同期的 119 万宗上升 24.4%，其中以网络钓鱼最多，占 26.84%。

**30 宗个案。** 警方表示，由 10 月 1 日至 11 月 24 日不足两个月内共处理 30 宗相关个案，主要牵涉零售业。据香港01，其中 14 宗涉及勒索软件，原因是企业未能及时更新系统、远程登录被利用，以及登录凭证泄漏后被入侵；其余 16 宗因系统问题被黑客入侵，其中 11 宗涉及应用程序接口；香港01同时列出“另外5宗涉及網路釣魚等”。unwire 援引《香港文汇报》给出同样的划分——14 宗勒索软件、16 宗黑客入侵、其中 11 宗涉及 API 漏洞——并称受影响机构来自不同行业，以零售业占最多。

**警方关于 AI 的说法。** 据香港01报道，网络安全及科技罪案调查科警司许绮惠指：“不少企業直接把API key（密鑰）直接編寫在應用程式原始碼和網站原始碼，任何人包括黑客可以查閱到API的程式碼並掃描有何漏洞，再透過自動化人工智能大規模掃描不同網站，從而對企業展開網絡攻擊。”她又指，掃描網站的漏洞程式並非十分難以獲取，在 Github 等平台都能獲取，可大大降低犯案門檻。unwire 援引《文汇报》称，警方指出“不法分子利用自動化工具及可自行執行任務的代理式 AI 掃描系統漏洞，加快攻擊速度”，部分涉事机构把 API 密钥留在手机应用程序或网页原始码内，黑客取得后可越权存取客户资料。警方没有点名任何具体工具、框架或攻击者。

**连锁零售店。** unwire 援引《文汇报》称，警方同场提到“近日有連鎖零售店的網站及應用程式遭入侵，黑客在短時間內取得逾 100 萬項資料，案件仍在調查”。香港01则报道“影響最大的一宗個案涉有約100萬名客戶的個人資料外泄”。两家媒体都没有点名该连锁店。

**私隐专员公署的数字。** 私隐专员公署表示，截至 2026 年 11 月 25 日共接获 330 宗资料外泄事故通报，较去年同期的 223 宗增加近五成；其中 113 宗（34%）在 10 月或之后接获，涉及黑客入侵的共 156 宗（47%），较去年同期的 75 宗上升超过一倍。公署高级个人资料主任文霭怡强调，外判网络处理不代表外判责任，企业应督促第三方切勿保留过时或过多的客户个人资料。警方和 HKCERT 建议企业避免把敏感资料直接展露在网页程式码上、做好权限管理、将测试系统与真实系统隔离，并只收集必要的资料。

**政府的应对。** 据 The Standard 报道，11 月 28 日数字政策办公室针对近期多家本地机构遭未授权入侵和资料外泄宣布加强网络安全措施，理由是利用人工智能的网络攻击呈上升趋势：所有政策局和部门须优先检视处理个人及敏感资料的关键电子系统的安全，并在发现异常或事故时立即向该办公室通报。

**未知的部分。** 哪些个案涉及 AI、用了什么工具、涉事连锁店是谁，以及“约百万”指的是客户人数还是资料笔数（两家媒体说法不同），都没有公布。没有找到警方或私隐专员公署就这场记者会发布的书面新闻稿。

**如何定级。** `incident`：警方和私隐监管机构报告了真实的入侵，包括一间连锁零售店约百万笔资料外泄。`WEAPON`：警方把扫描归于使用自动化工具和代理式 AI 的攻击者。`EXFIL`：入侵中客户资料被取走。已确认的入侵使其 `real_harm: true`。评 `high` 而非 `critical`：同一城市多家企业受损，但 AI 的作用只是被断言、没有被展示，也没有哪一宗个案被详细描述为由 AI 驱动。`confidence: B`：两家独立媒体对记者会的报道，未找到书面官方新闻稿。`ai_involvement: unverified` 见上方警告。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | 香港01：11 月 27 日记者会报道（2026-11-27） | <https://www.hk01.com/%E7%A4%BE%E6%9C%83%E6%96%B0%E8%81%9E/60415666/> |
| 2 | unwire.hk，援引《文汇报》（2026-11-28） | <https://unwire.hk/2026/11/28/hong-kong-police-cyber-incidents-ai-scams/tech-secure/> |
| 3 | The Standard：政府在 AI 驱动的网络攻击激增之际收紧网络安全措施（2026-11-28） | <https://www.thestandard.com.hk/news/article/349900/Govt-tightens-cybersecurity-measures-amid-surge-in-AI-driven-cyberattacks> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-11-27`（原始：2026-11-27 香港警务处、私隐专员公署与 HKCERT 联合记者会；30 宗个案处理于 2026-10-01 至 2026-11-24；私隐专员公署数字截至 2026-11-25，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) [`EXFIL`](../../../../taxonomy/types.md#exfil) |
| 评级 | **高** `high` |
| 可信度 | **B**——警方与私隐专员公署在记者会上的说法，经香港01以及援引《文汇报》的 unwire 报道；未找到书面官方新闻稿 |
| 真实伤害 | 有——30 宗个案，其中 14 宗勒索软件攻击；一间连锁零售店约百万客户资料被取走 |
| AI 参与 | 未经证实 `unverified`——警方称黑客利用自动化人工智能和代理式 AI 扫描，但未点名工具，也没有公布证据 |
| 地区 | [香港](../../../../regions/hk.md) |
| 档案 ID | `2026-11-27-hong-kong-police-agentic-ai-api-key-breaches` |

<sub>**分类理由：** 执法机关通报香港的一波真实入侵，并把其中一部分归于用自动化工具和代理式 AI 扫描的攻击者（`WEAPON`），客户资料被取走（`EXFIL`），因此是 `incident`、`real_harm: true`。多家企业确认受损评 `high`；AI 的作用只是被断言而非被展示，故不评 `critical`。`confidence: B` 与 `ai_involvement: unverified`：AI 说法依据的是被报道的记者会发言，没有点名工具，也没有公布证据。地区取 `HK`。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-11-24` [瑞士 NCSC 确认首批成功的 AI agent 网络攻击，包括针对关键基础设施运营方的攻击](2026-11-24-swiss-ncsc-first-ai-agent-attacks.md)<br>  <sub>同一周，另一个机构把利用已知漏洞和弱口令的攻击归于 AI agent</sub>
- `2026-11-25` [网络攻击致银行 App 中断，加纳央行下调银行与移动货币限额；行长称之为“agent 蜂群”攻击，书面通告却未提 AI](2026-11-25-ghana-banks-agent-swarm-cyberattacks.md)<br>  <sub>两天前，官员在未公布证据的情况下把一波攻击归于 AI</sub>
- `2026-11-30` [中华电信称外部黑客利用 AI 自动化工具攻击其非关键基础设施系统，约 4.6 万笔往年抽奖与赠奖资料（含姓名、身份证号、电话）疑遭未授权存取](2026-11-30-chunghwa-telecom-ai-automated-tools-attack.md)<br>  <sub>三天后，受害方把一起资料外泄归于 AI 自动化工具但未点名工具</sub>

---

[← English original](../../../2026-11/2026-11-27-hong-kong-police-agentic-ai-api-key-breaches.md) · [2026-11 index](../../../2026-11/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
