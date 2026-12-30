---
id: 2026-12-09-artex-nemesiis-us-government-servers
lang: zh
source: incidents/2026-12/2026-12-09-artex-nemesiis-us-government-servers.md
title: "NemesIIS：一名讲中文的攻击者暴露的工作文件显示，补丁发布一天之内数十台美国政府服务器被植入 Web shell；InfraWatch 称其几乎可以肯定使用了 ARTEX，SOCRadar 和 Hudson Rock 无法确认所用工具"
summary: |
  **一名讲中文的攻击者自 2026 年 12 月 9 日（微软发布补丁次日）起利用 NemesIIS（CVE-2026-142748）攻击美国政府 Web 服务器，并把自己的工作文件暴露在一台中转服务器上；读到这些文件的三家公司于 12 月 11 日各自发布报告，各有各的统计。** InfraWatch 称，攻击者自己的登记表显示，在 12 月 9 日 13:24 UTC 至 12 月 10 日 02:09 UTC 这不到 13 小时内，81 台美国政府服务器上有可用的 Web shell：10 个联邦机构的 11 台（七个机构，其中三个承担国家安全职责，另有三个联邦法院）、10 个州级机构的 16 台、45 个地方机构的 54 台，其中 31 台被完全取得 SYSTEM 控制。它判断攻击者“几乎可以肯定”使用了 ARTEX agentic 攻击框架或其分支，依据是编号的“intent”任务（不到 13 小时内 928 个）、ARTEX 的任务目录和脚本名，以及由大模型编写的漏洞利用变体。SOCRadar 在 12 月 12 日更新后统计为 78 家机构的 92 台主机上的 150 个 Web shell、38 台主机上的 SYSTEM 级执行，以及 96 家机构确认的代码执行，几乎全是美国政府；它认为这些文件“符合” agentic 框架的特征，置信度低到中等，服务器上没有框架名称。Hudson Rock 统计到一份覆盖 91 个主机名（其中 90 个为 .gov）的访问台账，以及 44 个主机名上 57 条带 Windows 身份的响应，并称其材料不能证明使用了 ARTEX；其 CTO 后来对 The Register 表示，ARTEX 在整波攻击中的作用“已被确凿证实”。这些 Web shell 能读取 ASP.NET machine key，打补丁之后仍可借此重新进入。美国专利商标局确认 12 月 11 日发生了一次“蓄意入侵”，称未触及敏感数据；肯塔基州确认一台能源管理服务器遭到恶意活动；两份声明都没有点名漏洞或攻击者。本条记录的是一名攻击者在更大范围的 NemesIIS 利用浪潮中的一次行动，整波浪潮另有记录。 **2026 年 12 月 23 日更新：** 在另一起没有任何来源与本条攻击者挂钩的后续事件中，怀俄明州 12 月 20 日发现未授权活动后下线了一组州政府 Web 服务器；该州技术机构的发言人告诉 StateScoop，初步取证结果表明攻击者用 AI 探测了州政府系统。怀俄明州没有公开说明被利用的是哪个漏洞。
---

# NemesIIS：一名讲中文的攻击者暴露的工作文件显示，补丁发布一天之内数十台美国政府服务器被植入 Web shell；InfraWatch 称其几乎可以肯定使用了 ARTEX，SOCRadar 和 Hudson Rock 无法确认所用工具

<sub>NemesIIS: a Chinese-speaking operator's exposed files show web shells on dozens of US government servers within a day of the patch; InfraWatch says it almost certainly used ARTEX, SOCRadar and Hudson Rock could not confirm the tool</sub>

![severity: critical](https://img.shields.io/badge/severity-critical-88091D?style=flat-square) ![confidence: A](https://img.shields.io/badge/confidence-A-157A41?style=flat-square) ![real harm: yes](https://img.shields.io/badge/real_harm-yes-1F9D55?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: WEAPON](https://img.shields.io/badge/type-WEAPON-8F6A3C?style=flat-square) ![type: CRED](https://img.shields.io/badge/type-CRED-3C6E8F?style=flat-square)

## 概要

**一名讲中文的攻击者自 2026 年 12 月 9 日（微软发布补丁次日）起利用 NemesIIS（CVE-2026-142748）攻击美国政府 Web 服务器，并把自己的工作文件暴露在一台中转服务器上；读到这些文件的三家公司于 12 月 11 日各自发布报告，各有各的统计。** InfraWatch 称，攻击者自己的登记表显示，在 12 月 9 日 13:24 UTC 至 12 月 10 日 02:09 UTC 这不到 13 小时内，81 台美国政府服务器上有可用的 Web shell：10 个联邦机构的 11 台（七个机构，其中三个承担国家安全职责，另有三个联邦法院）、10 个州级机构的 16 台、45 个地方机构的 54 台，其中 31 台被完全取得 SYSTEM 控制。它判断攻击者“几乎可以肯定”使用了 ARTEX agentic 攻击框架或其分支，依据是编号的“intent”任务（不到 13 小时内 928 个）、ARTEX 的任务目录和脚本名，以及由大模型编写的漏洞利用变体。SOCRadar 在 12 月 12 日更新后统计为 78 家机构的 92 台主机上的 150 个 Web shell、38 台主机上的 SYSTEM 级执行，以及 96 家机构确认的代码执行，几乎全是美国政府；它认为这些文件“符合” agentic 框架的特征，置信度低到中等，服务器上没有框架名称。Hudson Rock 统计到一份覆盖 91 个主机名（其中 90 个为 .gov）的访问台账，以及 44 个主机名上 57 条带 Windows 身份的响应，并称其材料不能证明使用了 ARTEX；其 CTO 后来对 The Register 表示，ARTEX 在整波攻击中的作用“已被确凿证实”。这些 Web shell 能读取 ASP.NET machine key，打补丁之后仍可借此重新进入。美国专利商标局确认 12 月 11 日发生了一次“蓄意入侵”，称未触及敏感数据；肯塔基州确认一台能源管理服务器遭到恶意活动；两份声明都没有点名漏洞或攻击者。本条记录的是一名攻击者在更大范围的 NemesIIS 利用浪潮中的一次行动，整波浪潮另有记录。 **2026 年 12 月 23 日更新：** 在另一起没有任何来源与本条攻击者挂钩的后续事件中，怀俄明州 12 月 20 日发现未授权活动后下线了一组州政府 Web 服务器；该州技术机构的发言人告诉 StateScoop，初步取证结果表明攻击者用 AI 探测了州政府系统。怀俄明州没有公开说明被利用的是哪个漏洞。

## 攻击链

```mermaid
flowchart LR
    A["NemesIIS 于 2026-12-08 修复；公开 PoC<br/>首次提交 2026-12-09 07:58 UTC；<br/>攻击者克隆后先试打军方主机"]:::entry
    B["agent 驱动的行动（InfraWatch：几乎可以<br/>肯定是 ARTEX 或其分支）：928 个编号 intent，<br/>23 个绕过 WAF 的利用变体"]:::step
    C["带密钥的隐藏 Web shell、读取 machine key、<br/>用 EfsPotato / PrintSpoofer 提到 SYSTEM；<br/>从一台县级服务器取走密钥类数据"]:::step
    D["不到 13 小时内 81 台美国政府服务器上有<br/>可用 Web shell（InfraWatch）；至 2026-12-11<br/>96 家机构确认代码执行（SOCRadar）"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**与 NemesIIS 记录的关系。** 本档案的 [NemesIIS 大规模利用记录](2026-12-09-nemesiis-artex-agents-aspnet-mass-exploitation.md) 记述的是微软、Sophos、Cisco Talos、Bitdefender 和 eSentire 在各自遥测中看到的整波利用。本条记录的是单个攻击者针对美国政府服务器的一次行动，由另外三家公司根据攻击者自己暴露的文件重建，并附上两家受害机构确认的情况。那条记录里的厂商遥测数字与这里来自攻击者日志的数字衡量的是不同的东西，不能相加。

**InfraWatch 的发现。** InfraWatch 称在 12 月 11 日发布前已向 CISA 披露其发现。它于 12 月 10 日 13:18 UTC 从攻击者中转服务器上的一个开放目录收集到其工作文件夹；该文件夹自 09:46 UTC 起可公开读取，主目录自 14:05 起也可读取。攻击者的登记表列出 92 台服务器上的 144 个 Web shell；其中 81 台美国政府服务器上至少有一个 Web shell 通过了攻击者自己的测试，共 123 个可用 Web shell。按层级：10 个联邦机构的 11 台服务器（7 台取得 SYSTEM 控制）、10 个州级机构的 16 台（5 台）、45 个市县镇的 54 台（19 台），共 31 台被完全控制。联邦机构包括七个机构（六个属于三个内阁部门，这六个中有三个承担国家安全职责，另有一个独立金融监管机构）和三个联邦法院，其中一个地区法院一家就被植入了五个后门。州级机构分布在十个州，大多支撑医疗服务或管理环境数据，另有一个州议会和一个执业许可监管机构；45 个地方机构分布在 24 个州，运行土地登记、文档档案、员工自助服务和地图门户等系统。美国之外，登记表记录了中亚某国外交部一台服务器上的两个系统级 Web shell。对至少 1,386 台美国军方服务器、一家国防承包商和两个联邦卫生机构的尝试全部失败。攻击者起初是手工操作，下载公开的概念验证代码，对一小批美国军方邮件和门户服务器进行尝试；其工作笔记部分用中文书写。12 月 9 日 InfraWatch 传感器看到的 23 个尝试利用的来源中没有这名攻击者的服务器，InfraWatch 据此认为这是有针对性的攻击，而不是大范围扫描。

**InfraWatch 为何认定是 ARTEX。** 每条日志都带有 agent 的任务编号，不到 13 小时内从 3726 增加到 4654，增加了 928 个，每分钟不止一个。日志把每个编号任务称作“intent”，这是 ARTEX 自己的术语；脚本从 ARTEX 官方容器镜像所用的任务目录中运行；InfraWatch 还在其他无关入侵的 ARTEX 工作文件夹中见过同样的辅助脚本名。它判断攻击者“几乎可以肯定使用了 ARTEX 或其分支”，并称“这次攻击由 AI 驱动”：漏洞利用工具由框架内的大模型编写，其中一个脚本把一条编号的记忆记录作为其数值来源。agent 在公开概念验证代码的基础上搭建了一个含 23 个变体的利用框架，用来绕过 Web 应用防火墙和负载均衡器，对单个目标发出超过 363 个 HTTP 请求；当某台服务器封禁其主地址时，它记下封禁，把流量转到中转服务器。

**这些访问能做什么。** 这些 Web shell 需要攻击者的密钥才能执行命令；它们会收集主机信息，能列出、读取和写入文件，还能提取 ASP.NET 用来加密用户会话的密钥。InfraWatch 警告，即便 Web shell 被删除，这些密钥仍可用于会话劫持。在 31 台服务器上，攻击者借助 EfsPotato 和 PrintSpoofer 等公开工具取得了 NT AUTHORITY\SYSTEM 权限。12 月 10 日，它在一台县级土地登记服务器上执行代码，读取其配置文件，并从中取走了数据库密钥类数据。

**SOCRadar 的发现。** SOCRadar 12 月 11 日的文章最初统计为 65 家机构的 83 台主机上有可用 Web shell，25 台取得 SYSTEM 级执行。12 月 12 日的更新涵盖截至 12 月 11 日写入的文件，统计为 78 家机构的 92 台主机上的 150 个 Web shell、38 台主机上的 SYSTEM 级执行，另有 25 台主机虽无法写入 shell 但执行了代码，合计 96 家机构确认代码执行；在攻击者最后一次检查时，仍有 52 台被植入后门的主机返回命令输出。按部门：地方机构 80 台主机，州级机构 17 台（卫生、紧急医疗服务、环境、议会），11 个联邦实体的 14 台（司法、能源与科研、民事机构，其中包括证书注册服务器），另有一个部落政府系统、一家政府承包商和一个外交部。SOCRadar 把公开概念验证代码的首次提交定在 12 月 9 日 07:58 UTC，把攻击者日志中最早的带日期条目定在同日 13:24 UTC。Web shell 的一条命令 `c=mk` 会从内存中读取 ASP.NET 自动生成的 machine key；日志记录了 30 多台主机的 machine key 状态。侦察范围要大得多：对 748 家机构的 4,944 台主机做了指纹识别，目标清单列出 12,000 多台主机，其中包括 76 个国家的外交部；但 SOCRadar 没有在文件中发现对军方主机的成功利用，也没有发现横向移动、Active Directory 被攻陷、勒索软件或大批量数据窃取的迹象。在 AI 问题上，SOCRadar 比 InfraWatch 更谨慎：工作被拆成从 #3726 到 #4771 的编号“intent”，附有简体中文笔记，它认为这“符合由 agentic 攻击框架驱动该行动的特征，置信度低到中等”；服务器上“没有能识别该工具的框架名称、配置或 API key”。它还说，在它发现的另外两台 NemesIIS 中转服务器上使用了 ARTEX，那两台由其他攻击者操作。

**Hudson Rock 的发现。** Hudson Rock 分析了一份于 12 月 10 日 06:40 UTC 抓取的目录清单（843 个文件）。其访问台账覆盖 91 个不同的主机名，其中 90 个为 .gov；另一份结果文件记录了 137 次端点检查，其中 57 条显示了 Windows 执行身份，涉及 44 个主机名（43 个 .gov，一个 .tj，看起来是某国外交部的命名空间），其中 15 条为 NT AUTHORITY\SYSTEM，涉及 14 个主机名。按类别：市县 32 个主机名，州级 5 个，联邦民事机构 4 个，联邦法院 2 个，外交部 1 个。另有 173 个 .gov 和 107 个 .mil 指纹识别候选以及 311 个探测目标，均无执行证据。Hudson Rock 强调，这些是对攻击者文件的统计，不是经确认的机构遭入侵数，而且这些材料“不能独立证明归属于 ARTEX、使用了特定 AI 模型或属于自主操作”。

**一个攻击者，三套统计。** 三家公司都没有明说自己读的是和别家同一台服务器，Hudson Rock 还把自己的材料称为“第二台服务器”的材料。但重合之处很多：InfraWatch 和 SOCRadar 的任务编号都从 3726 开始，两者都描述了一份带密码的 Web shell 登记表、`.q7x` 页面扩展名和中文笔记，SOCRadar 引用的 `VERIFIED-WHOAMI` 状态码也出现在 Hudson Rock 引用的台账中。本条记录把这三份报告视为对同一名讲中文的攻击者文件的不同观察，各家数字分开列出并注明出处。

**被点名的机构及其确认情况。** 三家公司都没有点名受害者。Hudson Rock CTO Alon Gal 对 The Register 说，其记录中“对专利商标局、国家公园管理局和密西西比州卫生部有特别有力的执行证据”，并有与能源部、橡树岭国家实验室和内华达国家安全基地相关的历史访问记录；关于 NASA，他提到一个标注为 NASA 的工作区，其中的文件名与凭据转储和邮箱收集相符，但表示 Hudson Rock“无法仅凭我们的材料独立确认 NASA 遭入侵”。路透社（本档案未能打开）根据其对数据的审阅报道称，NASA、国家公园管理局和能源部都在被攻破的域名之列（TechCrunch 转述），NASA 和肯塔基州也在被攻破的机构之列（The Register 转述）。美国专利商标局对 The Register 表示，它“于 2026 年 12 月 11 日星期四发生了一起网络事件，涉及对 USPTO 系统的蓄意入侵，可能意在获取敏感的机构数据和账户”（2026 年 12 月 11 日是星期五，日期照原文引用），这些尝试未能得逞，目前没有证据表明敏感数据遭泄露；TechCrunch 报道称该局确认了一次“非常有限”的入侵。肯塔基州称其安全人员发现针对州能源管理与控制系统的恶意活动，并已隔离该服务器，“除最初的尝试外，没有迹象表明服务器受到负面影响”。NASA 拒绝置评。USPTO 和肯塔基州都没有点名 NemesIIS、ARTEX 或这名攻击者，因此两份声明确认了具名机构遭入侵，但本身并不能把它们和这些文件联系起来。CISA 对 The Register 表示，它“已注意到有关 ARTEX 活动和 NemesIIS 漏洞的报道”。

**各方说法的出入。** TechCrunch 写道，SOCRadar 和 InfraWatch 都发现了“使用 Artex AI 黑客工具”的攻击；而 SOCRadar 自己的文章并没有为这名攻击者点出任何框架。The Register 说的“七个联邦机构”沿用了 InfraWatch 对机构的计数，而 InfraWatch 的表格把三个法院加进去，计为 10 个联邦实体。Gal 后来认为 ARTEX“在更大范围的利用浪潮中的参与已被确凿证实”，说的是整波浪潮；他补充说，每次攻击中有多少是由 AI 完成、而非常规自动化或人工操作，“仍然难以判断”。

**更新（2026 年 12 月 23 日）——怀俄明州：州政府 Web 服务器下线，与本次行动没有已知关联。** 州长 Mark Gordon 办公室称，怀俄明州于 12 月 20 日（周日）凌晨“在一组州政府 Web 服务器上发现未授权活动”，并出于预防将其下线；州长网站和州务卿办公室的若干服务无法访问，该办公室称“没有迹象表明个人信息被取走”（Cowboy State Daily）。有关 AI 的说法来自一家媒体援引的一名官员：StateScoop 12 月 22 日报道称，怀俄明州企业技术服务局（ETS）传播主管 Anna Jacknitsky 表示，初步取证结果表明攻击者用 AI 探测了州政府系统。该局局长 Jeff Clines 只是笼统地说，漏洞“在被发现后数小时内就遭到利用”。没有公布任何框架、攻击者或指标。

三篇报道都没有点名 NemesIIS，怀俄明州也没有说明被利用的是哪个漏洞。WyoFile 在列举不应与该州薪资系统供应商中断相混淆的近期事件时，提到“一次通过微软系统漏洞针对州政府 Web 服务器的攻击，该漏洞影响了 80 多个联邦、州和地方政府机构”；这句话没有说明指的是否就是 12 月 20 日的事件。本条记录的攻击者最后一次被看到活动是在 12 月 11 日。因此，怀俄明州在这里只作为一起后续的州政府案例记下，不计为本次行动的受害方；本条的数字、严重度和 `ai_involvement` 均不变。怀俄明州此后的表态另有[单独记录](2026-12-20-wyoming-state-servers-ai-assisted-attacks.md)，其中包括个人信息被取走，以及该州首席信息官把 12 月 9 日的另一起事件称为 NemesIIS 攻击，但没有点名攻击者。

**更新（2026 年 12 月 28 日）：SOCRadar 把一起外交事务部门入侵与这项研究相关联。** 12 月 23 日，SOCRadar 报告了[五次针对美国政府机构和国防供应商的 ARTEX 行动](../2026-11/2026-11-15-socradar-artex-us-government-defense-suppliers.md)。其中关于 NemesIIS 的一小节补充道：“On a staging server tied to our research on U.S. government exploitation, agents went further.”（在一台与我们关于美国政府遭利用的研究相关的中转服务器上，agent 走得更远。）它称，ARTEX agent 在一个联邦外交事务部门植入 Web shell，取得一台数据库服务器的 sysadmin 权限，并外传了 1,221 个文件；在找回的内容中，有 120 项标有“Sensitive But Unclassified”（敏感但非机密）。这句话链接到本条所记录的那篇 SOCRadar 文章。

SOCRadar 没有说这就是本条所述文件所在的那台服务器。它先前的文章称，在那台服务器截至 12 月 11 日的文件中没有看到横向移动或大批量数据窃取，也没有找到框架名称，并列出另外两台使用 ARTEX 的中转服务器。因此，这起入侵在此只记为 SOCRadar 与同一研究相关联的事件，不算作本条攻击者所为。新报告的公开页面没有修改 SOCRadar 对这名攻击者所用工具的低到中等置信度判断，也没有修改其计数，所以标题、数字、类型和严重度均不变。完整报告需要填表获取，没有读到。

**如何分级。** `incident`：三家公司各自读到的攻击者自身记录显示，数十台美国政府服务器上有可用的 Web shell，两家受害机构确认了入侵或恶意活动。`WEAPON`：InfraWatch 把这次行动归于一名运行 ARTEX agentic 攻击框架或其分支、并使用大模型编写的利用工具的攻击者。`CRED`：Web shell 提取了 ASP.NET machine key，攻击者还从一台县级服务器取走了数据库密钥类数据。不标 `EXFIL`，因为没有任何公司或受害者确认有大批量数据流出网络，SOCRadar 也没有看到大批量数据窃取。`real_harm: true`：攻击者记录、三家公司统计到的政府服务器上的 Web shell 和 SYSTEM 权限，加上 USPTO 确认的入侵和肯塔基州隔离的服务器。`critical`：数十个联邦、州和地方政府机构确认遭入侵（严重度触发条件 ①）。可信度 `A`：三家公司对这些文件的一手分析，以及有据可查的机构声明。`ai_involvement: confirmed` 依据的是 InfraWatch 基于证据的判断（“几乎可以肯定是 ARTEX 或其分支”）；SOCRadar 对 agent 参与的判断为低到中等置信度，Hudson Rock 无法证实，两者都按原样记录。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | InfraWatch：讲中文的 ARTEX 攻击者利用 NemesIIS 漏洞，不到 13 小时取得 80 多台美国政府服务器的访问权（2026-12-11） | <https://infrawatch.com/blog/artex-us-government-servers-nemesiis> |
| 2 | SOCRadar：PoC 发布数小时后美国政府遭 NemesIIS（CVE-2026-142748）攻击（2026-12-11，2026-12-12 更新） | <https://socradar.io/blog/us-government-exploitation-nemesiis-cve-2026-142748/> |
| 3 | Hudson Rock：探访一个瞄准政府系统的暴露 NemesIIS 工作区（2026-12-11） | <https://www.hudsonrock.com/blog/inside-an-exposed-nemesiis-workspace-targeting-government-systems> |
| 4 | The Register（2026-12-14；含 USPTO、肯塔基州和 CISA 的声明及对 Hudson Rock CTO 的采访） | <https://www.theregister.com/cyber-crime/2026/12/14/chinese-speaking-cyberattackers-targeted-nasa-doe-other-agencies-using-artex-kit-and-nemesiis-flaw/5316528> |
| 5 | TechCrunch（2026-12-14） | <https://techcrunch.com/2026/12/14/a-fresh-wave-of-ai-led-hacks-hit-dozens-of-u-s-government-websites/> |
| 6 | StateScoop：Wyoming links weekend cyberattack to AI-assisted exploitation of server vulnerabilities（2026-12-22） | <https://statescoop.com/wyoming-links-weekend-cyberattack-to-ai-assisted-exploitation-of-server-vulnerabilities/> |
| 7 | Cowboy State Daily（2026-12-20；含怀俄明州州长办公室声明） | <https://cowboystatedaily.com/2026/12/20/wyoming-state-systems-target-of-second-cyberattack-in-less-than-two-weeks/> |
| 8 | WyoFile（2026-12-21） | <https://wyofile.com/wyoming-takes-state-websites-offline-amid-additional-cyberattack/> |
| 9 | SOCRadar：ARTEX agent 攻击美国政府网络（2026-12-23） | <https://socradar.io/research/artex-agents-us-government-networks/> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-12-09`（原始：攻击者日志中最早的带日期条目为 2026-12-09 13:24 UTC（InfraWatch、SOCRadar）；InfraWatch：登记表最后一条为 2026-12-10 02:09 UTC，此时 81 台美国政府服务器上有可用 Web shell；SOCRadar：攻击者持续活动到 2026-12-11；补丁 2026-12-08；公开 PoC 首次提交 2026-12-09 07:58 UTC（SOCRadar）；InfraWatch、SOCRadar 和 Hudson Rock 报告 2026-12-11（SOCRadar 2026-12-12 更新）；USPTO 事件 2026-12-11；机构声明和媒体报道 2026-12-14；怀俄明州的另一起事件 2026-12-20，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`WEAPON`](../../../../taxonomy/types.md#weapon) [`CRED`](../../../../taxonomy/types.md#cred) |
| 评级 | **严重** `critical` |
| 可信度 | **A**——InfraWatch、SOCRadar 和 Hudson Rock 对攻击者暴露文件的一手分析；USPTO 和肯塔基州对 The Register 的声明；The Register 和 TechCrunch 报道 |
| 真实伤害 | 有——据攻击者记录，数十台美国联邦、州和地方政府服务器上有可用 Web shell，其中许多取得了 SYSTEM 权限；USPTO 确认遭蓄意入侵，肯塔基州隔离了一台服务器 |
| AI 参与 | 已确认 `confirmed`——InfraWatch：“几乎可以肯定”是 ARTEX 或其分支，利用工具由大模型编写；SOCRadar：符合 agentic 框架特征，置信度低到中等；Hudson Rock：凭其材料无法证实 |
| 地区 | [美国](../../../../regions/us.md) |
| 档案 ID | `2026-12-09-artex-nemesiis-us-government-servers` |

<sub>**分类理由：** 一名经 InfraWatch 判断在运行 ARTEX agentic 攻击框架或其分支的攻击者，利用一个被大规模利用的漏洞攻击政府服务器（`WEAPON`），并获取了 ASP.NET machine key 和数据库密钥类数据（`CRED`）；没有确认的大批量数据窃取，因此不标 `EXFIL`。按触发条件 ① 评为 `critical`：数十个美国政府机构遭入侵。本条与整波 NemesIIS 记录分开，因为它涉及单个攻击者、一套不同的证据（攻击者自己的文件）以及机构确认；三家公司的数字并列呈现，因为它们读的是不同的文件，统计口径也不同。分级标准见 [severity.md](../../../../taxonomy/severity.md) 和 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [攻击方 AI 能力演进（WEAPON）](../../../../topics/offensive-ai.md)

**相关记录：**

- `2026-12-09` [NemesIIS（CVE-2026-142748）：微软和四家安全公司报告，ARTEX AI agent 参与了对一个 ASP.NET 严重漏洞的大规模利用，在入侵后搜寻 machine key 和云端密钥](2026-12-09-nemesiis-artex-agents-aspnet-mass-exploitation.md)<br>  <sub>本次行动所属的整波利用浪潮</sub>
- `2026-12-10` [美国司法部确认一套旧版紧急通知系统遭入侵；Gambit Security 称，ARTEX 日志外泄的攻击者于 12 月 10 日复制了文件并用 AI 研究该系统，司法部未确认这一点](2026-12-10-doj-emergency-alert-system-artex-breach.md)<br>  <sub>同一周另一起美国联邦机构遭入侵事件，同样是通过暴露的 ARTEX 日志发现的；没有公开说法把它和这名攻击者联系起来</sub>
- `2026-11-30` [CISA 称已应对多起攻击者使用 agentic 攻击框架针对美国联邦机构、州与地方政府及关键基础设施的事件](../2026-11/2026-11-30-cisa-agentic-offensive-frameworks-us-incidents.md)<br>  <sub>九天前美国政府就同类框架针对同类目标发出的警告</sub>
- `2026-10-29` [CrowdStrike：中国关联团伙 VAPOR PANDA 用 ARTEX agent 在 11 天内攻击 200 多家机构，9 家确认进入后渗透阶段；到 12 月，被瞄准的机构增至近 60 个国家和地区的约 290 家](../2026-10/2026-10-29-vapor-panda-artex-global-espionage-campaign.md)<br>  <sub>更早的一次多机构 ARTEX 行动，归属于一个具名的中国关联团伙</sub>
- `2026-12-20` [怀俄明州因州政府 Web 服务器遭攻击宣布进入紧急状态：该州技术主管称攻击有 AI 辅助，部分个人信息被取走](2026-12-20-wyoming-state-servers-ai-assisted-attacks.md)<br>  <sub>此后针对一个州 Web 服务器的攻击；州方只把 12 月 9 日的事件称为 NemesIIS，没有点名攻击者</sub>

---

[← English original](../../../2026-12/2026-12-09-artex-nemesiis-us-government-servers.md) · [2026-12 index](../../../2026-12/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
