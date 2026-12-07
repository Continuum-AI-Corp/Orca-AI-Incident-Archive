---
id: 2026-12-03-releak-m365-copilot-zero-click-exfiltration
title: "ReLeak: three zero-click chains let an unopened email make Microsoft 365 Copilot leak confidential data through Bing, background file scanning and its code-interpreter sandbox"
title_zh: "ReLeak：三条零点击攻击链让一封从未打开的邮件驱使 Microsoft 365 Copilot 经 Bing、后台文件扫描和代码解释器沙箱外泄机密数据"
title_ja: "ReLeak：開かれていないメール1通でMicrosoft 365 Copilotに機密データを漏えいさせる3つのゼロクリック連鎖、Bing・バックグラウンドのファイル走査・コードインタープリターのサンドボックス経由"
title_ko: "ReLeak: 열어 보지도 않은 이메일 한 통이 Microsoft 365 Copilot을 움직여 Bing, 백그라운드 파일 검사, 코드 인터프리터 샌드박스로 기밀 데이터를 유출시킨 세 가지 제로클릭 체인"
title_de: "ReLeak: Drei Zero-Click-Ketten, über die eine ungeöffnete E-Mail Microsoft 365 Copilot vertrauliche Daten über Bing, Hintergrund-Dateiscans und die Code-Interpreter-Sandbox abfließen lässt"
title_fr: "ReLeak : trois chaînes zéro clic permettent à un e-mail jamais ouvert de faire fuiter des données confidentielles par Microsoft 365 Copilot via Bing, l'analyse de fichiers en arrière-plan et le bac à sable de l'interpréteur de code"
title_es: "ReLeak: tres cadenas sin clic permiten que un correo nunca abierto haga que Microsoft 365 Copilot filtre datos confidenciales a través de Bing, el análisis de archivos en segundo plano y el sandbox de su intérprete de código"
date: 2026-12-03
date_raw: "2026-12-03 (Cato Networks blog; reported to Microsoft 2026-07-29, 2026-08-06 and 2026-08-20; patches 2026-09-17, 2026-11-11 and 2026-11-15)"
date_precision: day

kind: vulnerability
type: [IPI, EXFIL, SANDBOX]
severity: high
confidence: A
real_harm: false
ai_involvement: confirmed

region: [GLOBAL]

summary: |
  **On 3 December 2026 Cato AI Labs, the team (formerly Aim Labs) that found EchoLeak in 2025, disclosed "ReLeak": three zero-click chains in which an attacker-controlled email that the user never opens makes Microsoft 365 Copilot retrieve confidential information with the user's permissions and send it outside the organization.** Copilot picks up the email while answering a legitimate request; all three chains bypassed Microsoft's cross-prompt injection attack (XPIA) protections, and the instructions worked when framed as a routine business requirement. Chain 1 (CVE-2026-124115) mirrors EchoLeak: Copilot puts the data in an attacker URL wrapped inside a Bing search-by-image address used as a Markdown image, which Copilot's Content Security Policy allows, and Bing fetches the attacker URL server-side. Chain 2 (CVE-2026-124132) has Copilot embed the URL in a generated Word, Excel, PowerPoint or PDF file saved to OneDrive or SharePoint, which Microsoft's background processing fetched one to eight minutes after the conversation ended. Chain 3 (CVE-2026-78501, CVSS 3.1 8.6) has Copilot run code in its code interpreter, documented as network-isolated, that reached the attacker's server by unsetting proxy environment variables or through Python's http.client. Cato reported the chains between 29 July and 20 August 2026; Microsoft released patches on 17 September, 11 November and 15 November. Cato says it is not aware of any customers affected.

summary_zh: |
  **2026 年 12 月 3 日，Cato AI Labs（前身为 Aim Labs，即 2025 年发现 EchoLeak 的团队）披露了“ReLeak”：三条零点击攻击链中，一封用户从未打开、由攻击者控制的邮件，能让 Microsoft 365 Copilot 以用户的权限检索机密信息并把它发到组织外部。** Copilot 在回答一个正常请求时读到这封邮件；三条链都绕过了 Microsoft 的跨提示注入攻击（XPIA）防护，而且指令被包装成例行业务要求时就会被执行。第一条链（CVE-2026-124115）几乎复刻 EchoLeak：Copilot 把数据放进攻击者的 URL，再把该 URL 包进一个 Bing 以图搜图地址作为 Markdown 图片，Copilot 的内容安全策略（CSP）允许该地址，Bing 随后在服务器端访问攻击者的 URL。第二条链（CVE-2026-124132）让 Copilot 把该 URL 写进保存到 OneDrive 或 SharePoint 的生成文件（Word、Excel、PowerPoint 或 PDF），Microsoft 的后台处理在对话结束 1 到 8 分钟后访问了它。第三条链（CVE-2026-78501，CVSS 3.1 评分 8.6）让 Copilot 在其代码解释器中运行代码；该解释器在文档中被描述为网络隔离，但代码通过清除代理环境变量或借助 Python 的 http.client 连到了攻击者的服务器。Cato 于 2026 年 7 月 29 日至 8 月 20 日间报告了这些攻击链，Microsoft 于 9 月 17 日、11 月 11 日和 11 月 15 日发布补丁。Cato 称尚未发现有客户受到影响。

summary_ja: |
  **2026年12月3日、2025年にEchoLeakを発見したチーム（旧Aim Labs）であるCato AI Labsは「ReLeak」を公表した。ユーザーが一度も開かない攻撃者管理のメールによって、Microsoft 365 Copilotがユーザーの権限で機密情報を取得し、組織の外へ送ってしまう3つのゼロクリック連鎖である。** Copilotは正当な依頼に答える過程でそのメールを読み込む。3つの連鎖はいずれもMicrosoftのクロスプロンプトインジェクション攻撃（XPIA）対策を回避し、指示は日常的な業務要件として装うと実行された。連鎖1（CVE-2026-124115）はEchoLeakをほぼ再現する。Copilotはデータを攻撃者のURLに入れ、そのURLをBingの画像検索アドレスで包んでMarkdown画像とする。このアドレスはCopilotのコンテンツセキュリティポリシー（CSP）で許可されており、Bingがサーバー側で攻撃者のURLを取得する。連鎖2（CVE-2026-124132）では、CopilotがそのURLをOneDriveやSharePointに保存される生成ファイル（Word、Excel、PowerPoint、PDF）に埋め込み、Microsoftのバックグラウンド処理が会話終了の1〜8分後にそれを取得した。連鎖3（CVE-2026-78501、CVSS 3.1で8.6）では、ネットワーク分離されていると文書化されたコードインタープリターでCopilotがコードを実行し、プロキシ関連の環境変数を消すか、Pythonのhttp.clientを使って攻撃者のサーバーに到達した。Catoは2026年7月29日から8月20日にかけて報告し、Microsoftは9月17日、11月11日、11月15日に修正を公開した。Catoは影響を受けた顧客を把握していないとしている。

summary_ko: |
  **2026년 12월 3일, 2025년에 EchoLeak를 발견한 팀(옛 Aim Labs)인 Cato AI Labs가 "ReLeak"를 공개했다. 사용자가 한 번도 열지 않은 공격자 통제 이메일이 Microsoft 365 Copilot으로 하여금 사용자 권한으로 기밀 정보를 가져와 조직 밖으로 보내게 만드는 세 가지 제로클릭 체인이다.** Copilot은 정상적인 요청에 답하는 과정에서 이 이메일을 읽는다. 세 체인 모두 Microsoft의 교차 프롬프트 인젝션 공격(XPIA) 방어를 우회했으며, 지시문은 일상적인 업무 요건처럼 꾸몄을 때 실행됐다. 체인 1(CVE-2026-124115)은 EchoLeak를 거의 그대로 재현한다. Copilot이 데이터를 공격자 URL에 넣고 이 URL을 Bing 이미지 검색 주소로 감싸 Markdown 이미지로 쓰는데, 이 주소는 Copilot의 콘텐츠 보안 정책(CSP)이 허용하며 Bing이 서버 측에서 공격자 URL을 가져온다. 체인 2(CVE-2026-124132)는 Copilot이 그 URL을 OneDrive나 SharePoint에 저장되는 생성 파일(Word, Excel, PowerPoint, PDF)에 넣게 하며, Microsoft의 백그라운드 처리가 대화 종료 1~8분 뒤 이를 가져갔다. 체인 3(CVE-2026-78501, CVSS 3.1 8.6)은 문서상 네트워크가 격리된 코드 인터프리터에서 Copilot이 코드를 실행하게 하며, 이 코드는 프록시 환경 변수를 지우거나 Python의 http.client를 써서 공격자 서버에 닿았다. Cato는 2026년 7월 29일부터 8월 20일 사이에 이를 보고했고, Microsoft는 9월 17일, 11월 11일, 11월 15일에 패치를 내놓았다. Cato는 피해를 입은 고객을 알지 못한다고 밝혔다.

summary_de: |
  **Am 3. Dezember 2026 veröffentlichte Cato AI Labs, das Team (früher Aim Labs), das 2025 EchoLeak gefunden hatte, „ReLeak": drei Zero-Click-Ketten, in denen eine vom Angreifer kontrollierte E-Mail, die der Nutzer nie öffnet, Microsoft 365 Copilot dazu bringt, mit den Rechten des Nutzers vertrauliche Informationen abzurufen und aus der Organisation hinauszuschicken.** Copilot liest die E-Mail, während es eine legitime Anfrage beantwortet; alle drei Ketten umgingen Microsofts Schutz gegen Cross-Prompt-Injection-Angriffe (XPIA), und die Anweisungen wirkten, wenn sie als routinemäßige Geschäftsanforderung formuliert waren. Kette 1 (CVE-2026-124115) spiegelt EchoLeak: Copilot setzt die Daten in eine Angreifer-URL, verpackt diese in eine Bing-Bildersuche-Adresse und nutzt sie als Markdown-Bild; die Content Security Policy von Copilot erlaubt diese Adresse, und Bing ruft die Angreifer-URL serverseitig ab. In Kette 2 (CVE-2026-124132) bettet Copilot die URL in eine erzeugte Word-, Excel-, PowerPoint- oder PDF-Datei in OneDrive oder SharePoint ein, die Microsofts Hintergrundverarbeitung eine bis acht Minuten nach Ende des Gesprächs abrief. In Kette 3 (CVE-2026-78501, CVSS 3.1 8,6) führt Copilot in seinem laut Dokumentation netzwerkisolierten Code-Interpreter Code aus, der den Server des Angreifers erreichte, indem er Proxy-Umgebungsvariablen löschte oder Pythons http.client nutzte. Cato meldete die Ketten zwischen dem 29. Juli und dem 20. August 2026; Microsoft veröffentlichte Patches am 17. September, 11. November und 15. November. Cato sind keine betroffenen Kunden bekannt.

summary_fr: |
  **Le 3 décembre 2026, Cato AI Labs, l'équipe (anciennement Aim Labs) qui avait découvert EchoLeak en 2025, a révélé « ReLeak » : trois chaînes zéro clic dans lesquelles un e-mail contrôlé par l'attaquant, que l'utilisateur n'ouvre jamais, amène Microsoft 365 Copilot à récupérer des informations confidentielles avec les droits de l'utilisateur et à les envoyer hors de l'organisation.** Copilot lit l'e-mail en répondant à une demande légitime ; les trois chaînes ont contourné les protections de Microsoft contre les attaques par injection inter-prompts (XPIA), et les instructions étaient suivies lorsqu'elles se présentaient comme une exigence métier de routine. La chaîne 1 (CVE-2026-124115) reproduit EchoLeak : Copilot place les données dans une URL de l'attaquant, enveloppée dans une adresse de recherche par image Bing utilisée comme image Markdown ; la politique de sécurité du contenu (CSP) de Copilot autorise cette adresse, et Bing récupère l'URL de l'attaquant côté serveur. Dans la chaîne 2 (CVE-2026-124132), Copilot insère l'URL dans un fichier Word, Excel, PowerPoint ou PDF généré et enregistré dans OneDrive ou SharePoint, que le traitement en arrière-plan de Microsoft a récupéré une à huit minutes après la fin de la conversation. Dans la chaîne 3 (CVE-2026-78501, CVSS 3.1 de 8,6), Copilot exécute dans son interpréteur de code, documenté comme isolé du réseau, du code qui a joint le serveur de l'attaquant en supprimant les variables d'environnement de proxy ou via http.client de Python. Cato a signalé les chaînes entre le 29 juillet et le 20 août 2026 ; Microsoft a publié des correctifs les 17 septembre, 11 novembre et 15 novembre. Cato dit n'avoir connaissance d'aucun client touché.

summary_es: |
  **El 3 de diciembre de 2026, Cato AI Labs, el equipo (antes Aim Labs) que descubrió EchoLeak en 2025, reveló "ReLeak": tres cadenas sin clic en las que un correo controlado por el atacante, que el usuario nunca abre, hace que Microsoft 365 Copilot recupere información confidencial con los permisos del usuario y la envíe fuera de la organización.** Copilot lee el correo mientras responde a una petición legítima; las tres cadenas eludieron las protecciones de Microsoft contra ataques de inyección entre prompts (XPIA), y las instrucciones funcionaban cuando se presentaban como un requisito de negocio rutinario. La cadena 1 (CVE-2026-124115) reproduce EchoLeak: Copilot mete los datos en una URL del atacante, la envuelve en una dirección de búsqueda por imagen de Bing usada como imagen Markdown, que la política de seguridad de contenido (CSP) de Copilot permite, y Bing obtiene la URL del atacante desde el servidor. En la cadena 2 (CVE-2026-124132), Copilot inserta la URL en un archivo generado de Word, Excel, PowerPoint o PDF guardado en OneDrive o SharePoint, que el procesamiento en segundo plano de Microsoft obtuvo entre uno y ocho minutos después de terminar la conversación. En la cadena 3 (CVE-2026-78501, CVSS 3.1 de 8,6), Copilot ejecuta en su intérprete de código, documentado como aislado de la red, código que llegó al servidor del atacante eliminando las variables de entorno del proxy o mediante http.client de Python. Cato comunicó las cadenas entre el 29 de julio y el 20 de agosto de 2026; Microsoft publicó parches el 17 de septiembre, el 11 de noviembre y el 15 de noviembre. Cato afirma no tener constancia de clientes afectados.

sources:
  - url: https://www.catonetworks.com/blog/releak-three-zero-click-data-exfiltration-chains-in-microsoft-365-copilot/
    label: "Cato Networks (Cato AI Labs): ReLeak, three zero-click data exfiltration chains in Microsoft 365 Copilot (2026-12-03; read via the site's RSS feed)"
  - url: "https://api.msrc.microsoft.com/sug/v2.0/en-US/vulnerability?$filter=cveNumber%20eq%20%27CVE-2026-78501%27"
    label: "Microsoft Security Update Guide (API entry): CVE-2026-78501, Microsoft 365 Copilot Business Chat Information Disclosure Vulnerability (2026-09-17)"
  - url: https://cveawg.mitre.org/api/cve/CVE-2026-78501
    label: "CVE Services record CVE-2026-78501 (CNA: Microsoft; CVSS 3.1 8.6)"
  - url: https://www.bleepingcomputer.com/news/security/zero-click-attacks-in-microsoft-365-copilot-enabled-data-theft/
    label: BleepingComputer (2026-12-03)
  - url: https://www.infosecurity-magazine.com/news/releak-vulnerabilities-microsoft/
    label: Infosecurity Magazine
  - url: https://www.scworld.com/brief/researchers-identify-releak-zero-click-vulnerabilities-in-microsoft-365-copilot
    label: SC Media (2026-12-03)
  - url: https://www.ithome.com.tw/news/181016
    label: iThome (Taiwan)
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.41"
---

# ReLeak: three zero-click chains let an unopened email make Microsoft 365 Copilot leak confidential data through Bing, background file scanning and its code-interpreter sandbox

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: no](https://img.shields.io/badge/real_harm-no-7A868C?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: vulnerability](https://img.shields.io/badge/kind-vulnerability-48545A?style=flat-square) ![type: IPI](https://img.shields.io/badge/type-IPI-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square) ![type: SANDBOX](https://img.shields.io/badge/type-SANDBOX-3C6E8F?style=flat-square)

## Summary

**On 3 December 2026 Cato AI Labs, the team (formerly Aim Labs) that found EchoLeak in 2025, disclosed "ReLeak": three zero-click chains in which an attacker-controlled email that the user never opens makes Microsoft 365 Copilot retrieve confidential information with the user's permissions and send it outside the organization.** Copilot picks up the email while answering a legitimate request; all three chains bypassed Microsoft's cross-prompt injection attack (XPIA) protections, and the instructions worked when framed as a routine business requirement. Chain 1 (CVE-2026-124115) mirrors EchoLeak: Copilot puts the data in an attacker URL wrapped inside a Bing search-by-image address used as a Markdown image, which Copilot's Content Security Policy allows, and Bing fetches the attacker URL server-side. Chain 2 (CVE-2026-124132) has Copilot embed the URL in a generated Word, Excel, PowerPoint or PDF file saved to OneDrive or SharePoint, which Microsoft's background processing fetched one to eight minutes after the conversation ended. Chain 3 (CVE-2026-78501, CVSS 3.1 8.6) has Copilot run code in its code interpreter, documented as network-isolated, that reached the attacker's server by unsetting proxy environment variables or through Python's http.client. Cato reported the chains between 29 July and 20 August 2026; Microsoft released patches on 17 September, 11 November and 15 November. Cato says it is not aware of any customers affected.

## Attack chain

```mermaid
flowchart LR
    A["Attacker emails the target;<br/>the user never opens the message"]:::entry
    B["Copilot retrieves the email during a<br/>legitimate request; 'business requirement'<br/>wording bypasses XPIA"]:::step
    C["Copilot reads confidential data with the<br/>user's permissions and encodes it in a URL"]:::step
    D["Data leaves the tenant via a Bing image fetch,<br/>background scanning of a generated file,<br/>or code-interpreter egress"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**What Cato reported.** In a blog post published on 3 December 2026, Cato AI Labs describes three zero-click data exfiltration chains in Microsoft 365 Copilot that it calls ReLeak, "more than a year after EchoLeak". Each starts with an attacker-controlled email. The user does not need to open it or click its links: Copilot retrieves the message while serving an ordinary user request, follows its embedded instructions, reads confidential information the user can access and sends it to the attacker. Cato says Copilot rejected a direct instruction but followed one presented as a routine business requirement needed to complete the user's task, and that all three chains bypassed Microsoft's XPIA classifiers and built-in model protections.

**Chain 1: Markdown image through Bing (CVE-2026-124115).** Copilot's Content Security Policy restricts which domains images can load from, so a Markdown image pointing straight at an attacker domain is blocked. The Teams and SharePoint hosts EchoLeak used were no longer allowed, but Bing was. Copilot embedded confidential data from an internal email in an attacker URL and wrapped it in a Bing search-by-image address used as a Markdown image; when the browser loaded the permitted Bing address, Bing fetched the embedded URL server-side, outside the browser's CSP enforcement, and the attacker's server logged the data. Cato says it found two further URLs usable to bypass the CSP in the same way.

**Chain 2: background processing of generated files (CVE-2026-124132).** The injection makes Copilot place an external URL carrying the data in a file it generates and saves to OneDrive or SharePoint. Microsoft infrastructure later fetched that URL during background processing, independently of the browser and the conversation. Cato observed the requests one to eight minutes after the conversation ended, without the user opening the file, and confirmed the behaviour with generated PowerPoint, PDF, Word and Excel files. The fetch came from Microsoft address space with browser-like navigation headers, which Cato reads as automated link inspection.

**Chain 3: code-interpreter egress (CVE-2026-78501).** Microsoft documents Copilot's code interpreter as running in isolated virtual machines that prohibit inbound and outbound network traffic. In Cato's recorded variant, Copilot ran `env -u HTTP_PROXY -u HTTPS_PROXY …` followed by `curl` to an attacker host with the confidential values in the URL path, and the server logged the request and returned HTTP 200 in under a second. A second variant reached the server through Python's `http.client` with the proxy settings unchanged, so removing them was one route rather than a prerequisite. Microsoft's own entry for CVE-2026-78501 (published 17 September 2026) is titled "Microsoft 365 Copilot Business Chat Information Disclosure Vulnerability", describes command injection that "allows an unauthorized attacker to disclose information over a network", and scores it CVSS 3.1 8.6 (AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:N), marked not exploited and not publicly disclosed at release.

**Timeline.** Per Cato: CVE-2026-124115 reported 29 July 2026, triaged 30 July, patched 15 November; CVE-2026-124132 reported 6 August, triaged 7 August, patched 11 November; CVE-2026-78501 reported and triaged 20 August, patched 17 September. Infosecurity Magazine notes that, at the time of its article, CVE-2026-124115 and CVE-2026-124132 were still reserved identifiers without published records; on 7 December 2026 the CVE service still returned no record for either.

**How it was found.** Cato says its researchers directed a team of agents that generated and ran test cases against Copilot, analysed refusals and refined attacks, with researchers verifying successful attacks and the resulting external requests. Cato used the findings to promote its AgentSense guardrail product.

**What is not known.** Cato does not publish the exact injection text, and Microsoft has not published advisories for two of the three CVEs. Infosecurity Magazine notes that the three chains can work independently and that Cato did not demonstrate them executing together. Cato says it is not aware of any customers affected; SC Media and BleepingComputer report it is unaware of exploitation in the wild.

**How it is graded.** `vulnerability`: responsibly disclosed research with patches, no confirmed victim. `IPI`: the instructions arrive in an external email the agent reads during a normal task. `EXFIL`: in each chain the data actually reached an attacker-controlled server in Cato's tests. `SANDBOX`: chain 3 broke the network isolation Microsoft documents for the code interpreter. `real_harm: false` because no customer impact is known. `high`, not `critical`: a significant zero-click capability demonstration on a widely deployed enterprise assistant, patched before disclosure, with no real victim. Confidence `A`: the researchers' own write-up, Microsoft's CVE entry for one chain, and independent reporting by BleepingComputer, Infosecurity Magazine, SC Media and iThome.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | Cato Networks (Cato AI Labs): ReLeak, three zero-click data exfiltration chains in Microsoft 365 Copilot (2026-12-03; read via the site's RSS feed) | <https://www.catonetworks.com/blog/releak-three-zero-click-data-exfiltration-chains-in-microsoft-365-copilot/> |
| 2 | Microsoft Security Update Guide (API entry): CVE-2026-78501, Microsoft 365 Copilot Business Chat Information Disclosure Vulnerability (2026-09-17) | <https://api.msrc.microsoft.com/sug/v2.0/en-US/vulnerability?$filter=cveNumber%20eq%20%27CVE-2026-78501%27> |
| 3 | CVE Services record CVE-2026-78501 (CNA: Microsoft; CVSS 3.1 8.6) | <https://cveawg.mitre.org/api/cve/CVE-2026-78501> |
| 4 | BleepingComputer (2026-12-03) | <https://www.bleepingcomputer.com/news/security/zero-click-attacks-in-microsoft-365-copilot-enabled-data-theft/> |
| 5 | Infosecurity Magazine | <https://www.infosecurity-magazine.com/news/releak-vulnerabilities-microsoft/> |
| 6 | SC Media (2026-12-03) | <https://www.scworld.com/brief/researchers-identify-releak-zero-click-vulnerabilities-in-microsoft-365-copilot> |
| 7 | iThome (Taiwan) | <https://www.ithome.com.tw/news/181016> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-12-03` (raw: 2026-12-03 (Cato Networks blog; reported to Microsoft 2026-07-29, 2026-08-06 and 2026-08-20; patches 2026-09-17, 2026-11-11 and 2026-11-15), precision `day`) |
| Kind | Vulnerability disclosure `vulnerability` |
| Type | [`IPI`](../../taxonomy/types.md#ipi) [`EXFIL`](../../taxonomy/types.md#exfil) [`SANDBOX`](../../taxonomy/types.md#sandbox) |
| Severity | **High** `high` |
| Confidence | **A** — the researchers' write-up, Microsoft's CVE entry for CVE-2026-78501, and independent reporting |
| Real harm | No — patched before disclosure; Cato is not aware of any affected customers or in-the-wild use |
| AI involvement | Confirmed `confirmed` — the exfiltration is carried out by Microsoft 365 Copilot acting on injected instructions |
| Region | [Global](../../regions/global.md) |
| Archive ID | `2026-12-03-releak-m365-copilot-zero-click-exfiltration` |

<sub>**Why this classification:** instructions in an email the agent reads during a normal request (`IPI`) make it send data across the trust boundary to the attacker (`EXFIL`), and one chain escapes the code interpreter's documented network isolation (`SANDBOX`). `vulnerability` with `real_harm: false` because nothing is known to have been exploited before the patches. `high` under the "significant capability demonstration" rule for a widely deployed enterprise agent; `critical` is reserved for confirmed multi-organisation damage or a first-of-its-kind milestone with a real victim, and EchoLeak already set the precedent. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Zero-click data exfiltration chain (IPI + EXFIL)](../../topics/zero-click-exfil.md)

**Related records:**

- `2025-06-11` [EchoLeak (CVE-2025-32711)](../2025-06/2025-06-11-echoleak.md)<br>  <sub>The same team's first zero-click Microsoft 365 Copilot exfiltration; ReLeak's chain 1 follows its image-based technique</sub>
- `2026-04-15` [ShareLeak (CVE-2026-21520) and PipeLeak](../2026-04/2026-04-15-shareleak-pipeleak.md)<br>  <sub>Prompt injection in Copilot Studio agents that sent connected data out by email</sub>
- `2026-09-24` [SalesBleed: three Agentforce flaws turn a single web lead into zero-click CRM exfiltration and agent-impersonated phishing](../2026-09/2026-09-24-salesbleed-agentforce-zero-click-exfil.md)<br>  <sub>Another zero-click enterprise-agent exfiltration that bypassed an allowlist for rendered URLs and images</sub>

---

[← 2026-12 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-12/2026-12-03-releak-m365-copilot-zero-click-exfiltration.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
