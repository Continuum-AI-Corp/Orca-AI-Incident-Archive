---
id: 2026-12-15-unit42-inception-com-extortion-artex
title: "Unit 42 ties ARTEX to Inception, a Com-affiliated extortion brand: the agentic framework was used to obtain data that Inception then used to extort at least one victim"
title_zh: "Unit 42 将 ARTEX 与 Com 关联的勒索品牌 Inception 挂钩：该 agentic 框架被用来获取数据，Inception 随后用这些数据勒索了至少一名受害者"
title_ja: "Unit 42、ARTEXをCom系の恐喝ブランドInceptionと関連付け　エージェント型フレームワークで取得されたデータが少なくとも1件の恐喝に使われた"
title_ko: "Unit 42, ARTEX를 Com 계열 갈취 브랜드 Inception과 연결… 에이전트형 프레임워크로 확보한 데이터가 최소 한 피해자 갈취에 쓰여"
title_de: "Unit 42 verknüpft ARTEX mit Inception, einer Com-nahen Erpressermarke: Mit dem agentischen Framework erbeutete Daten nutzte Inception, um mindestens ein Opfer zu erpressen"
title_fr: "Unit 42 relie ARTEX à Inception, une marque d'extorsion liée à la Com : le cadre agentique a servi à obtenir des données ensuite utilisées par Inception pour extorquer au moins une victime"
title_es: "Unit 42 vincula ARTEX con Inception, una marca de extorsión afiliada a la Com: el marco agéntico sirvió para obtener datos que Inception usó después para extorsionar al menos a una víctima"
date: 2026-12-15
date_raw: "2026-12-15 (date of the Unit 42 timely threat intel note; the incident's own date is not given; CyberScoop interview published 2026-12-16, The Register interview 2026-12-17)"
date_precision: day

kind: incident
type: [WEAPON, EXFIL]
severity: high
confidence: B
real_harm: true
ai_involvement: confirmed

region: [GLOBAL]

summary: |
  **On 15 December 2026 Palo Alto Networks' Unit 42 published a threat note tying use of the ARTEX agentic offensive framework to Inception (tracked as CL-CRI-1331), a Com-affiliated data-extortion brand that normally gets in through voice phishing and phishing kits that copy a victim's login portal.** In an Inception extortion incident Unit 42 investigated, the actor enumerated the victim's infrastructure with ARTEX's api-recon skill; the source IP address briefly exposed an ARTEX console on port 8787, and the attackers left behind directories named i####, a temporary email address with an artex<n>@ prefix, and task files. Unit 42 researcher Matt Brady told The Register that in at least one investigation Unit 42 confirmed ARTEX was used to obtain data that Inception then used to extort at least one victim, and that the campaign likely reached organisations in healthcare, manufacturing, technology and retail. Unit 42 cannot say whether Inception's own members ran ARTEX or bought access from an ARTEX operator, as from an initial access broker. Brady calls it the first link Unit 42 has seen between an agentic offensive framework and a Com-affiliated actor. The extorted victim is not named.

summary_zh: |
  **2026 年 12 月 15 日，Palo Alto Networks 旗下 Unit 42 发布威胁简报，把 ARTEX agentic 攻击框架的使用与 Inception（追踪编号 CL-CRI-1331）挂钩。Inception 是与 Com 关联的数据勒索品牌，通常靠语音钓鱼和仿冒受害者登录门户的钓鱼工具包进入目标。** 在 Unit 42 调查的一起 Inception 勒索事件中，攻击者用 ARTEX 的 api-recon 技能枚举了受害者的基础设施；攻击来源 IP 曾短暂暴露一个开在 8787 端口的 ARTEX 控制台，攻击者还留下了以 i#### 命名的目录、带 artex<n>@ 前缀的临时邮箱和任务文件。Unit 42 研究员 Matt Brady 对 The Register 表示，至少在一次调查中，Unit 42 确认 ARTEX 被用来获取数据，Inception 随后用这些数据勒索了至少一名受害者；他还说这场攻击很可能波及医疗、制造、科技和零售行业的机构。Unit 42 无法判断是 Inception 自己的成员在运行 ARTEX，还是像找初始访问经纪人那样从 ARTEX 操作者手里买来访问权限。Brady 称，这是 Unit 42 首次看到 agentic 攻击框架与 Com 关联的攻击者之间存在联系。被勒索的受害者未被披露。

summary_ja: |
  **2026年12月15日、Palo Alto NetworksのUnit 42は脅威ノートを公開し、エージェント型攻撃フレームワークARTEXの使用をInception（追跡名CL-CRI-1331）と結び付けた。InceptionはComに連なるデータ恐喝ブランドで、通常はボイスフィッシングや被害者のログインポータルを模したフィッシングキットで侵入する。** Unit 42が調査したInceptionの恐喝事案では、攻撃者がARTEXのapi-reconスキルで被害者のインフラを列挙した。送信元IPアドレスでは一時的にポート8787のARTEXコンソールが露出し、攻撃者はi####という名前のディレクトリ、artex<n>@で始まる一時メールアドレス、タスクファイルを残していた。Unit 42の研究者Matt BradyはThe Registerに対し、少なくとも1件の調査でARTEXがデータ取得に使われ、Inceptionがそのデータで少なくとも1人の被害者を恐喝したことを確認したと述べ、攻撃は医療、製造、テクノロジー、小売の組織に及んだ可能性が高いとした。Unit 42は、Inceptionのメンバー自身がARTEXを動かしたのか、初期アクセスブローカーのようにARTEXの運用者からアクセスを買ったのかは判断できないとしている。Bradyは、エージェント型攻撃フレームワークとCom系の攻撃者の結び付きをUnit 42が確認したのは初めてだと述べた。恐喝された被害者の名前は明らかにされていない。

summary_ko: |
  **2026년 12월 15일 Palo Alto Networks의 Unit 42는 위협 노트를 공개하고, 에이전트형 공격 프레임워크 ARTEX의 사용을 Inception(추적명 CL-CRI-1331)과 연결했다. Inception은 Com 계열 데이터 갈취 브랜드로, 보통 보이스피싱과 피해자의 로그인 포털을 흉내 낸 피싱 키트로 침투한다.** Unit 42가 조사한 Inception 갈취 사건에서 공격자는 ARTEX의 api-recon 스킬로 피해자의 인프라를 열거했다. 공격 출발지 IP 주소에서는 포트 8787의 ARTEX 콘솔이 잠시 노출됐고, 공격자는 i####라는 이름의 디렉터리, artex<n>@ 접두사가 붙은 임시 이메일 주소, 작업 파일을 남겼다. Unit 42 연구원 Matt Brady는 The Register에 최소 한 건의 조사에서 ARTEX가 데이터 확보에 쓰였고 Inception이 그 데이터로 최소 한 피해자를 갈취했음을 확인했다고 밝혔으며, 이번 공격이 의료, 제조, 기술, 소매 분야 조직으로 번졌을 가능성이 높다고 했다. Unit 42는 Inception 구성원이 직접 ARTEX를 운용했는지, 아니면 초기 접근 브로커에게서처럼 ARTEX 운용자에게서 접근 권한을 샀는지는 판단할 수 없다고 했다. Brady는 에이전트형 공격 프레임워크와 Com 계열 행위자 사이의 연결을 Unit 42가 확인한 것은 처음이라고 말했다. 갈취당한 피해자의 이름은 공개되지 않았다.

summary_de: |
  **Am 15. Dezember 2026 veröffentlichte Unit 42 von Palo Alto Networks eine Bedrohungsnotiz, die den Einsatz des agentischen Angriffs-Frameworks ARTEX mit Inception (geführt als CL-CRI-1331) verknüpft, einer Com-nahen Datenerpressermarke, die sonst über Voice-Phishing und Phishing-Kits eindringt, die die Login-Portale der Opfer nachbauen.** In einem von Unit 42 untersuchten Inception-Erpressungsfall zählte der Angreifer die Infrastruktur des Opfers mit dem ARTEX-Skill api-recon auf; die Quell-IP-Adresse legte kurzzeitig eine ARTEX-Konsole auf Port 8787 offen, und die Angreifer hinterließen Verzeichnisse namens i####, eine temporäre E-Mail-Adresse mit dem Präfix artex<n>@ und Task-Dateien. Unit-42-Forscher Matt Brady sagte The Register, Unit 42 habe in mindestens einer Untersuchung bestätigt, dass ARTEX genutzt wurde, um Daten zu beschaffen, mit denen Inception anschließend mindestens ein Opfer erpresste; die Kampagne habe wahrscheinlich Organisationen aus Gesundheitswesen, Fertigung, Technologie und Handel erreicht. Unit 42 kann nicht sagen, ob Inceptions eigene Mitglieder ARTEX betrieben oder Zugang von einem ARTEX-Betreiber kauften, wie von einem Initial Access Broker. Brady nennt es die erste Verbindung zwischen einem agentischen Angriffs-Framework und einem Com-nahen Akteur, die Unit 42 gesehen hat. Das erpresste Opfer wird nicht genannt.

summary_fr: |
  **Le 15 décembre 2026, Unit 42 de Palo Alto Networks a publié une note de menace reliant l'usage du cadre offensif agentique ARTEX à Inception (suivi sous le nom CL-CRI-1331), une marque d'extorsion de données liée à la Com, qui entre d'ordinaire par hameçonnage vocal et par des kits de phishing copiant le portail de connexion des victimes.** Dans un incident d'extorsion d'Inception sur lequel Unit 42 a enquêté, l'acteur a énuméré l'infrastructure de la victime avec la compétence api-recon d'ARTEX ; l'adresse IP source a brièvement exposé une console ARTEX sur le port 8787, et les attaquants ont laissé des répertoires nommés i####, une adresse e-mail temporaire au préfixe artex<n>@ et des fichiers de tâches. Le chercheur d'Unit 42 Matt Brady a déclaré à The Register qu'au moins une enquête avait confirmé l'usage d'ARTEX pour obtenir des données ensuite utilisées par Inception pour extorquer au moins une victime, et que la campagne avait probablement touché des organisations de la santé, de l'industrie, de la technologie et du commerce. Unit 42 ne peut pas dire si des membres d'Inception ont eux-mêmes utilisé ARTEX ou s'ils ont acheté un accès à un opérateur d'ARTEX, comme auprès d'un courtier d'accès initial. Brady parle du premier lien observé par Unit 42 entre un cadre offensif agentique et un acteur lié à la Com. La victime extorquée n'est pas nommée.

summary_es: |
  **El 15 de diciembre de 2026, Unit 42 de Palo Alto Networks publicó una nota de amenazas que vincula el uso del marco ofensivo agéntico ARTEX con Inception (rastreado como CL-CRI-1331), una marca de extorsión de datos afiliada a la Com que normalmente entra mediante phishing por voz y kits de phishing que copian el portal de inicio de sesión de la víctima.** En un incidente de extorsión de Inception que investigó Unit 42, el actor enumeró la infraestructura de la víctima con la habilidad api-recon de ARTEX; la dirección IP de origen expuso brevemente una consola de ARTEX en el puerto 8787, y los atacantes dejaron directorios llamados i####, una dirección de correo temporal con el prefijo artex<n>@ y archivos de tareas. El investigador de Unit 42 Matt Brady dijo a The Register que en al menos una investigación Unit 42 confirmó que ARTEX se usó para obtener datos que Inception empleó después para extorsionar al menos a una víctima, y que la campaña probablemente alcanzó a organizaciones de salud, manufactura, tecnología y comercio minorista. Unit 42 no puede decir si miembros de Inception operaron ARTEX ellos mismos o compraron el acceso a un operador de ARTEX, como a un intermediario de acceso inicial. Brady lo califica como el primer vínculo que Unit 42 ha visto entre un marco ofensivo agéntico y un actor afiliado a la Com. La víctima extorsionada no se nombra.

sources:
  - url: https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-15-ARTEX-use-in-CL-CRI-1331-activity.txt
    label: "Unit 42 timely threat intel: ARTEX Agentic Offensive Framework (AOF) Use Tied to CL-CRI-1331 (Inception Extortion Brand), by Reese Lewis and Matt Brady (2026-12-15)"
  - url: https://cyberscoop.com/unit-42-com-extortion-group-inception-artex-ai-framework/
    label: "CyberScoop: Com-linked extortion group shows signs of using ARTEX (2026-12-16; interview with Matt Brady)"
  - url: https://www.theregister.com/cyber-crime/2026/12/17/inception-joins-the-artex-hacking-party/5317534
    label: "The Register: Inception joins the ARTEX hacking party (2026-12-17; interview with Matt Brady)"
  - url: https://thehackernews.com/2026/12/threatsday-18-second-account-hijack-ai.html
    label: "The Hacker News: ThreatsDay bulletin (2026-12-18)"
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.44"
---

# Unit 42 ties ARTEX to Inception, a Com-affiliated extortion brand: the agentic framework was used to obtain data that Inception then used to extort at least one victim

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: B](https://img.shields.io/badge/confidence-B-2359A8?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

## Summary

**On 15 December 2026 Palo Alto Networks' Unit 42 published a threat note tying use of the ARTEX agentic offensive framework to Inception (tracked as CL-CRI-1331), a Com-affiliated data-extortion brand that normally gets in through voice phishing and phishing kits that copy a victim's login portal.** In an Inception extortion incident Unit 42 investigated, the actor enumerated the victim's infrastructure with ARTEX's api-recon skill; the source IP address briefly exposed an ARTEX console on port 8787, and the attackers left behind directories named i####, a temporary email address with an artex<n>@ prefix, and task files. Unit 42 researcher Matt Brady told The Register that in at least one investigation Unit 42 confirmed ARTEX was used to obtain data that Inception then used to extort at least one victim, and that the campaign likely reached organisations in healthcare, manufacturing, technology and retail. Unit 42 cannot say whether Inception's own members ran ARTEX or bought access from an ARTEX operator, as from an initial access broker. Brady calls it the first link Unit 42 has seen between an agentic offensive framework and a Com-affiliated actor. The extorted victim is not named.

## Attack chain

```mermaid
flowchart LR
    A["Inception (CL-CRI-1331), a Com-affiliated<br/>extortion brand that usually gets in<br/>by vishing and login-portal phish kits"]:::entry
    B["ARTEX api-recon skill enumerates the<br/>victim's infrastructure; the source IP<br/>briefly exposes an ARTEX console on 8787"]:::step
    C["Data obtained with ARTEX, by Inception<br/>itself or by an ARTEX operator<br/>selling access (unresolved)"]:::step
    D["Data posted to Inception's leak site<br/>and used to extort at least one victim;<br/>wider targeting across four industries"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**The note.** Unit 42's timely threat intel note of 15 December, by Reese Lewis and Matt Brady, says Unit 42 is tracking Inception (CL-CRI-1331) as "a Com-affiliated extortion brand" and that attackers behind Com-affiliated clusters "typically gain initial access through vishing and phish kits tailored to victim login portals". It says the group behind CL-CRI-1331, "or threat actors working with this group, represents a change in the standard playbook and introduces the possibility that defenders who see ARTEX in their environment could be dealing with a Com-affiliated extortion actor".

**The evidence.** In the Inception extortion incident Unit 42 investigated, "a threat actor enumerated infrastructure with the api-recon skill". "The source IP address briefly exposed an ARTEX console on port 8787", and the attackers "inadvertently exposed evidence of ARTEX, including directories preceded by i####, a temporary email with an artex<n>@ prefix, and task files". The note lists four user-agent strings as ARTEX-related indicators: `Mozilla/5.0 (spa-api-recon)`, `Mozilla/5.0 (spa-api-recon spider)`, `Mozilla/5.0 (artex-recon)` and `python-requests/2.34.2`. It adds that the initial investigation "revealed more widespread targeting of organizations operating in the healthcare, manufacturing, high technology, and retail industries".

**The harm.** Brady told The Register that Unit 42 made the connection from stolen data posted to Inception's data leak site and also shared with the victim organisation, with artifacts including user-agent strings matching ARTEX use. "In at least one investigation, we were able to confirm that ARTEX was used to obtain data that was ultimately leveraged by Inception to extort at least one victim." CyberScoop reports that Unit 42 says new tranches of data were likely obtained using ARTEX, and its subheading describes the finding as held with "moderate to high confidence"; that phrase does not appear in the note itself.

**Who ran ARTEX.** Unit 42 does not know. Brady told The Register: "Either the attackers associated with Inception are now leveraging agentic offensive frameworks like ARTEX to establish initial access and automate more of their attacker lifecycle than they ever have before, or they're partnering with other operators of ARTEX - I'm not aware of that occurring before." The second possibility would resemble an initial access broker arrangement. The investigation is ongoing, and Unit 42 does not yet know whether the intruders got in through a fake help-desk call, as the group usually does, or used the framework to find and exploit vulnerabilities. Brady told CyberScoop that Inception has not abandoned its usual method: "We continue to observe Com-affiliated threat actors such as Inception create phishing sites that mimic corporate login pages as a mechanism to steal user credentials for initial access."

**The group.** CyberScoop reports that Inception surfaced in November and posted a list of initial victims that included AMD, Cigna Healthcare, Paychex and Henry Schein; those are the group's own claims, and none of them is tied to ARTEX in the sources. The Register notes that some researchers theorise Inception is a rebrand of ShinyHunters, or includes former members of that gang. The Com is a loose network of online groups whose members engage in hacking, swatting, extortion and violence.

**"First".** Brady told CyberScoop: "This is the first time we've seen a connection between an agentic offensive framework (AOF) like ARTEX and Com-affiliated threat actors such as Inception." The Hacker News repeats that it marks the first time actors affiliated with the collective have used such a tool. This is the first record in this archive about Inception or a Com-affiliated group.

**What is not known.** Who the extorted victim is; when the intrusion happened; how the attackers got in; whether Inception's members ran ARTEX or bought the access or data; and which other organisations in the four named industries were hit.

**How it is graded.** `incident`: Unit 42 investigated a real extortion case and says ARTEX was used to obtain the data used to extort the victim. `WEAPON` because an agentic offensive framework was used against the victim's infrastructure; `EXFIL` because data left the victim and was posted to a leak site. `high`: confirmed extortion of at least one organisation with wider targeting reported, but only one victim confirmed and none named. `confidence: B`: a security vendor's research note with checkable indicators, reported independently by CyberScoop and The Register, each with its own interview of the researcher; there is no victim disclosure. `ai_involvement: confirmed`: Unit 42 found ARTEX console, skill and user-agent artifacts in the incident; what remains unresolved is who operated it, not whether it was used.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | Unit 42 timely threat intel: ARTEX Agentic Offensive Framework (AOF) Use Tied to CL-CRI-1331 (Inception Extortion Brand), by Reese Lewis and Matt Brady (2026-12-15) | <https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-15-ARTEX-use-in-CL-CRI-1331-activity.txt> |
| 2 | CyberScoop: Com-linked extortion group shows signs of using ARTEX (2026-12-16; interview with Matt Brady) | <https://cyberscoop.com/unit-42-com-extortion-group-inception-artex-ai-framework/> |
| 3 | The Register: Inception joins the ARTEX hacking party (2026-12-17; interview with Matt Brady) | <https://www.theregister.com/cyber-crime/2026/12/17/inception-joins-the-artex-hacking-party/5317534> |
| 4 | The Hacker News: ThreatsDay bulletin (2026-12-18) | <https://thehackernews.com/2026/12/threatsday-18-second-account-hijack-ai.html> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-12-15` (raw: 2026-12-15 (date of the Unit 42 timely threat intel note; the incident's own date is not given; CyberScoop interview published 2026-12-16, The Register interview 2026-12-17), precision `day`) |
| Kind | Real incident `incident` |
| Type | [`WEAPON`](../../taxonomy/types.md#weapon) [`EXFIL`](../../taxonomy/types.md#exfil) |
| Severity | **High** `high` |
| Confidence | **B** — Unit 42's research note with indicators; CyberScoop and The Register each interviewed the researcher; no victim disclosure |
| Real harm | Yes — Unit 42 confirmed ARTEX was used to obtain data that Inception used to extort at least one victim |
| AI involvement | Confirmed `confirmed` — ARTEX api-recon skill, an exposed ARTEX console and ARTEX user-agent strings found in the incident; who operated it is unresolved |
| Region | [Global](../../regions/global.md) |
| Archive ID | `2026-12-15-unit42-inception-com-extortion-artex` |

<sub>**Why this classification:** A real extortion case investigated by Unit 42, in which the agentic offensive framework ARTEX was used to obtain the data (`WEAPON`) that was then posted to a leak site and used to extort the victim (`EXFIL`), hence `incident` and `real_harm: true`. `high`: one confirmed extortion victim with wider targeting reported, none named. `confidence: B`: a vendor research note with indicators, independently reported with researcher interviews. Whether Inception ran ARTEX itself or bought access is unresolved and recorded as such. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Offensive AI capability evolution](../../topics/offensive-ai.md)

**Related records:**

- `2026-11-05` ["Hacking on Autopilot": Check Point reconstructs ARTEX cybercrime campaigns from recovered operator consoles](../2026-11/2026-11-05-artex-hacking-on-autopilot-cybercrime.md)<br>  <sub>Earlier evidence of financially motivated crews running ARTEX, also found through exposed consoles</sub>
- `2026-12-03` [Triple Whale says AI agents using the ARTEX framework breached it](2026-12-03-triple-whale-artex-ai-agents-breach.md)<br>  <sub>Another ARTEX intrusion ending in stolen customer data, named by the victim itself</sub>
- `2026-11-27` [College Board says attackers using "sophisticated AI tools" reached its account-creation and CSS Profile systems](../2026-11/2026-11-27-college-board-ai-tools-account-breach.md)<br>  <sub>A data breach that CyberScoop also links to ARTEX use</sub>

---

[← 2026-12 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-12/2026-12-15-unit42-inception-com-extortion-artex.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
