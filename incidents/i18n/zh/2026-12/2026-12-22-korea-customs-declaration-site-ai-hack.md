---
id: 2026-12-22-korea-customs-declaration-site-ai-hack
lang: zh
source: incidents/2026-12/2026-12-22-korea-customs-declaration-site-ai-hack.md
title: "韩国关税厅称旅客海关申报网站遭其判断为利用 AI 的黑客攻击，约 86 万人信息外泄，但未公布作出 AI 判断的依据"
summary: |
  **韩国关税厅 2026 年 12 月 25 日表示，三天前在旅客携带物品海关申报网站上发现异常访问，判断为利用人工智能（AI）的黑客攻击，估计约 86 万人的信息外泄。** 涉及的信息包括姓名、出生日期、护照号前 3 位（其余 6 位已遮蔽）、部分申报内容、同行家属人数以及是否为机组人员。关税厅称已立即阻断访问，规模和原因仍在调查。它没有说明 AI 判断的依据：ZDNet Korea 报道，网站的受托运营方发现了高速、自动化的外部访问，关税厅则以可能被恶意利用为由没有公开具体手法；AI Times 指出，判断依据和攻击者均未公布，也没有说明是人借助 AI，还是 agent 自主行动。ZDNet Korea 称入侵估计发生在 12 月 20 日，两天后才被发现。本条查阅的来源都没有点名具体工具。AI 参与记为 `unverified`。
---

# 韩国关税厅称旅客海关申报网站遭其判断为利用 AI 的黑客攻击，约 86 万人信息外泄，但未公布作出 AI 判断的依据

<sub>Korea Customs Service says a hack it judges to have used AI exposed data of about 860,000 travellers from its customs-declaration site; it has published no basis for the AI judgement</sub>

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

> [!WARNING]
> **数据外泄由官方确认；AI 部分是该机构自己的判断，没有公布证据。** 关税厅的原文是“인공지능(AI)을 활용한 해킹으로 판단되는 비정상적 접근”（被判断为利用人工智能（AI）的黑客攻击的异常访问）。它没有说明依据，没有点名工具或攻击者，也没有说明是人借助 AI，还是 agent 自主行动（AI Times）。最接近理由的，是 ZDNet Korea 报道的网站受托运营方观察到的高速、自动化访问，而普通脚本同样能做到这一点。因此记为 `ai_involvement: unverified`。

## 概要

**韩国关税厅 2026 年 12 月 25 日表示，三天前在旅客携带物品海关申报网站上发现异常访问，判断为利用人工智能（AI）的黑客攻击，估计约 86 万人的信息外泄。** 涉及的信息包括姓名、出生日期、护照号前 3 位（其余 6 位已遮蔽）、部分申报内容、同行家属人数以及是否为机组人员。关税厅称已立即阻断访问，规模和原因仍在调查。它没有说明 AI 判断的依据：ZDNet Korea 报道，网站的受托运营方发现了高速、自动化的外部访问，关税厅则以可能被恶意利用为由没有公开具体手法；AI Times 指出，判断依据和攻击者均未公布，也没有说明是人借助 AI，还是 agent 自主行动。ZDNet Korea 称入侵估计发生在 12 月 20 日，两天后才被发现。本条查阅的来源都没有点名具体工具。AI 参与记为 `unverified`。

## 攻击链

```mermaid
flowchart LR
    A["旅客海关申报网站出现异常访问，<br/>估计始于 12 月 20 日前后"]:::entry
    B["12 月 22 日受托运营方发现高速、<br/>自动化访问；关税厅判断利用了 AI，<br/>依据未公布"]:::step
    C["关税厅阻断访问；<br/>入口和手法未公开"]:::step
    D["估计约 86 万名旅客信息外泄；<br/>护照号后 6 位已遮蔽"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**官方怎么说。** 新闻稿的发布时间是 12 月 25 日 14:00。关税厅称，12 月 22 日在旅客携带物品海关申报网站上确认了异常访问，判断为利用 AI 的黑客攻击，并立即阻断。“해당 해킹으로 현재까지 약 86만명의 정보가 노출된 것으로 추정”（估计该攻击迄今导致约 86 万人的信息外泄），确切规模和经过仍在调查。所列信息有六类：姓名、出生日期、护照号 9 位中的前 3 位、部分申报内容、同行家属人数、是否为机组人员。护照号的其余 6 位以星号显示。

**如何被发现。** ZDNet Korea 报道，受托运营该系统的韩国关税信息院（한국관세정보원）于 12 月 22 日 17 时左右确认了“고속·자동화된 외부 접근”（高速、自动化的外部访问）。该媒体和 Sisaworld 都把估计的入侵时间写为 12 月 20 日，也就是约两天未被察觉。新闻稿没有给出这个更早的日期，因此本条采用发现日期。

**AI 判断。** 关税厅表示，具体手法可能被恶意利用，难以公开，但推定为利用 AI 的攻击（ZDNet Korea）。韩国 AI 专业媒体 AI Times 指出，关税厅既没有公布判断的具体依据，也没有公布攻击者；是在传统入侵过程中使用了 AI，还是由 AI agent 自主实施攻击，均未得到确认。Boannews 称，调查将集中于 AI 以何种方式被使用、实际外泄了多少信息。本条查阅的来源都没有提到 ARTEX 或其他具名工具。

**说法不一之处。** 《京乡周刊》、AI Times 和 ZDNet Korea 称网站于 2021 年开通，约五年的数据外泄，其中《京乡周刊》引述的是关税厅人士；Sisaworld 则称网站自 2022 年 8 月起运行，约四年四个月。新闻稿说“将”向所有疑似受影响者发送通知；《京乡周刊》和 AI Times 报道，KakaoTalk 通知当天已经发出。

**应对。** 关税厅 12 月 24 日由厅长李钟旭（이종욱）主持召开紧急对策会议，成立应急小组，并公开道歉。外泄情况已向个人信息保护委员会申报。关税厅称将请国家情报院和韩国互联网振兴院（KISA）对系统进行联合检查。Sisaworld 报道了对其发现三天后才公开的批评。

**尚不清楚的事项。** 入口、工具、攻击者、数据是否已被出售或使用，以及关税厅为何得出使用了 AI 的结论。

**如何分级。** `incident`：政府机构确认自己的系统遭入侵。`WEAPON` 对应该机构关于攻击者使用 AI 的判断；`EXFIL` 对应其个人信息外泄的估计。`real_harm: true`：由受害机构自己公布。评 `high`，与本档案中同样只有官方 AI 说法、未获证实的其他政府系统入侵（加拿大 NEXCOL、希腊）一致：受影响人数多，但数据不完整，也没有已知的滥用。可信度 `A` 针对入侵本身，不针对 AI 说法。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | 韩国关税厅新闻稿：관세청, 여행자 세관신고 웹 신고정보 해킹 긴급 대응 조치（2026-12-25，韩文） | <https://www.customs.go.kr/kcs/na/ntt/selectNttInfo.do?mi=2891&bbsId=1362&nttSn=10187783&nttSnUrl=b94d4546ed5856c06d34ce45ba3c61b9> |
| 2 | ZDNet Korea：受托运营方的说法、估计入侵时间与未公开的手法（2026-12-25，韩文） | <https://zdnet.co.kr/view/?no=20261225215652> |
| 3 | AI Times（韩国）：关税厅未说明 AI 判断依据（2026-12，韩文） | <https://www.aitimes.com/news/articleView.html?idxno=218874> |
| 4 | 韩联社：首发报道，引用新闻稿（2026-12-25，韩文） | <https://www.yna.co.kr/view/AKR20261225038051002> |
| 5 | 《京乡周刊》：约五年数据，通知已发出（2026-12-25，韩文） | <https://weekly.khan.co.kr/article/202612252000011> |
| 6 | Boannews：调查集中于 AI 如何被使用、实际外泄多少（2026-12-25，韩文） | <https://www.boannews.com/media/view.asp?idx=148243> |
| 7 | Newsis：关税厅的应对与道歉（2026-12-25，韩文） | <https://www.newsis.com/view/NISX20261225_0003924014> |
| 8 | Sisaworld：对网站启用时间的不同说法，以及对披露时间的批评（2026-12，韩文） | <https://www.sisaworld.kr/news/articleView.html?idxno=27489> |
| 9 | 《亚洲经济》：引用新闻稿的英文报道（2026-12-25） | <https://view.asiae.co.kr/en/article/2026122514591631231> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-12-22`（原始：2026-12-22 约 17:00 发现异常访问（关税厅；时刻据 ZDNet Korea）；入侵估计始于 2026-12-20（ZDNet Korea、Sisaworld）；2026-12-24 紧急对策会议；2026-12-25 新闻稿，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) · [`EXFIL`](../../../../taxonomy/types.md#exfil) |
| 评级 | **高** `high` |
| 可信度 | **A**——韩国关税厅自己的新闻稿，韩联社、Newsis、ZDNet Korea、Boannews 等均有报道；针对的是入侵本身，不是 AI 说法 |
| 真实伤害 | 有——该机构估计约 86 万名旅客的个人信息外泄；没有已知的滥用 |
| AI 参与 | 未经证实 `unverified`——该机构自己的判断；没有公布依据、工具或攻击者 |
| 地区 | [韩国](../../../../regions/kr.md) |
| 档案 ID | `2026-12-22-korea-customs-declaration-site-ai-hack` |

<sub>**分类理由：** 政府网站确认遭入侵（`EXFIL`），该机构认为攻击者使用了 AI（`WEAPON`），故为 `incident`，`real_harm: true`。评 `high`：约 86 万人，身份信息不完整，没有已知滥用。`ai_involvement: unverified`，因为这一归因只是官方表态，没有外界可以核查的技术内容。分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-10-06` [一款开源 agentic 渗透测试工具（ARTEX）被关联到韩国七家银行的入侵](../2026-10/2026-10-06-artex-ai-south-korea-banks.md)<br>  <sub>秋季韩国金融机构遭入侵，日志追踪到 ARTEX</sub>
- `2026-11-29` [韩国 NHN Cloud 遭入侵，约 600 万 NHN Payco 会员及其他客户的数据外泄；一个与攻击有关的 IP 上出现过 ARTEX 控制台，但是否用于攻击未经证实](../2026-11/2026-11-29-nhn-cloud-payco-breach-artex-console.md)<br>  <sub>几周前韩国另一起大规模外泄，AI 使用同样未经证实</sub>
- `2026-11-25` [加拿大称疑似使用 AI 工具的攻击者攻破其 NEXCOL 出口许可系统，约 12.5 万份文件受影响](../2026-11/2026-11-25-canada-nexcol-export-permit-breach.md)<br>  <sub>另一套政府贸易许可系统遭入侵，同样由官方归因于 AI 而未公布证据</sub>
- `2026-12-04` [希腊称国家核心数字政务系统遭遇其经历过的最严重攻击之一，部长称入侵尝试的模式与 AI 工具相似](2026-12-04-greece-government-services-ai-assisted-attack.md)<br>  <sub>另一国政府根据访问模式推断使用了 AI</sub>

---

[← English original](../../../2026-12/2026-12-22-korea-customs-declaration-site-ai-hack.md) · [2026-12 index](../../../2026-12/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
