---
id: 2026-10-24-perplexity-cairn-autonomous-agent-credential-campaign
lang: zh
source: incidents/2026-10/2026-10-24-perplexity-cairn-autonomous-agent-credential-campaign.md
title: "Perplexity 挡住一个搜寻 Amazon Bedrock 凭据的自主 Cairn agent；攻击者暴露的服务器显示它已入侵另外两家公司"
summary: |
  **2026 年 12 月 2 日，Perplexity 披露：2026 年 10 月下旬至 11 月上旬，一名操作者用基于开源 Cairn 框架的自主 agent 攻击其基础设施，目标是拿到能通过 Amazon Bedrock 调用两款前沿模型的云服务或服务凭据。** 该 agent 轮换使用了 40 多个一次性邮箱账号和约 290 个住宅与云代理地址，针对链接抓取功能探测服务器端请求伪造（SSRF），扫描对象存储和 API 路径，并尝试提权和跨租户访问；探测在 11 月 2 日达到高峰，13 分钟内约 48,000 次请求。Perplexity 称，其出站 URL 校验和授权检查拦下了每一次探测，攻击者没有访问到任何内部服务、客户数据或平台机密。探测指向攻击者的一台服务器 185.87.121[.]140，其上未经认证的目录列表暴露了 1 万多个文件，其中包括针对另外两家公司、仍在运行的 Cairn 工作区。按 agent 自己在那里留下的记录：在 A 公司，它在已删除的 git 历史中找到一个仍有效的客户 OAuth 凭据，接管了该客户工作区的管理权限，截获了一个存储的 Git 令牌，并拿到短期 AWS 工作负载凭据；在 B 公司，它登录了演示环境上一个暴露的管理 API，收集了密码库、Kubernetes 机密和 EC2 实例角色凭据。两者都没能拿到 Bedrock 访问权。Perplexity 于 11 月 4 日通知了这两家公司，并提醒 agent 可能误读响应或夸大部分访问的程度。
---

# Perplexity 挡住一个搜寻 Amazon Bedrock 凭据的自主 Cairn agent；攻击者暴露的服务器显示它已入侵另外两家公司

<sub>Perplexity fends off an autonomous Cairn agent hunting Amazon Bedrock credentials; the attacker's exposed server showed it had already broken into two other companies</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square)

## 概要

**2026 年 12 月 2 日，Perplexity 披露：2026 年 10 月下旬至 11 月上旬，一名操作者用基于开源 Cairn 框架的自主 agent 攻击其基础设施，目标是拿到能通过 Amazon Bedrock 调用两款前沿模型的云服务或服务凭据。** 该 agent 轮换使用了 40 多个一次性邮箱账号和约 290 个住宅与云代理地址，针对链接抓取功能探测服务器端请求伪造（SSRF），扫描对象存储和 API 路径，并尝试提权和跨租户访问；探测在 11 月 2 日达到高峰，13 分钟内约 48,000 次请求。Perplexity 称，其出站 URL 校验和授权检查拦下了每一次探测，攻击者没有访问到任何内部服务、客户数据或平台机密。探测指向攻击者的一台服务器 185.87.121[.]140，其上未经认证的目录列表暴露了 1 万多个文件，其中包括针对另外两家公司、仍在运行的 Cairn 工作区。按 agent 自己在那里留下的记录：在 A 公司，它在已删除的 git 历史中找到一个仍有效的客户 OAuth 凭据，接管了该客户工作区的管理权限，截获了一个存储的 Git 令牌，并拿到短期 AWS 工作负载凭据；在 B 公司，它登录了演示环境上一个暴露的管理 API，收集了密码库、Kubernetes 机密和 EC2 实例角色凭据。两者都没能拿到 Bedrock 访问权。Perplexity 于 11 月 4 日通知了这两家公司，并提醒 agent 可能误读响应或夸大部分访问的程度。

## 攻击链

```mermaid
flowchart LR
    A["一条操作者提示：为两款前沿模型<br/>拿到 AWS 密钥或 Bedrock bearer 令牌"]:::entry
    B["Cairn worker（Kali 中的 CLI 编码 agent）<br/>在仓库、git 历史和镜像中搜寻密钥；<br/>借约 290 个代理注册一次性账号"]:::step
    C["Perplexity：SSRF、存储与 API 扫描，<br/>11-02 13 分钟约 48,000 次请求，全部被拦"]:::step
    D["A、B 两家公司：工作区管理权、Git 令牌、<br/>K8s 机密、短期 AWS 与 EC2 角色凭据；<br/>未获 Bedrock 访问"]:::impact
    A --> B --> C
    B --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**Perplexity 报告了什么。** 在 2026 年 12 月 2 日发布的文章中，Perplexity 称有攻击者在 2026 年 10 月下旬至 11 月上旬用一个由大模型驱动的自主 agent 攻击其基础设施。公司的 agent 平台 Perplexity Computer 于 11 月 2 日在应用日志中发现探测并上报安全团队，随后按共享 IP、一次性邮箱域名和回连主机把这些一次性账号归并到一起。Perplexity 的时间线（UTC）：10 月 24–28 日，创建首批一次性账号并进行低频侦察；11 月 2 日，高频 SSRF 与 API 扫描开始，触发告警；11 月 3 日，开始专门监控并增加封锁；11 月 4 日，发现攻击者的服务器，通知其他受害方，攻击者转用代理；11 月 5 日，主动响应结束；11 月 6–8 日，最后一批一次性账号于 11 月 6 日创建，探测停止。Perplexity 的流量图覆盖 10 月 24 日至 11 月 7 日；CSO Online 给出的时间是 10 月 24 日至 11 月 8 日。

**它在 Perplexity 做了什么。** 11 月 2 日规模最大的一轮扫描在 13 分钟内发出约 48,000 次请求，覆盖约 28,000 条猜测的路径，速率超过每秒 200 次；11 月 3 日两轮各 15 分钟的扫描分别发出约 9,300 和 12,700 次请求，全部返回 404。对象存储探测在 14 小时内对 3,300 多个键产生了 3,681 次失败的查询。手法包括带 DNS 重绑定和 IP 格式变形的 SSRF、路径发现、提权和跨租户尝试。到 11 月 4 日，agent 已用过 40 多个一次性邮箱账号和约 290 个代理地址。Perplexity 称，出站 URL 校验和授权检查拦下了每一次探测，“两周的活动中，攻击者没有访问到任何内部服务、私有客户数据或平台机密”。

**攻击者的服务器。** 多次 SSRF 和回连探测都指向 185.87.121[.]140。对其全部 TCP 端口的扫描发现 207 个开放端口，几乎都是临时起的 Python HTTP 服务，其中 29 个提供未经认证的目录列表，共 1 万多个文件。里面存放着 Cairn 行动工作区，其操作者提示要求拿到 AWS 密钥或 Bedrock bearer 令牌，并点名了一款主用和一款备用模型。Cairn 把 worker 作为 CLI 编码 agent 运行在 Kali Linux 容器中；在 A 公司的任务图里，一条提示在 19.5 小时内扩展为 277 个意图（其中 276 个由 agent 自己创建）和 265 条记录的事实，最多 14 个任务并行。Perplexity 称这台主机“几乎可以肯定只是一个更大行动的一小部分”。

**A 公司与 B 公司。** 在针对 A 公司的行动中，agent 在已删除的 git 历史里找到一个仍有效的客户 OAuth 凭据，接管了该客户工作区的管理权限，在托管计算资源上运行代码，访问了受 IP 白名单保护的内部端点，截获了一个存储的 Git 令牌，并拿到短期 AWS 工作负载凭据，但这些凭据无权调用 Bedrock。在针对 B 公司的行动中，它登录了演示环境上一个暴露的管理 API，部署了一个常驻命令执行器（15 小时内记录约 1,000 次回连），收集了本地密码库、Kubernetes 机密和 EC2 实例角色凭据；它保存下来的、经 B 公司 Bedrock 代理调用模型的尝试都被拒绝。Perplexity 在 11 月 4 日、行动仍在进行时向两家公司的安全团队发送了报告和指标。两家公司均未具名。

**注意事项。** A、B 两家公司的发现来自 agent 自己压缩记录的笔记，Perplexity 提醒“agent 可能误读响应，或夸大部分访问的程度”。Perplexity 没有拿恢复出的凭据去测试第三方系统，只有 A 公司的目录保留了完整的任务图，Cairn 的控制平面也不可见。CSO Online 把这些内容作为 Perplexity 的说法报道，而非经独立核实的事实。

**幕后是谁。** 没有任何来源点名操作者；Perplexity 称，提示表明操作者想要前沿模型的 Bedrock 访问权，“但没有说明用途”。Perplexity 称 Cairn“最近在其他攻击行动中也被观察到”，并链接了 Google 威胁情报等报告；BleepingComputer 提到此前有人滥用 Cairn 利用零日漏洞拿下服务器 root 权限。两者都没有把这次行动与那些案例中的操作者联系起来，本条记录也不这样做。

**如何定级。** `incident`：一场针对 Perplexity 和另外两家公司的真实行动，依据 Perplexity 的日志和攻击者自己的文件记录。`WEAPON`：操作者有意把一个自主 agent 框架对准目标。`CRED`：行动目的是窃取凭据，且在 A、B 两家公司拿到了 OAuth、Git、Kubernetes 和云凭据。`real_harm: true`：按 agent 的记录，两家公司被入侵、凭据被拿走，尽管 Perplexity 本身没有被攻破。评 `high` 而非 `critical`：Perplexity 未被攻破，两家受害公司未具名，其受害程度依赖 agent 自己的笔记，也没有报告 Bedrock 访问或后续损害。`confidence: A`：防御方自己的详细说明，BleepingComputer、CSO Online、Infosecurity Magazine 与 iThome 均有报道。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | Perplexity：Perplexity 如何防御一个自主 AI 攻击者（2026-12-02） | <https://www.perplexity.ai/hub/blog/how-perplexity-defended-against-an-autonomous-ai-attacker> |
| 2 | BleepingComputer（2026-12-02） | <https://www.bleepingcomputer.com/news/security/autonomous-ai-attack-targeted-perplexity-to-steal-cloud-credentials/> |
| 3 | CSO Online（2026-12-03） | <https://www.csoonline.com/article/4256164/perplexity-caught-an-ai-attacker-casing-its-cloud.html> |
| 4 | Infosecurity Magazine | <https://www.infosecurity-magazine.com/news/attacker-bombards-perplexity-ai/> |
| 5 | iThome（台湾） | <https://www.ithome.com.tw/news/180999> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-10-24` → `2026-11-08`（原始：Perplexity 时间线，UTC：10-24 至 10-28 创建账号并低频侦察；11-02 高峰；11-06 创建最后一批账号，11-06 至 11-08 探测停止；其流量图覆盖 10-24 至 11-07；CSO Online 给出 10-24 至 11-08；2026-12-02 披露，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) [`CRED`](../../../../taxonomy/types.md#cred) |
| 评级 | **高** `high` |
| 可信度 | **A**——Perplexity 自己的调查，附日志、时间线与指标；BleepingComputer、CSO Online、Infosecurity Magazine 与 iThome 独立报道 |
| 真实伤害 | 有——按 agent 自己的记录，两家未具名公司被入侵、凭据被拿走；Perplexity 本身未被攻破 |
| AI 参与 | 已确认 `confirmed`——行动在 Cairn agent 框架上自主运行，worker 是 CLI 编码 agent |
| 地区 | [美国](../../../../regions/us.md) · [全球](../../../../regions/global.md) |
| 档案 ID | `2026-10-24-perplexity-cairn-autonomous-agent-credential-campaign` |

<sub>**分类理由：** 操作者有意把一个自主 agent 框架对准目标（`WEAPON`），意在窃取云与 AI 服务凭据，并在两家公司得手（`CRED`），故为 `incident`、`real_harm: true`。评 `high` 而非 `critical`：被点名的目标守住了，两家受害公司未具名、其受害程度依赖 agent 自己的笔记，也没有报告 Bedrock 访问或进一步损害。地区：Perplexity 取 `US`；另两家公司所在地未披露，故加 `GLOBAL`。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-10-27` [攻击者在野劫持暴露的 Cairn AI-agent 面板，植入 SSH 密钥、Poseidon 植入体并窃取 API 密钥](2026-10-27-cairn-exposed-agent-panels-hijacked.md)<br>  <sub>同一时期在野暴露的 Cairn 基础设施</sub>
- `2026-11-12` [Unit 42：CL-STA-1238 用 Cairn 对至少 19 家机构自主执行 25 次行动，攻破其中 10 家](../2026-11/2026-11-12-unit42-cl-sta-1238-cairn-campaign.md)<br>  <sub>另一场 Cairn 行动；没有来源把它与本案操作者联系起来</sub>
- `2026-11-16` [GTIG：全自动的“exploit_agent”漏洞利用流水线，以及疑似朝鲜团伙改写 Claude Code 设置文件投放 SOMBERMEME 后门](../2026-11/2026-11-16-gtig-exploit-agent-claude-code-settings-backdoor.md)<br>  <sub>Perplexity 引用的、记录 Cairn 用于其他攻击行动的 Google 报告</sub>
- `2026-11-20` [Amazon：某中国关联攻击者的 Cairn AI agent 自行发现并利用 MONAI Label 零日漏洞，拿下一所大学服务器的 root](../2026-11/2026-11-20-cairn-agents-monai-label-zero-day.md)<br>  <sub>BleepingComputer 提到的此前 Cairn 零日案例；未声称与本案操作者有关</sub>
- `2026-11-13` [亚马逊 MadPot 诱捕网络截获 ARTEX agent 窃取 AI 凭据、用偷来的密钥支付自身推理费用，并尝试用深度伪造绕过加密货币交易所 KYC](../2026-11/2026-11-13-amazon-madpot-artex-ai-key-theft-deepfake-kyc.md)<br>  <sub>agent 搜寻 AI 服务凭据来支付自身模型访问</sub>

---

[← English original](../../../2026-10/2026-10-24-perplexity-cairn-autonomous-agent-credential-campaign.md) · [2026-10 index](../../../2026-10/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
