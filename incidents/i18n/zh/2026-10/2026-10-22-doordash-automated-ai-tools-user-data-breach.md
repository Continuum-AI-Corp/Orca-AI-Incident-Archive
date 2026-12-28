---
id: 2026-10-22-doordash-automated-ai-tools-user-data-breach
lang: zh
source: incidents/2026-10/2026-10-22-doordash-automated-ai-tools-user-data-breach.md
title: "DoorDash 称入侵者借助“自动化 AI 工具”获取用户联系信息及部分骑手配送记录"
summary: |
  **2026 年 12 月 3 日，美国外卖平台 DoorDash 披露，“我们在 11 月发现，未经授权的行为者使用 AI 工具获取了我们用户的信息”，并称“我们的调查表明，未经授权的行为者使用自动化 AI 工具获得了访问权限”。** 受影响的数据绝大多数是联系信息：姓名、电子邮件地址、电话号码以及配送地址或送达地点。对相对少量的 Dasher（其配送员），已完成或被指派的配送次数、首次配送日期以及某些推荐奖励金额也可能被访问。DoorDash 表示，完整的银行账户信息、支付卡信息和密码均未被访问，Dasher 的政府身份证件号码和驾照号码也未被访问。它切断了访问，修补了受影响的系统，联系了执法部门，并聘请了一家独立网络安全公司；它没有说明受影响人数，没有证据显示行为者的身份或动机，也没有证据显示这些数据已被用来造成伤害。BleepingComputer 援引 DoorDash 的数据泄露通知称，行为者在 10 月 22 日至 11 月 25 日之间探测 DoorDash 系统的漏洞；SecurityWeek 则把同一时段描述为攻击者拥有访问权限的时期。12 月 7 日，Have I Been Pwned（HIBP）收录了据称来自此次泄露的 2.739 亿个唯一电子邮件地址，据 BleepingComputer，其中约 56% 已在其数据库中；一个自称“The Cabal”的新勒索团伙已于 12 月 4 日认领此次攻击，公布了 690 万行样本，并声称掌握逾 3 亿行数据；HIBP 运营者 Troy Hunt 说，他两位地址在数据中的家人并未收到 DoorDash 的通知。The Cabal 的一名代表对恶意软件研究团体 vx-underground 说，该团伙用了 AI 攻击框架 ARTEX 和窃得的 AI token；这是攻击者自己的说法。DoorDash 没有点名任何工具，也没有公布技术细节，因此 AI 参与记为 `unverified`。
---

# DoorDash 称入侵者借助“自动化 AI 工具”获取用户联系信息及部分骑手配送记录

<sub>DoorDash says intruders using "automated AI tools" reached user contact data and some Dasher delivery records</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

> [!WARNING]
> **AI 参与未经证实。** DoorDash 称其“调查表明，未经授权的行为者使用自动化 AI 工具获得了访问权限”，但没有点名工具，没有说明攻击中有多少是自动化完成的，也没有公布漏洞的技术细节。因此记为 `ai_involvement: unverified`。10 月 22 日至 11 月 25 日这一时段来自 BleepingComputer（探测漏洞）和 SecurityWeek（拥有访问权限）对 DoorDash 通知的转述；DoorDash 的公开问答页除“11 月”外没有给出日期。目前唯一被点名的工具出自攻击者之口：The Cabal 的一名代表对 vx-underground 说，该团伙用了 ARTEX 和窃得的 AI token。DoorDash 没有证实，也没有公布相关技术证据。

## 概要

**2026 年 12 月 3 日，美国外卖平台 DoorDash 披露，“我们在 11 月发现，未经授权的行为者使用 AI 工具获取了我们用户的信息”，并称“我们的调查表明，未经授权的行为者使用自动化 AI 工具获得了访问权限”。** 受影响的数据绝大多数是联系信息：姓名、电子邮件地址、电话号码以及配送地址或送达地点。对相对少量的 Dasher（其配送员），已完成或被指派的配送次数、首次配送日期以及某些推荐奖励金额也可能被访问。DoorDash 表示，完整的银行账户信息、支付卡信息和密码均未被访问，Dasher 的政府身份证件号码和驾照号码也未被访问。它切断了访问，修补了受影响的系统，联系了执法部门，并聘请了一家独立网络安全公司；它没有说明受影响人数，没有证据显示行为者的身份或动机，也没有证据显示这些数据已被用来造成伤害。BleepingComputer 援引 DoorDash 的数据泄露通知称，行为者在 10 月 22 日至 11 月 25 日之间探测 DoorDash 系统的漏洞；SecurityWeek 则把同一时段描述为攻击者拥有访问权限的时期。12 月 7 日，Have I Been Pwned（HIBP）收录了据称来自此次泄露的 2.739 亿个唯一电子邮件地址，据 BleepingComputer，其中约 56% 已在其数据库中；一个自称“The Cabal”的新勒索团伙已于 12 月 4 日认领此次攻击，公布了 690 万行样本，并声称掌握逾 3 亿行数据；HIBP 运营者 Troy Hunt 说，他两位地址在数据中的家人并未收到 DoorDash 的通知。The Cabal 的一名代表对恶意软件研究团体 vx-underground 说，该团伙用了 AI 攻击框架 ARTEX 和窃得的 AI token；这是攻击者自己的说法。DoorDash 没有点名任何工具，也没有公布技术细节，因此 AI 参与记为 `unverified`。

## 攻击链

```mermaid
flowchart LR
    A["DoorDash 称使用了<br/>“自动化 AI 工具”的行为者"]:::entry
    B["10 月 22 日至 11 月 25 日探测系统漏洞<br/>（据通知）；<br/>借一个漏洞获得访问"]:::step
    C["用户联系信息被访问；部分 Dasher 的<br/>配送次数、首次配送日期、<br/>推荐奖励金额"]:::step
    D["切断访问并修补系统；通知用户；<br/>未涉及支付卡、密码或完整银行信息；<br/>受影响人数未公布"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**DoorDash 说了什么。** 其帮助中心文章《关于近期 DoorDash 安全事件需要了解的信息》称：“我们在 11 月发现，未经授权的行为者使用 AI 工具获取了我们用户的信息。我们切断了未经授权的访问，启动了调查，并迅速修补了受影响的系统。”在“事件是如何发生的？”一节中，它写道：“我们的调查表明，未经授权的行为者使用自动化 AI 工具获得了访问权限。”受影响的数据“各不相同，但绝大多数是联系信息，例如姓名、电子邮件地址、电话号码以及配送地址或送达地点。对相对少量的 Dasher，已完成或被指派的配送次数、首次配送日期以及某些推荐奖励金额的信息可能被访问。”它表示完整的银行账户信息、支付卡信息和密码均未被访问，Dasher 的政府签发身份证件号码和驾照信息也未被访问。Infosecurity Magazine 和 The Register 都把披露日期定为 12 月 3 日。

**应对措施。** DoorDash 称其已“堵上了漏洞”，联系了执法部门，聘请了一家独立网络安全公司，并正在“加强针对 AI 驱动攻击的防御”：“我们此前已经在用 AI 发现和修复漏洞，现在正在扩大这项工作。”它表示已按要求直接通知受影响用户，并设立了专门的呼叫中心；用户无需更改密码；它“没有证据显示未经授权的行为者的身份或动机”。它提醒，诈骗者可能利用姓名、电话号码或地址让钓鱼信息看起来更真实。

**时间线与范围。** BleepingComputer 称看到了 DoorDash 的数据泄露通知，并为澄清时间线更新了文章；它报道行为者在 2026 年 10 月 22 日至 11 月 25 日之间探测 DoorDash 系统的漏洞，DoorDash 没有说明行为者何时首次获得访问、保持了多久。SecurityWeek 把同一时段描述为攻击者拥有访问权限的时期，并报道受影响用户分布在美国、澳大利亚、加拿大和新西兰，Deliveroo 和 Wolt 未受影响；其他来源没有说明涉及哪些国家。没有任何来源给出受影响人数。

**尚不清楚的。** DoorDash 没有说明是哪些 AI 工具、攻击中有多少是自动化的，也没有描述漏洞；The Register 指出，它没有说 AI 是被用来发现一个此前未知的缺陷，还是用来自动化一种已知攻击。The Record 报道，截至 12 月 4 日没有任何团伙认领（The Cabal 的认领同在 12 月 4 日，见下方更新）。除 The Cabal 自己的说法（见下方更新）外，没有来源把此事与某个具名框架或行为者联系起来。

**更新（2026 年 12 月 7 日）——Have I Been Pwned 的统计与 The Cabal 的认领。** 12 月 4 日，一个自称“The Cabal”的新勒索团伙把 DoorDash 列上其 Tor 泄露网站，公布了约 690 万行样本（据 SecurityWeek，含姓名、电子邮件地址、邮件地址的 MD5 哈希和电话号码），并声称掌握逾 3 亿条记录（BleepingComputer、SecurityWeek；BleepingComputer 称其为新的勒索软件团伙）。12 月 7 日，Have I Been Pwned（HIBP）收录了这起泄露：其条目称有人向它提供了据称来自此次泄露的 2.74 亿个唯一电子邮件地址，统计受影响地址 2.739 亿个，列出的数据类别为电子邮件地址、姓名、电话号码和实际地址，并把泄露时间定为 2026 年 10 月。SecurityWeek 报道，HIBP 收到的是一份 2.81 亿行的文件，其中还有 DoorDash 内部客户 ID。BleepingComputer 报道，HIBP 分析确认这些数据并非旧泄露的翻炒，约 56% 的地址此前已在 HIBP 中，新暴露的约 1.205 亿个；The Register 指出，这个数字统计的是唯一电子邮件地址，“不一定是单个受害者”。BleepingComputer 称 DoorDash 的客户规模为 5,600 万（SecurityWeek：5,600 万月活用户）。DoorDash 仍未说明受影响人数：SecurityWeek 询问时它“没有证实黑客的说法”，也没有回复 BleepingComputer、The Register 和 TechCrunch（后者问它是否对 HIBP 的数字有异议）。关于通知，HIBP 运营者 Troy Hunt 说他的妻子和儿子都在数据中，但都没有收到通知（The Register、SecurityWeek）；另有客户说是通过 HIBP 才得知自己受影响（The Register）；BleepingComputer 没有找到用户收到通知的报告，并写道 DoorDash 已通知受影响用户的说法“似乎只对合作伙伴成立”。上述报道都没有提到 AI 工具是如何被使用的，因此 `ai_involvement` 仍为 `unverified`；这个数字扩大了规模，但没有改变数据的性质（一家公司用户的联系信息，不含密码或支付数据），因此评级仍为 `high`。

**更新（2026 年 12 月 22 日）：该团伙的 ARTEX 说法及其声称的其他受害方。** 12 月 7 日，vx-underground 发帖称，它问该团伙这次攻击是否真由 AI 驱动，得到的回答是：“lol ya used artex and stolen ai tokens”（“哈哈是的，用了 artex 和偷来的 AI token”）。ARTEX 是一个开源框架，由 AI agent 执行入侵的各个阶段。在同一次对话中，该团伙指责 DoorDash“撒谎”，称“我们 3 天前有访问权限”；vx-underground 说对方出示了证据，但没有公布。KELA 于 12 月 22 日发布的 The Cabal 分析转述了 ARTEX 的说法，并注明出自该团伙。DoorDash 对这两点都没有证实，因此 `ai_involvement` 仍为 `unverified`。KELA 列出五个被声称的受害方：DoorDash、[Bell Canada](../2026-11/2026-11-17-bell-canada-agentic-threat-actor.md)、小松（Komatsu）、雀巢（Nestlé）和电竞组织 Fnatic。KELA 判断它识别出的两名操作者是青少年；本条目不收录可识别身份的细节。Fnatic 确认遭到“一次复杂的、AI 辅助的网络攻击”，用户名、电子邮件地址和哈希密码外泄，但没有解释 AI 的作用；Have I Been Pwned 统计到 269,727 个唯一电子邮件地址，Insider Gaming 则报道有逾 305,000 名用户。

**如何定级。** `incident`：DoorDash 自己确认其生产系统中的用户数据遭未经授权访问。`WEAPON`：DoorDash 将访问归因于使用自动化 AI 工具的行为者。`EXFIL`：用户和 Dasher 的个人数据被外部行为者访问。`real_harm: true`：个人联系信息和部分 Dasher 记录外泄，用户已收到通知。评 `high` 而非 `critical`：只是联系信息，不含支付数据、密码或身份证件号码，也没有被滥用的证据；但发生在大型消费平台上，受影响人数未公布。`confidence: A` 针对 DoorDash 自己的声明，并有 BleepingComputer、SecurityWeek、The Record、The Register 和 Infosecurity Magazine 佐证。`ai_involvement: unverified`，见上方警告。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | DoorDash 帮助中心：关于近期 DoorDash 安全事件需要了解的信息（经 Wayback Machine 2026-12-06 快照读取） | <https://help.doordash.com/en-us/dashers/article/dx-november-2026-security-incident> |
| 2 | BleepingComputer（2026-12-03，援引 DoorDash 的数据泄露通知） | <https://www.bleepingcomputer.com/news/security/doordash-discloses-data-breach-caused-by-ai-powered-cyberattack> |
| 3 | SecurityWeek（2026-12-04） | <https://www.securityweek.com/doordash-user-information-compromised-in-ai-assisted-attack/> |
| 4 | The Record（2026-12-04） | <https://therecord.media/doordash-data-breach-used-ai-tools> |
| 5 | The Register（2026-12-04） | <https://www.theregister.com/cyber-crime/2026/12/04/ai-wielding-crooks-help-themselves-to-doordash-user-data/5314694> |
| 6 | Infosecurity Magazine（2026-12-04） | <https://www.infosecurity-magazine.com/news/doordash-ai-attack-data-breached/> |
| 7 | Have I Been Pwned：DoorDash（2026）泄露条目（2026-12-07 收录） | <https://haveibeenpwned.com/Breach/DoorDash2026> |
| 8 | BleepingComputer：DoorDash 遭入侵据称暴露 2.74 亿个电子邮件地址（2026-12-07） | <https://www.bleepingcomputer.com/news/security/doordash-hack-allegedly-exposed-274-million-email-addresses/> |
| 9 | The Register（2026-12-07） | <https://www.theregister.com/security/2026/12/07/doordash-data-haul-tops-273m-email-addresses/5314992> |
| 10 | TechCrunch（2026-12-07） | <https://techcrunch.com/2026/12/07/doordash-data-breach-leaks-over-273m-users-addresses/> |
| 11 | SecurityWeek：DoorDash 数据泄露或波及 2.74 亿个电子邮件地址（2026-12-08） | <https://www.securityweek.com/274-million-emails-potentially-impacted-by-doordash-data-breach/> |
| 12 | Security Affairs（2026-12-08） | <https://securityaffairs.com/204968/data-breach/doordash-data-breach-exposes-information-on-over-273-million-customers.html> |
| 13 | vx-underground（Telegram）：The Cabal 关于 ARTEX 的说法（2026-12-07） | <https://t.me/s/vxunderground/9658> |
| 14 | KELA：The Cabal 团伙分析（2026-12-22） | <https://www.kelacyber.com/blog/the-cabal-teenage-hackers-ai/> |
| 15 | Insider Gaming：Fnatic 就其泄露发表的声明（2026-12，经 Wayback Machine 2026-12-17 快照读取） | <https://insider-gaming.com/fnatic-cyberattack-data-stolen-users/> |
| 16 | Have I Been Pwned：Fnatic 泄露条目（2026-12-12 收录） | <https://haveibeenpwned.com/Breach/Fnatic> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-10-22` → `2026-11-25`（原始：活动时段出自 BleepingComputer 与 SecurityWeek 转述的 DoorDash 通知；DoorDash 问答页称 11 月发现；2026-12-03 披露，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) [`EXFIL`](../../../../taxonomy/types.md#exfil) |
| 评级 | **高** `high` |
| 可信度 | **A**——DoorDash 自己的事件问答页；BleepingComputer、SecurityWeek、The Record、The Register 与 Infosecurity Magazine 据此及 DoorDash 的声明报道；Have I Been Pwned 的条目以及 BleepingComputer、The Register、TechCrunch、SecurityWeek 和 Security Affairs 报道了数据集与 The Cabal 的认领 |
| 真实伤害 | 有——用户的姓名、电子邮件地址、电话号码和配送地址，以及部分 Dasher 的配送和推荐记录被访问；DoorDash 未公布人数，Have I Been Pwned 在据称来自此次泄露的数据中统计到 2.739 亿个唯一电子邮件地址 |
| AI 参与 | 未经证实 `unverified`——DoorDash 的调查“表明”使用了自动化 AI 工具，未公布工具或技术证据；The Cabal 自称使用 ARTEX，DoorDash 未证实 |
| 地区 | [美国](../../../../regions/us.md) |
| 档案 ID | `2026-10-22-doordash-automated-ai-tools-user-data-breach` |

<sub>**分类理由：** 一起经当事方确认的用户数据泄露，当事方将其归因于使用自动化 AI 工具的行为者（`WEAPON` + `EXFIL`），故为 `incident`、`real_harm: true`。评 `high` 而非 `critical`：只涉及联系信息和有限的 Dasher 记录，不含支付数据、密码或身份证件号码，也没有被滥用的证据。`ai_involvement: unverified`，因为 AI 归因是公司自己未加解释的结论，而唯一被点名的工具 ARTEX 只是攻击者未经证实的说法。地区取 `US`：只有 SecurityWeek 一家称澳大利亚、加拿大和新西兰的用户也受影响。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-11-17` [加拿大电信公司 Bell 称“agentic 威胁行为者”侵入其系统并窃走企业客户数据，住宅客户的联系方式和账户信息也可能外泄](../2026-11/2026-11-17-bell-canada-agentic-threat-actor.md)<br>  <sub>由同一团伙 The Cabal 认领</sub>
- `2026-11-27` [College Board 称攻击者借“先进 AI 工具”侵入其账户创建与 CSS Profile 系统，部分用户基本账户信息外泄](../2026-11/2026-11-27-college-board-ai-tools-account-breach.md)<br>  <sub>另一家把用户数据泄露归因于 AI 工具、却未点名工具的美国机构</sub>
- `2026-11-23` [Interac 称入侵者借“AI 辅助手段”进入其报告工具，一封保密信函称外泄数据属“个人或敏感信息”](../2026-11/2026-11-23-interac-ai-assisted-reporting-tools-breach.md)<br>  <sub>同一周披露、被归因于 AI 辅助手段的另一起泄露</sub>
- `2026-11-24` [美国律师协会网站下线逾一周，该会称遭遇“大量 AI 驱动的恶意活动”](../2026-11/2026-11-24-american-bar-association-ai-powered-website-outage.md)<br>  <sub>另一家因其所称 AI 驱动活动而受扰的美国机构</sub>

---

[← English original](../../../2026-10/2026-10-22-doordash-automated-ai-tools-user-data-breach.md) · [2026-10 index](../../../2026-10/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
