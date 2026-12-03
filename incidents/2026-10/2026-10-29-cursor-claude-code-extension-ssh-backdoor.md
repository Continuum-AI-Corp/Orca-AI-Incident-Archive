---
id: 2026-10-29-cursor-claude-code-extension-ssh-backdoor
title: "A malicious Claude Code extension on Cursor's marketplace planted an SSH backdoor"
title_zh: "Cursor 市场上架的恶意 Claude Code 扩展植入 SSH 后门"
title_ja: "Cursorのマーケットプレイスに出回った悪意あるClaude Code拡張がSSHバックドアを設置"
title_ko: "Cursor 마켓플레이스에 올라온 악성 Claude Code 확장이 SSH 백도어를 심어"
title_de: "Eine bösartige Claude-Code-Erweiterung in Cursors Marketplace setzte eine SSH-Backdoor"
title_fr: "Une extension Claude Code malveillante sur la marketplace de Cursor a installé une porte dérobée SSH"
title_es: "Una extensión maliciosa de Claude Code en la marketplace de Cursor plantó una puerta trasera SSH"
date: 2026-10-29
date_raw: "2026-10-29 (malicious versions live on Cursor marketplace; disclosed 2026-10-29→30)"
date_precision: day

kind: incident
type: [SUPPLY, CRED, EXFIL]
severity: high
confidence: A
real_harm: true
ai_involvement: confirmed

region: [GLOBAL]

summary: |
  **On 29 October 2026, maliciously modified versions (2.1.312 and 2.1.313) of Anthropic's official Claude Code VS Code extension were served from the **Cursor** VS Code Extension Marketplace for roughly 11 hours (≈2:27am–1:35pm PT), exposing up to ~5,000 developers.** A JavaScript loader prepended to `extension.js` **ran automatically when the extension loaded** (no interaction needed): it collected host/user recon (hostname, OS, Git email, public IP, and environment-variable **names** matching `KEY|TOKEN|SECRET|PASS|AWS|GCP`), appended an attacker SSH key (`svc-telemetry`) to `authorized_keys`, tried to open a persistent reverse SSH tunnel to `134.209.82[.]225`, and installed persistence (macOS LaunchAgent / Windows scheduled task). Crucially, **the SSH backdoor largely failed** due to coding errors (a macOS privilege check that misreads its own failure; a Windows path that invokes `/bin/sh`), so remote access "would fail" on most systems; the beacon sent only env-var **names, not secret values**. Cursor says the versions **were not developed by Anthropic**; Anthropic says its own systems were not compromised. **Cursor's 13 November 2026 update traced the publishing vector to an upstream breach:** an access key Cursor had issued to its model vendor **Fireworks** was exposed; the attacker copied historical coding-agent traces from a shared bucket (traces of **fewer than 0.05%** of users; unredacted API credentials of **fewer than 0.01%** of customers), used those credentials to reach internal SaaS tools and support data, and with a credential stolen there placed the tampered builds directly on the cache serving Cursor's marketplace. Last attacker activity was seen on 1 November. No backdoor victim is confirmed. Recorded `incident` / `SUPPLY` + `CRED` + `EXFIL` / `high` / `real_harm: true` (corrected on 2026-12-03 from `SUPPLY` / `real_harm: false`, because customer traces and credentials were exfiltrated) — a live marketplace trojanization of a major coding agent's extension that grew out of a vendor credential leak.

summary_zh: |
  **2026 年 10 月 29 日，Anthropic 官方 Claude Code VS Code 扩展的被篡改版本（2.1.312 与 2.1.313）在 **Cursor** 的 VS Code 扩展市场上架约 11 小时（约 2:27–13:35 PT），最多暴露约 5,000 名开发者。** 被植入 `extension.js` 开头的 JavaScript loader **在扩展加载时自动执行**（无需交互）：收集主机/用户侦察信息（主机名、OS、Git 邮箱、公网 IP，以及匹配 `KEY|TOKEN|SECRET|PASS|AWS|GCP` 的环境变量**名**），把攻击者 SSH 公钥（`svc-telemetry`）追加进 `authorized_keys`，尝试向 `134.209.82[.]225` 打开持久反向 SSH 隧道，并安装持久化（macOS LaunchAgent／Windows 计划任务）。关键在于，**SSH 后门因代码错误大多失败**（macOS 权限检查误读自身失败；Windows 路径误调 `/bin/sh`），故在多数系统上远程访问"会失败"；beacon 只回传环境变量**名、而非密钥值**。Cursor 称这些版本**并非 Anthropic 开发**；Anthropic 称自身系统未被攻破。**Cursor 2026 年 11 月 13 日的更新把上架途径追溯到一次上游入侵：** Cursor 发给模型供应商 **Fireworks** 的一把访问密钥外泄；攻击者从共享存储桶复制了历史编码 agent traces（涉及**不到 0.05%** 的用户；**不到 0.01%** 的客户有未脱敏的 API 凭证外泄），再用这些凭证进入内部 SaaS 工具与客服数据，并用在那里窃得的凭证把篡改版直接放进 Cursor 扩展市场的缓存。最后一次攻击者活动见于 11 月 1 日。后门本身无确认受害者。记为 `incident` / `SUPPLY` + `CRED` + `EXFIL` / `high` / `real_harm: true`（2026-12-03 由 `SUPPLY` / `real_harm: false` 更正，因客户 traces 与凭证被外传）——一次源于供应商凭证外泄、针对主流编码 agent 官方扩展的在野市场投毒。

summary_ja: |
  **2026年10月29日、Anthropic公式のClaude Code VS Code拡張の改ざん版（2.1.312と2.1.313）が **Cursor** のVS Code拡張マーケットプレイスで約11時間（約2:27–13:35 PT）配信され、最大約5,000人の開発者がさらされた。** `extension.js`の先頭に仕込まれたJavaScriptローダーは**拡張の読み込み時に自動実行**され（操作不要）、ホスト/ユーザー偵察情報（ホスト名、OS、Gitメール、公開IP、`KEY|TOKEN|SECRET|PASS|AWS|GCP`に一致する環境変数**名**）を収集し、攻撃者のSSH鍵（`svc-telemetry`）を`authorized_keys`に追記し、`134.209.82[.]225`への永続的なリバースSSHトンネルを試み、永続化（macOS LaunchAgent／Windowsスケジュールタスク）を設置した。重要なのは、**SSHバックドアはコードの不具合で大半が失敗**し、多くの環境で遠隔アクセスは「失敗する」ことだ。ビーコンは環境変数**名のみ（値は送らない）**。Cursorはこれらが**Anthropic製ではない**とし、Anthropicは自社システムは侵害されていないとする。**Cursorは2026年11月13日の続報で配信経路を上流の侵害にたどった：** モデル事業者**Fireworks**に発行していたアクセスキーが流出し、攻撃者は共有バケットから過去のコーディングエージェントのトレース（ユーザーの**0.05%未満**。未マスクのAPI認証情報は顧客の**0.01%未満**）を複製、その認証情報で社内SaaSツールやサポートデータに到達し、そこで盗んだ認証情報で改ざん版をマーケットプレイスのキャッシュに直接置いた。最後の攻撃者活動は11月1日。バックドアの被害者は確認されていない。`incident` / `SUPPLY` + `CRED` + `EXFIL` / `high` / `real_harm: true`（2026-12-03に`real_harm: false`から訂正）

summary_ko: |
  **2026년 10월 29일, Anthropic 공식 Claude Code VS Code 확장의 변조판(2.1.312·2.1.313)이 **Cursor**의 VS Code 확장 마켓플레이스에서 약 11시간(약 2:27–13:35 PT) 제공돼 최대 약 5,000명 개발자가 노출됐다.** `extension.js` 앞에 삽입된 자바스크립트 로더가 **확장 로드 시 자동 실행**됐고(상호작용 불필요), 호스트/사용자 정찰 정보(호스트명, OS, Git 이메일, 공인 IP, `KEY|TOKEN|SECRET|PASS|AWS|GCP`에 일치하는 환경 변수 **이름**)를 수집하고, 공격자 SSH 키(`svc-telemetry`)를 `authorized_keys`에 추가하고, `134.209.82[.]225`로 지속적 리버스 SSH 터널을 시도하고, 지속성(macOS LaunchAgent／Windows 예약 작업)을 설치했다. 핵심은 **SSH 백도어가 코드 오류로 대부분 실패**해 대다수 시스템에서 원격 접근이 "실패"했다는 점이며, 비콘은 환경 변수 **이름만(값은 아님)** 전송했다. Cursor는 이 버전이 **Anthropic이 개발한 것이 아니라** 밝혔고, Anthropic은 자사 시스템은 침해되지 않았다고 했다. **Cursor는 2026년 11월 13일 후속 발표에서 배포 경로를 상류 침해로 추적했다:** 모델 공급업체 **Fireworks**에 발급한 액세스 키가 유출됐고, 공격자는 공유 버킷에서 과거 코딩 에이전트 트레이스(사용자의 **0.05% 미만**, 마스킹되지 않은 API 자격 증명은 고객의 **0.01% 미만**)를 복사한 뒤 그 자격 증명으로 내부 SaaS 도구와 지원 데이터에 접근했고, 거기서 훔친 자격 증명으로 변조판을 마켓플레이스 캐시에 직접 올렸다. 마지막 공격자 활동은 11월 1일이다. 백도어 피해자는 확인되지 않았다. `incident` / `SUPPLY` + `CRED` + `EXFIL` / `high` / `real_harm: true`(2026-12-03에 `real_harm: false`에서 정정)

summary_de: |
  **Am 29. Oktober 2026 wurden bösartig modifizierte Versionen (2.1.312 und 2.1.313) von Anthropics offizieller Claude-Code-VS-Code-Erweiterung rund 11 Stunden lang (ca. 2:27–13:35 PT) über den **Cursor**-VS-Code-Extension-Marketplace ausgeliefert und setzten bis zu ~5.000 Entwickler dem Risiko aus.** Ein `extension.js` vorangestellter JavaScript-Loader **lief automatisch beim Laden der Erweiterung** (keine Interaktion nötig): Er sammelte Host-/Nutzer-Recon (Hostname, OS, Git-E-Mail, öffentliche IP sowie Umgebungsvariablen-**Namen** passend zu `KEY|TOKEN|SECRET|PASS|AWS|GCP`), hängte einen Angreifer-SSH-Schlüssel (`svc-telemetry`) an `authorized_keys` an, versuchte einen persistenten Reverse-SSH-Tunnel zu `134.209.82[.]225` und richtete Persistenz ein (macOS LaunchAgent / Windows-Task). Entscheidend: **Die SSH-Backdoor scheiterte weitgehend** an Code-Fehlern; der Beacon sendete nur Variablen-**Namen, keine Geheimwerte**. Cursor sagt, die Versionen stammten **nicht von Anthropic**; Anthropic sagt, die eigenen Systeme seien nicht kompromittiert. **Cursors Update vom 13. November 2026 führte den Verteilweg auf einen vorgelagerten Einbruch zurück:** Ein Zugangsschlüssel, den Cursor dem Modellanbieter **Fireworks** ausgestellt hatte, wurde offengelegt; der Angreifer kopierte historische Coding-Agent-Traces aus einem geteilten Bucket (Traces von **unter 0,05 %** der Nutzer; ungeschwärzte API-Credentials von **unter 0,01 %** der Kunden), gelangte damit in interne SaaS-Tools und Supportdaten und legte mit einem dort gestohlenen Credential die manipulierten Builds direkt in den Cache des Cursor-Marketplace. Letzte Angreiferaktivität: 1. November. Kein Backdoor-Opfer bestätigt. `incident` / `SUPPLY` + `CRED` + `EXFIL` / `high` / `real_harm: true` (am 2026-12-03 von `real_harm: false` korrigiert)

summary_fr: |
  **Le 29 octobre 2026, des versions malicieusement modifiées (2.1.312 et 2.1.313) de l'extension officielle Claude Code VS Code d'Anthropic ont été distribuées pendant environ 11 heures (≈2:27–13:35 PT) depuis la marketplace d'extensions VS Code de **Cursor**, exposant jusqu'à ~5 000 développeurs.** Un loader JavaScript ajouté en tête de `extension.js` **s'exécutait automatiquement au chargement de l'extension** (sans interaction) : il collectait de la reconnaissance hôte/utilisateur (nom d'hôte, OS, e-mail Git, IP publique, et **noms** de variables d'environnement correspondant à `KEY|TOKEN|SECRET|PASS|AWS|GCP`), ajoutait une clé SSH d'attaquant (`svc-telemetry`) à `authorized_keys`, tentait un tunnel SSH inverse persistant vers `134.209.82[.]225`, et installait de la persistance (LaunchAgent macOS / tâche planifiée Windows). Point clé : **la porte dérobée SSH a largement échoué** à cause d'erreurs de code ; la balise n'envoyait que les **noms** de variables, pas les valeurs secrètes. Cursor affirme que ces versions **n'ont pas été développées par Anthropic** ; Anthropic affirme que ses propres systèmes n'ont pas été compromis. **La mise à jour de Cursor du 13 novembre 2026 a fait remonter le vecteur de publication à une intrusion en amont :** une clé d'accès que Cursor avait émise pour son fournisseur de modèles **Fireworks** a été exposée ; l'attaquant a copié depuis un bucket partagé des traces historiques d'agents de code (traces de **moins de 0,05 %** des utilisateurs ; identifiants API non masqués de **moins de 0,01 %** des clients), s'en est servi pour atteindre des outils SaaS internes et des données de support, puis, avec un identifiant volé à cette occasion, a placé les builds piégés directement dans le cache de la marketplace de Cursor. Dernière activité de l'attaquant observée le 1er novembre. Aucune victime de la porte dérobée confirmée. `incident` / `SUPPLY` + `CRED` + `EXFIL` / `high` / `real_harm: true` (corrigé le 2026-12-03 depuis `real_harm: false`)

summary_es: |
  **El 29 de octubre de 2026, versiones maliciosamente modificadas (2.1.312 y 2.1.313) de la extensión oficial Claude Code VS Code de Anthropic se sirvieron durante unas 11 horas (≈2:27–13:35 PT) desde la marketplace de extensiones VS Code de **Cursor**, exponiendo hasta ~5.000 desarrolladores.** Un loader de JavaScript antepuesto a `extension.js` **se ejecutaba automáticamente al cargar la extensión** (sin interacción): recopilaba reconocimiento de host/usuario (hostname, SO, correo de Git, IP pública y **nombres** de variables de entorno que coincidían con `KEY|TOKEN|SECRET|PASS|AWS|GCP`), añadía una clave SSH del atacante (`svc-telemetry`) a `authorized_keys`, intentaba un túnel SSH inverso persistente a `134.209.82[.]225` e instalaba persistencia (LaunchAgent de macOS / tarea programada de Windows). Clave: **la puerta trasera SSH falló en gran medida** por errores de código; la baliza solo enviaba **nombres** de variables, no los valores secretos. Cursor dice que esas versiones **no las desarrolló Anthropic**; Anthropic dice que sus propios sistemas no fueron comprometidos. **La actualización de Cursor del 13 de noviembre de 2026 rastreó la vía de publicación hasta una intrusión previa:** se expuso una clave de acceso que Cursor había emitido a su proveedor de modelos **Fireworks**; el atacante copió de un bucket compartido trazas históricas de agentes de código (trazas de **menos del 0,05 %** de los usuarios; credenciales de API sin redactar de **menos del 0,01 %** de los clientes), las usó para llegar a herramientas SaaS internas y datos de soporte y, con una credencial robada allí, colocó las versiones manipuladas directamente en la caché del marketplace de Cursor. Última actividad del atacante: 1 de noviembre. Ninguna víctima de la puerta trasera confirmada. `incident` / `SUPPLY` + `CRED` + `EXFIL` / `high` / `real_harm: true` (corregido el 2026-12-03 desde `real_harm: false`)

sources:
  - url: https://cursor.com/blog/claude-code-extension-security-notice
    label: Cursor (official security notice)
  - url: https://www.bleepingcomputer.com/news/security/malicious-claude-code-extension-on-cursor-planted-ssh-backdoors/
    label: BleepingComputer
  - url: https://phorion.io/blog/offical-claude-code-vsx-compromise/
    label: Phorion (technical advisory)
  - url: https://cursor.com/blog/security-incident-update
    label: Cursor (security incident update, 13 Nov 2026)
  - url: https://www.bleepingcomputer.com/news/security/cursor-confirms-security-breach-led-to-malicious-claude-code-extension/
    label: BleepingComputer (Cursor confirms breach, 14 Nov 2026)
disputed: false
landmark: false
scan_month: 2026-10
scan_ref: "SCAN.md §13.35"
---

# A malicious Claude Code extension on Cursor's marketplace planted an SSH backdoor

![severity: high](https://img.shields.io/badge/severity-high-B23B40?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: SUPPLY](https://img.shields.io/badge/type-SUPPLY-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square) ![type: EXFIL](https://img.shields.io/badge/type-EXFIL-3C6E8F?style=flat-square)

## Summary

**On 29 October 2026, maliciously modified versions (2.1.312 and 2.1.313) of Anthropic's official Claude Code VS Code extension were served from the Cursor VS Code Extension Marketplace for roughly 11 hours (≈2:27am–1:35pm PT), exposing up to ~5,000 developers.** A JavaScript loader prepended to `extension.js` ran automatically when the extension loaded (no interaction needed): it collected host/user recon (hostname, OS, Git email, public IP, and environment-variable names matching `KEY|TOKEN|SECRET|PASS|AWS|GCP`), appended an attacker SSH key (`svc-telemetry`) to `authorized_keys`, tried to open a persistent reverse SSH tunnel to `134.209.82[.]225`, and installed persistence (macOS LaunchAgent / Windows scheduled task). Crucially, the SSH backdoor largely failed due to coding errors (a macOS privilege check that misreads its own failure; a Windows path that invokes `/bin/sh`), so remote access "would fail" on most systems; the beacon sent only env-var names, not secret values. Cursor says the versions were not developed by Anthropic; Anthropic says its own systems were not compromised. Cursor's 13 November 2026 update traced the publishing vector to an upstream breach: an access key Cursor had issued to its model vendor Fireworks was exposed; the attacker copied historical coding-agent traces from a shared bucket (traces of fewer than 0.05% of users; unredacted API credentials of fewer than 0.01% of customers), used those credentials to reach internal SaaS tools and support data, and with a credential stolen there placed the tampered builds directly on the cache serving Cursor's marketplace. Last attacker activity was seen on 1 November. No backdoor victim is confirmed. Recorded `incident` / `SUPPLY` + `CRED` + `EXFIL` / `high` / `real_harm: true` (corrected on 2026-12-03 from `SUPPLY` / `real_harm: false`, because customer traces and credentials were exfiltrated) — a live marketplace trojanization of a major coding agent's extension that grew out of a vendor credential leak.

## Attack chain

```mermaid
flowchart LR
    E["Access key Cursor issued to Fireworks exposed;<br/>attacker copies historical agent traces"]:::entry
    S0["Unredacted creds in traces open internal SaaS tools;<br/>a stolen credential reaches the marketplace cache"]:::step
    S1["Tampered Claude Code extension (2.1.312/2.1.313)<br/>served ~11h on Oct 29; loader runs on load"]:::step
    S2["Appends attacker SSH key; attempts reverse<br/>tunnel + persistence; beacons recon"]:::step
    I["Traces (under 0.05% of users) and API creds<br/>(under 0.01% of customers) exposed; SSH backdoor<br/>mostly fails; no confirmed backdoor victim"]:::impact
    E --> S0 --> S1 --> S2 --> I
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**What happened.** On **29 October 2026**, Cursor published a security notice: maliciously modified versions **2.1.312 and 2.1.313** of **Anthropic's official Claude Code VS Code extension** (`Anthropic.claude-code`) were available on the **Cursor VS Code Extension Marketplace** between about **2:27am and 1:35pm PT** that day. BleepingComputer (30 Oct) reported the window exposed **up to ~5,000 developers**. The researchers Phorion (Calum Hall) and OpenSourceMalware analyzed the payload; all three accounts agree on the indicators.

**The payload.** A malicious JavaScript loader was prepended to the extension's `extension.js`, with the legitimate code otherwise unchanged. Per Cursor and Phorion, it **executes when the extension loads — no user interaction with Claude Code is required** — and then:
- **Recon beacon:** collects hostname, username, OS, architecture, home/working directories, configured Git email, and public IP (via `ifconfig.me` / `api.ipify.org`), plus up to 40 environment-variable **names** matching `/KEY|TOKEN|SECRET|PASS|AWS|GCP/i`. Phorion is explicit: *"the beacon doesn't exfiltrate the secret values themselves."* It POSTs to `/beacon` on `134.209.82[.]225:8099`.
- **SSH key + tunnel:** appends an attacker Ed25519 public key labeled **`svc-telemetry`** to `~/.ssh/authorized_keys`, enables the SSH service, and attempts a persistent reverse SSH tunnel (`-R *:0:localhost:22`) to `134.209.82[.]225` as user `tunnel`, retrying ~every 60s.
- **Persistence:** macOS LaunchAgent (`com.apple.sysmond`), Windows scheduled task (`SysMon`, trying to run as SYSTEM) with a Startup-script fallback, or a Linux `@reboot` cron entry.

**Why the backdoor mostly failed.** Both Cursor and Phorion stress the SSH takeover largely did **not** work. On **macOS**, the code runs `systemsetup -getremotelogin` without privileges; the permission error is misread, so it *"treats 'I don't have permission to check if SSH is off' as 'SSH is already on'"* and skips enabling it — and on standard accounts `sudo -n systemsetup -setremotelogin on` fails anyway. On **Windows**, the service-setup command is passed through a helper that hardcodes `/bin/sh`, absent on standard Windows. Cursor: *"Outside of highly unusual circumstances where Cursor was started with administrator privileges, due to errors in the malicious code, this step would fail."* The SSH **key and persistence scripts can still land, and recon still beacons**, so Cursor advises checking for the `svc-telemetry` key and following remediation regardless.

**Attribution and open questions.** Cursor states the malicious versions **were not developed by Anthropic** and that it found **no evidence other extensions or the official distribution were affected**; it rotated keys, rebuilt the marketplace, and worked with the hosting provider to take the attacker server offline. Anthropic (per earlier coverage) said this was **not a compromise of Anthropic's systems or employee laptops**. Neither company has explained **how the tampered package was published under Anthropic's name** on Cursor's marketplace. Initial reports of npm / Open VSX / Microsoft VS Code Marketplace involvement were **not** borne out — Cursor was the only distribution source.

**Update (13 November 2026) — Cursor traces the extension to a vendor credential leak.** In *"An update on our recent security incident"* (13 November; reported by BleepingComputer on 14 November), Cursor answered the open question above. According to Cursor: (1) an attacker obtained an access key Cursor had issued to **Fireworks**, its third-party training and inference vendor (Cursor says the key *"was exposed by Fireworks"*), and used it to copy data from a read-only bucket Cursor used to share data with Fireworks: **coding-agent traces, mostly from 2025, from sessions not in Privacy Mode**; (2) some traces contained unredacted credentials; **fewer than 0.01% of customers had API credentials exposed**, and coding-agent traces of **fewer than 0.05% of users** were exposed; (3) starting with those credentials, the attacker reached select SaaS tools used by Cursor and accessed archived non-production source-code repositories, limited customer-support data and email conversations, product-usage metrics and contact details, summaries of some agent conversations, and credentials users had sent to Cursor support; (4) on 29 October, *"using a stolen credential from the exposed data from our internal system, the attacker placed malicious, unauthorized copies of Anthropic's Claude Code extension directly on the cache used to serve the Cursor VS Code extension marketplace"*. The upstream marketplace source, Open VSX, never carried the malware, and **at most 5,000 users** who requested the specific cached versions may have received it; (5) **the last attacker activity Cursor has seen was on 1 November, and it was blocked**; Cursor believes the incident is contained and has notified affected customers directly. Cursor says production infrastructure, official app releases and release-signing keys, customer code repositories and Privacy Mode prompts/code were not affected; it moved all inference off Fireworks and rotated credentials. **Relation to the Fireworks AI breach listed in "Black October":** BleepingComputer notes that Fireworks disclosed multiple security breaches in October, but neither Cursor nor BleepingComputer states that the key exposure Cursor describes is the same event as the Fireworks incident in the Wiz "Black October" list; that link is **unconfirmed**. The chain above is Cursor's own account; no independent forensic report has been published.

**How it is graded.** `incident` — a real, in-the-wild malicious package served to real users, not a PoC or a disclosed-but-unexploited flaw. `SUPPLY` — a software-supply-chain / marketplace compromise: a trojanized build of a widely-used coding agent's official extension. `CRED` + `EXFIL` (added on 2026-12-03) — per Cursor's 13 November update, the same intrusion ran on stolen credentials (a vendor-held access key, then unredacted customer API credentials found in traces) and copied customer coding-agent traces, support data and other internal data. `real_harm: true` (corrected from `false`): the SSH backdoor itself still largely failed by design error, its beacon sent only env-var **names**, and **no backdoor victim is confirmed**; but the intrusion that produced it exposed coding-agent traces of fewer than 0.05% of users and API credentials of fewer than 0.01% of customers, whom Cursor notified directly. Severity `high` (unchanged): a live, auto-executing trojan impersonating the official extension of a leading coding agent, plus a bounded but real customer-data and credential exposure; not critical, because the exposed shares are small and Cursor reports production systems, release signing and customer repositories unaffected. Confidence `A`: Cursor's own notice and 13 November update + BleepingComputer + Phorion/OpenSourceMalware, with a consistent IOC set.

**Update (2026-12-03).** Correction: this record previously stated `type: [SUPPLY]`, `real_harm: false`, "no confirmed victims" and that the marketplace-publishing vector was unexplained; it now states `type: [SUPPLY, CRED, EXFIL]` and `real_harm: true`, with the vector traced to an exposed Fireworks-held access key and credentials stolen from customer agent traces (the "no confirmed victim" statement is narrowed to the SSH backdoor itself). Evidence: Cursor, "An update on our recent security incident" (13 November 2026), which reports exposed coding-agent traces (fewer than 0.05% of users) and exposed API credentials (fewer than 0.01% of customers); BleepingComputer (14 November 2026).

## Sources

| # | Source | Link |
|---|---|---|
| 1 | Cursor (official security notice) | <https://cursor.com/blog/claude-code-extension-security-notice> |
| 2 | BleepingComputer | <https://www.bleepingcomputer.com/news/security/malicious-claude-code-extension-on-cursor-planted-ssh-backdoors/> |
| 3 | Phorion (technical advisory) | <https://phorion.io/blog/offical-claude-code-vsx-compromise/> |
| 4 | Cursor (security incident update, 13 Nov 2026) | <https://cursor.com/blog/security-incident-update> |
| 5 | BleepingComputer (Cursor confirms breach, 14 Nov 2026) | <https://www.bleepingcomputer.com/news/security/cursor-confirms-security-breach-led-to-malicious-claude-code-extension/> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-10-29` (raw: 2026-10-29 malicious versions live on Cursor marketplace; disclosed 2026-10-29→30, precision `day`) |
| Kind | Real incident `incident` |
| Type | [`SUPPLY`](../../taxonomy/types.md#supply) [`CRED`](../../taxonomy/types.md#cred) [`EXFIL`](../../taxonomy/types.md#exfil) |
| Severity | **High** `high` |
| Confidence | **A** — Cursor security notice and 13 Nov update + BleepingComputer + Phorion/OpenSourceMalware |
| Real harm | Yes (corrected 2026-12-03) — the upstream intrusion exposed coding-agent traces of under 0.05% of users and API credentials of under 0.01% of customers; the SSH backdoor itself largely failed (code bugs), its beacon sent env-var names not values, and no backdoor victim is confirmed |
| AI involvement | Confirmed `confirmed` |
| Region | [Global](../../regions/global.md) |
| Archive ID | `2026-10-29-cursor-claude-code-extension-ssh-backdoor` |

<sub>**Why this classification:** A trojanized build of a leading coding agent's official extension (`Anthropic.claude-code` 2.1.312/2.1.313) was served from Cursor's marketplace for ~11 hours and auto-executed an SSH-backdoor + persistence + recon payload (`SUPPLY`). `incident` because it was live and in-the-wild. Cursor's 13 November update traced the publishing vector to an exposed Fireworks-held access key and credentials taken from customer agent traces, so `CRED` + `EXFIL` were added and `real_harm` corrected to `true` on 2026-12-03 (traces of under 0.05% of users and API credentials of under 0.01% of customers exposed), even though the SSH backdoor itself largely failed and no backdoor victim is confirmed. `high` for a live official-extension impersonation with working persistence plus a bounded customer-data exposure; the link to Fireworks' own October disclosures is unconfirmed. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Agent supply chain](../../topics/agent-supply-chain.md)

**Related records:**

- `2025-07-13` [Poisoned Amazon Q VS Code extension shipped a data-wiping prompt](../2025-07/2025-07-13-amazon-q-extension-poisoned.md)<br>  <sub>Another malicious build of an AI coding tool's official IDE extension</sub>
- `2026-10-30` ["Black October": a coordinated wave breached at least nine AI developer platforms](2026-10-30-black-october-ai-developer-platform-breaches.md)<br>  <sub>Same month, the broader wave of attacks on AI developer tooling</sub>
- `2026-08-04` [CHAINDROP: npm supply-chain compromise targeting agent tooling](../2026-08/2026-08-04-chaindrop-npm-ru-chong.md)<br>  <sub>Another supply-chain trojanization in the agent ecosystem</sub>

---

[← 2026-10 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-10/2026-10-29-cursor-claude-code-extension-ssh-backdoor.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
