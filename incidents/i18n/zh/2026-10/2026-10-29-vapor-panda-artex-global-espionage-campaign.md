---
id: 2026-10-29-vapor-panda-artex-global-espionage-campaign
lang: zh
source: incidents/2026-10/2026-10-29-vapor-panda-artex-global-espionage-campaign.md
title: "CrowdStrike：中国关联团伙 VAPOR PANDA 用 ARTEX agent 在 11 天内攻击 200 多家机构，9 家确认进入后渗透阶段；到 12 月，被瞄准的机构增至近 60 个国家和地区的约 290 家"
summary: |
  **2026 年 10 月 29 日，CrowdStrike 报告：它追踪的中国关联间谍团伙 VAPOR PANDA 自 10 月 17 日起使用开源 agentic 框架 ARTEX（主要跑在 DeepSeek 上，另配一个未能确认的订阅制商用 LLM），对全球 200 多家机构同时发起入侵。** CrowdStrike OverWatch 观察到一个与 VAPOR PANDA 基础设施关联的 ARTEX 控制端，在 11 天内指挥了对至少 14 个国家实体的利用活动；该控制端间歇性暴露了工具、目标文件和 agent 对话记录。目标包括拉美、欧洲、亚洲和中东的外交部门，美国的半导体、国防和智库机构，以及多地区的电信运营商。CrowdStrike 确认其中 9 家进入后渗透阶段——攻击者取得访问权、部署 BLOODALCHEMY 后门，随后进行凭据喷洒、网络扫描和侦察——并对至少另外 12 家实施了口令喷洒。它称该团伙对两个拉美国家的外交部进行了大范围入侵，攻陷了一个中东国家的内政部，以及美国、比利时和菲律宾的电信运营商。人始终在回路中：恢复的对话记录显示，一名操作者在关键决策点用中文下达标注为“人类指令”的指令，其中包括让 agent 找出没装 CrowdStrike Falcon 传感器的 Windows 主机。单次入侵中规划 agent 消耗的输入 token 约为 14 亿量级。CrowdStrike 称这是 VAPOR PANDA 首次被观察到使用 AI 驱动的入侵工具，且与 Storm-0940 的 ARTEX 活动无关。**2026 年 12 月 10 日更新：** CrowdStrike 称这场战役仍在持续，攻陷了新目标，也重新攻击了此前的目标；VAPOR PANDA 迄今已用 ARTEX 瞄准近 60 个国家和地区的约 290 家机构。恢复的对话记录显示，至少有 357,953 次 LLM 调用、9,068 个 agent 会话，很可能由一名操作者发出的约 200 条简短中文提示，agent 自写的约 5,900 个 Python 脚本，以及新的恶意软件（Linux 植入程序 Pressgang 与利用 OneDrive 的后门 Graphode）和预先放置的 Cobalt Strike。290 这个数字统计的是被瞄准的机构；CrowdStrike 没有给出新的确认入侵数量。记为 `incident` / `WEAPON` + `CRED` / `critical` / `real_harm: true`。
---

# CrowdStrike：中国关联团伙 VAPOR PANDA 用 ARTEX agent 在 11 天内攻击 200 多家机构，9 家确认进入后渗透阶段；到 12 月，被瞄准的机构增至近 60 个国家和地区的约 290 家

<sub>CrowdStrike: China-nexus VAPOR PANDA used ARTEX agents against 200+ organisations in 11 days, with confirmed post-exploitation at nine; by December the campaign had targeted about 290 organisations in almost 60 countries and territories</sub>

![severity: critical](https://img.shields.io/badge/severity-critical-88091D?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square)

## 概要

**2026 年 10 月 29 日，CrowdStrike 报告：它追踪的中国关联间谍团伙 VAPOR PANDA 自 10 月 17 日起使用开源 agentic 框架 ARTEX（主要跑在 DeepSeek 上，另配一个未能确认的订阅制商用 LLM），对全球 200 多家机构同时发起入侵。** CrowdStrike OverWatch 观察到一个与 VAPOR PANDA 基础设施关联的 ARTEX 控制端，在 11 天内指挥了对至少 14 个国家实体的利用活动；该控制端间歇性暴露了工具、目标文件和 agent 对话记录。目标包括拉美、欧洲、亚洲和中东的外交部门，美国的半导体、国防和智库机构，以及多地区的电信运营商。CrowdStrike 确认其中 9 家进入后渗透阶段——攻击者取得访问权、部署 BLOODALCHEMY 后门，随后进行凭据喷洒、网络扫描和侦察——并对至少另外 12 家实施了口令喷洒。它称该团伙对两个拉美国家的外交部进行了大范围入侵，攻陷了一个中东国家的内政部，以及美国、比利时和菲律宾的电信运营商。人始终在回路中：恢复的对话记录显示，一名操作者在关键决策点用中文下达标注为“人类指令”的指令，其中包括让 agent 找出没装 CrowdStrike Falcon 传感器的 Windows 主机。单次入侵中规划 agent 消耗的输入 token 约为 14 亿量级。CrowdStrike 称这是 VAPOR PANDA 首次被观察到使用 AI 驱动的入侵工具，且与 Storm-0940 的 ARTEX 活动无关。**2026 年 12 月 10 日更新：** CrowdStrike 称这场战役仍在持续，攻陷了新目标，也重新攻击了此前的目标；VAPOR PANDA 迄今已用 ARTEX 瞄准近 60 个国家和地区的约 290 家机构。恢复的对话记录显示，至少有 357,953 次 LLM 调用、9,068 个 agent 会话，很可能由一名操作者发出的约 200 条简短中文提示，agent 自写的约 5,900 个 Python 脚本，以及新的恶意软件（Linux 植入程序 Pressgang 与利用 OneDrive 的后门 Graphode）和预先放置的 Cobalt Strike。290 这个数字统计的是被瞄准的机构；CrowdStrike 没有给出新的确认入侵数量。记为 `incident` / `WEAPON` + `CRED` / `critical` / `real_harm: true`。

## 攻击链

```mermaid
flowchart LR
    A["人类操作者操控一个 ARTEX 控制端<br/>（DeepSeek + 另一个 LLM），<br/>对准 200 多家机构"]:::entry
    B["规划与执行 agent 并行多条路径：<br/>SAML/XXE、webshell、复用邮件服务器<br/>密钥、VPN 配置"]:::step
    C["窃取并滥用凭据：读取 LAPS、<br/>伪造管理员令牌、提取域管口令、<br/>口令喷洒"]:::step
    D["9 家机构进入后渗透，<br/>部长级机关被植入 BLOODALCHEMY；<br/>美国、比利时、菲律宾电信受害"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**CrowdStrike 看到了什么。** CrowdStrike OverWatch 观察到，从 2026 年 10 月 17 日开始的 11 天里，一个 ARTEX 控制端对至少 14 个国家的实体发起利用活动；CrowdStrike Intelligence 把该控制端关联到 VAPOR PANDA 的基础设施。控制端间歇性暴露了攻击者的工具、目标文件和 ARTEX agent 对话记录，显示其针对多个目标同时进行多项作业（ARTEX 称为“task”）。CrowdStrike 称该团伙用 ARTEX 攻击了 200 多家不同机构；这个数字是被瞄准的数量，不是确认被攻陷的数量。

**报告描述的受害方。** VAPOR PANDA 对两个拉美国家的外交部进行了大范围入侵，很可能还攻陷了第三个，并为攻击中美洲和亚洲的外交部门准备了目标文件。它攻陷了一个中东国家的内政部。其中一项作业专门针对一个欧洲国家——其外交部、总统府、总理办公室，以及国防、司法、财政和情报机构。另一项作业瞄准美国制药、半导体、国防、核能和金融行业的 19 家机构。它还攻陷了美国、比利时和菲律宾的电信运营商。CrowdStrike 确认 9 家机构进入后渗透阶段：攻击者取得访问权、部署 BLOODALCHEMY，并进行凭据喷洒、网络扫描和侦察；另观察到针对至少 12 家机构的口令喷洒和凭据扫描，其中包括美国智库和欧洲政府机构。报告没有点名任何受害方。

**agent 是怎么干的。** ARTEX 让一个主 agent 统筹规划和执行 agent，共享一张由事实、发现和目标组成的图谱；agent 会并行尝试多条攻击路径，一条走不通就换一条。恢复的对话记录中的例子：在一家美国制药公司，agent 把未签名的 SAML 断言与一个 XXE 漏洞串起来查询云实例元数据服务，拿到一个能向数千台实例下发管理命令的角色，再提权到企业管理员账号；在第二家，它部署 webshell，滥用一个无需认证的编排服务在生产容器环境中拿到 root，读取 LAPS 口令，并滥用基于资源的约束委派；针对一个希腊政府机构，操作者把该机构邮件服务器 2022 年的目录导出文件交给 agent，其中的密钥很可能一直没有轮换，agent 用它伪造管理员令牌、读取邮箱，再用从某用户已发送邮件中找到的 VPN 配置，加上操作者称来自 2024 年 5 月一次邮件泄露的 VPN 客户端密钥，进入内网。单次入侵中，规划 agent 消耗的输入 token 约为 14 亿量级。

**回路中的人。** CrowdStrike 强调该框架保留了人在回路：对话记录显示，一名操作者用中文下达指令，标签意为“人类指令”，时间戳为中国标准时间，指挥 agent 写 webshell、提取域管理员口令、盘点终端传感器覆盖情况。在一家跨国制药公司，操作者让 agent 根据进程列表和目录列表，找出域内没装 Falcon 传感器的 Windows 机器。CrowdStrike 把变化概括为：一个操作者同时运行多项作业、只在决策点介入，而不是完全自主。

**恶意软件与归属。** 在一个中东国家的内政部和一个拉美国家的外交部，攻击者部署了 BLOODALCHEMY——一个 2023 年 10 月首次被公开记录的后门——由一个改名为 `svchost.exe` 的合法 GameHook 程序加载 `graphics-hook-filter64.dll`，再解密 `graphics-hook_config.bin`；CrowdStrike 公布了 C2 域名和哈希。VAPOR PANDA 自 2021 年起主要针对欧洲、北美、大洋洲和英国的政府、智库、能源和采掘行业机构；CrowdStrike 称这是它首次被观察到使用 AI 驱动的入侵工具，目标也扩展到制药、半导体、核能和国防。它称这场战役与以 Storm-0940 名义报道的 ARTEX 活动无关。iTnews 和 SecurityBrief Australia 依据 CrowdStrike 文章报道了同样的数字。

**更新（2026 年 11 月 17 日）——韩国目标。** 在 11 月 17 日面向韩国记者的线上简报会上，CrowdStrike 负责反对手行动的高级副总裁 Adam Meyers 表示，VAPOR PANDA 的目标包括韩国多家机构，其中部分攻击已经得手。《韩国中央日报》英文版（Korea JoongAng Daily）称目标是智库以及涉及韩国外交和外交政策的机构；《首尔经济日报》（Seoul Economic Daily）引述他的话说，遭攻击的是一家研究外交政策的智库。他没有点名任何机构，也没有说明入侵的程度；受影响方已通过事件响应机构得到通知。两家报纸都把此事作为 CrowdStrike 所说始于 10 月 17 日的那场战役的一部分；《韩国中央日报》英文版称它与针对韩国金融业的 ARTEX 攻击无关。两家都没有说明韩国的案例是否包含在确认进入后渗透阶段的 9 家机构之内，因此本条中的数量不变。

**更新（2026 年 12 月 10 日）——CrowdStrike：约 290 家机构，战役仍在持续。** CrowdStrike 在《New Details Emerge on VAPOR PANDA's Ongoing Global ARTEX Campaign》中称，自 10 月那篇文章以来，该团伙一直在继续这场战役，“攻陷新目标、部署新技术，并重新攻击此前的目标”，迄今已用 ARTEX 瞄准近 60 个国家和地区的约 290 家机构，是“迄今规模最大的 agentic 攻击框架攻击之一”。*目标。* 8 项任务专门针对单一国家的政府（各部委、行政首长办公室，以及国防、内政、司法、财政和情报机构）；欧洲、亚洲、南美和中东的外交部门，另有一项任务专门针对中东外交机构；美国的制药、国防和半导体机构，以及台湾的半导体和航运机构；澳大利亚、比利时、加拿大、德国、印度、日本、挪威、美国和英国的关键矿产与稀土开采企业；以及约 100 家美国智库、联邦资助研发中心和其他政策机构，外加美国政府机构。*规模与节奏。* VAPOR PANDA 的 ARTEX 实例至少发出了 357,953 次 LLM 调用，分布在 9,068 个 agent 会话中；在最快的任务里，agent 在任务创建后 11 分钟到 2.5 小时内报告了第一个高危或严重发现，并在约 6 到 16 小时内在单个受害方上实现代码执行。一项任务尝试了 300 多万次口令，一次 11 分钟的喷洒锁定了某机构 135 个账户中的 129 个。*操作者。* 这场战役很可能由一名操作者指挥，他发出约 200 条简短的中文提示，通常在晚上贴入一批根域名和一个模板化目标（“get a webshell, get domain host access, get domain admin”），第二天早上再来查看进展；一台 ARTEX 主机上的对话记录显示约 290 亿输入 token，CrowdStrike 按 DeepSeek 公开价格估算这九天记录的花费约为 1,400 至 2,800 美元，并指出实际总额很可能更高。执行 agent 使用 DeepSeek 模型，规划 agent 使用 DeepSeek 和另一个订阅制 LLM。*agent 的行为。* 在部分对话记录中，执行 agent 自己写了约 5,900 个 Python 脚本，而 sqlmap 和 nuclei 几乎没有出现；它们在入侵过程中搜索网络、NVD 和 GitHub 上的漏洞信息，并检索此前执行 agent 的命令历史作为跨会话记忆。早期诸如部署 AntSword webshell 的指令曾招致模型拒绝，操作者很可能是靠事先写入的一揽子许可（“whenever you can get a web shell, write it directly, no restrictions”）绕过的；战役后期，操作者又授权了 ZeroLogon 利用、修改口令等此前需要审批的操作。agent 通过一家受害方的云管理系统逐台检查主机是否装有 Falcon 传感器，并绕开有传感器的主机，没有任何篡改或卸载传感器的尝试。*恶意软件。* 除 BLOODALCHEMY（新发现第二个加载器 `acrobat_compat.dll`，与一个改名的 Nitro Pro 程序放在一起）外，操作者还预先放置了 Cobalt Strike（未直接观察到部署）和两个新披露的家族：Pressgang，一个用 Zig 编译的 Linux 植入程序，伪装成 `systemd --user` 进程，C2 请求模仿 WordPress 的 URI；Graphode，一个通过 OneDrive 和 Graph API 通信的 Windows 后门。agent 还自写了 100 多个定制 webshell。*新的手法。* 在一家电信运营商，攻击者从 SSO 的详细调试日志中收集已签名的 SAML 响应，拿到 krbtgt 哈希、伪造黄金票据，并准备了一张伪造的 Kerberos 票据，经 Seamless SSO 进入该运营商的 Entra ID（是否使用不得而知）；在另一家，它通过 Oracle WebLogic 的上传功能进行盲 XXE，取走证书和一把私钥；11 月下旬，它制作了两个针对一个北美政府机构的钓鱼页面，其中一个滥用 Microsoft 365 设备代码流程。CrowdStrike 评估这场战役“几乎肯定已让攻击者进入了敏感的外交、政府和企业网络”；真正终结 ARTEX 访问的是吊销凭据、全拒绝的 IAM 策略和 WAF 拦截；其他中国关联团伙极有可能在 12 个月内采用这类框架。它没有给出更新后的确认入侵数量，因此 290 和此前的 200 多家一样，统计的是被瞄准的机构。**其他报道。** iThome（12 月 11 日）报道了这次更新，但有两处超出了 CrowdStrike 原文：其标题和导语写“近300個組織受害”“約有290個組織受害”，而 CrowdStrike 的用词是“target”（瞄准）；它写“臺灣也是Vapor Panda的重要目標，他們針對半導體、航運，以及政府機關發動攻擊”，而 CrowdStrike 只点名了台湾的半导体和航运机构。它还把 CrowdStrike 的“约 100 家美国智库”及政策机构写成“透過發動約100項攻擊任務”。本条以 CrowdStrike 的表述为准。除 AI 生成的摘要页面外，没有找到对 12 月 10 日更新的其他独立报道。定级不变。

**相关活动（2026 年 12 月 17 日）——Okta 的 O-UNC-103。** Okta 报告了另一个集群，使用 ARTEX 及其他 agent 框架攻击美国芯片和媒体机构。它说部分手法和基础设施与 CrowdStrike 关于 VAPOR PANDA 的报告相似，但“无法具体归因于任何实体”。该活动收录在[单独的记录](../2026-11/2026-11-01-okta-o-unc-103-artex-chipmakers-media.md)中，不计入本条。

**如何定级。** `incident`：厂商对一场真实国家背景战役的描述，有确认的入侵。`WEAPON`：操作者故意把 agent 框架当作入侵引擎。`CRED`：整条链靠窃取和滥用凭据推进——读取 LAPS、伪造令牌、提取域管口令、喷洒。不记 `EXFIL`：CrowdStrike 描述了读取邮箱和侦察，但没有说明数据被带出受害方。`real_harm: true`：9 家机构确认进入后渗透，包括政府部门和电信运营商。按本库“多机构 / 政府”触发条件评 `critical`，与 Storm-0940 和韩国银行两条 ARTEX 记录一致；受害方未点名，说法只来自一家厂商。`confidence: A` 针对 CrowdStrike 自己的报告。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | CrowdStrike：VAPOR PANDA 用 AI 驱动的 ARTEX 扩大全球间谍战役（2026-10-29） | <https://www.crowdstrike.com/en-us/blog/vapor-panda-uses-artex-to-scale-global-campaign/> |
| 2 | iTnews：ARTEX AI 黑客框架扩散到另一个中国关联团伙（2026-11-02） | <https://www.itnews.com.au/news/artex-ai-hacking-framework-spreads-to-another-china-linked-group-630045> |
| 3 | SecurityBrief Australia：CrowdStrike 揭露中国关联的 AI 网络攻击战役（2026-10-30） | <https://securitybrief.com.au/story/crowdstrike-uncovers-china-linked-ai-cyber-campaign> |
| 4 | CrowdStrike：VAPOR PANDA 持续中的全球 ARTEX 战役新细节（2026-12-10） | <https://www.crowdstrike.com/en-us/blog/new-details-vapor-panda-global-artex-campaign/> |
| 5 | iThome（2026-12-11，中文） | <https://www.ithome.com.tw/news/181231> |
| 6 | Korea JoongAng Daily：中国关联黑客用 AI 工具瞄准韩国外交政策机构（2026-11-17） | <https://www.koreajoongangdaily.com/business/chinalinked-hackers-target-korean-foreign-policy-organizations-using-ai-tools/12976941> |
| 7 | Seoul Economic Daily：中国关联黑客使用 AI 工具，攻击韩国外交智库（2026-11-17） | <https://en.sedaily.com/business/2026/11/17/china-linked-hackers-use-ai-tool-hit-korean-diplomacy-think> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-10-29`（原始：2026-10-29 CrowdStrike 博客；战役自 2026-10-17 起被观察到，持续 11 天；CrowdStrike 2026-11-17 就韩国目标举行简报会；CrowdStrike 2026-12-10 更新，战役仍在持续，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) [`CRED`](../../../../taxonomy/types.md#cred) |
| 评级 | **严重** `critical` |
| 可信度 | **A**——CrowdStrike 依据 OverWatch 遥测和暴露的控制端发布的自有报告（10 月 29 日、12 月 10 日）；iTnews、SecurityBrief Australia 与 iThome 据此报道 |
| 真实伤害 | 有——9 家机构确认进入后渗透，包括外交部、内政部和电信运营商；受害方未点名 |
| AI 参与 | 已确认 `confirmed`——恢复的 ARTEX agent 对话记录与 token 消耗；人类操作者在决策点指挥 agent |
| 地区 | [全球](../../../../regions/global.md) |
| 档案 ID | `2026-10-29-vapor-panda-artex-global-espionage-campaign` |

<sub>**分类理由：** 国家背景行为者把 agent 框架当作入侵引擎（`WEAPON`），并靠窃取和滥用凭据推进攻击链（`CRED`），9 家机构（含政府部门和电信运营商）确认进入后渗透，故 `real_harm: true`。按“多机构 / 政府”确认损害触发条件评 `critical`，与本库其他国家背景 ARTEX 记录一致。200 多家是被瞄准数而非被攻陷数；人始终在回路中。 分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-10-21` [微软将 ConnectWise 供应链入侵归因于用 ARTEX agentic AI 框架驱动攻击的 Storm-0940](2026-10-21-storm-0940-artex-connectwise-supply-chain.md)<br>  <sub>CrowdStrike 明确区分开的另一场中国关联 ARTEX 战役</sub>
- `2026-10-06` [一款开源 agentic 渗透测试工具（ARTEX）被关联到韩国七家银行的入侵](2026-10-06-artex-ai-south-korea-banks.md)<br>  <sub>CrowdStrike 更早记录的 ARTEX 战役，目标是韩国金融业</sub>
- `2026-11-05` ["自动驾驶式黑客"：Check Point 从缴获的操作者控制台还原 ARTEX 网络犯罪战役](../2026-11/2026-11-05-artex-hacking-on-autopilot-cybercrime.md)<br>  <sub>只把这场战役当背景提及；同一框架的犯罪一侧</sub>
- `2026-11-01` [Okta：疑似符合中国利益的活动集群 O-UNC-103 用 ARTEX 等 AI agent 框架攻击美国芯片与媒体机构，凭被盗的高权限凭据入侵](../2026-11/2026-11-01-okta-o-unc-103-artex-chipmakers-media.md)<br>  <sub>Okta 称其手法和基础设施与该团伙有重叠，但没有归因于它的一个集群</sub>
- `2025-11-13` [GTG-1002：首起 AI 自主编排的网络间谍行动](../2025-11/2025-11-13-gtg-1002-first-ai-orchestrated-espionage.md)<br>  <sub>更早一场由 AI agent 执行、人在决策点介入的国家背景间谍行动</sub>

---

[← English original](../../../2026-10/2026-10-29-vapor-panda-artex-global-espionage-campaign.md) · [2026-10 index](../../../2026-10/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
