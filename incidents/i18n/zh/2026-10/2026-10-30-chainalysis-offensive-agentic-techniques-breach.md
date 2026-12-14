---
id: 2026-10-30-chainalysis-offensive-agentic-techniques-breach
lang: zh
source: incidents/2026-10/2026-10-30-chainalysis-offensive-agentic-techniques-breach.md
title: "Chainalysis 称攻击者用“攻击性 agentic 技术”侵入其系统和内部工具，后又确认全体用户的密码哈希和有效令牌外泄"
summary: |
  **区块链分析公司 Chainalysis（其工具被执法机构、交易所和金融机构使用）于 2026 年 10 月 30 日披露：“本月，Chainalysis 发现一名外部行为者使用攻击性 agentic 技术，未经授权访问了 Chainalysis 的系统和内部工具。”** 首份通知称被访问的只是用户 ID、全名、电子邮件地址和组织角色标签等非敏感数据，没有迹象表明调查内容、明文密码、MFA 密钥或会话令牌遭访问。此后情况恶化：11 月 2 日它下线了 Reactor 和 Data Solutions；11 月 4 日它表示一次“on-path attack”（中间人攻击）泄露了部分客户的密码，并称 11 月 2 日（周一）发现“全体 Chainalysis 用户的姓名、用户名、密码哈希和有效令牌”已暴露给恶意行为者；在又发现异常活动后，它把 KYT、地址筛查产品和登录页也一并下线。所有用户都须重置密码并轮换 API 密钥；Reactor、KYT 和 Address Screening 于 11 月 7 日恢复，Data Solutions 于 11 月 10 日恢复。Chainalysis 称仍没有证据表明调查数据遭访问或归因数据被篡改，并称事件与币安被盗无关。它没有就“agentic 技术”、攻击者或入口给出任何技术细节，因此 AI 参与记为 `unverified`。
---

# Chainalysis 称攻击者用“攻击性 agentic 技术”侵入其系统和内部工具，后又确认全体用户的密码哈希和有效令牌外泄

<sub>Chainalysis says an attacker using "offensive agentic techniques" broke into its systems and internal tools, later exposing password hashes and live tokens for all users</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square)

> [!WARNING]
> **AI 参与未经证实。** Chainalysis 关于 AI 的唯一说法是它“detected an external actor using offensive agentic techniques”（发现一名外部行为者使用攻击性 agentic 技术），外加一句泛泛的“an industry-wide rise in AI-driven cyberattacks”（全行业 AI 驱动的网络攻击在增多）。它没有说明这些 agentic 技术是什么、利用了哪些漏洞、触及了哪些内部工具、攻击者停留了多久，也没有点名任何工具、框架或行为者。BleepingComputer 指出，不清楚攻击者用的是 ARTEX 这类现成的 agentic 框架还是自建的 agent；The Register 称 Chainalysis“implied that the culprits used an AI agent”（暗示作案者使用了 AI agent）。因此记为 `ai_involvement: unverified`。

## 概要

**区块链分析公司 Chainalysis（其工具被执法机构、交易所和金融机构使用）于 2026 年 10 月 30 日披露：“本月，Chainalysis 发现一名外部行为者使用攻击性 agentic 技术，未经授权访问了 Chainalysis 的系统和内部工具。”** 首份通知称被访问的只是用户 ID、全名、电子邮件地址和组织角色标签等非敏感数据，没有迹象表明调查内容、明文密码、MFA 密钥或会话令牌遭访问。此后情况恶化：11 月 2 日它下线了 Reactor 和 Data Solutions；11 月 4 日它表示一次“on-path attack”（中间人攻击）泄露了部分客户的密码，并称 11 月 2 日（周一）发现“全体 Chainalysis 用户的姓名、用户名、密码哈希和有效令牌”已暴露给恶意行为者；在又发现异常活动后，它把 KYT、地址筛查产品和登录页也一并下线。所有用户都须重置密码并轮换 API 密钥；Reactor、KYT 和 Address Screening 于 11 月 7 日恢复，Data Solutions 于 11 月 10 日恢复。Chainalysis 称仍没有证据表明调查数据遭访问或归因数据被篡改，并称事件与币安被盗无关。它没有就“agentic 技术”、攻击者或入口给出任何技术细节，因此 AI 参与记为 `unverified`。

## 攻击链

```mermaid
flowchart LR
    A["Chainalysis 所称使用“攻击性 agentic 技术”<br/>的外部行为者<br/>（未披露工具、入口或行为者）"]:::entry
    B["未授权访问 Chainalysis 系统和内部工具；<br/>用户 ID、姓名、邮箱、角色标签被访问<br/>（10 月 30 日通知）"]:::step
    C["“on-path attack”泄露部分密码；<br/>全体用户的姓名、用户名、密码哈希和<br/>有效令牌被发现已暴露（11 月 2 日）"]:::step
    D["Reactor、Data Solutions、KYT、地址筛查<br/>和登录页下线；全体用户重置密码、<br/>轮换 API 密钥；11 月 7–10 日恢复"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**首次披露（10 月 30 日）。** Chainalysis 的事件页以 10 月 30 日（周五）的更新开头，称它“was recently the target of a cybersecurity incident, similar to many other tech platforms in recent weeks”（近期遭遇一起网络安全事件，与最近几周许多其他科技平台的遭遇类似），称“no evidence of unauthorized access to investigation content, authentication credentials, or session tokens”（没有证据表明调查内容、认证凭据或会话令牌遭未授权访问），并称事件“is not related to the recent crypto theft at Binance”（与近期币安的加密货币被盗无关）。随之公布的客户邮件写道：“This month, Chainalysis detected an external actor using offensive agentic techniques to gain unauthorized access to Chainalysis systems and internal tools. Our teams have been working around the clock to investigate unauthorized activity, patch vulnerabilities, and harden our systems.”（本月，Chainalysis 发现一名外部行为者使用攻击性 agentic 技术，未经授权访问了 Chainalysis 的系统和内部工具。我们的团队一直在昼夜调查未授权活动、修补漏洞、加固系统。）邮件列出被访问的数据为“user IDs, full names, email addresses, and organization role labels”（用户 ID、全名、电子邮件地址和组织角色标签），并称已聘请第三方专家，且“using sophisticated large language models to support a broader review of our platform's security”（正在用先进的大语言模型协助对平台安全做更全面的审查）。BleepingComputer 把发布时间记为当天（周五）美东时间约 17:14，并称一名发言人确认了事件，Chainalysis 未分享技术细节。

**事态升级（11 月 2 日至 4 日）。** 11 月 2 日（周一），Chainalysis 称正在应对“ongoing cyber threats”（持续的网络威胁），并已主动下线 Reactor 和 Data Solutions，同时让合规交易监测产品继续运行。11 月 4 日美东时间 9:50，它公布了一封客户邮件，称在一场“ongoing multifront cyberattack”（持续的多线网络攻击）中，一次“on-path attack”“exposed a subset of customer passwords, including yours”（泄露了部分客户的密码，包括您的密码）；它表示该攻击途径已被遏制，并锁定了这些账户。10:30，它以发现异常活动为由，下线了 KYT（用户界面和 API）、其他地址筛查产品和登录页，Reactor、Data Solutions 和 Chain (Beta) 仍处于下线状态。23:00，它表示：“On Monday, we discovered certain customer information including names, usernames, password hashes and live tokens for all Chainalysis users were exposed to a malicious actor”（周一我们发现，全体 Chainalysis 用户的部分客户信息，包括姓名、用户名、密码哈希和有效令牌，已暴露给恶意行为者），并正在直接通知 KYT 账户似乎遭未授权访问的客户。The Register 指出，Chainalysis 没有说明密码使用的哈希算法。

**恢复（11 月 6 日至 10 日）。** 访问权限在 IP 白名单的保护下分阶段恢复，每名用户都须先重置密码、轮换 API 密钥，才能登记交易。Reactor、KYT（界面和 API）和 Address Screening 于 11 月 7 日（周六）恢复上线；Data Solutions 于 11 月 10 日（周二）恢复。整个过程中，Chainalysis 一直称“no evidence that any investigations data has been accessed or Chainalysis attribution data has been manipulated”（没有证据表明任何调查数据遭访问或 Chainalysis 归因数据被篡改）。

**各方说法的差异。** The Register 写的是 Chainalysis“detected the intrusion on October 30”（于 10 月 30 日发现入侵）；Chainalysis 自己说是“本月”发现了该行为者，10 月 30 日是披露日期。BleepingComputer 11 月 6 日的报道称全体客户的用户名和密码哈希是“in an 'on-path attack'”（在一次 on-path attack 中）泄露的；而 Chainalysis 自己的表述把 on-path attack 与“a subset of customer passwords”（部分客户的密码）挂钩，并未说明全体用户数据是如何暴露的。The Hacker News 把这次披露与同期其他与 AI 有关的入侵并列报道，但没有把 Chainalysis 与其中任何一起联系起来。

**未知的部分。** “攻击性 agentic 技术”具体是什么，这一说法有何证据；入口以及触及了哪些内部工具；入侵从何时开始；所用的哈希算法；全体用户数据是如何暴露的；攻击者是谁。

**如何定级。** `incident`：受害方确认遭未授权访问、全体用户的凭据和有效令牌暴露、核心产品停摆多日。`WEAPON`：受害方把入侵归于使用 agentic 技术的行为者；`CRED`：密码哈希、有效令牌和部分密码暴露，并被迫全员重置和轮换密钥。`real_harm: true`。评 `high`：一家客户包括执法机构的公司，全体用户的凭据暴露，但没有证据表明调查数据遭访问。`confidence: A`：Chainalysis 自己的事件页，BleepingComputer、The Register、The Hacker News 与 IPA 据此报道。`ai_involvement: unverified` 见上方警告。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | Chainalysis：Updated Nov 10: Chainalysis Security Incident Information（2026-10-30，更新至 2026-11-10） | <https://www.chainalysis.com/blog/security-incident-october-30/> |
| 2 | BleepingComputer（2026-10-31） | <https://www.bleepingcomputer.com/news/security/chainalysis-discloses-data-breach-from-offensive-agentic-techniques/> |
| 3 | The Register（2026-11-05） | <https://www.theregister.com/cyber-crime/2026/11/05/october-crypto-tracker-hack-access-cracked-law-enforcement-tokens-packed/5307852> |
| 4 | BleepingComputer（2026-11-06） | <https://www.bleepingcomputer.com/news/security/chainalysis-says-breach-exposed-credentials-for-all-customers/> |
| 5 | The Hacker News（2026-11-06） | <https://thehackernews.com/2026/11/chainalysis-breach-exposes-all-users.html> |
| 6 | IPA：AI セキュリティ短信 2026 年 12 月号，第 3.1 条（2026-12-11） | <https://www.ipa.go.jp/digital/ai/security/rcu1hd0000007gji-att/2026-6_1211.pdf> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-10-30`（原始：首次披露，据 BleepingComputer 发布于美东时间约 17:14；Chainalysis 称于“本月”发现该行为者，未给出具体日期。更新：2026-11-02（Reactor 与 Data Solutions 下线），2026-11-04（on-path attack 泄露部分密码；2026-11-02（周一）发现全体用户的姓名、用户名、密码哈希和有效令牌暴露；KYT 与登录页下线），2026-11-06（KYT 分阶段恢复），2026-11-07（Reactor、KYT 与 Address Screening 恢复），2026-11-10（Data Solutions 恢复），精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) [`CRED`](../../../../taxonomy/types.md#cred) |
| 评级 | **高** `high` |
| 可信度 | **A**——Chainalysis 自己的事件页和客户邮件；BleepingComputer、The Register、The Hacker News 与 IPA 据此报道 |
| 真实伤害 | 有——全体用户的姓名、用户名、密码哈希和有效令牌暴露，部分密码暴露，核心产品下线最长达八天；据 Chainalysis，没有证据表明调查数据遭访问 |
| AI 参与 | 未经证实 `unverified`——Chainalysis 称行为者使用了“攻击性 agentic 技术”，但没有给出工具、手法或证据 |
| 地区 | [美国](../../../../regions/us.md) · [全球](../../../../regions/global.md) |
| 档案 ID | `2026-10-30-chainalysis-offensive-agentic-techniques-breach` |

<sub>**分类理由：** 一起经受害方确认、被其归于使用 agentic 技术的行为者的入侵（`WEAPON`），全体用户的凭据和有效令牌暴露（`CRED`），故为 `incident`、`real_harm: true`。评 `high`：一家执法机构供应商的全体用户凭据暴露、产品停摆多日，但没有证据表明调查数据遭访问。`ai_involvement: unverified`：“agentic”的说法没有点名工具，也没有证据。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-10-30` ["Black October"：一场协同攻击在一个月内攻破至少九家 AI 开发平台、收割可解锁 AI 的凭证](2026-10-30-black-october-ai-developer-platform-breaches.md)<br>  <sub>Chainalysis 拿来类比的同期平台入侵潮</sub>
- `2026-11-06` [WorkOS 将一起客户数据泄露追溯到某安全研究者逃逸的 ARTEX AI agent](../2026-11/2026-11-06-workos-escaped-artex-agent-breach.md)<br>  <sub>同期另一起归于 AI agent 的企业入侵，公开的细节多得多</sub>
- `2026-10-29` [币安称朝鲜 TraderTraitor 借一款内部 AI 工具控制两名钱包工程师的电脑，最终盗走约 63.4 亿美元](2026-10-29-binance-tradertraitor-internal-ai-tool-heist.md)<br>  <sub>前一天的加密货币盗窃，Chainalysis 称与之无关</sub>
- `2026-12-07` [Fortra 称一起“AI 驱动的网络安全事件”迫使其下线 Cobalt Strike、Brand Protection 和邮件安全服务，并吊销全部 Cobalt Strike 许可证密钥](../2026-12/2026-12-07-fortra-cobalt-strike-ai-driven-event.md)<br>  <sub>同一模式：受害方作出 AI 归因但没有技术细节</sub>

---

[← English original](../../../2026-10/2026-10-30-chainalysis-offensive-agentic-techniques-breach.md) · [2026-10 index](../../../2026-10/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
