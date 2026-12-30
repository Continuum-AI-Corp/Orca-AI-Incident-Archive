---
id: 2026-12-27-singapore-police-csa-artex-breaches
lang: zh
source: incidents/2026-12/2026-12-27-singapore-police-csa-artex-breaches.md
title: "新加坡警方与网络安全局称，近期一连串数据泄露使用了 AI 攻击框架，“尤其是 ARTEX”；但没有说明是哪些事件"
summary: |
  **2026 年 12 月 27 日，新加坡警察部队（SPF）与新加坡网络安全局（CSA）表示，近期新加坡多家机构接连发生的数据泄露使用了 AI 工具，包括 agentic 攻击框架，“尤其是 ARTEX”。** 双方的联合通报称，网络犯罪分子用这些框架寻找并利用基础性弱点：暴露的凭据或机密、配置错误的系统，以及防护不足的面向互联网的应用和 API。两家机构认为攻击者身在海外。警方已确定“可能与部分攻击有关”的人员身份，并已请外国警方协助；通报没有提到有人被捕。通报没有点名受害方，没有给出事件数量，没有公布技术证据，也没有说明哪些泄露事件涉及 ARTEX，因此本条目不把任何具名机构与它挂钩。三天前披露的公共医疗集团 NHG Health 入侵事件影响约 110 万人；卫生部长只说这“可能又是一起利用 AI 工具的机会主义攻击”，并称没有证据显示数据外泄。
---

# 新加坡警方与网络安全局称，近期一连串数据泄露使用了 AI 攻击框架，“尤其是 ARTEX”；但没有说明是哪些事件

<sub>Singapore's police and Cyber Security Agency say AI attack frameworks, "particularly ARTEX", were used in the recent series of data breaches in Singapore; they do not say which breaches</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

> [!NOTE]
> **本条目不把任何具名机构与 ARTEX 挂钩。** 警方和 CSA 是就这一连串泄露事件整体指出该工具，并称目前不能披露更多细节。下文提到的机构只是这一连串事件的背景。

## 概要

**2026 年 12 月 27 日，新加坡警察部队（SPF）与新加坡网络安全局（CSA）表示，近期新加坡多家机构接连发生的数据泄露使用了 AI 工具，包括 agentic 攻击框架，“尤其是 ARTEX”。** 双方的联合通报称，网络犯罪分子用这些框架寻找并利用基础性弱点：暴露的凭据或机密、配置错误的系统，以及防护不足的面向互联网的应用和 API。两家机构认为攻击者身在海外。警方已确定“可能与部分攻击有关”的人员身份，并已请外国警方协助；通报没有提到有人被捕。通报没有点名受害方，没有给出事件数量，没有公布技术证据，也没有说明哪些泄露事件涉及 ARTEX，因此本条目不把任何具名机构与它挂钩。三天前披露的公共医疗集团 NHG Health 入侵事件影响约 110 万人；卫生部长只说这“可能又是一起利用 AI 工具的机会主义攻击”，并称没有证据显示数据外泄。

## 攻击链

```mermaid
flowchart LR
    A["据信身在海外的攻击者<br/>部署 agentic 攻击框架，<br/>尤其是 ARTEX"]:::entry
    B["框架搜寻暴露的凭据或机密、<br/>配置错误的系统，以及防护薄弱的<br/>面向互联网的应用和 API"]:::step
    C["新加坡多家机构的弱点被利用<br/>（两家机构未点名，也未给出数量）"]:::step
    D["发生数据泄露；警方提醒<br/>被盗个人信息会被用于诈骗"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**两家机构说了什么。** 联合通报的日期是 2026 年 12 月 27 日。第一句即称，SPF 与 CSA“have established that the recent spate of data breaches against organisations in Singapore involved the use of AI-enabled tools, including Agentic Offensive Frameworks (AOFs)”（已确定近期针对新加坡机构的一连串数据泄露使用了 AI 工具，包括 agentic 攻击框架）。后文又称，调查“have revealed that cybercriminals, involved in the recent spate of cyber incidents against organisations in Singapore, used AOFs, particularly ARTEX”（显示，参与近期针对新加坡机构的一连串网络事件的犯罪分子使用了 AOF，尤其是 ARTEX）。通报把 AOF 描述为把 AI 模型和 agent 与网络安全工具连接起来的软件，主要为合法测试而设计，并举 ARTEX、CyberStrikeAI 和 Cairn 为例。其中只有 ARTEX 被单独点出曾在新加坡使用。

**工具怎么用。** 据通报，这些工具被用来“discover and exploit fundamental security weaknesses, including credentials or secrets exposed in publicly accessible assets, misconfigured systems, and inadequately secured internet-facing applications and APIs”（发现并利用基础性安全弱点，包括公开可访问资产中暴露的凭据或机密、配置错误的系统，以及防护不足的面向互联网的应用和 API）。通报列出的其他能力，如在网络内移动和提取数据，是对 AOF 的一般描述，并不是针对某起泄露的调查结论。

**嫌疑人。** 这些工具“are believed to have been deployed by threat actors based overseas”（据信由身在海外的威胁行为者部署）。SPF“has established the identity of individuals who may be linked to select attacks”（已确定可能与部分攻击有关的人员身份），并已请外国执法机构协助。通报没有给出嫌疑人的姓名、国籍或人数，也没有提到逮捕或起诉。

**尚不清楚的部分。** 通报没有说明有多少起泄露涉及 AOF、哪些机构受害、两家机构如何认定是 ARTEX，也没有说明每次入侵中有多少步骤是工具在无人操作下完成的。“As investigations are ongoing, no further details can be disclosed at this juncture.”（由于调查仍在进行，现阶段不能披露更多细节。）

**这一连串泄露。** 11 月 13 日，CSA 称 9 月以来每月通报的网络事件平均数是 1 月至 8 月平均数的三倍，并称这些事件“do not appear to be part of coordinated campaigns targeting Singapore but reflect a broader global trend of opportunistic attacks”（看来不属于针对新加坡的协同攻击行动，而是反映了全球机会主义攻击的大趋势）。12 月 23 日，CSA 宣布国家网络威胁警戒级别处于升高状态；《星报》引述它的说法，称该级别是 12 月 21 日上调的。媒体有两个统计，时间段不同：Mothership 从新闻报道中统计出，9 月 24 日至 12 月 22 日至少有 34 起涉及新加坡公司的事件，其中 20 起在 12 月；《星报》的报道则称，10 月 24 日至 12 月 23 日至少有 33 起公开报道的事件。两者统计的都是被报道的网络事件，都不是 ARTEX 或 AI 案例的数量。《马来邮报》关于该通报的报道提到 NHG Health、MoneyMax、Koufu 和 Aspial Lifestyle 等近期受影响的机构；这份名单出自媒体，不是出自两家机构。

**NHG Health：另一条较弱的 AI 线索。** 12 月 24 日，公共医疗集团 NHG Health 与医疗科技机构 Synapxe 披露，一套客户关系管理系统在 8 月和 9 月三次遭未经授权访问，12 月 22 日才被发现。涉及约 110 万人的姓名、联系方式、身份证号码、年龄和慢性病行政代码。卫生部长王乙康写道，没有收到赎金要求，并称：“This suggests that it may have been yet another opportunistic attack using AI tools to exploit vulnerabilities.”（这表明，这可能又是一起利用 AI 工具攻击漏洞的机会主义攻击。）部长还说，没有证据显示数据被篡改、损坏、下载或外泄。这是推断，不是调查结论。BleepingComputer 在联合通报发布之前的 12 月 24 日写道，当局“have not disclosed whether any specific AI tools were used”（没有披露是否使用了任何特定的 AI 工具）。NHG Health 自己的公告拒绝自动化访问，本条目没有读到原文，因此上述细节依据的是媒体对联合声明和部长帖文的报道。出于这两点，此案在此只作为背景，没有单独立条。

**新加坡马来亚银行（Maybank）。** 该行 12 月 27 日披露，12 月 24 日发现的一起事件影响约 1,160 名客户，未经授权的转账共 22.7 万新元。CNA 的报道没有把它归因于 AI，本条目不将其计入。

**又有三家披露，均未归因于 AI。** 12 月 29 日，博彩运营商新加坡博彩公司（Singapore Pools，约 49.4 万人）、投资平台 Endowus（经由其安全供应商 Nightfall）和医院集团 IHH Healthcare 披露了数据泄露。The Next Web 写道：“None of the three organisations has blamed AI or named an attacker.”（三家机构都没有归咎于 AI，也没有点名攻击者。）它们只是背景，不是 ARTEX 案例，本条目不将其计入。

**如何定级。** 记为 `incident`，而不是 `report` 或 `policy`：文件虽是通报，核心却是对真实泄露事件的调查结论，与本档案的瑞士、美国和香港条目相同。`WEAPON`：攻击者故意使用 agent 框架。`EXFIL`：两家机构把这些工具与数据泄露联系起来，并就被盗个人信息的滥用发出提醒。评 `high`：警方确认多家机构发生数据泄露。不评 `critical`，因为其中涉及 AI 工具的比例没有公布；可比的日本条目也是这样定级。瑞士和美国条目评 `medium`，理由是汇总性陈述且没有说明影响；本通报同样是汇总性陈述，但说明了影响，即数据泄露、个人信息被盗。可信度 `A`：警方与 CSA 的通报是一手来源，但它没有解释认定 ARTEX 的依据。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | 新加坡警察部队与 CSA：关于新加坡网络攻击调查（含使用 ARTEX 等 agentic 攻击框架）的联合通报（2026-12-27，英文） | <https://www.police.gov.sg/media-hub/news/2026/12/20261227_joint_advisory_by_the_singapore_police_force_spf_and_the_cyber_security_agency_of_singapore_csa_on_investigations_into_the_cyberattacks_in_singapore_including_the_use_of_agentic_offensive_frameworks_such_as_artex> |
| 2 | CNA：近期新加坡数据泄露涉及包括 agentic 攻击框架在内的 AI 工具（2026-12-27，英文） | <https://www.channelnewsasia.com/singapore/data-breaches-singapore-involved-ai-enabled-tools-including-aofs-spf-csa-6738081> |
| 3 | 《海峡时报》：近期数据泄露涉及海外嫌疑人使用 Artex 等 AI 工具（2026-12-27，英文） | <https://www.straitstimes.com/singapore/recent-data-breaches-involved-use-of-ai-agentic-offensive-frameworks-such-as-artex-police-csa> |
| 4 | 《马来邮报》转载 AsiaOne：近期新加坡数据泄露使用了 AI 工具（2026-12-27，英文） | <https://www.malaymail.com/news/singapore/2026/12/27/ai-tools-used-in-recent-singapore-data-breaches-police-identify-linked-suspects/248657> |
| 5 | CSA：网络安全专员就网络威胁致各机构负责人的公开信（2026-12-23，英文） | <https://www.csa.gov.sg/news-events/press-releases/open-letter-from-the-commissioner-of-cybersecurity-to-leaders-of-organisations-in-singapore-on-the-cyber-threat/> |
| 6 | CSA：关于近期通报的网络事件的媒体声明（2026-11-13，英文） | <https://www.csa.gov.sg/news-events/press-releases/media-statement-on-recent-reported-cyber-incidents/> |
| 7 | 《星报》转载《海峡时报》：新加坡网络安全局上调威胁警戒级别（2026-12-23，英文） | <https://www.thestar.com.my/aseanplus/aseanplus-news/2026/12/23/singapores-cyber-security-agency-raises-threat-alert-level-calls-for-reinforcing-of-cyberdefences> |
| 8 | Mothership：过去三个月新加坡至少 34 家公司遭数据泄露（2026-12-23，英文） | <https://mothership.sg/2026/12/at-least-34-companies-in-spore-hit-by-data-breaches-in-last-3-months-whats-causing-this-surge/> |
| 9 | 《星报》转载《海峡时报》：NHG Health 遭入侵，110 万人个人信息被访问（2026-12-25，英文） | <https://www.thestar.com.my/aseanplus/aseanplus-news/2026/12/25/personal-information-of-11-million-people-accessed-in-nhg-health-cyberbreach> |
| 10 | BleepingComputer：新加坡医疗数据泄露影响 110 万人（2026-12-24，英文） | <https://www.bleepingcomputer.com/news/security/singapore-healthcare-data-breach-impacts-11-million-people/> |
| 11 | CNA：新加坡马来亚银行遭网络入侵（2026-12-27，2026-12-28 更新，英文） | <https://www.channelnewsasia.com/singapore/maybank-cyber-breach-227000-unauthorised-fund-transfers-6738401> |
| 12 | The Next Web：新加坡一天内出现三起数据泄露（2026-12-29，英文） | <https://thenextweb.com/news/singapore-data-breaches-singapore-pools-endowus-ihh> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-12-27`（原始：2026-12-27 SPF 与 CSA 联合通报；通报所指的泄露事件没有注明日期，只称“近期一连串”；CSA 称 2026 年 9 月以来通报事件的月均数是 1 月至 8 月的三倍，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) [`EXFIL`](../../../../taxonomy/types.md#exfil) |
| 评级 | **高** `high` |
| 可信度 | **A**——新加坡警察部队与 CSA 的联合通报；CNA 和《海峡时报》据此报道；没有公布受害方、数量或技术指标 |
| 真实伤害 | 有——警方和 CSA 称新加坡多家机构发生了使用这些工具的数据泄露；没有给出数量和机构名称 |
| AI 参与 | 就这一连串事件整体而言已确认 `confirmed`，由 SPF 与 CSA 认定；对任何具名机构均未确立，包括 NHG Health |
| 地区 | 新加坡 |
| 档案 ID | `2026-12-27-singapore-police-csa-artex-breaches` |

<sub>**分类理由：** 警方和国家网络安全机构以调查结论的形式指出，网络犯罪分子在真实的数据泄露（`EXFIL`）中使用了 agentic 攻击框架（`WEAPON`），故为 `incident`、`real_harm: true`。评 `high`：多家机构的损害已确认，但涉及 AI 的部分没有公布数量、受害方或指标，因此不评 `critical`。`confidence: A` 针对两家机构的通报本身；认定 ARTEX 的依据未作解释，已照实写明，没有消解。由于各起泄露没有逐一注明日期，条目日期取通报日期。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-09-01` [JPCERT/CC 与 GMO Cybersecurity 将日本接连发生的网络服务入侵与 AI agent（包括 ARTEX）挂钩](../2026-09/2026-09-01-japan-serial-breaches-ai-agents-artex.md)<br>  <sub>最接近的先例：一国接连发生的泄露，其中只有一部分能与 AI 工具挂钩</sub>
- `2026-11-27` [香港警方称不足两个月处理 30 宗网络安全事故、以零售业为主，指黑客利用自动化工具和代理式 AI 扫描硬编码 API 密钥等漏洞；一间连锁零售店约百万客户资料外泄](../2026-11/2026-11-27-hong-kong-police-agentic-ai-api-key-breaches.md)<br>  <sub>一个月前另一地警方对一波泄露事件的说明，当时没有点名工具</sub>
- `2026-11-30` [CISA 称已应对多起攻击者使用 agentic 攻击框架针对美国联邦机构、州与地方政府及关键基础设施的事件](../2026-11/2026-11-30-cisa-agentic-offensive-frameworks-us-incidents.md)<br>  <sub>另一国网络安全机构在真实事件中点名 ARTEX 和 Cairn，同样没有点名受害方</sub>
- `2026-11-24` [瑞士 NCSC 确认首批成功的 AI agent 网络攻击，包括针对关键基础设施运营方的攻击](../2026-11/2026-11-24-swiss-ncsc-first-ai-agent-attacks.md)<br>  <sub>更早的一次国家级确认，点名 ARTEX 和 CyberStrikeAI</sub>

---

[← English original](../../../2026-12/2026-12-27-singapore-police-csa-artex-breaches.md) · [2026-12 index](../../../2026-12/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
