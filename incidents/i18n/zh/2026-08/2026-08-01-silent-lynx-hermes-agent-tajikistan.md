---
id: 2026-08-01-silent-lynx-hermes-agent-tajikistan
lang: zh
source: incidents/2026-08/2026-08-01-silent-lynx-hermes-agent-tajikistan.md
title: "CloudSEK 称 Silent Lynx 的一名操作者用运行 DeepSeek 的 Hermes Agent 对中亚政府进行间谍活动；其暴露的服务器上有 2000 多份涉塔吉克斯坦国防部的文件，以及对该国铁路网络的域级访问记录"
summary: |
  **2026 年 11 月 11 日，安全公司 CloudSEK 报告称，间谍组织 Silent Lynx 的一名操作者把针对中亚政府的大量工作交给开源 AI agent Hermes 完成，主要使用 DeepSeek 模型；证据来自该操作者未设防护、暴露在外的一台服务器。** CloudSEK 说，这个 agent 负责侦察、收集和清理日志，破坏性命令事先已获批准，并通过 Telegram 接收俄语指令。从 8 月中旬到至少 10 月 10 日，操作者对塔吉克斯坦国家铁路网络保有域级访问权限。操作者还用一名铁路员工的账号登录政府公文平台，收集了 2000 多份发往或经由国防部的不重复文件。乌兹别克斯坦“智慧林业”（Smart Forestry）平台的一台服务器也被入侵到可执行命令的程度，但未取得 root 权限。CloudSEK 以高置信度认定服务器属于 Silent Lynx 的操作者，以中等置信度认为其与哈萨克斯坦有关；没有证据表明受政府指使。报告没有说明 agent 完成了入侵工作的多大部分。全部证据都来自 CloudSEK，本条读到的来源中没有受影响机构予以证实。
---

# CloudSEK 称 Silent Lynx 的一名操作者用运行 DeepSeek 的 Hermes Agent 对中亚政府进行间谍活动；其暴露的服务器上有 2000 多份涉塔吉克斯坦国防部的文件，以及对该国铁路网络的域级访问记录

<sub>A Silent Lynx operator used a Hermes Agent running on DeepSeek to spy on Central Asian governments, CloudSEK reports; its exposed server held more than 2,000 Tajik defence-related documents and records of domain-level access to Tajikistan's railway</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: B](https://img.shields.io/badge/confidence-B-2359A8?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-8F6A3C?style=flat-square)

## 概要

**2026 年 11 月 11 日，安全公司 CloudSEK 报告称，间谍组织 Silent Lynx 的一名操作者把针对中亚政府的大量工作交给开源 AI agent Hermes 完成，主要使用 DeepSeek 模型；证据来自该操作者未设防护、暴露在外的一台服务器。** CloudSEK 说，这个 agent 负责侦察、收集和清理日志，破坏性命令事先已获批准，并通过 Telegram 接收俄语指令。从 8 月中旬到至少 10 月 10 日，操作者对塔吉克斯坦国家铁路网络保有域级访问权限。操作者还用一名铁路员工的账号登录政府公文平台，收集了 2000 多份发往或经由国防部的不重复文件。乌兹别克斯坦“智慧林业”（Smart Forestry）平台的一台服务器也被入侵到可执行命令的程度，但未取得 root 权限。CloudSEK 以高置信度认定服务器属于 Silent Lynx 的操作者，以中等置信度认为其与哈萨克斯坦有关；没有证据表明受政府指使。报告没有说明 agent 完成了入侵工作的多大部分。全部证据都来自 CloudSEK，本条读到的来源中没有受影响机构予以证实。

## 攻击链

```mermaid
flowchart LR
    A["操作者用俄语经 Telegram<br/>向 Hermes agent 下达任务；<br/>主要使用 DeepSeek 模型"]:::entry
    B["取得塔吉克斯坦铁路网络的<br/>域级访问权限，<br/>并导出凭证"]:::step
    C["用一名铁路员工的账号<br/>登录政府公文平台"]:::step
    D["2000 多份发往或经由国防部的<br/>文件存于操作者的服务器"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**证据从何而来。** CloudSEK 发现一台服务器上有一个开放目录，里面既有操作者的工具和窃得的数据，也有 agent 自己的文件：对话、记忆、人设和日志。记录涵盖 2026 年 4 月至 10 月。

**agent 做了什么。** 操作者安装 Hermes 并将其命名为“Strix”，人设是一名“精英进攻性安全专家”。有记录的工作大多由 DeepSeek V4.1 Flash 完成，并行的子 agent 使用 Gemini 2.5 Flash，两者都经由 OpenRouter 调用。SQL DROP 和某些 shell 命令无需确认即可执行，连续失败后停止的机制也被关闭。操作者与 agent 的 Telegram 会话可追溯到 8 月中旬。一份交接文件说明了公文平台的登录流程，让 agent 可以在操作者不在场时继续收集。10 月初，agent 删除消息、粉碎 shell 历史并把登录记录清零，却漏掉了这个暴露的目录。The Times of Central Asia 引述 CloudSEK 对路透社的说法：攻击者告诉 Hermes 要做什么，由 Hermes 策划攻击、编写规则、执行、做笔记并撰写报告。路透社原文未能打开。

**塔吉克斯坦被取走了什么。** 在铁路网络中，操作者取得多台服务器的管理员权限，导出了包含 Administrator 和 krbtgt 的凭证，并复制了报告和往来信函。那名员工在公文平台上只有普通用户角色，但操作者的笔记提到，平台对单份文件的权限检查很弱。收集到的内容包括飞行许可申请、人员调动、采购文件和护照扫描件，还有较少量标注为国民卫队和国家安全委员会的文件，以及一份涵盖一百多个政府机构的名录。

**其他目标。** 在乌兹别克斯坦，操作者在“智慧林业”GeoServer 所在主机上取得命令执行能力，并完全控制其数据库；`sudo` 和 Docker 访问均被拒绝。针对土库曼斯坦的诱饵文件在 10 月制作并测试，没有已知受害者。agent 的记忆还提到亚美尼亚政府网络过滤了操作者的流量，以及 10 月对巴基斯坦外交部和国家电信运营商的一次“engagement”，Web 应用防火墙在其中多次封禁操作者。报告没有说这些目标遭到入侵。

**归因。** CloudSEK 依据代码特征和编译路径，以高置信度认定该目录属于 Silent Lynx 的操作者；其归因一节则写明对工具为高置信度，对入侵集合为“中高”置信度。它以中等置信度认为存在“哈萨克斯坦关联”，理由是工作语言为俄语，以及测试流量来自 Kazakhtelecom 的住宅线路。The Record 指出，这些发现并不能证明与哈萨克斯坦政府有联系。

**局限。** 技术证据只有 CloudSEK 一个来源。Kursiv 未能独立核实报告，并称哈、塔两国官员没有立即回应路透社。更早的一条隧道出现在 4 月至 5 月，早于有日期可查的 Telegram 会话，因此不能把全部活动都算在 agent 头上。

**如何分级。** `WEAPON`：怀有敌意的操作者把 agent 当作工具。`EXFIL` 和 `CRED`：文件和导出的凭证都在操作者的服务器上。`ai_involvement: confirmed` 依据的是找回的 agent 配置和日志。评 `high` 而非 `critical`：受影响的是政府和铁路系统，但只有一家厂商的说法，没有受害方证实，agent 所占的份额也不清楚。`date` 取 8 月 1 日、精度 `month`，因为来源只说“8 月中旬”。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | CloudSEK：Off the Rails: Inside an Exposed Silent Lynx Server（2026-11-11，英文） | <https://www.cloudsek.com/blog/off-the-rails-inside-an-exposed-silent-lynx-server> |
| 2 | The Record：与哈萨克斯坦有关的黑客用 AI agent 对中亚政府进行间谍活动（2026-11-12，英文） | <https://therecord.media/kazakhstan-hackers-central-asia> |
| 3 | The Times of Central Asia：含 CloudSEK 向路透社说明 agent 所做工作的内容（2026-11-12，英文） | <https://timesca.com/kazakhstan-linked-hackers-ai-tajikistan-security-documents/> |
| 4 | Kursiv Uzbekistan：未能独立核实报告，哈、塔两国官员未即时回应（2026-11-12，英文） | <https://uz.kursiv.media/en/2026-11-12/tajikistan-ai-defence-ministry-hack/> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-08-01` → `2026-10-10`（原始：2026 年 8 月中旬至至少 2026-10-10（CloudSEK：铁路网络访问以及操作者与 agent 的 Telegram 会话都始于 8 月中旬；没有确切起始日，因此取当月 1 日）；暴露目录涵盖 2026 年 4 月至 10 月；CloudSEK 报告 2026-11-11，精度 `month`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) · [`EXFIL`](../../../../taxonomy/types.md#exfil) · [`CRED`](../../../../taxonomy/types.md#cred) |
| 评级 | **高** `high` |
| 可信度 | **B**——一家安全公司对操作者自己服务器的分析，含可核对的技术细节；The Record、The Times of Central Asia 和 Kursiv 据此报道 |
| 真实伤害 | 有——据 CloudSEK，操作者的服务器上有政府文件和凭证，铁路与林业系统被访问；本条读到的来源中没有受害方予以证实 |
| AI 参与 | 已证实 `confirmed`——CloudSEK 找回了 agent 的配置、记忆和对话；没有说明 agent 在入侵中所占的份额 |
| 地区 | 塔吉克斯坦 · 乌兹别克斯坦 |
| 档案 ID | `2026-08-01-silent-lynx-hermes-agent-tajikistan` |

<sub>**分类理由：** 一名间谍活动操作者有意把 agent 当作攻击工具（`WEAPON`），同一台服务器上有窃得的政府文件（`EXFIL`）和导出的凭证（`CRED`），故为 `incident`，`real_harm: true`。评 `high`：涉及敏感的国家文件和国家铁路，但只有一家厂商的说法，没有受害方证实。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-07-30` [Hermes Agent 无人值守模式攻击泰国财政部](../2026-07/2026-07-30-hermes-agent-thailand-finance-ministry.md)<br>  <sub>几周前另一起用 Hermes agent 攻击政府目标的事件</sub>
- `2026-08-17` [Storm-3358 用一个 Hermes Agent（“LOLA”）包办了对贷款机构和支付公司几乎全部的动手入侵；该团伙自己的日志声称在印度、尼日利亚和印度尼西亚发起了数百笔欺诈性付款，均未经受害方核实](2026-08-17-storm-3358-lola-hermes-agent-lender-payouts.md)<br>  <sub>同一 agent 框架用于犯罪活动，同样以操作者自己的文件为证</sub>
- `2026-07-30` [Hunt.io：暴露的攻击者服务器显示，AI agent 正按名单逐一处理 130 家美欧航空航天与国防机构；多数只是瞄准，但操作者的报告称拿到了 138 台 Artifactory 服务器的管理员权限](../2026-07/2026-07-30-hunt-io-ai-agents-aerospace-defense-suppliers.md)<br>  <sub>暴露的攻击者服务器显示 agent 正处理国防相关目标</sub>

---

[← English original](../../../2026-08/2026-08-01-silent-lynx-hermes-agent-tajikistan.md) · [2026-08 index](../../../2026-08/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
