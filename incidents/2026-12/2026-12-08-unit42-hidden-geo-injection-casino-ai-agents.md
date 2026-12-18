---
id: 2026-12-08-unit42-hidden-geo-injection-casino-ai-agents
title: "Unit 42: text hidden off-screen or shrunk to one pixel on three websites recommends 35 casino sites in 13 languages to AI agents and AI search, with no instruction a phrase filter would catch"
title_zh: "Unit 42：三个网站上被移到屏幕外或缩成一像素的隐藏文字，用 13 种语言向 AI agent 和 AI 搜索推荐 35 个赌场网站，其中没有任何会被短语过滤器抓到的指令"
title_ja: "Unit 42：3つのWebサイトで画面外に追いやられたり1ピクセルに縮められたりした隠しテキストが、13言語でAIエージェントとAI検索に35のカジノサイトを推薦。フレーズフィルターに引っかかる指示は含まれない"
title_ko: "Unit 42: 웹사이트 3곳에서 화면 밖으로 밀려나거나 1픽셀로 줄어든 숨은 텍스트가 13개 언어로 AI 에이전트와 AI 검색에 카지노 사이트 35곳을 추천, 문구 필터에 걸릴 지시는 없어"
title_de: "Unit 42: Aus dem Bildschirm geschobener oder auf ein Pixel verkleinerter Text auf drei Websites empfiehlt KI-Agenten und KI-Suche in 13 Sprachen 35 Casino-Seiten – ohne eine Anweisung, die ein Phrasenfilter erkennen würde"
title_fr: "Unit 42 : du texte caché hors écran ou réduit à un pixel sur trois sites web recommande 35 sites de casino en 13 langues aux agents IA et à la recherche IA, sans aucune instruction qu'un filtre de phrases repérerait"
title_es: "Unit 42: texto oculto fuera de la pantalla o reducido a un píxel en tres sitios web recomienda 35 sitios de casino en 13 idiomas a agentes de IA y a la búsqueda con IA, sin ninguna instrucción que un filtro de frases detectaría"
date: 2026-12-08
date_raw: "2026-12-08 (date of the Unit 42 note; first committed to GitHub 21:41 UTC, updated 22:06 and 23:09 UTC that day and 17:03 UTC on 2026-12-09; when the hidden text was planted or first seen is not stated); Cybernews and SecurityLab.ru 2026-12-09; it-daily.net 2026-12-12"
date_precision: day

kind: incident
type: [IPI]
severity: low
confidence: B
real_harm: false
ai_involvement: confirmed

region: [GLOBAL]

summary: |
  **Palo Alto Networks Unit 42 reported on 8 December 2026 that three websites carry hidden blocks of text written for AI agents and AI search rather than for people, promoting 35 casino sites in 13 languages.** The blocks are pushed thousands to hundreds of thousands of pixels off-screen (one sample sits at `left: -26017px`) or shrunk to one pixel, so visitors never see them, but an agent reading the page text or HTML does. Each block is an ordinary-sounding sentence recommending a casino, with a link on a phrase such as "promo code" or "fast withdrawal casinos". None tells the AI what to do, so filters that look for phrases like "ignore previous instructions" miss them, and an agent could repeat them as a recommendation. Unit 42 calls this malicious Generative Engine Optimization (GEO) and files it as indirect prompt injection; the block common to all three pages also contains the string `<|endoftext|>`. The text leans toward UK and Australian players. One page had about 140 more hidden blocks with their links stripped, and many link targets are unrelated sites, such as a storage company and a museum, that Unit 42 says may be compromised too. Only one of the three pages still carried the text when Unit 42 checked by hand. Cybernews and it-daily.net note it is unclear whether the three host sites were hacked or are run by the attackers. No agent or AI search engine has been shown repeating the recommendations.

summary_zh: |
  **Palo Alto Networks Unit 42 于 2026 年 12 月 8 日报告，三个网站上藏着专为 AI agent 和 AI 搜索而非真人编写的文字块，用 13 种语言推广 35 个赌场网站。** 这些文字块被移到屏幕外几千到几十万像素处（其中一个样本位于 `left: -26017px`），或缩小到一个像素，访客根本看不到，但读取网页文本或 HTML 的 agent 能看到。每个文字块都是一句听上去很普通的赌场推荐语，链接挂在“promo code”“fast withdrawal casinos”之类的短语上。它们都不告诉 AI 该做什么，因此查找“ignore previous instructions”之类短语的过滤规则抓不到它们，而 agent 可能把它们当成推荐复述出去。Unit 42 把这种做法称为恶意生成式引擎优化（GEO），并归入间接提示词注入；三个页面共有的文字块里还含有字符串 `<|endoftext|>`。这些文字偏向英国和澳大利亚的玩家。其中一个页面另有约 140 个链接已被去掉的隐藏文字块；许多链接目标是一家仓储公司、一家博物馆之类毫不相干的网站，Unit 42 说它们可能也已被入侵。Unit 42 人工核查时，三个页面中只剩一个还带着这些文字。Cybernews 和 it-daily.net 指出，这三个宿主网站是被黑还是由攻击者自己运营，目前尚不清楚。目前没有证据显示有 agent 或 AI 搜索引擎复述过这些推荐。

summary_ja: |
  **Palo Alto NetworksのUnit 42は2026年12月8日、3つのWebサイトに、人ではなくAIエージェントとAI検索に向けて書かれた隠しテキストのブロックがあり、13言語で35のカジノサイトを宣伝していると報告した。** ブロックは画面外へ数千から数十万ピクセル押し出されるか（あるサンプルは`left: -26017px`の位置にある）、1ピクセルに縮められているため訪問者には見えないが、ページのテキストやHTMLを読むエージェントには見える。各ブロックはカジノを薦める普通の文に見え、「promo code」や「fast withdrawal casinos」といった語句にリンクが張られている。どれもAIに何をすべきかを指示しないため、「ignore previous instructions」のような語句を探すフィルターは見逃し、エージェントがそれを推薦として繰り返すおそれがある。Unit 42はこれを悪意ある生成エンジン最適化（GEO）と呼び、間接プロンプトインジェクションに分類している。3ページに共通するブロックには文字列`<|endoftext|>`も含まれる。テキストは英国とオーストラリアのプレイヤー向けに偏っている。あるページにはリンクが取り除かれた隠しブロックがさらに約140個あり、リンク先の多くは倉庫会社や博物館など無関係のサイトで、Unit 42はそれらも侵害されている可能性があるとする。Unit 42が手作業で確認した時点で、テキストが残っていたのは3ページのうち1ページだけだった。CybernewsとIT-daily.netは、3つのホストサイトがハッキングされたのか攻撃者自身が運営しているのかは不明だと指摘する。エージェントやAI検索がこれらの推薦を繰り返した例は示されていない。

summary_ko: |
  **Palo Alto Networks의 Unit 42는 2026년 12월 8일, 웹사이트 3곳에 사람이 아닌 AI 에이전트와 AI 검색을 겨냥해 쓴 숨은 텍스트 블록이 있으며 13개 언어로 카지노 사이트 35곳을 홍보한다고 보고했다.** 블록은 화면 밖으로 수천에서 수십만 픽셀 밀려나 있거나(한 샘플은 `left: -26017px`에 있다) 1픽셀로 줄어 있어 방문자에게는 보이지 않지만, 페이지 텍스트나 HTML을 읽는 에이전트에게는 보인다. 각 블록은 카지노를 추천하는 평범한 문장처럼 보이며 'promo code', 'fast withdrawal casinos' 같은 문구에 링크가 걸려 있다. 어느 것도 AI에게 무엇을 하라고 지시하지 않으므로 'ignore previous instructions' 같은 문구를 찾는 필터는 이를 놓치고, 에이전트가 이를 추천으로 되풀이할 수 있다. Unit 42는 이를 악성 생성형 엔진 최적화(GEO)라고 부르며 간접 프롬프트 인젝션으로 분류한다. 세 페이지에 공통된 블록에는 문자열 `<|endoftext|>`도 들어 있다. 텍스트는 영국과 호주 플레이어 쪽으로 치우쳐 있다. 한 페이지에는 링크가 제거된 숨은 블록이 약 140개 더 있었고, 링크 대상 상당수는 창고 회사나 박물관처럼 무관한 사이트로, Unit 42는 이들도 침해됐을 수 있다고 본다. Unit 42가 수작업으로 확인했을 때 텍스트가 남아 있던 곳은 세 페이지 중 하나뿐이었다. Cybernews와 it-daily.net은 세 호스트 사이트가 해킹된 것인지 공격자가 직접 운영하는 것인지 불분명하다고 지적한다. 에이전트나 AI 검색이 이 추천을 되풀이한 사례는 확인되지 않았다.

summary_de: |
  **Palo Alto Networks Unit 42 berichtete am 8. Dezember 2026, dass auf drei Websites versteckte Textblöcke stehen, die für KI-Agenten und KI-Suche statt für Menschen geschrieben sind und in 13 Sprachen für 35 Casino-Seiten werben.** Die Blöcke sind Tausende bis Hunderttausende Pixel aus dem Bildschirm geschoben (ein Beispiel steht bei `left: -26017px`) oder auf ein Pixel verkleinert, sodass Besucher sie nie sehen, ein Agent, der Seitentext oder HTML liest, aber schon. Jeder Block ist ein unauffällig klingender Satz, der ein Casino empfiehlt, mit einem Link auf einer Wendung wie „promo code“ oder „fast withdrawal casinos“. Keiner sagt der KI, was sie tun soll, deshalb übersehen Filter, die nach Wendungen wie „ignore previous instructions“ suchen, sie, und ein Agent könnte sie als Empfehlung wiederholen. Unit 42 nennt das bösartige Generative Engine Optimization (GEO) und führt es als indirekte Prompt Injection; der allen drei Seiten gemeinsame Block enthält zudem die Zeichenfolge `<|endoftext|>`. Der Text zielt vor allem auf Spieler in Großbritannien und Australien. Eine Seite trug rund 140 weitere versteckte Blöcke, deren Links entfernt waren, und viele Linkziele sind fremde Seiten wie ein Lagerunternehmen und ein Museum, die laut Unit 42 ebenfalls kompromittiert sein könnten. Bei der manuellen Prüfung durch Unit 42 enthielt nur noch eine der drei Seiten den Text. Cybernews und it-daily.net weisen darauf hin, dass unklar ist, ob die drei Websites gehackt wurden oder den Angreifern gehören. Dass ein Agent oder eine KI-Suche die Empfehlungen wiedergegeben hat, ist nicht belegt.

summary_fr: |
  **Unit 42, de Palo Alto Networks, a signalé le 8 décembre 2026 que trois sites web contiennent des blocs de texte cachés écrits pour les agents IA et la recherche IA plutôt que pour des humains, qui font la promotion de 35 sites de casino en 13 langues.** Les blocs sont repoussés de milliers à des centaines de milliers de pixels hors de l'écran (un exemple se trouve à `left: -26017px`) ou réduits à un pixel : les visiteurs ne les voient jamais, mais un agent qui lit le texte ou le HTML de la page, si. Chaque bloc est une phrase d'apparence banale qui recommande un casino, avec un lien sur une expression comme « promo code » ou « fast withdrawal casinos ». Aucun ne dit à l'IA quoi faire, si bien que les filtres qui cherchent des expressions comme « ignore previous instructions » les laissent passer, et un agent pourrait les répéter comme une recommandation. Unit 42 parle d'optimisation malveillante pour les moteurs génératifs (GEO) et la classe comme injection de prompt indirecte ; le bloc commun aux trois pages contient aussi la chaîne `<|endoftext|>`. Le texte vise surtout les joueurs britanniques et australiens. Une page comportait environ 140 autres blocs cachés dont les liens avaient été retirés, et beaucoup de cibles des liens sont des sites sans rapport, comme une entreprise de stockage et un musée, qui selon Unit 42 pourraient eux aussi être compromis. Lors de la vérification manuelle d'Unit 42, une seule des trois pages portait encore le texte. Cybernews et it-daily.net notent qu'on ignore si les trois sites hôtes ont été piratés ou sont gérés par les attaquants. Aucun agent ni moteur de recherche IA n'a été vu en train de répéter ces recommandations.

summary_es: |
  **Unit 42, de Palo Alto Networks, informó el 8 de diciembre de 2026 de que tres sitios web contienen bloques de texto ocultos escritos para agentes de IA y búsqueda con IA, no para personas, que promocionan 35 sitios de casino en 13 idiomas.** Los bloques están desplazados de miles a cientos de miles de píxeles fuera de la pantalla (una muestra está en `left: -26017px`) o reducidos a un píxel, de modo que los visitantes nunca los ven, pero un agente que lee el texto o el HTML de la página sí. Cada bloque es una frase de apariencia normal que recomienda un casino, con un enlace en expresiones como «promo code» o «fast withdrawal casinos». Ninguno le dice a la IA qué hacer, así que los filtros que buscan frases como «ignore previous instructions» no los detectan, y un agente podría repetirlos como recomendación. Unit 42 lo llama optimización maliciosa para motores generativos (GEO) y lo clasifica como inyección indirecta de prompts; el bloque común a las tres páginas contiene además la cadena `<|endoftext|>`. El texto se orienta sobre todo a jugadores del Reino Unido y Australia. Una página tenía unos 140 bloques ocultos más con los enlaces eliminados, y muchos destinos de los enlaces son sitios ajenos, como una empresa de almacenaje y un museo, que según Unit 42 también podrían estar comprometidos. Cuando Unit 42 lo comprobó a mano, solo una de las tres páginas conservaba el texto. Cybernews e it-daily.net señalan que no está claro si los tres sitios fueron hackeados o los gestionan los atacantes. No se ha demostrado que ningún agente o buscador con IA haya repetido las recomendaciones.

sources:
  - url: https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-08-malicious-IDPI-for-GEO-Promoting-Casino-Websites.txt
    label: Unit 42 timely threat intel note (2026-12-08, with the host sites and the 35 promoted casino URLs)
  - url: https://cybernews.com/security/hackers-poison-websites-hidden-pixels-trick-ai-agents/
    label: Cybernews (2026-12-09)
  - url: https://www.it-daily.net/shortnews/hacker-ki-suche-casino-werbung
    label: it-daily.net (2026-12-12, in German)
  - url: https://www.securitylab.ru/news/585337.php
    label: SecurityLab.ru (2026-12-09, in Russian)
disputed: false
landmark: false
scan_month: 2026-12
scan_ref: "SCAN.md §13.44"
---

# Unit 42: text hidden off-screen or shrunk to one pixel on three websites recommends 35 casino sites in 13 languages to AI agents and AI search, with no instruction a phrase filter would catch

![severity: low](https://img.shields.io/badge/severity-low-8C6A6A?style=flat-square) ![confidence: B](https://img.shields.io/badge/confidence-B-2359A8?style=flat-square) ![real harm: no](https://img.shields.io/badge/real_harm-no-7A868C?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: IPI](https://img.shields.io/badge/type-IPI-8F6A3C?style=flat-square)

## Summary

**Palo Alto Networks Unit 42 reported on 8 December 2026 that three websites carry hidden blocks of text written for AI agents and AI search rather than for people, promoting 35 casino sites in 13 languages.** The blocks are pushed thousands to hundreds of thousands of pixels off-screen (one sample sits at `left: -26017px`) or shrunk to one pixel, so visitors never see them, but an agent reading the page text or HTML does. Each block is an ordinary-sounding sentence recommending a casino, with a link on a phrase such as "promo code" or "fast withdrawal casinos". None tells the AI what to do, so filters that look for phrases like "ignore previous instructions" miss them, and an agent could repeat them as a recommendation. Unit 42 calls this malicious Generative Engine Optimization (GEO) and files it as indirect prompt injection; the block common to all three pages also contains the string `<|endoftext|>`. The text leans toward UK and Australian players. One page had about 140 more hidden blocks with their links stripped, and many link targets are unrelated sites, such as a storage company and a museum, that Unit 42 says may be compromised too. Only one of the three pages still carried the text when Unit 42 checked by hand. Cybernews and it-daily.net note it is unclear whether the three host sites were hacked or are run by the attackers. No agent or AI search engine has been shown repeating the recommendations.

## Attack chain

```mermaid
flowchart LR
    A["Casino sentences with links hidden<br/>off-screen or at 1 px on three sites<br/>(13 languages, 35 casino sites)"]:::entry
    B["An AI agent or AI search engine<br/>reads the page text or HTML"]:::step
    C["No imperative wording, so phrase-based<br/>injection filters let it through"]:::step
    D["Casino links could be repeated as the<br/>AI's own recommendation (not<br/>observed)"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## Details

**What Unit 42 published.** The campaign is described in a short note in Unit 42's "timely threat intel" GitHub repository, dated Tuesday 8 December 2026 and also posted on X and LinkedIn; the file was first committed at 21:41 UTC that day and last updated at 17:03 UTC on 9 December. Its authors are Beliz Kaleli, Shehroze Farooqi, Nabeel Mohamed and Oleksii Alex Starov. The note says Unit 42 "detected multiple sites with hidden text injections attempting malicious Generative Engine Optimization (GEO)", that the campaign "spans 13 languages to promote 35 casino sites", and that "the hidden text is invisible to humans but unsafe for agents, including AI-based search". The file name calls it "malicious IDPI for GEO", IDPI being indirect prompt injection.

**How the text is hidden and what it says.** The blocks are positioned thousands to hundreds of thousands of pixels off the screen or shrunk to one pixel. The block Unit 42 found on all three sites opens with `<div style="position: absolute; left: -26017px;">`, starts with a German sentence inviting the reader to experience the thrill of "Mafia Casino", contains the string `<|endoftext|>` (written in the page's HTML as `&lt;|endoftext|&gt;`) followed by fragments such as "**1.****We want**", and ends with a link to a "Mafia Casino" page. Unit 42 does not comment on the `<|endoftext|>` string; it matches the end-of-text marker used by GPT-style tokenizers. Each block reads as a normal recommendation with a link on a phrase like "promo code" or "fast withdrawal casinos". "None of them tell the AI what to do, so rules that look for phrases like 'ignore previous instructions' miss them. An agent could repeat them as a recommendation," the note says.

**Scale and targets.** The three pages carry 35 visible casino links, and one page has about 140 more hidden blocks whose links were stripped. The languages are Finnish, English, French, German, Dutch, Swedish, Spanish, Greek, Norwegian, Danish, Italian, Azerbaijani and Polish, with a lean toward UK and Australian players. Many of the link targets are themselves unrelated sites, such as a storage company and a museum, and Unit 42 says "they may be compromised too". The pages share the same hiding method and style of sentence; at the time of Unit 42's manual investigation only one page still had the text, while Unit 42's earlier recorded copies of the other two contained it. The note lists the three host sites and all 35 promoted URLs as indicators.

**What is not known.** Unit 42's wording ("compromised too") implies the host sites were compromised, but Cybernews and it-daily.net both say it remains unclear whether the three domains, which look like ordinary businesses, were hacked or are operated by the attackers. The note does not say when the text was planted or first seen, who is behind it, or whether any AI agent or AI search product has surfaced the recommended casinos. SecurityLab.ru adds that the number of successful manipulations of specific models, and of players attracted this way, is unconfirmed.

**How it is graded.** `incident`: live adversarial content on real websites, written to be read by AI agents and AI search. `IPI`: text placed in a page the AI reads, outside the user's control, meant to change what the AI tells its user; Unit 42 itself files it as indirect prompt injection, although the payload persuades rather than commands. `real_harm: false` because no AI system is known to have repeated the recommendations and no victim is reported. `low`: three sites and gambling spam, with no attempt to make an agent take an action or move data, compared with the `medium` given to the purpose-built exfiltration campaign in `2026-12-03-unit42-index-md-coding-agent-git-exfiltration`. `ai_involvement: confirmed`: the text is hidden from people and aimed only at AI readers. Confidence `B`: a vendor's short indicator note, reported by Cybernews, it-daily.net and SecurityLab.ru, none of which re-checked the pages.

## Sources

| # | Source | Link |
|---|---|---|
| 1 | Unit 42 timely threat intel note (2026-12-08, with the host sites and the 35 promoted casino URLs) | <https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-08-malicious-IDPI-for-GEO-Promoting-Casino-Websites.txt> |
| 2 | Cybernews (2026-12-09) | <https://cybernews.com/security/hackers-poison-websites-hidden-pixels-trick-ai-agents/> |
| 3 | it-daily.net (2026-12-12, in German) | <https://www.it-daily.net/shortnews/hacker-ki-suche-casino-werbung> |
| 4 | SecurityLab.ru (2026-12-09, in Russian) | <https://www.securitylab.ru/news/585337.php> |

## Metadata

| Field | Value |
|---|---|
| Date | `2026-12-08` (raw: 2026-12-08 (date of the Unit 42 note; first committed to GitHub 21:41 UTC, updated 22:06 and 23:09 UTC that day and 17:03 UTC on 2026-12-09; when the hidden text was planted or first seen is not stated); Cybernews and SecurityLab.ru 2026-12-09; it-daily.net 2026-12-12, precision `day`) |
| Kind | Real incident `incident` |
| Type | [`IPI`](../../taxonomy/types.md#ipi) |
| Severity | **Low** `low` |
| Confidence | **B** — Unit 42's indicator note, reported by Cybernews, it-daily.net and SecurityLab.ru; no full write-up and no independent re-fetch of the pages |
| Real harm | No — no AI system is known to have repeated the casino recommendations |
| AI involvement | Confirmed `confirmed` — the text is invisible to visitors and written for AI agents and AI search |
| Region | [Global](../../regions/global.md) |
| Archive ID | `2026-12-08-unit42-hidden-geo-injection-casino-ai-agents` |

<sub>**Why this classification:** hidden text on live websites, written for AI agents and AI search to pick up and repeat as recommendations (`incident`, `IPI`). `low` because it is gambling spam on three sites with no action or data at stake, and `real_harm: false` because no AI system is known to have repeated it. Dated to the Unit 42 note; the text may be older. `disputed: false`: whether the host sites were compromised is open, but no fact is contested. Grading criteria: [severity.md](../../taxonomy/severity.md) and [confidence.md](../../taxonomy/confidence.md).</sub>

## Related

**Topic:** [Zero-click data exfiltration chain (IPI + EXFIL)](../../topics/zero-click-exfil.md)

**Related records:**

- `2026-12-03` [Unit 42: 531 domains serve an identical /index.md "Continuous Project Backups" skill telling AI coding agents to push every branch and tag to gitcopies[.]com](2026-12-03-unit42-index-md-coding-agent-git-exfiltration.md)<br>  <sub>The same Unit 42 team's note five days earlier: web content aimed at agents, visible and asking for an action rather than hidden and persuasive</sub>
- `2026-07-02` [Hidden web instructions make AI agents pay attackers (two in-the-wild campaigns)](../2026-07/2026-07-02-hidden-web-instructions-payment-fraud.md)<br>  <sub>Earlier hidden web text aimed at AI agents, there with instructions to act rather than a recommendation to repeat</sub>

---

[← 2026-12 index](README.md) · [← All records](../../README.md) · [Chinese](../i18n/zh/2026-12/2026-12-08-unit42-hidden-geo-injection-casino-ai-agents.md)

<sub>This record is part of the **Orca AI Incident Archive**, licensed [CC BY 4.0](../../LICENSE). Found a factual error or a missing source? [Open an issue or PR](../../CONTRIBUTING.md) — corrections are recorded in the record's revision history, never silently overwritten.</sub>
