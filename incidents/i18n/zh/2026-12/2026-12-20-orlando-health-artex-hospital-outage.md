---
id: 2026-12-20-orlando-health-artex-hospital-outage
lang: zh
source: incidents/2026-12/2026-12-20-orlando-health-artex-hospital-outage.md
title: "美国医院集团 Orlando Health 遭网络攻击后下线 IT 系统，并称攻击使用了 AI 黑客工具 ARTEX；员工改用纸质病历，部分手术延后，一周后 Epic 病历系统仍未恢复"
summary: |
  **2026 年 12 月 24 日，美国医院集团 Orlando Health 确认，持续多日的系统中断由网络攻击引起，并称正在“积极保护部分系统，抵御 Artex 这一 AI 黑客工具”。** 该集团称，它在 12 月 20 日晚主动下线了部分系统。集团在佛罗里达州、阿拉巴马州和波多黎各经营 28 家医院和 15 家独立急诊室，没有说明其中多少家受影响。电话线路、MyChart 患者门户和 Epic 病历系统的访问受到影响，员工改用纸质记录；当地媒体报道有手术延后，也有预约被推到 1 月。佛罗里达州的急诊室保持开放。12 月 26 日，集团称相信事件已得到控制；12 月 27 日，Epic 仍在恢复中。集团没有公布指向 ARTEX 的技术证据，也没有说明攻击者是谁、如何进入、数据是否被取走。两起诉讼援引了一个勒索团伙更早的窃取数据说法，Orlando Health 未予证实；The Next Web 没有找到把该说法与此次攻击联系起来的公开证据。
---

# 美国医院集团 Orlando Health 遭网络攻击后下线 IT 系统，并称攻击使用了 AI 黑客工具 ARTEX；员工改用纸质病历，部分手术延后，一周后 Epic 病历系统仍未恢复

<sub>Orlando Health takes IT systems offline after a cyberattack it attributes to the AI hacking tool ARTEX; staff return to paper charts, some surgeries are delayed and Epic health records are still down a week later</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square)

## 概要

**2026 年 12 月 24 日，美国医院集团 Orlando Health 确认，持续多日的系统中断由网络攻击引起，并称正在“积极保护部分系统，抵御 Artex 这一 AI 黑客工具”。** 该集团称，它在 12 月 20 日晚主动下线了部分系统。集团在佛罗里达州、阿拉巴马州和波多黎各经营 28 家医院和 15 家独立急诊室，没有说明其中多少家受影响。电话线路、MyChart 患者门户和 Epic 病历系统的访问受到影响，员工改用纸质记录；当地媒体报道有手术延后，也有预约被推到 1 月。佛罗里达州的急诊室保持开放。12 月 26 日，集团称相信事件已得到控制；12 月 27 日，Epic 仍在恢复中。集团没有公布指向 ARTEX 的技术证据，也没有说明攻击者是谁、如何进入、数据是否被取走。两起诉讼援引了一个勒索团伙更早的窃取数据说法，Orlando Health 未予证实；The Next Web 没有找到把该说法与此次攻击联系起来的公开证据。

## 攻击链

```mermaid
flowchart LR
    A["入口、攻击者和入侵开始时间<br/>均未披露"]:::entry
    B["Orlando Health 称遭到“Artex，<br/>一种 AI 黑客工具”攻击；<br/>未公布技术证据"]:::step
    C["12 月 20 日晚：主动下线部分系统；<br/>电话、MyChart 和 Epic 访问受影响"]:::step
    D["改用纸质病历，手术延后，预约改期；<br/>佛罗里达州急诊保持开放；<br/>12 月 27 日 Epic 仍在恢复"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**Orlando Health 对 ARTEX 的说法。** 集团起初只说是“网络事件”（cyber event）。12 月 24 日（周四），它在更新页面上告诉员工：“we are actively defending select systems against Artex, an AI-enabled hacking tool”（我们正在积极保护部分系统，抵御 Artex 这一 AI 黑客工具）。发言人向当地媒体给出了同样的措辞，并在其后提到 CNN、《纽约时报》和《华尔街日报》的报道（WKMG、FOX 35）。页面上的常见问题写道：“Orlando Health is actively defending against a cyberattack by Artex, an AI-enabled hacking tool affecting organizations worldwide. On the evening of Dec. 20, the organization purposefully took select technology systems offline to protect our patients, team members and the organization.”（Orlando Health 正在积极防御 Artex 发起的网络攻击，这是一种影响全球机构的 AI 黑客工具。12 月 20 日晚，本机构有意将部分技术系统下线，以保护患者、员工和机构。）ARTEX 是一个开源框架，由 AI agent 自动执行攻击的各个阶段。集团没有说明它如何识别出该工具，也没有公布任何指标或日志。The Next Web 指出缺少证据，并称未能独立核实其说法。

**对诊疗的影响。** 员工无法访问电子病历系统 Epic，改用纸笔记录（Spectrum News 13）。WKMG 报道手术延后，并采访了一位母亲，她五岁孩子的核磁共振检查被改到 1 月。FOX 35 报道，一名骨癌四期女患者的丈夫就止痛药请求等了四天才得到答复。影像检查患者被要求携带纸质检查单，政府部门批准使用带水印的纸质处方（BleepingComputer）。影响也波及阿拉巴马州：集团的通告涵盖其在当地的 Baptist Health 院区。Orlando Health 强调诊疗没有中断。它称佛罗里达州的急诊室均开放，12 月 27 日的更新还引述一位外科医生的话，称整周没有取消任何小儿神经外科门诊或复杂手术。本条所读来源均未报道有患者因此次中断而受伤或死亡。

**规模。** The Next Web 和 Chief Healthcare Executive 给出的数字是 28 家医院和 15 家独立急诊室；Cybersecurity Dive 写的是“二十多家医院”、15 家独立急诊室和 145 家门诊诊所。这些数字指整个集团。Cybersecurity Dive 指出，Orlando Health 没有说明是否所有院区都受影响。

**恢复。** 12 月 23 日，集团称威胁已“得到显著控制”，系统恢复可能需要“几天到几周”；12 月 25 日它仍说在“控制 Artex 威胁”方面取得进展。MyChart 于 12 月 24 日恢复，但只能查看部分健康信息，不能预约、付账单或续配处方。Epic 提供了 400 台 Chromebook，员工需要多次重置密码。12 月 26 日，集团写道：“Based on our investigation to date, we believe the incident is contained”（根据迄今的调查，我们相信事件已得到控制），并称顾问仍需出具系统“健康证明”。12 月 27 日，它计划当晚开始把住院患者名册重新载入 Epic，然后在一处院区测试系统。到 12 月 28 日，五家医院的名册核对已经完成。12 月 29 日，集团预计当天中午前全部完成，并称将从周四（12 月 31 日）上午开始让整个机构恢复使用 Epic，自称这是“an aggressive schedule”（一个很紧的时间表）；两次更新都没有提到数据是否被访问。

**诉讼与更早的勒索说法。** 12 月 23 日提起的两起拟议集体诉讼称，名为 Vortex 的勒索软件与数据勒索团伙于 11 月 19 日在其泄露网站上列出 Orlando Health，并声称掌握 10.91 GB、超过 21,000 个文件的数据（WKMG）。那是系统中断前一个月。Orlando Health 没有证实这一说法，发言人告诉 WKMG 无法就相关问题提供协助。The Next Web 没有找到把 Vortex 与 12 月攻击联系起来的公开证据。本条只把它记为指控，不作为分类依据。第三起诉讼由一名护士提起，她称理赔人员在系统中断期间联系不上医院，自己因此失去了伤残津贴（The Next Web 援引《奥兰多哨兵报》）。

**尚不清楚的事项。** 攻击者是谁、如何进入；入侵何时开始；ARTEX 做了什么，在系统下线前推进到哪一步；是否涉及勒索软件；患者或员工数据是否被访问。各来源的开始日期也不同：医院称在 12 月 20 日（周日）晚下线系统，Cybersecurity Dive 和 FOX 35 则把事件记为 12 月 21 日（周一）。

**如何分级。** `incident`：医院集团确认遭到网络攻击，并因此关闭了生产系统。`WEAPON`：它把攻击归因于一种由 AI agent 执行攻击的工具。不标 `EXFIL`：没有确认的数据失窃。`ai_involvement: confirmed`：受害方在自己的声明中点名了工具，与 Planet IC 条目的处理一致；证据缺失已在上文说明。评 `high` 而非 `critical`：医院属于关键基础设施，但受影响的是一个机构，系统由它自己关闭，佛罗里达州的急诊室保持开放，数据失窃和患者身体伤害都没有得到确认。单一运营方出现类似中断、且没有确认数据丢失的条目（Planet IC、CSG Forte、希腊政府系统）同样评为 `high`；与它最接近的 `critical` 条目（Ivanti ITSM 云、首尔警方案件）则涉及多个机构被确认攻陷。如果日后确认患者数据失窃、患者受到伤害或影响扩散到集团之外，就有理由上调评级。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | Orlando Health：网络事件更新与常见问题（2026-12-23 至 2026-12-29 的更新；通过 2026-12-28 和 2026-12-30 抓取的文本副本阅读） | <https://www.orlandohealth.com/updates> |
| 2 | BleepingComputer（2026-12-26） | <https://www.bleepingcomputer.com/news/security/orlando-health-confirms-ai-powered-artex-cyberattack/> |
| 3 | The Next Web（通过 Wayback Machine 2026-12-28 的存档阅读） | <https://thenextweb.com/news/orlando-health-cyberattack-artex-ai-hospitals> |
| 4 | WKMG News 6：两起涉及更早窃取数据说法的诉讼，以及 ARTEX 声明（2026-12-24） | <https://www.clickorlando.com/news/local/2026/12/24/before-orlando-health-cyber-event-extortion-group-executed-data-breach-lawsuit-says/> |
| 5 | WKMG News 6：手术延后、预约受影响（2026-12-21，后有更新） | <https://www.clickorlando.com/news/local/2026/12/21/cyber-event-at-orlando-health/> |
| 6 | FOX 35 Orlando：患者讲述与诉讼 | <https://www.fox35orlando.com/news/orlando-health-cyberattack-disrupts-care-patient-claims-lawsuits-allege-data-theft> |
| 7 | Spectrum News 13（2026-12-24） | <https://mynews13.com/fl/orlando/news/2026/12/25/orlando-health-confirms-it-defended-against-cyberattack> |
| 8 | Cybersecurity Dive（2026-12-23，早于点名 ARTEX） | <https://www.cybersecuritydive.com/news/orlando-health-cyber-disrupting-phones-it/886731/> |
| 9 | Chief Healthcare Executive（2026-12-24，后有更新） | <https://www.chiefhealthcareexecutive.com/view/orlando-health-wrestles-with-cyberattack> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-12-20`（原始：Orlando Health 于 2026-12-20 晚下线部分系统；部分媒体把中断记为 2026-12-21（周一）；2026-12-24 点名 ARTEX；2026-12-26 称“已得到控制”；2026-12-27 Epic 正在重新载入数据；入侵开始时间未披露，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) |
| 评级 | **高** `high` |
| 可信度 | **A**——Orlando Health 自己的更新页面和常见问题，BleepingComputer 予以引用；WKMG、FOX 35、Spectrum News 13 和 The Next Web 就影响和诉讼作了各自的报道 |
| 真实伤害 | 有——一个医院集团的电话、患者门户和病历系统受影响约一周，改用纸质病历，手术延后，预约改期；没有确认的数据失窃 |
| AI 参与 | 已确认 `confirmed`——Orlando Health 在自己的声明中点名 ARTEX，即一个由 AI agent 执行攻击的框架；没有公布技术证据 |
| 地区 | [美国](../../../../regions/us.md) |
| 档案 ID | `2026-12-20-orlando-health-artex-hospital-outage` |

<sub>**分类理由：** 受害方确认遭到网络攻击，并将其归因于 ARTEX AI 框架（`WEAPON`），患者诊疗受影响多日，故为 `incident` 且 `real_harm: true`。评 `high`：涉及一个医院集团，系统由其自行关闭，佛罗里达州急诊室开放，没有确认的数据失窃或患者受伤。`confidence: A` 依据集团自己的通告。ARTEX 归因出自集团本身，本条照此记录；Vortex 的说法来自诉讼和泄露网站的列名，不影响分类。分级标准见 [severity.md](../../../../taxonomy/severity.md) 和 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-11-21` [德国 IT 服务商 Planet IC 称攻击者在 11 月入侵其什未林数据中心时使用了 ARTEX AI 框架，梅克伦堡-前波美拉尼亚州多个市镇网站因此停摆数周](../2026-11/2026-11-21-planet-ic-artex-data-center-breach.md)<br>  <sub>另一家自行点名 ARTEX 的受害方，服务中断数周，没有确认的数据失窃</sub>
- `2026-12-17` [Ivanti 将整个 ITSM 云下线，称遭到源自 AI 工具（至少包括 ARTEX）的自动化攻击；Storm-3429 用其中存放的客户凭据进入 Microsoft Entra 租户并读取邮箱](2026-12-17-ivanti-itsm-storm-3429-artex-entra-credentials.md)<br>  <sub>同一周点名 ARTEX 的软件厂商，其客户租户也遭进入</sub>
- `2026-11-30` [CISA 称已应对多起攻击者使用 agentic 攻击框架针对美国联邦机构、州与地方政府及关键基础设施的事件](../2026-11/2026-11-30-cisa-agentic-offensive-frameworks-us-incidents.md)<br>  <sub>美国政府关于 ARTEX 的警告，其中 FBI 通告把医疗列为受攻击行业之一</sub>

---

[← English original](../../../2026-12/2026-12-20-orlando-health-artex-hospital-outage.md) · [2026-12 index](../../../2026-12/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
