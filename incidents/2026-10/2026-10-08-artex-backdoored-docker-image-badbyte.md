---
id: 2026-10-08-artex-backdoored-docker-image-badbyte
title: "A copycat ARTEX repository pointed users at a backdoored Docker image that hands an unauthenticated root shell to anyone with a secret trigger"
title_zh: "一个山寨 ARTEX 仓库把用户引向植入后门的 Docker 镜像：任何掌握暗号的人都能拿到未认证 root shell"
title_ja: "模倣ARTEXリポジトリがバックドア入りDockerイメージへ利用者を誘導、秘密のトリガーを知る者なら誰でも認証なしでrootシェルを得られた"
title_ko: "모방 ARTEX 저장소가 사용자를 백도어 Docker 이미지로 유도했다: 비밀 트리거를 아는 누구나 인증 없이 root 셸을 얻는다"
title_de: "Ein ARTEX-Nachahmer-Repository leitete Nutzer auf ein Docker-Image mit Hintertür, das jedem mit geheimem Auslöser eine Root-Shell ohne Anmeldung gibt"
title_fr: "Un dépôt ARTEX imitateur a dirigé les utilisateurs vers une image Docker piégée qui donne un shell root sans authentification à quiconque connaît un déclencheur secret"
title_es: "Un repositorio imitador de ARTEX dirigió a los usuarios a una imagen Docker con puerta trasera que da una shell root sin autenticación a quien conozca un disparador secreto"
date: 2026-10-08
date_end: 2026-11-05
date_raw: "2026-10-08 (original ARTEX source withdrawn at 10:50 UTC; tomicdd Docker Hub account created 18:50, image pushed 19:41); BadByte disclosure 2026-11-04; Docker removed both images 2026-11-05"
date_precision: day

kind: incident
type: [SUPPLY]
severity: medium
confidence: B
real_harm: false
ai_involvement: confirmed

region: [GLOBAL]

summary: |
  **On 8 October 2026, hours after the original author of the ARTEX AI penetration-testing console withdrew its source from GitHub, a newly created Docker Hub account, `tomicdd`, pushed an ARTEX image, and a GitHub copy of the source (`trhhubsd/ARTEX`) changed one line in its compose file to pull that image.** According to the independent researcher BadByte, who disclosed it on 4 November, the prebuilt binary matches the official build except for one added function: when the login form's captcha field carries a secret marker, the server runs the rest of the value as a shell command before checking any password and returns the output — root inside the container, from a request that looks like a failed login. The source in the repository was clean, so a code review would not find it. BadByte counted 7,946 pulls of the backdoored images by 3 November (`tomicdd/artex` 7,913 and an identical re-push, `congdonglinux/artex`, 33), rising to about 9,176 by removal; other write-ups give about 9,000 or 8,817+. It found 62 internet-facing consoles serving the backdoored build between 2 and 4 November, 46 of them still on it on 4 November, out of 1,645 ARTEX consoles online, and 637 GitHub repositories still pointing at the image. Docker removed both images on 5 November at BadByte's request. The implant does not call home, and no source shows that anyone used it against the consoles' owners or their targets.

summary_zh: |
  **2026 年 10 月 8 日，ARTEX AI 渗透测试控制台的原作者从 GitHub 撤下源码几小时后，一个新建的 Docker Hub 账号 `tomicdd` 推送了一个 ARTEX 镜像，而 GitHub 上一份源码副本（`trhhubsd/ARTEX`）只改了 compose 文件里的一行，让它拉取这个镜像。** 据 11 月 4 日披露此事的独立研究者 BadByte，这个预编译二进制与官方构建基本一致，只多了一个函数：当登录表单的验证码字段带有一个秘密标记时，服务器会在校验任何口令之前把其余内容当作 shell 命令执行并返回输出——在容器内是 root，而这个请求看上去只是一次登录失败。仓库里的源码是干净的，所以代码审查发现不了。BadByte 统计，到 11 月 3 日，植入后门的镜像共被拉取 7,946 次（`tomicdd/artex` 7,913 次，另一个完全相同的转推镜像 `congdonglinux/artex` 33 次），到下架时增至约 9,176 次；其他报道给出的数字是约 9,000 次或 8,817+ 次。它发现，11 月 2 日至 4 日间有 62 台面向互联网的控制台在运行植入后门的构建，11 月 4 日仍有 46 台，而当时在线的 ARTEX 控制台共有 1,645 台；另有 637 个 GitHub 仓库仍指向该镜像。应 BadByte 的请求，Docker 于 11 月 5 日删除了这两个镜像。该植入程序不会主动回连，也没有任何来源显示有人用它攻击过这些控制台的主人或其目标。

summary_ja: |
  **2026年10月8日、AIペネトレーションテスト用コンソールARTEXの原作者がGitHubからソースを取り下げた数時間後、新規作成のDocker Hubアカウント`tomicdd`がARTEXイメージをプッシュし、GitHub上のソースのコピー（`trhhubsd/ARTEX`）がcomposeファイルの1行だけを変えてそのイメージを取得するようにした。** 11月4日にこれを公表した独立研究者BadByteによると、ビルド済みバイナリは公式ビルドと一致するが関数が1つ追加されている。ログインフォームのcaptchaフィールドに秘密のマーカーが付いていると、サーバーはパスワードを確認する前に残りの値をシェルコマンドとして実行し、出力を返す。コンテナ内ではroot権限で、リクエストはログイン失敗にしか見えない。リポジトリのソースはクリーンなため、コードレビューでは見つからない。BadByteは11月3日までにバックドア入りイメージのプル数を7,946件（`tomicdd/artex` 7,913件、同一内容の再プッシュ`congdonglinux/artex` 33件）と数え、削除時には約9,176件に増えた。他の報告では約9,000件や8,817件以上とされる。11月2日から4日に、バックドア入りビルドを提供するインターネット公開コンソールを62台見つけ、11月4日時点で46台が稼働中で、オンラインのARTEXコンソールは計1,645台だった。637のGitHubリポジトリがまだこのイメージを指していた。Dockerは11月5日、BadByteの要請で両イメージを削除した。インプラントは外部へ接続せず、コンソールの所有者やその標的に対して使われたことを示す情報源はない。

summary_ko: |
  **2026년 10월 8일, AI 침투 테스트 콘솔 ARTEX의 원저자가 GitHub에서 소스를 내린 지 몇 시간 뒤, 새로 만든 Docker Hub 계정 `tomicdd`가 ARTEX 이미지를 푸시했고, GitHub의 소스 사본(`trhhubsd/ARTEX`)은 compose 파일의 한 줄만 바꿔 그 이미지를 받도록 했다.** 11월 4일 이를 공개한 독립 연구자 BadByte에 따르면, 미리 빌드된 바이너리는 공식 빌드와 같지만 함수 하나가 추가돼 있다. 로그인 폼의 captcha 필드에 비밀 표식이 있으면 서버는 비밀번호를 확인하기 전에 나머지 값을 셸 명령으로 실행하고 출력을 돌려준다. 컨테이너 안에서 root 권한이며, 요청은 로그인 실패처럼 보인다. 저장소의 소스는 깨끗해서 코드 리뷰로는 찾을 수 없다. BadByte는 11월 3일까지 백도어 이미지의 풀 횟수를 7,946회(`tomicdd/artex` 7,913회, 동일한 재푸시 이미지 `congdonglinux/artex` 33회)로 집계했고, 삭제 시점에는 약 9,176회로 늘었다. 다른 보고는 약 9,000회 또는 8,817회 이상으로 적었다. 11월 2~4일 백도어 빌드를 제공하는 인터넷 노출 콘솔 62대를 찾았고, 11월 4일에도 46대가 여전히 그 빌드였으며, 당시 온라인 ARTEX 콘솔은 총 1,645대였다. 637개의 GitHub 저장소가 아직 이 이미지를 가리키고 있었다. Docker는 11월 5일 BadByte의 요청으로 두 이미지를 삭제했다. 임플란트는 외부로 연결하지 않으며, 누군가 이를 콘솔 소유자나 그 표적을 공격하는 데 썼다는 출처는 없다.

summary_de: |
  **Am 8. Oktober 2026, Stunden nachdem der ursprüngliche Autor der KI-Penetrationstest-Konsole ARTEX deren Quellcode von GitHub zurückgezogen hatte, lud ein neu angelegtes Docker-Hub-Konto, `tomicdd`, ein ARTEX-Image hoch, und eine GitHub-Kopie des Quellcodes (`trhhubsd/ARTEX`) änderte eine Zeile ihrer Compose-Datei, um dieses Image zu ziehen.** Laut dem unabhängigen Forscher BadByte, der den Fall am 4. November offenlegte, entspricht das vorkompilierte Binary dem offiziellen Build bis auf eine zusätzliche Funktion: Trägt das Captcha-Feld des Login-Formulars einen geheimen Marker, führt der Server den Rest des Werts als Shell-Befehl aus, bevor er ein Passwort prüft, und gibt die Ausgabe zurück — als root im Container, über eine Anfrage, die wie ein fehlgeschlagener Login aussieht. Der Quellcode im Repository war sauber, ein Code-Review hätte nichts gefunden. BadByte zählte bis zum 3. November 7.946 Pulls der präparierten Images (`tomicdd/artex` 7.913 und ein identischer Re-Push, `congdonglinux/artex`, 33), bis zur Entfernung rund 9.176; andere Berichte nennen etwa 9.000 oder 8.817+. Zwischen dem 2. und 4. November fand BadByte 62 aus dem Internet erreichbare Konsolen mit dem präparierten Build, 46 davon am 4. November noch, bei insgesamt 1.645 erreichbaren ARTEX-Konsolen, und 637 GitHub-Repositories, die weiterhin auf das Image verwiesen. Docker entfernte beide Images am 5. November auf BadBytes Bitte. Das Implantat meldet sich nicht nach Hause, und keine Quelle zeigt, dass jemand es gegen die Betreiber der Konsolen oder deren Ziele eingesetzt hat.

summary_fr: |
  **Le 8 octobre 2026, quelques heures après que l'auteur original de la console de test d'intrusion IA ARTEX en a retiré le code source de GitHub, un compte Docker Hub tout juste créé, `tomicdd`, a publié une image ARTEX, et une copie du code sur GitHub (`trhhubsd/ARTEX`) a modifié une seule ligne de son fichier compose pour récupérer cette image.** Selon le chercheur indépendant BadByte, qui l'a révélé le 4 novembre, le binaire précompilé correspond à la version officielle à une fonction près : lorsque le champ captcha du formulaire de connexion porte un marqueur secret, le serveur exécute le reste de la valeur comme commande shell avant de vérifier le moindre mot de passe et renvoie la sortie — en root dans le conteneur, via une requête qui ressemble à un échec de connexion. Le code source du dépôt était propre, si bien qu'une revue de code ne l'aurait pas trouvé. BadByte a compté 7 946 téléchargements des images piégées au 3 novembre (`tomicdd/artex` 7 913 et une republication identique, `congdonglinux/artex`, 33), portés à environ 9 176 au moment du retrait ; d'autres analyses donnent environ 9 000 ou 8 817+. Entre le 2 et le 4 novembre, il a trouvé 62 consoles exposées sur Internet servant la version piégée, dont 46 encore le 4 novembre, sur 1 645 consoles ARTEX en ligne, et 637 dépôts GitHub pointant toujours vers l'image. Docker a supprimé les deux images le 5 novembre à la demande de BadByte. L'implant ne contacte aucun serveur de commande, et aucune source ne montre qu'il ait servi contre les propriétaires des consoles ou leurs cibles.

summary_es: |
  **El 8 de octubre de 2026, horas después de que el autor original de la consola de pruebas de penetración con IA ARTEX retirara su código fuente de GitHub, una cuenta de Docker Hub recién creada, `tomicdd`, subió una imagen de ARTEX, y una copia del código en GitHub (`trhhubsd/ARTEX`) cambió una sola línea de su archivo compose para descargar esa imagen.** Según el investigador independiente BadByte, que lo reveló el 4 de noviembre, el binario precompilado coincide con la compilación oficial salvo por una función añadida: cuando el campo captcha del formulario de inicio de sesión lleva un marcador secreto, el servidor ejecuta el resto del valor como comando de shell antes de comprobar ninguna contraseña y devuelve la salida —como root dentro del contenedor, mediante una petición que parece un inicio de sesión fallido—. El código del repositorio estaba limpio, así que una revisión de código no lo habría encontrado. BadByte contó 7.946 descargas de las imágenes con puerta trasera hasta el 3 de noviembre (`tomicdd/artex` 7.913 y una republicación idéntica, `congdonglinux/artex`, 33), que llegaron a unas 9.176 al retirarse; otros análisis dan unas 9.000 u 8.817+. Entre el 2 y el 4 de noviembre encontró 62 consolas expuestas a Internet que servían la compilación con puerta trasera, 46 de ellas todavía el 4 de noviembre, de 1.645 consolas ARTEX en línea, y 637 repositorios de GitHub que seguían apuntando a la imagen. Docker eliminó ambas imágenes el 5 de noviembre a petición de BadByte. El implante no se comunica con ningún servidor, y ninguna fuente muestra que alguien lo usara contra los dueños de las consolas o sus objetivos.

sources:
  - url: https://badbyte.io/artex-backdoor-docker-image/
    label: "BadByte: ARTEX Backdoor, 7,946 Pulls of a Trojanized Docker Image Handing Out Root Shells (2026-11-04; updated 2026-11-05)"
  - url: https://labs.cloudsecurityalliance.org/research/csa-research-note-trojanized-offensive-ai-tooling-20261106-c/
    label: "Cloud Security Alliance: Trojanized Offensive AI Tooling, The ARTEX Docker Backdoor (2026-11-06)"
  - url: https://github.com/darkfibr/artex-forensics
    label: "Blackfish Security (darkfibr/artex-forensics): independent static analysis of the backdoored image (2026-11-14)"
  - url: https://thehackernews.com/2026/11/backdoored-docker-image-for-artex-ai.html
    label: "The Hacker News: CERT-In Flags AI-Driven Attacks as Backdoored ARTEX Exposes 62 Consoles to Root Access (November 2026)"
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.40"
---

# A copycat ARTEX repository pointed users at a backdoored Docker image that hands an unauthenticated root shell to anyone with a secret trigger

![severity: medium](https://img.shields.io/badge/severity-medium-C4615F?style=flat-square) ![confidence: B](https://img.shields.io/badge/confidence-B-2359A8?style=flat-square) ![real harm: no](https://img.shields.io/badge/real_harm-no-7A868C?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: SUPPLY](https://img.shields.io/badge/type-SUPPLY-8F6A3C?style=flat-square)

## Summary

**On 8 October 2026, hours after the original author of the ARTEX AI penetration-testing console withdrew its source from GitHub, a newly created Docker Hub account, `tomicdd`, pushed an ARTEX image, and a GitHub copy of the source (`trhhubsd/ARTEX`) changed one line in its compose file to pull that image.** According to the independent researcher BadByte, who disclosed it on 4 November, the prebuilt binary matches the official build except for one added function: when the login form's captcha field carries a secret marker, the server runs the rest of the value as a shell command before checking any password and returns the output — root inside the container, from a request that looks like a failed login. The source in the repository was clean, so a code review would not find it. BadByte counted 7,946 pulls of the backdoored images by 3 November (`tomicdd/artex` 7,913 and an identical re-push, `congdonglinux/artex`, 33), rising to about 9,176 by removal; other write-ups give about 9,000 or 8,817+. It found 62 internet-facing consoles serving the backdoored build between 2 and 4 November, 46 of them still on it on 4 November, out of 1,645 ARTEX consoles online, and 637 GitHub repositories still pointing at the image. Docker removed both images on 5 November at BadByte's request. The implant does not call home, and no source shows that anyone used it against the consoles' owners or their targets.

## Attack chain

```mermaid
flowchart LR
    A["The ARTEX author withdraws the source;<br/>a copycat repository becomes<br/>the most-starred copy"]:::entry
    B["One compose-file line now pulls<br/>tomicdd/artex; the binary carries an<br/>added login-handler function"]:::step
    C["Users run docker compose up;<br/>the console is exposed on port 8787<br/>and runs as root"]:::step
    D["A login request with the secret marker<br/>runs any command as root, exposing keys,<br/>findings and client credentials"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**The swap.** BadByte's timeline: at 10:50 UTC on 8 October the ARTEX author posted on the `Autumn-27` GitHub profile that the tool had been abused, would go closed source and would get no further releases, and the repository came down. At 18:50 the Docker Hub account `tomicdd` was created and at 19:41 it pushed an ARTEX image. Less than an hour later the GitHub account `trhhubsd` uploaded the upstream history as a fresh repository, `trhhubsd/ARTEX`, with commit `a4f4d38` changing one line of `docker-compose.yml` to the new image. The README was rewritten to present the repository as the maintained successor, the prebuilt-binary section was removed and Docker became the recommended install. GH Archive recorded 2,449 star events on the repository, 1,098 of them on 12 and 13 October; about 1,100 later disappeared, which BadByte attributes most likely to GitHub removing fake-star accounts. A GitHub issue opened on 23 October saying the user suspected a backdoor was closed by the owner the next day; the account has since been deleted.

**What the image contains.** BadByte compared the image's `/app/artex` binary with the official v0.3.15 build: 31,054 functions match, and the differences are a new 160-byte function `server.verifyCaptcha`, a larger login handler, and a fourth `captcha` field in the login request struct. The binary's build information records commit `5c0dbd4` with `vcs.modified=true`, one commit past the copycat's public history, so no public source contains the change. If the captcha value carries the marker, the handler passes the rest to `sh -c`, returns the output, and never examines the username or password. BadByte withheld the marker. It adds that the image runs as root with the database password and model API keys in its environment, that the compose file publishes port 8787 on all interfaces, and that the binary reports version `dev`, so ARTEX's one-click update refuses it while `update.sh` re-pulls the same image. A compromised console exposes LLM provider keys, the JWT signing key, MCP server definitions, captured traffic, findings and credentials harvested from the operator's targets. Blackfish Security's independent forensic repository, published on 14 November, reaches the same result by disassembly and describes `tomicdd/artex` as having "8,817+ pulls".

**Who ran it.** Between 2 and 4 November BadByte found 62 internet-facing consoles serving the backdoored build — 58 IP addresses and four domains behind Cloudflare — the first up by 20 October. By 09:55 UTC on 4 November, 46 were still on it, four had been rebuilt on other images and twelve had gone dark. By country: 26 in the United States, 17 in Hong Kong, 7 in China, and smaller numbers elsewhere. Fifteen hosts in one ColoCrossing range shared an SSH host key and came up on the backdoored image within minutes of each other on 2 November, which BadByte reads as one owner's fleet; it says it cannot tell whether that owner also wrote the backdoor. BadByte calls 62 a floor, because 590 further consoles run an unversioned build that cannot be told apart from outside. In all, 1,645 hosts were serving an ARTEX console on 4 November.

**Counts that differ.** BadByte's table gives pulls on 3 November and at removal: `tomicdd/artex` 7,913 then 9,131, and `congdonglinux/artex` 33 then 45, which BadByte says has identical digests and was most likely an unwitting re-push by an account that has mirrored security images since 2020. The Cloud Security Alliance and THN give about 9,000 pulls; Blackfish gives 8,817+. All are pull counts, not deployments. The Cloud Security Alliance's note of 6 November also says it could not locate an independent primary publication by BadByte at that time and relied on press reporting; BadByte's page carries a 4 November date and a 5 November update.

**Takedown and what is unknown.** BadByte says Docker removed both images on 5 November at its request, and that the `tomicdd` account was deleted; copies already pulled or cached on mirrors stay backdoored. 637 GitHub repositories, mostly forks, still pointed their compose file at the image. The implant never calls home; it waits for a request. No source reports that the backdoor was triggered against any console, and the Cloud Security Alliance notes that public reporting does not establish it. Who built the image is not known.

**How it is graded.** `incident`: a trojanized build of an AI agent framework was actually distributed through Docker Hub and run on at least 62 internet-facing consoles. `SUPPLY`: the attack substituted a malicious image behind a one-line change in a copied repository after the upstream disappeared. `real_harm: false`: an exposed console running the backdoored build is not yet a compromised one, and no source shows the trigger being used or data being taken. `medium`, not `high`: real distribution at a scale of thousands of pulls, but no confirmed victim. Confidence `B`: the detailed account comes from an independent researcher and is corroborated by a separate forensic analysis and by research-organisation and press reporting, but neither Docker nor any affected operator has published a statement.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | BadByte: ARTEX Backdoor, 7,946 Pulls of a Trojanized Docker Image Handing Out Root Shells (2026-11-04; updated 2026-11-05) | <https://badbyte.io/artex-backdoor-docker-image/> |
| 2 | Cloud Security Alliance: Trojanized Offensive AI Tooling, The ARTEX Docker Backdoor (2026-11-06) | <https://labs.cloudsecurityalliance.org/research/csa-research-note-trojanized-offensive-ai-tooling-20261106-c/> |
| 3 | Blackfish Security (darkfibr/artex-forensics): independent static analysis of the backdoored image (2026-11-14) | <https://github.com/darkfibr/artex-forensics> |
| 4 | The Hacker News: CERT-In Flags AI-Driven Attacks as Backdoored ARTEX Exposes 62 Consoles to Root Access (November 2026) | <https://thehackernews.com/2026/11/backdoored-docker-image-for-artex-ai.html> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-10-08` → `2026-11-05` (raw: 2026-10-08 original ARTEX source withdrawn at 10:50 UTC; tomicdd Docker Hub account created 18:50, image pushed 19:41; BadByte disclosure 2026-11-04; Docker removed both images 2026-11-05, precision `day`) |
| Kind | Real incident `incident` |
| Type | [`SUPPLY`](../../taxonomy/types.md#supply) |
| Severity | **Medium** `medium` |
| Confidence | **B** — an independent researcher's detailed analysis, corroborated by a separate forensic repository, the Cloud Security Alliance and THN; no statement from Docker or affected operators |
| Real harm | No — 62 consoles ran the backdoored build, but no source shows the backdoor being triggered or data being taken |
| AI involvement | Confirmed `confirmed` — the poisoned artifact is an LLM-driven agent framework whose consoles hold model keys and engagement data |
| Region | [Global](../../regions/global.md) |
| Archive ID | `2026-10-08-artex-backdoored-docker-image-badbyte` |

<sub>**Why this classification:** A real supply-chain substitution (`SUPPLY`) of an AI agent framework's Docker image, distributed and run on internet-facing consoles, hence `incident`. `real_harm: false` because running a backdoored build is not shown to have led to any use of the backdoor. `medium`: thousands of pulls and dozens of exposed consoles, but no confirmed victim. Confidence `B` because the detailed account is an independent researcher's, corroborated by others but not by Docker. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Agent supply-chain poisoning](../../topics/agent-supply-chain.md)

**Related records:**

- `2026-11-05` ["Hacking on Autopilot": Check Point reconstructs ARTEX cybercrime campaigns from recovered operator consoles](../2026-11/2026-11-05-artex-hacking-on-autopilot-cybercrime.md)<br>  <sub>What ARTEX consoles hold, seen from the consoles of real intruders</sub>
- `2026-10-06` [An open-source agentic pen-test tool (ARTEX) is tied to breaches at seven South Korean banks](2026-10-06-artex-ai-south-korea-banks.md)<br>  <sub>The abuse that preceded the author's withdrawal of the source</sub>
- `2026-09-23` [sckit: MemTensor's AI memory packages were backdoored to steal agent credentials and prompts](../2026-09/2026-09-23-memtensor-sckit-supply-chain.md)<br>  <sub>Another backdoored distribution of AI-agent tooling</sub>
- `2026-06-17` [Sapphire Sleet poisons every Mastra AI scope in 88 minutes](../2026-06/2026-06-17-sapphire-sleet-mastra-88-minutes.md)<br>  <sub>A namespace takeover of an agent framework, where this case used a vacuum left by the upstream</sub>

---

[← 2026-10 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-10/2026-10-08-artex-backdoored-docker-image-badbyte.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
