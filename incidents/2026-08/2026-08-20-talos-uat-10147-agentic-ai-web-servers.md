---
id: 2026-08-20-talos-uat-10147-agentic-ai-web-servers
title: "Talos: Chinese-speaking crime group UAT-10147 used PentestGPT and AI-written attack scripts in real intrusions on web servers"
title_zh: "Talos：讲中文的犯罪团伙 UAT-10147 在针对 Web 服务器的真实入侵中使用 PentestGPT 和 AI 编写的攻击脚本"
title_ja: "Talos：中国語話者の犯罪グループUAT-10147、Webサーバーへの実際の侵入でPentestGPTとAI作成の攻撃スクリプトを使用"
title_ko: "Talos: 중국어 사용 범죄 조직 UAT-10147, 웹 서버 실제 침해에 PentestGPT와 AI가 작성한 공격 스크립트 사용"
title_de: "Talos: Die chinesischsprachige Gruppe UAT-10147 nutzte PentestGPT und KI-geschriebene Angriffsskripte bei echten Einbrüchen in Webserver"
title_fr: "Talos : le groupe criminel sinophone UAT-10147 a utilisé PentestGPT et des scripts d'attaque écrits par IA dans de véritables intrusions sur des serveurs web"
title_es: "Talos: el grupo criminal de habla china UAT-10147 usó PentestGPT y scripts de ataque escritos por IA en intrusiones reales contra servidores web"
date: 2026-08-20
date_raw: "2026-08-20 (Cisco Talos report; Talos discovered the group in early 2026; follow-up on the exposed server 2026-12-03)"
date_precision: day

kind: incident
type: [WEAPON]
severity: high
confidence: A
real_harm: true
ai_involvement: confirmed

region: [GLOBAL]

summary: |
  **On 20 August 2026 Cisco Talos reported that UAT-10147, a financially motivated Chinese-speaking cybercrime group, was using AI tools in real intrusions on Windows and Linux web servers, including the AI penetration-testing framework PentestGPT, which it ran from its command-and-control server to scan web servers and launch exploits, successfully exploiting a website.** AI tools also wrote a guide to an ASP.NET ViewState attack and Python scripts that deploy an implant and a web shell and send out reconnaissance data; the guide contains a record of an active intrusion against a real target. A second AI tool, DeepAudit, was only seen installed: Talos did not directly observe the group exploiting DeepAudit findings on victims. Talos assesses with moderate-to-high confidence that the group belongs to an emerging class of operators using agentic AI at scale, and describes a move towards "semi-autonomous offensive orchestration". Affected servers were in Brazil, Bolivia, China, Canada and Vietnam, in government, universities, media, technology and gaming; the group's business is search-engine fraud with BadIIS malware and data theft. A list of about 170,000 URLs found on its server is a target list, not a victim count. **Follow-up, 3 December 2026:** Talos analysed 6,360 files from the exposed server, 209 of them assessed as AI-created, with target lists and scanning covering more than 650,000 systems. Confirmed compromise was far more limited: for example, command execution was verified on 24 of 13,028 CyberPanel endpoints tested. In an operation against a Vietnamese government server the group downloaded two data packages containing internal information, but Talos confirmed no takeover. Talos gives no total number of victims.

summary_zh: |
  **2026 年 8 月 20 日，Cisco Talos 披露：以牟利为目的、讲中文的网络犯罪团伙 UAT-10147 在针对 Windows 和 Linux Web 服务器的真实入侵中使用了 AI 工具，其中包括 AI 渗透测试框架 PentestGPT——该团伙在自己的 C2 服务器上运行它来扫描 Web 服务器、执行漏洞利用，并成功攻破了一个网站。** AI 工具还写出了一份 ASP.NET ViewState 攻击指南，以及用于投放植入体、部署 Web shell 和外传侦察数据的 Python 脚本；指南中有一段针对真实目标的入侵记录。另一款 AI 工具 DeepAudit 只看到被安装：Talos 没有直接观察到该团伙在受害环境中利用 DeepAudit 找到的漏洞。Talos 以中到高置信度判断，该团伙属于一类正在出现的、大规模使用 agentic AI 的攻击者，并称其正走向“半自主的攻击编排”。受影响的服务器位于巴西、玻利维亚、中国、加拿大和越南，涉及政府、高校、媒体、科技和游戏行业；该团伙的营生是用 BadIIS 恶意软件做搜索引擎欺诈，以及窃取数据。其服务器上约 17 万条 URL 的清单是目标清单，不是受害者数量。**后续（2026 年 12 月 3 日）：** Talos 分析了暴露服务器上的 6,360 个文件，其中 209 个被判定为 AI 创建，目标清单和扫描活动覆盖 65 万多个系统。得到确认的入侵则少得多：例如在测试的 13,028 个 CyberPanel 端点中，只有 24 个被验证可执行命令。在针对一台越南政府服务器的行动中，该团伙下载了两个含内部信息的数据包，但 Talos 没有确认服务器被拿下。Talos 没有给出受害者总数。

summary_ja: |
  **2026年8月20日、Cisco Talosは、金銭目的の中国語話者サイバー犯罪グループUAT-10147が、WindowsとLinuxのWebサーバーへの実際の侵入でAIツールを使っていたと報告した。その一つがAIペネトレーションテスト・フレームワークのPentestGPTで、自らのC2サーバー上で動かしてWebサーバーをスキャンし、エクスプロイトを実行し、あるWebサイトの悪用に成功した。** AIツールはASP.NET ViewState攻撃の手引きと、インプラントやWebシェルを配備し偵察データを外部送信するPythonスクリプトも作成しており、手引きには実在の標的に対する進行中の侵入の記録が含まれていた。もう一つのAIツールDeepAuditは、インストールされていたことだけが確認された。DeepAuditが見つけた欠陥を被害環境で悪用する様子をTalosは直接観測していない。Talosは、このグループがエージェント型AIを大規模に使う新興の攻撃者層に属すると中〜高程度の確度で評価し、「半自律的な攻撃オーケストレーション」への移行だと述べている。影響を受けたサーバーはブラジル、ボリビア、中国、カナダ、ベトナムにあり、政府、大学、メディア、テクノロジー、ゲームの各分野に及ぶ。グループの稼業はBadIISマルウェアによる検索エンジン詐欺とデータ窃取である。サーバーで見つかった約17万件のURLは標的リストであり、被害者数ではない。**続報（2026年12月3日）：** Talosは公開状態だったサーバーの6,360ファイルを分析し、うち209件をAI作成と判定した。標的リストとスキャンは65万超のシステムに及ぶ。確認された侵害ははるかに少なく、たとえばテストされたCyberPanelの13,028エンドポイントのうちコマンド実行が検証されたのは24件だった。ベトナム政府サーバーに対する作戦では、内部情報を含む二つのデータパッケージがダウンロードされたが、Talosはサーバーの掌握を確認していない。被害者の総数は示されていない。

summary_ko: |
  **2026년 8월 20일 Cisco Talos는 금전을 노리는 중국어 사용 사이버 범죄 조직 UAT-10147이 Windows와 Linux 웹 서버에 대한 실제 침해에 AI 도구를 사용했다고 밝혔다. 그중 하나인 AI 침투 테스트 프레임워크 PentestGPT는 조직의 C2 서버에서 실행되어 웹 서버를 스캔하고 익스플로잇을 실행했으며, 한 웹사이트를 뚫는 데 성공했다.** AI 도구는 ASP.NET ViewState 공격 안내서와 임플란트·웹 셸을 배포하고 정찰 데이터를 외부로 보내는 Python 스크립트도 작성했으며, 안내서에는 실제 표적에 대해 진행 중이던 침입 기록이 담겨 있었다. 또 다른 AI 도구 DeepAudit은 설치된 것만 확인됐다. Talos는 이 조직이 DeepAudit이 찾아낸 결함을 피해 환경에서 악용하는 모습을 직접 관찰하지 못했다. Talos는 이 조직이 에이전트형 AI를 대규모로 활용하는 새로운 공격자 부류에 속한다고 중간에서 높은 수준의 신뢰도로 평가하며, "반자율적 공격 오케스트레이션"으로의 전환이라고 설명한다. 영향을 받은 서버는 브라질, 볼리비아, 중국, 캐나다, 베트남에 있었고 정부, 대학, 미디어, 기술, 게임 분야에 걸쳐 있었다. 이 조직의 사업은 BadIIS 악성코드를 이용한 검색엔진 사기와 데이터 탈취다. 서버에서 발견된 약 17만 개 URL은 표적 목록이지 피해자 수가 아니다. **후속 보고(2026년 12월 3일):** Talos는 노출된 서버의 파일 6,360개를 분석해 209개를 AI가 만든 것으로 판정했으며, 표적 목록과 스캔 활동은 65만 개가 넘는 시스템에 걸쳐 있었다. 확인된 침해는 훨씬 적었다. 예를 들어 테스트한 CyberPanel 엔드포인트 13,028개 중 명령 실행이 검증된 것은 24개였다. 베트남 정부 서버를 겨냥한 작전에서는 내부 정보가 담긴 데이터 패키지 두 개를 내려받았지만, Talos는 서버 장악을 확인하지 못했다. Talos는 전체 피해자 수를 제시하지 않는다.

summary_de: |
  **Am 20. August 2026 berichtete Cisco Talos, dass UAT-10147, eine finanziell motivierte chinesischsprachige Cybercrime-Gruppe, KI-Werkzeuge bei echten Einbrüchen in Windows- und Linux-Webserver einsetzte, darunter das KI-Pentest-Framework PentestGPT, das sie auf ihrem Command-and-Control-Server betrieb, um Webserver zu scannen und Exploits auszuführen, wobei sie eine Website erfolgreich angriff.** KI-Werkzeuge schrieben außerdem eine Anleitung für einen ASP.NET-ViewState-Angriff sowie Python-Skripte, die ein Implantat und eine Web-Shell ausbringen und Aufklärungsdaten abfließen lassen; die Anleitung enthält die Aufzeichnung eines aktiven Einbruchs bei einem realen Ziel. Ein zweites KI-Werkzeug, DeepAudit, war nur installiert zu sehen: Talos hat nicht direkt beobachtet, dass die Gruppe von DeepAudit gefundene Lücken bei Opfern ausnutzte. Talos geht mit mittlerer bis hoher Sicherheit davon aus, dass die Gruppe zu einer neu entstehenden Klasse von Angreifern gehört, die agentische KI in großem Maßstab nutzen, und beschreibt einen Übergang zu "halbautonomer offensiver Orchestrierung". Betroffene Server standen in Brasilien, Bolivien, China, Kanada und Vietnam, bei Behörden, Universitäten, Medien-, Technologie- und Spieleunternehmen; das Geschäft der Gruppe sind Suchmaschinenbetrug mit der Malware BadIIS und Datendiebstahl. Eine auf ihrem Server gefundene Liste mit rund 170.000 URLs ist eine Zielliste, keine Opferzahl. **Nachtrag, 3. Dezember 2026:** Talos wertete 6.360 Dateien des offenen Servers aus, von denen 209 als KI-erstellt eingestuft wurden; Ziellisten und Scans umfassen mehr als 650.000 Systeme. Bestätigte Kompromittierungen waren weit seltener: So wurde die Befehlsausführung nur auf 24 von 13.028 getesteten CyberPanel-Endpunkten verifiziert. Bei einer Operation gegen einen vietnamesischen Regierungsserver lud die Gruppe zwei Datenpakete mit internen Informationen herunter, eine Übernahme bestätigte Talos jedoch nicht. Eine Gesamtzahl der Opfer nennt Talos nicht.

summary_fr: |
  **Le 20 août 2026, Cisco Talos a rapporté que UAT-10147, un groupe cybercriminel sinophone motivé par l'argent, employait des outils d'IA dans de véritables intrusions sur des serveurs web Windows et Linux, dont le cadre de tests d'intrusion par IA PentestGPT, exécuté depuis son serveur de commande et de contrôle pour scanner des serveurs web et lancer des exploits, et qu'il avait réussi à exploiter un site web.** Des outils d'IA ont aussi rédigé un guide d'attaque ASP.NET ViewState et des scripts Python qui déploient un implant et un web shell et exfiltrent des données de reconnaissance ; le guide contient le compte rendu d'une intrusion active contre une cible réelle. Un second outil d'IA, DeepAudit, n'a été vu qu'installé : Talos n'a pas directement observé le groupe exploiter chez des victimes des failles trouvées par DeepAudit. Talos estime avec un degré de confiance moyen à élevé que le groupe appartient à une classe émergente d'opérateurs utilisant l'IA agentique à grande échelle, et décrit une transition vers une "orchestration offensive semi-autonome". Les serveurs touchés se trouvaient au Brésil, en Bolivie, en Chine, au Canada et au Vietnam, dans l'administration, les universités, les médias, la technologie et le jeu vidéo ; le groupe vit de la fraude aux moteurs de recherche avec le malware BadIIS et du vol de données. Une liste d'environ 170 000 URL trouvée sur son serveur est une liste de cibles, pas un nombre de victimes. **Suite, 3 décembre 2026 :** Talos a analysé 6 360 fichiers du serveur exposé, dont 209 jugés créés par IA ; les listes de cibles et les scans couvrent plus de 650 000 systèmes. Les compromissions confirmées sont bien plus limitées : par exemple, l'exécution de commandes n'a été vérifiée que sur 24 des 13 028 points d'accès CyberPanel testés. Lors d'une opération contre un serveur gouvernemental vietnamien, le groupe a téléchargé deux paquets de données contenant des informations internes, mais Talos n'a confirmé aucune prise de contrôle. Talos ne donne aucun total de victimes.

summary_es: |
  **El 20 de agosto de 2026, Cisco Talos informó de que UAT-10147, un grupo de ciberdelincuencia de habla china con motivación económica, usaba herramientas de IA en intrusiones reales contra servidores web Windows y Linux, entre ellas el marco de pruebas de penetración con IA PentestGPT, que ejecutaba desde su servidor de mando y control para escanear servidores web y lanzar exploits, y con éxito en la explotación de un sitio web.** Herramientas de IA también escribieron una guía de ataque a ASP.NET ViewState y scripts de Python que despliegan un implante y una web shell y envían al exterior datos de reconocimiento; la guía contiene el registro de una intrusión activa contra un objetivo real. Una segunda herramienta de IA, DeepAudit, solo se vio instalada: Talos no observó directamente que el grupo explotara en las víctimas fallos hallados por DeepAudit. Talos evalúa con confianza de moderada a alta que el grupo pertenece a una clase emergente de operadores que usan IA agéntica a gran escala, y describe una transición hacia una "orquestación ofensiva semiautónoma". Los servidores afectados estaban en Brasil, Bolivia, China, Canadá y Vietnam, en administraciones públicas, universidades, medios, tecnología y videojuegos; el negocio del grupo es el fraude en buscadores con el malware BadIIS y el robo de datos. Una lista de unas 170.000 URL hallada en su servidor es una lista de objetivos, no un recuento de víctimas. **Seguimiento, 3 de diciembre de 2026:** Talos analizó 6.360 archivos del servidor expuesto, 209 de ellos evaluados como creados por IA, con listas de objetivos y escaneos que abarcan más de 650.000 sistemas. Los compromisos confirmados fueron mucho más limitados: por ejemplo, la ejecución de comandos se verificó en 24 de los 13.028 endpoints de CyberPanel probados. En una operación contra un servidor del Gobierno vietnamita el grupo descargó dos paquetes de datos con información interna, pero Talos no confirmó que tomara el control. Talos no ofrece un total de víctimas.

sources:
  - url: https://blog.talosintelligence.com/uat-10147-chinese-speaking-adversary-integrates-agentic-ai-into-post-compromise-operations/
    label: "Cisco Talos: UAT-10147 integrates agentic AI into post-compromise operations (2026-08-20)"
  - url: https://blog.talosintelligence.com/uat-10147-deploys-spectre-a-cross-platform-implant-with-linux-rootkit-and-byovd-capabilities/
    label: "Cisco Talos: UAT-10147 deploys SPECTRE (companion post, 2026-08-20)"
  - url: https://blog.talosintelligence.com/countering-ai-with-ai-reconstructing-uat-10147s-observed-operational-attack-chain/
    label: "Cisco Talos: Countering AI with AI, follow-up on the exposed server (2026-12-03)"
  - url: https://www.csoonline.com/article/4213622/ai-helps-chinese-speaking-hackers-speed-up-attacks-on-exposed-servers.html
    label: "CSO Online (2026-08-25)"
  - url: https://cyberinsider.com/chinese-hackers-use-ai-to-automate-attacks-on-170000-servers/
    label: "CyberInsider (2026-08-20)"
  - url: https://thehackernews.com/2026/08/uat-10147-uses-ai-to-scale-server.html
    label: "The Hacker News (August 2026)"
  - url: https://thehackernews.com/2026/12/threatsday-18-second-account-hijack-ai.html
    label: "The Hacker News ThreatsDay, on the follow-up (December 2026)"
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.45"
---

# Talos: Chinese-speaking crime group UAT-10147 used PentestGPT and AI-written attack scripts in real intrusions on web servers

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square)

## Summary

**On 20 August 2026 Cisco Talos reported that UAT-10147, a financially motivated Chinese-speaking cybercrime group, was using AI tools in real intrusions on Windows and Linux web servers, including the AI penetration-testing framework PentestGPT, which it ran from its command-and-control server to scan web servers and launch exploits, successfully exploiting a website.** AI tools also wrote a guide to an ASP.NET ViewState attack and Python scripts that deploy an implant and a web shell and send out reconnaissance data; the guide contains a record of an active intrusion against a real target. A second AI tool, DeepAudit, was only seen installed: Talos did not directly observe the group exploiting DeepAudit findings on victims. Talos assesses with moderate-to-high confidence that the group belongs to an emerging class of operators using agentic AI at scale, and describes a move towards "semi-autonomous offensive orchestration". Affected servers were in Brazil, Bolivia, China, Canada and Vietnam, in government, universities, media, technology and gaming; the group's business is search-engine fraud with BadIIS malware and data theft. A list of about 170,000 URLs found on its server is a target list, not a victim count. **Follow-up, 3 December 2026:** Talos analysed 6,360 files from the exposed server, 209 of them assessed as AI-created, with target lists and scanning covering more than 650,000 systems. Confirmed compromise was far more limited: for example, command execution was verified on 24 of 13,028 CyberPanel endpoints tested. In an operation against a Vietnamese government server the group downloaded two data packages containing internal information, but Talos confirmed no takeover. Talos gives no total number of victims.

## Attack chain

```mermaid
flowchart LR
    A["Target lists: about 170,000 URLs in<br/>August, 650,000+ systems in the<br/>files analysed in December"]:::entry
    B["PentestGPT on the C2 server scans<br/>and exploits; AI tools write and<br/>test ViewState attack scripts"]:::step
    C["Known flaws exploited, privileges raised,<br/>web shells and implants deployed"]:::step
    D["Servers in at least five countries affected:<br/>search-engine fraud and data theft;<br/>confirmed compromises a small fraction of scans"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**Who and how it was found.** Talos discovered the group in early 2026 and tracks it as UAT-10147. A compromised machine was seen communicating with a download server at 139.180.197[.]150, whose directory was open to anyone; it held malware, scripts, tooling and a target list. The group gets in mainly through publicly disclosed flaws, in products such as Zimbra, AjaxPro, Nacos and Telerik UI, raises its privileges, then installs the BadIIS malware for search-engine fraud or tools for stealing data. Its implants include QuasarRAT, Gh0stCringe, NoodleRAT, Meterpreter and SPECTRE, a cross-platform backdoor that Talos describes in a companion post.

**Which AI tools were used and which were only present.** Talos's overview lists PentestGPT and DeepAudit together among the frameworks the group employed; the detailed section separates them, and this record follows that section.

- *PentestGPT: installed and used.* Talos observed the group installing it on the command-and-control server and "using it to dynamically scan web servers and execute relevant proof-of-concept exploits". In the same passage Talos says the group successfully exploited a website and gathered information about the victim machine.
- *DeepAudit: seen installed only.* Talos found this source-code auditing framework on the group's management server, but has "not directly observed the actor exploiting vulnerabilities discovered by DeepAudit in victim environments". That the group intends to use it to find flaws in targets is a high-confidence Talos assessment; Talos also considers it plausible that it serves to audit the group's own infrastructure.
- *Unnamed AI tools: output used in operations.* AI tools produced a step-by-step guide to code execution through ASP.NET ViewState, scripts to check writable paths, deploy the SPECTRE implant, drop a web shell and send reconnaissance data to an outside service, and a findings log. The guide's ninth section is "a detailed record of an active intrusion against a real target", and the log documents confirmed code execution on a target server with more than 12 callbacks. Talos does not name the model or product.
- *Not AI:* Metasploit and ysoserial are conventional tools. Talos also assesses with medium confidence that the Specter Linux rootkit was written with a combination of AI assistance and human expertise.

**How autonomous it was.** Talos assesses with moderate-to-high confidence that UAT-10147 is among an emerging class of financially motivated operators "leveraging agentic AI systems to operationalize offensive tradecraft at scale". It bases this on iterative exploit refinement, adaptive troubleshooting, post-exploitation automation, exploit validation and generated documentation, and calls it a transition "from AI-assisted scripting toward semi-autonomous offensive orchestration". That is not a claim of full autonomy: people ran the operation.

**Targets are not victims.** Talos names affected servers in Brazil, Bolivia, China, Canada and Vietnam, belonging to organisations in government, universities, media, technology and gaming. The roughly 170,000 URLs were a list the group had split into 17 files for scanning. One headline, CyberInsider's, speaks of attacks "on 170,000 servers"; Talos does not say that many servers were attacked, let alone breached.

**Update (3 December 2026): inside the exposed server.** In a follow-up Talos analysed 6,360 files, about 15 GB, from the group's open directory, using language models to help sort the material and researchers to check the results against the originals. It assessed 209 files as AI-created and called the rest mixed, inconclusive or potentially AI-assisted. The files list 656,857 network targets, of which 20,427 were of high interest, with activity concentrated in the Asia-Pacific region. Broad scanning "produced relatively few verified compromises"; recently disclosed flaws did better:

| Campaign | Tested | Confirmed in the logs |
|---|---|---|
| CyberPanel (CVE-2024-51567) | 13,028 endpoints | command execution verified on 24 hosts |
| PHP-CGI (CVE-2024-4577) | 200,000 records of a Chinese hosting provider | 18 systems returned output supporting code execution |
| cPanel and WHM (CVE-2026-41940), exploit modified with AI | logs of 7,299 and 2,951 exploit starts | 11 and 8 endpoints passed the script's final check; a later run reconfirmed six endpoints as open to remote command execution |

Password guessing against remote desktop produced no verified credentials, and unauthenticated access to Redis servers was confirmed without proof that the group then kept a foothold.

**The Vietnamese government server.** Talos reconstructed a multi-stage operation against one Vietnamese government server that hosted ArcGIS mapping software. Talos finds with high confidence that a language model was used to interpret a public proof of concept and help write the scripts for the first attempt; that path failed and was abandoned. Later scripts attacked the web portals and the ArcGIS service. The confirmed result is the download of two service-definition packages, one of which exposed Windows usernames, workstation names, internal paths, database schemas and map content; the group then used those names in further password attempts. Talos labels this stage "confirmed package acquisition amid unconfirmed exploitation". The Hacker News summarises the attack as ultimately unsuccessful. A separate attempt to recover a 512-bit RSA private key ran for nearly ten days and failed.

**What Talos concludes.** AI "appears to have increased the actor's operational breadth and speed", while success in gaining authenticated access, establishing persistence or fully compromising systems "remains limited". Talos adds that this does not establish a general limit on what such models can do.

**What is not established.** No victim is named and Talos gives no total. The amount of data stolen and the money made are not stated. CSO Online, CyberInsider and The Hacker News report from Talos's posts. The archive missed the August report at the time and added this record on 23 December 2026.

**How it is graded.** `incident`: real servers were compromised, by Talos's own telemetry and the group's own files. `WEAPON`: a criminal group deliberately used an AI penetration-testing framework and AI-written tooling to attack others. `high`: confirmed damage in several countries, including at government bodies, but with no named victim, no total and a confirmed success rate that is a small fraction of the scanning; the two large figures are targets and do not raise the grade.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | Cisco Talos: UAT-10147 integrates agentic AI into post-compromise operations (2026-08-20) | <https://blog.talosintelligence.com/uat-10147-chinese-speaking-adversary-integrates-agentic-ai-into-post-compromise-operations/> |
| 2 | Cisco Talos: UAT-10147 deploys SPECTRE (companion post, 2026-08-20) | <https://blog.talosintelligence.com/uat-10147-deploys-spectre-a-cross-platform-implant-with-linux-rootkit-and-byovd-capabilities/> |
| 3 | Cisco Talos: Countering AI with AI, follow-up on the exposed server (2026-12-03) | <https://blog.talosintelligence.com/countering-ai-with-ai-reconstructing-uat-10147s-observed-operational-attack-chain/> |
| 4 | CSO Online (2026-08-25) | <https://www.csoonline.com/article/4213622/ai-helps-chinese-speaking-hackers-speed-up-attacks-on-exposed-servers.html> |
| 5 | CyberInsider (2026-08-20) | <https://cyberinsider.com/chinese-hackers-use-ai-to-automate-attacks-on-170000-servers/> |
| 6 | The Hacker News (August 2026) | <https://thehackernews.com/2026/08/uat-10147-uses-ai-to-scale-server.html> |
| 7 | The Hacker News ThreatsDay, on the follow-up (December 2026) | <https://thehackernews.com/2026/12/threatsday-18-second-account-hijack-ai.html> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-08-20` (raw: 2026-08-20 (Cisco Talos report; Talos discovered the group in early 2026; follow-up on the exposed server 2026-12-03), precision `day`) |
| Kind | Real incident `incident` |
| Type | [`WEAPON`](../../taxonomy/types.md#weapon) |
| Severity | **High** `high` |
| Confidence | **A** — Cisco Talos's own reports from the group's exposed server and a compromised machine, with technical detail; CSO Online, CyberInsider and The Hacker News report from them; no victim has confirmed |
| Real harm | Yes — compromised web servers in Brazil, Bolivia, China, Canada and Vietnam, used for search-engine fraud and data theft; victims unnamed, total not disclosed. The 170,000 URLs and 656,857 network targets are targets, not victims |
| AI involvement | Confirmed `confirmed` — Talos observed PentestGPT being used from the command-and-control server and recovered AI-written attack guides and scripts; DeepAudit was only seen installed |
| Region | [Global](../../regions/global.md) |
| Archive ID | `2026-08-20-talos-uat-10147-agentic-ai-web-servers` |

<sub>**Why this classification:** A criminal group deliberately used an AI penetration-testing framework and AI-written tooling in real intrusions (`WEAPON`), hence `incident` and `real_harm: true`. `high`, not `critical`: confirmed damage in several countries, but no named victim or total, and confirmed compromises are a small fraction of the scanning. `confidence: A` for a first-hand vendor report from the attacker's own server. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Offensive AI capability evolution](../../topics/offensive-ai.md)

**Related records:**

- `2026-08-28` [PaperCut AI agent swarm campaign begins](2026-08-28-papercut-agent-swarm-campaign-begins.md)<br>  <sub>Agent-driven mass exploitation of a server product, starting in the same month</sub>
- `2026-11-02` [CyberStrikeAI in the wild: an LLM-orchestrated intrusion reaches domain admin at education targets in Latin America and Africa](../2026-11/2026-11-02-cyberstrikeai-education-latam-africa.md)<br>  <sub>A later intrusion in which an open-source AI penetration-testing framework ran on the attacker's server</sub>
- `2026-11-10` [Arctic Wolf: intrusions tied to AntiFox, an ARTEX fork, went from a compromised IIS web app to AWS production secrets](../2026-11/2026-11-10-antifox-artex-fork-iis-to-aws-secrets.md)<br>  <sub>Another Chinese-language agentic tool tied to intrusions on IIS servers</sub>
- `2026-12-09` [NemesIIS (CVE-2026-142748): ARTEX AI agents ran post-exploitation in the mass exploitation of a critical ASP.NET flaw, hunting machine keys and cloud secrets, Microsoft and four security firms report](../2026-12/2026-12-09-nemesiis-artex-agents-aspnet-mass-exploitation.md)<br>  <sub>Agents hunting the same kind of ASP.NET machine keys, at much larger scale</sub>

---

[← 2026-08 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-08/2026-08-20-talos-uat-10147-agentic-ai-web-servers.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
