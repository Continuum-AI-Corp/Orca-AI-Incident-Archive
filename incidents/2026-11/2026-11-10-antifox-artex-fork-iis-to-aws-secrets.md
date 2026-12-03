---
id: 2026-11-10-antifox-artex-fork-iis-to-aws-secrets
title: "Arctic Wolf: intrusions tied to AntiFox, an ARTEX fork, went from a compromised IIS web app to AWS production secrets"
title_zh: "Arctic Wolf：与 ARTEX 分支 AntiFox 相关的入侵，从被攻破的 IIS 应用一路打到 AWS 生产密钥"
title_ja: "Arctic Wolf：ARTEXのフォークAntiFoxに関連する侵入、侵害されたIISアプリからAWSの本番シークレットに到達"
title_ko: "Arctic Wolf: ARTEX 포크 AntiFox와 연관된 침입, 침해된 IIS 웹 앱에서 AWS 운영 시크릿까지 도달"
title_de: "Arctic Wolf: Mit dem ARTEX-Fork AntiFox verknüpfte Einbrüche führten von einer kompromittierten IIS-Webanwendung bis zu AWS-Produktionsgeheimnissen"
title_fr: "Arctic Wolf : des intrusions liées à AntiFox, un fork d'ARTEX, sont passées d'une application web IIS compromise aux secrets de production AWS"
title_es: "Arctic Wolf: intrusiones vinculadas a AntiFox, una bifurcación de ARTEX, pasaron de una aplicación web IIS comprometida a secretos de producción de AWS"
date: 2026-11-10
date_raw: "2026-11-10 (Arctic Wolf Labs pack alert on GitHub; intrusion dates not given beyond 'recently observed'); BleepingComputer 2026-11-11 with AWS statement added 2026-11-12; Arctic Wolf blog 2026-12-02 covering 2026-10-23→11-24"
date_precision: day

kind: incident
type: [WEAPON, CRED, EXFIL]
severity: high
confidence: A
real_harm: true
ai_involvement: unverified

region: [GLOBAL]

summary: |
  **On 10 November 2026 Arctic Wolf Labs published an alert that, in several recently observed intrusions, Alibaba Cloud systems hosting interfaces of AntiFox, an open-source Chinese-language agentic penetration-testing platform, were associated with confirmed malicious actions against internet-facing web services and the AWS environments behind them.** On one compromised IIS server the w3wp.exe process created an ASPX web shell and ran commands that read web.config connection strings and application settings and copied configuration and log files into a web-accessible upload folder; the exploited vulnerability was not identified. Using valid AWS identities, including IAM users and in some cases an assumed EC2 role, the activity cycled through multiple identities, made hundreds of cross-service API calls in about half an hour, and, although most were denied, reached a successful GetSecretValue on a production secret; elsewhere a valid identity read, copied and deleted S3 objects. A 2 December Arctic Wolf blog adds that in one AntiFox-associated intrusion a production application secret was retrieved and then modified 16 times. BleepingComputer reports AntiFox began as a fork of ARTEX 0.1.1. AWS said its services "were not compromised and operated as designed" and that the attackers used credentials taken from customers' compromised applications. Victims are not named, and Arctic Wolf ties the activity to AntiFox through the hosting infrastructure without showing which steps an AI agent performed, so AI involvement is recorded as `unverified`.

summary_zh: |
  **2026 年 11 月 10 日，Arctic Wolf Labs 发布警报称，在最近观察到的数起入侵中，托管 AntiFox 界面的阿里云系统与针对面向互联网的 Web 服务及其背后 AWS 环境的已确认恶意行为相关联；AntiFox 是一个开源的中文 agentic 渗透测试平台。** 在一台被攻破的 IIS 服务器上，w3wp.exe 进程创建了一个 ASPX webshell，并执行命令读取 web.config 中的连接字符串和应用设置，把配置和日志文件复制到可从 Web 访问的上传目录；被利用的漏洞没有查明。这些活动使用有效的 AWS 身份（包括 IAM 用户，有时还有被 assume 的 EC2 角色），在多个身份之间轮换，约半小时内发出数百次跨服务 API 调用；虽然大多数被拒绝，但最终对一个生产密钥成功执行了 GetSecretValue。另一起活动中，一个有效身份读取、复制并删除了 S3 对象。Arctic Wolf 12 月 2 日的博客补充称，在一起与 AntiFox 相关的入侵中，一个生产应用密钥被读取后又被修改了 16 次。BleepingComputer 报道，AntiFox 最初是 ARTEX 0.1.1 的分支。AWS 表示其服务“没有被攻破，按设计运行”，攻击者用的是从客户被攻破的应用中取得的凭证。受害方未具名，Arctic Wolf 是通过托管基础设施把这些活动与 AntiFox 联系起来的，并没有说明哪些步骤由 AI agent 执行，因此 AI 参与记为 `unverified`。

summary_ja: |
  **2026年11月10日、Arctic Wolf Labsは、最近観測した複数の侵入で、オープンソースの中国語エージェント型ペネトレーションテスト基盤AntiFoxのインターフェースをホストするAlibaba Cloud上のシステムが、インターネットに公開されたウェブサービスとその背後のAWS環境に対する確認済みの悪意ある行為に関連していたとするアラートを公開した。** 侵害されたあるIISサーバーでは、w3wp.exeプロセスがASPXウェブシェルを作成し、web.configの接続文字列やアプリケーション設定を読み取り、設定ファイルやログファイルをウェブからアクセスできるアップロード用フォルダーにコピーするコマンドを実行した。悪用された脆弱性は特定されていない。活動は、IAMユーザーや場合によっては引き受けたEC2ロールを含む有効なAWSアイデンティティを使い、複数のアイデンティティを切り替えながら約30分で数百件のサービス横断API呼び出しを行い、大半は拒否されたものの本番シークレットに対するGetSecretValueに成功した。別の活動では、有効なアイデンティティがS3オブジェクトを読み取り、コピーし、削除した。12月2日のArctic Wolfのブログは、AntiFoxに関連するある侵入で本番アプリケーションのシークレットが取得された後に16回変更されたと補足している。BleepingComputerによると、AntiFoxはARTEX 0.1.1のフォークとして始まった。AWSは自社サービスは「侵害されておらず、設計どおりに動作した」とし、攻撃者は顧客の侵害されたアプリケーションから取得した認証情報を使ったと述べた。被害者名は公表されておらず、Arctic Wolfはホスティング基盤を通じて活動をAntiFoxに結び付けているが、どの手順をAIエージェントが実行したかは示していないため、AIの関与は`unverified`とする。

summary_ko: |
  **2026년 11월 10일 Arctic Wolf Labs는 최근 관찰한 여러 침입에서 오픈소스 중국어 에이전트형 침투 테스트 플랫폼 AntiFox의 인터페이스를 호스팅하는 Alibaba Cloud 시스템이 인터넷에 노출된 웹 서비스와 그 뒤의 AWS 환경을 겨냥한 확인된 악성 행위와 연관돼 있었다는 경보를 냈다.** 침해된 한 IIS 서버에서는 w3wp.exe 프로세스가 ASPX 웹셸을 만들고 web.config의 연결 문자열과 애플리케이션 설정을 읽으며 설정·로그 파일을 웹으로 접근 가능한 업로드 폴더에 복사하는 명령을 실행했다. 악용된 취약점은 확인되지 않았다. 활동은 IAM 사용자와 경우에 따라 위임받은 EC2 역할을 포함한 유효한 AWS 자격으로 여러 신원을 오가며 약 30분 동안 수백 건의 서비스 간 API 호출을 했고, 대부분 거부됐지만 운영 시크릿에 대한 GetSecretValue에 성공했다. 다른 활동에서는 유효한 신원이 S3 객체를 읽고 복사하고 삭제했다. Arctic Wolf의 12월 2일 블로그는 AntiFox와 연관된 한 침입에서 운영 애플리케이션 시크릿이 조회된 뒤 16번 수정됐다고 덧붙였다. BleepingComputer에 따르면 AntiFox는 ARTEX 0.1.1의 포크로 시작됐다. AWS는 자사 서비스가 "침해되지 않았고 설계대로 작동했다"며, 공격자가 고객의 침해된 애플리케이션에서 얻은 자격 증명을 썼다고 밝혔다. 피해자는 공개되지 않았고, Arctic Wolf는 호스팅 인프라를 통해 활동을 AntiFox와 연결했을 뿐 어떤 단계를 AI 에이전트가 수행했는지는 보여주지 않았으므로 AI 관여는 `unverified`로 기록한다.

summary_de: |
  **Am 10. November 2026 veröffentlichte Arctic Wolf Labs eine Warnung, wonach bei mehreren kürzlich beobachteten Einbrüchen Alibaba-Cloud-Systeme, auf denen Oberflächen von AntiFox liefen, einer quelloffenen chinesischsprachigen agentischen Penetrationstest-Plattform, mit bestätigten bösartigen Aktionen gegen aus dem Internet erreichbare Webdienste und die dahinterliegenden AWS-Umgebungen in Verbindung standen.** Auf einem kompromittierten IIS-Server erzeugte der Prozess w3wp.exe eine ASPX-Webshell und führte Befehle aus, die Verbindungszeichenfolgen und Anwendungseinstellungen aus web.config lasen und Konfigurations- und Logdateien in einen per Web erreichbaren Upload-Ordner kopierten; die ausgenutzte Schwachstelle wurde nicht ermittelt. Mit gültigen AWS-Identitäten, darunter IAM-Nutzer und in einigen Fällen eine übernommene EC2-Rolle, wechselte die Aktivität zwischen mehreren Identitäten, setzte in etwa einer halben Stunde Hunderte dienstübergreifende API-Aufrufe ab und erreichte, obwohl die meisten abgelehnt wurden, ein erfolgreiches GetSecretValue auf ein Produktionsgeheimnis; an anderer Stelle las, kopierte und löschte eine gültige Identität S3-Objekte. Ein Arctic-Wolf-Blog vom 2. Dezember ergänzt, dass bei einem AntiFox-bezogenen Einbruch ein Produktions-Anwendungsgeheimnis abgerufen und danach 16-mal geändert wurde. BleepingComputer berichtet, AntiFox sei als Fork von ARTEX 0.1.1 entstanden. AWS erklärte, seine Dienste seien „nicht kompromittiert worden und funktionierten wie vorgesehen“; die Angreifer hätten Zugangsdaten aus kompromittierten Anwendungen von Kunden genutzt. Opfer werden nicht genannt, und Arctic Wolf verknüpft die Aktivität über die Hosting-Infrastruktur mit AntiFox, ohne zu zeigen, welche Schritte ein KI-Agent ausführte; die KI-Beteiligung ist daher als `unverified` erfasst.

summary_fr: |
  **Le 10 novembre 2026, Arctic Wolf Labs a publié une alerte indiquant que, dans plusieurs intrusions récemment observées, des systèmes Alibaba Cloud hébergeant des interfaces d'AntiFox, une plateforme open source de test d'intrusion agentique en langue chinoise, étaient associés à des actions malveillantes confirmées contre des services web exposés sur Internet et les environnements AWS qui les soutiennent.** Sur un serveur IIS compromis, le processus w3wp.exe a créé un web shell ASPX et exécuté des commandes lisant les chaînes de connexion et paramètres applicatifs de web.config et copiant des fichiers de configuration et de journaux dans un dossier de téléversement accessible par le web ; la vulnérabilité exploitée n'a pas été identifiée. À l'aide d'identités AWS valides, dont des utilisateurs IAM et parfois un rôle EC2 assumé, l'activité a alterné entre plusieurs identités, émis des centaines d'appels d'API inter-services en une demi-heure environ et, bien que la plupart aient été refusés, obtenu un GetSecretValue réussi sur un secret de production ; ailleurs, une identité valide a lu, copié et supprimé des objets S3. Un billet d'Arctic Wolf du 2 décembre ajoute que, dans une intrusion associée à AntiFox, un secret applicatif de production a été récupéré puis modifié 16 fois. BleepingComputer indique qu'AntiFox est né comme fork d'ARTEX 0.1.1. AWS a déclaré que ses services « n'ont pas été compromis et ont fonctionné comme prévu » et que les attaquants ont utilisé des identifiants pris dans des applications compromises de clients. Les victimes ne sont pas nommées, et Arctic Wolf relie l'activité à AntiFox par l'infrastructure d'hébergement sans montrer quelles étapes un agent d'IA a exécutées ; l'implication de l'IA est donc notée `unverified`.

summary_es: |
  **El 10 de noviembre de 2026, Arctic Wolf Labs publicó una alerta según la cual, en varias intrusiones observadas recientemente, sistemas de Alibaba Cloud que alojaban interfaces de AntiFox, una plataforma de código abierto de pruebas de penetración agénticas en chino, estaban asociados a acciones maliciosas confirmadas contra servicios web expuestos a Internet y los entornos de AWS que había detrás.** En un servidor IIS comprometido, el proceso w3wp.exe creó un web shell ASPX y ejecutó comandos que leyeron las cadenas de conexión y la configuración de la aplicación en web.config y copiaron archivos de configuración y registros a una carpeta de subida accesible desde la web; no se identificó la vulnerabilidad explotada. Con identidades válidas de AWS, incluidos usuarios de IAM y en algunos casos un rol de EC2 asumido, la actividad fue alternando identidades, lanzó cientos de llamadas a API de distintos servicios en una media hora y, aunque la mayoría fueron denegadas, logró un GetSecretValue sobre un secreto de producción; en otro caso, una identidad válida leyó, copió y borró objetos de S3. Un blog de Arctic Wolf del 2 de diciembre añade que, en una intrusión asociada a AntiFox, se obtuvo un secreto de una aplicación de producción que luego se modificó 16 veces. BleepingComputer informa de que AntiFox nació como bifurcación de ARTEX 0.1.1. AWS dijo que sus servicios "no fueron comprometidos y funcionaron según lo previsto" y que los atacantes usaron credenciales sacadas de aplicaciones comprometidas de clientes. Las víctimas no se nombran, y Arctic Wolf vincula la actividad con AntiFox a través de la infraestructura de alojamiento sin mostrar qué pasos ejecutó un agente de IA, por lo que la implicación de la IA se registra como `unverified`.

sources:
  - url: https://github.com/rtkwlf/wolf-tools/tree/main/pack_alerts/202611-antifox-alibaba-hosted-platforms-facilitate-web-cloud-intrusions
    label: "Arctic Wolf Labs pack alert: Antifox Agentic Pentesting Platform Used to Steal AWS Credentials and Move Laterally (GitHub, 2026-11-10)"
  - url: https://arcticwolf.com/resources/blog/agentic-intrusions-in-the-wild/
    label: "Arctic Wolf: Agentic Intrusions in the Wild (2026-12-02, follow-up with the AntiFox IIS-to-AWS case)"
  - url: https://www.bleepingcomputer.com/news/security/hackers-use-antifox-ai-agents-in-aws-credential-theft-attacks/
    label: BleepingComputer (2026-11-11; AWS statement added 2026-11-12)
  - url: https://www.techzine.eu/news/security/145751/attackers-use-antifox-ai-penetration-testing-tool-against-aws-environments/
    label: Techzine (2026-11-11)
  - url: https://securitybrief.com.au/story/antifox-tool-drives-iis-aws-attacks-arctic-wolf-warns
    label: SecurityBrief Australia (AWS statement attributed to its spokesperson)
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.40"
---

# Arctic Wolf: intrusions tied to AntiFox, an ARTEX fork, went from a compromised IIS web app to AWS production secrets

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

> [!WARNING]
> **AI involvement is not confirmed.** Arctic Wolf links the intrusions to AntiFox because the source systems hosted AntiFox interfaces; its alert does not say which actions an AI agent chose or executed, and its December blog notes that the model behind such intrusions is difficult to identify from victim-side telemetry. The intrusions themselves are confirmed by Arctic Wolf's own telemetry. Hence `ai_involvement: unverified`.

## Summary

**On 10 November 2026 Arctic Wolf Labs published an alert that, in several recently observed intrusions, Alibaba Cloud systems hosting interfaces of AntiFox, an open-source Chinese-language agentic penetration-testing platform, were associated with confirmed malicious actions against internet-facing web services and the AWS environments behind them.** On one compromised IIS server the w3wp.exe process created an ASPX web shell and ran commands that read web.config connection strings and application settings and copied configuration and log files into a web-accessible upload folder; the exploited vulnerability was not identified. Using valid AWS identities, including IAM users and in some cases an assumed EC2 role, the activity cycled through multiple identities, made hundreds of cross-service API calls in about half an hour, and, although most were denied, reached a successful GetSecretValue on a production secret; elsewhere a valid identity read, copied and deleted S3 objects. A 2 December Arctic Wolf blog adds that in one AntiFox-associated intrusion a production application secret was retrieved and then modified 16 times. BleepingComputer reports AntiFox began as a fork of ARTEX 0.1.1. AWS said its services "were not compromised and operated as designed" and that the attackers used credentials taken from customers' compromised applications. Victims are not named, and Arctic Wolf ties the activity to AntiFox through the hosting infrastructure without showing which steps an AI agent performed, so AI involvement is recorded as `unverified`.

## Attack chain

```mermaid
flowchart LR
    A["Alibaba Cloud hosts running AntiFox<br/>(ARTEX fork) target an internet-facing<br/>IIS app; exploited flaw unknown"]:::entry
    B["w3wp.exe drops an ASPX web shell;<br/>web.config connection strings and settings<br/>read; config and logs copied to web root"]:::step
    C["Recovered AWS keys and EC2 role used:<br/>hundreds of API calls in ~30 min,<br/>mostly denied"]:::step
    D["GetSecretValue on a production secret;<br/>secret modified 16 times; S3 objects<br/>read, copied and deleted"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**The 10 November alert.** Arctic Wolf Labs' pack alert, committed to its public `wolf-tools` repository on 10 November 2026, says it is tracking the use of self-hosted agentic penetration-testing frameworks, including AntiFox, from public cloud infrastructure, and that in several recently observed intrusions Alibaba Cloud systems hosting AntiFox interfaces were associated with confirmed malicious actions against internet-facing web services and associated AWS environments. In some activity the foothold was a compromised IIS application; in other activity the actor began with a valid AWS credential obtained by unknown means. On the IIS server, commands run through `w3wp.exe` identified the execution context, enumerated the application directory, checked permissions with `icacls`, tested writes to the web root, parsed `web.config` connection strings and settings with .NET configuration classes, enumerated debug and error-log directories, and attempted to connect to an internal production database with a credential from the application configuration.

**Into AWS.** The alert says AntiFox-linked infrastructure used valid IAM users and, in some instances, an assumed EC2 role, ran identity and permission discovery (GetCallerIdentity, GetUser, ListUsers, ListRoles, ListPolicies, ListKeys) and enumerated services including IAM, EC2, S3, Lambda, Secrets Manager, KMS, RDS, ECS, EKS, Redshift, Athena, Glue, Systems Manager, API Gateway, CloudWatch, CloudFormation, DynamoDB and Amazon Bedrock. In one intrusion the source cycled through multiple identities and generated hundreds of cross-service requests within about half an hour; most were denied, but a successful GetSecretValue against a production secret was among them. In other activity a valid identity listed buckets and objects and performed GetObject, CopyObject and DeleteObject. The alert publishes two source IP addresses, the AntiFox web-interface title and banner hash, the common port TCP/8787, and the Boto3/Botocore user agents seen.

**The December follow-up.** Arctic Wolf's 2 December blog, covering agentic-framework activity it tracked from 23 October to 24 November, describes an intrusion "associated with AntiFox, an ARTEX fork" that went from execution through an IIS application hosted in EC2 into the AWS environment within about two hours, using AWS credentials from residential proxy infrastructure. Six IAM users were validated within four seconds, followed minutes later by an EC2 instance-role identity; activity spread across Secrets Manager, S3, Lambda, ECR, API Gateway, CloudWatch Logs, SES and Bedrock (including enumeration of Bedrock models, agents, action groups and knowledge bases), and a production application secret was retrieved and then modified 16 times. In one sequence, access-denied responses were followed seven seconds later by use of an EC2 instance-role identity and 21 seconds after that by the first of five successful secret modifications. The blog says that, across the agentic-framework intrusions it covers, automated analysis judged selected script samples to be entirely AI-generated, but it does not attribute specific AntiFox steps to an agent.

**AWS's position and coverage.** BleepingComputer's 11 November report (updated on 12 November, shown on the page as "Update 12/11") carries an Amazon statement that "AWS services were not compromised and operated as designed. The research describes threat actors using credentials taken from customers' compromised applications to access their AWS accounts", with advice on least privilege, IMDSv2, keeping long-term keys out of application configuration, and GuardDuty; SecurityBrief Australia attributes the same statement to AWS Senior PR Manager Adam Montgomery. BleepingComputer says AntiFox began as a fork of ARTEX 0.1.1, has a Chinese-language interface, and was still available on GitHub at version 2.0.

**How it is graded.** `incident`: Arctic Wolf reports confirmed intrusions in real environments, from its own telemetry. `WEAPON`: the attackers operated from hosts running an agentic penetration-testing platform. `CRED`: the chain ran on credentials harvested from application configuration and on stolen AWS identities. `EXFIL`: a production secret was retrieved and S3 objects were read and copied. `real_harm: true`: production secrets were read and modified and S3 objects deleted. `high`, not `critical`: unnamed victims in a small number of intrusions, with AWS's platform itself not compromised. Confidence `A` for Arctic Wolf's first-hand alert and blog, corroborated by BleepingComputer, Techzine and SecurityBrief. `ai_involvement: unverified`, see the warning above.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | Arctic Wolf Labs pack alert: Antifox Agentic Pentesting Platform Used to Steal AWS Credentials and Move Laterally (GitHub, 2026-11-10) | <https://github.com/rtkwlf/wolf-tools/tree/main/pack_alerts/202611-antifox-alibaba-hosted-platforms-facilitate-web-cloud-intrusions> |
| 2 | Arctic Wolf: Agentic Intrusions in the Wild (2026-12-02, follow-up with the AntiFox IIS-to-AWS case) | <https://arcticwolf.com/resources/blog/agentic-intrusions-in-the-wild/> |
| 3 | BleepingComputer (2026-11-11; AWS statement added 2026-11-12) | <https://www.bleepingcomputer.com/news/security/hackers-use-antifox-ai-agents-in-aws-credential-theft-attacks/> |
| 4 | Techzine (2026-11-11) | <https://www.techzine.eu/news/security/145751/attackers-use-antifox-ai-penetration-testing-tool-against-aws-environments/> |
| 5 | SecurityBrief Australia (AWS statement attributed to its spokesperson) | <https://securitybrief.com.au/story/antifox-tool-drives-iis-aws-attacks-arctic-wolf-warns> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-11-10` (raw: Arctic Wolf pack alert 2026-11-10, intrusion dates not given; BleepingComputer 2026-11-11, AWS statement added 2026-11-12; follow-up blog 2026-12-02 covering 2026-10-23→11-24, precision `day`) |
| Kind | Real incident `incident` |
| Type | [`WEAPON`](../../taxonomy/types.md#weapon) [`CRED`](../../taxonomy/types.md#cred) [`EXFIL`](../../taxonomy/types.md#exfil) |
| Severity | **High** `high` |
| Confidence | **A** — Arctic Wolf's own alert and blog from its intrusion telemetry; BleepingComputer, Techzine and SecurityBrief report from them, with AWS's statement |
| Real harm | Yes — production secrets retrieved and modified, S3 objects read, copied and deleted, application credentials harvested |
| AI involvement | Unverified `unverified` — tied to AntiFox through the hosting infrastructure; which steps an agent performed is not shown |
| Region | [Global](../../regions/global.md) |
| Archive ID | `2026-11-10-antifox-artex-fork-iis-to-aws-secrets` |

<sub>**Why this classification:** Confirmed intrusions into real web and AWS environments, run from hosts with an agentic penetration-testing platform (`WEAPON`), built on harvested credentials (`CRED`) and ending in secret retrieval and S3 copying (`EXFIL`), hence `incident` and `real_harm: true`. `high`: unnamed victims and a small number of intrusions, with no compromise of AWS itself. `ai_involvement: unverified` because the AI link rests on the infrastructure association, not on evidence of which actions an agent took. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Offensive AI capability evolution](../../topics/offensive-ai.md)

**Related records:**

- `2026-11-11` [Barracuda: an ARTEX-matched intrusion crossed about 10 cloud accounts in 44 hours through a stale key left with an AI vendor](2026-11-11-barracuda-artex-stale-ai-vendor-key.md)<br>  <sub>Another ARTEX-family intrusion moving through cloud accounts with stolen keys</sub>
- `2026-11-10` [Chainstack: an ARTEX-driven intrusion used an unauthenticated internal MCP tool server with cluster-admin rights to reach production](2026-11-10-chainstack-artex-unauthenticated-mcp-server.md)<br>  <sub>An ARTEX intrusion reaching production disclosed the same day</sub>
- `2026-10-06` [An open-source agentic pen-test tool (ARTEX) is tied to breaches at seven South Korean banks](../2026-10/2026-10-06-artex-ai-south-korea-banks.md)<br>  <sub>The ARTEX case after which the original project went closed-source</sub>

---

[← 2026-11 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-11/2026-11-10-antifox-artex-fork-iis-to-aws-secrets.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
