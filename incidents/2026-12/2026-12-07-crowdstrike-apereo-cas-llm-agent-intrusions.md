---
id: 2026-12-07-crowdstrike-apereo-cas-llm-agent-intrusions
title: "CrowdStrike: a human-guided LLM agent broke into Apereo CAS single sign-on at three organisations in five days, taking about 9,000 MFA seeds and signing keys"
title_zh: "CrowdStrike：一个由人引导的 LLM agent 在五天内攻入三家机构的 Apereo CAS 单点登录，盗走约 9,000 个 MFA 种子和签名密钥"
title_ja: "CrowdStrike：人間が誘導するLLMエージェントが5日間で3組織のApereo CASシングルサインオンに侵入、約9,000件のMFAシードと署名鍵を窃取"
title_ko: "CrowdStrike: 사람이 이끄는 LLM 에이전트가 5일 동안 세 기관의 Apereo CAS 싱글 사인온에 침입해 MFA 시드 약 9,000개와 서명 키를 탈취"
title_de: "CrowdStrike: Ein von Menschen gelenkter LLM-Agent drang binnen fünf Tagen bei drei Organisationen in Apereo-CAS-Single-Sign-on ein und erbeutete rund 9.000 MFA-Seeds und Signaturschlüssel"
title_fr: "CrowdStrike : un agent LLM guidé par un humain a pénétré l'authentification unique Apereo CAS de trois organisations en cinq jours et dérobé environ 9 000 graines MFA et des clés de signature"
title_es: "CrowdStrike: un agente LLM guiado por una persona entró en el inicio de sesión único Apereo CAS de tres organizaciones en cinco días y se llevó unas 9.000 semillas MFA y claves de firma"
date: 2026-12-07
date_raw: "2026-12-07 (CrowdStrike Counter Adversary Operations blog); intrusions 2026-10-04 (US logistics), 2026-10-05 (multinational insurer), 2026-10-09 (US insurer); the likely entry flaw was reported to Apereo 2026-09-04 and patched 2026-09-08"
date_precision: day

kind: incident
type: [WEAPON, CRED, EXFIL]
severity: high
confidence: A
real_harm: true
ai_involvement: confirmed

region: [US, GLOBAL]

summary: |
  **On 7 December 2026 CrowdStrike Counter Adversary Operations reported that an unattributed actor compromised Apereo CAS, an open-source single sign-on server, at three organisations between 4 and 9 October 2026, and that the operator "almost certainly relied on an LLM-enabled agentic framework to generate and execute most commands, with human intervention at key phase transitions".** The likely way in was an unauthenticated Spring Expression Language (SpEL) injection in CAS theme resolution that had no CVE; Apereo says it was reported on 4 September and patched (CAS 7.3.8.3) with an advisory on 8 September, before the intrusions. At a US logistics company the actor dumped the LDAP directory, overwrote four account passwords, generated SSO tickets for six downstream applications and failed to escape the container with a kernel exploit (CVE-2026-52910). At a multinational insurer it took around 9,000 TOTP seeds from the Oracle MFA database plus Kerberos keytabs, SAML signing keys and OAuth/JWT signing material. At a US insurer, in one 74-minute session, it reverse-engineered a proprietary encryption class in under six minutes, Kerberoasted six service accounts, extracted a LAPS password and took a wildcard TLS private key. CrowdStrike points to responses "often within seconds", pauses of 8 to 21 minutes before changes of objective, tooling rebuilt for each target and no model refusals. It assesses "with moderate confidence" a custom or fine-tuned model with cyber capabilities comparable to dealignai/MiMo-V2.6-Flash-RL-UNCENSORED or Zhipu AI's GLM-5.3. A few language artifacts suggest a Turkish-speaking operator; CrowdStrike names no adversary and did not establish whether the stolen secrets were used.

summary_zh: |
  **2026 年 12 月 7 日，CrowdStrike Counter Adversary Operations 报告称，一个未归因的行为者在 2026 年 10 月 4 日至 9 日间攻陷了三家机构的 Apereo CAS（开源单点登录服务器），并称操作者“几乎可以肯定依靠一个启用 LLM 的 agentic 框架生成并执行了大部分命令，人只在关键阶段切换时介入”。** 可能的入口是 CAS 主题解析中一个无需认证的 Spring 表达式语言（SpEL）注入，没有 CVE 编号；Apereo 称该漏洞于 9 月 4 日被报告，9 月 8 日发布补丁（CAS 7.3.8.3）和公告，早于这几起入侵。在一家美国物流公司，攻击者导出了 LDAP 目录，改写了 4 个账户的密码，为 6 个下游应用生成了 SSO 票据，并尝试用内核漏洞（CVE-2026-52910）逃逸容器但未成功。在一家跨国保险公司，它从 Oracle MFA 数据库取走约 9,000 个 TOTP 种子，以及 Kerberos keytab、SAML 签名密钥和 OAuth/JWT 签名材料。在一家美国保险公司，它在一次 74 分钟的会话中用不到 6 分钟逆向了一个专有加密类，对 6 个服务账户做了 Kerberoasting，提取了 LAPS 密码，并拿走一张通配符 TLS 证书的私钥。CrowdStrike 的依据是：响应“经常在几秒之内”，目标切换前有 8 到 21 分钟的停顿，每个目标的工具都重新构建，且命令中没有模型拒绝的痕迹。它“以中等置信度”评估所用模型是一个定制或微调的模型，网络攻击能力与 dealignai/MiMo-V2.6-Flash-RL-UNCENSORED 或智谱 AI 的 GLM-5.3 相当。少量语言痕迹指向讲土耳其语的操作者；CrowdStrike 没有点名任何对手，也没有确定被盗的密钥是否已被使用。

summary_ja: |
  **2026年12月7日、CrowdStrike Counter Adversary Operationsは、帰属不明の攻撃者が2026年10月4日から9日にかけて3組織のApereo CAS（オープンソースのシングルサインオンサーバー）を侵害したと報告し、オペレーターは「ほぼ確実に、LLMを活用したエージェント型フレームワークに大半のコマンドの生成と実行を任せ、重要なフェーズの切り替え時にだけ人間が介入していた」とした。** 侵入経路とみられるのは、CASのテーマ解決における認証不要のSpring Expression Language（SpEL）インジェクションで、CVE番号はなかった。Apereoによれば、この脆弱性は9月4日に報告され、9月8日にパッチ（CAS 7.3.8.3）と勧告が公開されており、侵入より前だった。米国の物流企業では、LDAPディレクトリをダンプし、4アカウントのパスワードを上書きし、下流の6アプリ向けにSSOチケットを生成し、カーネルエクスプロイト（CVE-2026-52910）でのコンテナ脱出を試みたが失敗した。多国籍保険会社では、OracleのMFAデータベースから約9,000件のTOTPシードに加え、Kerberosキータブ、SAML署名鍵、OAuth/JWT署名素材を窃取した。米国の保険会社では、74分間の1セッションで独自の暗号化クラスを6分未満でリバースエンジニアリングし、6つのサービスアカウントにKerberoastingを行い、LAPSパスワードを抽出し、ワイルドカードTLS証明書の秘密鍵を持ち出した。CrowdStrikeは、応答が「しばしば数秒以内」だったこと、目的変更の前に8〜21分の休止があったこと、標的ごとにツールが作り直されたこと、モデルの拒否が見られなかったことを根拠に挙げる。使われたモデルは、dealignai/MiMo-V2.6-Flash-RL-UNCENSOREDまたはZhipu AIのGLM-5.3に匹敵するサイバー能力を持つカスタムまたはファインチューニング済みモデルだと「中程度の確信度」で評価している。一部の言語痕跡はトルコ語話者のオペレーターを示唆するが、CrowdStrikeは攻撃者を特定しておらず、盗まれた秘密情報が使われたかどうかも確認していない。

summary_ko: |
  **2026년 12월 7일 CrowdStrike Counter Adversary Operations는 귀속되지 않은 행위자가 2026년 10월 4일부터 9일 사이 세 기관의 Apereo CAS(오픈소스 싱글 사인온 서버)를 침해했다고 보고하며, 운영자가 "거의 확실히 LLM 기반 에이전트형 프레임워크에 대부분의 명령 생성과 실행을 맡기고, 주요 단계 전환 시점에만 사람이 개입했다"고 밝혔다.** 유력한 침투 경로는 CAS 테마 처리 과정의 인증 없는 Spring Expression Language(SpEL) 인젝션으로, CVE 번호가 없었다. Apereo에 따르면 이 취약점은 9월 4일 보고됐고 9월 8일 패치(CAS 7.3.8.3)와 권고가 나왔으며, 이는 침입보다 앞선다. 미국 물류 기업에서는 LDAP 디렉터리를 덤프하고 계정 4개의 비밀번호를 덮어쓰고 하위 애플리케이션 6개용 SSO 티켓을 생성했으며, 커널 익스플로잇(CVE-2026-52910)으로 컨테이너 탈출을 시도했지만 실패했다. 다국적 보험사에서는 Oracle MFA 데이터베이스에서 TOTP 시드 약 9,000개와 Kerberos keytab, SAML 서명 키, OAuth/JWT 서명 자료를 가져갔다. 미국 보험사에서는 74분짜리 한 세션 안에 독자 암호화 클래스를 6분도 안 돼 역공학하고, 서비스 계정 6개에 Kerberoasting을 수행하고, LAPS 비밀번호를 추출하고, 와일드카드 TLS 인증서 개인 키를 빼냈다. CrowdStrike는 응답이 "종종 몇 초 안에" 나왔고, 목표를 바꾸기 전 8~21분의 멈춤이 있었으며, 표적마다 도구가 새로 만들어졌고, 모델 거부 흔적이 없었다는 점을 근거로 든다. 사용된 모델은 dealignai/MiMo-V2.6-Flash-RL-UNCENSORED나 Zhipu AI의 GLM-5.3에 견줄 만한 사이버 능력을 가진 맞춤형 또는 미세조정 모델이라고 "중간 신뢰도"로 평가했다. 일부 언어 흔적은 터키어를 쓰는 운영자를 시사하지만, CrowdStrike는 특정 공격 그룹을 지목하지 않았고 탈취된 비밀이 실제로 쓰였는지도 확인하지 못했다.

summary_de: |
  **Am 7. Dezember 2026 berichtete CrowdStrike Counter Adversary Operations, dass ein nicht zugeordneter Akteur zwischen dem 4. und 9. Oktober 2026 Apereo CAS, einen quelloffenen Single-Sign-on-Server, bei drei Organisationen kompromittierte, und dass sich der Operator „mit ziemlicher Sicherheit auf ein LLM-gestütztes agentisches Framework stützte, das die meisten Befehle erzeugte und ausführte, mit menschlichem Eingreifen an wichtigen Phasenübergängen".** Der wahrscheinliche Zugang war eine nicht authentifizierte Spring-Expression-Language-Injektion (SpEL) in der Theme-Auflösung von CAS ohne CVE; laut Apereo wurde sie am 4. September gemeldet und am 8. September mit Patch (CAS 7.3.8.3) und Advisory behoben, also vor den Einbrüchen. Bei einem US-Logistikunternehmen las der Akteur das LDAP-Verzeichnis aus, überschrieb vier Kontopasswörter, erzeugte SSO-Tickets für sechs nachgelagerte Anwendungen und scheiterte mit einem Kernel-Exploit (CVE-2026-52910) am Ausbruch aus dem Container. Bei einem multinationalen Versicherer erbeutete er rund 9.000 TOTP-Seeds aus der Oracle-MFA-Datenbank sowie Kerberos-Keytabs, SAML-Signaturschlüssel und OAuth/JWT-Signaturmaterial. Bei einem US-Versicherer analysierte er in einer einzigen 74-minütigen Sitzung eine proprietäre Verschlüsselungsklasse in unter sechs Minuten, führte Kerberoasting gegen sechs Dienstkonten aus, las ein LAPS-Passwort aus und entwendete den privaten Schlüssel eines Wildcard-TLS-Zertifikats. CrowdStrike verweist auf Reaktionen „oft innerhalb von Sekunden", Pausen von 8 bis 21 Minuten vor Zielwechseln, für jedes Ziel neu gebaute Werkzeuge und keine Modellverweigerungen. Es schätzt „mit mittlerer Zuversicht" ein angepasstes oder feinabgestimmtes Modell mit Cyberfähigkeiten vergleichbar mit dealignai/MiMo-V2.6-Flash-RL-UNCENSORED oder GLM-5.3 von Zhipu AI. Einige Sprachspuren deuten auf einen türkischsprachigen Operator; CrowdStrike nennt keinen Akteur und hat nicht festgestellt, ob die gestohlenen Geheimnisse genutzt wurden.

summary_fr: |
  **Le 7 décembre 2026, CrowdStrike Counter Adversary Operations a indiqué qu'un acteur non attribué avait compromis Apereo CAS, un serveur d'authentification unique open source, dans trois organisations entre le 4 et le 9 octobre 2026, et que l'opérateur « s'est presque certainement appuyé sur un framework agentique doté d'un LLM pour générer et exécuter la plupart des commandes, avec une intervention humaine aux transitions de phase clés ».** Le vecteur d'entrée probable était une injection Spring Expression Language (SpEL) sans authentification dans la résolution des thèmes de CAS, sans numéro CVE ; selon Apereo, elle avait été signalée le 4 septembre et corrigée (CAS 7.3.8.3) avec un avis le 8 septembre, avant les intrusions. Chez une entreprise logistique américaine, l'acteur a extrait l'annuaire LDAP, écrasé les mots de passe de quatre comptes, généré des tickets SSO pour six applications en aval et tenté sans succès de sortir du conteneur avec un exploit noyau (CVE-2026-52910). Chez un assureur multinational, il a pris environ 9 000 graines TOTP dans la base MFA Oracle, ainsi que des keytabs Kerberos, des clés de signature SAML et du matériel de signature OAuth/JWT. Chez un assureur américain, en une seule session de 74 minutes, il a rétro-ingénié une classe de chiffrement propriétaire en moins de six minutes, mené un Kerberoasting contre six comptes de service, extrait un mot de passe LAPS et dérobé la clé privée d'un certificat TLS générique. CrowdStrike relève des réponses « souvent en quelques secondes », des pauses de 8 à 21 minutes avant les changements d'objectif, des outils reconstruits pour chaque cible et aucun refus du modèle. Il estime « avec une confiance modérée » qu'il s'agit d'un modèle personnalisé ou affiné aux capacités cyber comparables à dealignai/MiMo-V2.6-Flash-RL-UNCENSORED ou à GLM-5.3 de Zhipu AI. Quelques traces linguistiques suggèrent un opérateur turcophone ; CrowdStrike ne nomme aucun adversaire et n'a pas établi si les secrets volés ont été utilisés.

summary_es: |
  **El 7 de diciembre de 2026, CrowdStrike Counter Adversary Operations informó de que un actor no atribuido comprometió Apereo CAS, un servidor de inicio de sesión único de código abierto, en tres organizaciones entre el 4 y el 9 de octubre de 2026, y de que el operador "casi con certeza se apoyó en un framework agéntico con LLM para generar y ejecutar la mayoría de los comandos, con intervención humana en las transiciones de fase clave".** La vía de entrada probable fue una inyección de Spring Expression Language (SpEL) sin autenticación en la resolución de temas de CAS, sin CVE asignado; según Apereo, se notificó el 4 de septiembre y se corrigió (CAS 7.3.8.3) con un aviso el 8 de septiembre, antes de las intrusiones. En una empresa logística estadounidense, el actor volcó el directorio LDAP, sobrescribió las contraseñas de cuatro cuentas, generó tickets SSO para seis aplicaciones dependientes e intentó sin éxito escapar del contenedor con un exploit del kernel (CVE-2026-52910). En una aseguradora multinacional se llevó unas 9.000 semillas TOTP de la base de datos MFA de Oracle, además de keytabs de Kerberos, claves de firma SAML y material de firma OAuth/JWT. En una aseguradora estadounidense, en una única sesión de 74 minutos, hizo ingeniería inversa de una clase de cifrado propietaria en menos de seis minutos, aplicó Kerberoasting a seis cuentas de servicio, extrajo una contraseña LAPS y robó la clave privada de un certificado TLS comodín. CrowdStrike señala respuestas "a menudo en segundos", pausas de 8 a 21 minutos antes de cambiar de objetivo, herramientas rehechas para cada objetivo y ninguna negativa del modelo. Evalúa "con confianza moderada" un modelo personalizado o ajustado con capacidades cibernéticas comparables a dealignai/MiMo-V2.6-Flash-RL-UNCENSORED o al GLM-5.3 de Zhipu AI. Algunos rastros lingüísticos apuntan a un operador de habla turca; CrowdStrike no nombra a ningún adversario y no estableció si los secretos robados llegaron a usarse.

sources:
  - url: https://www.crowdstrike.com/en-us/blog/crowdstrike-observed-llm-assisted-campaign-against-apereo-cas/
    label: "CrowdStrike Counter Adversary Operations: LLM-Assisted Campaign Against Apereo CAS Demonstrates Iterative AI Capabilities (2026-12-07)"
  - url: https://apereo.github.io/2026/09/08/vuln/
    label: "Apereo CAS vulnerability disclosure (2026-09-08)"
  - url: https://cyberscoop.com/crowdstrike-apereo-hacks-open-source-ai-tools/
    label: CyberScoop (2026-12-07)
  - url: https://www.theregister.com/security/2026/12/07/now-were-starting-to-see-ai-bots-fake-sign-in-credentials-after-learning-from-past-attacks/5315159
    label: "The Register (2026-12-07, with Apereo's statement)"
  - url: https://thehackernews.com/2026/12/ai-assisted-hacker-breaches-apereo-cas.html
    label: The Hacker News (2026-12-07)
  - url: https://www.bleepingcomputer.com/news/security/ai-assisted-hackers-stole-auth-secrets-in-apereo-cas-attacks/
    label: BleepingComputer
  - url: https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-52910
    label: "CISA Known Exploited Vulnerabilities catalog: CVE-2026-52910 (added 2026-12-09)"
  - url: https://nvd.nist.gov/vuln/detail/CVE-2026-52910
    label: "NVD: CVE-2026-52910 (last modified 2026-12-10)"
  - url: https://www.securityweek.com/linux-kernel-flaw-targeted-in-llm-assisted-attacks-added-to-cisa-kev/
    label: SecurityWeek (2026-12-10)
  - url: https://securityaffairs.com/205132/security/u-s-cisa-adds-whatsapp-linux-kernel-microsoft-net-framework-f5-and-cisco-secure-email-gateway-flaws-to-its-known-exploited-vulnerabilities-catalog.html
    label: Security Affairs (2026-12-10)
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.42"
---

# CrowdStrike: a human-guided LLM agent broke into Apereo CAS single sign-on at three organisations in five days, taking about 9,000 MFA seeds and signing keys

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

## Summary

**On 7 December 2026 CrowdStrike Counter Adversary Operations reported that an unattributed actor compromised Apereo CAS, an open-source single sign-on server, at three organisations between 4 and 9 October 2026, and that the operator "almost certainly relied on an LLM-enabled agentic framework to generate and execute most commands, with human intervention at key phase transitions".** The likely way in was an unauthenticated Spring Expression Language (SpEL) injection in CAS theme resolution that had no CVE; Apereo says it was reported on 4 September and patched (CAS 7.3.8.3) with an advisory on 8 September, before the intrusions. At a US logistics company the actor dumped the LDAP directory, overwrote four account passwords, generated SSO tickets for six downstream applications and failed to escape the container with a kernel exploit (CVE-2026-52910). At a multinational insurer it took around 9,000 TOTP seeds from the Oracle MFA database plus Kerberos keytabs, SAML signing keys and OAuth/JWT signing material. At a US insurer, in one 74-minute session, it reverse-engineered a proprietary encryption class in under six minutes, Kerberoasted six service accounts, extracted a LAPS password and took a wildcard TLS private key. CrowdStrike points to responses "often within seconds", pauses of 8 to 21 minutes before changes of objective, tooling rebuilt for each target and no model refusals. It assesses "with moderate confidence" a custom or fine-tuned model with cyber capabilities comparable to dealignai/MiMo-V2.6-Flash-RL-UNCENSORED or Zhipu AI's GLM-5.3. A few language artifacts suggest a Turkish-speaking operator; CrowdStrike names no adversary and did not establish whether the stolen secrets were used.

## Attack chain

```mermaid
flowchart LR
    A["Unauthenticated SpEL injection in CAS<br/>theme resolution (no CVE; patched 2026-09-08)"]:::entry
    B["Human-guided LLM agent runs commands<br/>at machine speed from the CAS Java process;<br/>operator pauses 8-21 min between phases"]:::step
    C["LDAP dump, password overwrites, SSO tickets;<br/>~9,000 TOTP seeds, keytabs, SAML/JWT keys;<br/>Kerberoasting, LAPS, TLS private key"]:::step
    D["Authentication secrets of three organisations<br/>in the actor's hands; use not established"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**What CrowdStrike reported.** In a blog post dated 7 December 2026, CrowdStrike Counter Adversary Operations describes "Three intrusions. Five days." against Apereo Central Authentication Service (CAS), an open-source single sign-on server used across enterprises. The victims are not named: CrowdStrike describes them as a US-based logistics company, a multinational insurance company and a US-based insurance company. The research was first shared with CyberScoop, and The Register, The Hacker News and BleepingComputer reported it the same day.

**The way in.** CrowdStrike did not observe the first exploit directly, but every attacker command ran as a child of the CAS Java process, and in one case the actor re-exploited the same server through a SpEL injection in the CAS theme-resolution mechanism. Its characteristics "closely match" Apereo's disclosure of 8 September 2026, which describes unauthenticated command execution through a crafted theme header sent to the public login endpoint, affecting CAS 7.3.x and fixed in 7.3.8.3. The flaw had no CVE, which CrowdStrike says made it harder for scanners and patch programs to catch, and CrowdStrike asked Apereo to request one. In a statement to The Register after publication, Apereo said the flaw was brought to the project on 4 September, validated, patched and announced on 8 September, "just four days after the initial report and before the incidents described". Apereo's own advisory says the issue was found "almost entirely" through AI analysis by anonymous third-party researchers.

**Case 1: US logistics company, 4 October.** Starting at 02:26 UTC against a minimal Alpine container running CAS, the actor opened a TLS reverse shell through BusyBox `ssl_client` to 84.75.40[.]95, pulled a custom Java toolkit from that server, dumped the LDAP directory with stolen admin credentials, overwrote passwords for four accounts, generated SSO tickets for six downstream applications, scraped an internal management portal and tried SSH to the Docker host. Between 04:02 and 04:13 UTC it ran a modified public proof of concept for a Linux kernel privilege escalation and container escape (CVE-2026-52910) three times, checking `/tmp/poc.log` between attempts; CrowdStrike found no evidence that it worked. The operation ran for about three hours inside one container.

**Case 2: multinational insurer, 5 October.** Between 03:48 and 04:57 UTC the actor gained code execution on two neighbouring CAS hosts running on Tomcat. About ten minutes in it had bulk-dumped around 9,000 TOTP seeds from the Oracle MFA database, and it also took Kerberos keytabs, SAML identity-provider signing keys and OAuth/JWT signing material, which CrowdStrike says is everything needed to forge authentication tokens and bypass MFA across every system CAS federates. It then planted an SSH key labelled `root@blackfyre`, tried seven different tunnelling methods to reach 84.75.40[.]95 through the corporate proxy (success unclear), left a private key to its own infrastructure on the victim's disk, and ran a cleanup of almost 80 commands.

**Case 3: US insurer, 9 October.** Between 01:22 and 02:36 UTC the actor hit three load-balanced CAS nodes. A command carried the token `KANAL-TEST-blackfyre` and Turkish strings, tying it to case 2. Because the load balancer scattered requests across nodes, each command was written to be self-contained. Using only tools on the server (`jar`, `unzip`, `python3`, `jshell`), it located a proprietary encryption class inside the CAS WAR, extracted its strings, and in about four minutes built an in-memory JShell payload that loaded the class by reflection and decrypted the stored LDAP bind password. It then moved into Active Directory, Kerberoasted six service accounts, extracted a LAPS password, swept an NFS share for credentials and took a wildcard TLS certificate's private key, all in a single 74-minute session with no C2 channel and no persistence.

**Why CrowdStrike says an LLM agent did the work.** CrowdStrike calls the campaign "almost certainly conducted via a human-assisted automated agent or LLM-assisted framework". The actor oriented itself and responded "often within seconds", fell back through alternatives in rapid succession, and issued commands in sub-second clusters. The longest pauses, 8 to 21 minutes, came before complete changes of objective, which CrowdStrike reads as a person parsing stolen data, moving the agent to the next phase or debugging tools. Tooling, status tokens, C2 ports and exfiltration methods differed in each case, and each intrusion was more refined than the last, which CrowdStrike says suggests a "skill harness" that learns from one attack to the next. In case 3 the reflective decryption payload targeted a misspelled class name in proprietary code, so it "could only have been crafted and tested live on the compromised system". CrowdStrike saw no refusal or safety leakage, and on that basis and the command quality it assesses "with moderate confidence" a custom or fine-tuned model comparable to dealignai/MiMo-V2.6-Flash-RL-UNCENSORED or GLM-5.3. CyberScoop's article reduces this to "a custom version of the Chinese open-source model GLM"; this record follows CrowdStrike's own wording. CrowdStrike's Adam Meyers told CyberScoop it was a "human-in-the-loop approach where they're still using agentic tools, but they're guiding the attack".

**What is not known.** The victims, the multinational insurer's home country, the agent framework and the model are not identified. CrowdStrike does not attribute the activity to a named adversary: language artifacts suggest a Turkish speaker, but working hours fit UTC+7 to UTC+10 (or UTC-8 to UTC-6). It describes the follow-on activity as consistent with an initial access broker, and BleepingComputer reports that CrowdStrike did not establish whether the stolen secrets were used.

**Update (9 December 2026) — CISA separately lists the kernel flaw as exploited.** On 9 December CISA added CVE-2026-52910, the Linux kernel BPF reuseport race condition (use-after-free) that the actor tried and failed to use for a container escape in case 1, to its Known Exploited Vulnerabilities catalog, with a federal due date of 12 December, forensic triage required and ransomware use marked "Unknown". CISA gave no details of the exploitation it relied on. The NVD entry for the CVE, last modified on 10 December, lists CrowdStrike's Apereo report among its references, and SecurityWeek (10 December) notes that reference while reporting that CISA did not share details; Security Affairs (10 December) writes that there were no publicly confirmed exploitation cases or attributions in the available reporting. Nothing in the catalog entry ties the listing to this campaign, and this record does not treat it as confirmation that the escape attempt succeeded; CrowdStrike's finding that it failed stands. The flaw was publicly disclosed in June 2026 and fixed in the stable kernel trees.

**How it is graded.** `incident`: three real intrusions investigated by CrowdStrike. `WEAPON`: a human operator deliberately ran the intrusions through an LLM agent. `CRED`: LDAP and AD credentials, passwords decrypted from CAS configuration, Kerberos tickets and a LAPS password were taken and used to move further. `EXFIL`: the TOTP seeds, signing keys and TLS private key left the victims' networks. `real_harm: true`: authentication secrets of three real organisations were stolen. `high`, not `critical`: three organisations, MFA and signing material for every federated application at one of them, but no disclosed downstream use. `confidence: A`: CrowdStrike's own forensic report with timelines and indicators, reported independently by four outlets and answered by Apereo. `ai_involvement: confirmed`: CrowdStrike's "almost certainly" judgement on the agentic framework; only the model identification is held at moderate confidence.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | CrowdStrike Counter Adversary Operations: LLM-Assisted Campaign Against Apereo CAS Demonstrates Iterative AI Capabilities (2026-12-07) | <https://www.crowdstrike.com/en-us/blog/crowdstrike-observed-llm-assisted-campaign-against-apereo-cas/> |
| 2 | Apereo CAS vulnerability disclosure (2026-09-08) | <https://apereo.github.io/2026/09/08/vuln/> |
| 3 | CyberScoop (2026-12-07) | <https://cyberscoop.com/crowdstrike-apereo-hacks-open-source-ai-tools/> |
| 4 | The Register (2026-12-07, with Apereo's statement) | <https://www.theregister.com/security/2026/12/07/now-were-starting-to-see-ai-bots-fake-sign-in-credentials-after-learning-from-past-attacks/5315159> |
| 5 | The Hacker News (2026-12-07) | <https://thehackernews.com/2026/12/ai-assisted-hacker-breaches-apereo-cas.html> |
| 6 | BleepingComputer | <https://www.bleepingcomputer.com/news/security/ai-assisted-hackers-stole-auth-secrets-in-apereo-cas-attacks/> |
| 7 | CISA Known Exploited Vulnerabilities catalog: CVE-2026-52910 (added 2026-12-09) | <https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-52910> |
| 8 | NVD: CVE-2026-52910 (last modified 2026-12-10) | <https://nvd.nist.gov/vuln/detail/CVE-2026-52910> |
| 9 | SecurityWeek (2026-12-10) | <https://www.securityweek.com/linux-kernel-flaw-targeted-in-llm-assisted-attacks-added-to-cisa-kev/> |
| 10 | Security Affairs (2026-12-10) | <https://securityaffairs.com/205132/security/u-s-cisa-adds-whatsapp-linux-kernel-microsoft-net-framework-f5-and-cisco-secure-email-gateway-flaws-to-its-known-exploited-vulnerabilities-catalog.html> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-12-07` (raw: 2026-12-07 (CrowdStrike Counter Adversary Operations blog); intrusions 2026-10-04 (US logistics), 2026-10-05 (multinational insurer), 2026-10-09 (US insurer); the likely entry flaw was reported to Apereo 2026-09-04 and patched 2026-09-08, precision `day`) |
| Kind | Real incident `incident` |
| Type | [`WEAPON`](../../taxonomy/types.md#weapon) [`CRED`](../../taxonomy/types.md#cred) [`EXFIL`](../../taxonomy/types.md#exfil) |
| Severity | **High** `high` |
| Confidence | **A** — CrowdStrike's own forensic report with timelines and indicators; CyberScoop, The Register, The Hacker News and BleepingComputer report it; Apereo responded |
| Real harm | Yes — LDAP data, about 9,000 TOTP seeds, signing keys, Kerberos tickets, a LAPS password and a TLS private key were taken from three real organisations |
| AI involvement | Confirmed `confirmed` — CrowdStrike: "almost certainly" an LLM-enabled agentic framework generated and executed most commands; the model is identified only "with moderate confidence" |
| Region | [United States](../../regions/us.md) · [Global](../../regions/global.md) |
| Archive ID | `2026-12-07-crowdstrike-apereo-cas-llm-agent-intrusions` |

<sub>**Why this classification:** A human operator deliberately ran three real intrusions through an LLM agent (`WEAPON`), harvesting and reusing credentials (`CRED`) and carrying MFA seeds, signing keys and a TLS private key out of the victims' networks (`EXFIL`), hence `incident` and `real_harm: true`. `high`, not `critical`: three unnamed organisations and no disclosed downstream use of the stolen secrets. `confirmed` AI involvement rests on CrowdStrike's "almost certainly" assessment of the agentic framework; the model is only a moderate-confidence comparison and is not treated as established. Region `US` plus `GLOBAL` because two victims are US-based and the multinational insurer's country is not given. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Offensive AI capability evolution](../../topics/offensive-ai.md)

**Related records:**

- `2026-12-01` [Microsoft links an ISP Linux intrusion to a CyberStrikeAI console](2026-12-01-microsoft-cyberstrikeai-isp-linux-intrusion.md)<br>  <sub>Another vendor forensic case, a week earlier, of machine-speed intrusions run from an AI offensive framework</sub>
- `2026-11-30` [CISA says it has responded to numerous incidents in which attackers used agentic offensive frameworks](../2026-11/2026-11-30-cisa-agentic-offensive-frameworks-us-incidents.md)<br>  <sub>The US government view of the same class of agent-driven intrusion</sub>
- `2026-11-24` [Switzerland's NCSC confirms its first successful AI-agent cyberattacks](../2026-11/2026-11-24-swiss-ncsc-first-ai-agent-attacks.md)<br>  <sub>A national CERT confirming agent-driven intrusions in the same period</sub>

---

[← 2026-12 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-12/2026-12-07-crowdstrike-apereo-cas-llm-agent-intrusions.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
