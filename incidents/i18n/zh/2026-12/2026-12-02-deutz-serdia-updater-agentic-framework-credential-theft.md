---
id: 2026-12-02-deutz-serdia-updater-agentic-framework-credential-theft
lang: zh
source: incidents/2026-12/2026-12-02-deutz-serdia-updater-agentic-framework-credential-theft.md
title: "DEUTZ SerDia 更新程序被劫持，向数百家机构的 1,000 多台设备推送凭据窃取程序；微软评估攻击使用了 agent 化攻击框架，可能是 ARTEX 的衍生版本，但对具体框架的判断把握较低"
summary: |
  **自 2026 年 12 月 2 日 19:00 UTC 起，德国发动机制造商 DEUTZ AG 的发动机诊断软件 SerDia 的官方更新程序，开始安装从其已被攻破的更新主机 deutz-diagnose[.]de 拉取的凭据窃取脚本；微软威胁情报称，攻击波及数百家企业的一千多台设备，并于 12 月 14 日评估攻击是借助一套 agent 化攻击框架实施的，该框架“可能是 ARTEX 的衍生版本”，同时表示“将这一活动归于某个具体框架的把握较低”。** 大范围分发始于 12 月 3 日 01:00 UTC。当天 01:34 至 03:17 UTC，收集脚本被修改并重新投递了七次（zz9911v8 至 zz9911v14），最后三个版本之间只隔约九分钟；杀毒软件隔离文件后，更新程序又会重新投递。这些脚本收集浏览器保存的登录信息和密钥、Windows 凭据管理器和 DPAPI 材料、SSH 密钥、AWS 和 git 凭据、vault 令牌、Kubernetes、Docker 和 npm 配置、远程访问和 VPN 设置、Wi-Fi 密钥，以及 SerDia 的配置和许可证文件，并把收集到的内容上传到同一主机上的收集端。Field Effect 于 12 月 4 日最先报告了这一恶意软件，报告中没有提及 AI。微软的 AI 判断依据是修改的速度、类似 intent 编号的数字（9911，后来出现 9977），以及在其他 ARTEX 入侵中见过的“zz”命名方式；微软自己也提醒，仅凭反复修改的脚本和命名方式，并不能证明是 agent 化框架主导了这次行动。因此 AI 参与记为 `unverified`。微软没有发现 deutz.com 本身被攻破的迹象。
---

# DEUTZ SerDia 更新程序被劫持，向数百家机构的 1,000 多台设备推送凭据窃取程序；微软评估攻击使用了 agent 化攻击框架，可能是 ARTEX 的衍生版本，但对具体框架的判断把握较低

<sub>Hijacked DEUTZ SerDia updater pushes credential stealers to more than 1,000 devices at hundreds of organisations; Microsoft assesses an agentic offensive framework, possibly an ARTEX derivative, with lower confidence in the framework</sub>

![severity: critical](https://img.shields.io/badge/severity-critical-88091D?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: SUPPLY](https://img.shields.io/badge/type-SUPPLY-3C6E8F?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square)

> [!WARNING]
> **AI 参与未经证实。** 微软的说法是一项评估，而且它两次留有余地：“我们评估这次供应链攻击是借助 AOF 实施的，可能源自 ARTEX，但将这一活动归于某个具体框架的把握较低”；以及“后续调查还须另行确定 AI 参与的程度；仅凭反复修改的脚本和命名方式，并不能证明是 agent 化框架主导了这次行动”。证据都是间接的：脚本修改的速度、类似 intent 编号的数字、写进文件名的任务词，以及“zz”命名方式。微软还说，后来出现的数字 9977“截至撰文时尚未被我们自己的数据直接证实”，并且“尚不清楚‘zz’是由人类操作者加上的，还是由某个未查明的 ARTEX 分支中被修改的代码加上的”。最先报告这一恶意软件的 Field Effect 没有提及 AI。BleepingComputer 的“AI 驱动的攻击”、CSO 的“AI 辅助攻击”等标题，说得比微软原文更重。因此记为 `ai_involvement: unverified`。供应链入侵和凭据窃取载荷本身，已由微软和 Field Effect 的遥测数据证实。

## 概要

**自 2026 年 12 月 2 日 19:00 UTC 起，德国发动机制造商 DEUTZ AG 的发动机诊断软件 SerDia 的官方更新程序，开始安装从其已被攻破的更新主机 deutz-diagnose[.]de 拉取的凭据窃取脚本；微软威胁情报称，攻击波及数百家企业的一千多台设备，并于 12 月 14 日评估攻击是借助一套 agent 化攻击框架实施的，该框架“可能是 ARTEX 的衍生版本”，同时表示“将这一活动归于某个具体框架的把握较低”。** 大范围分发始于 12 月 3 日 01:00 UTC。当天 01:34 至 03:17 UTC，收集脚本被修改并重新投递了七次（zz9911v8 至 zz9911v14），最后三个版本之间只隔约九分钟；杀毒软件隔离文件后，更新程序又会重新投递。这些脚本收集浏览器保存的登录信息和密钥、Windows 凭据管理器和 DPAPI 材料、SSH 密钥、AWS 和 git 凭据、vault 令牌、Kubernetes、Docker 和 npm 配置、远程访问和 VPN 设置、Wi-Fi 密钥，以及 SerDia 的配置和许可证文件，并把收集到的内容上传到同一主机上的收集端。Field Effect 于 12 月 4 日最先报告了这一恶意软件，报告中没有提及 AI。微软的 AI 判断依据是修改的速度、类似 intent 编号的数字（9911，后来出现 9977），以及在其他 ARTEX 入侵中见过的“zz”命名方式；微软自己也提醒，仅凭反复修改的脚本和命名方式，并不能证明是 agent 化框架主导了这次行动。因此 AI 参与记为 `unverified`。微软没有发现 deutz.com 本身被攻破的迹象。

## 攻击链

```mermaid
flowchart LR
    A["更新主机 deutz-diagnose[.]de 被攻破；<br/>攻击者在上面放置 PHP 控制脚本<br/>和收集端"]:::entry
    B["12 月 2 日 19:00 UTC：官方 DeutzUpdateTool.exe<br/>安装首批信标；12 月 3 日 01:00 UTC<br/>起大范围分发"]:::step
    C["12 月 3 日 01:34–03:17 UTC：收集脚本<br/>zz9911v8 至 v14，1 小时 43 分钟内七个版本；<br/>杀软隔离后重新投递"]:::step
    D["浏览器、Windows、云、SSH、VPN、Wi-Fi<br/>和 SerDia 机密 POST 到 /zz9911b/c.php；<br/>数百家企业的 1,000 多台设备"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**软件与投递路径。** SerDia 是 DEUTZ AG 的 Windows 诊断软件，维修技师、设备制造商、经销商和维修厂用它排查 DEUTZ 发动机故障、更新发动机控制单元（BleepingComputer）；CSO 指出，这些发动机用于建筑、农业、物料搬运、铁路、发电和国防领域的机械。微软称，官方安装包来自 `serdia.deutz[.]com`，但安装后的 `DeutzUpdateTool.exe`（位于 `Sontheim\DeutzUpdateTool` 程序目录下）会定期从另一个域名 `deutz-diagnose[.]de` 拉取更新，而该域名“被攻击者攻破，用来托管恶意内容并收集窃取的凭据”。微软无法证实具体的更新脚本被改动过，但由于攻击者在同一网站上放置了 PHP 控制脚本，并把它用作外传环节，微软称这是“很可能被利用的更新路径”。微软表示，官方的 deutz[.]com“没有受到影响的迹象”。

**时间线。** 微软观察到，自 12 月 2 日 19:00 UTC 起，更新程序开始在设备上安装首批信标，12 月 3 日 01:00 UTC 起大范围分发，“总计……波及数百家企业的一千多台设备”。CSO 把 12 月 2 日的投递描述为探测，凭据窃取组件在 12 月 3 日凌晨随后到来。收集脚本随后以七个编号版本陆续到达，旧版本也继续与新版本一起到达：

| 脚本 | 12 月 3 日首次投递（UTC） | 距上一版本 |
|---|---|---|
| `zz9911v8.vbs` | 01:34:06 | — |
| `zz9911v9.vbs` | 01:47:26 | 13 分 20 秒 |
| `zz9911v10.vbs` | 02:14:10 | 26 分 44 秒 |
| `zz9911v11.vbs` | 02:26:25 | 12 分 15 秒 |
| `zz9911v12.vbs` | 03:00:23 | 33 分 58 秒 |
| `zz9911v13.vbs` | 03:08:29 | 8 分 06 秒 |
| `zz9911v14.vbs` | 03:17:23 | 8 分 54 秒 |

**载荷做了什么。** 更新程序把脚本、一个启动器（`zz9911.exe`）、一个快捷方式和若干 DLL 写入所有用户的“启动”文件夹，又把 `zz9911gpo.vbs` 写入计算机组策略的启动脚本目录，使载荷在下次登录时通过 `wscript.exe`、隐藏的 PowerShell 和 `rundll32` 运行。微软列出的目标包括：浏览器登录信息、cookie 和密钥材料；Windows 凭据管理器、DPAPI 文件、服务账户凭据存储和注册表配置单元；SSH 密钥；AWS 和 git 凭据、vault 令牌、Kubernetes、Docker 和 npm 配置；PuTTY、WinSCP、FileZilla、mRemoteNG、VNC、RDP、AnyDesk 和 TeamViewer 设置；GlobalProtect、AnyConnect、FortiClient、OpenVPN 和 Windows RAS 配置；Thunderbird 和 Outlook 数据；PowerShell 历史和无人值守安装文件；以及 SerDia 和 Sontheim 的配置与许可证文件。文件暂存在 `C:\ProgramData\zz9911probe\` 下，通过 HTTPS POST 发送到 `deutz-diagnose[.]de/zz9911b/c.php`，文本和 Base64 编码的文件内容被切成最多 100,000 个字符的分块。微软指出，这份目标清单描述的是脚本的能力，“不是已确认被盗数据的清单”。

**Field Effect 的首次报告（12 月 4 日）。** Field Effect 于 12 月 3 日在多个客户环境的 Windows 终端上发现了这一 VBS 恶意软件，并于 12 月 4 日发布报告。它看到多个脚本版本，全部位于 `C:\ProgramData\zz9911probe\`；代码里多处引用“DEUTZ”和“Sontheim”；恶意软件收集浏览器凭据、DPAPI 密钥、凭据管理器条目、SSH 密钥、AWS 和 git 凭据以及保存的 Wi-Fi 密钥，并上传到 `/zz9911b/c.php`。它报告更新程序“在杀毒软件隔离后会重新投递这些文件”，而且上传的数据多于下载的数据。当时它尚未确定 `deutz-diagnose[.]de` 由谁运营；公开记录显示，该域名使用的 DNS 基础设施与 DEUTZ 和 Sontheim 的域名不同，其第一张 TLS 证书签发于 2026 年 10 月 29 日。Field Effect 的报告没有提及 AI。

**微软关于 agent 化框架的评估（12 月 14 日）。** 微软称“威胁行为者使用了一套 AOF（可能源自 ARTEX）来完全或部分自动化这次攻击”，并列出依据：数字 9911 出现在暂存目录、脚本名称和收集端路径中，与 ARTEX 给每个子目标分配的递增“intent”编号相似，且“相对较高的 intent 编号与此前观察到的 ARTEX 攻击一致”；被动 DNS 后来显示了同样的模式、数字变为 9977，但这一点“尚未被我们自己的数据直接证实”；“probe”“beacon”等任务词被写进文件和文件夹名称；带版本号的载荷和修改的速度（“不到两小时内七次”）“与 agent 化工具典型的生成—测试—修改循环一致”；其他已确认的 ARTEX 入侵中也出现过 `zz11965_probe` 这样的名称，但“尚不清楚‘zz’是由人类操作者加上的，还是由被修改的代码加上的”。微软指出，ARTEX 于 2026 年 10 月从 GitHub 下架后，仍通过分支和存档副本流传，已被多个互不相关的行为者使用，因此“使用它本身并不能把这次行动与任何一个行动或威胁行为者联系起来”。微软的结论是对具体框架的把握较低，并提醒应急响应者须另行确定 AI 参与的程度。

**媒体的说法。** BleepingComputer（“AI 驱动的攻击劫持 DEUTZ SerDia 更新以推送信息窃取程序”）、SecurityWeek、CSO（“AI 辅助攻击给德国发动机软件投毒”）和 Dark Reading 都转述了微软的数字和“ARTEX 衍生版本”的评估；SecurityWeek 和 CSO 用了“很可能”，Dark Reading 引用了微软那句把握较低的原话。BleepingComputer 称已向微软和 DEUTZ 询问细节；本条所查阅的来源中都没有 DEUTZ 或 Sontheim 的声明。

**尚不清楚的事项。** 更新主机是怎样被攻破的、由谁运营；实际被盗的凭据有多少、之后是否被使用过；DEUTZ 或 Sontheim 是否发布了指引或干净的更新程序；操作者是谁；以及脚本的各次修改是由 agent 框架决定并编写的，还是由人类操作者完成的。

**如何分级。** `incident`：载荷经由真实的厂商更新渠道投递到了客户设备上。`SUPPLY` 针对被攻破的更新路径，`CRED` 针对凭据收集载荷，`WEAPON` 因为微软把这次行动归于一套 agent 化攻击框架。`real_harm: true`：微软统计受影响设备超过一千台、分布于数百家企业，Field Effect 观察到载荷上传了收集到的数据。按 severity.md 的触发条件 ① 评为 `critical`：通过软件供应链入侵造成了数百家机构的确认损害，无论 AI 起了什么作用，这一点都成立。可信度 `A`：微软威胁情报自己的分析和 Field Effect 的第一手报告，以及 BleepingComputer、SecurityWeek、CSO 和 Dark Reading。`ai_involvement: unverified`，见上方警告。日期取首次恶意投递的 12 月 2 日。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | 微软威胁情报：agent 化攻击框架被用于波及数百家机构的软件供应链攻击（2026-12-14） | <https://www.microsoft.com/en-us/security/blog/2026/12/14/agentic-offensive-framework-used-software-supply-chain-attack-affecting-hundreds/> |
| 2 | Field Effect：引用 DEUTZ 的凭据窃取 VBS 恶意软件（2026-12-04） | <https://fieldeffect.com/blog/credential-stealing-vbs-malware-deutz> |
| 3 | BleepingComputer（2026-12-15） | <https://www.bleepingcomputer.com/news/security/ai-powered-attack-hijacked-deutz-serdia-updates-to-push-infostealer/> |
| 4 | SecurityWeek（2026-12-15） | <https://www.securityweek.com/supply-chain-attack-on-engine-manufacturer-impacts-hundreds-of-organizations/> |
| 5 | CSO Online（2026-12-15） | <https://www.csoonline.com/article/4261426/ai-assisted-attack-poisons-german-engine-software-to-hit-hundreds-of-orgs.html> |
| 6 | Dark Reading（2026-12-15） | <https://www.darkreading.com/cyber-risk/agentic-attack-german-engine-diagnostics-supply-chain> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-12-02`（原始：2026-12-02 19:00 UTC，据微软为官方 DeutzUpdateTool.exe 安装首批信标的时间；2026-12-03 01:00 UTC 起大范围分发；2026-12-03 01:34–03:17 UTC 投递七个收集脚本版本；Field Effect 于 2026-12-03 发现、2026-12-04 报告；微软于 2026-12-14 发布含 agent 化框架评估的分析；2026-12-15 媒体报道，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) · [`SUPPLY`](../../../../taxonomy/types.md#supply) · [`CRED`](../../../../taxonomy/types.md#cred) |
| 评级 | **严重** `critical` |
| 可信度 | **A**——微软威胁情报的分析和 Field Effect 的首次报告；BleepingComputer、SecurityWeek、CSO Online 和 Dark Reading |
| 真实伤害 | 有——凭据窃取脚本经厂商更新程序投递到数百家企业的 1,000 多台设备，并观察到向攻击者收集端的上传 |
| AI 参与 | 未经证实 `unverified`——微软评估使用了 agent 化攻击框架（可能源自 ARTEX），但对具体框架把握较低，并称仅凭命名和迭代不能证明由 agent 主导 |
| 地区 | [欧洲](../../../../regions/eu.md) · [全球](../../../../regions/global.md) |
| 档案 ID | `2026-12-02-deutz-serdia-updater-agentic-framework-credential-theft` |

<sub>**分类理由：** 一次真实的软件供应链入侵（`SUPPLY`），向客户设备投递了凭据窃取程序（`CRED`），微软把它归于一套 agent 化攻击框架（`WEAPON`），故为 `incident`。评 `critical`：通过供应链途径对数百家机构造成了确认损害，符合评级标准的触发条件 ①；这一评级依据的是损害本身，而不是 AI 归因。`ai_involvement: unverified`，因为微软自己说对具体框架把握较低，并称仅凭这些痕迹不能证明是 agent 主导了行动。地区：厂商及其更新主机都在德国（归入欧洲），受影响的企业不限于一个国家。分级标准见 [severity.md](../../../../taxonomy/severity.md) 和 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-10-21` [微软将 ConnectWise 供应链入侵归因于用 ARTEX agentic AI 框架驱动攻击的 Storm-0940](../2026-10/2026-10-21-storm-0940-artex-connectwise-supply-chain.md)<br>  <sub>微软更早一次把供应链入侵归于 ARTEX，那次 AI 参与已确认</sub>
- `2026-11-10` [Arctic Wolf：与 ARTEX 分支 AntiFox 相关的入侵，从被攻破的 IIS 应用一路打到 AWS 生产密钥](../2026-11/2026-11-10-antifox-artex-fork-iis-to-aws-secrets.md)<br>  <sub>另一次被归于 ARTEX 衍生版本的入侵，同样记为未经证实</sub>
- `2026-12-09` [NemesIIS（CVE-2026-142748）：微软和四家安全公司报告，ARTEX AI agent 参与了对一个 ASP.NET 严重漏洞的大规模利用，在入侵后搜寻 machine key 和云端密钥](../2026-12/2026-12-09-nemesiis-artex-agents-aspnet-mass-exploitation.md)<br>  <sub>同月微软报告的另一起 ARTEX 行动，同样搜寻云端和开发者机密</sub>

---

[← English original](../../../2026-12/2026-12-02-deutz-serdia-updater-agentic-framework-credential-theft.md) · [2026-12 index](../../../2026-12/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
