---
id: 2026-08-31-seoul-police-artex-90-organisations-extortion
lang: zh
source: incidents/2026-08/2026-08-31-seoul-police-artex-90-organisations-extortion.md
title: "首尔警方抓获七人，涉嫌入侵约 90 家韩国机构并勒索；主犯嫌疑人改用 ARTEX 和编程 agent 后，44 天内约 60 家被攻破"
summary: |
  **2026 年 10 月 26 日，首尔警察厅宣布抓获七人，指其在 2025 年 9 月至 2026 年 10 月间侵入至少 90 余家韩国机构，取走约 820 万条个人信息及内部资料，并以泄露相要挟索要钱财。** 警方称，32 岁的主犯嫌疑人起初手动操作自动化漏洞扫描工具，后来转用生成式 AI：其中约 60 家是在 2026 年 8 月 31 日至 10 月 13 日这 44 天内被攻破的，此前一年约为 30 家。警方新闻稿称作案使用了“AI 自主渗透测试系统”；媒体对发布会的报道点名该系统为 ARTEX，并称它与编程 agent 工具结合使用。受害方包括补习学院、医院、高尔夫球场、大学、殡葬服务公司和大企业关联公司。警方已查明 38 家机构遭到威胁，索要金额合计约 3.6 亿韩元；确认付款的有一家，金额为 30 万韩元。主犯嫌疑人已被羁押，并于 10 月 23 日因涉嫌窃取 15 家已报案机构的约 90 万条信息被移送检方；另外 75 家仍在侦查，六名涉案同伙未被羁押。警方称，这是韩国首次抓获滥用生成式 AI 实施大规模黑客攻击的嫌疑人。所查来源中未见起诉或判决的消息。
---

# 首尔警方抓获七人，涉嫌入侵约 90 家韩国机构并勒索；主犯嫌疑人改用 ARTEX 和编程 agent 后，44 天内约 60 家被攻破

<sub>Seoul police arrest seven over the hacking and extortion of about 90 South Korean organisations; some 60 were breached in 44 days after the alleged ringleader turned to ARTEX and a coding agent</sub>

![severity: critical](https://img.shields.io/badge/severity-critical-88091D?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

## 概要

**2026 年 10 月 26 日，首尔警察厅宣布抓获七人，指其在 2025 年 9 月至 2026 年 10 月间侵入至少 90 余家韩国机构，取走约 820 万条个人信息及内部资料，并以泄露相要挟索要钱财。** 警方称，32 岁的主犯嫌疑人起初手动操作自动化漏洞扫描工具，后来转用生成式 AI：其中约 60 家是在 2026 年 8 月 31 日至 10 月 13 日这 44 天内被攻破的，此前一年约为 30 家。警方新闻稿称作案使用了“AI 自主渗透测试系统”；媒体对发布会的报道点名该系统为 ARTEX，并称它与编程 agent 工具结合使用。受害方包括补习学院、医院、高尔夫球场、大学、殡葬服务公司和大企业关联公司。警方已查明 38 家机构遭到威胁，索要金额合计约 3.6 亿韩元；确认付款的有一家，金额为 30 万韩元。主犯嫌疑人已被羁押，并于 10 月 23 日因涉嫌窃取 15 家已报案机构的约 90 万条信息被移送检方；另外 75 家仍在侦查，六名涉案同伙未被羁押。警方称，这是韩国首次抓获滥用生成式 AI 实施大规模黑客攻击的嫌疑人。所查来源中未见起诉或判决的消息。

## 攻击链

```mermaid
flowchart LR
    A["2025 年 9 月至 2026 年 8 月：主犯嫌疑人<br/>手动操作自动化网站漏洞工具；<br/>约 30 家机构"]:::entry
    B["2026 年 8 月 31 日至 10 月 13 日：<br/>ARTEX 加编程 agent 工具；<br/>44 天内约 60 家机构"]:::step
    C["两个阶段合计取走约 820 万条<br/>个人信息和内部资料"]:::step
    D["以邮件、电话和短信威胁 38 家机构，<br/>索要约 3.6 亿韩元；<br/>确认付款一笔，30 万韩元"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**警方公布的内容。** 首尔警察厅 2026 年 10 月 26 日的新闻稿称，其网络侦查部门以涉嫌违反《信息通信网法》和敲诈勒索抓获七人，其中一人被羁押，六人未被羁押。新闻稿称，他们在 2025 年 9 月至 2026 年 10 月间“利用生成式人工智能（AI）等”（“생성형 인공지능(AI) 등을 이용하여”）侵入约 90 家韩国机构的系统，取走超过 820 万条个人信息和内部资料，并发送威胁邮件索要钱财。警方称，至少 90 余家机构、约 820 万条信息这两个数字，是综合数字取证和主犯嫌疑人供述得出的，被盗个人信息已经追回。新闻稿没有公布嫌疑人姓名，本条目也不点名。

**使用 AI 之前与之后。** 这是两个不同阶段，不应混为一谈：

| 阶段 | 警方和媒体所述手法 | 机构数 |
|---|---|---|
| 2025 年 9 月至 2026 年 8 月底 | 手动操作查找网站漏洞的自动化工具 | 约 30 家（本档案用“90 余家”减去 60 家得出；没有来源给出这一拆分） |
| 2026 年 8 月 31 日至 10 月 13 日，共 44 天 | 生成式 AI：ARTEX 和编程 agent 工具 | 约 60 家，按韩国经济新闻的算法平均每天超过 1.3 家 |

新闻稿描述了这一变化，但没有给出 60 家和 44 天这两个数字：嫌疑人“利用生成式 AI 开始对更大范围的企业进行无差别攻击”（“생성형 AI를 이용해서 더 넓은 범위의 업체를 무차별적으로 공격하기 시작함”）。这两个数字来自媒体对发布会的报道（韩国经济新闻和 DailySecu；Money Today 写的是“40 天出头”）。没有来源说明 820 万条中有多少属于使用 AI 的阶段。

**用的是什么 AI。** 新闻稿称，警方确认作案使用了“近期金融业个人信息泄露中用到的‘AI 自主渗透测试系统’”（“최근 금융권 대상 개인정보 유출에 사용된 ‘AI 자율 침투 테스트 시스템’”）等工具，但没有点名。韩国经济新闻、Financial News（Newsis）、DailySecu、Money Today 和新亚日报都指明它是 ARTEX。Money Today 称 ARTEX 与编程 agent 工具结合使用；新亚日报则提到同时使用了大语言模型。编程 agent 和模型的名称都没有公布。办案部门负责人对记者说，短时间内实施如此大规模的入侵，“仅凭 A 某的知识水平是不可能的”（“A씨 수준의 지식만으로 이 사건 정도의 대규모 해킹을 단시간 내로 수행하는 것은 불가능하다”），AI 的帮助“看来很大”（新亚日报）。

**受害方与数据。** 警方列出了补习学院、医院、高尔夫球场和大企业关联公司；媒体还提到大学、殡葬服务公司和第二金融圈机构。Money Today 给出了部分明细：三家保险销售公司（322 万条）、三家殡葬服务公司（143 万条）、21 家高尔夫球场（120 万条）和 12 家补习学院（99 万条）。韩国经济新闻称，数据包括居民登记号码、地址、电话号码、未成年人信息，以及部分医院的诊疗和咨询内容。DailySecu 提醒，820 万是否为去重后的实际人数尚未确认，受害机构名单也没有公布。

**勒索过程。** 受害方收到附有自家数据样本的邮件，邮件以形象受损、监管罚款和客户诉讼相威胁。如不回应，招募来的人员就给高管和员工打电话、发短信。韩国经济新闻称，一名 24 岁的同伙通过 Telegram 招募了五人，每通电话付 1 万至 3 万韩元，并要求以泰达币付款。警方目前查明 38 家机构遭到威胁，索要金额合计约 3.6 亿韩元。Financial News、DailySecu 和新亚日报称实际付款为 30 万韩元；NoCut 则报道警方仍在核查是否有机构付款。

**案件进展。** 调查始于 2026 年 6 月一家受害机构的报案，8 月各地类似报案并入首尔警方统一侦办。五名涉嫌打电话威胁的人员于 7 月至 9 月陆续落网，涉嫌招募者于 10 月初落网，主犯嫌疑人于 10 月 15 日被捕、17 日被羁押。10 月 23 日，该嫌疑人因涉嫌窃取 15 家已报案机构的约 90 万条信息被移送检方；其余 75 家的指控将在进一步侦查后移送。主犯嫌疑人并非 IT 专业出身，但 2019 年至 2022 年曾在一家安全公司从事渗透测试工作。以上均为警方指控：所查来源中未见起诉、审判或判决的消息。

**尚不清楚的。** 受害机构的名称；60 起入侵中哪些依靠 ARTEX、哪些依靠编程 agent、哪些两者并用；每次入侵中人的指挥程度；利用了哪些漏洞；数据是否外流给他人。韩国经济新闻称，尚未确认数据被散布或用于二次犯罪。

**与银行入侵案不是一回事。** 警方和媒体都提到，韩国多家银行今秋遭入侵时用的也是同类工具。本条目查阅的来源中，没有一个说两案是同一批人所为；ARTEX 是公开可得的工具，使用同一工具不能证明是同一行为者。

**如何评级。** `incident`：警方立案、有真实受害方。`WEAPON`：agentic 工具被蓄意用于入侵；`EXFIL`：数据被取走并用于勒索。`critical`：确认对众多机构造成损害，仅使用 AI 的阶段就约有 60 家。`confidence: A`：执法机关新闻稿，并有独立报道佐证；ARTEX 这一名称以及“44 天 60 家”的数字依据的是媒体对发布会的报道。`ai_involvement: confirmed`：警方明确称使用了 AI 自主渗透测试系统。日期取使用 AI 阶段的起始日，而不是 2025 年 9 月的首次入侵。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | 首尔警察厅新闻稿：抓获利用生成式 AI 攻破 90 家机构、以泄露个人信息相威胁的七人团伙（2026-10-26，韩文） | <https://www.smpa.go.kr/user/nd42986.do?View&boardNo=00341577> |
| 2 | 韩国经济新闻：生成式 AI 黑客案首次抓获嫌疑人，90 家企业 820 万条信息（2026-10-26，韩文） | <https://www.hankyung.com/article/202610264998i> |
| 3 | Money Today：主犯靠博客自学，ARTEX 与编程 agent 工具结合使用（2026-10-27，韩文） | <https://www.mt.co.kr/tech/2026/10/27/2026102620113567681> |
| 4 | Financial News 转载 Newsis：首次抓获生成式 AI 黑客团伙（2026-10-26，韩文） | <https://www.fnnews.com/news/202610261202284457> |
| 5 | DailySecu：利用 AI 入侵 90 余家机构，窃取 820 万条信息（2026-10-26，韩文） | <https://www.dailysecu.com/news/articleView.html?idxno=209080> |
| 6 | 新亚日报：办案部门负责人的说法（2026-10-26，韩文） | <https://www.shinailbo.co.kr/news/articleView.html?idxno=5075978> |
| 7 | CBS NoCut News：利用 AI 入侵 90 余家机构并威胁（2026-10-26，韩文） | <https://www.nocutnews.co.kr/news/6596613> |
| 8 | 京乡新闻：“网上自学”的黑客用 AI 攻破企业（2026-10-26，韩文） | <https://www.khan.co.kr/article/202610262159005/> |
| 9 | 亚洲经济英文版：无 IT 背景的黑客利用生成式 AI 入侵企业（2026-10-26） | <https://view.asiae.co.kr/en/article/2026102611180974952> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-08-31` → `2026-10-13`（原始：2026-08-31→2026-10-13，即媒体所报警方发布会上所说使用 ARTEX 的 44 天阶段；全案自 2025 年 9 月至 2026 年 10 月；主犯嫌疑人 2026-10-15 被捕；警方 2026-10-26 公布，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) [`EXFIL`](../../../../taxonomy/types.md#exfil) |
| 评级 | **严重** `critical` |
| 可信度 | **A**——首尔警察厅新闻稿；ARTEX 的名称和 44 天的数字出自媒体对发布会的报道 |
| 真实伤害 | 有——据警方，约 90 家机构被入侵、约 820 万条信息被取走；其中约 60 家发生在使用 AI 的阶段 |
| AI 参与 | 已确认 `confirmed`——警方称使用了“AI 自主渗透测试系统”；媒体点名 ARTEX 和编程 agent 工具 |
| 地区 | [韩国](../../../../regions/kr.md) |
| 档案 ID | `2026-08-31-seoul-police-artex-90-organisations-extortion` |

<sub>**分类理由：** 警方称一个小团伙用 agentic 黑客工具（`WEAPON`）侵入数十家机构，取走个人信息并借此索要钱财（`EXFIL`），故为 `incident`、`real_harm: true`。`critical`：损害达到多机构级别，使用 AI 的 44 天内约 60 家被攻破；此前约 30 起入侵没有用到这些 AI 工具，单独列出。`confidence: A`：执法机关文件，独立报道内容一致。嫌疑人尚未被定罪，本条目不点名。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-12-15` [Unit 42 将 ARTEX 与 Com 关联的勒索品牌 Inception 挂钩](../2026-12/2026-12-15-unit42-inception-com-extortion-artex.md)<br>  <sub>另一起用 ARTEX 获取数据再进行勒索的案例</sub>
- `2026-11-05` [“自动驾驶式黑客”：Check Point 从缴获的操作者控制台还原 ARTEX 网络犯罪战役](../2026-11/2026-11-05-artex-hacking-on-autopilot-cybercrime.md)<br>  <sub>从操作者一侧看以牟利为目的的 ARTEX 使用者</sub>
- `2026-10-06` [一款开源 agentic 渗透测试工具（ARTEX）被关联到韩国七家银行的入侵](../2026-10/2026-10-06-artex-ai-south-korea-banks.md)<br>  <sub>同一工具、同一国家，但属于不同案件；没有来源称是同一批人所为</sub>
- `2026-11-12` [“KimJEN”公开韩国多所大学数据](../2026-11/2026-11-12-kimjen-korean-universities-artex-prtseek.md)<br>  <sub>之后针对韩国机构、同样留有 ARTEX 痕迹的一波攻击；没有报道称两者有关</sub>

---

[← English original](../../../2026-08/2026-08-31-seoul-police-artex-90-organisations-extortion.md) · [2026-08 index](../../../2026-08/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
