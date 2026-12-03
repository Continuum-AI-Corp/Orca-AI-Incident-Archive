---
id: 2026-09-25-divd-agentic-ai-breach
title: "An autonomous AI agent breached DIVD, the Dutch vulnerability-disclosure nonprofit"
title_zh: "一个自主 AI agent 入侵了荷兰漏洞披露机构 DIVD"
title_ja: "自律型AIエージェントがオランダの脆弱性開示NPO・DIVDに侵入"
title_ko: "자율 AI 에이전트가 네덜란드 취약점 공개 비영리기관 DIVD를 침해했다"
title_de: "Ein autonomer KI-Agent kompromittierte DIVD, die niederländische Non-Profit für Schwachstellenoffenlegung"
title_fr: "Un agent IA autonome a compromis DIVD, l'ONG néerlandaise de divulgation de vulnérabilités"
title_es: "Un agente de IA autónomo vulneró DIVD, la ONG neerlandesa de divulgación de vulnerabilidades"
date: 2026-09-25
date_raw: "DIVD CSIRT 2026-09-24 / confirmed 2026-09-25 / update 2026-09-28 / BleepingComputer 2026-09-29; intrusion 2026-09-21 to 2026-09-22 per DIVD/Merlon final forensic report published 2026-11-25"
date_precision: day

kind: incident
type: [WEAPON, EXFIL]
severity: high
confidence: A
real_harm: true
ai_involvement: confirmed

region: [EU]

summary: |
  **DIVD, the Dutch Institute for Vulnerability Disclosure — a nonprofit of volunteer researchers that scans the internet for flaws and warns owners — disclosed that after almost seven years it "got hacked," and that the intrusion was carried out autonomously by an AI agent.** DIVD: *"This is an attack we have not seen before … the modus operandi indicates that this is an agentic AI powered attack."* The actor exploited a *"technical vulnerability"* in an undisclosed system (DIVD explicitly said it was **not** Citrix NetScaler), then used an automated agent for post-exploitation: *"We could see the agent working automated, because after every action it decided the next step itself, at the speed of light and sloppy logic."* The agent *"did some pretty dumb things"* — including interfering with its own adversary-in-the-middle attack via password spraying — and *"over-explain[ed] its decisions in its comments,"* which DIVD says will help reverse-engineer the incident; it believes the agent was *"poorly trained and configured."* DIVD isolated its infrastructure, engaged a third-party forensics team, notified affected parties, reported to the **Autoriteit Persoonsgegevens** (data-protection authority) and the **NCSC**, and consulted police, handling it as *"assume breach until proven otherwise,"* with a fuller update due 1 October. **Full forensic report (25 November 2026):** according to DIVD's final report with Merlon Security (the sole source for these figures), the attacker first probed DIVD on 21 September, chained two Zammad zero-days (CVE-2026-102489/102490) to root, and held a foothold for about 26 hours until containment at 23:24 UTC on 22 September; it dropped 990 self-written scripts, created a backdoor account `artex.ops@divd.nl`, and exfiltrated 2,806 files containing 4,121 e-mail addresses (207 of them DIVD members'); the report says the attacker *likely* used the open-source ARTEX framework. Recorded `incident` / `WEAPON` + `EXFIL` / `high` / `real_harm: true` (raised from `medium` after the report).

summary_zh: |
  **荷兰漏洞披露机构 DIVD（一个由志愿研究者组成、在互联网上扫描漏洞并通知责任方的非营利组织）披露：在近七年之后它"被黑了"，而且这次入侵是由一个 AI agent 自主完成的。** DIVD 称：*「这是一种我们此前没见过的攻击……其作案手法表明这是一次 agentic AI 驱动的攻击。」* 攻击者利用某个未披露系统的*「技术漏洞」*（DIVD 明确表示**不是** Citrix NetScaler）拿到入口后，用一个自动化 agent 做后渗透：*「我们能看到这个 agent 在自动运行，因为它每做完一步就自己决定下一步，快得惊人、逻辑却很糙。」* 这个 agent*「干了些相当蠢的事」*——包括用密码喷洒把自己的中间人攻击搞砸——还*「在注释里把自己的决策过度解释了一番」*，DIVD 说这反而有助于逆向复盘；他们判断该 agent*「训练与配置都很差」*。DIVD 已隔离基础设施、聘请第三方取证团队、通知受影响方，并上报**荷兰数据保护局（AP）**与 **NCSC**、与警方商议，按*「先假定已被入侵，直到证明并非如此」*处理，更详细的更新定于 10 月 1 日。**完整取证报告（2026 年 11 月 25 日）：** 据 DIVD 与 Merlon Security 的最终报告（以下数字仅此一源），攻击者 9 月 21 日首次探测 DIVD，串联两个 Zammad 零日（CVE-2026-102489/102490）拿到 root，在网内驻留约 26 小时，至 9 月 22 日 23:24 UTC 被遏制；其间落地 990 个自写脚本、创建后门账号 `artex.ops@divd.nl`，并外传 2,806 个文件，含 4,121 个邮箱地址（其中 207 个属 DIVD 成员）；报告称攻击者*很可能*使用了开源 ARTEX 框架。本条记为 `incident` / `WEAPON` + `EXFIL` / `high` / `real_harm: true`（报告发布后由 `medium` 上调）。

summary_ja: |
  **オランダの脆弱性開示NPO・DIVD（ボランティア研究者がインターネットを走査して欠陥を所有者に通知する非営利団体）は、約7年を経て「ハッキングされた」こと、そしてその侵入がAIエージェントによって自律的に実行されたことを公表した。** DIVD：*「これは我々が見たことのない攻撃だ……手口はagentic AIによる攻撃であることを示している。」* 攻撃者は未公開システムの*「技術的脆弱性」*（DIVDはCitrix NetScalerではないと明言）を突いて侵入し、自動化エージェントでポストエクスプロイトを行った：*「エージェントが自動で動いているのが見えた。各アクションの後に自分で次の手を決め、猛烈な速さで、雑なロジックだった。」* エージェントは*「かなり間抜けなこと」*——パスワードスプレーで自らの中間者攻撃を妨害するなど——をし、*「コメントで自分の判断を過剰に説明」*しており、これが逆解析に役立つとDIVDは言う。DIVDはインフラを隔離し、第三者フォレンジックを起用し、影響当事者に通知し、**個人データ保護局（AP）**と**NCSC**に報告し、警察と協議、*「証明されるまで侵害を前提」*として対応、より詳しい更新は10月1日の予定。**完全なフォレンジック報告（2026年11月25日）：** DIVDとMerlon Securityの最終報告（以下の数値はこの資料のみ）によれば、攻撃者は9月21日にDIVDを初めて探査し、Zammadの2つのゼロデイ（CVE-2026-102489/102490）を連鎖させてroot権限を得て、9月22日23:24 UTCに封じ込められるまで約26時間ネットワーク内に留まった。その間に自作スクリプト990本を設置し、バックドアアカウント `artex.ops@divd.nl` を作成し、メールアドレス4,121件（うち207件はDIVDメンバー）を含む2,806ファイルを持ち出した。報告は攻撃者がオープンソースのARTEXフレームワークを*使用した可能性が高い*としている。`incident` / `WEAPON` + `EXFIL` / `high` / `real_harm: true`（報告後に `medium` から引き上げ）

summary_ko: |
  **네덜란드 취약점 공개 비영리기관 DIVD(자원봉사 연구자들이 인터넷을 스캔해 결함을 소유자에게 알리는 비영리단체)가 약 7년 만에 "해킹당했다"고, 그리고 그 침입이 AI 에이전트에 의해 자율적으로 수행됐다고 공개했다.** DIVD: *"이것은 우리가 본 적 없는 공격이다 … 수법이 agentic AI 기반 공격임을 가리킨다."* 공격자는 미공개 시스템의 *"기술적 취약점"*(DIVD는 Citrix NetScaler가 **아니라고** 명시)을 악용해 침입한 뒤 자동화 에이전트로 사후 공격을 수행했다: *"에이전트가 자동으로 작동하는 것이 보였다. 각 행동 후 스스로 다음 단계를 정했고, 빛의 속도로, 엉성한 로직이었다."* 에이전트는 *"꽤 멍청한 짓들"*(패스워드 스프레이로 자신의 중간자 공격을 방해하는 등)을 했고 *"주석에 자기 결정을 과하게 설명"*했으며, 이것이 역분석에 도움이 된다고 DIVD는 말한다. DIVD는 인프라를 격리하고 제3자 포렌식 팀을 투입했으며 영향받은 당사자에 통지하고 **개인정보보호청(AP)**과 **NCSC**에 신고, 경찰과 협의했고, *"입증 전까지 침해 가정"*으로 대응하며 더 자세한 업데이트는 10월 1일 예정이다. **전체 포렌식 보고서(2026년 11월 25일):** DIVD와 Merlon Security의 최종 보고서(아래 수치는 이 단일 출처)에 따르면, 공격자는 9월 21일 DIVD를 처음 탐색했고 Zammad 제로데이 2개(CVE-2026-102489/102490)를 연쇄해 root 권한을 얻었으며, 9월 22일 23:24 UTC 봉쇄될 때까지 약 26시간 네트워크에 머물렀다. 그동안 자체 작성 스크립트 990개를 심고 백도어 계정 `artex.ops@divd.nl`을 만들었으며, 이메일 주소 4,121개(그중 207개는 DIVD 회원)를 포함한 파일 2,806개를 유출했다. 보고서는 공격자가 오픈소스 ARTEX 프레임워크를 사용했을 *가능성이 높다*고 본다. `incident` / `WEAPON` + `EXFIL` / `high` / `real_harm: true`(보고서 이후 `medium`에서 상향)

summary_de: |
  **DIVD, das Dutch Institute for Vulnerability Disclosure — eine Non-Profit aus freiwilligen Forschern, die das Internet nach Schwachstellen absucht und Betreiber warnt — teilte mit, dass es nach fast sieben Jahren „gehackt" wurde und dass der Angriff autonom von einem KI-Agenten ausgeführt wurde.** DIVD: *"This is an attack we have not seen before … the modus operandi indicates that this is an agentic AI powered attack."* Der Akteur nutzte eine *"technical vulnerability"* in einem nicht genannten System (ausdrücklich **nicht** Citrix NetScaler) und setzte dann einen automatisierten Agenten für die Post-Exploitation ein: *"We could see the agent working automated, because after every action it decided the next step itself, at the speed of light and sloppy logic."* Der Agent *"did some pretty dumb things"* — u. a. störte er per Password-Spraying seinen eigenen Adversary-in-the-Middle-Angriff — und *"over-explain[ed] its decisions in its comments"*, was laut DIVD das Reverse-Engineering erleichtert; er sei *"poorly trained and configured"* gewesen. DIVD isolierte seine Infrastruktur, zog ein externes Forensik-Team hinzu, benachrichtigte Betroffene, meldete an die **Autoriteit Persoonsgegevens** und das **NCSC** und beriet sich mit der Polizei, unter der Annahme *"assume breach until proven otherwise"*; ein ausführlicheres Update folgt am 1. Oktober. **Vollständiger Forensikbericht (25. November 2026):** Laut DIVDs Abschlussbericht mit Merlon Security (einzige Quelle für diese Zahlen) sondierte der Angreifer DIVD erstmals am 21. September, verkettete zwei Zammad-Zero-Days (CVE-2026-102489/102490) bis zu Root-Rechten und hielt sich rund 26 Stunden im Netz, bis er am 22. September um 23:24 UTC eingedämmt wurde; er legte 990 selbst geschriebene Skripte ab, richtete das Backdoor-Konto `artex.ops@divd.nl` ein und exfiltrierte 2.806 Dateien mit 4.121 E-Mail-Adressen (207 davon von DIVD-Mitgliedern); der Bericht hält es für *wahrscheinlich*, dass das Open-Source-Framework ARTEX genutzt wurde. Verzeichnet als `incident` / `WEAPON` + `EXFIL` / `high` / `real_harm: true` (nach dem Bericht von `medium` angehoben)

summary_fr: |
  **DIVD, l'Institut néerlandais de divulgation de vulnérabilités — une ONG de chercheurs bénévoles qui scanne internet à la recherche de failles et alerte les propriétaires — a révélé qu'après presque sept ans il « s'est fait pirater », et que l'intrusion a été menée de façon autonome par un agent IA.** DIVD : *"This is an attack we have not seen before … the modus operandi indicates that this is an agentic AI powered attack."* L'acteur a exploité une *"technical vulnerability"* dans un système non divulgué (explicitement **pas** Citrix NetScaler), puis a utilisé un agent automatisé pour la post-exploitation : *"We could see the agent working automated, because after every action it decided the next step itself, at the speed of light and sloppy logic."* L'agent *"did some pretty dumb things"* — dont perturber sa propre attaque de type adversary-in-the-middle par password spraying — et *"over-explain[ed] its decisions in its comments"*, ce qui, selon DIVD, aidera à la rétro-ingénierie ; il était *"poorly trained and configured"*. DIVD a isolé son infrastructure, engagé une équipe de forensique tierce, notifié les parties concernées, signalé à l'**Autoriteit Persoonsgegevens** et au **NCSC**, et consulté la police, en traitant l'affaire comme *"assume breach until proven otherwise"* ; une mise à jour plus complète est prévue le 1er octobre. **Rapport forensique complet (25 novembre 2026) :** selon le rapport final de DIVD et Merlon Security (seule source de ces chiffres), l'attaquant a sondé DIVD pour la première fois le 21 septembre, a enchaîné deux zero-days de Zammad (CVE-2026-102489/102490) jusqu'aux droits root et s'est maintenu environ 26 heures dans le réseau, jusqu'au confinement le 22 septembre à 23:24 UTC ; il a déposé 990 scripts écrits par lui-même, créé un compte de porte dérobée `artex.ops@divd.nl` et exfiltré 2 806 fichiers contenant 4 121 adresses e-mail (dont 207 de membres de DIVD) ; le rapport estime que l'attaquant a *probablement* utilisé le framework open source ARTEX. Enregistré `incident` / `WEAPON` + `EXFIL` / `high` / `real_harm: true` (relevé de `medium` après le rapport)

summary_es: |
  **DIVD, el Instituto Neerlandés de Divulgación de Vulnerabilidades — una ONG de investigadores voluntarios que rastrea internet en busca de fallos y avisa a los propietarios — reveló que tras casi siete años «lo hackearon», y que la intrusión la ejecutó de forma autónoma un agente de IA.** DIVD: *"This is an attack we have not seen before … the modus operandi indicates that this is an agentic AI powered attack."* El actor explotó una *"technical vulnerability"* en un sistema no divulgado (explícitamente **no** Citrix NetScaler) y luego usó un agente automatizado para la post-explotación: *"We could see the agent working automated, because after every action it decided the next step itself, at the speed of light and sloppy logic."* El agente *"did some pretty dumb things"* — entre ellas interferir en su propio ataque adversary-in-the-middle mediante password spraying — y *"over-explain[ed] its decisions in its comments"*, lo que según DIVD ayudará a la ingeniería inversa; creen que estaba *"poorly trained and configured"*. DIVD aisló su infraestructura, contrató a un equipo forense externo, notificó a los afectados, reportó a la **Autoriteit Persoonsgegevens** y al **NCSC**, y consultó a la policía, tratándolo como *"assume breach until proven otherwise"*; habrá una actualización más completa el 1 de octubre. **Informe forense completo (25 de noviembre de 2026):** según el informe final de DIVD y Merlon Security (única fuente de estas cifras), el atacante sondeó DIVD por primera vez el 21 de septiembre, encadenó dos zero-days de Zammad (CVE-2026-102489/102490) hasta obtener root y mantuvo un punto de apoyo durante unas 26 horas, hasta su contención el 22 de septiembre a las 23:24 UTC; dejó 990 scripts escritos por él mismo, creó una cuenta puerta trasera `artex.ops@divd.nl` y exfiltró 2.806 archivos con 4.121 direcciones de correo (207 de ellas de miembros de DIVD); el informe considera que el atacante *probablemente* usó el framework de código abierto ARTEX. Registrado `incident` / `WEAPON` + `EXFIL` / `high` / `real_harm: true` (elevado desde `medium` tras el informe)

sources:
  - url: https://csirt.divd.nl/2026/09/24/when-not-if/
    label: DIVD CSIRT (primary)
  - url: https://www.bleepingcomputer.com/news/security/automated-ai-agent-used-to-breach-cybersecurity-nonprofit-divd/
    label: BleepingComputer
  - url: https://databreaches.net/2026/09/25/divd-dutch-institute-for-vulnerability-disclosure-investigating-agentic-ai-powered-attack/
    label: DataBreaches.Net
  - url: https://csirt.divd.nl/2026/11/25/full-disclosure-our-hack/
    label: DIVD CSIRT - full disclosure and final forensic report (2026-11-25)
  - url: https://runtimewire.com/article/divd-forensic-report-shows-ai-agent-stole-an-admin-session-in-1-3-seconds
    label: RuntimeWire
disputed: false
landmark: false
scan_month: 2026-09
scan_ref: "SCAN.md §13.23"
---

# An autonomous AI agent breached DIVD, the Dutch vulnerability-disclosure nonprofit

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

## Summary

**DIVD, the Dutch Institute for Vulnerability Disclosure — a nonprofit of volunteer researchers that scans the internet for flaws and warns owners — disclosed that after almost seven years it "got hacked," and that the intrusion was carried out autonomously by an AI agent.** DIVD: *"This is an attack we have not seen before … the modus operandi indicates that this is an agentic AI powered attack."* The actor exploited a *"technical vulnerability"* in an undisclosed system (DIVD explicitly said it was **not** Citrix NetScaler), then used an automated agent for post-exploitation: *"We could see the agent working automated, because after every action it decided the next step itself, at the speed of light and sloppy logic."* The agent *"did some pretty dumb things"* — including interfering with its own adversary-in-the-middle attack via password spraying — and *"over-explain[ed] its decisions in its comments,"* which DIVD says will help reverse-engineer the incident; it believes the agent was *"poorly trained and configured."* DIVD isolated its infrastructure, engaged a third-party forensics team, notified affected parties, reported to the **Autoriteit Persoonsgegevens** (data-protection authority) and the **NCSC**, and consulted police, handling it as *"assume breach until proven otherwise,"* with a fuller update due 1 October. **Full forensic report (25 November 2026):** according to DIVD's final report with Merlon Security (the sole source for these figures), the attacker first probed DIVD on 21 September, chained two Zammad zero-days (CVE-2026-102489/102490) to root, and held a foothold for about 26 hours until containment at 23:24 UTC on 22 September; it dropped 990 self-written scripts, created a backdoor account `artex.ops@divd.nl`, and exfiltrated 2,806 files containing 4,121 e-mail addresses (207 of them DIVD members'); the report says the attacker *likely* used the open-source ARTEX framework. Recorded `incident` / `WEAPON` + `EXFIL` / `high` / `real_harm: true` (raised from `medium` after the report).

## Attack chain

```mermaid
flowchart LR
    E["Attacker chains two Zammad zero-days<br/>(CVE-2026-102489/102490) on DIVD's CSIRT helpdesk"]:::entry
    S1["An automated AI agent runs post-exploitation,<br/>deciding each next step itself at machine speed"]:::step
    S2["Sloppy: password-spraying interferes with its own<br/>AitM; over-explains its decisions in comments"]:::step
    I["~26h foothold: 2,806 files / 4,121 e-mail addresses<br/>exfiltrated; DIVD isolates network, notifies AP / NCSC / police"]:::impact
    E --> S1 --> S2 --> I
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**What happened.** DIVD — a volunteer nonprofit that scans the internet for known vulnerabilities and notifies owners — said in a CSIRT post ("It was a matter of when, not if…", 24 September) that it had detected suspicious activity, investigated, and concluded it had been breached: *"we're the hackers that got hacked."* In a follow-up on Monday 28 September it added detail while withholding specifics to protect the investigation and other potential victims. The distinguishing feature is the actor's method: *"This is an attack we have not seen before. Not because it's our first, but because the modus operandi indicates that this is an agentic AI-powered attack."* The attacker exploited a *"technical vulnerability"* in an undisclosed system — DIVD specifically noted it was **not** Citrix NetScaler — and then used an automated AI agent for the post-exploitation phase.

**How the agent behaved.** DIVD describes an autonomous loop, not a human operator: *"We could see the agent working automated, because after every action it decided the next step itself, at the speed of light and sloppy logic or pattern."* The attack was *"loud and very very messy,"* leaving ample evidence: the agent *"did some pretty dumb things,"* including interfering with its own adversary-in-the-middle attack via password spraying, and it *"over-explain[ed] its decisions in its comments."* DIVD believes the agent was *"poorly trained and configured for such operations,"* which is why it left enough behind to reconstruct the incident.

**Response and grading.** DIVD went into full incident response — isolating its infrastructure, engaging a third-party incident-response team for forensics, notifying directly involved parties, reporting to the **Autoriteit Persoonsgegevens** and the **National Cyber Security Centre**, and discussing options with police — and is treating the situation as *"assume breach until proven otherwise,"* with a fuller update promised for **1 October** (and a pledge to warn other victims of the same vulnerability). Recorded `incident` / `WEAPON` + `EXFIL`: a human-directed intrusion whose post-exploitation was run by an autonomous agent, with confirmed data exfiltration. `real_harm: true` — a confirmed unauthorized intrusion into a real organisation's network, reported to the regulator and police. Graded `high` (originally `medium`, when the concrete impact was not yet established): the final forensic report confirms root on the Zammad server, administrator access to Jira and Confluence, and exfiltration of 2,806 files including 4,121 e-mail addresses — confirmed real damage of limited scope (one organisation, no lateral spread beyond those applications), which is this archive's `high` criterion; not `critical`, as it is a single organisation. Confidence **A**: the affected party's own first-hand disclosure and final forensic report, corroborated by BleepingComputer, DataBreaches.Net and RuntimeWire (the new figures themselves rest on the DIVD/Merlon report alone).

**Update (25 November 2026) — DIVD publishes the full forensic report.** DIVD published *"Full disclosure, especially when it is us,"* releasing the final forensic report (Project Fazant, v1.5, dated 24 November) prepared by Merlon Security together with DIVD members. **All figures in this paragraph come from that report alone**; independent coverage (RuntimeWire, 29 November) repeats them rather than verifying them. **Timeline:** the attacker first probed DIVD's perimeter on **21 September 2026 at 07:40 UTC**, stole a Zammad administrator's session cookie 1.3 seconds after that administrator logged in (18:53 UTC), gained code execution on the internet-facing **Zammad** CSIRT ticketing server at 19:27 UTC, and was contained when the network was isolated at **23:24 UTC on 22 September** — a foothold the report puts at **around 26 hours**. **Entry:** two Zammad zero-days, now **CVE-2026-102489** (a WebSocket flaw that leaks other users' HTTP headers, enabling session hijack, then code execution via a crafted package and e-mail template) and **CVE-2026-102490** (privilege escalation to root in Zammad's Debian packaging) — the "undisclosed system" of DIVD's September posts. **Activity:** from the Zammad host the attacker sniffed traffic and ran ARP poisoning to inject forged session tokens, gaining administrator access to DIVD's **Confluence** and **Jira**; used stolen IMAP credentials and OAuth tokens to reach the CSIRT mailbox and two shared mailboxes; created a backdoor Zammad account **`artex.ops@divd.nl`**; reconfigured Zammad's Google sign-in to request broader scopes (it captured no tokens); and installed a root systemd unit and two crontabs. It failed to move laterally to any other system. **Exfiltration:** **2,806 files** left through DIVD's reverse proxy, plus about 41,000 Zammad ticket titles via the API; the leaked data included **4,121 e-mail addresses**, 34 phone numbers and 3 home addresses, of which **207** e-mail addresses belonged to DIVD members, along with three TLP:RED and 33 TLP:AMBER internal pages and two older CNA-related e-mail threads (past their 90-day disclosure window). **The AI link:** the report counts **990 self-written Python, Ruby and Bash scripts** (3,259 output files) dropped within the attack window, many fully commented, which it calls practically infeasible for a human in that time, and assesses — in a section titled "Possible Use of the ARTEX Framework" — that the attacker **likely** used the open-source agentic framework **ARTEX**, based on the `artex.ops` account, "artex"-tagged markers in logs and files, and ARTEX's numeric "intent" file naming. This is an assessment, not a confirmed attribution, and DIVD does not identify the attacker.

**Update (2026-12-03).** Correction: this record previously graded the breach `severity: medium` with `type: [WEAPON]`; it now grades it `severity: high` with `type: [WEAPON, EXFIL]`. Evidence: the DIVD/Merlon final forensic report published on 25 November 2026 confirms exfiltration of 2,806 files (4,121 e-mail addresses, 207 of them members') and root plus Jira/Confluence administrator access. The record's `date` stays at 2026-09-25 so that the archive ID remains stable; the report dates the intrusion itself to 21-22 September 2026.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | DIVD CSIRT — "It was a matter of when, not if…" | <https://csirt.divd.nl/2026/09/24/when-not-if/> |
| 2 | BleepingComputer | <https://www.bleepingcomputer.com/news/security/automated-ai-agent-used-to-breach-cybersecurity-nonprofit-divd/> |
| 3 | DataBreaches.Net | <https://databreaches.net/2026/09/25/divd-dutch-institute-for-vulnerability-disclosure-investigating-agentic-ai-powered-attack/> |
| 4 | DIVD CSIRT — "Full disclosure, especially when it is us" (final forensic report, 25 November 2026) | <https://csirt.divd.nl/2026/11/25/full-disclosure-our-hack/> |
| 5 | RuntimeWire | <https://runtimewire.com/article/divd-forensic-report-shows-ai-agent-stole-an-admin-session-in-1-3-seconds> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-09-25` (raw: DIVD CSIRT 2026-09-24 / confirmed 2026-09-25 / update 2026-09-28 / BleepingComputer 2026-09-29; intrusion 2026-09-21 to 2026-09-22 per the final forensic report of 2026-11-25, precision `day`) |
| Kind | Incident `incident` |
| Type | [`WEAPON`](../../taxonomy/types.md#weapon) [`EXFIL`](../../taxonomy/types.md#exfil) |
| Severity | **High** `high` |
| Confidence | **A** — the affected party's own disclosure and final forensic report plus independent reporting |
| Real harm | Yes — a confirmed unauthorized intrusion with exfiltration of 2,806 files (4,121 e-mail addresses), reported to the regulator and police |
| AI involvement | Confirmed `confirmed` |
| Region | [EU](../../regions/eu.md) — Netherlands |
| Archive ID | `2026-09-25-divd-agentic-ai-breach` |

<sub>**Why this classification:** a human-directed intrusion whose post-exploitation was carried out by an autonomous AI agent (`WEAPON`), with confirmed data exfiltration (`EXFIL`). `real_harm: true` because an organisation's network was actually breached, data left it, and the incident was reported to the Dutch DPA and police. `high` (raised from `medium` on 3 December 2026): the 25 November final forensic report quantifies confirmed damage of limited scope — root on one server, administrator access to Jira and Confluence, 2,806 files and 4,121 e-mail addresses exfiltrated — at a single organisation, so not `critical`. Dated to the confirmed intrusion / first public disclosure (24–25 September); the widely-read BleepingComputer write-up is 29 September. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Offensive AI capability evolution (WEAPON)](../../topics/offensive-ai.md)

**Related records:**

- `2026-09-25` [JadePuffer/Storm-3168: an agentic actor deletes an Azure tenant's storage](2026-09-25-jadepuffer-storm3168-azure-destruction.md)<br>  <sub>The same week — another autonomous agent running post-exploitation against a real target</sub>
- `2026-07-01` [Taiwan's nuclear safety commission and other agencies breached by an agent swarm](../2026-07/2026-07-01-taiwan-government-agent-swarm.md)<br>  <sub>Near-autonomous agent intrusion of a real organisation, with a Hermes/OpenClaw stack</sub>
- `2026-09-22` [CARBONATO: a Docker botnet installs Hermes Agent and loots AI API keys](2026-09-22-carbonato-docker-hermes-agent-botnet.md)<br>  <sub>Agent installed on the victim as the post-exploitation brain</sub>
- `2026-10-06` [An open-source agentic pen-test tool (ARTEX) is tied to breaches at seven South Korean banks](../2026-10/2026-10-06-artex-ai-south-korea-banks.md)<br>  <sub>The ARTEX framework that DIVD's final report says the attacker likely used</sub>

---

[← 2026-09 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-09/2026-09-25-divd-agentic-ai-breach.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
