---
id: 2026-12-24-china-bank-enterprise-direct-link-ai-attacks
lang: zh
source: incidents/2026-12/2026-12-24-china-bank-enterprise-direct-link-ai-attacks.md
title: "攻击者借中国企业财务系统与银行的直连通道发出伪造划款指令盗取资金；财新援引业内人士称黑客借助 AI 工具入侵 50 多家支付机构的端口，官方提示证实盗转案件但未提 AI"
summary: |
  **攻击者侵入中国企业的财务系统，借其与银行的直连通道发出伪造的划款指令；2026 年 12 月 26 日，财新援引支付行业人士报道，黑客借助 AI 工具入侵了 50 多家第三方支付机构银企直连业务端口的结算账户，最近一波攻击发生在 12 月 24 日夜间。** “50 多家”指的是端口，不是出现资损的企业数，目前没有官方总数。损失数字互相矛盾：财新称个别企业被盗划数百万元，FreeBuf 援引央行和银行的风险提示称已有企业出现千万级损失。国家互联网应急中心（CNCERT）山东分中心和泉州银行证实近期发生盗转案件，但没有提到 AI。多家支付机构向《每日经济新闻》证实受到攻击。绿盟科技称，现有信息尚不足以认定这是 AI 自动化攻击。360 称追踪到攻击者一个由 LLM 驱动、瞄准 700 多个企业域名的平台，但这一说法随产品方案一同发布，也没有给出它与任何具名受害方的联系。AI 参与记为 `unverified`。
---

# 攻击者借中国企业财务系统与银行的直连通道发出伪造划款指令盗取资金；财新援引业内人士称黑客借助 AI 工具入侵 50 多家支付机构的端口，官方提示证实盗转案件但未提 AI

<sub>Thieves send forged payment orders through the direct links between Chinese companies' finance systems and banks; Caixin's sources say AI tools were used against ports of more than 50 payment institutions, while an official notice confirms the thefts without mentioning AI</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: B](https://img.shields.io/badge/confidence-B-2359A8?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square)

> [!WARNING]
> **盗转案件已由官方证实，使用 AI 则没有。** 说使用了 AI 的是财新采访的支付行业人士、券商中国引述的一名安全运维人士，以及厂商 360。CNCERT 山东分中心和泉州银行的提示都没有提到 AI，绿盟科技则写道：“现有信息尚不足以认定此次事件属于AI自动化攻击。”没有来源点名具体工具，也没有公布与受害方对应的日志、样本或指标。各方给出的损失数字也互相矛盾。下文将双方说法并列，因此记为 `ai_involvement: unverified`，并标 `disputed: true`。

## 概要

**攻击者侵入中国企业的财务系统，借其与银行的直连通道发出伪造的划款指令；2026 年 12 月 26 日，财新援引支付行业人士报道，黑客借助 AI 工具入侵了 50 多家第三方支付机构银企直连业务端口的结算账户，最近一波攻击发生在 12 月 24 日夜间。** “50 多家”指的是端口，不是出现资损的企业数，目前没有官方总数。损失数字互相矛盾：财新称个别企业被盗划数百万元，FreeBuf 援引央行和银行的风险提示称已有企业出现千万级损失。国家互联网应急中心（CNCERT）山东分中心和泉州银行证实近期发生盗转案件，但没有提到 AI。多家支付机构向《每日经济新闻》证实受到攻击。绿盟科技称，现有信息尚不足以认定这是 AI 自动化攻击。360 称追踪到攻击者一个由 LLM 驱动、瞄准 700 多个企业域名的平台，但这一说法随产品方案一同发布，也没有给出它与任何具名受害方的联系。AI 参与记为 `unverified`。

## 攻击链

```mermaid
flowchart LR
    A["攻击者利用企业 ERP、OA 系统漏洞；<br/>消息人士称借助了 AI 工具，<br/>未经证实"]:::entry
    B["在财务系统内修改代码<br/>或付款数据"]:::step
    C["合法证书为伪造指令签名，<br/>经银企直连送达银行"]:::step
    D["资金从企业账户划出；<br/>损失数字不一，<br/>没有官方总数"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**财新的报道。** 银企直连（又称银企直联）让企业的财务软件直接向银行发送付款指令，无需人工登录网银。财新 12 月 26 日写道：“50多家第三方支付机构的银企直连业务端口的结算账户遭到黑客借助AI工具发起的入侵，个别企业账户资金被盗划数百万元”，消息来自多位支付行业人士。攻击者通过系统漏洞进入企业侧 ERP、OA 系统，“修改系统代码，并向银行下发划款指令”。相关接口多数使用金蝶、用友等 ERP 系统。两位业内人士证实有一家企业出现资损，其接口由上海某第三方支付机构的代理商，即“第四方机构”提供。一名银联人士也确认有第四方机构的接口被攻破（凤凰网科技）。

**“50 多家”是什么意思。** 观察者网写明：“‘50多家’指的是遭入侵的支付机构端口数量，并非50多家企业受损。”一些英文标题把两者混为一谈。12 月 27 日，多家支付机构向《每日经济新闻》证实近日确实受到攻击；其中一家称“通过系统防控和安全认证，确保了资金和信息安全”。

**被盗多少。** 各方说法不一；观察者网指出，“总受损企业数和总金额没有官方统计”：

| 来源 | 所称损失 |
|---|---|
| 财新，业内人士 | 个别企业被盗划数百万元；一名人士称其中一笔达“大几百万元” |
| 银行提示，据澎湃号 | 有企业出现“百万级”资金损失 |
| FreeBuf，援引人民银行及多家银行总行的风险提示 | “已有企业出现千万级损失” |
| 泉州银行提示 | 多起案件，“损失较大”，未给数字 |

**官方证实了什么。** CNCERT 山东分中心 12 月 27 日写道：“近期，全国多地发生不法分子入侵企业内网、利用银企直连（CBS）系统自动转账链路盗转资金的案件。”它解释说，攻击者若能接触 ERP 与银行客户端系统之间的接口，可能利用在线的银行 KEY 构造虚假指令，绕过审批付款。泉州银行 12 月 25 日告知客户，省内外出现多起此类案件。两份文本都没有提到 AI。SiliconANGLE 援引彭博社称，在一份据称来自中国人民银行的警告之后，多家银行敦促企业客户增加审批环节；本条未能找到该警告原文。

**支持 AI 的说法。** 券商中国报道，12 月中旬以来，针对用友、金蝶产品的“反序列化饱和扫荡”持续升级，并引述一名安全运维人士：“攻击者如今已经是‘会看代码的AI’”，它植入无文件内存马，查阅配置、反编译插件，并从此前成功的付款记录中学会报文格式。12 月 28 日，360 称其蜜罐捕获到攻击活动，并由此追到攻击者的后台，登录页自称“LLM驱动的自主渗透测试平台”。据 360 所说，平台内置 22 万余条漏洞记录和近 1.2 万条利用样本，任务列表有 100 多个任务、涉及 700 多个企业域名，多起任务从侦察到完成出款通道验证只用了约 12 小时。

**为何仍记为未经证实。** 360 称这一发现是针对本次事件所做，但它与面向金融行业的安全产品方案一同发布，没有点名受害方，也没有给出证据说明 12 月 24 日的盗划出自这个平台。未找到单独的技术报告。绿盟科技称，涉及哪些漏洞、攻击框架和签名流程，“仍有待进一步核实”。它还引述《21世纪经济报道》称，12 月 20 日至 21 日国内发生数十起财务账套被加密事件，并强调“公开报道尚未证实两类事件存在关联”。澎湃号的文章称多起事件可追溯至微软 12 月 8 日修复的 .NET Framework 漏洞，但没有给出证据；该文其余部分多处与券商中国逐字相同，因此不计为独立来源。

**应对。** 用友于 12 月 24 日、金蝶于 12 月 25 日通知客户，在开通银行端“二次审核”之前先关闭银企直联支付（FreeBuf）。金蝶还建议设置收款方白名单、交易限额和付款时段。截至《每日经济新闻》发稿，金蝶未作回应。

**如何分级。** `incident`：官方证实的企业资金盗转案件。`WEAPON` 对应的是报道所称攻击者使用 AI 工具，这一点未经证实。`real_harm: true` 依据 CNCERT 分中心、银行提示和财新的消息来源。评 `high` 而非 `critical`：不止一家企业损失资金，但受害企业数和总额均不清楚，最大的数字又是转述。可信度 `B`：盗转案件有官方和多家独立媒体支持，但多数细节来自匿名人士。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | 财新网：黑客借助AI攻击多家银企直联支付账户 有企业被盗划数百万元（2026-12-26，部分付费） | <https://finance.caixin.com/2026-12-26/102519369.html> |
| 2 | 国家互联网应急中心山东分中心（安全内参转载）：关于银企直连 (CBS) 系统资金安全的风险提示（2026-12-27） | <https://www.secrss.com/articles/97009> |
| 3 | 泉州银行（安全内参转载）：关于防范企业财务系统被攻击导致账户资金损失的风险提示（2026-12-25） | <https://www.secrss.com/articles/96986> |
| 4 | 每日经济新闻：多家支付机构银企直联端口遭入侵？有机构回应：近期确实受到攻击（2026-12-27） | <https://www.mrjjxw.com/articles/2026-12-27/4688388.html> |
| 5 | 观察者网：AI黑客盯上银企直联，数百万元被划走（2026-12-28） | <https://news.qq.com/rain/a/20261228A07U2F00> |
| 6 | 券商中国（新浪财经转载）：AI黑客来袭，银企直联遭攻击！多家机构紧急提示（2026-12-27） | <https://finance.sina.com.cn/stock/zqgd/2026-12-27/doc-inkfqufc0635039.shtml> |
| 7 | FreeBuf：金融行业密集预警，银企直联正被集中攻击（2026-12-27） | <https://www.freebuf.com/articles/520550.html> |
| 8 | 绿盟科技：银企直联资金安全风险预警，绿盟科技发布风险提示与应对举措（2026-12） | <https://blog.nsfocus.net/%e9%93%b6%e4%bc%81%e7%9b%b4%e8%81%94%e8%b5%84%e9%87%91%e5%ae%89%e5%85%a8%e9%a3%8e%e9%99%a9%e9%a2%84%e8%ad%a6%ef%bc%8c%e7%bb%bf%e7%9b%9f%e7%a7%91%e6%8a%80%e5%8f%91%e5%b8%83%e9%a3%8e%e9%99%a9%e6%8f%90/> |
| 9 | 360（证券之星发布）：360首次起底“打金”攻击，发布金融行业专项AI安全防护方案（2026-12-28） | <https://news.qq.com/rain/a/20261228A06NHY00> |
| 10 | 澎湃新闻·澎湃号：国内多家支付机构银企直连端口被入侵，有企业出现百万级资金损失，网警提醒（2026-12-28） | <https://www.thepaper.cn/newsDetail_forward_34800389> |
| 11 | 凤凰网科技（安全内参转载）：多家中国银企直联支付账户遭AI攻击，有企业被盗划数百万元（2026-12-27） | <https://www.secrss.com/articles/97004> |
| 12 | SiliconANGLE：50 多家中国支付公司成为目标，并引述彭博社关于央行警告的报道（2026-12-27，英文） | <https://siliconangle.com/2026/12/27/more-than-50-chinese-payment-firms-targeted-by-hackers-using-ai-tools/> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-12-24`（原始：已知最近一波攻击在 2026-12-24 夜间（财新）；针对 ERP 产品的扫荡自 2026 年 12 月中旬起（券商中国）；一家支付机构称 12 月以来受到攻击；泉州银行提示 2026-12-25；财新报道 2026-12-26；CNCERT 山东分中心提示 2026-12-27；360 发布 2026-12-28，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) |
| 评级 | **高** `high` |
| 可信度 | **B**——盗转案件由 CNCERT 山东分中心和一家银行的提示证实，支付机构向《每日经济新闻》证实受到攻击；规模和手法主要依据匿名人士 |
| 真实伤害 | 有——企业账户资金被盗；所称损失从数百万元到千万级不等，没有官方总数 |
| AI 参与 | 未经证实 `unverified`——财新的消息来源、券商中国引述的运维人士和 360 称使用了 AI；官方和银行提示均未提及；绿盟科技称信息不足以认定 |
| 争议 | 是 `disputed: true`——攻击是否由 AI 实施，以及损失多少 |
| 地区 | [中国](../../../../regions/cn.md) |
| 档案 ID | `2026-12-24-china-bank-enterprise-direct-link-ai-attacks` |

<sub>**分类理由：** 攻击者借企业与银行的直连通道实际盗走资金，业内人士和一家厂商称其使用了 AI 工具（`WEAPON`），故为 `incident`，`real_harm: true`。评 `high`：不止一家企业损失资金，但受害企业数和总额都没有确定。`ai_involvement: unverified`，因为没有来源公布证据把某个 AI 工具与受害方对应起来，官方提示也没有提到 AI；`disputed: true`，因为绿盟科技明确不认同其他各方得出的结论。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-08-17` [Storm-3358 用一个 Hermes Agent（“LOLA”）包办了对贷款机构和支付公司几乎全部的动手入侵；该团伙自己的日志声称在印度、尼日利亚和印度尼西亚发起了数百笔欺诈性付款，均未经受害方核实](../2026-08/2026-08-17-storm-3358-lola-hermes-agent-lender-payouts.md)<br>  <sub>用 agent 攻击贷款机构和支付公司并触发付款，那一起有操作者自己的文件为证</sub>
- `2026-12-16` [CSG 因其认为是“AI 辅助网络攻击”的事件下线计费系统与 CSG Forte 支付系统，美国多个县、公用事业公司和租金平台的支付与账单服务中断](2026-12-16-csg-forte-payments-ai-assisted-cyberattack.md)<br>  <sub>八天前一家支付服务商遭攻击，AI 说法同样没有证据</sub>
- `2026-10-06` [一款开源 agentic 渗透测试工具（ARTEX）被关联到韩国七家银行的入侵](../2026-10/2026-10-06-artex-ai-south-korea-banks.md)<br>  <sub>更早一波针对金融机构的攻击，日志中追踪到 ARTEX</sub>
- `2026-12-09` [NemesIIS（CVE-2026-142748）：微软和四家安全公司报告，ARTEX AI agent 参与了对一个 ASP.NET 严重漏洞的大规模利用，在入侵后搜寻 machine key 和云端密钥](2026-12-09-nemesiis-artex-agents-aspnet-mass-exploitation.md)<br>  <sub>澎湃号文章把这些盗转案件与该 .NET Framework 漏洞联系起来，但没有给出证据</sub>

---

[← English original](../../../2026-12/2026-12-24-china-bank-enterprise-direct-link-ai-attacks.md) · [2026-12 index](../../../2026-12/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
