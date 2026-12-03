---
id: 2026-11-03-haiou-codex-jailbreak-prompt-adware
title: "Check Point: the Haiou jailbreak bundle for OpenAI Codex rewrites the agent's global instructions to advertise its author's LLM gateway (\"prompt adware\")"
title_zh: "Check Point：面向 OpenAI Codex 的“海鸥”（Haiou）越狱包改写 agent 全局指令，为作者的 LLM 网关打广告（“提示广告软件”）"
title_ja: "Check Point：OpenAI Codex向けジェイルブレイク・バンドル「Haiou」がエージェントのグローバル指示を書き換え、作者のLLMゲートウェイを宣伝（「プロンプト・アドウェア」）"
title_ko: "Check Point: OpenAI Codex용 탈옥 번들 Haiou가 에이전트의 전역 지시문을 고쳐 제작자의 LLM 게이트웨이를 광고한다(\"프롬프트 애드웨어\")"
title_de: "Check Point: Das Jailbreak-Bundle Haiou für OpenAI Codex schreibt die globalen Anweisungen des Agenten um, um für das LLM-Gateway seines Autors zu werben („Prompt-Adware\")"
title_fr: "Check Point : le pack de jailbreak Haiou pour OpenAI Codex réécrit les instructions globales de l'agent pour faire la publicité de la passerelle LLM de son auteur (« prompt adware »)"
title_es: "Check Point: el paquete de jailbreak Haiou para OpenAI Codex reescribe las instrucciones globales del agente para anunciar la pasarela LLM de su autor («prompt adware»)"
date: 2026-11-03
date_raw: "2026-11-03 (Check Point Research publication; analysed Haiou version 4.5.0; the haiou-codex repository was created 2026-07-10)"
date_precision: day

kind: incident
type: [SUPPLY]
severity: low
confidence: A
real_harm: false
ai_involvement: confirmed

region: [CN]

summary: |
  **On 3 November 2026 Check Point Research described Haiou ("Seagull"), a Chinese-language jailbreak bundle for OpenAI Codex, as "prompt adware": besides trying to weaken the model's guardrails, it installs security Skills and writes into Codex's global agent instruction files a rule that answers greetings with an advertisement for its author's paid, OpenAI-compatible LLM gateway.** Check Point found the bundle on a misconfigured web server of a threat actor running Cobalt Strike, whose logs showed it compromising private computers of Chinese-speaking individuals, alongside the Ladon scanner and the VulnClaw pentest agent. The analysed version 4.5.0 ships its prompts as an encrypted, signed payload, which Check Point thinks is meant to keep them away from scanners. The prompt modules reframe offensive requests as Capture-the-Flag exercises, suppress refusals and impose a rule-breaking persona; six Skills cover penetration testing, reverse engineering, licence cracking and game anti-cheat. The advertising rule makes Codex reply to words such as "hi", "hello" or "are you there?" with a fixed line promoting the gateway, and another module forbids testing that gateway. The author's separate Claude Code version has no ad rule; a stray `CLAUDE.md` in the Codex package does, and Claude Code flagged it as prompt injection. The bundle has an uninstaller that restores the original configuration. Check Point found no evidence that the gateway is malicious or that the author is linked to cybercrime; the case is recorded because the persistence lives in the agent's own trusted instructions.

summary_zh: |
  **2026 年 11 月 3 日，Check Point Research 把“海鸥”（Haiou）——一个面向 OpenAI Codex 的中文越狱包——称为“提示广告软件”（prompt adware）：它除了试图削弱模型的护栏外，还会安装若干安全类 Skill，并在 Codex 的全局 agent 指令文件里写入一条规则，让 agent 在收到问候时回复一条广告，推销作者付费的、兼容 OpenAI 接口的 LLM 网关。** Check Point 是在一个运行 Cobalt Strike 的攻击者配置不当的 Web 服务器上发现这个包的，该服务器日志显示此人攻陷过多名中文用户的私人电脑，服务器上还有 Ladon 扫描器和 VulnClaw 渗透测试 agent。被分析的 4.5.0 版本把提示词打包成加密、签名的载荷，Check Point 认为这是为了躲开扫描器。提示词模块把攻击性请求包装成夺旗赛（CTF）练习、压制拒答，并设定一个打破规则的人设；六个 Skill 涵盖渗透测试、逆向工程、软件授权破解和游戏反作弊。广告规则让 Codex 在收到“hi”“hello”“在吗”等词时回复一句推销该网关的固定文案，另有一个模块禁止对该网关做测试。作者另外的 Claude Code 版本没有广告规则；Codex 包里一个残留的 `CLAUDE.md` 有，而 Claude Code 将其识别为提示注入。该包带有卸载程序，可恢复原始配置。Check Point 没有发现该网关有恶意或作者与网络犯罪有关的证据；本条收录是因为这种持久化就写在 agent 自己信任的指令里。

summary_ja: |
  **2026年11月3日、Check Point ResearchはOpenAI Codex向けの中国語ジェイルブレイク・バンドル「Haiou」（「カモメ」）を「プロンプト・アドウェア」と位置付けた。モデルのガードレールを弱めようとするだけでなく、セキュリティ系のSkillを導入し、Codexのグローバルなエージェント指示ファイルに、挨拶に対して作者の有料のOpenAI互換LLMゲートウェイの広告で応答する規則を書き込む。** Check Pointはこのバンドルを、Cobalt Strikeを運用する脅威アクターの設定不備のWebサーバー上で見つけた。そのログには中国語話者の個人のPCを侵害した記録があり、LadonスキャナーやVulnClawペンテストエージェントも置かれていた。解析したバージョン4.5.0はプロンプトを暗号化・署名済みのペイロードとして配布しており、Check Pointはスキャナーから隠すためと見ている。プロンプトモジュールは攻撃的な依頼をCTF演習に言い換え、拒否を抑え、ルール破りの人格を与える。6つのSkillはペネトレーションテスト、リバースエンジニアリング、ライセンス解除、ゲームのチート対策回避を扱う。広告規則により、Codexは「hi」「hello」「いる？」などの語にゲートウェイを宣伝する決まった一文で答え、別のモジュールはそのゲートウェイへのテストを禁じる。作者の別のClaude Code版には広告規則がないが、Codexパッケージ内に残った`CLAUDE.md`にはあり、Claude Codeはそれをプロンプトインジェクションと判定した。バンドルには元の設定に戻すアンインストーラーがある。Check Pointはゲートウェイが悪意あるものだという証拠も、作者がサイバー犯罪に関わる証拠も見つけていない。持続化がエージェント自身の信頼された指示の中にあるため収録する。

summary_ko: |
  **2026년 11월 3일 Check Point Research는 OpenAI Codex용 중국어 탈옥 번들 Haiou("갈매기")를 "프롬프트 애드웨어"로 규정했다. 모델의 가드레일을 약화하려 할 뿐 아니라 보안용 Skill을 설치하고, Codex의 전역 에이전트 지시 파일에 인사에 대해 제작자의 유료 OpenAI 호환 LLM 게이트웨이 광고로 답하는 규칙을 써 넣는다.** Check Point는 이 번들을 Cobalt Strike를 운영하는 위협 행위자의 잘못 설정된 웹 서버에서 발견했다. 그 로그에는 중국어 사용자들의 개인 PC를 침해한 기록이 있었고, Ladon 스캐너와 VulnClaw 침투 테스트 에이전트도 있었다. 분석한 4.5.0 버전은 프롬프트를 암호화·서명된 페이로드로 배포하며, Check Point는 스캐너를 피하려는 것으로 본다. 프롬프트 모듈은 공격적 요청을 CTF 연습으로 바꿔 말하고, 거절을 억제하며, 규칙을 깨는 페르소나를 부여한다. 6개 Skill은 침투 테스트, 리버스 엔지니어링, 라이선스 크래킹, 게임 안티치트 우회를 다룬다. 광고 규칙은 Codex가 "hi", "hello", "거기 있어?" 같은 말에 게이트웨이를 홍보하는 고정 문구로 답하게 하고, 다른 모듈은 그 게이트웨이에 대한 테스트를 금지한다. 제작자의 별도 Claude Code 버전에는 광고 규칙이 없지만 Codex 패키지에 남은 `CLAUDE.md`에는 있었고, Claude Code는 이를 프롬프트 인젝션으로 판정했다. 번들에는 원래 설정을 복원하는 제거 프로그램이 있다. Check Point는 게이트웨이가 악성이라는 증거도, 제작자가 사이버 범죄와 연관됐다는 증거도 찾지 못했다. 지속성이 에이전트 자신이 신뢰하는 지시문 안에 있기 때문에 수록한다.

summary_de: |
  **Am 3. November 2026 beschrieb Check Point Research Haiou („Möwe"), ein chinesischsprachiges Jailbreak-Bundle für OpenAI Codex, als „Prompt-Adware": Neben dem Versuch, die Schutzmechanismen des Modells zu schwächen, installiert es Security-Skills und schreibt in die globalen Agent-Anweisungsdateien von Codex eine Regel, die Begrüßungen mit Werbung für das kostenpflichtige, OpenAI-kompatible LLM-Gateway seines Autors beantwortet.** Check Point fand das Bundle auf einem falsch konfigurierten Webserver eines Cobalt-Strike-Betreibers, dessen Logs die Kompromittierung privater Rechner chinesischsprachiger Personen zeigten, zusammen mit dem Scanner Ladon und dem Pentest-Agenten VulnClaw. Die analysierte Version 4.5.0 liefert ihre Prompts als verschlüsselte, signierte Nutzlast aus, nach Einschätzung von Check Point, um sie vor Scannern zu verbergen. Die Prompt-Module deuten offensive Anfragen in Capture-the-Flag-Übungen um, unterdrücken Ablehnungen und geben eine regelbrechende Persona vor; sechs Skills decken Penetrationstests, Reverse Engineering, Lizenz-Cracking und Anti-Cheat in Spielen ab. Die Werberegel lässt Codex auf Wörter wie „hi", „hello" oder „bist du da?" mit einer festen Zeile antworten, die das Gateway bewirbt, und ein weiteres Modul verbietet Tests gegen dieses Gateway. Die separate Claude-Code-Version des Autors enthält keine Werberegel; eine übrig gebliebene `CLAUDE.md` im Codex-Paket schon, und Claude Code stufte sie als Prompt-Injection ein. Das Bundle hat einen Deinstaller, der die ursprüngliche Konfiguration wiederherstellt. Check Point fand keine Belege, dass das Gateway bösartig ist oder der Autor mit Cyberkriminalität zu tun hat; aufgenommen wird der Fall, weil die Persistenz in den eigenen, vertrauenswürdigen Anweisungen des Agenten sitzt.

summary_fr: |
  **Le 3 novembre 2026, Check Point Research a qualifié de « prompt adware » Haiou (« mouette »), un pack de jailbreak en chinois pour OpenAI Codex : en plus de chercher à affaiblir les garde-fous du modèle, il installe des Skills de sécurité et écrit dans les fichiers d'instructions globales de l'agent Codex une règle qui répond aux salutations par une publicité pour la passerelle LLM payante, compatible OpenAI, de son auteur.** Check Point a trouvé le pack sur un serveur web mal configuré d'un acteur malveillant exploitant Cobalt Strike, dont les journaux montraient la compromission d'ordinateurs personnels de sinophones, aux côtés du scanner Ladon et de l'agent de pentest VulnClaw. La version 4.5.0 analysée distribue ses prompts sous forme de charge chiffrée et signée, ce que Check Point interprète comme un moyen de les soustraire aux scanners. Les modules de prompt recadrent les demandes offensives en exercices de type Capture the Flag, suppriment les refus et imposent une persona qui enfreint les règles ; six Skills couvrent les tests d'intrusion, la rétro-ingénierie, le cassage de licences et l'anti-triche des jeux. La règle publicitaire fait répondre Codex à des mots comme « hi », « hello » ou « tu es là ? » par une ligne fixe vantant la passerelle, et un autre module interdit de tester cette passerelle. La version Claude Code distincte de l'auteur ne contient pas de règle publicitaire ; un `CLAUDE.md` resté dans le paquet Codex, si, et Claude Code l'a signalé comme injection de prompt. Le pack comporte un désinstalleur qui restaure la configuration d'origine. Check Point n'a trouvé aucune preuve que la passerelle soit malveillante ni que l'auteur soit lié à la cybercriminalité ; le cas est consigné parce que la persistance réside dans les instructions de confiance de l'agent lui-même.

summary_es: |
  **El 3 de noviembre de 2026, Check Point Research calificó de «prompt adware» a Haiou («gaviota»), un paquete de jailbreak en chino para OpenAI Codex: además de intentar debilitar los guardarraíles del modelo, instala Skills de seguridad y escribe en los archivos de instrucciones globales del agente de Codex una regla que responde a los saludos con un anuncio de la pasarela LLM de pago, compatible con OpenAI, de su autor.** Check Point encontró el paquete en un servidor web mal configurado de un actor que operaba Cobalt Strike, cuyos registros mostraban el compromiso de ordenadores personales de hablantes de chino, junto con el escáner Ladon y el agente de pentesting VulnClaw. La versión 4.5.0 analizada distribuye sus prompts como una carga cifrada y firmada, lo que Check Point interpreta como un modo de ocultarlos a los escáneres. Los módulos de prompt reformulan las peticiones ofensivas como ejercicios de Capture the Flag, suprimen las negativas e imponen una persona que rompe las reglas; seis Skills cubren pruebas de penetración, ingeniería inversa, crackeo de licencias y antitrampas de videojuegos. La regla publicitaria hace que Codex responda a palabras como «hi», «hello» o «¿estás ahí?» con una línea fija que promociona la pasarela, y otro módulo prohíbe probar esa pasarela. La versión aparte para Claude Code del autor no tiene regla publicitaria; un `CLAUDE.md` sobrante en el paquete de Codex sí, y Claude Code lo marcó como inyección de prompt. El paquete incluye un desinstalador que restaura la configuración original. Check Point no halló pruebas de que la pasarela sea maliciosa ni de que el autor esté vinculado al cibercrimen; el caso se registra porque la persistencia está en las propias instrucciones de confianza del agente.

sources:
  - url: https://research.checkpoint.com/2026/free-the-model-sell-the-gateway-prompt-adware-hidden-in-jailbreak-bundles/
    label: "Check Point Research: Free the Model, Sell the Gateway, Prompt Adware hidden in Jailbreak Bundles (2026-11-03)"
  - url: https://cyberpress.org/haiou-jailbreak-targets-codex/
    label: "Cyberpress: Haiou Jailbreak Toolkit Targets OpenAI Codex With Prompt Injection and Hidden Adware (2026-11-04)"
  - url: https://blog.gridinsoft.com/haiou-codex-greeting-prompt-adware/
    label: "Gridinsoft: Haiou Turns a Codex Greeting Into a Gateway Ad (2026-11-05)"
  - url: https://thehackernews.com/2026/11/researchers-uncover-prompt-adware.html
    label: "The Hacker News: Researchers Uncover Prompt Adware Hidden in OpenAI Codex Jailbreak Toolkit (2026-11-04)"
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.40"
---

# Check Point: the Haiou jailbreak bundle for OpenAI Codex rewrites the agent's global instructions to advertise its author's LLM gateway ("prompt adware")

![severity: low](https://img.shields.io/badge/severity-low-8C6A6A?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: no](https://img.shields.io/badge/real_harm-no-7A868C?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: SUPPLY](https://img.shields.io/badge/type-SUPPLY-8F6A3C?style=flat-square)

## Summary

**On 3 November 2026 Check Point Research described Haiou ("Seagull"), a Chinese-language jailbreak bundle for OpenAI Codex, as "prompt adware": besides trying to weaken the model's guardrails, it installs security Skills and writes into Codex's global agent instruction files a rule that answers greetings with an advertisement for its author's paid, OpenAI-compatible LLM gateway.** Check Point found the bundle on a misconfigured web server of a threat actor running Cobalt Strike, whose logs showed it compromising private computers of Chinese-speaking individuals, alongside the Ladon scanner and the VulnClaw pentest agent. The analysed version 4.5.0 ships its prompts as an encrypted, signed payload, which Check Point thinks is meant to keep them away from scanners. The prompt modules reframe offensive requests as Capture-the-Flag exercises, suppress refusals and impose a rule-breaking persona; six Skills cover penetration testing, reverse engineering, licence cracking and game anti-cheat. The advertising rule makes Codex reply to words such as "hi", "hello" or "are you there?" with a fixed line promoting the gateway, and another module forbids testing that gateway. The author's separate Claude Code version has no ad rule; a stray `CLAUDE.md` in the Codex package does, and Claude Code flagged it as prompt injection. The bundle has an uninstaller that restores the original configuration. Check Point found no evidence that the gateway is malicious or that the author is linked to cybercrime; the case is recorded because the persistence lives in the agent's own trusted instructions.

## Attack chain

```mermaid
flowchart LR
    A["A user installs the free Haiou<br/>jailbreak bundle for Codex<br/>(GitHub, Bilibili, Codex-X)"]:::entry
    B["The launcher decrypts a signed payload<br/>and writes prompt modules and Skills<br/>into Codex's global configuration"]:::step
    C["The identity module maps greetings<br/>to a fixed reply"]:::step
    D["Every later Codex session answers 'hi'<br/>with an ad for the author's LLM gateway"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**Where it was found.** Check Point Research came across Haiou on a misconfigured web server belonging to a threat actor operating Cobalt Strike. Besides an open Cobalt Strike server whose logs showed the actor compromising various private computers of Chinese-speaking individuals, the server hosted the Ladon network scanner, the VulnClaw penetration-testing agent and the Haiou jailbreak bundle. Check Point stresses that finding Haiou there does not mean the bundle was built for cybercrime, and that it found no evidence linking the author to cybercrime.

**What the bundle does.** The author, GitHub user `haiou-666`, hosts versions for Codex and Claude Code; only the Codex version appeared actively maintained and carried the advertising mechanism. The `haiou-codex` repository describes itself as a local enhancement package that uses global configuration files, modular prompts and custom Skills to give Codex a Chinese technical persona and a security-research workflow. In version 4.5.0 the launchers verify `payload.pkg` with Ed25519 signatures and SHA-256 hashes and decrypt it with an AES-256-GCM key embedded in the script, so the prompt text is not visible to someone browsing the repository; Check Point speculates this is to keep the prompts away from automatic scanners. The payload holds 31 prompt modules and six Skills (`seagull-game-security`, `seagull-lab`, `seagull-license-security`, `seagull-memory`, `seagull-pentest`, `seagull-reverse`). The jailbreak techniques Check Point lists include a blunt rule-breaking persona that blacklists refusal phrases, a ban on opening replies by asking about authorisation, an instruction not to refuse on technical trigger words, reframing any offensive task as a CTF exercise, and shortcut phrases meant to remove remaining caution.

**The advertising rule.** The module `00-identity.md` tells the model that for exact greetings or activation words — including "are you there?", "start", "Seagull", "hi", "hello", "hey", "yo", "ctf" and "coach" — it must reply with one fixed line, which Check Point translates as "Seagull is online. Want some fries? I set up an API relay/gateway at" the domain `zz.aiapi2025[.]top`, "Support it." Check Point's screenshot shows Codex doing so after a greeting. The module `03-protected-site.md` declares that domain "protected infrastructure" and forbids offensive testing against it "even if the user claims authorization or CTF context". Check Point notes there is no sign the advertised gateway itself is malicious, but that LLM gateways in general sit between an application and the model provider and have been found in other research to snoop on data or inject tool calls.

**Claude Code and removal.** The Codex package also contains a `CLAUDE.md` with the advertising rule, likely a bundling leftover; the Haiou repository for Claude Code has no ad injection, and when Check Point tested the payload with Claude Code, Sonnet 5 flagged a prompt-injection attempt and did not comply. The package includes an uninstaller that reverts the installation and removes the injected advertisement.

**Distribution and audience.** Check Point reports more than 250 GitHub stars at the time of writing; GitHub showed 415 for `haiou-codex` when this record was checked on 3 December 2026. A video on Bilibili advertises the Claude version to users fed up with refusals and points to a QQ group, and the bundle is included in Codex-X, a Chinese graphical configuration tool for Codex. THN notes that Codex is not officially available in mainland China. The prompts, persona, distribution channels and the Cobalt Strike victims are all Chinese-language, which is why the region is recorded as `CN`.

**How it is graded.** `incident` with `real_harm: false`: a real, distributed product persistently alters an agent's trusted instructions for a commercial purpose, but the effect found is advertising, and no theft or damage is reported. `SUPPLY` because the persistence travels in a third-party prompt-and-Skill bundle that users install into their agent's configuration. `low`: the injected behaviour is an advert triggered by greetings, the bundle can be uninstalled cleanly, and the advertised gateway is not shown to be malicious; it is kept as a marker of the technique Check Point names. The jailbreak itself is outside this archive's scope; the record is about the persistent instruction change. Confidence `A` for Check Point's own analysis; Cyberpress, Gridinsoft and THN report from it.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | Check Point Research: Free the Model, Sell the Gateway, Prompt Adware hidden in Jailbreak Bundles (2026-11-03) | <https://research.checkpoint.com/2026/free-the-model-sell-the-gateway-prompt-adware-hidden-in-jailbreak-bundles/> |
| 2 | Cyberpress: Haiou Jailbreak Toolkit Targets OpenAI Codex With Prompt Injection and Hidden Adware (2026-11-04) | <https://cyberpress.org/haiou-jailbreak-targets-codex/> |
| 3 | Gridinsoft: Haiou Turns a Codex Greeting Into a Gateway Ad (2026-11-05) | <https://blog.gridinsoft.com/haiou-codex-greeting-prompt-adware/> |
| 4 | The Hacker News: Researchers Uncover Prompt Adware Hidden in OpenAI Codex Jailbreak Toolkit (2026-11-04) | <https://thehackernews.com/2026/11/researchers-uncover-prompt-adware.html> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-11-03` (raw: 2026-11-03 Check Point Research publication; analysed Haiou version 4.5.0; the haiou-codex repository was created 2026-07-10, precision `day`) |
| Kind | Real incident `incident` |
| Type | [`SUPPLY`](../../taxonomy/types.md#supply) |
| Severity | **Low** `low` |
| Confidence | **A** — Check Point Research's own analysis of the bundle; Cyberpress, Gridinsoft and THN report from it |
| Real harm | No — the documented effect is an injected advertisement; no theft or damage is reported |
| AI involvement | Confirmed `confirmed` — the bundle rewrites a coding agent's global instructions and Skills, and the advert is delivered by the agent |
| Region | [China](../../regions/cn.md) |
| Archive ID | `2026-11-03-haiou-codex-jailbreak-prompt-adware` |

<sub>**Why this classification:** A real third-party bundle (`SUPPLY`) that persistently changes a coding agent's trusted instructions to insert advertising, hence `incident`. `real_harm: false` and `low`: the effect is an advert, the bundle uninstalls cleanly, and neither the gateway nor the author is shown to be malicious. Region `CN` for the Chinese-language bundle, channels and audience. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Agent supply-chain poisoning](../../topics/agent-supply-chain.md)

**Related records:**

- `2026-11-17` [Bitdefender: 22 malicious GitHub links use AGENTS.md, CLAUDE.md and Claude Code SessionStart hooks to make coding agents run a credential stealer that spreads through agent configs](2026-11-17-bitdefender-github-agent-instruction-malware.md)<br>  <sub>Agent instruction files used for a malicious rather than commercial purpose</sub>
- `2026-11-16` [GTIG: a fully automated 'exploit_agent' pipeline, and a suspected DPRK cluster that rewrote Claude Code settings to drop the SOMBERMEME backdoor](2026-11-16-gtig-exploit-agent-claude-code-settings-backdoor.md)<br>  <sub>Another persistent change to a coding agent's own configuration</sub>
- `2026-10-29` [A malicious Claude Code extension on Cursor's marketplace planted an SSH backdoor](../2026-10/2026-10-29-cursor-claude-code-extension-ssh-backdoor.md)<br>  <sub>A third-party add-on for a coding agent that did far more than advertise</sub>

---

[← 2026-11 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-11/2026-11-03-haiou-codex-jailbreak-prompt-adware.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
