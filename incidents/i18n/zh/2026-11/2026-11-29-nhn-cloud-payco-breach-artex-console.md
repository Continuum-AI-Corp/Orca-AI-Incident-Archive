---
id: 2026-11-29-nhn-cloud-payco-breach-artex-console
lang: zh
source: incidents/2026-11/2026-11-29-nhn-cloud-payco-breach-artex-console.md
title: "韩国 NHN Cloud 遭入侵，约 600 万 NHN Payco 会员及其他客户的数据外泄；一个与攻击有关的 IP 上出现过 ARTEX 控制台，但是否用于攻击未经证实"
summary: |
  **2026 年 11 月 29 日，攻击者首次尝试入侵韩国云服务商 NHN Cloud；到 12 月 5 日，它的多家客户已有数据被取走，其中支付服务 NHN Payco 通报约 570 万名个人会员和约 36 万名商户会员受影响。NHN Cloud 要求客户排查的两个 IP 地址中，有一个曾被记录到 ARTEX 控制台，但没有任何一方证实攻击中使用了 ARTEX。** NHN Payco 称，数据在 12 月 5 日 14 时至 18 时之间流出：姓名、地址、手机号和账号为加密状态；出生日期、性别、国籍和跨服务关联识别码（CI）未加密；部分会员还涉及加密的居民登记号和身份证件图像。它表示登录信息、支付密码和银行卡信息未被取走。崇实大学（31,718 人）、SK 电讯购物服务 T-deal 的运营方，以及起亚官方网店 Kia Shop（据媒体报道约 90 万人）也公布了泄露。NHN Cloud 12 月 6 日的首份公告把原因归于某 NVIDIA GPU 驱动的漏洞，并称未确认有个人信息泄露。该公告于 12 月 19 日更正：不再写驱动这一原因，改称部分认证信息暴露、恶意脚本被上传并执行，并承认部分客户的个人信息已泄露；公告没有说明驱动漏洞是否已被排除。追踪网站 Offensive.Agency 于 12 月 1 日首次在该地址记录到 ARTEX，即首次入侵尝试两天之后。一名安全业界人士对韩联社表示，“断定该事故由 ARTEX 直接造成还为时尚早”。
---

# 韩国 NHN Cloud 遭入侵，约 600 万 NHN Payco 会员及其他客户的数据外泄；一个与攻击有关的 IP 上出现过 ARTEX 控制台，但是否用于攻击未经证实

<sub>South Korea's NHN Cloud is breached and data of about 6 million NHN Payco members leaks, along with data of other customers; an ARTEX console was seen on an IP address linked to the attack, but its use is unconfirmed</sub>

![severity: critical](https://img.shields.io/badge/severity-critical-88091D?style=flat-square) ![confidence: B](https://img.shields.io/badge/confidence-B-2359A8?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

> [!WARNING]
> **AI 参与未经证实。** 与 AI 的唯一联系是：NHN Cloud 要求客户在日志中排查的两个地址之一 84.32.70[.]155 上曾被记录到 ARTEX 网页控制台。NHN Cloud 没有提到 AI 或 ARTEX。一名安全业界人士对韩联社表示“해당 사고가 아르텍스에 의해 직접 발생했다고 단정하기는 이르다”（断定该事故由 ARTEX 直接造成还为时尚早），DailySecu 称是否实际使用未经确认，记录到该控制台的追踪网站也说明，列入清单“并不说明由谁运行”。**官方所述原因也已改变：** NHN Cloud 更正后的公告不再把 NVIDIA GPU 驱动漏洞写作原因，但没有说明是否已将其排除。

## 概要

**2026 年 11 月 29 日，攻击者首次尝试入侵韩国云服务商 NHN Cloud；到 12 月 5 日，它的多家客户已有数据被取走，其中支付服务 NHN Payco 通报约 570 万名个人会员和约 36 万名商户会员受影响。NHN Cloud 要求客户排查的两个 IP 地址中，有一个曾被记录到 ARTEX 控制台，但没有任何一方证实攻击中使用了 ARTEX。** NHN Payco 称，数据在 12 月 5 日 14 时至 18 时之间流出：姓名、地址、手机号和账号为加密状态；出生日期、性别、国籍和跨服务关联识别码（CI）未加密；部分会员还涉及加密的居民登记号和身份证件图像。它表示登录信息、支付密码和银行卡信息未被取走。崇实大学（31,718 人）、SK 电讯购物服务 T-deal 的运营方，以及起亚官方网店 Kia Shop（据媒体报道约 90 万人）也公布了泄露。NHN Cloud 12 月 6 日的首份公告把原因归于某 NVIDIA GPU 驱动的漏洞，并称未确认有个人信息泄露。该公告于 12 月 19 日更正：不再写驱动这一原因，改称部分认证信息暴露、恶意脚本被上传并执行，并承认部分客户的个人信息已泄露；公告没有说明驱动漏洞是否已被排除。追踪网站 Offensive.Agency 于 12 月 1 日首次在该地址记录到 ARTEX，即首次入侵尝试两天之后。一名安全业界人士对韩联社表示，“断定该事故由 ARTEX 直接造成还为时尚早”。

## 攻击链

```mermaid
flowchart LR
    A["11 月 29 日 05:25（KST）：<br/>首次尝试入侵 NHN Cloud；<br/>认证信息暴露（更正后公告）"]:::entry
    B["恶意脚本被上传并执行；<br/>失陷 hypervisor 上的客户实例<br/>与外部主机通信"]:::step
    C["12 月 1 日起，两个公布地址之一<br/>被记录到 ARTEX 控制台；<br/>是否用于攻击未经证实"]:::step
    D["12 月 4 至 5 日：客户数据被取走；<br/>约 606 万 NHN Payco 会员、<br/>崇实大学、T-deal、Kia Shop"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**更正前后 NHN Cloud 的说法。** 日期为 12 月 6 日的公告称，首次入侵尝试发生在 11 月 29 日 05:25 左右，确切时间仍在调查。据 DailySecu 和 iThome，公告最初的版本称光州区域的容器经某些 NVIDIA GPU 驱动的漏洞遭入侵，未给出 CVE，并称未确认有个人信息泄露。DailySecu 比对了前后版本，指出最后修改时间为 12 月 19 日 18:40。本条直接阅读了更正后的文本，其中写道：“외부의 비인가 접근 시도로 인증정보 일부가 노출되고 일부 시스템에서 악성 스크립트가 업로드 및 실행되어”（因外部的未授权访问尝试，部分认证信息暴露，部分系统上被上传并执行恶意脚本）；脚本已删除，认证信息已更换。驱动和光州容器的内容已从文本中消失。NHN Cloud 说明，它根据调查结果更正了原因和个人信息部分，并为首份公告中“조사 결과와 다른 부분”（与调查结果不同的部分）致歉，但没有说明是哪些部分，也没有说明驱动漏洞是否已被排除。12 月 19 日之前把驱动写作原因的报道，依据的都是最初版本。

**两个版本都有的内容。** 失陷 hypervisor 上的部分客户实例有与外部主机通信的痕迹。NHN Cloud 封锁了外部服务器的地址，停用了一个失陷运维管理工具的 API，将被用作跳板的节点断电隔离，并删除了它判断已泄露的权限。它向韩国互联网振兴院（KISA）报告了入侵，并要求客户排查与 84.32.70[.]155 和 66.165.226[.]43 的通信。韩联社 12 月 9 日报道，据 NHN Cloud，入侵据判断始于光州区域，并扩散到 NHN Payco 虚拟服务器所在的板桥区域。

**NHN Payco。** 这家支付公司 12 月 8 日披露，约 570 万名个人会员和约 36 万名商户会员受影响。它给出的攻击开始时间与 NHN Cloud 精确到同一分钟，数据流出时间为 12 月 5 日 14 时至 18 时，并称 12 月 6 日得知此事。姓名、地址、手机号和账号以加密状态流出；出生日期、性别、国籍和 CI 识别码未加密。部分会员还被取走加密的居民登记号和身份证件图像，以及未加密的工作单位信息、资金来源和交易目的。NHN Payco 称登录 ID、密码、支付密码、银行卡信息和加密密钥未被取走。NHN Cloud 一名负责人对 MTN 表示，公司认为 Payco 的泄露是光州入侵造成的损害。首尔警方已立案调查。

**其他客户。** 崇实大学 12 月 10 日称，12 月 5 日有 31,718 名学生、教职员和毕业生的数据从其两个系统中被取走。运营 SK 电讯购物服务 T-deal 的 Incross 确认，12 月 4 至 5 日其服务器上执行过未授权命令，会员内部识别值和积分记录被取走，但不含姓名、地址或支付信息。NHN Commerce 于 12 月 11 日通知 Kia Shop 用户，有人经云服务商的服务器运维设施访问后，会员 ID、姓名、CI 和车辆信息已泄露；约 90 万人这一数字来自媒体报道。NHN Cloud 未公布受影响客户的数量。

**ARTEX 痕迹。** ARTEX 是一款由 AI 驱动的渗透测试工具，由多个模型分工完成侦察、漏洞确认和命令执行。Offensive.Agency 依据 ONYPHE 扫描数据列出此类工具暴露在外的控制台，它以最高检测等级把 84.32.70[.]155 标为 ARTEX：443 端口上有标题为 ARTEX 控制台的网页，最后一次见于 12 月 1 日；8894 端口上另有一个需密码的实例，12 月 22 日仍可见。首次发现的时间是首次入侵尝试之后两天、Payco 数据流出之前四天。另一个地址 66.165.226[.]43 不在该追踪网站中。DailySecu 12 月 7 日最先报道了这一吻合。这一重合说明，NHN Cloud 认为与攻击有关的服务器上运行过 ARTEX，但不能说明由谁运行，也不能说明它被用来攻击 NHN Cloud。DailySecu 后来报道 StealthMole 统计出 7 个国家约 2,500 台 ARTEX 服务器、其中韩国 344 台，文中把 NHN 的观测作为背景复述，同时也说直接使用未获官方确认，因此本条不把它算作第二次独立观测。

**尚未确定的部分。** 攻击者如何进入、如何取得认证信息；GPU 驱动是否起过作用；是否使用了 ARTEX 或任何 AI，用在哪个阶段；攻击者是谁；以及有多少客户受影响。NHN 集团另有几家公司在同几周内报告了事件，包括 NHN Dooray、NHN KCP 和日本的 NHN Techorus；尚未确认有共同原因，本条不计入。

**如何定级。** `incident`：服务商及其客户均承认的入侵。`EXFIL`：客户确认个人信息被取走。`WEAPON` 为暂定，仅依据 ARTEX 控制台。按第一项触发条件（多组织的已确认真实损害）评 `critical`：一次云端入侵导致一家支付公司、一所大学和两家网店确认泄露，仅 Payco 会员就约 606 万。这一评级反映的是损害，而非 AI 说法。`confidence: B`：入侵有当事公司自己的文件为证，而与 AI 的联系只依据一次扫描观测。`ai_involvement: unverified`，见上方警示。日期取首次入侵尝试之日。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | NHN Cloud：关于安全入侵事故及损害的公告（2026-12-06，更正后版本，韩文） | <https://www.nhncloud.com/kr/support/notice/10363> |
| 2 | Offensive.Agency：84.32.70[.]155 主机页（2026-12-01 首次发现 ARTEX） | <https://offensive.agency/host/84.32.70.155> |
| 3 | DailySecu：NHN Cloud 更正入侵公告（2026-12-20，韩文） | <https://www.dailysecu.com/news/articleView.html?idxno=210377> |
| 4 | DailySecu：与 NHN Cloud 攻击有关的 IP 上出现 ARTEX 控制台（2026-12-07，韩文） | <https://www.dailysecu.com/news/articleView.html?idxno=210023> |
| 5 | 韩联社（经其韩民族中心网站）：安全业界谈 ARTEX 痕迹（2026-12-08，韩文） | <https://www.koreancenter.or.kr/news/articleView.html?idxno=1451136> |
| 6 | 韩联社（经其韩民族中心网站）：hypervisor 失陷并扩散至板桥区域（2026-12-09，韩文） | <https://www.koreancenter.or.kr/news/articleView.html?idxno=1451355> |
| 7 | Money Today：NHN Payco 数据泄露波及 606 万用户和商户（2026-12-08，英文） | <https://www.mt.co.kr/en/tech/2026/12/08/2026120814171931611> |
| 8 | MTN：NHN Cloud 称 Payco 泄露系光州入侵所致（2026-12-08，韩文） | <https://news.mtn.co.kr/article/2026120815593060637> |
| 9 | KDF News：Payco 泄露、ARTEX 痕迹与 NHN 集团其他事件（2026-12-09，韩文） | <https://www.kdfnews.com/news/articleView.html?idxno=191989> |
| 10 | Byline Network：影响扩大到 T-deal 和 Kia Shop（2026-12-14，韩文） | <https://byline.network/2026/12/14-662/> |
| 11 | DailySecu：崇实大学 31,718 人信息泄露（2026-12-11，韩文） | <https://www.dailysecu.com/news/articleView.html?idxno=210161> |
| 12 | ZDNet Korea：Incross 确认 T-deal 会员数据泄露（2026-12-10，韩文） | <https://zdnet.co.kr/view?no=20261210094116> |
| 13 | iThome：NHN Cloud 原始公告与两个 IP 地址（2026-12-08，中文） | <https://www.ithome.com.tw/news/181117> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-11-29`（原始：2026-11-29 05:25 KST 首次入侵尝试（据 NHN Cloud）；2026-12-01 首次在该地址发现 ARTEX；2026-12-04 至 12-05 客户数据被取走；NHN Cloud 公告 2026-12-06；NHN Payco 披露 2026-12-08；NHN Cloud 公告 2026-12-19 更正，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) [`EXFIL`](../../../../taxonomy/types.md#exfil) |
| 评级 | **严重** `critical` |
| 可信度 | **B**——NHN Cloud 自己的公告和各客户的披露证实了入侵；与 ARTEX 的联系只依据一家追踪网站的扫描记录 |
| 真实伤害 | 有——约 606 万 NHN Payco 会员、崇实大学 31,718 人，以及 T-deal 和 Kia Shop 的顾客 |
| AI 参与 | 未经证实 `unverified`——NHN Cloud 认为与攻击有关的一个地址上曾被记录到 ARTEX 控制台；没有任何一方证实使用了 ARTEX |
| 地区 | [韩国](../../../../regions/kr.md) |
| 档案 ID | `2026-11-29-nhn-cloud-payco-breach-artex-console` |

<sub>**分类理由：** 一次云服务商入侵，导致多家客户确认个人信息泄露（`EXFIL`），故为 `incident`、`real_harm: true`，并按多组织触发条件评 `critical`。与攻击有关的地址上曾被记录到 ARTEX 控制台，故暂定 `WEAPON`；由于是否使用未经证实，取 `ai_involvement: unverified` 和 `confidence: B`。NHN Cloud 已不再写首份公告中的 GPU 驱动原因，本条既不视其为已证实，也不视其为已被推翻。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-10-06` [一款开源 agentic 渗透测试工具（ARTEX）被关联到韩国七家银行的入侵](../2026-10/2026-10-06-artex-ai-south-korea-banks.md)<br>  <sub>更早的韩国入侵事件，ARTEX 是通过攻击者自己的服务器追查到的</sub>
- `2026-11-21` [德国 IT 服务商 Planet IC 称攻击者在 11 月入侵其什未林数据中心时使用了 ARTEX AI 框架，梅克伦堡-前波美拉尼亚州多个市镇网站因此停摆数周](2026-11-21-planet-ic-artex-data-center-breach.md)<br>  <sub>前一周另一家遭入侵的托管服务商，由受害方自己点名 ARTEX</sub>
- `2026-10-03` [台湾 91APP 订单数据库遭入侵并发现 ARTEX 痕迹，最多涉及 1,329 个品牌的网店](../2026-10/2026-10-03-91app-commerce-cloud-artex-order-database-breach.md)<br>  <sub>另一个共用平台，入侵波及众多客户企业</sub>

---

[← English original](../../../2026-11/2026-11-29-nhn-cloud-payco-breach-artex-console.md) · [2026-11 index](../../../2026-11/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
