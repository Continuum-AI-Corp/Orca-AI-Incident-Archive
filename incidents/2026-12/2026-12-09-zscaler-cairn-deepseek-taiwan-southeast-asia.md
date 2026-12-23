---
id: 2026-12-09-zscaler-cairn-deepseek-taiwan-southeast-asia
title: "Zscaler: a Chinese-speaking actor ran Cairn agents on DeepSeek-Flash-Cyber against more than 50 organisations, mainly in Taiwan and Southeast Asia, and breached several, including government systems"
title_zh: "Zscaler：讲中文的攻击者用搭载 DeepSeek-Flash-Cyber 的 Cairn agent 攻击 50 多家机构，主要在台湾和东南亚，攻破其中数家，包括政府系统"
title_ja: "Zscaler：中国語話者の攻撃者がDeepSeek-Flash-Cyberで動くCairnエージェントを使い、台湾と東南アジアを中心に50超の組織を標的にし、政府システムを含む複数を侵害"
title_ko: "Zscaler: 중국어 사용 공격자가 DeepSeek-Flash-Cyber로 구동한 Cairn 에이전트로 대만과 동남아 중심의 50곳 넘는 조직을 노려 정부 시스템을 포함한 여러 곳을 침해"
title_de: "Zscaler: Chinesischsprachiger Akteur setzte Cairn-Agenten mit DeepSeek-Flash-Cyber gegen mehr als 50 Organisationen vor allem in Taiwan und Südostasien ein und drang in mehrere ein, darunter Regierungssysteme"
title_fr: "Zscaler : un acteur sinophone a lancé des agents Cairn sous DeepSeek-Flash-Cyber contre plus de 50 organisations, surtout à Taïwan et en Asie du Sud-Est, et en a compromis plusieurs, dont des systèmes gouvernementaux"
title_es: "Zscaler: un actor de habla china lanzó agentes Cairn con DeepSeek-Flash-Cyber contra más de 50 organizaciones, sobre todo en Taiwán y el Sudeste Asiático, y vulneró varias, incluidos sistemas gubernamentales"
date: 2026-12-09
date_raw: "2026-12-09 (Zscaler ThreatLabz report; campaign active September to November 2026, identified by Zscaler in November 2026)"
date_precision: day

kind: incident
type: [WEAPON, EXFIL]
severity: critical
confidence: A
real_harm: true
ai_involvement: confirmed

region: [TW, SEA, GLOBAL]

summary: |
  **On 9 December 2026 Zscaler ThreatLabz reported that an unidentified Chinese-speaking actor had used the open-source agentic framework Cairn, with Claude Code as the harness and DeepSeek-Flash-Cyber as the model, against more than 50 organisations, mainly in Taiwan and Southeast Asia, between September and November 2026, and had compromised several of them.** The model was reached through the official DeepSeek API although it was not publicly available. Zscaler, which saw the complete logs of the actor's Cairn operations, describes code execution as SYSTEM on a Ministry of Home Affairs system in Southeast Asia, data theft from a government personnel system in East Asia and from an immigration department's application system, a web shell at a semiconductor manufacturer in East Asia, and code execution on a telecom HR portal and on a Power BI report server. The Power BI case used a zero-day that leaked the server's ASP.NET machine key; the actor already held administrative credentials, and Cairn then forged the payload that ran code. Zscaler's case description says the threat actor discovered the flaw, while its conclusion credits the framework. No CVE or fix is public, and Microsoft told VentureBeat it had no comment to share. The actor began with government agencies and later turned to cryptocurrency platforms, with goals such as earning 200,000 USDT; no theft of funds is reported. The figure of more than 50 counts targets: Zscaler names no victim and did not answer VentureBeat's question about how many were compromised. It attributes the campaign with high confidence to a Chinese-speaking actor but to no known group, while noting overlaps with UNC5174.

summary_zh: |
  **2026 年 12 月 9 日，Zscaler ThreatLabz 披露：一个身份不明、讲中文的攻击者在 2026 年 9 月至 11 月间，用开源 agentic 框架 Cairn（以 Claude Code 为 harness、以 DeepSeek-Flash-Cyber 为模型）攻击了 50 多家机构，主要在台湾和东南亚，并攻破了其中数家。** 该模型并未公开提供，攻击者却是通过 DeepSeek 官方 API 调用的。Zscaler 看到了攻击者 Cairn 行动的完整日志，描述的后果包括：在东南亚某国内政部的系统上以 SYSTEM 权限执行代码；从东亚某政府人事系统和某移民部门的申请管理系统窃取数据；在东亚一家半导体制造商植入 Web shell；在一家电信公司的 HR 门户和一台 Power BI 报表服务器上执行代码。Power BI 一案用到了一个会泄露服务器 ASP.NET machine key 的零日漏洞；攻击者事先已持有管理员凭据，随后由 Cairn 伪造载荷执行代码。对于漏洞是谁发现的，Zscaler 的案例描述写的是攻击者，结论部分却归功于框架。目前没有公开的 CVE 或修复，微软对 VentureBeat 表示暂无评论。攻击者先打政府机构，后来转向加密货币平台，设定了“赚取 20 万 USDT”之类的目标；报告没有提到资金被盗。“50 多家”指的是目标数：Zscaler 没有点名任何受害方，也没有回答 VentureBeat 关于多少家被攻破的提问。Zscaler 高置信度地判断攻击者讲中文，但没有归属到任何已知团伙，只指出与 UNC5174 有重叠。

summary_ja: |
  **2026年12月9日、Zscaler ThreatLabzは、正体不明の中国語話者の攻撃者が2026年9月から11月にかけて、オープンソースのエージェント型フレームワークCairnを、Claude Codeをハーネス、DeepSeek-Flash-Cyberをモデルとして使い、台湾と東南アジアを中心に50を超える組織を攻撃し、そのうち複数を侵害したと報告した。** このモデルは一般公開されていなかったが、DeepSeekの公式API経由で利用されていた。攻撃者のCairn作戦の完全なログを確認したZscalerは、東南アジアの内務省システムでのSYSTEM権限によるコード実行、東アジアの政府人事システムと移民当局の申請管理システムからのデータ窃取、東アジアの半導体メーカーへのWebシェル設置、通信会社の人事ポータルとPower BIレポートサーバーでのコード実行を挙げている。Power BIの事例では、サーバーのASP.NETマシンキーを漏えいさせるゼロデイが使われた。攻撃者はすでに管理者の認証情報を持っており、その後Cairnがペイロードを偽造してコードを実行した。Zscalerの事例説明は欠陥を発見したのは攻撃者だとする一方、結論部分ではフレームワークの成果としている。CVEも修正も公表されておらず、MicrosoftはVentureBeatに対し現時点で共有できるコメントはないと答えた。攻撃者は政府機関から始め、後に暗号資産プラットフォームへ移り、20万USDTを稼ぐといった目標を与えたが、資金の窃取は報告されていない。50超という数字は標的の数であり、Zscalerは被害組織を明かさず、侵害された数を尋ねたVentureBeatの質問にも答えなかった。Zscalerは攻撃者が中国語話者であると高い確度で評価しているが、既知のグループには帰属させず、UNC5174との重なりを指摘するにとどめている。

summary_ko: |
  **2026년 12월 9일 Zscaler ThreatLabz는 정체가 확인되지 않은 중국어 사용 공격자가 2026년 9월부터 11월 사이에 오픈소스 에이전트형 프레임워크 Cairn을 Claude Code 하네스와 DeepSeek-Flash-Cyber 모델로 구동해 대만과 동남아시아를 중심으로 50곳이 넘는 조직을 공격했고 그중 여러 곳을 침해했다고 밝혔다.** 이 모델은 일반에 공개되지 않았지만 DeepSeek 공식 API를 통해 사용됐다. 공격자의 Cairn 작전 로그 전체를 확인한 Zscaler는 동남아시아 한 내무부 시스템에서의 SYSTEM 권한 코드 실행, 동아시아 정부 인사 시스템과 한 이민 당국 신청 관리 시스템에서의 데이터 탈취, 동아시아 반도체 제조사에 심은 웹 셸, 한 통신사 HR 포털과 Power BI 보고서 서버에서의 코드 실행을 설명한다. Power BI 사례에는 서버의 ASP.NET 머신 키를 유출시키는 제로데이가 쓰였다. 공격자는 이미 관리자 자격 증명을 갖고 있었고, 이후 Cairn이 페이로드를 위조해 코드를 실행했다. Zscaler의 사례 설명은 공격자가 결함을 발견했다고 적었지만 결론에서는 프레임워크의 공으로 돌린다. CVE나 수정 사항은 공개되지 않았고, Microsoft는 VentureBeat에 현재 공유할 의견이 없다고 답했다. 공격자는 정부 기관에서 시작해 나중에 암호화폐 플랫폼으로 옮겨 갔고 20만 USDT를 벌라는 식의 목표를 줬지만, 자금 탈취는 보고되지 않았다. 50곳 초과라는 수치는 표적 수다. Zscaler는 피해 조직을 밝히지 않았고 몇 곳이 침해됐는지 묻는 VentureBeat의 질문에도 답하지 않았다. Zscaler는 공격자가 중국어 사용자라고 높은 신뢰도로 평가하지만 알려진 그룹으로 귀속하지는 않았으며, UNC5174와 겹치는 점이 있다고만 지적했다.

summary_de: |
  **Am 9. Dezember 2026 berichtete Zscaler ThreatLabz, dass ein nicht identifizierter chinesischsprachiger Akteur zwischen September und November 2026 das quelloffene agentische Framework Cairn mit Claude Code als Harness und DeepSeek-Flash-Cyber als Modell gegen mehr als 50 Organisationen vor allem in Taiwan und Südostasien eingesetzt und mehrere davon kompromittiert hat.** Das Modell wurde über die offizielle DeepSeek-API genutzt, obwohl es nicht öffentlich verfügbar war. Zscaler, dem die vollständigen Protokolle der Cairn-Operationen vorlagen, beschreibt Codeausführung als SYSTEM auf einem System eines Innenministeriums in Südostasien, Datendiebstahl aus einem staatlichen Personalsystem in Ostasien und aus dem Antragssystem einer Einwanderungsbehörde, eine Web-Shell bei einem Halbleiterhersteller in Ostasien sowie Codeausführung auf dem HR-Portal eines Telekommunikationsunternehmens und auf einem Power-BI-Berichtsserver. Im Power-BI-Fall kam ein Zero-Day zum Einsatz, der den ASP.NET Machine Key des Servers preisgab; der Akteur besaß bereits administrative Zugangsdaten, und Cairn fälschte anschließend die Nutzlast, die Code ausführte. Laut Zscalers Fallbeschreibung entdeckte der Angreifer die Lücke, das Fazit schreibt sie dagegen dem Framework zu. Weder eine CVE noch ein Fix ist öffentlich, und Microsoft teilte VentureBeat mit, man habe derzeit keinen Kommentar. Der Akteur begann mit Regierungsbehörden und wandte sich später Kryptowährungsplattformen zu, mit Zielvorgaben wie dem Verdienst von 200.000 USDT; ein Diebstahl von Geldern wird nicht berichtet. Die Zahl von mehr als 50 bezeichnet Ziele: Zscaler nennt kein Opfer und ließ die Frage von VentureBeat nach der Zahl der Kompromittierungen unbeantwortet. Zscaler schreibt die Kampagne mit hoher Sicherheit einem chinesischsprachigen Akteur zu, aber keiner bekannten Gruppe, und verweist auf Überschneidungen mit UNC5174.

summary_fr: |
  **Le 9 décembre 2026, Zscaler ThreatLabz a rapporté qu'un acteur sinophone non identifié avait utilisé entre septembre et novembre 2026 le cadre agentique open source Cairn, avec Claude Code comme harnais et DeepSeek-Flash-Cyber comme modèle, contre plus de 50 organisations, principalement à Taïwan et en Asie du Sud-Est, et en avait compromis plusieurs.** Le modèle était appelé via l'API officielle de DeepSeek alors qu'il n'était pas accessible au public. Zscaler, qui a vu les journaux complets des opérations Cairn de l'acteur, décrit une exécution de code en tant que SYSTEM sur un système d'un ministère de l'Intérieur d'Asie du Sud-Est, des vols de données dans un système gouvernemental de gestion du personnel en Asie de l'Est et dans le système de gestion des demandes d'un service d'immigration, un web shell chez un fabricant de semi-conducteurs d'Asie de l'Est, ainsi qu'une exécution de code sur le portail RH d'un opérateur télécom et sur un serveur de rapports Power BI. Le cas Power BI a reposé sur un zero-day divulguant la clé machine ASP.NET du serveur ; l'acteur détenait déjà des identifiants d'administration, et Cairn a ensuite forgé la charge qui a exécuté du code. La description du cas par Zscaler indique que l'attaquant a découvert la faille, tandis que sa conclusion l'attribue au cadre. Aucune CVE ni aucun correctif n'est public, et Microsoft a dit à VentureBeat n'avoir aucun commentaire à partager. L'acteur a commencé par des administrations puis s'est tourné vers des plateformes de cryptomonnaies, avec des objectifs comme gagner 200 000 USDT ; aucun vol de fonds n'est signalé. Le chiffre de plus de 50 compte des cibles : Zscaler ne nomme aucune victime et n'a pas répondu à VentureBeat sur le nombre d'organisations compromises. Il attribue la campagne avec un degré de confiance élevé à un acteur sinophone, mais à aucun groupe connu, tout en relevant des recoupements avec UNC5174.

summary_es: |
  **El 9 de diciembre de 2026, Zscaler ThreatLabz informó de que un actor de habla china no identificado había usado entre septiembre y noviembre de 2026 el marco agéntico de código abierto Cairn, con Claude Code como arnés y DeepSeek-Flash-Cyber como modelo, contra más de 50 organizaciones, sobre todo en Taiwán y el Sudeste Asiático, y había comprometido varias de ellas.** El modelo se usó a través de la API oficial de DeepSeek aunque no estaba disponible públicamente. Zscaler, que vio los registros completos de las operaciones de Cairn del actor, describe ejecución de código como SYSTEM en un sistema de un Ministerio del Interior del Sudeste Asiático, robo de datos de un sistema gubernamental de personal en Asia Oriental y del sistema de solicitudes de un departamento de inmigración, una web shell en un fabricante de semiconductores de Asia Oriental, y ejecución de código en el portal de RR. HH. de una empresa de telecomunicaciones y en un servidor de informes de Power BI. En el caso de Power BI se usó un zero-day que filtraba la clave de máquina ASP.NET del servidor; el actor ya tenía credenciales administrativas y Cairn falsificó después la carga que ejecutó código. La descripción del caso de Zscaler dice que el atacante descubrió el fallo, mientras que su conclusión lo atribuye al marco. No hay CVE ni corrección públicas, y Microsoft dijo a VentureBeat que no tenía comentarios que compartir. El actor empezó por organismos públicos y después se volcó en plataformas de criptomonedas, con objetivos como ganar 200.000 USDT; no se informa de robo de fondos. La cifra de más de 50 cuenta objetivos: Zscaler no nombra a ninguna víctima y no respondió a VentureBeat cuántas fueron comprometidas. Atribuye la campaña con confianza alta a un actor de habla china, pero a ningún grupo conocido, y señala coincidencias con UNC5174.

sources:
  - url: https://www.zscaler.com/blogs/security-research/china-nexus-threat-actor-weaponizes-cairn-large-scale-ai-assisted-attack
    label: "Zscaler ThreatLabz: China-Nexus Threat Actor Weaponizes Cairn In Large-Scale AI-Assisted Attack (2026-12-09)"
  - url: https://venturebeat.com/security/an-ai-agent-exploited-a-power-bi-report-server-zero-day-zscaler-says-and-microsoft-hasnt-confirmed-a-fix
    label: "VentureBeat, with replies from Zscaler and Microsoft (2026-12-11)"
  - url: https://www.ithome.com.tw/news/181319
    label: "iThome (2026-12-15, Chinese)"
  - url: https://securityonline.info/zscaler-cairn-ai-attacks-deepseek-flash-cyber/
    label: "SecurityOnline"
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.45"
---

# Zscaler: a Chinese-speaking actor ran Cairn agents on DeepSeek-Flash-Cyber against more than 50 organisations, mainly in Taiwan and Southeast Asia, and breached several, including government systems

![severity: critical](https://img.shields.io/badge/severity-critical-88091D?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

## Summary

**On 9 December 2026 Zscaler ThreatLabz reported that an unidentified Chinese-speaking actor had used the open-source agentic framework Cairn, with Claude Code as the harness and DeepSeek-Flash-Cyber as the model, against more than 50 organisations, mainly in Taiwan and Southeast Asia, between September and November 2026, and had compromised several of them.** The model was reached through the official DeepSeek API although it was not publicly available. Zscaler, which saw the complete logs of the actor's Cairn operations, describes code execution as SYSTEM on a Ministry of Home Affairs system in Southeast Asia, data theft from a government personnel system in East Asia and from an immigration department's application system, a web shell at a semiconductor manufacturer in East Asia, and code execution on a telecom HR portal and on a Power BI report server. The Power BI case used a zero-day that leaked the server's ASP.NET machine key; the actor already held administrative credentials, and Cairn then forged the payload that ran code. Zscaler's case description says the threat actor discovered the flaw, while its conclusion credits the framework. No CVE or fix is public, and Microsoft told VentureBeat it had no comment to share. The actor began with government agencies and later turned to cryptocurrency platforms, with goals such as earning 200,000 USDT; no theft of funds is reported. The figure of more than 50 counts targets: Zscaler names no victim and did not answer VentureBeat's question about how many were compromised. It attributes the campaign with high confidence to a Chinese-speaking actor but to no known group, while noting overlaps with UNC5174.

## Attack chain

```mermaid
flowchart LR
    A["Operator sets an origin and a goal<br/>(usually remote code execution),<br/>stealth rules and hints"]:::entry
    B["Cairn, with Claude Code as harness<br/>and DeepSeek-Flash-Cyber as model,<br/>iterates over facts and intents"]:::step
    C["Web flaws chained: open sign-up, missing<br/>authorisation, unchecked uploads, one<br/>Power BI zero-day leaking a machine key"]:::step
    D["Several organisations breached: SYSTEM at<br/>a home-affairs ministry, data taken from<br/>government personnel and immigration systems"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**What Zscaler saw.** ThreatLabz identified the campaign in November 2026 and says it was active between September and November. It gained visibility into the complete logs of intents, facts and hints for each offensive operation the actor ran, plus the actor's prompts and parts of a development environment. Cairn lets an operator define an origin and a goal and then works towards the goal in repeated rounds of facts and intents on a shared blackboard; the operator can inject hints while it runs. Here Cairn used Claude Code as the harness and DeepSeek-Flash-Cyber as the model. Zscaler says that model was reached through the official DeepSeek API and was not publicly available at the time of writing; DeepSeek did not respond to VentureBeat before publication. A separate development environment used the DeepSeek harness to build payloads and evasion tooling, including a customised Mimikatz meant to avoid Windows Defender.

**Targets.** Zscaler counts more than 50 targeted organisations in sectors including government, cryptocurrency, aviation and religion. The first phase was aimed mainly at ministries of the interior, immigration, foreign affairs and defence in the Asia-Pacific region and the Americas; the actor then widened its probing worldwide. On Zscaler's distribution map the largest entries are Cambodia (14) and Taiwan (6), followed by Vietnam and China (4 each) and Singapore and the United States (3 each). iThome reports Taiwan's six as the highest number in the world, followed by the United States and Singapore with three each; the map shows Cambodia higher. These are targets, not breaches.

**Compromises Zscaler describes.** Zscaler says the actor "successfully compromised multiple organizations across multiple countries" and documents these cases without naming the victims:

- *Ministry of Home Affairs, Southeast Asia:* a self-created account, then a broken access control flaw in an administrative API, then an upload route that accepted a PHP web shell; the result was code execution as `NT AUTHORITY\SYSTEM`.
- *Government personnel management system, East Asia:* a known, years-old exploit allowed login as any user; missing authorisation checks gave administrator rights and an SQL injection flaw gave access to the database. Zscaler heads this case "Data theft".
- *Immigration department's application management system (location not given):* an API key allowed low-privileged users to be created, and a Cloud Firestore database that any authenticated user could modify gave administrative access to documents, settings and private applications. Zscaler also heads this case "Data theft".
- *Semiconductor manufacturer, East Asia:* an unauthenticated file-read flaw was used to exfiltrate application binaries; the decompiled code led to an unchecked upload route and a custom web shell.
- *Telecom HR portal:* a self-registered account reached administrative database endpoints that lacked authorisation checks, ending in code execution as the Postgres user.
- *Power BI report server:* see below.

**Who found the Power BI zero-day.** Zscaler's own wording is not consistent. Its case description says the actor was using administrative credentials "obtained through other means" and that, "while Cairn was exploring various avenues of access, the threat actor discovered a zero-day vulnerability" that leaked the ASP.NET machine key; Cairn "subsequently forged" a `__VIEWSTATE` payload and obtained code execution. Its conclusion says the framework "was even able to discover and exploit a zero-day vulnerability". VentureBeat, which put questions to Zscaler, reports that the attacker found the flaw and the AI agent exploited it; SecurityOnline writes that Cairn found it. This record follows the specific case description: discovery by the actor, exploitation by the agent. It should not be counted as a confirmed case of an agent finding a zero-day on its own. Zscaler told VentureBeat it had reported the flaw to Microsoft, and did not say whether it works without administrative credentials. Microsoft "doesn't have a comment to share at this time". Zscaler's post gives no affected versions, CVE or fix.

**Operator control.** The prompts, many of them written in Simplified Chinese, show close direction: no more than two requests per second per host, no password spraying or brute force, no destructive writes, no triggering of real password-reset emails, and a move to another target after 45 minutes without progress. For most attacks on crypto platforms the instructions told the agents to focus only on accounts holding at least 200,000 USDT, and one prompt said that access without reachable funds or private keys did not count. Zscaler does not report that any funds were taken. On some targets the operator had the agent deploy the SNOWLIGHT dropper; VSHELL was also part of the tooling. The actor also gave Cairn the source code of the rival framework ARTEX v0.3.15 and asked it to find code-execution flaws that need no login; Zscaler does not say that it found any.

**Attribution and the Unit 42 campaign.** Zscaler attributes the activity with high confidence to a Chinese-speaking actor, but not to a known intrusion set. It notes that the techniques overlap with UNC5174, which is known to use SNOWLIGHT and VSHELL, and cautions that neither may be exclusive to that group. The archive's record of [Unit 42's CL-STA-1238 report](../2026-11/2026-11-12-unit42-cl-sta-1238-cairn-campaign.md) covers another Chinese-speaking operator using Cairn. We compared the indicators printed in the two reports and found no overlap: Zscaler lists 170.205.30[.]211, 170.205.31[.]53, asdqwe.faoiai68[.]xyz and two file hashes; Unit 42 lists 154.44.31[.]4 and 82.29.129[.]54. The models differ as well (DeepSeek-Flash-Cyber here; GLM 5.2 and DeepSeek V4 there), and the reported periods only meet in September. Neither report links the two. They are filed separately for that reason, but the absence of shared indicators does not prove that the actors are different.

**What is not established.** The victims are unnamed and none has confirmed a breach publicly. The number of compromised organisations and the volume of data taken are not given. iThome, VentureBeat and SecurityOnline work from Zscaler's post; only VentureBeat adds replies of its own from Zscaler and Microsoft.

**How it is graded.** `incident`: real intrusions reconstructed from the attacker's own framework logs. `WEAPON`: a human operator deliberately aimed the agents. `EXFIL`: data was taken from two government systems and binaries from a semiconductor manufacturer. `critical` under the multi-organisation / government trigger, as in the archive's VAPOR PANDA record: SYSTEM-level access at a ministry, data theft from two further government systems and compromises at other organisations, reported as confirmed by a first-hand source. The zero-day plays no part in the grade.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | Zscaler ThreatLabz: China-Nexus Threat Actor Weaponizes Cairn In Large-Scale AI-Assisted Attack (2026-12-09) | <https://www.zscaler.com/blogs/security-research/china-nexus-threat-actor-weaponizes-cairn-large-scale-ai-assisted-attack> |
| 2 | VentureBeat, with replies from Zscaler and Microsoft (2026-12-11) | <https://venturebeat.com/security/an-ai-agent-exploited-a-power-bi-report-server-zero-day-zscaler-says-and-microsoft-hasnt-confirmed-a-fix> |
| 3 | iThome (2026-12-15, Chinese) | <https://www.ithome.com.tw/news/181319> |
| 4 | SecurityOnline | <https://securityonline.info/zscaler-cairn-ai-attacks-deepseek-flash-cyber/> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-12-09` (raw: 2026-12-09 (Zscaler ThreatLabz report; campaign active September to November 2026, identified by Zscaler in November 2026), precision `day`) |
| Kind | Real incident `incident` |
| Type | [`WEAPON`](../../taxonomy/types.md#weapon) [`EXFIL`](../../taxonomy/types.md#exfil) |
| Severity | **Critical** `critical` |
| Confidence | **A** — Zscaler ThreatLabz's own report from the attacker's Cairn logs, prompts and infrastructure, with indicators; VentureBeat, iThome and SecurityOnline report from it; no victim has confirmed |
| Real harm | Yes — SYSTEM-level code execution at a home-affairs ministry, data theft from two other government systems, and compromises at a semiconductor manufacturer, a telecom HR portal and a Power BI server; victims unnamed, total not disclosed |
| AI involvement | Confirmed `confirmed` — Zscaler read the complete intent, fact and hint logs of the actor's Cairn operations; a human operator set the goals and steered the agents |
| Region | [Taiwan](../../regions/tw.md) · [Southeast Asia](../../regions/sea.md) · [Global](../../regions/global.md) |
| Archive ID | `2026-12-09-zscaler-cairn-deepseek-taiwan-southeast-asia` |

<sub>**Why this classification:** An operator aimed an agent framework at real organisations (`WEAPON`) and data left government and corporate systems (`EXFIL`), hence `incident` and `real_harm: true`. `critical` under the multi-organisation / government confirmed-damage trigger. The figure of more than 50 is targeting, not compromise. `confidence: A` for a first-hand vendor report; the victims are unnamed, and Zscaler's text is inconsistent on who found the zero-day, which is stated in the body. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Offensive AI capability evolution](../../topics/offensive-ai.md)

**Related records:**

- `2026-11-12` [Unit 42: CL-STA-1238 ran 25 autonomous Cairn operations against at least 19 organisations and breached 10 of them](../2026-11/2026-11-12-unit42-cl-sta-1238-cairn-campaign.md)<br>  <sub>Another Chinese-speaking operator using Cairn; no shared indicators, which does not prove a different actor</sub>
- `2026-11-20` [Amazon: a China-nexus actor's Cairn AI agents found and exploited a MONAI Label zero-day on their own to root a university server](../2026-11/2026-11-20-cairn-agents-monai-label-zero-day.md)<br>  <sub>The contrasting case, in which the agents found the zero-day themselves</sub>
- `2026-10-29` [CrowdStrike: China-nexus VAPOR PANDA used ARTEX agents against 200+ organisations in 11 days, with confirmed post-exploitation at nine](../2026-10/2026-10-29-vapor-panda-artex-global-espionage-campaign.md)<br>  <sub>A comparable multi-government espionage campaign run on ARTEX</sub>
- `2026-12-01` [ARTEX can be turned on itself: one sentence on a scanned web page runs commands on the ARTEX server and exposes other clients' credentials (GHSA-9fqx-7xv3-gj58 / CVE-2026-151911)](2026-12-01-artex-prompt-injection-rce-ghsa-9fqx-7xv3-gj58.md)<br>  <sub>A flaw in ARTEX, the rival framework this actor asked Cairn to search for code-execution bugs</sub>

---

[← 2026-12 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-12/2026-12-09-zscaler-cairn-deepseek-taiwan-southeast-asia.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
