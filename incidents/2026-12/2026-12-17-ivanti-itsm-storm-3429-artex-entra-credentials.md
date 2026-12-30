---
id: 2026-12-17-ivanti-itsm-storm-3429-artex-entra-credentials
title: "Ivanti takes its whole ITSM cloud offline after an automated attack it attributes to AI tooling including ARTEX; Storm-3429 used the customer credentials stored there to enter Microsoft Entra tenants and read mailboxes"
title_zh: "Ivanti 将整个 ITSM 云下线，称遭到源自 AI 工具（至少包括 ARTEX）的自动化攻击；Storm-3429 用其中存放的客户凭据进入 Microsoft Entra 租户并读取邮箱"
title_ja: "IvantiがITSMクラウドを全面停止、ARTEXを含むAIツールによる自動攻撃と説明　Storm-3429は保管されていた顧客の認証情報でMicrosoft Entraテナントに侵入しメールボックスを読み取った"
title_ko: "Ivanti, ARTEX를 포함한 AI 도구발 자동화 공격이라며 ITSM 클라우드 전체 중단… Storm-3429는 그곳에 저장된 고객 자격 증명으로 Microsoft Entra 테넌트에 들어가 메일함을 읽어"
title_de: "Ivanti nimmt seine gesamte ITSM-Cloud nach einem automatisierten Angriff vom Netz, den es KI-Werkzeugen einschließlich ARTEX zuschreibt; Storm-3429 drang mit den dort gespeicherten Kundenzugangsdaten in Microsoft-Entra-Mandanten ein und las Postfächer"
title_fr: "Ivanti met hors ligne tout son cloud ITSM après une attaque automatisée qu'il attribue à des outils d'IA, dont ARTEX ; Storm-3429 a utilisé les identifiants clients qui y étaient stockés pour entrer dans des locataires Microsoft Entra et lire des boîtes aux lettres"
title_es: "Ivanti desconecta toda su nube ITSM tras un ataque automatizado que atribuye a herramientas de IA, entre ellas ARTEX; Storm-3429 usó las credenciales de clientes guardadas allí para entrar en inquilinos de Microsoft Entra y leer buzones"
date: 2026-12-17
date_end: 2026-12-21
date_raw: "2026-12-17 (Ivanti: first suspicious activity, WAZ environment) to 2026-12-21 (all ITSM cloud environments suspended; last day of actor activity Microsoft describes); Microsoft's earliest customer-tenant sign-in is 2026-12-18 08:13 UTC"
date_precision: day

kind: incident
type: [WEAPON, CRED, EXFIL]
severity: critical
confidence: A
real_harm: true
ai_involvement: confirmed

region: [GLOBAL]

summary: |
  **On 21 December 2026 Ivanti suspended every cloud environment of its IT Service Management (ITSM) product after intruders reached a database holding credentials that customers had shared with the service.** Ivanti's advisory, a login-gated page quoted here through the press, says: "This has been an automated attack originating from AI tooling, including at least ARTEX, that has abused legitimate functionality", and that it does not believe a zero-day was used. Microsoft tracks the actor as Storm-3429 and words the AI part as an assessment: "we assess that the actor used an agentic offensive framework (AOF) to automate it"; it does not name ARTEX as the tool. Microsoft saw the stolen application secrets used to sign in to customers' Entra ID tenants, map them through Microsoft Graph, search mailboxes and retrieve messages; in some tenants the actor added its own client secrets and certificates, and in a subset it took Azure storage keys and Kubernetes cluster admin credentials. Attempted and confirmed harm are different counts: Ivanti says hundreds of customers reported attempted exploitation, but speaks of only "a handful of customers" whose data may have been affected and one customer whose ticket data was compromised. Neither company says how many tenants were actually entered. First activity is dated 17 December by Ivanti in its own cloud and 18 December by Microsoft in a customer tenant. How the database was reached is not public, and the service was still suspended on 27 December.

summary_zh: |
  **2026 年 12 月 21 日，Ivanti 暂停了其 IT 服务管理（ITSM）产品的全部云环境，此前入侵者访问了一个存放客户共享给该服务的凭据的数据库。** Ivanti 的公告需要登录才能查看，本条通过媒体转引，其中称：“这是一次源自 AI 工具（至少包括 ARTEX）的自动化攻击，滥用了合法功能”，并表示不认为攻击使用了零日漏洞。Microsoft 将该攻击者追踪为 Storm-3429，对 AI 部分的措辞是评估：“我们评估认为，该攻击者使用了 agentic 攻击框架（AOF）来实现自动化”，并未点名 ARTEX 就是所用工具。Microsoft 观察到，被盗的应用密钥被用来登录客户的 Entra ID 租户，通过 Microsoft Graph 摸清租户情况，搜索邮箱并取回邮件；在部分租户中，攻击者添加了自己的客户端密钥和证书，在其中一小部分租户中还取走了 Azure 存储密钥和 Kubernetes 集群管理员凭据。“尝试利用”与“确认受害”是两个不同的数字：Ivanti 称有数百家客户报告遭到利用尝试，但数据可能受影响的只有“少数几家客户”，工单数据确认遭入侵的只有一家。两家公司都没有说明实际有多少租户被进入。关于最早的活动，Ivanti 给出的是 12 月 17 日（在其自己的云中），Microsoft 给出的是 12 月 18 日（在客户租户中）。攻击者如何访问到该数据库尚未公开，截至 12 月 27 日服务仍处于暂停状态。

summary_ja: |
  **2026年12月21日、IvantiはITサービス管理（ITSM）製品のクラウド環境をすべて停止した。顧客が同サービスに預けた認証情報を保管するデータベースに侵入者が到達したためである。** Ivantiの勧告はログインが必要なページで、本記録では報道経由で引用する。そこには「これはAIツール（少なくともARTEXを含む）に由来する自動化された攻撃であり、正規の機能を悪用した」とあり、ゼロデイが使われたとは考えていないとしている。Microsoftはこの攻撃者をStorm-3429として追跡し、AIに関する部分は「攻撃者はエージェント型攻撃フレームワーク（AOF）を使って自動化したと評価している」と評価として述べており、使われたツールとしてARTEXの名は挙げていない。Microsoftによれば、盗まれたアプリケーションシークレットは顧客のEntra IDテナントへのサインイン、Microsoft Graphによるテナントの把握、メールボックスの検索とメッセージの取得に使われた。一部のテナントでは攻撃者が独自のクライアントシークレットや証明書を追加し、さらにその一部ではAzureストレージのキーとKubernetesクラスターの管理者認証情報を取得した。試行と確認済みの被害は別の数字である。Ivantiは数百の顧客から悪用の試みの報告を受けたとする一方、データに影響が及んだ可能性があるのは「ごく少数の顧客」、チケットデータの侵害が確認されたのは1社だけだとしている。実際に侵入されたテナントの数は両社とも明らかにしていない。最初の活動は、Ivantiが自社クラウドで12月17日、Microsoftが顧客テナントで12月18日としている。データベースへの到達経路は公表されておらず、12月27日時点でもサービスは停止したままである。

summary_ko: |
  **2026년 12월 21일 Ivanti는 고객이 맡긴 자격 증명을 보관하던 데이터베이스에 침입자가 접근하자 IT 서비스 관리(ITSM) 제품의 모든 클라우드 환경을 중단했다.** Ivanti의 공지는 로그인이 필요한 페이지여서 이 기록에서는 언론 보도를 통해 인용한다. 공지는 "이는 최소한 ARTEX를 포함한 AI 도구에서 비롯된 자동화 공격으로, 정상 기능을 악용했다"고 밝히고, 제로데이가 쓰였다고 보지 않는다고 했다. Microsoft는 이 행위자를 Storm-3429로 추적하며 AI 관련 부분은 "행위자가 에이전트형 공격 프레임워크(AOF)를 사용해 이를 자동화한 것으로 평가한다"고 평가 형태로 표현했고, 사용된 도구로 ARTEX를 지목하지는 않았다. Microsoft에 따르면 탈취된 애플리케이션 시크릿은 고객의 Entra ID 테넌트에 로그인하고, Microsoft Graph로 테넌트를 파악하고, 메일함을 검색해 메시지를 가져오는 데 쓰였다. 일부 테넌트에서는 행위자가 자체 클라이언트 시크릿과 인증서를 추가했고, 그중 일부에서는 Azure 스토리지 키와 Kubernetes 클러스터 관리자 자격 증명까지 가져갔다. 시도와 확인된 피해는 서로 다른 수치다. Ivanti는 수백 곳의 고객이 악용 시도를 신고했다고 했지만, 데이터가 영향을 받았을 수 있는 곳은 "소수의 고객"이고 티켓 데이터가 침해된 곳은 한 곳이라고 했다. 실제로 침입당한 테넌트 수는 두 회사 모두 밝히지 않았다. 최초 활동 시점은 Ivanti가 자사 클라우드 기준 12월 17일, Microsoft가 고객 테넌트 기준 12월 18일로 제시했다. 데이터베이스에 어떻게 접근했는지는 공개되지 않았으며, 12월 27일에도 서비스는 중단된 상태였다.

summary_de: |
  **Am 21. Dezember 2026 setzte Ivanti sämtliche Cloud-Umgebungen seines Produkts IT Service Management (ITSM) aus, nachdem Eindringlinge eine Datenbank mit Zugangsdaten erreicht hatten, die Kunden dem Dienst anvertraut hatten.** In Ivantis Sicherheitshinweis, einer nur nach Anmeldung lesbaren Seite, die hier über Presseberichte zitiert wird, heißt es: "Dies war ein automatisierter Angriff, der von KI-Werkzeugen ausging, darunter mindestens ARTEX, und legitime Funktionen missbraucht hat"; an einen Zero-Day glaubt Ivanti nicht. Microsoft führt den Akteur als Storm-3429 und formuliert den KI-Anteil als Einschätzung: "Wir gehen davon aus, dass der Akteur ein agentisches Angriffs-Framework (AOF) zur Automatisierung eingesetzt hat"; ARTEX nennt es nicht als das verwendete Werkzeug. Microsoft beobachtete, wie mit den gestohlenen Anwendungsgeheimnissen Anmeldungen an Entra-ID-Mandanten von Kunden erfolgten, die Mandanten über Microsoft Graph erkundet, Postfächer durchsucht und Nachrichten abgerufen wurden; in einigen Mandanten fügte der Akteur eigene Client-Secrets und Zertifikate hinzu, in einem Teil davon holte er Azure-Speicherschlüssel und Administratorzugangsdaten für Kubernetes-Cluster. Versuchter und bestätigter Schaden sind verschiedene Zahlen: Laut Ivanti meldeten Hunderte Kunden Ausnutzungsversuche, doch nur bei "einer Handvoll Kunden" könnten Daten betroffen sein, und nur bei einem Kunden wurden Ticketdaten kompromittiert. Wie viele Mandanten tatsächlich betreten wurden, sagt keines der beiden Unternehmen. Die erste Aktivität datiert Ivanti in der eigenen Cloud auf den 17. Dezember, Microsoft in einem Kundenmandanten auf den 18. Dezember. Wie die Datenbank erreicht wurde, ist nicht öffentlich; am 27. Dezember war der Dienst weiterhin ausgesetzt.

summary_fr: |
  **Le 21 décembre 2026, Ivanti a suspendu tous les environnements cloud de son produit de gestion des services informatiques (ITSM), après que des intrus ont atteint une base contenant des identifiants que les clients avaient confiés au service.** L'avis d'Ivanti, une page accessible uniquement après connexion et citée ici par l'intermédiaire de la presse, indique : « Il s'agit d'une attaque automatisée provenant d'outils d'IA, dont au moins ARTEX, qui a détourné des fonctions légitimes », et précise qu'Ivanti ne pense pas qu'une faille zero-day ait été utilisée. Microsoft suit l'acteur sous le nom de Storm-3429 et présente la part de l'IA comme une évaluation : « nous estimons que l'acteur a utilisé un cadre offensif agentique (AOF) pour l'automatiser » ; il ne désigne pas ARTEX comme l'outil employé. Microsoft a vu les secrets d'application volés servir à se connecter aux locataires Entra ID de clients, à les cartographier via Microsoft Graph, à fouiller des boîtes aux lettres et à récupérer des messages ; dans certains locataires, l'acteur a ajouté ses propres secrets client et certificats, et dans une partie d'entre eux il a pris des clés de stockage Azure et des identifiants d'administrateur de clusters Kubernetes. Tentatives et dommages confirmés sont deux décomptes distincts : selon Ivanti, des centaines de clients ont signalé des tentatives d'exploitation, mais seule « une poignée de clients » pourrait avoir vu ses données touchées, et les données de tickets d'un seul client ont été compromises. Aucune des deux entreprises n'indique combien de locataires ont réellement été pénétrés. La première activité est datée du 17 décembre par Ivanti, dans son propre cloud, et du 18 décembre par Microsoft, dans un locataire client. La manière dont la base a été atteinte n'est pas publique, et le service était toujours suspendu le 27 décembre.

summary_es: |
  **El 21 de diciembre de 2026 Ivanti suspendió todos los entornos en la nube de su producto de gestión de servicios de TI (ITSM) después de que unos intrusos llegaran a una base de datos con credenciales que los clientes habían compartido con el servicio.** El aviso de Ivanti, una página que exige iniciar sesión y que aquí se cita a través de la prensa, dice: «Se trata de un ataque automatizado originado en herramientas de IA, incluida al menos ARTEX, que ha abusado de funciones legítimas», y añade que no cree que se usara una vulnerabilidad de día cero. Microsoft rastrea al actor como Storm-3429 y formula la parte de la IA como una evaluación: «evaluamos que el actor usó un marco ofensivo agéntico (AOF) para automatizarla»; no señala a ARTEX como la herramienta empleada. Microsoft vio cómo los secretos de aplicación robados se usaban para iniciar sesión en inquilinos de Entra ID de clientes, cartografiarlos mediante Microsoft Graph, buscar en buzones y recuperar mensajes; en algunos inquilinos el actor añadió sus propios secretos de cliente y certificados, y en una parte de ellos obtuvo claves de almacenamiento de Azure y credenciales de administrador de clústeres de Kubernetes. Los intentos y el daño confirmado son cifras distintas: Ivanti afirma que cientos de clientes comunicaron intentos de explotación, pero habla solo de «un puñado de clientes» cuyos datos pudieron verse afectados y de un cliente cuyos datos de tickets fueron comprometidos. Ninguna de las dos empresas dice en cuántos inquilinos se entró realmente. Ivanti fecha la primera actividad el 17 de diciembre, en su propia nube, y Microsoft el 18 de diciembre, en el inquilino de un cliente. No se ha hecho público cómo se llegó a la base de datos, y el servicio seguía suspendido el 27 de diciembre.

sources:
  - url: https://www.microsoft.com/en-us/security/blog/2026/12/22/storm-3429-aofs-targets-ivanti-integration-credentials-microsoft-graph-reconnaissance-mailbox-access/
    label: "Microsoft Security Blog: Storm-3429 uses AOFs and targets Ivanti integration credentials for Microsoft Graph reconnaissance and mailbox access (2026-12-22)"
  - url: https://status.ivanticloud.com/incidents/7s1snlgcr914
    label: "Ivanti Cloud Status: Ivanti IT Service Management Down (opened 2026-12-21 03:22 UTC; still open 2026-12-23)"
  - url: https://www.theregister.com/security/2026/12/22/ivanti-down-and-out-pulls-it-service-management-cloud-offline-after-ai-powered-attack/5318108
    label: "The Register: Ivanti down and out: Pulls IT service management cloud offline after AI-powered attack (2026-12-22; quotes the Ivanti advisory)"
  - url: https://thehackernews.com/2026/12/microsoft-links-ivanti-credential-abuse.html
    label: "The Hacker News: Microsoft Links Ivanti Credential Abuse to Suspected AI-Assisted Storm-3429 Campaign (2026-12-22; quotes the advisory's 22 December update)"
  - url: https://www.bleepingcomputer.com/news/security/ivanti-suspends-itsm-cloud-environments-after-ai-powered-cyberattack/
    label: "BleepingComputer: Ivanti shuts down ITSM cloud services after AI-driven cyberattack (2026-12-22)"
  - url: https://cyberscoop.com/ivanti-itsm-cloud-offline-artex-ai-attack-storm-3429/
    label: "CyberScoop: Ivanti takes ITSM cloud offline after automated attack using AI tools (2026-12-22)"
  - url: https://www.nomios.co.uk/news-blog/ivanti-itsm-incident-nomios-soc-findings-guidance/
    label: "Nomios UK CDOC: Ivanti ITSM incident: Nomios SOC findings and guidance (2026-12-21; own telemetry)"
  - url: https://www.nomios.co.uk/news-blog/ivanti-itsm-incident-technical-analysis/
    label: "Nomios UK CDOC: Ivanti ITSM incident: Technical analysis, Microsoft 365 threat hunting and remediation guidance (2026-12-22)"
  - url: https://www.securityweek.com/ivanti-halts-itsm-cloud-in-response-to-ai-assisted-cyberattack/
    label: "SecurityWeek: Ivanti Halts ITSM Cloud in Response to AI-Assisted Cyberattack (2026-12-22)"
  - url: https://status.ivanticloud.com/incidents/zjskqxlv6tcq
    label: "Ivanti Cloud Status: follow-up notice on the ITSM and IT Asset Management disruption (2026-12-27 19:33 UTC; \"The original service disruption remains ongoing\")"
  - url: https://www.obsidiansecurity.com/incident-watch/ivanti-integration-suspicious-client-secret-sign-ins-in-multiple-customer-tenants
    label: "Obsidian Security: suspicious client-secret sign-ins to Ivanti integration applications in multiple customer tenants (2026-12-21; own telemetry)"
  - url: https://thehackernews.com/2026/12/hackers-behind-ivanti-breach-signed-in.html
    label: "The Hacker News: Hackers Behind Ivanti Breach Signed In to Microsoft Tenants Using App Secrets They Created (2026-12-23; FedRAMP environment status)"
  - url: https://uwm.edu/outages/list/ivanti-neurons-global-outage/
    label: "University of Wisconsin-Milwaukee: Ivanti Neurons Global Outage, customer notice (entries of 2026-12-23 and 2026-12-28)"
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.45"
---

# Ivanti takes its whole ITSM cloud offline after an automated attack it attributes to AI tooling including ARTEX; Storm-3429 used the customer credentials stored there to enter Microsoft Entra tenants and read mailboxes

![severity: critical](https://img.shields.io/badge/severity-critical-88091D?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

## Summary

**On 21 December 2026 Ivanti suspended every cloud environment of its IT Service Management (ITSM) product after intruders reached a database holding credentials that customers had shared with the service.** Ivanti's advisory, a login-gated page quoted here through the press, says: "This has been an automated attack originating from AI tooling, including at least ARTEX, that has abused legitimate functionality", and that it does not believe a zero-day was used. Microsoft tracks the actor as Storm-3429 and words the AI part as an assessment: "we assess that the actor used an agentic offensive framework (AOF) to automate it"; it does not name ARTEX as the tool. Microsoft saw the stolen application secrets used to sign in to customers' Entra ID tenants, map them through Microsoft Graph, search mailboxes and retrieve messages; in some tenants the actor added its own client secrets and certificates, and in a subset it took Azure storage keys and Kubernetes cluster admin credentials. Attempted and confirmed harm are different counts: Ivanti says hundreds of customers reported attempted exploitation, but speaks of only "a handful of customers" whose data may have been affected and one customer whose ticket data was compromised. Neither company says how many tenants were actually entered. First activity is dated 17 December by Ivanti in its own cloud and 18 December by Microsoft in a customer tenant. How the database was reached is not public, and the service was still suspended on 27 December.

## Attack chain

```mermaid
flowchart LR
    A["Automated attack 'originating from AI<br/>tooling, including at least ARTEX' (Ivanti)<br/>abuses legitimate ITSM functionality"]:::entry
    B["Ivanti ITSM database holding<br/>customer-shared credentials accessed<br/>(how it was reached is not public)"]:::step
    C["Storm-3429 signs in to customers' Entra<br/>tenants as their Ivanti integrations;<br/>no user sign-in, no MFA prompt"]:::step
    D["Graph reconnaissance, mailbox search and<br/>message retrieval; new secrets added in some<br/>tenants; Azure storage and AKS keys in a subset"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**What happened at Ivanti.** Ivanti ITSM (formerly Neurons for ITSM) is a cloud help-desk platform. According to the advisory as reported by CyberScoop, BleepingComputer and Nomios, the first suspicious activity appeared on 17 December in Ivanti's Washington (WAZ) region. Ivanti stopped its VPN, BIDS and Anonymous User services; by 20 December suspicious logins, initially from Hong Kong, China and Singapore, had surfaced in additional environments, and Ivanti suspended all ITSM cloud environments on 21 December. Its status page opened the incident at 03:22 UTC that day and still said on 23 December that Ivanti "has proactively suspended ITSM service". A follow-up notice on 27 December (19:33 UTC) says: "The original service disruption remains ongoing". It lists 13 affected environments and covers IT Asset Management as well as ITSM; Ivanti says it will now post less often and send customers to its knowledge-base article for changes. The Hacker News reports that a separate FedRAMP environment stayed online with no impact observed. Ivanti gives no restoration date and, The Register reports, says the nature of the attack ruled out switching customers to its disaster-recovery infrastructure. One customer, the University of Wisconsin-Milwaukee, wrote on 23 December that "Ivanti confirmed that a rebuild of its core infrastructure is required", and on 28 December that recovery and rebuild work would extend into January 2027 with no confirmed date. Its 28 December entry also says forensic analysis indicates customer data "has not been impacted", which does not match the possible and confirmed cases Ivanti describes below. On 30 December Ivanti's status page still showed all 13 environments in major outage and did not mention a rebuild.

**What was taken.** Ivanti says a database storing credentials that customers shared with ITSM was accessed. The Hacker News reproduces the list of credential kinds customers are told to rotate: Exchange and Microsoft Graph client secrets, Entra ID and SSO secrets, LDAP and SAML material, database passwords, API keys for connected products and others. On 22 December Ivanti clarified that, for all commercial ITSM customers, these credentials "should be considered compromised and should be rotated". It has not said how the database was reached.

**The AI attribution, by who said it.** *Ivanti*, the breached vendor, states it outright: "This has been an automated attack originating from AI tooling, including at least ARTEX, that has abused legitimate functionality", and "At this time, we do not believe that there is a Zero-day vulnerability being used in these attacks" (quoted by The Register). *Microsoft* uses the language of assessment: "we assess that the actor used an agentic offensive framework (AOF) to automate it". Its post on Storm-3429 mentions ARTEX only in general product guidance and does not say Storm-3429 ran it. Some coverage blurs the two: BleepingComputer writes that Microsoft was "confirming" AOF use, and SecurityWeek writes that the attack was "likely" using ARTEX. None of the sources read for this record gives the technical evidence that ties ARTEX to the intrusion; Microsoft describes scripted clients, evenly rotated IP addresses and a search-then-retrieve sequence "consistent with an automated workflow".

**What Microsoft saw in customer tenants.** The actor signed in as the organisations' own Ivanti integrations, using client secrets, so no user sign-in or MFA prompt was involved; most attempts succeeded, which Microsoft says strongly suggests the secrets were already in hand. The main wave came from 23 IP addresses in one autonomous system, all geolocating to Hong Kong, each used against 13 to 24 tenants. The actor typically moved from sign-in to reconnaissance within minutes. It listed users, groups, roles and applications, searched mailboxes for terms such as "password", "secret" and "VPN", and retrieved the full content of selected messages. In multiple tenants it added client secrets (those Microsoft could verify expire in December 2028) and certificates (January 2027) to *other* applications, although most such requests failed, and later signed in with several of them. In a subset of tenants it obtained storage account keys and AKS cluster admin credentials. Azure also accepted a request to run a command on a virtual machine; Microsoft cannot confirm that the command ran.

**Two independent views.** Nomios's UK security operations centre saw matching activity in its own monitoring: two Ivanti-linked applications authenticated from Hong Kong hosting infrastructure, followed by tenant reconnaissance, a failed attempt to list Global Administrators (HTTP 403), and searches of a shared mailbox whose results were then opened one by one. In that investigation every request was a read, and no new credentials, owners or permissions were added, so persistence did not occur everywhere.

Obsidian Security recorded the same minutes in its customers' logs. Between 01:36:28 and 01:37:27 UTC on 20 December, sign-ins with client secrets hit Ivanti-related applications in three organisations, and Entra ID accepted a secret and issued tokens in each; a fourth organisation saw only failed attempts. The nine source addresses were all in one network (ASN 132203, Aceville and Tencent Cloud hosting). About 17 hours later the same client came back, but all three organisations had disabled the application by then and every attempt was rejected.

**Attempted versus confirmed.** The figures in circulation measure different things:

| Statement | Who says it | What it measures |
|---|---|---|
| "reports from hundreds of customers who have seen attempted exploitation using these compromised credentials" | Ivanti, 22 December update, quoted by The Hacker News | **Attempts**, not breaches |
| Credentials used "on a limited number of customers' environments" | Ivanti, quoted by The Hacker News | Reported use of the credentials; no number |
| "a handful of customers whose data may have been impacted" | Ivanti, quoted by BleepingComputer and The Hacker News | Possible data impact |
| No compromise of ticket data inside ITSM "for all but one" customer | Ivanti, 22 December, reported by The Hacker News | One customer's ticket data |
| Each of 23 addresses used against 13 to 24 tenants; mail retrieved and credentials added "in some tenants" | Microsoft | Observed targeting and access; no total of tenants entered |

This record therefore does not say that hundreds of organisations were breached. What is confirmed is unauthorised access to Ivanti's credential database and to multiple customer tenants.

**When it started.** The accounts give different dates because they look from different places:

| Date (UTC) | Event | Source |
|---|---|---|
| 17 December | First suspicious activity, in Ivanti's own WAZ environment | Ivanti, via CyberScoop, The Register and Nomios |
| 18 December, 08:13 | Earliest successful sign-in to a customer tenant that Microsoft observed; its blog says it has investigated the campaign "Since December 18, 2026" | Microsoft blog, 22 December |
| 19 December | "Since December 19, Microsoft has detected a campaign" | Microsoft's earlier post on X, quoted by BleepingComputer |
| 19 December, 22:16 | Broad sign-in wave begins, lasting about seven and a half hours, with a burst from 01:35 to 01:40 on 20 December | Microsoft blog |
| 20 December, about 01:30 to 01:38 | First activity in Nomios's monitoring; accepted sign-ins in three organisations monitored by Obsidian | Nomios, 21 and 22 December; Obsidian, 21 December |
| 20 December | Ivanti sees activity in additional environments | Ivanti, via BleepingComputer |
| 21 December, 03:20 | Advisory published; all ITSM cloud environments suspended | Microsoft's timeline; Ivanti status page (03:22) |

The record is dated to 17 December, the earliest date given by the breached vendor. Microsoft likewise tells customers to review logs from 17 December.

**How the Ivanti advisory was read.** The advisory (`hub.ivanti.com`, "Ivanti IT Service Management Security Incident") is a script-rendered page that Ivanti's status page marks "Login required". It could not be opened for this record, directly or through a text proxy. Every Ivanti quotation here comes from the media and Nomios reports listed below, except the status-page text. The "hundreds of customers" sentence was found in The Hacker News only.

**What is not known.** How the attackers reached the database; how many tenants were entered; who the victims are; who Storm-3429 is (Microsoft calls it an "emerging cluster" and names no country or motive); and what evidence ties ARTEX to the intrusion. BleepingComputer notes that Ivanti patched a maximum-severity ITSM flaw shortly before; no source read here links that flaw to this incident, and Ivanti believes no zero-day was involved.

**How it is graded.** `incident`: a real intrusion acknowledged by the vendor and observed by Microsoft and a third-party SOC. `WEAPON`: attackers used agentic tooling to automate it. `CRED`: the haul was customers' integration credentials, then used to get more. `EXFIL`: Microsoft saw message contents and Azure keys retrieved. `critical` under trigger 1: confirmed damage across multiple organisations through a shared supplier, plus the shutdown of a whole cloud service; the attempted-exploitation figure is not needed for this grade. `confidence: A`: statements from the breached vendor and from Microsoft, with independent telemetry from Nomios and Obsidian. `ai_involvement: confirmed` rests on Ivanti's own unhedged statement; Microsoft's separate finding is an assessment and is recorded as such.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | Microsoft Security Blog: Storm-3429 uses AOFs and targets Ivanti integration credentials for Microsoft Graph reconnaissance and mailbox access (2026-12-22) | <https://www.microsoft.com/en-us/security/blog/2026/12/22/storm-3429-aofs-targets-ivanti-integration-credentials-microsoft-graph-reconnaissance-mailbox-access/> |
| 2 | Ivanti Cloud Status: Ivanti IT Service Management Down (opened 2026-12-21 03:22 UTC; still open 2026-12-23) | <https://status.ivanticloud.com/incidents/7s1snlgcr914> |
| 3 | The Register: Ivanti down and out: Pulls IT service management cloud offline after AI-powered attack (2026-12-22; quotes the Ivanti advisory) | <https://www.theregister.com/security/2026/12/22/ivanti-down-and-out-pulls-it-service-management-cloud-offline-after-ai-powered-attack/5318108> |
| 4 | The Hacker News: Microsoft Links Ivanti Credential Abuse to Suspected AI-Assisted Storm-3429 Campaign (2026-12-22; quotes the advisory's 22 December update) | <https://thehackernews.com/2026/12/microsoft-links-ivanti-credential-abuse.html> |
| 5 | BleepingComputer: Ivanti shuts down ITSM cloud services after AI-driven cyberattack (2026-12-22) | <https://www.bleepingcomputer.com/news/security/ivanti-suspends-itsm-cloud-environments-after-ai-powered-cyberattack/> |
| 6 | CyberScoop: Ivanti takes ITSM cloud offline after automated attack using AI tools (2026-12-22) | <https://cyberscoop.com/ivanti-itsm-cloud-offline-artex-ai-attack-storm-3429/> |
| 7 | Nomios UK CDOC: Ivanti ITSM incident: Nomios SOC findings and guidance (2026-12-21; own telemetry) | <https://www.nomios.co.uk/news-blog/ivanti-itsm-incident-nomios-soc-findings-guidance/> |
| 8 | Nomios UK CDOC: Ivanti ITSM incident: Technical analysis, Microsoft 365 threat hunting and remediation guidance (2026-12-22) | <https://www.nomios.co.uk/news-blog/ivanti-itsm-incident-technical-analysis/> |
| 9 | SecurityWeek: Ivanti Halts ITSM Cloud in Response to AI-Assisted Cyberattack (2026-12-22) | <https://www.securityweek.com/ivanti-halts-itsm-cloud-in-response-to-ai-assisted-cyberattack/> |
| 10 | Ivanti Cloud Status: follow-up notice on the ITSM and IT Asset Management disruption (2026-12-27 19:33 UTC; "The original service disruption remains ongoing") | <https://status.ivanticloud.com/incidents/zjskqxlv6tcq> |
| 11 | Obsidian Security: suspicious client-secret sign-ins to Ivanti integration applications in multiple customer tenants (2026-12-21; own telemetry) | <https://www.obsidiansecurity.com/incident-watch/ivanti-integration-suspicious-client-secret-sign-ins-in-multiple-customer-tenants> |
| 12 | The Hacker News: Hackers Behind Ivanti Breach Signed In to Microsoft Tenants Using App Secrets They Created (2026-12-23; FedRAMP environment status) | <https://thehackernews.com/2026/12/hackers-behind-ivanti-breach-signed-in.html> |
| 13 | University of Wisconsin-Milwaukee: Ivanti Neurons Global Outage, customer notice (entries of 2026-12-23 and 2026-12-28) | <https://uwm.edu/outages/list/ivanti-neurons-global-outage/> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-12-17` → `2026-12-21` (raw: 2026-12-17 (Ivanti: first suspicious activity, WAZ environment) to 2026-12-21 (all ITSM cloud environments suspended; last day of actor activity Microsoft describes); Microsoft's earliest customer-tenant sign-in is 2026-12-18 08:13 UTC, precision `day`) |
| Kind | Real incident `incident` |
| Type | [`WEAPON`](../../taxonomy/types.md#weapon) [`CRED`](../../taxonomy/types.md#cred) [`EXFIL`](../../taxonomy/types.md#exfil) |
| Severity | **Critical** `critical` |
| Confidence | **A** — Microsoft's own report and Ivanti's status page; Ivanti's advisory as quoted by several outlets; independent telemetry from Nomios and Obsidian |
| Real harm | Yes — Ivanti's credential database accessed, multiple customer tenants entered, mail retrieved, and the whole ITSM cloud taken offline; "hundreds" refers to attempts only |
| AI involvement | Confirmed `confirmed` — Ivanti: "AI tooling, including at least ARTEX"; Microsoft: "we assess" an agentic offensive framework was used, tool not named |
| Region | [Global](../../regions/global.md) |
| Archive ID | `2026-12-17-ivanti-itsm-storm-3429-artex-entra-credentials` |

<sub>**Why this classification:** A supplier's credential store was breached in an attack the supplier itself attributes to AI tooling including ARTEX (`WEAPON`), the stolen integration credentials were used against customers' Entra tenants (`CRED`), and mail and Azure keys were retrieved (`EXFIL`). `critical` for confirmed damage across multiple organisations through one supplier, not for the count of attempted exploitation. `confidence: A`: vendor and Microsoft statements with independent SOC telemetry. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Offensive AI capability evolution](../../topics/offensive-ai.md)

**Related records:**

- `2026-10-21` [Microsoft ties the ConnectWise supply-chain compromise to Storm-0940 driving attacks with the ARTEX agentic AI framework](../2026-10/2026-10-21-storm-0940-artex-connectwise-supply-chain.md)<br>  <sub>The closest precedent: a supplier's application credentials used to enter customers' Microsoft 365 tenants without MFA, then new credentials added for persistence; a different actor</sub>
- `2026-11-05` [Microsoft: ARTEX agents mine public GitHub for leaked application secrets and sign in as service principals; in one case, five minutes from search to Key Vault exfiltration](../2026-11/2026-11-05-microsoft-agentic-ai-tooling-exposed-secrets.md)<br>  <sub>The same service-principal sign-in technique, with secrets found on GitHub instead of in a supplier's database</sub>
- `2026-12-03` [Triple Whale says AI agents using the ARTEX framework breached it: shopper data of about a third of its e-commerce clients exposed, and CRM contacts for up to 74,000 merchants taken and used for phishing](2026-12-03-triple-whale-artex-ai-agents-breach.md)<br>  <sub>Another vendor that itself named ARTEX, with the harm falling on its customers</sub>

---

[← 2026-12 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-12/2026-12-17-ivanti-itsm-storm-3429-artex-entra-credentials.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
