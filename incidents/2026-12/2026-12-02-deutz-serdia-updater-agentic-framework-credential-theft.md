---
id: 2026-12-02-deutz-serdia-updater-agentic-framework-credential-theft
title: "Hijacked DEUTZ SerDia updater pushes credential stealers to more than 1,000 devices at hundreds of organisations; Microsoft assesses an agentic offensive framework, possibly an ARTEX derivative, with lower confidence in the framework"
title_zh: "DEUTZ SerDia 更新程序被劫持，向数百家机构的 1,000 多台设备推送凭据窃取程序；微软评估攻击使用了 agent 化攻击框架，可能是 ARTEX 的衍生版本，但对具体框架的判断把握较低"
title_ja: "DEUTZのSerDiaアップデーターが乗っ取られ、数百組織の1,000台超の端末に認証情報窃取スクリプトを配信　Microsoftはエージェント型攻撃フレームワーク（ARTEX派生の可能性）の使用を評価、ただし特定フレームワークへの帰属は確度低"
title_ko: "DEUTZ SerDia 업데이터 탈취돼 수백 개 조직의 기기 1,000여 대에 자격 증명 탈취 스크립트 배포… Microsoft는 에이전트형 공격 프레임워크(ARTEX 파생 가능성) 사용으로 평가했으나 특정 프레임워크 귀속은 낮은 확신"
title_de: "Gekaperter DEUTZ-SerDia-Updater verteilt Zugangsdaten-Stealer an mehr als 1.000 Geräte in Hunderten Organisationen; Microsoft vermutet ein agentisches Angriffs-Framework, möglicherweise ein ARTEX-Derivat, bei geringerer Sicherheit zum konkreten Framework"
title_fr: "Le programme de mise à jour de SerDia de DEUTZ, détourné, pousse des voleurs d'identifiants vers plus de 1 000 appareils dans des centaines d'organisations ; Microsoft estime qu'un framework offensif agentique, peut-être dérivé d'ARTEX, a été utilisé, avec une confiance moindre sur le framework précis"
title_es: "El actualizador de SerDia de DEUTZ, secuestrado, distribuye ladrones de credenciales a más de 1.000 dispositivos en cientos de organizaciones; Microsoft evalúa que se usó un marco ofensivo agéntico, posiblemente derivado de ARTEX, con menor confianza en el marco concreto"
date: 2026-12-02
date_raw: "2026-12-02 19:00 UTC (first beacons installed by the official DeutzUpdateTool.exe, per Microsoft); widespread distribution from 2026-12-03 01:00 UTC; seven collection-script versions delivered 2026-12-03 01:34-03:17 UTC; Field Effect detected the malware 2026-12-03 and reported it 2026-12-04; Microsoft's analysis with the agentic-framework assessment 2026-12-14; press coverage 2026-12-15"
date_precision: day

kind: incident
type: [WEAPON, SUPPLY, CRED]
severity: critical
confidence: A
real_harm: true
ai_involvement: unverified

region: [EU, GLOBAL]

summary: |
  **From 19:00 UTC on 2 December 2026, the official updater of SerDia, the engine-diagnostic software of German engine maker DEUTZ AG, began installing credential-stealing scripts pulled from its breached update host, deutz-diagnose[.]de; Microsoft Threat Intelligence says the attack reached more than a thousand devices across hundreds of enterprises, and on 14 December assessed that it was run with an agentic offensive framework, "potentially an ARTEX derivative", while saying it has "lower confidence in attributing the activity to a specific framework".** Widespread distribution began at 01:00 UTC on 3 December. Between 01:34 and 03:17 UTC that day the collection script was revised and re-delivered seven times (zz9911v8 to zz9911v14), the last three about nine minutes apart, and the updater re-delivered the files after antivirus quarantine. The scripts went after saved browser logins and keys, Windows Credential Manager and DPAPI material, SSH keys, AWS and git credentials, vault tokens, Kubernetes, Docker and npm configuration, remote-access and VPN settings, Wi-Fi keys, and SerDia configuration and licence files, and posted what they collected to a collector on the same host. Field Effect first reported the malware on 4 December without mentioning AI. Microsoft bases its AI assessment on the pace of revisions, intent-ID-style numbering (9911, later 9977) and a "zz" naming pattern seen in other ARTEX breaches, and itself warns that iterative scripts and naming patterns alone do not prove that an agentic framework directed the operation; AI involvement is therefore recorded as `unverified`. Microsoft found no sign that deutz.com itself was compromised.

summary_zh: |
  **自 2026 年 12 月 2 日 19:00 UTC 起，德国发动机制造商 DEUTZ AG 的发动机诊断软件 SerDia 的官方更新程序，开始安装从其已被攻破的更新主机 deutz-diagnose[.]de 拉取的凭据窃取脚本；微软威胁情报称，攻击波及数百家企业的一千多台设备，并于 12 月 14 日评估攻击是借助一套 agent 化攻击框架实施的，该框架“可能是 ARTEX 的衍生版本”，同时表示“将这一活动归于某个具体框架的把握较低”。** 大范围分发始于 12 月 3 日 01:00 UTC。当天 01:34 至 03:17 UTC，收集脚本被修改并重新投递了七次（zz9911v8 至 zz9911v14），最后三个版本之间只隔约九分钟；杀毒软件隔离文件后，更新程序又会重新投递。这些脚本收集浏览器保存的登录信息和密钥、Windows 凭据管理器和 DPAPI 材料、SSH 密钥、AWS 和 git 凭据、vault 令牌、Kubernetes、Docker 和 npm 配置、远程访问和 VPN 设置、Wi-Fi 密钥，以及 SerDia 的配置和许可证文件，并把收集到的内容上传到同一主机上的收集端。Field Effect 于 12 月 4 日最先报告了这一恶意软件，报告中没有提及 AI。微软的 AI 判断依据是修改的速度、类似 intent 编号的数字（9911，后来出现 9977），以及在其他 ARTEX 入侵中见过的“zz”命名方式；微软自己也提醒，仅凭反复修改的脚本和命名方式，并不能证明是 agent 化框架主导了这次行动。因此 AI 参与记为 `unverified`。微软没有发现 deutz.com 本身被攻破的迹象。

summary_ja: |
  **2026年12月2日19:00（UTC）以降、ドイツのエンジンメーカーDEUTZ AGのエンジン診断ソフトSerDiaの公式アップデーターが、侵害された更新用ホストdeutz-diagnose[.]deから取得した認証情報窃取スクリプトのインストールを始めた。Microsoft Threat Intelligenceによれば攻撃は数百の企業の1,000台を超える端末に及び、同社は12月14日、攻撃はエージェント型攻撃フレームワーク（「ARTEXの派生版の可能性がある」）を使って行われたと評価する一方、「特定のフレームワークへの帰属については確度が低い」と述べた。** 大規模な配信は12月3日01:00（UTC）に始まった。同日01:34から03:17（UTC）の間に収集スクリプトは7回改訂・再配信され（zz9911v8〜zz9911v14）、最後の3版は約9分間隔だった。ウイルス対策ソフトが隔離するとアップデーターがファイルを再配信した。スクリプトはブラウザーに保存されたログイン情報と鍵、Windows資格情報マネージャーとDPAPIの素材、SSH鍵、AWSとgitの認証情報、vaultトークン、Kubernetes・Docker・npmの設定、リモートアクセスとVPNの設定、Wi-Fiキー、SerDiaの設定・ライセンスファイルを狙い、集めたものを同じホスト上の収集先に送信した。Field Effectは12月4日にこのマルウェアを最初に報告したが、AIには触れていない。MicrosoftのAI評価の根拠は改訂のペース、インテントIDに似た番号（9911、後に9977）、他のARTEX侵入で見られた「zz」の命名パターンであり、同社自身が、反復的なスクリプトと命名パターンだけではエージェント型フレームワークが作戦を指揮したことの証明にならないと注意している。このためAI関与は`unverified`とする。Microsoftはdeutz.com自体が侵害された兆候は見つけていない。

summary_ko: |
  **2026년 12월 2일 19:00(UTC)부터 독일 엔진 제조사 DEUTZ AG의 엔진 진단 소프트웨어 SerDia의 공식 업데이터가, 침해된 업데이트 호스트 deutz-diagnose[.]de에서 내려받은 자격 증명 탈취 스크립트를 설치하기 시작했다. Microsoft 위협 인텔리전스는 공격이 수백 개 기업의 기기 1,000여 대에 미쳤다고 밝혔고, 12월 14일 공격이 에이전트형 공격 프레임워크("ARTEX 파생일 가능성")로 수행됐다고 평가하면서도 "특정 프레임워크에 활동을 귀속하는 데는 확신이 낮다"고 했다.** 대규모 배포는 12월 3일 01:00(UTC)에 시작됐다. 같은 날 01:34~03:17(UTC)에 수집 스크립트가 일곱 차례 수정·재배포됐고(zz9911v8~zz9911v14), 마지막 세 버전은 약 9분 간격이었다. 백신이 파일을 격리하면 업데이터가 다시 배포했다. 스크립트는 브라우저에 저장된 로그인 정보와 키, Windows 자격 증명 관리자와 DPAPI 자료, SSH 키, AWS·git 자격 증명, vault 토큰, Kubernetes·Docker·npm 설정, 원격 접속·VPN 설정, Wi-Fi 키, SerDia 설정·라이선스 파일을 노렸고, 수집한 내용을 같은 호스트의 수집 지점으로 전송했다. Field Effect가 12월 4일 이 악성코드를 처음 보고했으나 AI는 언급하지 않았다. Microsoft의 AI 평가는 수정 속도, 인텐트 ID 같은 번호(9911, 이후 9977), 다른 ARTEX 침해에서 본 "zz" 명명 방식에 근거하며, Microsoft 스스로 반복 수정된 스크립트와 명명 방식만으로는 에이전트형 프레임워크가 작전을 지휘했다는 증거가 되지 않는다고 경고했다. 따라서 AI 관여는 `unverified`로 기록한다. Microsoft는 deutz.com 자체가 침해된 징후는 찾지 못했다.

summary_de: |
  **Ab 19:00 UTC am 2. Dezember 2026 installierte der offizielle Updater von SerDia, der Motordiagnose-Software des deutschen Motorenherstellers DEUTZ AG, Skripte zum Diebstahl von Zugangsdaten, die er von seinem kompromittierten Update-Host deutz-diagnose[.]de bezog; Microsoft Threat Intelligence zufolge erreichte der Angriff mehr als tausend Geräte in Hunderten Unternehmen. Am 14. Dezember kam Microsoft zu der Einschätzung, dass er mit einem agentischen Angriffs-Framework durchgeführt wurde, „potenziell ein ARTEX-Derivat“, räumte aber „geringere Sicherheit bei der Zuordnung der Aktivität zu einem bestimmten Framework“ ein.** Die breite Verteilung begann am 3. Dezember um 01:00 UTC. Zwischen 01:34 und 03:17 UTC an diesem Tag wurde das Sammelskript siebenmal überarbeitet und erneut ausgeliefert (zz9911v8 bis zz9911v14), die letzten drei Versionen im Abstand von etwa neun Minuten; nach einer Quarantäne durch den Virenschutz lieferte der Updater die Dateien erneut aus. Die Skripte zielten auf gespeicherte Browser-Logins und -Schlüssel, Windows-Anmeldeinformationsverwaltung und DPAPI-Material, SSH-Schlüssel, AWS- und Git-Zugangsdaten, Vault-Token, Kubernetes-, Docker- und npm-Konfigurationen, Fernzugriffs- und VPN-Einstellungen, WLAN-Schlüssel sowie SerDia-Konfigurations- und Lizenzdateien und luden das Gesammelte zu einem Sammelpunkt auf demselben Host hoch. Field Effect meldete die Schadsoftware am 4. Dezember als Erste, ohne KI zu erwähnen. Microsoft stützt die KI-Einschätzung auf das Tempo der Überarbeitungen, Intent-ID-artige Nummern (9911, später 9977) und ein „zz“-Namensmuster aus anderen ARTEX-Einbrüchen und warnt selbst, dass iterative Skripte und Namensmuster allein nicht beweisen, dass ein agentisches Framework die Operation gesteuert hat; die KI-Beteiligung ist daher als `unverified` erfasst. Microsoft fand keine Anzeichen, dass deutz.com selbst kompromittiert wurde.

summary_fr: |
  **À partir de 19 h 00 UTC le 2 décembre 2026, le programme de mise à jour officiel de SerDia, le logiciel de diagnostic moteur du motoriste allemand DEUTZ AG, a commencé à installer des scripts de vol d'identifiants récupérés sur son hôte de mise à jour compromis, deutz-diagnose[.]de ; selon Microsoft Threat Intelligence, l'attaque a touché plus d'un millier d'appareils dans des centaines d'entreprises. Le 14 décembre, Microsoft a estimé qu'elle avait été menée avec un framework offensif agentique, « potentiellement un dérivé d'ARTEX », tout en indiquant avoir « une confiance moindre dans l'attribution de l'activité à un framework précis ».** La distribution à grande échelle a commencé le 3 décembre à 01 h 00 UTC. Entre 01 h 34 et 03 h 17 UTC ce jour-là, le script de collecte a été révisé et relivré sept fois (de zz9911v8 à zz9911v14), les trois dernières versions à environ neuf minutes d'intervalle, et le programme de mise à jour relivrait les fichiers après leur mise en quarantaine par l'antivirus. Les scripts visaient les identifiants et clés enregistrés dans les navigateurs, le Gestionnaire d'identification Windows et les éléments DPAPI, les clés SSH, les identifiants AWS et git, les jetons vault, les configurations Kubernetes, Docker et npm, les réglages d'accès à distance et de VPN, les clés Wi-Fi ainsi que les fichiers de configuration et de licence de SerDia, et envoyaient le tout vers un collecteur sur le même hôte. Field Effect a signalé le logiciel malveillant le premier, le 4 décembre, sans évoquer l'IA. Microsoft fonde son évaluation sur le rythme des révisions, une numérotation de type identifiant d'intention (9911, puis 9977) et un motif de nommage « zz » observé dans d'autres intrusions ARTEX, et prévient lui-même que des scripts itératifs et des conventions de nommage ne suffisent pas à prouver qu'un framework agentique a dirigé l'opération ; l'implication de l'IA est donc notée `unverified`. Microsoft n'a trouvé aucun signe de compromission de deutz.com lui-même.

summary_es: |
  **Desde las 19:00 UTC del 2 de diciembre de 2026, el actualizador oficial de SerDia, el software de diagnóstico de motores del fabricante alemán DEUTZ AG, empezó a instalar scripts de robo de credenciales descargados de su servidor de actualizaciones comprometido, deutz-diagnose[.]de; según Microsoft Threat Intelligence, el ataque alcanzó a más de mil dispositivos en cientos de empresas. El 14 de diciembre Microsoft evaluó que se llevó a cabo con un marco ofensivo agéntico, «potencialmente un derivado de ARTEX», aunque dijo tener «menor confianza en atribuir la actividad a un marco concreto».** La distribución masiva comenzó a las 01:00 UTC del 3 de diciembre. Entre las 01:34 y las 03:17 UTC de ese día, el script de recolección se revisó y volvió a entregarse siete veces (de zz9911v8 a zz9911v14), las tres últimas versiones con unos nueve minutos de diferencia, y el actualizador volvía a entregar los archivos después de que el antivirus los pusiera en cuarentena. Los scripts buscaban inicios de sesión y claves guardados en navegadores, material del Administrador de credenciales de Windows y DPAPI, claves SSH, credenciales de AWS y git, tokens de vault, configuración de Kubernetes, Docker y npm, ajustes de acceso remoto y VPN, claves Wi-Fi y archivos de configuración y licencia de SerDia, y enviaban lo recogido a un recolector en el mismo servidor. Field Effect informó primero del malware el 4 de diciembre, sin mencionar la IA. Microsoft basa su evaluación en el ritmo de las revisiones, una numeración de tipo identificador de intención (9911, luego 9977) y un patrón de nombres «zz» visto en otras intrusiones con ARTEX, y advierte él mismo que los scripts iterativos y los patrones de nombres por sí solos no prueban que un marco agéntico dirigiera la operación; por eso la implicación de la IA se registra como `unverified`. Microsoft no encontró indicios de que deutz.com estuviera comprometido.

sources:
  - url: https://www.microsoft.com/en-us/security/blog/2026/12/14/agentic-offensive-framework-used-software-supply-chain-attack-affecting-hundreds/
    label: "Microsoft Threat Intelligence: Agentic offensive framework used in software supply chain attack affecting hundreds (2026-12-14)"
  - url: https://fieldeffect.com/blog/credential-stealing-vbs-malware-deutz
    label: "Field Effect: Credential-stealing VBS malware references DEUTZ (2026-12-04)"
  - url: https://www.bleepingcomputer.com/news/security/ai-powered-attack-hijacked-deutz-serdia-updates-to-push-infostealer/
    label: BleepingComputer (2026-12-15)
  - url: https://www.securityweek.com/supply-chain-attack-on-engine-manufacturer-impacts-hundreds-of-organizations/
    label: SecurityWeek (2026-12-15)
  - url: https://www.csoonline.com/article/4261426/ai-assisted-attack-poisons-german-engine-software-to-hit-hundreds-of-orgs.html
    label: CSO Online (2026-12-15)
  - url: https://www.darkreading.com/cyber-risk/agentic-attack-german-engine-diagnostics-supply-chain
    label: Dark Reading (2026-12-15)
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.44"
---

# Hijacked DEUTZ SerDia updater pushes credential stealers to more than 1,000 devices at hundreds of organisations; Microsoft assesses an agentic offensive framework, possibly an ARTEX derivative, with lower confidence in the framework

![severity: critical](https://img.shields.io/badge/severity-critical-88091D?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: SUPPLY](https://img.shields.io/badge/type-SUPPLY-3C6E8F?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square)

> [!WARNING]
> **AI involvement is not confirmed.** Microsoft's wording is an assessment, and it hedges it twice: "we assess that this supply-chain attack was conducted using an AOF, potentially ARTEX-derived, though we have lower confidence in attributing the activity to a specific framework", and "subsequent investigations must also separately establish the extent of AI involvement; iterative scripts and naming patterns alone do not prove that an agentic framework directed the operation." The evidence is circumstantial: the pace of script revisions, intent-ID-style numbers, task words in file names and a "zz" naming pattern. Microsoft adds that the later number 9977 "has not been directly confirmed by our own data" and that "it is unclear if the 'zz' is being added by the human operator or by the modified code in an unidentified fork of ARTEX". Field Effect, which first reported the malware, does not mention AI. Headlines such as BleepingComputer's "AI-powered attack" and CSO's "AI-assisted attack" go further than Microsoft's own text. Hence `ai_involvement: unverified`. The supply-chain compromise and the credential-stealing payloads themselves are confirmed by Microsoft's and Field Effect's telemetry.

## Summary

**From 19:00 UTC on 2 December 2026, the official updater of SerDia, the engine-diagnostic software of German engine maker DEUTZ AG, began installing credential-stealing scripts pulled from its breached update host, deutz-diagnose[.]de; Microsoft Threat Intelligence says the attack reached more than a thousand devices across hundreds of enterprises, and on 14 December assessed that it was run with an agentic offensive framework, "potentially an ARTEX derivative", while saying it has "lower confidence in attributing the activity to a specific framework".** Widespread distribution began at 01:00 UTC on 3 December. Between 01:34 and 03:17 UTC that day the collection script was revised and re-delivered seven times (zz9911v8 to zz9911v14), the last three about nine minutes apart, and the updater re-delivered the files after antivirus quarantine. The scripts went after saved browser logins and keys, Windows Credential Manager and DPAPI material, SSH keys, AWS and git credentials, vault tokens, Kubernetes, Docker and npm configuration, remote-access and VPN settings, Wi-Fi keys, and SerDia configuration and licence files, and posted what they collected to a collector on the same host. Field Effect first reported the malware on 4 December without mentioning AI. Microsoft bases its AI assessment on the pace of revisions, intent-ID-style numbering (9911, later 9977) and a "zz" naming pattern seen in other ARTEX breaches, and itself warns that iterative scripts and naming patterns alone do not prove that an agentic framework directed the operation; AI involvement is therefore recorded as `unverified`. Microsoft found no sign that deutz.com itself was compromised.

## Attack chain

```mermaid
flowchart LR
    A["Update host deutz-diagnose[.]de breached;<br/>attacker places PHP control scripts<br/>and a collector on it"]:::entry
    B["2 Dec 19:00 UTC: official DeutzUpdateTool.exe<br/>installs first beacons; wide distribution<br/>from 3 Dec 01:00 UTC"]:::step
    C["3 Dec 01:34-03:17 UTC: collection script<br/>zz9911v8 to v14, seven versions in 1 h 43 min;<br/>re-delivered after AV quarantine"]:::step
    D["Browser, Windows, cloud, SSH, VPN, Wi-Fi<br/>and SerDia secrets POSTed to /zz9911b/c.php;<br/>1,000+ devices at hundreds of enterprises"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**The software and the delivery path.** SerDia is DEUTZ AG's Windows diagnostic software, used by service technicians, equipment makers, dealers and workshops to troubleshoot DEUTZ engines and update engine control units (BleepingComputer); CSO notes the engines power machinery in construction, agriculture, materials handling, rail, power generation and defence. Microsoft says the official installer comes from `serdia.deutz[.]com`, but the installed `DeutzUpdateTool.exe` (under a `Sontheim\DeutzUpdateTool` program folder) periodically pulls updates from a different domain, `deutz-diagnose[.]de`, which "was breached by the attackers to host malicious content and collect the exfiltrated stolen credentials". Microsoft could not confirm that the specific update script was altered, but because the attacker placed PHP control scripts on the same site and used it as the exfiltration stage, calls it "the likely compromised update path". It says the official deutz[.]com "has no indication of being impacted".

**Timeline.** Microsoft observed the updater installing the first beacons on devices from 19:00 UTC on 2 December, with widespread distribution from 01:00 UTC on 3 December, "in total ... over a thousand devices across hundreds of enterprises". CSO describes the 2 December deliveries as probes, with the credential-stealing components following in the early hours of 3 December. The collection script then arrived in seven numbered versions, older versions continuing to arrive alongside newer ones:

| Script | First delivery on 3 December (UTC) | Since previous |
|---|---|---|
| `zz9911v8.vbs` | 01:34:06 | — |
| `zz9911v9.vbs` | 01:47:26 | 13 m 20 s |
| `zz9911v10.vbs` | 02:14:10 | 26 m 44 s |
| `zz9911v11.vbs` | 02:26:25 | 12 m 15 s |
| `zz9911v12.vbs` | 03:00:23 | 33 m 58 s |
| `zz9911v13.vbs` | 03:08:29 | 8 m 06 s |
| `zz9911v14.vbs` | 03:17:23 | 8 m 54 s |

**What the payload did.** The updater wrote scripts, a launcher (`zz9911.exe`), a shortcut and DLLs into the all-users Startup folder and a `zz9911gpo.vbs` into the machine Group Policy startup-scripts folder, so the payload ran at the next sign-in through `wscript.exe`, hidden PowerShell and `rundll32`. Microsoft lists the targets as browser logins, cookies and key material; Windows Credential Manager, DPAPI files, service-account stores and registry hives; SSH keys; AWS and git credentials, vault tokens, Kubernetes, Docker and npm configuration; PuTTY, WinSCP, FileZilla, mRemoteNG, VNC, RDP, AnyDesk and TeamViewer settings; GlobalProtect, AnyConnect, FortiClient, OpenVPN and Windows RAS configuration; Thunderbird and Outlook data; PowerShell history and unattended-install files; and SerDia and Sontheim configuration and licence files. Files were staged under `C:\ProgramData\zz9911probe\` and sent by HTTPS POST to `deutz-diagnose[.]de/zz9911b/c.php`, text and Base64 file contents split into chunks of up to 100,000 characters. Microsoft notes that the target list describes capabilities in the scripts, "not a confirmed inventory of stolen data".

**Field Effect's first report (4 December).** Field Effect detected the VBS malware on Windows endpoints across multiple client environments on 3 December and published on 4 December. It saw multiple script versions, all in `C:\ProgramData\zz9911probe\`, references to "DEUTZ" and "Sontheim" in the code, collection of browser credentials, DPAPI keys, Credential Manager entries, SSH keys, AWS and git credentials and stored Wi-Fi keys, and uploads to `/zz9911b/c.php`. It reported that the updater "re-delivers the files after antivirus quarantine" and was uploading more data than it downloaded. At that point it had not determined who operates `deutz-diagnose[.]de`; public records showed the domain using DNS infrastructure separate from the DEUTZ and Sontheim domains, with its first TLS certificate issued on 29 October 2026. Field Effect's post does not mention AI.

**Microsoft's assessment of an agentic framework (14 December).** Microsoft says "the threat actor used an AOF, potentially ARTEX-derived, to fully or partially automate the attack", and lists its grounds: the number 9911 appears in the staging folder, script names and collector path, like the incrementing "intent" IDs that ARTEX gives each sub-goal, and "the relatively high intent number aligns with previously observed ARTEX attacks"; passive DNS later showed the same pattern with 9977, which "has not been directly confirmed by our own data"; task words such as "probe" and "beacon" are written into file and folder names; the versioned payloads and the pace of revision ("seven times in under two hours") are "consistent with the generate-test-revise cycles typical of agentic tooling"; and other ARTEX-confirmed breaches used names such as `zz11965_probe`, though "it is unclear if the 'zz' is being added by the human operator or by the modified code". Microsoft notes that ARTEX, removed from GitHub in October 2026, lives on through forks and archived copies and has been used by multiple unrelated actors, so "its use does not by itself link the operation to any one campaign or threat actor". It concludes with lower confidence on the specific framework and tells responders that the extent of AI involvement must be established separately.

**Press accounts.** BleepingComputer ("AI-powered attack hijacked DEUTZ SerDia updates to push infostealer"), SecurityWeek, CSO ("AI-assisted attack poisons German engine software") and Dark Reading all repeat Microsoft's figures and its ARTEX-derivative assessment; SecurityWeek and CSO use "likely", Dark Reading quotes Microsoft's lower-confidence sentence. BleepingComputer says it asked Microsoft and DEUTZ for details; none of the sources opened for this record carries a statement from DEUTZ or Sontheim.

**What is not known.** How the update host was breached, and who runs it; how many credentials were actually stolen and whether any were used afterwards; whether DEUTZ or Sontheim have published guidance or a clean updater; who the operator is; and whether an agent framework chose and wrote the script revisions or a human operator did.

**How it is graded.** `incident`: the payloads were delivered through a real vendor update channel to customer devices. `SUPPLY` for the compromised update path, `CRED` for the credential-collection payload, and `WEAPON` because Microsoft attributes the operation to an agentic offensive framework. `real_harm: true`: Microsoft counts more than a thousand affected devices across hundreds of enterprises, and Field Effect observed the payload uploading collected data. `critical` under trigger ① of severity.md: confirmed damage across hundreds of organisations through a software supply-chain compromise, which holds whatever the role of AI. Confidence `A`: Microsoft Threat Intelligence's own analysis and Field Effect's first-hand report, with BleepingComputer, SecurityWeek, CSO and Dark Reading. `ai_involvement: unverified`, see the warning above. Dated to the first malicious delivery, 2 December.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | Microsoft Threat Intelligence: Agentic offensive framework used in software supply chain attack affecting hundreds (2026-12-14) | <https://www.microsoft.com/en-us/security/blog/2026/12/14/agentic-offensive-framework-used-software-supply-chain-attack-affecting-hundreds/> |
| 2 | Field Effect: Credential-stealing VBS malware references DEUTZ (2026-12-04) | <https://fieldeffect.com/blog/credential-stealing-vbs-malware-deutz> |
| 3 | BleepingComputer (2026-12-15) | <https://www.bleepingcomputer.com/news/security/ai-powered-attack-hijacked-deutz-serdia-updates-to-push-infostealer/> |
| 4 | SecurityWeek (2026-12-15) | <https://www.securityweek.com/supply-chain-attack-on-engine-manufacturer-impacts-hundreds-of-organizations/> |
| 5 | CSO Online (2026-12-15) | <https://www.csoonline.com/article/4261426/ai-assisted-attack-poisons-german-engine-software-to-hit-hundreds-of-orgs.html> |
| 6 | Dark Reading (2026-12-15) | <https://www.darkreading.com/cyber-risk/agentic-attack-german-engine-diagnostics-supply-chain> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-12-02` (raw: 2026-12-02 19:00 UTC (first beacons installed by the official DeutzUpdateTool.exe, per Microsoft); widespread distribution from 2026-12-03 01:00 UTC; seven collection-script versions delivered 2026-12-03 01:34-03:17 UTC; Field Effect detected the malware 2026-12-03 and reported it 2026-12-04; Microsoft's analysis with the agentic-framework assessment 2026-12-14; press coverage 2026-12-15, precision `day`) |
| Kind | Real incident `incident` |
| Type | [`WEAPON`](../../taxonomy/types.md#weapon) · [`SUPPLY`](../../taxonomy/types.md#supply) · [`CRED`](../../taxonomy/types.md#cred) |
| Severity | **Critical** `critical` |
| Confidence | **A** — Microsoft Threat Intelligence's analysis and Field Effect's first report; BleepingComputer, SecurityWeek, CSO Online and Dark Reading |
| Real harm | Yes — credential-stealing scripts delivered through the vendor's updater to more than 1,000 devices at hundreds of enterprises, with uploads to the attacker's collector observed |
| AI involvement | Unverified `unverified` — Microsoft assesses an agentic offensive framework, possibly ARTEX-derived, with lower confidence in the framework, and says naming and iteration alone do not prove agentic control |
| Region | [Europe](../../regions/eu.md) · [Global](../../regions/global.md) |
| Archive ID | `2026-12-02-deutz-serdia-updater-agentic-framework-credential-theft` |

<sub>**Why this classification:** A real software supply-chain compromise (`SUPPLY`) that delivered a credential stealer (`CRED`) to customer devices, which Microsoft attributes to an agentic offensive framework (`WEAPON`), hence `incident`. `critical`: confirmed damage across hundreds of organisations through a supply-chain vector, trigger ① of the severity criteria; the grade rests on that damage, not on the AI attribution. `ai_involvement: unverified` because Microsoft itself says it has lower confidence in the framework and that the artifacts alone do not prove an agent directed the operation. Region: the vendor and its update host are German (filed under Europe), and the affected enterprises are not limited to one country. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Offensive AI capability evolution](../../topics/offensive-ai.md)

**Related records:**

- `2026-10-21` [Microsoft ties the ConnectWise supply-chain compromise to Storm-0940 driving attacks with the ARTEX agentic AI framework](../2026-10/2026-10-21-storm-0940-artex-connectwise-supply-chain.md)<br>  <sub>An earlier Microsoft attribution of a supply-chain compromise to ARTEX, there with confirmed AI involvement</sub>
- `2026-11-10` [Arctic Wolf: intrusions tied to AntiFox, an ARTEX fork, went from a compromised IIS web app to AWS production secrets](../2026-11/2026-11-10-antifox-artex-fork-iis-to-aws-secrets.md)<br>  <sub>Another intrusion attributed to an ARTEX derivative, also recorded as unverified</sub>
- `2026-12-09` [NemesIIS (CVE-2026-142748): ARTEX AI agents ran post-exploitation in the mass exploitation of a critical ASP.NET flaw, hunting machine keys and cloud secrets, Microsoft and four security firms report](../2026-12/2026-12-09-nemesiis-artex-agents-aspnet-mass-exploitation.md)<br>  <sub>A same-month Microsoft-reported ARTEX campaign that also went after cloud and developer secrets</sub>

---

[← 2026-12 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-12/2026-12-02-deutz-serdia-updater-agentic-framework-credential-theft.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
