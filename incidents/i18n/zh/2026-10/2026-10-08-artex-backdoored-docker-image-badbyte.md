---
id: 2026-10-08-artex-backdoored-docker-image-badbyte
lang: zh
source: incidents/2026-10/2026-10-08-artex-backdoored-docker-image-badbyte.md
title: "一个山寨 ARTEX 仓库把用户引向植入后门的 Docker 镜像：任何掌握暗号的人都能拿到未认证 root shell"
summary: |
  **2026 年 10 月 8 日，ARTEX AI 渗透测试控制台的原作者从 GitHub 撤下源码几小时后，一个新建的 Docker Hub 账号 `tomicdd` 推送了一个 ARTEX 镜像，而 GitHub 上一份源码副本（`trhhubsd/ARTEX`）只改了 compose 文件里的一行，让它拉取这个镜像。** 据 11 月 4 日披露此事的独立研究者 BadByte，这个预编译二进制与官方构建基本一致，只多了一个函数：当登录表单的验证码字段带有一个秘密标记时，服务器会在校验任何口令之前把其余内容当作 shell 命令执行并返回输出——在容器内是 root，而这个请求看上去只是一次登录失败。仓库里的源码是干净的，所以代码审查发现不了。BadByte 统计，到 11 月 3 日，植入后门的镜像共被拉取 7,946 次（`tomicdd/artex` 7,913 次，另一个完全相同的转推镜像 `congdonglinux/artex` 33 次），到下架时增至约 9,176 次；其他报道给出的数字是约 9,000 次或 8,817+ 次。它发现，11 月 2 日至 4 日间有 62 台面向互联网的控制台在运行植入后门的构建，11 月 4 日仍有 46 台，而当时在线的 ARTEX 控制台共有 1,645 台；另有 637 个 GitHub 仓库仍指向该镜像。应 BadByte 的请求，Docker 于 11 月 5 日删除了这两个镜像。该植入程序不会主动回连，也没有任何来源显示有人用它攻击过这些控制台的主人或其目标。
---

# 一个山寨 ARTEX 仓库把用户引向植入后门的 Docker 镜像：任何掌握暗号的人都能拿到未认证 root shell

<sub>A copycat ARTEX repository pointed users at a backdoored Docker image that hands an unauthenticated root shell to anyone with a secret trigger</sub>

![severity: medium](https://img.shields.io/badge/severity-medium-C4615F?style=flat-square) ![confidence: B](https://img.shields.io/badge/confidence-B-2359A8?style=flat-square) ![real harm: no](https://img.shields.io/badge/real_harm-no-7A868C?style=flat-square) ![AI involvement: confirmed](https://img.shields.io/badge/AI_involvement-confirmed-1F9D55?style=flat-square) ![kind: incident](https://img.shields.io/badge/kind-incident-48545A?style=flat-square) ![type: SUPPLY](https://img.shields.io/badge/type-SUPPLY-8F6A3C?style=flat-square)

## 概要

**2026 年 10 月 8 日，ARTEX AI 渗透测试控制台的原作者从 GitHub 撤下源码几小时后，一个新建的 Docker Hub 账号 `tomicdd` 推送了一个 ARTEX 镜像，而 GitHub 上一份源码副本（`trhhubsd/ARTEX`）只改了 compose 文件里的一行，让它拉取这个镜像。** 据 11 月 4 日披露此事的独立研究者 BadByte，这个预编译二进制与官方构建基本一致，只多了一个函数：当登录表单的验证码字段带有一个秘密标记时，服务器会在校验任何口令之前把其余内容当作 shell 命令执行并返回输出——在容器内是 root，而这个请求看上去只是一次登录失败。仓库里的源码是干净的，所以代码审查发现不了。BadByte 统计，到 11 月 3 日，植入后门的镜像共被拉取 7,946 次（`tomicdd/artex` 7,913 次，另一个完全相同的转推镜像 `congdonglinux/artex` 33 次），到下架时增至约 9,176 次；其他报道给出的数字是约 9,000 次或 8,817+ 次。它发现，11 月 2 日至 4 日间有 62 台面向互联网的控制台在运行植入后门的构建，11 月 4 日仍有 46 台，而当时在线的 ARTEX 控制台共有 1,645 台；另有 637 个 GitHub 仓库仍指向该镜像。应 BadByte 的请求，Docker 于 11 月 5 日删除了这两个镜像。该植入程序不会主动回连，也没有任何来源显示有人用它攻击过这些控制台的主人或其目标。

## 攻击链

```mermaid
flowchart LR
    A["ARTEX 作者撤下源码；<br/>一个山寨仓库成了<br/>星标最多的副本"]:::entry
    B["compose 文件里一行改为拉取<br/>tomicdd/artex；二进制里<br/>多了一个登录处理函数"]:::step
    C["用户运行 docker compose up；<br/>控制台暴露在 8787 端口，<br/>以 root 运行"]:::step
    D["带秘密标记的登录请求即可以 root<br/>执行任意命令，暴露密钥、<br/>漏洞发现和客户凭据"]:::impact
    A --> B --> C --> D
    classDef entry  fill:#FBF3E0,stroke:#B08528,stroke-width:1px,color:#3A2C08;
    classDef step   fill:#F1F4F5,stroke:#8FA0A6,stroke-width:1px,color:#182124;
    classDef impact fill:#FBE7E9,stroke:#D1394B,stroke-width:1px,color:#4A1119;
```

## 详情

**调包经过。** BadByte 的时间线：10 月 8 日 10:50 UTC，ARTEX 作者在 GitHub 的 `Autumn-27` 主页上发帖称该工具遭到滥用，将转为闭源、不再发布新版本，随后仓库下线。18:50，Docker Hub 账号 `tomicdd` 被创建，19:41 推送了一个 ARTEX 镜像。不到一小时后，GitHub 账号 `trhhubsd` 把上游历史作为一个全新仓库 `trhhubsd/ARTEX` 上传，提交 `a4f4d38` 把 `docker-compose.yml` 的一行改成了这个新镜像。README 被改写，把该仓库包装成“继续维护的继任者”，删掉了预编译二进制一节，并把 Docker 定为推荐安装方式。GH Archive 记录到该仓库有 2,449 次加星事件，其中 1,098 次发生在 10 月 12 日和 13 日；其后约 1,100 个星标消失，BadByte 认为最可能是 GitHub 清理了刷星账号。10 月 23 日有人在 GitHub 开了一个 issue，说怀疑有后门，仓库主次日将其关闭；该账号如今已被删除。

**镜像里有什么。** BadByte 把镜像中的 `/app/artex` 二进制与官方 v0.3.15 构建做了对比：31,054 个函数一致，差异是一个新增的 160 字节函数 `server.verifyCaptcha`、一个变大了的登录处理函数，以及登录请求结构体里多出的第四个 `captcha` 字段。二进制的构建信息记录的是提交 `5c0dbd4` 且 `vcs.modified=true`，比山寨仓库的公开历史多出一个提交，因此没有任何公开源码包含这处改动。如果验证码值带有该标记，处理函数就把其余部分交给 `sh -c`，返回输出，而根本不检查用户名或口令。BadByte 没有公布这个标记。它补充说，该镜像以 root 运行，环境变量里有数据库口令和模型 API 密钥；compose 文件把 8787 端口发布在所有网卡上；二进制报告的版本是 `dev`，所以 ARTEX 的一键更新会拒绝它，而 `update.sh` 又会重新拉取同一个镜像。一台被攻陷的控制台会暴露 LLM 提供商密钥、JWT 签名密钥、MCP 服务器定义、截获的流量、漏洞发现，以及从操作者的目标那里收集到的凭据。Blackfish Security 于 11 月 14 日发布的独立取证仓库通过反汇编得出了同样的结论，并称 `tomicdd/artex` 有“8,817+ 次拉取”。

**谁在运行它。** 11 月 2 日至 4 日间，BadByte 找到 62 台面向互联网、运行植入后门构建的控制台——58 个 IP 地址和 4 个位于 Cloudflare 之后的域名——最早一台在 10 月 20 日前就已上线。到 11 月 4 日 09:55 UTC，仍有 46 台在用它，4 台已换用其他镜像重建，12 台已下线。按国家分：美国 26 台、中国香港 17 台、中国 7 台，其余地区数量较少。ColoCrossing 同一网段中有 15 台主机共用一把 SSH 主机密钥，并在 11 月 2 日几分钟内相继换上了植入后门的镜像，BadByte 认为这是同一个所有者的机群；它说无法判断该所有者是否也是后门的作者。BadByte 称 62 只是下限，因为另有 590 台控制台运行着一个无版本号的构建，从外部无法区分。11 月 4 日，总共有 1,645 台主机在提供 ARTEX 控制台。

**互相不一致的数字。** BadByte 的表格给出了 11 月 3 日和下架时的拉取数：`tomicdd/artex` 从 7,913 到 9,131，`congdonglinux/artex` 从 33 到 45；BadByte 称后者摘要完全相同，最可能是一个自 2020 年起就在镜像安全类镜像的账号无意中转推的。Cloud Security Alliance 和 THN 给出的是约 9,000 次拉取；Blackfish 给出的是 8,817+ 次。这些都是拉取次数，不是部署数。Cloud Security Alliance 11 月 6 日的研究笔记还称，它当时没有找到 BadByte 的独立一手发布，依据的是媒体报道；BadByte 的页面标注的日期是 11 月 4 日，并有 11 月 5 日的更新。

**下架以及未知之处。** BadByte 称，应其请求，Docker 于 11 月 5 日删除了这两个镜像，`tomicdd` 账号也已被删除；已经拉取或缓存在镜像站上的副本依然带有后门。仍有 637 个 GitHub 仓库（大多是 fork）的 compose 文件指向该镜像。该植入程序从不主动回连，只等待请求。没有任何来源报告后门曾被针对某台控制台触发，Cloud Security Alliance 也指出公开报道并不能证明这一点。镜像是谁构建的，目前不得而知。

**如何定级。** `incident`：一个被植入木马的 AI agent 框架构建确实通过 Docker Hub 分发，并在至少 62 台面向互联网的控制台上运行。`SUPPLY`：在上游消失之后，攻击者借一个复制仓库里的一行改动，替换上了恶意镜像。`real_harm: false`：运行着后门构建的暴露控制台还不等于已被攻陷，没有任何来源显示暗号被使用或数据被取走。评 `medium` 而非 `high`：确有数千次拉取量级的真实分发，但没有确认的受害方。可信度 `B`：详细叙述来自一位独立研究者，并得到另一份独立取证分析、研究机构和媒体报道的印证，但 Docker 和任何受影响的操作者都没有发表声明。

## 来源

| # | 来源 | 链接 |
|---|---|---|
| 1 | BadByte：ARTEX 后门，一个被植入木马、发放 root shell 的 Docker 镜像被拉取 7,946 次（2026-11-04；2026-11-05 更新） | <https://badbyte.io/artex-backdoor-docker-image/> |
| 2 | Cloud Security Alliance：被植入木马的攻击型 AI 工具——ARTEX Docker 后门（2026-11-06） | <https://labs.cloudsecurityalliance.org/research/csa-research-note-trojanized-offensive-ai-tooling-20261106-c/> |
| 3 | Blackfish Security（darkfibr/artex-forensics）：对后门镜像的独立静态分析（2026-11-14） | <https://github.com/darkfibr/artex-forensics> |
| 4 | The Hacker News：CERT-In 警示 AI 驱动攻击，被植入后门的 ARTEX 让 62 台控制台暴露 root 权限（2026 年 11 月） | <https://thehackernews.com/2026/11/backdoored-docker-image-for-artex-ai.html> |

## 元数据

| 字段 | 值 |
|---|---|
| 日期 | `2026-10-08` → `2026-11-05`（原始：2026-10-08 10:50 UTC 原版 ARTEX 源码撤下；18:50 创建 tomicdd Docker Hub 账号，19:41 推送镜像；2026-11-04 BadByte 披露；2026-11-05 Docker 删除两个镜像，精度 `day`） |
| 性质 | 真实事件 `incident` |
| 类型 | [`SUPPLY`](../../../../taxonomy/types.md#supply) |
| 评级 | **中** `medium` |
| 可信度 | **B**——独立研究者的详细分析，得到另一份独立取证仓库、Cloud Security Alliance 与 THN 印证；Docker 和受影响的操作者均无声明 |
| 真实伤害 | 无——62 台控制台运行了后门构建，但没有来源显示后门被触发或数据被取走 |
| AI 参与 | 已确认 `confirmed`——被投毒的是一个 LLM 驱动的 agent 框架，其控制台里存放着模型密钥和项目数据 |
| 地区 | [全球](../../../../regions/global.md) |
| 档案 ID | `2026-10-08-artex-backdoored-docker-image-badbyte` |

<sub>**分类理由：** 一次真实的供应链替换（`SUPPLY`）：AI agent 框架的 Docker 镜像被调包，并被分发、运行在面向互联网的控制台上，故为 `incident`。`real_harm: false` 是因为没有证据表明运行后门构建之后后门真的被使用过。评 `medium`：数千次拉取、数十台暴露的控制台，但没有确认的受害方。可信度 `B` 是因为详细叙述出自一位独立研究者，虽有他方印证，但没有 Docker 的确认。 分级标准见 [severity.md](../../../../taxonomy/severity.md) 与 [confidence.md](../../../../taxonomy/confidence.md)。</sub>

## 相关条目

**专题：** [agent 供应链投毒](../../../../topics/agent-supply-chain.md)

**相关记录：**

- `2026-11-05` ["自动驾驶式黑客"：Check Point 从缴获的操作者控制台还原 ARTEX 网络犯罪战役](../2026-11/2026-11-05-artex-hacking-on-autopilot-cybercrime.md)<br>  <sub>从真实入侵者的控制台看 ARTEX 控制台里存着什么</sub>
- `2026-10-06` [一款开源 agentic 渗透测试工具（ARTEX）被关联到韩国七家银行的入侵](2026-10-06-artex-ai-south-korea-banks.md)<br>  <sub>促使作者撤下源码的那一轮滥用</sub>
- `2026-09-23` [sckit：MemTensor 的 AI 记忆包被投毒，窃取 agent 凭据与提示词](../2026-09/2026-09-23-memtensor-sckit-supply-chain.md)<br>  <sub>又一个被植入后门的 AI agent 工具分发渠道</sub>
- `2026-06-17` [Sapphire Sleet 88 分钟投毒 Mastra AI 全 scope](../2026-06/2026-06-17-sapphire-sleet-mastra-88-minutes.md)<br>  <sub>那次是接管 agent 框架的命名空间，这次则是钻了上游消失留下的空子</sub>

---

[← English original](../../../2026-10/2026-10-08-artex-backdoored-docker-image-badbyte.md) · [2026-10 index](../../../2026-10/README.md) · [All records](../../../README.md) · [Home](../../../../README.md)

<sub>本条目属于 **Orca AI Incident Archive**，按 [CC BY 4.0](../../../../LICENSE) 授权。发现事实错误或缺少来源，请[提 issue 或 PR](../../../../CONTRIBUTING.md)——更正会写进条目的修订记录，不会静默覆盖。</sub>
