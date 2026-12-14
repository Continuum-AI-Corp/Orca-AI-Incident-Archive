---
id: 2026-10-29-binance-tradertraitor-internal-ai-tool-heist
title: "Binance says North Korea's TraderTraitor used an internal AI tool to take over two wallet engineers' computers on the way to a $6.34 billion theft"
title_zh: "币安称朝鲜 TraderTraitor 借一款内部 AI 工具控制两名钱包工程师的电脑，最终盗走约 63.4 亿美元"
title_ja: "Binance、北朝鮮TraderTraitorが社内AIツールを使ってウォレット担当エンジニア2人の端末を掌握し、約63.4億ドルを窃取したと報告"
title_ko: "바이낸스 \"북한 TraderTraitor가 내부 AI 도구로 지갑 엔지니어 2명의 컴퓨터를 장악한 뒤 약 63억 4천만 달러 탈취\""
title_de: "Binance: Nordkoreas TraderTraitor übernahm über ein internes KI-Werkzeug die Rechner zweier Wallet-Ingenieure – auf dem Weg zu einem Diebstahl von 6,34 Milliarden US-Dollar"
title_fr: "Binance affirme que TraderTraitor (Corée du Nord) a utilisé un outil d'IA interne pour prendre le contrôle des ordinateurs de deux ingénieurs wallet avant un vol de 6,34 milliards de dollars"
title_es: "Binance afirma que TraderTraitor, de Corea del Norte, usó una herramienta de IA interna para tomar el control de los ordenadores de dos ingenieros de wallets antes de un robo de 6.340 millones de dólares"
date: 2026-10-29
date_raw: "2026-10-29 (unauthorized transfers 20:05-23:56 UTC, after the attacker logged onto an engineer's computer 17:15-19:56; delegation cleared 2026-10-30 00:10 UTC). Earlier stages: tampered Homebrew install June 2026; fake job-interview repository September 2026; internal AI tool used 2026-10-20. FBI attribution 2026-10-31; Binance initial report 2026-11-03"
date_precision: day

kind: incident
type: [WEAPON, INFRA, CRED]
severity: critical
confidence: A
real_harm: true
ai_involvement: confirmed

region: [GLOBAL]

summary: |
  **Binance says that on 29 October 2026 attackers abused an internal wallet signing service to move about US$6.34 billion in digital assets out of its hot wallets, and that on 20 October they had "used an internal AI tool to gain control over" the computers of two wallet engineers, one of whom held a container deployment token.** The FBI attributed the theft on 31 October to North Korea's "TraderTraitor" activity. Binance's initial report of 3 November describes a multi-stage campaign: in June a wallet DevOps engineer looking for a popular AI coding tool installed a tampered Homebrew package, exposing the wallet team to the attackers; in September a second engineer ran a malicious "assignment" repository from a fake job interview on his work computer, and the malware went undetected; from that machine the attackers used the internal AI tool to reach the other two engineers; on 29 October they deployed a container with the stolen credentials and triggered a script against the signing service, then used Ethereum EIP-7702 delegations that kept moving funds after withdrawals were suspended. About US$2.85 billion was frozen or intercepted; Binance says it is absorbing the loss and had replenished 98% of impacted token assets by 31 October. Among its fixes it "rebuilt the affected internal AI tool and access controls". Binance has not named the tool, said what it is for or explained how the attackers used it, so whether it acts as an agent is not known. North Korea has called the FBI attribution a "grave political provocation".

summary_zh: |
  **币安称，2026 年 10 月 29 日攻击者滥用一项内部钱包签名服务，从其热钱包转走约 63.4 亿美元的数字资产；此前在 10 月 20 日，攻击者“使用一款内部 AI 工具取得了对”两名钱包工程师电脑的控制，其中一人的电脑上存有容器部署令牌。** FBI 于 10 月 31 日将这起盗窃归于朝鲜的“TraderTraitor”活动。币安 11 月 3 日的初步报告描述了一场多阶段行动：6 月，一名钱包 DevOps 工程师为安装一款流行的 AI 编程工具，装上了被篡改的 Homebrew 安装包，钱包团队因此暴露在攻击者视野中；9 月，另一名工程师在工作电脑上运行了假招聘面试给出的恶意“作业”代码仓库，恶意软件未被检测到；攻击者再从这台电脑借内部 AI 工具控制了另外两名工程师的电脑；10 月 29 日，攻击者用窃得的凭据部署容器、触发针对签名服务的脚本，并利用以太坊 EIP-7702 授权，在提现暂停后仍继续转移资金。约 28.5 亿美元被冻结或拦截；币安称损失由其自行承担，截至 10 月 31 日已补足 98% 受影响的代币资产。其整改措施之一是“重建受影响的内部 AI 工具及访问控制”。币安没有说出这款工具的名称和用途，也没有解释攻击者如何利用它，因此它是否具备 agent 能力并不清楚。朝鲜称 FBI 的归因是“严重的政治挑衅”。

summary_ja: |
  **Binanceは、2026年10月29日に攻撃者が社内のウォレット署名サービスを悪用し、ホットウォレットから約63.4億ドル相当のデジタル資産を移したと発表した。その前の10月20日には、攻撃者が「社内AIツールを使って」ウォレット担当エンジニア2人の端末を「掌握」しており、そのうち1人の端末にはコンテナのデプロイ権限トークンがあった。** FBIは10月31日、この窃取を北朝鮮の「TraderTraitor」の活動によるものとした。Binanceが11月3日に公表した初期報告は多段階の作戦を描いている。6月、ウォレットDevOps担当のエンジニアが人気のAIコーディングツールを導入しようとして改ざんされたHomebrewを入れ、ウォレットチームの存在が攻撃者に知られた。9月には別のエンジニアが偽の採用面接で渡された悪性の「課題」リポジトリを業務端末で実行し、マルウェアは検知されなかった。攻撃者はこの端末から社内AIツールを使って残る2人の端末に到達した。10月29日、盗んだ認証情報でコンテナをデプロイして署名サービスに対するスクリプトを起動し、さらにイーサリアムのEIP-7702の委任を使って出金停止後も資金を動かし続けた。約28.5億ドルが凍結・差し止めされ、Binanceは損失を自社で負担し、10月31日までに影響を受けたトークン資産の98%を補填したとしている。対策の一つとして「影響を受けた社内AIツールとアクセス制御を再構築した」。Binanceはツールの名称や用途、攻撃者がどう使ったかを明らかにしておらず、エージェントとして動作するものかどうかは分からない。北朝鮮はFBIの帰属を「重大な政治的挑発」と非難している。

summary_ko: |
  **바이낸스는 2026년 10월 29일 공격자가 내부 지갑 서명 서비스를 악용해 핫월렛에서 약 63억 4천만 달러 규모의 디지털 자산을 빼냈으며, 그보다 앞선 10월 20일 공격자가 "내부 AI 도구를 이용해" 지갑 엔지니어 2명의 컴퓨터를 "장악"했고 그중 한 명의 컴퓨터에 컨테이너 배포 권한 토큰이 있었다고 밝혔다.** FBI는 10월 31일 이 탈취를 북한의 'TraderTraitor' 활동으로 지목했다. 바이낸스가 11월 3일 낸 초기 보고서는 여러 단계에 걸친 공격을 설명한다. 6월 지갑 DevOps 엔지니어가 인기 AI 코딩 도구를 설치하려다 변조된 Homebrew를 설치해 지갑 팀이 공격자에게 노출됐다. 9월에는 다른 엔지니어가 가짜 채용 면접에서 받은 악성 '과제' 저장소를 업무용 컴퓨터에서 실행했고 악성코드는 탐지되지 않았다. 공격자는 이 컴퓨터에서 내부 AI 도구를 이용해 나머지 두 엔지니어의 컴퓨터에 접근했다. 10월 29일 탈취한 자격 증명으로 컨테이너를 배포해 서명 서비스를 겨냥한 스크립트를 실행했고, 이더리움 EIP-7702 위임을 이용해 출금이 중단된 뒤에도 자금을 계속 옮겼다. 약 28억 5천만 달러가 동결되거나 차단됐으며, 바이낸스는 손실을 자체 부담하고 10월 31일까지 영향받은 토큰 자산의 98%를 보충했다고 밝혔다. 조치 가운데 하나로 "영향받은 내부 AI 도구와 접근 통제를 재구축했다". 바이낸스는 이 도구의 이름과 용도, 공격자가 어떻게 이용했는지 밝히지 않아 에이전트로 동작하는 도구인지는 알 수 없다. 북한은 FBI의 지목을 "엄중한 정치적 도발"이라고 비난했다.

summary_de: |
  **Binance erklärt, Angreifer hätten am 29. Oktober 2026 einen internen Wallet-Signierdienst missbraucht, um digitale Vermögenswerte im Wert von rund 6,34 Milliarden US-Dollar aus seinen Hot Wallets abzuziehen; bereits am 20. Oktober hätten sie „ein internes KI-Werkzeug benutzt, um die Kontrolle über“ die Rechner zweier Wallet-Ingenieure zu erlangen, von denen einer ein Token mit Berechtigung zum Ausrollen von Containern besaß.** Das FBI schrieb den Diebstahl am 31. Oktober Nordkoreas „TraderTraitor“-Aktivität zu. Binances erster Bericht vom 3. November beschreibt eine mehrstufige Kampagne: Im Juni installierte ein Wallet-DevOps-Ingenieur auf der Suche nach einem verbreiteten KI-Programmierwerkzeug ein manipuliertes Homebrew-Paket, wodurch das Wallet-Team den Angreifern bekannt wurde; im September führte ein zweiter Ingenieur auf seinem Arbeitsrechner ein bösartiges „Aufgaben“-Repository aus einem fingierten Bewerbungsgespräch aus, und die Schadsoftware blieb unentdeckt; von diesem Rechner aus erreichten die Angreifer mit dem internen KI-Werkzeug die beiden anderen Ingenieure; am 29. Oktober rollten sie mit den gestohlenen Zugangsdaten einen Container aus, starteten ein Skript gegen den Signierdienst und nutzten Ethereum-EIP-7702-Delegationen, über die nach dem Stopp der Auszahlungen weiter Mittel abflossen. Rund 2,85 Milliarden US-Dollar wurden eingefroren oder abgefangen; Binance trägt den Verlust nach eigenen Angaben selbst und hatte bis 31. Oktober 98 % der betroffenen Token-Bestände wieder aufgefüllt. Zu den Maßnahmen gehört, dass es „das betroffene interne KI-Werkzeug und die Zugriffskontrollen neu aufgebaut“ hat. Binance hat das Werkzeug weder benannt noch seinen Zweck oder die Art seiner Nutzung durch die Angreifer erklärt; ob es als Agent arbeitet, ist daher unbekannt. Nordkorea bezeichnet die Zuschreibung des FBI als „schwere politische Provokation“.

summary_fr: |
  **Binance indique que, le 29 octobre 2026, des attaquants ont abusé d'un service interne de signature des portefeuilles pour sortir de ses hot wallets environ 6,34 milliards de dollars d'actifs numériques, et que le 20 octobre ils avaient « utilisé un outil d'IA interne pour prendre le contrôle » des ordinateurs de deux ingénieurs wallet, dont l'un détenait un jeton de déploiement de conteneurs.** Le 31 octobre, le FBI a attribué le vol à l'activité nord-coréenne « TraderTraitor ». Le rapport initial de Binance du 3 novembre décrit une campagne en plusieurs étapes : en juin, un ingénieur DevOps wallet cherchant un outil de codage IA populaire a installé un paquet Homebrew falsifié, exposant l'équipe wallet aux attaquants ; en septembre, un second ingénieur a exécuté sur son poste de travail un dépôt « exercice » malveillant issu d'un faux entretien d'embauche, et le logiciel malveillant n'a pas été détecté ; depuis cette machine, les attaquants ont utilisé l'outil d'IA interne pour atteindre les deux autres ingénieurs ; le 29 octobre, ils ont déployé un conteneur avec les identifiants volés, lancé un script contre le service de signature, puis utilisé des délégations Ethereum EIP-7702 qui ont continué à déplacer des fonds après la suspension des retraits. Environ 2,85 milliards de dollars ont été gelés ou interceptés ; Binance dit absorber la perte et avait reconstitué 98 % des actifs en jetons touchés au 31 octobre. Parmi ses mesures, il a « reconstruit l'outil d'IA interne touché et les contrôles d'accès ». Binance n'a ni nommé l'outil, ni dit à quoi il sert, ni expliqué comment les attaquants l'ont utilisé ; on ignore donc s'il fonctionne comme un agent. La Corée du Nord qualifie l'attribution du FBI de « grave provocation politique ».

summary_es: |
  **Binance afirma que el 29 de octubre de 2026 unos atacantes abusaron de un servicio interno de firma de wallets para sacar de sus hot wallets unos 6.340 millones de dólares en activos digitales, y que el 20 de octubre habían «usado una herramienta de IA interna para tomar el control» de los ordenadores de dos ingenieros de wallets, uno de los cuales guardaba un token de despliegue de contenedores.** El 31 de octubre el FBI atribuyó el robo a la actividad norcoreana «TraderTraitor». El informe inicial de Binance del 3 de noviembre describe una campaña en varias fases: en junio, un ingeniero DevOps de wallets que buscaba una popular herramienta de programación con IA instaló un paquete de Homebrew manipulado, lo que expuso al equipo de wallets ante los atacantes; en septiembre, un segundo ingeniero ejecutó en su ordenador de trabajo un repositorio de «tarea» malicioso de una falsa entrevista de trabajo, y el malware no fue detectado; desde esa máquina los atacantes usaron la herramienta de IA interna para llegar a los otros dos ingenieros; el 29 de octubre desplegaron un contenedor con las credenciales robadas, lanzaron un script contra el servicio de firma y usaron delegaciones EIP-7702 de Ethereum que siguieron moviendo fondos después de suspenderse los retiros. Unos 2.850 millones de dólares fueron congelados o interceptados; Binance dice que asume la pérdida y que al 31 de octubre había repuesto el 98 % de los activos en tokens afectados. Entre sus medidas, «reconstruyó la herramienta de IA interna afectada y los controles de acceso». Binance no ha nombrado la herramienta, ni ha dicho para qué sirve ni cómo la usaron los atacantes, así que no se sabe si funciona como un agente. Corea del Norte califica la atribución del FBI de «grave provocación política».

sources:
  - url: https://www.binance.com/en/blog/community/3229153443759566763
    label: "Binance: 29 October 2026 Binance Security Incident - Initial Findings and Response Update (2026-11-03)"
  - url: https://www.fbi.gov/investigate/cyber/alerts/2026/north-korea-responsible-for-6-billion-binance-attack
    label: "FBI: North Korea Responsible for $6 Billion+ Binance Attack (2026-10-31)"
  - url: https://www.stepsecurity.io/blog/binance-hack-developer-machine-security
    label: "StepSecurity: Binance's $6.34 Billion Hack: Developer Machines, AI Tooling, and Wallet Signing (2026-10-30, updated 2026-11-03)"
  - url: https://theblock.co/news/business/2026-11-03-binance-hack-incident-report-north-korea-fake-job-interview-ai-tool-432406
    label: The Block (2026-11-03)
  - url: https://www.csoonline.com/article/4245354/binance-heist-is-stark-example-of-ai-governance-gaps-and-basic-security-failures.html
    label: CSO Online (2026-11-05)
  - url: https://www.ipa.go.jp/digital/ai/security/rcu1hd0000007gji-att/2026-6_1211.pdf
    label: "IPA: AI Security Bulletin, December 2026 issue, item 1.1 (2026-12-11)"
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.43"
---

# Binance says North Korea's TraderTraitor used an internal AI tool to take over two wallet engineers' computers on the way to a $6.34 billion theft

![severity: critical](https://img.shields.io/badge/severity-critical-88091D?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: INFRA](https://img.shields.io/badge/type-INFRA-3C6E8F?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square)

## Summary

**Binance says that on 29 October 2026 attackers abused an internal wallet signing service to move about US$6.34 billion in digital assets out of its hot wallets, and that on 20 October they had "used an internal AI tool to gain control over" the computers of two wallet engineers, one of whom held a container deployment token.** The FBI attributed the theft on 31 October to North Korea's "TraderTraitor" activity. Binance's initial report of 3 November describes a multi-stage campaign: in June a wallet DevOps engineer looking for a popular AI coding tool installed a tampered Homebrew package, exposing the wallet team to the attackers; in September a second engineer ran a malicious "assignment" repository from a fake job interview on his work computer, and the malware went undetected; from that machine the attackers used the internal AI tool to reach the other two engineers; on 29 October they deployed a container with the stolen credentials and triggered a script against the signing service, then used Ethereum EIP-7702 delegations that kept moving funds after withdrawals were suspended. About US$2.85 billion was frozen or intercepted; Binance says it is absorbing the loss and had replenished 98% of impacted token assets by 31 October. Among its fixes it "rebuilt the affected internal AI tool and access controls". Binance has not named the tool, said what it is for or explained how the attackers used it, so whether it acts as an agent is not known. North Korea has called the FBI attribution a "grave political provocation".

## Attack chain

```mermaid
flowchart LR
    A["June: wallet DevOps engineer A installs a<br/>tampered Homebrew while looking for an<br/>AI coding tool; wallet team exposed"]:::entry
    B["September: engineer B runs a fake-interview<br/>'assignment' repo on his work computer;<br/>undetected malware replaces a pyenv component"]:::step
    C["20 Oct: from B's machine the attacker uses an<br/>internal AI tool to gain control over<br/>A's and C's computers; deployment token found on A's"]:::step
    D["29 Oct: on C's computer, A's credentials deploy<br/>a container; script abuses the wallet signing<br/>service; EIP-7702 delegations keep draining"]:::step
    E["~US$6.34B impacted, ~US$2.85B frozen or<br/>intercepted; FBI: North Korea's TraderTraitor"]:::impact
    A --> B --> C --> D --> E
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**The theft.** Binance's report says the attacker "exploited unauthorized access to an internal wallet signing service to initiate transactions outside the normal withdrawal process". On 29 October between 20:05 and 20:09 UTC five Binance hot wallets sent 233.46 million XRP to an attacker-controlled address; hot wallets on Solana and Optimism sent about 970,500 SOL and 44.2 million OP; another hot wallet sent 18,270 BTC. The attacker then used the signing service to abuse Ethereum's EIP-7702 authorization mechanism, submitting 50 signing transactions to set up malicious delegations that gave an attacker-controlled contract partial execution rights over a Binance hot wallet. Because these authorizations lived on-chain, suspending withdrawals did not stop them, and because the hot wallet used multi-party computation there was no single private key to revoke them quickly. The last unauthorized transfer, 2,961.9 ETH, finalized at 23:56 UTC; at 00:10 UTC on 30 October Binance cleared the delegation from the Binance14 hot wallet.

**How the attackers got there, per Binance.** In June 2026 Wallet DevOps Engineer A "downloaded a tampered Homebrew installation in order to install a popular AI coding tool after searching for it on a search engine"; Binance detected it, replaced the device and rotated credentials, but A's role and colleagues on the wallet team were exposed. In September Software Engineer B was approached on a legitimate job-hunting platform by a fake "Project Director", went through two staged interviews, and was told to download an "assignment" repository onto his work computer; its code ran during setup, replaced the pyenv component under Homebrew with a malicious version and contacted an attacker server. Binance calls it "0-day malware" that its endpoint tools did not detect. Then, on 20 October: "The attacker leveraged the compromised computer of engineer B and used an internal AI tool to gain control over the Wallet DevOps Engineer A and another Wallet Software Engineer C. The attacker soon discovered Wallet DevOps Engineer A had a container deployment permission token on his computer." On 29 October between 17:15 and 19:56 the attacker logged onto C's computer, used credentials stolen from A, deployed a container and triggered a malicious script that launched the attack.

**The internal AI tool: what is and is not known.** Binance's report contains the two sentences above and one remediation line, "Rebuilt the affected internal AI tool and access controls". StepSecurity notes that "Binance has not named the internal AI tool or explained how the attacker used it to reach other machines"; CSO says Binance "did not clarify the purpose of this tool in its report or to CSO", and argues that a tool one compromised user could use to reach other engineers' computers had privileges that were too broad or lacked proper access controls. IPA's December bulletin likewise records that Binance has not disclosed the tool's name or how the other machines were reached. Nothing published says whether the tool is an agent that executes actions, an assistant with connectors to engineers' machines, or something else. AI involvement is recorded as `confirmed` because Binance itself says the attacker used an AI tool in the intrusion; the agent nature of that tool is unknown.

**Attribution and denial.** The FBI said on 31 October that North Korea "was responsible for the theft of more than $6 billion USD in virtual assets from cryptocurrency exchange Binance, on or about October 29, 2026", named the activity "TraderTraitor", and published laundering addresses, asking node operators, exchanges, DeFi services and blockchain-analytics firms to block related transactions. Binance's report relays the FBI's conclusion and says its security team detected and prevented 57 suspected North Korea-linked cyber threat cases in 2026. The Block reports that Kim Jong-un's sister called the FBI's claims a "grave political provocation".

**Differing figures.** Binance's 3 November report gives about US$6.34 billion impacted and about US$2.85 billion frozen or intercepted, "subject to reconciliation and market price volatility". StepSecurity notes that these revise earlier estimates of roughly US$3 billion frozen and 90% replenished. The FBI speaks of "more than $6 billion"; The Block's headline and lead round the theft to US$6.3 billion. Replenishment means Binance replaced users' assets from its own funds, not that the stolen funds were recovered.

**Containment and remediation.** Binance says it rebuilt the affected wallet system in a new environment, rebuilt the internal AI tool and access controls, replaced affected devices, decommissioned the engineers' credentials and tokens, scanned all employee devices, expanded AI-based behavioural anomaly detection and tightened wallet-service risk controls. It is engaging independent firms to review the incident and says some technical details will stay confidential.

**What is not known.** The AI tool's name, purpose, permissions and how the attacker drove it; whether the tool exposed credentials directly; the identity of the AI coding tool the June download was meant to install; and the findings of the independent review.

**How it is graded.** `incident`: a confirmed theft at the world's largest crypto exchange. `WEAPON` because, by the victim's account, the attacker used an AI tool to take control of further machines; `INFRA` because the pivot point was the victim's own internal AI tooling with reach across engineers' computers; `CRED` for the stolen container deployment token and credentials that opened the signing service. `critical`: multi-billion-dollar confirmed loss attributed to a state actor. Confidence `A`: the victim's own report and the FBI alert, with StepSecurity, The Block, CSO and IPA reporting from them. `ai_involvement: confirmed` on Binance's own statement, with the limits set out above.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | Binance: 29 October 2026 Binance Security Incident - Initial Findings and Response Update (2026-11-03) | <https://www.binance.com/en/blog/community/3229153443759566763> |
| 2 | FBI: North Korea Responsible for $6 Billion+ Binance Attack (2026-10-31) | <https://www.fbi.gov/investigate/cyber/alerts/2026/north-korea-responsible-for-6-billion-binance-attack> |
| 3 | StepSecurity: Binance's $6.34 Billion Hack: Developer Machines, AI Tooling, and Wallet Signing (2026-10-30, updated 2026-11-03) | <https://www.stepsecurity.io/blog/binance-hack-developer-machine-security> |
| 4 | The Block (2026-11-03) | <https://theblock.co/news/business/2026-11-03-binance-hack-incident-report-north-korea-fake-job-interview-ai-tool-432406> |
| 5 | CSO Online (2026-11-05) | <https://www.csoonline.com/article/4245354/binance-heist-is-stark-example-of-ai-governance-gaps-and-basic-security-failures.html> |
| 6 | IPA: AI Security Bulletin, December 2026 issue, item 1.1 (2026-12-11) | <https://www.ipa.go.jp/digital/ai/security/rcu1hd0000007gji-att/2026-6_1211.pdf> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-10-29` (raw: unauthorized transfers 20:05-23:56 UTC, after the attacker logged onto an engineer's computer 17:15-19:56; delegation cleared 2026-10-30 00:10 UTC. Earlier stages: tampered Homebrew install June 2026; fake job-interview repository September 2026; internal AI tool used 2026-10-20. FBI attribution 2026-10-31; Binance initial report 2026-11-03, precision `day`) |
| Kind | Real incident `incident` |
| Type | [`WEAPON`](../../taxonomy/types.md#weapon) [`INFRA`](../../taxonomy/types.md#infra) [`CRED`](../../taxonomy/types.md#cred) |
| Severity | **Critical** `critical` |
| Confidence | **A** — Binance's own incident report and the FBI alert; StepSecurity, The Block, CSO and IPA report from them |
| Real harm | Yes — about US$6.34 billion in digital assets impacted, about US$2.85 billion frozen or intercepted; Binance says it is absorbing the loss |
| AI involvement | Confirmed `confirmed` — Binance says the attacker used an internal AI tool to gain control over two engineers' computers; the tool is unnamed and its agent capability undescribed |
| Region | [Global](../../regions/global.md) |
| Archive ID | `2026-10-29-binance-tradertraitor-internal-ai-tool-heist` |

<sub>**Why this classification:** A confirmed theft (`incident`, `real_harm: true`) in which, by the victim's own account, attackers used the victim's internal AI tool to take over further engineers' machines (`WEAPON`, `INFRA`) and then stolen deployment credentials (`CRED`) to reach wallet signing. `critical`: a multi-billion-dollar loss at a major exchange, attributed by the FBI to a state actor. `ai_involvement: confirmed` because the AI tool's role comes from Binance's report, although Binance gives no detail on the tool. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Offensive AI capability evolution](../../topics/offensive-ai.md) · [Agent infrastructure exposure (INFRA)](../../topics/agent-infra.md)

**Related records:**

- `2026-11-16` [GTIG: a fully automated 'exploit_agent' pipeline, and a suspected DPRK cluster that rewrote Claude Code settings to drop the SOMBERMEME backdoor](../2026-11/2026-11-16-gtig-exploit-agent-claude-code-settings-backdoor.md)<br>  <sub>Another suspected North Korean operation that went through developers' AI tooling</sub>
- `2026-10-29` [A malicious Claude Code extension on Cursor's marketplace planted an SSH backdoor](2026-10-29-cursor-claude-code-extension-ssh-backdoor.md)<br>  <sub>A developer-machine compromise through AI coding tooling on the same day</sub>
- `2026-10-30` [SpyCloud: infostealers now harvest AI coding-tool tokens and API keys — WardenStealer and Aoki target Claude Code and Codex](2026-10-30-spycloud-ai-coding-tool-token-theft.md)<br>  <sub>Developer machines and their AI tools as a credential source</sub>
- `2026-10-30` [Chainalysis says an attacker using "offensive agentic techniques" broke into its systems and internal tools, later exposing password hashes and live tokens for all users](2026-10-30-chainalysis-offensive-agentic-techniques-breach.md)<br>  <sub>A crypto-industry breach disclosed the next day; Chainalysis says it is unrelated to Binance</sub>

---

[← 2026-10 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-10/2026-10-29-binance-tradertraitor-internal-ai-tool-heist.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
