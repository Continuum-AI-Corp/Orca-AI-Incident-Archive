---
id: 2026-11-10-antifox-artex-fork-iis-to-aws-secrets
lang: zh
source: incidents/2026-11/2026-11-10-antifox-artex-fork-iis-to-aws-secrets.md
title: "Arctic Wolf：与 ARTEX 分支 AntiFox 相关的入侵，从被攻破的 IIS 应用一路打到 AWS 生产密钥"
summary: |
  **2026 年 11 月 10 日，Arctic Wolf Labs 发布警报称，在最近观察到的数起入侵中，托管 AntiFox 界面的阿里云系统与针对面向互联网的 Web 服务及其背后 AWS 环境的已确认恶意行为相关联；AntiFox 是一个开源的中文 agentic 渗透测试平台。** 在一台被攻破的 IIS 服务器上，w3wp.exe 进程创建了一个 ASPX webshell，并执行命令读取 web.config 中的连接字符串和应用设置，把配置和日志文件复制到可从 Web 访问的上传目录；被利用的漏洞没有查明。这些活动使用有效的 AWS 身份（包括 IAM 用户，有时还有被 assume 的 EC2 角色），在多个身份之间轮换，约半小时内发出数百次跨服务 API 调用；虽然大多数被拒绝，但最终对一个生产密钥成功执行了 GetSecretValue。另一起活动中，一个有效身份读取、复制并删除了 S3 对象。Arctic Wolf 12 月 2 日的博客补充称，在一起与 AntiFox 相关的入侵中，一个生产应用密钥被读取后又被修改了 16 次。BleepingComputer 报道，AntiFox 最初是 ARTEX 0.1.1 的分支。AWS 表示其服务“没有被攻破，按设计运行”，攻击者用的是从客户被攻破的应用中取得的凭证。受害方未具名，Arctic Wolf 是通过托管基础设施把这些活动与 AntiFox 联系起来的，并没有说明哪些步骤由 AI agent 执行，因此 AI 参与记为 `unverified`。
---

# Arctic Wolf：与 ARTEX 分支 AntiFox 相关的入侵，从被攻破的 IIS 应用一路打到 AWS 生产密钥

<sub>Arctic Wolf: intrusions tied to AntiFox, an ARTEX fork, went from a compromised IIS web app to AWS production secrets</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

> [!WARNING]
> **AI 参与未经证实。** Arctic Wolf 把这些入侵与 AntiFox 联系起来，依据是来源系统上托管着 AntiFox 界面；其警报没有说明哪些动作是 AI agent 选择或执行的，12 月的博客还指出，仅凭受害方遥测很难判断此类入侵背后的模型。入侵本身由 Arctic Wolf 自己的遥测确认。因此记为 `ai_involvement: unverified`。

## 概要

**2026 年 11 月 10 日，Arctic Wolf Labs 发布警报称，在最近观察到的数起入侵中，托管 AntiFox 界面的阿里云系统与针对面向互联网的 Web 服务及其背后 AWS 环境的已确认恶意行为相关联；AntiFox 是一个开源的中文 agentic 渗透测试平台。** 在一台被攻破的 IIS 服务器上，w3wp.exe 进程创建了一个 ASPX webshell，并执行命令读取 web.config 中的连接字符串和应用设置，把配置和日志文件复制到可从 Web 访问的上传目录；被利用的漏洞没有查明。这些活动使用有效的 AWS 身份（包括 IAM 用户，有时还有被 assume 的 EC2 角色），在多个身份之间轮换，约半小时内发出数百次跨服务 API 调用；虽然大多数被拒绝，但最终对一个生产密钥成功执行了 GetSecretValue。另一起活动中，一个有效身份读取、复制并删除了 S3 对象。Arctic Wolf 12 月 2 日的博客补充称，在一起与 AntiFox 相关的入侵中，一个生产应用密钥被读取后又被修改了 16 次。BleepingComputer 报道，AntiFox 最初是 ARTEX 0.1.1 的分支。AWS 表示其服务“没有被攻破，按设计运行”，攻击者用的是从客户被攻破的应用中取得的凭证。受害方未具名，Arctic Wolf 是通过托管基础设施把这些活动与 AntiFox 联系起来的，并没有说明哪些步骤由 AI agent 执行，因此 AI 参与记为 `unverified`。

## 攻击链

```mermaid
flowchart LR
    A["运行 AntiFox（ARTEX 分支）的阿里云主机<br/>瞄准一个面向互联网的 IIS 应用；<br/>被利用的漏洞不明"]:::entry
    B["w3wp.exe 写入 ASPX webshell；读取 web.config<br/>连接字符串和设置；配置与日志<br/>被复制到 Web 根目录"]:::step
    C["使用取得的 AWS 密钥和 EC2 角色：<br/>约 30 分钟内数百次 API 调用，<br/>多数被拒"]:::step
    D["对生产密钥 GetSecretValue；<br/>密钥被修改 16 次；S3 对象<br/>被读取、复制和删除"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**11 月 10 日的警报。** Arctic Wolf Labs 于 2026 年 11 月 10 日提交到其公开仓库 `wolf-tools` 的警报包称，它正在追踪从公有云基础设施上自托管的 agentic 渗透测试框架（包括 AntiFox）的使用；在最近观察到的数起入侵中，托管 AntiFox 界面的阿里云系统与针对面向互联网的 Web 服务及相关 AWS 环境的已确认恶意行为相关联。有些活动的立足点是一个被攻破的 IIS 应用；另一些活动中，行为者一开始就持有一个来路不明的有效 AWS 凭证。在那台 IIS 服务器上，经 `w3wp.exe` 运行的命令识别了执行上下文，枚举应用目录，用 `icacls` 检查权限，测试能否写入 Web 根目录，用 .NET 配置类解析 `web.config` 中的连接字符串和设置，枚举调试与错误日志目录，并尝试用应用配置里的一个凭证连接内部生产数据库。

**进入 AWS。** 警报称，与 AntiFox 相关的基础设施使用了有效的 IAM 用户，在某些情况下还使用了被 assume 的 EC2 角色，执行身份和权限发现（GetCallerIdentity、GetUser、ListUsers、ListRoles、ListPolicies、ListKeys），并枚举了 IAM、EC2、S3、Lambda、Secrets Manager、KMS、RDS、ECS、EKS、Redshift、Athena、Glue、Systems Manager、API Gateway、CloudWatch、CloudFormation、DynamoDB 和 Amazon Bedrock 等服务。在一起入侵中，来源在多个身份间轮换，约半小时内发出数百次跨服务请求；多数被拒绝，但其中夹着一次对生产密钥成功的 GetSecretValue。另一些活动中，一个有效身份列出存储桶和对象，并执行了 GetObject、CopyObject 和 DeleteObject。警报公布了两个来源 IP 地址、AntiFox Web 界面标题和 banner 哈希、常用端口 TCP/8787，以及观察到的 Boto3/Botocore user agent。

**12 月的后续。** Arctic Wolf 12 月 2 日的博客覆盖其在 10 月 23 日至 11 月 24 日追踪到的 agentic 框架活动，其中描述了一起“与 ARTEX 分支 AntiFox 相关”的入侵：从托管在 EC2 上的一个 IIS 应用获得执行，约两小时内进入 AWS 环境，所用 AWS 凭证来自住宅代理基础设施。六个 IAM 用户在四秒内被验证，几分钟后又验证并使用了一个 EC2 实例角色身份；活动扩展到 Secrets Manager、S3、Lambda、ECR、API Gateway、CloudWatch Logs、SES 和 Bedrock（包括枚举 Bedrock 的模型、agent、action group 和知识库），一个生产应用密钥被读取后又被修改了 16 次。在其中一段操作中，拒绝访问的响应出现后 7 秒即改用一个 EC2 实例角色身份，再过 21 秒出现五次成功修改密钥中的第一次。博客称，在其覆盖的 agentic 框架入侵中，自动分析认为部分脚本样本完全由 AI 生成，但没有把 AntiFox 的具体步骤归于某个 agent。

**AWS 的立场与报道。** BleepingComputer 11 月 11 日的报道（11 月 12 日更新，页面上显示为“Update 12/11”）收录了 Amazon 的声明：“AWS 服务没有被攻破，按设计运行。该研究描述的是威胁行为者用从客户被攻破的应用中取得的凭证访问其 AWS 账户”，并建议实行最小权限、启用 IMDSv2、不要把长期密钥放在应用配置里、开启 GuardDuty；SecurityBrief Australia 把同一声明归于 AWS 高级公关经理 Adam Montgomery。BleepingComputer 称，AntiFox 最初是 ARTEX 0.1.1 的分支，界面为中文，仍可在 GitHub 上获取，已更新到 2.0 版。

**如何定级。** `incident`：Arctic Wolf 根据自己的遥测报告了真实环境中的已确认入侵。`WEAPON`：攻击者从运行 agentic 渗透测试平台的主机发起操作。`CRED`：整条链靠从应用配置中收割的凭证和被盗的 AWS 身份推进。`EXFIL`：一个生产密钥被读取，S3 对象被读取和复制。`real_harm: true`：生产密钥被读取和修改，S3 对象被删除。评 `high` 而非 `critical`：受害方未具名，入侵数量少，AWS 平台本身没有被攻破。`confidence: A` 针对 Arctic Wolf 的一手警报和博客，并有 BleepingComputer、Techzine 和 SecurityBrief 佐证。`ai_involvement: unverified`，见上方警告。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | Arctic Wolf Labs 警报包：AntiFox agentic 渗透测试平台被用于窃取 AWS 凭证并横向移动（GitHub，2026-11-10） | <https://github.com/rtkwlf/wolf-tools/tree/main/pack_alerts/202611-antifox-alibaba-hosted-platforms-facilitate-web-cloud-intrusions> |
| 2 | Arctic Wolf：野外的 agentic 入侵（2026-12-02，包含 AntiFox 从 IIS 到 AWS 案例的后续） | <https://arcticwolf.com/resources/blog/agentic-intrusions-in-the-wild/> |
| 3 | BleepingComputer（2026-11-11；2026-11-12 补充 AWS 声明） | <https://www.bleepingcomputer.com/news/security/hackers-use-antifox-ai-agents-in-aws-credential-theft-attacks/> |
| 4 | Techzine（2026-11-11） | <https://www.techzine.eu/news/security/145751/attackers-use-antifox-ai-penetration-testing-tool-against-aws-environments/> |
| 5 | SecurityBrief Australia（AWS 声明署其发言人之名） | <https://securitybrief.com.au/story/antifox-tool-drives-iis-aws-attacks-arctic-wolf-warns> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-11-10`（原始：Arctic Wolf 警报包 2026-11-10，未给出入侵日期；BleepingComputer 2026-11-11，2026-11-12 补充 AWS 声明；后续博客 2026-12-02，覆盖 2026-10-23→11-24，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) [`CRED`](../../../../taxonomy/types.md#cred) [`EXFIL`](../../../../taxonomy/types.md#exfil) |
| 评级 | **高** `high` |
| 可信度 | **A**——Arctic Wolf 基于自身入侵遥测发布的警报和博客；BleepingComputer、Techzine 与 SecurityBrief 据此报道，并附 AWS 声明 |
| 真实伤害 | 有——生产密钥被读取和修改，S3 对象被读取、复制和删除，应用凭证被收割 |
| AI 参与 | 未经证实 `unverified`——通过托管基础设施与 AntiFox 关联；没有说明哪些步骤由 agent 执行 |
| 地区 | [全球](../../../../regions/global.md) |
| 档案 ID | `2026-11-10-antifox-artex-fork-iis-to-aws-secrets` |

<sub>**分类理由：** 对真实 Web 和 AWS 环境的已确认入侵，从运行 agentic 渗透测试平台的主机发起（`WEAPON`），建立在收割来的凭证上（`CRED`），以读取密钥和复制 S3 数据告终（`EXFIL`），故为 `incident`、`real_harm: true`。评 `high`：受害方未具名、入侵数量少，AWS 本身未被攻破。`ai_involvement: unverified`，因为 AI 关联只建立在基础设施关联上，没有证据说明 agent 做了哪些动作。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-11-11` [Barracuda：一起与 ARTEX 特征吻合的入侵，靠留在某 AI 供应商处的过期未回收密钥，44 小时内横穿约 10 个云账号](2026-11-11-barracuda-artex-stale-ai-vendor-key.md)<br>  <sub>另一起 ARTEX 系入侵，靠被盗密钥在云账号间移动</sub>
- `2026-11-10` [Chainstack：ARTEX 驱动的入侵借一台未设认证、拥有集群管理员权限的内部 MCP 工具服务器打进生产环境](2026-11-10-chainstack-artex-unauthenticated-mcp-server.md)<br>  <sub>同一天披露、打进生产环境的 ARTEX 入侵</sub>
- `2026-10-06` [一款开源 agentic 渗透测试工具（ARTEX）被关联到韩国七家银行的入侵](../2026-10/2026-10-06-artex-ai-south-korea-banks.md)<br>  <sub>原项目随后转为闭源的那起 ARTEX 案件</sub>

---

[← English original](../../../2026-11/2026-11-10-antifox-artex-fork-iis-to-aws-secrets.md) · [2026-11 index](../../../2026-11/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
