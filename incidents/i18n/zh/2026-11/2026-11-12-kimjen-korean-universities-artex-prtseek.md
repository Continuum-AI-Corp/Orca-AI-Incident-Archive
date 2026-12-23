---
id: 2026-11-12-kimjen-korean-universities-artex-prtseek
lang: zh
source: incidents/2026-11/2026-11-12-kimjen-korean-universities-artex-prtseek.md
title: "“KimJEN”公开韩国多所大学数据：S2W 在文件中发现 ARTEX 和 Prtseek 痕迹，行为者否认使用 ARTEX，其关联者称痕迹是故意留下的"
summary: |
  **2026 年 11 月 12 日至 17 日，一个名为 KimJEN 的账号在暗网论坛和 Telegram 上声称入侵了韩国多所大学和公共机构，并公开了据称从中窃取的文件。** 安全公司 S2W 分析这些文件后发现，约 20 所大学的 Webcash rERP 科研管理系统遭到攻击，手法包括利用文件读取漏洞、窃取部署密钥和植入 webshell；另有四所大学的 UNIVais 会计系统被未经认证访问。**这些操作是否由 AI agent 完成存在争议。** S2W 发现了 ARTEX 的工作路径和任务编号、基于 ARTEX 的工具 Prtseek 留下的注释，以及一份看似由 AI agent 撰写的入侵报告，认为使用 AI 自动化工具的可能性很高；研究团队 D4rkn3ttz 也独立发现了与 ARTEX 有关的路径，但称这只是可能性，并非确证。KimJEN 否认使用 ARTEX，称自己更喜欢 CyberStrike 黑客 agent。一名自称与泄露有关的 KrrK 团队成员对 DailySecu 说，S2W 的分析大多是错的，痕迹是故意留下的。媒体将公开的文件清单对应到 28 所大学，其中多所随后确认数据泄露，包括东首尔大学（5,885 条）、大邱韩医大学（1,281 条）和翰林大学（947 条）。所查来源均未证明上述每一起入侵都是 KimJEN 所为。一名国会议员 12 月 2 日公布的教育部数据显示，在接受调查的 31 所大学中，有 18 所共泄露 68,644 个账户；该数字涵盖更大范围的一波事件，不是这名行为者的受害者数量。
---

# “KimJEN”公开韩国多所大学数据：S2W 在文件中发现 ARTEX 和 Prtseek 痕迹，行为者否认使用 ARTEX，其关联者称痕迹是故意留下的

<sub>'KimJEN' leaks data from South Korean universities: S2W finds ARTEX and Prtseek traces in the files, while the actor denies using ARTEX and an associate says the traces were planted</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: B](https://img.shields.io/badge/confidence-B-2359A8?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: disputed](https://img.shields.io/badge/AI_involvement-disputed-D1394B?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

> [!WARNING]
> **AI 参与存在争议。** S2W 称，泄露文件显示行为者确实使用了 ARTEX，与其否认相反，并认为使用 AI 自动化工具的可能性很高。KimJEN 否认使用 ARTEX。一名自称 KrrK 团队成员的人说痕迹是故意留下的，但没有说明改动了哪些文件。同样检查过这些文件的 D4rkn3ttz 称，与 ARTEX 的关联只是可能性，并非确证。各方说法在下文并列保留，请勿单独引用其中一方。
> **各起入侵的归因尚未确立。** 公开清单上的多所大学已确认数据泄露，但所查来源均未证明每一起都是 KimJEN 所为。

## 概要

**2026 年 11 月 12 日至 17 日，一个名为 KimJEN 的账号在暗网论坛和 Telegram 上声称入侵了韩国多所大学和公共机构，并公开了据称从中窃取的文件。** 安全公司 S2W 分析这些文件后发现，约 20 所大学的 Webcash rERP 科研管理系统遭到攻击，手法包括利用文件读取漏洞、窃取部署密钥和植入 webshell；另有四所大学的 UNIVais 会计系统被未经认证访问。**这些操作是否由 AI agent 完成存在争议。** S2W 发现了 ARTEX 的工作路径和任务编号、基于 ARTEX 的工具 Prtseek 留下的注释，以及一份看似由 AI agent 撰写的入侵报告，认为使用 AI 自动化工具的可能性很高；研究团队 D4rkn3ttz 也独立发现了与 ARTEX 有关的路径，但称这只是可能性，并非确证。KimJEN 否认使用 ARTEX，称自己更喜欢 CyberStrike 黑客 agent。一名自称与泄露有关的 KrrK 团队成员对 DailySecu 说，S2W 的分析大多是错的，痕迹是故意留下的。媒体将公开的文件清单对应到 28 所大学，其中多所随后确认数据泄露，包括东首尔大学（5,885 条）、大邱韩医大学（1,281 条）和翰林大学（947 条）。所查来源均未证明上述每一起入侵都是 KimJEN 所为。一名国会议员 12 月 2 日公布的教育部数据显示，在接受调查的 31 所大学中，有 18 所共泄露 68,644 个账户；该数字涵盖更大范围的一波事件，不是这名行为者的受害者数量。

## 攻击链

```mermaid
flowchart LR
    A["外部可访问的大学系统：<br/>约 20 所大学的 rERP、<br/>四所大学的 UNIVais 等"]:::entry
    B["文件读取漏洞、窃取的部署密钥<br/>和 webshell，或无需登录的访问<br/>（S2W 的还原）"]:::step
    C["<i>有争议：</i>ARTEX 或其他 AI agent<br/>自动完成侦察、收集<br/>和结果核验"]:::step
    D["用户、账户和教职员数据<br/>在 Telegram 上公开；<br/>部分大学网页被篡改"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**公开了什么。** S2W 2026 年 11 月 18 日的报告称，KimJEN 于 10 月 27 日加入论坛，Telegram 频道则在前一天开通；该账号从 11 月 12 日起发布入侵声明和数据。截至 11 月 17 日，它在论坛上发布了 10 个涉及韩国的帖子，并声称掌握约 100 所大学的访问权限，S2W 无法证实。DailySecu 发现，一篇标题称包含 31 所韩国大学数据的帖子，所列域名分属 28 所大学。被篡改的网页上，攻击者署名为 KrrK。

**如何进入系统。** S2W 根据文件还原出三条途径：

- **rERP，约 20 所大学：** 任意文件读取漏洞泄露了远程部署密钥和 Web 服务器配置；攻击者用窃取的密钥通过认证，植入 webshell，并收集用户名单、部门和权限组信息。部分网页遭到篡改。
- **UNIVais，四所大学：** 一个无需认证即可调用的服务器接口返回了登录账户、用户信息、银行账户信息和登录记录。
- **“A 大学”：** 生产服务器上遗留了一个可执行 SQL 的测试页面；攻击者还以 admin 身份登录群件系统，S2W 未能确定其取得凭据的方式。

D4rkn3ttz 对 rERP 攻击手法的描述有所不同：用事先窃取的会话和账户反复调用正常查询功能。它在 17 所大学的文件夹中发现了 rERP 数据。Boannews 指出，两份分析都没有证实 rERP 产品本身存在漏洞或其供应商遭入侵。翰林大学则表示，有外部人员进入了受托管理其系统的公司的服务器。

**指向 AI 的证据。** S2W 列出：

- 大学数据压缩包中 ARTEX 的工作路径和两个任务编号；ARTEX 是由大语言模型驱动的开源渗透测试框架；
- 篡改页面中的一条中文注释：“Prtseek只用于学习和授权场景”。S2W 称 Prtseek 是基于 ARTEX 的工具；
- 一份看似由 agent 撰写、标有“Engagement: authorised CTF”的入侵报告。这份报告针对的是一个公共门户而非大学，所在压缩包被标为警方数据。DailySecu 称，行为者后来更正了这一标注，说文件来自一个旅游网站；
- 一条因执行预算耗尽而中止任务的记录，以及看似概括入侵过程中所作判断的备忘。

S2W 的结论是“很可能使用了基于 AI 的攻击自动化工具”（“AI 기반 공격 자동화 도구를 활용했을 가능성이 높습니다”）。它提醒，中文内容可能是 ARTEX 生成的，不能据此判断攻击者的国籍或语言。韩联社报道，S2W 没有发现参与开发 Prtseek 的一名中国黑客社区用户参与此次攻击的证据。

**另一方的说法。** S2W 记录，KimJEN 以执法机关正在监控 ARTEX 为由否认使用它，并说自己更喜欢 CyberStrike 黑客 agent。这否认的是某一个工具，而不是 AI agent 本身。11 月 16 日，一名以团队成员身份联系 DailySecu 的人说 AI 工具对黑客攻击有帮助，但被问到是否使用了 CyberStrikeAI 时回答“无可奉告”。11 月 22 日，同一联系人以 Samantha Sage 之名谈到 S2W 的报告时说：“大部分是错的。痕迹是故意留下的”（“대부분 틀렸다. 흔적은 일부러 남겼다”），并称在泄露数据中放入了多种语言的攻击报告，以迷惑分析人员。此人没有说明改动了哪些文件。DailySecu 指出，这番话本身也可能是为了动摇分析结论，而且没有依据把 KimJEN、KrrK 和 Samantha Sage 视为同一个人。

**独立检查。** D4rkn3ttz 另行检查了公开的压缩包，在 Python 代码中发现了与 ARTEX 有关的目录和输入输出路径字符串，以及对 Prtseek 的提及。其代表对 Boannews 表示，这“与其说是使用了这些工具的确证，不如说是捕捉到了可能性”（“이 도구들을 썼다는 확증이라기 보다는 가능성을 포착한 것”），并说现在就完全相信这些数据的真实性还为时过早。

**已确认的损害。** 清单上的多所大学发布了各自的通知。东首尔大学称，11 月 14 日有 5,885 条教职员信息从门户系统被取走，其中包括加密的居民登记号码；大邱韩医大学（1,281 条）、翰林大学（947 条）和韩京国立大学（772 条）的数据则来自科研管理系统。江原大学、大邱韩医大学和韩京国立大学给出的时间相同，都是 11 月 14 日 06:22。仁济大学称课程服务器遭攻击，24,011 条信息泄露；DailySecu 看到，11 月 12 日，即该校发布通知的前一天，Telegram 频道上已出现以该校课程网站命名的压缩包。DailySecu 和 Byline 都表示，各起入侵与 KimJEN 之间的直接关联尚未确认，S2W 的报告也没有点名大学。

**数据是否出售。** S2W 称，文件公开时没有附带出售条件，KimJEN 自称只是为了好玩。在 DailySecu 的第二次采访中，该联系人声称学生数据已卖出并以 USDT 收款，但没有出示钱包或交易记录，这一说法未经证实。

**背景数据，不是这名行为者的受害数量。** 一名国会议员办公室 12 月 2 日公布的教育部数据显示，在接受调查的 31 所大学中，有 18 所共泄露 68,644 个账户，最多的是仁济大学（24,011）、釜山大学（12,170）和忠南大学（7,331）。该报道没有提到 KimJEN，也没有把总数归于任何行为者。

**尚不清楚的。** 这些账号背后是谁；人和 agent 各做了多少；是否有痕迹被改动；受影响的大学和人员总数。所查来源中未见有人被捕的消息。

**如何评级。** `incident`：多所大学确认泄露，被盗文件已公开。`WEAPON` 依据的是“agentic 工具被用于攻击大学”这一有争议的发现；`EXFIL`：数据被取走并公开。`high`：多所大学确认受损，但每所多为数百至数千条，且与单一行为者的关联未获证明，故不评 `critical`。`confidence: B`：安全公司对文件的一手分析、另一团队的单独检查，以及媒体对大学通知的报道。`ai_involvement` 取 `disputed` 而非 `unverified`：`unverified` 用于一手来源中找不到 AI 的情况，而这里一手来源列出了具体痕迹，另一方则提出异议。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | S2W：针对韩国教育机构的威胁行为者分析 @KimJEN（2026-11-18，有英文和韩文版） | <https://s2w.inc/en/resources/1168> |
| 2 | Boannews：28 所大学接连被黑，含 D4rkn3ttz 的分析（2026-11-17，韩文） | <https://www.boannews.com/news/articleView.html?idxno=147326> |
| 3 | Boannews：rERP 被黑对产学研的影响（2026-11-23，韩文） | <https://www.boannews.com/news/articleView.html?idxno=147469> |
| 4 | 韩联社报道，Supple 转载：发现与中国黑客社区有关的 AI 工具痕迹（2026-11-22，韩文） | <https://supple.kr/news/cmwqze26jro66kwp8ol13496l> |
| 5 | Byline Network：黑客攻击蔓延至大学（2026-11-19，韩文） | <https://byline.network/2026/11/19-688/> |
| 6 | DailySecu：论坛帖子声称掌握 31 所韩国大学数据（2026-11-15，韩文） | <https://www.dailysecu.com/news/articleView.html?idxno=209522> |
| 7 | DailySecu：江原大学与大邱韩医大学通报同一分钟发生泄露（2026-11-16，韩文） | <https://www.dailysecu.com/news/articleView.html?idxno=209539> |
| 8 | DailySecu：东首尔大学确认 5,885 条教职员信息泄露（2026-11-16，韩文） | <https://www.dailysecu.com/news/articleView.html?idxno=209544> |
| 9 | DailySecu：翰林、淑明女子、韩京国立等大学通报入侵（2026-11-16，韩文） | <https://www.dailysecu.com/news/articleView.html?idxno=209552> |
| 10 | DailySecu：首次采访自称团队成员的人（2026-11-17；采访于 2026-11-16 进行，韩文） | <https://www.dailysecu.com/news/articleView.html?idxno=209555> |
| 11 | DailySecu：第二次采访，称痕迹是故意留下的（2026-11-24；采访于 2026-11-22 进行，韩文） | <https://www.dailysecu.com/news/articleView.html?idxno=209699> |
| 12 | Herald Business：议员称 18 所大学 68,644 个账户泄露（2026-12-02） | <https://mbiz.heraldcorp.com/article/10956937> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-11-12` → `2026-11-17`（原始：2026-11-12→17，即 S2W 所分析的 KimJEN 发帖时段；多所大学称数据于 2026-11-14 泄露；D4rkn3ttz 的分析 2026-11-17 见报；S2W 报告 2026-11-18；教育部数据 2026-12-02 公布，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) [`EXFIL`](../../../../taxonomy/types.md#exfil) |
| 评级 | **高** `high` |
| 可信度 | **B**——S2W 对泄露文件的分析、D4rkn3ttz 的单独检查，以及媒体对大学通知的报道 |
| 真实伤害 | 有——公开清单上的多所大学确认泄露；各起入侵与 KimJEN 的关联未获证明 |
| AI 参与 | 有争议 `disputed`——S2W 报告了 ARTEX 和 Prtseek 痕迹；KimJEN 否认使用 ARTEX，一名自称团队成员的人说痕迹是故意留下的 |
| 地区 | [韩国](../../../../regions/kr.md) |
| 档案 ID | `2026-11-12-kimjen-korean-universities-artex-prtseek` |

<sub>**分类理由：** 被盗的大学数据遭公开（`EXFIL`），泄露文件中含有 agentic 攻击工具的痕迹（`WEAPON`，有争议），故为 `incident`、`real_harm: true`。`high`：确认了多个受害方，但各自泄露数量有限，也未证明是单一行为者所为。`confidence: B`：研究公司的分析和媒体报道。`disputed: true`：研究者与行为者一方对 AI 证据的说法相互矛盾。教育部的 68,644 个账户仅作背景。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-11-02` [CyberStrikeAI 实战：LLM 编排的入侵在拉美与非洲教育目标处拿下域管理员](2026-11-02-cyberstrikeai-education-latam-africa.md)<br>  <sub>另一个 agentic 框架被用于攻击教育机构；没有报道称与这名行为者有关</sub>
- `2026-08-31` [首尔警方抓获七人，涉嫌入侵约 90 家韩国机构并勒索](../2026-08/2026-08-31-seoul-police-artex-90-organisations-extortion.md)<br>  <sub>此前警方确认使用 AI 工具的另一起韩国案件；没有报道称两者有关</sub>
- `2026-10-06` [一款开源 agentic 渗透测试工具（ARTEX）被关联到韩国七家银行的入侵](../2026-10/2026-10-06-artex-ai-south-korea-banks.md)<br>  <sub>同一工具、同一国家，但属于不同案件；没有来源称是同一行为者所为</sub>

---

[← English original](../../../2026-11/2026-11-12-kimjen-korean-universities-artex-prtseek.md) · [2026-11 index](../../../2026-11/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
