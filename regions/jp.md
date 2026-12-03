# Region · Japan 🇯🇵

![records](https://img.shields.io/badge/records-4-48545A?style=flat-square) ![code](https://img.shields.io/badge/region-JP-B08528?style=flat-square)

> Body adapted from the archive's original research report. The archive's `region` field only marks **where an event actually landed**; cross-border vendor disclosures are always recorded as `GLOBAL` rather than assigned to the vendor's home country, which would heavily over-represent the United States.

**The country with the highest-quality disclosure found in this scan.**

| Category | Representative events | Sources |
|---|---|---|
| Government mechanisms | IPA's *AI Security Bulletin*, six issues so far (**every item carries a primary-source link**; from the 2026-08 issue it adds a fourth "AI safety" perspective and grew from 4 to 58 pages); the Cabinet Secretariat's **Project YATA-Shield** (2026-05-18) | [IPA](https://www.ipa.go.jp/digital/ai/security/ai-security-bulletin.html) · [NISC](https://www.cyber.go.jp/news/list/index.html) |
| Policy background | the *Cybersecurity Strategy* (2025-12-23) setting out three perspectives; the *Guide to Evaluation Perspectives on AI Safety, v1.20* (2026-07-07) | [IPA](https://www.ipa.go.jp/digital/ai/security/ai-security-bulletin.html) |
| Domestic incidents | **2026-09-03** an AI voice clone impersonated a company president and stole **¥4.5bn** (spoofed caller ID); **2026-09-04** RIZAP-related: an employee entered business data into an unapproved generative AI service, exposing **726 people's** names, dates of birth and **health conditions** (incident on 2026-08-20) | [Yasashii Cybersecurity](https://yasashii-cybersecurity.com/ai-three-incidents-2026-09/) |
| Targeted | Hexstrike actors attacked **a Japanese technology company** and an East Asian security platform | [GTIG](https://cloud.google.com/blog/ja/topics/threat-intelligence/ai-vulnerability-exploitation-initial-access) |
| International cooperation | OpenAI opened adoption talks with the Japanese government over **GPT-5.5-Cyber** (2026-05-21, Yomiuri Shimbun, reporting performance comparable to Claude Mythos); the US Department of Defense adopted Mythos | [Yomiuri Shimbun](https://www.yomiuri.co.jp/economy/20260521-GYT1T00240/) · [Reuters](https://jp.reuters.com/markets/global-markets/GEXVNECE4FPJFIHZ37XWOBL6GA-2026-05-13/) |
| Key judgement | one of six trends in the executive summary of IPA's 2026-08 issue: **the "deviant AI agent" is a new type of threat actor** | [IPA](https://www.ipa.go.jp/digital/ai/security/ai-security-bulletin.html) |

<!-- BEGIN:incidents -->
## All records (5)

| Date | Record | Type | Severity | Confidence | Real harm |
|---|---|---|---|---|---|
| `2026-09-01` | [JPCERT/CC and GMO Cybersecurity tie Japan's run of web-service breaches to AI agents, including ARTEX](../incidents/2026-09/2026-09-01-japan-serial-breaches-ai-agents-artex.md) | `WEAPON` `EXFIL` | **High** | A | ✅ |
| `2026-09-02` | [Unit 42: AI agents compress two weeks of intrusion work into 10 hours](../incidents/2026-09/2026-09-02-unit-agent-liang-ru-qin.md) | `WEAPON` | Info | A | · |
| `2026-09-03` | [Japan: AI voice clone impersonates a CEO, ¥4.5bn lost](../incidents/2026-09/2026-09-03-yu-yin-ke-long-mao.md) | `OTHER` | **High** | A | ✅ |
| `2026-09-04` | [Japan: shadow AI exposes health data on 726 people](../incidents/2026-09/2026-09-04-ying-zi-zhi-ren-jian.md) | `OTHER` | **High** | A | ✅ |
| `2026-09-07` | [Japan's IPA publishes the August 2026 AI Security Bulletin](../incidents/2026-09/2026-09-07-ipa-fa-bu-duan-xin.md) | `GOV` | Info | A | · |
<!-- END:incidents -->

---

[← All regions](README.md) · [Archive index](../README.md)
