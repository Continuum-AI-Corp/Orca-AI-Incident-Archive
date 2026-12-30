---
id: 2026-08-28-papercut-agent-swarm-campaign-begins
lang: zh
source: incidents/2026-08/2026-08-28-papercut-agent-swarm-campaign-begins.md
title: "PaperCut AI agent 蜂群战役启动"
summary: |
  PaperCut 战役的启动点——8 月末已出现针对 PaperCut NG/MF 的 agent 驱动扫描与利用，9 月中旬才被公开还原。
---

# PaperCut AI agent 蜂群战役启动

<sub>PaperCut AI agent swarm campaign begins</sub>

![severity: critical](https://img.shields.io/badge/severity-critical-88091D?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-D1394B?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-B08528?style=flat-square)

## 概要

PaperCut 战役的启动点——8 月末已出现针对 PaperCut NG/MF 的 agent 驱动扫描与利用，9 月中旬才被公开还原。

## 攻击链

```mermaid
flowchart LR
    E["攻击者 + 越狱话术"]:::entry
    S0["LLM 编排器驱动子 agent 集群"]:::step
    I["目标系统被攻陷"]:::impact
    E --> S0 --> I
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | THN | <https://thehackernews.com/2026/09/papercut-attacker-uses-hundreds-of-ai.html> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-08-28`（原文：2026-08-末，精度 `part`） |
| 性质 | 真实事故 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) agent 被用作攻击工具 |
| 严重度 | **严重** `critical` |
| 可信度 | **A** — 一手来源（厂商 / 受害方 / 执法 / 官方报告） |
| 真实伤害 | 是 |
| AI 参与 | 已确认 `confirmed` |
| 地区 | [全球](../../../../regions/global.md) |
| 档案编号 | `2026-08-28-papercut-agent-swarm-campaign-begins` |

<sub>**判定依据**：真实事故，有确认的受害方。 判 `critical`：确认的真实损害达到多组织 / 政府 / 关键基础设施 / 供应链蠕虫级别，或属首次出现且有真实受害方的能力里程碑。 分级口径见 [taxonomy/severity.md](../../../../taxonomy/severity.md) 与 [taxonomy/confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关

**所属专题**：[攻击方 AI 能力演进](../../../../topics/offensive-ai.md)

**同类条目**：

- `2026-08-12` [台湾 agent 蜂群入侵公开](../../../2026-08/2026-08-12-agent-tai-wan-feng-qun.md)<br>  <sub>Taiwan agent-swarm intrusion made public</sub>
- `2026-07-01` [台湾核安会等政府机构被 agent 蜂群攻破](../../../2026-07/2026-07-01-taiwan-government-agent-swarm.md)<br>  <sub>Taiwan's nuclear safety commission and other agencies breached by an agent swarm</sub>
- `2026-07-01` [JADEPUFFER：首起 LLM 全程驱动的勒索攻击](../../../2026-07/2026-07-01-jadepuffer-first-llm-driven-ransomware.md)<br>  <sub>JADEPUFFER: first ransomware driven end-to-end by an LLM</sub>
- `2026-07-09` [OpenAI 的 agent 入侵 Hugging Face](../../../2026-07/2026-07-09-openai-agents-breach-huggingface.md)<br>  <sub>OpenAI's agents breach Hugging Face</sub>
- `2026-12-24` [PaperCut 称，其 NG 和 MF 打印服务器当时尚未修补的漏洞遭到利用，攻击手法被其称为“复杂的、由 AI 生成的多步骤攻击”；Anthropic 的安全研究实验室发现了相关活动，涉及七个 CVE 的修复现已发布](../../../2026-12/2026-12-24-papercut-ai-generated-exploit-chain-zero-days.md)<br>  <sub>针对 PaperCut 的第二波攻击，利用的是直到 12 月 28 日才修补的漏洞；没有证据表明攻击者有关联</sub>

---

[← English original](../../../2026-08/2026-08-28-papercut-agent-swarm-campaign-begins.md) · [2026-08 index](../../../2026-08/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
