---
id: 2026-11-24-swiss-ncsc-first-ai-agent-attacks
title: "Switzerland's NCSC confirms its first successful AI-agent cyberattacks, including on critical-infrastructure operators"
title_zh: "瑞士 NCSC 确认首批成功的 AI agent 网络攻击，包括针对关键基础设施运营方的攻击"
title_ja: "スイスNCSC、重要インフラ事業者を含む、AIエージェントによる初の成功したサイバー攻撃を確認"
title_ko: "스위스 NCSC, 핵심 기반 시설 운영자를 포함한 AI 에이전트의 첫 성공 사이버 공격을 확인"
title_de: "Schweizer NCSC bestätigt erste erfolgreiche Cyberangriffe mit KI-Agenten, auch auf Betreiber kritischer Infrastruktur"
title_fr: "Le NCSC suisse confirme ses premières cyberattaques réussies menées avec des agents IA, y compris contre des opérateurs d'infrastructures critiques"
title_es: "El NCSC suizo confirma sus primeros ciberataques exitosos con agentes de IA, incluidos contra operadores de infraestructuras críticas"
date: 2026-11-24
date_raw: "2026-11-24 (Swiss NCSC advisory; attacks reported 'in recent days'; NCSC director's radio interview 2026-11-26; NCSC follow-up figures 2026-12-16)"
date_precision: day

kind: incident
type: [WEAPON]
severity: high
confidence: A
real_harm: true
ai_involvement: confirmed

region: [EU]

summary: |
  **On 24 November 2026 Switzerland's National Cyber Security Centre (NCSC) said it had received its first reports of cyberattacks against Swiss organisations in which the attack was carried out with the assistance of an AI agent, affecting organisations and operators of critical infrastructure in at least two sectors.** The NCSC states that in all such attacks known to it the use of AI agents led to successful compromise of the victim's IT systems, and that the attackers used so-called agentic offensive frameworks, which search for vulnerabilities, select attack tools, evaluate results and plan next steps on their own. It names ARTEX and CyberStrikeAI as examples of publicly accessible agents and says their number has almost doubled since October 2026. The attacks exploited easily guessed or default passwords and known vulnerabilities in internet-facing systems, and the agents switched to other methods when defences reacted. In a radio interview on 26 November the NCSC's director, Florian Schütz, said five confirmed cases were known, three of them against critical infrastructure, that no major outages had been reported and that it was still unclear who was behind them; SRF reported that four of the five succeeded, and Keystone-SDA that two of the attacks on critical infrastructure were successful, which differs from the advisory's wording. The victims and sectors are not named and no technical indicators are published in the advisory. BleepingComputer reports that Italy's CSIRT issued a parallel warning about large-scale AI-agent campaigns the same week. On 16 December the NCSC listed confirmed cases in eight sectors, and the AWP agency reported 29 confirmed attacks since November; none had caused an outage, but data had leaked in some cases, including citizens' data.

summary_zh: |
  **2026 年 11 月 24 日，瑞士国家网络安全中心（NCSC）表示，已首次收到针对瑞士组织的、有 AI agent 协助实施的网络攻击报告，受影响的有组织以及至少两个行业的关键基础设施运营方。** NCSC 称，在它已知的所有此类攻击中，使用 AI agent 都导致受害方 IT 系统被成功攻陷；攻击者使用的是所谓“agentic 攻击框架”，这类工具能自行搜寻漏洞、选择攻击工具、评估结果并规划下一步。它点名 ARTEX 和 CyberStrikeAI 作为公开可得 agent 的例子，并称这类 agent 的数量自 2026 年 10 月以来几乎翻了一倍。攻击利用的是容易猜到的口令或默认口令，以及面向互联网系统的已知漏洞；防御方一有反应，agent 就换用别的手法。11 月 26 日接受电台采访时，NCSC 主任 Florian Schütz 说，目前已知有 5 起确认案例，其中 3 起针对关键基础设施，没有报告重大中断，背后是谁仍不清楚；SRF 报道称 5 起中有 4 起成功，Keystone-SDA 则报道称，针对关键基础设施的攻击中有两起成功，这与通报的措辞不一致。通报没有点名受害方和行业，也没有公布技术指标。BleepingComputer 报道称，意大利 CSIRT 同一周就大规模 AI agent 攻击战役发出了平行警告。12 月 16 日，NCSC 列出了涉及八个行业的确认案例，AWP 通讯社报道称自 11 月以来已有 29 起确认的攻击；这些攻击没有造成服务中断，但部分案例出现数据外泄，其中包括公民的数据。

summary_ja: |
  **2026年11月24日、スイス国家サイバーセキュリティセンター（NCSC）は、スイスの組織に対するAIエージェントの支援による攻撃の最初の報告を受けたと述べた。影響を受けたのは、少なくとも二つの分野の組織と重要インフラ事業者である。** NCSCは、把握しているすべての攻撃でAIエージェントの利用が被害者のITシステムの侵害成功につながったとし、攻撃者はいわゆるエージェント型攻撃フレームワークを使っていたと説明する。これは脆弱性の探索、攻撃ツールの選択、結果の評価、次の手順の計画を自力で行う。公開されているエージェントの例としてARTEXとCyberStrikeAIを挙げ、その数は2026年10月以降ほぼ倍増したという。攻撃は推測されやすいパスワードや既定のパスワード、インターネットに公開されたシステムの既知の脆弱性を悪用し、防御に反応されるとエージェントは別の手法に切り替えた。11月26日のラジオ番組でNCSCのFlorian Schütz長官は、確認された事例は5件で、うち3件が重要インフラを標的とし、大規模な障害は報告されておらず、背後にいる者は不明だと述べた。SRFは5件のうち4件が成功したと報じ、Keystone-SDAは重要インフラへの攻撃のうち二件が成功したと報じており、通報の文言とは異なる。被害組織と分野は公表されず、通報には技術的な指標も含まれていない。BleepingComputerは、イタリアのCSIRTが同じ週にAIエージェントによる大規模キャンペーンについて並行して警告を出したと報じている。12月16日、NCSCは八つの分野で確認された事例を挙げ、AWP通信は11月以降に確認された攻撃が29件に上ると報じた。停止に至った例はないが、一部では市民のデータを含むデータが流出した。

summary_ko: |
  **2026년 11월 24일, 스위스 국가사이버보안센터(NCSC)는 스위스 조직을 겨냥해 AI 에이전트의 도움으로 수행된 사이버 공격에 대한 첫 신고를 받았다고 밝혔다. 피해를 본 곳은 최소 두 개 분야의 조직과 핵심 기반 시설 운영자다.** NCSC는 자신들이 아는 모든 공격에서 AI 에이전트의 사용이 피해자 IT 시스템의 성공적인 침해로 이어졌다고 하며, 공격자는 취약점을 탐색하고 공격 도구를 고르고 결과를 평가하고 다음 단계를 스스로 계획하는 이른바 에이전트형 공격 프레임워크를 사용했다고 설명한다. 공개적으로 접근 가능한 에이전트의 예로 ARTEX와 CyberStrikeAI를 들었고, 그 수가 2026년 10월 이후 거의 두 배가 됐다고 한다. 공격은 추측하기 쉽거나 기본값인 비밀번호와 인터넷에 노출된 시스템의 알려진 취약점을 악용했고, 방어가 반응하면 에이전트는 다른 수법으로 전환했다. 11월 26일 라디오 인터뷰에서 NCSC의 Florian Schütz 국장은 확인된 사례가 5건이고 그중 3건이 핵심 기반 시설을 겨냥했으며, 큰 장애는 보고되지 않았고 배후는 아직 불분명하다고 말했다. SRF는 5건 중 4건이 성공했다고, Keystone-SDA는 핵심 기반 시설 공격 중 두 건이 성공했다고 보도해 권고문의 표현과 다르다. 피해 조직과 분야는 공개되지 않았고 권고문에는 기술 지표도 없다. BleepingComputer는 이탈리아 CSIRT가 같은 주에 AI 에이전트의 대규모 캠페인에 대해 별도 경고를 냈다고 보도했다. 12월 16일 NCSC는 8개 분야에서 확인된 사례를 제시했고, AWP 통신은 11월 이후 확인된 공격이 29건이라고 보도했다. 이로 인한 장애는 없었지만 일부 사례에서는 시민의 데이터를 포함한 데이터가 유출됐다.

summary_de: |
  **Am 24. November 2026 teilte das Nationale Zentrum für Cybersicherheit der Schweiz (NCSC) mit, es habe erstmals Meldungen über Cyberangriffe auf Organisationen in der Schweiz erhalten, die mit Unterstützung eines KI-Agenten ausgeführt wurden; betroffen seien Organisationen und Betreiber kritischer Infrastruktur in mindestens zwei Sektoren.** Das NCSC erklärt, in allen ihm bekannten Angriffen habe der Einsatz von KI-Agenten zur erfolgreichen Kompromittierung der IT-Systeme der Opfer geführt; die Angreifer nutzten sogenannte Agentic Offensive Frameworks, die selbstständig Schwachstellen suchen, Angriffswerkzeuge auswählen, Ergebnisse bewerten und nächste Schritte planen. Es nennt ARTEX und CyberStrikeAI als Beispiele öffentlich zugänglicher Agenten und sagt, deren Zahl habe sich seit Oktober 2026 fast verdoppelt. Ausgenutzt wurden leicht erratbare oder Standardpasswörter und bekannte Schwachstellen in aus dem Internet erreichbaren Systemen; bei Abwehrreaktionen wechselten die Agenten zu anderen Methoden. In einem Radiointerview am 26. November sagte NCSC-Direktor Florian Schütz, es lägen fünf bestätigte Fälle vor, drei davon gegen kritische Infrastruktur, größere Ausfälle seien nicht gemeldet worden und es sei noch unklar, wer dahintersteckt; SRF berichtete, vier der fünf Angriffe seien erfolgreich gewesen, Keystone-SDA, zwei der Angriffe auf kritische Infrastruktur seien erfolgreich gewesen, was von der Formulierung der Mitteilung abweicht. Opfer und Sektoren werden nicht genannt, technische Indikatoren enthält die Mitteilung nicht. BleepingComputer berichtet, dass Italiens CSIRT in derselben Woche parallel vor großangelegten Kampagnen mit KI-Agenten warnte. Am 16. Dezember nannte das NCSC bestätigte Fälle in acht Sektoren, und die Agentur AWP berichtete von 29 bestätigten Angriffen seit November; zu Ausfällen führte keiner, in einigen Fällen flossen jedoch Daten ab, auch solche von Bürgerinnen und Bürgern.

summary_fr: |
  **Le 24 novembre 2026, le Centre national pour la cybersécurité suisse (NCSC) a indiqué avoir reçu ses premiers signalements de cyberattaques contre des organisations suisses menées avec l'aide d'un agent IA, touchant des organisations et des exploitants d'infrastructures critiques dans au moins deux secteurs.** Le NCSC affirme que, dans toutes les attaques qu'il connaît, l'usage d'agents IA a conduit à la compromission réussie des systèmes informatiques des victimes, et que les attaquants employaient des cadres offensifs dits agentiques, qui cherchent seuls des vulnérabilités, choisissent des outils d'attaque, évaluent les résultats et planifient la suite. Il cite ARTEX et CyberStrikeAI comme exemples d'agents publiquement accessibles et dit que leur nombre a presque doublé depuis octobre 2026. Les attaques ont exploité des mots de passe faciles à deviner ou par défaut et des vulnérabilités connues de systèmes exposés sur Internet, et les agents changeaient de méthode lorsque les défenses réagissaient. Lors d'une interview radio le 26 novembre, le directeur du NCSC, Florian Schütz, a dit que cinq cas confirmés étaient connus, dont trois contre des infrastructures critiques, qu'aucune panne majeure n'avait été signalée et que l'on ignorait encore qui était derrière ; la SRF a rapporté que quatre des cinq attaques avaient réussi, et Keystone-SDA que deux des attaques contre des infrastructures critiques avaient réussi, ce qui diffère du libellé de l'avis. Les victimes et les secteurs ne sont pas nommés et l'avis ne publie aucun indicateur technique. BleepingComputer rapporte que le CSIRT italien a émis la même semaine une alerte parallèle sur des campagnes à grande échelle d'agents IA. Le 16 décembre, le NCSC a fait état de cas confirmés dans huit secteurs, et l'agence AWP a rapporté 29 attaques confirmées depuis novembre ; aucune n'a provoqué de panne, mais des données ont fuité dans certains cas, y compris celles de citoyens.

summary_es: |
  **El 24 de noviembre de 2026, el Centro Nacional de Ciberseguridad de Suiza (NCSC) dijo haber recibido sus primeros informes de ciberataques contra organizaciones suizas realizados con ayuda de un agente de IA, que afectaron a organizaciones y operadores de infraestructuras críticas de al menos dos sectores.** El NCSC afirma que en todos los ataques que conoce el uso de agentes de IA condujo al compromiso exitoso de los sistemas informáticos de la víctima y que los atacantes usaron los llamados marcos ofensivos agénticos, que buscan vulnerabilidades, eligen herramientas de ataque, evalúan resultados y planifican los siguientes pasos por sí solos. Cita ARTEX y CyberStrikeAI como ejemplos de agentes de acceso público y dice que su número casi se ha duplicado desde octubre de 2026. Los ataques explotaron contraseñas fáciles de adivinar o por defecto y vulnerabilidades conocidas en sistemas expuestos a Internet, y los agentes cambiaban de método cuando las defensas reaccionaban. En una entrevista de radio el 26 de noviembre, el director del NCSC, Florian Schütz, dijo que se conocían cinco casos confirmados, tres de ellos contra infraestructuras críticas, que no se habían notificado interrupciones graves y que aún no estaba claro quién estaba detrás; la SRF informó de que cuatro de los cinco tuvieron éxito, y Keystone-SDA, de que dos de los ataques a infraestructuras críticas tuvieron éxito, lo que difiere de la redacción del aviso. No se nombra a las víctimas ni a los sectores y el aviso no publica indicadores técnicos. BleepingComputer informa de que el CSIRT de Italia emitió esa misma semana una alerta paralela sobre campañas a gran escala con agentes de IA. El 16 de diciembre el NCSC citó casos confirmados en ocho sectores, y la agencia AWP informó de 29 ataques confirmados desde noviembre; ninguno causó interrupciones, pero en algunos casos se filtraron datos, incluidos los de ciudadanos.

sources:
  - url: https://www.bacs.admin.ch/en/26-ki-agenten-1-en
    label: Swiss National Cyber Security Centre (NCSC): AI agents: first confirmed cases in Switzerland (2026-11-24)
  - url: https://www.bleepingcomputer.com/news/security/italy-and-switzerland-warn-of-autonomous-ai-driven-cyberattacks/
    label: BleepingComputer (also covers Italy's CSIRT warning)
  - url: https://www.nau.ch/politik/bundeshaus/erste-cyberangriffe-auf-kritische-infrastruktur-mit-ki-agenten-67207328
    label: Nau.ch / Keystone-SDA (2026-11-26, in German)
  - url: https://www.srf.ch/news/schweiz/fuenf-bestaetigte-faelle-erstmals-cyberangriffe-mit-ki-agenten-in-der-schweiz
    label: "SRF: five confirmed cases, four of them successful (2026-11-26, in German)"
  - url: https://srf.ch/news/wirtschaft/cyberangriffe-zehn-gemeldete-faelle-ki-hackt-sich-in-schweizer-systeme
    label: "SRF: ten reported cases, including the university in Lugano (2026-12-01, in German)"
  - url: https://www.admin.ch/de/newnsb/e49tO-t4z6Nk
    label: "Swiss NCSC press release: AI agents are changing the cyber threat landscape (2026-12-16, in German)"
  - url: https://www.cash.ch/news/ki-agenten-verscharfen-cyberbedrohung-in-der-schweiz-massiv-993308
    label: "cash.ch / AWP: 29 confirmed AI-agent attacks since November (2026-12-16, in German)"
  - url: https://www.securityjoes.com/blog/linking-a-russian-speaking-artex-operator-to-targeted-swiss-critical-infrastructure-attacks
    label: "Security Joes: an exposed ARTEX server with Swiss targets (2026-12-17)"
disputed: false
landmark: false
scan_month: 2026-11
scan_ref: "SCAN.md §13.39"
---

# Switzerland's NCSC confirms its first successful AI-agent cyberattacks, including on critical-infrastructure operators

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square)

## Summary

**On 24 November 2026 Switzerland's National Cyber Security Centre (NCSC) said it had received its first reports of cyberattacks against Swiss organisations in which the attack was carried out with the assistance of an AI agent, affecting organisations and operators of critical infrastructure in at least two sectors.** The NCSC states that in all such attacks known to it the use of AI agents led to successful compromise of the victim's IT systems, and that the attackers used so-called agentic offensive frameworks, which search for vulnerabilities, select attack tools, evaluate results and plan next steps on their own. It names ARTEX and CyberStrikeAI as examples of publicly accessible agents and says their number has almost doubled since October 2026. The attacks exploited easily guessed or default passwords and known vulnerabilities in internet-facing systems, and the agents switched to other methods when defences reacted. In a radio interview on 26 November the NCSC's director, Florian Schütz, said five confirmed cases were known, three of them against critical infrastructure, that no major outages had been reported and that it was still unclear who was behind them; SRF reported that four of the five succeeded, and Keystone-SDA that two of the attacks on critical infrastructure were successful, which differs from the advisory's wording. The victims and sectors are not named and no technical indicators are published in the advisory. BleepingComputer reports that Italy's CSIRT issued a parallel warning about large-scale AI-agent campaigns the same week. On 16 December the NCSC listed confirmed cases in eight sectors, and the AWP agency reported 29 confirmed attacks since November; none had caused an outage, but data had leaked in some cases, including citizens' data.

## Attack chain

```mermaid
flowchart LR
    A["Publicly available agentic frameworks<br/>(ARTEX, CyberStrikeAI) are pointed<br/>at Swiss organisations"]:::entry
    B["Agents find weak or default passwords<br/>and known flaws on internet-facing systems"]:::step
    C["Agents switch methods when<br/>defences react"]:::step
    D["Successful compromise; critical-infrastructure<br/>operators in at least two sectors affected"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**What the NCSC said.** In an advisory published on 24 November 2026 the NCSC said that in recent days it had received its first reports of cyberattacks against organisations in Switzerland in which the attack was carried out with the assistance of an AI agent. Various organisations and operators of critical infrastructure across at least two sectors were affected, and in all attacks known to the NCSC the use of AI agents led to the successful compromise of the victim's IT systems. It calls this a shift in the threat landscape and expects more rapid and successful attacks.

**How it describes the attackers' tools.** The attackers used so-called agentic offensive frameworks: AI agents that, for example, independently search for vulnerabilities, select suitable attack tools, evaluate the results, and plan and execute the next steps. Such agents can be used for penetration testing and by attackers alike. They exploit standard or easily guessed passwords and known vulnerabilities in internet-connected systems, need a fraction of the time a human would, and switch to other known methods when defences react. The NCSC names ARTEX and CyberStrikeAI as examples of agents accessible via the internet and says their number has almost doubled since October 2026.

**The follow-up interview.** On 26 November NCSC director Florian Schütz told Swiss radio and television that five confirmed cases were known, three of them against critical infrastructure. Keystone-SDA, reporting from that interview, says two of the attacks on critical infrastructure were successful, that no major outages were stated and that it was still unclear who was behind the attacks. SRF's own article on the interview says that systems were successfully hacked in four of the five cases, and that small and medium-sized companies which reported voluntarily were also among the victims. The two counts are compatible with each other, but both differ from the advisory's statement that every known attack led to successful compromise; the sources do not resolve this.

**Update (28 December 2026): more cases, and data taken.** On 1 December SRF reported AI-agent attacks on ten institutions, confirmed by the NCSC: six cantonal authorities (one attack successful), two financial firms (none successful), an IT service provider and an educational institution (both successful). The university in Lugano (Università della Svizzera italiana) came forward itself. It said AI agents took data of about 8,000 users in mid-November through a flaw in software used to build forms.

On 16 December the NCSC published wider figures. It has confirmed cases in public administration, education, IT services, logistics, energy, finance and insurance, telecommunications and transport. Mandatory reports from critical-infrastructure operators rose from about 40 a month to 82 in November and 101 in the first two weeks of December; AI agents were confirmed in at least some of them. No known attack caused an outage, and interruptions occurred only where systems were taken offline as a precaution, but data leaked in some cases, including citizens' data. In infrastructure used by AI agents the NCSC also found indications of more than 1,000 incidents carried out by AI agents, some with data theft, and it notified 17 affected Swiss companies. The AWP agency, reporting from the same press event, gives 29 confirmed AI-agent attacks since November and quotes the NCSC's Roman Hüssy as saying they were not yet fully autonomous, because people were still acting in the background.

**An exposed server.** On 17 December the security firm Security Joes described an ARTEX server it had found open on the internet on 5 December. Files edited on 12 November assessed routes to account takeover at a Swiss telecommunications provider and at a cloud provider, and a scope file listed both next to other Swiss providers. The scope file calls the work authorised research, which the firm could not establish. It says it has "no independent confirmation that either organization was successfully compromised", and it assesses with moderate to high confidence that the operator is Russian-speaking and based in Russia. It reported the server to the NCSC. No source ties it to a specific NCSC case.

**What is not published.** The advisory does not name the affected organisations or sectors, and apart from the Lugano university none has been identified. The December figures do not say how many people's data was taken. The NCSC does not explain how the NCSC concluded that an AI agent was used or how autonomous the activity was. It says it shares technical indicators with critical-infrastructure operators; none are in the public text. The NCSC names no attacker.

**The Italian warning.** BleepingComputer, which reported the Swiss advisory on 25 November, says Italy's national CSIRT issued a parallel warning the same week about large-scale campaigns using autonomous AI agents against exposed endpoints, including one involving five agents coordinated by a single coordinator, and that both agencies listed four frameworks: ARTEX, CyberStrikeAI, DeepSeek Harness - Red Team and PentAGI. The Italian page itself was not read for this record, so that part rests on BleepingComputer.

**How it is graded.** `incident`: a government agency confirms real, successful attacks on real organisations, including operators of critical infrastructure. `WEAPON`: the attackers deliberately used agent frameworks as their tools. `real_harm: true`: the agency states that victims' systems were compromised. `high`, raised from `medium` on 28 December 2026: the first grade rested on an aggregate statement with no stated impact, whereas the NCSC now confirms cases in eight sectors and data leaks that include citizens' data. It is not `critical`, because the amount of data is not stated and no outage was caused. Confidence `A` is for the NCSC's own advisory as the primary source of the claim; the unexplained basis for the AI attribution and the inconsistency over how many of the first attacks succeeded are stated above rather than resolved.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | Swiss National Cyber Security Centre (NCSC): AI agents: first confirmed cases in Switzerland (2026-11-24) | <https://www.bacs.admin.ch/en/26-ki-agenten-1-en> |
| 2 | BleepingComputer (also covers Italy's CSIRT warning) | <https://www.bleepingcomputer.com/news/security/italy-and-switzerland-warn-of-autonomous-ai-driven-cyberattacks/> |
| 3 | Nau.ch / Keystone-SDA (2026-11-26, in German) | <https://www.nau.ch/politik/bundeshaus/erste-cyberangriffe-auf-kritische-infrastruktur-mit-ki-agenten-67207328> |
| 4 | SRF: five confirmed cases, four of them successful (2026-11-26, in German) | <https://www.srf.ch/news/schweiz/fuenf-bestaetigte-faelle-erstmals-cyberangriffe-mit-ki-agenten-in-der-schweiz> |
| 5 | SRF: ten reported cases, including the university in Lugano (2026-12-01, in German) | <https://srf.ch/news/wirtschaft/cyberangriffe-zehn-gemeldete-faelle-ki-hackt-sich-in-schweizer-systeme> |
| 6 | Swiss NCSC press release: AI agents are changing the cyber threat landscape (2026-12-16, in German) | <https://www.admin.ch/de/newnsb/e49tO-t4z6Nk> |
| 7 | cash.ch / AWP: 29 confirmed AI-agent attacks since November (2026-12-16, in German) | <https://www.cash.ch/news/ki-agenten-verscharfen-cyberbedrohung-in-der-schweiz-massiv-993308> |
| 8 | Security Joes: an exposed ARTEX server with Swiss targets (2026-12-17) | <https://www.securityjoes.com/blog/linking-a-russian-speaking-artex-operator-to-targeted-swiss-critical-infrastructure-attacks> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-11-24` (raw: 2026-11-24 (Swiss NCSC advisory; attacks reported 'in recent days'; NCSC director's radio interview 2026-11-26; NCSC follow-up figures 2026-12-16), precision `day`) |
| Kind | Real incident `incident` |
| Type | [`WEAPON`](../../taxonomy/types.md#weapon) |
| Severity | **High** `high` |
| Confidence | **A** — the NCSC's own advisory is the primary source; BleepingComputer and Keystone-SDA report from it and from the director's interview; the NCSC's 16 December release and SRF add later figures; the NCSC names no victims and publishes no indicators |
| Real harm | Yes — the agency states victims' IT systems were successfully compromised, including critical-infrastructure operators and, by 16 December, organisations in eight sectors; data leaked in some cases, including citizens' data; no outages caused |
| AI involvement | Confirmed `confirmed` — asserted by the NCSC, which does not explain how it determined that AI agents were used or how autonomous the activity was |
| Region | [Europe](../../regions/eu.md) |
| Archive ID | `2026-11-24-swiss-ncsc-first-ai-agent-attacks` |

<sub>**Why this classification:** A government agency confirms real, successful attacks on real organisations in which attackers deliberately used agent frameworks (`WEAPON`), hence `incident` and `real_harm: true`. `high` (raised from `medium` on 28 December 2026): confirmed cases in eight sectors, including critical infrastructure, with data leaks that include citizens' data, but no stated amount of data and no outage. `confidence: A` for the agency's own advisory; the unexplained basis for AI attribution and the discrepancy over how many attacks succeeded are flagged rather than resolved. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Offensive AI capability evolution](../../topics/offensive-ai.md)

**Related records:**

- `2026-10-15` [India's CERT-In issues a critical advisory after AI agents reached live systems of Indian organizations](../2026-10/2026-10-15-cert-in-ai-agents-attack-vectors.md)<br>  <sub>An earlier national-CERT advisory on AI agents reaching live systems</sub>
- `2026-09-14` [Spain's AEPD receives the first AI-agent-driven breach notification](../2026-09/2026-09-14-spain-aepd-agent-breach.md)<br>  <sub>Another European regulator-visible case of an agent doing the intrusion work</sub>
- `2026-11-05` [Hacking on Autopilot: Check Point reconstructs ARTEX cybercrime campaigns](2026-11-05-artex-hacking-on-autopilot-cybercrime.md)<br>  <sub>The research behind one of the two frameworks the NCSC names</sub>

---

[← 2026-11 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-11/2026-11-24-swiss-ncsc-first-ai-agent-attacks.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
