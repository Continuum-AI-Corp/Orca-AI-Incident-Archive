---
id: 2026-12-01-microsoft-cyberstrikeai-isp-linux-intrusion
title: "Microsoft links an ISP Linux intrusion to a CyberStrikeAI console: subscriber records queried within about seven minutes, PHP shells on three peer servers within 13"
title_zh: "Microsoft 将一起 ISP Linux 入侵关联到 CyberStrikeAI 控制台：约 7 分钟开始查询用户记录，13 分钟内在 3 台同级服务器植入 PHP shell"
title_ja: "Microsoft、ISPのLinux侵入をCyberStrikeAIコンソールに関連付け：約7分で加入者記録を照会、13分以内に3台のピアサーバーへPHPシェル"
title_ko: "Microsoft, ISP 리눅스 침입을 CyberStrikeAI 콘솔과 연결: 약 7분 만에 가입자 기록 조회, 13분 안에 동급 서버 3대에 PHP 셸"
title_de: "Microsoft verknüpft einen Linux-Einbruch bei einem ISP mit einer CyberStrikeAI-Konsole: Kundendaten nach rund sieben Minuten abgefragt, PHP-Shells auf drei Nachbarservern binnen 13 Minuten"
title_fr: "Microsoft relie une intrusion Linux chez un FAI à une console CyberStrikeAI : données d'abonnés interrogées en sept minutes environ, webshells PHP sur trois serveurs voisins en 13 minutes"
title_es: "Microsoft vincula una intrusión Linux en un ISP a una consola de CyberStrikeAI: registros de abonados consultados en unos siete minutos y webshells PHP en tres servidores vecinos en 13"
date: 2026-12-01
date_raw: "2026-12-01 (Microsoft Security Blog; intrusion date not disclosed; the C2 console was swapped for ARTEX 'within the past month')"
date_precision: day

kind: incident
type: [WEAPON, CRED, EXFIL]
severity: high
confidence: A
real_harm: true
ai_involvement: confirmed

region: [GLOBAL]

summary: |
  **On 1 December 2026 Microsoft described an intrusion at an unnamed internet service provider in which rapid, adaptive activity across Linux servers was "consistent with AI-assisted orchestration", and linked the operation's infrastructure to an attacker-controlled CyberStrikeAI instance.** Entering through a custom PHP application, the operation read the application's own configuration and credential-decoding routines, reused the recovered database credentials through the application's database helper, and queried subscriber records (names, addresses, phone numbers, account identifiers and equipment network identifiers) about seven minutes after the first recovered command. Within 13 minutes it had used a peer application's upload handler to place PHP shells on three peer servers, and when direct outbound connections failed it turned another peer into an internal relay. Compromised hosts talked to 2[.]26[.]80[.]51; at the time of analysis the web interface there and at internet-money[.]xyz was a CyberStrikeAI console, later replaced by a modified ARTEX rebranded "Hounded". Microsoft says AI capabilities assisted portions of the operation but the evidence does not establish complete autonomy or a continuous end-to-end command-and-control session. It also reports seven similar intrusions that it could not tie to the same console, operator or infrastructure.

summary_zh: |
  **2026 年 12 月 1 日，Microsoft 披露了一起针对某家未具名互联网服务提供商（ISP）的入侵：跨多台 Linux 服务器的快速、自适应活动“与 AI 辅助编排相符”，Microsoft 并将该行动所用基础设施关联到一个由攻击者控制的 CyberStrikeAI 实例。** 行动经一个定制 PHP 应用进入，读取了该应用自身的配置和凭据解码例程，借应用自带的数据库辅助函数复用恢复出的数据库凭据，并在首条可恢复命令后约 7 分钟开始查询用户记录（姓名、地址、电话、账户标识和用户设备的网络标识）。13 分钟内，它借一个同级应用的上传处理程序在 3 台同级服务器上放置了 PHP shell；直接外连失败后，它把另一台同级服务器改成内部中继。被攻陷主机与 2[.]26[.]80[.]51 通信；分析时，该地址及 internet-money[.]xyz 上的 Web 界面是一个 CyberStrikeAI 控制台，后来被换成一个改名为“Hounded”的改版 ARTEX。Microsoft 称 AI 能力辅助了行动的部分环节，但证据不能确立完全自主，也不能确立存在一条连续的端到端命令与控制会话。它还报告了另外 7 起相似入侵，但无法把它们与同一控制台、操作者或基础设施联系起来。

summary_ja: |
  **2026年12月1日、Microsoftは名称非公開のインターネットサービスプロバイダー（ISP）での侵入を公表した。複数のLinuxサーバーにまたがる高速で適応的な活動は「AI支援によるオーケストレーションと整合する」とし、作戦のインフラを攻撃者が管理するCyberStrikeAIインスタンスに関連付けた。** 作戦は独自のPHPアプリケーションから侵入し、アプリ自身の設定と認証情報の復号ルーチンを読み、回収したデータベース認証情報をアプリのデータベースヘルパー経由で再利用して、最初に回収されたコマンドから約7分後に加入者記録（氏名、住所、電話番号、アカウント識別子、加入者機器のネットワーク識別子）を照会した。13分以内に隣接アプリのアップロード処理を使って3台のピアサーバーにPHPシェルを置き、直接の外向き通信が失敗すると別のピアを内部リレーにした。侵害ホストは2[.]26[.]80[.]51と通信しており、分析時にはそこと internet-money[.]xyz のWebインターフェースがCyberStrikeAIコンソールだった。その後「Hounded」と改名した改変版ARTEXに置き換えられた。Microsoftは、AI機能が作戦の一部を支援したと評価する一方、完全な自律性や連続したエンドツーエンドのC2セッションは証拠から確立できないとする。同様の侵入7件も報告したが、同じコンソール、オペレーター、インフラには結び付けられなかった。

summary_ko: |
  **2026년 12월 1일 Microsoft는 이름이 공개되지 않은 인터넷 서비스 제공업체(ISP)에서 발생한 침입을 공개했다. 여러 리눅스 서버에 걸친 빠르고 적응적인 활동이 "AI 지원 오케스트레이션과 부합한다"고 보고, 작전 인프라를 공격자가 통제하는 CyberStrikeAI 인스턴스와 연결했다.** 작전은 맞춤형 PHP 애플리케이션으로 들어와 애플리케이션 자체의 설정과 자격 증명 복호화 루틴을 읽고, 복구한 데이터베이스 자격 증명을 애플리케이션의 데이터베이스 헬퍼로 재사용해, 처음 복구된 명령 후 약 7분 만에 가입자 기록(이름, 주소, 전화번호, 계정 식별자, 가입자 장비의 네트워크 식별자)을 조회했다. 13분 안에 이웃 애플리케이션의 업로드 핸들러로 동급 서버 3대에 PHP 셸을 올렸고, 직접 외부 연결이 실패하자 다른 서버를 내부 중계로 만들었다. 침해 호스트는 2[.]26[.]80[.]51과 통신했으며, 분석 당시 이 주소와 internet-money[.]xyz의 웹 인터페이스는 CyberStrikeAI 콘솔이었고, 이후 "Hounded"로 이름을 바꾼 변형 ARTEX로 교체됐다. Microsoft는 AI 기능이 작전 일부를 도왔다고 평가하지만, 증거로는 완전한 자율성이나 끊김 없는 종단 간 C2 세션을 입증할 수 없다고 한다. 비슷한 침입 7건도 보고했으나 같은 콘솔·운영자·인프라와 연결하지는 못했다.

summary_de: |
  **Am 1. Dezember 2026 beschrieb Microsoft einen Einbruch bei einem nicht genannten Internetdienstanbieter, bei dem schnelle, adaptive Aktivität auf Linux-Servern „mit KI-gestützter Orchestrierung vereinbar" war, und verknüpfte die Infrastruktur der Operation mit einer vom Angreifer kontrollierten CyberStrikeAI-Instanz.** Über eine eigens entwickelte PHP-Anwendung las die Operation deren Konfiguration und Routinen zum Entschlüsseln von Zugangsdaten, nutzte die gewonnenen Datenbank-Zugangsdaten über den Datenbank-Helfer der Anwendung und fragte rund sieben Minuten nach dem ersten rekonstruierten Befehl Kundendatensätze ab (Namen, Adressen, Telefonnummern, Kontokennungen, Netzwerkkennungen der Kundengeräte). Binnen 13 Minuten legte sie über den Upload-Handler einer benachbarten Anwendung PHP-Shells auf drei Nachbarservern ab; als direkte ausgehende Verbindungen scheiterten, machte sie einen weiteren Server zum internen Relay. Kompromittierte Hosts kommunizierten mit 2[.]26[.]80[.]51; zum Analysezeitpunkt war die Weboberfläche dort und unter internet-money[.]xyz eine CyberStrikeAI-Konsole, später ersetzt durch ein in „Hounded" umbenanntes, verändertes ARTEX. Microsoft sagt, KI-Fähigkeiten hätten Teile der Operation unterstützt, die Belege zeigten aber weder vollständige Autonomie noch eine durchgehende End-to-End-C2-Sitzung. Sieben ähnliche Einbrüche konnte Microsoft nicht derselben Konsole, demselben Akteur oder derselben Infrastruktur zuordnen.

summary_fr: |
  **Le 1er décembre 2026, Microsoft a décrit une intrusion chez un fournisseur d'accès à Internet non nommé, où une activité rapide et adaptative sur des serveurs Linux était « cohérente avec une orchestration assistée par IA », et a relié l'infrastructure de l'opération à une instance CyberStrikeAI contrôlée par l'attaquant.** Entrée par une application PHP sur mesure, l'opération a lu la configuration de l'application et ses routines de décodage d'identifiants, réutilisé les identifiants de base de données récupérés via l'assistant de base de données de l'application, et interrogé des enregistrements d'abonnés (noms, adresses, numéros de téléphone, identifiants de compte, identifiants réseau des équipements) environ sept minutes après la première commande récupérée. En 13 minutes, elle avait déposé des webshells PHP sur trois serveurs voisins via le gestionnaire d'upload d'une application voisine, puis, faute de connexions sortantes directes, transformé un autre serveur en relais interne. Les hôtes compromis communiquaient avec 2[.]26[.]80[.]51 ; au moment de l'analyse, l'interface web à cette adresse et sur internet-money[.]xyz était une console CyberStrikeAI, remplacée ensuite par un ARTEX modifié rebaptisé « Hounded ». Microsoft estime que des capacités d'IA ont assisté une partie de l'opération, mais que les preuves n'établissent ni une autonomie complète ni une session de commande et contrôle continue de bout en bout. Il signale aussi sept intrusions similaires qu'il n'a pu relier ni à la même console, ni au même opérateur, ni à la même infrastructure.

summary_es: |
  **El 1 de diciembre de 2026, Microsoft describió una intrusión en un proveedor de servicios de Internet no identificado en la que una actividad rápida y adaptativa en servidores Linux era "coherente con una orquestación asistida por IA", y vinculó la infraestructura de la operación con una instancia de CyberStrikeAI controlada por el atacante.** La operación entró por una aplicación PHP a medida, leyó la configuración de la propia aplicación y sus rutinas para decodificar credenciales, reutilizó las credenciales de base de datos recuperadas a través del asistente de base de datos de la aplicación y consultó registros de abonados (nombres, direcciones, teléfonos, identificadores de cuenta e identificadores de red de los equipos) unos siete minutos después del primer comando recuperado. En 13 minutos había colocado webshells PHP en tres servidores vecinos usando el gestor de subidas de una aplicación vecina y, cuando fallaron las conexiones salientes directas, convirtió otro servidor en relé interno. Los equipos comprometidos se comunicaban con 2[.]26[.]80[.]51; en el momento del análisis, la interfaz web en esa dirección y en internet-money[.]xyz era una consola de CyberStrikeAI, sustituida después por un ARTEX modificado y rebautizado "Hounded". Microsoft afirma que capacidades de IA asistieron partes de la operación, pero que las pruebas no establecen una autonomía completa ni una sesión de mando y control continua de extremo a extremo. También informa de siete intrusiones similares que no pudo vincular a la misma consola, operador ni infraestructura.

sources:
  - url: https://www.microsoft.com/en-us/security/blog/2026/12/01/threat-actors-use-ai-assisted-framework-to-target-linux-systems-cyberstrike/
    label: "Microsoft Security Blog: Threat actors use AI-assisted framework to target Linux systems (2026-12-01)"
  - url: https://www.bleepingcomputer.com/news/security/ai-pentest-tool-used-to-breach-isps-linux-servers-steal-customer-data/
    label: BleepingComputer
  - url: https://www.theregister.com/security/2026/12/02/it-only-took-13-minutes-for-miscreants-with-ai-agents-to-compromise-an-isps-servers/5314087
    label: The Register (2026-12-02)
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.40"
---

# Microsoft links an ISP Linux intrusion to a CyberStrikeAI console: subscriber records queried within about seven minutes, PHP shells on three peer servers within 13

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

## Summary

**On 1 December 2026 Microsoft described an intrusion at an unnamed internet service provider in which rapid, adaptive activity across Linux servers was "consistent with AI-assisted orchestration", and linked the operation's infrastructure to an attacker-controlled CyberStrikeAI instance.** Entering through a custom PHP application, the operation read the application's own configuration and credential-decoding routines, reused the recovered database credentials through the application's database helper, and queried subscriber records (names, addresses, phone numbers, account identifiers and equipment network identifiers) about seven minutes after the first recovered command. Within 13 minutes it had used a peer application's upload handler to place PHP shells on three peer servers, and when direct outbound connections failed it turned another peer into an internal relay. Compromised hosts talked to 2[.]26[.]80[.]51; at the time of analysis the web interface there and at internet-money[.]xyz was a CyberStrikeAI console, later replaced by a modified ARTEX rebranded "Hounded". Microsoft says AI capabilities assisted portions of the operation but the evidence does not establish complete autonomy or a continuous end-to-end command-and-control session. It also reports seven similar intrusions that it could not tie to the same console, operator or infrastructure.

## Attack chain

```mermaid
flowchart LR
    A["Command execution through a custom<br/>PHP application on an ISP Linux server"]:::entry
    B["App config and credential-decoding routines read;<br/>recovered DB credentials reused via the app's own helper"]:::step
    C["~7 min: subscriber records queried<br/>~13 min: PHP shells on three peer servers;<br/>internal relay after egress failed"]:::step
    D["Subscriber data exposed; C2 at 2[.]26[.]80[.]51<br/>was a CyberStrikeAI console (later 'Hounded' ARTEX)"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**What Microsoft reported.** In a Microsoft Security Blog post published on 1 December 2026, Microsoft researchers describe an intrusion at an internet service provider (not named, and its country not given) where activity across Linux systems was "consistent with AI-assisted orchestration". Endpoint telemetry confirms commands, processes, file operations, database queries and specific transport events. The whole observed sequence, from the first recovered console contact to containment, took a few hours, and Microsoft stresses that these timings cover observed activity only, not any preparation before the first event.

**The intrusion.** The operation gained command execution through a custom PHP application. Its first commands established host context, the account, the kernel and PHP restrictions, then focused on the application components that handle database access. It read security configuration, the routines used to decode stored credentials and the database connection settings, then called the application's own database helper with the recovered credentials and ran SQL against a database on another host. About seven minutes after the first recovered command it was querying subscriber records containing telephone numbers, account identifiers, names, addresses, connection locations and network identifiers of subscriber equipment, and joining subscriber, service and device records into compact output. In parallel it inspected a peer application's upload handler and reused that path to place PHP shells on three peer servers within 13 minutes. It staged native executables, revised a database probe on the fly (Microsoft shows an Oracle listener probe whose packet offset changed from 26 to 28 bytes and timeout from 6 to 8 seconds), and, when two peers could not reach an external destination directly, configured a third peer with working connectivity as an internal relay within minutes.

**The CyberStrikeAI link.** Compromised hosts communicated with 2[.]26[.]80[.]51. When Microsoft analysed the incident, the web interface at that address and its associated domain internet-money[.]xyz was a CyberStrikeAI console. Microsoft says this links the operation to a threat-actor-controlled CyberStrikeAI instance, though it does not show how each action was performed or how work was divided between the operator and AI capabilities. Within the past month the operator replaced the console on the same infrastructure with a modified ARTEX rebranded "Hounded"; because ARTEX is used by multiple unrelated actors, Microsoft says that change does not by itself link the operation to earlier ARTEX activity. The Register adds that CyberStrikeAI's open-source version was discontinued and removed from public repositories by its owner, ThreatBook, in late November.

**How much of it was AI.** Microsoft's wording is measured: it "assesses that AI capabilities assisted portions of the operation", but "the evidence does not establish complete autonomy or a continuous end-to-end command-and-control session". It points to the speed of repeated adjustments after failures (accounts, service names, parsers, ports, upload targets, routes) and to a blocked connection being diagnosed and rerouted within minutes as the strongest signs of AI-assisted orchestration, while noting duplicated checks and overlapping relays that the telemetry does not explain. This record therefore treats the AI tooling link as established and the degree of autonomy as open.

**The seven other intrusions.** Microsoft also describes seven intrusions at a government organisation, a retailer, a telecommunications and payments provider, a national rail transport provider, a business school, a university and a shared hosting provider that share a task-ID naming pattern and shell-command patterns with the ISP case. Microsoft assesses that they were likely driven by AI-enabled offensive tooling but could not link them to a known AI console or framework, found no shared infrastructure and could not determine whether a single operator was involved. They are not recorded here as part of this incident.

**What is not known.** The ISP, its country and the number of affected subscribers are not disclosed, and Microsoft does not describe a specific external destination for the subscriber data beyond the operation's own console traffic. Attribution is open.

**How it is graded.** `incident`: Microsoft investigated a real intrusion with endpoint telemetry. `WEAPON`: an attacker deliberately ran the operation from an AI offensive framework console. `CRED`: database credentials recovered from application configuration were reused to reach a database on another host. `EXFIL`: subscriber records were queried and collected through the operation's command channel; the destination beyond that channel is not described. `real_harm: true` because subscriber personal data at a real provider was accessed. `high`, not `critical`: a single unnamed provider with an undisclosed number of subscribers affected, contained within hours. Confidence `A` rests on Microsoft's own investigation, reported independently by BleepingComputer and The Register.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | Microsoft Security Blog: Threat actors use AI-assisted framework to target Linux systems (2026-12-01) | <https://www.microsoft.com/en-us/security/blog/2026/12/01/threat-actors-use-ai-assisted-framework-to-target-linux-systems-cyberstrike/> |
| 2 | BleepingComputer | <https://www.bleepingcomputer.com/news/security/ai-pentest-tool-used-to-breach-isps-linux-servers-steal-customer-data/> |
| 3 | The Register (2026-12-02) | <https://www.theregister.com/security/2026/12/02/it-only-took-13-minutes-for-miscreants-with-ai-agents-to-compromise-an-isps-servers/5314087> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-12-01` (raw: 2026-12-01 (Microsoft Security Blog; intrusion date not disclosed; the C2 console was swapped for ARTEX 'within the past month'), precision `day`) |
| Kind | Real incident `incident` |
| Type | [`WEAPON`](../../taxonomy/types.md#weapon) [`CRED`](../../taxonomy/types.md#cred) [`EXFIL`](../../taxonomy/types.md#exfil) |
| Severity | **High** `high` |
| Confidence | **A** — Microsoft's own investigation with endpoint telemetry and indicators; BleepingComputer and The Register report from it |
| Real harm | Yes — subscriber personal data at a real ISP was queried and collected; the provider and the number of subscribers are not disclosed |
| AI involvement | Confirmed `confirmed` — the C2 infrastructure was a CyberStrikeAI console and Microsoft assesses AI assisted portions of the operation; Microsoft says the evidence does not establish complete autonomy |
| Region | [Global](../../regions/global.md) |
| Archive ID | `2026-12-01-microsoft-cyberstrikeai-isp-linux-intrusion` |

<sub>**Why this classification:** A real intrusion run from an attacker-controlled AI offensive framework console (`WEAPON`), in which recovered database credentials were reused (`CRED`) to query and collect subscriber records (`EXFIL`), hence `incident` and `real_harm: true`. `high`, not `critical`: one unnamed provider, undisclosed scale, contained within hours. `confirmed` AI involvement rests on the infrastructure link to a CyberStrikeAI console plus Microsoft's assessment; how autonomous the activity was is explicitly left open by Microsoft. The seven similar intrusions are not attributed to the same operator and are not counted here. Region `GLOBAL` because the provider's country is not disclosed. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Offensive AI capability evolution](../../topics/offensive-ai.md)

**Related records:**

- `2026-11-02` [CyberStrikeAI in the wild: an LLM-orchestrated intrusion reaches domain admin at education targets in Latin America and Africa](../2026-11/2026-11-02-cyberstrikeai-education-latam-africa.md)<br>  <sub>Kaspersky's earlier forensic case of the same framework used in real intrusions</sub>
- `2026-11-05` ["Hacking on Autopilot": Check Point reconstructs ARTEX cybercrime campaigns from recovered operator consoles](../2026-11/2026-11-05-artex-hacking-on-autopilot-cybercrime.md)<br>  <sub>The framework the operator switched its console to ("Hounded")</sub>
- `2026-11-24` [Switzerland's NCSC confirms its first successful AI-agent cyberattacks, including on critical-infrastructure operators](../2026-11/2026-11-24-swiss-ncsc-first-ai-agent-attacks.md)<br>  <sub>A national CERT naming CyberStrikeAI and ARTEX in confirmed attacks a week earlier</sub>

---

[← 2026-12 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-12/2026-12-01-microsoft-cyberstrikeai-isp-linux-intrusion.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
