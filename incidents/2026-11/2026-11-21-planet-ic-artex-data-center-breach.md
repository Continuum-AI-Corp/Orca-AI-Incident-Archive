---
id: 2026-11-21-planet-ic-artex-data-center-breach
title: "German IT provider Planet IC says attackers used the ARTEX AI framework in the November breach of its Schwerin data centre, which kept municipal websites in Mecklenburg-Western Pomerania offline for weeks"
title_zh: "德国 IT 服务商 Planet IC 称攻击者在 11 月入侵其什未林数据中心时使用了 ARTEX AI 框架，梅克伦堡-前波美拉尼亚州多个市镇网站因此停摆数周"
title_ja: "独ITプロバイダーPlanet IC、11月のシュヴェリーンのデータセンター侵入で攻撃者がAIフレームワークARTEXを使ったと公表　メクレンブルク＝フォアポンメルン州の自治体サイトが数週間停止"
title_ko: "독일 IT 서비스 업체 Planet IC \"11월 슈베린 데이터센터 침입에 공격자가 AI 프레임워크 ARTEX 사용\"… 메클렌부르크포어포메른주 지자체 웹사이트 수주간 중단"
title_de: "Schweriner IT-Dienstleister Planet IC: Angreifer nutzten beim Einbruch in sein Rechenzentrum im November das KI-Framework ARTEX; kommunale Websites in Mecklenburg-Vorpommern wochenlang offline"
title_fr: "Le prestataire informatique allemand Planet IC affirme que les attaquants ont utilisé le cadre d'IA ARTEX lors de l'intrusion de novembre dans son centre de données de Schwerin, qui a privé des communes du Mecklembourg-Poméranie-Occidentale de leurs sites web pendant des semaines"
title_es: "El proveedor informático alemán Planet IC afirma que los atacantes usaron el marco de IA ARTEX en la intrusión de noviembre en su centro de datos de Schwerin, que dejó sin web durante semanas a municipios de Mecklemburgo-Pomerania Occidental"
date: 2026-11-21
date_raw: "2026-11-21 (unauthorized access to data-centre servers on the evening of Saturday 21 November, per Planet IC; first status notice 2026-11-21 23:45; breach confirmed 2026-11-24; publicly known 2026-11-26; AI use disclosed 2026-12-06; ARTEX named 2026-12-10)"
date_precision: day

kind: incident
type: [WEAPON]
severity: high
confidence: A
real_harm: true
ai_involvement: confirmed

region: [EU]

summary: |
  **On the evening of 21 November 2026 attackers gained unauthorized access to servers in the data centre of Planet IC, a Schwerin IT service provider whose customers include municipalities, associations and companies in the German state of Mecklenburg-Western Pomerania; on 10 December the company said its forensic investigation had identified the "AI framework ARTEX" as the tool used in the attack.** Planet IC took several web servers and services offline as a precaution. On 1 December Tagesschau (NDR) reported that the websites of the cities of Schwerin, Greifswald and Waren and of the Ämter Crivitz, Züssow and Rostocker Heide were still unreachable, as were the customer portal of the energy supplier WEMAG and a housing company's website; Schwerin's site was still running in emergency mode on 16 December. Planet IC says forensic analysis found unauthorized access to systems at individual customers, that the attackers concentrated on reconnoitring its network and system infrastructure and on gathering information for access to further systems, and that there is still no concrete evidence that personal data left. NDR had earlier reported that WEMAG customer data leaked; WEMAG said on 1 December it could not yet say whether customer data was affected. The Rostock public prosecutor's office is investigating, the state data-protection commissioner told customers to rotate their credentials, and Planet IC has published no indicators.

summary_zh: |
  **2026 年 11 月 21 日晚，攻击者未经授权访问了 Planet IC 数据中心的服务器。Planet IC 是位于什未林的 IT 服务商，客户包括德国梅克伦堡-前波美拉尼亚州的市镇、协会和企业；12 月 10 日，该公司称取证调查已查明攻击中使用的工具是“KI-Framework ARTEX”（AI 框架 ARTEX）。** Planet IC 预防性地关停了多台 Web 服务器和多项服务。12 月 1 日，Tagesschau（NDR）报道称，什未林、格赖夫斯瓦尔德和瓦伦三市以及克里维茨、楚索、罗斯托克海德三个行政共同体（Amt）的网站仍无法访问，能源供应商 WEMAG 的客户门户和一家住房公司的网站也是如此；到 12 月 16 日，什未林市网站仍在应急模式下运行。Planet IC 表示，取证分析发现个别客户的系统遭到未授权访问，攻击者的重点是探查其网络与系统基础设施、收集用于访问其他系统的信息，目前仍没有个人数据外泄的具体证据。NDR 此前报道 WEMAG 的客户数据已外泄；WEMAG 在 12 月 1 日表示尚无法确定客户数据是否受影响。罗斯托克检察院已立案调查，州数据保护专员要求客户轮换凭据，Planet IC 未公布任何指标。

summary_ja: |
  **2026年11月21日夜、攻撃者がPlanet ICのデータセンターのサーバーに不正アクセスした。Planet ICはシュヴェリーンのITサービス事業者で、顧客にはドイツ・メクレンブルク＝フォアポンメルン州の自治体、団体、企業が含まれる。12月10日、同社はフォレンジック調査で攻撃に使われたツールが「AIフレームワークARTEX」と特定されたと発表した。** Planet ICは予防措置として複数のWebサーバーとサービスを停止した。12月1日、Tagesschau（NDR）は、シュヴェリーン、グライフスヴァルト、ヴァーレンの3市と、クリーヴィッツ、ツュッソウ、ロストッカー・ハイデの3つのアムトのWebサイトが依然として閲覧できず、エネルギー供給会社WEMAGの顧客ポータルや住宅会社のサイトも同様だと報じた。シュヴェリーン市のサイトは12月16日時点でも緊急モードで運用されていた。Planet ICは、フォレンジック分析で個別の顧客のシステムへの不正アクセスが見つかったこと、攻撃者は同社のネットワークとシステム基盤の偵察と、他のシステムに入るための情報収集に重点を置いていたこと、個人データ流出の具体的な証拠は依然としてないことを明らかにしている。NDRは以前、WEMAGの顧客データが流出したと報じたが、WEMAGは12月1日、顧客データが影響を受けたかどうかはまだ言えないとした。ロストック検察が捜査しており、州のデータ保護監察官は顧客に認証情報の更新を求めた。Planet ICは指標を公表していない。

summary_ko: |
  **2026년 11월 21일 저녁, 공격자가 Planet IC 데이터센터의 서버에 무단 접근했다. Planet IC는 슈베린의 IT 서비스 업체로, 독일 메클렌부르크포어포메른주의 지자체, 협회, 기업을 고객으로 두고 있다. 12월 10일 회사는 포렌식 조사 결과 공격에 쓰인 도구가 "AI 프레임워크 ARTEX"로 확인됐다고 밝혔다.** Planet IC는 예방 차원에서 여러 웹 서버와 서비스를 내렸다. 12월 1일 Tagesschau(NDR)는 슈베린, 그라이프스발트, 바렌 3개 시와 크리비츠, 취소, 로스토커 하이데 3개 암트(Amt)의 웹사이트가 여전히 접속되지 않으며, 에너지 공급업체 WEMAG의 고객 포털과 한 주택 회사의 웹사이트도 마찬가지라고 보도했다. 슈베린시 웹사이트는 12월 16일에도 비상 모드로 운영되고 있었다. Planet IC는 포렌식 분석에서 개별 고객 시스템에 대한 무단 접근이 확인됐고, 공격자는 자사의 네트워크와 시스템 인프라를 정찰하고 다른 시스템에 접근하기 위한 정보를 모으는 데 집중했으며, 개인정보 유출의 구체적 증거는 아직 없다고 밝혔다. NDR은 앞서 WEMAG 고객 데이터가 유출됐다고 보도했지만, WEMAG는 12월 1일 고객 데이터가 영향을 받았는지 아직 말할 수 없다고 했다. 로스토크 검찰이 수사 중이고, 주 개인정보보호 감독관은 고객들에게 자격 증명을 교체하라고 권고했으며, Planet IC는 지표를 공개하지 않았다.

summary_de: |
  **Am Abend des 21. November 2026 verschafften sich Angreifer unbefugten Zugriff auf Server im Rechenzentrum von Planet IC, einem Schweriner IT-Dienstleister, zu dessen Kunden Kommunen, Verbände und Unternehmen in Mecklenburg-Vorpommern gehören; am 10. Dezember teilte das Unternehmen mit, die forensischen Untersuchungen hätten das bei dem Angriff eingesetzte „KI-Framework ARTEX“ identifiziert.** Planet IC nahm mehrere Webserver und Dienste vorsorglich vom Netz. Am 1. Dezember berichtete die Tagesschau (NDR), die Internetauftritte der Städte Schwerin, Greifswald und Waren sowie der Ämter Crivitz, Züssow und Rostocker Heide seien weiter nicht erreichbar, ebenso das Kundenportal des Energieversorgers WEMAG und die Website einer Wohnungsgesellschaft; die Schweriner Seite lief am 16. Dezember noch im Notmodus. Planet IC zufolge ergab die forensische Analyse unbefugte Zugriffe auf Systeme einzelner Kunden, der Schwerpunkt der Angreifer lag auf der Erkundung seiner Netzwerk- und Systeminfrastruktur und auf Informationen für den Zugriff auf weitere Systeme, und konkrete Hinweise auf einen Abfluss personenbezogener Daten gibt es weiterhin nicht. Der NDR hatte zuvor berichtet, Kundendaten der WEMAG seien abgeflossen; die WEMAG erklärte am 1. Dezember, belastbare Aussagen dazu seien noch nicht möglich. Die Staatsanwaltschaft Rostock ermittelt, der Landesdatenschutzbeauftragte riet den Kunden, ihre Zugangsdaten zu erneuern, und Planet IC hat keine Indikatoren veröffentlicht.

summary_fr: |
  **Le soir du 21 novembre 2026, des attaquants ont obtenu un accès non autorisé à des serveurs du centre de données de Planet IC, prestataire informatique de Schwerin dont les clients comprennent des communes, des associations et des entreprises du Land allemand de Mecklembourg-Poméranie-Occidentale ; le 10 décembre, l'entreprise a indiqué que son enquête forensique avait identifié le « cadre d'IA ARTEX » comme l'outil utilisé lors de l'attaque.** Planet IC a mis hors ligne plusieurs serveurs web et services par précaution. Le 1er décembre, Tagesschau (NDR) rapportait que les sites des villes de Schwerin, Greifswald et Waren et des Ämter de Crivitz, Züssow et Rostocker Heide restaient inaccessibles, tout comme le portail client du fournisseur d'énergie WEMAG et le site d'une société de logement ; le site de Schwerin fonctionnait encore en mode d'urgence le 16 décembre. Selon Planet IC, l'analyse forensique a révélé des accès non autorisés aux systèmes de certains clients, les attaquants se sont concentrés sur la reconnaissance de son infrastructure réseau et système et sur la collecte d'informations pour accéder à d'autres systèmes, et il n'existe toujours aucun indice concret de fuite de données personnelles. Le NDR avait auparavant rapporté une fuite de données clients de WEMAG ; WEMAG a déclaré le 1er décembre ne pas pouvoir encore dire si des données clients étaient touchées. Le parquet de Rostock enquête, le délégué régional à la protection des données a demandé aux clients de renouveler leurs identifiants, et Planet IC n'a publié aucun indicateur.

summary_es: |
  **La noche del 21 de noviembre de 2026, unos atacantes obtuvieron acceso no autorizado a servidores del centro de datos de Planet IC, un proveedor de servicios informáticos de Schwerin cuyos clientes incluyen municipios, asociaciones y empresas del estado alemán de Mecklemburgo-Pomerania Occidental; el 10 de diciembre la empresa dijo que su investigación forense había identificado el «marco de IA ARTEX» como la herramienta usada en el ataque.** Planet IC desconectó varios servidores web y servicios como precaución. El 1 de diciembre Tagesschau (NDR) informó de que las webs de las ciudades de Schwerin, Greifswald y Waren y de los Ämter de Crivitz, Züssow y Rostocker Heide seguían inaccesibles, igual que el portal de clientes de la eléctrica WEMAG y la web de una empresa de vivienda; la web de Schwerin seguía en modo de emergencia el 16 de diciembre. Según Planet IC, el análisis forense halló accesos no autorizados a sistemas de clientes concretos, los atacantes se centraron en reconocer su infraestructura de red y sistemas y en reunir información para acceder a otros sistemas, y sigue sin haber indicios concretos de salida de datos personales. El NDR había informado antes de una fuga de datos de clientes de WEMAG; WEMAG dijo el 1 de diciembre que aún no podía afirmar si había datos de clientes afectados. La fiscalía de Rostock investiga, el comisionado regional de protección de datos pidió a los clientes que renovaran sus credenciales y Planet IC no ha publicado indicadores.

sources:
  - url: https://planet-ic.de/status
    label: "Planet IC: Status Rechenzentrum & Backbone, incident notices of 2026-11-21 to 2026-12-10 (German)"
  - url: https://www.datenschutz-mv.de/datenschutz/publikationen/Planet-IC
    label: "LfDI MV (state data-protection commissioner of Mecklenburg-Western Pomerania): Sicherheitsvorfall bei IT-Dienstleister Planet IC (2026-12-02, German)"
  - url: https://www.tagesschau.de/inland/regional/mecklenburgvorpommern/nach-cyberangriff-weiter-viele-internetseiten-in-mv-offline,cyberangriff-172.html
    label: "Tagesschau / NDR: Nach Cyberangriff weiter viele Internetseiten in MV offline (2026-12-01, German)"
  - url: https://www.tagesschau.de/inland/regional/mecklenburgvorpommern/cyberangriff-schwerins-internetseite-weiter-im-notmodus,mvregioschwerin-6952.html
    label: "Tagesschau / NDR: Cyberangriff: Schwerins Internetseite weiter im Notmodus (2026-12-16, German)"
  - url: https://www.security-insider.de/cyberangriff-planet-ic-kunden-websites-offline-wemag-datenabfluss-a-a12ee7057dc60704e62f5d5203418ffd/
    label: "Security-Insider: Cyberangriff auf Planet IC: Viele Kunden-Websites offline (2026-11-27, German)"
  - url: https://www.it-daily.net/shortnews/planet-ic-hacker-attacke-ki-einsatz
    label: "it-daily.net (dpa): Planet IC: Bei Hacker-Attacke war auch KI im Einsatz (2026-12-07, German)"
  - url: https://www.ithome.com.tw/news/181416
    label: "iThome (2026-12-17, Chinese)"
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.44"
---

# German IT provider Planet IC says attackers used the ARTEX AI framework in the November breach of its Schwerin data centre, which kept municipal websites in Mecklenburg-Western Pomerania offline for weeks

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square)

## Summary

**On the evening of 21 November 2026 attackers gained unauthorized access to servers in the data centre of Planet IC, a Schwerin IT service provider whose customers include municipalities, associations and companies in the German state of Mecklenburg-Western Pomerania; on 10 December the company said its forensic investigation had identified the "AI framework ARTEX" as the tool used in the attack.** Planet IC took several web servers and services offline as a precaution. On 1 December Tagesschau (NDR) reported that the websites of the cities of Schwerin, Greifswald and Waren and of the Ämter Crivitz, Züssow and Rostocker Heide were still unreachable, as were the customer portal of the energy supplier WEMAG and a housing company's website; Schwerin's site was still running in emergency mode on 16 December. Planet IC says forensic analysis found unauthorized access to systems at individual customers, that the attackers concentrated on reconnoitring its network and system infrastructure and on gathering information for access to further systems, and that there is still no concrete evidence that personal data left. NDR had earlier reported that WEMAG customer data leaked; WEMAG said on 1 December it could not yet say whether customer data was affected. The Rostock public prosecutor's office is investigating, the state data-protection commissioner told customers to rotate their credentials, and Planet IC has published no indicators.

## Attack chain

```mermaid
flowchart LR
    A["21 Nov evening: attackers using the<br/>ARTEX AI framework gain unauthorized<br/>access to Planet IC data-centre servers"]:::entry
    B["Reconnaissance of network and system<br/>infrastructure; information gathered for<br/>access to further systems; access at<br/>individual customers' systems"]:::step
    C["Planet IC takes web servers and services<br/>offline and builds a new system<br/>environment for a controlled restart"]:::step
    D["Websites of three cities and three Ämter,<br/>WEMAG's portal and other customers offline<br/>for weeks; prosecutor investigating"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**The company.** Planet IC GmbH is an IT service provider, systems house and data-centre operator in Schwerin, the state capital of Mecklenburg-Western Pomerania. According to dpa, its customers include municipalities, associations and companies; the authorities named the energy supplier WEMAG as one of them.

**Planet IC's own timeline.** The company's status page records each step. 21 November, 23:45: access to some websites was blocked "because of a suspected compromise". 24 November: "on Saturday evening, 21 November, there was unauthorized access to servers of our data centre"; external forensic experts and the state criminal police office (LKA) were brought in, and the state data-protection commissioner and the federal office for information security (BSI) were informed. 2 December: forensic analysis "has shown that there was unauthorized access to systems at individual customers", and a new system environment was being prepared. 6 December: the attack "aimed in particular at obtaining information for access to further systems. Artificial intelligence was also used." 10 December: "In the course of the forensic investigations, the AI framework ARTEX used in the attack on our data centre has now also been identified." The same notice says the attackers' activity concentrated on reconnoitring Planet IC's network and system infrastructure, and that not every system taken offline had itself been accessed; part of the restrictions are precautionary shutdowns.

**Who was affected.** Security-Insider (27 November) listed the cities of Schwerin, Waren and Greifswald, the Ämter Rostocker Heide and Züssow, Wobau Wismar, DKB Grund and the Ehrenamtsstiftung MV among customers whose websites were unreachable, and reported that WEMAG had taken compromised systems offline so that tariffs could not be signed online; NRW.Bank, the development bank of North Rhine-Westphalia, also took its website down as a precaution. On 1 December Tagesschau (NDR) reported that the websites of Schwerin, Greifswald and Waren and of the Ämter Crivitz, Züssow and Rostocker Heide were still offline, along with WEMAG's customer portal and the website of the Schwerin housing company Wobau. Schwerin and Greifswald set up replacement websites for online appointments, and the Schwerin city administration expected long outages because its IT systems had to be rebuilt. On 16 December Schwerin's website was still in emergency mode; the city said it would relaunch with a new design and a new provider, a move it had planned anyway but brought forward because of the attack.

**Whether data left.** Accounts differ, and this record keeps them side by side. Security-Insider, citing NDR, reported on 27 November that WEMAG customer data had leaked. WEMAG told Tagesschau on 1 December that it was still unclear whether and how many customer data records were affected and that it would inform affected customers individually. Planet IC has said in every notice since 27 November that there is no evidence of personal data leaving, and on 10 December that neither the investigating authorities nor its forensic investigators have concrete evidence of it. The prosecutor's office said at the time of the 1 December report that it had no findings that data had actually been spied out.

**Authorities.** The Rostock public prosecutor's office for cybercrime opened an investigation for data espionage (Ausspähen von Daten). According to dpa (7 December), the prosecutors said on the preceding Friday (4 December) that there were no verifiable indications yet about the perpetrators or their nationality, and the state data-protection authority had carried out an inspection at Planet IC's Schwerin headquarters on the Thursday before. On 2 December the state data-protection commissioner (LfDI MV) told Planet IC's customers to assess their own exposure and listed eight immediate measures, including reporting to the supervisory authority, rotating passwords, tokens, API keys, certificates and shared secrets, checking multi-factor authentication and network segmentation, and securing and analysing logs. On 16 December the commissioner said the attack was typical of the current situation and that data-breach notifications would probably reach a record this year, partly because attackers increasingly use AI.

**The AI attribution.** The attribution to ARTEX is Planet IC's own, stated as a finding of its forensic investigation; iThome reported it as such on 17 December. Tagesschau's 16 December report renders the company's position as AI having been used in the attack, "a program that has already been used in several attacks". Planet IC has published no indicators, method or initial access vector.

**What is not known.** How the attackers got in; what evidence identified ARTEX; whether any data, personal or otherwise, left Planet IC or its customers; how many customers were affected in total; and who the attackers are.

**How it is graded.** `incident`: a breach confirmed by the provider, with unauthorized access to individual customers' systems and weeks-long outages of municipal and utility websites. `WEAPON` because the provider attributes the attack to the ARTEX offensive AI framework. `high`: real, multi-customer harm at a regional provider of public-sector hosting, with municipal services on replacement sites for weeks, but no confirmed data theft and many outages precautionary; that keeps it below `critical`. `confidence: A`: the affected company's own notices, with the state data-protection commissioner's notice and independent German and Taiwanese reporting. `ai_involvement: confirmed` rests on the victim's forensic finding naming the framework, as in other ARTEX cases recorded here.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | Planet IC: Status Rechenzentrum & Backbone, incident notices of 2026-11-21 to 2026-12-10 (German) | <https://planet-ic.de/status> |
| 2 | LfDI MV (state data-protection commissioner of Mecklenburg-Western Pomerania): Sicherheitsvorfall bei IT-Dienstleister Planet IC (2026-12-02, German) | <https://www.datenschutz-mv.de/datenschutz/publikationen/Planet-IC> |
| 3 | Tagesschau / NDR: Nach Cyberangriff weiter viele Internetseiten in MV offline (2026-12-01, German) | <https://www.tagesschau.de/inland/regional/mecklenburgvorpommern/nach-cyberangriff-weiter-viele-internetseiten-in-mv-offline,cyberangriff-172.html> |
| 4 | Tagesschau / NDR: Cyberangriff: Schwerins Internetseite weiter im Notmodus (2026-12-16, German) | <https://www.tagesschau.de/inland/regional/mecklenburgvorpommern/cyberangriff-schwerins-internetseite-weiter-im-notmodus,mvregioschwerin-6952.html> |
| 5 | Security-Insider: Cyberangriff auf Planet IC: Viele Kunden-Websites offline (2026-11-27, German) | <https://www.security-insider.de/cyberangriff-planet-ic-kunden-websites-offline-wemag-datenabfluss-a-a12ee7057dc60704e62f5d5203418ffd/> |
| 6 | it-daily.net (dpa): Planet IC: Bei Hacker-Attacke war auch KI im Einsatz (2026-12-07, German) | <https://www.it-daily.net/shortnews/planet-ic-hacker-attacke-ki-einsatz> |
| 7 | iThome (2026-12-17, Chinese) | <https://www.ithome.com.tw/news/181416> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-11-21` (raw: 2026-11-21 (unauthorized access to data-centre servers on the evening of Saturday 21 November, per Planet IC; first status notice 2026-11-21 23:45; breach confirmed 2026-11-24; publicly known 2026-11-26; AI use disclosed 2026-12-06; ARTEX named 2026-12-10), precision `day`) |
| Kind | Real incident `incident` |
| Type | [`WEAPON`](../../taxonomy/types.md#weapon) |
| Severity | **High** `high` |
| Confidence | **A** — Planet IC's own status notices and the state data-protection commissioner's notice; Tagesschau/NDR, Security-Insider, dpa and iThome report independently |
| Real harm | Yes — unauthorized access to individual customers' systems; websites of three cities, three Ämter, a utility portal and other customers offline for weeks; whether data left is disputed between NDR's report and the company |
| AI involvement | Confirmed `confirmed` — the company's forensic investigation identified the ARTEX AI framework; no indicators published |
| Region | [Europe](../../regions/eu.md) |
| Archive ID | `2026-11-21-planet-ic-artex-data-center-breach` |

<sub>**Why this classification:** A breach confirmed by the affected provider, which attributes it to the ARTEX AI framework (`WEAPON`), with unauthorized access at individual customers and weeks-long outages of municipal and utility services, hence `incident` and `real_harm: true`. `high`: multi-customer harm at a regional public-sector host, but no confirmed data theft and many outages precautionary. `confidence: A` for the company's own notices plus an official regulator notice. The ARTEX attribution is the company's own and is recorded as such. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Offensive AI capability evolution](../../topics/offensive-ai.md)

**Related records:**

- `2026-11-07` [German host Mittwald breached through a shell-injection flaw in its own MCP server; 56 customer projects compromised](2026-11-07-mittwald-mcp-server-breach.md)<br>  <sub>Another German hosting provider breached in the same month, with customer projects affected</sub>
- `2026-11-24` [Switzerland's NCSC confirms its first successful AI-agent cyberattacks, including on critical-infrastructure operators](2026-11-24-swiss-ncsc-first-ai-agent-attacks.md)<br>  <sub>A European authority reporting AI-agent intrusions at the same time</sub>
- `2026-12-03` [Triple Whale says AI agents using the ARTEX framework breached it](../2026-12/2026-12-03-triple-whale-artex-ai-agents-breach.md)<br>  <sub>Another victim naming ARTEX without publishing indicators</sub>

---

[← 2026-11 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-11/2026-11-21-planet-ic-artex-data-center-breach.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
