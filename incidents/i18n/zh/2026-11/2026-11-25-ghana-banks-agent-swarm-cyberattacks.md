---
id: 2026-11-25-ghana-banks-agent-swarm-cyberattacks
lang: zh
source: incidents/2026-11/2026-11-25-ghana-banks-agent-swarm-cyberattacks.md
title: "网络攻击致银行 App 中断，加纳央行下调银行与移动货币限额；行长称之为“agent 蜂群”攻击，书面通告却未提 AI"
summary: |
  **自 2026 年 11 月 25 日起，加纳多家银行的客户无法使用数字服务；11 月 29 日，加纳银行（央行）表示“近期的网络攻击”针对了包括金融体系内机构在内的多个经济部门，并临时下调了银行账户和移动货币钱包的每日限额。** 自 11 月 25 日起，Fidelity Bank 的客户无法向移动钱包或其他银行转账；据 Dark Reading 报道，Stanbic、Access、First Atlantic 以及全国最大的银行 GCB 也报告了类似问题。央行的新闻稿没有点名任何机构，提到有的银行把中断归因于系统维护或技术问题，称没有迹象表明客户存款受损，并对移动货币代理商设立了每日和每月限额、延长了银行营业时间。行长 Johnson Pandit Asiama 在 11 月 28 日的主旨演讲中提到“本周愈演愈烈、日益增多的 agent 蜂群网络攻击事件”，要求银行和支付服务商部署智能反欺诈监测工具；次日央行在 X 上重复了这一说法。书面新闻稿和网络安全局（Cyber Security Authority）的公告都没有提到 AI；另一处直接说法只有彭博社援引的银行监管负责人的话：攻击“涉及使用人工智能”。总统 John Mahama 下令成立由网络安全局牵头的工作组。目前没有公布任何 AI agent 参与的证据，因此 AI 参与记为 `unverified`。
---

# 网络攻击致银行 App 中断，加纳央行下调银行与移动货币限额；行长称之为“agent 蜂群”攻击，书面通告却未提 AI

<sub>Ghana's central bank cuts bank and mobile-money limits after cyberattacks disrupt banking apps; its Governor calls them "agent swarm" attacks, its written notices do not mention AI</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: B](https://img.shields.io/badge/confidence-B-2359A8?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square)

> [!WARNING]
> **AI 参与未经证实，个别中断的原因也有分歧。** “agent 蜂群”一词来自行长 11 月 28 日的主旨演讲和加纳银行次日在 X 上的帖子；该行 11 月 29 日的书面新闻稿和网络安全局的公告都没有提到 AI，也没有公布任何 AI agent 的证据。另一处直接说法——攻击“涉及使用人工智能”——是彭博社援引的该行银行监管负责人的话，本条经 Dark Reading 转引。关于中断，银行自己的解释（Fidelity：先说“网络中断”，后说技术问题；Stanbic：系统维护）与监管方“网络攻击”的说法不同；加纳银行没有点名任何机构，也没有确认所有报告的中断都与攻击有关。下文将两方说法并列。

## 概要

**自 2026 年 11 月 25 日起，加纳多家银行的客户无法使用数字服务；11 月 29 日，加纳银行（央行）表示“近期的网络攻击”针对了包括金融体系内机构在内的多个经济部门，并临时下调了银行账户和移动货币钱包的每日限额。** 自 11 月 25 日起，Fidelity Bank 的客户无法向移动钱包或其他银行转账；据 Dark Reading 报道，Stanbic、Access、First Atlantic 以及全国最大的银行 GCB 也报告了类似问题。央行的新闻稿没有点名任何机构，提到有的银行把中断归因于系统维护或技术问题，称没有迹象表明客户存款受损，并对移动货币代理商设立了每日和每月限额、延长了银行营业时间。行长 Johnson Pandit Asiama 在 11 月 28 日的主旨演讲中提到“本周愈演愈烈、日益增多的 agent 蜂群网络攻击事件”，要求银行和支付服务商部署智能反欺诈监测工具；次日央行在 X 上重复了这一说法。书面新闻稿和网络安全局（Cyber Security Authority）的公告都没有提到 AI；另一处直接说法只有彭博社援引的银行监管负责人的话：攻击“涉及使用人工智能”。总统 John Mahama 下令成立由网络安全局牵头的工作组。目前没有公布任何 AI agent 参与的证据，因此 AI 参与记为 `unverified`。

## 攻击链

```mermaid
flowchart LR
    A["网络攻击针对加纳金融体系内机构<br/>及其他经济部门<br/>（手法未披露）"]:::entry
    B["11 月 25 日起：Fidelity 等大银行的转账、App、<br/>即时跨行和 GhQR 服务相继失灵<br/>（据媒体报道）"]:::step
    C["11 月 28 日：行长提到“agent 蜂群”攻击；<br/>11 月 29 日：央行下调银行与钱包每日限额、<br/>限制代理商、延长营业时间"]:::step
    D["全国性支付限制；未见存款受损；<br/>网络安全局牵头的工作组介入"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**中断情况。** Graphic Online 报道，Fidelity Bank 的客户自 11 月 25 日起报告移动货币转账失败，该行后来称是技术问题影响了账户转钱包、即时跨行转账和 GhQR 支付；Stanbic Bank 的手机 App 在 11 月 28 日被报告无法使用，该行称是系统维护。Dark Reading 把最初的迹象定在 11 月 25 日的 Fidelity（当时距其首次公开募股只有几天），称该行起初把它说成持续了好几天的“网络中断”，并补充说 Stanbic、Access Bank、First Atlantic 和 GCB Bank 也报告了类似事件，其中一些持续到 12 月。Security Affairs 援引二手报道，把开始时间定在 11 月 27 日，并点名 Access、GCB、First Atlantic 和 Fidelity。

**加纳银行写了什么。** 其 11 月 29 日的新闻稿称，该行“谨此告知公众，近期发生了针对包括金融体系内机构在内的多个经济部门的网络攻击，并有部分银行和数字支付服务中断的报告”。它正与网络安全局（CSA）、各银行、专业存款机构、支付服务商和银行间清算运营方 GhIPSS 合作，并表示：“目前，没有任何迹象表明客户存款受损。”即日起，它临时下调了移动货币钱包和银行账户的每日限额，对移动货币代理商实行每日和每月限额，并为需要办理超过新限额交易的客户延长银行营业时间；在 App、网上银行、账户转钱包、即时跨行转账或 GhQR 服务不可用时，引导客户使用 ATM、USSD、GhanaPay、柜台或授权代理。新闻稿“注意到部分机构将中断归因于系统维护，另一些归因于技术问题”。它没有公布限额数字，没有点名任何机构或攻击者，也没有提到 AI。

**行长说了什么。** 11 月 28 日（星期六）在阿克拉举行的“行长日”年度银行家晚宴上，行长 Johnson Pandit Asiama 在主旨演讲中说：“鉴于本周愈演愈烈、日益增多的 agent 蜂群网络攻击事件，特此指示各银行和支付服务商立即部署能检测并即时拦截可疑交易的智能反欺诈监测工具。”他还说，资金“可以在一个周末之内，从金融科技服务商转到银行账户或移动钱包，再转入加密资产”，宣布设立配有专线电话的 24 小时网络应急响应小组，并允许银行延长营业时间、在周末开门。演讲没有给出关于这些攻击的更多细节。Dark Reading 指出，仅凭演讲无法判断他指的是一般意义上的 agent 化攻击，还是当周事件的成因；它还报道，央行次日在 X 上的帖子提到了“针对本周 agent 蜂群网络攻击的紧急措施”。

**其他官方说法。** 据 Dark Reading 报道，CSA 11 月 29 日的公告没有提到 AI；BankInfoSecurity 报道，CSA 表示正与央行、各银行和电信运营商一起调查，并警告违反 2020 年网络安全法的金融机构可能受罚。据 Dark Reading，唯一关于 AI 的直接说法来自加纳银行银行监管负责人 Ismail Adam，他对彭博社说“这些攻击涉及使用人工智能”；到 12 月 1 日，该行一名代表还对彭博社说，事件已“基本得到控制”。通信部长 Samuel Nartey George 12 月 1 日在议会表示，CSA 及相关机构知道发生了什么、幕后是谁，但要求在闭门会议中披露。总统 John Dramani Mahama 指示他组建由 CSA 牵头的工作组，该工作组 12 月 1 日首次开会，预计 12 月 8 日前提交报告。

**未知的部分。** 关于攻击的技术说明、入侵点、攻击者、可能的欺诈转账金额和新的限额数字都没有公布，也没有发布任何证据表明使用了 AI agent（更不用说“蜂群”）。一家加纳媒体关于有人被捕的报道没有其他来源佐证，本条不予采用。

**如何定级。** `incident`：央行确认金融体系内机构遭到网络攻击，并实施了紧急限额。`WEAPON`：官员把攻击归于使用 AI 的攻击者，具体说法是“agent 蜂群”攻击。`real_harm: true`：多家大银行的 App 和数字支付中断，全国银行与移动货币客户的每日交易限额被下调。评 `high` 而非 `critical`：全国银行体系受扰，但未见存款受损，也没有公布损失。`confidence: B`：攻击本身和应对措施有央行自己的文件为据，但哪些中断由攻击造成依赖媒体报道，AI 说法则依赖一场演讲、一条社交媒体帖子和一句被转述的官员发言。`disputed: true` 与 `ai_involvement: unverified` 见上方警告。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | 加纳银行：新闻稿《近期网络攻击与服务中断》（2026-11-29） | <https://www.bog.gov.gh/wp-content/uploads/2026/11/PRESS-RELEASE-RECENT-CYBER-ATTACKS-AND-SERVICE-DISRUPTIONS-MEASURES-TO-SAFEGUARD-THE-FINANCIAL-SYSTEM-AND-PROTECT-CUSTOMERS-FUNDS-29112026-1.pdf> |
| 2 | 加纳银行：行长在 2026 年“行长日”年度银行家晚宴上的主旨演讲（2026-11-28） | <https://www.bog.gov.gh/wp-content/uploads/2026/11/Keynote-Address-by-Governor-Dr-Johnson-Pandit-Asiama-at-the-2026-Governors-Day-Annual-Bankers-Dinner-281126.pdf> |
| 3 | Dark Reading（2026-12-03） | <https://www.darkreading.com/cyberattacks-data-breaches/cyberattacks-ghanaian-bank-ai-swarms> |
| 4 | BankInfoSecurity（2026-11-30） | <https://www.bankinfosecurity.com/ghana-caps-payments-after-agent-swarm-cyberattacks-a-33548> |
| 5 | Graphic Online：网络攻击促使加纳银行紧急限制数字支付（2026-11-30） | <https://www.graphic.com.gh/business/business-news/cyberattacks-prompt-emergency-bog-caps-on-digital-payments.html> |
| 6 | Graphic Online：“Agent swarm”（2026-11-30） | <https://www.graphic.com.gh/business/business-news/agent-swarm-bog-reveals-the-sophisticated-cyber-attack-behind-banking-disruptions.html> |
| 7 | Security Affairs（2026-12-02） | <https://securityaffairs.com/204511/security/ghanas-central-bank-rations-cash-as-agent-swarm-attacks-hit-banks.html> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-11-25`（原始：2026-11-25 首次报告中断，Fidelity Bank 转账；行长主旨演讲 2026-11-28；加纳银行新闻稿与下调限额 2026-11-29；据 Dark Reading 转述，加纳银行代表对彭博社称到 2026-12-01 已“基本得到控制”，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) |
| 评级 | **高** `high` |
| 可信度 | **B**——央行自己的新闻稿与主旨演讲确认了攻击和措施；各银行的中断情况与 AI 引语来自 Dark Reading、BankInfoSecurity、Graphic Online 和 Security Affairs |
| 真实伤害 | 有——多家大银行的 App 和数字支付中断；全国银行账户与移动货币钱包的每日限额被下调；未见存款受损 |
| AI 参与 | 未经证实 `unverified`——“agent 蜂群”出现在行长演讲和一条 X 帖子里，另有一名监管官员被转述称使用了 AI；书面通告未提 AI，也没有公布证据 |
| 地区 | 加纳 |
| 争议 | 是 `disputed: true`——银行把中断归因于网络、技术或维护问题，监管方则称网络攻击且未点名机构；AI 说法不在书面记录中 |
| 档案 ID | `2026-11-25-ghana-banks-agent-swarm-cyberattacks` |

<sub>**分类理由：** 一波经央行确认、针对加纳金融业的网络攻击，官员称其涉及 AI（`WEAPON`），服务中断和全国限额使其成为 `incident`、`real_harm: true`。评 `high` 而非 `critical`：全国性中断，但未见存款受损，也没有公布损失。`confidence: B` 与 `ai_involvement: unverified`：AI 说法依据的是演讲、社交媒体帖子和被转述的官员发言，而非公布的证据；`disputed: true`：银行与监管方对个别中断给出了不同原因。地区取 `GH`。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-11-24` [瑞士 NCSC 确认首批成功的 AI agent 网络攻击，包括针对关键基础设施运营方的攻击](2026-11-24-swiss-ncsc-first-ai-agent-attacks.md)<br>  <sub>同一周另一个把攻击归于 AI agent 的国家机构</sub>
- `2026-11-26` [英国就业与养老金部遭网络攻击后下线服务，首相称攻击由 AI 工具促成](2026-11-26-uk-dwp-cyberattack-ai-enabled.md)<br>  <sub>次日另一个政府在未公布证据的情况下把一起致服务中断的攻击归于 AI 工具</sub>
- `2026-07-01` [台湾核安会等政府机构被 agent 蜂群攻破](../2026-07/2026-07-01-taiwan-government-agent-swarm.md)<br>  <sub>更早一起被描述为 agent 蜂群的入侵</sub>

---

[← English original](../../../2026-11/2026-11-25-ghana-banks-agent-swarm-cyberattacks.md) · [2026-11 index](../../../2026-11/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
