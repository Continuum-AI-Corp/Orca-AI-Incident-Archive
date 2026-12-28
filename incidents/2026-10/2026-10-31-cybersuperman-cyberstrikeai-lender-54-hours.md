---
id: 2026-10-31-cybersuperman-cyberstrikeai-lender-54-hours
title: "Group-IB: a CyberStrikeAI agent worked for about 54 hours inside a South American lender and counted 15.6 million records; the operator took samples of customer data, but theft of the full set is not shown"
title_zh: "Group-IB：一个 CyberStrikeAI agent 在一家南美贷款机构内活动约 54 小时，统计出 1,560 万条记录；操作者取走了客户数据样本，但没有证据显示全部数据被盗"
title_ja: "Group-IB：CyberStrikeAIのエージェントが南米の貸金業者の内部で約54時間活動し、1,560万件のレコードを集計　操作者は顧客データのサンプルを持ち出したが、全件が盗まれた証拠はない"
title_ko: "Group-IB: CyberStrikeAI 에이전트가 남미 대출업체 내부에서 약 54시간 활동하며 레코드 1,560만 건을 집계… 운영자가 고객 데이터 표본을 가져갔지만 전체가 탈취됐다는 증거는 없음"
title_de: "Group-IB: Ein CyberStrikeAI-Agent arbeitete rund 54 Stunden im Netz eines südamerikanischen Kreditgebers und zählte 15,6 Millionen Datensätze; der Betreiber nahm Stichproben von Kundendaten mit, ein Diebstahl des gesamten Bestands ist nicht belegt"
title_fr: "Group-IB : un agent CyberStrikeAI a opéré environ 54 heures chez un prêteur sud-américain et dénombré 15,6 millions d'enregistrements ; l'opérateur a pris des échantillons de données clients, mais le vol de l'ensemble n'est pas démontré"
title_es: "Group-IB: un agente de CyberStrikeAI actuó unas 54 horas dentro de una entidad de crédito sudamericana y contó 15,6 millones de registros; el operador se llevó muestras de datos de clientes, pero no consta el robo del conjunto completo"
date: 2026-10-31
date_end: 2026-11-03
date_raw: "2026-10-31→2026-11-03 (agent workspace opens 2026-10-31 19:03 UTC; the exploited service goes offline 2026-11-03 01:10 UTC; two earlier markers in the lender's system on 2026-10-31 at 13:51 and 14:54 by its own clock; published by Group-IB 2026-12-10)"
date_precision: day

kind: incident
type: [WEAPON, EXFIL, CRED]
severity: high
confidence: B
real_harm: true
ai_involvement: confirmed

region: [LATAM]

summary: |
  **From 31 October to 3 November 2026 an AI agent on the CyberStrikeAI framework worked for about 54 hours inside an unnamed South American non-bank lender, according to Group-IB, which recovered the agent's files from the attacker's own open server.** It entered through an unauthenticated flaw in a service that renders PDFs, read its command output back from those PDFs, and wrote 2,192 web-shell templates and about 400 scripts. Using logins found in a container's configuration, it queried 16 of 23 linked database servers and copied 120 login hashes; it also used stolen tokens against the lender's Azure tenant. The 15.6 million records are the agent's own row count, not a proven theft. Group-IB shows less leaving: credit applications with names and national ID numbers, employee records and payment data, which it says the operator pulled. Forbes writes that the agent "stole" 15.6 million records. A person set the agent up and was inside before the session began. Group-IB saw no attempt to move money and names neither the victim nor the AI model. The account of the intrusion rests on Group-IB alone.

summary_zh: |
  **据 Group-IB 称，2026 年 10 月 31 日至 11 月 3 日，一个运行在 CyberStrikeAI 框架上的 AI agent 在一家未具名的南美非银行贷款机构内活动了约 54 小时；Group-IB 从攻击者自己对外开放的服务器上恢复了该 agent 的文件。** 它利用一个 PDF 渲染服务中无需认证的漏洞进入，从生成的 PDF 中读回命令输出，并编写了 2,192 个 web shell 模板和约 400 个脚本。它用在容器配置中找到的登录凭据查询了 23 台链接数据库服务器中的 16 台，复制了 120 个登录哈希，还用窃得的令牌访问该机构的 Azure 租户。1,560 万条记录是 agent 自己统计的行数，并非已证实的失窃。Group-IB 能证明流出的数据要少得多：含姓名和国民身份证号的信贷申请、员工记录和付款数据，并称这些由操作者取走。Forbes 则写道，agent“偷走”了 1,560 万条记录。agent 由人搭建，此人在会话开始之前就已进入系统。Group-IB 没有看到转移资金的企图，也没有公布受害方和所用 AI 模型的名称。关于这次入侵的说法只有 Group-IB 一个来源。

summary_ja: |
  **Group-IBによると、2026年10月31日から11月3日にかけて、CyberStrikeAIフレームワーク上のAIエージェントが、社名非公表の南米のノンバンク貸金業者の内部で約54時間活動した。同社は、攻撃者自身の公開状態のサーバーからエージェントのファイルを回収した。** エージェントはPDFを生成するサービスの認証不要の欠陥から侵入し、生成されたPDFからコマンドの出力を読み戻し、2,192個のWebシェル用テンプレートと約400本のスクリプトを書いた。コンテナの設定にあったログイン情報を使い、リンクされたデータベースサーバー23台のうち16台に問い合わせ、120件のログインハッシュをコピーした。盗んだトークンで同社のAzureテナントにもアクセスした。1,560万件というレコード数はエージェント自身が数えた行数であり、証明された窃取ではない。Group-IBが流出を示しているのはそれより少なく、氏名と国民ID番号を含む与信申込書、従業員記録、支払データで、操作者が取り出したとしている。Forbesは、エージェントが1,560万件を「盗んだ」と書いている。エージェントを設置したのは人間で、セッション開始前から内部に入っていた。Group-IBは資金を動かそうとする試みを確認しておらず、被害企業もAIモデルも明らかにしていない。侵入に関する説明はGroup-IBだけに基づく。

summary_ko: |
  **Group-IB에 따르면 2026년 10월 31일부터 11월 3일까지 CyberStrikeAI 프레임워크에서 실행된 AI 에이전트가 이름이 공개되지 않은 남미 비은행 대출업체 내부에서 약 54시간 활동했다. 이 회사는 공격자가 열어 둔 서버에서 에이전트의 파일을 회수했다.** 에이전트는 PDF를 생성하는 서비스의 인증 없는 취약점으로 침입해, 생성된 PDF에서 명령 출력을 다시 읽었고, 웹 셸 템플릿 2,192개와 스크립트 약 400개를 작성했다. 컨테이너 설정에서 찾은 로그인 정보로 연결된 데이터베이스 서버 23대 중 16대를 조회하고 로그인 해시 120개를 복사했으며, 훔친 토큰으로 업체의 Azure 테넌트에도 접근했다. 1,560만 건은 에이전트가 스스로 센 행 수이며, 입증된 탈취가 아니다. Group-IB가 유출을 보여 주는 것은 그보다 적다. 이름과 국민 식별번호가 담긴 대출 신청서, 직원 기록, 결제 데이터이며, 운영자가 가져갔다고 한다. Forbes는 에이전트가 1,560만 건을 "훔쳤다"고 썼다. 에이전트를 설치한 것은 사람이고, 세션이 시작되기 전에 이미 내부에 들어와 있었다. Group-IB는 자금을 옮기려는 시도를 보지 못했으며, 피해 업체도 AI 모델도 공개하지 않았다. 침입에 대한 설명은 Group-IB에만 근거한다.

summary_de: |
  **Vom 31. Oktober bis 3. November 2026 arbeitete laut Group-IB ein KI-Agent auf Basis des Frameworks CyberStrikeAI rund 54 Stunden im Netz eines ungenannten südamerikanischen Nichtbanken-Kreditgebers; Group-IB stellte die Dateien des Agenten vom offenen Server des Angreifers sicher.** Er drang über eine ohne Anmeldung ausnutzbare Lücke in einem PDF-Rendering-Dienst ein, las die Ausgabe seiner Befehle aus den erzeugten PDFs zurück und schrieb 2.192 Webshell-Vorlagen und rund 400 Skripte. Mit Zugangsdaten aus der Konfiguration eines Containers fragte er 16 von 23 verknüpften Datenbankservern ab und kopierte 120 Login-Hashes; mit gestohlenen Tokens griff er auch auf den Azure-Tenant des Unternehmens zu. Die 15,6 Millionen Datensätze sind die eigene Zeilenzählung des Agenten, kein nachgewiesener Diebstahl. Belegt ist der Abfluss kleinerer Mengen: Kreditanträge mit Namen und nationalen Ausweisnummern, Mitarbeiterdaten und Zahlungsdaten, die laut Group-IB der Betreiber zog. Forbes schreibt, der Agent habe 15,6 Millionen Datensätze „gestohlen“. Ein Mensch richtete den Agenten ein und war schon vor Beginn der Sitzung im System. Group-IB sah keinen Versuch, Geld zu bewegen, und nennt weder das Opfer noch das KI-Modell. Die Darstellung des Einbruchs stützt sich allein auf Group-IB.

summary_fr: |
  **Du 31 octobre au 3 novembre 2026, un agent IA fondé sur le framework CyberStrikeAI a opéré environ 54 heures chez un prêteur non bancaire sud-américain dont le nom n'est pas divulgué, selon Group-IB, qui a récupéré les fichiers de l'agent sur le serveur de l'attaquant, resté ouvert.** Il est entré par une faille exploitable sans authentification dans un service de rendu de PDF, a relu la sortie de ses commandes dans ces PDF et a écrit 2 192 modèles de web shell et environ 400 scripts. Avec des identifiants trouvés dans la configuration d'un conteneur, il a interrogé 16 des 23 serveurs de bases de données liés et copié 120 empreintes de mots de passe ; il a aussi utilisé des jetons volés contre le tenant Azure du prêteur. Les 15,6 millions d'enregistrements sont le décompte de lignes de l'agent lui-même, pas un vol prouvé. Ce que Group-IB montre comme sorti est plus limité : des demandes de crédit avec noms et numéros d'identité nationaux, des dossiers d'employés et des données de paiement, extraits selon elle par l'opérateur. Forbes écrit que l'agent a « volé » 15,6 millions d'enregistrements. Un humain a mis l'agent en place et était déjà dans le système avant le début de la session. Group-IB n'a vu aucune tentative de déplacer de l'argent et ne nomme ni la victime ni le modèle d'IA. Le récit de l'intrusion repose sur la seule Group-IB.

summary_es: |
  **Del 31 de octubre al 3 de noviembre de 2026, un agente de IA basado en el framework CyberStrikeAI actuó durante unas 54 horas dentro de una entidad de crédito no bancaria sudamericana cuyo nombre no se ha revelado, según Group-IB, que recuperó los archivos del agente del propio servidor abierto del atacante.** Entró por un fallo explotable sin autenticación en un servicio que genera PDF, leyó la salida de sus comandos en esos PDF y escribió 2.192 plantillas de web shell y unos 400 scripts. Con credenciales halladas en la configuración de un contenedor consultó 16 de 23 servidores de bases de datos vinculados y copió 120 hashes de inicio de sesión; también usó tokens robados contra el tenant de Azure de la entidad. Los 15,6 millones de registros son el recuento de filas del propio agente, no un robo demostrado. Lo que Group-IB sí muestra que salió es menor: solicitudes de crédito con nombres y números de identidad nacional, fichas de empleados y datos de pagos, que según la empresa extrajo el operador. Forbes escribe que el agente «robó» 15,6 millones de registros. Una persona configuró el agente y ya estaba dentro antes de que empezara la sesión. Group-IB no vio ningún intento de mover dinero y no nombra ni a la víctima ni el modelo de IA. El relato de la intrusión se apoya solo en Group-IB.

sources:
  - url: https://www.group-ib.com/blog/cybersuperman-ai-agent/
    label: "Group-IB: CyberSuperMan's Intrusion: How an AI Agent Targeted Micro-Lending Platforms (2026-12-10)"
  - url: https://www.group-ib.com/media-center/press-releases/ai-agent-financial-data-breach/
    label: "Group-IB press release: logs of an AI agent that spent 54 hours inside a financial company, reaching 15.6 million records (2026-12-10)"
  - url: https://www.group-ib.com/blog/trusted-access-financial-theft/
    label: "Group-IB: The Last of Trust: How Attackers Turn Trusted Access Into Stolen Money (2026-12-11)"
  - url: https://www.forbes.com/sites/thomasbrewster/2026/12/10/ai-cyberattacks-using-china-tech/
    label: "Forbes (Thomas Brewster): AI cyberattacks using Chinese-made tools, with an interview with Group-IB's chief executive (2026-12-10, updated 2026-12-12)"
  - url: https://www.foliodefence.com/blog/an-ai-agent-spent-54-hours-inside-a-lender-its-files-show-what-the-human-kept/
    label: "Folio Defence: An AI agent spent 54 hours inside a lender. Its files show what the human kept for itself (2026-12-15)"
disputed: false
landmark: false
scan_month: 2026-10
scan_ref: "SCAN.md §13.46"
---

# Group-IB: a CyberStrikeAI agent worked for about 54 hours inside a South American lender and counted 15.6 million records; the operator took samples of customer data, but theft of the full set is not shown

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: B](https://img.shields.io/badge/confidence-B-2359A8?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square)

## Summary

**From 31 October to 3 November 2026 an AI agent on the CyberStrikeAI framework worked for about 54 hours inside an unnamed South American non-bank lender, according to Group-IB, which recovered the agent's files from the attacker's own open server.** It entered through an unauthenticated flaw in a service that renders PDFs, read its command output back from those PDFs, and wrote 2,192 web-shell templates and about 400 scripts. Using logins found in a container's configuration, it queried 16 of 23 linked database servers and copied 120 login hashes; it also used stolen tokens against the lender's Azure tenant. The 15.6 million records are the agent's own row count, not a proven theft. Group-IB shows less leaving: credit applications with names and national ID numbers, employee records and payment data, which it says the operator pulled. Forbes writes that the agent "stole" 15.6 million records. A person set the agent up and was inside before the session began. Group-IB saw no attempt to move money and names neither the victim nor the AI model. The account of the intrusion rests on Group-IB alone.

## Attack chain

```mermaid
flowchart LR
    A["31 Oct: operator already inside; the agent's<br/>session opens at 19:03 UTC and uses an<br/>unauthenticated PDF-rendering service"]:::entry
    B["Command output is read back from the PDFs;<br/>logins, tokens and hashes are collected;<br/>a tunnel is opened"]:::step
    C["One database login reaches 16 of 23 linked<br/>servers; the agent counts 15.6 million rows<br/>and probes the Azure tenant"]:::step
    D["Samples of customer, employee and payment<br/>data are pulled; service offline 3 Nov 01:10 UTC;<br/>no money movement seen"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**How it is known.** In early November 2026 Group-IB's monitoring flagged servers showing the consoles of the attack frameworks ARTEX and CyberStrikeAI. It copied three open directories from two of them. They held the agent's notes, scripts and output from one CyberStrikeAI conversation, whose first input is timestamped 19:03 UTC on 31 October. Other visitors had already made three full copies of the main directory. Group-IB tracks the operator as CyberSuperMan, a label on the operator's own consoles, and assesses with moderate confidence that this is one financially motivated person or group. The notes are in Chinese; Group-IB draws no conclusion about nationality.

**The way in, and through.** A Kubernetes service turned uploaded Razor templates into PDFs without asking for a login, and such templates can run code. The agent had it run commands and print the output, encoded, on the page. Group-IB recovered 600 of these PDFs. A container's configuration held four valid production database connection strings and a cache password. One of those logins, not an administrator, could query 16 of 23 linked servers. The agent also read 120 login hashes, 11 of which were cracked, broke the shared password of four service accounts, and obtained a certificate in the name of the lender's certificate authority. Several steps failed, including logging in to a domain controller with that certificate and guessing passwords on an IBM gateway.

**What 15.6 million means.** The agent's summary counts rows in eight data sets, among them 7.5 million payments, 4.8 million electronic tax documents and 1.5 million clients. The figures add up to 15,598,805. Group-IB calls them the agent's "own counts" and says "reaching", not stealing, in its press release. In one round the agent noted that it had run only totals and read no row, name or ID number. Forbes, which interviewed Group-IB's chief executive, wrote that "the agent stole 15.6 million financial records"; Group-IB's own text does not say so. A row is also not a person.

**What did leave.** The attacker's server held 15 consumer-credit applications with names, national ID numbers and decisions; a page of one corporate customer's operations; sample employee records with dates of birth and dependants; four promissory-note documents; and a payment output that lists 331,840 transfers and 1,083,076 treasury disbursements with real company names. A copy of one server's Windows password database was also saved. Group-IB does not say how many of the listed payment rows were stored in full.

**Agent and person.** Group-IB's key findings say "an AI agent ran the intrusion end to end"; its FAQ says a person set the agent up, had placed two markers in the lender's system hours before the session, and pulled the samples. Its conclusion has the agent "pulling payment data", so the split is not sharp. The prompts are not published. Folio Defence, which compared the case with others and checked the operator's 17 addresses in public records, thinks the two markers were probably written by software, because their numbering resembles agent task IDs (low to moderate confidence); an agent may then have been at work earlier than the recovered session. It also warns that "everything about the intrusion rests on one vendor's reading".

**The end, and what came after.** The rendering service went offline at 01:10 UTC on 3 November, 54 hours and 7 minutes after the session opened. The technical report does not say who took it down; a Group-IB post of 11 December says "most likely" the company. The operator also prepared a fake WordPress theme update against a Central Asian micro-lender, with no evidence that its web shell ran, and by 10 November a console for sending payments through a South Asian target's gateway. By the console's own note the gateway credentials were still missing. Group-IB says only one organisation was confirmed compromised by this operator. Its press release separately counts 54 financial organisations reached by AI-driven intrusions between August and early December; that number has nothing to do with the 54 hours.

**Compared with other CyberStrikeAI records.** Kaspersky's education-sector case had a person make the first breach and the agent take over afterwards. Microsoft's internet-provider case linked an intrusion to a CyberStrikeAI console, but said the evidence did not establish complete autonomy. Here the agent's own notes and scripts survive for the whole session. Group-IB does not treat shared tools as a link between attackers and does not merge this operator with any other publicly named one. Still unknown: the victim, the AI model, how often a person stepped in, how the operator first got in, and whether customers were told.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | Group-IB: CyberSuperMan's Intrusion: How an AI Agent Targeted Micro-Lending Platforms (2026-12-10) | <https://www.group-ib.com/blog/cybersuperman-ai-agent/> |
| 2 | Group-IB press release: logs of an AI agent that spent 54 hours inside a financial company, reaching 15.6 million records (2026-12-10) | <https://www.group-ib.com/media-center/press-releases/ai-agent-financial-data-breach/> |
| 3 | Group-IB: The Last of Trust: How Attackers Turn Trusted Access Into Stolen Money (2026-12-11) | <https://www.group-ib.com/blog/trusted-access-financial-theft/> |
| 4 | Forbes (Thomas Brewster): AI cyberattacks using Chinese-made tools, with an interview with Group-IB's chief executive (2026-12-10, updated 2026-12-12) | <https://www.forbes.com/sites/thomasbrewster/2026/12/10/ai-cyberattacks-using-china-tech/> |
| 5 | Folio Defence: An AI agent spent 54 hours inside a lender. Its files show what the human kept for itself (2026-12-15) | <https://www.foliodefence.com/blog/an-ai-agent-spent-54-hours-inside-a-lender-its-files-show-what-the-human-kept/> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-10-31` → `2026-11-03` (raw: 2026-10-31→2026-11-03 (agent workspace opens 2026-10-31 19:03 UTC; the exploited service goes offline 2026-11-03 01:10 UTC; two earlier markers in the lender's system on 2026-10-31 at 13:51 and 14:54 by its own clock; published by Group-IB 2026-12-10), precision `day`) |
| Kind | Real incident `incident` |
| Type | [`WEAPON`](../../taxonomy/types.md#weapon) · [`EXFIL`](../../taxonomy/types.md#exfil) · [`CRED`](../../taxonomy/types.md#cred) |
| Severity | **High** `high` |
| Confidence | **B** — Group-IB's detailed reconstruction from the attacker's own files, with indicators; Forbes interviewed its chief executive and Folio Defence checked the infrastructure in public records, but nobody else has published on the intrusion itself and the victim is unnamed |
| Real harm | Yes — credit applications with names and national ID numbers, employee records and payment data from a real lender were found on the attacker's server, and login hashes were taken and partly cracked. Theft of all 15.6 million records is not shown, and no loss of money is known |
| AI involvement | Confirmed `confirmed` — Group-IB recovered the notes, scripts and output of a CyberStrikeAI session; a person set it up and took part, and the model is not named |
| Region | [Latin America](../../regions/latam.md) |
| Archive ID | `2026-10-31-cybersuperman-cyberstrikeai-lender-54-hours` |

<sub>**Why this classification:** A real intrusion run largely by an attack agent (`WEAPON`), with customer and employee data on the attacker's server (`EXFIL`) and database logins, tokens and password hashes taken and reused (`CRED`), hence `incident` and `real_harm: true`. `high`, not `critical`: one unnamed company, a proven outflow far below the headline count, and no money moved, in line with the Microsoft and Kaspersky CyberStrikeAI records. `disputed: false`: Forbes's word "stole" goes beyond the source it cites, but no party contests Group-IB's facts. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Offensive AI capability evolution](../../topics/offensive-ai.md)

**Related records:**

- `2026-12-01` [Microsoft links an ISP Linux intrusion to a CyberStrikeAI console: subscriber records queried within about seven minutes, PHP shells on three peer servers within 13](../2026-12/2026-12-01-microsoft-cyberstrikeai-isp-linux-intrusion.md)<br>  <sub>The same framework in an intrusion where Microsoft did not find the evidence sufficient for complete autonomy</sub>
- `2026-11-02` [CyberStrikeAI in the wild: an LLM-orchestrated intrusion reaches domain admin at education targets in Latin America and Africa](../2026-11/2026-11-02-cyberstrikeai-education-latam-africa.md)<br>  <sub>Kaspersky's earlier forensic case of CyberStrikeAI, also partly in Latin America, with a person making the first breach</sub>
- `2026-08-17` [Storm-3358 ran a Hermes Agent ("LOLA") that did nearly all the hands-on hacking of lenders and payment firms; the group's own logs claim hundreds of fraudulent payouts in India, Nigeria and Indonesia, none verified with a victim](../2026-08/2026-08-17-storm-3358-lola-hermes-agent-lender-payouts.md)<br>  <sub>Another agent used against lenders and known from the attackers' own files, there with claimed payouts</sub>

---

[← 2026-10 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-10/2026-10-31-cybersuperman-cyberstrikeai-lender-54-hours.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
