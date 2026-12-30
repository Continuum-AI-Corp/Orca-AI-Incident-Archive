---
id: 2026-12-24-china-bank-enterprise-direct-link-ai-attacks
title: "Thieves send forged payment orders through the direct links between Chinese companies' finance systems and banks; the Ministry of Public Security says hackers used AI tools but publishes no evidence, and the payment association contradicts reports that payment institutions' ports were breached"
title_zh: "攻击者借中国企业财务系统与银行的直连通道发出伪造划款指令盗取资金；公安部刑侦局称黑客借助 AI 工具作案，但未公布证据，支付清算协会的说法则与支付机构端口遭入侵的报道相矛盾"
title_ja: "中国企業の財務システムと銀行をつなぐ直結経路から偽の送金指示、資金が盗まれる　公安省はハッカーがAIツールを使ったと発表したが証拠は示さず、決済業界団体の説明は決済機関のポートが侵入されたとの報道と食い違う"
title_ko: "중국 기업 재무 시스템과 은행을 잇는 직접 연결망으로 위조 이체 지시를 보내 자금 탈취… 공안부는 해커가 AI 도구를 썼다고 밝혔지만 증거는 공개하지 않았고, 결제업계 협회의 설명은 결제기관 포트가 뚫렸다는 보도와 엇갈려"
title_de: "Diebe schicken gefälschte Zahlungsaufträge über die Direktanbindung zwischen Finanzsystemen chinesischer Unternehmen und Banken; das Ministerium für öffentliche Sicherheit spricht von Hackern mit KI-Werkzeugen, legt aber keine Belege vor, und der Zahlungsverband widerspricht Berichten über Einbrüche in Ports von Zahlungsinstituten"
title_fr: "Des voleurs envoient de faux ordres de paiement par les liaisons directes entre les systèmes financiers d'entreprises chinoises et les banques ; le ministère de la Sécurité publique affirme que les pirates ont utilisé des outils d'IA mais ne publie aucune preuve, et l'association des paiements contredit les informations sur l'intrusion dans les ports d'établissements de paiement"
title_es: "Ladrones envían órdenes de pago falsas por las conexiones directas entre los sistemas financieros de empresas chinas y los bancos; el Ministerio de Seguridad Pública dice que los piratas usaron herramientas de IA pero no publica pruebas, y la asociación de pagos contradice las informaciones de que se vulneraron puertos de entidades de pago"
date: 2026-12-24
date_raw: "Latest reported wave on the night of 2026-12-24 (Caixin); scanning of ERP products since mid-December 2026 (Broker China); one payment institution says it was attacked from December on; Bank of Quanzhou notice 2026-12-25; Caixin report 2026-12-26; CNCERT Shandong notice 2026-12-27; 360 announcement 2026-12-28; notice by the criminal investigation bureau of the Ministry of Public Security 2026-12-29; Payment & Clearing Association of China statement 2026-12-30"
date_precision: day

kind: incident
type: [WEAPON]
severity: high
confidence: B
real_harm: true
ai_involvement: unverified

region: [CN]

summary: |
  **Attackers have broken into Chinese companies' finance systems and used their direct links to banks to send forged payment orders; on 29 December 2026 the criminal investigation bureau of China's Ministry of Public Security said hackers had used AI tools to scan for flaws, gain control and forge the orders.** The bureau named no tool and published no evidence or total. It says ports of several payment institutions were intruded on; Caixin's industry sources had put the number at more than 50 on 26 December. The Payment & Clearing Association of China contradicts this: it says payment institutions are not connected to the direct payment channel and that, on preliminary findings, sporadic attacks mainly hit companies' own finance systems. Loss figures vary, from several million yuan at individual companies (Caixin) to more than 18 million at one company (Shanghai police), and there is no official total. Before the police notice, NSFOCUS had said the information was not enough to call this an automated AI attack. 360 says it traced an attacker's LLM-driven platform but showed no link to a named victim. AI involvement stays `unverified`: officially asserted, without published evidence.

summary_zh: |
  **攻击者侵入中国企业的财务系统，借其与银行的直连通道发出伪造的划款指令；2026 年 12 月 29 日，公安部刑侦局称，黑客借助 AI 工具扫描漏洞、获取控制权限并伪造付款指令。** 刑侦局没有点名工具，也没有公布证据或总数。它称多家支付机构的端口遭到入侵；财新 12 月 26 日援引业内人士给出的数字是 50 多家。中国支付清算协会的说法与此矛盾：支付机构未接入企业与银行间的直连付款通道，初步核实主要是企业端的财务系统遭到零星攻击。损失数字不一，从个别企业数百万元（财新）到一家公司 1800 多万元（上海警方），没有官方总数。在警方提示之前，绿盟科技曾称现有信息尚不足以认定这是 AI 自动化攻击。360 称追踪到攻击者一个由 LLM 驱动的平台，但没有给出它与任何具名受害方的联系。AI 参与仍记为 `unverified`：官方有此说法，但未公布证据。

summary_ja: |
  **攻撃者が中国企業の財務システムに侵入し、銀行との直結経路を使って偽の送金指示を出している。中国公安省の刑事捜査局は2026年12月29日、ハッカーがAIツールを使って脆弱性を探し、制御権を奪い、支払い指示を偽造したと発表した。** 同局はツール名を挙げず、証拠も総数も公表していない。同局は複数の決済機関のポートが侵入されたとし、財新は12月26日に業界関係者の話としてその数を50社超と報じていた。中国支払清算協会の説明はこれと食い違う。決済機関は企業と銀行の直結支払い経路に接続しておらず、初期確認では主に企業側の財務システムが散発的に攻撃されたという。損失額は、個別企業の数百万元（財新）から1社で1,800万元超（上海警察）まで幅があり、公式の総額はない。NSFOCUSは警察の発表より前に、当時の情報ではAIによる自動攻撃と認定するには足りないとしていた。360はLLM駆動の攻撃者プラットフォームを突き止めたとするが、特定の被害企業とのつながりは示していない。AIの関与は引き続き`unverified`と記録する。当局の主張はあるが、証拠は公表されていない。

summary_ko: |
  **공격자들이 중국 기업의 재무 시스템에 침입해 은행과의 직접 연결망으로 위조 이체 지시를 보내고 있다. 중국 공안부 형사수사국은 2026년 12월 29일 해커들이 AI 도구로 취약점을 훑고 제어권을 얻어 지급 지시를 위조했다고 밝혔다.** 수사국은 도구 이름을 밝히지 않았고 증거나 전체 규모도 공개하지 않았다. 수사국은 여러 결제기관의 포트가 침입당했다고 했으며, 차이신은 12월 26일 업계 관계자를 인용해 그 수를 50여 곳으로 보도한 바 있다. 중국지급청산협회의 설명은 이와 엇갈린다. 결제기관은 기업과 은행 간 직접 지급 통로에 연결돼 있지 않으며, 1차 확인 결과 주로 기업 쪽 재무 시스템이 산발적으로 공격받았다는 것이다. 손실액은 개별 기업 수백만 위안(차이신)에서 한 회사 1,800만 위안 이상(상하이 경찰)까지 다양하고 공식 집계는 없다. NSFOCUS는 경찰 발표 이전에, 당시 정보만으로는 AI 자동화 공격으로 단정하기 부족하다고 밝혔다. 360은 LLM 기반 공격자 플랫폼을 추적했다고 했지만 특정 피해 기업과의 연관성은 제시하지 않았다. AI 관여는 계속 `unverified`로 기록한다. 당국의 주장은 있으나 공개된 증거가 없다.

summary_de: |
  **Angreifer sind in Finanzsysteme chinesischer Unternehmen eingedrungen und haben über deren Direktanbindung an Banken gefälschte Zahlungsaufträge verschickt; am 29. Dezember 2026 erklärte die Kriminalpolizeibehörde des chinesischen Ministeriums für öffentliche Sicherheit, Hacker hätten mit KI-Werkzeugen nach Schwachstellen gesucht, die Kontrolle übernommen und die Aufträge gefälscht.** Die Behörde nannte kein Werkzeug und veröffentlichte weder Belege noch eine Gesamtzahl. Ihr zufolge wurden Ports mehrerer Zahlungsinstitute angegriffen; Branchenquellen von Caixin hatten am 26. Dezember von mehr als 50 gesprochen. Die Payment & Clearing Association of China widerspricht: Zahlungsinstitute seien nicht an den direkten Zahlungskanal angeschlossen, und nach ersten Erkenntnissen hätten vereinzelte Angriffe vor allem die Finanzsysteme der Unternehmen selbst getroffen. Die Schadensangaben reichen von mehreren Millionen Yuan bei einzelnen Unternehmen (Caixin) bis zu mehr als 18 Millionen bei einer Firma (Polizei Shanghai); eine amtliche Gesamtsumme gibt es nicht. NSFOCUS hatte vor der Polizeimeldung erklärt, die Informationen reichten nicht aus, um von einem automatisierten KI-Angriff zu sprechen. 360 will eine LLM-gestützte Angreiferplattform aufgespürt haben, zeigte aber keine Verbindung zu einem benannten Opfer. Die KI-Beteiligung bleibt `unverified`: amtlich behauptet, ohne veröffentlichte Belege.

summary_fr: |
  **Des attaquants se sont introduits dans les systèmes financiers d'entreprises chinoises et ont utilisé leurs liaisons directes avec les banques pour envoyer de faux ordres de paiement ; le 29 décembre 2026, le bureau des enquêtes criminelles du ministère chinois de la Sécurité publique a déclaré que des pirates avaient utilisé des outils d'IA pour rechercher des failles, prendre le contrôle et falsifier les ordres.** Le bureau n'a nommé aucun outil et n'a publié ni preuve ni total. Selon lui, les ports de plusieurs établissements de paiement ont été pénétrés ; le 26 décembre, les sources de Caixin dans le secteur parlaient de plus de 50. La Payment & Clearing Association of China dit le contraire : les établissements de paiement ne sont pas raccordés au canal de paiement direct et, d'après les premières vérifications, des attaques sporadiques ont surtout touché les systèmes financiers des entreprises elles-mêmes. Les pertes annoncées vont de plusieurs millions de yuans dans certaines entreprises (Caixin) à plus de 18 millions dans une seule (police de Shanghai), sans total officiel. Avant l'avis de la police, NSFOCUS avait estimé que les informations ne suffisaient pas pour parler d'une attaque automatisée par IA. 360 dit avoir remonté la piste d'une plateforme d'attaque pilotée par LLM, sans montrer de lien avec une victime nommée. L'implication de l'IA reste `unverified` : affirmée officiellement, sans preuve publiée.

summary_es: |
  **Unos atacantes han entrado en los sistemas financieros de empresas chinas y han usado sus conexiones directas con los bancos para enviar órdenes de pago falsas; el 29 de diciembre de 2026 la oficina de investigación criminal del Ministerio de Seguridad Pública de China afirmó que los piratas habían usado herramientas de IA para buscar fallos, hacerse con el control y falsificar las órdenes.** La oficina no nombró ninguna herramienta ni publicó pruebas o un total. Según ella, se penetró en puertos de varias entidades de pago; el 26 de diciembre, las fuentes del sector citadas por Caixin hablaban de más de 50. La Payment & Clearing Association of China lo contradice: dice que las entidades de pago no están conectadas al canal de pago directo y que, según las primeras comprobaciones, ataques esporádicos afectaron sobre todo a los sistemas financieros de las propias empresas. Las pérdidas comunicadas van de varios millones de yuanes en empresas concretas (Caixin) a más de 18 millones en una sola (policía de Shanghái), sin total oficial. Antes del aviso policial, NSFOCUS había dicho que la información no bastaba para hablar de un ataque automatizado con IA. 360 dice haber rastreado una plataforma atacante impulsada por LLM, pero no mostró ningún vínculo con una víctima identificada. La implicación de la IA sigue como `unverified`: afirmada oficialmente, sin pruebas publicadas.

sources:
  - url: https://web.archive.org/web/20261227155340/https://finance.caixin.com/2026-12-26/102519369.html
    label: "Caixin: hackers use AI to attack direct-link payment accounts, several million yuan taken from some companies (2026-12-26, in Chinese, partly paywalled; archived copy of 2026-12-27, the original address returned a 404 page on 2026-12-30)"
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
  - url: https://www.thepaper.cn/newsDetail_forward_34809822
    label: "The Paper, media post: text of the notice by the criminal investigation bureau of the Ministry of Public Security (2026-12-29, in Chinese)"
  - url: https://www.thepaper.cn/newsDetail_forward_34803029
    label: "The Paper: Shanghai and Urumqi police on individual cases, and an expert's caution (2026-12-28, in Chinese)"
  - url: https://www.thepaper.cn/newsDetail_forward_34812800
    label: "The Paper: response of the Payment & Clearing Association of China (2026-12-30, in Chinese)"
  - url: https://www.globaltimes.cn/page/202612/1377188.shtml
    label: "Global Times: the association's response and the ministry's warning, in English (2026-12-30)"
  - url: https://cn-sec.com/archives/5727557.html
    label: "NSFOCUS CERT, reposted by CN-SEC: notice NS-2026-0062 on the Kingdee EAS bank-enterprise platform flaw, context only (2026-12-30, in Chinese)"
disputed: true
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.46"
---

# Thieves send forged payment orders through the direct links between Chinese companies' finance systems and banks; the Ministry of Public Security says hackers used AI tools but publishes no evidence, and the payment association contradicts reports that payment institutions' ports were breached

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: B](https://img.shields.io/badge/confidence-B-2359A8?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square)

> [!WARNING]
> **The thefts are officially confirmed. The use of AI is now officially asserted too, but no evidence has been published.** On 29 December the criminal investigation bureau of the Ministry of Public Security said hackers had used "AI tools"; Shanghai police, Caixin's payment-industry sources, a security engineer quoted by Broker China and the vendor 360 also say AI was used. None names a tool or has published logs, samples or indicators tied to a victim. NSFOCUS wrote before the police notice that "current information is not enough to conclude that this incident was an automated AI attack" (translated from the Chinese). The accounts also conflict on whether payment institutions' ports were breached and on how much was lost. The sides are set out below, hence `ai_involvement: unverified` and `disputed: true`.

## Summary

**Attackers have broken into Chinese companies' finance systems and used their direct links to banks to send forged payment orders; on 29 December 2026 the criminal investigation bureau of China's Ministry of Public Security said hackers had used AI tools to scan for flaws, gain control and forge the orders.** The bureau named no tool and published no evidence or total. It says ports of several payment institutions were intruded on; Caixin's industry sources had put the number at more than 50 on 26 December. The Payment & Clearing Association of China contradicts this: it says payment institutions are not connected to the direct payment channel and that, on preliminary findings, sporadic attacks mainly hit companies' own finance systems. Loss figures vary, from several million yuan at individual companies (Caixin) to more than 18 million at one company (Shanghai police), and there is no official total. Before the police notice, NSFOCUS had said the information was not enough to call this an automated AI attack. 360 says it traced an attacker's LLM-driven platform but showed no link to a named victim. AI involvement stays `unverified`: officially asserted, without published evidence.

## Attack chain

```mermaid
flowchart LR
    A["Attackers exploit flaws in companies'<br/>ERP and OA systems; police say with<br/>AI tools, no evidence published"]:::entry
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

**The police notice.** On 29 December the criminal investigation bureau of the Ministry of Public Security wrote on its WeChat account that hackers "using AI" had attacked financial systems worldwide, that the direct-link ports of "several payment institutions" had been intruded on and that money had been stolen from company accounts. "Hackers use AI tools to scan companies' OA and ERP systems in bulk, look for flaws, gain control, forge payment instructions and steal company funds", often at night, at weekends and on holidays (translated). It gives no tool, case, number or evidence. This record relies on The Paper's reproduction and Global Times; the ministry's website returned an error and the bureau's own post was not opened. Some reposts, including one credited to People's Daily, read "several institutions" instead of "several payment institutions".

**The payment association disagrees on the route.** On 30 December the Payment & Clearing Association of China said that "payment institutions are not connected to the direct payment channel between companies and banks". On preliminary checks, it said, "sporadic attacks" mainly hit the finance systems of companies that are directly connected to banks and payment institutions (translated). That does not fit the police wording or Caixin's account of more than 50 payment institutions' ports. The statement as reported does not say whether AI was used.

**How much was stolen.** The accounts do not agree, and Guancha notes that there are no official statistics on either the number of companies or the total:

| Source | Loss reported |
|---|---|
| Caixin, industry sources | Several million yuan at individual companies; one source puts one theft in the high millions |
| Bank notices, per The Paper | A company with losses in the millions of yuan |
| FreeBuf, citing alerts from the central bank and several bank head offices | A company with losses on the scale of ten million yuan |
| Bank of Quanzhou notice | "Relatively large" losses in several cases, no figure |
| Shanghai police, 28 December | One company: more than 400 transfers, more than 18 million yuan |
| Urumqi police, 27 December | One company: hundreds of transfers from 18:00 on 22 December to 11:00 on 23 December, no amount; cites central-bank and bank alerts on losses of the order of ten million yuan |

**What the authorities confirm.** CNCERT's Shandong branch wrote on 27 December that cases had recently occurred "in many places across the country" of criminals entering company networks and using the direct link's automatic transfer chain to steal funds. It explains that an attacker who reaches the interface between the ERP and the bank's client system may build false orders with a bank key left online and bypass approval. Bank of Quanzhou told customers on 25 December of several such cases inside and outside its province. Neither text mentions AI; the later notices from the ministry and Shanghai police do. SiliconANGLE, citing Bloomberg, says Chinese banks urged clients to add approval steps after a warning attributed to the People's Bank of China. Urumqi police also cite risk alerts from the central bank and several bank head offices, but the text of the central bank's warning was not found for this record.

**The case for AI.** Apart from the ministry's notice, Shanghai police said on 28 December that a company's finance system had "suffered an AI attack" (translated), without explaining how that was established. Broker China, a Securities Times outlet, reports sweeps of deserialization attacks on Kingdee and Yonyou products since mid-December. It quotes a security engineer saying the attacker is now "an AI that can read code": it plants fileless malware, reads the configuration, decompiles plug-ins and learns the message format from earlier successful payments. On 28 December 360 said its honeypot had caught attack activity and led it to the attacker's back end, whose login page describes an "LLM-driven autonomous penetration-testing platform". By its account the platform holds more than 220,000 vulnerability entries and nearly 12,000 exploit samples, lists more than 100 tasks against more than 700 company domains, and in several tasks took about 12 hours from reconnaissance to a verified payout channel.

**Why it stays unverified.** The ministry's notice is an official statement that AI tools were used, but it offers nothing that outsiders can check, and it is a public safety warning rather than a case report. 360 presents its finding as a response to this incident, but released it together with a security product for the financial sector, named no victim and gave no evidence that this platform was behind the 24 December thefts. No separate technical report was found. NSFOCUS, on a page last modified on 28 December, says the vulnerabilities, attack framework and signing process involved still need to be verified. It also reports, citing 21st Century Business Herald, dozens of cases of encrypted company ledgers on 20 and 21 December, and stresses that no link to the thefts has been shown. The Paper's platform post says several incidents trace back to the .NET Framework flaw Microsoft fixed on 8 December, without giving evidence; much of the rest of that post repeats Broker China word for word, so it is not counted as independent.

**A Kingdee flaw, as context only.** On 30 December NSFOCUS CERT warned of an authentication bypass in Kingdee's EAS bank-enterprise platform (CVSS 9.1, fixed by patch PT182962) that could allow unauthorised payments and that it lists as exploited in the wild. The notice does not mention AI, and no source read for this record links the flaw to these thefts.

**Response.** Yonyou on 24 December and Kingdee on 25 December told customers to close direct-link payments until the bank-side second approval is switched on (FreeBuf). Kingdee also advised payee whitelists, limits and payment time windows. It had not answered National Business Daily when that report was published.

**How it is graded.** `incident`: officially confirmed thefts from companies. `WEAPON` reflects the use of AI tools by attackers as stated by the police and others, which is unproven. `real_harm: true` rests on the police, the CNCERT branch, the bank notice and Caixin's sources. `high`, not `critical`: several organisations lost money, but the number of victims and the total are unknown, and the largest figure is second-hand. Confidence `B`: the thefts have official and independent press support, while most details of the method come from unnamed sources.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | Caixin: hackers use AI to attack direct-link payment accounts, several million yuan taken from some companies (2026-12-26, in Chinese, partly paywalled; archived copy of 2026-12-27, the original address returned a 404 page on 2026-12-30) | <https://web.archive.org/web/20261227155340/https://finance.caixin.com/2026-12-26/102519369.html> |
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
| 13 | The Paper, media post: text of the notice by the criminal investigation bureau of the Ministry of Public Security (2026-12-29, in Chinese) | <https://www.thepaper.cn/newsDetail_forward_34809822> |
| 14 | The Paper: Shanghai and Urumqi police on individual cases, and an expert's caution (2026-12-28, in Chinese) | <https://www.thepaper.cn/newsDetail_forward_34803029> |
| 15 | The Paper: response of the Payment & Clearing Association of China (2026-12-30, in Chinese) | <https://www.thepaper.cn/newsDetail_forward_34812800> |
| 16 | Global Times: the association's response and the ministry's warning, in English (2026-12-30) | <https://www.globaltimes.cn/page/202612/1377188.shtml> |
| 17 | NSFOCUS CERT, reposted by CN-SEC: notice NS-2026-0062 on the Kingdee EAS bank-enterprise platform flaw, context only (2026-12-30, in Chinese) | <https://cn-sec.com/archives/5727557.html> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-12-24` (raw: latest reported wave on the night of 2026-12-24 (Caixin); scanning of ERP products since mid-December 2026 (Broker China); one payment institution says it was attacked from December on; Bank of Quanzhou notice 2026-12-25; Caixin report 2026-12-26; CNCERT Shandong notice 2026-12-27; 360 announcement 2026-12-28; notice by the criminal investigation bureau of the Ministry of Public Security 2026-12-29; Payment & Clearing Association of China statement 2026-12-30, precision `day`) |
| Kind | Real incident `incident` |
| Type | [`WEAPON`](../../taxonomy/types.md#weapon) |
| Severity | **High** `high` |
| Confidence | **B** — thefts confirmed by the Ministry of Public Security's criminal investigation bureau, local police, CNCERT's Shandong branch and a bank notice; the scale and the method rest mostly on unnamed sources, and the police and the payment association differ on the role of payment institutions |
| Real harm | Yes — money stolen from company accounts; reported losses range from several million yuan to more than 18 million yuan at a single company, with no official total |
| AI involvement | Unverified `unverified` — asserted by the Ministry of Public Security's criminal investigation bureau, Shanghai police, Caixin's sources, an engineer quoted by Broker China and 360, all without evidence tied to a victim; absent from the CNCERT Shandong and Bank of Quanzhou notices; NSFOCUS, before the police notice, said the information was not enough to conclude it |
| Disputed | Yes `disputed: true` — whether payment institutions' ports were breached (police and Caixin's sources against the payment association), whether these were automated AI attacks, and how much was lost |
| Region | [China](../../regions/cn.md) |
| Archive ID | `2026-12-24-china-bank-enterprise-direct-link-ai-attacks` |

<sub>**Why this classification:** Real thefts through companies' direct bank links that the police, industry sources and one vendor attribute to attackers using AI tools (`WEAPON`), hence `incident` and `real_harm: true`. `high`: more than one organisation lost money, but neither the number of victims nor the total is established. `ai_involvement: unverified` because the police assertion comes without a named tool or evidence and no other source has published evidence tying an AI tool to a victim; `disputed: true` because the payment association contradicts the police and Caixin's sources on payment institutions' ports, and NSFOCUS declined to conclude that this was an automated AI attack. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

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
