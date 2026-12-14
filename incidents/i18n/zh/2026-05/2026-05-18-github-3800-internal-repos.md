---
id: 2026-05-18-github-3800-internal-repos
lang: zh
source: incidents/2026-05/2026-05-18-github-3800-internal-repos.md
title: "经被投毒的 Nx Console 扩展，GitHub 内部约 4,300 个仓库被攻陷（最初报告为 3,800 个），11 个仓库的机密被导出"
summary: |
  起点是 VS Code 扩展 **Nx Console v18.95.0** 的恶意版本 —— **仅暴露 18 分钟**，就感染了 GitHub 员工工作站。攻击者（TeamPCP / UNC6780）外带内部源码与数据。GitHub 轮换机密与 **GitHub Enterprise Server 签名密钥**，要求企业客户手动更新。**2026 年 12 月 10 日更新：** 经第三方审查被复制的数据后，GitHub 把被盗仓库数定为约 4,300 个（其中 3,566 个是用该员工被盗的 GitHub CLI OAuth 令牌以压缩包形式下载的，其余是用该令牌和被攻陷的机器人账号凭据克隆的），并称攻击者在 11 个内部仓库中运行了未经授权的 GitHub Actions 工作流来打印其中的机密，随后删除了运行记录。部分内部仓库存有少量客户提供的信息，包括姓名和业务联系方式，GitHub 当天通知了受影响的企业客户；它没有发现攻击者访问客户的企业、组织或仓库
---

# 经被投毒的 Nx Console 扩展，GitHub 内部约 4,300 个仓库被攻陷（最初报告为 3,800 个），11 个仓库的机密被导出

<sub>About 4,300 internal GitHub repositories compromised via a poisoned Nx Console extension (first reported as 3,800); secrets dumped from 11 repositories</sub>

![severity: critical](https://img.shields.io/badge/severity-critical-88091D?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-D1394B?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: SUPPLY](https://img.shields.io/badge/type-SUPPLY-B08528?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-B08528?style=flat-square)

## 概要

起点是 VS Code 扩展 **Nx Console v18.95.0** 的恶意版本 —— **仅暴露 18 分钟**，就感染了 GitHub 员工工作站。攻击者（TeamPCP / UNC6780）外带内部源码与数据。GitHub 轮换机密与 **GitHub Enterprise Server 签名密钥**，要求企业客户手动更新。**2026 年 12 月 10 日更新：** 经第三方审查被复制的数据后，GitHub 把被盗仓库数定为约 4,300 个（其中 3,566 个是用该员工被盗的 GitHub CLI OAuth 令牌以压缩包形式下载的，其余是用该令牌和被攻陷的机器人账号凭据克隆的），并称攻击者在 11 个内部仓库中运行了未经授权的 GitHub Actions 工作流来打印其中的机密，随后删除了运行记录。部分内部仓库存有少量客户提供的信息，包括姓名和业务联系方式，GitHub 当天通知了受影响的企业客户；它没有发现攻击者访问客户的企业、组织或仓库

## 攻击链

```mermaid
flowchart LR
    E["被投毒的包 / 仓库 / agent 配置"]:::entry
    S0["开发者或 agent 自动安装"]:::step
    S1["agent 取用并调用"]:::step
    I["凭据被滥用"]:::impact
    E --> S0 --> S1 --> I
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**更新（2026 年 12 月 10 日）——GitHub 完成审查。** 第三方机构审查完被复制的数据后，GitHub 首席信息安全官 Alexis Wales 发布《Update on the May 2026 GitHub security incident》。*根因与时间线。* 5 月 18 日，一名 GitHub 员工安装的 Nx Console 扩展自动更新到了恶意的 v18.95.0；这一版本是“针对 Nx 生态的更大范围供应链攻击的一部分”，被发布到 Visual Studio Marketplace。约 15:21 UTC，它收集了该员工的 GitHub CLI OAuth 令牌并发往攻击者的基础设施。几分钟内，攻击者向内部仓库推送 GitHub Actions 工作流，打印出这些工作流可用的仓库和组织机密，随后删除了运行记录；攻击者用该令牌以及从第一批工作流中拿到的机器人账号凭据重复这一手法，共波及 11 个内部仓库；GitHub 靠审计日志中记录的每次运行所传递的机密，准确查明了哪些机密外泄。16:48 至 17:47 UTC，攻击者把 3,566 个私有内部仓库以压缩包形式下载，又克隆了若干个；再加上用被攻陷的机器人凭据克隆的部分，总数约为 4,300 个（“经进一步取证分析”，由 5 月报告的约 3,800 个上调）。5 月 19 日和 20 日，攻击者用一个内部自动化账号令牌和若干 Slack 机器人令牌，在 GitHub 内部 API 和 Slack 工作区中搜寻更多机密，被诱饵令牌（canary token）发现。5 月 18 日 16:45 UTC 自动检测告警，距入侵约 85 分钟；GitHub 安全团队在 19:58 吊销了被盗的 OAuth 令牌（攻击者在 19:57 至 22:55 UTC 之间仍用机器人凭据运行导出机密的工作流）；5 月 20–21 日在轮换高风险凭据期间暂停生产部署约 8 小时；GitHub 认为事件自 5 月 23 日起已被控制。*影响。* GitHub 没有发现攻击者访问客户企业、组织或仓库的证据。部分内部仓库存有“少量客户提供的信息，主要是运营和管理信息”，有些包括姓名和业务联系方式；GitHub 于 12 月 10 日直接通知了受影响的企业客户，未被联系的组织即未发现此类信息。一个被复制的仓库存有 GitHub Enterprise Server 更新包的签名私钥，已提前单独轮换（5 月 26 日发布了管理员指引）。GitHub 在其设备中另发现一台受影响的设备；对被复制源码的扫描发现少量漏洞，均不可达、未对外暴露。*改进措施。* 员工设备上的 VS Code 扩展实行白名单和自动更新管控；自动吊销行为异常的令牌；工作流日志不能再通过删除运行记录抹掉；约 1,950 个内部仓库中的第三方 Actions 固定到完整提交 SHA（自 6 月 10 日起强制）；Slack 应用限定在可信网络内使用；建立合作方提出账号处置请求的流程。

**其他报道及分歧。** The Hacker News、BleepingComputer 和 GovInfoSecurity（均为 12 月 11 日）报道了 4,300 这一数字、11 个仓库和客户通知。关于攻击者自己的说法，它们有分歧：BleepingComputer（引用 KELA）和 GovInfoSecurity 称 TeamPCP 声称拿到约 4,000 个仓库，The Hacker News 则说该声称约为 3,800 个，GitHub 称其“方向上一致”。GitHub 的更新没有点名攻击者，The Hacker News 和 BleepingComputer 都指出了这一点；本条中的 TeamPCP 归属依据的是该团伙自己的声称。GovInfoSecurity 称恶意扩展上架了 11 分钟，The Hacker News 称它在“一小时内”被撤下；Nx 的公告给出的是在 Visual Studio Marketplace 上约 18 分钟（12:30 至 12:48 UTC）、在 OpenVSX 上约 36 分钟，本条保留 Marketplace 18 分钟的说法。GovInfoSecurity 所说用机器人凭据克隆了 700 个仓库，不见于 GitHub 原文。The Hacker News 补充称，据 CVE 记录，该恶意扩展被编号为 CVE-2026-48027（CVSS 9.3），自 5 月 27 日起列入 CISA KEV 目录；Nx 贡献者的令牌是在 5 月 11 日的 TanStack npm 投毒中被盗的。

**关于 AI 参与。** GitHub 12 月的更新和 Nx 的公告都没有描述这次入侵中有 AI 或 agent 成分；GitHub 文中唯一提到 AI 的地方，是它自己用 AI 辅助扫描被复制的代码。本条的 `ai_involvement` 是最初写入时设定的，本次更新不作改动。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | nx-console 公告 | <https://github.com/nrwl/nx-console/security/advisories/GHSA-c9j4-9m59-847w> |
| 2 | GitHub Blog | <https://github.blog/security/investigating-unauthorized-access-to-githubs-internal-repositories/> |
| 3 | SecurityWeek | <https://www.securityweek.com/github-confirms-hack-impacting-3800-internal-repositories/> |
| 4 | GitHub 博客（Alexis Wales）：2026 年 5 月 GitHub 安全事件的最新情况（2026-12-10） | <https://blog.github.com/security/update-on-the-may-2026-github-security-incident/> |
| 5 | The Hacker News（2026-12-11；直接访问返回 403，经 Wayback 阅读） | <https://thehackernews.com/2026/12/github-confirms-enterprise-customer.html> |
| 6 | BleepingComputer（2026-12-11；直接访问返回 403，经 Wayback 阅读） | <https://www.bleepingcomputer.com/news/security/github-says-hackers-breached-4-300-internal-repos-in-may-incident/> |
| 7 | GovInfoSecurity（2026-12-11） | <https://www.govinfosecurity.com/github-confirms-wider-impact-supply-chain-hack-in-may-a-33688> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-05-18`（原文：2026-05-18，精度 `day`） |
| 性质 | 真实事故 `incident` |
| 类型 | [`SUPPLY`](../../../../taxonomy/types.md#supply) 供应链投毒 · [`CRED`](../../../../taxonomy/types.md#cred) 凭据滥用 |
| 严重度 | **严重** `critical` |
| 可信度 | **A** — 一手来源（厂商 / 受害方 / 执法 / 官方报告） |
| 真实伤害 | 是 |
| AI 参与 | 已确认 `confirmed` |
| 地区 | [全球](../../../../regions/global.md) |
| 档案编号 | `2026-05-18-github-3800-internal-repos` |

<sub>**判定依据**：真实事故，有确认的受害方。 判 `critical`：确认的真实损害达到多组织 / 政府 / 关键基础设施 / 供应链蠕虫级别，或属首次出现且有真实受害方的能力里程碑。 分级口径见 [taxonomy/severity.md](../../../../taxonomy/severity.md) 与 [taxonomy/confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关

**所属专题**：[agent 供应链投毒](../../../../topics/agent-supply-chain.md)

**同类条目**：

- `2026-05-19` [TrapDoor：跨三个生态投毒，专门污染 AI 助手配置](../../../2026-05/2026-05-19-trapdoor-poisons-agent-configs.md)<br>  <sub>TrapDoor: poisoning three ecosystems to corrupt AI assistant configs</sub>
- `2026-05-21` [Composio：agent 自动化本身成了提权路径](../../../2026-05/2026-05-21-composio-agent-automation-privesc.md)<br>  <sub>Composio: agent automation itself becomes the privilege-escalation path</sub>
- `2026-05-11` [TanStack npm "Mini Shai-Hulud"](../../../2026-05/2026-05-11-tanstack-npm-mini-shai.md)<br>  <sub>TanStack npm "Mini Shai-Hulud"</sub>
- `2026-05-04` [Braintrust 的 AWS 账号被攻陷，要求全体客户轮换 AI 密钥](../../../2026-05/2026-05-04-braintrust-aws-zhang-hao-gong.md)<br>  <sub>Braintrust's AWS account compromised, all customers told to rotate AI keys</sub>

---

[← English original](../../../2026-05/2026-05-18-github-3800-internal-repos.md) · [2026-05 index](../../../2026-05/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
