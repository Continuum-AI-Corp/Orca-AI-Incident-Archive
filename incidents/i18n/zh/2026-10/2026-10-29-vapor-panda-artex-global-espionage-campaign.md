---
id: 2026-10-29-vapor-panda-artex-global-espionage-campaign
lang: zh
source: incidents/2026-10/2026-10-29-vapor-panda-artex-global-espionage-campaign.md
title: "CrowdStrike：中国关联团伙 VAPOR PANDA 用 ARTEX agent 在 11 天内攻击 200 多家机构，9 家确认进入后渗透阶段"
summary: |
  **2026 年 10 月 29 日，CrowdStrike 报告：它追踪的中国关联间谍团伙 VAPOR PANDA 自 10 月 17 日起使用开源 agentic 框架 ARTEX（主要跑在 DeepSeek 上，另配一个未能确认的订阅制商用 LLM），对全球 200 多家机构同时发起入侵。** CrowdStrike OverWatch 观察到一个与 VAPOR PANDA 基础设施关联的 ARTEX 控制端，在 11 天内指挥了对至少 14 个国家实体的利用活动；该控制端间歇性暴露了工具、目标文件和 agent 对话记录。目标包括拉美、欧洲、亚洲和中东的外交部门，美国的半导体、国防和智库机构，以及多地区的电信运营商。CrowdStrike 确认其中 9 家进入后渗透阶段——攻击者取得访问权、部署 BLOODALCHEMY 后门，随后进行凭据喷洒、网络扫描和侦察——并对至少另外 12 家实施了口令喷洒。它称该团伙对两个拉美国家的外交部进行了大范围入侵，攻陷了一个中东国家的内政部，以及美国、比利时和菲律宾的电信运营商。人始终在回路中：恢复的对话记录显示，一名操作者在关键决策点用中文下达标注为“人类指令”的指令，其中包括让 agent 找出没装 CrowdStrike Falcon 传感器的 Windows 主机。单次入侵中规划 agent 消耗的输入 token 约为 14 亿量级。CrowdStrike 称这是 VAPOR PANDA 首次被观察到使用 AI 驱动的入侵工具，且与 Storm-0940 的 ARTEX 活动无关。记为 `incident` / `WEAPON` + `CRED` / `critical` / `real_harm: true`。
---

# CrowdStrike：中国关联团伙 VAPOR PANDA 用 ARTEX agent 在 11 天内攻击 200 多家机构，9 家确认进入后渗透阶段

<sub>CrowdStrike: China-nexus VAPOR PANDA used ARTEX agents against 200+ organisations in 11 days, with confirmed post-exploitation at nine</sub>

![severity: critical](https://img.shields.io/badge/severity-critical-88091D?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square)

## 概要

**2026 年 10 月 29 日，CrowdStrike 报告：它追踪的中国关联间谍团伙 VAPOR PANDA 自 10 月 17 日起使用开源 agentic 框架 ARTEX（主要跑在 DeepSeek 上，另配一个未能确认的订阅制商用 LLM），对全球 200 多家机构同时发起入侵。** CrowdStrike OverWatch 观察到一个与 VAPOR PANDA 基础设施关联的 ARTEX 控制端，在 11 天内指挥了对至少 14 个国家实体的利用活动；该控制端间歇性暴露了工具、目标文件和 agent 对话记录。目标包括拉美、欧洲、亚洲和中东的外交部门，美国的半导体、国防和智库机构，以及多地区的电信运营商。CrowdStrike 确认其中 9 家进入后渗透阶段——攻击者取得访问权、部署 BLOODALCHEMY 后门，随后进行凭据喷洒、网络扫描和侦察——并对至少另外 12 家实施了口令喷洒。它称该团伙对两个拉美国家的外交部进行了大范围入侵，攻陷了一个中东国家的内政部，以及美国、比利时和菲律宾的电信运营商。人始终在回路中：恢复的对话记录显示，一名操作者在关键决策点用中文下达标注为“人类指令”的指令，其中包括让 agent 找出没装 CrowdStrike Falcon 传感器的 Windows 主机。单次入侵中规划 agent 消耗的输入 token 约为 14 亿量级。CrowdStrike 称这是 VAPOR PANDA 首次被观察到使用 AI 驱动的入侵工具，且与 Storm-0940 的 ARTEX 活动无关。记为 `incident` / `WEAPON` + `CRED` / `critical` / `real_harm: true`。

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

**如何定级。** `incident`：厂商对一场真实国家背景战役的描述，有确认的入侵。`WEAPON`：操作者故意把 agent 框架当作入侵引擎。`CRED`：整条链靠窃取和滥用凭据推进——读取 LAPS、伪造令牌、提取域管口令、喷洒。不记 `EXFIL`：CrowdStrike 描述了读取邮箱和侦察，但没有说明数据被带出受害方。`real_harm: true`：9 家机构确认进入后渗透，包括政府部门和电信运营商。按本库“多机构 / 政府”触发条件评 `critical`，与 Storm-0940 和韩国银行两条 ARTEX 记录一致；受害方未点名，说法只来自一家厂商。`confidence: A` 针对 CrowdStrike 自己的报告。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | CrowdStrike：VAPOR PANDA 用 AI 驱动的 ARTEX 扩大全球间谍战役（2026-10-29） | <https://www.crowdstrike.com/en-us/blog/vapor-panda-uses-artex-to-scale-global-campaign/> |
| 2 | iTnews：ARTEX AI 黑客框架扩散到另一个中国关联团伙（2026-11-02） | <https://www.itnews.com.au/news/artex-ai-hacking-framework-spreads-to-another-china-linked-group-630045> |
| 3 | SecurityBrief Australia：CrowdStrike 揭露中国关联的 AI 网络攻击战役（2026-10-30） | <https://securitybrief.com.au/story/crowdstrike-uncovers-china-linked-ai-cyber-campaign> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-10-29`（原始：2026-10-29 CrowdStrike 博客；战役自 2026-10-17 起被观察到，持续 11 天，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) [`CRED`](../../../../taxonomy/types.md#cred) |
| 评级 | **严重** `critical` |
| 可信度 | **A**——CrowdStrike 依据 OverWatch 遥测和暴露的控制端发布的自有报告；iTnews 与 SecurityBrief Australia 据此报道 |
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
- `2025-11-13` [GTG-1002：首起 AI 自主编排的网络间谍行动](../2025-11/2025-11-13-gtg-1002-first-ai-orchestrated-espionage.md)<br>  <sub>更早一场由 AI agent 执行、人在决策点介入的国家背景间谍行动</sub>

---

[← English original](../../../2026-10/2026-10-29-vapor-panda-artex-global-espionage-campaign.md) · [2026-10 index](../../../2026-10/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
