---
id: 2026-11-29-rhysida-affiliate-opencode-agent
title: "CloudSEK: a Rhysida ransomware affiliate ran parts of its operation through the OpenCode AI agent, with hand-over files that let agent sessions resume work"
title_zh: "CloudSEK：一名 Rhysida 勒索软件附属成员借 OpenCode AI agent 运行部分行动，用交接文件让 agent 会话断点续跑"
title_ja: "CloudSEK：Rhysidaランサムウェアのアフィリエイトが作戦の一部をOpenCode AIエージェントで実行、引き継ぎファイルでエージェントのセッションを再開"
title_ko: "CloudSEK: Rhysida 랜섬웨어 계열 공격자가 작전 일부를 OpenCode AI 에이전트로 수행, 인계 파일로 에이전트 세션을 이어 실행"
title_de: "CloudSEK: Ein Rhysida-Ransomware-Affiliate ließ Teile seiner Operation über den KI-Agenten OpenCode laufen, mit Übergabedateien, die Agentensitzungen fortsetzen"
title_fr: "CloudSEK : un affilié du rançongiciel Rhysida a mené une partie de ses opérations avec l'agent IA OpenCode, grâce à des fichiers de passation qui relancent les sessions de l'agent"
title_es: "CloudSEK: un afiliado del ransomware Rhysida ejecutó parte de su operación con el agente de IA OpenCode, con archivos de traspaso que reanudan las sesiones del agente"
date: 2026-11-29
date_raw: "2026-11-29 (CloudSEK report; operator activity from at least early October 2026; Rhysida listed TJMG in November 2026)"
date_precision: day

kind: incident
type: [WEAPON, EXFIL]
severity: high
confidence: A
real_harm: true
ai_involvement: confirmed

region: [GLOBAL]

summary: |
  **On 29 November 2026 CloudSEK published an investigation of an exposed staging server belonging to an affiliate deploying Rhysida-branded ransomware, which held the operator's whole working environment: a custom C2 framework, mass-exploitation tooling, Rhysida encryptor builds, operating notes in Russian and data stolen from organisations in the United States, Europe, India, Brazil and Indonesia.** CloudSEK assesses with high confidence that the operator used OpenCode, an open-source AI coding agent, as part of the workflow: Russian-language "REENTRY PROMPT" hand-overs and per-project task, facts and progress files let each new agent session resume where the last stopped, and Metabase hand-overs assign batches of networks to an "ops-agent" while the human sets scope and approves sensitive actions such as validating stolen credentials. The operator's records show ransomware deployed or staged against education and healthcare organisations, with backups deleted before encryption at a healthcare victim and encryption across backup and file servers at a school network. Confirmed footholds came from leaked VPN credentials without MFA, a default administrator password and an unpatched Metabase flaw, CVE-2026-72898, which gave administrator access to business databases in several countries. CloudSEK links the operator, with high confidence, to Rhysida's November listing of Brazil's Minas Gerais state court (TJMG), which confirmed a file leak.

summary_zh: |
  **2026 年 11 月 29 日，CloudSEK 发布调查：一名部署 Rhysida 品牌勒索软件的附属成员暴露了一台中转服务器，上面是操作者的整个工作环境——自研 C2 框架、批量利用工具、Rhysida 加密器构建版本、俄文操作笔记，以及从美国、欧洲、印度、巴西和印度尼西亚的组织窃取的数据。** CloudSEK 以高置信度评估操作者把开源 AI 编码 agent OpenCode 用作工作流程的一部分：俄文写成的“REENTRY PROMPT”交接文件，加上每个项目的任务、事实和进度文件，让每个新的 agent 会话都能从上一次停下的地方接着干；Metabase 交接文件把成批的网络分派给一个“ops-agent”，由人设定范围并批准敏感操作，例如验证偷来的凭据。操作者的记录显示，勒索软件已对教育和医疗机构部署或就位：在一家医疗机构，备份在加密前被删除；在一个学校网络，备份服务器和文件服务器都被加密。已确认的立足点来自没有多因素认证的泄露 VPN 凭据、一个默认管理员口令，以及一个未打补丁的 Metabase 漏洞 CVE-2026-72898，后者让攻击者拿到了多国业务数据库的管理员权限。CloudSEK 以高置信度把该操作者与 Rhysida 11 月在泄露站点上公布巴西米纳斯吉拉斯州法院（TJMG）一事联系起来，该法院已确认文件泄露。

summary_ja: |
  **2026年11月29日、CloudSEKはRhysidaブランドのランサムウェアを展開するアフィリエイトの露出したステージングサーバーの調査を公表した。そこには独自のC2基盤、大量悪用ツール、Rhysida暗号化ツールのビルド、ロシア語の作業メモ、そして米国、欧州、インド、ブラジル、インドネシアの組織から盗んだデータという、オペレーターの作業環境一式があった。** CloudSEKは高い確度で、オペレーターがオープンソースのAIコーディングエージェントOpenCodeをワークフローの一部として使っていたと評価する。ロシア語の「REENTRY PROMPT」引き継ぎファイルと、プロジェクトごとのタスク・事実・進捗ファイルにより、新しいエージェントのセッションは前回の続きから作業を再開でき、Metabaseの引き継ぎファイルはネットワークの束を「ops-agent」に割り当て、人間が範囲を決め、盗んだ認証情報の検証のような機微な操作を承認する。オペレーターの記録では、教育・医療機関に対しランサムウェアが展開または配置され、ある医療機関では暗号化前にバックアップが削除され、ある学校ネットワークではバックアップとファイルサーバーが暗号化された。確認された足場は、MFAのない流出VPN認証情報、既定の管理者パスワード、未修正のMetabase脆弱性CVE-2026-72898によるもので、後者は複数国の業務データベースの管理者権限を与えた。CloudSEKは高い確度で、このオペレーターをRhysidaが11月にリークサイトに掲載したブラジル・ミナスジェライス州裁判所（TJMG）の件と結び付けており、同裁判所はファイル流出を認めている。

summary_ko: |
  **2026년 11월 29일 CloudSEK은 Rhysida 브랜드 랜섬웨어를 배포하는 계열 공격자의 노출된 스테이징 서버를 조사한 결과를 공개했다. 서버에는 자체 C2 프레임워크, 대량 악용 도구, Rhysida 암호화 도구 빌드, 러시아어 작업 메모, 그리고 미국·유럽·인도·브라질·인도네시아 조직에서 훔친 데이터 등 운영자의 작업 환경 전체가 있었다.** CloudSEK은 운영자가 오픈소스 AI 코딩 에이전트 OpenCode를 작업 흐름의 일부로 사용했다고 높은 신뢰도로 평가한다. 러시아어로 된 "REENTRY PROMPT" 인계 파일과 프로젝트별 작업·사실·진행 파일 덕분에 새 에이전트 세션은 직전 세션이 멈춘 곳에서 작업을 이어 갔고, Metabase 인계 파일은 네트워크 묶음을 "ops-agent"에 배정하되 사람이 범위를 정하고 훔친 자격 증명 검증 같은 민감한 작업을 승인했다. 운영자 기록에 따르면 교육·의료 기관에 랜섬웨어가 배포되거나 배치됐고, 한 의료 기관에서는 암호화 전에 백업이 삭제됐으며 한 학교 네트워크에서는 백업·파일 서버가 암호화됐다. 확인된 침투 거점은 MFA 없는 유출 VPN 자격 증명, 기본 관리자 비밀번호, 그리고 여러 나라 업무 데이터베이스의 관리자 권한을 준 미패치 Metabase 취약점 CVE-2026-72898이었다. CloudSEK은 높은 신뢰도로 이 운영자를 Rhysida가 11월 유출 사이트에 올린 브라질 미나스제라이스주 법원(TJMG) 건과 연결하며, 해당 법원은 파일 유출을 확인했다.

summary_de: |
  **Am 29. November 2026 veröffentlichte CloudSEK eine Untersuchung eines offen zugänglichen Staging-Servers eines Affiliates, der Rhysida-Ransomware einsetzt; darauf lag die gesamte Arbeitsumgebung des Akteurs: ein eigenes C2-Framework, Werkzeuge zur Massenausnutzung, Rhysida-Verschlüsseler, Arbeitsnotizen auf Russisch und gestohlene Daten von Organisationen in den USA, Europa, Indien, Brasilien und Indonesien.** CloudSEK geht mit hoher Sicherheit davon aus, dass der Akteur den Open-Source-KI-Coding-Agenten OpenCode als Teil seines Arbeitsablaufs nutzte: russischsprachige „REENTRY PROMPT"-Übergaben sowie Aufgaben-, Fakten- und Fortschrittsdateien je Projekt ließen jede neue Agentensitzung dort weitermachen, wo die letzte aufgehört hatte, und Metabase-Übergaben wiesen einem „ops-agent" Netzbereiche zu, während der Mensch den Rahmen setzte und heikle Schritte wie das Prüfen gestohlener Zugangsdaten freigab. Laut den Aufzeichnungen des Akteurs wurde Ransomware gegen Bildungs- und Gesundheitseinrichtungen eingesetzt oder bereitgestellt; bei einem Gesundheitsopfer wurden Backups vor der Verschlüsselung gelöscht, in einem Schulnetz Backup- und Dateiserver verschlüsselt. Bestätigte Zugänge stammten aus geleakten VPN-Zugangsdaten ohne MFA, einem Standard-Administratorpasswort und einer ungepatchten Metabase-Lücke, CVE-2026-72898, die Administratorzugriff auf Geschäftsdatenbanken in mehreren Ländern gab. CloudSEK verknüpft den Akteur mit hoher Sicherheit mit Rhysidas Listung des Landesgerichts von Minas Gerais in Brasilien (TJMG) im November; das Gericht bestätigte ein Datenleck.

summary_fr: |
  **Le 29 novembre 2026, CloudSEK a publié l'analyse d'un serveur de préparation exposé appartenant à un affilié déployant un rançongiciel aux couleurs de Rhysida, qui contenait tout l'environnement de travail de l'opérateur : un framework C2 maison, des outils d'exploitation de masse, des builds du chiffreur Rhysida, des notes de travail en russe et des données volées à des organisations aux États-Unis, en Europe, en Inde, au Brésil et en Indonésie.** CloudSEK estime avec une confiance élevée que l'opérateur utilisait OpenCode, un agent de codage IA open source, dans son flux de travail : des passations en russe intitulées « REENTRY PROMPT » et des fichiers de tâches, de faits et d'avancement par projet permettaient à chaque nouvelle session de l'agent de reprendre là où la précédente s'était arrêtée, et des passations Metabase confiaient des lots de réseaux à un « ops-agent », l'humain fixant le périmètre et approuvant les actions sensibles comme la validation d'identifiants volés. Les registres de l'opérateur montrent un rançongiciel déployé ou mis en place contre des établissements d'enseignement et de santé, avec suppression des sauvegardes avant chiffrement chez une victime du secteur de la santé et chiffrement des serveurs de sauvegarde et de fichiers d'un réseau scolaire. Les accès confirmés venaient d'identifiants VPN divulgués sans MFA, d'un mot de passe administrateur par défaut et d'une faille Metabase non corrigée, CVE-2026-72898, qui a donné un accès administrateur à des bases de données d'entreprises dans plusieurs pays. CloudSEK relie l'opérateur, avec une confiance élevée, à la publication en novembre par Rhysida du tribunal de l'État du Minas Gerais au Brésil (TJMG), qui a confirmé une fuite de fichiers.

summary_es: |
  **El 29 de noviembre de 2026, CloudSEK publicó la investigación de un servidor de preparación expuesto de un afiliado que despliega ransomware con la marca Rhysida, que guardaba todo el entorno de trabajo del operador: un framework de C2 propio, herramientas de explotación masiva, compilaciones del cifrador de Rhysida, notas de trabajo en ruso y datos robados a organizaciones de Estados Unidos, Europa, India, Brasil e Indonesia.** CloudSEK evalúa con confianza alta que el operador usó OpenCode, un agente de programación de IA de código abierto, como parte de su flujo de trabajo: traspasos en ruso titulados "REENTRY PROMPT" y archivos de tareas, hechos y progreso por proyecto permitían que cada nueva sesión del agente retomara el trabajo donde lo dejó la anterior, y los traspasos de Metabase asignaban lotes de redes a un "ops-agent", mientras el humano fijaba el alcance y aprobaba acciones sensibles como validar credenciales robadas. Los registros del operador muestran ransomware desplegado o preparado contra organizaciones educativas y sanitarias, con copias de seguridad borradas antes del cifrado en una víctima sanitaria y servidores de copias y de archivos cifrados en una red escolar. Los accesos confirmados procedían de credenciales de VPN filtradas sin MFA, una contraseña de administrador por defecto y una vulnerabilidad de Metabase sin parchear, CVE-2026-72898, que dio acceso de administrador a bases de datos de empresas en varios países. CloudSEK vincula al operador, con confianza alta, con la publicación en noviembre por parte de Rhysida del tribunal del estado brasileño de Minas Gerais (TJMG), que confirmó una filtración de archivos.

sources:
  - url: https://www.cloudsek.com/blog/rhysida-ransomware-ai-assisted-cyberattacks
    label: "CloudSEK: Caught in 4K, Rhysida affiliate exposed staging server (2026-11-29)"
  - url: https://www.infosecurity-magazine.com/news/exposed-server-reveals-rhysida/
    label: Infosecurity Magazine (2026-11-30)
  - url: https://www.techbooky.com/rhysida-ransomware-affiliate-used-ai-coding-agent-cloudsek-finds/
    label: TechBooky (2026-11-30)
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.40"
---

# CloudSEK: a Rhysida ransomware affiliate ran parts of its operation through the OpenCode AI agent, with hand-over files that let agent sessions resume work

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

## Summary

**On 29 November 2026 CloudSEK published an investigation of an exposed staging server belonging to an affiliate deploying Rhysida-branded ransomware, which held the operator's whole working environment: a custom C2 framework, mass-exploitation tooling, Rhysida encryptor builds, operating notes in Russian and data stolen from organisations in the United States, Europe, India, Brazil and Indonesia.** CloudSEK assesses with high confidence that the operator used OpenCode, an open-source AI coding agent, as part of the workflow: Russian-language "REENTRY PROMPT" hand-overs and per-project task, facts and progress files let each new agent session resume where the last stopped, and Metabase hand-overs assign batches of networks to an "ops-agent" while the human sets scope and approves sensitive actions such as validating stolen credentials. The operator's records show ransomware deployed or staged against education and healthcare organisations, with backups deleted before encryption at a healthcare victim and encryption across backup and file servers at a school network. Confirmed footholds came from leaked VPN credentials without MFA, a default administrator password and an unpatched Metabase flaw, CVE-2026-72898, which gave administrator access to business databases in several countries. CloudSEK links the operator, with high confidence, to Rhysida's November listing of Brazil's Minas Gerais state court (TJMG), which confirmed a file leak.

## Attack chain

```mermaid
flowchart LR
    A["Leaked VPN credentials without MFA,<br/>a default admin password,<br/>unpatched Metabase (CVE-2026-72898)"]:::entry
    B["OpenCode sessions with REENTRY PROMPT<br/>hand-overs and task/facts/progress files;<br/>'ops-agent' works batches of networks"]:::step
    C["Credential theft, Defender disabled via GPO,<br/>Veeam backups deleted, AzCopy exfiltration"]:::step
    D["Rhysida encryption at education and<br/>healthcare victims; data stolen in five regions;<br/>TJMG court leak"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**What CloudSEK found.** In the third entry of its "Caught in 4K" series, published on 29 November 2026, CloudSEK describes an exposed open directory belonging to an affiliate deploying Rhysida-branded ransomware (builds, builders and test samples carry the `.rhysida` extension and the `CriticalBreachDetected.pdf` ransom note). The directory held a custom C2 framework the operator calls Athena, a second simpler implant family, mass-exploitation tooling, Rhysida encryptor builds for Windows, Linux, several ESXi versions, FreeBSD, macOS and PowerPC, operator notes, hand-overs and an impact ledger written in fluent Russian, and loot sorted by victim from organisations in the United States, Europe, India, Brazil and Indonesia. CloudSEK says it notified the relevant national CERTs and victims not yet on Rhysida's leak site before publication.

**How the agent was used.** CloudSEK assesses with high confidence that the operator used OpenCode, an open-source AI coding agent, as part of the operational workflow. A hand-over titled "REENTRY PROMPT" tells the reader, in Russian, to paste the whole block into a new agent session; it restores the target's context, available access and constraints, including an instruction not to validate stolen credentials without the operator's command. Re-entry notes point the agent to a project folder (one per engagement, named by date, time and target) and tell it to read `task.md`, `facts.md` and `progress.md` before continuing. Metabase hand-overs assign batches of networks to an "ops-agent" working on the operator's instructions. Operator-written helper scripts read the OpenCode desktop process's session database and saved tool output. CloudSEK's summary is that the agent handled reconnaissance, tooling and session continuity while a human operator directed targets and approved sensitive actions, giving the operator "a way to run many parallel engagements with persistent notes, repeatable handovers and agent sessions that resume work at any point".

**Footholds and failures.** Every confirmed foothold came from leaked credentials, default passwords or an unpatched application: SSL VPN gateways without MFA accepted credentials from earlier leaks; an internal management service at a forestry company accepted its default administrator password and ran operator-supplied commands as SYSTEM on the domain controller; and Metabase CVE-2026-72898, a stacked SQL injection through the unauthenticated password-reset endpoint, let the operator insert a superuser row into Metabase's session table and obtain a valid administrator session without credentials. Hand-overs list more than a hundred database connection strings and dozens of forged sessions; examples of exposed data include delivery-partner identity, tax and bank records at an Asian logistics company and subscriber broadband credentials at a Latin American internet provider. Wider attempts failed: Confluence scanning across hundreds of thousands of UK hostnames, a PHP-FPM exploit that found no qualifying field target, and waves of OWA, ADFS, Entra ID and VPN password spraying.

**Impact.** Inside Windows domains the operator dumped SAM and registry hives, ran DCSync, harvested DPAPI keys and browser credentials, and at the forestry company pushed a Group Policy object that disabled Defender protections and added a SYSTEM scheduled task. At a healthcare organisation a deployment script copied the encryptor to every host and scheduled deletion of Veeam backup files, with encryption starting only after deletion completed. At a school network the impact ledger records encryption across backup and file servers (Wasabi cloud backups under compliance retention were untouched). Data left through AzCopy to attacker-controlled Azure Blob Storage, an SSH forwarding loop, C2 retrieval, Metabase exports and MongoDB dumps.

**The Brazilian court and attribution.** In early October 2026 the operator mapped the Tribunal de Justiça de Minas Gerais (TJMG) through a Brazilian proxy and tested an employee credential against its VPN, which returned a second-factor challenge. Rhysida listed TJMG on its leak site in November 2026 and the court confirmed a file leak; CloudSEK assesses with high confidence that this operator's activity is the most likely route to that breach. Infrastructure in the directory overlaps a Hunt.io report of 25 November 2026, which had assessed a Chinese-speaking crew; CloudSEK instead attributes the activity to a Russian-speaking Rhysida affiliate, based on the operator's own Russian-language notes.

**How much of it was AI.** TechBooky stresses that the presence of an AI agent does not mean it discovered every weakness, chose every victim or broke in on its own; the evidence supports a human-led ransomware operation that built an agent into its preparation and tooling. This record follows that reading: the agent's use is confirmed by CloudSEK; its autonomy is limited by design, with the human approving sensitive steps.

**How it is graded.** `incident`: ransomware deployment and data theft against real organisations, with at least one victim (TJMG) publicly confirming a leak. `WEAPON`: the operator deliberately built an AI coding agent into the attack workflow. `EXFIL`: data was moved to attacker-controlled storage. `real_harm: true`. `high`, not `critical`: real but limited, mostly unnamed victims, and the agent's role is supporting rather than end-to-end. `confidence: A` for CloudSEK's first-hand analysis of the operator's server, reported by Infosecurity Magazine and TechBooky.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | CloudSEK: Caught in 4K, Rhysida affiliate exposed staging server (2026-11-29) | <https://www.cloudsek.com/blog/rhysida-ransomware-ai-assisted-cyberattacks> |
| 2 | Infosecurity Magazine (2026-11-30) | <https://www.infosecurity-magazine.com/news/exposed-server-reveals-rhysida/> |
| 3 | TechBooky (2026-11-30) | <https://www.techbooky.com/rhysida-ransomware-affiliate-used-ai-coding-agent-cloudsek-finds/> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-11-29` (raw: 2026-11-29 (CloudSEK report; operator activity from at least early October 2026; Rhysida listed TJMG in November 2026), precision `day`) |
| Kind | Real incident `incident` |
| Type | [`WEAPON`](../../taxonomy/types.md#weapon) [`EXFIL`](../../taxonomy/types.md#exfil) |
| Severity | **High** `high` |
| Confidence | **A** — CloudSEK's first-hand analysis of the operator's exposed server; Infosecurity Magazine and TechBooky report it; TJMG publicly confirmed its leak |
| Real harm | Yes — ransomware encryption at education and healthcare victims, backups deleted, data stolen across five regions |
| AI involvement | Confirmed `confirmed` — CloudSEK assesses with high confidence that the operator used OpenCode for reconnaissance, tooling and session continuity; a human directed targets and approved sensitive actions |
| Region | [Global](../../regions/global.md) |
| Archive ID | `2026-11-29-rhysida-affiliate-opencode-agent` |

<sub>**Why this classification:** A ransomware affiliate deliberately built an AI coding agent into its attack workflow (`WEAPON`) and moved victims' data to attacker storage (`EXFIL`), with real encryption and a publicly confirmed court leak, hence `incident` and `real_harm: true`. `high`, not `critical`: the victims are mostly unnamed and the agent supported a human-led operation rather than running it end to end. `confidence: A` for the vendor's first-hand analysis. Region `GLOBAL`: victims in the United States, Europe, India, Brazil and Indonesia. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Offensive AI capability evolution](../../topics/offensive-ai.md)

**Related records:**

- `2026-11-06` [BabidiGhost: a low-skilled operator's jailbroken Hermes agent on DeepSeek stole residents' data held for Flemish municipalities and an insurer's customer database](2026-11-06-babidighost-jailbroken-agent-flemish-municipalities.md)<br>  <sub>Another actor mass-exploiting Metabase in the same weeks; its files cite the same CVE-2026-72898 identifier</sub>
- `2026-10-17` [OpenCode Console breach exposes users' stored AI-provider API keys](../2026-10/2026-10-17-opencode-console-breach-api-keys.md)<br>  <sub>The same open-source agent, seen from the victim side</sub>
- `2026-11-17` [SOCRadar: Strix and, it assesses, Cairn agents breached three payment processors](2026-11-17-strix-cairn-payment-processor-card-theft.md)<br>  <sub>Another criminal operation reconstructed from an exposed server with agent session records</sub>

---

[← 2026-11 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-11/2026-11-29-rhysida-affiliate-opencode-agent.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
