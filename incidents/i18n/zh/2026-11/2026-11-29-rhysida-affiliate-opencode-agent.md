---
id: 2026-11-29-rhysida-affiliate-opencode-agent
lang: zh
source: incidents/2026-11/2026-11-29-rhysida-affiliate-opencode-agent.md
title: "CloudSEK：一名 Rhysida 勒索软件附属成员借 OpenCode AI agent 运行部分行动，用交接文件让 agent 会话断点续跑"
summary: |
  **2026 年 11 月 29 日，CloudSEK 发布调查：一名部署 Rhysida 品牌勒索软件的附属成员暴露了一台中转服务器，上面是操作者的整个工作环境——自研 C2 框架、批量利用工具、Rhysida 加密器构建版本、俄文操作笔记，以及从美国、欧洲、印度、巴西和印度尼西亚的组织窃取的数据。** CloudSEK 以高置信度评估操作者把开源 AI 编码 agent OpenCode 用作工作流程的一部分：俄文写成的“REENTRY PROMPT”交接文件，加上每个项目的任务、事实和进度文件，让每个新的 agent 会话都能从上一次停下的地方接着干；Metabase 交接文件把成批的网络分派给一个“ops-agent”，由人设定范围并批准敏感操作，例如验证偷来的凭据。操作者的记录显示，勒索软件已对教育和医疗机构部署或就位：在一家医疗机构，备份在加密前被删除；在一个学校网络，备份服务器和文件服务器都被加密。已确认的立足点来自没有多因素认证的泄露 VPN 凭据、一个默认管理员口令，以及一个未打补丁的 Metabase 漏洞 CVE-2026-72898，后者让攻击者拿到了多国业务数据库的管理员权限。CloudSEK 以高置信度把该操作者与 Rhysida 11 月在泄露站点上公布巴西米纳斯吉拉斯州法院（TJMG）一事联系起来，该法院已确认文件泄露。
---

# CloudSEK：一名 Rhysida 勒索软件附属成员借 OpenCode AI agent 运行部分行动，用交接文件让 agent 会话断点续跑

<sub>CloudSEK: a Rhysida ransomware affiliate ran parts of its operation through the OpenCode AI agent, with hand-over files that let agent sessions resume work</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

## 概要

**2026 年 11 月 29 日，CloudSEK 发布调查：一名部署 Rhysida 品牌勒索软件的附属成员暴露了一台中转服务器，上面是操作者的整个工作环境——自研 C2 框架、批量利用工具、Rhysida 加密器构建版本、俄文操作笔记，以及从美国、欧洲、印度、巴西和印度尼西亚的组织窃取的数据。** CloudSEK 以高置信度评估操作者把开源 AI 编码 agent OpenCode 用作工作流程的一部分：俄文写成的“REENTRY PROMPT”交接文件，加上每个项目的任务、事实和进度文件，让每个新的 agent 会话都能从上一次停下的地方接着干；Metabase 交接文件把成批的网络分派给一个“ops-agent”，由人设定范围并批准敏感操作，例如验证偷来的凭据。操作者的记录显示，勒索软件已对教育和医疗机构部署或就位：在一家医疗机构，备份在加密前被删除；在一个学校网络，备份服务器和文件服务器都被加密。已确认的立足点来自没有多因素认证的泄露 VPN 凭据、一个默认管理员口令，以及一个未打补丁的 Metabase 漏洞 CVE-2026-72898，后者让攻击者拿到了多国业务数据库的管理员权限。CloudSEK 以高置信度把该操作者与 Rhysida 11 月在泄露站点上公布巴西米纳斯吉拉斯州法院（TJMG）一事联系起来，该法院已确认文件泄露。

## 攻击链

```mermaid
flowchart LR
    A["没有 MFA 的泄露 VPN 凭据、<br/>一个默认管理员口令、<br/>未打补丁的 Metabase（CVE-2026-72898）"]:::entry
    B["OpenCode 会话配合 REENTRY PROMPT<br/>交接文件与 task/facts/progress 文件；<br/>“ops-agent”成批处理网络"]:::step
    C["窃取凭据、用组策略关闭 Defender、<br/>删除 Veeam 备份、用 AzCopy 外传"]:::step
    D["教育与医疗受害方被 Rhysida 加密；<br/>五个地区的数据被盗；<br/>TJMG 法院数据泄露"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**CloudSEK 发现了什么。** 在 2026 年 11 月 29 日发布的“Caught in 4K”系列第三篇中，CloudSEK 描述了一个暴露的开放目录，属于一名部署 Rhysida 品牌勒索软件的附属成员（构建版本、构建器和测试样本都带有 `.rhysida` 扩展名和 `CriticalBreachDetected.pdf` 勒索信）。目录中有操作者称为 Athena 的自研 C2 框架、第二套较简单的植入体、批量利用工具、适用于 Windows、Linux、多个 ESXi 版本、FreeBSD、macOS 和 PowerPC 的 Rhysida 加密器构建版本，用流利俄文写成的操作笔记、交接文件和“战果台账”，以及按受害方分类存放的、来自美国、欧洲、印度、巴西和印度尼西亚组织的被盗数据。CloudSEK 称，发布前已通知相关国家 CERT 以及尚未出现在 Rhysida 泄露站点上的受害方。

**agent 是怎么用的。** CloudSEK 以高置信度评估操作者把开源 AI 编码 agent OpenCode 用作行动流程的一部分。一份题为“REENTRY PROMPT”的交接文件用俄文要求读者把整段内容粘贴进一个新的 agent 会话；它会恢复目标的上下文、可用的访问权限和约束条件，其中包括“未经操作者指令不得验证偷来的凭据”。重入笔记把 agent 指向一个项目文件夹（每次行动一个，按日期、时间和目标命名），并要求它在继续之前先读 `task.md`、`facts.md` 和 `progress.md`。Metabase 交接文件把成批的网络分派给一个按操作者指令工作的“ops-agent”。操作者自己写的辅助脚本会读取 OpenCode 桌面进程的会话数据库和保存的工具输出。CloudSEK 的结论是：agent 负责侦察、工具开发和会话连续性，由人类操作者指定目标并批准敏感操作，这让操作者“能够同时开展多场行动，有持久的笔记、可重复的交接，agent 会话随时都能接着干”。

**立足点与失败。** 每一个已确认的立足点都来自泄露凭据、默认口令或未打补丁的应用：没有多因素认证的 SSL VPN 网关接受了此前泄露的凭据；一家林业公司的内部管理服务接受了默认管理员口令，并以 SYSTEM 身份在域控上执行操作者提供的命令；Metabase CVE-2026-72898 是经未认证密码重置接口的堆叠 SQL 注入，操作者借此向 Metabase 会话表插入一条超级用户记录，无需凭据就拿到有效的管理员会话。交接文件列出了一百多条数据库连接串和数十个伪造会话；暴露数据的例子包括一家亚洲物流公司的配送伙伴身份、税务和银行记录，以及一家拉美互联网服务商的用户宽带凭据。更大范围的尝试都失败了：对数十万个英国主机名做的 Confluence 扫描、一个在实际目标中找不到满足条件对象的 PHP-FPM 漏洞利用，以及针对 OWA、ADFS、Entra ID 和 VPN 的多轮口令喷洒。

**影响。** 在 Windows 域内，操作者转储 SAM 和注册表 hive，执行 DCSync，收集 DPAPI 密钥和浏览器凭据；在那家林业公司，他推送了一个组策略对象，关闭 Defender 的各项防护，并添加一个以 SYSTEM 身份运行的计划任务。在一家医疗机构，部署脚本把加密器复制到每台主机，并安排删除 Veeam 备份文件，删除完成后才开始加密。在一个学校网络，战果台账记录了备份服务器和文件服务器均被加密（处于合规保留期的 Wasabi 云备份未受影响）。数据经 AzCopy 传到攻击者控制的 Azure Blob 存储，也通过 SSH 转发循环、C2 回传、Metabase 导出和 MongoDB 转储外流。

**巴西法院与归属。** 2026 年 10 月初，操作者经一个巴西代理摸清了米纳斯吉拉斯州法院（Tribunal de Justiça de Minas Gerais，TJMG）的情况，并用一名员工的凭据尝试登录其 VPN，结果遇到了二次验证页面。Rhysida 于 2026 年 11 月在泄露站点上公布了 TJMG，该法院确认发生了文件泄露；CloudSEK 以高置信度评估，这名操作者的活动是这次入侵最可能的途径。目录中的基础设施与 Hunt.io 2026 年 11 月 25 日的一份报告重叠，Hunt.io 当时评估是一个说中文的团伙；CloudSEK 则依据操作者自己的俄文笔记，把这些活动归于一名说俄语的 Rhysida 附属成员。

**其中有多少是 AI。** TechBooky 强调，工具包里有 AI agent，并不意味着它发现了每一个弱点、挑选了每一个受害方或独立完成了入侵；证据支持的是一场由人主导、把 agent 融入准备和工具环节的勒索行动。本条记录采用这一解读：agent 的使用由 CloudSEK 确认，其自主性在设计上就受限，敏感步骤由人批准。

**如何定级。** `incident`：针对真实组织的勒索软件部署和数据窃取，至少一个受害方（TJMG）公开确认泄露。`WEAPON`：操作者有意把 AI 编码 agent 嵌入攻击流程。`EXFIL`：数据被转移到攻击者控制的存储。`real_harm: true`。评 `high` 而非 `critical`：伤害真实但范围有限，受害方大多未具名，agent 起辅助作用而非端到端执行。`confidence: A`：CloudSEK 对操作者服务器的一手分析，Infosecurity Magazine 与 TechBooky 报道。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | CloudSEK：Caught in 4K，Rhysida 附属成员暴露的中转服务器（2026-11-29） | <https://www.cloudsek.com/blog/rhysida-ransomware-ai-assisted-cyberattacks> |
| 2 | Infosecurity Magazine（2026-11-30） | <https://www.infosecurity-magazine.com/news/exposed-server-reveals-rhysida/> |
| 3 | TechBooky（2026-11-30） | <https://www.techbooky.com/rhysida-ransomware-affiliate-used-ai-coding-agent-cloudsek-finds/> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-11-29`（原始：2026-11-29 CloudSEK 报告；操作者活动至少始于 2026 年 10 月初；Rhysida 于 2026 年 11 月公布 TJMG，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) [`EXFIL`](../../../../taxonomy/types.md#exfil) |
| 评级 | **高** `high` |
| 可信度 | **A**——CloudSEK 对操作者暴露服务器的一手分析；Infosecurity Magazine 与 TechBooky 报道；TJMG 公开确认泄露 |
| 真实伤害 | 有——教育和医疗受害方遭勒索软件加密，备份被删，五个地区的数据被盗 |
| AI 参与 | 已确认 `confirmed`——CloudSEK 以高置信度评估操作者用 OpenCode 做侦察、工具开发和会话延续；目标由人指定，敏感操作由人批准 |
| 地区 | [全球](../../../../regions/global.md) |
| 档案 ID | `2026-11-29-rhysida-affiliate-opencode-agent` |

<sub>**分类理由：** 一名勒索软件附属成员有意把 AI 编码 agent 嵌入攻击流程（`WEAPON`），并把受害方数据转移到攻击者的存储（`EXFIL`），有真实的加密和一起公开确认的法院泄露，故为 `incident`、`real_harm: true`。评 `high` 而非 `critical`：受害方大多未具名，agent 辅助的是一场由人主导的行动，而非端到端执行。`confidence: A` 针对厂商的一手分析。地区取 `GLOBAL`：受害方分布在美国、欧洲、印度、巴西和印度尼西亚。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-11-06` [BabidiGhost：低技能操作者用越狱的 Hermes agent（DeepSeek 模型）窃取弗拉芒市镇居民数据和一家保险商的客户库](2026-11-06-babidighost-jailbroken-agent-flemish-municipalities.md)<br>  <sub>同几周内另一名批量利用 Metabase 的行为者，其文件中也出现了 CVE-2026-72898 这一编号</sub>
- `2026-10-17` [OpenCode Console 被攻破，泄露用户存储的 AI 提供方 API 密钥](../2026-10/2026-10-17-opencode-console-breach-api-keys.md)<br>  <sub>同一个开源 agent，从受害方一侧看</sub>
- `2026-11-17` [SOCRadar：Strix 以及（据其评估）Cairn agent 攻破三家支付处理商](2026-11-17-strix-cairn-payment-processor-card-theft.md)<br>  <sub>另一场从暴露服务器及 agent 会话记录中还原的犯罪行动</sub>

---

[← English original](../../../2026-11/2026-11-29-rhysida-affiliate-opencode-agent.md) · [2026-11 index](../../../2026-11/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
