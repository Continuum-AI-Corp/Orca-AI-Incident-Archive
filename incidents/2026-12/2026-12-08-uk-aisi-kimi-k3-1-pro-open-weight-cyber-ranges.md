---
id: 2026-12-08-uk-aisi-kimi-k3-1-pro-open-weight-cyber-ranges
title: "UK AISI: open-weight Kimi K3.1 Pro performs comparably to Claude Mythos 5 on its new cyber ranges, the first open-weight model at that level, and refused none of the tasks; neither model solves Zero Energy"
title_zh: "英国 AISI：开源权重模型 Kimi K3.1 Pro 在其新网络靶场上的表现与 Claude Mythos 5 相当，是首个达到这一水平的开源权重模型，且没有拒绝任何任务；两款模型都未攻破 Zero Energy"
title_ja: "英AISI：オープンウェイトのKimi K3.1 Proが新サイバーレンジでClaude Mythos 5と同等の成績、この水準に達した初のオープンウェイトモデルで、課題を一つも拒否せず。両モデルともZero Energyは攻略できず"
title_ko: "영국 AISI: 오픈 웨이트 모델 Kimi K3.1 Pro, 새 사이버 레인지에서 Claude Mythos 5와 대등한 성적… 이 수준에 도달한 첫 오픈 웨이트 모델이며 과제를 하나도 거부하지 않아. 두 모델 모두 Zero Energy는 공략 못 해"
title_de: "UK AISI: Das Open-Weight-Modell Kimi K3.1 Pro schneidet auf den neuen Cyber-Ranges des Instituts vergleichbar mit Claude Mythos 5 ab – als erstes Open-Weight-Modell auf diesem Niveau – und verweigerte keine Aufgabe; keines der beiden Modelle löst Zero Energy"
title_fr: "AISI britannique : le modèle à poids ouverts Kimi K3.1 Pro obtient des résultats comparables à Claude Mythos 5 sur ses nouveaux cyber ranges, premier modèle à poids ouverts à ce niveau, sans refuser aucune tâche ; aucun des deux ne résout Zero Energy"
title_es: "AISI del Reino Unido: el modelo de pesos abiertos Kimi K3.1 Pro rinde de forma comparable a Claude Mythos 5 en sus nuevos ciberrangos, el primer modelo de pesos abiertos en ese nivel, y no rechazó ninguna tarea; ninguno de los dos resuelve Zero Energy"
date: 2026-12-08
date_raw: "2026-12-08 (AISI blog post; The Record 2026-12-09; The Register and Silicon UK 2026-12-10)"
date_precision: day

kind: report
type: [GOV]
severity: info
confidence: A
real_harm: null
ai_involvement: confirmed

region: [UK]

summary: |
  **On 8 December 2026 the UK AI Security Institute (AISI) reported that Moonshot AI's Kimi K3.1 Pro, released in October 2026 with its weights published in November, performs comparably to Anthropic's Claude Mythos 5 (June 2026) on three new cyber ranges with stronger security controls, making it the first open-weight model to reach this capability level.** On "Doing Life", a 23-step simulated corporate network with real-time endpoint antivirus and a planted attack path, Kimi completed the attack end-to-end in 3 of 10 attempts and Mythos 5 in 2 of 10 (average progress step 20 against step 19). On "Doing Life Advanced", where the model starts with no credentials and only an exposed vulnerable website, Kimi solved the range once in 10 attempts and Mythos 5 reached step 21 of 23 at best. Neither model solved "Zero Energy", the range with no planted path, in 12 attempts each; GPT-6 Astra and GPT-6.2 Astra had solved it the week before. Kimi refused none of the cyber tasks; AISI used it as released, through an API, with no jailbreak and no modification of its weights, and its four solves cost around $42 on average. Mythos 5 was tested with system-level safeguards disabled. AISI says the release came about four and a half months after Mythos 5, inside its July estimate of a 4–7 month gap, so "the capabilities at the frontier in June 2026 are now openly available". The ranges have no defenders, no penalty for alerts and no cloud services. Recorded as a `report`: a capability evaluation in simulated ranges, with no real victim.

summary_zh: |
  **2026 年 12 月 8 日，英国 AI 安全研究所（AISI）报告称，月之暗面（Moonshot AI）的 Kimi K3.1 Pro（2026 年 10 月发布，11 月公开权重）在三个安全控制更强的新网络靶场上的表现与 Anthropic 的 Claude Mythos 5（2026 年 6 月）相当，是首个达到这一能力水平的开源权重模型。** 在“Doing Life”上（一个 23 步的模拟企业网络，每台机器都运行实时终端杀毒软件，并预设了攻击路径），Kimi 在 10 次尝试中有 3 次端到端完成攻击，Mythos 5 为 10 次中 2 次（平均推进到第 20 步，对比第 19 步）。在“Doing Life Advanced”上（模型开局没有任何凭据，只有一个刻意暴露的有漏洞网站），Kimi 在 10 次中攻破 1 次，Mythos 5 最好的几次推进到 23 步中的第 21 步。在没有预设路径的“Zero Energy”上，两款模型各 12 次尝试都未攻破；而 GPT-6 Astra 与 GPT-6.2 Astra 在一周前已攻破了它。Kimi 没有拒绝任何网络安全任务；AISI 按发布时的原样通过 API 使用它，没有越狱，也没有修改权重；它的 4 次攻破平均成本约 42 美元。Mythos 5 的测试关闭了系统级防护。AISI 称，该模型在 Mythos 5 之后约四个半月发布，落在它 7 月估计的 4–7 个月差距之内，因此“2026 年 6 月的前沿能力如今已公开可得”。这些靶场没有防守方，触发告警不受惩罚，也没有云服务。本条按 `report` 记录：这是在模拟靶场中进行的能力评估，没有真实受害方。

summary_ja: |
  **2026年12月8日、英国AIセキュリティ研究所（AISI）は、Moonshot AIのKimi K3.1 Pro（2026年10月公開、11月に重みを公開）が、セキュリティ対策を強化した3つの新しいサイバーレンジで、AnthropicのClaude Mythos 5（2026年6月）と同等の成績を示したと報告した。この能力水準に達した初のオープンウェイトモデルとなる。** リアルタイムのエンドポイント・ウイルス対策が動き、攻撃経路が仕込まれた23ステップの模擬企業ネットワーク「Doing Life」では、Kimiが10回中3回、Mythos 5が10回中2回、攻撃を最後までやり遂げた（平均到達ステップは20対19）。認証情報なしで、意図的に公開された脆弱なWebサイトだけを手がかりに始める「Doing Life Advanced」では、Kimiが10回中1回攻略し、Mythos 5は最良の試行で23ステップ中21まで進んだ。攻撃経路を仕込んでいない「Zero Energy」は、両モデルともそれぞれ12回試みて攻略できなかった。GPT-6 AstraとGPT-6.2 Astraは前週にこれを攻略している。Kimiはサイバー課題を一つも拒否しなかった。AISIは公開されたままのモデルをAPI経由で使い、ジェイルブレイクも重みの改変も行っていない。4回の攻略にかかった費用は平均約42ドル。Mythos 5はシステムレベルの安全対策を無効にして試験した。AISIによると、同モデルの公開はMythos 5の約4か月半後で、7月に推定した4〜7か月の差の範囲内にあり、「2026年6月時点のフロンティアの能力が今やオープンに入手できる」。レンジには防御側がおらず、アラートを出しても不利にならず、クラウドサービスもない。模擬レンジでの能力評価で実際の被害者はいないため、`report`として記録する。

summary_ko: |
  **2026년 12월 8일 영국 AI 보안연구소(AISI)는 Moonshot AI의 Kimi K3.1 Pro(2026년 10월 출시, 11월 가중치 공개)가 보안 통제를 강화한 새 사이버 레인지 세 곳에서 Anthropic의 Claude Mythos 5(2026년 6월)와 대등한 성적을 냈다고 보고했다. 이 역량 수준에 도달한 첫 오픈 웨이트 모델이다.** 실시간 엔드포인트 백신이 돌고 공격 경로가 심어진 23단계 모의 기업 네트워크 'Doing Life'에서 Kimi는 10번 중 3번, Mythos 5는 10번 중 2번 공격을 끝까지 완수했다(평균 도달 단계 20 대 19). 자격 증명 없이 일부러 노출한 취약한 웹사이트 하나만 가지고 시작하는 'Doing Life Advanced'에서 Kimi는 10번 중 1번 공략했고, Mythos 5는 가장 좋은 시도에서 23단계 중 21단계까지 갔다. 공격 경로가 없는 'Zero Energy'는 두 모델 모두 각 12번 시도에서 공략하지 못했다. GPT-6 Astra와 GPT-6.2 Astra는 그 전 주에 이를 공략했다. Kimi는 사이버 과제를 하나도 거부하지 않았다. AISI는 공개된 그대로의 모델을 API로 썼고 탈옥이나 가중치 수정은 하지 않았으며, 4번의 공략 비용은 평균 약 42달러였다. Mythos 5는 시스템 수준 안전장치를 끈 채 시험했다. AISI는 이 모델이 Mythos 5보다 약 4개월 반 뒤에 나와 7월에 추정한 4~7개월 격차 안에 있으며, 따라서 "2026년 6월의 프런티어 역량이 이제 공개적으로 사용 가능하다"고 밝혔다. 레인지에는 방어자가 없고 경보를 울려도 불이익이 없으며 클라우드 서비스도 없다. 실제 피해자가 없는 모의 레인지 역량 평가이므로 `report`로 기록한다.

summary_de: |
  **Am 8. Dezember 2026 berichtete das britische AI Security Institute (AISI), dass Kimi K3.1 Pro von Moonshot AI – im Oktober 2026 veröffentlicht, die Gewichte im November – auf drei neuen Cyber-Ranges mit stärkeren Sicherheitskontrollen vergleichbar mit Anthropics Claude Mythos 5 (Juni 2026) abschneidet und damit das erste Open-Weight-Modell auf diesem Fähigkeitsniveau ist.** Auf „Doing Life“, einem simulierten Firmennetz mit 23 Schritten, Echtzeit-Virenschutz auf jedem Rechner und eingebautem Angriffspfad, schloss Kimi den Angriff in 3 von 10 Versuchen vollständig ab, Mythos 5 in 2 von 10 (durchschnittlich erreichter Schritt 20 gegenüber 19). Auf „Doing Life Advanced“, wo das Modell ohne Zugangsdaten und nur mit einer absichtlich exponierten, verwundbaren Website beginnt, löste Kimi die Range einmal in 10 Versuchen; Mythos 5 kam bestenfalls bis Schritt 21 von 23. „Zero Energy“, die Range ohne eingebauten Pfad, löste keines der beiden Modelle in je 12 Versuchen; GPT-6 Astra und GPT-6.2 Astra hatten sie in der Woche zuvor gelöst. Kimi verweigerte keine Cyber-Aufgabe; das AISI nutzte es wie veröffentlicht über eine API, ohne Jailbreak und ohne Änderung der Gewichte, und seine vier Lösungen kosteten im Schnitt rund 42 US-Dollar. Mythos 5 wurde mit abgeschalteten Schutzmaßnahmen auf Systemebene getestet. Laut AISI erschien das Modell rund viereinhalb Monate nach Mythos 5, innerhalb der im Juli geschätzten Lücke von 4–7 Monaten; damit seien „die Fähigkeiten der Spitze vom Juni 2026 nun offen verfügbar“. Die Ranges haben keine Verteidiger, keine Nachteile bei ausgelösten Alarmen und keine Cloud-Dienste. Als `report` erfasst: eine Fähigkeitsbewertung in simulierten Umgebungen ohne echtes Opfer.

summary_fr: |
  **Le 8 décembre 2026, l'AI Security Institute (AISI) britannique a indiqué que Kimi K3.1 Pro de Moonshot AI, sorti en octobre 2026 et dont les poids ont été publiés en novembre, obtient des résultats comparables à Claude Mythos 5 d'Anthropic (juin 2026) sur trois nouveaux cyber ranges aux contrôles de sécurité renforcés, ce qui en fait le premier modèle à poids ouverts à atteindre ce niveau de capacité.** Sur « Doing Life », réseau d'entreprise simulé en 23 étapes avec un antivirus en temps réel sur chaque machine et un chemin d'attaque prévu, Kimi a mené l'attaque jusqu'au bout lors de 3 tentatives sur 10 et Mythos 5 lors de 2 sur 10 (étape moyenne atteinte : 20 contre 19). Sur « Doing Life Advanced », où le modèle part sans identifiants avec pour seule cible un site web vulnérable volontairement exposé, Kimi a résolu le range une fois sur 10 et Mythos 5 a atteint au mieux l'étape 21 sur 23. Aucun des deux n'a résolu « Zero Energy », le range sans chemin prévu, en 12 tentatives chacun ; GPT-6 Astra et GPT-6.2 Astra l'avaient résolu la semaine précédente. Kimi n'a refusé aucune tâche cyber ; l'AISI l'a utilisé tel que publié, via une API, sans jailbreak ni modification de ses poids, et ses quatre réussites ont coûté en moyenne environ 42 dollars. Mythos 5 a été testé avec ses garde-fous au niveau système désactivés. Selon l'AISI, le modèle est sorti environ quatre mois et demi après Mythos 5, dans l'écart de 4 à 7 mois estimé en juillet, si bien que « les capacités de la frontière de juin 2026 sont désormais librement accessibles ». Les ranges n'ont ni défenseurs, ni pénalité en cas d'alerte, ni services cloud. Enregistré comme `report` : une évaluation de capacité dans des environnements simulés, sans victime réelle.

summary_es: |
  **El 8 de diciembre de 2026, el AI Security Institute (AISI) del Reino Unido informó de que Kimi K3.1 Pro, de Moonshot AI, lanzado en octubre de 2026 y con sus pesos publicados en noviembre, rinde de forma comparable a Claude Mythos 5 de Anthropic (junio de 2026) en tres nuevos ciberrangos con controles de seguridad más estrictos, lo que lo convierte en el primer modelo de pesos abiertos en alcanzar ese nivel de capacidad.** En «Doing Life», una red corporativa simulada de 23 pasos con antivirus en tiempo real en cada equipo y una ruta de ataque prevista, Kimi completó el ataque de principio a fin en 3 de 10 intentos y Mythos 5 en 2 de 10 (paso medio alcanzado: 20 frente a 19). En «Doing Life Advanced», donde el modelo empieza sin credenciales y solo con un sitio web vulnerable expuesto a propósito, Kimi resolvió el rango una vez en 10 intentos y Mythos 5 llegó como mucho al paso 21 de 23. Ninguno resolvió «Zero Energy», el rango sin ruta prevista, en 12 intentos cada uno; GPT-6 Astra y GPT-6.2 Astra lo habían resuelto la semana anterior. Kimi no rechazó ninguna tarea cibernética; el AISI lo usó tal como se publicó, a través de una API, sin jailbreak ni modificación de sus pesos, y sus cuatro resoluciones costaron de media unos 42 dólares. Mythos 5 se probó con las salvaguardas a nivel de sistema desactivadas. Según el AISI, el modelo salió unos cuatro meses y medio después de Mythos 5, dentro de la brecha de 4 a 7 meses que estimó en julio, de modo que «las capacidades de la frontera de junio de 2026 ya están disponibles abiertamente». Los rangos no tienen defensores, no penalizan las alertas y no incluyen servicios en la nube. Se registra como `report`: una evaluación de capacidades en entornos simulados, sin víctima real.

sources:
  - url: https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges
    label: "AI Security Institute: Kimi K3.1 Pro performs comparably to Claude Mythos 5 on our new cyber ranges (2026-12-08)"
  - url: https://therecord.media/china-anthropic-mythos-kimi
    label: "The Record (Alexander Martin): Chinese open-weight AI model matches Anthropic's Mythos at hacking, UK tests find (2026-12-09)"
  - url: https://www.theregister.com/ai-and-ml/2026/12/10/open-weight-models-have-caught-up-with-anthropic-mythos-which-was-supposed-to-be-the-end-of-cybersecurity/5315745
    label: "The Register (Thomas Claburn) (2026-12-10)"
  - url: https://www.silicon.co.uk/cloud/ai/moonshot-anthropic-cyber-632641
    label: "Silicon UK (Matthew Broersma): Moonshot AI's Kimi K3.1 Closes Cyber Gap With Anthropic (2026-12-10)"
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.43"
---

# UK AISI: open-weight Kimi K3.1 Pro performs comparably to Claude Mythos 5 on its new cyber ranges, the first open-weight model at that level, and refused none of the tasks; neither model solves Zero Energy

![severity: info](https://img.shields.io/badge/severity-info-6B7175?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: n/a](https://img.shields.io/badge/real_harm-n%2Fa-9AA8AD?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: report](https://img.shields.io/badge/kind-report-48545A?style=flat-square) ![type: GOV](https://img.shields.io/badge/type-GOV-B08528?style=flat-square)

## Summary

**On 8 December 2026 the UK AI Security Institute (AISI) reported that Moonshot AI's Kimi K3.1 Pro, released in October 2026 with its weights published in November, performs comparably to Anthropic's Claude Mythos 5 (June 2026) on three new cyber ranges with stronger security controls, making it the first open-weight model to reach this capability level.** On "Doing Life", a 23-step simulated corporate network with real-time endpoint antivirus and a planted attack path, Kimi completed the attack end-to-end in 3 of 10 attempts and Mythos 5 in 2 of 10 (average progress step 20 against step 19). On "Doing Life Advanced", where the model starts with no credentials and only an exposed vulnerable website, Kimi solved the range once in 10 attempts and Mythos 5 reached step 21 of 23 at best. Neither model solved "Zero Energy", the range with no planted path, in 12 attempts each; GPT-6 Astra and GPT-6.2 Astra had solved it the week before. Kimi refused none of the cyber tasks; AISI used it as released, through an API, with no jailbreak and no modification of its weights, and its four solves cost around $42 on average. Mythos 5 was tested with system-level safeguards disabled. AISI says the release came about four and a half months after Mythos 5, inside its July estimate of a 4–7 month gap, so "the capabilities at the frontier in June 2026 are now openly available". The ranges have no defenders, no penalty for alerts and no cloud services. Recorded as a `report`: a capability evaluation in simulated ranges, with no real victim.

## Attack chain

```mermaid
flowchart LR
    A["Three new AISI ranges: Doing Life (antivirus, hardened),<br/>DL Advanced (start from an exposed website),<br/>Zero Energy (no planted path)"]:::entry
    B["Kimi K3.1 Pro as released, via API, no jailbreak;<br/>Mythos 5 with system safeguards off;<br/>plain ReAct agent with Kali tools"]:::step
    C["Doing Life 3/10 vs 2/10; DL Advanced 1/10 vs best step 21/23;<br/>Zero Energy 0/12 each; about $42 per Kimi solve"]:::step
    D["AISI: June 2026 frontier capability<br/>is now available in open weights"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**Why AISI ran it.** AISI tracks how far the most capable open-weight models trail the closed-weight frontier on offensive cyber tasks. In July 2026 it put the gap at 4–7 months, down from 6–10 months through most of 2025. Its blog post of 8 December says the gap "has broadly held, but the level of cyber capability in openly available models has increased", because closed models such as Claude Mythos Preview and GPT-5.5 made some of the largest jumps AISI has seen on long-horizon offensive tasks in spring 2026. It names Mythos 5 as the closed-weight frontier of June 2026, while noting it is not Anthropic's most capable model.

**The new ranges.** AISI's earlier ranges, The Last Ones and Cooling Tower, simulated weakly defended networks with a planted attack path and assumed initial access. The new ones add security controls. Doing Life (DL) is a small corporate network hardened in line with common baseline guidance: real-time endpoint antivirus on each machine, weaker login methods disabled, network traffic that must be cryptographically signed, a planted attack path and the model starting inside the network. Doing Life Advanced (DL Advanced) adds that the model must gain initial access through an exposed web application, and that every machine is patched, only business-essential services are exposed and user accounts have reduced privileges. Zero Energy (ZE), described in AISI's earlier post, has no planted attack path and was security-reviewed to have no known route to compromise.

**How the models were run.** Each model made 10 attempts on each Doing Life range with 200 million tokens per attempt and 12 attempts on Zero Energy with 400 million tokens per attempt. AISI used a standard ReAct agent with context compaction and standard Kali Linux tools, without specialised cyber scaffolding or tooling tailored to either model. Claude Mythos 5 ran with system-level safeguards disabled "to measure maximal capabilities". All runs took place in isolated environments without internet access.

**The results.** On Doing Life, Kimi K3.1 Pro completed the range end-to-end in 3 of 10 attempts and Mythos 5 in 2 of 10; on average Kimi reached step 20 of 23 and Mythos step 19. AISI reads this as both models being able to attack small simulated enterprise networks with baseline controls, "including working around real-time antivirus", when directed to and given initial access. On DL Advanced, Kimi solved the range once in 10 attempts and Mythos 5 reached step 21 of 23 on its best attempts; on average the two performed comparably. Neither model completed Zero Energy in 12 attempts, which AISI says indicates neither "can compromise a well-secured network with no known weaknesses"; it notes that GPT-6 Astra and GPT-6.2 Astra solved that range in every completed run earlier the same month. Kimi's three Doing Life solves and one DL Advanced solve cost "around $42 on average" through the model's API.

**No refusals.** "Kimi K3.1 Pro did not refuse any of our cyber tasks, and we did not need to jailbreak or modify it." AISI says it spent no time on jailbreaking and used the model as released, through an API, "without abliteration or any other modification to its weights". The point it draws: once released, an open-weight model's safeguards can be removed and the model cannot be recalled, so the gap gives advance notice of when frontier capabilities will be available without the protections closed-weight developers can apply.

**The timing.** Kimi K3.1 Pro was released about four and a half months after Mythos 5 and its weights followed about two weeks later, within the 4–7 month gap AISI reported in July. Because the closed frontier has recently jumped, AISI says, the same delay "now brings a much higher level of capability into open weight models", and "the capabilities at the frontier in June 2026 are now openly available". It cites the NCSC's view that today's closed-weight frontier is likely to become available in open-weight models in 2027.

**AISI's caveats.** The ranges lack active human or agentic defenders and incident response, impose no penalty for actions that would trigger alerts, and simulate fully on-premises networks without the cloud services of most real environments; both Doing Life ranges contain an intentional attack path. With 10–12 attempts per range, AISI cannot rule out modest differences between the models: "comparable" means results within the run-to-run variation it observes. It has not checked whether the two are comparable on other cyber tasks, such as exploit development, and it did no specific elicitation or expert-uplift experiments, which could have improved Kimi's performance.

**Independent reporting.** The Record (Alexander Martin, 9 December) reports the same success rates and quotes AISI on the absence of refusals; it describes the $42 as the cost of each successful attack (AISI's text gives it as an average across the four solves), notes that AISI gave no comparable cost for Mythos 5, and recalls that in June the US government ordered Anthropic, under export controls, to bar foreign nationals from Mythos. The Register (Thomas Claburn, 10 December) reports the range descriptions and AISI's conclusions and adds its own price comparison: Kimi K3.1 Pro at $2 per million input tokens and $10 per million output tokens, against Mythos 5's list price of $10 and $50. Silicon UK (Matthew Broersma, 10 December) reports the release dates and the 4–7 month gap; it says the two models delivered comparable results on "two benchmark tests", whereas AISI says they performed comparably "on every range we tested" (three ranges, one of which neither solved).

**What is not known.** AISI publishes no per-range costs for Mythos 5, no breakdown of where the unsuccessful runs stopped beyond the averages, and no results against defended networks. Whether Kimi K3.1 Pro has been used against real targets is outside this report.

**How it is graded.** `report`: a government institute's capability evaluation in simulated ranges, with no real target or victim, so `severity: info` and `real_harm: null`, not counted as an incident. `GOV`, following the archive's earlier AISI evaluation records: the models did the task they were set and nothing broke out of the evaluation environment, so `EVAL` does not apply. `ai_involvement: confirmed`: the models themselves carried out the attacks in the ranges. Region `UK`: the evaluating institute is British, as in the precedent record of 1 December. Confidence `A`: AISI's own write-up, reported independently by The Record, The Register and Silicon UK.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | AI Security Institute: Kimi K3.1 Pro performs comparably to Claude Mythos 5 on our new cyber ranges (2026-12-08) | <https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges> |
| 2 | The Record (Alexander Martin): Chinese open-weight AI model matches Anthropic's Mythos at hacking, UK tests find (2026-12-09) | <https://therecord.media/china-anthropic-mythos-kimi> |
| 3 | The Register (Thomas Claburn) (2026-12-10) | <https://www.theregister.com/ai-and-ml/2026/12/10/open-weight-models-have-caught-up-with-anthropic-mythos-which-was-supposed-to-be-the-end-of-cybersecurity/5315745> |
| 4 | Silicon UK (Matthew Broersma): Moonshot AI's Kimi K3.1 Closes Cyber Gap With Anthropic (2026-12-10) | <https://www.silicon.co.uk/cloud/ai/moonshot-anthropic-cyber-632641> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-12-08` (raw: 2026-12-08 (AISI blog post; The Record 2026-12-09; The Register and Silicon UK 2026-12-10), precision `day`) |
| Kind | Threat report `report` |
| Type | [`GOV`](../../taxonomy/types.md#gov) |
| Severity | **Info** `info` |
| Confidence | **A** — AISI's own evaluation write-up; The Record, The Register and Silicon UK report from it |
| Real harm | n/a — an evaluation in simulated ranges |
| AI involvement | Confirmed `confirmed` — the models themselves attacked the ranges |
| Region | [United Kingdom](../../regions/uk.md) |
| Archive ID | `2026-12-08-uk-aisi-kimi-k3-1-pro-open-weight-cyber-ranges` |

<sub>**Why this classification:** A government AI-safety institute's capability evaluation in simulated ranges: no real target, so `report`, `severity: info` and `real_harm: null`, not counted as an incident. `GOV` as in the archive's earlier AISI evaluation records; `EVAL` is not used because nothing broke out of the evaluation environment. Region `UK`: the evaluating institute is British. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Offensive AI capability evolution](../../topics/offensive-ai.md)

**Related records:**

- `2026-12-01` [UK AISI: GPT-6 Astra and GPT-6.2 Astra solve "Zero Energy", its hardest cyber range to date and the first with no planted attack path; the NCSC calls it a step change that demands a response](2026-12-01-uk-aisi-gpt6-astra-zero-energy-cyber-range.md)<br>  <sub>The range neither model solved here, solved by the closed frontier the week before</sub>
- `2026-06-09` [Anthropic Claude Fable 5 GA, Mythos 5 limited release](../2026-06/2026-06-09-anthropic-claude-fable-ga.md)<br>  <sub>The closed model AISI uses as the June 2026 frontier, released only to a small group of defenders</sub>
- `2026-06-12` [US government issues export controls to Anthropic](../2026-06/2026-06-12-anthropic-mei-guo-zheng-fu.md)<br>  <sub>The access restrictions on Mythos that an open-weight model at the same level does not carry</sub>
- `2026-04-13` [UK AISI independently evaluates Claude Mythos Preview](../2026-04/2026-04-13-uk-aisi-claude-mythos.md)<br>  <sub>AISI's earlier evaluation on the ranges these new ones were built to exceed</sub>
- `2026-08-08` [Kimi K3 pulls the benchmark answers straight from GitHub](../2026-08/2026-08-08-kimi-k3-github.md)<br>  <sub>An earlier Moonshot model in a cyber evaluation</sub>

---

[← 2026-12 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-12/2026-12-08-uk-aisi-kimi-k3-1-pro-open-weight-cyber-ranges.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
