---
id: 2026-11-27-college-board-ai-tools-account-breach
lang: zh
source: incidents/2026-11/2026-11-27-college-board-ai-tools-account-breach.md
title: "College Board 称攻击者借“先进 AI 工具”侵入其账户创建与 CSS Profile 系统，部分用户基本账户信息外泄"
summary: |
  **2026 年 11 月 27 日，主办 SAT 和 AP 考试的美国非营利机构 College Board 披露，部分用户账户和产品受到未经授权活动的影响，并称其“初步评估认为，此次活动涉及近期已被用于入侵全球其他大型机构系统的先进 AI 工具”。** 这些活动涉及学生和专业人士用来创建 College Board 新账户、提交 CSS Profile 助学金申请的系统；攻击者因此能看到部分用户的基本账户信息，并在某些情况下发起密码重置。College Board 停用了受影响的账户，通报了联邦执法部门，暂停新建账户，临时下线 CSS Profile，登出所有活跃会话，强制重置密码，并在每次登录时增加一次性验证码。它表示没有证据显示其考试成绩和试题库遭到不当访问。The Record 报道，一名发言人对 NPR 表示此事“带有由 ARTEX 促成的特征”；CyberScoop 报道，一名发言人对 ABC News 表示可能涉及 ARTEX 或其他 AI 工具。College Board 自己的页面没有点名任何工具，CyberScoop 也指出 FBI 没有公开确认二者有关。由于 AI 归因只是初步评估，没有公布证据，AI 参与记为 `unverified`。
---

# College Board 称攻击者借“先进 AI 工具”侵入其账户创建与 CSS Profile 系统，部分用户基本账户信息外泄

<sub>College Board says attackers using "sophisticated AI tools" reached its account-creation and CSS Profile systems, exposing basic account data</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square)

> [!WARNING]
> **AI 参与未经证实。** College Board 自己的说法只是“初步评估”认为活动“涉及先进 AI 工具”，没有点名工具，也没有公布证据。与 ARTEX 的关联只出现在经媒体转述的发言人讲话里（据 The Record 是对 NPR 说的，据 CyberScoop 是对 ABC News 说的），CyberScoop 还指出 FBI 没有公开确认这一关联。因此记为 `ai_involvement: unverified`。

## 概要

**2026 年 11 月 27 日，主办 SAT 和 AP 考试的美国非营利机构 College Board 披露，部分用户账户和产品受到未经授权活动的影响，并称其“初步评估认为，此次活动涉及近期已被用于入侵全球其他大型机构系统的先进 AI 工具”。** 这些活动涉及学生和专业人士用来创建 College Board 新账户、提交 CSS Profile 助学金申请的系统；攻击者因此能看到部分用户的基本账户信息，并在某些情况下发起密码重置。College Board 停用了受影响的账户，通报了联邦执法部门，暂停新建账户，临时下线 CSS Profile，登出所有活跃会话，强制重置密码，并在每次登录时增加一次性验证码。它表示没有证据显示其考试成绩和试题库遭到不当访问。The Record 报道，一名发言人对 NPR 表示此事“带有由 ARTEX 促成的特征”；CyberScoop 报道，一名发言人对 ABC News 表示可能涉及 ARTEX 或其他 AI 工具。College Board 自己的页面没有点名任何工具，CyberScoop 也指出 FBI 没有公开确认二者有关。由于 AI 归因只是初步评估，没有公布证据，AI 参与记为 `unverified`。

## 攻击链

```mermaid
flowchart LR
    A["College Board 称使用了<br/>“先进 AI 工具”的攻击者"]:::entry
    B["进入账户创建与<br/>CSS Profile 提交系统"]:::step
    C["部分用户的基本账户信息被看到；<br/>部分账户被发起密码重置"]:::step
    D["账户停用；暂停新建账户和 CSS Profile；<br/>强制重置密码并加一次性验证码；<br/>没有证据显示成绩或试题被访问"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**College Board 说了什么。** 其“安全事件：最新进展”页面落款 2026 年 11 月 27 日，最后更新于 12 月 2 日，称 College Board 发现了影响部分用户账户和产品的未经授权活动。“我们的初步评估认为，此次活动涉及近期已被用于入侵全球其他大型机构系统的先进 AI 工具。”这些活动涉及用于创建 College Board 新账户和提交 CSS Profile 助学金申请的系统。“这种访问使攻击者得以获取部分用户的基本账户信息，并在某些情况下发起密码重置。”College Board 已通报联邦执法部门，并表示：“迄今为止，我们没有证据显示考试成绩和试题库遭到不当访问。”

**应对措施。** College Board 停用了检测到未授权活动的账户，并通过电子邮件联系这些用户。目前无法创建新账户，CSS Profile 暂时不可用；现有用户可以登录，但功能受限。它登出了所有活跃会话，要求先重置密码才能登录，并要求每次登录时输入通过电子邮件或短信发送的一次性验证码。它正请求使用 CSS Profile 的院校在助学金截止日期上给申请人留出余地。页面称 12 月 5 日的 SAT 考试照常举行。

**关于 ARTEX 的说法。** The Record 称 College Board 没有回应其关于攻击性质的提问，一名发言人对 NPR 表示此事“带有由 ARTEX 促成的特征”。CyberScoop 称一名发言人对 ABC News 表示，事件可能涉及 ARTEX 或其他可自主执行任务的 AI 工具，并指出 FBI 没有公开确认该工具与此事有关。Infosecurity Magazine 指出，关于 AI 工具类型或威胁行为者没有给出更多细节。入侵时间线、入口和受影响用户数量都没有公布。

**如何定级。** `incident`：该机构自己确认其生产系统和用户账户遭未经授权访问。`WEAPON`：College Board 将这些活动归因于使用 AI 工具的攻击者。`CRED`：入侵触及账户系统，暴露了基本账户信息，并被用来触发密码重置，迫使全平台重置密码并新增登录验证。`real_harm: true`：基本账户信息外泄，账户创建和 CSS Profile 助学金服务在申请季被下线。评 `high` 而非 `critical`：只涉及一家机构，只是基本账户信息，没有证据显示成绩或试题被访问。`confidence: A` 针对 College Board 自己的声明，并有 The Record、CyberScoop、SecurityWeek 和 Infosecurity Magazine 佐证。`ai_involvement: unverified`，见上方警告。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | College Board：安全事件最新进展（2026-11-27，最后更新 2026-12-02） | <https://newsroom.collegeboard.org/securityupdate> |
| 2 | The Record（2026-11-30，发言人对 NPR 谈及 ARTEX） | <https://therecord.media/cyberattack-college-board-ai> |
| 3 | CyberScoop（2026-11-30） | <https://cyberscoop.com/college-board-data-breach-ai-tool-artex/> |
| 4 | SecurityWeek（2026-11-30） | <https://www.securityweek.com/sat-administrator-college-board-breached-in-ai-assisted-attack/> |
| 5 | Infosecurity Magazine（2026-11-30） | <https://www.infosecurity-magazine.com/news/ai-attack-college-board-financial/> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-11-27`（原始：安全通告页 2026-11-27 首次发布；未说明发现日期；最后更新 2026-12-02，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) [`CRED`](../../../../taxonomy/types.md#cred) |
| 评级 | **高** `high` |
| 可信度 | **A**——College Board 自己的事件页面；The Record、CyberScoop、SecurityWeek 与 Infosecurity Magazine 据此及发言人讲话报道 |
| 真实伤害 | 有——部分用户的基本账户信息外泄，部分账户被发起密码重置，账户创建和 CSS Profile 下线 |
| AI 参与 | 未经证实 `unverified`——College Board 的“初步评估”；与 ARTEX 的关联只出现在媒体转述的发言人讲话里 |
| 地区 | [美国](../../../../regions/us.md) |
| 档案 ID | `2026-11-27-college-board-ai-tools-account-breach` |

<sub>**分类理由：** 一起经当事方确认、针对账户和助学金系统的入侵，当事方将其归因于 AI 工具（`WEAPON` + `CRED`），故为 `incident`、`real_harm: true`。评 `high` 而非 `critical`：只涉及一家机构，只是基本账户信息，没有证据显示成绩或试题被访问。`ai_involvement: unverified`，因为 AI 归因只是初步判断，点名的工具只出现在二手转述的发言人讲话中。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-11-05` ["自动驾驶式黑客"：Check Point 从缴获的操作者控制台还原 ARTEX 网络犯罪战役](2026-11-05-artex-hacking-on-autopilot-cybercrime.md)<br>  <sub>关于 College Board 发言人所指框架的研究</sub>
- `2026-11-06` [WorkOS 将一起客户数据泄露追溯到某安全研究者逃逸的 ARTEX AI agent](2026-11-06-workos-escaped-artex-agent-breach.md)<br>  <sub>另一家美国机构与 ARTEX 相关的入侵，那一起有当事方证据</sub>
- `2026-11-26` [英国就业与养老金部遭网络攻击后下线服务，首相称攻击由 AI 工具促成](2026-11-26-uk-dwp-cyberattack-ai-enabled.md)<br>  <sub>同一周披露、被归因于 AI 工具的另一起攻击</sub>

---

[← English original](../../../2026-11/2026-11-27-college-board-ai-tools-account-breach.md) · [2026-11 index](../../../2026-11/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
