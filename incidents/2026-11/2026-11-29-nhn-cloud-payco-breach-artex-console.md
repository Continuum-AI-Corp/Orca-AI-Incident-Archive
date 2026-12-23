---
id: 2026-11-29-nhn-cloud-payco-breach-artex-console
title: "South Korea's NHN Cloud is breached and data of about 6 million NHN Payco members leaks, along with data of other customers; an ARTEX console was seen on an IP address linked to the attack, but its use is unconfirmed"
title_zh: "韩国 NHN Cloud 遭入侵，约 600 万 NHN Payco 会员及其他客户的数据外泄；一个与攻击有关的 IP 上出现过 ARTEX 控制台，但是否用于攻击未经证实"
title_ja: "韓国NHN Cloudに不正侵入、NHN Payco会員約600万人と他の顧客企業のデータが流出　攻撃関連IPでARTEXのコンソールを観測、使用は未確認"
title_ko: "NHN클라우드 침해로 NHN페이코 회원 약 600만 명과 다른 고객사 데이터 유출… 공격 관련 IP에서 ARTEX 콘솔 관측, 실제 사용은 미확인"
title_de: "Einbruch bei NHN Cloud in Südkorea: Daten von rund 6 Millionen NHN-Payco-Mitgliedern und weiterer Kunden abgeflossen; auf einer mit dem Angriff verbundenen IP-Adresse wurde eine ARTEX-Konsole gesehen, ihr Einsatz ist unbestätigt"
title_fr: "Le sud-coréen NHN Cloud est piraté et les données d'environ 6 millions de membres de NHN Payco fuitent, ainsi que celles d'autres clients ; une console ARTEX a été vue sur une adresse IP liée à l'attaque, mais son utilisation n'est pas confirmée"
title_es: "La surcoreana NHN Cloud sufre una intrusión y se filtran datos de unos 6 millones de miembros de NHN Payco y de otros clientes; se vio una consola de ARTEX en una dirección IP vinculada al ataque, pero su uso no está confirmado"
date: 2026-11-29
date_raw: "2026-11-29 05:25 KST (first intrusion attempt, per NHN Cloud); ARTEX first seen on the address 2026-12-01; customer data taken 2026-12-04 to 12-05; NHN Cloud notice 2026-12-06; NHN Payco disclosure 2026-12-08; NHN Cloud notice corrected 2026-12-19"
date_precision: day

kind: incident
type: [WEAPON, EXFIL]
severity: critical
confidence: B
real_harm: true
ai_involvement: unverified

region: [KR]

summary: |
  **On 29 November 2026 attackers made their first attempt to break into NHN Cloud, a South Korean cloud provider, and by 5 December data had been taken from several of its customers, among them the payment service NHN Payco, which reported about 5.7 million individual and 360,000 merchant members affected. An ARTEX console was recorded on one of the two IP addresses NHN Cloud asked customers to check, but nobody has confirmed that ARTEX was used in the attack.** NHN Payco says the data left between 14:00 and 18:00 on 5 December: names, addresses, phone numbers and account numbers in encrypted form; dates of birth, gender, nationality and a cross-service identifier (CI) unencrypted; and, for some members, encrypted resident registration numbers and ID images. It says logins, payment passwords and card data were not taken. Soongsil University (31,718 people), the operator of SK Telecom's T-deal shop and the Kia Shop online store (about 900,000 people, according to press reports) also disclosed leaks. NHN Cloud's first notice, on 6 December, blamed a flaw in an NVIDIA GPU driver and said no personal-data leak had been confirmed. The notice was corrected on 19 December: it no longer states the driver cause, says instead that credentials were exposed and malicious scripts were uploaded and run, and acknowledges that some customers' personal data leaked. It does not say whether the driver flaw has been ruled out. The tracker Offensive.Agency first recorded ARTEX on the address on 1 December, two days after the first intrusion attempt. A security-industry source told Yonhap it is "too early to conclude that ARTEX directly caused the incident".

summary_zh: |
  **2026 年 11 月 29 日，攻击者首次尝试入侵韩国云服务商 NHN Cloud；到 12 月 5 日，它的多家客户已有数据被取走，其中支付服务 NHN Payco 通报约 570 万名个人会员和约 36 万名商户会员受影响。NHN Cloud 要求客户排查的两个 IP 地址中，有一个曾被记录到 ARTEX 控制台，但没有任何一方证实攻击中使用了 ARTEX。** NHN Payco 称，数据在 12 月 5 日 14 时至 18 时之间流出：姓名、地址、手机号和账号为加密状态；出生日期、性别、国籍和跨服务关联识别码（CI）未加密；部分会员还涉及加密的居民登记号和身份证件图像。它表示登录信息、支付密码和银行卡信息未被取走。崇实大学（31,718 人）、SK 电讯购物服务 T-deal 的运营方，以及起亚官方网店 Kia Shop（据媒体报道约 90 万人）也公布了泄露。NHN Cloud 12 月 6 日的首份公告把原因归于某 NVIDIA GPU 驱动的漏洞，并称未确认有个人信息泄露。该公告于 12 月 19 日更正：不再写驱动这一原因，改称部分认证信息暴露、恶意脚本被上传并执行，并承认部分客户的个人信息已泄露；公告没有说明驱动漏洞是否已被排除。追踪网站 Offensive.Agency 于 12 月 1 日首次在该地址记录到 ARTEX，即首次入侵尝试两天之后。一名安全业界人士对韩联社表示，“断定该事故由 ARTEX 直接造成还为时尚早”。

summary_ja: |
  **2026年11月29日、韓国のクラウド事業者NHN Cloudへの最初の侵入の試みがあり、12月5日までに複数の顧客企業からデータが持ち出された。その1社である決済サービスNHN Paycoは、個人会員約570万人と加盟店会員約36万人が影響を受けたと公表した。NHN Cloudが顧客に確認を求めた2つのIPアドレスの一方でARTEXのコンソールが記録されていたが、攻撃にARTEXが使われたことを確認した者はいない。** NHN Paycoによると、データは12月5日14時から18時の間に流出した。氏名、住所、携帯電話番号、口座番号は暗号化された状態、生年月日、性別、国籍、サービス横断の識別子（CI）は暗号化されていない状態で、一部の会員では暗号化された住民登録番号と身分証の画像も含まれる。ログイン情報、決済パスワード、カード情報は流出していないという。崇実大学（31,718人）、SKテレコムの通販サービス「T-deal」の運営会社、起亜の公式通販サイト「Kia Shop」（報道によれば約90万人）も流出を公表した。NHN Cloudは12月6日の最初の告知で、原因をNVIDIA製GPUドライバーの脆弱性とし、個人情報の流出は確認されていないとしていた。告知は12月19日に訂正され、ドライバーが原因という記述はなくなり、認証情報の一部が露出して悪意あるスクリプトがアップロード・実行されたという説明に変わり、一部顧客の個人情報流出も認めた。ドライバーの脆弱性が原因から除外されたかどうかは述べていない。追跡サイトOffensive.Agencyがこのアドレスで初めてARTEXを記録したのは12月1日で、最初の侵入の試みの2日後だった。セキュリティ業界の関係者は聯合ニュースに「ARTEXが直接この事故を引き起こしたと断定するのは時期尚早だ」と述べた。

summary_ko: |
  **2026년 11월 29일 한국 클라우드 사업자 NHN클라우드에 대한 최초 침입 시도가 있었고, 12월 5일까지 여러 고객사에서 데이터가 빠져나갔다. 그중 간편결제 서비스 NHN페이코는 개인회원 약 570만 명과 가맹점회원 약 36만 명이 영향을 받았다고 밝혔다. NHN클라우드가 고객사에 점검을 요청한 IP 주소 2개 중 1개에서 ARTEX 콘솔이 관측된 기록이 있지만, 공격에 ARTEX가 쓰였다고 확인한 곳은 없다.** NHN페이코에 따르면 데이터는 12월 5일 오후 2시에서 6시 사이에 유출됐다. 이름, 주소, 휴대전화번호, 계좌번호는 암호화된 상태였고 생년월일, 성별, 국적, 연계정보(CI)는 암호화되지 않았으며, 일부 회원은 암호화된 주민등록번호와 신분증 이미지도 포함됐다. 로그인 정보, 결제 비밀번호, 카드 정보는 유출되지 않았다고 한다. 숭실대(31,718명), SK텔레콤 쇼핑 서비스 티딜의 운영사, 기아 공식 온라인몰 기아샵(언론 보도 기준 약 90만 명)도 유출을 공표했다. NHN클라우드는 12월 6일 첫 공지에서 엔비디아 GPU 드라이버의 취약점을 원인으로 들고 개인정보 유출은 확인되지 않았다고 했다. 이 공지는 12월 19일 정정돼 드라이버가 원인이라는 내용이 빠졌고, 대신 인증정보 일부가 노출되고 악성 스크립트가 업로드·실행됐다고 설명하며 일부 고객사의 개인정보 유출을 인정했다. 드라이버 취약점이 원인에서 배제됐는지는 밝히지 않았다. 추적 사이트 Offensive.Agency가 해당 주소에서 ARTEX를 처음 기록한 것은 최초 침입 시도 이틀 뒤인 12월 1일이다. 한 보안업계 관계자는 연합뉴스에 "해당 사고가 아르텍스에 의해 직접 발생했다고 단정하기는 이르다"고 말했다.

summary_de: |
  **Am 29. November 2026 versuchten Angreifer erstmals, beim südkoreanischen Cloud-Anbieter NHN Cloud einzudringen, und bis zum 5. Dezember waren Daten mehrerer Kunden entwendet, darunter des Bezahldienstes NHN Payco, der rund 5,7 Millionen Privat- und 360.000 Händlermitglieder als betroffen meldete. Auf einer der beiden IP-Adressen, die NHN Cloud seine Kunden zu prüfen bat, wurde eine ARTEX-Konsole erfasst, doch niemand hat bestätigt, dass ARTEX bei dem Angriff eingesetzt wurde.** Laut NHN Payco flossen die Daten am 5. Dezember zwischen 14 und 18 Uhr ab: Namen, Adressen, Telefon- und Kontonummern verschlüsselt; Geburtsdatum, Geschlecht, Nationalität und eine dienstübergreifende Kennung (CI) unverschlüsselt; bei einigen Mitgliedern außerdem verschlüsselte Einwohnerregisternummern und Ausweisbilder. Anmeldedaten, Zahlungspasswörter und Kartendaten seien nicht abgeflossen. Auch die Soongsil-Universität (31.718 Personen), der Betreiber des Shops T-deal von SK Telecom und der Onlineshop Kia Shop (laut Presseberichten rund 900.000 Personen) meldeten Datenabflüsse. In der ersten Mitteilung vom 6. Dezember nannte NHN Cloud eine Schwachstelle in einem NVIDIA-GPU-Treiber als Ursache und erklärte, ein Abfluss personenbezogener Daten sei nicht bestätigt. Am 19. Dezember wurde die Mitteilung korrigiert: Sie nennt den Treiber nicht mehr als Ursache, spricht stattdessen von offengelegten Zugangsdaten sowie hochgeladenen und ausgeführten Schadskripten und räumt ein, dass personenbezogene Daten einiger Kunden abgeflossen sind. Ob die Treiberlücke ausgeschlossen wurde, sagt sie nicht. Der Tracker Offensive.Agency erfasste ARTEX auf der Adresse erstmals am 1. Dezember, zwei Tage nach dem ersten Eindringversuch. Eine Quelle aus der Sicherheitsbranche sagte Yonhap, es sei „zu früh, um zu schließen, dass ARTEX den Vorfall direkt verursacht hat“.

summary_fr: |
  **Le 29 novembre 2026, des attaquants ont tenté pour la première fois de s'introduire chez NHN Cloud, un fournisseur de cloud sud-coréen, et au 5 décembre des données avaient été dérobées à plusieurs de ses clients, dont le service de paiement NHN Payco, qui a fait état d'environ 5,7 millions de membres particuliers et 360 000 membres commerçants touchés. Une console ARTEX a été relevée sur l'une des deux adresses IP que NHN Cloud a demandé à ses clients de vérifier, mais personne n'a confirmé qu'ARTEX ait servi à l'attaque.** Selon NHN Payco, les données sont sorties le 5 décembre entre 14 h et 18 h : noms, adresses, numéros de téléphone et de compte sous forme chiffrée ; date de naissance, sexe, nationalité et un identifiant commun à plusieurs services (CI) en clair ; et, pour certains membres, numéros d'enregistrement de résident et images de pièces d'identité chiffrés. Les identifiants de connexion, mots de passe de paiement et données de carte n'auraient pas été dérobés. L'université Soongsil (31 718 personnes), l'exploitant de la boutique T-deal de SK Telecom et la boutique en ligne Kia Shop (environ 900 000 personnes, selon la presse) ont aussi annoncé des fuites. Le premier avis de NHN Cloud, le 6 décembre, attribuait l'intrusion à une faille dans un pilote de GPU NVIDIA et indiquait qu'aucune fuite de données personnelles n'était confirmée. L'avis a été corrigé le 19 décembre : il ne mentionne plus le pilote comme cause, indique que des identifiants ont été exposés et que des scripts malveillants ont été téléversés et exécutés, et reconnaît que des données personnelles de certains clients ont fuité. Il ne dit pas si la faille du pilote a été écartée. Le site de suivi Offensive.Agency a relevé ARTEX sur cette adresse pour la première fois le 1er décembre, deux jours après la première tentative d'intrusion. Une source du secteur de la sécurité a déclaré à Yonhap qu'il est « trop tôt pour conclure qu'ARTEX a directement causé l'incident ».

summary_es: |
  **El 29 de noviembre de 2026 unos atacantes intentaron por primera vez entrar en NHN Cloud, un proveedor de nube surcoreano, y para el 5 de diciembre se habían sustraído datos de varios de sus clientes, entre ellos el servicio de pagos NHN Payco, que informó de unos 5,7 millones de miembros particulares y 360.000 comercios afectados. En una de las dos direcciones IP que NHN Cloud pidió revisar a sus clientes se había registrado una consola de ARTEX, pero nadie ha confirmado que ARTEX se usara en el ataque.** Según NHN Payco, los datos salieron el 5 de diciembre entre las 14:00 y las 18:00: nombres, direcciones, teléfonos y números de cuenta cifrados; fecha de nacimiento, sexo, nacionalidad y un identificador común a varios servicios (CI) sin cifrar; y, en algunos miembros, números de registro de residente e imágenes de documentos de identidad cifrados. Afirma que no se sustrajeron credenciales de acceso, contraseñas de pago ni datos de tarjetas. La Universidad Soongsil (31.718 personas), el operador de la tienda T-deal de SK Telecom y la tienda en línea Kia Shop (unas 900.000 personas, según la prensa) también comunicaron filtraciones. El primer aviso de NHN Cloud, del 6 de diciembre, atribuía la intrusión a un fallo en un controlador de GPU de NVIDIA y decía que no se había confirmado ninguna filtración de datos personales. El aviso se corrigió el 19 de diciembre: ya no indica el controlador como causa, dice en su lugar que quedaron expuestas credenciales y que se subieron y ejecutaron scripts maliciosos, y reconoce que se filtraron datos personales de algunos clientes. No aclara si se ha descartado el fallo del controlador. El rastreador Offensive.Agency registró ARTEX en esa dirección por primera vez el 1 de diciembre, dos días después del primer intento de intrusión. Una fuente del sector de la seguridad dijo a Yonhap que es «demasiado pronto para concluir que ARTEX causó directamente el incidente».

sources:
  - url: https://www.nhncloud.com/kr/support/notice/10363
    label: "NHN Cloud: notice on the security breach and resulting damage (2026-12-06, corrected version, in Korean)"
  - url: https://offensive.agency/host/84.32.70.155
    label: "Offensive.Agency: host page for 84.32.70[.]155 (ARTEX first seen 2026-12-01)"
  - url: https://www.dailysecu.com/news/articleView.html?idxno=210377
    label: "DailySecu: NHN Cloud corrects its breach notice (2026-12-20, in Korean)"
  - url: https://www.dailysecu.com/news/articleView.html?idxno=210023
    label: "DailySecu: ARTEX console seen on an IP linked to the NHN Cloud attack (2026-12-07, in Korean)"
  - url: https://www.koreancenter.or.kr/news/articleView.html?idxno=1451136
    label: "Yonhap, via its Korean Center site: security industry on the ARTEX trace (2026-12-08, in Korean)"
  - url: https://www.koreancenter.or.kr/news/articleView.html?idxno=1451355
    label: "Yonhap, via its Korean Center site: hypervisor compromise and spread to the Pangyo region (2026-12-09, in Korean)"
  - url: https://www.mt.co.kr/en/tech/2026/12/08/2026120814171931611
    label: "Money Today: NHN Payco data breach exposes personal information of 6.06 million users and merchants (2026-12-08)"
  - url: https://news.mtn.co.kr/article/2026120815593060637
    label: "MTN: NHN Cloud says the Payco leak resulted from the Gwangju breach (2026-12-08, in Korean)"
  - url: https://www.kdfnews.com/news/articleView.html?idxno=191989
    label: "KDF News: Payco leak, ARTEX trace and other NHN group incidents (2026-12-09, in Korean)"
  - url: https://byline.network/2026/12/14-662/
    label: "Byline Network: fallout spreads to T-deal and Kia Shop (2026-12-14, in Korean)"
  - url: https://www.dailysecu.com/news/articleView.html?idxno=210161
    label: "DailySecu: Soongsil University leak affects 31,718 people (2026-12-11, in Korean)"
  - url: https://zdnet.co.kr/view?no=20261210094116
    label: "ZDNet Korea: Incross confirms leak of T-deal member data (2026-12-10, in Korean)"
  - url: https://www.ithome.com.tw/news/181117
    label: "iThome: NHN Cloud's original notice and the two IP addresses (2026-12-08, in Chinese)"
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.45"
---

# South Korea's NHN Cloud is breached and data of about 6 million NHN Payco members leaks, along with data of other customers; an ARTEX console was seen on an IP address linked to the attack, but its use is unconfirmed

![severity: critical](https://img.shields.io/badge/severity-critical-88091D?style=flat-square) ![confidence: B](https://img.shields.io/badge/confidence-B-2359A8?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

> [!WARNING]
> **AI involvement is not confirmed.** The only link to AI is that an ARTEX web console was recorded on 84.32.70[.]155, one of two addresses NHN Cloud asked customers to look for in their logs. NHN Cloud does not mention AI or ARTEX. A security-industry source told Yonhap it is "too early to conclude that ARTEX directly caused the incident", DailySecu says actual use is unconfirmed, and the tracker that recorded the console says a listing "says nothing about who runs it". **The stated cause has also changed:** NHN Cloud's corrected notice no longer gives the NVIDIA GPU-driver flaw as the cause, without saying whether it has been ruled out.

## Summary

**On 29 November 2026 attackers made their first attempt to break into NHN Cloud, a South Korean cloud provider, and by 5 December data had been taken from several of its customers, among them the payment service NHN Payco, which reported about 5.7 million individual and 360,000 merchant members affected. An ARTEX console was recorded on one of the two IP addresses NHN Cloud asked customers to check, but nobody has confirmed that ARTEX was used in the attack.** NHN Payco says the data left between 14:00 and 18:00 on 5 December: names, addresses, phone numbers and account numbers in encrypted form; dates of birth, gender, nationality and a cross-service identifier (CI) unencrypted; and, for some members, encrypted resident registration numbers and ID images. It says logins, payment passwords and card data were not taken. Soongsil University (31,718 people), the operator of SK Telecom's T-deal shop and the Kia Shop online store (about 900,000 people, according to press reports) also disclosed leaks. NHN Cloud's first notice, on 6 December, blamed a flaw in an NVIDIA GPU driver and said no personal-data leak had been confirmed. The notice was corrected on 19 December: it no longer states the driver cause, says instead that credentials were exposed and malicious scripts were uploaded and run, and acknowledges that some customers' personal data leaked. It does not say whether the driver flaw has been ruled out. The tracker Offensive.Agency first recorded ARTEX on the address on 1 December, two days after the first intrusion attempt. A security-industry source told Yonhap it is "too early to conclude that ARTEX directly caused the incident".

## Attack chain

```mermaid
flowchart LR
    A["29 Nov, 05:25 KST: first attempt to<br/>break into NHN Cloud; credentials<br/>exposed (corrected notice)"]:::entry
    B["Malicious scripts uploaded and run;<br/>customer instances on a compromised<br/>hypervisor talk to outside hosts"]:::step
    C["ARTEX console recorded from 1 Dec on<br/>one of the two listed addresses;<br/>use in the attack unconfirmed"]:::step
    D["4-5 Dec: data taken from customers;<br/>about 6.06 million NHN Payco members,<br/>Soongsil University, T-deal, Kia Shop"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**NHN Cloud's account, before and after the correction.** The notice dated 6 December puts the first intrusion attempt at about 05:25 on 29 November, with the exact time still under investigation. As first published it said, according to DailySecu and iThome, that containers in the Gwangju region were breached through a vulnerability in some NVIDIA GPU drivers, gave no CVE, and said no personal-data leak had been confirmed. DailySecu compared the versions and dates the last change to 19 December at 18:40. The corrected text, read for this record, says that "part of the credentials was exposed through outside attempts at unauthorised access, and malicious scripts were uploaded and run on some systems" (translated from the Korean); the scripts were deleted and the credentials replaced. The driver and the Gwangju containers are gone from the text. NHN Cloud says it corrected the cause and the personal-data sections following its investigation and apologises that parts of the first notice "differed from the findings", but does not say which parts, or whether the driver flaw has been ruled out. Reports from before 19 December that give the driver as the cause rest on the first version.

**What both versions say.** Some customer instances on a compromised hypervisor showed traces of communication with outside hosts. NHN Cloud blocked the external servers' addresses, disabled the API of a compromised operations-management tool, powered off and isolated the nodes used as stepping stones, and removed privileges it judged leaked. It reported the breach to the Korea Internet & Security Agency (KISA) and asked customers to check for traffic with 84.32.70[.]155 and 66.165.226[.]43. Yonhap reported on 9 December that, according to NHN Cloud, the breach is understood to have started in the Gwangju region and spread to the Pangyo region, where NHN Payco's virtual servers ran.

**NHN Payco.** The payment company disclosed on 8 December that about 5.7 million individual members and about 360,000 merchant members were affected. It dates the start of the attack to the same minute as NHN Cloud and the loss of data to between 14:00 and 18:00 on 5 December, and says it became aware on 6 December. Names, addresses, mobile numbers and account numbers left in encrypted form; dates of birth, gender, nationality and the CI identifier were not encrypted. For some members, encrypted resident registration numbers and ID images were taken, as were workplace details, sources of funds and transaction purposes in the clear. NHN Payco says login IDs, passwords, payment passwords, card data and the encryption keys were not taken. An NHN Cloud official told MTN that the company regards the Payco leak as damage from the Gwangju breach. Seoul police have opened an investigation.

**Other customers.** Soongsil University said on 10 December that data of 31,718 students, staff and graduates was taken from two of its systems on 5 December. Incross, which runs SK Telecom's T-deal shop, confirmed that unauthorised commands had run on its servers on 4-5 December and that members' internal identifiers and loyalty-point records were taken, but not names, addresses or payment data. NHN Commerce notified users of Kia Shop on 11 December that member IDs, names, CI and vehicle data had leaked, after access through the cloud provider's server-operation facilities; the figure of about 900,000 people comes from press reports. NHN Cloud has not published the number of customers affected.

**The ARTEX trace.** ARTEX is an AI-driven penetration-testing tool in which several models divide up reconnaissance, vulnerability checks and command execution. Offensive.Agency, which lists exposed consoles of such tools from ONYPHE scan data, shows ARTEX on 84.32.70[.]155 with its highest detection level: a web page with the ARTEX console title on port 443, last seen on 1 December, and a second, password-protected instance on port 8894, still seen on 22 December. The first sighting is two days after the first intrusion attempt and four days before the Payco data left. The other address, 66.165.226[.]43, is not in the tracker. DailySecu first reported the match on 7 December. The overlap shows that ARTEX ran on a server NHN Cloud associates with the attack. It does not show who ran it, or that it was used against NHN Cloud. DailySecu's later article on StealthMole's count of about 2,500 ARTEX servers in seven countries, 344 of them in South Korea, repeats the NHN observation as background and also says direct use has not been officially confirmed, so it is not counted here as a second sighting.

**What is not established.** How the attackers got in and obtained the credentials; whether the GPU driver played any part; whether ARTEX or any AI was used, and at which stage; who the attackers are; and how many customers were affected. Several other companies in the NHN group reported incidents in the same weeks, including NHN Dooray, NHN KCP and Japan's NHN Techorus; no common cause has been confirmed, and they are not counted here.

**How it is graded.** `incident`: a breach acknowledged by the provider and by its customers. `EXFIL`: customers confirm that personal data was taken. `WEAPON` is provisional and rests only on the ARTEX console. `critical` under the first trigger, confirmed real damage across several organisations: one cloud intrusion led to confirmed leaks at a payment company, a university and two online shops, with about 6.06 million Payco members alone. The grade reflects that damage, not the AI claim. `confidence: B`: the breach is documented by the companies themselves, while the AI link rests on one scan observation. `ai_involvement: unverified`, see the warning above. Dated to the first intrusion attempt.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | NHN Cloud: notice on the security breach and resulting damage (2026-12-06, corrected version, in Korean) | <https://www.nhncloud.com/kr/support/notice/10363> |
| 2 | Offensive.Agency: host page for 84.32.70[.]155 (ARTEX first seen 2026-12-01) | <https://offensive.agency/host/84.32.70.155> |
| 3 | DailySecu: NHN Cloud corrects its breach notice (2026-12-20, in Korean) | <https://www.dailysecu.com/news/articleView.html?idxno=210377> |
| 4 | DailySecu: ARTEX console seen on an IP linked to the NHN Cloud attack (2026-12-07, in Korean) | <https://www.dailysecu.com/news/articleView.html?idxno=210023> |
| 5 | Yonhap, via its Korean Center site: security industry on the ARTEX trace (2026-12-08, in Korean) | <https://www.koreancenter.or.kr/news/articleView.html?idxno=1451136> |
| 6 | Yonhap, via its Korean Center site: hypervisor compromise and spread to the Pangyo region (2026-12-09, in Korean) | <https://www.koreancenter.or.kr/news/articleView.html?idxno=1451355> |
| 7 | Money Today: NHN Payco data breach exposes personal information of 6.06 million users and merchants (2026-12-08) | <https://www.mt.co.kr/en/tech/2026/12/08/2026120814171931611> |
| 8 | MTN: NHN Cloud says the Payco leak resulted from the Gwangju breach (2026-12-08, in Korean) | <https://news.mtn.co.kr/article/2026120815593060637> |
| 9 | KDF News: Payco leak, ARTEX trace and other NHN group incidents (2026-12-09, in Korean) | <https://www.kdfnews.com/news/articleView.html?idxno=191989> |
| 10 | Byline Network: fallout spreads to T-deal and Kia Shop (2026-12-14, in Korean) | <https://byline.network/2026/12/14-662/> |
| 11 | DailySecu: Soongsil University leak affects 31,718 people (2026-12-11, in Korean) | <https://www.dailysecu.com/news/articleView.html?idxno=210161> |
| 12 | ZDNet Korea: Incross confirms leak of T-deal member data (2026-12-10, in Korean) | <https://zdnet.co.kr/view?no=20261210094116> |
| 13 | iThome: NHN Cloud's original notice and the two IP addresses (2026-12-08, in Chinese) | <https://www.ithome.com.tw/news/181117> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-11-29` (raw: 2026-11-29 05:25 KST (first intrusion attempt, per NHN Cloud); ARTEX first seen on the address 2026-12-01; customer data taken 2026-12-04 to 12-05; NHN Cloud notice 2026-12-06; NHN Payco disclosure 2026-12-08; NHN Cloud notice corrected 2026-12-19, precision `day`) |
| Kind | Real incident `incident` |
| Type | [`WEAPON`](../../taxonomy/types.md#weapon) [`EXFIL`](../../taxonomy/types.md#exfil) |
| Severity | **Critical** `critical` |
| Confidence | **B** — NHN Cloud's own notice and the customers' disclosures establish the breach; the ARTEX link rests on one tracker's scan record |
| Real harm | Yes — about 6.06 million NHN Payco members, 31,718 people at Soongsil University, and T-deal and Kia Shop customers |
| AI involvement | Unverified `unverified` — an ARTEX console was recorded on an address NHN Cloud links to the attack; no party has confirmed that ARTEX was used |
| Region | [South Korea](../../regions/kr.md) |
| Archive ID | `2026-11-29-nhn-cloud-payco-breach-artex-console` |

<sub>**Why this classification:** A cloud-provider breach that led to confirmed personal-data leaks at several customers (`EXFIL`), hence `incident`, `real_harm: true` and `critical` under the multi-organisation trigger. `WEAPON` is assigned provisionally because an ARTEX console was recorded on an address linked to the attack; since its use is unconfirmed, `ai_involvement: unverified` and `confidence: B`. The GPU-driver cause in the first notice is no longer stated by NHN Cloud and is not treated here as either established or disproved. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Offensive AI capability evolution](../../topics/offensive-ai.md)

**Related records:**

- `2026-10-06` [An open-source agentic pen-test tool (ARTEX) is tied to breaches at seven South Korean banks](../2026-10/2026-10-06-artex-ai-south-korea-banks.md)<br>  <sub>The earlier South Korean breaches in which ARTEX was traced through the attackers' own servers</sub>
- `2026-11-21` [German IT provider Planet IC says attackers used the ARTEX AI framework in the November breach of its Schwerin data centre, which kept municipal websites in Mecklenburg-Western Pomerania offline for weeks](2026-11-21-planet-ic-artex-data-center-breach.md)<br>  <sub>Another hosting provider breached the week before, where the victim itself named ARTEX</sub>
- `2026-10-03` [Taiwan's 91APP finds ARTEX traces after attackers took an order database behind up to 1,329 brands' online shops](../2026-10/2026-10-03-91app-commerce-cloud-artex-order-database-breach.md)<br>  <sub>Another shared platform whose breach reached many client businesses</sub>

---

[← 2026-11 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-11/2026-11-29-nhn-cloud-payco-breach-artex-console.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
