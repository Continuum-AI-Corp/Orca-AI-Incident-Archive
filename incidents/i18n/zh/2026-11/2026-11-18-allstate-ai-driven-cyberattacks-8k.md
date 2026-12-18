---
id: 2026-11-18-allstate-ai-driven-cyberattacks-8k
lang: zh
source: incidents/2026-11/2026-11-18-allstate-ai-driven-cyberattacks-8k.md
title: "Allstate 向美国 SEC 披露：自 11 月 18 日起其系统中的可疑活动，公司现认为是 AI 驱动的网络攻击；下线应用导致客服、代理人支持和新业务销售中断"
summary: |
  **2026 年 12 月 15 日，The Allstate Corporation 在提交给美国证券交易委员会（SEC）的 8-K 表格中称，自 11 月 18 日起，公司在其技术环境中发现了若干时段的可疑活动，“公司现认为这些是人工智能驱动的网络攻击”；作为应对，公司下线了应用并暂停了对部分系统的访问，导致客户服务、代理人支持和新业务销售暂时中断。** Allstate 是美国最大的财产和意外险公司之一，称已聘请外部取证专家、通报执法部门，并在回应监管机构的问询；调查仍在进行，事件的全部范围、性质和影响尚不清楚，但公司认为该事件没有、也不太可能对其财务状况造成重大影响。董事长兼 CEO Tom Wilson 在同日致客户的信中写道：“过去几周，Allstate 几乎持续不断地遭到旨在侵入或瘫痪技术系统的人工智能工具攻击”，抵御这些攻击“需要对运营系统进行轮流停机”；Allstate 已撤销滞纳金、恢复已失效的保单，并将补偿客户的其他损失。停机在感恩节前夕为公众所知；TechCrunch 援引了解一次内部会议的消息人士报道，Allstate 向其代理机构提供每名代理人 500 至 15,000 美元、平均约 2,000 美元的经济补助。Allstate 没有公布任何工具、攻击者、入侵点或技术指标，也没有说明客户数据是否被访问，因此 AI 参与记为 `unverified`；本条记录的伤害是业务中断。
---

# Allstate 向美国 SEC 披露：自 11 月 18 日起其系统中的可疑活动，公司现认为是 AI 驱动的网络攻击；下线应用导致客服、代理人支持和新业务销售中断

<sub>Allstate tells the SEC that suspicious activity in its systems from 18 November was, it now believes, AI-driven cyberattacks; taking applications offline disrupted customer service, agent support and sales</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square)

> [!WARNING]
> **AI 参与未经证实。** 依据只有 Allstate 自己的措辞：8-K 称公司“现认为”这些可疑活动是“人工智能驱动的网络攻击”，CEO 的信称 Allstate 遭到“旨在侵入或瘫痪技术系统的人工智能工具”攻击。没有公布任何工具、框架、攻击者、入侵点或指标；Dark Reading 指出，当周披露事件的几家保险公司都没有说明攻击者如何进入、是谁。因此记为 `ai_involvement: unverified`。本条记录的 `real_harm` 指客户服务、代理人支持和销售的中断；Allstate 没有说明是否有客户数据被访问。

## 概要

**2026 年 12 月 15 日，The Allstate Corporation 在提交给美国证券交易委员会（SEC）的 8-K 表格中称，自 11 月 18 日起，公司在其技术环境中发现了若干时段的可疑活动，“公司现认为这些是人工智能驱动的网络攻击”；作为应对，公司下线了应用并暂停了对部分系统的访问，导致客户服务、代理人支持和新业务销售暂时中断。** Allstate 是美国最大的财产和意外险公司之一，称已聘请外部取证专家、通报执法部门，并在回应监管机构的问询；调查仍在进行，事件的全部范围、性质和影响尚不清楚，但公司认为该事件没有、也不太可能对其财务状况造成重大影响。董事长兼 CEO Tom Wilson 在同日致客户的信中写道：“过去几周，Allstate 几乎持续不断地遭到旨在侵入或瘫痪技术系统的人工智能工具攻击”，抵御这些攻击“需要对运营系统进行轮流停机”；Allstate 已撤销滞纳金、恢复已失效的保单，并将补偿客户的其他损失。停机在感恩节前夕为公众所知；TechCrunch 援引了解一次内部会议的消息人士报道，Allstate 向其代理机构提供每名代理人 500 至 15,000 美元、平均约 2,000 美元的经济补助。Allstate 没有公布任何工具、攻击者、入侵点或技术指标，也没有说明客户数据是否被访问，因此 AI 参与记为 `unverified`；本条记录的伤害是业务中断。

## 攻击链

```mermaid
flowchart LR
    A["11 月 18 日起：Allstate 技术环境中出现<br/>若干时段的可疑活动，公司现认为<br/>是 AI 驱动的网络攻击"]:::entry
    B["启动事件响应并聘请外部取证专家；<br/>下线应用，暂停对部分系统的访问"]:::step
    C["轮流停机，感恩节前夕为公众所知：<br/>客户服务、代理人支持和<br/>新业务销售中断"]:::step
    D["12 月 15 日 8-K：预计无重大财务影响；<br/>撤销滞纳金、恢复保单，向代理人提供<br/>500-15,000 美元；未说明数据是否被访问"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**申报文件。** Allstate 在一份日期为 2026 年 12 月 15 日的 8-K 表格中，以第 8.01 项（“其他事项”）披露了这一事件，签署人为副总裁、副总法律顾问兼公司秘书 Julie Cho。文件称，“自 2026 年 11 月 18 日起”，公司“在其技术环境中发现了若干时段的可疑活动，公司现认为这些是人工智能驱动的网络攻击”；公司启动了事件响应流程，“以调查、遏制和修复该事件”，并聘请了外部取证专家和其他外部专家；公司“下线了应用并暂停了对部分系统的访问”，这些措施“暂时中断了客户服务、代理人支持和新业务销售职能”。文件称已启用备用方案处理理赔、提供道路救援、尽量减少对客户的影响，并采取措施使受影响的客户不会因此失去保障或产生滞纳金。“事件的全部范围、性质和影响尚不清楚。”根据目前掌握的信息，公司认为该事件没有、也不太可能对其财务状况或经营业绩造成重大影响。公司已通报执法部门，正在回应监管机构的问询，并将“视情况”通知监管机构以及受影响的各方和个人。

**CEO 的信。** 一封题为《保护 Allstate 的客户》、日期为 12 月 15 日、由董事长、总裁兼 CEO Tom Wilson 署名的致客户信写道：“过去几周，Allstate 几乎持续不断地遭到旨在侵入或瘫痪技术系统的人工智能工具攻击。我们积极抵御了这些 AI 驱动的网络攻击，并加强了网络防御。遗憾的是，这需要对运营系统进行轮流停机，其中一些系统支撑着客户服务。”信中称 Allstate 已撤销滞纳金、恢复已失效的保单，“即使与运营中断无关”，将补偿其他损失，并将“倡导对人工智能进行适当监管”。随附的问答没有说明数据是否被访问（“如果我们确定您的敏感信息被访问，我们将帮助保护您”），称停机是“加强网络防护所必需的”，并表示 Allstate 预计“在可预见的未来网络安全威胁将增加”。

**对代理人和客户的影响。** TechCrunch 报道，停机在感恩节前夕为公众所知，当时 Allstate 网站已无法为客户提供服务；停机期间客户和代理人都没有被告知 Allstate 是否遭到攻击。该报道援引描述一次内部会议的消息人士称，管理层承认代理机构在停机期间产生了运营开支，并提供经济补助，每名代理人最低 500 美元、最高 15,000 美元，平均约 2,000 美元。Dark Reading 援引 Artemis Security 的 Shachar Hirshberg 称，Allstate 下线系统时，代理人无法报价，也无法查看客户记录。Cybersecurity Dive 称这是“一次持续数日、在投保人和保险经纪人中造成广泛混乱的停机”。Cybernews 报道，申报后 Allstate 股价在盘后交易中下跌 1.6%。

**披露时机。** TechCrunch 指出，上市公司须在认定网络安全事件具有重大性后四个工作日内提交 8-K，而 Allstate 直到 12 月 15 日才申报，且仍称影响并不重大。这份申报是以“其他事项”而非重大网络安全事件的形式提交的。

**同一周的其他保险公司。** 据 Cybersecurity Dive 和 Dark Reading，MetLife（11 月 18 日发生、影响其美国团体福利门户的安全事件）和 Athene（12 月 9 日发现未经授权的活动）在同一 24 小时内提交了 8-K。本档案未收录它们：在这两家媒体引用的段落中，MetLife 没有把事件归因于 AI，Athene 的 CEO 谈的是 agentic AI 正在改变整个金融机构的安全格局，而不是描述其自身遭入侵的方式。

**尚不清楚的。** AI 判断的依据是什么；入侵点、触及的系统和攻击者；是否有数据被访问或带走；停机总共持续了多久。

**如何定级。** `incident`：一家上市公司向其监管机构确认了一起它认为由 AI 驱动、造成业务影响的网络事件。`WEAPON`：Allstate 把这些活动归因于使用 AI 工具的攻击者。`real_harm: true` 针对客户服务、代理人支持和新业务销售长达数周的中断，代理人获得补助，客户费用被撤销；没有确认的数据泄露。评 `high` 而非 `critical`：只涉及一家公司，没有确认的数据丢失，预计无重大财务影响；不评 `medium`，因为一家大型保险公司面向客户的业务中断了数周。`confidence: A`：Allstate 自己的 8-K 和 CEO 信，并有 TechCrunch、Cybernews、Cybersecurity Dive 和 Dark Reading 报道。`ai_involvement: unverified`，见上方警告；这与本档案对其他没有技术细节的归因（如英国 DWP、College Board 两条记录）的处理一致。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | The Allstate Corporation：8-K 表格第 8.01 项（2026-12-15 提交） | <https://www.sec.gov/Archives/edgar/data/899051/000089905126000166/all-20261215.htm> |
| 2 | Allstate：《保护 Allstate 的客户》，CEO Tom Wilson 的信及问答（2026-12-15） | <https://www.allstate.com/serviceupdate> |
| 3 | TechCrunch（2026-12-15） | <https://techcrunch.com/2026/12/15/allstate-finally-admits-massive-tech-outage-was-caused-by-ai-driven-cyberattacks/> |
| 4 | Cybernews（2026-12-16） | <https://cybernews.com/news/allstate-ai-driven-cyberattacks-insurer-investigation/> |
| 5 | Cybersecurity Dive（2026-12-16） | <https://www.cybersecuritydive.com/news/allstate-metlife-athene-impacted-attacks-insurance/886048/> |
| 6 | Dark Reading（2026-12-16） | <https://www.darkreading.com/cyber-risk/insurance-sector-cybersecurity-challenges-attacks> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-11-18`（原始：据 Allstate 的 8-K，可疑活动自该日开始；停机于感恩节（2026-11-26）前夕为公众所知；2026-12-15 提交 8-K（第 8.01 项）并发布 CEO 致客户信，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) |
| 评级 | **高** `high` |
| 可信度 | **A**——Allstate 自己的 8-K 和 CEO 信；TechCrunch、Cybernews、Cybersecurity Dive 与 Dark Reading |
| 真实伤害 | 有——数周的轮流停机中断了客户服务、代理人支持和新业务销售；每名代理人获 500-15,000 美元补助；未说明数据是否被访问 |
| AI 参与 | 未经证实 `unverified`——Allstate “现认为”这些活动由 AI 驱动；没有公布工具或证据 |
| 地区 | [美国](../../../../regions/us.md) |
| 档案 ID | `2026-11-18-allstate-ai-driven-cyberattacks-8k` |

<sub>**分类理由：** 一家大型保险公司向 SEC 表示，它认为由 AI 驱动的网络攻击（`WEAPON`）迫使其下线应用，故为 `incident`；`real_harm: true` 针对的是业务中断，而不是数据丢失。评 `high`：一家公司数周的中断，没有确认的数据泄露，预计无重大财务影响。`ai_involvement: unverified`，因为这一归因只是公司的判断，没有公布任何技术内容。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-11-27` [College Board 称攻击者借“先进 AI 工具”侵入其账户创建与 CSS Profile 系统，部分用户基本账户信息外泄](2026-11-27-college-board-ai-tools-account-breach.md)<br>  <sub>同月另一家美国机构在没有技术细节的情况下把入侵归因于 AI 工具</sub>
- `2026-12-02` [美国至少 17 个州的失业保险系统遭攻击、门户下线；马里兰州就其所称的 AI 驱动网络安全事件宣布进入紧急状态](../2026-12/2026-12-02-us-state-unemployment-systems-ai-driven-attacks.md)<br>  <sub>同期被归因于 AI 的美国公共系统攻击；Allstate CEO 在信中把失业救济列为网络攻击如今影响的服务之一</sub>
- `2026-11-26` [英国就业与养老金部遭网络攻击后下线服务，首相称攻击由 AI 工具促成](2026-11-26-uk-dwp-cyberattack-ai-enabled.md)<br>  <sub>一周后另一起被归因于 AI 工具、导致服务下线的攻击</sub>
- `2026-11-30` [CISA 称已应对多起攻击者使用 agentic 攻击框架针对美国联邦机构、州与地方政府及关键基础设施的事件](2026-11-30-cisa-agentic-offensive-frameworks-us-incidents.md)<br>  <sub>同几周美国政府层面关于 agentic 攻击的背景</sub>

---

[← English original](../../../2026-11/2026-11-18-allstate-ai-driven-cyberattacks-8k.md) · [2026-11 index](../../../2026-11/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
