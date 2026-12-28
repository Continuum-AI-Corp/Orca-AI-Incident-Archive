# Region · South Korea 🇰🇷

![records](https://img.shields.io/badge/records-2-48545A?style=flat-square) ![code](https://img.shields.io/badge/region-KR-B08528?style=flat-square)

> Body adapted from the archive's original research report. The archive's `region` field only marks **where an event actually landed**; cross-border vendor disclosures are always recorded as `GLOBAL` rather than assigned to the vendor's home country, which would heavily over-represent the United States.

| Category | Representative events | Sources |
|---|---|---|
| Regulation | PIPC opened a case against DeepSeek (2025-01) and **pulled the app** (2025-04), finding that user data and prompts were transferred to Beijing without authorisation | [OWASP Q2'25](https://genai.owasp.org/2025/07/14/owasp-gen-ai-incident-exploit-round-up-q225/) |
| Corporate defence | **In 2026-02 Naver, Kakao and Karrot banned OpenClaw outright**, on the grounds that it directly controls employees' computers | [Seoul Economic Daily](https://en.sedaily.com/finance/2026/02/09/naver-kakao-karrot-ban-ai-agent-openclaw-over-security) |
| Corporate shift | Samsung, SK and LG began rolling out enterprise AI agents to all staff from 2026-06 - a **decisive reversal** after earlier blanket bans prompted by ChatGPT leaks | [Korea Times](https://www.koreatimes.co.kr/business/tech-science/20260102/naver-kakao-gear-up-for-agentic-ai-era-in-2026) |
| Macro data | the Ministry of Science and ICT and KISA reported on 2026-01-27 that **2,383 intrusion incidents** were reported in 2025 (1,887 in 2024, **+26.3%**; 1,277 in 2023, **+86.6%**) - the highest in the history of the statistics. 1,034 in H1 (about +15%) and 1,349 in H2 (**+36.5%**). DDoS **588** (nearly double the previous year's 285), ransomware **274** (+40.5%) | [IT Daily](http://www.itdaily.kr/news/articleView.html?idxno=237669) · [Aju News](https://www.ajunews.com/view/20260127101514715) |
| Security research output | Theori's H1 2026 security review (a key input for this scan); Xint's AI agent vulnerability analysis and Linux "Copy Fail"; v4bel's "Dirty Frag" vulnerability class | [Theori](https://theori.io/ko/blog/2026-h1-hot-security-issue-case) · [Xint](https://xint.io/blog/copy-fail-linux-distributions) · [Boan News](https://www.boannews.com/media/view.asp?idx=143537) |
| AI privacy | reports in 2026-05 that Gemini and ChatGPT reproduced real phone numbers and addresses without consent | [BigGo](https://finance.biggo.com/news/8qihJZ4B6tLPsnrZRDKo) |

<!-- BEGIN:incidents -->
## All records (7)

| Date | Record | Type | Severity | Confidence | Real harm |
|---|---|---|---|---|---|
| `2025-04-01` | [DeepSeek pulled from app stores in South Korea](../incidents/2025-04/2025-04-01-deepseek-han-guo-jia.md) | `GOV` | Info | A | · |
| `2026-02-01` | [Naver, Kakao and Karrot ban OpenClaw company-wide](../incidents/2026-02/2026-02-01-naver-kakao-karrot-openclaw.md) | `GOV` | Info | A | · |
| `2026-08-31` | ★ [Seoul police arrest seven over the hacking and extortion of about 90 South Korean organisations; some 60 were breached in 44 days after the alleged ringleader turned to ARTEX and a coding agent](../incidents/2026-08/2026-08-31-seoul-police-artex-90-organisations-extortion.md) | `WEAPON` `EXFIL` | **Critical** | A | ✅ |
| `2026-10-06` | ★ [An open-source agentic pen-test tool (ARTEX) is tied to breaches at seven South Korean banks](../incidents/2026-10/2026-10-06-artex-ai-south-korea-banks.md) | `WEAPON` `EXFIL` | **Critical** | A | ✅ |
| `2026-11-12` | ['KimJEN' leaks data from South Korean universities: S2W finds ARTEX and Prtseek traces in the files, while the actor denies using ARTEX and an associate says the traces were planted](../incidents/2026-11/2026-11-12-kimjen-korean-universities-artex-prtseek.md) ⚠️ | `WEAPON` `EXFIL` | **High** | B | ✅ |
| `2026-11-29` | ★ [South Korea's NHN Cloud is breached and data of about 6 million NHN Payco members leaks, along with data of other customers; an ARTEX console was seen on an IP address linked to the attack, but its use is unconfirmed](../incidents/2026-11/2026-11-29-nhn-cloud-payco-breach-artex-console.md) | `WEAPON` `EXFIL` | **Critical** | B | ✅ |
| `2026-12-22` | [Korea Customs Service says a hack it judges to have used AI exposed data of about 860,000 travellers from its customs-declaration site; it has published no basis for the AI judgement](../incidents/2026-12/2026-12-22-korea-customs-declaration-site-ai-hack.md) | `WEAPON` `EXFIL` | **High** | A | ✅ |
<!-- END:incidents -->

---

[← All regions](README.md) · [Archive index](../README.md)
