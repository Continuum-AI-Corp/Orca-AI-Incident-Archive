---
id: 2026-10-06-artex-ai-south-korea-banks
lang: zh
source: incidents/2026-10/2026-10-06-artex-ai-south-korea-banks.md
title: "一款开源 agentic 渗透测试工具（ARTEX）被关联到韩国七家银行的入侵"
summary: |
  **2026 年约 9 月 28 日至 10 月初，攻击者攻破至少 **七家韩国金融机构**——新韩、KB 国民、Hana、BNK 釜山、Yegaram 储蓄、Welcome 储蓄与现代资本——泄露 **约 6.6 万人记录（各源 6.5 万–6.8 万）及约 2200 条企业记录**；调查者据攻击日志把活动关联到 **ARTEX——一款由多个 AI agent（跑在商用模型上）驱动的开源"自主渗透测试"工具。**** 韩国总统于 **10 月 6 日**公开表示"已出现使用 AI 的迹象"。入侵者打的是**面向互联网的外围系统**——贷款中介查询门户、员工移动办公支持与销售支持应用——并**未**触及核心银行（按韩国监管核心系统物理网络隔离）。单家损失最重：新韩约 2.5 万客户（含 66 个身份证号）、Yegaram 储蓄约 4 万人。金融安全院的研判是 **AI "并非在无人参与下独立行动"**——一次由人主导、使用 agentic 工具的行动。操作者归因不明（工具公开、IP 全球分散），且**没有监管机构正式确认 ARTEX 关联**，该关联基于攻击日志分析。监管方作出的反应是**暂停一轮原定的网络隔离放松**。2026 年 11 月 5 日，金融委员会（FSC）通报：9 月 30 日至 11 月 3 日全金融业共 37 家公司申报 40 起入侵事故，约 47.3 万条信息外泄，部分小型虚拟资产、电子金融与 P2P 借贷公司被盗自有资金约 10 亿韩元（个人用户尚无损失）；金融委并未将这 40 起事故归于 ARTEX 或 AI。12 月又有三家银行公布泄露：韩国产业银行（216 名客户，12 月 3 日）、SC 第一银行（236 名客户，12 月 13 日）和友利银行（14,175 条记录，多为本行员工，12 月 15 日）。友利银行行长称攻击者绕过了双因素认证并滥用了 AI；所查阅的来源均未就这三家银行点名 ARTEX，它们不计入上述七家机构。记为 `incident` / `WEAPON` + `EXFIL` / `critical` / `real_harm: true`。
---

# 一款开源 agentic 渗透测试工具（ARTEX）被关联到韩国七家银行的入侵

<sub>An open-source agentic pen-test tool (ARTEX) is tied to breaches at seven South Korean banks</sub>

![severity: critical](https://img.shields.io/badge/severity-critical-88091D?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

## 概要

**2026 年约 9 月 28 日至 10 月初，攻击者攻破至少 **七家韩国金融机构**——新韩、KB 国民、Hana、BNK 釜山、Yegaram 储蓄、Welcome 储蓄与现代资本——泄露 **约 6.6 万人记录（各源 6.5 万–6.8 万）及约 2200 条企业记录**；调查者据攻击日志把活动关联到 **ARTEX——一款由多个 AI agent（跑在商用模型上）驱动的开源"自主渗透测试"工具。**** 韩国总统于 **10 月 6 日**公开表示"已出现使用 AI 的迹象"。入侵者打的是**面向互联网的外围系统**——贷款中介查询门户、员工移动办公支持与销售支持应用——并**未**触及核心银行（按韩国监管核心系统物理网络隔离）。单家损失最重：新韩约 2.5 万客户（含 66 个身份证号）、Yegaram 储蓄约 4 万人。金融安全院的研判是 **AI "并非在无人参与下独立行动"**——一次由人主导、使用 agentic 工具的行动。操作者归因不明（工具公开、IP 全球分散），且**没有监管机构正式确认 ARTEX 关联**，该关联基于攻击日志分析。监管方作出的反应是**暂停一轮原定的网络隔离放松**。2026 年 11 月 5 日，金融委员会（FSC）通报：9 月 30 日至 11 月 3 日全金融业共 37 家公司申报 40 起入侵事故，约 47.3 万条信息外泄，部分小型虚拟资产、电子金融与 P2P 借贷公司被盗自有资金约 10 亿韩元（个人用户尚无损失）；金融委并未将这 40 起事故归于 ARTEX 或 AI。12 月又有三家银行公布泄露：韩国产业银行（216 名客户，12 月 3 日）、SC 第一银行（236 名客户，12 月 13 日）和友利银行（14,175 条记录，多为本行员工，12 月 15 日）。友利银行行长称攻击者绕过了双因素认证并滥用了 AI；所查阅的来源均未就这三家银行点名 ARTEX，它们不计入上述七家机构。记为 `incident` / `WEAPON` + `EXFIL` / `critical` / `real_harm: true`。

## 攻击链

```mermaid
flowchart LR
    E["操作者把开源 agentic 渗透工具（ARTEX）<br/>对准韩国放贷机构"]:::entry
    S1["agent 打面向互联网的外围系统：<br/>贷款中介门户、员工/销售支持"]:::step
    S2["凭据滥用 + 记录窃取；<br/>被检出前潜伏 30–43 小时"]:::step
    I["7 家机构、约 6.6 万人 + 约 2200 家企业；<br/>核心银行（网络隔离）未被触及"]:::impact
    E --> S1 --> S2 --> I
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**发生了什么。** 自 **2026 年 9 月 28 日**起约一周，至少 **七家韩国金融机构**被攻破：新韩、KB 国民、Hana、BNK 釜山、Yegaram 储蓄银行、Welcome 储蓄银行与现代资本。各方报道的总量集中在**约 6.6 万人（各源 6.5 万–6.8 万）与约 2200 条企业记录**。单家损失最重的是**新韩（约 2.5 万客户，含 66 个居民登记/身份证号）**与 **Yegaram 储蓄银行（约 4 万人）**；其余银行失窃集仅数十到数百条。攻击者打的是**面向互联网的外围系统**——贷款中介查询服务、员工移动办公支持系统、销售支持应用——且关键在于**未**攻破各行的**核心银行系统（按韩国监管保持物理网络隔离）**。被检出前潜伏约 **30–43 小时**。

**AI 这条线，谨慎表述。** 调查者追踪攻击 IP 与服务器日志（新韩最先上报），发现证据指向 **ARTEX**——一款**自述由多个 AI agent（跑在 Anthropic 或 OpenAI 等商用模型上）驱动的开源"自主渗透测试"工具**。有两点须写在本条上：(1) **ARTEX 关联系日志分析的怀疑，未经任何监管机构正式确认**——American Banker 指出"没有监管机构公开确认"；(2) 操作者**未归因**，正因工具公开、源 IP 全球分散。韩国**金融安全院**称 **AI "并非在无人参与下独立行动"**——即一次由人主导、使用 agentic 工具的行动，故记 `WEAPON` 而非 `ROGUE`。韩国总统于 **10 月 6 日**承认"已出现使用 AI 的迹象"。

**为何收录、如何分级。** 这是对**七家金融机构的确认真实入侵**，数万客户个人数据（含身份证号）被窃——`real_harm: true`，并按本档案"多组织损害"触发条件评 `critical`。`WEAPON`（人以 agentic 渗透工具为攻击武器）+ `EXFIL`（客户记录被窃取）。可信度 `A` 针对事件本身——经总统与金融安全院承认、并由多家主流媒体报道——而**ARTEX 归因在正文中保留为"日志追踪／怀疑，未正式确认"**。监管后续值得注意：当局**暂停了一轮原定的网络隔离放松**，并归功于核心银行的物理隔离限制了损失。

**更新（2026 年 10 月 9 日）——CrowdStrike 分析攻击者自己的工作文件。** CrowdStrike 基于**攻击者控制服务器上暴露的开放目录**发布了后续分析，称其*「直接揭示了威胁行为者的操作方法与工具」*。暴露内容包括 **Claude Code 会话历史、ARTEX 配置文件与 Claude 记忆文件**；其中一个目录在 `38.244.50[.]120:18899/.claude/CLAUDE.md` 存放了一份*「中文渗透测试提示词，规定了 LLM 应如何进行渗透活动」*。会话显示**双服务器架构**（香港地址为主基础设施；`38.244.50[.]120` 运行面向韩国攻击的 ARTEX 实例），**主模型为 DeepSeek v4.1-flash，另有 GLM-5.3（智谱）与 Grok 4.6 用于额外会话**，可能经转售商（`xcai[.]pro`）接入，报告中还列出九个代理 IP。CrowdStrike **未将活动关联到具体组织**，以中等置信度评估操作员为**讲中文、财务动机**；行业报道仍未确认受害机构数量。操作者还曾询问模型韩国被盗数据通常在哪里出售、如何找到韩国 Telegram 数据交易渠道；会话转储中出现疑似操作者个人信息的细节，按 Security Affairs 自身的提示与档案惯例此处不予收录。另外，ARTEX 的开发者（Autumn-27）已**关闭源码并停止更新**，称该工具为学习与研究而建、这些攻击与项目无关。本次更新以同一事件的后续一手分析充实本条；归因立场不变——工具关联为追踪／怀疑，操作者为评估性认定（未正式归因）。

**更新（2026 年 11 月 5 日）——金融委员会的全行业统计。** 2026 年 11 月 5 日，韩国**金融委员会（FSC）**与金融监督院、金融安全院及全金融业协会会长开会时通报：自 **9 月 30 日**（首起金融业入侵事故确认）至 **11 月 3 日**，共有 **37 家金融公司**申报 **40 起入侵事故**，外泄信息约 **47.3 万条**——以员工信息及客户姓名、居民登记号、账号为主；尚未确认账户密码等可用于盗刷的信息外泄。部分**小型虚拟资产交易所、电子金融业者与网上 P2P 借贷业者**有**约 10 亿韩元的公司自管资金**被盗；金融委称**个人用户的资金损失尚未发生**。《Economist》（韩国）补充：10 月 14 日首次统计时为 16 家公司、约 10 万条。金融委下令对约 **580 家金融公司**的外部接点与内部控制进行全面检查（已登记系统 11 月 30 日前、未登记系统与内控 12 月 31 日前完成），并称将成立**全面解除网络隔离规制**工作组，走"以 AI 防御 AI 攻击"路线——即上文所述 10 月暂停放松一事并未变成政策逆转。**注意：金融委的数字是全行业所有申报入侵的总数。金融委并未说这 40 起中全部或某个具体数量是用 ARTEX 或 AI 实施的**，因此不能把它当作 ARTEX 的统计；上文七家机构／约 6.6 万人的数字仍是与 ARTEX 相关入侵的已报道范围。

**更新（2026 年 11 月 4 日）——Hunt.io 摸清操作者的跳板服务器。** Hunt.io 的《ARTEX Exposed: Mapping the Infrastructure Behind the South Korean Bank Breaches》（11 月 4 日；Hunt.io 称发表前已通知相关国家 CERT）从 CrowdStrike 点名的控制台主机 `38.244.50[.]120` 出发，找到第二个开放目录 `23.248.226[.]250`：一台位于香港的跳板服务器（AS138415），存有分属 2 个子目录的 42 个文件（105 MB，端口 18099）。其中的 `.secrets` 文件把 `38.244.50[.]120` 写作跳板主机，并保存着一个智谱 AI（GLM）密钥、一个 OpenAI 兼容中转密钥和 Webshare 代理凭据；三个 shell 脚本负责维持到控制台主机的反向 SSH 隧道，并把记忆文件同步过去。一个 `.claude.json` 状态文件显示，这台主机上的 agent 框架就是 Claude Code 本身，基础版本 2.1.221，自 8 月 4 日起记录启动 510 次，但并不连 Anthropic：本地垫片程序为它提供模型列表，并把请求经 Claude Code Router 和中转商 `xcai[.]pro`（或直接经 DeepSeek 的 Anthropic 兼容端点）转给 DeepSeek V4.1 Flash；Hunt.io 认为这解释了 CrowdStrike 看到的多个模型。同一文件记录了 19 个自定义 Claude Code skill、共调用 147 次，包括 recon、waf-bypass、web-auth、js-api-mining、apk-internal-hunting 和 payment-logic；最后一个旁边放着为某个入金充值 API 自行注册的三个账号，Hunt.io 称这符合测试不安全直接对象引用（IDOR）的做法，Genians 和 CrowdStrike 在描述针对韩国贷款与查询服务的攻击时也提到了这种手法。位于 `154.201.79[.]246:443` 的轮换代理在测试的前 100 个身份中给出了 79 个不同出口 IP；同一主机上还有一套 JNDI/LDAP 远程代码执行装置，于 10 月 5 日部署。Hunt.io 还取得了加密货币交易所、Linux 漏洞利用和移动设备相关工具，但称这些与韩国入侵的直接关联尚未确认。它给出的影响数字——约 6.6 万至 6.7 万名个人、约 2,200 家企业——与上文一致；它把 CrowdStrike 的报告日期写作 10 月 7 日，并引用了同样把这些活动归于 ARTEX 的 Genians 安全中心 10 月 12 日报告。Security Affairs（11 月 7 日）对该报告做了综述。分级不变：报告补充的是操作者的工具，而非新的受害方。

**更新（2026 年 12 月 17 日）——又有三家银行，但均未归因于 ARTEX。** 不在上述七家之列的三家银行于 12 月公布了泄露。
- **友利银行（Woori）**：12 月 15 日凌晨 1 时左右，攻击者绕过双因素认证，进入供外部企业申请合作服务的系统。该行 12 月 16 日发现，随后关闭该系统，并向金融监督院和 KISA 报告。泄露的 14,175 条记录包括员工 13,437 条、申请人 738 条，内容为姓名、用户 ID、电话号码和电子邮箱，不含居民登记号或金融信息。（Herald Economy 写作员工 13,447 条；其他报道均为 13,437 条，与总数相符。）据报道，攻击来源地址位于南美和欧洲。行长郑镇完 12 月 17 日在致员工的邮件中写道，该行认为这是“기존의 2차 인증 체계(Two-way 인증)를 우회하고 AI 기술을 악용한 새로운 방식의 지능화된 해킹”（绕过现有双因素认证体系、滥用 AI 技术的新型智能化入侵），并称入侵发生在合作服务申请系统，而非该行的银行业务系统。BizWatch 指出，友利银行在秋季那波攻击中曾避免了泄露。
- **SC 第一银行**：12 月 13 日，一项用于网上银行账户查询的附加服务出现异常查询，236 名客户的用户号和账号泄露。该行 12 月 14 日发现；据报道，其公告没有提到 AI。
- **韩国产业银行（KDB）**：12 月 3 日，攻击者利用养老金与银行网站上一个对互联网开放页面的登录绕过漏洞，取得 216 名客户的数据。该行提交给一名国会议员的资料列出了 17 个国家的来源 IP，当局提醒这未必反映真实来源。报道没有提到 AI。

Money Today 和 Herald Economy 称友利银行与 SC 第一银行两案疑似使用了 AI，Money Today 更具体称为 AI agent；两家都没有引用技术证据。Money Today 统计，自 9 月底以来已确认泄露的银行共十家：新韩、KB 国民、Hana、BNK 釜山、水协、全北、济州、韩国产业银行、友利和 SC 第一银行。其中只有前四家属于本条的七家机构。**这些来源都没有点名 ARTEX，也没有把 12 月的案件与上文所述操作者联系起来**，因此这三家银行的 AI 参与属未经证实，本条的范围和分级不变。

**更新（2026 年 12 月 21 日，12 月 28 日补充）——监管机构考虑制裁。** 在 12 月 21 日的年终记者座谈会上，金融监督院院长李灿镇（이찬진）称，与 10 月国政监查时相比，如今的黑客攻击已“거의 보편화된 상황”（近乎普遍），所有金融控股公司和主要金融投资公司都发生过入侵（iNews24）。他说，多数事故源于忽视基本安全控制，经外部受托企业发起的攻击也在增加；对于因基本控制不到位而第二次、第三次出事的机构，金融监督院正在考虑制裁。第一步将是与业界共同开展咨询式检查（Newsis）。12 月 16 日，金融监督院已宣布新设“数字金融安全局”（디지털금융보안국），负责模拟黑客攻击演练，并检查金融机构能否维持核心业务，范围扩大到原先不适用《电子金融交易法》的机构（SBS Biz）。这些表态针对整个行业，三篇报道都没有点名 ARTEX，因此本条的范围和分级不变。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | American Banker | <https://www.americanbanker.com/news/ai-linked-hacks-hit-korean-banks-through-loan-agent-sites> |
| 2 | The Herald Business（独家） | <https://mbiz.heraldcorp.com/article/10892497> |
| 3 | Tech Times | <https://www.techtimes.com/articles/328541/20261005/open-source-ai-agent-hacked-seven-south-korean-banks-exposing-65000-records.htm> |
| 4 | CrowdStrike——《Unknown threat actor uses ARTEX to target South Korean finance》（10 月 9 日跟进） | <https://www.crowdstrike.com/en-us/blog/unknown-threat-actor-uses-artex-to-target-south-korean-finance/> |
| 5 | Security Affairs | <https://securityaffairs.com/200661/hacking/ai-driven-tool-artex-used-in-attacks-against-south-korean-banks.html> |
| 6 | The Hacker News——ARTEX 开发者回应 | <https://thehackernews.com/2026/10/artex-ai-pentesting-tool-used-in-data.html> |
| 7 | 韩国政府政策简报 Korea.kr（金融委员会 2026-11-05 会议） | <https://www.korea.kr/news/policyNewsView.do?newsId=148975098> |
| 8 | KDI 经济教育信息中心（金融委新闻稿） | <https://eiec.kdi.re.kr/policy/materialView.do?num=289108> |
| 9 | Economist（韩国） | <https://economist.co.kr/article/view/ecn202611050034> |
| 10 | BizWatch | <https://news.bizwatch.co.kr/article/finance/2026/11/05/0002> |
| 11 | SBS Biz | <https://biz.sbs.co.kr/article/20000344379> |
| 12 | Hunt.io：《ARTEX Exposed: Mapping the Infrastructure Behind the South Korean Bank Breaches》（2026-11-04） | <https://hunt.io/blog/artex-south-korea-bank-infrastructure> |
| 13 | Security Affairs（2026-11-07，综述 Hunt.io 报告） | <https://securityaffairs.com/202607/ai/inside-artex-ai-hacking-tools-exposed-servers-and-south-korean-bank-breaches.html> |
| 14 | Money Today：友利银行和 SC 第一银行也遭入侵，三个月内十家银行（2026-12-17，韩文） | <https://www.mt.co.kr/finance/2026/12/17/2026121714115467938> |
| 15 | SBS Biz：友利银行行长谈绕过双因素认证、滥用 AI 的入侵（2026-12-18，韩文） | <https://biz.sbs.co.kr/amp/article/20000353602> |
| 16 | ZDNet Korea：友利银行合作服务系统泄露（2026-12-17，韩文） | <https://zdnet.co.kr/view/?no=20261217132124> |
| 17 | BizWatch：友利银行与 SC 第一银行泄露（2026-12-17，韩文） | <https://www.bizwatch.co.kr/article/finance/2026/12/17/0030> |
| 18 | Livebiz：韩国产业银行入侵使用了 17 国的 IP（2026-12-10，韩文） | <https://www.livebiz.today/news/articleView.html?idxno=207449> |
| 19 | Herald Economy 美洲版：友利银行与 SC 第一银行遭入侵（2026-12-17，韩文） | <https://www.heraldk.com/article/2026121621520332495> |
| 20 | Newsis：金融监督院院长谈咨询式检查与对反复出事机构的制裁（2026-12-21，韩文） | <https://www.newsis.com/view/NISX20261221_0003917726> |
| 21 | iNews24：金融监督院院长称金融业遭黑客攻击已近乎普遍（2026-12-21，韩文） | <https://inews24.com/view/9990371> |
| 22 | SBS Biz：金融监督院新设金融安全专责部门（2026-12-16，韩文） | <https://biz.sbs.co.kr/amp/article/20000353188> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-10-06`（原始：活动自 2026-09-28 起；公开披露 2026-10-06，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) [`EXFIL`](../../../../taxonomy/types.md#exfil) |
| 评级 | **Critical** `critical` |
| 可信度 | **A**——入侵经总统与金融安全院承认、广泛报道；ARTEX 归因为追踪/怀疑、未正式确认 |
| 真实伤害 | 有——七家金融机构约 6.6 万人记录（含身份证号）被窃 |
| AI 参与 | 七家机构为已确认 `confirmed`；12 月公布泄露的三家银行为未经证实 |
| 地区 | [韩国](../../../../regions/kr.md) |
| 档案 ID | `2026-10-06-artex-ai-south-korea-banks` |

<sub>**分类理由：** 一次由人主导、使用开源 agentic 渗透工具攻打七家银行（`WEAPON`）、并窃取客户记录（`EXFIL`）的行动。按"多组织确认损害"触发条件评 `critical`——七家金融机构、约 6.6 万人数据含身份证号。`real_harm: true`。可信度 `A` 针对入侵（总统与金融安全院承认 + 主流媒体报道）；**ARTEX 工具归因明确保留为日志追踪/怀疑而非正式确认**，操作者未归因。日期取 10 月 6 日公开披露；活动自约 9 月 28 日起（保留在 `date_raw`）。2026 年 12 月 23 日补充友利银行、SC 第一银行和韩国产业银行的泄露，它们未被归因于 ARTEX，不改变分级；2026 年 12 月 28 日补充金融监督院 12 月的表态。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [进攻性 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2025-11-13` [GTG-1002：首个 AI 编排的间谍活动](../2025-11/2025-11-13-gtg-1002-first-ai-orchestrated-espionage.md)<br>  <sub>人类操作者驱动 agent 走完大半入侵的参照原点</sub>
- `2025-09-01` [Villager / CyberSpike：被武器化的自主渗透测试框架](../2025-09/2025-09-01-villager-cyberspike-shen-tou-gong.md)<br>  <sub>被当作攻击工具的进攻性渗透 agent——与 ARTEX 同类</sub>
- `2026-09-22` [Gambit：一个 AI agent 窃取零售支付卡数据](../2026-09/2026-09-22-gambit-ai-agent-retail-card-theft.md)<br>  <sub>数周前另一起以牟利为目的、agent 驱动的数据窃取</sub>

---

[← 2026-10 索引](../../../2026-10/README.md) · [← 全库索引](../../../../README.md) · [English](../../../2026-10/2026-10-06-artex-ai-south-korea-banks.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
