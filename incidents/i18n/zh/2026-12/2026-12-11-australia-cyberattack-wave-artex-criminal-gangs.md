---
id: 2026-12-11-australia-cyberattack-wave-artex-criminal-gangs
lang: zh
source: incidents/2026-12/2026-12-11-australia-cyberattack-wave-artex-criminal-gangs.md
title: "澳大利亚多家机构遭遇一波网络攻击，Woolworths 和 Australia Post 在列；部长称犯罪团伙在使用 ARTEX，但尚无受害方被公开证实与之有关"
summary: |
  **2026 年 12 月 11 日，澳大利亚机构正遭遇一波攻击之际，负责网络安全的部长 Tony Burke 表示，犯罪团伙已获得新的 AI 能力，“这些工具中最值得注意的是 ARTEX”。** ABC News 后来援引他的话，称 ARTEX 是“我们正在应对的主要攻击途径”。ABC 于 12 月 23 日报道，近几周至少有 60 家澳大利亚机构成为目标，其中包括联邦和州政府机构；报道没有说这些攻击全都涉及 ARTEX。连锁超市 Woolworths 通报了两次攻击，其中一次触及存有约 1,400 万人记录的数据库，公司将在线购物关闭至新年之后。Australia Post 称，500 万名客户以及 30 多万名现任和前任员工的数据遭泄露。澳大利亚信号局（ASD）的说法比部长谨慎：部分事件由 AI 工具“促成或加速”，另一些使用的是早已为人所知的手法，而几乎所有公开的事件都出自境外犯罪分子之手。没有官方来源说明哪些受害方遭到了 ARTEX 攻击，也没有公布证据，因此 AI 参与记为 `unverified`。
---

# 澳大利亚多家机构遭遇一波网络攻击，Woolworths 和 Australia Post 在列；部长称犯罪团伙在使用 ARTEX，但尚无受害方被公开证实与之有关

<sub>A wave of cyberattacks hits Australian organisations, Woolworths and Australia Post among them; the minister says criminal gangs are using ARTEX, but no victim has been publicly tied to it</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square)

> [!WARNING]
> **没有任何具名受害方的案例确认有 AI 参与。** 依据只是关于整波攻击的笼统说法：部长点名 ARTEX，以及 ASD 所说的“其中一些事件由人工智能工具和能力促成或加速”。两者都没有说明是哪些事件，也没有找到日志、指标或其他证据。本条写到 Woolworths 和 Australia Post，是因为它们是这波攻击中规模最大的公开案例，而不是因为已证实它们遭到了 AI 攻击。因此记为 `ai_involvement: unverified`。本条记录的 `real_harm` 指数据泄露和服务中断，这些由受影响机构自己确认。

## 概要

**2026 年 12 月 11 日，澳大利亚机构正遭遇一波攻击之际，负责网络安全的部长 Tony Burke 表示，犯罪团伙已获得新的 AI 能力，“这些工具中最值得注意的是 ARTEX”。** ABC News 后来援引他的话，称 ARTEX 是“我们正在应对的主要攻击途径”。ABC 于 12 月 23 日报道，近几周至少有 60 家澳大利亚机构成为目标，其中包括联邦和州政府机构；报道没有说这些攻击全都涉及 ARTEX。连锁超市 Woolworths 通报了两次攻击，其中一次触及存有约 1,400 万人记录的数据库，公司将在线购物关闭至新年之后。Australia Post 称，500 万名客户以及 30 多万名现任和前任员工的数据遭泄露。澳大利亚信号局（ASD）的说法比部长谨慎：部分事件由 AI 工具“促成或加速”，另一些使用的是早已为人所知的手法，而几乎所有公开的事件都出自境外犯罪分子之手。没有官方来源说明哪些受害方遭到了 ARTEX 攻击，也没有公布证据，因此 AI 参与记为 `unverified`。

## 攻击链

```mermaid
flowchart LR
    A["多在境外的犯罪团伙<br/>获得 AI 攻击工具；部长点名<br/>ARTEX（未落实到具体受害方）"]:::entry
    B["漏洞被更快发现和利用；<br/>另一些事件使用<br/>早已为人所知的手法（ASD）"]:::step
    C["近几周至少 60 家<br/>澳大利亚机构成为目标，<br/>包括政府机构（ABC）"]:::step
    D["Woolworths 和 Australia Post<br/>数据泄露；Woolworths 在线购物<br/>关闭至新年之后"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**政府怎么说。** 12 月 11 日，内政部长 Tony Burke 在悉尼与总理、零售商和 ASD 一同出席新闻发布会，这样解释攻击增多的原因：“犯罪团伙现在能够使用以前没有的新能力。这种能力不是 AI 自行其是，而是掌握在这些犯罪团伙手中的 AI。这些工具中最值得注意的是 ARTEX。但它并不是犯罪团伙现在拥有的唯一一种此类工具。” ABC News 援引他的话，称 ARTEX 是“我们正在应对的主要攻击途径”，并说攻击已被“大幅增强”（supercharged）。

**ASD 怎么说。** 12 月 22 日国家内阁会议之后，ASD 局长 Abigail Bradshaw 区分了两类情况：“其中一些事件由人工智能工具和能力促成或加速。其中一些事件则由我们早已见过的漏洞和手法造成。”她评估认为，几乎所有公开的事件都由“资源充足、能力较强、位于境外多个地点的网络犯罪分子”造成，其中大多数以敏感信息为目标，而攻击增多并不是“针对澳大利亚的蓄意战略的一部分”。她在 12 月 11 日曾表示，归因需要时间，涉及“数以百计的网络犯罪行为者”。

**有多少机构。** 各个数字衡量的内容不同。ABC 写道，至少 60 家澳大利亚机构“近几周成为目标”，其中包括总检察长部以及新南威尔士州和昆士兰州的机构。Le Temps 与 AFP 的报道援引安全公司 IronSights 的清单，称 12 月有 90 多家机构遭遇网络事件。两者都没有把每个案例与 ARTEX 联系起来，而成为目标也不等于被攻破。

**已知规模最大的案例。** *Woolworths* 是澳大利亚最大的食品零售商，12 月 8 日称在不到一周内遭到两次攻击。Al Jazeera 报道，第一次攻击侵入了存有约 1,400 万人记录的客户数据库。公司关闭了网站和应用，配送受到干扰，澳大利亚和新西兰的货架出现缺货。公司在 12 月 16 日的更新中称之为“一次犯罪性网络攻击”，表示信用卡信息未被访问，在线服务要到新年才会恢复；其中没有提到 AI。*Australia Post* 于 12 月 4 日发现未授权访问，称 500 万名客户以及 30 多万名现任和前任员工的数据受到影响。National Australia Bank 的中断是一次拒绝服务攻击；Bradshaw 说：“银行没有被黑。”

**ARTEX 与具体受害方。** Adelaide University 的网络安全学者 Jill Slay 对 AAP 通讯社表示，据她了解，ARTEX 被用于攻击 Woolworths。她没有说明消息来源；在本条读到的材料中，公司和政府都没有证实这一点。

**尚不清楚的。** 哪些事件涉及 ARTEX 或其他 AI 工具，又是如何认定的；这些工具的自主程度如何；攻击者是谁；成为目标的机构中有多少真正被攻破。ASD 还发布过一份关于 AI 赋能攻击性安全工具的通报；撰写本条时无法打开其网站，因此没有采用该通报。

**如何定级。** `incident`：政府和企业确认发生了真实攻击。`WEAPON`：部长把这波攻击归因于使用 AI 攻击工具的犯罪分子；这一标签与该说法同样不确定。`real_harm: true` 针对个人数据泄露，以及一家全国性食品零售商持续数周的业务中断。评 `high` 而非 `critical`：损害很大，但没有证据显示规模最大的几起泄露由 AI 促成。可信度 `A` 针对的是攻击本身和官员的说法，依据是官方文字记录和企业自己的声明。本条以一条记录涵盖这波攻击，日期取部长点名 ARTEX 的新闻发布会。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | 澳大利亚总理网站：悉尼新闻发布会文字记录（2026-12-11；Burke 谈 ARTEX） | <https://www.pm.gov.au/media/press-conference-sydney-41> |
| 2 | 澳大利亚总理网站：悉尼新闻发布会文字记录（2026-12-22；ASD 局长 Bradshaw） | <https://www.pm.gov.au/media/press-conference-sydney-42> |
| 3 | ABC News：How Chinese-developed online platform ARTEX became a hacking tool for criminal gangs（2026-12-23） | <https://www.abc.net.au/news/2026-12-23/cyber-attacks-chinese-developed-online-tool-artex/107528438> |
| 4 | Woolworths Group：关于犯罪性网络事件的进一步更新（2026-12-16） | <https://woolworthsgroup.com.au/au/en/our-newsroom/media-releases/latest-news/2026/ASX-annoucement-Woolworths-Group-provides-further-update-on-criminal-cyber-incidents.html> |
| 5 | Al Jazeera：Cyberattacks hit Australia's top grocer as AI-enabled hacks mount（2026-12-09） | <https://www.aljazeera.com/news/2026/12/9/cyberattacks-hit-australias-top-grocer-as-ai-enabled-hacks-mount> |
| 6 | SBS News：Australia Post 数据泄露（2026-12-09） | <https://www.sbs.com.au/news/article/australia-post-cyber-attack-data-breach-what-to-know/z1y3j1qj8> |
| 7 | Le Temps / AFP：Australia fears a second wave of cyberattacks（2026-12-22） | <https://www.letemps.ch/en/cyber/australia-fears-a-second-wave-of-cyberattacks-by-opportunistic-criminals> |
| 8 | 1News / AAP：一名学者关于 ARTEX 被用于 Woolworths 的未经证实的说法（2026-12-17） | <https://www.1news.co.nz/2026/12/17/how-self-help-tool-was-weaponised-in-woolworths-hack/> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-12-11`（原始：2026-12-11（部长点名 ARTEX 的新闻发布会）；攻击在此之前已发生并持续：Australia Post 于 2026-12-04 发现数据泄露，Woolworths 于 2026-12-08 公布两次攻击；ASD 的评估发表于 2026-12-22；“至少 60 家机构”的数字见于 2026-12-23，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) |
| 评级 | **高** `high` |
| 可信度 | **A**——官方文字记录、Woolworths 自己的声明，以及 ABC、Al Jazeera、SBS 和 Le Temps 的报道；AI 归因没有逐案记录 |
| 真实伤害 | 有——Woolworths 和 Australia Post 的客户与员工数据泄露；Woolworths 的在线购物和供货中断数周 |
| AI 参与 | 未经证实 `unverified`——部长点名 ARTEX 为这波攻击的主要工具，ASD 称 AI 促成或加速了部分事件；没有指明受害方，也没有公布证据 |
| 地区 | [澳大利亚](../../../../regions/au.md) |
| 档案 ID | `2026-12-11-australia-cyberattack-wave-artex-criminal-gangs` |

<sub>**分类理由：** 官方确认的攻击，主管部长将其归因于使用 AI 工具（首先是 ARTEX）的犯罪分子（`WEAPON`）。`real_harm: true` 针对数据泄露和服务中断。评 `high` 而非 `critical`，因为没有证据显示规模最大的泄露由 AI 促成。`ai_involvement: unverified`，因为没有具体事件被公开证实与某个 AI 工具有关。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-12-02` [美国至少 17 个州的失业保险系统遭攻击、门户下线；马里兰州就其所称的 AI 驱动网络安全事件宣布进入紧急状态](2026-12-02-us-state-unemployment-systems-ai-driven-attacks.md)<br>  <sub>同月美国的一波攻击，其中一个州后来确认自己的系统中有 AI agent 活动</sub>
- `2026-11-26` [英国就业与养老金部遭网络攻击后下线服务，首相称攻击由 AI 工具促成](../2026-11/2026-11-26-uk-dwp-cyberattack-ai-enabled.md)<br>  <sub>另一起由政府领导人归因于 AI 工具、但未公布证据的攻击</sub>
- `2026-11-30` [CISA 称已应对多起攻击者使用 agentic 攻击框架针对美国联邦机构、州与地方政府及关键基础设施的事件](../2026-11/2026-11-30-cisa-agentic-offensive-frameworks-us-incidents.md)<br>  <sub>美国机构关于涉及 agentic 攻击框架事件的说明</sub>
- `2026-10-06` [一款开源 agentic 渗透测试工具（ARTEX）被关联到韩国七家银行的入侵](../2026-10/2026-10-06-artex-ai-south-korea-banks.md)<br>  <sub>ARTEX 被关联到具体受害方的入侵</sub>

---

[← English original](../../../2026-12/2026-12-11-australia-cyberattack-wave-artex-criminal-gangs.md) · [2026-12 index](../../../2026-12/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
