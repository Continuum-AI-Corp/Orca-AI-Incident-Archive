---
id: 2026-09-10-3am-ransomware-uk-school-agentic-loop
title: "Bitdefender: a 3AM ransomware affiliate hit a UK school estate in a \"hybrid\" intrusion whose retries behaved like an agentic loop"
title_zh: "Bitdefender：3AM 勒索软件附属方攻击英国一处学校体系，入侵呈“混合”形态，重试行为像 agentic loop"
title_ja: "Bitdefender：3AMランサムウェアのアフィリエイトが英国の学校群を攻撃、再試行がエージェント型ループのように振る舞う「ハイブリッド」侵入"
title_ko: "Bitdefender: 3AM 랜섬웨어 제휴 조직이 영국 학교 단지를 공격… 재시도가 에이전트 루프처럼 움직인 '하이브리드' 침입"
title_de: "Bitdefender: Ein 3AM-Ransomware-Affiliate griff einen britischen Schulverbund in einem „hybriden“ Einbruch an, dessen Wiederholungsversuche einer agentischen Schleife glichen"
title_fr: "Bitdefender : un affilié du rançongiciel 3AM a frappé un ensemble scolaire britannique lors d'une intrusion « hybride » dont les nouvelles tentatives se comportaient comme une boucle agentique"
title_es: "Bitdefender: un afiliado del ransomware 3AM atacó un conjunto de escuelas del Reino Unido en una intrusión \"híbrida\" cuyos reintentos se comportaban como un bucle agéntico"
date: 2026-09-10
date_end: 2026-09-19
date_precision: day
date_raw: "2026-09-10→19 (first recorded September activity to encryption); disclosed by Bitdefender 2026-11-03"

kind: incident
type: [WEAPON, CRED, EXFIL]
severity: high
confidence: B
real_harm: true
ai_involvement: unverified

region: [UK]

summary: |
  **On 3 November 2026 Bitdefender published its investigation of a 3AM (ThreeAM) ransomware affiliate's intrusion into a school estate in the UK between 10 and 19 September 2026, which it calls a hybrid operation: some parts show a human operator at the keyboard, while others "behave like an agentic loop", a language model reading each result and retrying with different commands.** The affiliate stole credentials stored on three Veeam backup servers, dumped Windows credentials with a renamed Mimikatz, created two backdoor domain-administrator accounts, staged 40 files from a finance share in registry values and sent them by HTTP POST to its command-and-control endpoint, built two-way trusts between three previously separate Active Directory domains, pushed the backdoor account's access to about 40 machines, and on 19 September encrypted about 37 machines after attempts to remove endpoint protection were blocked. Bitdefender grades its own claims: that a language model generated the commands is "strongly supported"; that an agentic loop chose each next action "behaves like one", though a person copying output into a chat window cannot be excluded; and that no human was involved is "unsupported". It could not access the attacker's machine and cannot say which model was used. Initial access is unknown and the school is not named. AI involvement is therefore recorded as `unverified`.

summary_zh: |
  **2026 年 11 月 3 日，Bitdefender 发布了对一起入侵的调查：一个 3AM（ThreeAM）勒索软件附属方在 2026 年 9 月 10 日至 19 日间入侵了英国的一处学校体系。Bitdefender 称之为“混合”行动：有些环节显示是人在键盘前操作，另一些环节则“表现得像 agentic loop”，即由语言模型读取每次结果、换用不同命令重试。** 该附属方窃取了三台 Veeam 备份服务器上存储的凭证，用改名后的 Mimikatz 导出 Windows 凭证，创建了两个后门域管理员账户，把财务共享中的 40 个文件暂存到注册表值里，再以 HTTP POST 发往其命令与控制端点；它在三个原本相互独立的 Active Directory 域之间建立双向信任，把后门账户的访问权限推送到约 40 台机器，并在移除终端防护的尝试被拦截后，于 9 月 19 日加密了约 37 台机器。Bitdefender 对自己的结论分别定了强度：“由语言模型生成命令”——“有力支持”；“由 agentic loop 选择每一步行动”——“表现得像”，但不能排除是有人把输出复制进聊天窗口；“无人参与”——“没有依据”。它无法访问攻击者的机器，说不出用的是哪个模型。初始入侵方式不明，受害学校未具名。因此 AI 参与记为 `unverified`。

summary_ja: |
  **2026年11月3日、Bitdefenderは、3AM（ThreeAM）ランサムウェアのアフィリエイトが2026年9月10日から19日にかけて英国の学校群に侵入した事案の調査を公表し、これをハイブリッドな作戦と呼んだ。一部には人間がキーボードを操作した形跡があり、別の部分は言語モデルが各結果を読み取って別のコマンドで再試行する「エージェント型ループのように振る舞う」という。** アフィリエイトは3台のVeeamバックアップサーバーに保存された認証情報を盗み、名前を変えたMimikatzでWindowsの認証情報をダンプし、バックドア用のドメイン管理者アカウントを2つ作成した。財務共有の40ファイルをレジストリ値に格納してHTTP POSTでC2エンドポイントに送り、それまで独立していた3つのActive Directoryドメインの間に双方向の信頼関係を構築し、バックドアアカウントのアクセス権を約40台に広げた。エンドポイント保護の削除は阻止されたが、9月19日に約37台を暗号化した。Bitdefenderは自らの主張の確度を示しており、言語モデルがコマンドを生成したことは「強く裏付けられる」、エージェント型ループが次の行動を選んだことは「そのように振る舞う」が、人がチャット画面に出力をコピーしていた可能性は排除できない、人間が関与しなかったことは「裏付けがない」とする。攻撃者のマシンにはアクセスできず、どのモデルが使われたかは分からない。初期侵入経路は不明で、学校名は公表されていない。そのためAIの関与は`unverified`とする。

summary_ko: |
  **2026년 11월 3일 Bitdefender는 3AM(ThreeAM) 랜섬웨어 제휴 조직이 2026년 9월 10일부터 19일까지 영국의 한 학교 단지에 침입한 사건의 조사 결과를 공개하며 이를 하이브리드 작전이라고 불렀다. 일부는 사람이 키보드 앞에서 조작한 흔적을 보이고, 다른 일부는 언어 모델이 각 결과를 읽고 다른 명령으로 재시도하는 "에이전트 루프처럼 움직인다"는 것이다.** 제휴 조직은 Veeam 백업 서버 3대에 저장된 자격 증명을 훔치고, 이름을 바꾼 Mimikatz로 Windows 자격 증명을 덤프했으며, 백도어 도메인 관리자 계정 2개를 만들었다. 재무 공유 폴더의 파일 40개를 레지스트리 값에 담아 HTTP POST로 C2 엔드포인트에 보냈고, 서로 분리돼 있던 Active Directory 도메인 3개 사이에 양방향 신뢰를 만들었으며, 백도어 계정의 접근 권한을 약 40대에 퍼뜨렸다. 엔드포인트 보호 제거 시도가 차단된 뒤 9월 19일 약 37대를 암호화했다. Bitdefender는 자신의 주장마다 강도를 매겼다. 언어 모델이 명령을 생성했다는 점은 "강하게 뒷받침되고", 에이전트 루프가 다음 행동을 골랐다는 점은 "그렇게 행동하지만" 사람이 채팅 창에 출력을 복사했을 가능성을 배제할 수 없으며, 사람이 관여하지 않았다는 점은 "근거가 없다". 공격자의 기기에는 접근하지 못해 어떤 모델이 쓰였는지 알 수 없다. 초기 침투 경로는 알려지지 않았고 학교 이름도 공개되지 않았다. 따라서 AI 관여는 `unverified`로 기록한다.

summary_de: |
  **Am 3. November 2026 veröffentlichte Bitdefender seine Untersuchung des Einbruchs eines 3AM-(ThreeAM-)Ransomware-Affiliates in einen Schulverbund im Vereinigten Königreich zwischen dem 10. und 19. September 2026, den es als hybride Operation bezeichnet: Manche Teile zeigen einen Menschen an der Tastatur, andere „verhalten sich wie eine agentische Schleife“, also ein Sprachmodell, das jedes Ergebnis liest und es mit anderen Befehlen erneut versucht.** Der Affiliate stahl auf drei Veeam-Backup-Servern gespeicherte Zugangsdaten, las mit einem umbenannten Mimikatz Windows-Anmeldedaten aus, legte zwei Hintertür-Domänenadministratorkonten an, legte 40 Dateien aus einer Finanzfreigabe in Registry-Werten ab und schickte sie per HTTP-POST an seinen Command-and-Control-Endpunkt, richtete zweiseitige Vertrauensstellungen zwischen drei zuvor getrennten Active-Directory-Domänen ein, verteilte die Rechte des Hintertürkontos auf rund 40 Rechner und verschlüsselte am 19. September etwa 37 Rechner, nachdem Versuche, den Endpunktschutz zu entfernen, blockiert worden waren. Bitdefender stuft die eigenen Aussagen ab: Dass ein Sprachmodell die Befehle erzeugte, sei „stark gestützt“; dass eine agentische Schleife jeden nächsten Schritt wählte, „verhält sich so“, ein Mensch, der Ausgaben in ein Chatfenster kopiert, sei aber nicht auszuschließen; dass kein Mensch beteiligt war, sei „nicht gestützt“. Auf den Rechner des Angreifers hatte es keinen Zugriff und kann nicht sagen, welches Modell verwendet wurde. Der Erstzugang ist unbekannt, die Schule wird nicht genannt. Die KI-Beteiligung ist daher als `unverified` erfasst.

summary_fr: |
  **Le 3 novembre 2026, Bitdefender a publié son enquête sur l'intrusion d'un affilié du rançongiciel 3AM (ThreeAM) dans un ensemble scolaire au Royaume-Uni entre le 10 et le 19 septembre 2026, qu'il qualifie d'opération hybride : certaines parties montrent un opérateur humain au clavier, d'autres « se comportent comme une boucle agentique », un modèle de langage qui lit chaque résultat et réessaie avec d'autres commandes.** L'affilié a volé les identifiants stockés sur trois serveurs de sauvegarde Veeam, extrait des identifiants Windows avec un Mimikatz renommé, créé deux comptes d'administrateur de domaine servant de porte dérobée, placé 40 fichiers d'un partage financier dans des valeurs de registre puis les a envoyés par HTTP POST à son point de commande et de contrôle, établi des approbations bidirectionnelles entre trois domaines Active Directory jusque-là séparés, étendu l'accès du compte dérobé à une quarantaine de machines et, le 19 septembre, chiffré environ 37 machines après l'échec de tentatives de retrait de la protection des postes. Bitdefender gradue ses propres affirmations : qu'un modèle de langage ait généré les commandes est « fortement étayé » ; qu'une boucle agentique ait choisi chaque action suivante « s'en comporte comme telle », sans exclure une personne copiant les sorties dans une fenêtre de chat ; qu'aucun humain n'ait été impliqué n'est « pas étayé ». Il n'a pas pu accéder à la machine de l'attaquant et ne peut dire quel modèle a servi. L'accès initial est inconnu et l'école n'est pas nommée. L'implication de l'IA est donc notée `unverified`.

summary_es: |
  **El 3 de noviembre de 2026, Bitdefender publicó su investigación de la intrusión de un afiliado del ransomware 3AM (ThreeAM) en un conjunto de escuelas del Reino Unido entre el 10 y el 19 de septiembre de 2026, que califica de operación híbrida: algunas partes muestran a un operador humano al teclado y otras "se comportan como un bucle agéntico", un modelo de lenguaje que lee cada resultado y reintenta con comandos distintos.** El afiliado robó las credenciales almacenadas en tres servidores de copias de seguridad Veeam, volcó credenciales de Windows con un Mimikatz renombrado, creó dos cuentas de administrador de dominio como puerta trasera, guardó 40 archivos de un recurso compartido de finanzas en valores del registro y los envió por HTTP POST a su punto de mando y control, creó relaciones de confianza bidireccionales entre tres dominios de Active Directory antes separados, extendió el acceso de la cuenta trasera a unas 40 máquinas y, el 19 de septiembre, cifró unas 37 máquinas después de que se bloquearan los intentos de eliminar la protección de los equipos. Bitdefender gradúa sus propias afirmaciones: que un modelo de lenguaje generara los comandos está "fuertemente respaldado"; que un bucle agéntico eligiera cada acción "se comporta como tal", aunque no puede excluirse a una persona que copiaba la salida en una ventana de chat; y que no interviniera ningún humano "no está respaldado". No pudo acceder a la máquina del atacante y no sabe qué modelo se usó. El acceso inicial es desconocido y la escuela no se nombra. Por eso la implicación de la IA se registra como `unverified`.

sources:
  - url: https://www.bitdefender.com/en-us/blog/businessinsights/3am-ransomware-hybrid-ai-attack
    label: "Bitdefender: 3AM Hits European Schools: A Hybrid AI Ransomware Attack, Part Human, Part Agentic Loop (2026-11-03)"
  - url: https://www.bleepingcomputer.com/news/security/uk-school-estate-hit-by-3am-ransomware-in-suspected-ai-assisted-attack/
    label: BleepingComputer (2026-11-03)
  - url: https://hackread.com/3am-ransomware-uk-school-systems-ai-attack/
    label: Hackread (2026-11-03)
  - url: https://www.infosecurity-magazine.com/news/3am-ransomware-hybrid-ai-uk-school/
    label: Infosecurity Magazine (2026-11-04)
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.40"
---

# Bitdefender: a 3AM ransomware affiliate hit a UK school estate in a "hybrid" intrusion whose retries behaved like an agentic loop

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: B](https://img.shields.io/badge/confidence-B-2359A8?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: unverified](https://img.shields.io/badge/AI_involvement-unverified-7A868C?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

> [!WARNING]
> **AI involvement is not confirmed.** Bitdefender infers a language model and an agentic loop from the content and timing of the attacker's commands; it could not access the attacker's machine, cannot name a model, says a person pasting output into a chat window "cannot be excluded", and rates the claim that no human was involved as "unsupported". The ransomware intrusion itself is documented; the AI role is an interpretation by a single vendor of an unnamed victim. Hence `ai_involvement: unverified` and confidence `B`.

## Summary

**On 3 November 2026 Bitdefender published its investigation of a 3AM (ThreeAM) ransomware affiliate's intrusion into a school estate in the UK between 10 and 19 September 2026, which it calls a hybrid operation: some parts show a human operator at the keyboard, while others "behave like an agentic loop", a language model reading each result and retrying with different commands.** The affiliate stole credentials stored on three Veeam backup servers, dumped Windows credentials with a renamed Mimikatz, created two backdoor domain-administrator accounts, staged 40 files from a finance share in registry values and sent them by HTTP POST to its command-and-control endpoint, built two-way trusts between three previously separate Active Directory domains, pushed the backdoor account's access to about 40 machines, and on 19 September encrypted about 37 machines after attempts to remove endpoint protection were blocked. Bitdefender grades its own claims: that a language model generated the commands is "strongly supported"; that an agentic loop chose each next action "behaves like one", though a person copying output into a chat window cannot be excluded; and that no human was involved is "unsupported". It could not access the attacker's machine and cannot say which model was used. Initial access is unknown and the school is not named. AI involvement is therefore recorded as `unverified`.

## Attack chain

```mermaid
flowchart LR
    A["3AM affiliate inside a UK school estate<br/>(initial access unknown)"]:::entry
    B["10-14 Sep: Veeam backup credentials stolen;<br/>Mimikatz; two backdoor domain admins"]:::step
    C["15-18 Sep: 40 finance files staged via registry<br/>and POSTed to C2; two-way trusts across<br/>three domains; access pushed to ~40 machines"]:::step
    D["19 Sep: EDR removal blocked;<br/>about 37 machines encrypted"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**The victim and the attacker.** Bitdefender says the target was a school estate in the UK (its headline says "European Schools"), with 47 systems in the machine list, about 21 of them servers including 8 domain controllers, spread across several Active Directory domains that were originally not connected. It attributes the intrusion, with confirmed attribution, to an affiliate of the 3AM (ThreeAM) ransomware-as-a-service operation, based on the encryptor build and its command-line pattern. Initial access is unknown; two earlier events (Restricted Admin mode enabled on four machines on 23 January 2026, and a hand-typed interactive session on 5 June 2026) may or may not be related.

**The intrusion, per Bitdefender.** 10-11 September: a modified copy of the public Veeam-Get-Creds.ps1 script read and decrypted credentials stored on three Veeam backup servers, and Chrome Login Data was copied from a terminal server. 12-13 September: connectivity testing, Mimikatz downloaded, domain trusts enumerated, SYSVOL searched for other schools' names and subnets. 14 September: SECURITY and SYSTEM hives saved, Mimikatz renamed sysmon64.exe run, an LSASS dump attempted, and two backdoor domain-administrator accounts named `library` and `svc_bkpmon` created. 15 September: 40 files from a finance share were staged into registry values, copied, zipped and sent by HTTP POST to `rcv.aspx` on an unmanaged host that served as the attacker's command-and-control endpoint. 18 September, about 15:39 to 18:37 UTC: two-way trusts built between three domains with netdom and dnscmd, and the backdoor account's access pushed to about 40 machines; about 50 machines were reached from the unmanaged host. 19 September: scripts aimed at removing Sophos and Bitdefender agents were blocked by anti-tampering, system-state backups were deleted, and the Rust-based 3AM encryptor encrypted about 37 machines.

**Why Bitdefender suspects a model.** It cites commands with the "usual tells of a model": a Veeam REST call on port 9392 with Basic authentication where the vendor documents port 9419 and OAuth2, Unix-style escape sequences and `2>/dev/null` inside Windows command lines, numbered script revisions, and a delimiter mistake in a one-liner. On timing, on 13 September a PowerShell command was re-run unchanged after 41 seconds, changed after 49 more, and abandoned for wmic after 47 more; retries came every 40 to 100 seconds regardless of the size of the change, while gaps between tasks were minutes long. Bitdefender reads that as a person choosing tasks and a model handling retries, but says a model that simply takes longer to plan could look similar. It summarises its own claims in three grades: model-generated commands "strongly supported", an agentic loop "behaves like one", no human involved "unsupported". It calls this one case, "an anecdote, and not a trend", and the first of its kind it has documented in Europe.

**Discrepancies in coverage.** Infosecurity Magazine dates the domain-trust work to 19 September; Bitdefender's own timeline puts it on 18 September, which is used here. Outlets variously cite 47 systems (the machine list) and about 50 machines (reached from the unmanaged host); both figures appear in Bitdefender's report and refer to different things.

**How it is graded.** `incident`: a real ransomware intrusion that encrypted a victim's machines, investigated by Bitdefender. `WEAPON`: Bitdefender reports the attacker's hands-on work being driven in part by a language model. `CRED`: backup-server credentials, Windows credential dumps and backdoor domain-admin accounts were the core of the attack. `EXFIL`: 40 finance-share files were sent to the attacker's command-and-control endpoint. `real_harm: true`: about 37 machines were encrypted and backups deleted. `high`, not `critical`: one school estate. Confidence `B`: a single vendor's research blog about an unnamed victim with no victim-side or authority confirmation, though with detailed technical evidence and consistent independent coverage. `ai_involvement: unverified`, see the warning above.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | Bitdefender: 3AM Hits European Schools: A Hybrid AI Ransomware Attack, Part Human, Part Agentic Loop (2026-11-03) | <https://www.bitdefender.com/en-us/blog/businessinsights/3am-ransomware-hybrid-ai-attack> |
| 2 | BleepingComputer (2026-11-03) | <https://www.bleepingcomputer.com/news/security/uk-school-estate-hit-by-3am-ransomware-in-suspected-ai-assisted-attack/> |
| 3 | Hackread (2026-11-03) | <https://hackread.com/3am-ransomware-uk-school-systems-ai-attack/> |
| 4 | Infosecurity Magazine (2026-11-04) | <https://www.infosecurity-magazine.com/news/3am-ransomware-hybrid-ai-uk-school/> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-09-10` → `2026-09-19` (raw: first recorded September activity to encryption; disclosed by Bitdefender 2026-11-03, precision `day`) |
| Kind | Real incident `incident` |
| Type | [`WEAPON`](../../taxonomy/types.md#weapon) [`CRED`](../../taxonomy/types.md#cred) [`EXFIL`](../../taxonomy/types.md#exfil) |
| Severity | **High** `high` |
| Confidence | **B** — one vendor's research on an unnamed victim, with detailed command logs; BleepingComputer, Hackread and Infosecurity Magazine report from it |
| Real harm | Yes — about 37 machines encrypted, system-state backups deleted, 40 finance-share files sent to the attacker |
| AI involvement | Unverified `unverified` — Bitdefender infers a model and an agentic loop from command content and timing; it rates "no human involved" as unsupported and cannot name a model |
| Region | [United Kingdom](../../regions/uk.md) |
| Archive ID | `2026-09-10-3am-ransomware-uk-school-agentic-loop` |

<sub>**Why this classification:** A real ransomware intrusion with encrypted machines, stolen credentials and staged finance files (`CRED` + `EXFIL`), whose hands-on work a vendor attributes in part to a language model (`WEAPON`), hence `incident` and `real_harm: true`. `high` for one school estate. `confidence: B` and `ai_involvement: unverified` because the AI role is a single vendor's behavioural inference, which the vendor itself grades below proof. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Offensive AI capability evolution](../../topics/offensive-ai.md)

**Related records:**

- `2026-11-02` [CyberStrikeAI in the wild: an LLM-orchestrated intrusion reaches domain admin at education targets in Latin America and Africa](../2026-11/2026-11-02-cyberstrikeai-education-latam-africa.md)<br>  <sub>Another education-sector intrusion reaching domain admin with LLM help</sub>
- `2026-11-04` ["BOSSAI": Acronis documents a lone operator's 12-agent AI attack mesh that breached emergency services across three countries](../2026-11/2026-11-04-bossai-ai-attack-mesh-taiwan-emergency.md)<br>  <sub>Another vendor reconstruction of a human operator working with AI agents</sub>
- `2026-11-05` ["Hacking on Autopilot": Check Point reconstructs ARTEX cybercrime campaigns from recovered operator consoles](../2026-11/2026-11-05-artex-hacking-on-autopilot-cybercrime.md)<br>  <sub>Cybercriminals using agentic frameworks, documented from recovered consoles</sub>

---

[← 2026-09 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-09/2026-09-10-3am-ransomware-uk-school-agentic-loop.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
