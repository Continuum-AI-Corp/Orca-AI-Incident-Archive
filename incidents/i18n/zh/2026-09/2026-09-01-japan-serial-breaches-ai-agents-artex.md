---
id: 2026-09-01-japan-serial-breaches-ai-agents-artex
lang: zh
source: incidents/2026-09/2026-09-01-japan-serial-breaches-ai-agents-artex.md
title: "JPCERT/CC 与 GMO Cybersecurity 将日本接连发生的网络服务入侵与 AI agent（包括 ARTEX）挂钩"
summary: |
  **约从 2026 年 9 月起，日本多家机构接连公布因非法访问导致的数据泄露；10 月，日本的 CERT 和安全企业把这波攻击中的一部分与 AI agent 挂钩。** 10 月 8 日，JPCERT/CC 就这一连串入侵发布注意唤起：攻击者对每个目标扫描多种已知漏洞和管理疏漏（窃取环境配置文件和备份文件），并滥用通过解析公开智能手机 App 找到的管理用 API——修改用户权限、创建账号、NoSQL 盲注，以及复用在别处窃得的 API 密钥。NICT 的 CYNEX 团队 10 月 13 日就基于 Android App 解析的“App-to-Backend”攻击发出警告。WAF 运营方 Scutum 称，截至 10 月 14 日，它已确认至少 3 个 IP 地址对日本企业网站发起了 AI agent 攻击，其中一次切换多种工具、持续近 8 小时。10 月 15 日，JPCERT/CC 表示，对攻击源服务器的调查确认攻击者利用 AI 扫描已知漏洞并经 API 发起攻击；这些服务器上存有 APK 文件、Flutter 与 Android 逆向工具和 SSRF 测试脚本，也在攻击日本以外地区的服务。10 月 19 日，GMO Cybersecurity 表示，日本企业入侵案背后的攻击基础设施在使用 ARTEX：该基础设施瞄准约 20 家日本企业，其中 9 家属同一行业；GMO 另外找到 6 台几乎只打日本企业的 AI 攻击服务器，在它确认被瞄准的日本企业中，有 8 家已在 9 至 10 月公布信息泄露。10 月 23 日，JPCERT/CC 更新注意唤起，增加了利用 Cairn、CyberStrikeAI、ARTEX 等 AI 渗透测试框架进行攻击的案例。目前没有公开来源给出总的损害规模，也没有逐一认定具体泄露案件的归属。记为 `incident` / `WEAPON` + `EXFIL` / `high` / `real_harm: true`。
---

# JPCERT/CC 与 GMO Cybersecurity 将日本接连发生的网络服务入侵与 AI agent（包括 ARTEX）挂钩

<sub>JPCERT/CC and GMO Cybersecurity tie Japan's run of web-service breaches to AI agents, including ARTEX</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

## 概要

**约从 2026 年 9 月起，日本多家机构接连公布因非法访问导致的数据泄露；10 月，日本的 CERT 和安全企业把这波攻击中的一部分与 AI agent 挂钩。** 10 月 8 日，JPCERT/CC 就这一连串入侵发布注意唤起：攻击者对每个目标扫描多种已知漏洞和管理疏漏（窃取环境配置文件和备份文件），并滥用通过解析公开智能手机 App 找到的管理用 API——修改用户权限、创建账号、NoSQL 盲注，以及复用在别处窃得的 API 密钥。NICT 的 CYNEX 团队 10 月 13 日就基于 Android App 解析的“App-to-Backend”攻击发出警告。WAF 运营方 Scutum 称，截至 10 月 14 日，它已确认至少 3 个 IP 地址对日本企业网站发起了 AI agent 攻击，其中一次切换多种工具、持续近 8 小时。10 月 15 日，JPCERT/CC 表示，对攻击源服务器的调查确认攻击者利用 AI 扫描已知漏洞并经 API 发起攻击；这些服务器上存有 APK 文件、Flutter 与 Android 逆向工具和 SSRF 测试脚本，也在攻击日本以外地区的服务。10 月 19 日，GMO Cybersecurity 表示，日本企业入侵案背后的攻击基础设施在使用 ARTEX：该基础设施瞄准约 20 家日本企业，其中 9 家属同一行业；GMO 另外找到 6 台几乎只打日本企业的 AI 攻击服务器，在它确认被瞄准的日本企业中，有 8 家已在 9 至 10 月公布信息泄露。10 月 23 日，JPCERT/CC 更新注意唤起，增加了利用 Cairn、CyberStrikeAI、ARTEX 等 AI 渗透测试框架进行攻击的案例。目前没有公开来源给出总的损害规模，也没有逐一认定具体泄露案件的归属。记为 `incident` / `WEAPON` + `EXFIL` / `high` / `real_harm: true`。

## 攻击链

```mermaid
flowchart LR
    A["AI agent 与渗透测试框架<br/>（其中包括 ARTEX）<br/>对准日本网络服务"]:::entry
    B["扫描已知漏洞和暴露的<br/>配置/备份文件；解析 APK<br/>找出后端 API"]:::step
    C["滥用 API：改权限、建账号、<br/>NoSQL 盲注、使用窃得的<br/>API 密钥、SSRF"]:::step
    D["约自 2026 年 9 月起，<br/>多家日本机构的个人信息泄露"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**这波攻击。** JPCERT/CC 10 月 8 日的注意唤起称，正如各受害方公告和媒体报道所示，2026 年 9 月前后日本国内机构接连发生非法访问导致个人信息等泄露的事件，涉及多种产品和服务，而技术信息的共享滞后。它专门讨论的是导致大量信息泄露的攻击类型，而非日常零星发生的勒索软件。“案例 A”是攻击者并非利用某个共同漏洞，而是针对每个目标扫描其存在的各种已知漏洞，并利用管理疏漏窃取环境配置文件和备份文件。“案例 B”是经 API 的非法操作：解析公开发布的智能手机 App 以找出 API 端点和密钥；攻击界面上无法触及的内部 API（修改用户权限、创建非法账号、用格式不正的认证令牌试探响应差异、用 NoSQL 注入盲探账号信息）；以及使用从其他系统窃得的 API 密钥。BI 工具、员工管理系统等后台系统也有被攻破的。注意唤起列出了可疑来源 IP 地址。

**NICT 与“App 到后端”手法。** 10 月 13 日，NICT 的 CYNEX 威胁分析团队 LETTICE 警告，连串泄露的原因之一是它称为 A2B（App-to-Backend）攻击的手法：解析公开的 Android App，弄清其 API 端点和规格，进而攻击后端服务器——即使 App 本身没有漏洞。它指出，AI 让 App 解析和漏洞探索更有效率，这类攻击可能波及更多系统。

**Scutum 的检测。** BitForest 运营的云 WAF Scutum 写道，约自 2026 年 9 月起网站和 Web 应用接连报出信息泄露。它从 10 月 10 日晚起在 WAF 中加入了一套用来区分 AI agent 与传统工具的机制，到 10 月 14 日已确认至少 3 个 IP 地址对日本企业网站发起了 AI agent 攻击。其中一个只做了大规模扫描（约 1,000 个请求，多数返回 404）；其他几个则按它所说的 agent 典型方式分阶段、换工具推进，其中一个持续近 8 小时，轮番使用扫描器、已知漏洞探测、表单访问和登录尝试。它认为，无论攻击者是否使用 AI agent，防御措施都不会有大的不同。

**JPCERT/CC 对服务器的调查。** 10 月 15 日，JPCERT/CC 表示，它与多家机构合作调查可能被用于攻击的基础设施，确认攻击者利用 AI 扫描已知漏洞并经 API 发起攻击；这类攻击源服务器在互联网上有多台，也在攻击面向日本以外地区的 Web 服务。在一台服务器上，它发现了解析 APK 文件并检查相关 API 是否存在 SSRF 的痕迹，包括一个作为 HTTPS 服务器运行、对特定请求返回 302 重定向的 SSRF 测试用 Python 脚本；另一台服务器上有多个 APK 文件，以及用于逆向 Flutter 应用的 Blutter 和 jadx；第三台与本次攻击没有直接关系的服务器上，有攻击 MySQL、Jenkins 和邮件网关的文件、尝试绕过 EDR 的痕迹和 webshell。JPCERT/CC 称，发现可能被瞄准的机构时会主动联系对方。

**GMO Cybersecurity 与 ARTEX。** 10 月 15 日，GMO Cybersecurity by IERAE 写道，根据它处理的多起案件的取证日志，它判断此次攻击几乎肯定使用了 AI，并提到绕过 WAF 的手法，例如在速率阈值边缘轮换数百个 IP 地址。10 月 19 日它表示，对一起针对日本企业的入侵案攻击源基础设施的调查，确认使用了 AI 自主渗透测试系统 ARTEX，印证了此前的判断。在它能观测到的范围内，该基础设施几乎只瞄准日本——约 20 家日本企业，其中 9 家是同行业网站；结合 CrowdStrike 关于韩国的发现，它推断攻击者按国家和行业划分战役、每场战役另备攻击主机。顺着这一判断，它又找到 6 台几乎只针对日本企业的 AI 攻击服务器，各自主攻特定行业（数字礼品与零售流通；教育、礼品与印刷；积分礼品与营销；保险与金融；电商、媒体与物流；电商）。在它确认被瞄准的日本企业中，有 8 家已在 9 至 10 月发布信息泄露公告，GMO 称这说明同一攻击团伙已造成多起损害；它已把相关信息提供给执法机关。它在 10 月 21 日补充，开源软件开发者是中国工程师这一点，与谁在用该软件发动攻击毫无关系。

**JPCERT/CC 的更新与 IPA。** 10 月 23 日，JPCERT/CC 在注意唤起中加入“案例 E”：滥用 Cairn、CyberStrikeAI、ARTEX 等基于 AI 的渗透测试平台发起的攻击尝试，主要针对面向互联网的 Web 应用，其中包括针对暴露在互联网上的 WSUS 服务器的尝试；列出的来源 IP 的观测时间从 9 月下旬到 10 月 20 日。IPA《AI 安全短信》11 月号第 3.2 节汇总了 Scutum、JPCERT/CC、NICT 和 GMO 的发现。

**尚未确定的部分。** 没有来源给出受害方或泄露记录的总数，没有点名 GMO 对上的 8 家企业，也没有把每起已公布的泄露逐一归为 AI 驱动的攻击；JPCERT/CC 说它掌握的信息有限且零碎，并非所有案件都用同一手法。其他地方流传的日本受害方数量和具名企业，因无法追溯到上述一手来源，本条不予采用。

**如何定级。** `incident`：真实入侵、真实泄露，国家级 CERT 和安全企业依据攻击基础设施和实际流量确认 AI 参与。`WEAPON`：攻击者故意运行 AI agent 和 agentic 渗透测试框架。`EXFIL`：个人信息等数据离开了受害方。`real_harm: true`。评 `high` 而非 `critical`：这波攻击波及多家机构，但 AI 驱动的活动造成了哪些泄露只得到部分确认（GMO 对上的 8 家），也没有公布总数。`confidence: A`：JPCERT/CC、NICT 和 IPA 为官方来源；GMO 与 Scutum 报告的是各自的调查和检测。日期取这波入侵开始的时间（约 2026 年 9 月，精度 `month`）；AI 相关发现出现在 10 月。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | JPCERT/CC Eyes：连续非法访问事案攻击手法调查（2026-10-15，日文） | <https://blogs.jpcert.or.jp/ja/2026/10/web_api_attacks.html> |
| 2 | JPCERT/CC：关于近期国内机构接连遭非法访问的注意唤起（2026-10-08，2026-10-23 更新，日文） | <https://www.jpcert.or.jp/at/2026/at260030.html> |
| 3 | GMO Cybersecurity by IERAE：确认接连非法访问的攻击源多为 AI（2026-10-19，2026-10-21 更新，日文） | <https://gmo-cybersecurity.com/blog/20261019/> |
| 4 | Scutum WAF 技术博客（BitForest）：关于 AI agent 攻击网站的注意唤起（2026-10-14，日文） | <https://www.scutum.jp/information/waf_tech_blog/2026/10/waf-blog-085.html> |
| 5 | NICT CYNEX（LETTICE）：接连信息泄露的原因之一是“从 App 解析到服务器攻击”（2026-10-13，日文） | <https://cynex.nict.go.jp/library/261013-01.html> |
| 6 | IPA：AI 安全短信 2026 年 11 月号第 3.2 节（2026-11-13，日文） | <https://www.ipa.go.jp/digital/ai/security/rcu1hd0000007gji-att/2026-5_1113.pdf> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-09-01`（原始：约自 2026 年 9 月起日本机构接连公布泄露；JPCERT/CC 2026-10-08 注意唤起（2026-10-23 增补 AI 渗透测试框架案例）；NICT CYNEX 2026-10-13 注意唤起；Scutum 2026-10-10 至 10-14 检测；JPCERT/CC 2026-10-15 确认使用 AI；GMO Cybersecurity 2026-10-19 确认 ARTEX，精度 `month`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) [`EXFIL`](../../../../taxonomy/types.md#exfil) |
| 评级 | **高** `high` |
| 可信度 | **A**——JPCERT/CC 的注意唤起和调查、NICT 与 IPA 的发布，以及 GMO Cybersecurity 和 Scutum 各自的发现 |
| 真实伤害 | 有——多家日本机构发生个人信息泄露；GMO 把 8 家已公布泄露的企业与它认定为 AI 驱动攻击的基础设施对上；总规模未公布 |
| AI 参与 | 已确认 `confirmed`——JPCERT/CC 依据攻击源服务器确认使用 AI；GMO 在攻击基础设施上确认 ARTEX；Scutum 在实际流量中检测到 agent 行为；并非每起泄露都已归属 |
| 地区 | [日本](../../../../regions/jp.md) |
| 档案 ID | `2026-09-01-japan-serial-breaches-ai-agents-artex` |

<sub>**分类理由：** 一波全国性的入侵，造成真实数据泄露（`EXFIL`），CERT 与安全企业确认攻击者故意运行 AI agent 和 ARTEX 等 agentic 渗透测试框架（`WEAPON`），故 `real_harm: true`。评 `high` 而非 `critical`：AI 驱动的活动与具体泄露之间的对应只得到部分确认，也没有公布总数。 分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-10-06` [一款开源 agentic 渗透测试工具（ARTEX）被关联到韩国七家银行的入侵](../2026-10/2026-10-06-artex-ai-south-korea-banks.md)<br>  <sub>GMO 拿来对比的韩国 ARTEX 战役</sub>
- `2026-10-03` [台湾 91APP 订单数据库遭入侵并发现 ARTEX 痕迹，最多涉及 1,329 个品牌的网店](../2026-10/2026-10-03-91app-commerce-cloud-artex-order-database-breach.md)<br>  <sub>同几周内台湾的一起入侵，同样发现 ARTEX 痕迹</sub>
- `2026-10-15` [印度 CERT-In 发布关键通报：AI agent 触达印度组织的生产系统](../2026-10/2026-10-15-cert-in-ai-agents-attack-vectors.md)<br>  <sub>同月另一份国家级 CERT 关于 AI agent 的警告</sub>
- `2026-11-24` [瑞士 NCSC 确认首批成功的 AI agent 网络攻击，包括针对关键基础设施运营方的攻击](../2026-11/2026-11-24-swiss-ncsc-first-ai-agent-attacks.md)<br>  <sub>之后另一国家机构的确认，同样点名 ARTEX</sub>

---

[← English original](../../../2026-09/2026-09-01-japan-serial-breaches-ai-agents-artex.md) · [2026-09 index](../../../2026-09/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
