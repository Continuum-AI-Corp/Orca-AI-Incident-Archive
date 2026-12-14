---
id: 2026-12-07-crowdstrike-apereo-cas-llm-agent-intrusions
lang: zh
source: incidents/2026-12/2026-12-07-crowdstrike-apereo-cas-llm-agent-intrusions.md
title: "CrowdStrike：一个由人引导的 LLM agent 在五天内攻入三家机构的 Apereo CAS 单点登录，盗走约 9,000 个 MFA 种子和签名密钥"
summary: |
  **2026 年 12 月 7 日，CrowdStrike Counter Adversary Operations 报告称，一个未归因的行为者在 2026 年 10 月 4 日至 9 日间攻陷了三家机构的 Apereo CAS（开源单点登录服务器），并称操作者“几乎可以肯定依靠一个启用 LLM 的 agentic 框架生成并执行了大部分命令，人只在关键阶段切换时介入”。** 可能的入口是 CAS 主题解析中一个无需认证的 Spring 表达式语言（SpEL）注入，没有 CVE 编号；Apereo 称该漏洞于 9 月 4 日被报告，9 月 8 日发布补丁（CAS 7.3.8.3）和公告，早于这几起入侵。在一家美国物流公司，攻击者导出了 LDAP 目录，改写了 4 个账户的密码，为 6 个下游应用生成了 SSO 票据，并尝试用内核漏洞（CVE-2026-52910）逃逸容器但未成功。在一家跨国保险公司，它从 Oracle MFA 数据库取走约 9,000 个 TOTP 种子，以及 Kerberos keytab、SAML 签名密钥和 OAuth/JWT 签名材料。在一家美国保险公司，它在一次 74 分钟的会话中用不到 6 分钟逆向了一个专有加密类，对 6 个服务账户做了 Kerberoasting，提取了 LAPS 密码，并拿走一张通配符 TLS 证书的私钥。CrowdStrike 的依据是：响应“经常在几秒之内”，目标切换前有 8 到 21 分钟的停顿，每个目标的工具都重新构建，且命令中没有模型拒绝的痕迹。它“以中等置信度”评估所用模型是一个定制或微调的模型，网络攻击能力与 dealignai/MiMo-V2.6-Flash-RL-UNCENSORED 或智谱 AI 的 GLM-5.3 相当。少量语言痕迹指向讲土耳其语的操作者；CrowdStrike 没有点名任何对手，也没有确定被盗的密钥是否已被使用。
---

# CrowdStrike：一个由人引导的 LLM agent 在五天内攻入三家机构的 Apereo CAS 单点登录，盗走约 9,000 个 MFA 种子和签名密钥

<sub>CrowdStrike: a human-guided LLM agent broke into Apereo CAS single sign-on at three organisations in five days, taking about 9,000 MFA seeds and signing keys</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

## 概要

**2026 年 12 月 7 日，CrowdStrike Counter Adversary Operations 报告称，一个未归因的行为者在 2026 年 10 月 4 日至 9 日间攻陷了三家机构的 Apereo CAS（开源单点登录服务器），并称操作者“几乎可以肯定依靠一个启用 LLM 的 agentic 框架生成并执行了大部分命令，人只在关键阶段切换时介入”。** 可能的入口是 CAS 主题解析中一个无需认证的 Spring 表达式语言（SpEL）注入，没有 CVE 编号；Apereo 称该漏洞于 9 月 4 日被报告，9 月 8 日发布补丁（CAS 7.3.8.3）和公告，早于这几起入侵。在一家美国物流公司，攻击者导出了 LDAP 目录，改写了 4 个账户的密码，为 6 个下游应用生成了 SSO 票据，并尝试用内核漏洞（CVE-2026-52910）逃逸容器但未成功。在一家跨国保险公司，它从 Oracle MFA 数据库取走约 9,000 个 TOTP 种子，以及 Kerberos keytab、SAML 签名密钥和 OAuth/JWT 签名材料。在一家美国保险公司，它在一次 74 分钟的会话中用不到 6 分钟逆向了一个专有加密类，对 6 个服务账户做了 Kerberoasting，提取了 LAPS 密码，并拿走一张通配符 TLS 证书的私钥。CrowdStrike 的依据是：响应“经常在几秒之内”，目标切换前有 8 到 21 分钟的停顿，每个目标的工具都重新构建，且命令中没有模型拒绝的痕迹。它“以中等置信度”评估所用模型是一个定制或微调的模型，网络攻击能力与 dealignai/MiMo-V2.6-Flash-RL-UNCENSORED 或智谱 AI 的 GLM-5.3 相当。少量语言痕迹指向讲土耳其语的操作者；CrowdStrike 没有点名任何对手，也没有确定被盗的密钥是否已被使用。

## 攻击链

```mermaid
flowchart LR
    A["CAS 主题解析中无需认证的 SpEL 注入<br/>（无 CVE；2026-09-08 已修补）"]:::entry
    B["由人引导的 LLM agent 以机器速度<br/>从 CAS Java 进程执行命令；<br/>阶段之间操作者停顿 8-21 分钟"]:::step
    C["导出 LDAP、改写密码、生成 SSO 票据；<br/>约 9,000 个 TOTP 种子、keytab、SAML/JWT 密钥；<br/>Kerberoasting、LAPS、TLS 私钥"]:::step
    D["三家机构的认证密钥落入攻击者手中；<br/>是否被使用尚未确定"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**CrowdStrike 报告了什么。** 在一篇落款 2026 年 12 月 7 日的博客中，CrowdStrike Counter Adversary Operations 描述了针对 Apereo Central Authentication Service（CAS）的“三次入侵，五天”。CAS 是在企业中广泛部署的开源单点登录服务器。受害方没有具名，CrowdStrike 只称其为一家美国物流公司、一家跨国保险公司和一家美国保险公司。这项研究最先独家提供给 CyberScoop，The Register、The Hacker News 和 BleepingComputer 当天也做了报道。

**入口。** CrowdStrike 没有直接观察到第一次利用，但攻击者的每条命令都作为 CAS Java 进程的子进程运行；在其中一起案例中，攻击者通过 CAS 主题解析机制中的 SpEL 注入再次利用了同一台服务器。其特征与 Apereo 2026 年 9 月 8 日的漏洞披露“高度吻合”：该披露描述的是向公开登录端点发送特制主题请求头即可在未认证状态下执行命令，影响 CAS 7.3.x，在 7.3.8.3 中修复。该漏洞没有 CVE 编号，CrowdStrike 称这让扫描器和补丁管理更难发现它，并已建议 Apereo 申请编号。文章发布后，Apereo 在给 The Register 的声明中称，该漏洞于 9 月 4 日提交给项目，经验证后于 9 月 8 日修补并发布公告，“距首次报告仅四天，早于 CrowdStrike 研究中所述的事件”。Apereo 自己的公告称，这批问题“几乎完全”由匿名第三方研究者借助 AI 分析发现。

**案例 1：美国物流公司，10 月 4 日。** 从 UTC 02:26 起，攻击者针对一个运行 CAS 的精简 Alpine 容器，经 BusyBox `ssl_client` 建立到 84.75.40[.]95 的 TLS 反向 shell，从该服务器下载定制 Java 工具包，用窃取的管理员凭据导出 LDAP 目录，改写 4 个账户的密码，为 6 个下游应用生成 SSO 票据，抓取了一个内部管理门户，并尝试经 SSH 横向移动到 Docker 宿主机。UTC 04:02 至 04:13 之间，它三次运行一个改过的公开 Linux 内核提权与容器逃逸概念验证（CVE-2026-52910），每次之间查看 `/tmp/poc.log`；CrowdStrike 没有发现成功的证据。整个行动在一个容器内持续约三小时。

**案例 2：跨国保险公司，10 月 5 日。** UTC 03:48 至 04:57 之间，攻击者在两台相邻、运行于 Tomcat 的 CAS 主机上获得代码执行。约 10 分钟后，它从 Oracle MFA 数据库批量导出约 9,000 个 TOTP 种子，还拿走了 Kerberos keytab、SAML 身份提供方签名密钥和 OAuth/JWT 签名材料；CrowdStrike 称，这些足以在 CAS 联合的每个系统上伪造认证令牌并绕过 MFA。随后它植入了一个标注为 `root@blackfyre` 的 SSH 密钥，尝试用 7 种不同的隧道方法经企业代理连到 84.75.40[.]95（是否成功不明），在受害方磁盘上留下了一把可访问其自身基础设施的私钥，最后执行了近 80 条清理命令。

**案例 3：美国保险公司，10 月 9 日。** UTC 01:22 至 02:36 之间，攻击者攻击了三台负载均衡的 CAS 节点。一条命令中带有 `KANAL-TEST-blackfyre` 标记和土耳其语字符串，把它与案例 2 联系起来。由于负载均衡器把请求随机分散到各节点，每条命令都被写成自包含的形式。它只用服务器上已有的工具（`jar`、`unzip`、`python3`、`jshell`），在 CAS WAR 包中找到一个专有加密类，提取其字符串，并在约 4 分钟内构造出一个纯内存的 JShell 载荷，通过反射加载该类并解密出存储的 LDAP 绑定密码。之后它进入 Active Directory，对 6 个服务账户做了 Kerberoasting，提取了 LAPS 密码，在 NFS 共享中搜寻凭据，并拿走一张通配符 TLS 证书的私钥。这一切都在一次 74 分钟的会话中完成，没有 C2 通道，也没有持久化。

**CrowdStrike 为何认为是 LLM agent 在干活。** CrowdStrike 称这次行动“几乎可以肯定是通过人辅助的自动化 agent 或 LLM 辅助框架实施的”。攻击者迅速摸清环境，响应“经常在几秒之内”，在多个备选方案之间快速回退，命令以亚秒级的簇发出。最长的停顿为 8 到 21 分钟，出现在目标完全改变之前；CrowdStrike 认为这是一个人在解析窃得的数据、把 agent 推进到下一阶段或调试工具。三起案例的工具、状态标记、C2 端口和外带方式各不相同，且每次入侵都比上一次更精细；CrowdStrike 认为这说明使用了一种能从一次攻击学到下一次的“技能框架”（skill harness）。在案例 3 中，反射解密载荷针对的是专有代码里一个拼错的类名，因此“只可能是在被攻陷的系统上现场构造和测试的”。CrowdStrike 没有看到拒绝或安全机制泄露的痕迹，据此并结合命令质量，“以中等置信度”评估所用模型是与 dealignai/MiMo-V2.6-Flash-RL-UNCENSORED 或 GLM-5.3 相当的定制或微调模型。CyberScoop 的报道把这一点简化为“中国开源模型 GLM 的一个定制版本”；本条记录采用 CrowdStrike 自己的措辞。CrowdStrike 的 Adam Meyers 对 CyberScoop 说，这是一种“人在回路中的做法：他们仍在使用 agentic 工具，但在引导攻击”。

**未知的部分。** 受害方、跨国保险公司的所在国、所用 agent 框架和模型都没有确认。CrowdStrike 没有把活动归于任何已命名的对手：语言痕迹指向讲土耳其语的人，但工作时段对应 UTC+7 至 UTC+10（或 UTC-8 至 UTC-6）。它称后续活动符合初始访问经纪人（IAB）的特征；BleepingComputer 报道，CrowdStrike 没有确定被盗的密钥是否已被使用。

**更新（2026 年 12 月 9 日）——CISA 另行把该内核漏洞列为已被利用。** 12 月 9 日，CISA 把 CVE-2026-52910——Linux 内核 BPF reuseport 的竞态条件（释放后使用）漏洞，也就是案例 1 中攻击者尝试用来逃逸容器但未成功的那个漏洞——加入已知被利用漏洞（KEV）目录，联邦机构的修复期限为 12 月 12 日，要求做取证排查，勒索软件利用一栏标为“Unknown”。CISA 没有披露其所依据的利用细节。该 CVE 的 NVD 条目（最后修改于 12 月 10 日）在参考链接中列出了 CrowdStrike 的 Apereo 报告；SecurityWeek（12 月 10 日）提到了这条参考链接，同时指出 CISA 没有分享细节；Security Affairs（12 月 10 日）写道，现有报道中没有公开确认的利用案例或归属。目录条目中没有任何内容把这次收录与本次行动联系起来，本条记录也不把它当作逃逸尝试成功的证据；CrowdStrike 关于尝试失败的结论不变。该漏洞已于 2026 年 6 月公开披露，并已在稳定版内核分支中修复。

**如何定级。** `incident`：CrowdStrike 调查的三起真实入侵。`WEAPON`：人类操作者有意通过 LLM agent 实施入侵。`CRED`：LDAP 与 AD 凭据、从 CAS 配置中解密出的密码、Kerberos 票据和 LAPS 密码被窃取并用于进一步移动。`EXFIL`：TOTP 种子、签名密钥和 TLS 私钥离开了受害方网络。`real_harm: true`：三家真实机构的认证密钥被盗。评 `high` 而非 `critical`：涉及三家机构，其中一家所有联合应用的 MFA 和签名材料被盗，但没有披露后续被使用的情况。`confidence: A`：CrowdStrike 自己的取证报告，附时间线和指标，有四家媒体独立报道，Apereo 也作了回应。`ai_involvement: confirmed`：依据 CrowdStrike 对 agentic 框架“几乎可以肯定”的判断；只有模型识别停留在中等置信度。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | CrowdStrike Counter Adversary Operations：针对 Apereo CAS 的 LLM 辅助行动展示 AI 的迭代能力（2026-12-07） | <https://www.crowdstrike.com/en-us/blog/crowdstrike-observed-llm-assisted-campaign-against-apereo-cas/> |
| 2 | Apereo CAS 漏洞披露（2026-09-08） | <https://apereo.github.io/2026/09/08/vuln/> |
| 3 | CyberScoop（2026-12-07） | <https://cyberscoop.com/crowdstrike-apereo-hacks-open-source-ai-tools/> |
| 4 | The Register（2026-12-07，附 Apereo 声明） | <https://www.theregister.com/security/2026/12/07/now-were-starting-to-see-ai-bots-fake-sign-in-credentials-after-learning-from-past-attacks/5315159> |
| 5 | The Hacker News（2026-12-07） | <https://thehackernews.com/2026/12/ai-assisted-hacker-breaches-apereo-cas.html> |
| 6 | BleepingComputer | <https://www.bleepingcomputer.com/news/security/ai-assisted-hackers-stole-auth-secrets-in-apereo-cas-attacks/> |
| 7 | CISA 已知被利用漏洞目录：CVE-2026-52910（2026-12-09 加入） | <https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-52910> |
| 8 | NVD：CVE-2026-52910（最后修改于 2026-12-10） | <https://nvd.nist.gov/vuln/detail/CVE-2026-52910> |
| 9 | SecurityWeek（2026-12-10） | <https://www.securityweek.com/linux-kernel-flaw-targeted-in-llm-assisted-attacks-added-to-cisa-kev/> |
| 10 | Security Affairs（2026-12-10） | <https://securityaffairs.com/205132/security/u-s-cisa-adds-whatsapp-linux-kernel-microsoft-net-framework-f5-and-cisco-secure-email-gateway-flaws-to-its-known-exploited-vulnerabilities-catalog.html> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-12-07`（原始：2026-12-07 CrowdStrike Counter Adversary Operations 博客；入侵发生于 2026-10-04（美国物流）、2026-10-05（跨国保险）、2026-10-09（美国保险）；可能的入口漏洞于 2026-09-04 报告给 Apereo，2026-09-08 修补，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) [`CRED`](../../../../taxonomy/types.md#cred) [`EXFIL`](../../../../taxonomy/types.md#exfil) |
| 评级 | **高** `high` |
| 可信度 | **A**——CrowdStrike 自己的取证报告，附时间线和指标；CyberScoop、The Register、The Hacker News 与 BleepingComputer 报道；Apereo 作了回应 |
| 真实伤害 | 有——三家真实机构的 LDAP 数据、约 9,000 个 TOTP 种子、签名密钥、Kerberos 票据、LAPS 密码和一把 TLS 私钥被盗 |
| AI 参与 | 已确认 `confirmed`——CrowdStrike：“几乎可以肯定”由启用 LLM 的 agentic 框架生成并执行了大部分命令；模型识别仅为“中等置信度” |
| 地区 | [美国](../../../../regions/us.md) · [全球](../../../../regions/global.md) |
| 档案 ID | `2026-12-07-crowdstrike-apereo-cas-llm-agent-intrusions` |

<sub>**分类理由：** 人类操作者有意通过 LLM agent 实施了三起真实入侵（`WEAPON`），窃取并复用凭据（`CRED`），并把 MFA 种子、签名密钥和 TLS 私钥带出受害方网络（`EXFIL`），故为 `incident`、`real_harm: true`。评 `high` 而非 `critical`：三家未具名机构，且没有披露被盗密钥的后续使用。`confirmed` 的 AI 参与依据 CrowdStrike 对 agentic 框架“几乎可以肯定”的评估；模型只是中等置信度的比对，不视为已确立。地区取 `US` 加 `GLOBAL`：两家受害方在美国，跨国保险公司的所在国未披露。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-12-01` [Microsoft 将一起 ISP Linux 入侵关联到 CyberStrikeAI 控制台](2026-12-01-microsoft-cyberstrikeai-isp-linux-intrusion.md)<br>  <sub>一周前另一份厂商取证案例：由 AI 攻击框架以机器速度实施的入侵</sub>
- `2026-11-30` [CISA 称已应对多起攻击者使用 agentic 攻击框架的事件](../2026-11/2026-11-30-cisa-agentic-offensive-frameworks-us-incidents.md)<br>  <sub>美国政府对同一类 agent 驱动入侵的看法</sub>
- `2026-11-24` [瑞士 NCSC 确认首批成功的 AI agent 网络攻击](../2026-11/2026-11-24-swiss-ncsc-first-ai-agent-attacks.md)<br>  <sub>同一时期确认 agent 驱动入侵的国家级 CERT</sub>

---

[← English original](../../../2026-12/2026-12-07-crowdstrike-apereo-cas-llm-agent-intrusions.md) · [2026-12 index](../../../2026-12/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
