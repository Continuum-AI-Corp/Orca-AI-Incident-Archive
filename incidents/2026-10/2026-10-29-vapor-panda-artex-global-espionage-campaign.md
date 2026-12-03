---
id: 2026-10-29-vapor-panda-artex-global-espionage-campaign
title: "CrowdStrike: China-nexus VAPOR PANDA used ARTEX agents against 200+ organisations in 11 days, with confirmed post-exploitation at nine"
title_zh: "CrowdStrike：中国关联团伙 VAPOR PANDA 用 ARTEX agent 在 11 天内攻击 200 多家机构，9 家确认进入后渗透阶段"
title_ja: "CrowdStrike：中国系のVAPOR PANDAがARTEXエージェントで11日間に200超の組織を攻撃、9組織で侵害後活動を確認"
title_ko: "CrowdStrike: 중국 연계 VAPOR PANDA, ARTEX 에이전트로 11일간 200여 조직 공격… 9곳에서 침해 후 활동 확인"
title_de: "CrowdStrike: Die China-nahe Gruppe VAPOR PANDA griff mit ARTEX-Agenten in 11 Tagen über 200 Organisationen an, bei neun bestätigte Post-Exploitation"
title_fr: "CrowdStrike : le groupe lié à la Chine VAPOR PANDA a visé plus de 200 organisations en 11 jours avec des agents ARTEX, avec post-exploitation confirmée chez neuf"
title_es: "CrowdStrike: el grupo vinculado a China VAPOR PANDA atacó a más de 200 organizaciones en 11 días con agentes ARTEX, con postexplotación confirmada en nueve"
date: 2026-10-29
date_raw: "2026-10-29 (CrowdStrike blog; campaign observed from 2026-10-17 over an 11-day window)"
date_precision: day

kind: incident
type: [WEAPON, CRED]
severity: critical
confidence: A
real_harm: true
ai_involvement: confirmed

region: [GLOBAL]

summary: |
  **On 29 October 2026 CrowdStrike reported that the China-nexus espionage actor it tracks as VAPOR PANDA had used the open-source agentic framework ARTEX, running mainly on DeepSeek plus a second, unidentified subscription LLM, to conduct parallel intrusions against more than 200 organisations worldwide beginning 17 October.** CrowdStrike OverWatch saw a single ARTEX controller, linked to VAPOR PANDA infrastructure, direct exploitation at entities in at least 14 countries over an 11-day window; the controller intermittently exposed tooling, target files and agent transcripts. Targets included foreign ministries in Latin America, Europe, Asia and the Middle East, US semiconductor, defence and think-tank organisations, and telecommunications providers. CrowdStrike confirmed post-exploitation at nine organisations — access gained, the BLOODALCHEMY backdoor deployed, then credential spraying, network scanning and reconnaissance — and password-spraying against at least 12 more. It says the actor conducted extensive intrusions at the foreign ministries of two Latin American countries, compromised a Middle East interior ministry and telecoms in the US, Belgium and the Philippines. A human stayed in the loop: recovered transcripts show an operator issuing Chinese-language instructions labelled "human instruction" at decision points, including an order to find Windows hosts without the CrowdStrike Falcon sensor. Planning agents consumed on the order of 1.4 billion input tokens in a single intrusion. CrowdStrike calls it VAPOR PANDA's first observed use of AI-driven intrusion tooling and separate from Storm-0940's ARTEX activity. Recorded `incident` / `WEAPON` + `CRED` / `critical` / `real_harm: true`.

summary_zh: |
  **2026 年 10 月 29 日，CrowdStrike 报告：它追踪的中国关联间谍团伙 VAPOR PANDA 自 10 月 17 日起使用开源 agentic 框架 ARTEX（主要跑在 DeepSeek 上，另配一个未能确认的订阅制商用 LLM），对全球 200 多家机构同时发起入侵。** CrowdStrike OverWatch 观察到一个与 VAPOR PANDA 基础设施关联的 ARTEX 控制端，在 11 天内指挥了对至少 14 个国家实体的利用活动；该控制端间歇性暴露了工具、目标文件和 agent 对话记录。目标包括拉美、欧洲、亚洲和中东的外交部门，美国的半导体、国防和智库机构，以及多地区的电信运营商。CrowdStrike 确认其中 9 家进入后渗透阶段——攻击者取得访问权、部署 BLOODALCHEMY 后门，随后进行凭据喷洒、网络扫描和侦察——并对至少另外 12 家实施了口令喷洒。它称该团伙对两个拉美国家的外交部进行了大范围入侵，攻陷了一个中东国家的内政部，以及美国、比利时和菲律宾的电信运营商。人始终在回路中：恢复的对话记录显示，一名操作者在关键决策点用中文下达标注为“人类指令”的指令，其中包括让 agent 找出没装 CrowdStrike Falcon 传感器的 Windows 主机。单次入侵中规划 agent 消耗的输入 token 约为 14 亿量级。CrowdStrike 称这是 VAPOR PANDA 首次被观察到使用 AI 驱动的入侵工具，且与 Storm-0940 的 ARTEX 活动无关。记为 `incident` / `WEAPON` + `CRED` / `critical` / `real_harm: true`。

summary_ja: |
  **2026年10月29日、CrowdStrikeは、同社がVAPOR PANDAとして追跡する中国系のスパイ活動アクターが、10月17日以降、オープンソースのエージェント型フレームワークARTEX（主にDeepSeek上で動作し、特定できなかった別のサブスクリプション型商用LLMを併用）を使い、世界の200超の組織に並行して侵入を試みたと報告した。** CrowdStrike OverWatchは、VAPOR PANDAのインフラに結び付く単一のARTEXコントローラーが、11日間で少なくとも14か国の組織への悪用を指示するのを観測した。コントローラーはツール、標的ファイル、エージェントのやり取りの記録を断続的に露出していた。標的には中南米、欧州、アジア、中東の外務省、米国の半導体・防衛・シンクタンク組織、複数地域の通信事業者が含まれる。CrowdStrikeは9組織で侵害後の活動（アクセス獲得、BLOODALCHEMYバックドアの展開、その後の認証情報スプレー、ネットワークスキャン、偵察）を確認し、さらに少なくとも12組織へのパスワードスプレーを確認した。中南米2か国の外務省への広範な侵入、中東の内務省、米国・ベルギー・フィリピンの通信事業者の侵害があったという。人間はループに残っていた。回収されたやり取りには、オペレーターが意思決定の場面で「人間の指示」と表示した中国語の指示を出し、CrowdStrike Falconセンサーのない Windows ホストを探させる命令も含まれていた。1回の侵入で計画エージェントが消費した入力トークンは約14億規模。CrowdStrikeはこれをVAPOR PANDAによるAI駆動侵入ツールの初の使用例とし、Storm-0940のARTEX活動とは別だとしている。`incident` / `WEAPON` + `CRED` / `critical` / `real_harm: true`。

summary_ko: |
  **2026년 10월 29일, CrowdStrike는 자사가 VAPOR PANDA로 추적하는 중국 연계 첩보 행위자가 10월 17일부터 오픈소스 에이전트형 프레임워크 ARTEX(주로 DeepSeek에서 구동하고, 확인되지 않은 두 번째 구독형 상용 LLM을 병행)를 이용해 전 세계 200여 조직을 동시에 침입했다고 보고했다.** CrowdStrike OverWatch는 VAPOR PANDA 인프라와 연결된 단일 ARTEX 컨트롤러가 11일 동안 최소 14개국 기관에 대한 악용을 지휘하는 것을 관찰했다. 컨트롤러는 도구, 표적 파일, 에이전트 대화 기록을 간헐적으로 노출했다. 표적에는 중남미·유럽·아시아·중동의 외교부, 미국의 반도체·방산·싱크탱크 조직, 여러 지역의 통신사가 포함됐다. CrowdStrike는 9개 조직에서 침해 후 활동(접근 확보, BLOODALCHEMY 백도어 배포, 이어진 자격 증명 스프레이, 네트워크 스캔, 정찰)을 확인했고, 최소 12개 조직에 대한 패스워드 스프레이도 확인했다. 중남미 두 나라 외교부에 광범위하게 침입하고, 중동의 한 내무부와 미국·벨기에·필리핀의 통신사를 침해했다고 한다. 사람은 루프에 남아 있었다. 복구된 대화 기록에는 운영자가 결정 지점에서 '인간 지시'라고 표시된 중국어 지시를 내리고, CrowdStrike Falcon 센서가 없는 Windows 호스트를 찾게 한 명령도 있었다. 한 번의 침입에서 계획 에이전트가 소비한 입력 토큰은 약 14억 규모였다. CrowdStrike는 이를 VAPOR PANDA의 AI 기반 침입 도구 첫 사용 사례로 보며 Storm-0940의 ARTEX 활동과는 별개라고 밝혔다. `incident` / `WEAPON` + `CRED` / `critical` / `real_harm: true`.

summary_de: |
  **Am 29. Oktober 2026 berichtete CrowdStrike, dass der China-nahe Spionageakteur, den es als VAPOR PANDA verfolgt, ab dem 17. Oktober das quelloffene agentische Framework ARTEX — überwiegend mit DeepSeek und einem zweiten, nicht identifizierten Abo-LLM — für parallele Angriffe auf mehr als 200 Organisationen weltweit nutzte.** CrowdStrike OverWatch sah einen einzelnen ARTEX-Controller, der mit VAPOR-PANDA-Infrastruktur verknüpft ist, in einem Zeitraum von 11 Tagen Ausnutzung bei Einrichtungen in mindestens 14 Ländern steuern; der Controller legte zeitweise Werkzeuge, Zieldateien und Agenten-Protokolle offen. Zu den Zielen gehörten Außenministerien in Lateinamerika, Europa, Asien und Nahost, US-Organisationen aus Halbleiter, Verteidigung und Thinktanks sowie Telekommunikationsanbieter. CrowdStrike bestätigte Post-Exploitation bei neun Organisationen — Zugang erlangt, Hintertür BLOODALCHEMY installiert, danach Credential Spraying, Netzwerkscans und Aufklärung — und Password Spraying gegen mindestens zwölf weitere. Demnach drang der Akteur umfassend in die Außenministerien zweier lateinamerikanischer Länder ein und kompromittierte ein Innenministerium in Nahost sowie Telekommunikationsanbieter in den USA, Belgien und auf den Philippinen. Ein Mensch blieb in der Schleife: Wiederhergestellte Protokolle zeigen einen Operator, der an Entscheidungspunkten als „menschliche Anweisung“ markierte chinesische Befehle gab, darunter den Auftrag, Windows-Hosts ohne CrowdStrike-Falcon-Sensor zu finden. Die Planungsagenten verbrauchten in einem einzigen Einbruch rund 1,4 Milliarden Eingabe-Token. CrowdStrike nennt es VAPOR PANDAs erste beobachtete Nutzung KI-gestützter Einbruchswerkzeuge, getrennt von der ARTEX-Aktivität von Storm-0940. `incident` / `WEAPON` + `CRED` / `critical` / `real_harm: true`.

summary_fr: |
  **Le 29 octobre 2026, CrowdStrike a indiqué que l'acteur d'espionnage lié à la Chine qu'il suit sous le nom de VAPOR PANDA avait utilisé, à partir du 17 octobre, le framework agentique open source ARTEX — tournant surtout sur DeepSeek, avec un second LLM commercial par abonnement non identifié — pour mener des intrusions parallèles contre plus de 200 organisations dans le monde.** CrowdStrike OverWatch a vu un unique contrôleur ARTEX, relié à l'infrastructure de VAPOR PANDA, diriger l'exploitation d'entités dans au moins 14 pays sur une fenêtre de 11 jours ; le contrôleur exposait par intermittence outils, fichiers de cibles et transcriptions d'agents. Les cibles comprenaient des ministères des Affaires étrangères en Amérique latine, en Europe, en Asie et au Moyen-Orient, des organisations américaines des semi-conducteurs, de la défense et des think tanks, ainsi que des opérateurs télécoms. CrowdStrike a confirmé une post-exploitation chez neuf organisations — accès obtenu, porte dérobée BLOODALCHEMY déployée, puis pulvérisation d'identifiants, balayage réseau et reconnaissance — et une pulvérisation de mots de passe contre au moins 12 autres. L'acteur aurait mené des intrusions étendues dans les ministères des Affaires étrangères de deux pays latino-américains et compromis un ministère de l'Intérieur au Moyen-Orient et des opérateurs télécoms aux États-Unis, en Belgique et aux Philippines. Un humain restait dans la boucle : les transcriptions récupérées montrent un opérateur donnant aux moments clés des consignes en chinois marquées « instruction humaine », dont l'ordre de trouver les hôtes Windows sans capteur CrowdStrike Falcon. Les agents de planification ont consommé de l'ordre de 1,4 milliard de jetons d'entrée sur une seule intrusion. CrowdStrike y voit le premier usage observé par VAPOR PANDA d'outils d'intrusion pilotés par IA, distinct de l'activité ARTEX de Storm-0940. `incident` / `WEAPON` + `CRED` / `critical` / `real_harm: true`.

summary_es: |
  **El 29 de octubre de 2026, CrowdStrike informó de que el actor de espionaje vinculado a China que rastrea como VAPOR PANDA había usado desde el 17 de octubre el framework agéntico de código abierto ARTEX —funcionando sobre todo con DeepSeek y un segundo LLM comercial de suscripción no identificado— para realizar intrusiones paralelas contra más de 200 organizaciones de todo el mundo.** CrowdStrike OverWatch vio un único controlador de ARTEX, vinculado a la infraestructura de VAPOR PANDA, dirigir la explotación de entidades de al menos 14 países en una ventana de 11 días; el controlador expuso de forma intermitente herramientas, archivos de objetivos y transcripciones de los agentes. Entre los objetivos había ministerios de Asuntos Exteriores de Latinoamérica, Europa, Asia y Oriente Medio, organizaciones estadounidenses de semiconductores, defensa y think tanks, y operadores de telecomunicaciones. CrowdStrike confirmó postexplotación en nueve organizaciones —acceso obtenido, puerta trasera BLOODALCHEMY desplegada y después rociado de credenciales, escaneo de red y reconocimiento— y rociado de contraseñas contra al menos otras 12. Según la firma, el actor realizó intrusiones extensas en los ministerios de Exteriores de dos países latinoamericanos y comprometió un ministerio del Interior de Oriente Medio y operadores de telecomunicaciones de EE. UU., Bélgica y Filipinas. Un humano siguió en el bucle: las transcripciones recuperadas muestran a un operador dando en los puntos de decisión instrucciones en chino marcadas como «instrucción humana», entre ellas la de buscar equipos Windows sin el sensor CrowdStrike Falcon. Los agentes de planificación consumieron del orden de 1.400 millones de tokens de entrada en una sola intrusión. CrowdStrike lo considera el primer uso observado por VAPOR PANDA de herramientas de intrusión impulsadas por IA, separado de la actividad ARTEX de Storm-0940. `incident` / `WEAPON` + `CRED` / `critical` / `real_harm: true`.

sources:
  - url: https://www.crowdstrike.com/en-us/blog/vapor-panda-uses-artex-to-scale-global-campaign/
    label: "CrowdStrike: VAPOR PANDA Uses AI-Driven ARTEX to Scale a Global Espionage Campaign (2026-10-29)"
  - url: https://www.itnews.com.au/news/artex-ai-hacking-framework-spreads-to-another-china-linked-group-630045
    label: "iTnews: ARTEX AI hacking framework spreads to another China-linked group (2026-11-02)"
  - url: https://securitybrief.com.au/story/crowdstrike-uncovers-china-linked-ai-cyber-campaign
    label: "SecurityBrief Australia: CrowdStrike uncovers China-linked AI cyber campaign (2026-10-30)"
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.40"
---

# CrowdStrike: China-nexus VAPOR PANDA used ARTEX agents against 200+ organisations in 11 days, with confirmed post-exploitation at nine

![severity: critical](https://img.shields.io/badge/severity-critical-88091D?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square)

## Summary

**On 29 October 2026 CrowdStrike reported that the China-nexus espionage actor it tracks as VAPOR PANDA had used the open-source agentic framework ARTEX, running mainly on DeepSeek plus a second, unidentified subscription LLM, to conduct parallel intrusions against more than 200 organisations worldwide beginning 17 October.** CrowdStrike OverWatch saw a single ARTEX controller, linked to VAPOR PANDA infrastructure, direct exploitation at entities in at least 14 countries over an 11-day window; the controller intermittently exposed tooling, target files and agent transcripts. Targets included foreign ministries in Latin America, Europe, Asia and the Middle East, US semiconductor, defence and think-tank organisations, and telecommunications providers. CrowdStrike confirmed post-exploitation at nine organisations — access gained, the BLOODALCHEMY backdoor deployed, then credential spraying, network scanning and reconnaissance — and password-spraying against at least 12 more. It says the actor conducted extensive intrusions at the foreign ministries of two Latin American countries, compromised a Middle East interior ministry and telecoms in the US, Belgium and the Philippines. A human stayed in the loop: recovered transcripts show an operator issuing Chinese-language instructions labelled "human instruction" at decision points, including an order to find Windows hosts without the CrowdStrike Falcon sensor. Planning agents consumed on the order of 1.4 billion input tokens in a single intrusion. CrowdStrike calls it VAPOR PANDA's first observed use of AI-driven intrusion tooling and separate from Storm-0940's ARTEX activity. Recorded `incident` / `WEAPON` + `CRED` / `critical` / `real_harm: true`.

## Attack chain

```mermaid
flowchart LR
    A["Human operator steers one ARTEX<br/>controller (DeepSeek + a second LLM)<br/>at 200+ organisations"]:::entry
    B["Planner and worker agents run<br/>parallel paths: SAML/XXE, web shells,<br/>reused mail-server keys, VPN configs"]:::step
    C["Credential theft and abuse: LAPS reads,<br/>forged admin tokens, domain-admin<br/>passwords, password spraying"]:::step
    D["Post-exploitation at nine organisations,<br/>BLOODALCHEMY deployed at ministries;<br/>telecoms in US, Belgium, Philippines"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**What CrowdStrike saw.** CrowdStrike OverWatch observed exploitation activity from a single ARTEX controller, which CrowdStrike Intelligence links to VAPOR PANDA infrastructure, against entities in at least 14 countries over an 11-day window beginning 17 October 2026. The controller intermittently exposed adversary tooling, target files and ARTEX agent transcripts, showing multiple engagements ("tasks" in ARTEX) against multiple targets. CrowdStrike says the actor used ARTEX against more than 200 distinct organisations; that figure is targeting, not confirmed compromise.

**Victims as described.** VAPOR PANDA conducted extensive intrusions at the foreign ministries of two Latin American countries, likely compromised a third, and staged target files for use against foreign ministries in Central America and Asia. It compromised a Middle East interior ministry. One engagement focused on a single European country — its foreign ministry, presidency and prime minister's office, plus defence, justice, finance and intelligence entities. A separate engagement targeted 19 US organisations in the pharmaceutical, semiconductor, defence, nuclear and financial sectors. It also compromised telecommunications providers in the US, Belgium and the Philippines. CrowdStrike confirmed post-exploitation at nine organisations, where the actor gained access, deployed BLOODALCHEMY and carried out credential spraying, network scanning and reconnaissance, and saw password-spraying and credential-scanning against at least 12 more, including US think tanks and European government entities. No victim is named.

**How the agents worked.** ARTEX coordinates a main agent with planner and worker agents over a shared graph of facts, findings and goals, and the agents pursued several attack paths in parallel, switching when one failed. Examples from the recovered transcripts: at one US pharmaceutical company the agent chained an unsigned SAML assertion with an XXE flaw to query the cloud instance-metadata service, obtained a role able to issue administration commands to thousands of instances and escalated to an enterprise administrator account; at a second, it deployed web shells, abused an unauthenticated orchestration service for root in a production container environment, read LAPS passwords and abused resource-based constrained delegation; against a Greek government entity, the operator handed the agent a 2022 directory export from the mail server containing keys that had likely never been rotated, which the agent used to forge an administrator token and read mailboxes, then reached the internal network with VPN configurations from a user's sent mail and a VPN client key the operator said came from a May 2024 email leak. In a single intrusion the planning agents consumed on the order of 1.4 billion input tokens.

**The human in the loop.** CrowdStrike stresses that the framework kept a human in the loop: transcripts show an operator issuing instructions in Chinese, marked with a label meaning "human instruction" and timestamped in China Standard Time, directing agents to write web shells, extract domain administrator passwords and inventory endpoint-sensor coverage. At a global pharmaceutical company the operator told the agents to find Windows machines in the domain without the Falcon sensor, judging by task lists and folder listings. CrowdStrike frames the change as one operator running many simultaneous engagements and intervening only at decision points, rather than full autonomy.

**Malware and attribution.** At a Middle East interior ministry and a Latin American foreign ministry the actor deployed BLOODALCHEMY, a backdoor first publicly documented in October 2023, side-loaded by a legitimate GameHook binary renamed `svchost.exe` loading `graphics-hook-filter64.dll`, which decrypts `graphics-hook_config.bin`; CrowdStrike publishes the C2 domains and hashes. VAPOR PANDA has targeted government, think-tank, energy and extractive organisations across Europe, North America, Oceania and the UK since 2021; CrowdStrike calls this its first observed use of AI-driven intrusion tooling and a broadening into pharmaceutical, semiconductor, nuclear and defence targets. It says the campaign is separate from the ARTEX activity reported under the Storm-0940 designation. iTnews and SecurityBrief Australia report the same figures from the CrowdStrike post.

**How it is graded.** `incident`: a vendor's account of a live nation-state campaign with confirmed compromises. `WEAPON`: the operator deliberately ran an agent framework as the intrusion engine. `CRED`: credential theft and abuse drive the chain — LAPS reads, forged tokens, domain-admin password extraction, spraying. Not `EXFIL`: CrowdStrike describes mailbox access and reconnaissance but does not state data leaving the victims. `real_harm: true`: confirmed post-exploitation at nine organisations, including government ministries and telecoms. `critical` under the archive's multi-organisation / government trigger, in line with the Storm-0940 and South Korean bank ARTEX records; the victims are unnamed and the account comes from one vendor. `confidence: A` for CrowdStrike's own report.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | CrowdStrike: VAPOR PANDA Uses AI-Driven ARTEX to Scale a Global Espionage Campaign (2026-10-29) | <https://www.crowdstrike.com/en-us/blog/vapor-panda-uses-artex-to-scale-global-campaign/> |
| 2 | iTnews: ARTEX AI hacking framework spreads to another China-linked group (2026-11-02) | <https://www.itnews.com.au/news/artex-ai-hacking-framework-spreads-to-another-china-linked-group-630045> |
| 3 | SecurityBrief Australia: CrowdStrike uncovers China-linked AI cyber campaign (2026-10-30) | <https://securitybrief.com.au/story/crowdstrike-uncovers-china-linked-ai-cyber-campaign> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-10-29` (raw: 2026-10-29 (CrowdStrike blog; campaign observed from 2026-10-17 over an 11-day window), precision `day`) |
| Kind | Real incident `incident` |
| Type | [`WEAPON`](../../taxonomy/types.md#weapon) [`CRED`](../../taxonomy/types.md#cred) |
| Severity | **Critical** `critical` |
| Confidence | **A** — CrowdStrike's own report from OverWatch telemetry and the exposed controller; iTnews and SecurityBrief Australia report from it |
| Real harm | Yes — post-exploitation confirmed at nine organisations, including foreign and interior ministries and telecoms; victims unnamed |
| AI involvement | Confirmed `confirmed` — recovered ARTEX agent transcripts and token consumption; a human operator directed the agents at decision points |
| Region | [Global](../../regions/global.md) |
| Archive ID | `2026-10-29-vapor-panda-artex-global-espionage-campaign` |

<sub>**Why this classification:** A nation-state actor ran an agent framework as its intrusion engine (`WEAPON`) and drove the chain with credential theft and abuse (`CRED`), with post-exploitation confirmed at nine organisations including ministries and telecoms, hence `real_harm: true`. `critical` under the multi-organisation / government confirmed-damage trigger, consistent with the archive's other state-linked ARTEX records. The 200+ figure is targeting, not compromise; a human stayed in the loop. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Offensive AI capability evolution](../../topics/offensive-ai.md)

**Related records:**

- `2026-10-21` [Microsoft ties the ConnectWise supply-chain compromise to Storm-0940 driving attacks with the ARTEX agentic AI framework](2026-10-21-storm-0940-artex-connectwise-supply-chain.md)<br>  <sub>The separate China-aligned ARTEX campaign CrowdStrike distinguishes this one from</sub>
- `2026-10-06` [An open-source agentic pen-test tool (ARTEX) is tied to breaches at seven South Korean banks](2026-10-06-artex-ai-south-korea-banks.md)<br>  <sub>The earlier ARTEX campaign CrowdStrike documented, against South Korean finance</sub>
- `2026-11-05` ["Hacking on Autopilot": Check Point reconstructs ARTEX cybercrime campaigns from recovered operator consoles](../2026-11/2026-11-05-artex-hacking-on-autopilot-cybercrime.md)<br>  <sub>Mentions this campaign only as background; the criminal side of the same framework</sub>
- `2025-11-13` [GTG-1002: first AI-orchestrated cyber-espionage campaign](../2025-11/2025-11-13-gtg-1002-first-ai-orchestrated-espionage.md)<br>  <sub>An earlier state-linked espionage campaign run through AI agents with a human at decision points</sub>

---

[← 2026-10 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-10/2026-10-29-vapor-panda-artex-global-espionage-campaign.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
