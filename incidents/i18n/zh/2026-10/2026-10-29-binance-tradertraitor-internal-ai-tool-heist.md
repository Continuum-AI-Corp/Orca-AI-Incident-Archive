---
id: 2026-10-29-binance-tradertraitor-internal-ai-tool-heist
lang: zh
source: incidents/2026-10/2026-10-29-binance-tradertraitor-internal-ai-tool-heist.md
title: "币安称朝鲜 TraderTraitor 借一款内部 AI 工具控制两名钱包工程师的电脑，最终盗走约 63.4 亿美元"
summary: |
  **币安称，2026 年 10 月 29 日攻击者滥用一项内部钱包签名服务，从其热钱包转走约 63.4 亿美元的数字资产；此前在 10 月 20 日，攻击者“使用一款内部 AI 工具取得了对”两名钱包工程师电脑的控制，其中一人的电脑上存有容器部署令牌。** FBI 于 10 月 31 日将这起盗窃归于朝鲜的“TraderTraitor”活动。币安 11 月 3 日的初步报告描述了一场多阶段行动：6 月，一名钱包 DevOps 工程师为安装一款流行的 AI 编程工具，装上了被篡改的 Homebrew 安装包，钱包团队因此暴露在攻击者视野中；9 月，另一名工程师在工作电脑上运行了假招聘面试给出的恶意“作业”代码仓库，恶意软件未被检测到；攻击者再从这台电脑借内部 AI 工具控制了另外两名工程师的电脑；10 月 29 日，攻击者用窃得的凭据部署容器、触发针对签名服务的脚本，并利用以太坊 EIP-7702 授权，在提现暂停后仍继续转移资金。约 28.5 亿美元被冻结或拦截；币安称损失由其自行承担，截至 10 月 31 日已补足 98% 受影响的代币资产。其整改措施之一是“重建受影响的内部 AI 工具及访问控制”。币安没有说出这款工具的名称和用途，也没有解释攻击者如何利用它，因此它是否具备 agent 能力并不清楚。朝鲜称 FBI 的归因是“严重的政治挑衅”。
---

# 币安称朝鲜 TraderTraitor 借一款内部 AI 工具控制两名钱包工程师的电脑，最终盗走约 63.4 亿美元

<sub>Binance says North Korea's TraderTraitor used an internal AI tool to take over two wallet engineers' computers on the way to a $6.34 billion theft</sub>

![severity: critical](https://img.shields.io/badge/severity-critical-88091D?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: INFRA](https://img.shields.io/badge/type-INFRA-3C6E8F?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square)

## 概要

**币安称，2026 年 10 月 29 日攻击者滥用一项内部钱包签名服务，从其热钱包转走约 63.4 亿美元的数字资产；此前在 10 月 20 日，攻击者“使用一款内部 AI 工具取得了对”两名钱包工程师电脑的控制，其中一人的电脑上存有容器部署令牌。** FBI 于 10 月 31 日将这起盗窃归于朝鲜的“TraderTraitor”活动。币安 11 月 3 日的初步报告描述了一场多阶段行动：6 月，一名钱包 DevOps 工程师为安装一款流行的 AI 编程工具，装上了被篡改的 Homebrew 安装包，钱包团队因此暴露在攻击者视野中；9 月，另一名工程师在工作电脑上运行了假招聘面试给出的恶意“作业”代码仓库，恶意软件未被检测到；攻击者再从这台电脑借内部 AI 工具控制了另外两名工程师的电脑；10 月 29 日，攻击者用窃得的凭据部署容器、触发针对签名服务的脚本，并利用以太坊 EIP-7702 授权，在提现暂停后仍继续转移资金。约 28.5 亿美元被冻结或拦截；币安称损失由其自行承担，截至 10 月 31 日已补足 98% 受影响的代币资产。其整改措施之一是“重建受影响的内部 AI 工具及访问控制”。币安没有说出这款工具的名称和用途，也没有解释攻击者如何利用它，因此它是否具备 agent 能力并不清楚。朝鲜称 FBI 的归因是“严重的政治挑衅”。

## 攻击链

```mermaid
flowchart LR
    A["6 月：钱包 DevOps 工程师 A 为装 AI 编程工具<br/>装上被篡改的 Homebrew；<br/>钱包团队暴露"]:::entry
    B["9 月：工程师 B 在工作电脑上运行假面试的<br/>“作业”仓库；未被检测的恶意软件<br/>替换了 pyenv 组件"]:::step
    C["10 月 20 日：攻击者从 B 的电脑借内部 AI 工具<br/>控制 A 和 C 的电脑；<br/>在 A 的电脑上找到部署令牌"]:::step
    D["10 月 29 日：在 C 的电脑上用 A 的凭据部署容器；<br/>脚本滥用钱包签名服务；<br/>EIP-7702 授权持续转走资金"]:::step
    E["约 63.4 亿美元受影响，约 28.5 亿美元<br/>被冻结或拦截；FBI：朝鲜 TraderTraitor"]:::impact
    A --> B --> C --> D --> E
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**盗窃经过。** 币安报告称，攻击者“exploited unauthorized access to an internal wallet signing service to initiate transactions outside the normal withdrawal process”（利用对一项内部钱包签名服务的未授权访问，在正常提现流程之外发起交易）。10 月 29 日 20:05 至 20:09 UTC，币安五个热钱包向攻击者控制的地址转出 2.3346 亿 XRP；Solana 和 Optimism 上的热钱包转出约 970,500 SOL 和 4,420 万 OP；另一个热钱包转出 18,270 BTC。攻击者随后借签名服务滥用以太坊的 EIP-7702 授权机制，提交 50 笔签名交易建立恶意委托，让攻击者控制的合约获得对一个币安热钱包的部分执行权。这些授权存在于链上，暂停提现并不能让它们失效；而该热钱包使用多方计算（MPC），没有可用来立即撤销授权的单一私钥。最后一笔未授权转账（2,961.9 ETH）于 23:56 UTC 上链确认；10 月 30 日 00:10 UTC，币安清除了 Binance14 热钱包上的委托。

**币安所述的入侵路径。** 2026 年 6 月，钱包 DevOps 工程师 A“downloaded a tampered Homebrew installation in order to install a popular AI coding tool after searching for it on a search engine”（在搜索引擎上搜索一款流行的 AI 编程工具后，下载了被篡改的 Homebrew 安装包来安装它）；币安发现异常、更换设备并轮换凭据，但 A 的岗位及其钱包团队同事已暴露。9 月，软件工程师 B 在一个正规求职平台上被一名假冒的“项目总监”联系，经过两轮安排好的面试后，被要求把一个“作业”代码仓库下载到工作电脑上；其中的代码在安装过程中运行，把 Homebrew 下的 pyenv 组件替换为恶意版本，并连接攻击者服务器。币安称这是端点工具未能检测到的“0-day malware”。随后在 10 月 20 日：“The attacker leveraged the compromised computer of engineer B and used an internal AI tool to gain control over the Wallet DevOps Engineer A and another Wallet Software Engineer C. The attacker soon discovered Wallet DevOps Engineer A had a container deployment permission token on his computer.”（攻击者利用被攻陷的工程师 B 的电脑，使用一款内部 AI 工具取得了对钱包 DevOps 工程师 A 和另一名钱包软件工程师 C 的控制。攻击者很快发现 A 的电脑上有容器部署权限令牌。）10 月 29 日 17:15 至 19:56，攻击者登录 C 的电脑，使用从 A 处窃得的凭据部署容器，并触发恶意脚本发起攻击。

**内部 AI 工具：已知与未知。** 币安报告里关于它的只有上面两句话和一条整改措施“Rebuilt the affected internal AI tool and access controls”（重建受影响的内部 AI 工具及访问控制）。StepSecurity 指出“Binance has not named the internal AI tool or explained how the attacker used it to reach other machines”（币安没有说出这款内部 AI 工具的名称，也没有解释攻击者如何借它到达其他机器）；CSO 称币安“did not clarify the purpose of this tool in its report or to CSO”（无论在报告中还是对 CSO 都没有说明这款工具的用途），并认为一名被攻陷的用户就能用它进入其他工程师的电脑，说明其权限过宽或缺乏恰当的访问控制。IPA 12 月号快报同样记录了币安未公开工具名称及到达其他机器的方式。没有任何公开材料说明这款工具是能执行操作的 agent、连接到工程师机器的助手，还是别的东西。AI 参与记为 `confirmed`，是因为币安自己说攻击者在入侵中使用了 AI 工具；该工具是否具备 agent 性质并不清楚。

**归因与否认。** FBI 于 10 月 31 日表示，朝鲜“was responsible for the theft of more than $6 billion USD in virtual assets from cryptocurrency exchange Binance, on or about October 29, 2026”（应对 2026 年 10 月 29 日前后从加密货币交易所币安盗走逾 60 亿美元虚拟资产负责），将这一活动称为“TraderTraitor”，并公布洗钱地址，要求节点运营方、交易所、DeFi 服务和区块链分析公司拦截相关交易。币安报告转述了 FBI 的结论，并称其安全团队 2026 年内共发现并阻止了 57 起疑似与朝鲜有关的网络威胁。The Block 报道，金正恩的妹妹称 FBI 的说法是“grave political provocation”（严重的政治挑衅）。

**数字差异。** 币安 11 月 3 日报告给出的数字是约 63.4 亿美元受影响、约 28.5 亿美元被冻结或拦截，“subject to reconciliation and market price volatility”（以对账和市场价格波动为准）。StepSecurity 指出，这修正了此前约 30 亿美元被冻结、补足 90% 的估计。FBI 的说法是“逾 60 亿美元”；The Block 的标题和导语把被盗金额取整为 63 亿美元。补足是指币安用自有资金替用户补上资产，并不等于追回被盗资金。

**处置与整改。** 币安称已在新环境中重建受影响的钱包系统，重建内部 AI 工具及访问控制，更换受影响设备，注销相关工程师的凭据和令牌，对全体员工设备做了加强扫描，扩大基于 AI 的行为异常检测，并收紧钱包服务风控。它正聘请独立公司复核事件，并称部分技术细节将保密。

**未知的部分。** 这款 AI 工具的名称、用途、权限以及攻击者如何操控它；工具是否直接暴露了凭据；6 月那次下载本想安装的是哪款 AI 编程工具；独立复核的结论。

**如何定级。** `incident`：全球最大的加密货币交易所确认发生盗窃。`WEAPON`：按受害方的说法，攻击者用一款 AI 工具控制了更多机器；`INFRA`：跳板是受害方自己的内部 AI 工具，它能触及工程师的电脑；`CRED`：被盗的容器部署令牌和凭据打开了签名服务。评 `critical`：数十亿美元的确认损失，并被归于国家行为体。`confidence: A`：受害方自己的报告和 FBI 通告，StepSecurity、The Block、CSO 与 IPA 据此报道。`ai_involvement: confirmed` 依据币安自己的说法，其局限见上文。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | 币安：29 October 2026 Binance Security Incident - Initial Findings and Response Update（2026-11-03） | <https://www.binance.com/en/blog/community/3229153443759566763> |
| 2 | FBI：North Korea Responsible for $6 Billion+ Binance Attack（2026-10-31） | <https://www.fbi.gov/investigate/cyber/alerts/2026/north-korea-responsible-for-6-billion-binance-attack> |
| 3 | StepSecurity：Binance's $6.34 Billion Hack: Developer Machines, AI Tooling, and Wallet Signing（2026-10-30，2026-11-03 更新） | <https://www.stepsecurity.io/blog/binance-hack-developer-machine-security> |
| 4 | The Block（2026-11-03） | <https://theblock.co/news/business/2026-11-03-binance-hack-incident-report-north-korea-fake-job-interview-ai-tool-432406> |
| 5 | CSO Online（2026-11-05） | <https://www.csoonline.com/article/4245354/binance-heist-is-stark-example-of-ai-governance-gaps-and-basic-security-failures.html> |
| 6 | IPA：AI セキュリティ短信 2026 年 12 月号，第 1.1 条（2026-12-11） | <https://www.ipa.go.jp/digital/ai/security/rcu1hd0000007gji-att/2026-6_1211.pdf> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-10-29`（原始：未授权转账发生于 20:05–23:56 UTC，此前攻击者于 17:15–19:56 登录一名工程师的电脑；委托于 2026-10-30 00:10 UTC 清除。更早阶段：2026 年 6 月安装被篡改的 Homebrew；2026 年 9 月假面试代码仓库；2026-10-20 使用内部 AI 工具。FBI 归因 2026-10-31；币安初步报告 2026-11-03，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) [`INFRA`](../../../../taxonomy/types.md#infra) [`CRED`](../../../../taxonomy/types.md#cred) |
| 评级 | **严重** `critical` |
| 可信度 | **A**——币安自己的事件报告和 FBI 通告；StepSecurity、The Block、CSO 与 IPA 据此报道 |
| 真实伤害 | 有——约 63.4 亿美元数字资产受影响，约 28.5 亿美元被冻结或拦截；币安称损失由其自行承担 |
| AI 参与 | 已确认 `confirmed`——币安称攻击者使用一款内部 AI 工具取得了两名工程师电脑的控制；工具未具名，其 agent 能力未说明 |
| 地区 | [全球](../../../../regions/global.md) |
| 档案 ID | `2026-10-29-binance-tradertraitor-internal-ai-tool-heist` |

<sub>**分类理由：** 一起确认的盗窃（`incident`、`real_harm: true`）：按受害方自己的说法，攻击者借受害方的内部 AI 工具控制了更多工程师的机器（`WEAPON`、`INFRA`），再用窃得的部署凭据（`CRED`）触及钱包签名。评 `critical`：大型交易所数十亿美元的损失，FBI 将其归于国家行为体。`ai_involvement: confirmed`：AI 工具的作用来自币安的报告，尽管币安没有给出该工具的任何细节。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md) · [agent 基础设施暴露（INFRA）](../../../../topics/agent-infra.md)

**相关记录：**

- `2026-11-16` [GTIG：全自动的“exploit_agent”漏洞利用流水线，以及疑似朝鲜团伙改写 Claude Code 设置文件投放 SOMBERMEME 后门](../2026-11/2026-11-16-gtig-exploit-agent-claude-code-settings-backdoor.md)<br>  <sub>另一起经由开发者 AI 工具的疑似朝鲜行动</sub>
- `2026-10-29` [Cursor 市场上架的恶意 Claude Code 扩展植入 SSH 后门](2026-10-29-cursor-claude-code-extension-ssh-backdoor.md)<br>  <sub>同一天经由 AI 编程工具攻陷开发者机器的事件</sub>
- `2026-10-30` [SpyCloud：窃密软件开始收割 AI 编码工具的令牌与 API 密钥——WardenStealer 与 Aoki 盯上 Claude Code 与 Codex](2026-10-30-spycloud-ai-coding-tool-token-theft.md)<br>  <sub>开发者机器及其 AI 工具成为凭据来源</sub>
- `2026-10-30` [Chainalysis 称攻击者用“攻击性 agentic 技术”侵入其系统和内部工具，后又确认全体用户的密码哈希和有效令牌外泄](2026-10-30-chainalysis-offensive-agentic-techniques-breach.md)<br>  <sub>次日披露的加密行业入侵；Chainalysis 称与币安事件无关</sub>

---

[← English original](../../../2026-10/2026-10-29-binance-tradertraitor-internal-ai-tool-heist.md) · [2026-10 index](../../../2026-10/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
