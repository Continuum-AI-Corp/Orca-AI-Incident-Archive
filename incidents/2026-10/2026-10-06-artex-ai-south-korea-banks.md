---
id: 2026-10-06-artex-ai-south-korea-banks
title: "An open-source agentic pen-test tool (ARTEX) is tied to breaches at seven South Korean banks"
title_zh: "一款开源 agentic 渗透测试工具（ARTEX）被关联到韩国七家银行的入侵"
title_ja: "オープンソースのagentic侵入テストツール（ARTEX）が韓国7行の侵害に関連づけられる"
title_ko: "오픈소스 agentic 침투테스트 도구(ARTEX)가 한국 7개 은행 침해와 연관됐다"
title_de: "Ein quelloffenes agentisches Pentest-Tool (ARTEX) wird mit Einbrüchen bei sieben südkoreanischen Banken in Verbindung gebracht"
title_fr: "Un outil de pentest agentique open-source (ARTEX) est lié à des intrusions chez sept banques sud-coréennes"
title_es: "Una herramienta agéntica de pentest de código abierto (ARTEX) se vincula a brechas en siete bancos surcoreanos"
date: 2026-10-06
date_raw: "campaign from 2026-09-28; public disclosure 2026-10-06"
date_precision: day

kind: incident
type: [WEAPON, EXFIL]
severity: critical
confidence: A
real_harm: true
ai_involvement: confirmed

region: [KR]

summary: |
  **Between about 28 September and early October 2026, attackers breached at least **seven South Korean financial institutions** — Shinhan, KB Kookmin, Hana, BNK Busan, Yegaram Savings, Welcome Savings and Hyundai Capital — exposing **roughly 66,000 individuals' records (reports range 65,000–68,000) plus ~2,200 corporate records**; investigators tracing the attack logs attribute the activity to **ARTEX, an open-source "autonomous penetration-testing" tool driven by multiple AI agents running on commercial models.**** South Korea's president publicly acknowledged on **6 October** that "signs have emerged of AI being used." The intruders hit **internet-facing auxiliary systems** — loan-agent lookup portals, employee mobile work-support and sales-support apps — and did **not** reach core banking, which stays physically network-separated under Korean regulation. The worst single losses: Shinhan ~25,000 customers (including 66 national ID numbers) and Yegaram Savings ~40,000 people. The Financial Security Institute's assessment is that the **AI "did not act independently without human involvement"** — a human-directed operation using an agentic tool. Attribution of the operator is uncertain (the tool is public and the IPs globally distributed), and **no regulator has formally confirmed the ARTEX link**, which rests on attack-log analysis. Regulators responded by **suspending a planned round of network-separation deregulation**. On 5 November 2026 the Financial Services Commission (FSC) reported that, from 30 September to 3 November, 40 intrusion incidents had been reported at 37 financial companies across the whole sector, with about 473,000 records leaked and about KRW 1 billion of company-held funds stolen at small crypto, e-finance and P2P-lending firms (no individual-user losses yet); the FSC did not attribute these 40 incidents to ARTEX or to AI. Recorded `incident` / `WEAPON` + `EXFIL` / `critical` / `real_harm: true`.

summary_zh: |
  **2026 年约 9 月 28 日至 10 月初，攻击者攻破至少 **七家韩国金融机构**——新韩、KB 国民、Hana、BNK 釜山、Yegaram 储蓄、Welcome 储蓄与现代资本——泄露 **约 6.6 万人记录（各源 6.5 万–6.8 万）及约 2200 条企业记录**；调查者据攻击日志把活动关联到 **ARTEX——一款由多个 AI agent（跑在商用模型上）驱动的开源"自主渗透测试"工具。**** 韩国总统于 **10 月 6 日**公开表示"已出现使用 AI 的迹象"。入侵者打的是**面向互联网的外围系统**——贷款中介查询门户、员工移动办公支持与销售支持应用——并**未**触及核心银行（按韩国监管核心系统物理网络隔离）。单家损失最重：新韩约 2.5 万客户（含 66 个身份证号）、Yegaram 储蓄约 4 万人。金融安全院的研判是 **AI "并非在无人参与下独立行动"**——一次由人主导、使用 agentic 工具的行动。操作者归因不明（工具公开、IP 全球分散），且**没有监管机构正式确认 ARTEX 关联**，该关联基于攻击日志分析。监管方作出的反应是**暂停一轮原定的网络隔离放松**。2026 年 11 月 5 日，金融委员会（FSC）通报：9 月 30 日至 11 月 3 日全金融业共 37 家公司申报 40 起入侵事故，约 47.3 万条信息外泄，部分小型虚拟资产、电子金融与 P2P 借贷公司被盗自有资金约 10 亿韩元（个人用户尚无损失）；金融委并未将这 40 起事故归于 ARTEX 或 AI。记为 `incident` / `WEAPON` + `EXFIL` / `critical` / `real_harm: true`。

summary_ja: |
  **2026年9月28日頃から10月初旬にかけて、攻撃者は少なくとも**韓国の7金融機関**——新韓、KB国民、ハナ、BNK釜山、Yegaram貯蓄、Welcome貯蓄、現代キャピタル——を侵害し、**約6万6千人分の記録（各報道で6.5万〜6.8万）と約2,200件の法人記録**を露出させた。攻撃ログを追った調査は、この活動を**ARTEX——商用モデル上で動く複数のAIエージェントによって駆動されるオープンソースの「自律的侵入テスト」ツール**に帰属させている。** 韓国大統領は**10月6日**に「AIが使われた兆候が出ている」と公に認めた。侵入者が突いたのは**インターネットに面した補助系統**——ローン仲介照会ポータル、従業員モバイル支援・営業支援アプリ——で、韓国規制下で物理的にネットワーク分離されたコア банキングには**到達していない**。最大の被害：新韓 約2.5万人（国民登録番号66件を含む）、Yegaram貯蓄 約4万人。金融保安院の評価は、**AIが「人の関与なしに独立して行動したわけではない」**——agenticツールを用いた人間主導の作戦だ。実行者の帰属は不確か（ツールは公開、IPは世界各地）で、**ARTEXとの関連を正式に確認した規制当局はない**（攻撃ログ解析に基づく）。規制側は**予定していたネットワーク分離の規制緩和の一巡を停止**した。2026年11月5日、金融委員会（FSC）は、9月30日〜11月3日に金融業界全体で37社・40件の侵害事故が申告され、約47.3万件の情報が流出し、一部の小規模な仮想資産・電子金融・P2P融資業者で会社管理資金約10億ウォンが奪取された（個人利用者の損失はまだ生じていない）と発表した。金融委はこの40件をARTEXやAIによるものとはしていない。`incident` / `WEAPON` + `EXFIL` / `critical` / `real_harm: true`

summary_ko: |
  **2026년 9월 28일경부터 10월 초 사이, 공격자가 최소 **한국 7개 금융기관**——신한, KB국민, 하나, BNK부산, 예가람저축, 웰컴저축, 현대캐피탈——을 침해해 **약 6만 6천 명의 기록(보도별 6.5만~6.8만)과 약 2,200건의 법인 기록**을 노출시켰다. 공격 로그를 추적한 조사는 이 활동을 **ARTEX——상용 모델 위에서 동작하는 다수 AI 에이전트로 구동되는 오픈소스 "자율 침투테스트" 도구**에 연결한다.** 한국 대통령은 **10월 6일** "AI가 사용된 정황이 나타났다"고 공개적으로 인정했다. 침입자는 **인터넷에 노출된 보조 시스템**——대출모집인 조회 포털, 임직원 모바일 업무지원·영업지원 앱——을 공략했고, 한국 규제상 물리적으로 망분리된 코어뱅킹에는 **도달하지 못했다**. 최대 피해: 신한 약 2.5만 고객(주민등록번호 66건 포함), 예가람저축 약 4만 명. 금융보안원의 판단은 **AI가 "사람의 개입 없이 독립적으로 행동하지 않았다"**——agentic 도구를 사용한 인간 주도 작전이다. 공격자 귀속은 불확실하며(도구가 공개돼 있고 IP가 전 세계 분산), **ARTEX 연관을 공식 확인한 규제기관은 없다**(공격 로그 분석에 근거). 규제 당국은 **예정됐던 망분리 규제완화 한 차례를 중단**했다. 2026년 11월 5일 금융위원회(FSC)는 9월 30일~11월 3일 전 금융권 37개사에서 40건의 침해사고가 신고되고 약 47.3만 건의 정보가 유출됐으며, 일부 소규모 가상자산·전자금융·온투업자에서 회사 관리 자금 약 10억 원이 탈취됐다고(개인 이용자 손실은 아직 없음) 발표했다. 금융위는 이 40건을 ARTEX나 AI에 의한 것으로 규정하지 않았다. `incident` / `WEAPON` + `EXFIL` / `critical` / `real_harm: true`

summary_de: |
  **Zwischen etwa dem 28. September und Anfang Oktober 2026 kompromittierten Angreifer mindestens **sieben südkoreanische Finanzinstitute** — Shinhan, KB Kookmin, Hana, BNK Busan, Yegaram Savings, Welcome Savings und Hyundai Capital — und legten **rund 66.000 Personendatensätze (Berichte nennen 65.000–68.000) sowie ~2.200 Unternehmensdatensätze** offen; Ermittler führen die Aktivität anhand der Angriffsprotokolle auf **ARTEX zurück, ein quelloffenes „autonomes Penetrationstest"-Tool, das von mehreren KI-Agenten auf kommerziellen Modellen angetrieben wird.**** Südkoreas Präsident räumte am **6. Oktober** öffentlich ein, es gebe „Anzeichen für den Einsatz von KI". Die Eindringlinge trafen **internetseitige Hilfssysteme** — Kreditvermittler-Portale, Mitarbeiter-Mobil- und Vertriebsunterstützung — und erreichten **nicht** das Kernbankensystem, das in Korea physisch netzgetrennt bleibt. Größte Einzelverluste: Shinhan ~25.000 Kunden (inkl. 66 nationale ID-Nummern), Yegaram Savings ~40.000 Personen. Die Einschätzung des Financial Security Institute: Die **KI habe „nicht ohne menschliche Beteiligung eigenständig gehandelt"** — eine menschengesteuerte Operation mit einem agentischen Werkzeug. Die Zuordnung des Täters ist unsicher (öffentliches Tool, global verteilte IPs), und **keine Behörde hat die ARTEX-Verbindung formell bestätigt** (sie beruht auf Log-Analyse). Die Regulierer **setzten eine geplante Runde der Netztrennungs-Deregulierung aus**. Am 5. November 2026 meldete die Financial Services Commission (FSC), dass vom 30. September bis 3. November branchenweit 40 Sicherheitsvorfälle bei 37 Finanzunternehmen gemeldet wurden, mit rund 473.000 abgeflossenen Datensätzen und rund 1 Mrd. KRW gestohlenen Firmengeldern bei kleinen Krypto-, E-Finanz- und P2P-Kreditfirmen (bislang keine Verluste einzelner Nutzer); die FSC schrieb diese 40 Vorfälle nicht ARTEX oder KI zu. `incident` / `WEAPON` + `EXFIL` / `critical` / `real_harm: true`

summary_fr: |
  **Entre le 28 septembre environ et début octobre 2026, des attaquants ont compromis au moins **sept institutions financières sud-coréennes** — Shinhan, KB Kookmin, Hana, BNK Busan, Yegaram Savings, Welcome Savings et Hyundai Capital — exposant **environ 66 000 dossiers de particuliers (les sources citent 65 000 à 68 000) plus ~2 200 dossiers d'entreprises** ; en remontant les journaux d'attaque, les enquêteurs attribuent l'activité à **ARTEX, un outil open-source de « test d'intrusion autonome » animé par plusieurs agents IA tournant sur des modèles commerciaux.**** Le président sud-coréen a reconnu publiquement le **6 octobre** que « des signes d'utilisation de l'IA sont apparus ». Les intrus ont visé des **systèmes auxiliaires exposés à internet** — portails de courtiers en prêts, applications de support mobile des employés et de support des ventes — et n'ont **pas** atteint le cœur bancaire, qui reste physiquement isolé du réseau selon la réglementation coréenne. Pertes individuelles les plus lourdes : Shinhan ~25 000 clients (dont 66 numéros d'identité nationale), Yegaram Savings ~40 000 personnes. L'évaluation du Financial Security Institute : l'**IA « n'a pas agi de façon indépendante sans intervention humaine »** — une opération dirigée par un humain au moyen d'un outil agentique. L'attribution de l'opérateur est incertaine (outil public, IP réparties mondialement), et **aucun régulateur n'a formellement confirmé le lien avec ARTEX** (il repose sur l'analyse des journaux). Les régulateurs ont réagi en **suspendant une série prévue de déréglementation de la séparation des réseaux**. Le 5 novembre 2026, la Financial Services Commission (FSC) a indiqué que, du 30 septembre au 3 novembre, 40 incidents d'intrusion avaient été déclarés dans 37 sociétés financières de tout le secteur, avec environ 473 000 enregistrements divulgués et environ 1 milliard de wons de fonds propres dérobés chez de petites plateformes crypto, sociétés de finance électronique et prêteurs P2P (aucune perte encore pour les particuliers) ; la FSC n'a pas attribué ces 40 incidents à ARTEX ni à l'IA. `incident` / `WEAPON` + `EXFIL` / `critical` / `real_harm: true`

summary_es: |
  **Entre aproximadamente el 28 de septiembre y principios de octubre de 2026, atacantes vulneraron al menos **siete instituciones financieras surcoreanas** — Shinhan, KB Kookmin, Hana, BNK Busan, Yegaram Savings, Welcome Savings e Hyundai Capital — exponiendo **unos 66 000 registros de personas (las fuentes citan 65 000–68 000) más ~2 200 registros corporativos**; al rastrear los registros del ataque, los investigadores atribuyen la actividad a **ARTEX, una herramienta de código abierto de "pruebas de penetración autónomas" impulsada por múltiples agentes de IA que corren sobre modelos comerciales.**** El presidente de Corea del Sur reconoció públicamente el **6 de octubre** que "han surgido indicios del uso de IA". Los intrusos golpearon **sistemas auxiliares expuestos a internet** — portales de corredores de préstamos, apps de soporte móvil de empleados y de soporte de ventas — y **no** alcanzaron la banca central, que permanece físicamente separada de la red por regulación coreana. Las mayores pérdidas individuales: Shinhan ~25 000 clientes (incluidos 66 números de identidad nacional), Yegaram Savings ~40 000 personas. La evaluación del Financial Security Institute: la **IA "no actuó de forma independiente sin intervención humana"** — una operación dirigida por humanos con una herramienta agéntica. La atribución del operador es incierta (herramienta pública, IP distribuidas globalmente), y **ningún regulador ha confirmado formalmente el vínculo con ARTEX** (se basa en el análisis de registros). Los reguladores respondieron **suspendiendo una ronda prevista de desregulación de la separación de redes**. El 5 de noviembre de 2026, la Financial Services Commission (FSC) informó de que, del 30 de septiembre al 3 de noviembre, se habían notificado 40 incidentes de intrusión en 37 empresas financieras de todo el sector, con unos 473.000 registros filtrados y unos 1.000 millones de wones de fondos propios robados en pequeñas plataformas cripto, empresas de finanzas electrónicas y prestamistas P2P (sin pérdidas aún para usuarios individuales); la FSC no atribuyó esos 40 incidentes a ARTEX ni a la IA. `incident` / `WEAPON` + `EXFIL` / `critical` / `real_harm: true`

sources:
  - url: https://www.americanbanker.com/news/ai-linked-hacks-hit-korean-banks-through-loan-agent-sites
    label: American Banker
  - url: https://mbiz.heraldcorp.com/article/10892497
    label: The Herald Business (exclusive)
  - url: https://www.techtimes.com/articles/328541/20261005/open-source-ai-agent-hacked-seven-south-korean-banks-exposing-65000-records.htm
    label: Tech Times
  - url: https://www.crowdstrike.com/en-us/blog/unknown-threat-actor-uses-artex-to-target-south-korean-finance/
    label: CrowdStrike (9 October follow-up)
  - url: https://securityaffairs.com/200661/hacking/ai-driven-tool-artex-used-in-attacks-against-south-korean-banks.html
    label: Security Affairs
  - url: https://thehackernews.com/2026/10/artex-ai-pentesting-tool-used-in-data.html
    label: The Hacker News (developer response)
  - url: https://www.korea.kr/news/policyNewsView.do?newsId=148975098
    label: Korea.kr policy briefing (Financial Services Commission meeting, 5 November 2026)
  - url: https://eiec.kdi.re.kr/policy/materialView.do?num=289108
    label: KDI Economic Information and Education Center (FSC press release)
  - url: https://economist.co.kr/article/view/ecn202611050034
    label: Economist (Korea)
  - url: https://news.bizwatch.co.kr/article/finance/2026/11/05/0002
    label: BizWatch
  - url: https://biz.sbs.co.kr/article/20000344379
    label: SBS Biz
  - url: https://hunt.io/blog/artex-south-korea-bank-infrastructure
    label: "Hunt.io: ARTEX Exposed: Mapping the Infrastructure Behind the South Korean Bank Breaches (2026-11-04)"
  - url: https://securityaffairs.com/202607/ai/inside-artex-ai-hacking-tools-exposed-servers-and-south-korean-bank-breaches.html
    label: Security Affairs (2026-11-07, on the Hunt.io report)
disputed: false
landmark: false
scan_month: 2026-10
scan_ref: "SCAN.md §13.27"
---

# An open-source agentic pen-test tool (ARTEX) is tied to breaches at seven South Korean banks

![severity: critical](https://img.shields.io/badge/severity-critical-88091D?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

## Summary

**Between about 28 September and early October 2026, attackers breached at least seven South Korean financial institutions — Shinhan, KB Kookmin, Hana, BNK Busan, Yegaram Savings, Welcome Savings and Hyundai Capital — exposing roughly 66,000 individuals' records (reports range 65,000–68,000) plus ~2,200 corporate records; investigators tracing the attack logs attribute the activity to ARTEX, an open-source "autonomous penetration-testing" tool driven by multiple AI agents running on commercial models.** South Korea's president publicly acknowledged on **6 October** that "signs have emerged of AI being used." The intruders hit **internet-facing auxiliary systems** — loan-agent lookup portals, employee mobile work-support and sales-support apps — and did **not** reach core banking, which stays physically network-separated under Korean regulation. The worst single losses: Shinhan ~25,000 customers (including 66 national ID numbers) and Yegaram Savings ~40,000 people. The Financial Security Institute's assessment is that the **AI "did not act independently without human involvement"** — a human-directed operation using an agentic tool. Attribution of the operator is uncertain (the tool is public and the IPs globally distributed), and **no regulator has formally confirmed the ARTEX link**, which rests on attack-log analysis. Regulators responded by **suspending a planned round of network-separation deregulation**. On 5 November 2026 the Financial Services Commission (FSC) reported that, from 30 September to 3 November, 40 intrusion incidents had been reported at 37 financial companies across the whole sector, with about 473,000 records leaked and about KRW 1 billion of company-held funds stolen at small crypto, e-finance and P2P-lending firms (no individual-user losses yet); the FSC did not attribute these 40 incidents to ARTEX or to AI. Recorded `incident` / `WEAPON` + `EXFIL` / `critical` / `real_harm: true`.

## Attack chain

```mermaid
flowchart LR
    E["Operator points an open-source agentic<br/>pen-test tool (ARTEX) at Korean lenders"]:::entry
    S1["Agents hit internet-facing auxiliary systems:<br/>loan-agent portals, employee / sales support"]:::step
    S2["Credential abuse + record extraction;<br/>30–43h dwell before detection"]:::step
    I["7 institutions, ~66,000 people + ~2,200 firms;<br/>core banking (network-separated) untouched"]:::impact
    E --> S1 --> S2 --> I
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**What happened.** Over roughly a week beginning **28 September 2026**, at least **seven South Korean financial institutions** were breached: Shinhan, KB Kookmin, Hana, BNK Busan, Yegaram Savings Bank, Welcome Savings Bank and Hyundai Capital. Reported totals cluster around **66,000 individuals (65,000–68,000 across outlets) and about 2,200 corporate records**. The heaviest single hits were **Shinhan (~25,000 customers, including 66 resident-registration/national ID numbers)** and **Yegaram Savings Bank (~40,000 people)**; other banks lost far smaller sets (tens to low hundreds of records). The attackers reached **internet-facing auxiliary systems** — a loan-recruiter lookup service, an employee mobile work-support system, and sales-support applications — and, critically, did **not** breach the banks' **core banking systems, which remain physically network-separated** under Korean regulation. Dwell times before detection ran to roughly **30–43 hours**.

**The AI angle, stated carefully.** Investigators tracing attack IPs and server logs — Shinhan was the first to report — found evidence pointing to **ARTEX**, an **open-source "autonomous penetration-testing" tool that describes itself as driven by multiple AI agents running on commercial models (Anthropic or OpenAI)**. Two cautions belong on this record: (1) **the ARTEX link is suspected from log analysis, not formally confirmed by any regulator** — American Banker notes "no regulator has publicly confirmed" it; and (2) the operator is **unattributed**, precisely because the tool is public and the source IPs are globally distributed. South Korea's **Financial Security Institute** said the **AI "did not act independently without human involvement"** — i.e. a human-directed operation using an agentic tool, which is why this is `WEAPON` rather than `ROGUE`. South Korea's president acknowledged on **6 October** that "signs have emerged of AI being used."

**Why it is recorded, and how graded.** This is a **confirmed real-world breach of seven financial institutions** with tens of thousands of customers' personal data (including national ID numbers) taken — `real_harm: true`, and `critical` under the archive's multi-organisation-damage trigger. `WEAPON` (a human wielding an agentic pen-test tool as an attack weapon) + `EXFIL` (customer records extracted). Confidence `A` for the incident itself — acknowledged by the president and the Financial Security Institute and reported across major outlets — while the **ARTEX attribution is held as "traced/suspected, not formally confirmed"** in the text. The regulatory aftermath is notable: authorities **suspended a planned round of network-separation deregulation**, crediting the physical separation of core banking for limiting the damage.

**Update (9 October 2026) — CrowdStrike analyses the operator's own working files.** CrowdStrike published a follow-up built on **open directories left exposed on attacker-controlled servers**, which it says provide *"direct insight into the threat actor's operational methodology and tooling."* Exposed on those servers were **Claude Code session histories, ARTEX configuration files and Claude memory files**; one directory held a `CLAUDE.md` at `38.244.50[.]120:18899/.claude/CLAUDE.md` containing *"a Chinese-language pentesting prompt that specified how the LLM should conduct pentesting activities."* The sessions show a **two-server setup** (a Hong Kong address as the operator's main infrastructure; `38.244.50[.]120` running the ARTEX instance behind the Korean attacks), with **DeepSeek v4.1-flash as the main model and GLM-5.3 (Zhipu AI) and Grok 4.6 used for additional sessions**, likely reached through a reseller (`xcai[.]pro`), plus nine proxy IPs listed in the report. CrowdStrike **does not link the activity to a specific group** and assesses with moderate confidence that the operator is **Chinese-speaking and financially motivated**; industry reporting still has not confirmed how many organisations were hit. The operator also queried the model about where stolen Korean data is typically sold and how to find Korean data-sale channels on Telegram; the session dumps surfaced what may be operator personal details, which are omitted here per Security Affairs' own caution. Separately, ARTEX's developer (Autumn-27) has **closed the source code and stopped updates**, saying the tool was built for learning and research and that these attacks are unrelated to the project. This update enriches the record with the same incident's follow-up primary analysis; the attribution stance is unchanged — tool use traced/suspected, operator assessed (not formally attributed).

**Update (5 November 2026) — the Financial Services Commission's sector-wide tally.** At a 5 November 2026 meeting with the Financial Supervisory Service, the Financial Security Institute and all financial-sector associations, South Korea's **Financial Services Commission (FSC)** reported that from **30 September** (when the first financial-sector breach was confirmed) to **3 November**, **40 intrusion incidents** had been reported at **37 financial companies**, with about **473,000 records** leaked — mostly employee data and customer names, resident registration numbers and account numbers; no leak of account passwords or other data usable for fraudulent payments had been confirmed. At some **small virtual-asset exchanges, electronic-finance firms and online P2P lenders**, **company-managed funds of about KRW 1 billion** were stolen; the FSC said **losses to individual users had not materialised**. The Economist (Korea) adds that the first tally, on 14 October, had counted 16 firms and about 100,000 records. The FSC ordered a full inspection of the external-facing systems and internal controls of about **580 financial companies** (registered systems by 30 November, unregistered systems and internal controls by 31 December) and said it would set up a task force on **fully lifting network-separation rules** under an "AI attacks are defended with AI" approach — so the October pause on deregulation noted above has not become a reversal of the policy. **Caveat: the FSC figures are a sector-wide count of all reported intrusions. The FSC does not say that all, or any specific number, of the 40 incidents were carried out with ARTEX or with AI**, so they must not be read as an ARTEX tally; the seven-institution / ~66,000-person figures above remain the reported scope of the ARTEX-linked breaches.

**Update (4 November 2026) — Hunt.io maps the operator's jump server.** Hunt.io's "ARTEX Exposed: Mapping the Infrastructure Behind the South Korean Bank Breaches" (4 November; Hunt.io says it notified the relevant national CERT before publication) pivots from the console host `38.244.50[.]120` named by CrowdStrike to a second open directory at `23.248.226[.]250`, a Hong Kong jump server (AS138415) that held 42 files in two subdirectories (105 MB, port 18099). A `.secrets` file there names `38.244.50[.]120` as the jump host and holds a Zhipu AI (GLM) key, an OpenAI-compatible relay key and Webshare proxy credentials; three shell scripts keep reverse SSH tunnels to the console host and copy memory files to it. A `.claude.json` state file shows the agent harness on this host was Claude Code itself, base version 2.1.221, with 510 recorded startups since 4 August, but not talking to Anthropic: local shims supplied a model list and routed requests through Claude Code Router and the reseller `xcai[.]pro` (or straight to DeepSeek's Anthropic-compatible endpoint) to DeepSeek V4.1 Flash, which Hunt.io says explains the several models CrowdStrike saw. The same file records 19 custom Claude Code skills with 147 invocations, among them recon, waf-bypass, web-auth, js-api-mining, apk-internal-hunting and payment-logic; the last sat beside three self-registered accounts for a cash-in deposit API, which Hunt.io calls consistent with testing for insecure direct object references, a technique Genians and CrowdStrike described in the attacks on Korean loan and inquiry services. A rotating proxy at `154.201.79[.]246:443` gave 79 unique exit IPs for the first 100 identities tested, and a JNDI/LDAP remote-code-execution rig on the same host was staged on 5 October. Hunt.io also recovered cryptocurrency-exchange, Linux-exploit and mobile-device tooling, but says its link to the Korean breaches is unconfirmed. Its impact figures, about 66,000 to 67,000 individuals and about 2,200 corporations, agree with those above; it dates CrowdStrike's report to 7 October and cites a Genians Security Center report of 12 October that also attributed the activity to ARTEX. Security Affairs (7 November) summarised the report. The grading is unchanged: the report adds the operator's tooling, not new victims.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | American Banker | <https://www.americanbanker.com/news/ai-linked-hacks-hit-korean-banks-through-loan-agent-sites> |
| 2 | The Herald Business (exclusive) | <https://mbiz.heraldcorp.com/article/10892497> |
| 3 | Tech Times | <https://www.techtimes.com/articles/328541/20261005/open-source-ai-agent-hacked-seven-south-korean-banks-exposing-65000-records.htm> |
| 4 | CrowdStrike — "Unknown threat actor uses ARTEX to target South Korean finance" (9 October follow-up) | <https://www.crowdstrike.com/en-us/blog/unknown-threat-actor-uses-artex-to-target-south-korean-finance/> |
| 5 | Security Affairs | <https://securityaffairs.com/200661/hacking/ai-driven-tool-artex-used-in-attacks-against-south-korean-banks.html> |
| 6 | The Hacker News — ARTEX developer response | <https://thehackernews.com/2026/10/artex-ai-pentesting-tool-used-in-data.html> |
| 7 | Korea.kr policy briefing (Financial Services Commission meeting, 5 November 2026) | <https://www.korea.kr/news/policyNewsView.do?newsId=148975098> |
| 8 | KDI Economic Information and Education Center (FSC press release) | <https://eiec.kdi.re.kr/policy/materialView.do?num=289108> |
| 9 | Economist (Korea) | <https://economist.co.kr/article/view/ecn202611050034> |
| 10 | BizWatch | <https://news.bizwatch.co.kr/article/finance/2026/11/05/0002> |
| 11 | SBS Biz | <https://biz.sbs.co.kr/article/20000344379> |
| 12 | Hunt.io: ARTEX Exposed: Mapping the Infrastructure Behind the South Korean Bank Breaches (2026-11-04) | <https://hunt.io/blog/artex-south-korea-bank-infrastructure> |
| 13 | Security Affairs (2026-11-07, on the Hunt.io report) | <https://securityaffairs.com/202607/ai/inside-artex-ai-hacking-tools-exposed-servers-and-south-korean-bank-breaches.html> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-10-06` (raw: campaign from 2026-09-28; public disclosure 2026-10-06, precision `day`) |
| Kind | Incident `incident` |
| Type | [`WEAPON`](../../taxonomy/types.md#weapon) [`EXFIL`](../../taxonomy/types.md#exfil) |
| Severity | **Critical** `critical` |
| Confidence | **A** — the breach is acknowledged by the president and the Financial Security Institute and widely reported; the ARTEX attribution is traced, not formally confirmed |
| Real harm | Yes — ~66,000 people's records (incl. national IDs) taken from seven financial institutions |
| AI involvement | Confirmed `confirmed` |
| Region | [South Korea](../../regions/kr.md) |
| Archive ID | `2026-10-06-artex-ai-south-korea-banks` |

<sub>**Why this classification:** A human-directed operation that used an open-source agentic pen-test tool against seven banks (`WEAPON`) and extracted customer records (`EXFIL`). `critical` under the multi-organisation confirmed-damage trigger — seven financial institutions, ~66,000 people's data including national IDs. `real_harm: true`. Confidence `A` for the breach (presidential and Financial Security Institute acknowledgement plus major-outlet reporting); the **ARTEX tool attribution is explicitly held as log-traced/suspected rather than formally confirmed**, and the operator is unattributed. Dated to the 6 October public disclosure; the campaign ran from ~28 September (kept in `date_raw`). Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md). Enriched on 10 October 2026 with CrowdStrike's 9 October follow-up analysis of the operator's exposed working files (see Details).</sub>

## Related

**Topic:** [Offensive AI capability evolution (WEAPON)](../../topics/offensive-ai.md)

**Related records:**

- `2025-11-13` [GTG-1002: the first AI-orchestrated espionage campaign](../2025-11/2025-11-13-gtg-1002-first-ai-orchestrated-espionage.md)<br>  <sub>The reference point for a human operator driving an agent through most of an intrusion</sub>
- `2025-09-01` [Villager / CyberSpike: a weaponised autonomous pen-test framework](../2025-09/2025-09-01-villager-cyberspike-shen-tou-gong.md)<br>  <sub>An offensive pen-test agent turned attack tool — the same tool class as ARTEX</sub>
- `2026-09-22` [Gambit: an AI agent steals retail payment-card data](../2026-09/2026-09-22-gambit-ai-agent-retail-card-theft.md)<br>  <sub>Another financially-motivated agent-driven data theft, weeks earlier</sub>

---

[← 2026-10 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-10/2026-10-06-artex-ai-south-korea-banks.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
