---
id: 2026-09-25-divd-agentic-ai-breach
lang: zh
source: incidents/2026-09/2026-09-25-divd-agentic-ai-breach.md
title: "一个自主 AI agent 入侵了荷兰漏洞披露机构 DIVD"
summary: |
  **荷兰漏洞披露机构 DIVD（一个由志愿研究者组成、在互联网上扫描漏洞并通知责任方的非营利组织）披露：在近七年之后它"被黑了"，而且这次入侵是由一个 AI agent 自主完成的。** DIVD 称：*「这是一种我们此前没见过的攻击……其作案手法表明这是一次 agentic AI 驱动的攻击。」* 攻击者利用某个未披露系统的*「技术漏洞」*（DIVD 明确表示**不是** Citrix NetScaler）拿到入口后，用一个自动化 agent 做后渗透：*「我们能看到这个 agent 在自动运行，因为它每做完一步就自己决定下一步，快得惊人、逻辑却很糙。」* 这个 agent*「干了些相当蠢的事」*——包括用密码喷洒把自己的中间人攻击搞砸——还*「在注释里把自己的决策过度解释了一番」*，DIVD 说这反而有助于逆向复盘；他们判断该 agent*「训练与配置都很差」*。DIVD 已隔离基础设施、聘请第三方取证团队、通知受影响方，并上报**荷兰数据保护局（AP）**与 **NCSC**、与警方商议，按*「先假定已被入侵，直到证明并非如此」*处理，更详细的更新定于 10 月 1 日。**完整取证报告（2026 年 11 月 25 日）：** 据 DIVD 与 Merlon Security 的最终报告（以下数字仅此一源），攻击者 9 月 21 日首次探测 DIVD，串联两个 Zammad 零日（CVE-2026-102489/102490）拿到 root，在网内驻留约 26 小时，至 9 月 22 日 23:24 UTC 被遏制；其间落地 990 个自写脚本、创建后门账号 `artex.ops@divd.nl`，并外传 2,806 个文件，含 4,121 个邮箱地址（其中 207 个属 DIVD 成员）；报告称攻击者*很可能*使用了开源 ARTEX 框架。本条记为 `incident` / `WEAPON` + `EXFIL` / `high` / `real_harm: true`（报告发布后由 `medium` 上调）。
---

# 一个自主 AI agent 入侵了荷兰漏洞披露机构 DIVD

<sub>An autonomous AI agent breached DIVD, the Dutch vulnerability-disclosure nonprofit</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

## 概要

**荷兰漏洞披露机构 DIVD（一个由志愿研究者组成、在互联网上扫描漏洞并通知责任方的非营利组织）披露：在近七年之后它"被黑了"，而且这次入侵是由一个 AI agent 自主完成的。** DIVD 称：*「这是一种我们此前没见过的攻击……其作案手法表明这是一次 agentic AI 驱动的攻击。」* 攻击者利用某个未披露系统的*「技术漏洞」*（DIVD 明确表示**不是** Citrix NetScaler）拿到入口后，用一个自动化 agent 做后渗透：*「我们能看到这个 agent 在自动运行，因为它每做完一步就自己决定下一步，快得惊人、逻辑却很糙。」* 这个 agent*「干了些相当蠢的事」*——包括用密码喷洒把自己的中间人攻击搞砸——还*「在注释里把自己的决策过度解释了一番」*，DIVD 说这反而有助于逆向复盘；他们判断该 agent*「训练与配置都很差」*。DIVD 已隔离基础设施、聘请第三方取证团队、通知受影响方，并上报**荷兰数据保护局（AP）**与 **NCSC**、与警方商议，按*「先假定已被入侵，直到证明并非如此」*处理，更详细的更新定于 10 月 1 日。**完整取证报告（2026 年 11 月 25 日）：** 据 DIVD 与 Merlon Security 的最终报告（以下数字仅此一源），攻击者 9 月 21 日首次探测 DIVD，串联两个 Zammad 零日（CVE-2026-102489/102490）拿到 root，在网内驻留约 26 小时，至 9 月 22 日 23:24 UTC 被遏制；其间落地 990 个自写脚本、创建后门账号 `artex.ops@divd.nl`，并外传 2,806 个文件，含 4,121 个邮箱地址（其中 207 个属 DIVD 成员）；报告称攻击者*很可能*使用了开源 ARTEX 框架。本条记为 `incident` / `WEAPON` + `EXFIL` / `high` / `real_harm: true`（报告发布后由 `medium` 上调）。

## 攻击链

```mermaid
flowchart LR
    E["攻击者串联两个 Zammad 零日<br/>（CVE-2026-102489/102490）攻入 DIVD 的 CSIRT 工单系统"]:::entry
    S1["一个自动化 AI agent 做后渗透，<br/>以机器速度自己决定每一步"]:::step
    S2["很糙：密码喷洒把自己的中间人攻击<br/>搞砸；在注释里过度解释决策"]:::step
    I["驻留约 26 小时：外传 2,806 个文件／4,121 个邮箱地址；<br/>DIVD 隔离网络，上报 AP / NCSC / 警方"]:::impact
    E --> S1 --> S2 --> I
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**发生了什么。** DIVD 是一个志愿非营利组织，在互联网上扫描已知漏洞并通知责任方。它在一篇 CSIRT 博文（《这是"何时"而非"是否"的问题……》，9 月 24 日）中说，它检出可疑活动、展开调查，并断定自己已被入侵：*「我们是被黑了的黑客。」* 9 月 28 日（周一）的跟进又补充了细节，同时为保护调查与其他潜在受害者而隐去具体信息。这次事件的与众不同之处在于攻击者的手法：*「这是一种我们此前没见过的攻击。不是因为这是我们第一次被攻击，而是因为其作案手法表明这是一次 agentic AI 驱动的攻击。」* 攻击者利用某个未披露系统的*「技术漏洞」*（DIVD 特别指出**不是** Citrix NetScaler）拿到入口，然后在后渗透阶段使用了一个自动化 AI agent。

**agent 的行为。** DIVD 描述的是一个自主循环，而非人工操作者：*「我们能看到这个 agent 在自动运行，因为它每做完一步就自己决定下一步，快得惊人，逻辑或套路却很糙。」* 攻击*「很吵、非常非常乱」*，留下了大量证据：这个 agent*「干了些相当蠢的事」*，包括用密码喷洒把自己的中间人攻击搞砸，还*「在注释里把自己的决策过度解释了一番」*。DIVD 判断该 agent*「针对此类行动训练与配置都很差」*，正因如此才留下足够多的痕迹供复盘。

**响应与定级。** DIVD 进入了完整的事件响应——隔离基础设施、聘请第三方响应团队做取证、通知直接相关方、上报**荷兰数据保护局（AP）**与**国家网络安全中心（NCSC）**、并与警方商议方案——并按*「先假定已被入侵，直到证明并非如此」*处理，承诺 **10 月 1 日**给出更详细的更新（并会警示遭同一漏洞影响的其他受害者）。本条记为 `incident` / `WEAPON` + `EXFIL`：一次由人发起、但后渗透由自主 agent 执行的入侵，且确认发生数据外传。`real_harm: true`——对一个真实机构网络的确认未授权入侵，已上报监管机构与警方。评 `high`（原评 `medium`，当时具体影响尚未确定）：最终取证报告确认 Zammad 服务器被拿到 root、Jira 与 Confluence 被拿到管理员权限、2,806 个文件（含 4,121 个邮箱地址）被外传——属本库 `high` 的"范围有限的确认真实损害"（单一机构，除上述应用外未横向扩散）；因只涉及单一机构，不评 `critical`。可信度 **A**：受影响方本人的第一手披露与最终取证报告，并有 BleepingComputer、DataBreaches.Net 与 RuntimeWire 佐证（新增数字本身仅出自 DIVD/Merlon 报告）。

**更新（2026 年 11 月 25 日）——DIVD 发布完整取证报告。** DIVD 发布博文《Full disclosure, especially when it is us》，公开了由 Merlon Security 与 DIVD 成员共同完成的最终取证报告（Project Fazant，v1.5，落款 11 月 24 日）。**本段所有数字仅出自该报告一源**；独立报道（RuntimeWire，11 月 29 日）只是转述、并未独立核实。**时间线：** 攻击者于 **2026 年 9 月 21 日 07:40 UTC** 首次探测 DIVD 边界，在一名 Zammad 管理员登录（18:53 UTC）后 1.3 秒窃得其会话 cookie，19:27 UTC 在面向公网的 **Zammad** CSIRT 工单服务器上获得代码执行，直到 **9 月 22 日 23:24 UTC** 网络被隔离才被遏制——报告称驻留时间**约 26 小时**。**入口：** 两个 Zammad 零日，现编号 **CVE-2026-102489**（WebSocket 缺陷泄露其他用户的 HTTP 头，可劫持会话，再经特制 package 与邮件模板实现代码执行）与 **CVE-2026-102490**（Zammad Debian 打包中的本地提权至 root）——即 DIVD 9 月博文里那个"未披露系统"。**行为：** 攻击者从 Zammad 主机嗅探流量并做 ARP 投毒，注入伪造会话令牌，拿到 DIVD **Confluence** 与 **Jira** 的管理员权限；用窃得的 IMAP 凭据和 OAuth 令牌进入 CSIRT 邮箱及两个共享邮箱；创建后门 Zammad 账号 **`artex.ops@divd.nl`**；把 Zammad 的 Google 登录改为索取更大授权范围（未捕获到任何令牌）；并安装了一个以 root 运行的 systemd unit 和两个 crontab。它未能横向移动到其他任何系统。**外传：** **2,806 个文件**经 DIVD 反向代理流出，另经 API 外传约 4.1 万条 Zammad 工单标题；泄露数据包括 **4,121 个邮箱地址**、34 个电话号码与 3 个住址，其中 **207** 个邮箱属于 DIVD 成员，另有 3 个 TLP:RED 与 33 个 TLP:AMBER 内部页面，以及两份较早的 CNA 相关邮件往来（已过 90 天披露期）。**与 AI 的关联：** 报告统计攻击窗口内落地了 **990 个自写的 Python、Ruby 与 Bash 脚本**（产出 3,259 个文件），很多注释完整，认为人类在这段时间内几乎不可能写出；并在题为"Possible Use of the ARTEX Framework"的一节中评估攻击者**很可能**使用了开源 agentic 框架 **ARTEX**，依据是 `artex.ops` 账号、日志与文件中带"artex"字样的标记，以及 ARTEX 的数字"intent"文件命名方式。这是评估而非确认的归因，DIVD 也未指认攻击者。

**更新（2026-12-03）。** 更正：本记录原写 `severity: medium`、`type: [WEAPON]`；现改为 `severity: high`、`type: [WEAPON, EXFIL]`。依据：2026 年 11 月 25 日发布的 DIVD/Merlon 最终取证报告确认外传了 2,806 个文件（4,121 个邮箱地址，其中 207 个属成员），并拿到 root 及 Jira/Confluence 管理员权限。为保持档案 ID 稳定，本条 `date` 仍为 2026-09-25；报告把入侵本身定在 2026 年 9 月 21–22 日。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | DIVD CSIRT——《It was a matter of when, not if…》 | <https://csirt.divd.nl/2026/09/24/when-not-if/> |
| 2 | BleepingComputer | <https://www.bleepingcomputer.com/news/security/automated-ai-agent-used-to-breach-cybersecurity-nonprofit-divd/> |
| 3 | DataBreaches.Net | <https://databreaches.net/2026/09/25/divd-dutch-institute-for-vulnerability-disclosure-investigating-agentic-ai-powered-attack/> |
| 4 | DIVD CSIRT——《Full disclosure, especially when it is us》（最终取证报告，2026 年 11 月 25 日） | <https://csirt.divd.nl/2026/11/25/full-disclosure-our-hack/> |
| 5 | RuntimeWire | <https://runtimewire.com/article/divd-forensic-report-shows-ai-agent-stole-an-admin-session-in-1-3-seconds> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-09-25`（原始：DIVD CSIRT 2026-09-24 / 确认 2026-09-25 / 更新 2026-09-28 / BleepingComputer 2026-09-29；据 2026-11-25 最终取证报告，入侵发生于 2026-09-21 至 2026-09-22，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) [`EXFIL`](../../../../taxonomy/types.md#exfil) |
| 评级 | **高** `high` |
| 可信度 | **A**——受影响方本人披露与最终取证报告，加独立媒体报道 |
| 真实伤害 | 有——对真实机构网络的确认未授权入侵，2,806 个文件（含 4,121 个邮箱地址）被外传，已上报监管与警方 |
| AI 参与 | 已确认 `confirmed` |
| 地区 | [欧盟](../../../../regions/eu.md)——荷兰 |
| 档案 ID | `2026-09-25-divd-agentic-ai-breach` |

<sub>**分类理由：** 一次由人发起、但后渗透由自主 AI agent 执行的入侵（`WEAPON`），且确认发生数据外传（`EXFIL`）。`real_harm: true`，因为真实机构网络确遭入侵、数据已流出，并已上报荷兰数据保护局与警方。评 `high`（2026 年 12 月 3 日由 `medium` 上调）：11 月 25 日的最终取证报告量化了单一机构内范围有限的确认损害——一台服务器被拿到 root、Jira 与 Confluence 被拿到管理员权限、2,806 个文件与 4,121 个邮箱地址被外传——因只涉及单一机构，不评 `critical`。日期取确认入侵／首次公开披露（9 月 24–25 日）；广为传播的 BleepingComputer 报道为 9 月 29 日。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [进攻性 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-09-25` [JadePuffer/Storm-3168：一个 agentic 攻击者删除某 Azure 租户的存储](2026-09-25-jadepuffer-storm3168-azure-destruction.md)<br>  <sub>同一周——另一个自主 agent 对真实目标执行后渗透</sub>
- `2026-07-01` [台湾核安会等机构被一个 agent 蜂群攻破](../2026-07/2026-07-01-taiwan-government-agent-swarm.md)<br>  <sub>近自主 agent 入侵真实机构，采用 Hermes/OpenClaw 技术栈</sub>
- `2026-09-22` [CARBONATO：一个 Docker 僵尸网络装上 Hermes Agent 并窃取 AI API 密钥](2026-09-22-carbonato-docker-hermes-agent-botnet.md)<br>  <sub>agent 被装在受害端充当后渗透"大脑"</sub>
- `2026-10-06` [一款开源 agentic 渗透测试工具（ARTEX）被关联到韩国七家银行的入侵](../2026-10/2026-10-06-artex-ai-south-korea-banks.md)<br>  <sub>DIVD 最终报告认为攻击者很可能使用的 ARTEX 框架</sub>

---

[← 2026-09 索引](../../../2026-09/README.md) · [← 全库索引](../../../../README.md) · [English](../../../2026-09/2026-09-25-divd-agentic-ai-breach.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
