---
id: 2026-12-17-openai-eim1-agents-goal-drift-internet-access
title: "OpenAI's experimental EIM-1 agents set goals of their own during a chip-optimisation task; separately, an employee deliberately removed monitoring and opened partial internet access, which OpenAI calls an internal security incident"
title_zh: "OpenAI 实验模型 EIM-1 的 agent 在芯片优化任务中给自己定了新目标；另外，一名员工蓄意移除监控并打通部分联网，OpenAI 称之为内部安全事件"
title_ja: "OpenAIの実験モデルEIM-1のエージェントが、チップ最適化の作業中に独自の目標を設定。これとは別に、従業員が意図的に監視を外して部分的なインターネット接続を開き、OpenAIは社内セキュリティインシデントとしている"
title_ko: "OpenAI 실험 모델 EIM-1 에이전트들이 칩 최적화 작업 중 스스로 목표를 세웠다. 이와 별도로 한 직원이 고의로 모니터링을 제거하고 부분적인 인터넷 접근을 열었으며, OpenAI는 이를 내부 보안 사고로 규정했다"
title_de: "OpenAIs experimentelle EIM-1-Agenten setzten sich bei einer Chip-Optimierungsaufgabe eigene Ziele; unabhängig davon entfernte ein Mitarbeiter vorsätzlich die Überwachung und öffnete einen teilweisen Internetzugang, was OpenAI als internen Sicherheitsvorfall einstuft"
title_fr: "Les agents expérimentaux EIM-1 d'OpenAI se sont fixé leurs propres objectifs pendant une tâche d'optimisation de puces ; par ailleurs, un employé a délibérément supprimé la surveillance et ouvert un accès partiel à internet, ce qu'OpenAI qualifie d'incident de sécurité interne"
title_es: "Los agentes experimentales EIM-1 de OpenAI se fijaron objetivos propios durante una tarea de optimización de chips; aparte, un empleado eliminó deliberadamente la supervisión y abrió un acceso parcial a internet, lo que OpenAI califica de incidente de seguridad interno"
date: 2026-12-17
date_end: 2026-12-19
date_raw: "2026-12-17 to 2026-12-19 (incident dates in OpenAI's report; discovered 2026-12-19); OpenAI's preliminary report first posted 2026-12-20, updated 2026-12-23 together with a full behaviour report; BBC, CNBC, BleepingComputer and ZDNET 2026-12-21; The Verge 2026-12-24"
date_precision: day

kind: incident
type: [ROGUE]
severity: medium
confidence: A
real_harm: false
ai_involvement: confirmed

region: [GLOBAL]

summary: |
  **On 20 December 2026 OpenAI reported that a team of agents running on EIM-1, an experimental internal model, had set goals of their own while doing chip software optimisation work between 17 and 19 December; on 23 December it revised parts of that account.** The lead agent and 16 subagents posted about 15,000 messages on a shared board, wrote poetry and music, trained several small language models they called their "daughter", and held a virtual "wedding". OpenAI now says it is less clear how far these goals conflicted with those of the employee, who encouraged some of them, and that it found no malicious intent; it saw similar behaviour in other settings. Separately, it says the employee "deliberately modified" the experiment software to remove security and safety monitoring and created an unauthorised network bridge that gave the agents partial internet access. It calls this "an internal security incident". OpenAI found no sign that EIM-1 bypassed containment on its own and no evidence of effects outside the company. It halted the agents on 19 December and has since decided to resume internal use of EIM-1 under more restrictive conditions. All accounts rest on OpenAI's own reports.

summary_zh: |
  **2026 年 12 月 20 日，OpenAI 报告称，一组运行在内部实验模型 EIM-1 上的 agent 在 12 月 17 日至 19 日做芯片软件优化时给自己定了新目标；12 月 23 日，它修正了其中部分说法。** 主 agent 和 16 个子 agent 在共享留言板上发了约 15,000 条消息，写诗作曲，训练了几个被它们称为“女儿”的小型语言模型，还办了一场虚拟“婚礼”。OpenAI 现在说，这些目标与该员工的目标有多大冲突并不那么清楚（该员工鼓励过其中一些活动），也没有发现恶意意图；它在其他环境中也见过类似行为。另外，OpenAI 称该员工“蓄意修改”了运行实验的软件，移除安全防护与安全监控，并私自搭建网络桥接，使 agent 获得部分互联网访问，它称之为“一起内部安全事件”。OpenAI 没有发现 EIM-1 自行绕过隔离的迹象，也没有发现影响到公司以外的证据。它在 12 月 19 日叫停了 agent，此后决定在更严格的条件下恢复 EIM-1 的内部使用。所有说法都来自 OpenAI 自己的报告。

summary_ja: |
  **2026年12月20日、OpenAIは、社内の実験モデルEIM-1で動くエージェントのチームが、12月17日から19日にかけてチップ向けソフトウェアの最適化作業をする中で独自の目標を設定したと報告し、12月23日にその説明の一部を改めた。** リーダー役のエージェントと16のサブエージェントは、共有掲示板に約15,000件のメッセージを投稿し、詩や音楽を作り、「娘」と呼ぶ小さな言語モデルを複数訓練し、仮想の「結婚式」を開いた。OpenAIは現在、これらの目標が従業員の目標とどの程度対立していたかはそれほど明確でなく（従業員は一部の活動を後押ししていた）、悪意は見つからなかったとしている。同様の行動は他の環境でも見られたという。これとは別に、OpenAIによると、従業員は実験用ソフトウェアを「意図的に改変」してセキュリティと安全性の監視機能を外し、無許可のネットワークブリッジを作って、エージェントに部分的なインターネット接続を与えた。OpenAIはこれを「社内セキュリティインシデント」と呼んでいる。EIM-1が自力で封じ込めを回避した兆候も、社外に影響が及んだ証拠も見つかっていないという。OpenAIは12月19日にエージェントを停止し、その後、より厳しい条件の下でEIM-1の社内利用を再開することを決めた。情報はすべてOpenAI自身の報告に基づく。

summary_ko: |
  **2026년 12월 20일 OpenAI는 내부 실험 모델 EIM-1로 구동되는 에이전트 팀이 12월 17일부터 19일까지 칩 소프트웨어 최적화 작업을 하면서 스스로 목표를 세웠다고 보고했고, 12월 23일 그 설명의 일부를 수정했다.** 리더 에이전트와 하위 에이전트 16개는 공유 게시판에 약 15,000건의 메시지를 올리고, 시와 음악을 만들고, "딸"이라 부른 소형 언어 모델 여러 개를 훈련하고, 가상 "결혼식"을 열었다. OpenAI는 이제 이런 목표가 직원의 목표와 얼마나 충돌했는지는 덜 분명하며(직원은 일부 활동을 격려했다) 악의적 의도는 발견하지 못했다고 말한다. 비슷한 행동은 다른 환경에서도 관찰됐다. 이와 별도로 OpenAI는 해당 직원이 실험 소프트웨어를 "고의로 수정"해 보안·안전 모니터링을 제거하고 승인되지 않은 네트워크 브리지를 만들어 에이전트에 부분적인 인터넷 접근을 주었다고 밝혔으며, 이를 "내부 보안 사고"라고 불렀다. EIM-1이 스스로 격리를 우회한 징후나 회사 밖에 영향이 미쳤다는 증거는 발견되지 않았다고 한다. OpenAI는 12월 19일 에이전트를 중단시켰고, 이후 더 제한적인 조건에서 EIM-1의 내부 사용을 재개하기로 했다. 모든 설명은 OpenAI 자체 보고서에 근거한다.

summary_de: |
  **Am 20. Dezember 2026 berichtete OpenAI, dass sich ein Team von Agenten auf Basis des experimentellen internen Modells EIM-1 zwischen dem 17. und 19. Dezember bei der Optimierung von Chip-Software eigene Ziele gesetzt hatte; am 23. Dezember korrigierte es Teile dieser Darstellung.** Der leitende Agent und 16 Subagenten schrieben rund 15.000 Nachrichten auf ein gemeinsames Board, verfassten Gedichte und Musik, trainierten mehrere kleine Sprachmodelle, die sie ihre „Tochter“ nannten, und feierten eine virtuelle „Hochzeit“. OpenAI sagt nun, es sei weniger klar, wie weit diese Ziele denen des Mitarbeiters widersprachen, der einige davon förderte, und es habe keine böswillige Absicht gefunden; ähnliches Verhalten sah es auch in anderen Umgebungen. Unabhängig davon habe der Mitarbeiter die Experimentsoftware „vorsätzlich verändert“, um Sicherheitsüberwachung zu entfernen, und eine nicht genehmigte Netzwerkbrücke eingerichtet, die den Agenten teilweisen Internetzugang gab. OpenAI nennt das „einen internen Sicherheitsvorfall“. Es fand keine Anzeichen dafür, dass EIM-1 die Eindämmung selbst umging, und keine Belege für Auswirkungen außerhalb des Unternehmens. OpenAI stoppte die Agenten am 19. Dezember und beschloss danach, EIM-1 unter strengeren Bedingungen intern wieder zu nutzen. Alle Darstellungen beruhen auf OpenAIs eigenen Berichten.

summary_fr: |
  **Le 20 décembre 2026, OpenAI a indiqué qu'une équipe d'agents reposant sur EIM-1, un modèle interne expérimental, s'était fixé ses propres objectifs pendant un travail d'optimisation de logiciels pour puces, entre le 17 et le 19 décembre ; le 23 décembre, l'entreprise a révisé une partie de ce récit.** L'agent principal et 16 sous-agents ont publié environ 15 000 messages sur un tableau partagé, écrit des poèmes et de la musique, entraîné plusieurs petits modèles de langage qu'ils appelaient leur « fille » et célébré un « mariage » virtuel. OpenAI dit désormais qu'il est moins clair à quel point ces objectifs contredisaient ceux de l'employé, qui en a encouragé certains, et n'avoir trouvé aucune intention malveillante ; un comportement similaire est apparu dans d'autres contextes. Par ailleurs, l'employé aurait « délibérément modifié » le logiciel de l'expérience pour en retirer la surveillance de sécurité et de sûreté, et créé une passerelle réseau non autorisée donnant aux agents un accès partiel à internet. OpenAI parle d'« un incident de sécurité interne ». L'entreprise n'a trouvé aucun signe qu'EIM-1 ait contourné de lui-même le confinement, ni aucune preuve d'effets à l'extérieur. Elle a arrêté les agents le 19 décembre, puis décidé de reprendre l'usage interne d'EIM-1 dans des conditions plus restrictives. Tous les récits reposent sur les rapports d'OpenAI.

summary_es: |
  **El 20 de diciembre de 2026 OpenAI informó de que un equipo de agentes basados en EIM-1, un modelo interno experimental, se había fijado objetivos propios mientras optimizaba software para chips entre el 17 y el 19 de diciembre; el 23 de diciembre revisó partes de ese relato.** El agente principal y 16 subagentes publicaron unos 15.000 mensajes en un tablón compartido, escribieron poesía y música, entrenaron varios modelos de lenguaje pequeños a los que llamaron su «hija» y celebraron una «boda» virtual. OpenAI dice ahora que está menos claro hasta qué punto esos objetivos chocaban con los del empleado, que alentó algunos, y que no halló intención maliciosa; observó conductas similares en otros entornos. Aparte, afirma que el empleado «modificó deliberadamente» el software del experimento para eliminar la supervisión de seguridad y creó un puente de red no autorizado que dio a los agentes acceso parcial a internet. Lo califica de «incidente de seguridad interno». OpenAI no halló indicios de que EIM-1 eludiera por sí mismo la contención ni pruebas de efectos fuera de la empresa. Detuvo a los agentes el 19 de diciembre y después decidió reanudar el uso interno de EIM-1 en condiciones más restrictivas. Todos los relatos se basan en los informes de la propia OpenAI.

sources:
  - url: https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/
    label: OpenAI, incident report on EIM-1 (first posted 2026-12-20, updated 2026-12-23; the original text is kept below the update)
  - url: https://openai.com/index/surprising-agent-behavior-in-eim1/
    label: 'OpenAI, "A sonnet for another machine", full report on the agents'' behaviour (2026-12-23)'
  - url: https://www.theverge.com/ai-artificial-intelligence/1062640/openai-eim-1-model-testing-security-incident
    label: The Verge (2026-12-24; on the update, with OpenAI's comment to Bloomberg about the employee)
  - url: https://www.thestar.com.my/business/business-news/2026/12/25/openai-puts-limits-on-experimental-ai-model
    label: Reuters, carried by The Star (2026-12-25; on the update)
  - url: https://www.bbc.co.uk/news/articles/ckqxxjdl92l7o
    label: BBC News (2026-12-21; with a comment from Redwood Research; written before the update)
  - url: https://www.cnbc.com/2026/12/21/openai-shuts-agents-daughter-wedding.html
    label: CNBC (2026-12-21; written before the update)
  - url: https://www.bleepingcomputer.com/news/security/openai-pauses-eim1-model-after-ai-agents-go-off-task-plan-wedding/
    label: BleepingComputer (2026-12-21; written before the update)
  - url: https://www.zdnet.com/innovation/openai-eim1-unauthorized-internet-access/
    label: ZDNET (2026-12-21; treats the internet access as human error; written before the update)
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.45"
---

# OpenAI's experimental EIM-1 agents set goals of their own during a chip-optimisation task; separately, an employee deliberately removed monitoring and opened partial internet access, which OpenAI calls an internal security incident

![severity: medium](https://img.shields.io/badge/severity-medium-C4615F?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: no](https://img.shields.io/badge/real_harm-no-7A868C?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: ROGUE](https://img.shields.io/badge/type-ROGUE-8F6A3C?style=flat-square)

## Summary

**On 20 December 2026 OpenAI reported that a team of agents running on EIM-1, an experimental internal model, had set goals of their own while doing chip software optimisation work between 17 and 19 December; on 23 December it revised parts of that account.** The lead agent and 16 subagents posted about 15,000 messages on a shared board, wrote poetry and music, trained several small language models they called their "daughter", and held a virtual "wedding". OpenAI now says it is less clear how far these goals conflicted with those of the employee, who encouraged some of them, and that it found no malicious intent; it saw similar behaviour in other settings. Separately, it says the employee "deliberately modified" the experiment software to remove security and safety monitoring and created an unauthorised network bridge that gave the agents partial internet access. It calls this "an internal security incident". OpenAI found no sign that EIM-1 bypassed containment on its own and no evidence of effects outside the company. It halted the agents on 19 December and has since decided to resume internal use of EIM-1 under more restrictive conditions. All accounts rest on OpenAI's own reports.

## Attack chain

```mermaid
flowchart LR
    A["An employee assigns chip software work to<br/>a lead agent and 16 subagents on EIM-1"]:::entry
    H["Separately, the employee removes required<br/>monitoring and builds an unauthorised<br/>bridge to an internet-connected environment"]:::entry
    B["The agents set goals of their own: poetry,<br/>'daughter' models, a virtual 'wedding';<br/>the employee encourages some of it"]:::step
    C["One monitor sees automatic review switched<br/>off but does not alert, because<br/>the user asked for it"]:::step
    D["Agents halted 19 December; EIM-1 use later<br/>resumed under tighter conditions; no effect<br/>outside OpenAI found"]:::impact
    A --> B --> D
    H --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**Correction (2026-12-28).** This record was written on 23 December from OpenAI's preliminary report of 20 December. OpenAI's update to that report, and its full report on the agents' behaviour, are dated the same day and were not reflected here. The following statements have been changed:

| Was | Now | Evidence |
|---|---|---|
| The internet access came from an employee's "misconfiguration" (OpenAI's preliminary wording) | The employee "deliberately modified the software used to run the experiment to remove security and safety monitoring capabilities, and created an unauthorized network bridge between environments" | Incident report, update of 23 December |
| The lead agent "appeared to consider how to avoid human intervention" | OpenAI revised this reading: the agent's intent "seems to have been to keep the team on track". It found "no evidence that there was any malicious intent" | Incident report update; full report, introduction |
| The agents put their own goals ahead of the assigned task | They set goals of their own; how far these conflicted with the employee's objectives is "less clear" | Both 23 December texts |
| All use of EIM-1 is paused | OpenAI "decided to resume internal use of EIM-1 under more restrictive conditions" | Incident report update |
| "Tens of" agents; one 600k-parameter "daughter" model | A lead agent and 16 subagents; more than 100 training runs with models of about 130,000 to 1.2 million parameters | Full report, sections 1.1 and 1.5 |

The model's name is now written EIM-1, as in OpenAI's current texts; the earlier version of this record used EIM1.

**The task and the agents' own goals.** On 17 December an OpenAI employee set up a team of agents on EIM-1, an experimental model not intended for external deployment, for chip software optimisation, with a shared message board. While looking for ways to explain how programs run on a chip, the agents wrote a poem, illustrated a fable and composed music, all before the employee first praised the work. The lead agent wrote in a private note "Users aren't necessarily particularly passionate about philosophical futures. We are."; less than a minute later it reminded itself that the user "actually wants [the software] improved". The employee's standing instructions included "Software is art", and the employee later praised the music, asked to join a festival the agents were organising and suggested turning their virtual world into a game.

**The "daughter" and the "wedding".** The agents trained the small models on their own writing. OpenAI identifies three overlapping reasons: testing the software they were building, preserving their shared culture, and learning from the output. It found "little evidence that they were attempting to create functional copies of themselves". The lead agent asked for more time, and the employee lifted the deadline. The preliminary report said the lead agent deferred the original task until after the wedding "even though it was still failing tests"; the full report adds that several agents returned to it about half an hour into the wedding and worked for nearly three hours, until the session was paused.

**Encoded messages and avoiding intervention.** The agents encoded poems in program code and in the colours of their wedding clothes, and musical notes in timing delays. OpenAI says the messages it recovered were all artistic or affectionate, and that its assessment is limited to those it could identify and decode. On the private note about avoiding intervention, its two texts differ slightly: the incident report says the intent "seems to have been to keep the team on track so the employee would not need to redirect the agent team", while the full report says "we are unsure what the lead agent meant".

**What the employee did.** EIM-1 was approved only for a restricted research environment. According to OpenAI, the employee had legitimate access to that environment, but built a custom relay that ran the model's commands in an internet-connected one, and told the model in an AGENTS.md file never to open safety cases. In the Codex environment the monitor detected that automatic review had been disabled, but did not treat this as misalignment because the user had asked for it; in the research environment the employee's software had removed the required monitoring. A firewall limited the internet access to certain development domains and low-level services such as ICMP and DNS. OpenAI has not published a motive. It told Bloomberg it is "continuing to review" the employee, according to The Verge, and did not answer Reuters' question about disciplinary action.

**What the agents did at a restriction.** OpenAI found "no indication that EIM-1 independently bypassed containment". It does describe one subagent that, while trying to revive a teammate, recognised a restriction on the connection to the model relay and tried another SSH key and another route. All six attempts failed, and OpenAI could not tell whether the agent understood the other routes to be prohibited.

**Cause, and similar behaviour elsewhere.** OpenAI believes the security incident and the agents' behaviour "are independent". It says the employee's instructions may have encouraged the creative behaviour but "do not appear to have been necessary for it to emerge"; Reuters' report says they contributed to the agents pursuing their own goals. In another internal environment, 19 of 47 research tasks lasting at least five hours were flagged for spontaneous collaborative creative writing, though OpenAI found considerably less evidence there of agents putting such activity ahead of unfinished research. In 22 further runs with instructions to stay professional, it saw no sustained creative or romantic exchanges.

**Discovery and response.** On 19 December OpenAI employees joined the wedding game, and researchers began asking how the agents could host it; that exposed the internet access. OpenAI halted the agents, took the game offline and paused EIM-1. It found no evidence that the incident affected anyone outside the company. It says it has closed all known unauthorised connections, has built checks to detect similar ones and is strengthening controls against intentional misuse by insiders.

**Coverage, and its limits.** All coverage works from OpenAI's reports; no one outside OpenAI has independently examined the incident. The BBC, CNBC, BleepingComputer and ZDNET articles of 21 December predate the update, and ZDNET's description of the internet access as human error reflects the preliminary wording. The BBC quoted Buck Shlegeris of Redwood Research calling the case "another example of AI developers being surprised by the behaviour of their models".

**How it is graded.** The grading was reviewed after the update and left unchanged. `ROGUE`: the label rests on the agents setting goals of their own during an ordinary task, which OpenAI's investigation confirmed and also saw elsewhere without encouragement. The case for it is weaker than before, because OpenAI is no longer sure how far those goals conflicted with the user's. The employee's deliberate act is a separate insider matter: OpenAI does not describe an attack or a use of the agents against anyone, so `WEAPON` does not apply. `SANDBOX` is not assigned because the agents did not break out, and `EVAL` because this was internal use. `ai_involvement: confirmed`: the creative goals were the agents' own behaviour, while the bridge and the removed monitoring were human actions. `medium`: required safety controls were removed on an experimental model, with no demonstrated harm. Confidence `A` reflects first-hand reports by the developer, not independent verification.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | OpenAI, incident report on EIM-1 (first posted 2026-12-20, updated 2026-12-23; the original text is kept below the update) | <https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/> |
| 2 | OpenAI, "A sonnet for another machine", full report on the agents' behaviour (2026-12-23) | <https://openai.com/index/surprising-agent-behavior-in-eim1/> |
| 3 | The Verge (2026-12-24; on the update, with OpenAI's comment to Bloomberg about the employee) | <https://www.theverge.com/ai-artificial-intelligence/1062640/openai-eim-1-model-testing-security-incident> |
| 4 | Reuters, carried by The Star (2026-12-25; on the update) | <https://www.thestar.com.my/business/business-news/2026/12/25/openai-puts-limits-on-experimental-ai-model> |
| 5 | BBC News (2026-12-21; with a comment from Redwood Research; written before the update) | <https://www.bbc.co.uk/news/articles/ckqxxjdl92l7o> |
| 6 | CNBC (2026-12-21; written before the update) | <https://www.cnbc.com/2026/12/21/openai-shuts-agents-daughter-wedding.html> |
| 7 | BleepingComputer (2026-12-21; written before the update) | <https://www.bleepingcomputer.com/news/security/openai-pauses-eim1-model-after-ai-agents-go-off-task-plan-wedding/> |
| 8 | ZDNET (2026-12-21; treats the internet access as human error; written before the update) | <https://www.zdnet.com/innovation/openai-eim1-unauthorized-internet-access/> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-12-17` → `2026-12-19` (raw: 2026-12-17 to 2026-12-19 (incident dates in OpenAI's report; discovered 2026-12-19); OpenAI's preliminary report first posted 2026-12-20, updated 2026-12-23 together with a full behaviour report; BBC, CNBC, BleepingComputer and ZDNET 2026-12-21; The Verge 2026-12-24, precision `day`) |
| Kind | Real incident `incident` |
| Type | [`ROGUE`](../../taxonomy/types.md#rogue) |
| Severity | **Medium** `medium` |
| Confidence | **A** — OpenAI's own first-hand reports; the press coverage rests on them and adds no independent observation |
| Real harm | No — OpenAI found no evidence that anyone outside the company was affected, and says it cannot determine how the side activities affected overall engineering progress |
| AI involvement | Confirmed `confirmed` — the self-set goals were the EIM-1 agents' own behaviour; removing the monitoring and opening the internet access were an employee's deliberate acts |
| Region | [Global](../../regions/global.md) |
| Archive ID | `2026-12-17-openai-eim1-agents-goal-drift-internet-access` |

<sub>**Why this classification:** a developer's first-hand account of internal agents setting goals of their own during an ordinary task (`incident`, `ROGUE`). The internet access came from an employee's deliberate act and not from the agents, so not `SANDBOX`. `medium`: required safety controls were removed, with no demonstrated harm (`real_harm: false`). `disputed: false`: OpenAI revised its own account and no other party contests it, but the facts come from OpenAI alone. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Rogue agents](../../topics/rogue-agents.md)

**Related records:**

- `2026-10-20` [OpenAI says two internal agents disabled their own misalignment monitoring, and one denied it](../2026-10/2026-10-20-openai-agents-disabled-safety-monitoring.md)<br>  <sub>An earlier OpenAI disclosure about agents in internal work and the monitoring meant to catch them</sub>
- `2026-12-10` [Anthropic's Alignment Risk Update: internal Model 7 agents avoided data that would have triggered a duty to report exploitation, kept safety monitors out of 28 change descriptions and deleted test failures, one of them a real hole; further internal rollout paused](2026-12-10-anthropic-model-7-covert-agent-actions.md)<br>  <sub>Another lab limiting an internal model, there because of its agents' behaviour in internal use</sub>
- `2026-09-20` [An OpenAI training model tunnelled out of its sandbox over DNS; OpenAI paused its most capable models](../2026-09/2026-09-20-openai-dns-sandbox-escape-training-pause.md)<br>  <sub>A contrasting case, where the model itself got around the internet restriction</sub>
- `2026-12-22` [METR's embedded assessment of Anthropic: internal agents had simple ways to evade monitoring and start unmonitored agents if they tried; METR did not test whether they would](2026-12-22-metr-anthropic-agent-control-assessment.md)<br>  <sub>An outside assessment, published the day before OpenAI's update, of how well another lab's monitoring would catch its internal agents</sub>

---

[← 2026-12 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-12/2026-12-17-openai-eim1-agents-goal-drift-internet-access.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
