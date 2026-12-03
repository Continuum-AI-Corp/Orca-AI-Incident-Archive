---
id: 2026-09-10-3am-ransomware-uk-school-agentic-loop
lang: zh
source: incidents/2026-09/2026-09-10-3am-ransomware-uk-school-agentic-loop.md
title: "Bitdefender：3AM 勒索软件附属方攻击英国一处学校体系，入侵呈“混合”形态，重试行为像 agentic loop"
summary: |
  **2026 年 11 月 3 日，Bitdefender 发布了对一起入侵的调查：一个 3AM（ThreeAM）勒索软件附属方在 2026 年 9 月 10 日至 19 日间入侵了英国的一处学校体系。Bitdefender 称之为“混合”行动：有些环节显示是人在键盘前操作，另一些环节则“表现得像 agentic loop”，即由语言模型读取每次结果、换用不同命令重试。** 该附属方窃取了三台 Veeam 备份服务器上存储的凭证，用改名后的 Mimikatz 导出 Windows 凭证，创建了两个后门域管理员账户，把财务共享中的 40 个文件暂存到注册表值里，再以 HTTP POST 发往其命令与控制端点；它在三个原本相互独立的 Active Directory 域之间建立双向信任，把后门账户的访问权限推送到约 40 台机器，并在移除终端防护的尝试被拦截后，于 9 月 19 日加密了约 37 台机器。Bitdefender 对自己的结论分别定了强度：“由语言模型生成命令”——“有力支持”；“由 agentic loop 选择每一步行动”——“表现得像”，但不能排除是有人把输出复制进聊天窗口；“无人参与”——“没有依据”。它无法访问攻击者的机器，说不出用的是哪个模型。初始入侵方式不明，受害学校未具名。因此 AI 参与记为 `unverified`。
---

# Bitdefender：3AM 勒索软件附属方攻击英国一处学校体系，入侵呈“混合”形态，重试行为像 agentic loop

<sub>Bitdefender: a 3AM ransomware affiliate hit a UK school estate in a "hybrid" intrusion whose retries behaved like an agentic loop</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: B](https://img.shields.io/badge/confidence-B-2359A8?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

> [!WARNING]
> **AI 参与未经证实。** Bitdefender 是从攻击者命令的内容和节奏推断有语言模型和 agentic loop 参与；它无法访问攻击者的机器，说不出是哪个模型，承认“不能排除”是有人把输出粘贴进聊天窗口，并把“无人参与”这一说法评为“没有依据”。勒索入侵本身有记录；AI 的作用是单一厂商对一个未具名受害方所作的解读。因此记为 `ai_involvement: unverified`，可信度 `B`。

## 概要

**2026 年 11 月 3 日，Bitdefender 发布了对一起入侵的调查：一个 3AM（ThreeAM）勒索软件附属方在 2026 年 9 月 10 日至 19 日间入侵了英国的一处学校体系。Bitdefender 称之为“混合”行动：有些环节显示是人在键盘前操作，另一些环节则“表现得像 agentic loop”，即由语言模型读取每次结果、换用不同命令重试。** 该附属方窃取了三台 Veeam 备份服务器上存储的凭证，用改名后的 Mimikatz 导出 Windows 凭证，创建了两个后门域管理员账户，把财务共享中的 40 个文件暂存到注册表值里，再以 HTTP POST 发往其命令与控制端点；它在三个原本相互独立的 Active Directory 域之间建立双向信任，把后门账户的访问权限推送到约 40 台机器，并在移除终端防护的尝试被拦截后，于 9 月 19 日加密了约 37 台机器。Bitdefender 对自己的结论分别定了强度：“由语言模型生成命令”——“有力支持”；“由 agentic loop 选择每一步行动”——“表现得像”，但不能排除是有人把输出复制进聊天窗口；“无人参与”——“没有依据”。它无法访问攻击者的机器，说不出用的是哪个模型。初始入侵方式不明，受害学校未具名。因此 AI 参与记为 `unverified`。

## 攻击链

```mermaid
flowchart LR
    A["3AM 附属方进入英国一处学校体系<br/>（初始入侵方式不明）"]:::entry
    B["9 月 10-14 日：窃取 Veeam 备份凭证；<br/>Mimikatz；建两个后门域管理员"]:::step
    C["9 月 15-18 日：40 个财务文件经注册表暂存<br/>并 POST 到 C2；三个域之间建双向信任；<br/>权限推送到约 40 台机器"]:::step
    D["9 月 19 日：移除 EDR 被拦截；<br/>约 37 台机器被加密"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**受害方与攻击者。** Bitdefender 称目标是英国的一处学校体系（其标题写的是“欧洲学校”），机器清单上有 47 套系统，其中约 21 台是服务器，包括 8 台域控制器，分属几个原本互不相连的 Active Directory 域。它根据加密器版本及其命令行模式，把这次入侵归于 3AM（ThreeAM）勒索软件即服务行动的一个附属方，并称该归属已确认。初始入侵方式不明；更早的两起事件（2026 年 1 月 23 日四台机器启用了 Restricted Admin 模式，2026 年 6 月 5 日有一次手工输入的交互式会话）可能相关，也可能无关。

**据 Bitdefender 的入侵经过。** 9 月 10-11 日：一份改过的公开脚本 Veeam-Get-Creds.ps1 读取并解密了三台 Veeam 备份服务器上存储的凭证，一台终端服务器上的 Chrome Login Data 被复制。9 月 12-13 日：测试连通性，下载 Mimikatz，枚举域信任，在 SYSVOL 里搜索其他学校的名称和子网。9 月 14 日：导出 SECURITY 和 SYSTEM 注册表配置单元，运行改名为 sysmon64.exe 的 Mimikatz，尝试转储 LSASS，并创建了两个名为 `library` 和 `svc_bkpmon` 的后门域管理员账户。9 月 15 日：财务共享中的 40 个文件被暂存到注册表值中，再被复制、压缩，以 HTTP POST 发到一台未纳管主机上的 `rcv.aspx`，这台主机充当攻击者的命令与控制端点。9 月 18 日约 15:39 至 18:37（UTC）：用 netdom 和 dnscmd 在三个域之间建立双向信任，并把后门账户的访问权限推送到约 40 台机器；从那台未纳管主机可达的机器约有 50 台。9 月 19 日：针对 Sophos 和 Bitdefender 代理的移除脚本被防篡改机制拦截，系统状态备份被删除，基于 Rust 的 3AM 加密器加密了约 37 台机器。

**Bitdefender 为何怀疑有模型参与。** 它列举了带有“模型惯常痕迹”的命令：对 Veeam REST 接口的调用用了 9392 端口和 Basic 认证，而厂商文档写的是 9419 端口和 OAuth2；Windows 命令行里出现 Unix 风格的转义序列和 `2>/dev/null`；脚本按编号反复修订；一条单行命令里有分隔符错误。在节奏上，9 月 13 日一条 PowerShell 命令在 41 秒后原样重跑，再过 49 秒改了一处，再过 47 秒放弃 PowerShell 改用 wmic；不论改动大小，重试都每隔 40 到 100 秒出现一次，而任务之间的间隔是几分钟。Bitdefender 把这解读为由人选择任务、由模型处理重试，但也说一个规划新任务耗时更长的模型看起来也会类似。它把自己的结论分成三档：命令由模型生成——“有力支持”；由 agentic loop 驱动——“表现得像”；无人参与——“没有依据”。它称这只是一例，“是个案，不是趋势”，也是它在欧洲记录到的首例此类事件。

**报道中的出入。** Infosecurity Magazine 把建立域信任的时间写成 9 月 19 日；Bitdefender 自己的时间线是 9 月 18 日，本条采用后者。各媒体分别引用 47 套系统（机器清单）和约 50 台机器（从未纳管主机可达）；两个数字都出自 Bitdefender 的报告，指的是不同的东西。

**如何定级。** `incident`：一起真实的勒索软件入侵，受害方机器被加密，由 Bitdefender 调查。`WEAPON`：Bitdefender 报告攻击者的实际操作部分由语言模型驱动。`CRED`：备份服务器凭证、Windows 凭证转储和后门域管理员账户是这次攻击的核心。`EXFIL`：40 个财务共享文件被发往攻击者的命令与控制端点。`real_harm: true`：约 37 台机器被加密，备份被删除。评 `high` 而非 `critical`：只涉及一处学校体系。`confidence: B`：单一厂商对一个未具名受害方的研究博客，没有受害方或主管机关的确认，但技术证据详细，独立报道一致。`ai_involvement: unverified`，见上方警告。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | Bitdefender：3AM 袭击欧洲学校：一起混合式 AI 勒索攻击，一半是人，一半是 agentic loop（2026-11-03） | <https://www.bitdefender.com/en-us/blog/businessinsights/3am-ransomware-hybrid-ai-attack> |
| 2 | BleepingComputer（2026-11-03） | <https://www.bleepingcomputer.com/news/security/uk-school-estate-hit-by-3am-ransomware-in-suspected-ai-assisted-attack/> |
| 3 | Hackread（2026-11-03） | <https://hackread.com/3am-ransomware-uk-school-systems-ai-attack/> |
| 4 | Infosecurity Magazine（2026-11-04） | <https://www.infosecurity-magazine.com/news/3am-ransomware-hybrid-ai-uk-school/> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-09-10` → `2026-09-19`（原始：9 月首个有记录的活动至加密；Bitdefender 于 2026-11-03 披露，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) [`CRED`](../../../../taxonomy/types.md#cred) [`EXFIL`](../../../../taxonomy/types.md#exfil) |
| 评级 | **高** `high` |
| 可信度 | **B**——单一厂商对未具名受害方的研究，附详细命令日志；BleepingComputer、Hackread 与 Infosecurity Magazine 据此报道 |
| 真实伤害 | 有——约 37 台机器被加密，系统状态备份被删除，40 个财务共享文件被发给攻击者 |
| AI 参与 | 未经证实 `unverified`——Bitdefender 从命令内容和节奏推断有模型和 agentic loop；它把“无人参与”评为没有依据，也说不出是哪个模型 |
| 地区 | [英国](../../../../regions/uk.md) |
| 档案 ID | `2026-09-10-3am-ransomware-uk-school-agentic-loop` |

<sub>**分类理由：** 一起真实的勒索软件入侵，机器被加密、凭证被窃、财务文件被暂存外发（`CRED` + `EXFIL`），厂商把其中的实际操作部分归因于语言模型（`WEAPON`），故为 `incident`、`real_harm: true`。只涉及一处学校体系，评 `high`。`confidence: B` 与 `ai_involvement: unverified`，因为 AI 的作用是单一厂商的行为推断，厂商自己也评为未达证明程度。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-11-02` [CyberStrikeAI 实战：LLM 编排的入侵在拉美与非洲教育目标处拿下域管理员](../2026-11/2026-11-02-cyberstrikeai-education-latam-africa.md)<br>  <sub>另一起在 LLM 帮助下拿下域管理员的教育行业入侵</sub>
- `2026-11-04` ["BOSSAI"：Acronis 记录一名单人操作者的 12-agent AI 攻击网，攻破三国的应急/急救服务](../2026-11/2026-11-04-bossai-ai-attack-mesh-taiwan-emergency.md)<br>  <sub>另一份厂商还原的“人类操作者 + AI agent”攻击</sub>
- `2026-11-05` ["自动驾驶式黑客"：Check Point 从缴获的操作者控制台还原 ARTEX 网络犯罪战役](../2026-11/2026-11-05-artex-hacking-on-autopilot-cybercrime.md)<br>  <sub>从缴获控制台记录的网络犯罪分子使用 agentic 框架的情况</sub>

---

[← English original](../../../2026-09/2026-09-10-3am-ransomware-uk-school-agentic-loop.md) · [2026-09 index](../../../2026-09/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
