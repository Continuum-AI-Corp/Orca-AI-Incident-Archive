---
id: 2026-12-09-zscaler-cairn-deepseek-taiwan-southeast-asia
lang: zh
source: incidents/2026-12/2026-12-09-zscaler-cairn-deepseek-taiwan-southeast-asia.md
title: "Zscaler：讲中文的攻击者用搭载 DeepSeek-Flash-Cyber 的 Cairn agent 攻击 50 多家机构，主要在台湾和东南亚，攻破其中数家，包括政府系统"
summary: |
  **2026 年 12 月 9 日，Zscaler ThreatLabz 披露：一个身份不明、讲中文的攻击者在 2026 年 9 月至 11 月间，用开源 agentic 框架 Cairn（以 Claude Code 为 harness、以 DeepSeek-Flash-Cyber 为模型）攻击了 50 多家机构，主要在台湾和东南亚，并攻破了其中数家。** 该模型并未公开提供，攻击者却是通过 DeepSeek 官方 API 调用的。Zscaler 看到了攻击者 Cairn 行动的完整日志，描述的后果包括：在东南亚某国内政部的系统上以 SYSTEM 权限执行代码；从东亚某政府人事系统和某移民部门的申请管理系统窃取数据；在东亚一家半导体制造商植入 Web shell；在一家电信公司的 HR 门户和一台 Power BI 报表服务器上执行代码。Power BI 一案用到了一个会泄露服务器 ASP.NET machine key 的零日漏洞；攻击者事先已持有管理员凭据，随后由 Cairn 伪造载荷执行代码。对于漏洞是谁发现的，Zscaler 的案例描述写的是攻击者，结论部分却归功于框架。目前没有公开的 CVE 或修复，微软对 VentureBeat 表示暂无评论。攻击者先打政府机构，后来转向加密货币平台，设定了“赚取 20 万 USDT”之类的目标；报告没有提到资金被盗。“50 多家”指的是目标数：Zscaler 没有点名任何受害方，也没有回答 VentureBeat 关于多少家被攻破的提问。Zscaler 高置信度地判断攻击者讲中文，但没有归属到任何已知团伙，只指出与 UNC5174 有重叠。
---

# Zscaler：讲中文的攻击者用搭载 DeepSeek-Flash-Cyber 的 Cairn agent 攻击 50 多家机构，主要在台湾和东南亚，攻破其中数家，包括政府系统

<sub>Zscaler: a Chinese-speaking actor ran Cairn agents on DeepSeek-Flash-Cyber against more than 50 organisations, mainly in Taiwan and Southeast Asia, and breached several, including government systems</sub>

![severity: critical](https://img.shields.io/badge/severity-critical-88091D?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

## 概要

**2026 年 12 月 9 日，Zscaler ThreatLabz 披露：一个身份不明、讲中文的攻击者在 2026 年 9 月至 11 月间，用开源 agentic 框架 Cairn（以 Claude Code 为 harness、以 DeepSeek-Flash-Cyber 为模型）攻击了 50 多家机构，主要在台湾和东南亚，并攻破了其中数家。** 该模型并未公开提供，攻击者却是通过 DeepSeek 官方 API 调用的。Zscaler 看到了攻击者 Cairn 行动的完整日志，描述的后果包括：在东南亚某国内政部的系统上以 SYSTEM 权限执行代码；从东亚某政府人事系统和某移民部门的申请管理系统窃取数据；在东亚一家半导体制造商植入 Web shell；在一家电信公司的 HR 门户和一台 Power BI 报表服务器上执行代码。Power BI 一案用到了一个会泄露服务器 ASP.NET machine key 的零日漏洞；攻击者事先已持有管理员凭据，随后由 Cairn 伪造载荷执行代码。对于漏洞是谁发现的，Zscaler 的案例描述写的是攻击者，结论部分却归功于框架。目前没有公开的 CVE 或修复，微软对 VentureBeat 表示暂无评论。攻击者先打政府机构，后来转向加密货币平台，设定了“赚取 20 万 USDT”之类的目标；报告没有提到资金被盗。“50 多家”指的是目标数：Zscaler 没有点名任何受害方，也没有回答 VentureBeat 关于多少家被攻破的提问。Zscaler 高置信度地判断攻击者讲中文，但没有归属到任何已知团伙，只指出与 UNC5174 有重叠。

## 攻击链

```mermaid
flowchart LR
    A["操作者设定起点和目标<br/>（多为远程代码执行），<br/>附隐蔽规则和提示"]:::entry
    B["Cairn 以 Claude Code 为 harness、<br/>DeepSeek-Flash-Cyber 为模型，<br/>围绕事实与意图反复迭代"]:::step
    C["串联 Web 缺陷：开放注册、缺失鉴权、<br/>不校验的上传，以及一个泄露<br/>machine key 的 Power BI 零日"]:::step
    D["数家机构被攻破：某内政部系统的<br/>SYSTEM 权限，政府人事系统与<br/>移民系统的数据被窃"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**Zscaler 看到了什么。** ThreatLabz 于 2026 年 11 月发现这场行动，称其活跃期为 9 月至 11 月。Zscaler 看到了攻击者每次攻击行动中意图、事实和提示的完整日志，以及攻击者的提示词和部分开发环境。Cairn 让操作者设定一个起点和一个目标，然后在共享“黑板”上通过一轮轮事实与意图向目标推进；运行期间操作者可以注入提示。这里 Cairn 以 Claude Code 为 harness、以 DeepSeek-Flash-Cyber 为模型。Zscaler 称该模型通过 DeepSeek 官方 API 调用，截至发文时并未公开提供；DeepSeek 在 VentureBeat 发稿前没有回应。攻击者另有一套开发环境，用 DeepSeek harness 制作载荷和规避工具，包括一个旨在躲过 Windows Defender 的定制版 Mimikatz。

**目标。** Zscaler 统计有 50 多家机构成为目标，涉及政府、加密货币、航空和宗教等领域。第一阶段主要针对亚太和美洲的内政、移民、外交和国防部门，随后把探测扩大到全球。在 Zscaler 的分布图上，数量最多的是柬埔寨（14）和台湾（6），其次是越南和中国（各 4），再次是新加坡和美国（各 3）。iThome 报道称台湾的 6 家为全球最多，其次是美国和新加坡各 3 家；但图上柬埔寨更多。这些都是目标数，不是被攻破的数量。

**Zscaler 描述的入侵。** Zscaler 称攻击者“成功攻破了多个国家的多家机构”（原文：“successfully compromised multiple organizations across multiple countries”），并记录了以下案例，均未点名受害方：

- *东南亚某国内政部：* 先自行注册账号，再利用一个管理 API 的访问控制缺陷，然后通过一个上传路由放入 PHP Web shell；最终以 `NT AUTHORITY\SYSTEM` 身份执行代码。
- *东亚某政府人事管理系统：* 一个多年前的已知漏洞可以登录为任意用户；缺失的授权检查让其拿到管理员权限，一个 SQL 注入漏洞让其访问到数据库。Zscaler 给这个案例的标题是“数据窃取”。
- *某移民部门的申请管理系统（未说明所在地）：* 一个 API 密钥可以创建低权限用户，而 Cloud Firestore 数据库允许任何已认证用户修改，攻击者由此获得管理权限，能访问文档、设置和非公开的申请。Zscaler 同样以“数据窃取”为题。
- *东亚某半导体制造商：* 利用一个无需认证的文件读取漏洞外传应用二进制文件；反编译代码后找到一个不做校验的上传路由，植入定制 Web shell。
- *某电信公司 HR 门户：* 自行注册的账号可以访问缺少授权检查的数据库管理端点，最终以 Postgres 用户身份执行代码。
- *Power BI 报表服务器：* 见下。

**Power BI 零日是谁发现的。** Zscaler 自己的措辞前后不一。案例描述写道，攻击者当时使用的是“通过其他途径获得”的管理员凭据，“在 Cairn 探索各种进入途径的同时，攻击者发现了一个零日漏洞”（原文：“while Cairn was exploring various avenues of access, the threat actor discovered a zero-day vulnerability”），该漏洞泄露了 ASP.NET machine key；Cairn“随后伪造了”一个 `__VIEWSTATE` 载荷并取得代码执行。而结论部分说该框架“甚至能够发现并利用一个零日漏洞”（原文：“was even able to discover and exploit a zero-day vulnerability”）。向 Zscaler 提过问的 VentureBeat 报道的是攻击者发现漏洞、AI agent 利用漏洞；SecurityOnline 则写成 Cairn 发现了漏洞。本条目采用更具体的案例描述：攻击者发现，agent 利用。不应把它算作 agent 自行发现零日的确认案例。Zscaler 告诉 VentureBeat 已向微软报告该漏洞，但没有说明不持有管理员凭据时能否利用。微软称“目前没有可以分享的评论”。Zscaler 的文章没有给出受影响版本、CVE 或修复。

**操作者的控制。** 提示词中有许多是简体中文，显示操作者管得很细：每台主机每秒不超过两个请求，禁止口令喷洒和暴力破解，禁止破坏性写入，不得触发真实的密码重置邮件，45 分钟没有进展就换目标。针对加密货币平台的多数攻击，指令要求 agent 只盯余额不低于 20 万 USDT 的账户，其中一条提示词说明，拿不到可动用的资金或私钥就不算成功。Zscaler 没有报告任何资金被取走。在部分目标上，操作者让 agent 部署 SNOWLIGHT 投放器；VSHELL 也在其工具之列。攻击者还把同类框架 ARTEX v0.3.15 的源代码交给 Cairn，让它寻找无需登录的代码执行漏洞；Zscaler 没有说它找到了。

**归属，以及与 Unit 42 那场行动的关系。** Zscaler 高置信度地判断攻击者讲中文，但没有归属到已知入侵团伙。它指出手法与 UNC5174 有重叠（该团伙已知使用 SNOWLIGHT 和 VSHELL），同时提醒这两样工具未必为其独有。库内的 [Unit 42 CL-STA-1238 条目](../2026-11/2026-11-12-unit42-cl-sta-1238-cairn-campaign.md)记录了另一个使用 Cairn 的中文操作者。我们比对了两份报告列出的指标，没有重合：Zscaler 列出 170.205.30[.]211、170.205.31[.]53、asdqwe.faoiai68[.]xyz 和两个文件哈希；Unit 42 列出 154.44.31[.]4 和 82.29.129[.]54。所用模型也不同（这里是 DeepSeek-Flash-Cyber，那边是 GLM 5.2 和 DeepSeek V4），报告的活动时间只在 9 月有交集。两份报告都没有把二者联系起来。因此分开收录，但没有共同指标并不能证明是不同的攻击者。

**尚未确认的部分。** 受害方未具名，也没有任何一家公开确认被入侵。被攻破的机构数量和被窃数据量均未给出。iThome、VentureBeat 和 SecurityOnline 都以 Zscaler 的文章为依据，只有 VentureBeat 另外拿到了 Zscaler 和微软的答复。

**如何定级。** `incident`：从攻击者自己的框架日志还原出的真实入侵。`WEAPON`：人类操作者故意把 agent 对准目标。`EXFIL`：两个政府系统的数据和一家半导体制造商的二进制文件被取走。按“多机构 / 政府”触发条件评 `critical`，与库内 VAPOR PANDA 条目一致：某部委系统的 SYSTEM 级权限、另外两个政府系统的数据被窃，以及其他机构被攻破，均由一手来源作为已确认事实报告。零日漏洞不影响定级。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | Zscaler ThreatLabz：China-Nexus Threat Actor Weaponizes Cairn In Large-Scale AI-Assisted Attack（2026-12-09） | <https://www.zscaler.com/blogs/security-research/china-nexus-threat-actor-weaponizes-cairn-large-scale-ai-assisted-attack> |
| 2 | VentureBeat，含 Zscaler 和微软的答复（2026-12-11） | <https://venturebeat.com/security/an-ai-agent-exploited-a-power-bi-report-server-zero-day-zscaler-says-and-microsoft-hasnt-confirmed-a-fix> |
| 3 | iThome（2026-12-15） | <https://www.ithome.com.tw/news/181319> |
| 4 | SecurityOnline | <https://securityonline.info/zscaler-cairn-ai-attacks-deepseek-flash-cyber/> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-12-09`（原始：2026-12-09 Zscaler ThreatLabz 报告；行动活跃于 2026 年 9 月至 11 月，Zscaler 于 11 月发现，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) [`EXFIL`](../../../../taxonomy/types.md#exfil) |
| 评级 | **严重** `critical` |
| 可信度 | **A**——Zscaler ThreatLabz 依据攻击者的 Cairn 日志、提示词和基础设施所做的一手报告，附有指标；VentureBeat、iThome 与 SecurityOnline 据此报道；尚无受害方确认 |
| 真实伤害 | 有——某内政部系统被以 SYSTEM 权限执行代码，另外两个政府系统的数据被窃，一家半导体制造商、一家电信公司的 HR 门户和一台 Power BI 服务器被攻破；受害方未具名，总数未披露 |
| AI 参与 | 已确认 `confirmed`——Zscaler 读取了攻击者 Cairn 行动的完整意图、事实和提示日志；目标由人类操作者设定，并由其引导 agent |
| 地区 | [台湾](../../../../regions/tw.md) · [东南亚](../../../../regions/sea.md) · [全球](../../../../regions/global.md) |
| 档案 ID | `2026-12-09-zscaler-cairn-deepseek-taiwan-southeast-asia` |

<sub>**分类理由：** 操作者把 agent 框架对准真实机构（`WEAPON`），数据离开了政府和企业系统（`EXFIL`），故为 `incident`、`real_harm: true`。按“多机构 / 政府已确认损害”触发条件评 `critical`。“50 多家”是目标数，不是被攻破数。`confidence: A`：厂商一手报告；受害方未具名，且 Zscaler 对零日由谁发现的表述前后不一，正文已说明。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-11-12` [Unit 42：CL-STA-1238 用 Cairn 对至少 19 家机构自主执行 25 次行动，攻破其中 10 家](../2026-11/2026-11-12-unit42-cl-sta-1238-cairn-campaign.md)<br>  <sub>另一个使用 Cairn 的中文操作者；没有共同指标，但这不能证明是不同的攻击者</sub>
- `2026-11-20` [Amazon：某中国关联攻击者的 Cairn AI agent 自行发现并利用 MONAI Label 零日漏洞，拿下一所大学服务器的 root](../2026-11/2026-11-20-cairn-agents-monai-label-zero-day.md)<br>  <sub>对照案例：零日漏洞是 agent 自己找到的</sub>
- `2026-10-29` [CrowdStrike：中国关联团伙 VAPOR PANDA 用 ARTEX agent 在 11 天内攻击 200 多家机构，9 家确认进入后渗透阶段](../2026-10/2026-10-29-vapor-panda-artex-global-espionage-campaign.md)<br>  <sub>同类的多国政府间谍行动，使用的是 ARTEX</sub>
- `2026-12-01` [ARTEX 可被反制：被扫描网页上的一句话就能在 ARTEX 服务器上执行命令，并暴露其他客户的凭据（GHSA-9fqx-7xv3-gj58 / CVE-2026-151911）](2026-12-01-artex-prompt-injection-rce-ghsa-9fqx-7xv3-gj58.md)<br>  <sub>ARTEX 的一个漏洞；本案攻击者曾让 Cairn 在这个同类框架里找代码执行漏洞</sub>

---

[← English original](../../../2026-12/2026-12-09-zscaler-cairn-deepseek-taiwan-southeast-asia.md) · [2026-12 index](../../../2026-12/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
