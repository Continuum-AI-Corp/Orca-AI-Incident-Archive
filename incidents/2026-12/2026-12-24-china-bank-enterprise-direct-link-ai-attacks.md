---
id: 2026-12-24-china-bank-enterprise-direct-link-ai-attacks
title: "Thieves send forged payment orders through the direct links between Chinese companies' finance systems and banks; Caixin's sources say AI tools were used against ports of more than 50 payment institutions, while an official notice confirms the thefts without mentioning AI"
title_zh: "攻击者借中国企业财务系统与银行的直连通道发出伪造划款指令盗取资金；财新援引业内人士称黑客借助 AI 工具入侵 50 多家支付机构的端口，官方提示证实盗转案件但未提 AI"
title_ja: "中国企業の財務システムと銀行をつなぐ直結経路から偽の送金指示、資金が盗まれる　財新は業界関係者の話として50社超の決済機関のポートがAIツールで侵入されたと報道、公的機関の注意喚起は窃取を認めるもAIには触れず"
title_ko: "중국 기업 재무 시스템과 은행을 잇는 직접 연결망으로 위조 이체 지시를 보내 자금 탈취… 차이신은 업계 관계자를 인용해 AI 도구로 50여 개 결제기관의 포트가 뚫렸다고 보도, 공공기관 경보는 탈취 사건을 확인했지만 AI는 언급하지 않아"
title_de: "Diebe schicken gefälschte Zahlungsaufträge über die Direktanbindung zwischen Finanzsystemen chinesischer Unternehmen und Banken; laut Quellen von Caixin wurden KI-Werkzeuge gegen Ports von mehr als 50 Zahlungsinstituten eingesetzt, eine amtliche Warnung bestätigt die Diebstähle, erwähnt aber keine KI"
title_fr: "Des voleurs envoient de faux ordres de paiement par les liaisons directes entre les systèmes financiers d'entreprises chinoises et les banques ; selon les sources de Caixin, des outils d'IA ont servi contre les ports de plus de 50 établissements de paiement, tandis qu'un avis officiel confirme les vols sans mentionner l'IA"
title_es: "Ladrones envían órdenes de pago falsas por las conexiones directas entre los sistemas financieros de empresas chinas y los bancos; según fuentes de Caixin, se usaron herramientas de IA contra puertos de más de 50 entidades de pago, mientras que un aviso oficial confirma los robos sin mencionar la IA"
date: 2026-12-24
date_raw: "Latest reported wave on the night of 2026-12-24 (Caixin); scanning of ERP products since mid-December 2026 (Broker China); one payment institution says it was attacked from December on; Bank of Quanzhou notice 2026-12-25; Caixin report 2026-12-26; CNCERT Shandong notice 2026-12-27; 360 announcement 2026-12-28"
date_precision: day

kind: incident
type: [WEAPON]
severity: high
confidence: B
real_harm: true
ai_involvement: unverified

region: [CN]

summary: |
  **Attackers have broken into Chinese companies' finance systems and used their direct links to banks to send forged payment orders; on 26 December 2026 Caixin, citing payment-industry sources, reported that hackers using AI tools had intruded on settlement accounts behind the direct-link ports of more than 50 third-party payment institutions, most recently on the night of 24 December.** "More than 50" counts ports, not companies that lost money, and there is no official total. Loss figures conflict: several million yuan at individual companies (Caixin), or on the scale of ten million yuan (FreeBuf, citing central-bank and bank alerts). CNCERT's Shandong branch and Bank of Quanzhou confirm recent thefts without mentioning AI. Several payment institutions told National Business Daily they had been attacked. NSFOCUS says current information is not enough to call this an automated AI attack. 360 says it traced an attacker's LLM-driven platform aimed at more than 700 company domains, but announced this with a product launch and showed no link to a named victim. AI involvement is recorded as `unverified`.

summary_zh: |
  **攻击者侵入中国企业的财务系统，借其与银行的直连通道发出伪造的划款指令；2026 年 12 月 26 日，财新援引支付行业人士报道，黑客借助 AI 工具入侵了 50 多家第三方支付机构银企直连业务端口的结算账户，最近一波攻击发生在 12 月 24 日夜间。** “50 多家”指的是端口，不是出现资损的企业数，目前没有官方总数。损失数字互相矛盾：财新称个别企业被盗划数百万元，FreeBuf 援引央行和银行的风险提示称已有企业出现千万级损失。国家互联网应急中心（CNCERT）山东分中心和泉州银行证实近期发生盗转案件，但没有提到 AI。多家支付机构向《每日经济新闻》证实受到攻击。绿盟科技称，现有信息尚不足以认定这是 AI 自动化攻击。360 称追踪到攻击者一个由 LLM 驱动、瞄准 700 多个企业域名的平台，但这一说法随产品方案一同发布，也没有给出它与任何具名受害方的联系。AI 参与记为 `unverified`。

summary_ja: |
  **攻撃者が中国企業の財務システムに侵入し、銀行との直結経路を使って偽の送金指示を出している。財新は2026年12月26日、決済業界関係者の話として、AIツールを使うハッカーが50社超の第三者決済機関の銀行直結ポートにひもづく決済口座に侵入し、直近の攻撃は12月24日夜だったと報じた。** 「50社超」はポートの数であり、資金を失った企業の数ではなく、公式の総数はない。損失額は食い違っており、財新は個別企業で数百万元、FreeBufは中央銀行と銀行の注意喚起を引いて1,000万元規模としている。国家インターネット緊急対応センター（CNCERT）山東分センターと泉州銀行は最近の窃取を認めているが、AIには触れていない。複数の決済機関が毎日経済新聞に攻撃を受けたと認めた。NSFOCUSは、現時点の情報ではAIによる自動攻撃と認定するには足りないとしている。360は、700超の企業ドメインを狙うLLM駆動の攻撃者プラットフォームを突き止めたとするが、製品発表に合わせた公表で、特定の被害企業とのつながりは示していない。AIの関与は`unverified`と記録する。

summary_ko: |
  **공격자들이 중국 기업의 재무 시스템에 침입해 은행과의 직접 연결망으로 위조 이체 지시를 보내고 있다. 차이신은 2026년 12월 26일 결제업계 관계자를 인용해, AI 도구를 쓴 해커들이 제3자 결제기관 50여 곳의 은행 직접 연결 포트에 딸린 결제 계좌에 침입했으며 가장 최근 공격은 12월 24일 밤이었다고 보도했다.** '50여 곳'은 포트를 센 것이지 돈을 잃은 기업 수가 아니며, 공식 집계는 없다. 손실액은 엇갈린다. 차이신은 개별 기업에서 수백만 위안, FreeBuf는 중앙은행과 은행들의 경보를 인용해 1천만 위안 규모라고 했다. 국가인터넷응급센터(CNCERT) 산둥 분센터와 취안저우은행은 최근의 탈취 사건을 확인했지만 AI는 언급하지 않았다. 여러 결제기관은 중국 경제지 National Business Daily에 공격을 받았다고 인정했다. NSFOCUS는 현재 정보만으로는 AI 자동화 공격으로 단정하기 부족하다고 밝혔다. 360은 700개가 넘는 기업 도메인을 노린 LLM 기반 공격자 플랫폼을 추적했다고 했지만, 제품 출시와 함께 발표했고 특정 피해 기업과의 연관성은 제시하지 않았다. AI 관여는 `unverified`로 기록한다.

summary_de: |
  **Angreifer sind in Finanzsysteme chinesischer Unternehmen eingedrungen und haben über deren Direktanbindung an Banken gefälschte Zahlungsaufträge verschickt; am 26. Dezember 2026 berichtete Caixin unter Berufung auf Quellen aus der Zahlungsbranche, Hacker mit KI-Werkzeugen seien in Abwicklungskonten hinter den Direktanbindungs-Ports von mehr als 50 Drittzahlungsinstituten eingedrungen, zuletzt in der Nacht des 24. Dezember.** „Mehr als 50“ zählt Ports, nicht geschädigte Unternehmen; eine amtliche Gesamtzahl gibt es nicht. Die Schadensangaben widersprechen sich: mehrere Millionen Yuan bei einzelnen Unternehmen (Caixin) oder eine Größenordnung von zehn Millionen Yuan (FreeBuf unter Berufung auf Warnungen der Zentralbank und von Banken). Die CNCERT-Zweigstelle Shandong und die Bank of Quanzhou bestätigen jüngste Diebstähle, ohne KI zu erwähnen. Mehrere Zahlungsinstitute bestätigten der National Business Daily Angriffe. NSFOCUS zufolge reichen die vorliegenden Informationen nicht aus, um von einem automatisierten KI-Angriff zu sprechen. 360 will eine LLM-gestützte Angreiferplattform mit mehr als 700 anvisierten Unternehmensdomains aufgespürt haben, gab dies aber zusammen mit einer Produkteinführung bekannt und zeigte keine Verbindung zu einem benannten Opfer. Die KI-Beteiligung wird als `unverified` geführt.

summary_fr: |
  **Des attaquants se sont introduits dans les systèmes financiers d'entreprises chinoises et ont utilisé leurs liaisons directes avec les banques pour envoyer de faux ordres de paiement ; le 26 décembre 2026, Caixin, citant des sources du secteur des paiements, a rapporté que des pirates utilisant des outils d'IA avaient pénétré des comptes de règlement rattachés aux ports de liaison directe de plus de 50 établissements de paiement tiers, la dernière vague datant de la nuit du 24 décembre.** « Plus de 50 » compte des ports, pas des entreprises ayant perdu de l'argent, et il n'existe pas de total officiel. Les montants divergent : plusieurs millions de yuans dans certaines entreprises (Caixin), ou de l'ordre de dix millions de yuans (FreeBuf, citant des alertes de la banque centrale et de banques). L'antenne du CNCERT au Shandong et la Bank of Quanzhou confirment des vols récents sans mentionner l'IA. Plusieurs établissements de paiement ont confirmé au National Business Daily avoir été attaqués. Selon NSFOCUS, les informations actuelles ne suffisent pas pour parler d'une attaque automatisée par IA. 360 dit avoir remonté la piste d'une plateforme d'attaque pilotée par LLM visant plus de 700 domaines d'entreprises, mais l'a annoncé avec un lancement de produit et n'a montré aucun lien avec une victime nommée. L'implication de l'IA est enregistrée comme `unverified`.

summary_es: |
  **Unos atacantes han entrado en los sistemas financieros de empresas chinas y han usado sus conexiones directas con los bancos para enviar órdenes de pago falsas; el 26 de diciembre de 2026 Caixin, citando fuentes del sector de pagos, informó de que piratas con herramientas de IA habían penetrado en cuentas de liquidación asociadas a los puertos de conexión directa de más de 50 entidades de pago de terceros, la última vez en la noche del 24 de diciembre.** «Más de 50» cuenta puertos, no empresas que perdieron dinero, y no hay un total oficial. Las cifras de pérdidas no coinciden: varios millones de yuanes en empresas concretas (Caixin) o del orden de diez millones de yuanes (FreeBuf, que cita alertas del banco central y de bancos). La delegación del CNCERT en Shandong y el Bank of Quanzhou confirman robos recientes sin mencionar la IA. Varias entidades de pago confirmaron a National Business Daily que fueron atacadas. Según NSFOCUS, la información actual no basta para afirmar que fuera un ataque automatizado con IA. 360 dice haber rastreado una plataforma atacante impulsada por LLM dirigida a más de 700 dominios de empresas, pero lo anunció junto con un lanzamiento de producto y no mostró ningún vínculo con una víctima identificada. La implicación de la IA se registra como `unverified`.

sources:
  - url: https://finance.caixin.com/2026-12-26/102519369.html
    label: "Caixin: hackers use AI to attack direct-link payment accounts, several million yuan taken from some companies (2026-12-26, in Chinese, partly paywalled)"
  - url: https://www.secrss.com/articles/97009
    label: "CNCERT Shandong branch, reposted by Secrss: risk notice on fund security in direct-link (CBS) systems (2026-12-27, in Chinese)"
  - url: https://www.secrss.com/articles/96986
    label: "Bank of Quanzhou, reposted by Secrss: notice on attacks on corporate finance systems causing losses (2026-12-25, in Chinese)"
  - url: https://www.mrjjxw.com/articles/2026-12-27/4688388.html
    label: "National Business Daily: payment institutions confirm they were recently attacked (2026-12-27, in Chinese)"
  - url: https://news.qq.com/rain/a/20261228A07U2F00
    label: "Guancha: what the figure of more than 50 means, and what is confirmed (2026-12-28, in Chinese)"
  - url: https://finance.sina.com.cn/stock/zqgd/2026-12-27/doc-inkfqufc0635039.shtml
    label: "Broker China, via Sina Finance: attack method and vendors' urgent notices (2026-12-27, in Chinese)"
  - url: https://www.freebuf.com/articles/520550.html
    label: "FreeBuf: central-bank and bank alerts, losses and attack paths (2026-12-27, in Chinese)"
  - url: https://blog.nsfocus.net/%e9%93%b6%e4%bc%81%e7%9b%b4%e8%81%94%e8%b5%84%e9%87%91%e5%ae%89%e5%85%a8%e9%a3%8e%e9%99%a9%e9%a2%84%e8%ad%a6%ef%bc%8c%e7%bb%bf%e7%9b%9f%e7%a7%91%e6%8a%80%e5%8f%91%e5%b8%83%e9%a3%8e%e9%99%a9%e6%8f%90/
    label: "NSFOCUS: risk notice on direct-link fund security, with its reservation about the AI claim (2026-12, in Chinese)"
  - url: https://news.qq.com/rain/a/20261228A06NHY00
    label: "360, via Stockstar: traces an attacker's AI platform and launches a product for the financial sector (2026-12-28, in Chinese)"
  - url: https://www.thepaper.cn/newsDetail_forward_34800389
    label: "The Paper, platform post: losses in bank notices and the .NET Framework claim (2026-12-28, in Chinese)"
  - url: https://www.secrss.com/articles/97004
    label: "Phoenix Tech, reposted by Secrss: Caixin's report with a UnionPay source on the breached fourth-party interface (2026-12-27, in Chinese)"
  - url: https://siliconangle.com/2026/12/27/more-than-50-chinese-payment-firms-targeted-by-hackers-using-ai-tools/
    label: "SiliconANGLE: more than 50 Chinese payment firms targeted, with Bloomberg on the central-bank warning (2026-12-27)"
disputed: true
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.46"
---

# Thieves send forged payment orders through the direct links between Chinese companies' finance systems and banks; Caixin's sources say AI tools were used against ports of more than 50 payment institutions, while an official notice confirms the thefts without mentioning AI

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: B](https://img.shields.io/badge/confidence-B-2359A8?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square)

> [!WARNING]
> **The thefts are officially confirmed; the use of AI is not.** Caixin's payment-industry sources, a security engineer quoted by Broker China and the vendor 360 say AI was used. The notices from CNCERT's Shandong branch and Bank of Quanzhou do not mention it, and NSFOCUS writes that "current information is not enough to conclude that this incident was an automated AI attack" (translated from the Chinese). No tool has been named and no logs, samples or indicators tied to a victim have been published. The loss figures also conflict. Both sides are set out below, hence `ai_involvement: unverified` and `disputed: true`.

## Summary

**Attackers have broken into Chinese companies' finance systems and used their direct links to banks to send forged payment orders; on 26 December 2026 Caixin, citing payment-industry sources, reported that hackers using AI tools had intruded on settlement accounts behind the direct-link ports of more than 50 third-party payment institutions, most recently on the night of 24 December.** "More than 50" counts ports, not companies that lost money, and there is no official total. Loss figures conflict: several million yuan at individual companies (Caixin), or on the scale of ten million yuan (FreeBuf, citing central-bank and bank alerts). CNCERT's Shandong branch and Bank of Quanzhou confirm recent thefts without mentioning AI. Several payment institutions told National Business Daily they had been attacked. NSFOCUS says current information is not enough to call this an automated AI attack. 360 says it traced an attacker's LLM-driven platform aimed at more than 700 company domains, but announced this with a product launch and showed no link to a named victim. AI involvement is recorded as `unverified`.

## Attack chain

```mermaid
flowchart LR
    A["Attackers exploit flaws in companies'<br/>ERP and OA systems; sources say<br/>AI tools helped, unverified"]:::entry
    B["They alter code or payment data<br/>inside the finance system"]:::step
    C["Valid certificates sign forged orders,<br/>which go to the bank over<br/>the direct link"]:::step
    D["Money leaves company accounts;<br/>reported losses conflict,<br/>no official total"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**What Caixin reported.** A bank-enterprise direct link lets a company's finance software send payment orders straight to its bank, with nobody logging in to online banking. Caixin wrote on 26 December that, according to several payment-industry sources, the settlement accounts behind such ports at more than 50 third-party payment institutions had been intruded on by hackers using AI tools. Attackers got into companies' ERP and office-automation systems through vulnerabilities, changed system code and sent transfer orders to the bank. Most of the interfaces used ERP software from vendors such as Kingdee and Yonyou. Two sources confirmed one company with losses, whose interface came from a "fourth party", an agent of a Shanghai payment institution. A UnionPay source also confirmed that a fourth-party interface had been breached (Phoenix Tech).

**What "more than 50" means.** Guancha states that the number refers to payment institutions' ports that were intruded on, not to more than 50 companies that lost money. Some English-language headlines blur the two. On 27 December several payment institutions confirmed to National Business Daily that they had recently been attacked; one said its controls and authentication had kept funds and information safe.

**How much was stolen.** The accounts do not agree, and Guancha notes that there are no official statistics on either the number of companies or the total:

| Source | Loss reported |
|---|---|
| Caixin, industry sources | Several million yuan at individual companies; one source puts one theft in the high millions |
| Bank notices, per The Paper | A company with losses in the millions of yuan |
| FreeBuf, citing alerts from the central bank and several bank head offices | A company with losses on the scale of ten million yuan |
| Bank of Quanzhou notice | "Relatively large" losses in several cases, no figure |

**What the authorities confirm.** CNCERT's Shandong branch wrote on 27 December that cases had recently occurred "in many places across the country" of criminals entering company networks and using the direct link's automatic transfer chain to steal funds. It explains that an attacker who reaches the interface between the ERP and the bank's client system may build false orders with a bank key left online and bypass approval. Bank of Quanzhou told customers on 25 December of several such cases inside and outside its province. Neither text mentions AI. SiliconANGLE, citing Bloomberg, says Chinese banks urged clients to add approval steps after a warning attributed to the People's Bank of China; that warning was not found for this record.

**The case for AI.** Broker China, a Securities Times outlet, reports sweeps of deserialization attacks on Kingdee and Yonyou products since mid-December. It quotes a security engineer saying the attacker is now "an AI that can read code": it plants fileless malware, reads the configuration, decompiles plug-ins and learns the message format from earlier successful payments. On 28 December 360 said its honeypot had caught attack activity and led it to the attacker's back end, whose login page describes an "LLM-driven autonomous penetration-testing platform". By its account the platform holds more than 220,000 vulnerability entries and nearly 12,000 exploit samples, lists more than 100 tasks against more than 700 company domains, and in several tasks took about 12 hours from reconnaissance to a verified payout channel.

**Why it stays unverified.** 360 presents its finding as a response to this incident, but released it together with a security product for the financial sector, named no victim and gave no evidence that this platform was behind the 24 December thefts. No separate technical report was found. NSFOCUS says the vulnerabilities, attack framework and signing process involved still need to be verified. It also reports, citing 21st Century Business Herald, dozens of cases of encrypted company ledgers on 20 and 21 December, and stresses that no link to the thefts has been shown. The Paper's platform post says several incidents trace back to the .NET Framework flaw Microsoft fixed on 8 December, without giving evidence; much of the rest of that post repeats Broker China word for word, so it is not counted as independent.

**Response.** Yonyou on 24 December and Kingdee on 25 December told customers to close direct-link payments until the bank-side second approval is switched on (FreeBuf). Kingdee also advised payee whitelists, limits and payment time windows. It had not answered National Business Daily when that report was published.

**How it is graded.** `incident`: officially confirmed thefts from companies. `WEAPON` reflects the reported use of AI tools by attackers, which is unproven. `real_harm: true` rests on the CNCERT branch, the bank notice and Caixin's sources. `high`, not `critical`: several organisations lost money, but the number of victims and the total are unknown, and the largest figure is second-hand. Confidence `B`: the thefts have official and independent press support, while most details come from unnamed sources.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | Caixin: hackers use AI to attack direct-link payment accounts, several million yuan taken from some companies (2026-12-26, in Chinese, partly paywalled) | <https://finance.caixin.com/2026-12-26/102519369.html> |
| 2 | CNCERT Shandong branch, reposted by Secrss: risk notice on fund security in direct-link (CBS) systems (2026-12-27, in Chinese) | <https://www.secrss.com/articles/97009> |
| 3 | Bank of Quanzhou, reposted by Secrss: notice on attacks on corporate finance systems causing losses (2026-12-25, in Chinese) | <https://www.secrss.com/articles/96986> |
| 4 | National Business Daily: payment institutions confirm they were recently attacked (2026-12-27, in Chinese) | <https://www.mrjjxw.com/articles/2026-12-27/4688388.html> |
| 5 | Guancha: what the figure of more than 50 means, and what is confirmed (2026-12-28, in Chinese) | <https://news.qq.com/rain/a/20261228A07U2F00> |
| 6 | Broker China, via Sina Finance: attack method and vendors' urgent notices (2026-12-27, in Chinese) | <https://finance.sina.com.cn/stock/zqgd/2026-12-27/doc-inkfqufc0635039.shtml> |
| 7 | FreeBuf: central-bank and bank alerts, losses and attack paths (2026-12-27, in Chinese) | <https://www.freebuf.com/articles/520550.html> |
| 8 | NSFOCUS: risk notice on direct-link fund security, with its reservation about the AI claim (2026-12, in Chinese) | <https://blog.nsfocus.net/%e9%93%b6%e4%bc%81%e7%9b%b4%e8%81%94%e8%b5%84%e9%87%91%e5%ae%89%e5%85%a8%e9%a3%8e%e9%99%a9%e9%a2%84%e8%ad%a6%ef%bc%8c%e7%bb%bf%e7%9b%9f%e7%a7%91%e6%8a%80%e5%8f%91%e5%b8%83%e9%a3%8e%e9%99%a9%e6%8f%90/> |
| 9 | 360, via Stockstar: traces an attacker's AI platform and launches a product for the financial sector (2026-12-28, in Chinese) | <https://news.qq.com/rain/a/20261228A06NHY00> |
| 10 | The Paper, platform post: losses in bank notices and the .NET Framework claim (2026-12-28, in Chinese) | <https://www.thepaper.cn/newsDetail_forward_34800389> |
| 11 | Phoenix Tech, reposted by Secrss: Caixin's report with a UnionPay source on the breached fourth-party interface (2026-12-27, in Chinese) | <https://www.secrss.com/articles/97004> |
| 12 | SiliconANGLE: more than 50 Chinese payment firms targeted, with Bloomberg on the central-bank warning (2026-12-27) | <https://siliconangle.com/2026/12/27/more-than-50-chinese-payment-firms-targeted-by-hackers-using-ai-tools/> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-12-24` (raw: latest reported wave on the night of 2026-12-24 (Caixin); scanning of ERP products since mid-December 2026 (Broker China); one payment institution says it was attacked from December on; Bank of Quanzhou notice 2026-12-25; Caixin report 2026-12-26; CNCERT Shandong notice 2026-12-27; 360 announcement 2026-12-28, precision `day`) |
| Kind | Real incident `incident` |
| Type | [`WEAPON`](../../taxonomy/types.md#weapon) |
| Severity | **High** `high` |
| Confidence | **B** — thefts confirmed by CNCERT's Shandong branch and a bank notice, attacks confirmed by payment institutions to National Business Daily; the scale and the method rest mostly on unnamed sources |
| Real harm | Yes — money stolen from company accounts; reported losses range from several million yuan to the scale of ten million yuan, with no official total |
| AI involvement | Unverified `unverified` — claimed by Caixin's sources, an engineer quoted by Broker China and 360; absent from the official and bank notices; NSFOCUS says the information is not enough to conclude it |
| Disputed | Yes `disputed: true` — whether AI carried out the attacks, and how much was lost |
| Region | [China](../../regions/cn.md) |
| Archive ID | `2026-12-24-china-bank-enterprise-direct-link-ai-attacks` |

<sub>**Why this classification:** Real thefts through companies' direct bank links that industry sources and one vendor attribute to attackers using AI tools (`WEAPON`), hence `incident` and `real_harm: true`. `high`: more than one organisation lost money, but neither the number of victims nor the total is established. `ai_involvement: unverified` because no source has published evidence tying an AI tool to a victim and the official notice is silent on AI; `disputed: true` because NSFOCUS explicitly declines the conclusion that others draw. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Offensive AI capability evolution](../../topics/offensive-ai.md)

**Related records:**

- `2026-08-17` [Storm-3358 ran a Hermes Agent ("LOLA") that did nearly all the hands-on hacking of lenders and payment firms; the group's own logs claim hundreds of fraudulent payouts in India, Nigeria and Indonesia, none verified with a victim](../2026-08/2026-08-17-storm-3358-lola-hermes-agent-lender-payouts.md)<br>  <sub>An agent used against lenders and payment firms to trigger payouts, there documented from the operator's own files</sub>
- `2026-12-16` [CSG takes its billing and CSG Forte payment systems offline after what it believes was an "AI-assisted cyberattack"; US counties, utilities and rent platforms lose payment and billing services](2026-12-16-csg-forte-payments-ai-assisted-cyberattack.md)<br>  <sub>A payment provider attacked eight days earlier, also with an unproven AI claim</sub>
- `2026-10-06` [An open-source agentic pen-test tool (ARTEX) is tied to breaches at seven South Korean banks](../2026-10/2026-10-06-artex-ai-south-korea-banks.md)<br>  <sub>The earlier wave of attacks on financial institutions, with ARTEX traced in the logs</sub>
- `2026-12-09` [NemesIIS (CVE-2026-142748): ARTEX AI agents ran post-exploitation in the mass exploitation of a critical ASP.NET flaw, hunting machine keys and cloud secrets, Microsoft and four security firms report](2026-12-09-nemesiis-artex-agents-aspnet-mass-exploitation.md)<br>  <sub>The .NET Framework flaw that The Paper's post links to these thefts, without evidence</sub>

---

[← 2026-12 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-12/2026-12-24-china-bank-enterprise-direct-link-ai-attacks.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
