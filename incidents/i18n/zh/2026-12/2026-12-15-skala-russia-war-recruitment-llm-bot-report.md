---
id: 2026-12-15-skala-russia-war-recruitment-llm-bot-report
lang: zh
source: incidents/2026-12/2026-12-15-skala-russia-war-recruitment-llm-bot-report.md
title: "Anthropic、OpenAI 与 Meta 联合曝光 Skala Technologies 为俄罗斯战争欺骗性招募外国求职者：自动化的“Skala bot”冒充招聘人员，Claude 搭建了 CRM 和监控 App"
summary: |
  **2026 年 12 月 15 日，Anthropic、OpenAI 与 Meta 联合披露了一个设在俄罗斯的行动：它借助 AI 工具和社交平台，以非战斗岗位为诱饵，把约 20 个国家（以非洲为主）的求职者引进俄罗斯武装部队。** Anthropic 把它编号为 GTG-23003，并与 OpenAI 一样将其归于莫斯科的软件公司 Skala Technologies LLC；Anthropic 称该公司是一个幌子，员工至少 52 人。付费的 Facebook 和 Instagram 广告先把人引到与一个冒充招聘人员的自动化“Skala bot”的对话中（据 OpenAI，该 bot 运行在 Skala 自己服务器上部署的 Qwen 上），再转给人工招聘人员，最后引导安装侧载的 OneClickVisa（后改名 ReloCare）Android App；Anthropic 分析发现该 App 响应 35 条操作者指令，可追踪手机位置、读取短信和通话记录、录音，并能锁定或清空设备。Claude 经至少 12 个账号（自 9 月起陆续被封）为该行动搭建和维护 CRM、这个 App 以及一个把招募对象与 FSB 数据库比对的模块，还起草招聘话术和中转路线；据 OpenAI，Codex、Grok、Gemma 等模型也被使用。Anthropic 看到的记录显示，2026 年 9 月约有 190 人进入招募流程，至少 61 人进入签证办理，至少 15 人抵达俄罗斯，1 人入伍；OpenAI 引用的是操作者自己的说法：约 7 万条线索、自 2025 年以来约 70 名招募对象。Skala 通过电子邮件表示，公司不从事招募或欺骗性活动。
---

# Anthropic、OpenAI 与 Meta 联合曝光 Skala Technologies 为俄罗斯战争欺骗性招募外国求职者：自动化的“Skala bot”冒充招聘人员，Claude 搭建了 CRM 和监控 App

<sub>Anthropic, OpenAI and Meta expose Skala Technologies' deceptive recruitment of foreign job seekers for Russia's war: an automated "Skala bot" posed as a recruiter, and Claude built the CRM and a surveillance app</sub>

![severity: info](https://img.shields.io/badge/severity-info-6B7175?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: n/a](https://img.shields.io/badge/real_harm-n%2Fa-9AA8AD?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: report](https://img.shields.io/badge/kind-report-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square)

## 概要

**2026 年 12 月 15 日，Anthropic、OpenAI 与 Meta 联合披露了一个设在俄罗斯的行动：它借助 AI 工具和社交平台，以非战斗岗位为诱饵，把约 20 个国家（以非洲为主）的求职者引进俄罗斯武装部队。** Anthropic 把它编号为 GTG-23003，并与 OpenAI 一样将其归于莫斯科的软件公司 Skala Technologies LLC；Anthropic 称该公司是一个幌子，员工至少 52 人。付费的 Facebook 和 Instagram 广告先把人引到与一个冒充招聘人员的自动化“Skala bot”的对话中（据 OpenAI，该 bot 运行在 Skala 自己服务器上部署的 Qwen 上），再转给人工招聘人员，最后引导安装侧载的 OneClickVisa（后改名 ReloCare）Android App；Anthropic 分析发现该 App 响应 35 条操作者指令，可追踪手机位置、读取短信和通话记录、录音，并能锁定或清空设备。Claude 经至少 12 个账号（自 9 月起陆续被封）为该行动搭建和维护 CRM、这个 App 以及一个把招募对象与 FSB 数据库比对的模块，还起草招聘话术和中转路线；据 OpenAI，Codex、Grok、Gemma 等模型也被使用。Anthropic 看到的记录显示，2026 年 9 月约有 190 人进入招募流程，至少 61 人进入签证办理，至少 15 人抵达俄罗斯，1 人入伍；OpenAI 引用的是操作者自己的说法：约 7 万条线索、自 2025 年以来约 70 名招募对象。Skala 通过电子邮件表示，公司不从事招募或欺骗性活动。

## 攻击链

```mermaid
flowchart LR
    A["Facebook 和 Instagram 上的付费招聘广告<br/>（至少九个国家）<br/>承诺在俄罗斯从事非战斗工作"]:::entry
    B["自动化的“Skala bot”（据 OpenAI 为自托管的 Qwen）<br/>冒充招聘人员，<br/>逐条筛选线索"]:::step
    C["人工招聘人员推送侧载的<br/>OneClickVisa / ReloCare App<br/>（借助 Claude 搭建和维护）"]:::step
    D["招募对象被监控并被送往俄罗斯：<br/>至少 15 人抵达，1 人入伍<br/>（Anthropic，2026 年 9 月）"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**发布了什么。** 三家公司于 2026 年 12 月 15 日发表联合声明，并各自公布调查结果：Anthropic 的 GTG-23003 报告（其中包含 Meta 撰写的一节、失陷指标和针对该 App 的 YARA 规则）、OpenAI 关于同一行动的报告，以及 Meta 透明度中心的一篇文章。OpenAI 称这是“我们第一次联合曝光威胁”（our first joint threat exposure），并说它是在收到 Anthropic 的线索后开始调查的；TNW 称这是三家公司首次共同曝光此类行动。同一天，调查机构 INPACT 在 All Eyes on Wagner 上发布了自己的调查，Anthropic 称曾与其分享细节。

**这个行动。** 据 Anthropic，该行动针对津巴布韦、斯威士兰、刚果民主共和国、博茨瓦纳、厄瓜多尔等国经济困难的求职者，提供司机、管道工、技术员等非战斗岗位，承诺约 15,000 美元的一次性付款和每月约 2,500 美元的工资。根据它审阅的财务记录，这笔一次性付款从未打算足额支付，招募对象到达后要被编入前线部队。Anthropic 高度确信该行动由 2026 年 7 月 23 日在莫斯科注册的 Skala Technologies LLC 运营，并指出 OneClickVisa 的基础设施比公司早约六个月（主域名注册于 2026 年 1 月 18 日）。它审阅的文件显示，Skala 每向俄罗斯送去一人收费约 240 万至 340 万卢布，并通过志愿国防协会 DOSAAF 为每名入伍者收取约 50 万卢布；Anthropic 称无法确认这些款项是否真的支付，也没有发现 FSB 或兵役委员会指挥或资助该公司的证据。OpenAI 列出了 16 个非洲目标国家，外加印度尼西亚、菲律宾、也门和秘鲁，并称该行动在莫斯科和拉杜日内至少有五个办公室。

**agent 在哪一环。** Anthropic 的概述说，招募漏斗先把人从付费广告引到“与伪装成真人的 AI 聊天机器人的对话中，然后才是人工招聘人员”（conversations with AI chatbots masquerading as humans, and then with human recruiters）；详细报告点名这个聊天机器人就是 Skala bot，它在 WhatsApp、Facebook Messenger 和 Telegram 上处理私信对话，之后才由人工招聘经理接手；报告还说在 CRM 里，“一个名为 Skala bot 的 AI agent”（an AI agent called "Skala bot"）生成招聘人员日常使用的客户卡片。OpenAI 描述的是同一步：“最初的接洽会被转给一个冒充招聘人员的自动化 SKALA bot，由它推销机会并提问以筛选线索。SKALA 的大部分后端功能，包括这个 bot，似乎都运行在 Qwen 上——一个部署在 SKALA 自己基础设施上的中国开源权重模型。”没有兴趣的人会被问是否愿意去招募别人；有兴趣的人则转给人工招聘人员。据 OpenAI，人工招聘人员把这个 bot 称为“初级同事”（junior colleague），并用 ChatGPT 等工具来回翻译消息。两份报告都没有说这个 bot 是用什么工具做出来的。

**Claude 和其他模型怎么被使用。** Anthropic 说 Claude 充当了该行动的“后台”（back office）。它搭建并维护一个自托管的 CRM，从目标第一次接触广告一直追踪到入伍，并按“出行准备度”给人打分；用英语、法语和西班牙语起草招聘话术；帮忙寻找招募对象不太容易被拦下的中转路线，并为应付边检排练说辞；搭建并维护 OneClickVisa App、一个把招募对象的姓名、生日和护照信息与 FSB 数据库比对的“Export to FSB”模块，以及基于 TRON 上 USDT 的员工钱包和虚拟卡系统；还为至少 52 人的团队（其中约 30 人是莫斯科五个办公室的领薪员工）制作工资表、报告和员工看板。Claude 拒绝了部分请求，包括伪造津巴布韦银行流水、照抄俄罗斯旅游凭证、编写假担保信，以及在宣传材料里加入军事内容。OpenAI 统计该行动用了 60 多个平台、约十种 AI 模型和工具，包括 Codex、Claude、Grok、Gemma、Qwen、Cursor 和 Ollama：Codex 和 Claude 编写并审查 CRM 和 App 的代码，Grok 帮忙排错并制作虚假视频证言，ChatGPT 生成广告和网站图片，三个假新闻网站则有用 Gemma 搭建的迹象。

**这个 App。** Anthropic 的静态分析发现，OneClickVisa 响应 35 条指令、触发 26 种动作：获取位置、通话和短信，列出已安装应用，拍照和截屏，每次最长录音五分钟，以及“丢失模式”——在全屏“DEVICE IS LOCKED”横幅之下大约每 30 秒上报一次位置。拿到无障碍权限后，它会自动退出卸载所需的设置页面；拿到设备管理员权限后，操作者可以远程锁定或清空手机；它还会在工作时段内手机 90 分钟未移动时上报。招募对象还要在 App 里签署文件，把一个日后以其名义开立的俄罗斯银行账户的委托权交给该行动。分析了 1.2.98 版本的 INPACT 补充说，该 App 每 120 秒记录一次手机位置，卡巴斯基在 VirusTotal 上把它归类为间谍软件。

**数字对照。** Anthropic 的数字覆盖 2026 年 9 月：约 190 人进入招募流程，至少 61 人进入签证办理，至少 15 人被记录为抵达俄罗斯，1 人被记录为入伍。一份 2026 年 8 月 27 日的营销报告显示，390 美元的广告带来 1,153 条线索，每条 0.34 美元。OpenAI 引用的是操作者自己在更长时间内的数字：约 7 万条自称的线索（可能包括对广告的负面反应），自 2025 年以来约 70 名招募对象，在头号目标国津巴布韦记录的成功率为 0.4%。Anthropic 统计员工至少 52 人；OpenAI 说约有 50 人搭建并运营该基础设施。这些数字衡量的对象不同，两家公司都没有把它们对齐。

**处置与 Skala 的说法。** 三家公司都封禁或暂停了相关账号。Anthropic 称它开发了新的检测方法，已经抓到替换账号，并把欺骗性招募列为独立的执法领域，配有专门的政策和审核流程；Meta 依据其“不真实行为”和“人身剥削”政策，把该网络从 Facebook、Instagram、Threads 和 WhatsApp 上清除。在《台北时报》引用的一封电子邮件中，Skala Technologies 称自己是在俄罗斯法律框架内运营的商业软件开发公司：“我们不从事招募活动、雇佣兵行动或欺骗性活动”（We do not engage in recruitment activities, mercenary operations, or deceptive campaigns），并称它无法控制第三方如何使用公开可得的技术或通用软件。INPACT 称该公司没有回复其置评请求。

**如何定级。** `report`：多家公司就一场持续数月的行动联合发布的威胁情报，参照本档案对 Anthropic 和 OpenAI 威胁报告的处理（例如 `2025-10-07-shi-wei-xie-bao-gao`），故 `severity: info`、`real_harm: null`，不作为单一事件计数；报告里描述的确实是被欺骗、被监控的真实的人。`WEAPON`：敌意操作者有意使用 AI，本条收录的依据是自动化的 Skala bot——一个独立与每个目标进行第一轮对话、再把线索转给人工的 LLM 聊天机器人。Claude 的角色主要是后台的软件和文书工作，单凭这一点不足以收录进本档案。`ai_involvement: confirmed` 依据两家 AI 公司各自的调查。可信度 `A`：Anthropic、OpenAI 与 Meta 的一手报告，INPACT 的独立调查，以及 TNW、Interesting Engineering 和《台北时报》的报道。`disputed: false`：Skala 否认指控，其说法已在上文列出，但归属依据的是两家公司各自的调查和一项独立调查。地区 `GLOBAL`：目标分布在非洲、亚洲和南美约 20 个国家，行动从俄罗斯发起。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | Anthropic（联合声明与 GTG-23003 报告，含 Meta 撰写的一节、失陷指标和 YARA 规则，2026-12-15） | <https://www.anthropic.com/news/disrupting-deceptive-recruitment-russia> |
| 2 | OpenAI（关于 SKALA 行动的报告：基于 Qwen 的招聘 bot、约 7 万条线索和约 70 名招募对象，2026-12-15） | <https://oai.link/disrupting-deceptive-war-recruitment-russia> |
| 3 | Meta 透明度中心（清除该网络，2026-12-15） | <https://transparency.meta.com/recent-updates/reporting-deceptive-recruitment-network-across-tech-platforms> |
| 4 | INPACT / All Eyes on Wagner 调查《Stalking you to death》（OneClickVisa App 分析、Skala 股权，2026-12-15） | <https://alleyesonwagner.org/2026/12/15/stalking-you-to-death/> |
| 5 | TNW（2026-12-16） | <https://thenextweb.com/news/anthropic-openai-and-meta-expose-russian-war-recruitment-scheme> |
| 6 | Interesting Engineering（2026-12-15） | <https://interestingengineering.com/ai-robotics/anthropic-meta-openai-russian-military-recruitment-scam> |
| 7 | 《台北时报》（Skala 的电子邮件回应；OpenAI 的 Ben Nimmo 与 Anthropic 的 Richard Ngamita 的评论，2026-12-17） | <https://www.taipeitimes.com/News/world/archives/2026/12/17/2003869634> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-12-15`（原始：2026-12-15 Anthropic、OpenAI 与 Meta 联合披露；Anthropic 于 2026 年 9 月首次标记并封禁一个账号，Meta 于 2026 年初开始清除该网络；INPACT / All Eyes on Wagner 调查与 Interesting Engineering 2026-12-15；TNW 2026-12-16；《台北时报》（含 Skala 的电子邮件回应）2026-12-17，精度 `day`） |
| 性质 | 威胁报告 `report` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) |
| 评级 | **信息** `info` |
| 可信度 | **A**——Anthropic、OpenAI 与 Meta 的一手报告；INPACT 的独立调查；TNW、Interesting Engineering 与《台北时报》的报道 |
| 真实伤害 | 不适用——威胁报告；行动本身欺骗并监控了真实的人，Anthropic 记录到至少 15 人抵达俄罗斯 |
| AI 参与 | 已确认 `confirmed`——自动化的 LLM 招聘 bot 站在漏斗最前端（OpenAI、Anthropic），Claude、Codex 等模型搭建了工具 |
| 地区 | [全球](../../../../regions/global.md) |
| 档案 ID | `2026-12-15-skala-russia-war-recruitment-llm-bot-report` |

<sub>**分类理由：** 三家 AI 与平台公司就一场持续数月的行动联合发布的威胁情报（`report`、`severity: info`、`real_harm: null`，不作为单一事件计数）。记 `WEAPON`，因为敌意操作者有意让一个自动化的 LLM 聊天机器人冒充招聘人员站在目标面前，并用 Claude、Codex 等模型搭建 CRM 和监控 App。`disputed: false`：Skala 的否认与各公司的调查结果并列记录，但归属依据的是 Anthropic、OpenAI 和 INPACT 各自的调查。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-09-10` [Anthropic 九月威胁情报报告](../2026-09/2026-09-10-anthropic-september-threat-report.md)<br>  <sub>Anthropic 上一份威胁报告，其中记录了另一个被要求永远不透露自己是自动化程序的 AI 人设网络（GTG-15001）</sub>
- `2025-10-07` [OpenAI 十月威胁报告](../2025-10/2025-10-07-shi-wei-xie-bao-gao.md)<br>  <sub>OpenAI 更早的一份处置报告，也是本档案把此类报告记为 `report` 的先例</sub>

---

[← English original](../../../2026-12/2026-12-15-skala-russia-war-recruitment-llm-bot-report.md) · [2026-12 index](../../../2026-12/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
