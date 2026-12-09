---
id: 2026-11-30-cisa-agentic-offensive-frameworks-us-incidents
lang: zh
source: incidents/2026-11/2026-11-30-cisa-agentic-offensive-frameworks-us-incidents.md
title: "CISA 称已应对多起攻击者使用 agentic 攻击框架针对美国联邦机构、州与地方政府及关键基础设施的事件"
summary: |
  **2026 年 11 月 30 日，美国网络安全与基础设施安全局（CISA）发布通报《Defending Against Malicious Use of Agentic Offensive Frameworks》（防御对 agentic 攻击框架的恶意使用），称“截至 2026 年 11 月，CISA 已在美国观察到并应对了多起涉及 AOF 的事件，涉及联邦文职行政部门（FCEB）机构，州、地方、部落和领地（SLTT）政府，以及关键基础设施组织”。** CISA 点名 ARTEX、Cairn、PentAGI、HexStrike 和 Cyber Strike AI 作为例子，把 agentic 攻击框架（AOF）描述为由大语言模型驱动、能把攻击活动各阶段自动化的工具。它称这些框架不改变攻击者的手法和所针对的漏洞，但让他们以更快的速度、更大的规模行动，并敦促各组织立即减少面向互联网的资产、及时打补丁、采用抗钓鱼的多因素认证、落实最小权限、做网络分段、集中保存日志，并演练针对 AOF 事件的响应预案。加拿大网络安全中心参与了这份通报。CISA 没有给出事件数量，没有点名受害方，也没有公布指标；据 The Record，一名发言人拒绝透露有多少联邦机构受影响；据 The Register，该机构拒绝说明如何应对以及攻击者是谁。
---

# CISA 称已应对多起攻击者使用 agentic 攻击框架针对美国联邦机构、州与地方政府及关键基础设施的事件

<sub>CISA says it has responded to numerous incidents in which attackers used agentic offensive frameworks against US federal agencies, state and local governments and critical infrastructure</sub>

![severity: medium](https://img.shields.io/badge/severity-medium-C4615F?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square)

## 概要

**2026 年 11 月 30 日，美国网络安全与基础设施安全局（CISA）发布通报《Defending Against Malicious Use of Agentic Offensive Frameworks》（防御对 agentic 攻击框架的恶意使用），称“截至 2026 年 11 月，CISA 已在美国观察到并应对了多起涉及 AOF 的事件，涉及联邦文职行政部门（FCEB）机构，州、地方、部落和领地（SLTT）政府，以及关键基础设施组织”。** CISA 点名 ARTEX、Cairn、PentAGI、HexStrike 和 Cyber Strike AI 作为例子，把 agentic 攻击框架（AOF）描述为由大语言模型驱动、能把攻击活动各阶段自动化的工具。它称这些框架不改变攻击者的手法和所针对的漏洞，但让他们以更快的速度、更大的规模行动，并敦促各组织立即减少面向互联网的资产、及时打补丁、采用抗钓鱼的多因素认证、落实最小权限、做网络分段、集中保存日志，并演练针对 AOF 事件的响应预案。加拿大网络安全中心参与了这份通报。CISA 没有给出事件数量，没有点名受害方，也没有公布指标；据 The Record，一名发言人拒绝透露有多少联邦机构受影响；据 The Register，该机构拒绝说明如何应对以及攻击者是谁。

## 攻击链

```mermaid
flowchart LR
    A["公开可得的 AOF<br/>（ARTEX、Cairn、PentAGI、HexStrike、<br/>Cyber Strike AI）"]:::entry
    B["LLM 驱动的 agent 把针对面向互联网资产的<br/>入侵各阶段自动化"]:::step
    C["熟悉的手法与已知漏洞，<br/>但速度更快、规模更大"]:::step
    D["美国联邦文职机构、SLTT 政府<br/>和关键基础设施发生多起事件"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**CISA 说了什么。** 这份日期为 2026 年 11 月 30 日的通报开头写道：“CISA 观察到网络威胁行为者使用 ARTEX、Cairn、PentAGI、HexStrike 和 Cyber Strike AI 等 agentic 攻击框架（AOF），使入侵的速度和规模超过传统的攻击性网络活动。”它把 AOF 定义为“由大语言模型（LLM）驱动、使用超级智能（SI）agent 把攻击性网络活动各阶段自动化的攻击框架”，并称截至 2026 年 11 月，CISA“已在美国观察到并应对了多起涉及 AOF 的事件”，涉及联邦文职机构、SLTT 政府和关键基础设施组织。

**它要求防御方做什么。** CISA 的立场是，AOF“不改变网络威胁行为者使用的战术、技术和程序（TTP），也不改变他们所针对的漏洞”，但会增加被攻击组织的数量和攻击路径的多样性。它敦促各组织立即：减少面向互联网的资产；及时打补丁并优先处理风险最高的漏洞（并提到第 26-04 号约束性操作指令）；采用抗钓鱼的多因素认证并淘汰旧式认证；落实最小权限，包括对面向公众的设备和服务主体；做网络分段；集中并保护日志；监控大流量突发活动、被禁用的安全工具和异常外联流量；并针对 AOF 事件演练响应手册、遏制授权和取证采集。它把读者指向 FBI 关于 ARTEX 的 Flash 通报、加拿大网络安全中心和英国 NCSC 的通报，以及 Google 和 Microsoft 关于 ARTEX 等框架的研究。加拿大网络安全中心参与了这份通报。

**没有公布的部分。** 通报没有给出事件数量，没有点名受影响的机构或公司，没有公布指标，也没有说明 CISA 如何认定使用了 AOF、这些活动的自主程度如何。据 The Record，CISA 一名发言人拒绝透露有多少联邦机构受影响；据 The Register，CISA 拒绝说明它如何应对以及攻击者是谁。媒体报道曾把近期多个美国机构以及 College Board 的入侵与这类框架联系起来（CyberScoop、BleepingComputer），但 CISA 通报没有点名它们，因此本条不把它们算作这次通报的内容。

**背景。** 这份通报紧随瑞士、意大利、德国、加拿大和英国在同两周内发出的国家级警告，CyberScoop 和 BleepingComputer 将其一并报道。各媒体对发布当天是星期几说法不一（BleepingComputer 和 The Register 说星期一，The Record 和 CyberScoop 说星期二）；CISA 自己标注的发布日期是 2026 年 11 月 30 日。

**更新（2026 年 12 月 7 日）——FBI 的 FLASH 与 PSA。** FBI 发布了两份相关文件。**FLASH-20261113-001**（2026 年 11 月 13 日，TLP:CLEAR）《ARTEX 自主渗透测试框架威胁概述》，就是 CISA 通报所指的 FBI ARTEX Flash。它称，至少自 2026 年 8 月起，多类恶意行为者已用 ARTEX 攻击全球各地的组织，行业包括金融服务、政府、科技、国防、半导体、能源、医疗、制造、电信和法律，部分入侵从最初锁定目标到拿到特权访问不到三小时。它所举的例子都来自已公开的厂商报告：约 6.7 万人的个人信息从韩国金融机构外泄；ConnectWise Cloud Backup 供应链攻陷中，对超过 2,250 个下游租户的登录尝试；它还引用截至 11 月初超过 1,600 个公开暴露的 ARTEX 控制台（BleepingComputer 于 11 月 15 日报道了这份 Flash）。**2026 年 12 月 5 日**，FBI 又发布公共服务公告 **I-120526-PSA**《网络行为者利用"超级智能"自动化攻击美国政府与私营部门》，要求与 Flash 一并阅读。它把警告从 ARTEX 扩大到一般的"SI 赋能"框架（"SI"即 super intelligence，"超级智能"，是 FBI 的用语）：它称，至少自 2026 年 10 月起，恶意行为者开展的此类战役"针对全球多个关键基础设施行业的组织，包括政府和执法部门"。PSA 列出了行为特征（突发的侦察流量、快速连续查询 API、几秒内创建账号、User-Agent 或文件名中出现"artex"字样，例如"artex-auth-pentest"）、102 个需先核实再封堵的 IP 地址，以及与 CISA 建议重叠的加固措施。The Hacker News 指出，PSA 没有点名受害方，也没有给出事件数量；Cyber Security News 同样未点名任何受害组织。FBI 的文件把执法部门加入了被点名的行业，并佐证了 CISA 所述的态势，但没有为本记录增加美国受害方或影响数字，因此本记录的定级不变。

**更新（2026 年 12 月 1 日）——FBI 的 Countershift 行动。** 11 月 30 日（星期一），FBI 启动了 Countershift：一项为期 90 天的全国网络防御与韧性行动，延续其此前的 Operation Winter SHIELD（CyberScoop 与 Cybersecurity Dive，均为 12 月 1 日）。FBI 的行动页面列出了威胁形势中的六种“转变”，每种对应一项应对措施；第一种是“攻击者使用自动化工具更快地侵入网络”，对应“以机器速度防御”，其余几种涉及被盗的机器身份凭据、被篡改的软件更新、各组织把超级智能（SI）工具接入系统的速度快过为其加装安全控制、在招聘和账户找回中冒充身份，以及让恢复系统失效的攻击或中断。CyberScoop 报道称，这项行动是继 FBI 的 ARTEX 警告之后推出的，并援引 FBI 的 Brett Leatherman 的话说，使用 ARTEX 的攻击者从锁定一个组织到取得特权访问用时不到三小时；行动呼吁怀疑遭入侵的组织联系当地 FBI 外勤办公室或通过 ic3.gov 报告。Countershift 属于指导与宣传：它没有点名受害方，也没有给出事件数量，因此本条目的分级不变。

**如何定级。** `incident`：一个国家级网络安全机构称已应对针对美国真实组织（包括联邦机构和关键基础设施）的、由 AOF 支撑的真实事件。`WEAPON`：攻击者有意把 agent 框架当作工具。`real_harm: true`：CISA 描述的是它已应对的事件，而不是尝试或测试。评 `medium` 而非 `high`：公开信息只是一份汇总性陈述，没有数量、没有点名受害方、没有说明影响，也没有指标。`confidence: A` 针对的是 CISA 通报本身作为该说法的一手来源；“AI 归因”缺乏公开依据这一点照实写明，没有强行消解。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | CISA 通报：防御对 agentic 攻击框架的恶意使用（2026-11-30） | <https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks> |
| 2 | The Record（Recorded Future News） | <https://therecord.media/cisa-says-numerous-attacks-on-govs-artex-cairn-aofs> |
| 3 | BleepingComputer | <https://www.bleepingcomputer.com/news/security/cisa-warns-of-hackers-using-ai-tools-to-target-federal-agencies/> |
| 4 | CyberScoop | <https://cyberscoop.com/cisa-guide-agentic-offensive-frameworks-ai-cyberattacks/> |
| 5 | FBI FLASH-20261113-001：ARTEX 自主渗透测试框架威胁概述（2026-11-13） | <https://www.ic3.gov/CSA/2026/261113.pdf> |
| 6 | FBI / IC3 公共服务公告 I-120526-PSA：网络行为者利用"超级智能"自动化攻击美国政府与私营部门（2026-12-05） | <https://www.ic3.gov/PSA/2026/PSA261205> |
| 7 | BleepingComputer：FBI 警告 ARTEX AI 黑客工具正驱动全球网络攻击（2026-11-15） | <https://www.bleepingcomputer.com/news/security/fbi-warns-artex-ai-hacking-tool-is-powering-global-cyberattacks/> |
| 8 | The Hacker News：FBI 警告黑客正用自主 AI 攻击政府与关键基础设施（2026-12-05） | <https://thehackernews.com/2026/12/fbi-warns-hackers-are-using-autonomous.html> |
| 9 | Cyber Security News（Guru Baran）：FBI 警告黑客用 ARTEX AI 自动化攻击美国政府与企业（2026-12-06） | <https://cybersecuritynews.com/fbi-warns-artex-automated-cyberattacks/> |
| 10 | FBI：Countershift 全国网络防御与韧性行动（行动页面，经 Wayback Machine 读取） | <https://www.fbi.gov/investigate/cyber/countershift> |
| 11 | CyberScoop：FBI 的 Countershift 网络行动（2026-12-01） | <https://cyberscoop.com/fbi-countershift-cyber-campaign-artex-ai/> |
| 12 | Cybersecurity Dive（2026-12-01） | <https://www.cybersecuritydive.com/news/fbi-countershift-program-surge-ai-enabled-attacks/> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-11-30`（原始：2026-11-30 CISA 通报发布日期；事件为“截至 2026 年 11 月”观察到，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) |
| 评级 | **中** `medium` |
| 可信度 | **A**——CISA 自己的通报是一手来源；The Record、BleepingComputer 与 CyberScoop 据此报道；公开文本没有点名受害方，也没有数量和指标 |
| 真实伤害 | 有——CISA 称已在美国联邦文职机构、SLTT 政府和关键基础设施组织中观察到并应对了多起事件；未给出影响细节 |
| AI 参与 | 已确认 `confirmed`——由 CISA 断言，它没有解释如何判断使用了 AOF，也没有说明这些活动的自主程度 |
| 地区 | [美国](../../../../regions/us.md) |
| 档案 ID | `2026-11-30-cisa-agentic-offensive-frameworks-us-incidents` |

<sub>**分类理由：** 国家级网络安全机构确认针对美国真实组织的真实事件，攻击者有意使用 agent 框架（`WEAPON`），故为 `incident`、`real_harm: true`。评 `medium`：尽管涉及联邦机构和关键基础设施，但这是没有数量、没有点名受害方、没有说明影响和指标的汇总性陈述。`confidence: A` 针对该机构的通报本身；AI 归因缺乏公开依据，已标注而未强行消解。 分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-11-24` [瑞士 NCSC 确认首批成功的 AI agent 网络攻击，包括针对关键基础设施运营方的攻击](2026-11-24-swiss-ncsc-first-ai-agent-attacks.md)<br>  <sub>一周前另一家国家级 CERT 的同类声明，点名 ARTEX 与 CyberStrikeAI</sub>
- `2026-10-15` [印度 CERT-In 发布关键通报：AI agent 触达印度组织的生产系统](../2026-10/2026-10-15-cert-in-ai-agents-attack-vectors.md)<br>  <sub>更早的一份国家级 CERT 通报：AI agent 触达生产系统</sub>
- `2026-11-12` [Unit 42：CL-STA-1238 用 Cairn 对至少 19 家机构自主执行 25 次行动，攻破其中 10 家](2026-11-12-unit42-cl-sta-1238-cairn-campaign.md)<br>  <sub>厂商记录的 Cairn 真实使用案例，Cairn 是 CISA 点名的框架之一</sub>
- `2026-12-01` [Microsoft 将一起 ISP Linux 入侵关联到 CyberStrikeAI 控制台](../2026-12/2026-12-01-microsoft-cyberstrikeai-isp-linux-intrusion.md)<br>  <sub>次日公布的、另一个被点名框架的单个案例</sub>

---

[← English original](../../../2026-11/2026-11-30-cisa-agentic-offensive-frameworks-us-incidents.md) · [2026-11 index](../../../2026-11/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
