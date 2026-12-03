---
id: 2026-12-01-microsoft-cyberstrikeai-isp-linux-intrusion
lang: zh
source: incidents/2026-12/2026-12-01-microsoft-cyberstrikeai-isp-linux-intrusion.md
title: "Microsoft 将一起 ISP Linux 入侵关联到 CyberStrikeAI 控制台：约 7 分钟开始查询用户记录，13 分钟内在 3 台同级服务器植入 PHP shell"
summary: |
  **2026 年 12 月 1 日，Microsoft 披露了一起针对某家未具名互联网服务提供商（ISP）的入侵：跨多台 Linux 服务器的快速、自适应活动“与 AI 辅助编排相符”，Microsoft 并将该行动所用基础设施关联到一个由攻击者控制的 CyberStrikeAI 实例。** 行动经一个定制 PHP 应用进入，读取了该应用自身的配置和凭据解码例程，借应用自带的数据库辅助函数复用恢复出的数据库凭据，并在首条可恢复命令后约 7 分钟开始查询用户记录（姓名、地址、电话、账户标识和用户设备的网络标识）。13 分钟内，它借一个同级应用的上传处理程序在 3 台同级服务器上放置了 PHP shell；直接外连失败后，它把另一台同级服务器改成内部中继。被攻陷主机与 2[.]26[.]80[.]51 通信；分析时，该地址及 internet-money[.]xyz 上的 Web 界面是一个 CyberStrikeAI 控制台，后来被换成一个改名为“Hounded”的改版 ARTEX。Microsoft 称 AI 能力辅助了行动的部分环节，但证据不能确立完全自主，也不能确立存在一条连续的端到端命令与控制会话。它还报告了另外 7 起相似入侵，但无法把它们与同一控制台、操作者或基础设施联系起来。
---

# Microsoft 将一起 ISP Linux 入侵关联到 CyberStrikeAI 控制台：约 7 分钟开始查询用户记录，13 分钟内在 3 台同级服务器植入 PHP shell

<sub>Microsoft links an ISP Linux intrusion to a CyberStrikeAI console: subscriber records queried within about seven minutes, PHP shells on three peer servers within 13</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

## 概要

**2026 年 12 月 1 日，Microsoft 披露了一起针对某家未具名互联网服务提供商（ISP）的入侵：跨多台 Linux 服务器的快速、自适应活动“与 AI 辅助编排相符”，Microsoft 并将该行动所用基础设施关联到一个由攻击者控制的 CyberStrikeAI 实例。** 行动经一个定制 PHP 应用进入，读取了该应用自身的配置和凭据解码例程，借应用自带的数据库辅助函数复用恢复出的数据库凭据，并在首条可恢复命令后约 7 分钟开始查询用户记录（姓名、地址、电话、账户标识和用户设备的网络标识）。13 分钟内，它借一个同级应用的上传处理程序在 3 台同级服务器上放置了 PHP shell；直接外连失败后，它把另一台同级服务器改成内部中继。被攻陷主机与 2[.]26[.]80[.]51 通信；分析时，该地址及 internet-money[.]xyz 上的 Web 界面是一个 CyberStrikeAI 控制台，后来被换成一个改名为“Hounded”的改版 ARTEX。Microsoft 称 AI 能力辅助了行动的部分环节，但证据不能确立完全自主，也不能确立存在一条连续的端到端命令与控制会话。它还报告了另外 7 起相似入侵，但无法把它们与同一控制台、操作者或基础设施联系起来。

## 攻击链

```mermaid
flowchart LR
    A["经 ISP Linux 服务器上的定制<br/>PHP 应用获得命令执行"]:::entry
    B["读取应用配置与凭据解码例程；<br/>借应用自带的辅助函数复用恢复出的数据库凭据"]:::step
    C["约 7 分钟：查询用户记录<br/>约 13 分钟：3 台同级服务器被植入 PHP shell；<br/>外连失败后搭建内部中继"]:::step
    D["用户数据暴露；C2 2[.]26[.]80[.]51<br/>是 CyberStrikeAI 控制台（后改为“Hounded”ARTEX）"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**Microsoft 报告了什么。** 在 2026 年 12 月 1 日发布的 Microsoft Security Blog 文章中，Microsoft 研究人员描述了一起针对某互联网服务提供商（未具名，也未说明所在国家）的入侵，跨多台 Linux 系统的活动“与 AI 辅助编排相符”。终端遥测确认了命令、进程、文件操作、数据库查询和特定的传输事件。从首次可恢复的控制台接触到被遏制，整个可观察过程用了几个小时；Microsoft 强调，这些时间只覆盖可观察到的活动，不包括第一个事件之前的任何准备。

**入侵过程。** 行动经一个定制 PHP 应用获得命令执行。最初的命令确认了主机环境、账户、内核和 PHP 限制，随后集中在负责数据库访问的应用组件上。它读取了安全配置、用于解码已存储凭据的例程和数据库连接设置，然后用恢复出的凭据调用应用自带的数据库辅助函数，对另一台主机上的数据库执行 SQL。在首条可恢复命令后约 7 分钟，它开始查询用户记录，内容包括电话号码、账户标识、姓名、地址、接入位置和用户设备的网络标识，并把用户、服务和设备记录联合成紧凑的输出。与此同时，它检查了一个同级应用的上传处理程序，并复用这条路径在 13 分钟内把 PHP shell 放到 3 台同级服务器上。它在服务器上投放原生可执行文件，现场修改一个数据库探测脚本（Microsoft 展示了一个 Oracle 监听器探测脚本，其数据包偏移从 26 字节改为 28 字节、超时从 6 秒改为 8 秒），并在两台同级服务器无法直接连到外部目的地时，几分钟内把第三台网络可达的同级服务器配置成内部中继。

**与 CyberStrikeAI 的关联。** 被攻陷主机与 2[.]26[.]80[.]51 通信。Microsoft 分析这起事件时，该地址及其关联域名 internet-money[.]xyz 上的 Web 界面是一个 CyberStrikeAI 控制台。Microsoft 称，这把该行动关联到一个由威胁行为者控制的 CyberStrikeAI 实例，但并不能说明每个动作是如何执行的，也不能说明操作者与 AI 能力之间如何分工。过去一个月内，操作者在同一基础设施上把控制台换成了一个改名为“Hounded”的改版 ARTEX；由于 ARTEX 被多个互不相关的行为者使用，Microsoft 称这一更换本身并不能把该行动与此前报道的 ARTEX 活动联系起来。The Register 补充称，CyberStrikeAI 的开源版本已于 11 月下旬被其所有者 ThreatBook 停止并从公开仓库中移除。

**其中有多少是 AI。** Microsoft 措辞克制：它“评估 AI 能力辅助了行动的部分环节”，但“证据不能确立完全自主，也不能确立存在一条连续的端到端命令与控制会话”。它把失败后的快速反复调整（账户、服务名、解析器、端口、上传目标、路由），以及几分钟内诊断出被阻断的连接并绕行，视为 AI 辅助编排最有力的迹象；同时也指出遥测无法解释的重复检查和重叠中继。因此本条记录把 AI 工具关联视为已确立，把自主程度视为未定。

**另外 7 起入侵。** Microsoft 还描述了另外 7 起入侵，受害方分别是一个政府机构、一家零售商、一家电信与支付服务商、一家国家铁路运输企业、一所商学院、一所大学和一家共享主机服务商；它们与 ISP 案共享任务 ID 命名模式和 shell 命令模式。Microsoft 评估它们很可能由 AI 驱动的攻击工具实施，但无法把它们关联到已知的 AI 控制台或框架，没有发现共享基础设施，也无法确定是否为同一操作者。本条记录不把它们算作这起事件的一部分。

**未知的部分。** ISP 名称、所在国家和受影响用户数量都没有披露；除行动自身的控制台流量外，Microsoft 没有说明用户数据被送往哪个具体的外部目的地。攻击者归属尚无定论。

**如何定级。** `incident`：Microsoft 依据终端遥测调查的是一起真实入侵。`WEAPON`：攻击者有意从一个 AI 攻击框架控制台运行这次行动。`CRED`：从应用配置中恢复出的数据库凭据被复用于访问另一台主机上的数据库。`EXFIL`：用户记录经行动的命令通道被查询和收集；该通道之外的去向没有描述。`real_harm: true`：真实服务商的用户个人数据被访问。评 `high` 而非 `critical`：只涉及一家未具名服务商，受影响用户数未披露，且在数小时内被遏制。`confidence: A` 依据 Microsoft 自己的调查，BleepingComputer 与 The Register 独立报道。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | Microsoft Security Blog：威胁行为者使用 AI 辅助框架攻击 Linux 系统（2026-12-01） | <https://www.microsoft.com/en-us/security/blog/2026/12/01/threat-actors-use-ai-assisted-framework-to-target-linux-systems-cyberstrike/> |
| 2 | BleepingComputer | <https://www.bleepingcomputer.com/news/security/ai-pentest-tool-used-to-breach-isps-linux-servers-steal-customer-data/> |
| 3 | The Register（2026-12-02） | <https://www.theregister.com/security/2026/12/02/it-only-took-13-minutes-for-miscreants-with-ai-agents-to-compromise-an-isps-servers/5314087> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-12-01`（原始：2026-12-01 Microsoft Security Blog；入侵日期未披露；C2 控制台在“过去一个月内”被换成 ARTEX，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) [`CRED`](../../../../taxonomy/types.md#cred) [`EXFIL`](../../../../taxonomy/types.md#exfil) |
| 评级 | **高** `high` |
| 可信度 | **A**——Microsoft 自己的调查，附终端遥测与指标；BleepingComputer 与 The Register 据此报道 |
| 真实伤害 | 有——一家真实 ISP 的用户个人数据被查询和收集；服务商名称和用户数量未披露 |
| AI 参与 | 已确认 `confirmed`——C2 基础设施是 CyberStrikeAI 控制台，Microsoft 评估 AI 辅助了行动的部分环节；Microsoft 称证据不能确立完全自主 |
| 地区 | [全球](../../../../regions/global.md) |
| 档案 ID | `2026-12-01-microsoft-cyberstrikeai-isp-linux-intrusion` |

<sub>**分类理由：** 一起从攻击者控制的 AI 攻击框架控制台运行的真实入侵（`WEAPON`），恢复出的数据库凭据被复用（`CRED`），用于查询和收集用户记录（`EXFIL`），故为 `incident`、`real_harm: true`。评 `high` 而非 `critical`：一家未具名服务商、规模未披露、数小时内被遏制。`confirmed` 的 AI 参与依据的是与 CyberStrikeAI 控制台的基础设施关联加上 Microsoft 的评估；活动的自主程度被 Microsoft 明确留作未定。另外 7 起相似入侵没有被归于同一操作者，不计入本条。地区取 `GLOBAL`，因为服务商所在国家未披露。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-11-02` [CyberStrikeAI 实战：LLM 编排的入侵在拉美与非洲教育目标处拿下域管理员](../2026-11/2026-11-02-cyberstrikeai-education-latam-africa.md)<br>  <sub>Kaspersky 更早记录的、同一框架用于真实入侵的取证案例</sub>
- `2026-11-05` [“自动驾驶式黑客”：Check Point 从缴获的操作者控制台还原 ARTEX 网络犯罪战役](../2026-11/2026-11-05-artex-hacking-on-autopilot-cybercrime.md)<br>  <sub>操作者后来把控制台换成的框架（“Hounded”）</sub>
- `2026-11-24` [瑞士 NCSC 确认首批成功的 AI agent 网络攻击，包括针对关键基础设施运营方的攻击](../2026-11/2026-11-24-swiss-ncsc-first-ai-agent-attacks.md)<br>  <sub>一周前在确认的攻击中点名 CyberStrikeAI 与 ARTEX 的国家级 CERT</sub>

---

[← English original](../../../2026-12/2026-12-01-microsoft-cyberstrikeai-isp-linux-intrusion.md) · [2026-12 index](../../../2026-12/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
