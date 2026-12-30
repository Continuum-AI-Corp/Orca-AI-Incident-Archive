---
id: 2026-12-16-taiwan-mydata-household-data-ai-tools
lang: zh
source: incidents/2026-12/2026-12-16-taiwan-mydata-household-data-ai-tools.md
title: "台湾数发部称黑客利用 AI 工具绕过 MyData 平台的身份验证，458,986 户的户籍资料可能遭不当下载或读取；AI 说法未附证据"
summary: |
  **2026 年 12 月 29 日，台湾数位发展部（数发部）称，黑客绕过其 MyData 平台的一个身份验证程序，458,986 户的户籍资料可能遭到不当下载或读取，约占全台户数的 4.6%。** 数发部调查后研判，攻击者使用了“AI工具”，并以位于美国加州圣何塞（San Jose）的 IP 作为跳板，随后通过内政部户籍资料库与 MyData 之间的程序接口（API）取得户籍和身份证资料；数发部称这两个系统本身都没有被直接侵入。读取疑似自 11 月初开始，每天多次、每次少量，12 月 16 日才被发现。资料不含手机号码、电子邮箱和金融信息。上线前的源码检测、9 月的安全检测、11 月的渗透测试，以及一次 AI 源码扫描都没有明确识别出这个弱点，事后换用另一款 AI 工具才找到。从发现到公开相隔 13 天。数发部没有公布所用 AI 工具、攻击者身份或证据，因此 AI 参与记为 `unverified`。
---

# 台湾数发部称黑客利用 AI 工具绕过 MyData 平台的身份验证，458,986 户的户籍资料可能遭不当下载或读取；AI 说法未附证据

<sub>Taiwan's digital ministry says hackers used AI tools to bypass identity checks on its MyData platform and may have taken household registration data of 458,986 households; it has published no evidence for the AI claim</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-8F6A3C?style=flat-square)

> [!WARNING]
> **外泄事件有官方确认；使用 AI 只有说法，没有证据。** 数发部新闻稿写道“駭客是透過AI工具……繞過MyData的身分驗證程式”，但没有点名工具，也没有公布得出这一判断的日志或技术依据。本条读到的媒体报道在这一点上都是转述数发部。原文说的是“AI工具”，不是自主 agent。因此记为 `ai_involvement: unverified`。

## 概要

**2026 年 12 月 29 日，台湾数位发展部（数发部）称，黑客绕过其 MyData 平台的一个身份验证程序，458,986 户的户籍资料可能遭到不当下载或读取，约占全台户数的 4.6%。** 数发部调查后研判，攻击者使用了“AI工具”，并以位于美国加州圣何塞（San Jose）的 IP 作为跳板，随后通过内政部户籍资料库与 MyData 之间的程序接口（API）取得户籍和身份证资料；数发部称这两个系统本身都没有被直接侵入。读取疑似自 11 月初开始，每天多次、每次少量，12 月 16 日才被发现。资料不含手机号码、电子邮箱和金融信息。上线前的源码检测、9 月的安全检测、11 月的渗透测试，以及一次 AI 源码扫描都没有明确识别出这个弱点，事后换用另一款 AI 工具才找到。从发现到公开相隔 13 天。数发部没有公布所用 AI 工具、攻击者身份或证据，因此 AI 参与记为 `unverified`。

## 攻击链

```mermaid
flowchart LR
    A["攻击者绕过 MyData 的<br/>一个身份验证程序；<br/>数发部称用了 AI 工具，未附证据"]:::entry
    B["借既有 API 向内政部<br/>户籍资料库发出请求"]:::step
    C["11 月初起每天多次、<br/>少量读取，疑为躲避侦测"]:::step
    D["458,986 户资料可能外流；<br/>12 月 16 日发现"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**被取走的资料。** MyData 是一个政府网站，民众可在上面下载自己的官方资料或授权他人使用。据数发部，疑似外流的是“戶籍謄本所包含的欄位資料”，攻击者取得的是户籍与身份证资料；不含信用卡、银行账户、手机号码、电子邮箱、社交媒体或通讯软件账号。458,986 户约占全台 994 万多户的 4.6%。数发部的措辞前后不一：一处说资料“可能遭到不當下載或讀取”，另一处说发现时“駭客疑似已經下載了超過4.6%的資料”。本条读到的来源都没有提到资料被滥用。

**入侵方式。** 弱点在一个身份验证程序里。该程序由一家厂商开发、另一家厂商运营，今年 7 月启用。绕过它之后，攻击者利用 MyData 与内政部户籍资料库之间的 API 取得资料。数发部称“駭客並未直接駭入MyData系統或是內政部戶政資料系統”；内政部也对中央社表示，其户役政系统“並無被駭”。数发部认为，攻击者自 11 月初开始每天多次、少量读取，疑似为了避免被发现。

**归于 AI 的部分。** 新闻稿写道：“駭客是透過AI工具，以位在美國San Jose的IP作為跳板，繞過MyData的身分驗證程式”。稿中还说，近期国内外资安事件的手法“與 AI 自動化攻擊及應用程式介面(API)遭濫用等情形密切相關”。它没有说明 AI 完成了哪一步，也没有说明这一判断从何而来。

**没查出弱点的几次检测。** 运营厂商在上线前做过源码检测。数发部 9 月委托了安全检测，11 月又请另一家公司做渗透测试，还用一款 AI 工具扫描过源码，都没有明确识别出这个弱点。事发后换用另一款 AI 工具才发现，并标为高风险。

**应对。** 12 月 16 日 16:20，工作人员发现服务量异常。数发部称在一小时内通报为第 3 级事件（NTD 指出共分四级），封锁境外 IP，并停用该程序；已报请调查局立案调查（iThome）。数发部致歉，并于 12 月 30 日开放查询网站。内政部表示，受影响的民众可申请变更身份证号，免收规费。朝野立委都批评处理方式，包括从发现到公开相隔 13 天。攻击者身份没有公布；NTD 报道称，官员没有把此事与中国大陆联系起来。

**如何分级。** `incident`：外泄已获确认。`WEAPON` 依据数发部关于 AI 工具的说法，未经证实。`EXFIL`：户籍资料经接口流出，不过数发部对范围的措辞是“可能”。`real_harm: true`：民众的身份资料已经暴露。评 `high` 而非 `critical`：只涉及一个平台，也没有已知的滥用。`date` 取发现当天，因为起始时间只知道是“11月初”；本档案对韩国关税厅事件也是这样处理的。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | 数发部：因應AI新型態資安風險　數發部籲強化API驗證及系統安全管理（2026-12-29） | <https://moda.gov.tw/press/press-releases/21940> |
| 2 | Focus Taiwan（中央社英文）：查询服务上线与各党团反应（2026-12-30，英文） | <https://focustaiwan.tw/society/202612300015> |
| 3 | 中央社：MyData資安事件　內政部：個資外洩民眾可變更身分證字號（2026-12-30） | <https://www.cna.com.tw/news/aipl/202612300198.aspx> |
| 4 | iThome：MyData近46萬戶戶籍資料疑外洩，多次資安檢測未能發現弱點，數發部將強化API安全（2026-12-29） | <https://www.ithome.com.tw/news/181788> |
| 5 | 台北时报：数发部在 MyData 外泄后推出查询工具（2026-12-30，英文） | <https://www.taipeitimes.com/News/front/archives/2026/12/30/2003870348> |
| 6 | NTD：影响范围、事件等级与 13 天的公开间隔（2026-12-29，英文） | <https://www.ntd.com/ai-assisted-cyberattack-may-have-exposed-records-of-459000-taiwanese-households_1193875.html> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-12-16`（原始：2026-12-16 16:20（台湾时间，数发部人员发现异常），因为这是唯一有确切日期的节点；资料读取据称自 2026 年 11 月初开始，未给出具体日期；2026-12-29 公开；查询服务自 2026-12-30 10:00 开放，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) · [`EXFIL`](../../../../taxonomy/types.md#exfil) |
| 评级 | **高** `high` |
| 可信度 | **A**——数发部自己的新闻稿，内政部另有说明，中央社、iThome 等有报道；这一评级针对外泄事件，不针对 AI 说法 |
| 真实伤害 | 有——458,986 户的户籍与身份证资料可能外流；没有已知的滥用 |
| AI 参与 | 未经证实 `unverified`——数发部自己的研判，没有公布工具、攻击者或证据 |
| 地区 | [台湾](../../../../regions/tw.md) |
| 档案 ID | `2026-12-16-taiwan-mydata-household-data-ai-tools` |

<sub>**分类理由：** 一个政府平台的户籍资料外流（`EXFIL`）已获确认，主管部门将其归于使用 AI 工具的黑客（`WEAPON`），故为 `incident`，`real_harm: true`。评 `high`：涉及约 4.6% 住户的身份资料，但只有一个平台，也没有已知的滥用。`ai_involvement: unverified`，因为数发部的说法没有附上外界可以核对的内容。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-12-22` [韩国关税厅称旅客海关申报网站遭其判断为利用 AI 的黑客攻击，约 86 万人信息外泄，但未公布作出 AI 判断的依据](2026-12-22-korea-customs-declaration-site-ai-hack.md)<br>  <sub>同月另一个遭入侵的政府网站，同样是官方称用了 AI 而未公布依据</sub>
- `2026-11-30` [中华电信称外部黑客利用 AI 自动化工具攻击其非关键基础设施系统，约 4.6 万笔往年抽奖与赠奖资料（含姓名、身份证号、电话）疑遭未授权存取](../2026-11/2026-11-30-chunghwa-telecom-ai-automated-tools-attack.md)<br>  <sub>两周前台湾一家公司把个人资料事件归于 AI 工具</sub>
- `2026-07-01` [台湾核安会等政府机构被 agent 蜂群攻破](../2026-07/2026-07-01-taiwan-government-agent-swarm.md)<br>  <sub>更早一次针对台湾政府机构的 agent 攻击；没有来源把两者联系起来</sub>

---

[← English original](../../../2026-12/2026-12-16-taiwan-mydata-household-data-ai-tools.md) · [2026-12 index](../../../2026-12/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
