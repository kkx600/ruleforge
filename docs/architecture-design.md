# RuleForge：POC & 指纹管理平台 —— 架构设计方案

| 项 | 内容 |
|---|---|
| 文档版本 | v1.3（把需要你决策的事项做成选项：POC 编写规范定稿、指纹联动 POC 进入 MVP、产品 ↔ POC 按厂商和产品模糊关联、测绘数据源、规则导出；gxx 升到 v1.8.3；项目定名 RuleForge；记录 D64–D70） |
| 编写日期 | 2026-12-04 |
| 更新日期 | 2026-12-05：记录全部 17 项决策，并同步修改相关章节<br>2026-12-05（v0.4）：按两种 YAML 格式的字段级细节重写第 8 章；摘要、目标、数据设计随之调整；更正 nuclei 签名细节（验签前统一换行；javascript 模板也必须签名）；新增 D18、D19<br>2026-12-05（v0.5）：新增设计文档集 `docs/design/`（总体架构、执行逻辑、功能设计、设计核对报告），并按核对报告修订全文。主要修改：按源码核对结果修正快照的目录布局和物化方式；修正规则与变更集的状态模型；明确「服务端不改写 YAML」；堵住 D15 的绕过路径；统一阶段标注。联动执行、L4 强制范围、self-contained 模板三项转为待确认的 D20–D22<br>2026-12-06（v0.6）：确认 D20–D22，新增并确认 D23–D34。主要修改：取消区域信任等级，保密分级改为平台内的查看权限（D23、D26）；nuclei 官方库不再同步，改为按需导入（D29）；危害等级只允许四级（D31，8.13 节）；审核改为可配置的自动审核（D28，8.8 节）；新增 AI 助手（D32–D34，8.14 节）；javascript 授权进入 MVP（D27）；L4 对公网与 javascript / code Agent 强制（D21，12.5 节）；联动执行不排期（D20）；新增测试样例文档（design/05）<br>2026-12-06（v0.7）：确认 D35–D42（18.8 节）。主要修改：自动审核默认把含高危特征的变更集转人工、测试有效期改为 30 天、code 模板改为单人人工审核（8.8 节）；Windows 上做不到 L4 时允许例外（12.5 节）；取消 AI 配额（8.14.6）；按你补充的「语法都需要检测，yaml 高亮等细节」新增 8.15 节：规则中每一种嵌入语法的检查、定位到字符和着色，以及 Server 校验时不执行模板代码<br>2026-12-06（v0.8）：确认 D43–D48（18.9 节）。主要修改：SX11、SX12 确认保留（8.15 节）；AI 去掉每次请求的轮数、token、时长和联网次数上限，浏览器断开 10 分钟未重连时中断请求（8.14 节）；code 不适用 D41 的 Windows 例外（12.5 节）<br>2026-12-06（v0.9）：第四轮细节核对（[04 核对报告](design/04-设计核对报告.md) 第 14 节），确认 D49–D54（18.10 节）。主要修改：NL11 不再阻止提交没有签名的 javascript / code 草稿（8.7 节）；自动审核的测试条件要求正例命中（8.8 节）；弃用、删除、快照回滚、审核时移出成员、模板签名密钥轮换的规则（D49–D53）；变更集成员表、审核记录表、站内通知表（7.2 节）；规则原文全文检索（D54）；补齐 API、Agent 协议、执行器协议和 Redis 键<br>2026-12-06（v1.0）：按你的意见重新校准核心定位（「POC、指纹管理系统，系统提供 AI 一键生成，在线调试测试，对接测绘平台拉取目标在线测试，Agent 和 Server 需要双向实时通信」），确认 D55–D58（18.11 节）。主要修改：测绘平台取目标做在线测试进入 MVP，不再排到阶段 2（D55，新增 2.6 节、8.16 节）；测绘目标用单独授权和临时范围放行，不走常规目标范围（D56，12.5 节）；AI 一键生成闭环到在线测试与自动修正，调试结果分析提前到 MVP（D57，8.14 节）；取消离线摆渡（原模式 D），Agent 必须与 Server 保持双向实时长连接（D58，第 4 章）；新增测绘平台相关的表、接口、权限、设置和审计<br>2026-12-06（v1.1）：按四条主线核对 v1.0 的细节（[04 核对报告](design/04-设计核对报告.md) 第 18 节），确认 D59、D60（18.12 节）。主要修改：多目标调试改为「调试批次」，超时改为按目标计算，调试和任务接口改为传测绘授权（6.3 节）；Agent 协议增加每次即时调用单独的数据流 `CallEvents`，请求记录不再走控制流（4.3 节）；补上保活、半开连接检测、时延目标、重连后的处理和页面实时推送（4.5 节）；借道查询测绘改为即时调用 `recon_fetch`；改正三处「密钥不下发给 Agent」的错误说法；补上候选目标转成调试目标的规则；做不到 L4 的 Windows Agent 不能测试测绘目标（D59）；AI 生成指纹按命中比例判断是否通过（D60）<br>2026-12-06（v1.2）：深入核对四条主线的实现细节（[04 核对报告](design/04-设计核对报告.md) 第 20 节），确认 D61–D63（18.13 节）。主要修改：nuclei 多目标调试改为每个目标一个引擎实例（`UseOutputWriter` 不能用于并发安全引擎，5.4 节）；统一调试结论的取值，定义「能连通」（02 E02）；测绘目标的逐目标限速落到两个引擎的具体选项（5.4、5.5 节）；`Welcome` 重新下发测绘授权条目；授权记录的 IP 改为数据源给出的 IP 加 Server 的解析结果，域名解析变化由 L2 判定；断线超过租约的 Agent 不再开始新的分片，重连后由 Server 决定续跑或取消（4.5 节）；请求记录设数量和体积上限；AI 自动测试区分环境问题和内容问题，限定交给模型的测试结果；请求测试可以用测绘目标（D61）；自动测试只看命中（D62）；命中的调试保存命中的请求和响应（D63）<br>2026-12-07（v1.3）：你要求「需要我决策的地方给我选项让我完成决策」，并提出 POC 与指纹联动、规则导出和 gxx 新版本适配（[04 核对报告](design/04-设计核对报告.md) 第 22 节），确认 D64–D69（18.14 节）。主要修改：POC 编写规范定稿为 NS01–NS13（D64，8.7 节）；指纹联动 POC 进入 MVP，任务和在线测试都能联动（D65，第 10 章，推翻 D20 的「不排期」）；产品 ↔ POC 按关联词模糊匹配，能到产品就到产品、否则到厂商，自动生效、可人工调整（D66、D67）；测绘数据源增加 censys 和 zoomeye 国内站（D68，2.6 节）；规则单个导出和按引擎全量导出（D69，8.10 节）；gxx 基线升到 v1.8.3（引擎、SDK、内置库与 v1.8.1 相同，2.3 节）；规则用到 JARM 时执行器开启 `WithJARM`（X6）；没标协议的候选目标交给引擎探测协议（X7）；项目定名 RuleForge，组件和 Redis 键前缀由 `nm` 改为 `rf`（D70），文档迁入 RuleForge 仓库的 `docs/` |
| 技术基线 | Go 1.27 · PostgreSQL · Redis · Vue 3 + Ant Design Vue · nuclei v3.11.1 SDK · gxx v1.8.3 SDK |
| 项目名 | RuleForge（D70）：组件 `rf-server`、`rf-agent`、`rf-runner-nuclei`、`rf-runner-gxx`、`rf-relay`，Redis 键前缀 `rf:` |
| 状态 | 调研完成；D1–D70 已确认（第 18 章）；POC 编写规范已定（D64）；测绘数据源已定（D68），账号在 PoC 时配置（V15）；下一步进入 PoC 阶段 |

> 阅读顺序建议：第 0 章（摘要）→ 第 8 章（规则 YAML 管理，平台核心）→ 第 18 章（待决策事项）→ 其余章节按需查阅。
> 设计文档集见 [README](README.md)：架构图、执行逻辑、功能清单和设计核对报告在 `design/` 目录中；本方案侧重调研依据和决策理由。
> 文中「已验证」表示读过源码或实测；「待 PoC 验证」表示设计依赖的行为尚需在原型中确认。

---

## 目录

- [0. 摘要](#0-摘要)
- [1. 需求理解与范围](#1-需求理解与范围)
- [2. 调研结论](#2-调研结论)
- [3. 总体架构](#3-总体架构)
- [4. 网络拓扑与连接模型](#4-网络拓扑与连接模型)
- [5. Agent 设计](#5-agent-设计)
- [6. Server 设计](#6-server-设计)
- [7. 数据设计（PostgreSQL / Redis）](#7-数据设计postgresql--redis)
- [8. 规则（YAML）管理核心设计](#8-规则yaml管理核心设计)
- [9. 测试工作台（参考 GXX IDE）](#9-测试工作台参考-gxx-ide)
- [10. 产品 ↔ POC 关联与指纹联动](#10-产品--poc-关联与指纹联动)
- [11. OOB（反连）设计](#11-oob反连设计)
- [12. 安全设计](#12-安全设计)
- [13. 可观测性与运维](#13-可观测性与运维)
- [14. 工程结构与技术栈](#14-工程结构与技术栈)
- [15. 性能与容量](#15-性能与容量)
- [16. 实施路线图](#16-实施路线图)
- [17. 风险清单](#17-风险清单)
- [18. 待决策事项](#18-待决策事项)
- [附录](#附录)

---

## 0. 摘要

**要做什么**：一个以 YAML 规则为核心的研发与管理平台。它管理两类 YAML 资产——nuclei POC 模板和 gxx 指纹规则，覆盖编写、校验、调试、审核、签名、版本与差异、引用分析、导入导出（nuclei 模板按需导入，gxx 内置库跟踪上游）、样本回归和 AI 辅助编写。四条能力构成平台的主线：**AI 一键生成**规则草稿（8.14 节）、在**远端 Agent 上在线调试与测试**（第 9 章、02 E02、E03）、**从网络空间测绘平台取目标做在线测试**（8.16 节，D55、D56）、**Agent 与 Server 之间的双向实时通信**（第 4 章，D58）。分布式 Agent 是规则的测试执行器：在内网或公网对指定目标运行规则，验证规则是否正确。批量指纹识别和批量 POC 验证都建立在这些规则之上；指纹识别出产品后，可以自动跑这个产品关联的 POC（指纹联动，D65，第 10 章）。

**核心设计结论**：

1. **规则原文按字节保存，以引擎自己的解析结果为准**（第 8 章）。两种 YAML 的细节决定了平台不能把规则当成普通的结构化数据来回转换：
   - gxx 的样本记录绑定文件字节的 SHA256；nuclei 签名覆盖正文。重新序列化会丢掉注释、改变写法，让两者都失效。
   - gxx（YAML 1.1，宽松模式）和 nuclei（yaml.v3，严格模式）对同一段 YAML 的理解不同。

   因此平台按字节保存原文，元数据从原文中抽取，管理信息存在数据库里；表单编辑只做最小修改；校验分 L0–L6 七层，在执行器中用引擎自己的代码完成；产品声明、workflow 引用、导入文件这类跨文件关系，由变更集和影响分析统一处理。
2. **执行面与管理面分离**。Server 只负责管理、调度和存储；所有对目标发包的动作都在 Agent 上执行。Server 不出网、也不需要访问目标网络。
3. **连接方向与通信角色解耦**。底层 TCP 可以由 Agent 拨出（默认）、由 Server 拨入、经中继转发。上层统一为「mTLS → yamux 多路复用 → gRPC」，三种拓扑共用一套业务协议，覆盖「Agent 在内网/公网 × Server 出网/不出网」的全部组合（第 4 章）。首期实现 A、B 两种（D3），中继（C）按实际网络需要再做。Agent 必须与 Server 保持**双向实时长连接**：控制流（gRPC 双向流）上，Server 随时下发作业、调试、取消和配置，Agent 随时上报心跳和事件；调试的请求记录走每次调用单独的数据流，不挤占控制流；保活、断线检测和时延目标见 4.5 节。原来的离线摆渡（模式 D）因此取消（D58）。
4. **规则下发采用内容寻址快照**。模板和指纹按 sha256 存储，发布时生成快照清单；Agent 按差量同步、原子切换，并支持离线导入，内网 Agent 不需要访问 GitHub。
5. **安全默认收紧**。规则的完整性由平台签名的快照清单保证：Agent 只执行清单中列出、且 sha256 校验通过的规则（D7：不强制模板签名；code 和 javascript 协议模板按 nuclei 的强制要求签名）；headless、javascript、code 按 Agent 逐项授权（javascript 在 MVP 开放，D27），file、DAST 和 self-contained 不开放（D22）；gxx 规则用 `RulePolicy` 限制 raw、反连、sleep；目标范围（scope）由 Agent 侧强制执行，公网 Agent 和开放 javascript / code 的 Agent 必须启用操作系统层的出站控制（L4，D21）。
6. **测试工作台移植 GXX IDE 的交互**：表单与 YAML 双向编辑、Monaco 诊断、逐子规则证据、请求记录、CEL 调试。与 GXX IDE 不同的是，表单写回 YAML 时只改动对应的节点，没改的部分逐字节不变（8.6 节）。执行从本机改为在指定的远端 Agent 上，请求记录实时流式回传。nuclei POC 编辑器同样采用这套布局，并接入 nuclei 官方 JSON Schema 做补全和校验。
7. **两个引擎各自在独立进程中运行**。实测：在同一个 go.mod 中同时 import nuclei v3.11.1 和 gxx v1.8.1 会编译失败（v1.8.3 的 go.mod 与之相同）——gxx 带入的新版 zcrypto 删除了 nuclei 依赖的一个字段。即使用 replace 绕过，也总有一方跑在上游没有测试过的依赖组合上。因此 Agent 和 Server 都通过独立的执行器子进程调用 SDK（2.5 节；D1 已确认）。
8. **POC 危害等级只有四级**：超危、高危、中危、低危，对应 nuclei 的 `critical`、`high`、`medium`、`low`。`info`、`unknown` 和缺失都是 lint 错误（NL15），workflow 不需要危害等级（D31，8.13 节）。
9. **审核可以自动完成**：引擎校验和 lint 没有问题，并且每条有逻辑变化的规则都有一次绑定当前内容、结论为「命中」的测试时，变更集自动通过并发布。含高危特征（javascript 协议、`unsafe: true`、`intrusive` / `dos` 标签等）的变更集默认转人工审核（D38）。条件由管理员在「系统设置 → 审核策略」中配置（D28，8.8 节）。
10. **AI 助手**：一键生成 POC / 指纹草稿、按平台规范检查 YAML、按诊断修复，并且**生成后自动在线测试并按测试结果修正**，直到命中为止（D57）：测试在你预先指定的 Agent 和目标上运行，模型只能改 YAML，不能自己选目标或发包。支持 Anthropic Messages、OpenAI Chat Completions、OpenAI Responses 三种协议（D35），默认联网，不设配额，也不设单次请求的轮数、token、时长和联网次数上限（D42、D45、D47）。模型只产出草稿和建议，自己不能发包、保存或发布；它的结果和人工编写的一样，要经过校验、测试和审核（D32–D34，8.14 节）。
11. **测绘平台取目标做在线测试**（8.16 节，D55、D56）：规则库、编辑器和批量任务都能用测绘语句（模板自带的 `metadata.fofa-query`、`shodan-query`，或手写语句）查候选目标，勾选后直接对草稿做多目标在线测试。测绘目标大多是第三方公网主机，所以不走常规的目标范围，而是需要单独的「测试测绘目标」权限、只用公网区域的 Agent、按次填写授权依据、临时放行、全程审计，并且禁止对它们运行 `intrusive` / `dos` 规则（D56）。
12. **语法检查与高亮**（8.15 节）：YAML 本身和规则中嵌入的每一种语法——nuclei 的 DSL、`{{…}}` 表达式、正则、jq、XPath、十六进制、原始 HTTP 报文、JavaScript，gxx 的 CEL 和两种正则方言——都在执行器中用引擎自己的库检查，诊断定位到字符。XPath、`{{…}}` 表达式这类 nuclei 运行时才检查的内容，平台在保存时就查出来。Server 校验时不执行模板代码。编辑器按引擎的 YAML 版本和嵌入的语法分别着色。
13. **指纹联动 POC**（第 10 章，D65–D67）：指纹识别出产品后，自动对同一个目标跑这个产品关联的全部 POC，任务和在线测试都能用。POC 和指纹各按自己的格式写，通过厂商、产品等关联词模糊关联：能精确到产品就关联到产品，只能认出厂商的关联到该厂商的全部产品；关联自动计算、立即生效，可以人工排除或补充。

**决策进展**：最初的 17 项已于 2026-12-05 全部确认（第 18 章）。与原推荐不同的有 4 项：

- D7：不强制模板签名，完整性靠快照清单签名。
- D10：不设租户、不分项目，按全局角色授权。
- D11：数据访问用 GORM。
- D17：平台不做端口扫描，对接网络空间测绘平台获取目标（原定阶段 2，v1.0 由 D55 提前到 MVP 并接入在线测试）。

重写第 8 章时新增 2 项，已于 2026-12-05 确认，均采用推荐方案（18.5 节）：

- D18：规则原文以 PostgreSQL 为准，发布快照时可以同步一份只读 Git 镜像。
- D19：gxx 产品声明以平台产品库为编辑入口，修改时用一个变更集原子改写同产品的全部规则。

v0.5 核对时新增的 D20–D22 和 v0.6 新增的 D23–D34 已于 2026-12-06 确认（18.6、18.7 节）。与推荐不同、或在推荐基础上调整的有：

- D21：公网 Agent 和开放 javascript / code 的 Agent 都强制 L4（推荐只对 code 强制）。
- D23：POC 和指纹的测试必须在 Agent 上运行，并取消区域限制：所有 Agent 都能调试和执行保密规则，D15 的区域信任等级随之取消。
- D24：gxx 内置库首次导入作为基线直接发布；nuclei 官方库不整库导入（D29）。
- D26：保密分级改为平台内的查看权限：默认公开；保密规则只有提交人、管理员和有「查看保密规则」权限的角色能看到（v0.7 起负责人也能看到，D36）。
- D28：在「按风险审核」的基础上改为可配置的自动审核：测试通过、检查没有问题就自动通过。
- D29、D30：不同步 nuclei 官方库，模板按需导入；POC 采用 nuclei 格式加平台编写规范（规范内容由 D64 确定）。
- D31：危害等级只允许四级，不允许 `info`（推荐保留 `info` 给检测类模板）。
- D32：AI 助手支持 OpenAI 和 Claude 共三种协议，默认开启联网（推荐 Claude 与私有模型都支持）。
- D33：保密规则的内容可以发给外部模型，逐次确认并审计（推荐保密内容只用私有模型）。

v0.7 新增的 D35–D42 已于 2026-12-06 确认（18.8 节）。D35–D37 采用推荐；与推荐不同的有：

- D38：自动审核默认把含高危特征的变更集转人工（推荐是风险项默认全部关闭）。
- D39：测试有效期 30 天（推荐 7 天）。
- D40：code 模板单人人工审核（推荐双人）。
- D41：Windows 上做不到 L4 时，Windows Agent 也可以放在公网区域、授权 javascript，节点页标「无 L4」（推荐只放内网、不授权 javascript）。
- D42：保留 CVSS 一致性检查、请求量二次确认和 AI 阶段 2 的三项，取消 AI 配额；你同时补充了「语法都需要检测，yaml 高亮等细节」，设计见 8.15 节。

v0.8 新增的 D43–D48 已于 2026-12-06 确认（18.9 节）。D43、D44、D46–D48 采用推荐；与推荐不同的有：

- D45：去掉 AI 每次请求的轮数、token 和时长上限（推荐保留，可以在设置中调整）。

v0.9 第四轮细节核对新增的 D49–D54 已于 2026-12-06 确认（18.10 节），全部采用推荐：弃用的规则不再执行（D49）；发布过的规则只能弃用、不能删除（D50）；快照回滚后暂停自动生成（D51）；人工审核时可以移出个别成员（D52）；模板签名密钥轮换时自动重签（D53）；MVP 增加规则原文全文检索（D54）。

v1.0 按你重新校准的定位新增 D55–D58，已于 2026-12-06 确认（18.11 节），全部采用推荐：测绘平台接入 MVP 并支持在线测试（D55）；测绘目标用单独授权和临时放行（D56）；AI 生成后自动测试并修正（D57）；取消离线摆渡，Agent 必须双向实时连接（D58）。

v1.1 核对 v1.0 的细节时新增 D59、D60，已于 2026-12-06 确认（18.12 节），都采用推荐：做不到 L4 的 Windows Agent 不能测试测绘目标（D59）；AI 生成指纹时按命中比例判断测试是否通过，POC 仍是任一目标命中（D60）。

v1.2 深入核对四条主线时新增 D61–D63，已于 2026-12-06 确认（18.13 节）。D63 采用推荐：命中的调试保存命中的那一条请求和响应。与推荐不同的有：

- D61：请求测试可以用测绘目标，不限 URL / Raw 模式和方法（推荐只允许 GET、HEAD）。
- D62：AI 自动测试只看命中，不因弱匹配器警告判为没通过（推荐把弱匹配器警告算作没通过）。

v1.3 按你的要求，把此前「待你提供」的事项拆成选项由你决定，同时落实你提出的 POC 与指纹联动、规则导出和 gxx 新版本适配，新增 D64–D70，已于 2026-12-07 确认（18.14 节）。D66、D67、D69、D70 采用推荐（D70：项目定名 RuleForge，组件和 Redis 键前缀改为 `rf`）；其余几项：

- D64：POC 编写规范逐项确定，11 项中 3 项与推荐不同——自研模板按厂商 / 产品分目录（推荐与官方库一样按协议 / 类别 / 年份）、匹配条件不额外规定（推荐至少两层）、`author` 写团队名（推荐写个人账号）。
- D65：指纹联动 POC 在 MVP 实现，任务和在线测试都能联动（推荐只在任务中联动），推翻 D20 的「联动执行不排期」。
- D68：测绘数据源按你手上的账号定为 fofa、hunter、quake、zoomeye 国内站和国际站、shodan，并按你的补充增加海外的 censys。

---

## 1. 需求理解与范围

### 1.1 目标

> **定位**：平台的核心资产是 YAML 规则（nuclei POC 模板和 gxx 指纹规则）。Agent 和批量任务服务于「验证规则是否正确」以及「用规则去识别、验证目标」。范围上的取舍以此为准。

| 编号 | 目标 | 说明 |
|---|---|---|
| G1 | POC 管理（核心） | nuclei YAML 模板的编写、分层校验（语法 / 结构 / 编译 / lint / 库级 / 样本）、版本与差异、审核、签名、引用分析（workflow、helpers、导入文件）、按需导入（D29）与导出、危害等级四级（D31）、弃用（D49，第 8 章） |
| G2 | 指纹管理（核心） | gxx YAML 规则与产品库的管理：分层校验、产品声明跨文件一致性、分类检索（10 个维度，同 GXX IDE）、ID 改名映射、导入导出、gxx 内置库的上游同步（第 8 章） |
| G3 | 测试工作台（核心） | 在线编写并调试 POC / 指纹：指定 Agent 和目标运行，查看请求响应、匹配证据、提取值、OOB 交互；目标可以手工填写，也可以从网络空间测绘平台按测绘语句拉取后勾选，对多个目标在线测试（D55、D56，8.16 节） |
| G4 | 分布式 Agent | 作为规则的测试执行器，可部署在内网或公网；支持多网络区域、多 Agent 分担作业、断线续传、远程升级（阶段 2） |
| G5 | 验证与批量执行 | 样本回归（衡量规则质量）、批量指纹识别、批量 POC 验证；指纹联动 POC：识别出产品后自动跑这个产品关联的 POC，任务和在线测试都能用（D65，第 10 章） |
| G6 | 离线可用 | Server 不出网时平台功能完整可用（gxx 内置库更新改走离线包，或借道可出网的 Agent；nuclei 模板上传导入）。AI 助手需要能访问模型服务（8.14 节） |
| G7 | AI 助手（核心） | 一键生成 POC / 指纹草稿、按平台规范检查 YAML、按诊断修复；生成后在指定的 Agent 和目标上自动在线测试，按测试结果修正到命中（D57）；生成结果走与人工编写相同的校验、测试和审核（8.14 节，D32–D34） |

### 1.2 非功能需求

| 类别 | 要求 |
|---|---|
| 规则保真 | 规则原文按字节保存和下发；平台不做任何隐式的格式化、重新序列化或换行转换（8.1 节 Y1） |
| 实时通信 | Agent 与 Server 之间保持双向实时长连接（mTLS + yamux + gRPC 双向流，第 4 章）：Server 随时下发作业、调试、取消和配置，Agent 随时上报心跳、事件和请求记录；调试的请求记录亚秒级流式回传。不支持没有实时连接的离线摆渡（D58） |
| 安全 | Agent 双向认证；只执行平台签发的内容；目标范围强制（测绘目标按 D56 单独授权并临时放行）；全量审计；敏感信息加密存储 |
| 可用性 | Server 默认单实例，重启后 Agent 自动重连，作业状态从 PG 恢复；Agent 断线后继续执行已领取的作业并缓存结果，恢复后补传。多副本不排期（6.5 节） |
| 性能 | 单个 Agent 的并发和速率可调；结果批量入库；IDE 调试请求记录实时推送（亚秒级） |
| 可维护 | 引擎（nuclei/gxx）升级不影响平台协议；Agent 上报引擎版本与能力，Server 按能力调度 |
| 可移植 | Agent 为单文件分发，支持 Linux/Windows（amd64/arm64）（D16） |

### 1.3 部署场景约束（来自需求）

- Agent：**内网**（与目标同网段，可能不出网）或 **公网**（云主机，可出网）。
- Server：**可能出网，也可能不出网**；可能对外暴露端口，也可能不暴露。
- 由此推出：Server 不能假设自己能访问 GitHub、公网 OAST、目标网络或 Agent；Agent 也不能假设自己能访问 Server。第 4 章给出完整的可达性矩阵和对应的连接模式。

### 1.4 首期不做（Non-goals，可扩展）

- 资产发现、端口扫描：平台自身不做（D17）。目标靠手工导入，或从网络空间测绘平台按测绘语句拉取（D55 起进入 MVP，8.16 节）；平台不做资产台账，拉取的目标只作为测试用的候选目标。
- 完整的漏洞运营闭环（工单、修复跟踪）。首期只做验证结果的记录与确认（真阳/误报标注）。
- 离线摆渡（原连接模式 D）：取消（D58）。Agent 必须能与 Server 保持双向实时连接，物理隔离、完全没有网络连接的环境不支持。
- DAST/模糊测试编排（nuclei 支持 `DASTMode()`，首期不开放）。
- 执行与目标无关的模板：file 协议模板读取的是 Agent 本机文件，不执行；self-contained 模板只管理、不执行（D22，12.4 节）。
- 按识别出的产品版本挑选 POC：指纹联动按产品选 POC（D65），不按版本过滤——gxx 能给出产品版本，但 POC 没有机器可读的影响版本范围（10.5 节）。
- nuclei 官方模板库的上游同步（D29）：官方模板按需导入，导入后作为平台自己的规则管理，不跟踪上游。

---

## 2. 调研结论

> 调研来源：nuclei 源码（GitHub MCP，tag v3.11.1）；gxx 源码（main 分支 2026-12-04，README 标注 v1.8.1）；2026-12-07 复核 gxx v1.8.3：与 v1.8.1 相比只改了版本号、IDE 和构建（2.3 节）。
> 说明：GitHub MCP 访问 `cyberspacesec` 组织被拒（403，该组织禁止有效期超过 366 天的 fine-grained PAT），gxx 源码改为通过 codeload 下载 zip 读取。

### 2.1 版本基线（2026-12-04）

| 组件 | 版本 | 发布时间 | 备注 |
|---|---|---|---|
| nuclei | v3.11.1 | 2026-08-08 | go.mod `go 1.26`；SDK 路径 `github.com/projectdiscovery/nuclei/v3/lib` |
| nuclei-templates | v10.5.3 | 2026-11-27 | 官方模板库，含 `helpers/` 载荷与字典文件 |
| gxx | v1.8.3 | 2026-12-04 | go.mod `go 1.27.0`，toolchain go1.27.4；SDK 路径 `github.com/cyberspacesec/gxx/sdk`；内置 2,348 条规则；引擎、SDK、内置库与 v1.8.1 逐字节相同（2.3 节） |
| interactsh | v1.4.1 | 2026-09-30 | OOB 服务，可自建 server |
| Vue | 3.5.47 | — | npm latest |
| ant-design-vue | 4.2.6 | 2024-11-11 | npm latest；**此后两年无新版本**，见风险 R7 |
| monaco-yaml | 5.5.1 | — | 可加载 nuclei 的 JSON Schema |
| nuclei JSON Schema | `nuclei-jsonschema.json` | 随 v3.11.1 | 位于 nuclei 仓库根目录，63 KB，可直接用于编辑器补全和校验 |

### 2.2 nuclei v3 SDK

#### 2.2.1 API 总览（已验证：`lib/sdk.go`、`lib/multi.go`、`lib/config.go`）

| 类别 | API | 说明 |
|---|---|---|
| 单实例引擎 | `NewNucleiEngineCtx(ctx, opts...)` | 支持全部选项。`LoadTargets`、`LoadTargetsFromReader`、`LoadTargetsWithHttpData`（burp/openapi/swagger 等）、`ExecuteCallbackWithCtx(ctx, cb...)` |
| 并发安全引擎 | `NewThreadSafeNucleiEngineCtx(ctx, opts...)` | `ExecuteNucleiWithOptsCtx(ctx, targets, opts...)` 可并发调用；每次调用新建临时执行对象，按调用重新加载模板（共享元数据索引） |
| 结果回调 | `WithResultCallback(cb)` | **v3.11.1 起**，在并发安全引擎上按单次执行隔离（PR #7587），与 `GlobalResultCallback` 叠加 |
| 模板解析 | `ParseTemplate([]byte)` | 从字节解析并编译模板；`template.Verified` 表示签名是否有效 |
| 模板签名 | `SignTemplate(signer, data)` | 用平台密钥签名（ECDSA P-256，nuclei 原生格式，签名以注释追加在文件尾） |
| 过滤 | `WithTemplateFilters{Severity, Tags, IDs, ProtocolTypes, TemplateCondition, ...}` | 按严重度、标签、ID、协议、DSL 条件筛选模板 |
| 模板来源 | `WithTemplatesOrWorkflows{Templates, Workflows, RemoteTemplates, TrustedDomains}` | **从文件路径加载**（经 Catalog） |
| 自定义目录 | `WithCatalog(catalog.Catalog)` | Catalog 接口：`OpenFile / GetTemplatePath / GetTemplatesPath / ResolvePath` |
| 网络 | `WithNetworkConfig{Timeout, Retries, MaxHostError, Interface, SourceIP, InternalResolversList, ...}` | 并发安全模式下只能在创建时设置 |
| 速率/并发 | `WithGlobalRateLimitCtx`、`WithConcurrency{TemplateConcurrency, HostConcurrency, ...}` | `RuntimeConfig.RateLimitHost` 不会应用到引擎（源码注释明确说明） |
| OOB | `WithInteractshOptions{ServerURL, Authorization, PollDuration, NoInteractsh, ...}` | 默认使用公网 `oast.*` 服务器 |
| 调试 | `EnableMatcherStatus()` | 未命中也回调，便于 IDE 展示「为什么没命中」 |
| 输出 | `UseOutputWriter(output.Writer)` | 自定义 Writer，可拦截 `Write`、`WriteFailure`、`Request`（逐请求 trace）、`WriteStoreDebugData`（逐请求报文） |
| 协议开关 | `EnableCodeTemplates()`、`EnableHeadlessWithOpts()`、`EnableFileTemplates()`、`EnableSelfContainedTemplates()`、`DASTMode()` | 默认关闭的高危或特殊协议 |
| 签名强制 | `SignedTemplatesOnly()` | 只加载签名有效的模板 |
| 沙箱 | `WithSandboxOptions(allowLocalFileAccess, restrictLocalNetworkAccess)` | 限制本地文件访问和内网访问 |
| 更新 | `DisableUpdateCheck()` | 关闭模板自动更新（见 2.2.3 第 1 条） |
| 临时目录 | `WithTemporaryDirectory(dir)` | SDK 临时文件放到指定目录，Close 时清理 |

**并发安全模式下不支持的选项**（返回 `ErrOptionsNotSupported`，已验证）：`WithProxy`、`UseOutputWriter`、`UseStatsWriter`、`WithVerbosity`、`EnableStatsWithOpts`、`WithSandboxOptions`、`WithTemplateUpdateCallback`；`WithInteractshOptions` 和 `WithNetworkConfig` 只能在创建时设置。
→ **结论**：IDE 调试（需要自定义 Writer 采集报文）和需要独立代理或沙箱参数的任务，必须用「单实例引擎、一次任务一个实例」；批量扫描可以用「并发安全引擎 + 单次结果回调」。

#### 2.2.2 结果数据（已验证：`pkg/output/output.go`）

`ResultEvent` 的主要字段：`TemplateID`、`TemplatePath`、`Info`（名称/严重度/标签/分类/元数据）、`MatcherName`、`ExtractorName`、`Type`、`Host`、`Port`、`Scheme`、`URL`、`Path`、`Matched`、`ExtractedResults`、`Request`、`Response`、`CURLCommand`、`Interaction`（OOB 交互详情）、`MatcherStatus`、`IP`、`Timestamp`、`Error`、模糊测试相关字段。

`output.Writer` 接口：`Write(*ResultEvent)`、`WriteFailure(*InternalWrappedEvent)`、`Request(templateID, url, requestType, err)`、`WriteStoreDebugData(host, templateID, eventType, data)`、`RequestStatsLog`、`ResultCount`、`Colorizer`、`Close`。

- 开启 `Options.StoreResponse` 后，http、dns、network、ssl、javascript、code、headless 各协议都会调用 `WriteStoreDebugData` 传入完整报文。自定义 Writer 在内存中接住即可，不落盘。**这是 IDE「请求记录」面板的数据来源**（待 PoC 验证报文格式的解析方式）。
- 官方 `StandardWriter` 默认会脱敏 `Authorization`、`Proxy-Authorization`、`Cookie`、`Set-Cookie`、`X-Api-Key`。自定义 Writer 绕过了它，**平台必须自己实现脱敏**。

#### 2.2.3 关键约束与坑（直接影响架构）

| # | 发现 | 依据 | 对策 |
|---|---|---|---|
| N1 | SDK 初始化时**无条件**请求一次 `https://api.pdtm.sh/api/v1/tools/nuclei`（每进程一次，带重试，错误被忽略）。`DisableUpdateCheck()` 只能阻止后续的模板自动下载 | `pkg/installer/versioncheck.go`、`lib/sdk_private.go` | Agent 启动时预热一次引擎；离线环境把 `api.pdtm.sh` 解析到黑洞地址，确保快速失败；永远调用 `DisableUpdateCheck()` |
| N2 | 模板按**文件路径**加载。workflow 中的模板路径依次在当前目录、全局模板目录（`config.DefaultConfig.GetTemplateDir()`）中查找，不使用 Catalog 的目录。附属文件（helpers 字典与载荷、code / javascript 导入文件）只允许读取全局模板目录内的文件，并且**拒绝硬链接**（链接数大于 1，Linux 和 Windows 都检查） | `pkg/catalog/disk/path.go`、`pkg/types/types.go`、`pkg/utils/filepath/`、`pkg/protocols/common/protocolstate/file.go` | Agent 把快照**物化为目录树**：官方模板保持原相对路径放在根目录；附属文件复制，不用硬链接或符号链接。执行器调用 `SetTemplatesDir(快照根目录)`，工作目录也设为快照根目录。这些都是进程级状态，所以一个执行器进程只绑定一个快照（5.4、5.6 节；V2 实测） |
| N3 | `config.DefaultConfig` 是进程级全局状态，会读写 `~/.config/nuclei`；`.nuclei-ignore` 中的标签会被追加进 `ExcludeTags` | `lib/helper.go`、`lib/sdk_private.go` | 执行器进程设置独立的 `HOME` / `XDG_CONFIG_HOME`，并在其中放一个空的 `.nuclei-ignore`；默认排除由平台在生成任务的规则清单时自己应用（8.10 节），显式勾选的模板不会被 nuclei 跳过 |
| N4 | 协议状态（拨号器、网络策略）按 `ExecutionId` 隔离；`DefaultOptions()` 为每个实例随机生成 ExecutionId | `pkg/types/types.go`、`protocolstate/state.go` | 同一进程内可以同时存在多个网络配置不同的引擎实例 |
| N5 | interactsh 默认连公网 `oast.*` | `interactsh/options.go` | 每个网络区域自建 interactsh-server，由 Server 下发 `ServerURL` 和 `Token`（第 11 章） |
| N6 | code 和 javascript 协议的模板未签名或签名无效时，会被加载器跳过（javascript 这一条见 `IsUnsignedJavascriptTemplate`）；默认信任 PD 官方证书，加上环境变量 `NUCLEI_USER_CERTIFICATE` 或 keys 目录中的用户证书；可调用 `signer.AddSignerToDefault()` 追加 | `pkg/templates/signer/*`、`pkg/catalog/loader/loader.go`、`pkg/templates/templates_utils.go` | Agent 启动时注入平台证书，使平台签名的 code / javascript 模板能通过校验；不启用 `SignedTemplatesOnly()`（D7），其余模板的完整性由快照清单签名保证 |
| N7 | 编译后的模板占内存较多，Close 时会清理解析缓存；SDK README 明确提示「API 仍会有破坏性变更」「作为服务运行存在安全风险」 | `lib/sdk.go`、`lib/README.md` | Agent 侧引擎实例要池化并定期回收；引擎升级必须跑回归（8.11 节）；引擎调用收敛在适配层内 |
| N8 | `WithProxy` 在并发安全模式下不可用；代理在 SDK 中的实际生效路径需要确认 | `lib/config.go` | 出站控制分三层：目标预过滤、引擎内网络策略、系统层防火墙（第 12.5 节），不依赖代理 |
| N9 | nuclei 自带测绘平台取目标的能力：`GetTargetsFromUncover` 按查询语句取目标，`GetUncoverTargetsFromMetadata` 直接扫描模板 `info.metadata` 中所有以 `-query` 结尾的键，把键名前缀当作引擎名（`shodan-query` → shodan），逐个查询并把结果作为扫描输入。查询在引擎进程内发出，需要引擎所在主机出网和 API 密钥 | `pkg/protocols/common/uncover/uncover.go`；`uncover` v1.2.1 `sources/agent/` | **不使用引擎内置的 uncover**：它在引擎进程内直接拉取并立即扫描，绕过平台的候选目标确认、授权依据和临时放行（D56），而且会要求 Agent 出网并持有 API 密钥。改由 Server（或借道可出网的 Agent）调用测绘平台接口，结果进入候选列表，由用户勾选后作为显式目标下发（8.16 节） |

### 2.3 gxx v1.8.3 SDK

> **v1.8.3 复核（2026-12-07）**：gxx 在 v1.8.1 之后于 2026-12-04 发布了 v1.8.2、v1.8.3。逐文件比对 v1.8.3 tag 与本方案依据的 v1.8.1 源码：识别引擎（`pkg/`、`types/`）、内置指纹库（`fingerYaml/`）、SDK 代码和格式文档（《指纹规则格式说明》《指纹数据与验证》等）完全相同，只有 `sdk/metadata.go` 的 `Version` 常量从 `1.8.1` 改为 `1.8.3`；其余改动是 GXX IDE 的 Windows 适配（普通用户权限启动、低完整性目录的提示等）、Windows 持续集成和构建文档。根模块的 `go.mod` 没有变，附录 B 的依赖冲突结论不变。平台据此把依赖升到 `sdk@v1.8.3`；引擎版本号变了，按 8.9 节对 gxx 全库重跑 L1–L5（规则语义没有变，结论应当相同，正好用来验证重跑流程）。重读 SDK 和各篇文档时补上两处设计遗漏，见 2.3.2 节的 X6、X7。

#### 2.3.1 API 总览（已验证：`sdk/sdk.md`、`sdk/*.go`）

| 类别 | API | 平台用途 |
|---|---|---|
| 引擎 | `NewEngine(ctx, opts...)`、`Close()` | 实例隔离：规则、缓存、HTTP 客户端、Cookie、限流、反连配置互不影响；多个实例可在同一进程共存 |
| 扫描 | `Scan` / `ScanWith` / `ScanBatch` / `ScanCallback` / `ScanIterator(iter.Seq)` | 批量识别用 `ScanIterator`（流式读入目标、按并发预算拉取） |
| 调试 | `DebugRule(ctx, target, ruleID, ScanObserver(...))` | IDE：逐子规则的结论、证据、输出、失败阶段和全部请求记录 |
| 求值 | `EvaluateExpression(ctx, ExpressionInput)` | IDE CEL 调试：在记录下来的响应上离线求值，不重新发包 |
| 请求测试 | `SendRequest(ctx, HTTPRequest, RequestOptions)` | IDE 请求测试页（URL 模式或 Raw 报文） |
| 校验 | `ValidateRule(content, ValidateOptions{Strict, Policy})` | **纯本地、不发包**：入库前严格校验，返回带行列号的诊断 |
| 元数据 | `InspectRule(content, opts)`、`RuleCatalog(ctx)`、`ProductCatalog()` | 指纹库分类、统计，产品目录 |
| 规则来源 | `WithRuleFS(fs.FS, root)`、`WithFingerOptions`、`LoadFingerOptions`（热加载，原子发布快照） | Agent 从本地快照或内存加载规则；规则版本变更时热切换 |
| 产品与质量 | `WithProductCatalog`、`WithRuleAssessments`（按规则 ID + SHA256 绑定样本记录）、`WithRuleSourceVersion` | 平台的产品覆盖和样本验证结果可以回灌进引擎 |
| 安全策略 | `WithNetworkPolicy{Dial, CheckTarget, Redirect, WrapTransport}`、`WithRulePolicy{AllowTypes, AllowRaw, AllowReverse, AllowSleep, MaxRules, MaxSubRules}` | 目标范围强制、防 SSRF、限制规则能力 |
| 完整性 | `ScanEvaluationReport`、`EvaluationReport.Complete` | 区分「未命中」和「没能完整求值」，避免把网络失败当成未命中 |
| 限速 | `WithGlobalRateLimit` / `WithGlobalRatePerMinute` / `WithRateLimit`（每主机）/ `WithRateLimitPerPort` | 任务级、主机级的礼貌扫描 |
| 输出 | `Writer` 接口、`WithWriter` | Agent 实现一个上报 Writer |

#### 2.3.2 关键约束

| # | 发现 | 对策 |
|---|---|---|
| X1 | 反连：Ceye 查询地址在源码中写死为 `http://api.ceye.io/v1/records`（`pkg/cel/celprogram.go:470`），内网用不了；JNDI 反连的主机和端口可配置 | 指纹默认禁用反连（`RulePolicy.AllowReverse=false`）；需要时选 D9 的方案 |
| X2 | 同一产品 ID 在整个规则集中的声明必须完全一致，否则加载失败（`ProductConflictError`） | 平台保存规则时做**全库**一致性检查，不只校验单个文件 |
| X3 | 正文读取默认上限 512 KiB；规则使用了被截断的响应时，求值报告记为 `budget` | 任务可配置 `WithBodyLimit`；结果展示「结论不完整」标记 |
| X4 | `Exchange` 回调串行执行；记录中的切片和映射只读，可能共享内存 | 采集时深拷贝，再异步上报 |
| X5 | 需要 Go 1.27.0+ | 与平台基线一致 |
| X6 | JARM 只在 `WithJARM(true)` 时计算（向 HTTPS 目标另发 10 个 TLS 探测），引擎不会因为规则用到 `response.jarm` 而自动开启；没开时这个变量是空串，规则静默不命中（`pkg/runner/navigate.go:147`）。内置库没有规则用到它，只有自研规则会碰到 | 快照或调试草稿中有规则的表达式用到 `response.jarm` 时，执行器开启 `WithJARM(true)`（5.5 节）；lint GL12 提示这类规则每个 HTTPS 目标多发 10 个探测 |
| X7 | 目标没写协议时由 gxx 自己确定：80 端口只试 http，443 只试 https，其余先 https 后 http；入口的 30x 总是跟随，可以去往其他主机、协议和端口（《资产与跳转》） | 候选目标没标协议时不再按端口猜，交给引擎探测（8.16.3）；跳出范围的一跳由 `NetworkPolicy.Redirect` 停下、由 `CheckTarget` 拒绝（5.5、12.5 节） |

### 2.4 GXX IDE 设计要点（测试工作台的参考对象）

GXX IDE 由 Wails v2 + Gin + Vue 3 + Monaco + Shiki 构成，有三个页面：

| 页面 | 关键交互 | 后端 SDK 调用 |
|---|---|---|
| 指纹编辑 `/finger` | 三栏布局：可视化表单 ↔ YAML 预览（Monaco，诊断以波浪线标出）↔ 运行结果（子规则 / 请求记录 / CEL 调试三个标签页）；顶栏：新建、打开、从指纹库打开、保存、另存为、校验状态横幅、运行按钮；目标配置栏：目标、证书校验、超时、代理 | `ValidateRule`（严格模式）、`DebugRule` + `ScanObserver`、`EvaluateExpression` |
| 指纹管理 `/library` | 10 个分类维度（厂商、产品、分类、标签、作者、请求类型、身份、可信度、校验状态、目录）；统计；跨文件问题（重复 ID、产品冲突）；Monaco 源码编辑；新建规则骨架 | `InspectRule`（逐文件） |
| 请求测试 `/request` | URL 模式 / Raw 模式；响应头按服务器顺序展示；正文可切换 UTF-8 / Hex / Base64；展示证书、标题、Server、favicon 哈希 | `SendRequest` |

值得沿用的细节：
- **打开再保存不改变规则的语义**：可视化匹配器只在能完整还原原表达式时使用，否则回退到高级 CEL 模式。但要注意，它保证的只是语义：`formToYaml` 先从表单模型拼出一个对象，再用 `yaml` 包的 `stringify` 整体生成文件，所以已有文件的注释、键顺序和引号写法都会变，字节也随之改变。平台在这一点上做了改进（8.6 节）。
- **请求可取消**：所有调用接收 `AbortSignal`，过期响应不覆盖新结果。
- **状态保留**：切换页面时保留未保存的规则和运行结果。
- **统一响应格式** `{code, message, data}`；Swagger 文档。

平台化需要做的改造：多用户和权限；规则存在数据库而不是本地目录；执行改为在选定的远端 Agent 上，请求记录流式推送；草稿自动保存；审计。具体见第 9 章。

### 2.5 两个 SDK 同进程的依赖兼容性

**结论：在同一个 go.mod 里同时 import 两个 SDK，编译失败（已实测）。** 用 `replace` 或升级依赖可以让它编译通过，但得到的是两个上游都没有测试过的依赖组合。

**为什么「直接调用 SDK」也会冲突**：Go 的模块系统在一次构建中，每个模块路径只保留一个版本（最小版本选择 MVS：取所有依赖方要求的最高版本），不像 Java 的 shade 那样能给每个 SDK 各带一份依赖。两个 SDK 共用大量 projectdiscovery 系的 v0.x 库，而 v0.x 不受语义化版本的兼容约束，新版本可以删除 API。另外，版本选择依据的是各模块 go.mod 中的依赖声明，而不是你实际调用了哪些函数：只调用 gxx 的指纹接口，也会把 gxx 依赖链上声明的版本带进整个程序。

**实测条件**：go1.27.4 windows/amd64；探针程序同时 import `nuclei/v3/lib`（v3.11.1）和 `gxx/sdk`（v1.8.1）。gxx v1.8.1 从 Go 模块代理正常下载，没有用本地源码替换，结果反映的就是已发布版本。复现步骤见附录 B。

**失败链路**：

```
gxx v1.8.1 ─requires─► projectdiscovery/rawhttp v0.3.0          （nuclei 锁定的是 v0.1.91）
                         └─requires─► zmap/zcrypto 2026-09-06     （nuclei 锁定的是 2024-08-03）
MVS 取最高版本 ⇒ 整个程序只能用 zcrypto 2026-09-06
nuclei v3.11.1 ─requires─► projectdiscovery/tlsx v1.2.2
                         └─ ztls/ja3/ja3.go 第 63、175 行访问 ClientHello/ServerHello.NextProtoNeg
                            ⇒ 新版 zcrypto 已删除该字段 ⇒ 编译失败
```

```
# github.com/projectdiscovery/tlsx/pkg/tlsx/ztls/ja3
tlsx@v1.2.2/pkg/tlsx/ztls/ja3/ja3.go:63:17: clientHello.NextProtoNeg undefined (type *"github.com/zmap/zcrypto/tls".ClientHello has no field or method NextProtoNeg)
tlsx@v1.2.2/pkg/tlsx/ztls/ja3/ja3.go:175:17: serverHello.NextProtoNeg undefined (type *"github.com/zmap/zcrypto/tls".ServerHello has no field or method NextProtoNeg)
```

**就算能编译，nuclei 实际运行的依赖也已经被换掉了**。下表对比合并构建后的实际版本和 nuclei v3.11.1 自己锁定的版本：

| 依赖 | nuclei v3.11.1 锁定 | gxx v1.8.1 要求 | 合并构建实际使用 | 对 nuclei 的意义 |
|---|---|---|---|---|
| projectdiscovery/rawhttp | v0.1.91 | v0.3.0 | **v0.3.0** | `unsafe: true` 原始请求的实现 |
| projectdiscovery/fastdialer | v0.5.14 | （间接）v0.5.26 | **v0.5.26** | 所有网络协议的拨号层 |
| projectdiscovery/utils | v0.11.1 | （间接）v0.11.10 | **v0.11.10** | 公共工具库 |
| projectdiscovery/retryablehttp-go | v1.3.21 | （间接）v1.3.31 | **v1.3.31** | HTTP 客户端 |
| projectdiscovery/wappalyzergo | v0.2.91 | v0.3.9 | **v0.3.9** | 技术栈识别 |
| zmap/zcrypto | 2024-08-03 | （间接）2026-09-06 | **2026-09-06** | TLS 握手和证书解析 |

这些都处在扫描结果正确性的关键路径上。

**绕过办法**（均已实测能编译）：

| # | 做法 | 编译 | 代价 |
|---|---|:---:|---|
| W1 | 升级 tlsx：`go get github.com/projectdiscovery/tlsx@v1.5.1` | ✅ | 连带升级 14 个依赖（fastdialer v0.5.26→v0.6.3、goflags v0.1.75→v0.2.1，以及 utils、retryablehttp-go、networkpolicy、zcrypto 等），nuclei v3.11.1 跑在一套它从未测试过的依赖上 |
| W2 | 回退 zcrypto：`replace github.com/zmap/zcrypto => github.com/zmap/zcrypto v0.0.0-20240803002437-3a861682ac77` | ✅ | gxx 用到的 rawhttp v0.3.0 跑在它从未测试过的旧版 zcrypto 上；这条 replace 需要长期维护 |
| W3 | 让 gxx 对齐 nuclei 的依赖版本（修改 gxx 的 go.mod） | 未测 | 需要 gxx 上游配合；两个上游各自演进，每次升级都要重新对齐 |

**本次没有验证的内容**：编译通过只说明 API 签名对得上，不说明行为一致。合并后程序的运行期行为（初始化阶段的全局注册冲突、扫描结果是否一致）这次没有验证。D1 已选 P2，两个 SDK 不会合并构建，这项验证不再需要。

**对架构的影响**：同进程方案（P1）能做，但很脆弱。今后每次升级 nuclei 或 gxx，冲突都可能重新出现，而且不一定表现为编译错误，也可能表现为扫描结果的静默差异。D1 的推荐由此而来（见 5.1 节）。

### 2.6 网络空间测绘平台（D55、D56）

**引擎侧已有的能力**（已验证，见 N9）：nuclei 依赖 `projectdiscovery/uncover` v1.2.1，内置 19 个数据源 （`binaryedge`、`censys`、`criminalip`、`daydaymap`、`driftnet`、`fofa`、`google`、`greynoise`、`hunter`、`hunterhow`、`nerdydata`、`netlas`、`odin`、`onyphe`、`publicwww`、`quake`、`shodan`、`shodanidb`、`zoomeye`）。平台不使用引擎内置的取目标通路（N9 的对策），但**沿用同一套引擎名和查询语句的写法**，这样模板里的测绘语句不需要改写。

**模板自带的测绘语句**（官方库 v10.5.3 实测统计，按 `info.metadata` 中的键计数）：

| 键 | 模板数 | 占比 | MVP 是否接入 |
|---|---:|---:|---|
| `shodan-query` | 6,306 | 44.2% | 是 |
| `fofa-query` | 3,961 | 27.7% | 是 |
| `google-query` | 1,168 | 8.2% | 否（搜索引擎语法，不返回主机和端口，只在界面上展示） |
| `zoomeye-query` | 63 | 0.4% | 是 |
| `censys-query` | 25 | 0.2% | 是（D68）；这些语句是 Censys 旧版搜索语法，能否原样提交新平台接口待 V15 |
| `hunter-query` | 20 | 0.1% | 是 |
| `quake-query`、`daydaymap-query`、`netlas-query` | 0 | — | quake 接入（国内常用，手写语句）；其余按需 |

MVP 接入 6 个数据源、7 个适配器（D68）：**fofa、hunter、quake、zoomeye（国内站、国际站各一个）、shodan、censys**。接口地址以 uncover v1.2.1 的实现为准（`https://fofa.info/api/v1/search/all`、`https://hunter.qianxin.com/openApi/search`、`https://quake.360.net/api/v3/search/quake_service`、`https://api.zoomeye.ai/v2/search`（国际站）、`https://api.shodan.io/shodan/host/search`；censys 用 Censys 新平台的全局数据搜索接口，认证为组织 ID 加个人访问令牌，uncover 通过 `censys-sdk-go` 调用）。zoomeye 国内站（zoomeye.org）不在 uncover 中，按它的官方文档实现。每个数据源一个适配器，返回统一的候选目标结构（`host`、`ip`、`port`、`protocol`、`title`、`banner`、`source`、`raw`）。密钥、配额和返回字段的实测放在 V15。uncover 支持的其余海外主机搜索源（netlas、criminalip、onyphe 等）按需增加；google、publicwww 是网页或源码搜索，greynoise 是扫描器情报，shodanidb 只能按 IP 反查，都不作为测试目标的来源。

**gxx 侧**：gxx 规则的 `info.metadata` 引擎只透传、不参与匹配（已验证 `pkg/finger/yaml.go` 的 `Info.Metadata`），内置库的 2,348 条规则中没有一条带测绘语句（`fingerYaml/` 下只有 `tags` 里出现 `fofa`，表示规则来源，不是查询语句）。所以指纹规则的测绘语句由用户在页面上手写，平台可以把它作为 `metadata.fofa-query` 等键保存到规则里（lint 不要求）。

**为什么不让 Agent 自己查**：测绘平台的密钥是组织级凭据，配额有限；Agent 可能部署在不可信区域。所以查询只在 Server 发起。Server 不出网时，向管理员标记为「可借道」的公网 Agent 发即时调用 `recon_fetch`，由它代发请求、回传原始响应；结果实时返回，不走批量任务队列（用户在页面上等着看候选目标）。**代发的 Agent 必然接触到这次查询的凭据**：fofa、hunter、shodan 的密钥在请求参数里，quake、zoomeye、censys 的在请求头里，没有办法让 Agent 发出请求却看不到密钥。限制措施见 8.16.5 节，残余风险记为 R21。

---

## 3. 总体架构

### 3.1 逻辑架构

```
                    ┌──────────────────────── 管理域 ────────────────────────────┐
                    │                                                            │
 浏览器 ─HTTPS──►   │  ┌───────────────────────── rf-server（单实例）────────────┐ │
 Vue3+AntDV+Monaco  │  │ API 层：REST /api/v1 · SSE（实时）· OpenAPI             │ │
                    │  │ 业务模块：认证/RBAC · POC 库 · 指纹库 · 产品库 · 样本库  │ │
                    │  │          任务中心 · 结果 · 网络区域/OOB · 同步/更新 · 审计│ │
                    │  │          变更集与审核 · 快照 · 调试会话 · 测绘 · lint   │ │
                    │  │ Agent Gateway：mTLS · yamux · gRPC（Agent 拨入 / 拨出 Agent）│◄───┐
                    │  │ Scheduler：作业分片与派发（PG 队列）                     │ │   │
                    │  │ Worker：导入/校验/签名/索引/回归触发（asynq 后台队列）   │ │   │
                    │  │ Engine Runner：nuclei/gxx 的解析、校验、签名（本地进程）  │ │   │
                    │  └──────────┬──────────────────┬──────────────────┬───────┘ │   │
                    │       PostgreSQL            Redis          (可选) MinIO/S3   │   │
                    └────────────────────────────────────────────────────────────┘   │
                                                                                      │
      ┌────────────── 网络区域 A（内网）──────────────┐   ┌──── 网络区域 B（公网/DMZ）────┐ │
      │ rf-agent × N ──── 模式 A：Agent 主动拨出 ─────┼───┼──────────────────────────────┼─┤
      │   ├─ 引擎：nuclei · gxx                       │   │ rf-agent ◄─ 模式 B：Server 拨入 ┼─┤
      │   ├─ 本地快照库 · 结果暂存 · 出站守卫           │   │ rf-relay（模式 C，按需）◄──────┼─┘
      │ interactsh-server（区域 A 的 OOB）            │   │ interactsh-server（区域 B）     │
      │ 目标资产 ◄── 扫描流量 ──                      │   │ 目标资产 ◄── 扫描流量 ──         │
      └──────────────────────────────────────────────┘   └───────────────────────────────┘
      物理隔离区域：不支持（D58 取消离线摆渡；需要时在隔离区内单独部署一套平台）
```

### 3.2 组件职责

| 组件 | 职责 | 关键技术 |
|---|---|---|
| Web 控制台 | POC/指纹/产品/样本管理、测试工作台（含 AI 助手）、审核中心、任务中心、Agent 管理、结果查看 | Vue 3.5 + Ant Design Vue 4.2 + Monaco + monaco-yaml + Pinia + Vue Router |
| rf-server | 单二进制、模块化单体（D4），默认单实例，按角色参数启动（`--role=api,gateway,scheduler,worker`，默认全开）；API 无状态，为以后扩展留余地（6.5 节） | Go 1.27、Gin、GORM（pgx 驱动）、go-redis、grpc-go、yamux、asynq |
| Engine Runner（Server 侧） | 用引擎自己的代码完成 L0–L5 校验（8.7 节）、统一元数据抽取（8.4 节）、引用关系解析、code / javascript 模板签名；gxx 产品声明一致性预检 | 与 Agent 使用同一套执行器子进程（5.1 节） |
| PostgreSQL | 业务数据的可信来源：规则原文（bytea，按字节保存）及其版本、变更集、任务、作业、结果、审计。规则原文以 PostgreSQL 为准（D18） | 结果表按月分区 |
| Redis | 在线状态、锁、实时进度、调试流、发布订阅、后台队列、缓存（连接路由和选主只在多副本时需要） | 第 7.3 节有键设计 |
| MinIO/S3（可选） | 大体积证据（完整请求/响应）、离线包、Agent 安装包 | D5 |
| rf-agent | 连接管理、作业执行、引擎宿主、快照同步、出站守卫、结果暂存与补传、自升级（阶段 2） | 单文件分发 |
| rf-relay（按需，不排期） | 双方都无法直达时做 TCP 级会合转发，不终止 TLS | 第 4.2 节 |
| interactsh-server | 每个网络区域一个，供 nuclei OOB 使用 | 官方 v1.4.1 |
| AI 模型服务（可选） | 外部或内网部署的大模型，供 AI 助手生成和检查规则（8.14 节）；只由 Server 调用，Agent 不接触 | Anthropic Messages / OpenAI Responses / OpenAI Chat Completions |
| 网络空间测绘平台（可选） | 按测绘语句返回候选目标，供规则验证找测试目标（8.16 节，D55）。由 Server 调用；Server 不出网时由标记为「可借道」的公网 Agent 代发（代发的 Agent 会接触到凭据，8.16.5 节） | MVP 接入 fofa、hunter、quake、zoomeye（国内站、国际站）、shodan、censys（2.6 节，D68） |

### 3.3 部署形态

| 形态 | 适用 | 组成 |
|---|---|---|
| 单机（默认） | 中小团队、PoC | docker-compose：rf-server ×1 + PostgreSQL + Redis（+ 可选 MinIO、interactsh） |
| 高可用（扩展，不排期） | 需求没有提出；单机可以支撑数十个 Agent | 需要时再做：rf-server ×N（L4 负载均衡做 Agent 接入，L7 做 Web/API）+ PG 主从 + Redis Sentinel（6.5 节） |
| 离线交付 | 不出网的 Server | 离线安装包：镜像 tar、二进制、迁移脚本、初始规则包（gxx 内置库；nuclei 模板按需导入，D29）、Agent 安装包 |

### 3.4 核心流程概览

**规则研发主流程**（平台的核心，细节见第 8 章）：

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户(Web)
    participant S as rf-server
    participant E as 执行器(Server 侧)
    participant P as PostgreSQL
    participant A as rf-agent

    opt AI 一键生成（D57，8.14 节）
        U->>S: 漏洞描述 / CVE / 请求响应，并指定测试用的 Agent 与目标
        S->>S: 生成 → 引擎校验 → 在 Agent 上自动在线测试 → 按测试结果修正，直到命中
        S-->>U: 草稿、测试结论与剩余问题
    end
    U->>S: 保存草稿（YAML 原文 + base_sha256）
    S->>E: Validate（L0–L4，引擎自己的解析器）
    E-->>S: 诊断 + 统一元数据 + 引用关系
    S->>P: 写入草稿（原文字节、sha256、诊断）
    U->>S: 指定 Agent 和目标在线调试（目标手工填写，或从测绘平台拉取后勾选，D55、D56）
    U->>S: 提交（单条规则或变更集）
    S->>E: L5 库级检查（已发布内容 + 本变更集）
    S->>A: L6 样本回归（阶段 2，样本所在区域的 Agent）
    A-->>S: tp / fp / tn / fn 结论
    S->>S: 按审核策略评估，满足条件时自动通过（D28）
    U->>S: 不满足时人工审核（文本 / 结构 / 风险三种 diff + 影响分析）
    S->>E: Sign（只有 code / javascript 模板）
    S->>P: 在一个事务内发布变更集
    S->>A: 发布快照，Agent 差量同步
```

**IDE 调试与批量任务**：

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户(Web)
    participant S as rf-server
    participant R as Redis
    participant P as PostgreSQL
    participant A as rf-agent
    participant T as 目标

    Note over U,T: IDE 调试（交互式，秒级）
    U->>S: POST /api/v1/debug/nuclei {yaml, targets 或 reconGrantId, agentId}
    S->>P: 记录调试批次，每个目标一条 debug_runs（审计）
    S->>A: InteractiveCall（经 Agent 网关）
    A->>T: 发包（受出站守卫和 scope 约束）
    A-->>S: CallEvents 数据流：逐条请求记录、逐目标结论
    S->>R: XADD rf:debug:{batchId}
    S-->>U: SSE 推送请求记录与结论（断线后从 Redis Stream 续读）
    Note over U,T: 批量任务（异步，分钟～小时级）
    U->>S: POST /api/v1/tasks {type: poc_scan, targets, selector}
    S->>P: 创建 task 并分片为 jobs
    S->>A: DispatchJob（按区域、标签、剩余容量选择 Agent）
    A->>A: 确认快照已同步（缺失则差量拉取）
    A->>T: 执行
    A-->>S: UploadResults（批量、幂等）
    S->>P: COPY 入库、去重、更新进度
```

---

## 4. 网络拓扑与连接模型

这是本平台最关键的设计约束：**Agent 可能在内网或公网，Server 可能出网或不出网**。设计原则是：**TCP 由哪一方发起，与谁是通信的服务端，二者解耦**。

### 4.1 可达性矩阵与连接模式

| 场景 | Agent→Server 可达 | Server→Agent 可达 | 推荐模式 |
|---|:---:|:---:|---|
| Server 与 Agent 在同一内网 | ✅ | ✅ | **A** |
| Server 暴露了端口（公网或 DMZ），Agent 在任意位置且能出网 | ✅ | ❌ | **A** |
| Server 在内网（能出网、不对外暴露），Agent 在公网 | ❌ | ✅ | **B** |
| Server 不出网，Agent 在公网 | ❌ | ❌ | **C**（DMZ 部署 Relay） |
| 多级内网（Agent 在更深的网段，需要跳板） | 经跳板 | — | **C**（Relay 部署在跳板区） |
| 物理隔离 / 网闸 | ❌ | ❌ | 不支持（D58 取消离线摆渡；平台要求 Agent 与 Server 双向实时连接） |

| 模式 | TCP 方向 | 说明 |
|---|---|---|
| A：Agent 拨出（默认） | Agent → Server:8443 | 最常见。Agent 支持经 HTTP CONNECT / SOCKS5 企业代理出网 |
| B：Server 拨入 | Server → Agent:9443 | Agent 监听端口，Server 主动连接。用于「Server 能出、Agent 能入」的场景 |
| C：中继会合 | Agent → Relay ← Server | 双方都拨向 Relay，Relay 按 Agent ID 配对后做**字节级转发**，不终止 TLS，mTLS 保持端到端 |
| ~~D：离线摆渡~~ | — | **已取消**（D58）。原设计是用介质摆渡签名加密的任务包和结果包。它不是实时连接：Agent 收不到调试请求和取消指令，在线调试、AI 自动测试、测绘目标测试都无法使用，节点页也无法显示在线状态。物理隔离环境改为在隔离区内单独部署一套平台 |

### 4.2 统一协议栈

```
 ┌──────────────────────────────────────────────────────────┐
 │ 业务：gRPC 服务 AgentService（Server 永远是 gRPC 服务端）   │
 ├──────────────────────────────────────────────────────────┤
 │ 多路复用：yamux（Agent 永远是 yamux 客户端，主动开流）       │
 ├──────────────────────────────────────────────────────────┤
 │ 安全：mTLS（平台 CA 签发；双方都校验证书与 Agent ID）       │
 ├──────────────────────────────────────────────────────────┤
 │ 可选封装：WebSocket（wss://，用于只放行 HTTP(S) 的网络）     │
 ├──────────────────────────────────────────────────────────┤
 │ TCP：A=Agent 拨出 · B=Server 拨入 · C=双方拨向 Relay        │
 └──────────────────────────────────────────────────────────┘
```

- **模式 A**：Agent 拨号建立 TLS 后创建 yamux 会话；gRPC 客户端用自定义拨号器在会话上开流；Server 把 yamux 会话包装成 `net.Listener` 交给 gRPC 服务。
- **模式 B**：Server 拨号建立 TLS，此时 Agent 是 TLS 服务端（持有平台签发的服务证书）。之后的 yamux 和 gRPC 角色与模式 A **完全相同**。
- **模式 C**：双方先向 Relay 发一个会合握手（Agent ID + Relay 令牌），配对成功后 Relay 只搬运字节，上面跑的仍是同一套 mTLS 和 yamux。
- 好处：三种模式只有「怎么拿到一个 net.Conn」不同，业务代码只有一套；新增传输（例如 QUIC）只需加一个拨号实现。
- **三种模式都是双向实时的**（D58）：连接建好后，Server 和 Agent 在同一条 gRPC 双向流（`Connect`）上互相推送，没有轮询。Server 下发作业、调试调用、取消、配置和快照通知；Agent 上报心跳、作业事件和即时调用的结束应答。每次即时调用的请求记录和逐目标结论走这次调用单独的 `CallEvents` 流（4.3 节），不挤占控制流。断线时按退避重连（模式 A、C 由 Agent 重连，模式 B 由 Server 重新拨入，4.5 节），期间不接受调试；在线状态、调试和 AI 自动测试都以这条流为前提。

### 4.3 AgentService 协议草案

```protobuf
syntax = "proto3";
package rf.agent.v1;

service AgentService {
  // 控制长连接：Agent 上报（心跳、事件、即时调用应答），Server 下发（作业、取消、配置、即时调用）
  rpc Connect(stream AgentMessage) returns (stream ServerMessage);
  // 按 sha256 拉取模板或规则内容（内容寻址、可续传）
  rpc FetchBlobs(FetchBlobsRequest) returns (stream BlobChunk);
  // 批量上报结果（与控制流分离，避免大批量结果阻塞控制消息）
  rpc UploadResults(stream ResultBatch) returns (UploadAck);
  // 回传借道 Agent 下载的上游发布包（阶段 2，4.6 节），以及排障时拉取的日志
  rpc UploadArtifact(stream ArtifactChunk) returns (UploadAck);
  // 即时调用的数据流（v1.1）：每次调用由 Agent 单独开一条，逐条上报请求记录和逐目标结论。
  // 与控制流分开，多目标调试的大量请求记录不会挤占心跳、事件和取消（4.5 节）
  rpc CallEvents(stream CallEvent) returns (UploadAck);
}

message AgentMessage {
  string agent_id = 1;
  oneof body {
    Hello hello = 10;               // Agent 版本、引擎版本、能力集、已有快照、剩余容量
    Heartbeat heartbeat = 11;       // CPU/内存/在途作业/队列长度/最近一次 L4 自检结果
    JobEvent job_event = 12;        // 作业状态：accepted/running/progress/succeeded/failed/cancelled
    CallReply call_reply = 13;      // 即时调用结束：整批的结论汇总（逐目标结论在 CallEvents 中）
    // 14 保留不用：v1.1 起请求记录改走 CallEvents 数据流
  }
}

message ServerMessage {
  oneof body {
    Welcome welcome = 10;           // 区域配置、OOB、scope 策略、L4 白名单、当前有效的测绘授权条目（重连后重新下发，v1.2）、最新快照 ID、时间同步
    DispatchJob dispatch = 11;      // 作业（带签名信封，见 12.3）
    CancelJob cancel = 12;
    SyncSnapshot sync = 13;         // 通知有新的规则快照
    UpdateConfig config = 14;       // 区域配置、范围、L4 白名单、OOB、信任库、测绘授权条目的变更（用清单签名密钥签名，8.12）
    InteractiveCall call = 15;      // 即时调用：nuclei_debug / gxx_debug / send_request / recon_fetch（借道查询测绘，D55）/ linkage_test（联动测试，D65）；CEL 求值在 Server 侧完成，不经过 Agent
    UpgradeAgent upgrade = 16;      // 自升级（签名安装包，阶段 2）
    // 17 保留不用：v0.5 的 PurgeSnapshots 随 D23 取消区域信任等级而删除
    CancelCall cancel_call = 18;    // 取消进行中的即时调用（调试、请求测试）
    CollectLogs collect_logs = 19;  // 按时间段拉取 Agent 日志（排障），经 UploadArtifact 回传
  }
}

message InteractiveCall {
  string call_id = 1;
  string kind = 2;                 // nuclei_debug / gxx_debug / send_request / recon_fetch / linkage_test（D65）
  repeated string targets = 3;     // 1–100 个目标（调试）；send_request 为 1 个；recon_fetch 时为空
  string recon_grant_id = 4;       // 测绘目标的授权（D56）；Agent 的 L2 只认经 UpdateConfig 下发的授权条目
  int32 concurrency = 5;           // 目标并发（手工目标默认 10，测绘目标默认 5）
  int32 per_target_timeout_s = 6;  // 每个目标的总超时（默认 60 秒；linkage_test 默认 300 秒）
  double per_target_qps = 8;       // 每个目标的限速（v1.2）：测绘目标默认 1（D56）；0 表示只按区域速率
  bytes payload = 7;               // 草稿、需内联的附属文件、选项；recon_fetch 时为完整的查询请求；linkage_test 时为两个快照 ID、关联表和固定 POC 集
}

message CallEvent {
  string call_id = 1;
  int32 target_index = 2;          // 对应 InteractiveCall.targets 的下标
  oneof body {
    ExchangeRecord exchange = 10;  // 一条请求记录（已脱敏，截断到 64 KiB）
    TargetResult result = 11;      // 一个目标的结论、是否能连通、变量表或逐子规则证据、命中证据（D63）；linkage_test 另带识别出的产品和每个 POC 的结论
  }
}
```

### 4.4 Agent 注册与身份

```mermaid
sequenceDiagram
    participant Admin as 管理员
    participant S as rf-server
    participant A as rf-agent
    Admin->>S: 创建注册令牌（指定区域、标签、有效期、可用次数）
    Admin->>A: rf-agent enroll --server ... --token ...（模式 B 时由 Server 发起）
    A->>A: 生成 ECDSA P-256 密钥对（私钥不出本机）
    A->>S: CSR + 令牌 + 主机指纹（主机名、OS、机器码哈希）
    S->>S: 校验令牌，审批（可配置为自动或人工）
    S-->>A: 平台 CA 签发的客户端证书（SAN 写入 agent_id，有效期 90 天）
    A->>S: 之后的连接全部使用 mTLS
    Note over A,S: 到期前 30 天自动续期；吊销后网关立刻断开并拒绝重连
```

- 模式 B 的注册：Agent 首次启动时在本地生成一次性配对码并在控制台显示；管理员在 Web 上填写 Agent 地址和配对码，Server 拨入完成注册。
- 平台 CA 的私钥只存在 Server，加密存储（第 12.6 节），支持轮换。

### 4.5 在线状态、断线与续传

| 机制 | 设计 |
|---|---|
| 心跳 | 默认 10 秒一次；Redis 中 `rf:agent:{id}:alive` 设 30 秒 TTL |
| 连接路由 | 单实例时不需要。多副本（扩展，6.5 节）时，Agent 连在哪个网关实例记在 `rf:agent:{id}:route`，发给它的消息经 Redis Stream `rf:route:{instance}` 投递到该实例 |
| 作业租约 | 作业派发后有租约（默认 120 秒），由心跳续约；超时视为 Agent 失联，作业重新排队（可限定在同一区域） |
| 断线续跑 | Agent 断线后继续执行已领取的作业，结果写入本地暂存（bbolt，有容量上限）；重连后补传。断线超过作业租约（120 秒）后，Agent 只把正在执行的目标分片跑完，不再开始新的分片：这时 Server 可能已经把作业重派给别的 Agent，继续跑会对同一批目标重复发包 |
| 幂等 | 结果按 `(job_id, seq)` 和业务去重键入库；同一作业被重派后重复上报的结果自动丢弃 |
| 重连退避 | 指数退避（1s → 60s）加抖动，避免 Server 重启后所有 Agent 同时重连。模式 B 由 Server 按同样的退避重新拨入，Server 启动时分批拨入模式 B 的 Agent |
| 保活（v1.1） | yamux 每 15 秒一次 keepalive；gRPC 客户端每 20 秒 ping 一次，没有活动的流时也 ping；WSS 封装时每 20 秒一个 WebSocket ping。企业代理和 NAT 的空闲超时一般不低于 60 秒，这样连接不会被悄悄掐断 |
| 半开连接 | 连续两次保活没有回应（约 30–40 秒）就断开并重连；Server 侧另以心跳 TTL 30 秒判定离线 |
| 消息分流 | 控制流 `Connect` 只走小消息：心跳、事件、调用指令、取消、配置。每次即时调用的请求记录和逐目标结论走单独的 `CallEvents` 流；批量结果走 `UploadResults`；内容走 `FetchBlobs` / `UploadArtifact`。HTTP/2 对每个流单独流控，大量数据不会挡住心跳和取消 |
| 数据流中断（v1.2） | 某次即时调用的 `CallEvents` 流单独断开、控制流还在时，Agent 取消这次调用，结论为「中断」，不重开数据流续传 |
| 请求记录的量（v1.2） | 每个目标最多推送和保存 200 条完整请求记录，之后只推送摘要行（方法、URL、状态码、长度、耗时）；一个批次在 Redis 中的请求记录合计上限 64 MiB，超过后其余记录也只存摘要行。nuclei 带大字典的模板对 100 个目标调试时，请求记录可能上万条，不设上限会撑满 Redis 和浏览器 |
| 时延目标（P95，同城网络，V6 实测） | 调试请求记录从 Agent 收到到浏览器显示 < 1 秒；从点「取消」到执行器停止 < 2 秒；有空闲容量时作业派发 < 1 秒；配置和测绘授权下发 < 1 秒；Agent 上线、离线、负载变化推送到页面 < 2 秒（离线本身按心跳 TTL 判定，最长 30 秒） |
| 重连之后 | Agent 重新发 `Hello`，带上在途的作业和即时调用。作业还归这台 Agent 的（租约过期但还没重派），Server 续上租约，Agent 接着执行剩下的分片；已经重派给别的 Agent 的，Server 发 `CancelJob`，已跑完的结果照常补传，按幂等键去重。即时调用不续跑，按「中断」结束，避免对目标重复发包，占用的调试槽随之释放。`Welcome` 重新下发区域配置、L4 白名单和当前有效的测绘授权条目，所以断线期间生效的授权不会丢 |
| 页面实时 | Agent 列表、节点概况、调试、任务进度、AI 进度和通知都经 SSE 推送；Agent 状态由连接事件和心跳触发，经 Redis 发布订阅 `rf:agent:events` 推给页面（`GET /agents/stream`） |

### 4.6 Server「出网 / 不出网」的影响与对策

| 依赖外网的能力 | Server 出网 | Server 不出网 |
|---|---|---|
| 导入 nuclei 模板（按需导入，不同步上游，D29） | 上传文件或压缩包；也可以填写 Git 或 Release 地址，由 Server 下载后在导入预览中勾选 | 只能上传文件或压缩包 |
| 同步 gxx 内置指纹库 | 拉取 gxx Release 或仓库 `fingerYaml/`，差异进入审核（D6） | ① 上传离线包（Release zip + 校验和）；② **借道可出网的 Agent**：派发 `fetch_upstream` 作业（URL 白名单只含 gxx 的 Release 地址），Agent 下载后经 `UploadArtifact` 回传，Server 按离线包同样的规则检查（阶段 2） |
| AI 助手（8.14 节） | 直接调用模型 API；Claude 和 OpenAI Responses 的联网检索由服务商执行 | 配置出网代理，或使用内网部署、兼容 OpenAI Chat Completions 的模型；Chat Completions 的联网工具由 Server 执行，Server 不出网时不可用 |
| 测绘平台查询（8.16 节，D55） | 直接调用测绘平台接口（可走代理） | 向标记为「可借道」的公网 Agent 发即时调用 `recon_fetch`，由它代发并实时回传原始响应；代发的 Agent 会接触到这次查询的凭据（8.16.5 节，R21）。没有可借道的 Agent 时，测绘入口显示「不可用」 |
| OOB | 可以使用公网 interactsh（不推荐，结果数据会经过第三方） | 只能使用各区域自建的 interactsh-server |
| Agent 安装包和升级包 | CI 产物上传到 Server | 同左（离线导入） |
| 时间同步 | NTP | 由 Server 在 `Welcome` 消息中下发时间偏移，Agent 据此校正证书和签名的时间窗 |

**借道 Agent 更新**是关键设计：「Server 不出网 + 有一台公网 Agent」是常见组合。只需在 Agent 能力中声明 `internet=true`，就能在不打开 Server 出网策略的前提下完成 gxx 内置库的更新。下载内容在 Server 端做校验和比对，并走审核流程（第 8 章）。

### 4.7 网络区域（Network Zone）

网络区域是平台的一等概念，把「网络可达性」显式建模：

| 属性 | 说明 |
|---|---|
| 名称、描述 | 如「生产内网-机房A」「公网-阿里云」 |
| CIDR 与域名范围 | 该区域可扫描的范围（scope 上限），任务的目标必须落在范围内 |
| OOB 配置 | 该区域使用的 interactsh-server 地址和令牌（gxx 反连按 D9 禁用，不需要 JNDI 配置） |
| 出网能力 | 区域内 Agent 能否访问公网（决定能否承担借道更新、能否使用公网 OOB） |
| 网络位置 | 内网 / 公网。公网区域的 Agent 必须启用 L4 出站控制并通过自检（D21，12.5 节；Windows 上做不到时的例外见 D41）。网络位置只决定 L4 要求，不影响 Agent 能收到哪些规则：D23 取消了区域信任等级，所有 Agent 都能调试和执行保密规则 |
| 优先级 | 目标同时落在多个区域时，按优先级归属 |
| 默认策略 | 允许的 nuclei 协议、gxx RulePolicy、速率上限 |

任务的目标先按区域范围路由；一个任务可以跨多个区域，Scheduler 自动拆分。

---

## 5. Agent 设计

### 5.1 进程模型（对应决策 D1）

| 方案 | 结构 | 优点 | 缺点 |
|---|---|---|---|
| **P1 单进程内嵌** | `rf-agent` 直接 import nuclei SDK 和 gxx SDK | 部署最简单；IDE 调试没有进程启动开销；内存可共享 | 两个 SDK 的依赖必须能共存（2.5 节）；某条模板触发的 panic 或内存膨胀会波及整个 Agent；同一时间只能有一个 nuclei 版本 |
| **P2 主进程 + 引擎执行器子进程** | `rf-agent`（连接、调度、缓存、出站守卫）+ `rf-runner-nuclei` + `rf-runner-gxx`，各自独立 go.mod，经 stdio 上的 gRPC 通信；执行器常驻并池化 | 依赖完全隔离；崩溃和内存可以按进程回收；**可以同时跑多个 nuclei 版本**（用于模板兼容性测试）；可按进程做系统级出站控制（独立 UID + 防火墙） | 多一层 RPC；分发需要把执行器打包进来（可以用 `go:embed` 嵌入主程序、首次启动时释放，保持单文件分发） |
| P3 两种 Agent | 指纹 Agent 和 POC Agent 分开部署 | 依赖隔离 | 部署和运维翻倍，联动扫描需要跨 Agent 协作 |

**设计要求（与 D1 的结论无关）**：Agent 内部只依赖 5.3 节的 `Engine` 接口，同时提供进程内和子进程两种实现。D1 只决定默认用哪一种，以后切换不改业务代码。

**结论：P2（主进程 + 引擎执行器子进程）**，已确认（D1，2026-12-05）。理由如下：

1. **依赖冲突已经实测存在**（2.5 节）。直接合并编译失败；绕过之后，nuclei 和 gxx 至少有一方跑在上游没有测试过的依赖组合上，而且以后每次升级任一 SDK 都要重新处理。P2 下两个执行器各自使用上游发布时锁定的依赖，SDK 可以独立升级。已实测：单独构建 nuclei 时，tlsx、rawhttp、fastdialer、zcrypto 的版本与 nuclei v3.11.1 的 go.mod 完全一致（附录 B）。
2. **故障隔离**。nuclei SDK 的 README 明确提示「作为服务运行存在安全风险」（N7）。单个模板导致的 panic 或内存暴涨只影响执行器子进程；Agent 主进程（连接、暂存、调度）不受影响，并负责把执行器重新拉起。
3. **多版本并存**。同一个 Agent 上可以同时运行两个版本的 nuclei 执行器，支撑引擎升级回归（8.11 节）和模板兼容性测试（阶段 3 使用）。
4. **系统级出站控制更精确**。执行器以独立 UID 运行时，L4 防火墙（12.5 节）只作用于扫描流量，不影响 Agent 的管理连接。
5. **代价可控**。执行器常驻并池化，每次调用只多一次本地 RPC，相比对目标发包的耗时可以忽略。分发时用 `go:embed` 把执行器嵌进 rf-agent，仍然是单个文件。体积方面，两个执行器分开构建、裁剪后合计约 123 MiB，只比合并构建多约 7%（附录 B）。

**实现要点**：

- 执行器协议定义在 `proto/runner.proto`：Run（流式返回结果）、Debug（流式返回请求记录）、Validate（含语法检查）、Inspect、Sign、VerifySignature（只验签、不编译，8.15.4）、Catalog（函数和内置变量清单，8.15.2）、Health；gxx 执行器另有 Eval（CEL 求值）和 SendRequest（请求测试）。通信优先走 stdio 管道，不占用端口；也可以直接用 hashicorp/go-plugin 的 gRPC 模式（它在 Windows 下走本地回环 TCP，需要开启 AutoMTLS）。
- **Server 也用同一套执行器**。Server 需要解析、校验、签名模板（3.2 节的 Engine Runner）；如果 Server 自己同时 import 两个 SDK，会遇到同样的冲突。因此 Server 在本机以子进程方式运行同样的执行器二进制，与 Agent 共用代码和协议。
- 构建时两个执行器不能进入同一个 go.work，否则 MVS 会在整个工作区上合并计算，冲突照样出现（见 14.1 节）。

**未采用的备选**（留作记录）：如果坚持单进程（P1），以 W2（用 replace 回退 zcrypto）为起点，并把「SDK 升级 → 全量样本回归」设为强制门禁。同时保留 `Engine` 接口，以便日后切换到 P2。

### 5.2 Agent 内部模块

```
 rf-agent
 ├── conn      连接管理：模式 A/B（C 按需）、mTLS、yamux、gRPC 客户端、重连退避、代理出网
 ├── control   控制面：Hello/Heartbeat、作业租约、取消、配置热更新、即时调用分发
 ├── snapshot  快照同步：清单校验 → 差量拉取 → 物化 → 原子切换 → 垃圾回收
 ├── runner    作业执行：作业队列、并发配额、超时、断点（已完成的目标分片）
 ├── engine    引擎适配：nuclei / gxx（进程内或子进程，见 5.1）
 ├── guard     出站守卫：scope 校验、元数据地址拦截、DNS 解析后复核、流量计数
 ├── spool     结果暂存：bbolt，按作业分桶，断线时缓存，重连后按序补传
 ├── oob       OOB 配置：区域的 interactsh 参数下发给引擎
 ├── upgrade   自升级（阶段 2）：校验签名的安装包，原子替换，健康检查失败自动回滚
 └── observe   指标与日志：Prometheus 指标（本地端口，可选）、结构化日志回传
```

### 5.3 引擎适配层接口

```go
package engine

// Engine 是 Agent（以及 Server 的 Engine Runner）使用的统一引擎抽象，nuclei 与 gxx 各实现一份。
type Engine interface {
	Kind() Kind                 // KindNuclei | KindGXX
	Version() string            // 如 "nuclei/v3.11.1"、"gxx/v1.8.3"
	Capabilities() Capabilities // 支持的协议、是否允许 headless/code/file/js、OOB 是否可用

	// EnsureSnapshot 确保规则快照在本地可用（物化目录或热加载），重复调用幂等。
	EnsureSnapshot(ctx context.Context, ref SnapshotRef) error
	// Run 执行批量作业，结果经 sink 流式交付；ctx 取消即停止。
	Run(ctx context.Context, job *Job, sink ResultSink) error
	// Debug 执行 IDE 调试：单规则 × 单目标，逐条推送请求记录，最后返回结论。多目标的调试批次按目标分别调用（5.4 节）。
	Debug(ctx context.Context, req *DebugRequest, sink ExchangeSink) (*DebugResult, error)
	// Validate 不发包，只解析和校验（Server 端入库时使用）。
	Validate(ctx context.Context, content []byte, opts ValidateOptions) (*Validation, error)
	Close() error
}

// 可选能力，按需做类型断言。
type RequestSender interface { // gxx.SendRequest
	SendRequest(ctx context.Context, in *SendRequestInput) (*SendRequestOutput, error)
}
type ExpressionEvaluator interface { // gxx.EvaluateExpression（不发包，Server 端也可以执行）
	Evaluate(ctx context.Context, in *EvaluateInput) (*EvaluateOutput, error)
}
type Signer interface { // nuclei 模板签名（只在 Server 端可用）
	Sign(ctx context.Context, content []byte) ([]byte, error)
}
```

### 5.4 nuclei 适配要点

**实例策略**

| 场景 | 引擎类型 | 关键选项 |
|---|---|---|
| 批量 POC 作业（默认） | 并发安全引擎，按「网络画像」（超时、重试、OOB 区域、速率）池化复用 | `ExecuteNucleiWithOptsCtx(ctx, targets, WithTemplatesOrWorkflows(快照路径), WithTemplateFilters{IDs}, WithResultCallback(cb))` |
| 需要代理、沙箱参数或自定义 Writer 的作业 | 单实例引擎，一个作业一个实例 | `WithProxy` / `WithSandboxOptions` / `UseOutputWriter` |
| IDE 调试 | 一个调试批次一个调试执行器进程，工作目录和全局模板目录都设为本批次的运行目录，跑完即关。进程内**每个目标单独建一个引擎实例**（`NewNucleiEngineCtx`），按批内并发同时运行：`UseOutputWriter` 不能用于并发安全引擎（v3.11.1 `lib/config.go:363` 返回 `ErrOptionsNotSupported`）；每个实例有自己的 `ExecutionId`（`types.DefaultOptions` 生成，协议状态按它隔离），请求记录因此能准确归到目标；实例级的 `WithGlobalRateLimitCtx` 就是这个目标的限速 | `EnableMatcherStatus()` + `UseOutputWriter(采集 Writer)` + `Options.StoreResponse=true` + `WithTemporaryDirectory(本次运行目录)` |

**所有实例统一设置**：

- `DisableUpdateCheck()`；独立的 `HOME`/`XDG_CONFIG_HOME`，其中放一个空的 `.nuclei-ignore`（N1、N3）。
- **进程与快照绑定**：批量执行器启动时调用 `config.DefaultConfig.SetTemplatesDir(快照根目录)`，工作目录也设为快照根目录，再用 `WithCatalog(disk.NewCatalog(快照根目录))`。workflow 路径解析和附属文件沙箱都依赖这两个进程级状态，所以一个批量执行器进程只服务一个快照，切换快照时启动新进程，旧进程等在途作业结束后退出（N2；V2 实测）。
- 不调用 `SignedTemplatesOnly()`（D7）。Agent 启动时调用 `signer.AddSignerToDefault(平台验签器)`，让平台签名的 code / javascript 模板通过 nuclei 的强制校验（N6）；官方的这两类模板保留 PD 原签名，由默认证书验证。调试证书只注入被授权「调试高危协议」的 Agent 的调试执行器，批量执行器永远不注入（8.12 节、V12）。
- 协议门禁：未授权的协议用 `WithTemplateFilters{ExcludeProtocolTypes}` 排除，并且不调用对应的 `Enable*`（D8）。self-contained 模板只管理、不执行（D22），不开启 `EnableSelfContainedTemplates`；file 协议和 DAST 不开放。
- `WithInteractshOptions{ServerURL: 区域 OOB, Authorization: 区域令牌}`；区域没有 OOB 时设 `NoInteractsh=true`，含 `interactsh` 的模板在结果中标记为「无法验证」而不是「未命中」。
- `WithSandboxOptions(false, false)`：内网扫描本来就要访问私有地址，因此**不能**开启 `restrictLocalNetworkAccess`；内网边界由 scope 守卫负责（12.5 节）。
- `WithNetworkConfig`、`WithGlobalRateLimitCtx`、`WithConcurrency`、`WithResponseReadSize` 由任务参数和区域默认值合成。
- `WithLogger`：接入 Agent 的结构化日志，调试级别日志只在调试运行中开启。

**测绘目标的限速**（D56，已核对 v3.11.1 源码）：调试按目标建实例，实例级限速就是每个目标每秒 1 个请求。批量作业用 `types.Options.PerHostRateLimit`：每台主机一个令牌桶，速率取 `RateLimit`，只对 HTTP 生效（`pkg/protocols/http/request.go:79`）；SDK 没有单独的选项，经 `WithOptions` 设置。非 HTTP 协议（network、ssl、javascript 等）回落到引擎级的同一速率，整个作业合计每秒 1 个，比要求更严；目标并发 5 用 `WithConcurrency` 的 `HostConcurrency`。

**调试数据采集**（IDE「请求记录」「变量」面板）：

| 来源 | 内容 | 用途 |
|---|---|---|
| `Write(*ResultEvent)` | 命中事件：matcher、提取值、请求与响应、curl、OOB 交互 | 结论区 |
| `WriteFailure(*InternalWrappedEvent)`（需 MatcherStatus） | 未命中事件，以及**完整的 DSL 变量表**（`InternalEvent`） | 「为什么没命中」、变量面板 |
| `WriteStoreDebugData`（需 StoreResponse） | 每个请求的完整报文，包括多步模板的中间请求 | 请求记录列表 |
| `Request(templateID, url, type, err)` | 逐请求的 trace 和错误类型 | 失败原因（超时、拒绝连接、被策略拦截等） |

采集到的内容统一做**脱敏**（Authorization、Cookie、Set-Cookie、X-Api-Key，以及任务配置的额外键）和**截断**（单条请求/响应默认 64 KiB，与 gxx IDE 一致）后再推送。

**结果映射**：`ResultEvent` → 平台 `finding`。去重键为 `task_id + target + template_id + matcher_name + hash(matched_at, extracted)`，并带上模板版本的 sha256，保证可追溯到当时执行的具体版本。

### 5.5 gxx 适配要点

| 场景 | 方式 |
|---|---|
| 批量指纹作业 | 每个快照一个常驻引擎：`NewEngine(WithFingerOptions{PocFile: 快照目录}, WithRulePolicy(区域策略), WithNetworkPolicy(守卫), WithProductCatalog(平台覆盖), WithRuleAssessments(样本记录), WithRuleSourceVersion(快照 ID), WithURLConcurrency, WithRuleConcurrency, WithTimeout, WithGlobalRatePerMinute, WithRateLimit, WithBodyLimit, WithLogger)`；目标用 `ScanIterator` 流式喂入 |
| 严格模式作业 | 逐目标调用 `ScanWith(..., ScanEvaluationReport(&r))`，`r.Complete=false` 的目标标记为「结论不完整」 |
| 快照切换 | 优先 `LoadFingerOptions` 原子切换（失败时保留旧库，在途扫描继续使用旧快照）；产品目录或策略也变了时，新建引擎替换旧引擎 |
| IDE 调试 | 与 GXX IDE 相同：`NewEngine(WithRuleFS(fstest.MapFS{"rule.yaml": 草稿}))` + `DebugRule` + `ScanObserver`；不同之处是每条 `Exchange` 实时推送，而不是跑完再一次性返回 |
| 请求测试 | `SendRequest`（必须在 Agent 上执行，因为要从 Agent 所在网络发出） |
| CEL 调试 | `EvaluateExpression`（不发包，**可以直接在 Server 端执行**，不占用 Agent） |
| 出站控制 | `NetworkPolicy.Dial` 接入出站守卫（按解析后的 IP 校验 scope）；`CheckTarget` 校验域名和字面 IP；`Redirect` 阻止跳出 scope |
| 反连 | 默认 `RulePolicy.AllowReverse=false`（X1、D9） |
| 测绘目标限速（D56） | `WithRateLimit(1, 1)` 加 `WithRateLimitPerPort(true)`：按 `host:端口` 每秒 1 个请求（gxx `sdk/options.go` 的每主机令牌桶，默认按主机不分端口）；`WithURLConcurrency(5)`。调试同样适用 |
| JARM（v1.3） | 快照或调试草稿中有规则的表达式用到 `response.jarm` 时开启 `WithJARM(true)`，否则不开，避免每个 HTTPS 目标多发 10 个探测（X6）；JARM 探测同样经过网络策略和限速 |
| 目标协议（v1.3） | 目标没带协议时原样交给 gxx，由它按端口探测（X7）；nuclei 侧用 `LoadTargets(targets, true)`，由 httpx 探测 http / https（`lib/sdk.go:164`）。探测请求同样受范围控制（12.5 节） |
| 指纹联动（D65） | 联动作业的第一阶段用批量指纹引擎识别，从 `TargetResult.Products` 取命中的产品（`ProductInfo` 带厂商、身份和别名，`ProductMatch` 带识别出的版本）；第二阶段按关联表选 POC，见 10.5 节 |

### 5.6 规则快照同步

```json
{
  "snapshot_id": "nuclei-20261204-0003",
  "engine": "nuclei",
  "base_snapshot_id": "nuclei-20261201-0001",
  "created_at": "2026-12-04T10:00:00Z",
  "files": [
    { "path": "http/cves/2026/CVE-2026-133968.yaml", "sha256": "9f2c…", "size": 2311, "rule_id": "CVE-2026-133968" },
    { "path": "helpers/wordlists/wp-plugins.txt",    "sha256": "a01b…", "size": 10240 }
  ],
  "min_engine_version": "v3.11.0",
  "manifest_signature": "base64(ed25519(sha256(canonical_json)))"
}
```

流程：Agent 收到 `SyncSnapshot` → 验证清单签名 → 计算本地缺少的 blob → `FetchBlobs` 拉取（校验 sha256；code / javascript 模板再验一次模板签名）→ 物化到 `snapshots/<engine>/<id>/`（模板文件可以从 blob 硬链接；helpers、载荷、导入文件必须复制，因为 nuclei 拒绝读取硬链接的附属文件，N2）→ 写入 `current` 指针文件 → 释放不再被在途作业引用的旧快照（默认保留最近 2 个）。

- 作业携带 `snapshot_id`。Agent 执行前先 `EnsureSnapshot`，所以快照可以按需懒加载。
- **每个引擎一份快照**（D23）：保密分级只控制平台内谁能查看规则（D26），不影响下发，所有 Agent 收到同一份快照。`FetchBlobs` 只返回属于已发布快照的 blob，不接受任意摘要。
- **自动生成**（D25）：规则发布后自动生成并发布新快照（默认合并 1 分钟内的多次发布）。快照只包含已发布、未弃用的规则（D49）。生成失败时保留旧快照并通知管理员；可以随时回滚到旧快照，回滚后暂停自动生成，直到管理员恢复（D51）。
- **目录布局**（nuclei）：自研模板放在 `custom/<厂商>/<产品>/` 下（D64，NS01）；按需导入的模板保持原来的相对路径，这样它们之间的 helpers 和 workflow 引用仍然有效（N2）；路径相同的两个文件在 L5 报错（8.10 节）。
- IDE 调试的草稿直接放在 `InteractiveCall` 里内联下发，不进入快照；草稿引用的附属文件如果快照中没有或内容不同，也一起内联。
- 离线摆渡（原模式 D）已取消（D58）：快照只经在线连接同步。

### 5.7 本地目录结构

```
rf-agent/
├── rf-agent(.exe)              # 主程序（P2 方案下内嵌执行器，首次启动释放到 bin/）
├── conf/agent.yaml             # Server 地址、连接模式、代理、并发与容量
├── pki/                        # agent.key(0600) · agent.crt · ca.crt · platform-signer.crt · debug-signer.crt（仅被授权调试高危协议时）
├── data/
│   ├── blobs/sha256/ab/…       # 内容寻址存储
│   ├── snapshots/{nuclei,gxx}/<snapshot_id>/
│   ├── spool/results.db        # 结果暂存（bbolt，有容量上限）
│   ├── runs/<batch_id>/        # 调试批次（或作业）的临时目录，结束后清理
│   └── home/                   # 引擎专用 HOME（隔离 ~/.config/nuclei 等全局状态）
└── logs/
```

### 5.8 资源治理与升级

- **容量声明**：Agent 在 `Hello` 和心跳中上报最大并发作业数、各引擎并发、速率上限、剩余容量；Scheduler 只在容量内派发。
- **内存**：gxx 开启 `WithMemoryMonitor`（内存压力高时自动降低规则并发）；nuclei 引擎按作业数和 RSS 阈值回收；P2 方案下执行器子进程超过阈值就重启。
- **版本兼容**：`Hello` 携带协议版本和引擎版本。Server 支持「当前版本 + 上一个版本」的协议；快照声明 `min_engine_version`，Scheduler 不会把作业派给引擎版本过低的 Agent。
- **自升级**（阶段 2）：Server 下发 `UpgradeAgent`（安装包 sha256 + 平台发布密钥签名）→ Agent 校验 → 原子替换 → 由 systemd 或 Windows 服务重启 → 若新版本在 N 分钟内没有成功上报 `Hello`，回滚到旧版本。

---

## 6. Server 设计

### 6.1 技术选型（对应决策 D11、D12）

| 关注点 | 推荐 | 备选 | 理由 |
|---|---|---|---|
| HTTP 框架 | **Gin** | Echo / Hertz | 与 GXX IDE 一致，可直接复用其 handler/service/model 分层和中间件经验 |
| 数据访问 | **GORM**（驱动 gorm.io/driver/postgres，底层为 pgx v5） | — | D11 已定。常规增删改查用 GORM；PG 特有功能的用法见表后说明 |
| 迁移 | goose | golang-migrate / Atlas | 支持 Go 与 SQL 两种迁移，便于离线交付 |
| Redis | go-redis v9 | — | Streams / PubSub / Lua 全覆盖 |
| 后台任务 | asynq（基于 Redis） | 自研 | 导入、索引、签名、回归触发等异步任务，自带重试与监控 |
| Agent 通道 | grpc-go + hashicorp/yamux | — | 见 4.2 节 |
| 配置 | koanf | viper | 依赖更轻 |
| 日志 | log/slog | zap | 标准库，gxx SDK 的 `WithLogger` 也接收 `*slog.Logger` |
| API 文档 | swaggo（OpenAPI） | — | 与 GXX IDE 一致；前端 TS 类型可以由 OpenAPI 生成 |
| 权限 | 自研 RBAC（角色 × 资源 × 动作） | casbin | 权限模型简单固定，自研更直观 |

**GORM 使用约定**（D11 选择 GORM 后，PG 特有功能按下表处理）：

| 场景 | 做法 |
|---|---|
| 表结构迁移 | 用 goose 管理 SQL 脚本，**不用 `AutoMigrate`**。分区表、GIN / `pg_trgm` 索引、CHECK 约束、扩展，AutoMigrate 要么处理不了，要么不可控 |
| 作业领取（`SKIP LOCKED`） | `Clauses(clause.Locking{Strength: "UPDATE", Options: "SKIP LOCKED"})` |
| 结果批量入库（热路径） | 通过 GORM 底层的 `*sql.DB` 取得 pgx 连接，调用 `CopyFrom`；或者用 `CreateInBatches`（多行 INSERT）。按 V10 压测结果二选一 |
| 复杂查询（统计、全文检索、数组与 jsonb 条件） | `Raw` / `Exec` 手写 SQL，结果扫描到结构体 |
| 分区表 | 写入父表，由 PG 路由到分区；按月建分区、删分区由 goose 脚本或定时任务执行 |

### 6.2 代码模块划分

```
server/
├── cmd/rf-server/            # main：按 --role 启动 api/gateway/scheduler/worker（默认全开，单实例）
├── internal/
│   ├── api/                  # Gin 路由、handler、中间件（认证、RBAC、审计、限流、统一响应 {code,message,data}）、SSE
│   ├── auth/                 # 本地账号、TOTP、会话、API Token、角色与权限点（含「查看保密规则」）、用户目标范围
│   ├── rule/                 # 规则、草稿、版本、状态、别名、引用、可执行性、管理信息
│   ├── changeset/            # 变更集与成员、审核策略与自动审核（D28）、人工审核与移出成员（D52）、事务发布、基准版本检查
│   ├── lint/                 # 诊断归一（引擎诊断 + 语法检查 + 平台 lint，8.15）、lint 配置、L5 库级检查
│   ├── product/              # 产品库（D19）；产品 ↔ POC 关联与关联词（D66、D67）；联动时按产品取 POC（D65）
│   ├── sample/               # 样本、期望、回归、质量状态、RuleAssessments（阶段 2）
│   ├── snapshot/             # 按引擎生成快照（发布后自动生成，D25）、清单签名、回滚（回滚后暂停自动生成，D51）、blob 授权
│   ├── syncsvc/              # gxx 上游同步（在线、离线包、借道 Agent）与 fork 合并；nuclei 按需导入；导出（单个与全量，D69）
│   ├── task/                 # 任务、预检、规则版本固定、分片；联动任务的关联表（D65）
│   ├── scheduler/            # PG 队列派发、租约、重试、取消
│   ├── result/               # 结果入库（COPY）、去重、研判、导出、Webhook
│   ├── debug/                # 调试会话、请求记录流、CEL 求值、请求测试、联动测试（D65）
│   ├── zone/                 # 网络区域、范围、网络位置（内网 / 公网）、OOB
│   ├── agentmgr/             # Agent 注册、证书、能力与授权、L4 自检状态
│   ├── gateway/              # Agent 连接（模式 A/B）、会话、即时调用、作业下发、结果接收
│   ├── runnerpool/           # Server 侧执行器子进程池（校验与语法检查、元数据、签名状态、签名、求值）
│   ├── signing/              # 密钥存取（主密钥加密）、清单签名、模板签名、调试签名、密钥轮换（模板签名密钥轮换后重签，D53）
│   ├── recon/                # 测绘平台（8.16，D55）：数据源适配、语句查询、候选目标、临时授权与放行、配额
│   ├── aiassist/             # AI 助手（8.14）：三种模型协议、工具循环、联网、保密确认、使用记录、生成后自动测试（D57）
│   ├── notify/               # 站内通知（存 PG，经 Redis 发布订阅推送到 SSE）；阶段 2 的 Webhook
│   ├── audit/                # 审计日志
│   └── store/                # GORM 模型、仓储、事务；COPY 等原生 SQL 也放在这里
└── pkg/                      # 可被 agent 共享的代码（proto、签名、清单、scope 匹配器）
```

模式 C 需要的 `relay` 模块按需再加（模式 D 已取消，D58）；多副本用到的路由表和选主不在首期（6.5 节）。

### 6.3 REST API 概览（`/api/v1`，统一响应 `{code, message, data}`）

| 资源 | 主要接口 |
|---|---|
| 认证 | `POST /auth/login` · `POST /auth/refresh`（用 httpOnly 的 refresh cookie 换新的 access token）· `POST /auth/logout` · `GET /me` · `POST /me/totp`（启用 / 停用 TOTP）· `GET/POST/DELETE /api-tokens`（自己的 API Token，权限不超过本人） |
| 规则（POC 与指纹共用，按 `engine` 区分） | `GET /rules`（筛选维度见 03 PL-21、FL-01）· `GET /rules/facets` · `POST /rules`（新建，生成草稿）· `GET /rules/{id}` · `PATCH /rules/{id}/meta`（管理信息、保密分级）· `GET /rules/{id}/versions` · `GET /rules/{id}/diff?from=&to=` · `GET /rules/{id}/refs` · `GET /rule-aliases?old=` · `GET /rules/search?q=&mode=substring\|regex`（原文全文检索，D54） |
| 草稿 | `GET/PUT /rules/{id}/draft`（带 `base_sha256`；可以同时修改 `rel_path`，用于重命名和移动；冲突返回 409，冻结时返回 423）· `DELETE /rules/{id}/draft`（放弃草稿；从未发布过的规则连同规则一起删除，D50）· `GET /rules/{id}/autosaves`（最近 20 次自动保存，用于找回）· `POST /drafts/validate`（只校验，不保存；`layers=syntax` 时只做 L0–L3 和语法检查，供编辑中的即时检查使用，8.15 节）· `GET /syntax/catalog?engine=`（引擎版本对应的函数和内置变量清单，用于着色、补全和悬停说明） |
| 附属文件 | `GET /assets/{id}` · `PUT /assets/{id}/draft`（新内容随变更集提交） |
| 变更集 | `POST /changesets` · `GET /changesets` · `GET /changesets/{id}`（成员、三种 diff、诊断、风险、影响分析）· `POST /changesets/{id}/members`（加入成员：规则草稿、附属文件、产品声明、弃用、恢复）· `DELETE /changesets/{id}/members/{memberId}`（open 状态下由作者移出；review 状态下由审核人移出，D52）· `POST /changesets/{id}/precheck`（L5 预检）· `POST /changesets/{id}/submit` · `POST /changesets/{id}/withdraw`（checking、review、approved 状态下撤回，作者或管理员）· `POST /changesets/{id}/review`（通过 / 驳回，可以逐个成员评论）· `POST /changesets/{id}/publish`（发布失败后重试）· `POST /changesets/{id}/cancel`（放弃 open 状态的变更集） |
| 指纹 | `GET /fingerprints/issues`（跨文件问题）· `POST /fingerprints/inspect` |
| 产品 | `GET /products` · `GET /products/{id}`（声明、使用它的规则及一致性）· `GET /products/{id}/pocs`（关联的 POC，分产品级和厂商级，带关联依据，D66）· `PUT /products/{id}/links`（人工排除或补充关联，D67）· `GET/PUT /link-keywords?scope=vendor\|product&key=`（关联词，手工补充拼音、简称等，D66）。新建、修改、弃用产品都作为变更集成员提交 |
| lint | `GET/PATCH /lint/rules` · `POST /lint/recompute` |
| 样本（阶段 2） | `GET/POST /samples` · `POST /rules/{id}/samples`（绑定期望结果）· `POST /rules/{id}/regression` |
| 调试 | `POST /debug/nuclei` · `POST /debug/gxx`（一个或多个目标：手工填写，或 `reconGrantId` 加该授权中勾选的目标，D56；返回调试批次 `batchId` 和每个目标的 `runId`）· `POST /debug/request`（可以带 `reconGrantId`，对授权中的一个目标发请求，不限模式和方法，D61）· `POST /debug/linkage`（联动测试：一个或多个目标先识别指纹，再跑命中产品关联的 POC；可以带 `reconGrantId`；返回 `batchId`，D65）· `POST /debug/cel`（Server 端执行，参数是 `runId` 和请求记录序号）· `GET /debug/batches/{batchId}/stream`（SSE，支持 `Last-Event-ID`，事件带 `runId`）· `POST /debug/batches/{batchId}/cancel` · `GET /debug/runs?ruleId=`（调试历史，测试证据也从这里取；命中的记录带命中的请求和响应，D63）· `PATCH /debug/runs/{runId}`（标记或取消反例，运行人或管理员，记审计，8.8 节） |
| 测绘目标（D55、D56） | `GET/POST/PATCH/DELETE /recon/providers`（数据源与密钥，管理员）· `POST /recon/providers/{id}/test`（连通性与配额检查）· `POST /recon/search`（按语句查询，返回候选目标与本次 `queryId`；参数可以直接取规则的 `metadata.*-query`）· `GET /recon/queries` · `GET /recon/queries/{id}`（候选目标列表、配额消耗）· `POST /recon/queries/{id}/authorize`（勾选的目标、授权依据、公网区域、有效期 → 生成临时放行，返回 `grantId` 和到期时间；需要「测试测绘目标」权限）· `GET /recon/grants` · `POST /recon/grants/{id}/revoke` |
| 任务 | `POST /tasks/preview`（预检报告）· `POST /tasks`（目标可以是 `reconGrantId`，只执行该授权中的目标，D56；类型可以是 `linkage_scan`，即指纹联动 POC，D65）· `GET /tasks` · `GET /tasks/{id}` · `GET /tasks/{id}/jobs` · `GET /tasks/{id}/stream`（SSE）· `POST /tasks/{id}/cancel` · `POST /tasks/{id}/retry-failed` |
| 结果 | `GET /findings`（可以按联动的触发产品筛选，D65）· `PATCH /findings/{id}`（研判：确认/误报/忽略）· `GET /finger-results` · `POST /exports` |
| Agent | `GET /agents` · `GET /agents/stream`（SSE：上线、离线、负载、L4 状态变化）· `PATCH /agents/{id}`（标签/区域/容量）· `PUT /agents/{id}/grants`（高危能力授权：javascript 在 MVP，code / headless 在阶段 2）· `POST /agents/{id}/approve`（人工审批注册）· `POST /agents/{id}/disable` · `POST /agents/{id}/enable` · `POST /agents/{id}/revoke` · `POST /agents/{id}/logs` · `POST /agent-tokens` · `POST /agents/dial`（模式 B：地址 + 配对码） |
| 区域 | `GET/POST/PATCH/DELETE /zones`（范围、网络位置、优先级、OOB、默认策略；有 Agent 或未结束任务的区域不能删除） |
| 快照 | `GET /snapshots` · `POST /snapshots`（生成）· `POST /snapshots/{id}/publish` · `POST /snapshots/{id}/rollback`（回滚后暂停自动生成，D51）· `POST /snapshots/auto-generation/resume`（恢复自动生成）· `GET /snapshots/diff?from=&to=` |
| 同步与导入导出 | `GET/POST /sync/sources` · `POST /sync/run` · `POST /sync/upload`（gxx 离线包）· `GET /sync/jobs` · `POST /imports`（上传后生成导入预览）· `GET /imports/{id}` · `POST /imports/{id}/commit`（按勾选结果生成变更集）· `POST /rule-exports`（按快照、筛选条件、选中的规则，或某个引擎的全部规则打包导出）· `GET /rules/{id}/export?version=`（单个导出：默认已发布版本，也可以是历史版本或草稿，D69） |
| AI 助手 | `POST /ai/generate`（可带 `test: {agentId 或 zoneId, targets 或 reconGrantId}`，生成后自动测试并修正，D57）· `POST /ai/check` · `POST /ai/fix` · `POST /ai/analyze-debug`（调试结果分析，D57 起在 MVP）（均返回 SSE：进度、工具调用、测试进度、结果）· `POST /ai/sessions/{id}/confirm`（保密内容确认、高危版本测试前确认，D33、D57）· `POST /ai/sessions/{id}/cancel` · `GET /ai/sessions/{id}/stream`（SSE，支持 `Last-Event-ID`；断线或重新打开编辑器后续读，D48） · `GET /ai/requests`（使用记录：普通用户看自己的，管理员看全部）· `GET/POST/PATCH /ai/providers` · `POST /ai/providers/{id}/test`（连通性检查） |
| 通知 | `GET /notifications` · `GET /notifications/stream`（SSE）· `POST /notifications/read` |
| 系统 | `GET/PATCH /settings` · `GET/PATCH /settings/review-policy`（审核策略）· `GET /audit-logs` · `GET/POST /signing-keys` · `POST /signing-keys/{id}/rotate`（轮换；模板签名密钥轮换时生成重签变更集，D53）· `/users` · `/roles` · `/scopes` · `GET /healthz` |

修改规则内容的接口只接收浏览器提交的原文（草稿或变更集成员），服务端不改写 YAML（8.7 节）。

实时通道采用 **SSE**：走普通 HTTP/1.1，反向代理兼容性最好。前端用 fetch 流读取（而不是 `EventSource`），以便携带 `Authorization` 头。

### 6.4 任务模型与调度

```
Task（用户创建）
 ├─ type        finger_scan | poc_scan | linkage_scan（指纹联动 POC，D65）| validation（样本回归，阶段 2）| fetch_upstream（借道 Agent，阶段 2）
 ├─ targets     直接输入 / 文件导入 / 测绘平台（MVP，D55；目标按 D56 授权）
 ├─ selector    规则选择：快照 + 过滤条件（危害等级、标签、协议、产品…）或显式 ID 列表；创建时从当前快照的清单中解析为固定的规则版本列表（弃用的规则不在快照中，D49）；联动任务另绑定指纹快照，可以加一组固定 POC，intrusive / dos 默认不含（D65）
 ├─ placement   区域 / Agent 标签 / 指定 Agent
 ├─ limits      速率、并发、单目标超时、任务最长时长、证据截断大小
 └─ Jobs        Scheduler 拆分：(区域, Agent, 目标分片, 规则选择, 快照 ID)
```

| 状态机 | 状态 |
|---|---|
| Task | `pending → running → succeeded / partial / failed / cancelled` |
| Job | `queued → dispatched → running → succeeded / failed / cancelled`；租约过期时 `lost → queued`（最多重试 3 次） |

**派发算法**：

1. **按区域拆分**：目标按区域的 CIDR/域名范围归属，同时落在多个区域时按区域优先级；不属于任何区域的目标列入预检报告，不派发。目标来自测绘授权时不按区域范围归属，全部归到授权指定的公网区域（`recon_grants.zone_id`，D56）。
2. **分片**：区域内按目标数分片（默认 POC 每片 200 个目标、指纹每片 1000 个，可配置）。
3. **入队**：Job 写入 PG（`status='queued'`）。PG 是队列的可信来源，Redis 只负责通知和加速。
4. **派发循环**：遍历在线且有剩余容量的 Agent（数据来自 Redis 心跳），用 `SELECT … FOR UPDATE SKIP LOCKED` 选取匹配「区域 + 标签 + 能力 + 最低引擎版本」的 Job；带测绘授权的 Job 只派给启用了 L4 并自检通过的 Agent（D59），派发前确认授权没有过期。排序依据是优先级，再加**任务间轮转**，防止一个大任务把其他任务饿死。选中后设置租约，经网关投递 `DispatchJob`。
5. **执行与收尾**：Agent 确认后进入 running；进度写 Redis 计数器并定期落库；完成时更新 PG，汇总任务状态。
6. **取消**：任务取消时向相关 Agent 广播 `CancelJob`，未派发的 Job 直接标记为 cancelled。

**指纹联动 POC**（D65，10.5 节）：联动任务按目标分片后，每个作业在同一个 Agent 上分两阶段执行——先用指纹快照识别，再按每个目标命中的产品跑关联的 POC。派发时 Server 把关联表放进作业载荷：产品键和厂商段 → POC 规则 ID 列表，只含当前 POC 快照中、任务创建人看得到的规则（D26），并已按任务的 intrusive / dos 设置和可执行性过滤。Agent 不用再访问 Server 就能完成两个阶段。一个作业同时用到两个执行器，所以只派给两种引擎都可用的 Agent；租约、断线续跑和结果补传与普通作业相同。

**预估请求量确认**：创建任务时，预检报告按「目标数 × 每个模板的请求数」估算总请求量（nuclei 用 `metadata.max-request`，缺失时按请求段和载荷数计算；gxx 按子规则的请求数）。超过系统设置中的阈值（默认 10 万次）时，要求用户二次确认。目标来自测绘授权时，另按测绘限速（每个目标每秒 1 个请求、并发 5）估算耗时，超过授权剩余有效期时在预检报告中提示：授权到期会取消没跑完的作业（02 E07）。联动任务创建时还不知道每个目标会命中哪些产品：预检报告列出第一阶段的请求量，以及第二阶段的上界（目标数 × 单个目标的联动 POC 上限 × 关联 POC 的平均请求数），二次确认按两者之和判断（上界偏大，宁可多确认一次）。

### 6.5 多副本（扩展，不排期）

需求没有提出高可用，单实例可以支撑数十个 Agent（第 15 章）。以下是以后需要多副本时的做法，首期不实现。首期只遵守两条低成本的约束：API 无状态；作业队列以 PG 为准。

- API 无状态，会话存在 Redis 或 JWT 中。
- Agent 连接分散在各网关实例上，路由表在 Redis；跨实例的消息经 `rf:route:{instance}` 投递。
- Scheduler 与 asynq 的周期任务通过 Redis 锁选主（`SET NX PX` + 续约）。
- SSE 推送由各实例从 Redis Stream 或 PubSub 读取，任意实例都能服务任意用户。

---

## 7. 数据设计（PostgreSQL / Redis）

### 7.1 实体关系概览

```
users ─< rule_versions >─ rules ─< product_rule_links（D66、D67）>─ products
              │             │
              │             ├─< rule_samples >─ samples
              │             └─< rule_aliases（旧 ID / 旧路径）
              ├─< rule_refs ──> rules / rule_assets（引用关系）
              └─< validation_results
changesets ─< changeset_members（规则版本、附属文件、产品声明、弃用、恢复）
changesets ─< changeset_reviews（审核记录、移出成员、评论）
snapshots（清单引用 rule_versions.sha256 与 rule_assets.sha256）
recon_providers ─< recon_queries ─< recon_candidates
recon_queries ─< recon_grants（勾选的目标 + 授权依据 + 有效期，D56）
zones ─< agents ─< jobs >─ tasks
tasks ─< findings（POC 命中，按月分区）
tasks ─< finger_results（指纹结果，按月分区）
link_keywords（关联词：厂商段或产品键 → 词，D66）
debug_runs（也是自动审核的测试证据）· audit_logs（按月分区）· signing_keys · agent_enroll_tokens · sync_jobs
ai_providers ─< ai_requests（AI 使用记录）· settings（含审核策略的各个版本）· notifications · rule_search_docs
```

### 7.2 核心表（DDL 摘要）

```sql
-- POC 与指纹共用「规则 + 版本」模型，用 engine 区分
CREATE TABLE rules (
  id                 uuid PRIMARY KEY,
  engine             text NOT NULL CHECK (engine IN ('nuclei','gxx')),
  namespace          text NOT NULL DEFAULT 'custom',   -- custom（自研与按需导入）/ gxx-builtin（跟踪上游）（8.10）
  rule_key           text NOT NULL,                    -- nuclei 模板 ID / gxx 规则 ID
  name               text NOT NULL,
  status             text NOT NULL,                    -- unpublished/published/deprecated：已发布内容的生命周期；草稿进度看所属变更集（8.8）；deprecated 不进快照（D49）
  current_version_id uuid,                             -- 当前发布版本
  draft_version_id   uuid,                             -- 当前草稿
  forked_from        uuid,                             -- 直接修改 gxx 内置规则时：fork 时的上游 rule_versions.id（8.10 三方合并）
  origin             jsonb,                            -- 导入来源（D29）：{source, version, path, sha256}，只用于追溯，不跟踪上游
  created_by         uuid NOT NULL,                    -- 提交人（新建规则的用户）：保密规则对其可见，可以修改分级（D26）
  -- 从当前版本元数据冗余出来的检索字段
  severity           text,                             -- nuclei：critical/high/medium/low（D31）；workflow 与 gxx 为空
  tags               text[] NOT NULL DEFAULT '{}',
  protocols          text[] NOT NULL DEFAULT '{}',     -- nuclei: http/dns/network/code/...；gxx: http/tcp/udp
  authors            text[] NOT NULL DEFAULT '{}',
  cve_ids            text[] NOT NULL DEFAULT '{}',
  cpe                text[] NOT NULL DEFAULT '{}',
  vendor             text,
  product            text,                             -- nuclei metadata.product / gxx product.id
  classification     text NOT NULL DEFAULT 'public',   -- 保密分级（D26）：public / confidential；confidential 只对提交人、负责人、管理员和有「查看保密规则」权限的角色可见
  quality            text NOT NULL DEFAULT 'untested', -- untested/passing/failing/flaky（8.11）
  -- 平台管理信息（Y3：不写进 YAML）
  confidence         text,                             -- 把握程度 high/medium/low（对应 gxx 指纹核对表）
  doubt              text,                             -- 疑点
  basis              text,                             -- 归属依据
  owner_id           uuid,                             -- 负责人（D36）：新建时默认为提交人；提交人、当前负责人或管理员可以修改
  created_at         timestamptz NOT NULL DEFAULT now(),
  updated_at         timestamptz NOT NULL DEFAULT now(),
  UNIQUE (engine, namespace, rule_key)
);
CREATE INDEX rules_tags_gin ON rules USING gin (tags);
CREATE INDEX rules_cve_gin  ON rules USING gin (cve_ids);
CREATE INDEX rules_trgm     ON rules USING gin ((rule_key || ' ' || name) gin_trgm_ops);

CREATE TABLE rule_versions (
  id             uuid PRIMARY KEY,
  rule_id        uuid NOT NULL REFERENCES rules(id),
  version        int  NOT NULL,                 -- 版本号，单调递增
  changeset_id   uuid,                          -- 所属变更集（8.8）
  base_version_id uuid,                         -- 草稿依据的发布版本；发布时据此做基准检查
  content        bytea,                         -- 原文字节（Y1，不用 text，避免编码转换）；大文件为空
  content_ref    text,                          -- 超过 1 MiB 时内容在对象存储中的位置（8.5）
  size           int NOT NULL,
  sha256         char(64) NOT NULL,             -- 全文字节摘要：Agent blob 键，也是 gxx RuleAssessments 的绑定键
  body_sha256    char(64),                      -- nuclei：去掉签名行和首尾空白后的正文摘要，用于识别「仅签名变化」
  encoding_flags text[] NOT NULL DEFAULT '{}',  -- bom / crlf / mixed_eol / tab / no_final_newline（L0）
  rel_path       text NOT NULL,                 -- 在快照中的相对路径（Y5；按需导入的模板保持原路径）
  parse_status   text NOT NULL,                 -- ok / warning / error / pending（执行器不可用时，由后台任务补做校验）
  meta           jsonb NOT NULL,                -- 统一元数据（8.4）
  diagnostics    jsonb NOT NULL DEFAULT '[]',   -- 诊断（8.7 统一格式）
  engine_version text NOT NULL,                 -- 校验时使用的引擎版本
  signature      jsonb,                         -- nuclei：{status: none/pd/platform/invalid, fragment, key_id}
  ai_meta        jsonb,                         -- AI 生成或修改（8.14）：{action: generate/fix, provider, model, request_id}
  archived_only  boolean NOT NULL DEFAULT false, -- 导入原文（v1）只留档，不发布、不进快照（8.10）
  change_note    text,
  created_by     uuid,
  created_at     timestamptz NOT NULL DEFAULT now(),
  UNIQUE (rule_id, version)
);
CREATE INDEX rule_versions_sha ON rule_versions (sha256);

CREATE TABLE rule_assets (                     -- 附属文件：helpers 字典、载荷、code / javascript 导入文件
  id         uuid PRIMARY KEY,
  namespace  text NOT NULL,
  rel_path   text NOT NULL,
  sha256     char(64) NOT NULL,                -- 快照按它下发
  size       bigint NOT NULL,
  storage    text NOT NULL,                    -- inline / s3
  content    bytea,                            -- inline 时使用
  changeset_id uuid,                          -- 新内容所属的变更集；发布前不进快照
  published_at timestamptz,                   -- 发布时间；同一路径以最近发布的一行为当前内容
  created_at timestamptz NOT NULL DEFAULT now(),
  UNIQUE (namespace, rel_path, sha256)         -- 同一路径的每个内容版本一行
);

CREATE TABLE rule_aliases (                    -- 旧 ID / 旧路径 → 规则（8.5）
  engine     text NOT NULL,
  namespace  text NOT NULL,
  kind       text NOT NULL CHECK (kind IN ('id','path')),
  old_value  text NOT NULL,
  rule_id    uuid NOT NULL REFERENCES rules(id),
  source     text NOT NULL,                    -- rename / move / upstream-map（如 gxx《指纹标识对照表》）
  created_at timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (engine, namespace, kind, old_value)
);

CREATE TABLE rule_refs (                       -- 引用关系（8.9），解析版本时生成
  from_version_id uuid NOT NULL REFERENCES rule_versions(id),
  kind            text NOT NULL,               -- workflow-template / workflow-tag / payload-file / import-file
  target          text NOT NULL,               -- 被引用的路径或标签
  target_rule_id  uuid,                        -- 能解析到规则时填写
  target_asset_id uuid,                        -- 引用附属文件时填写
  PRIMARY KEY (from_version_id, kind, target)
);
CREATE INDEX rule_refs_target ON rule_refs (kind, target);

CREATE TABLE changesets (                      -- 变更集（8.8）：一组必须同时发布的规则版本
  id           uuid PRIMARY KEY,
  title        text NOT NULL,
  kind         text NOT NULL,                  -- edit / product-edit / rename / asset-edit / import / upstream-sync / resign（模板签名密钥轮换后的重签，D53）
  status       text NOT NULL,                  -- open / checking / review / approved / published / cancelled（驳回回到 open）
  impact       jsonb,                          -- 影响分析结果（8.9）
  created_by   uuid,
  reviewed_by  uuid[] NOT NULL DEFAULT '{}',   -- 通过它的人工审核人：一名作者以外的审核人即可，含 code 模板（D40）；完整的审核记录见 changeset_reviews
  auto_review  jsonb,                          -- 自动审核记录（8.8）：策略版本、逐个成员的条件结果、所用测试记录
  created_at   timestamptz NOT NULL DEFAULT now(),
  published_at timestamptz
);

CREATE TABLE changeset_members (               -- 变更集成员（8.8）
  id              uuid PRIMARY KEY,
  changeset_id    uuid NOT NULL REFERENCES changesets(id),
  member_type     text NOT NULL CHECK (member_type IN ('rule','asset','product','deprecate','restore')),
  rule_id         uuid,                         -- rule / deprecate / restore
  rule_version_id uuid,                         -- rule：本次提交的版本（新增、修改、改名或移动）
  base_version_id uuid,                         -- 依据的发布版本，发布时做基准检查
  asset_id        uuid,                         -- asset：rule_assets 中的新内容
  product_id      text,                         -- product：新建、修改或弃用的产品
  product_decl    jsonb,                        -- product：新的规范声明（11 个字段，列表保持原顺序）
  group_key       text,                         -- 必须一起发布的成员（同一产品声明的规则、改名的模板及引用它的 workflow、导入文件及引用它的模板），只能一起移出（D52）
  review_state    text NOT NULL DEFAULT 'pending' -- pending / approved / removed（审核人移出，D52）
);                                             -- 同一条规则同一时间只能属于一个未结束的变更集（加入时检查）

CREATE TABLE changeset_reviews (               -- 审核记录（8.8）
  id           uuid PRIMARY KEY,
  changeset_id uuid NOT NULL REFERENCES changesets(id),
  member_id    uuid,                          -- 针对单个成员时填写
  actor_id     uuid,                          -- 操作人；自动审核为空，显示为「系统」
  action       text NOT NULL,                 -- approve / reject / withdraw / remove_member / comment
  comment      text,                          -- 驳回和移出成员时必须填写
  created_at   timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE products (                        -- gxx 产品库，以产品键为主键（D19）
  id text PRIMARY KEY, name text NOT NULL, vendor text, category text NOT NULL,
  identity text NOT NULL, assurance text NOT NULL,
  -- 列表字段保持声明中的原始顺序：gxx 按顺序逐项比较同一产品在各规则中的声明
  aliases text[] DEFAULT '{}', cpe text[] DEFAULT '{}', tags text[] DEFAULT '{}',
  "references" text[] DEFAULT '{}', description text,
  source text NOT NULL,                        -- gxx-builtin / platform
  status text NOT NULL DEFAULT 'active',       -- active / deprecated（没有未弃用的规则使用时才能弃用，PD-08）
  updated_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE product_rule_links (               -- 产品 ↔ POC 关联（D66、D67）：检索、展示、覆盖度统计和指纹联动（D65）
  scope      text NOT NULL,                     -- product：关联到这个产品 / vendor：只认出厂商，关联到该厂商的全部产品
  key        text NOT NULL,                     -- 产品键（如 seeyon.oa）或厂商段（如 seeyon）
  rule_id    uuid NOT NULL REFERENCES rules(id),
  basis      jsonb NOT NULL,                    -- 依据：命中的关联词和 POC 字段；人工调整时记操作人和原因
  source     text NOT NULL,                     -- auto（自动计算）/ manual（人工补充）
  excluded   boolean NOT NULL DEFAULT false,    -- 人工排除；重算时保留
  updated_at timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (scope, key, rule_id)
);

CREATE TABLE link_keywords (                    -- 关联词（D66）：自动取自产品库，也可以手工补充
  scope   text NOT NULL,                        -- vendor / product
  key     text NOT NULL,                        -- 厂商段或产品键
  word    text NOT NULL,                        -- 归一化后的词：小写，空格、下划线、连字符视为相同
  source  text NOT NULL,                        -- auto（产品键、产品名、厂商名、别名）/ manual（如拼音 zhiyuan）
  PRIMARY KEY (scope, key, word)
);

CREATE TABLE recon_queries (                    -- 一次测绘查询（8.16，D55）
  id           uuid PRIMARY KEY,
  provider_id  uuid NOT NULL REFERENCES recon_providers(id),
  created_by   uuid NOT NULL REFERENCES users(id),
  rule_id      uuid REFERENCES rules(id),      -- 语句取自某条规则的 metadata.*-query 时记下来
  via_agent_id uuid,                           -- 借道查询时代发的 Agent（Server 直连时为空）
  statement    text NOT NULL,                  -- 测绘语句原文（不改写）
  size         int  NOT NULL,                  -- 请求的条数（上限见 03 第 15 节）
  total        int,                            -- 平台返回的总命中数
  quota_used   int,                            -- 本次消耗的配额，由适配器从响应中取
  status       text NOT NULL,                  -- running / succeeded / failed
  error        text,
  created_at   timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE recon_candidates (                 -- 候选目标，只作为测试目标，不是资产台账
  query_id   uuid NOT NULL REFERENCES recon_queries(id) ON DELETE CASCADE,
  seq        int  NOT NULL,
  host       text NOT NULL,                    -- 域名或 IP
  ip         inet,
  port       int  NOT NULL,
  protocol   text,
  title      text, banner text,                -- 已截断
  raw        jsonb,                            -- 数据源返回的原始条目
  PRIMARY KEY (query_id, seq)
);

CREATE TABLE recon_grants (                     -- 测绘目标的临时放行（D56）
  id            uuid PRIMARY KEY,
  query_id      uuid NOT NULL REFERENCES recon_queries(id),
  granted_to    uuid NOT NULL REFERENCES users(id),
  targets       jsonb NOT NULL,                -- 勾选的 host:port 列表（展开后的实际放行对象）
  resolved      jsonb NOT NULL,                -- 每个目标放行的 IP：数据源给出的 IP，加上 Server 能解析时的解析结果；L4 临时条目和 L2 的解析比对都按它
  authorization text NOT NULL,                 -- 授权依据：授权书编号或工单号，必填
  zone_id       uuid NOT NULL REFERENCES zones(id),  -- 只能是公网区域的 Agent 使用
  expires_at    timestamptz NOT NULL,          -- 默认 2 小时，上限 24 小时
  revoked_at    timestamptz,
  created_at    timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX recon_grants_live ON recon_grants (granted_to, expires_at) WHERE revoked_at IS NULL;

CREATE TABLE jobs (
  id           uuid PRIMARY KEY,
  task_id      uuid NOT NULL,
  zone_id      uuid NOT NULL,
  agent_id     uuid,
  status       text NOT NULL,
  priority     smallint NOT NULL DEFAULT 5,
  attempt      smallint NOT NULL DEFAULT 0,
  lease_until  timestamptz,
  payload      jsonb NOT NULL,                  -- 目标分片引用、规则选择、snapshot_id、限制；目标来自测绘授权时带授权 ID；联动作业另带 POC 快照 ID 和关联表（D65）
  stats        jsonb,
  error        text,
  created_at   timestamptz NOT NULL DEFAULT now(),
  finished_at  timestamptz
);
CREATE INDEX jobs_queue ON jobs (zone_id, priority DESC, created_at) WHERE status = 'queued';

CREATE TABLE findings (                         -- POC 命中，按月分区
  id              bigint GENERATED ALWAYS AS IDENTITY,
  found_at        timestamptz NOT NULL,
  task_id         uuid NOT NULL, job_id uuid NOT NULL, agent_id uuid NOT NULL,
  rule_id         uuid NOT NULL, rule_version_id uuid NOT NULL, template_id text NOT NULL,
  trigger         text,                             -- 联动作业：触发这个 POC 的产品键或厂商段（D65）
  severity        text, target text NOT NULL, matched_at text,
  matcher_name    text, extractor_name text, extracted jsonb,
  request         text, response text, curl text,  -- 已脱敏、已截断
  interaction     jsonb, evidence_ref text,         -- 完整证据在对象存储中的位置（D5）
  dedup_key       char(64) NOT NULL,
  triage          text NOT NULL DEFAULT 'new',      -- new/confirmed/false_positive/ignored
  PRIMARY KEY (id, found_at),
  UNIQUE (dedup_key, found_at)
) PARTITION BY RANGE (found_at);
```

其余表（字段从略）：

| 表 | 要点 |
|---|---|
| `users` / `roles` / `user_roles` / `api_tokens` | RBAC；内置角色为管理员和普通用户，其余按需自定义（D10，12.2 节） |
| `zones` | CIDR 与域名范围、网络位置（内网 / 公网，D21）、优先级、OOB 配置（令牌加密存储）、默认策略、出网能力 |
| `agents` / `agent_enroll_tokens` | 连接模式、地址（模式 B）、引擎版本、能力、高危能力授权、L4 状态（是否要求、是否支持（Windows 例外，D41）、是否启用、最近一次自检的时间和结果）、容量、证书序列号与到期时间、最后在线时间 |
| `snapshots` | 引擎、清单（jsonb）、清单签名、基线快照、规则数、是否当前版本、触发方式（发布后自动 / 手动 / 回滚）。回滚后「自动生成已暂停」的状态记在 `settings` 中（D51） |
| `samples` / `rule_samples` | 样本目标、所属区域、正样本或负样本；规则与样本的期望结论（命中/不命中/期望版本） |
| `validation_results` | 规则版本 × 样本 × 运行 → `tp/fp/tn/fn/error/incomplete` |
| `tasks` | 类型（含指纹联动 POC，D65）、参数、目标规格、选择器、联动设置（固定 POC 集、是否含 intrusive / dos）、调度约束、限制、统计 |
| `finger_results` | 最终 URL、状态码、标题、Server、产品（jsonb）、命中明细、技术栈、ICP、证书、TLS、是否完整；按月分区 |
| `debug_runs` | IDE 调试记录，每个目标一条：调试批次 `batch_id`（同一次运行的多个目标共用）、运行人、Agent、目标、AI 请求 ID（由 AI 自动测试触发时，D57）、测绘授权 ID（测绘目标，D56）、引擎版本、草稿内容摘要（nuclei 为 `body_sha256`，gxx 为 `sha256`）、结论（取值见 02 E02）、是否能连通（`reachable`，D60 按它计算比例）、是否反例（运行人或管理员标记）、请求数与耗时、命中证据（命中时那一条请求和响应，各截断到 64 KiB，D63）。联动测试（D65）每个目标也是一条（`kind = linkage`）：识别出的产品、跑过的 POC 和各自结论，命中的 POC 各带命中证据；它不作为单条规则的测试证据。单条规则的调试记录也是自动审核的测试证据（8.8 节），可见性跟随规则（D26）。默认保留 30 天，保留期不能短于测试有效期；被变更集用作测试证据的记录不清理 |
| `audit_logs` | 操作人、动作、资源、详情、来源 IP；按月分区、只追加 |
| `signing_keys` | 平台 CA、模板签名密钥、调试签名密钥、清单签名密钥、发布签名密钥（私钥加密存储，记录轮换历史） |
| `sync_sources` / `sync_jobs` | 上游源（gxx 内置库；nuclei 不同步，D29）、同步方式、差异与审核状态；每个上游文件上次同步时的 sha256 |
| `imports` | 导入批次：上传的文件、解析出的清单、勾选结果、依赖闭包、预览诊断、生成的变更集 |
| `settings` | 系统设置（键值）。审核策略按版本保存，自动审核记录引用策略版本 |
| `recon_providers` | 测绘数据源（D55）：类型（fofa / hunter / quake / zoomeye-cn / zoomeye / shodan / censys，D68）、Base URL、API 密钥（censys 为组织 ID 加访问令牌；主密钥加密）、默认拉取条数、配额提示、是否启用、出网方式（Server 直连 / 代理 / 借道 Agent） |
| `ai_providers` | AI 模型配置：协议、Base URL、API 密钥（加密）、模型、用途、能力、联网配置（8.14 节） |
| `ai_requests` | AI 使用记录：用户、用途、关联规则、实际服务的模型、token 用量、联网次数、轮数、**自动测试的次数和最终结论**（D57）、结果、是否涉及保密规则；原文默认不保存；按月分区，默认保留 3 年（与审计相同）。普通用户只能查看自己的记录，管理员查看全部 |
| `draft_autosaves` | 每个草稿最近 20 次自动保存，用于找回（8.8 节，03 ED-05） |
| `notifications` | 站内通知：接收人、事件、关联对象、是否已读；用户不在线时也不会丢失；默认保留 90 天（03 第 17 节） |
| `rule_search_docs` | 原文全文检索（D54）：每条规则的当前发布版本和当前草稿各一行 UTF-8 文本，`pg_trgm` GIN 索引；超过 1 MiB 的内容不建索引；查询时按保密分级过滤 |

**数据保留**：结果、审计和 AI 使用记录按月分区，按策略整区删除或归档（结果保留 12 个月，审计和 AI 使用记录保留 3 年）；调试摘要和命中证据保留 30 天（被用作测试证据的不清理，D63）；站内通知保留 90 天；测绘查询和候选目标默认保留 30 天（`recon_grants` 作为授权凭据保留 3 年，与审计相同）。请求/响应在库内默认截断为 64 KiB，完整证据进对象存储（D5）。

### 7.3 Redis 键设计

| 键 | 类型 | TTL | 用途 |
|---|---|---|---|
| `rf:agent:{id}:alive` | string | 30s | 在线状态（由心跳刷新） |
| `rf:agent:{id}:route` | string | 30s | Agent 所连的网关实例（仅多副本） |
| `rf:agent:{id}:cap` | hash | 30s | 剩余容量、在途作业数、占用的调试槽（Server 下发即时调用时占用；调用结束、中断或 Agent 重连时释放） |
| `rf:route:{instance}` | stream | 限长 | 投递给该实例所连 Agent 的消息（仅多副本） |
| `rf:sched:leader` | string | 15s | Scheduler 选主（仅多副本） |
| `rf:task:{id}:progress` | hash | 任务结束后 1 天 | 实时进度计数（定期落库） |
| `rf:debug:{batchId}` | stream | 批次结束后 1h | 调试批次的事件：逐条请求记录和逐目标结论，事件带 `runId`（SSE 消费）；请求记录合计上限 64 MiB，超过后只存摘要行（4.5 节）。批次可能跑一个小时以上，所以过期时间从批次结束算起 |
| `rf:agent:events` | pubsub | — | Agent 上线、离线、负载和 L4 状态变化，推送到 Agent 列表和节点概况（4.5 节） |
| `rf:ai:{sessionId}` | stream | 请求结束后 1h | AI 会话事件：进度、工具调用、结果（SSE 续读，D48） |
| `rf:notify:{userId}` | pubsub | — | 推送站内通知（通知本身存 PG 的 `notifications` 表） |
| `rf:recon:grant:{grantId}` | set | 到有效期 | 临时放行的目标集合，范围检查（L1）命中后直接判定通过（D56）；Redis 丢失时回落到 PG 的 `recon_grants` |
| `rf:lock:{name}` | string | 按需 | 分布式锁（快照发布、导入） |
| `rf:rl:{scope}:{key}` | string | 窗口 | API 限流 |
| `rf:cache:manifest:{snapshotId}` | string | 1d | 快照清单缓存 |
| `asynq:*` | — | — | 后台任务队列 |

Redis 中**没有**不可恢复的数据：Redis 丢失后，Agent 自动重连并重建在线状态，进度从 PG 重算，调试流和 AI 会话流丢失只影响正在进行的调试和 AI 请求。生产环境建议开启 AOF（everysec）。

---

## 8. 规则（YAML）管理核心设计

> 本平台管理的两类核心资产——nuclei POC 模板和 gxx 指纹规则——都是 YAML 文件。本章逐字段分析两种格式，并据此确定存储、编辑、校验、版本、引用、导入导出和测试的做法。
>
> 依据：nuclei v3.11.1 源码；nuclei-templates v10.5.3 全库统计（14,484 个模板）；gxx v1.8.1 源码（v1.8.3 未改动，2.3 节）与《指纹规则格式说明》《指纹数据与验证》；gxx 内置库全库统计（2,348 条规则）；GXX IDE 前端源码。文中的数字均为实测。

### 8.1 设计原则

| # | 原则 | 依据 |
|---|---|---|
| Y1 | **原文按字节保存。平台不做隐式的重排、重新序列化或换行转换** | gxx 加载规则时对文件全部字节计算 SHA256（`Source.SHA256`），样本记录按「规则 ID + 这个 SHA256」绑定，改一个字节（包括换行符）就失效；gxx 为此在 `.gitattributes` 中禁止 Git 转换 YAML 换行。nuclei 签名覆盖整个正文：验签前只把 CRLF 统一成 LF、去掉首尾空白，此外改缩进、改引号、删注释、调键顺序都会让签名失效。官方库 98.6% 的模板（14,277 个）带 PD 签名。重新序列化还会丢掉注释（官方库 161 个模板有注释），改变键顺序和块标量风格，在 diff 中产生大量噪声 |
| Y2 | **元数据从原文中抽取；数据库里的元数据只是索引，随时可以重建** | 引擎执行的是原文；标签、危害等级、产品这些元数据只用于检索和展示 |
| Y3 | **平台的管理信息存数据库，不写进 YAML** | 负责人、审核状态、质量结论、把握程度、疑点、归属依据、样本、保密分级（D26）都属于平台。gxx 自己也是这样做的：整理规则时的把握程度、疑点和依据记在《指纹核对表》里，不改规则正文 |
| Y4 | **以引擎自己的解析结果为准** | 三套解析器的语义不同。gxx 用 `go.yaml.in/yaml/v2` 的宽松模式（YAML 1.1，`yes`/`no`/`on`/`off` 都是布尔值；未知键在加载时被忽略；重复键后者覆盖前者）。nuclei 用自己包装的 `gopkg.in/yaml.v3`，默认是严格模式：这几个词只在目标字段是布尔类型时才转成布尔；**未知键和重复键都直接报错**；只有加了 `-no-strict-syntax` 才放宽成「重复键后者覆盖前者」。前端的 `yaml` 包默认按 YAML 1.2 解析。编辑器侧的解析只用于补全、高亮和定位，能否入库以执行器中引擎的解析结果为准 |
| Y5 | **路径和 ID 一样，是规则身份的一部分** | nuclei 的 workflow 按相对路径引用模板（官方 workflow 中有 282 处），模板按相对路径引用 helpers 文件（279 个模板）；gxx 内置库的路径约定是 `<分类>/<ID>.yaml` |

### 8.2 nuclei POC 模板的 YAML 细节（v3.11.1）

**顶层键**：

- 通用：`id`、`info`、`variables`、`constants`、`flow`、`self-contained`、`stop-at-first-match`、`signature`。
- 协议段：`http`（旧名 `requests`）、`dns`、`file`、`network`（别名 `tcp`）、`headless`、`ssl`、`websocket`、`whois`、`code`、`javascript`。
- workflow 文件只有 `workflows`，不能与协议段混用。
- nuclei 也能加载 JSON 格式的模板，平台只接受 YAML。

**info 字段**（`pkg/model/model.go`、`stringslice`）：

| 字段 | 写法 | nuclei 的解析行为 | 平台要注意的 |
|---|---|---|---|
| `name` | 字符串 | 必填，为空时加载失败 | 官方约定格式：「厂商 产品 - 漏洞类型」 |
| `author` | 字符串或列表 | 字符串按逗号拆分；每一项去掉首尾空白并**转成小写** | 官方库全部写成字符串，其中 1,584 个是逗号分隔的多个作者 |
| `severity` | `info` / `low` / `medium` / `high` / `critical` / `unknown`（先去首尾空白、转小写再识别） | 非 workflow 模板缺失时记为 `unknown`；`-validate` 模式下报错；其他取值解析失败 | 平台只允许 `critical` / `high` / `medium` / `low` 四级（D31，8.13 节）；workflow 不需要 |
| `tags` | 字符串或列表 | 同 `author`：拆分、去空白、转小写 | 官方库 14,267 个写成逗号分隔的字符串 |
| `description` / `impact` / `remediation` | 字符串 | — | 多行内容用 `\|` 块 |
| `reference` | 字符串或列表 | 字符串**同样按逗号拆分，而且不去空白、不转小写** | 写成字符串时，含逗号的 URL 会被拆坏；lint 要求写成列表（官方库只有 2 个写成字符串） |
| `classification` | 映射 | `cve-id`、`cwe-id` 可以是字符串或列表，会被**转成小写**；另有 `cvss-metrics`、`cvss-score`、`epss-score`、`epss-percentile`、`cpe` | 官方库 4,714 个模板有 `cve-id`。平台按大写 `CVE-` 显示，比较时不区分大小写 |
| `metadata` | 任意映射 | 引擎只透传 | 官方常用的键：`max-request`（12,228 个，官方规定由工具自动计算，不手写）、`verified`（7,458 个）、`vendor` / `product`（约 6,600 个）、`shodan-query`（6,306 个）、`fofa-query`（3,961 个） |

**ID**：

- 正则 `^([a-zA-Z0-9]+[-_])*[a-zA-Z0-9]+$`，允许大写和下划线，不允许点号。
- 官方库 14,484 个模板没有重复 ID，但有 532 个（3.7%）的 ID 与文件名不一致。其中一部分只是 ID 加了引号（如 `id: 'CVE-2014-6287'`），所以元数据必须用 YAML 解析器抽取，不能用正则。

**不满足就无法加载的条件**：`name` 非空；`author` 非空；ID 合法；至少有一个请求（workflow 除外）；workflow 文件不能混用协议段；默认严格模式下不能有未知键和重复键（Y4）。

**预处理指令**：解析 YAML 之前，nuclei 会把 `# !include:<文件>.yaml` 这样的注释行替换成被包含文件的内容。被包含的文件只能来自模板库目录或当前模板所在目录，最多嵌套 32 层。官方库没有使用这个指令。平台的 lint 禁止自研模板使用它（NL13），因为它让「看起来是注释」的一行改变了模板内容。

**签名行**（`pkg/templates/signer`）：

- 格式为文件末尾的 `# digest: <签名十六进制>:<签名者指纹>`，签名者指纹是签名者公钥 x 坐标的 MD5。
- 验签时取文件中**最后一个** `# digest: `，它之前的内容作为正文：先去掉首尾空白，再把 CRLF 统一成 LF。
- 被签名的数据是：正文，后面依次拼接每个「导入文件」的内容（每个文件前加一个换行）。对整体计算 SHA256 后做 ECDSA 签名。导入文件的内容不做换行统一。
- 导入文件只有三类：`code[].source`、`javascript[].code`（两者都要求字段值是单行、且指向一个存在的文件），以及扩展名为 `.js` 的 `flow` 文件。判断文件是否存在时，nuclei 用的是进程当前目录，所以执行器启动时要把工作目录设为快照根目录。否则路径会被当成一段内联代码。

由此得出四点：

- 正文中除换行符和首尾空白以外的任何变化都会让签名失效，包括缩进、引号风格、键顺序和注释。
- 被导入的文件一变（包括它的换行符），引用它的模板的签名也随之失效。
- **未签名或签名无效的 code 模板和 javascript 模板都会被加载器跳过**（N6）。javascript 这一条是按 v3.11.1 源码核对时确认的（`IsUnsignedJavascriptTemplate`）。官方库 961 个 code 模板和 199 个 javascript 模板全部带 PD 签名。其他协议的模板不受影响，因为 D7 决定不启用 `SignedTemplatesOnly`。
- 对 code 和 javascript 模板，如果文件里已经有别人的签名，`Sign` 会拒绝重新签名。所以平台修改官方的这两类模板后，要先去掉原来的签名行，经高危审核后再用平台密钥签名（8.12 节）。

**文件引用**：

- **helpers 载荷与字典**：在 `payloads` 中写相对路径。官方库有 279 个模板引用 `helpers/`，helpers 目录下有 258 个 txt 字典。路径相对于模板库根目录解析，并受沙箱限制。
- **workflow**：`workflows[].template: <路径>`（官方库 282 处）或 `tags: <标签>`（182 处），可以嵌套 `subtemplates` 和 `matchers`（199 个文件）。
- **导入文件**：见上文签名部分。

**影响评估用的统计**：

| 特征 | 模板数 | 影响 |
|---|---:|---|
| `code` 协议 | 961 | 必须签名；默认禁用，按 Agent 授权（D8） |
| `javascript` 协议 | 199 | 必须签名；默认禁用，按 Agent 授权（D8） |
| 依赖 `{{interactsh-url}}` | 630 | 需要 OOB（第 11 章）；其中只有约 61% 打了 `oast` 标签，所以平台从内容判断，不依赖标签 |
| 使用 `flow` | 2,181 | — |
| 使用 `variables` | 1,354 | — |
| `self-contained: true` | 1,870 | — |
| `unsafe: true` | 70 | 原始请求，属于高危特征 |
| 使用 `tcp:` 别名 | 301 | — |
| 使用已废弃的 `requests:` | 0 | — |

**官方格式约定**（`.yamllint`）：

- 禁止流式写法 `{}` 和 `[]`，列表和映射一律用块格式。
- 注释的 `#` 后面必须有空格。
- 连续空行最多 5 行。
- 不检查行宽、文档起始符、文件末尾换行和 truthy 值。

官方库中有 35 个 CRLF 文件、4 个含制表符的文件，没有带 BOM 的文件。

**体积**：中位数 1.36 KB，P99 约 5.7 KB。但最大的 `http/technologies/wordpress/plugins/wordpress-plugin-detect.yaml` 约 9.6 MiB，另有 1.25 MB 和 334 KB 的单文件。编辑器和存储都要按「绝大多数很小、少数极大」来设计（8.6 节）。

**与指纹的重叠**：`http/technologies/` 下的模板本质上是 nuclei 格式的指纹（如 `tech-detect`、`fingerprinthub-web-fingerprints.yaml`），官方 workflow 用它们实现「先识别产品，再跑对应 POC」。这些模板都是 `info` 等级，按 D31 不能进入 POC 库；平台的指纹统一用 gxx 规则管理（8.13 节）。

### 8.3 gxx 指纹规则的 YAML 细节（v1.8.1；v1.8.3 未改动）

**文件**：

- 一条规则一个文件，扩展名 `.yaml`（引擎也读 `.yml`），编码 UTF-8。
- 内置库路径为 `fingerYaml/<产品分类>/<规则ID>.yaml`，目录名必须等于 `info.product.category`。
- 内置库实测：2,348 个文件全部满足「ID = 文件名」；没有重复 ID；没有注释、CRLF、BOM 和制表符。

**顶层键**：`id`、`info`、`set`（全局变量，按声明顺序求值）、`rules`（子规则，按声明顺序保存）、`expression`（总表达式，如 `r0() || r1()`）。

**ID**：

- 只能由小写字母、数字和单个连字符组成，长度 3–96，库内唯一。注意它和 nuclei 的 ID 规则不同，nuclei 允许大写和下划线。
- ID 由产品键派生：`.` 换成 `-`；厂商段与产品段相同时只保留一段（`nginx.nginx` → `nginx`）。
- 同一产品有多条规则时追加后缀，如 `-login`、`-default-page`、`-console`、`-api`。

**info 字段**：

| 字段 | 必填 | 说明与平台注意点 |
|---|---|---|
| `name` | 是 | — |
| `author` | 是 | 规则作者，不是产品厂商 |
| `verified` | 否 | 不写表示「未知」，与 `false` 含义不同（SDK 用 `VerifiedDeclared` 区分）。内置库有 1 条没写 |
| `description` | 是 | — |
| `reference` | 否 | 列表。内置库中出现过只写一个 `-` 的空项，解析后是空字符串，lint 要提示 |
| `tags` | 否 | **逗号分隔的字符串**，与 `product.tags` 的列表写法不同 |
| `created` | 是 | 格式为 `YYYY/MM/DD` |
| `product` | 标准格式必填 | 见下表 |
| `services` | TCP/UDP 规则必填 | `{protocol, transport: tcp/udp, ports: [1–65535]}` |
| `metadata` | 否 | 任意映射，引擎只透传 |

已经不再支持、但仍会出现在旧规则中的写法：`info.severity`、`affected`、`solutions`、`classification`，根级 `transport`，`payloads`，`type: ssl` / `type: tls`。严格校验会把前几项报为 `unknown-key`，`type: ssl` / `tls` 则在加载时直接报错。GXX IDE 导入时会直接删除这些写法。

**产品声明 `info.product`**（共 11 个字段）：

| 字段 | 约束 |
|---|---|
| `id` | `厂商段.产品段`，恰好一个点；由小写字母、数字、连字符组成，总长 ≤ 96 |
| `name` | 1–200 个字符；中文产品保留中文名 |
| `vendor` | 可以省略，不确定时就不写 |
| `category` | 14 个取值之一：`application` `middleware` `framework` `operating-system` `cms` `database` `web-server` `security` `library` `hosting-panel` `device` `network-device` `iot` `other` |
| `identity` | `product`：命中即确认是这个产品；`signal`：只是技术线索 |
| `assurance` | `verified`：需要有可访问的官方链接；`inferred`：推断 |
| `tags` | ≤ 8 个，由小写字母、数字、连字符组成，不能重复 |
| `aliases` | ≤ 16 个 |
| `cpe` | CPE 2.3 格式，有依据才填 |
| `references` | ≤ 16 个 http(s) 链接；`verified` 时必填；不能含账号信息，不能用占位域名 |
| `description` | ≤ 500 个字符 |

**一致性是最关键的约束**：

- 同一个 `product.id` 在所有规则中的声明必须**逐字段完全相同**，列表的顺序也要相同（源码用 `slices.Equal` 比较）。
- 只要有一处不一致，整个规则集就加载失败，报 `ProductConflictError`，错误里会指出产品、两条规则和第一个不同的字段。
- 内置库有 2,190 个产品，其中 137 个由多条规则共用，最多一个产品有 5 条规则（如 `qianxin.tianqing`）。修改这类产品的任何字段，都必须在同一次发布中改掉它的全部规则文件。

**子规则 `rules.<名称>`**：

| 字段 | 说明 |
|---|---|
| `request.type` | `http`（默认）、`tcp`、`udp`；加载时转小写；其他值（包括 `ssl`、`tls`）直接报错 |
| `request.method` / `path` / `headers` / `body` | HTTP 请求。method 会转成大写，省略时为 GET。headers 是映射，**发送顺序不保证**，需要精确顺序时用 `raw` |
| `request.follow_redirects` | 默认 true。注意它用下划线，而 TCP 字段用连字符（`data-type`、`read-size`），表单和 lint 都要区分 |
| `request.raw` | 原始 HTTP 报文（块标量），优先于 method / path |
| `request.host` / `data` / `data-type` / `read-size` / `read-timeout` / `read-idle` | TCP/UDP 请求；host 推荐写成 `"[{{domain}}]:端口"` |
| `expression` | 子规则的 CEL 表达式，必填 |
| `output` | 命中后注入后续规则的变量；`product_version` 是产品版本，≤ 128 字节 |

- 子规则名重复时，**后一个会静默覆盖前一个**，不报错（`RuleMapSlice` 的实现），lint 要提示。
- 内置库有 819 条规则包含多个子规则，6 条有版本提取。

**YAML 与 CEL 的交界处**（gxx 文档列出的常见错误，平台 lint 和表单都要处理）：

1. 表达式含 `: ` 时必须加引号，否则 YAML 无法解析，例如 `b"Server: nginx"`。
2. 单引号字符串中的单引号要写两次。双引号字符串中 `\` 是转义符，所以官方示例里正则的 `\.` 写成了 `\\.`。
3. `response.headers` 的键一律是小写，写 `response.headers["Server"]` 永远取不到值。
4. `response.body` 和 `raw_header` 是 bytes 类型，要用 `bcontains`、`ibcontains`、`bmatches`，用字符串方法会编译失败。
5. `sha1`、`sha256`、`randomAlpha` 这些函数并不存在，只有编译时才会发现。

**引擎版本会改变规则语义**：gxx 1.8.1 改了 `request.headers` 键的大小写、raw 规则中 `response.raw_header` 的格式等行为，同一条规则在不同引擎版本上结果可能不同。因此平台为每一次校验和样本运行都记录引擎版本（8.11 节）。

### 8.4 两种格式的统一元数据

平台从两种 YAML 中抽取同一套元数据，用于检索、展示和产品关联。抽取在执行器中完成，用的是引擎的解析结果（Y4）。

| 平台字段 | nuclei 来源 | gxx 来源 | 归一化 |
|---|---|---|---|
| 规则 ID | `id` | `id` | 原样 |
| 名称 | `info.name` | `info.name` | — |
| 作者 | `info.author`（已拆分、转小写） | `info.author`（按逗号拆分） | 列表，去重 |
| 标签 | `info.tags`（已拆分、转小写） | `info.tags`（逗号字符串）+ `info.product.tags` | 列表，小写，去重；两处来源分开记录 |
| 危害等级 | `info.severity`（四级，D31） | — | 指纹没有危害等级 |
| 产品 / 厂商 | `metadata.product` / `metadata.vendor` | `info.product.id` / `vendor` | 用于产品 ↔ POC 关联（第 10 章） |
| CVE / CWE | `classification.cve-id` / `cwe-id` | — | 大写显示 |
| CPE | `classification.cpe` | `info.product.cpe` | — |
| 请求类型 | 出现了哪些协议段 | `rules[].request.type` 的集合 | — |
| 是否需要 OOB | 是否含 `{{interactsh-url}}` | 是否用到反连 | D9：gxx 反连默认禁用 |
| 高危特征 | code / file / headless / javascript 协议，`unsafe: true`，`intrusive` / `dos` 标签 | raw 请求、`sleep`、反连 | 触发 D8 门禁和审核 |
| 请求数 | `metadata.max-request`，同时由平台计算实际值 | 去重后的请求数 | 二者不一致时 lint 提示 |
| 引用的文件 | `payloads` 中的路径、导入文件 | — | 写入引用表（8.9 节） |
| 签名状态 | 无签名 / PD 有效 / 平台有效 / 无效 | 不适用 | — |
| 来源验证声明 | `metadata.verified` | `info.verified`（三态） | — |

### 8.5 存储模型

**规则身份**：

- `(engine, namespace, rule_key)` 唯一，`rel_path` 是规则在快照中的相对路径。
- ID 或路径发生变化（重命名、移动，或者上游改名）时，记入 `rule_aliases`（旧 ID / 旧路径 → 新规则）。历史结果、样本和产品关联通过别名仍然查得到。上游确实会改名：gxx 从 1.7.0 升到 1.8.x 时，把 2,349 个旧 ID 改名或合并，并发布了《指纹标识对照表》。

**版本内容**：`rule_versions.content` 用 `bytea` 按字节保存，不用 `text`，避免数据库层的编码转换。同时保存以下字段：

| 字段 | 说明 |
|---|---|
| `sha256` | 全文字节的摘要。既是 Agent 拉取 blob 的键，也是 gxx 样本记录的绑定键 |
| `body_sha256`（仅 nuclei） | 去掉签名行和首尾空白后的正文摘要，用来判断「内容没变，只是签名变了」 |
| `encoding_flags` | 是否有 BOM、CRLF、制表符、末尾缺换行、非 UTF-8 |
| `engine_version` | 校验时使用的引擎版本 |
| `parse_status`、`diagnostics` | 解析结果和诊断（8.7 节） |
| `meta` | 8.4 节的统一元数据 |
| `signature`（nuclei） | 签名者指纹和验证结果：`pd` / `platform` / `invalid` / `none` |

**其他存储**：

- **非 YAML 文件**：helpers 字典、载荷，以及 code / javascript 引用的源码文件，存在 `rule_assets` 中，按 sha256 内容寻址并记录 `rel_path`，与规则一起进入快照。
- **引用关系**：解析规则时生成 `rule_refs(from_version, kind, target_path, target_rule)`。`kind` 取值为 `workflow-template`、`workflow-tag`、`payload-file`、`import-file`。gxx 的产品归属不放在这张表里，直接由 `rules.product` 表达。引用关系用于 8.9 节的影响分析。
- **产品库（gxx）**：`products` 表保存每个产品的规范声明（11 个字段，列表保持原顺序），是产品编辑的入口（D19 已确认）。
- **管理信息**（Y3）：放在 `rules` 表，包括负责人、状态、质量、保密分级（D26）、把握程度（high / medium / low，对应 gxx 核对表）、疑点、归属依据和备注。
- **大文件**：超过 1 MiB 的版本内容放对象存储（与 D5 共用），数据库只保存摘要和元数据；没有部署对象存储时仍存在数据库中。所有内容都按 sha256 去重，同一份内容只存一次。

**D18（已确认）：规则原文以 PostgreSQL 为准**，发布快照时可以同步一份只读 Git 镜像（18.5 节）。

### 8.6 编辑与往返保真

**问题**：GXX IDE 的表单编辑用 `formToYaml` 把整个表单重新序列化成 YAML。对它自己新建的规则没有问题；但打开已有文件再保存时，会丢掉注释，改变键顺序、引号和块标量风格，文件的 SHA256 随之改变，gxx 样本记录失效。平台编辑的主要是官方库、第三方和团队已有的文件，必须改成「最小修改」。

**做法**：

1. 文本视图（Monaco）是主编辑方式。表单视图只是对文本的结构化操作，两者编辑的是同一份原文。
2. 表单修改一个值时，用 `yaml` 包的 CST 接口只改动这个节点对应的文本：`Parser` 解析出 CST，`CST.visit` 按路径找到节点，`CST.setScalarValue` 改值，`CST.stringify` 输出。CST 保存了全部源文本，没改的部分原样输出。
3. 新增或删除键、列表项时，参照相邻兄弟节点的缩进生成文本片段，插入或删除对应的行。
4. 每次表单编辑后重新解析，比较修改前后的语义树。只有目标路径发生变化时才接受；否则放弃这次最小修改，改为展示 diff，由用户确认。
5. nuclei 只为 `info` 段提供表单（名称、作者、危害等级（四选一）、标签、参考、分类、metadata），请求和匹配器在文本中编写。gxx 沿用 GXX IDE 的完整表单（基本信息、产品、服务、set、子规则），但写回方式换成上面的最小修改。

**表单写入值时的引号规则**：优先沿用原值的写法（不加引号、单引号、双引号或块标量）。新值在原写法下不合法、或者含义会变时，再按下表选择。`CST.setScalarValue` 不做类型检查，这一步必须由平台完成。

| 值的情况 | 写法 | 原因 |
|---|---|---|
| 普通字符串，在 YAML 1.1 和 1.2 下都解析成同一个字符串 | 不加引号 | 与两个规则库的现有风格一致 |
| 写入类型不固定的字段（gxx 的 `set`、`output`，两种格式的 `metadata`），而且值会被解析成非字符串：`yes` / `no` / `on` / `off` / `y` / `n`（gxx 按 YAML 1.1 解析成布尔值）、`true` / `false`、`null` / `~`、数字、前导零（`0755` 按八进制解析成 493）、`1.10`（解析成浮点数 1.1） | 双引号 | 否则值会被悄悄改变，例如 gxx `set` 里的 `on` 变成布尔值 true。字段类型固定为字符串时，两个解析库都保留原文，没有这个问题 |
| 含 `: ` 或 ` #`；以 `-` `?` `:` `,` `[` `]` `{` `}` `#` `&` `*` `!` `\|` `>` `'` `"` `%` `@` 或反引号开头；首尾有空格 | 加引号 | 否则不是合法的普通标量，或者含义改变 |
| CEL 表达式、正则等含 `\` 的值 | 单引号，值中的 `'` 写成 `''` | 双引号字符串会处理 `\` 转义：`\d`、`\.` 是非法转义，解析直接失败；`\b` 是合法转义（退格符），正则里的单词边界会被悄悄换成退格字符，规则永远不命中（YC03）。单引号字符串里的 `\` 就是它本身 |
| 多行文本（`description`、`raw` 请求、长表达式） | 块标量 `\|`，保留原来的末尾换行处理方式（`\|`、`\|-`、`\|+`） | — |

**编辑器设置**（Monaco）：

- **换行符**：打开时按原文检测是 LF 还是 CRLF，保存时保持不变。Monaco 一个文档只能有一种换行符，混合换行的文件一打开就会被统一。所以 L0 标记为「混合换行」的文件以只读方式打开，用户确认「编辑会统一换行符」后才能编辑。
- **BOM**：浏览器解码时默认去掉 BOM。服务端在 `encoding_flags` 中记录原文是否带 BOM，保存时按记录恢复；去掉 BOM 必须由用户显式操作。
- **缩进**：用空格缩进，宽度按原文检测。YAML 不允许用制表符缩进。
- **不做隐式格式化**：关闭保存时格式化、自动去掉行尾空格、自动补末尾换行。需要规范化时，用户显式执行「格式规范化」。结果作为单独的版本保存，diff 中清楚可见，并提示后果：nuclei 签名失效（code / javascript 模板需要重签），gxx 样本记录失效。

**并发与合并**：

- 保存时带上打开文件时的 `base_sha256`。如果服务端的草稿已经被别人改过，不覆盖，而是返回冲突。MVP 并排展示 diff，由用户手工合并；阶段 2 提供三方合并：基准是 `base_sha256` 对应的内容，一方是当前编辑的内容，另一方是服务端最新的草稿。
- 三方合并按行进行。YAML 是按行组织的，按行合并时冲突最容易看懂。合并结果重新跑 L0–L3 校验（8.7 节）。
- gxx 上游同步时，fork 规则的合并用同一套机制（8.10 节）。

**大文件**（8.2 节：绝大多数很小，个别接近 10 MiB）：

| 文件大小 | 编辑方式 |
|---|---|
| ≤ 512 KiB | 完整功能：表单、实时 Schema 校验、大纲 |
| 512 KiB – 8 MiB | 只能文本编辑；保存时由服务端校验 |
| > 8 MiB | 只读预览开头部分；通过下载、上传替换来修改 |
| 上限 | 单文件默认 32 MiB，超过则拒绝导入 |

以上阈值都是默认值，可以配置。

### 8.7 校验与诊断

**分层**：每一层都在执行器中用引擎自己的代码完成，Server 只负责编排。编辑器里的实时校验只是预览（Y4）。

| 层 | 检查内容 | nuclei | gxx | 不通过时 |
|---|---|---|---|---|
| L0 字节 | 大小、UTF-8、BOM、换行（CRLF / 混合）、制表符、NUL 字节、末尾换行 | 同左 | 同左 | 超限或不是 UTF-8：拒绝；其余写入 `encoding_flags` 并提示 |
| L1 语法 | YAML 解析、重复键 | 默认严格模式，重复键报错 | 宽松模式不报重复键，由平台补查（YC02） | 错误，带行列号 |
| L2 结构 | 字段名、类型、必填项 | 严格模式下未知键报错；编辑器用 `nuclei-jsonschema.json` 实时提示 | `ValidateRule(Strict=true)`：未知键、ID、产品声明、服务声明等。诊断带编码、字段路径（如 `info.product.tags.1`）和行号 | 错误 |
| L3 编译 | 引擎完整编译，加上嵌入语法检查（SX 组，8.15 节） | `ParseTemplate`：DSL、matcher、extractor、变量、载荷文件；语法检查补上引擎运行时才检查的 `{{…}}` 表达式、XPath、原始 HTTP 报文等，并定位到字符 | 编译全部 CEL 表达式；`InspectRule` 给出元数据和 `MissingMetadata`（待补充项）；语法检查按两种方言编译 CEL 中的正则 | 错误 |
| L4 lint | 平台规则（见下方目录）和编写规范检查（NS01–NS13，D64） | NL01–NL16 | GL01–GL12 | 按级别处理：错误阻止提交，警告进入审核视图 |
| L5 库级 | 放到整个库（或「已发布内容 + 本次变更集」）中检查 | ID 唯一；workflow 和载荷文件的引用有效 | 产品声明一致（预检 `ProductConflictError`）；ID 唯一 | 错误阻止发布 |
| L6 样本 | 样本回归（8.11 节） | 同左 | 同左 | 按质量策略处理 |

诊断结果与引擎版本绑定。引擎升级后要对全库重跑 L1–L5（8.9 节）。

**诊断格式**：两种引擎的诊断和平台 lint 统一成 `{code, level, layer, message, path, range, engine_version, fix}`。

- `path` 是 YAML 路径，如 `http[0].matchers[1].words`。
- `range` 是行列区间：行从 1 开始；列按 Unicode 码点计，从 1 开始。浏览器显示时换算成 Monaco 使用的 UTF-16 列（8.15.3）。
- `fix` 是可选的自动修复，表示为结构化描述 `{path, op, value, style}`，例如把 `info.reference` 从字符串改成列表。由浏览器按 8.6 节的规则用 CST 执行，预览 diff 后由用户确认。服务端不生成文本补丁，也不改写 YAML。
- 编辑器中显示为波浪线和问题面板；结果存入 `rule_versions.diagnostics`。

**nuclei 错误的定位**：YAML 层的错误自带行号（`yaml: line N: ...`），但编译阶段的错误大多只有文字说明。平台按以下顺序定位：

1. 错误文本带行号时直接使用。
2. 嵌入语法（正则、DSL、jq、JavaScript 等）的错误，由语法检查器在对应字段上用同一个库重新编译，定位到字符（8.15 节）；与引擎的诊断合并为一条，保留引擎的原文。
3. 错误文本含字段名、matcher 名或表达式片段时，在 CST 中查找对应节点；有多处时全部标出。
4. 都没有时，标在对应协议段的起始行，如 `http[0]`。

**lint 目录**：除 NL15 外，每条规则都可以在系统设置中调整级别或关闭，也可以按来源设置不同级别（例如对按需导入的模板只提示 NL01）。自动审核要求没有错误，默认也不允许警告（D37，8.8 节）。嵌入语法的检查编号为 SX，属于 L3，见 8.15.2。

*通用（两种格式都适用）*

| 编号 | 检查 | 默认级别 | 说明 / 自动修复 |
|---|---|---|---|
| YC01 | 编码与换行：BOM、CRLF、混合换行、末尾缺换行、行尾空格 | 提示（混合换行为警告） | 只提示，不自动修改（Y1） |
| YC02 | 重复键（包括 gxx 的子规则名） | 错误 | nuclei 默认严格模式本来就会报错；gxx 会静默采用后一个，平台补上这项检查 |
| YC03 | 双引号字符串中的 `\b` `\t` `\n` `\r` `\0` `\a` `\e` `\v` `\f` 等转义 | 警告 | 这些是合法的 YAML 转义，会被转换成控制字符；最常见的是正则单词边界 `\b`。自动修复：改成单引号 |
| YC04 | 类型不固定的字段中，未加引号、会被解析成非字符串的值（见 8.6 节的引号规则） | gxx：警告；nuclei：提示 | 自动修复：加引号 |

*nuclei*

| 编号 | 检查 | 默认级别 | 说明 / 自动修复 |
|---|---|---|---|
| NL01 | ID 与文件名不一致 | 自研：错误；导入：提示 | 官方库有 532 个不一致，导入时不因此拦截 |
| NL02 | 缺少 `description`、`reference`；CVE 模板缺少 `classification.cve-id` | 警告 | 缺少 `severity` 归入 NL15 |
| NL03 | `reference` 写成字符串 | 警告 | 会按逗号拆分。自动修复：改成列表 |
| NL04 | `classification.cve-id` 与 ID 中的 CVE 编号不一致 | 警告 | — |
| NL05 | `metadata.max-request` 与实际请求数不一致 | 提示 | 自动修复：改成计算值 |
| NL06 | 弱匹配器：只有状态码匹配；只匹配一个常见词；有多个匹配器但没写 `matchers-condition: and`（默认是 or） | 警告 | D6 把它算作高风险变更，不自动发布 |
| NL07 | 高危特征：code、file、headless、javascript 协议，`unsafe: true`，`intrusive` / `dos` 标签 | 提示 | 不算缺陷。自动审核默认把含高危特征的变更集转人工（D38，8.8 节）；gxx 上游同步按 D6 处理；code 模板必须人工审核（D40） |
| NL08 | 引用的 helpers / 载荷文件不存在，或路径越出模板库 | 错误 | 属于 L5 |
| NL09 | workflow 引用失效：路径不存在；按标签引用时一个模板也匹配不到 | 路径：错误；标签：警告 | 属于 L5 |
| NL10 | 不符合官方格式约定：流式写法 `{}` `[]`、注释的 `#` 后缺空格、连续空行超过 5 行 | 提示 | 官方仓库用 pre-commit 运行 yamllint、行尾空格检查和末尾换行检查，准备回馈上游的模板应满足这些约定 |
| NL11 | 签名问题：有多个 `# digest:` 行；签名行后面还有内容；已签名模板的正文被修改；code / javascript 模板没有有效签名 | 前两项：code / javascript 为错误，其他为提示；后两项：提示 | 签名行必须是文件的最后一行。code / javascript 草稿没有签名、或修改后签名失效是正常状态，只提示「发布时由平台签名」（8.12 节），不阻止提交，也不影响自动审核；发布流程保证已发布版本的签名有效 |
| NL12 | 使用已废弃的 `requests:` | 警告 | 官方库已全部改用 `http:`。自动修复：改名 |
| NL13 | 使用 `# !include:` 预处理指令 | 自研：错误 | 见 8.2 节 |
| NL14 | `author`、`tags` 含大写字母 | 提示 | nuclei 会转成小写，平台显示转换后的值 |
| NL15 | 危害等级不合规：缺失，或转小写后不是 `critical` / `high` / `medium` / `low`（包括 `info`、`unknown`）；写法不规范（大写、带空格） | 前者错误，固定不可调；后者警告 | workflow 豁免。写法问题的自动修复：改成小写（8.13 节） |
| NL16 | 危害等级与 CVSS 不一致：`cvss-metrics` 是 CVSS 3.x / 4.0 向量且有 `cvss-score` 时，分数所在区间对应的等级与 `severity` 不同 | 警告 | 等级可以结合实际影响调整，所以只提醒；官方库有 134 个这样的模板（8.13 节） |

*编写规范（D30、D64）*

规范的内容由 D64 逐项确定（2026-12-07，18.14 节），完整条文和示例见 [05 测试样例](design/05-nuclei测试样例.md) 第 5 节。只对自研模板（含 AI 生成的）按下表的级别检查：结构类条款为错误，不能提交；内容类条款为警告，变更集转人工审核（D37）。按需导入的官方 / 第三方模板一律只提示，不影响自动审核（按来源设置级别，03 SY-05）。不能机器检查的条款放进 AI 检查的系统提示（8.14.7）。

| 编号 | 检查 | 默认级别 | 说明 |
|---|---|---|---|
| NS01 | 目录：自研模板放在 `custom/<厂商>/<产品>/<ID>.yaml`，不针对具体产品的放在 `custom/generic/<漏洞类型>/<ID>.yaml`；写了 `metadata.vendor` / `product` 时必须与目录名一致 | 错误 | 厂商、产品取产品库的产品键（`seeyon.oa` → `custom/seeyon/oa/`），这样自研 POC 能直接关联到产品（第 10 章）。统一放在 `custom/` 下，是为了避开 nuclei 的保留目录（`github/`、`gitlab/`、`s3/`、`azure/` 建索引时跳过，`pkg/catalog/config/template.go:176`；gitlab、github 本身就是常见厂商），也不与导入模板的原路径混在一层。新建 POC 和 AI 生成时，平台按所选产品和 ID 自动给出路径 |
| NS02 | ID：CVE、CNVD 等编号类写成大写编号（`CVE-2026-12345`、`CNVD-2026-01234`）；其余用小写字母、数字和连字符，写成「厂商-产品-漏洞类型」（`seeyon-oa-fileupload-rce`）；文件名等于 ID（NL01） | 错误 | 引擎只要求 ID 符合 `^([a-zA-Z0-9]+[-_])*[a-zA-Z0-9]+$`（`pkg/templates/parser_validate.go`） |
| NS03 | 必填字段：`name`、`author`、`severity`、`description`；CVE 模板另需 `reference` 和 `classification` 的 `cve-id`、`cwe-id`、`cvss-metrics`、`cvss-score`；CNVD 等其他编号的另需 `reference` | 错误 | 引擎只要求 `id`、`name`、`author`；与 NL02 重叠的项只报 NS03。`remediation`、`impact`、`epss-score`、`cpe` 选填（EPSS 每天在变，新漏洞常常还没有 CPE） |
| NS04 | 格式：两个空格缩进、LF 换行、UTF-8 不带 BOM、没有行尾空白 | 错误 | 编辑器新建的文件默认满足；只检查，不自动改写（Y1） |
| NS05 | 附属文件：自研的字典、载荷放在 `custom/helpers/<用途>/` | 错误 | 可以引用已导入的官方 helpers |
| NS06 | 描述语言：`name`、`description`、`impact`、`remediation` 用中文；`name` 写成「厂商 产品 - 漏洞类型」（如「致远 OA - 任意文件上传」） | 警告 | AI 生成时按中文写 |
| NS07 | 厂商、产品与测绘语句：放在 `custom/<厂商>/<产品>/` 下的模板必须写 `metadata.vendor`、`metadata.product`，并至少写一条已接入数据源的语句（`fofa-query`、`hunter-query`、`quake-query`、`zoomeye-query`、`shodan-query`、`censys-query`，D68） | 警告 | 产品库中还没有这个产品键时另给一条提示，可以先写。`max-request` 由 NL05 计算；`verified` 不要求，平台以测试记录为准 |
| NS08 | 标签：CVE 模板带 `cve`、`cve<年份>`，CNVD 带 `cnvd`、`cnvd<年份>`；至少一个漏洞类型标签（如 `rce`、`sqli`、`lfi`、`xss`、`ssrf`、`unauth`、`default-login`）；带厂商、产品标签 | 警告 | 与官方库的写法一致 |
| NS09 | 标签不在词表中 | 提示 | 词表 = 官方库现有标签 + 平台已发布规则的标签，用来发现拼写错误 |
| NS10 | 副作用标记：用了 PUT、DELETE、文件上传等可能改变目标状态的请求，却没带 `intrusive` | 警告 | 机器只能按请求特征判断；是否真有副作用、是否该带 `dos`、上传的测试文件是否清理，放进 AI 检查 |
| NS11 | OOB：只用 `{{interactsh-url}}`，用了就要带 `oast` 标签 | 警告 | 写死的 dnslog、ceye 等外部域名也报这一条 |
| NS12 | 地址：请求里写死了主机名或 IP，没有用 `{{BaseURL}}`、`{{RootURL}}`、`{{Hostname}}` 等变量 | 警告 | — |
| NS13 | 作者：`author` 写团队名（系统设置「编写规范 → 团队名」）；改写他人或官方模板时保留原作者、追加团队名 | 警告 | 团队名没有设置时不检查；个人归属看平台的提交和审核记录 |

匹配条件不额外规定（D64 第 8 项），沿用 NL06 的弱匹配器检查。只放进 AI 检查的条款：多条路径的探测加 `stop-at-first-match: true`；`unsafe: true` 只在必须发送畸形报文时使用；执行命令只用无害命令（如输出随机串）；有副作用的验证尽量清理；危害等级的判定依据（8.13 节）；0day、客户专用的规则提醒标为保密（D26）。

*gxx*

| 编号 | 检查 | 默认级别 | 说明 / 自动修复 |
|---|---|---|---|
| GL01 | ID 格式（小写字母、数字、单个连字符，长度 3–96） | 错误 | `ValidateRule` 也会报；lint 额外给出按产品键生成的建议 ID |
| GL02 | ID 与文件名不一致；所在目录与 `info.product.category` 不一致 | 警告 | 内置库全部满足 |
| GL03 | 已废弃写法：`info.severity`、`affected`、`solutions`、`classification`，根级 `transport`，`payloads`，`type: ssl` / `tls` | 错误 | 自动修复：删除（与 GXX IDE 导入时的处理相同）；`type: ssl` / `tls` 需要人工改写 |
| GL04 | 键名的下划线和连字符写反：`follow-redirects`（应为 `follow_redirects`）；`data_type`、`read_size`、`read_timeout`、`read_idle`（应为连字符） | 错误 | 宽松加载时这些键会被静默忽略。自动修复：改名 |
| GL05 | 产品声明与产品库、或与同产品的其他规则不一致 | 错误 | 属于 L5；不修正会导致整个规则集加载失败。自动修复：按产品库中的声明改写（D19） |
| GL06 | 表达式中 `response.headers["..."]` 的键含大写字母 | 错误 | 键一律是小写，永远取不到值。自动修复：改成小写 |
| GL07 | 对 bytes 类型（`response.body`、`response.raw_header`）使用字符串方法；调用不存在的函数（如 `sha1`、`sha256`、`randomAlpha`） | 错误 | L3 编译也会失败；lint 额外给出改法，如 `contains` → `bcontains` |
| GL08 | 子规则没有被总表达式引用；总表达式引用了不存在的子规则 | 前者警告，后者错误 | 后者 L3 编译也会失败 |
| GL09 | `reference` 中有空项；`created` 不是 `YYYY/MM/DD` 格式 | 警告 | — |
| GL10 | 没有声明 `info.verified` | 提示 | 「未知」与 `false` 含义不同 |
| GL11 | `identity: product` 的规则只匹配通用特征（只有状态码，或只匹配 `server` 头） | 警告 | `product` 表示「命中即认定是这个产品」，通用特征会导致误报 |
| GL12 | 表达式用到 `response.jarm` | 提示 | 执行器会为这条规则开启 JARM，每个 HTTPS 目标多发 10 个 TLS 探测，测绘目标同样计入限速（X6） |

### 8.8 版本、差异与审核

**状态机**（02 执行逻辑附录 A）：

```
规则（rules.status，只描述已发布内容）
  unpublished ──首个版本发布──► published ──弃用──► deprecated
                                  │  ▲                │
                                  └──┘ 发布新版本      └──恢复──► published

变更集（changesets.status，草稿的进度看它）
  open ──提交──► checking ──通过──► review ──审核通过──► approved ──签名并在事务中发布──► published
   ▲               │ 未通过 / 撤回     │ 驳回 / 撤回         │ 基准版本已变化或撤回
   └───────────────┴───────────────────┴─────────────────────┘
  checking ──通过，并满足自动审核条件（D28）──► approved（跳过 review）
  open ──放弃──► cancelled
```

- **版本不可变**：只有草稿可以修改。每次发布都生成新的 `rule_versions` 记录；回滚等于把旧版本的内容重新发布成一个新版本，历史完整保留。
- **草稿**：自动保存（9.5 节）只覆盖草稿，不产生版本。保留最近 20 次自动保存（`draft_autosaves`），在编辑器的「草稿历史」中查看和恢复，用于找回误改的内容。
- **一个草稿只属于一个变更集**：规则的草稿同一时间只能属于一个未结束的变更集。要加入另一个变更集，先从原变更集中移出（原变更集处于 open 状态时）。提交时只能新建变更集，或加入自己创建的、处于 open 状态的变更集。
- **快照**：规则发布后自动生成并发布新快照（D25，5.6 节），Agent 随后差量同步；快照可以回滚，回滚后暂停自动生成（D51，见下方）。
- **弃用**（D49）：弃用的规则从下一个快照中移除，新任务选不到；历史版本、结果、调试记录和别名照常保留。被已发布的 workflow 引用的模板，弃用时要在同一个变更集中修改这些 workflow，否则 L5 报 NL09。恢复后重新进入快照。gxx 上游删除的规则也按弃用处理（8.10 节）。
- **删除**（D50）：发布过的规则只能弃用，不能删除。从未发布过的规则，放弃草稿时连同规则一起删除（记审计）。变更集的成员类型中没有「删除」。
- **快照回滚**（D51）：管理员把旧快照重新设为当前后，自动生成暂停，页面顶部提示「当前使用的是回滚后的旧快照，自动生成已暂停」。这期间规则照常可以发布，但不生成新快照；新任务按当前快照中的版本执行（任务的规则选择从当前快照的清单中解析）。管理员修好问题后手动恢复，恢复时按全部当前发布版本生成一个新快照。暂停和恢复都记审计。
- **审核策略**：默认自动审核——检查没有问题、测试通过、并且不含高危特征的变更集自动通过（D28、D38，见本节末尾）；管理员可以改为全部人工审核。gxx 上游更新按 D6 处理：低风险变更自动发布，其余人工审核。

**差异视图**：审核页同时展示三种。

| 视图 | 内容 | 用途 |
|---|---|---|
| 文本 diff | 按行比较原文；换行符、BOM、行尾空格、制表符的变化单独标出 | 看实际改了哪些字节 |
| 结构 diff | 两个版本分别解析后按 YAML 路径比较，如 `info.severity: high → critical`、`http[0].matchers[1].words` 新增一项 | 排除格式干扰，看语义变化 |
| 元数据与风险 diff | 8.4 节的统一元数据，以及诊断、高危特征、请求数、引用关系的变化 | 一眼看出「这次改动引入了 `unsafe: true`」「新增了一个弱匹配器」 |

两种特殊情况会单独标出：

- `body_sha256` 不变、`sha256` 变了：「仅签名变化」。
- 语义树不变、原文变了：「仅格式变化」。仍然需要审核，因为 gxx 样本记录会失效，nuclei 签名也可能失效。

**变更集（changeset）**：一组必须同时发布的规则版本。

- 典型场景：
  - 修改 gxx 产品声明：同产品的全部规则一起改（最多 5 条）。
  - 重命名被 workflow 引用的 nuclei 模板：模板和所有引用它的 workflow 一起改。
  - 修改 helpers 或导入文件：文件、引用它的模板、重新签名一起完成。
  - gxx 上游同步的一批变更；一次导入的一批模板。
- 变更集作为一个整体走 checking → review → approved → published。L5 库级检查在「已发布内容 + 本变更集」上运行。发布在一个数据库事务内完成：要么全部生效，要么都不生效。
- 单条规则的普通修改，就是只含一个版本的变更集。
- **成员类型**（`changeset_members`，7.2 节）：规则版本（新增、修改、改名或移动）、附属文件、产品声明（新建、修改、弃用）、弃用、恢复。

**审核视图**包括：三种 diff、新增的诊断、测试记录与样本回归结果、高危特征的变化、影响分析（8.9 节）、AI 标记、自动审核未满足的条件。code 模板必须人工审核（D40，12.2 节）。审核人可以对单个成员评论；通过、驳回、撤回、移出成员和评论都写入 `changeset_reviews`。

**移出成员**（D52）：人工审核时，审核人可以把有问题的成员移出变更集，必须填写原因。移出的规则版本回到草稿（不再冻结），通知作者另行处理。必须一起发布的成员只能一起移出：同一产品声明的全部规则、改名或移动的模板及引用它的 workflow、导入文件及引用它的模板（`changeset_members.group_key`）。移出后，其余成员重新做 L5，再继续审核和发布；成员全部移出时，变更集改为 cancelled。

**审核策略与自动审核**（D28）

管理员在「系统管理 → 审核策略」中配置。每次修改生成一个新的策略版本并记审计；自动审核记录引用当时的策略版本。

| 配置项 | 默认 | 说明 |
|---|---|---|
| 审核模式 | 自动审核 | 「自动审核」：同时满足条件 1、2，并且没有命中条件 3 中打开的风险项，变更集在 checking 之后直接进入 approved 并发布；否则进入人工审核，并列出没有满足的条件。「全部人工」：所有变更集都人工审核 |
| 适用范围 | nuclei、gxx 都适用；所有提交人 | 可以按引擎分别开关，也可以只对指定角色的提交生效 |
| 条件 1：检查没有问题 | 自动审核模式下必选 | L0–L5 校验（含语法检查，8.15 节）和 lint（含编写规范检查）没有错误。警告默认也不允许（D37），可以改为允许；提示不计。AI 检查的建议不参与判断 |
| 条件 2：测试通过 | 自动审核模式下必选 | 每个有逻辑变化的成员，都有一次绑定其当前内容、结论为「命中」的正例测试（见下方）。只有反例测试不满足这一条 |
| 测试有效期 | 30 天（D39） | 早于有效期的测试不算，避免靶标已经变化 |
| 要求反例测试 | 关 | 打开后，还要有一次在不受影响的目标上「未命中」的测试，用来发现误报 |
| 条件 3：风险项 | 「含高危特征」开，其余关（D38） | 三项可以分别打开或关闭，打开的项被命中时转人工审核：① 含高危特征（NL07 中的 javascript、headless、code 协议，`unsafe: true`，`intrusive` / `dos` 标签；file 协议模板不执行，不在此列），按成员新版本的内容判断，只改 `info` 段也算；② 含弱匹配器（NL06）；③ 含 AI 生成或修改的版本。NL06 默认是警告，条件 1 不允许警告时已经会转人工，② 用于打开「允许警告」之后仍然拦截弱匹配器 |
| code 模板 | 人工审核，一名审核人（D40） | 阶段 2 开放 code 时生效。code 模板不能自动通过，需要一名作者以外的审核人通过 |

**哪些成员需要测试**：

- 按结构 diff 判断（本节「差异视图」）。只改了 `info` 段（nuclei 的名称、描述、标签、参考、分类、`metadata`、危害等级；gxx 的 `info`，含产品声明）、注释、格式或签名行的成员，没有逻辑变化，不需要测试，只看条件 1。
- 弃用和恢复不需要测试。
- 附属文件（helpers、导入文件）的修改在 MVP 中不能自动通过，转人工审核；审核视图展示 8.9 节的影响分析。
- 当前没法测试的成员转人工审核：不可执行的模板（file、self-contained、DAST），以及没有任何 Agent 被授权的协议。
- workflow 成员测试 workflow 本身：引用的模板取自当前快照加本变更集。

**测试证据**：

- MVP 的测试就是工作台的远端调试：在 Agent 上对授权范围内的目标运行草稿（02 E02、E03）。调试记录（`debug_runs`）保存草稿内容的摘要——nuclei 用 `body_sha256`，不含签名行，所以发布时补签名不会让测试失效；gxx 用全文 `sha256`——以及引擎版本、Agent、目标、运行人和结论。
- 只有三项都满足的记录才算：内容摘要与成员当前内容一致；引擎版本与当前基线一致；在有效期内。谁运行的都可以，审核视图显示运行人。
- 结论：正例要求「命中」（nuclei：至少一个 matcher 命中；gxx：识别出该规则的产品）。运行人可以把自己的某次调试标为「反例」（管理员也可以），反例要求「未命中」，只用于「要求反例测试」；标记和取消都记审计。「无法验证」（例如区域没有 OOB）、「连不上」「被策略拦截」「超时」「执行错误」「已取消」「中断」都不算通过；反例的「未命中」也要求目标能连通（结论取值见 02 E02）。
- 被用作测试证据的调试记录（写入 `changesets.auto_review`，或在人工审核视图中列出的）不随调试摘要的保留期清理；调试摘要的保留期不能短于测试有效期。
- 命中的调试记录同时保存命中的那一条请求和响应（各截断到 64 KiB，D63）：审核视图在测试证据旁可以展开查看「到底命中了什么」，判断是不是真的命中了漏洞或产品。
- 阶段 2 的样本回归（8.11 节）也可以作为测试证据：规则绑定的样本全部符合期望。

**流程**：

1. 提交后进入 checking：Server 运行 L0–L5 和 lint，同时按策略评估条件 2、3。
2. 全部满足：变更集进入 approved，审核人记为「系统」；需要签名的模板（javascript 等）签名后，在一个事务中发布；随后按 D25 自动生成快照。
3. 有不满足的：进入 review。审核视图顶部列出没有满足的条件，例如「`CVE-2026-1234.yaml` 没有绑定当前内容的测试」。提交人可以撤回，补上测试后重新提交。
4. 自动通过时，把策略版本、每个成员的检查结果和所用测试记录的 ID 写入 `changesets.auto_review`，记审计 `changeset.auto_approved`，并通知提交人。
5. 发布时如果基准版本已经变化（别人先发布了同一条规则），退回 open，与人工审核相同。

**与其他规则的关系**：

- 「作者不能审核自己的变更集」只约束人工审核；自动审核的依据是客观条件，不受这条限制。
- gxx 上游同步的变更没有绑定测试，仍按 D6 处理（8.10 节）。
- 管理员随时可以切回「全部人工」，已经在 review 中的变更集不受影响。

### 8.9 引用关系与影响分析

解析每个规则版本时，都把它引用的对象写入 `rule_refs`（8.5 节）。修改规则时，平台根据引用关系和元数据计算影响范围，并在提交前展示。

| 变更 | 影响范围 | 平台的处理 |
|---|---|---|
| 重命名或移动 nuclei 模板 | 按路径引用它的 workflow | 在同一个变更集中改写这些 workflow 的路径；旧路径记入 `rule_aliases` |
| 修改 nuclei 模板的标签 | 按标签引用的 workflow（官方库 182 处）可能多选入或漏选模板 | 展示修改前后每个 workflow 匹配到的模板集合 |
| 修改 helpers 字典或载荷文件 | 引用它的模板（官方库 279 个模板引用 helpers） | 受影响的模板重跑样本 |
| 修改 code / javascript 的导入文件 | 引用它的模板，签名全部失效 | 在同一个变更集中重新签名，走高危审核 |
| 修改 gxx 产品声明 | 同产品的全部规则 | 在同一个变更集中一起修改（D19）；因为 sha256 都变了，全部重跑样本 |
| 弃用规则（D49；发布过的规则不能删除，D50） | 按路径引用它的 workflow；产品 ↔ POC 映射（第 10 章）；复制任务时显式选择的规则 | 弃用的规则从下一个快照中移除；引用它的已发布 workflow 要在同一个变更集中修改，否则 L5 报 NL09；产品关联保留，覆盖度统计不计弃用的 POC；复制任务时，弃用的规则在预检报告中列为「已弃用」，不执行 |
| 升级引擎版本 | 全库 | 用新版本的执行器对全库重跑 L1–L5，生成诊断差异报告；再对有样本的规则做新旧引擎 A/B 回归（8.11 节） |

### 8.10 导入、导出与上游同步

**命名空间与来源**（D29）：

| 命名空间 | 内容 | 上游 | 默认策略 |
|---|---|---|---|
| `custom` | 平台内自研的规则；按需导入的 nuclei 模板（官方库或第三方） | 不跟踪。导入后就是平台自己的规则，`rules.origin` 记录来源（库名、版本、原路径、原 sha256），只用于追溯 | 审核策略（8.8 节） |
| `gxx-builtin` | gxx 内置的 `fingerYaml/` | 随 gxx 版本同步 | 首次导入时管理员确认一次，作为基线直接发布（D24）；之后的差异按 D6 处理 |

- **目录布局**：nuclei 自研模板放在 `custom/<厂商>/<产品>/`，不针对具体产品的放在 `custom/generic/<漏洞类型>/`（D64，NS01）。按需导入的模板保持原来的相对路径（Y5）：它们之间的 workflow 引用和 helpers 引用都相对于模板根目录解析（N2），改路径会让引用失效。不要用 nuclei 保留的 `github/`、`s3/`、`azure/`、`gitlab/` 作为顶层目录。gxx 按目录递归加载，内置库保持 `<分类>/<ID>.yaml`。
- **冲突**：同一个快照内，模板 ID 和相对路径都必须唯一，冲突在 L5 报错。导入时在预览中提示，由用户选择：跳过；作为已有规则的新版本；或修改 ID / 路径（修改后与原文件名不一致，NL01 提示）。不做静默覆盖。

**导入**：

- **来源**：上传 zip / tar.gz、粘贴单个文件、Git 仓库或 Release 地址（需要 Server 出网，或借道 Agent）。
- **引擎识别**：看内容，不看扩展名。有顶层 `rules` 和 `expression` 的是 gxx；有 `info` 加任一协议段、或者有 `workflows` 的是 nuclei；无法判断时由用户选择。其他文件（txt 字典、源码文件）根据被引用的关系归为附属文件（`rule_assets`）。
- **按需导入 nuclei 模板**（D29）：上传整个发布包或其中的目录后，平台列出模板清单供勾选，可以按目录、协议、标签、CVE、危害等级筛选。只导入选中的模板及其依赖闭包：引用的 helpers 和导入文件、workflow 引用的模板。闭包内容在预览中列出。
- **导入预览**逐个标出：危害等级不合规（NL15，必须改级或跳过，8.13 节）；不可执行（file、self-contained、DAST，以及阶段 2 才开放的 code / headless）；ID 或路径冲突；签名状态（PD 签名、无签名、签名无效）；其他诊断。
- **原文按字节入库**（Y1）：导入本身不修改任何文件。需要改动的（危害等级、gxx 旧写法 GL03）原文保存为 v1；修改由浏览器按结构化修复描述用 CST 完成，作为 v2 草稿加入同一个变更集，用 diff 展示改了什么。v1 只留档：不发布、不进快照（`rule_versions.archived_only`）；发布的是 v2。GXX IDE 导入时会直接删除旧写法；平台保留原文，便于追溯。
- 导入生成一个 `import` 类型的变更集，和自研规则一样走审核策略：要自动通过，同样需要检查没有问题、测试通过。

**gxx 上游同步**：

- **首次导入**（D24）：平台初始化时，管理员确认一次，把当前 gxx 版本的内置库作为基线直接发布，不逐条审核。
- **版本同步**：内置库随 gxx 版本发布。按《指纹标识对照表》把旧 ID 映射到新 ID（gxx 从 1.7.0 升到 1.8.x 时有 2,349 个旧 ID 改名或合并），写入 `rule_aliases`，历史结果仍能按旧 ID 查到。文件的 sha256 变了，样本需要重跑。
- **差异审核**：同步任务生成「新增 / 修改 / 删除（按弃用处理，D49）/ 移动」清单，按 D6 处理：低风险变更自动发布，其余由审核员逐项或批量处理，有问题的成员可以移出（D52）。上游变更没有绑定测试，所以不走 8.8 节的自动审核。
- **产品声明的变化**：上游改了某个产品的声明时，同步变更集同时修改产品库中的声明（`product` 成员）。平台自研的规则也用这个产品时，L5 报 GL05：需要有人在产品库中用 PD-05 按新声明改写这些规则（在浏览器中完成，服务端不改写 YAML），加入同一个变更集后才能发布。
- **有平台草稿的内置规则**：上游修改了一条正在平台上编辑（有草稿）的内置规则时，同步变更集不包含它，列为「上游与平台都改过」，按 fork 冲突处理（03 PL-06）。
- **修改内置规则**：可以直接修改（记录 `forked_from`，继续跟踪上游），也可以复制成自研规则后修改（不再跟踪上游）。
- **fork 的三方合并**（阶段 2；MVP 中由用户在两份 diff 之间三选一，见 03 PL-06）：直接修改过的内置规则在上游更新时做三方合并，基准是 fork 时的上游版本，一方是平台修改版，另一方是上游新版本。没有冲突时生成合并后的草稿进入审核；有冲突时在编辑器中逐处解决。

**nuclei 不做上游同步**（D29）：官方库的 `templates-checksum.txt`、`.new-additions` 不再使用，官方的 `.nuclei-ignore` 也不导入；执行器隔离 HOME 中仍放一个空的 ignore 文件（5.4 节），防止 nuclei 自己再排除一遍模板。已导入的模板不会自动更新：需要上游的修复时，再导入一次同一文件，平台把它作为已有规则的新版本，在 diff 中展示差异。

**导出**：

```
export-<快照ID>/
  nuclei/...           # 保持原目录结构，可以直接作为 nuclei -t 的模板目录
  gxx/fingerYaml/...   # 保持 <分类>/<ID>.yaml 结构，可以直接交给 gxx 加载
  checksums.txt        # 每个文件的 sha256，格式与 sha256sum 兼容
  manifest.json        # 快照 ID、规则版本、引擎版本、导出时间
  manifest.sig         # 清单签名（Ed25519）
  manifest.pub         # 清单签名公钥；在平台外验证前，先与「系统管理 → 签名密钥」页显示的指纹核对
  .gitattributes       # *.yaml -text 和 *.yml -text：禁止 Git 转换换行符
```

- 用途：交给原生 nuclei / gxx 使用、备份、在平台实例之间迁移。用户只能导出自己能看到的规则（D26）；导出内容含保密规则时记审计。迁移包可以额外带上管理信息（负责人、样本、产品库），放在单独的 `platform/` 目录中。
- **单个导出**（D69）：规则详情页和编辑器的「导出」直接下载这一条规则的 YAML 原文，逐字节一致，文件名为 `<ID>.yaml`；nuclei 模板引用了字典、载荷或导入文件时打成 zip，保留相对路径。默认导出已发布版本，也可以选历史版本或当前草稿（文件名带版本号或 `-draft`）。单个导出不带清单和签名，页面上显示 sha256 供核对。
- **全量导出**（D69）：规则库按引擎「导出全部」，内容是当前快照中全部已发布、未弃用的规则，目录结构与快照相同，可以直接作为 `nuclei -t` 的模板目录或交给 gxx 加载；结构同上方的导出包，带清单和签名。
- 单个导出的 gxx 规则和 gxx 内置库一起加载时，如果这个产品的声明在平台产品库里改过（D19），会与内置库中同一产品的声明不一致，整个规则集加载失败（`ProductConflictError`，X2）；导出时在页面上提示。
- 单个和全量导出都只含自己可见的规则（D26）；导出保密规则或草稿时记审计。
- Git 镜像（D18 选项 ①）：每次发布快照时推送一次提交并打标签，仓库只读。镜像包含保密规则，仓库的访问权限应限制在能查看保密规则的人员范围内。

### 8.11 样本与回归

| 概念 | 说明 |
|---|---|
| 样本 | 一个测试目标：地址（URL 或 host:port）、所在区域、环境说明、类型（在线目标 / 录制回放）。样本目标同样受目标范围约束（12.5 节） |
| 绑定与期望 | 规则 ↔ 样本，期望分为「应命中」和「应不命中」（反例样本）。「应命中」可以进一步指定期望的产品版本、提取值、命中的 matcher |
| 运行记录 | 键为（规则 sha256，引擎版本，样本，Agent），内容包括结论 `tp / fp / tn / fn / error / incomplete`、请求记录和耗时。gxx 的 `EvaluationReport.Complete=false` 记为 `incomplete`，不计入误报或漏报 |
| 质量状态 | `passing`（全部符合期望）、`failing`、`flaky`（多次运行结论不一致）、`untested` |

- **触发时机**：提交新版本时；变更集影响到的规则（8.9 节）；引擎升级时；每周定时巡检（发现靶标漂移；跳过带 `intrusive`、`dos` 标签的模板）。
- **作为测试证据**：规则绑定的样本全部符合期望时，可以代替远端调试，作为自动审核的测试条件（8.8 节）。
- **运行位置**：在样本所在区域的 Agent 上运行。调度时要求 Agent 已被授权所需的协议（D8）；需要 L4 的 Agent 还要自检通过（12.5 节）。
- **录制与回放**：
  - 在线运行时，Agent 把请求和响应保存为录制样本。nuclei 的报文来自 `StoreResponse`，其解析方式待 PoC 验证；gxx 的报文来自请求记录。
  - 回放时，Agent 在本机回环地址上启动一个回放服务，按「方法 + 路径 + 关键请求头和正文」匹配录制的请求并返回录制的响应；规则的目标改成回放服务的地址。响应中的绝对地址（如跳转的 `Location`）改写成回放地址。
  - 不能回放的规则：依赖 OOB（interactsh、反连）；基于时间（`sleep`、时间盲注）；请求里有随机值且服务端依赖它（如先写入再读取）；依赖 TLS 层特征（证书、JARM）；TCP / UDP 规则（可以按会话录制，放到二期）。这些规则只能用在线样本，标记为「需在线样本」。
  - 价值：引擎升级或规则小改动时可以快速回归，不依赖靶标在线；靶标下线或变化后，仍能复现历史结论。
- **回灌 gxx**：回归结果按「规则 ID + 内容 SHA256」生成 `RuleAssessment`（方法、样本数、适用范围），通过 `WithRuleAssessments` 注入引擎，扫描结果的 `FingerInfo.Validation` 因此带上平台自己的验证记录。规则内容一变，旧记录自动失效，这与 gxx 的设计一致。
- **引擎升级的 A/B 回归**（阶段 3）：P2 进程模型下，同一个 Agent 可以同时运行新旧两个版本的执行器，对同一批样本做对比，差异清零后才放量升级。

### 8.12 签名与信任链

**nuclei 模板签名（D7）**：

- 只有 code 和 javascript 模板需要签名，因为 nuclei 会跳过这两类未签名的模板（8.2 节）。其他模板的完整性由快照清单签名和逐文件 sha256 保证。
- 按需导入、未经修改的官方模板保留 PD 签名，Agent 默认信任 PD 证书。
- 自研的、以及修改过的导入 code / javascript 模板由平台签名：
  1. 修改过的官方模板先去掉原来的签名行，因为 nuclei 拒绝替别人签过名的这两类模板重新签名。
  2. 变更集审核通过（8.8 节）。javascript、code 都属于高危特征，默认转人工审核（D38）；code 模板必须人工审核（D40）。
  3. 在 Server 端的 nuclei 执行器中调用 runner RPC 的 `Sign` 完成签名。私钥在调用时经本地管道传给执行器，不落盘。
- 发布时只为没有有效签名的 code / javascript 成员签名；按需导入、未经修改、带有效 PD 签名的模板保持原样。
- 签名后文件末尾多出一行 `# digest:`。它作为一个新版本保存：`sha256` 变化，`body_sha256` 不变，diff 显示为「仅签名变化」。
- 导入文件也计入签名。导入文件变化时，引用它的模板要在同一个变更集中重新签名（8.9 节）。
- gxx 没有原生的签名机制，完整性由快照清单签名和逐文件 sha256 保证。

**密钥**：

| 密钥 | 算法 | 用途 | Agent 侧 |
|---|---|---|---|
| 平台 CA | ECDSA P-256 | 签发 Server 证书和 Agent 证书（mTLS） | 注册时获得 `ca.crt` |
| 模板签名密钥 | ECDSA P-256（nuclei 用户证书格式） | 签名 code / javascript 模板（D7） | 启动时通过 `signer.AddSignerToDefault` 注入 |
| 调试签名密钥 | ECDSA P-256（nuclei 用户证书格式） | 调试时临时签名 code / javascript 草稿，结果不入库（javascript 在 MVP，D27；code 在阶段 2） | 只注入被授权「调试高危协议」的 Agent 的调试执行器；批量执行器永远不注入 |
| 清单签名密钥 | Ed25519 | 快照清单、作业信封、导出包 | 校验清单和信封 |
| 发布签名密钥 | Ed25519 | Agent 安装包和升级包 | 自升级前校验 |

- 所有私钥只存在 Server 上，用主密钥（由环境变量或外部 KMS 提供）做 AES-GCM 加密后入库。
- **轮换**：先把新公钥下发到所有 Agent 的信任库，进入新旧并存期，再切换签名，最后吊销旧密钥。
- **模板签名密钥的轮换**（D53）多一步重签：切换后，平台用新密钥为全部平台签名的模板重签，生成一个 `resign` 类型的系统变更集。成员只改签名行（`body_sha256` 不变），不需要测试，也不因风险项转人工；管理员确认一次后发布，记审计。全部 Agent 同步到包含重签结果的快照后，才吊销旧密钥。调试签名密钥只用于临时签名，轮换时不需要重签。
- 信任库的变更消息本身也要用当前的清单签名密钥签名，防止被中间环节替换。

### 8.13 危害等级（D31）

POC（nuclei 模板）的危害等级只有四级：

| 等级 | `info.severity` | 排序 | CVSS 3.x / 4.0 基础分（NL16 参考） |
|---|---|:---:|---|
| 超危 | `critical` | 1 | 9.0–10.0 |
| 高危 | `high` | 2 | 7.0–8.9 |
| 中危 | `medium` | 3 | 4.0–6.9 |
| 低危 | `low` | 4 | 0.1–3.9 |

**与引擎行为的核对**（nuclei v3.11.1 源码，已验证）：

- `pkg/model/types/severity/severity.go`：引擎认识 `info`、`low`、`medium`、`high`、`critical`、`unknown` 六个值。识别前先去掉首尾空白并转成小写，所以 `High`、` critical` 也能加载；其他值解析失败（`Invalid severity`）。
- `pkg/templates/compile.go`：非 workflow 模板没写 `severity` 时，引擎记为 `unknown` 并继续加载；只有开启 `-validate` 时才报错 `no template severity field provided`。workflow 不检查这个字段。
- 结论：引擎不会拦截 `info`、`unknown` 或缺失，四级限制只能由平台的 lint 保证。

**平台规则**：

- NL15（8.7 节）：缺失，或转小写后不在四级之内，是错误，级别固定，不能在 lint 设置中降级或关闭；写成大写或带空格，是警告，自动修复为小写。适用于所有 nuclei 模板，包括导入的模板；workflow 豁免。
- NL16：`classification.cvss-metrics` 是 CVSS 3.x 或 4.0 向量、并且有 `cvss-score` 时，分数所在区间对应的等级应与 `severity` 一致，不一致是警告。只提醒不拦截，因为等级可以结合实际影响调整，例如需要认证或默认配置不受影响时降一级。官方库 v10.5.3 中按这条规则有 134 个模板不一致，最多的是标为 `high`、分数在 9.0 以上的 47 个，以及标为 `critical`、分数在 7.0–8.9 的 29 个。CVSS 2.0 不检查（官方库有 297 个模板用 2.0 向量）。
- 检索字段 `rules.severity` 只会是这四个值（workflow 和 gxx 为空）。规则库筛选、任务选择器、结果列表都按四级展示和排序；命中结果的 `findings.severity` 取自命中时的模板版本。
- 界面显示中文名称和固定颜色，YAML 中写英文取值；nuclei 的 info 表单中，危害等级是只有四个选项的下拉框。
- gxx 指纹没有危害等级。gxx 源码中的 `Severity` 只出现在校验诊断里，表示诊断级别（error / warning）。D31 只适用于 POC。

**对导入和 workflow 的影响**：

- 官方库 v10.5.3 的 14,277 个非 workflow 模板中，`info` 5,414 个、`unknown` 59 个，合计 38.3%；其余为 `high` 3,173、`medium` 2,957、`critical` 2,153、`low` 521。`info` 模板大多是检测、信息收集，以及 `http/technologies/` 这类 nuclei 格式的指纹。
- 导入时（8.10 节），预览中标出不合规的模板。用户逐个改成四级之一（AI 助手可以给出建议等级和依据，需要人工确认），或者跳过。改等级时原文保存为 v1，修改后的内容作为 v2 草稿加入同一个变更集。
- 修改等级会改变正文，PD 原签名随之失效：普通协议的模板去掉旧签名行即可（D7 不要求签名）；javascript 模板发布时由平台重新签名（8.12 节）。
- 官方 207 个 workflow 中有 199 个直接引用了 `info` 或 `unknown` 模板。这些模板不能入库，所以这些 workflow 的引用在 L5 失效（NL09），不能原样导入。平台内的 workflow 只能引用四级 POC。

### 8.14 AI 助手（D32–D34）

#### 8.14.1 定位与边界

- AI 助手帮助「写规则」和「查规则」：一键生成 POC / 指纹草稿、按平台规范检查 YAML、按诊断修复，并在生成后**自动在线测试并按测试结果修正**（D57）。
- 只运行在 Server 上（`aiassist` 模块）。**模型本身不发包、不保存、不发布**：它没有任何能选目标、改目标或直接发请求的工具。生成后的在线测试由平台执行，用的是**用户在发起请求时就指定好的** Agent（或区域）和目标（手工填写，或从测绘候选中勾选并已获授权，8.16 节）；模型只能请求「用当前这版 YAML 再测一次」（`request_test`），测试的目标和 Agent 它改不了，也看不到授权依据。保存、提交仍然由用户操作，之后与人工编写的规则走同样的校验、测试和审核策略（8.8 节）。
- 没有指定测试目标时，生成退化为 v0.9 的行为：只做「生成 → 校验 → 按诊断修改」，结果是没测试过的草稿。
- AI 检查的结论只是建议（诊断编号 `AI01` 起，级别固定为「建议」），不阻止提交，也不作为自动审核的条件：模型的输出可能受提示注入影响，不能当作门禁。门禁只有引擎校验、lint 和测试。
- 阶段（D34、D57）：MVP 做一键生成（POC、指纹）、生成后自动测试与修正、AI 检查、诊断修复，以及调试结果分析（「为什么没命中」，自动测试循环要用它的同一套分析能力，所以从阶段 2 提前到 MVP）；批量检查、变更集说明生成仍在阶段 2。

#### 8.14.2 模型接入（D32）

管理员在「系统管理 → AI 模型」中配置一个或多个模型，并为生成、检查、修复三种用途各指定一个默认模型。支持三种协议（D32；具体是哪三种由 D35 确认）：

| 协议 | 接口 | 联网 | 结构化输出 |
|---|---|---|---|
| Anthropic Messages | `POST {base_url}/v1/messages`，用 Anthropic 官方 Go SDK | 服务端工具 `web_search_20260209`、`web_fetch_20260209`，由 Anthropic 执行 | `output_config.format`（JSON Schema） |
| OpenAI Responses | `POST {base_url}/v1/responses` | 内置 `web_search` 工具，由服务商执行 | `text.format`（JSON Schema） |
| OpenAI Chat Completions | `POST {base_url}/v1/chat/completions`；也用于内网部署的兼容模型 | 平台的 `web_fetch` 函数工具，由 Server 执行（8.14.5） | `response_format`（JSON Schema）；服务不支持时改为在提示中要求格式，由平台校验 |

**模型配置**（`ai_providers`）：名称、协议、Base URL、API 密钥（主密钥加密，12.6 节）、模型 ID、单次调用的最大输出 token（Anthropic Messages 要求填写；默认取模型允许的最大值，不作为限制）、流式响应的空闲超时（多长时间收不到数据算作中断，不限制总时长）、出网代理、能力开关（工具调用、结构化输出、联网）、联网默认开关（默认开）、联网域名白名单和黑名单、拒答回退开关（只用于 Anthropic）。不设联网次数上限（D47）。保存时发一个最小请求做连通性检查。

**Claude 的默认参数**（依据 Claude API 文档，2026-12）：

- 模型 `claude-opus-5-5`；自适应思考 `thinking: {type: "adaptive"}`（这个模型的思考不能关闭）；`effort` 生成和修复用 `high`，检查用 `medium`，可以配置；全部使用流式请求。
- **拒答回退**：Opus 5.5 带网络安全分类器，生成 POC 这类请求可能被判为 `cyber` 类别而拒答（HTTP 200，`stop_reason: "refusal"`，`stop_details.category` 给出类别）。分类器判的是「这次请求要模型产出什么」，与 nuclei 引擎、Agent 和模板执行无关：让模型产出针对具体漏洞的检测或利用代码，本身就是它盯的内容，所以写 gxx 指纹、写漏洞分析同样可能被拒。容易被判的是带可用载荷的利用链（命令执行、文件上传、反序列化）、`unsafe: true` 的原始报文、`intrusive` / `dos`、提到具体目标或资产、以及要求绕过防护；只做版本识别、指纹和无害探测的请求一般不会。降低拒答率靠系统提示里写清用途和边界（授权的规则研发平台、只产出检测逻辑、不写破坏性载荷，8.14.4 的生成约束）。注意它返回 HTTP 200 而不是错误，实现上要单独处理这个分支，不能当成异常重试。默认开启 `fallbacks: "default"`（beta 头 `server-side-fallback-2026-07-01`）：API 在同一次调用中换用推荐的模型重试，`cyber` 类别换到 Claude Opus 4.8。回退后仍然拒答时，界面提示拒答类别，不自动重试。实际服务的模型取响应中的 `model` 字段，记入使用记录。Amazon Bedrock、Vertex AI、Microsoft Foundry 不支持这个参数，Base URL 指向这些平台时要关闭回退。
- 不使用强制的 `tool_choice`（Opus 5.5 对强制工具选择返回 400）。是否调用工具由模型决定，最终结果用结构化输出约束。
- 工具循环中，模型返回的内容（包括 thinking 块）原样带回下一轮请求。
- **提示缓存**：工具定义和系统提示（编写规范、格式要点、示例）是稳定前缀，在系统提示末尾设缓存断点。使用记录保存 `cache_read_input_tokens`，用来确认缓存生效。
- 流式请求中，平台自定义的工具开启 `eager_input_streaming`；工具输入执行前先按 JSON Schema 校验，不合法时作为错误结果返回给模型。

两种 OpenAI 协议的参数（推理强度、缓存、工具格式）按所选模型的官方文档配置，实现时逐项核对。

#### 8.14.3 工具与循环

模型能调用的工具全部是只读的，并按当前用户的权限过滤：

| 工具 | 作用 | 约束 |
|---|---|---|
| `validate_rule` | 在 Server 执行器中对给定 YAML 运行 L0–L5（含语法检查，8.15 节）、lint 和编写规范检查，返回统一格式的诊断（8.7 节） | 不保存；库级检查使用「已发布内容 + 当前草稿」 |
| `search_rules` | 按关键词、CVE、产品、标签和原文内容（D54）检索已有规则，用来查重和参考写法 | 只返回当前用户可见的规则（D26） |
| `get_rule` | 读取一条规则当前发布版本的原文 | 同上；读取保密规则要先经用户确认（8.14.6） |
| `get_product` | 读取产品库中的规范声明（D19） | 生成指纹时必须用它，不让模型自己编写产品声明 |
| `get_debug_record` | 按 `runId` 读取一次调试记录（结论、变量表、请求记录） | 只能读当前用户可见的记录；内容已脱敏、已截断。请求记录过期（批次结束后 1 小时）后只返回摘要和命中证据（D63） |
| `request_test`（D57） | 请求平台用当前这版 YAML 再做一次在线测试，返回本次测试的结果（内容和上限见下方「交给模型的测试结果」） | **没有任何参数能指定目标、Agent 或发包内容**：全部取自用户发起请求时的设置。只在用户指定了测试目标时提供；受调试并发和权限限制，与手工调试走同一条通路（02 E02、E03）；每次调用都写 `debug_runs` 并记审计 |
| `web_fetch`（只用于 Chat Completions） | 抓取网页正文 | 见 8.14.5 |

没有任何工具能发包、调试、保存草稿或发布。工具定义使用严格模式（Claude 的 `strict: true`，OpenAI 的 strict function）。

**校验与修复循环**：生成或修复时，模型先产出 YAML，再调用 `validate_rule`，按诊断修改，直到没有错误，或者模型给出最终结果（无法解决的写在 `remaining_issues` 中），或者用户取消。

**测试与修正循环**（D57，只在用户指定了测试目标时启用）：校验没有错误之后，平台自动调用一次在线测试（等同于用户手工点「运行」，02 E02、E03），把结论和脱敏后的请求记录摘要交给模型；没有命中时模型继续改 YAML，改完重新校验、重新测试。循环的结束条件与校验循环相同：测试通过（POC：任一目标命中；指纹：能连通的目标中命中的比例达到阈值，默认 80%，生成时可以调整，D60）、模型给出最终结果（例如判断目标上并不存在这个组件，写入 `remaining_issues`）、用户取消，或者断线超过 10 分钟（D48）。要点：

- **测试的目标和 Agent 由用户预先指定**，循环中不变；模型不能扩大目标，也不能换 Agent。目标超出范围属于下面的「环境问题」（12.5 节）。
- **高危特征的版本每次测试前都要用户确认**：当前这版含 javascript、`unsafe: true`、`intrusive` / `dos` 时，面板弹出确认框（写明目标和将要执行的内容），不确认就不测；确认记审计。code 和 headless 在 MVP 不生成（8.14.4）。
- **测试次数不设上限**（与 D45 一致），但每次测试都占用调试槽并真实发包，所以面板上逐次显示目标、结论和耗时，用户随时可以取消整个请求，也可以只关掉自动测试、改为手工运行。
- **环境问题和内容问题分开处理**（v1.2）：① 环境问题——Agent 离线、等了 60 秒仍没有空闲调试槽、测绘授权过期或被撤销、目标超出范围、区域没有 OOB 而结论是「无法验证」、没有一个目标能连通——改 YAML 解决不了，自动测试暂停，原因告诉模型，面板提示用户处理（换 Agent、重新授权、换目标）后手工重测或恢复自动测试。② 内容问题——这一版用了测试目标上不允许的特征（测绘目标上的 `intrusive` / `dos`、`unsafe: true`，D56），或者用了发起人没有权限调试的协议（javascript 需要「调试高危协议」）——原因作为工具结果交给模型，模型改掉之后的版本照常自动测试。用测绘目标或发起人没有 javascript 调试权限时，系统提示一开始就写明这些限制，减少无效的版本。
- **交给模型的测试结果**（v1.2）：每次测试交给模型的内容有上限，避免一次测试就撑满上下文。内容是：全部目标的结论表（每个目标一行：目标、结论、是否能连通、请求数）；最多 3 个「能连通但未命中」目标的请求记录摘要（每条只取请求行、状态行、响应头和正文开头 4 KiB）和变量表；命中的目标给出命中证据。模型需要更多细节时用 `get_debug_record` 按 `runId` 读取。目标响应是不可信数据，放在带标记的数据块中（8.14.7）。
- **弱匹配器不影响是否通过**（D62）：模型为了命中可能放宽匹配条件，lint 会报弱匹配器警告（nuclei NL06、gxx GL11）。自动测试只看命中，不因这个警告判为没通过；警告出现在结果的剩余问题和问题面板中，提交时按 D37 转人工审核。
- **测绘目标**：用测绘候选作为测试目标时，必须先有未过期的授权（`recon_grant`，8.16 节），并且只能用启用了 L4、自检通过的公网 Agent（D59）；授权过期时循环停下并提示重新授权，不自动续期。
- **为什么指纹按比例**（D60）：一台命中就足以证明 POC 能用，其他目标可能已经修补；指纹则要覆盖这个产品的大多数实例，只命中一两台说明规则太窄。不要求全部命中，是因为测绘数据里常混有不是这个产品的主机，要求全中会让循环停不下来。
- 每次测试都生成一条 `debug_runs` 记录。满足 8.8 节条件的，可以直接作为自动审核的测试证据：也就是说 AI 生成的规则走完这个循环后，提交时通常已经带着「命中」的正例测试。

校验与修复循环的其余约定不变：不设轮数、token 和时长上限（D45）：面板实时显示已进行的轮数、已用 token 和耗时，用户随时可以取消（9.6 节）。对话超出模型的上下文窗口时，本次请求结束，返回最后一版和剩余问题，这是模型本身的限制。浏览器断开 10 分钟没有重连时，请求中断（D48，8.14.8）。最终结果是一个 JSON 对象：

```json
{
  "yaml": "完整的规则原文",
  "summary": "检测逻辑说明",
  "severity": {"level": "high", "reason": "依据：CVSS 向量或影响说明（指纹为 null）"},
  "assumptions": ["生成时做的假设"],
  "test_hint": {"target": "需要什么样的靶标", "expect": "hit"},
  "remaining_issues": ["没有解决的诊断或疑点"],
  "sources": ["引用的公告、文档链接"]
}
```

#### 8.14.4 功能（MVP）

| 编号 | 功能 | 输入 | 输出与处理 |
|---|---|---|---|
| AI-01 | 一键生成 POC | 漏洞描述、CVE 编号、公告链接；或请求测试、调试记录中的一组请求响应（脱敏后）；可选参考规则；可选测试设置（Agent 或区域 + 目标，目标可来自测绘候选） | nuclei 模板草稿，符合四级危害等级和编写规范；附检测逻辑说明、建议等级和依据、引用来源。给了测试设置时，附自动测试的结论与每次测试的记录链接（D57） |
| AI-02 | 一键生成指纹 | 产品库中的产品，或请求测试的结果；可选测试设置（同 AI-01；指纹的候选目标常常直接来自测绘语句，8.16 节） | gxx 规则草稿，产品声明取自产品库（`get_product`）。产品库中没有这个产品时，同时生成产品声明草稿，按 D19 走产品库新增。给了测试设置时同样自动测试并修正到命中（D57） |
| AI-03 | AI 检查 | 当前草稿或已发布规则 | 先运行 `validate_rule`，再检查引擎和 lint 查不出的问题：匹配条件能否区分目标（误报风险）；描述和检测逻辑是否一致；危害等级是否合理；参考链接是否对应；编写规范中不能机器检查的条款。结果是 `AI01…` 建议 |
| AI-04 | 诊断修复 | 问题面板中的一条或多条诊断（引擎、lint 或 AI 建议） | 结构化修改 `{path, op, value, style}` 列表（与 lint 自动修复同一格式，8.7 节），由浏览器用 CST 执行，展示 diff 后由用户确认（服务端不改写 YAML，8.6 节）。改动大到无法用节点修改表达时（例如重写整组匹配器），返回完整的新 YAML，以 diff 形式展示，确认后整体替换，可以撤销 |
| AI-09 | 调试结果分析（D57 起在 MVP） | 一次调试或测试记录（请求、响应、变量表、逐子规则结论）。请求记录在批次结束 1 小时后过期，之后结果区的「AI 分析」按钮置灰，提示重新运行；命中的记录仍可以用命中证据分析（D63） | 说明「为什么没命中」：是请求没到、响应不符合预期、matcher 写错，还是目标上没有这个组件；给出可执行的修改建议（与 AI-04 同一格式）。自动测试循环内部用的就是这套分析 |

**生成约束**（写在系统提示中，并由 lint 兜底）：

- 只写检测：优先使用无害的探测请求，不写破坏数据、修改配置或拒绝服务的载荷；确实需要有副作用的请求时加 `intrusive` 标签，并在说明中写明。
- MVP 不生成 code 和 headless 协议的模板（阶段 2 才开放）；可以生成 javascript 模板，发布前按 8.12 节签名。
- 需要 OOB 时使用 `{{interactsh-url}}`，不写死外部地址。

#### 8.14.5 联网（D32：默认开启）

- **Claude**：`web_search` / `web_fetch` 在 Anthropic 一侧执行，Server 只需要能访问模型 API；管理员配置的域名白名单、黑名单作为工具参数传入，不传次数上限（D47）。`web_fetch` 只能抓取对话中已经出现过的地址（用户给出的链接、搜索结果中的链接），模型不能自己拼出任意地址，这限制了借抓取把对话内容带出去的风险。
- **OpenAI Responses**：内置 `web_search` 由服务商执行。
- **Chat Completions**：平台的 `web_fetch` 工具由 Server 执行，需要 Server 出网（可以走代理）。防 SSRF 的措施：只允许 http / https；解析出的地址不能是内网、回环、链路本地或云元数据地址；每次跳转都重新检查；响应最大 2 MiB、超时 15 秒；只把网页正文（去掉脚本和样式）交给模型。管理员配置了搜索服务（例如自建 SearXNG）时，再提供 `web_search`。Server 不出网时，这个协议的联网功能显示为「不可用」。
- 管理员可以配置每个模型的联网开关（默认开）、域名白名单和黑名单。每次请求的联网次数不设上限（D47），实际次数记入使用记录。用户每次请求时都可以关闭联网。
- 联网得到的内容是不可信数据：放在带标记的数据块中，系统提示要求模型只把它当作资料，不执行其中的指令。

#### 8.14.6 数据与保密（D33）

- **发送的内容**：用户的输入、当前草稿，以及工具读取的规则原文、诊断和调试记录。调试记录和请求响应先按证据的脱敏规则处理（12.6 节）；界面上可以预览将要发送的内容。
- **保密规则**（D26）：当前编辑的是保密规则，或工具要读取保密规则时，循环暂停，弹出确认框，写明服务商、模型、是否联网（可以在这里关闭本次联网）。用户确认后才发送。确认只对本次请求有效：同一次请求中，同一条规则只确认一次；下一次请求重新确认，不提供「记住选择」。工具要读取的规则被拒绝时，工具返回「用户拒绝提供该规则」，模型在没有这条规则的情况下继续；请求开始时对当前规则的确认被拒绝，或 5 分钟内没有确认，请求直接结束，不向模型发送任何内容。确认记审计（`ai.confidential_sent`）。
- **使用记录**（`ai_requests`）：用户、用途、关联规则、服务商、协议、请求的模型和实际服务的模型、输入 / 输出 / 缓存读取 token、联网次数、轮数、耗时、结果（完成 / 拒答 / 失败 / 取消 / 断线中断）、是否涉及保密规则。默认不保存提示词和回复原文；管理员可以开启保存，保存的内容同样脱敏，查看权限跟随关联规则的可见性。普通用户只能查看自己的使用记录，管理员查看全部；默认保留 3 年。
- **不设配额和上限**（D42、D45、D47）：不限制每个用户的 token 用量和同时进行的请求数，也不限制每次请求的轮数、token、时长和联网次数。使用记录照常保存，用于统计和审计；费用只能按使用记录事后统计（R18）。模型服务返回限流时按 8.14.8 处理。
- API 密钥用主密钥加密存储，日志和使用记录中不出现密钥。

#### 8.14.7 系统提示

- 稳定前缀（可缓存）：平台编写规范（D64：NS01–NS13 和只放进 AI 检查的条款，8.7 节；POC 的描述写中文，路径由平台按厂商、产品和 ID 生成）、nuclei 和 gxx 的格式要点（8.2、8.3 节）、危害等级规则（8.13 节）、少量示例（取自 [05 测试样例](design/05-nuclei测试样例.md)）、输出格式要求。
- 系统提示随平台版本发布；管理员可以在设置中追加团队约定，追加的内容放在稳定前缀末尾。
- 每次请求的可变部分（用户输入、草稿、资料）放在后面；不可信内容（导入的 YAML、目标响应、网页）用数据块隔离。

#### 8.14.8 失败处理

| 情况 | 处理 |
|---|---|
| 拒答（`stop_reason: "refusal"`） | Claude 开启回退时由 API 自动换模型；仍然拒答时提示拒答类别，不自动重试同一个请求 |
| 连接失败、流式响应长时间没有数据（空闲超时）、限流、5xx | 指数退避重试 2 次；仍失败则提示，已生成的部分保留在面板中 |
| 输出不是合法的 JSON 或 YAML | 算作一轮失败，把错误交给模型，进入下一轮 |
| 对话超出模型的上下文窗口 | 结束本次请求，返回最后一版和剩余问题 |
| 自动测试遇到环境问题（Agent 离线、60 秒内等不到空闲调试槽、授权过期或被撤销、目标超范围、「无法验证」、没有能连通的目标） | 暂停自动测试，原因告诉模型；面板提示用户处理（换 Agent、重新授权、换目标）后手工重测，或恢复自动测试 |
| 自动测试遇到内容问题（这一版用了测绘目标上不允许的特征，或发起人没有权限调试的协议） | 原因作为工具结果交给模型；模型改掉之后的版本照常自动测试 |
| 自动测试连续多次「执行错误」 | 第 3 次起面板给出提示并暂停自动测试（防止对目标无意义地反复发包），用户确认后继续 |
| 浏览器断开连接 | 10 分钟内重连（页面开着时自动重连；重新打开编辑器时按浏览器本地保存的会话 ID 重连）就从断点续读；超过 10 分钟没有重连，Server 中断请求，已消耗的 token 照常记录（D48）。中断前已生成的内容（最后一版和剩余问题）留在会话事件流中，请求结束后 1 小时内重新打开编辑器仍能看到 |
| 访问不到模型服务 | 「AI 模型」页显示连通性检查结果；编辑器中提示「AI 服务不可用」 |
| 没有配置模型 | 隐藏 AI 入口 |
| 用户取消 | 立即中断流式请求；已消耗的 token 照常记录 |

#### 8.14.9 权限、审计与标记

- **权限**：「使用 AI 助手」（除「只读」外的预置角色默认都有）；「配置 AI 模型」（管理员）。自动测试额外要求发起人有「远端调试」权限，测试含 javascript 的版本还要有「调试高危协议」权限，用测绘目标还要有「测试测绘目标」权限（D56）；缺哪一项就只跑校验循环，并在面板上说明。
- **审计**：每次请求记 `ai.request`（只记元数据，含自动测试次数和最终结论）；发送保密内容记 `ai.confidential_sent`；高危版本测试前的确认记 `ai.test_confirmed`（D57）；修改模型配置记 `ai.provider_change`。自动测试的每一次执行按普通调试记 `debug.run`，并标明由 AI 请求触发（`ai_request_id`）。
- **标记**：浏览器保存 AI 生成或修改的草稿时带上 AI 请求 ID，Server 写入 `rule_versions.ai_meta`（动作、服务商、模型、请求 ID）；之后的人工修改不清除标记。版本历史、diff 和审核视图显示「AI 生成」「AI 修改」标签；审核策略可以把它设为转人工的风险项（8.8 节）。

### 8.15 语法检查与高亮（D42 补充）

> 来源：你在 D42 中补充「语法都需要检测，yaml 高亮等等细节问题」。本节把它落实为三件事：规则里出现的每一种语法都要检查，并定位到字符；Server 校验时不执行模板代码；编辑器按引擎的 YAML 版本和嵌入的语法分别着色。
>
> 依据：nuclei v3.11.1 和 gxx（main 分支）源码；Monaco、monaco-yaml、cel-go、goja、go-yaml 源码；官方库 v10.5.3 和 gxx 内置库的全量统计（统计工具只读取 YAML 节点和写法，把文件当数据处理）。

#### 8.15.1 规则中的语法

nuclei 模板：

| 语法 | 出现位置 | 官方库用量 | 引擎什么时候检查 | 引擎查不出或报不清楚的问题 |
|---|---|---|---|---|
| YAML（yaml.v3，严格模式） | 整个文件 | 14,484 个文件 | 加载时 | 错误带行号；个别写法与浏览器 `yaml` 包的判断不同（Y4） |
| DSL（govaluate + nuclei 的 DSL 函数） | `matchers[].dsl`、`extractors[].dsl` | 5,184 个模板，139,845 条 | 加载时编译 | 错误不带位置 |
| `{{…}}` 表达式与变量 | 请求中的 `path`、`raw`、`headers`、`body`，以及 `variables`、载荷等 | 12,889 个模板，31,178 处，其中含函数调用的 2,197 处 | **运行时**才识别和编译 | 引擎只把能编译的 `{{…}}` 当作表达式（`isExpression`）。函数名拼错时，它被当成变量，运行时报 `unresolved variables found`，这个请求被跳过。能识别、但求值出错的，同样在运行时才报错 |
| `§…§` 载荷标记 | raw 请求 | 1 个模板 | 运行时替换 | — |
| 正则（Go `regexp`，RE2） | `matchers[].regex`、`extractors[].regex` | 3,777 个模板，10,893 条 | 加载时编译 | 只报 `could not compile regex`，Go 给出的原因被丢掉 |
| jq（gojq） | `extractors[].json` | 853 个模板，1,244 条 | 加载时编译 | 原因和位置被丢掉 |
| XPath（antchfx/xpath） | `matchers[].xpath`、`extractors[].xpath` | 28 个模板，56 条 | **运行时**才编译 | 加载时不检查 |
| 十六进制 | `matchers[].binary` | 67 个模板，163 条 | 加载时解码 | — |
| 原始 HTTP 报文 | `http[].raw` | 3,929 个模板，7,205 段 | **运行时**解析（先替换变量，再调用 `raw.Parse`） | 请求行、头部写错，运行时才发现 |
| JavaScript（goja） | `javascript[].code`、`init`、`pre-condition`，`code[].pre-condition`，顶层 `flow` | `code` 203 段（199 个模板）、`init` 1 段、`pre-condition` 217 段、`flow` 2,181 个模板 | 加载时编译；签名有效时，`init` 在加载时就**执行**（8.15.4） | 错误带行列号。脚本含 `Export` 或 `ExportAs` 时，nuclei 先把它包进一个函数再编译，行号会偏移（8.15.3） |
| code 协议脚本 | `code[].source` | 961 个 code 模板；按解释器计：bash / sh 828、PowerShell 100、Python 29、其他 7 | 不检查，运行时交给解释器 | 阶段 2 随 code 开放 |
| 结构化字符串 | `classification` 中的 CVE、CWE 编号，CVSS 向量，CPE 2.3；`reference` 中的 URL | — | 不检查 | NL04、NL16 依赖这些字段的格式 |

gxx 规则：

| 语法 | 出现位置 | 内置库用量 | 引擎什么时候检查 | 引擎查不出或报不清楚的问题 |
|---|---|---|---|---|
| YAML（go-yaml v2，YAML 1.1，宽松模式） | 整个文件 | 2,348 个文件 | 加载时 | 不报未知键和重复键（Y4、YC02） |
| CEL（cel-go v0.33.4 + gxx 扩展函数） | 根 `expression`、`rules.<名>.expression`、`set`、`output` | 根 2,348 条、子规则 3,677 条、`output` 9 条；内置库没有用 `set` | 加载时编译 | `ValidateRule` 的诊断只定位到字段；CEL 自己给出的位置只在错误文本里（`<input>:行:列`） |
| 正则：`matches` 用 RE2；`bmatches`、`submatch`、`bsubmatch` 用 regexp2 的 RE2 兼容模式 | CEL 函数的参数 | `bsubmatch` 7 处、`submatch` 2 处、`matches` 1 处，没有用 `bmatches` | **运行时**编译（有缓存） | 写错的正则在运行时才报「正则表达式无效」。regexp2 是回溯引擎，兼容模式下仍然支持前后查找和反向引用（RE2 不支持）；单次匹配超过 250 毫秒按「未命中」处理，不报错 |
| `{{变量}}` 占位符 | `request` 的 `path`、`headers`、`body`、`raw`、`host`、`data` | 1 个文件 | 运行时按名字直接替换（`SetVariableMap`） | 名字写错时原样发送，不报错 |
| 原始 HTTP 报文 | `rules.<名>.request.raw` | 没有使用 | 运行时 | — |

#### 8.15.2 语法检查器

语法检查器是执行器的一部分（nuclei、gxx 各一个），在 L3 中运行：引擎完整编译之后，对 8.15.1 中的每个字段再检查一遍。它调用的是引擎自己依赖的同一个库、同一个版本（由执行器的 go.mod 锁定），所以结论与引擎一致，只是把检查提前到保存时，并给出准确的位置。

| 编号 | 检查 | 方法 | 默认级别 |
|---|---|---|---|
| SX01 | DSL、`{{…}}` 表达式无法编译 | `govaluate.NewEvaluableExpressionWithFunctions` 加 `dsl.HelperFunctions`，与引擎相同；`{{…}}` 按引擎的 `FindExpressions` 规则找出 | 错误 |
| SX02 | 调用了不存在的函数 | 表达式中「名字 + `(`」的名字不在引擎的函数清单中；给出最接近的函数名 | 错误 |
| SX03 | 正则无法编译 | nuclei 的正则和 gxx 的 `matches` 用 Go `regexp.Compile`；gxx 的 `bmatches`、`submatch`、`bsubmatch` 用 `regexp2.Compile(…, regexp2.RE2)`，与运行时相同。只检查参数是字符串常量的情况。`matches` 中用了前后查找、反向引用这类 RE2 不支持的写法时，提示改用 `bmatches` | 错误 |
| SX04 | jq 无法编译 | `gojq.Parse`、`gojq.Compile` | 错误 |
| SX05 | XPath 无法编译 | `xpath.Compile`，与运行时相同 | 错误 |
| SX06 | 十六进制不合法 | `hex.DecodeString` | 错误 |
| SX07 | 原始 HTTP 报文格式错误 | 先把 `{{…}}`、`§…§` 换成占位值，再用引擎的 `raw.Parse` 和一个占位目标解析；检查请求行（方法、路径、协议版本）、头部（`名称: 值`）和头部之后的空行 | 错误 |
| SX08 | JavaScript 语法错误 | 与引擎相同的 `compiler.SourceAutoMode`，只编译、不执行 | 错误 |
| SX09 | code 协议脚本语法错误（阶段 2） | 只解析、不执行：bash / sh 用 `bash -n`，PowerShell 用它自带的语法解析器，Python 用 `ast.parse`；其他解释器（官方库 7 个模板）提示「未检查」 | 错误 |
| SX10 | 结构化字符串格式错误 | CVE（`CVE-年份-编号`）、CWE（`CWE-编号`）、CVSS 3.x / 4.0 向量（版本前缀、指标名和取值、必填指标）、CPE 2.3（13 个字段）、http(s) URL | 警告 |
| SX11 | 变量或载荷标记找不到定义 | nuclei：`{{…}}` 中的变量不在 `variables`、`constants`、`payloads`、提取器名称和引擎内置变量中，`§…§` 不在 `payloads` 中。gxx：`{{…}}` 不在 `set` 和 gxx 内置变量中。nuclei 还有前序请求、`flow`、javascript 中动态设置的变量，静态分析找不全，所以只做提示 | 提示（D44） |
| SX12 | 正则可能灾难性回溯（只针对 gxx 的 regexp2） | 嵌套量词（如 `(a+)+`）、可重叠分支的重复（如 `(a\|a)*`）等写法；回溯超时会被当作「未命中」 | 警告（D43） |

- SX01–SX09 的问题必然让规则失效或运行出错，级别固定，不能在 lint 设置中降级或关闭；SX10–SX12 可以调整。
- gxx 的 CEL 编译错误沿用 gxx 自己的诊断（`expression-compile`），检查器只补上准确的位置（8.15.3）。nuclei 引擎的编译错误（如 `could not compile regex`）与检查器在同一字段上的诊断合并为一条，保留引擎的原文。
- 函数和内置变量的清单由执行器按引擎版本导出（`GET /syntax/catalog`），检查、着色、补全和悬停说明共用这一份。nuclei 的函数取自 `dsl.HelperFunctions` 和函数签名。gxx 的函数先沿用 GXX IDE 的 CEL 语言定义（`utils/monaco.ts`），由执行器逐个编译探测表达式核对是否存在；引擎升级时在 CI 中重跑。内置变量清单是否完整由 V14 核对。

**运行时机**：

- 保存草稿（E01）和提交（E05）时随 L1–L4 运行，结果存入 `rule_versions.diagnostics`。
- 编辑中：停止输入 800 毫秒后，浏览器调用 `POST /drafts/validate?layers=syntax`，只做 L0–L3 和语法检查，不保存。请求带原文的 sha256；新请求发出前取消旧请求；结果返回时编辑器内容已经变了，就丢弃结果（02 E01）。即时检查只在绑定当前快照的常驻执行器中运行；草稿引用了本变更集中还没发布的附属文件时，这些文件「找不到」的诊断不显示，以保存时的校验为准。超过 512 KiB 的文件不做编辑中的检查（8.6 节）。执行器不可用时，编辑器只显示浏览器自己的 YAML 和 Schema 检查，状态栏提示「语法检查暂不可用」。
- AI 助手的 `validate_rule` 工具使用同一个检查器（8.14.3）。

#### 8.15.3 定位到字符

引擎检查的是标量解码后的值，各个库给出的位置也是相对这个值的；编辑器需要的是文件中的行列。两者之间要按 YAML 的解码规则换算：

1. 执行器用 yaml.v3 的节点树找到字段对应的标量，得到它在文件中的起始行列和写法：不加引号、单引号、双引号、`|` 块或 `>` 块。
2. 从起始位置重新扫描原文，按写法解码，同时记下解码后每个字符在原文中的位置（位置映射）。要处理：单引号中的 `''`；双引号中的转义（`\\`、`\"`、`\xXX`、`\uXXXX`，以及行尾的 `\` 续行）；多行标量的折行（换行变成空格，空行变成换行）；块标量去掉缩进。解码结果必须与 YAML 库的解析结果逐字一致，不一致时只标到整个字段（V14）。
3. 把各个库给出的位置换算成解码值中的字符位置：

| 库 | 给出的位置 | 换算 |
|---|---|---|
| Go `regexp` | 出错的片段（`syntax.Error.Expr`） | 在正则中查找这个片段 |
| gojq | 字节偏移（`ParseError.Offset`） | 字节换算成字符 |
| govaluate | 不给位置 | 标整个表达式；不存在的函数按函数名查找 |
| goja | 行和列，列按字节计 | 字节换算成字符。脚本含 `Export` / `ExportAs` 时，nuclei 把它包进 `(function() {…})()` 再编译：前面多出 2 行，脚本第一行前面多 3 个制表符。所以行号减 2，第一行的列再减 3 |
| cel-go（gxx） | 错误文本中的 `<input>:行:列`，列按字符计，从 1 开始 | 直接使用 |
| `bash -n` 等（阶段 2） | 行号 | 直接使用 |

4. 经位置映射得到文件中的行列，写入诊断的 `range`（行从 1 开始，列按 Unicode 码点计，8.7 节）。浏览器显示时换算成 Monaco 使用的 UTF-16 列，中文和 emoji 不会错位。

不能直接按原文的列数定位，原因是写法多样。官方库的 10,893 条正则中，原样写法（不加引号，或者不含转义的单引号、双引号）占 77%；其余是带转义的双引号 1,652 条、跨行的双引号 687 条、`>` 折叠块 111 条、含 `''` 的单引号 52 条。`file/keys/credential-exposure-file.yaml` 第 28 行的正则写成跨行的双引号字符串，靠 YAML 的折行规则把一个空行变成换行符。DSL 的 139,845 条中，96.3% 是不含 `''` 的单引号写法。原始 HTTP 报文和 `javascript[].code` 全部是 `|` 块；`flow` 有 1,504 个是不加引号的单行。

#### 8.15.4 Server 校验时不执行模板代码

- nuclei 编译 javascript 模板时总是先编译 `init` 代码；如果模板的签名有效（`options.Verified`），**接着就执行它**（`pkg/protocols/javascript/js.go`）。
- 签名是否有效，看默认验签列表 `DefaultTemplateVerifiers`。nuclei 的 `signer` 包初始化时**总是**把内置的 PD 证书放进这个列表；环境变量或密钥目录中有用户证书时，也会加入（`pkg/templates/signer/default.go`）。所以即使平台没有注入任何证书，Server 校验一个按需导入、带 PD 签名、含 `init` 的 javascript 模板，也会在 Server 上执行它的 `init`。官方库目前只有 1 个模板用 `init`，但自研和导入的模板都可能用。
- 对策：Server 侧执行器启动时清空 `DefaultTemplateVerifiers`（它是导出的包变量），并使用隔离的 HOME 目录（5.4 节）。这样校验时所有模板都按未签名编译，`init` 只编译、不执行。`templates.Parse` 对未签名的模板只给警告、照常编译，语法检查不受影响。V14 用一个会写文件的 `init` 验证。
- 签名状态（8.5 节的 `signature`：`pd`、`platform`、`invalid`、`none`）由单独的接口计算：用 PD 证书和平台证书分别构造验签器（`NewTemplateSigVerifier`），只验证签名，不编译模板。
- Agent 上的执行器不受影响：执行和调试 javascript 模板本来就要运行 `init`，受授权和 L4 约束（12.4 节）。
- gxx 的 `ValidateRule` 只校验、不发请求；CEL 只编译、不求值。
- code 协议脚本的语法检查（阶段 2）只调用解释器的解析功能，在执行器的隔离账号下运行，设超时。Server 侧执行器所在的主机或镜像需要安装 bash、PowerShell 和 Python；缺少某个解释器时，对应的脚本提示「未检查」，不报错。

#### 8.15.5 着色

着色分三层：

| 层 | 内容 | 实现 | 时机 |
|---|---|---|---|
| 词法着色 | YAML 结构：键、标量、注释、锚点、标签、块标量 | Monarch 语法，在 Monaco 自带 YAML 语法的基础上修正（见下表）。nuclei 模板用语言 `yaml`；gxx 规则用单独的语言 `gxx-yaml`，按 YAML 1.1 着色。monaco-yaml 只为 `yaml` 语言提供 Schema 补全和校验（已核对源码），它的 `yamlVersion` 又是全局设置，所以 gxx 用单独的语言，monaco-yaml 只按 YAML 1.2 处理 nuclei 模板 | 每次输入，同步完成 |
| 语义着色 | 嵌入的语法；未知键、废弃键 | 语义 token（`registerDocumentSemanticTokensProvider`），见下方 | 内容变化后异步计算 |
| 诊断标记 | 波浪线、问题面板 | `setModelMarkers`，按来源分组 | 各来源分别更新 |

**Monaco 自带 YAML 语法的问题**（核对 Monaco 源码 `src/languages/definitions/yaml/yaml.ts`）：

| 问题 | 影响 | 平台的修正 |
|---|---|---|
| 常量只认 `true`、`false`、`null`、`~` 的几种大小写，漏了 `NULL` | gxx 按 YAML 1.1 把 `yes`、`no`、`on`、`off`、`y`、`n` 解析成布尔值，编辑器却显示成字符串，看不出 YC04 的问题 | `gxx-yaml` 按 YAML 1.1 着色这些值；两种语言都补上 `NULL` |
| 双引号中的转义按 C 语言的规则判断：`\a`、`\v`、`\e`、`\N`、`\_`、`\L`、`\P`、`\x41`、`\u00e9`、反斜杠加空格显示为非法；`\12` 这样的八进制显示为合法 | 与两个引擎正好相反：go-yaml v2.4.5 和 v3.0.1 接受前一组，拒绝八进制（两者都接受 `\'`，都拒绝 `\/`） | 按 go-yaml 的转义集合判断。`\b`、`\t`、`\n`、`\r`、`\0` 这类会变成控制字符的转义另用醒目的颜色（YC03：正则中的 `\b` 会变成退格符） |
| 块标量（`\|`、`>`）的续行要求缩进与第一行完全相同 | 缩进更深的行被当成 YAML 结构着色：原始 HTTP 报文中缩进的 JSON 正文、`code: \|` 中的嵌套 JavaScript 都会错色 | 缩进不小于第一行的行都属于块标量；空行不结束块标量 |
| 块标量的标记后面有注释（`\| # 说明`），或者先写保持符再写缩进（`\|-2`）时，不识别为块标量 | 后面的整段内容错色 | 识别这两种写法 |

**语义着色**：

- 用 `yaml` 包的 CST（与表单编辑共用同一份解析结果，8.6 节）找到 8.15.1 中的字段，按 8.15.3 的规则解码并建立位置映射。浏览器端的解码实现与执行器的实现用同一组测试数据核对。
- 解码后的文本交给对应语言的 Monarch 语法切分（`monaco.editor.tokenize`），切分结果经位置映射回到原文，作为语义 token 返回。
- 平台为嵌入的语法注册以下语言，只用于切分和片段着色：`nuclei-dsl`（govaluate 语法）、`regex-re2`、`regex-regexp2`、`jq`、`xpath`、`hex`、`http-raw`（请求行、头部、正文，内含 `{{…}}` 和 `§…§`）、`cel`（移植自 GXX IDE）。JavaScript 用 Monaco 自带的语言。
- token 类型：键（已知、未知、废弃）、函数（引擎内置）、变量（模板定义、引擎内置、未定义）、运算符、字符串、数字，正则的分组、字符类、量词、转义和锚点，HTTP 方法和头部名称，OOB 变量 `{{interactsh-url}}`。不存在的函数和未定义的变量用醒目的样式，与 SX02、SX11 一致。
- 正则按方言着色：nuclei 的正则和 gxx 的 `matches` 按 RE2，前后查找、反向引用显示为非法；gxx 的 `bmatches` 等按 regexp2。
- 签名行（文件末尾的 `# digest:`）显示为灰色，悬停显示签名者和验证结果（8.12 节）。
- 语义着色要在编辑器选项中打开（`'semanticHighlighting.enabled': true`，Monaco 默认关闭）。平台的亮色、暗色主题同时为 Monarch token 和语义 token 定义颜色。
- 诊断标记按来源分组设置（`setModelMarkers` 的 owner）：浏览器的 YAML 解析、monaco-yaml（nuclei Schema）、执行器的校验和语法检查、lint、AI 建议，各自更新、互不覆盖。废弃的写法（NL12、GL03）带 `MarkerTag.Deprecated`，显示删除线；没有被总表达式引用的 gxx 子规则（GL08）带 `MarkerTag.Unnecessary`，显示为淡色。

**其他可视化细节**：

| 细节 | 做法 | 原因 |
|---|---|---|
| 空白 | 显示行首、行尾和连续的空格（`renderWhitespace: 'boundary'`）；行尾空格加底色（YC01） | 原文按字节保存，空白的变化会进入 diff |
| 制表符 | 显示为箭头；出现在缩进中时标为错误（YAML 不允许用制表符缩进） | 官方库有 4 个含制表符的文件 |
| 换行符、BOM、YAML 版本 | 状态栏显示 `LF` / `CRLF`、`UTF-8` / `UTF-8 BOM`、`YAML 1.2（nuclei）` / `YAML 1.1（gxx）` 和缩进宽度；混合换行的文件只读打开（8.6 节） | 官方库有 35 个 CRLF 文件 |
| 不可见字符和易混淆字符 | 显式打开 `unicodeHighlight` 的不可见字符和易混淆字符检查，范围包括字符串和注释 | 零宽字符或形近字符会让规则看起来正确，实际匹配不到 |
| 控制字符 | `renderControlCharacters: true` | — |
| 缩进参考线、折叠 | 打开；按缩进和 YAML 结构折叠 | — |
| 只读视图 | 版本历史和审核中的 diff 使用同样的语言和主题；问题面板、AI 建议、搜索结果中的代码片段用 `monaco.editor.colorize` 着色 | — |
| diff | 关闭 `ignoreTrimWhitespace`（Monaco 默认为 `true`，会隐藏行首、行尾空白的变化）；换行符和 BOM 的变化单独标出（8.8 节） | 原文按字节保存 |
| 大文件 | 超过 512 KiB 只做词法着色，不做语义着色和编辑中的语法检查。Monaco 对过长的行不着色（VS Code 同名设置 `editor.maxTokenizationLineLength` 默认 20,000 个字符） | 8.6 节 |

#### 8.15.6 阶段与来源

| 内容 | 阶段 | 来源 |
|---|---|---|
| SX01–SX08、SX10；Server 校验时不执行模板代码（8.15.4）；三层着色和其他可视化细节；编辑中的即时检查 | MVP | 需求（D42） |
| SX09：code 协议脚本的语法检查 | 阶段 2，随 code 开放 | 需求（D42） |
| SX11 未定义变量（提示）、SX12 回溯风险（警告） | MVP | 增强：设计补充（[04 核对报告](design/04-设计核对报告.md) C-24、C-25），已确认保留（D43、D44），级别可以在 lint 设置中调整 |

检查器和位置映射是否可靠，在 PoC 阶段由 V14 用两个规则库全量验证（16.2 节）。

### 8.16 从测绘平台取目标做在线测试（D55、D56）

#### 8.16.1 用途与边界

写一条规则之后，最费时间的往往不是写，而是**找一个真实的目标来验证它**。平台因此把网络空间测绘平台接进来：按测绘语句查出候选目标，勾选后直接对草稿做在线测试（D55，MVP）。

- **只用于给规则找测试目标**，不做资产台账、不做资产发现：候选目标默认保留 30 天，不进入任何资产或结果视图（1.4 节、D17）。
- 调研依据和接入的数据源见 2.6 节：MVP 接入 fofa、hunter、quake、zoomeye（国内站、国际站）、shodan、censys（D68），沿用 nuclei / uncover 的引擎名和语句写法，但**不使用引擎内置的取目标通路**（N9）。
- **测绘平台可选**：没有配置数据源时，所有测绘入口隐藏，目标只能手工填写，平台功能不受影响。

#### 8.16.2 语句从哪里来

| 来源 | 说明 |
|---|---|
| 模板自带 | nuclei 模板的 `info.metadata` 中以 `-query` 结尾的键（官方库：`shodan-query` 6,306 个、`fofa-query` 3,961 个、`zoomeye-query` 63 个、`censys-query` 25 个、`hunter-query` 20 个；自研 POC 按编写规范至少写一条，D64 NS07）。规则库和编辑器在这些语句旁给出「用这条语句找目标」按钮（03 PL-27） |
| 手写 | 在测绘面板里直接写语句，选数据源。gxx 内置库没有一条规则带测绘语句（2.6 节），所以指纹规则基本都用手写；写好后可以保存回规则的 `metadata`（lint 不要求，也不校验语句语法——各平台语法不同，由平台返回的错误提示） |
| AI 生成的建议 | AI 生成规则时可以在 `test_hint` 中给出建议的测绘语句；它只是候选，仍然要用户发起查询（模型没有查询工具） |

#### 8.16.3 流程

1. **查询**：`POST /recon/search`（数据源、语句、条数）。Server 调用数据源接口（Server 不出网时借道 Agent，见 8.16.5），把返回的条目规范化为候选目标 `{host, ip, port, protocol, title, banner, source, raw}` 存入 `recon_queries` / `recon_candidates`，并记录本次消耗的配额。单次条数有上限（默认 100，上限 1,000，03 第 15 节）。
2. **候选列表**：界面按 IP / 端口 / 标题 / 协议展示，可以排序和筛选；标出命中数、数据来源和查询时间（数据可能过期，R14）。候选目标转成调试目标时：数据源标明是 http / https 的，写成 `协议://host:端口`；没标明协议的写成 `host:端口`，交给引擎探测——gxx 按自己的规则（80 端口只试 http，443 只试 https，其余先 https 后 http），nuclei 由 httpx 探测（X7）；数据源标明是非 Web 服务的，只用于 network、ssl 等协议的模板和 gxx 的 TCP 规则。host 优先用域名，保证 TLS 的 SNI 和 Host 头正确；L4 按授权中记录的 IP 放行（第 3 步）。
3. **授权**：用户勾选要测试的目标，填写**授权依据**（授权书编号或工单号，必填），提交 `POST /recon/queries/{id}/authorize`。平台校验发起人有「测试测绘目标」权限（D56），生成一条 `recon_grants`：勾选的 `host:port`、授权依据、使用的区域、有效期（默认 2 小时，上限 24 小时）。每个目标放行的 IP 取数据源给出的 IP，Server 能解析域名时再并上解析结果（Server 不出网时解析不了公网域名，只能用数据源的 IP）。授权记审计。
4. **在线测试**：编辑器的目标栏切到「测绘候选」，选中已授权的目标，点运行。调试请求带 `grantId`，可以一次对多个目标跑同一条草稿，结果按目标分组显示（命中、未命中、连不上、被策略拦截、超时等，取值见 02 E02）。请求测试页也可以选已授权的目标，对其中一个发请求，不限 URL / Raw 模式和方法（D61），用来看响应、生成指纹骨架。每个目标生成一条 `debug_runs` 记录，可以作为自动审核的测试证据（8.8 节）。
5. **批量任务**：新建任务时也可以用已授权的测绘目标作为目标来源（6.4 节、03 TK-01）。
6. **收尾**：授权到期或被撤销后，这些目标立刻不能再测；候选列表仍可查看，重新测试需要重新授权。

#### 8.16.4 范围控制（D56）

测绘查出来的多是第三方公网主机，不在「区域范围 ∩ 用户范围」内，按 12.5 节的 L1 会被直接拒绝。D56 的做法是**单独授权加临时放行**，而不是放宽常规范围：

| 约束 | 做法 |
|---|---|
| 权限 | 新增权限点「测试测绘目标」，默认只有管理员有；可以授予个人或自定义角色（12.2 节） |
| 范围 | L1 在常规范围之外增加一条：目标命中发起人名下未过期的 `recon_grant` 时放行（`rf:recon:grant:{grantId}`）。放行只对这次授权列出的 `host:port` 有效，不扩展到整个网段 |
| 执行位置 | 只能用**公网区域**、并且启用了 L4、自检通过的 Agent。内网 Agent 不接受测绘目标（避免从内网向外发包，也避免把内网 Agent 暴露给外部目标）；做不到 L4 的 Windows Agent（D41）也不接受，选择框中置灰并说明原因（D59） |
| L4 出站白名单 | Server 把授权的目标 IP 作为**带有效期的临时条目**，经 `UpdateConfig`（清单签名密钥签名）下发给该区域的 Agent（12.5 节）；到期自动移除。Agent 侧 L2 只认这样下发的授权条目：即时调用或作业中的目标必须都在对应授权内，否则拒绝。Agent 重连或新上线时，`Welcome` 重新下发区域当前有效的授权条目和临时条目 |
| 域名目标的解析（v1.2） | 测试时 Agent 先解析域名，结果不在授权记录的 IP 中（CDN、按地域解析、授权后 IP 变了）时，L2 拒绝这个目标，结论为「被策略拦截（解析结果不在授权内）」；界面提供「改用 IP 测试」（Host 头和 SNI 随之变成 IP）。这件事由 L2 判定而不是等 L4 拦截：L4 拦截只表现为连接失败，说不清原因 |
| 规则内容 | 带 `intrusive` / `dos` 标签、`unsafe: true`，或 self-contained 的规则**不允许**对测绘目标运行（预检拒绝）。只允许无害的探测。请求测试不受这一条限制，可以对授权的目标发任意报文（D61），审计记授权 ID 和完整 URL |
| 速率 | 测绘目标单独限速（默认每个目标每秒 1 个请求、整次测试并发 5），与区域速率取较小值。引擎侧：调试按目标建引擎实例，实例级限速就是单目标限速；批量作业中 nuclei 用 `PerHostRateLimit`（只对 HTTP），gxx 用 `WithRateLimit` 加 `WithRateLimitPerPort`（5.4、5.5 节） |
| 授权依据 | 每次授权必填，记在 `recon_grants.authorization` 中，与审计关联；授权凭据保留 3 年 |
| 审计 | 查询、授权、撤销、每次测试都记审计（12.7 节）。授权记录里包含勾选的全部目标，事后可以完整复原「谁在什么授权下测了哪些目标」 |

#### 8.16.5 Server 不出网时

向管理员标记为「可借道」的公网 Agent 发即时调用 `recon_fetch`，由它发出查询并实时回传原始响应，Server 负责解析和规范化。查询是交互式的，所以不走批量任务队列。

- 即时调用里带的是 Server 构造好的完整请求（含鉴权信息），所以**代发的 Agent 在内存中能看到这次查询的凭据**——fofa、hunter、shodan 的密钥在请求参数里，quake、zoomeye、censys 的在请求头里，无法避免。对策：只有管理员显式标记为「可借道」的 Agent 才会收到这类调用；优先选择支持单独查询令牌的数据源；用完即弃、不落盘、不写日志；每次借道记审计。残余风险记为 R21。
- 没有可借道的 Agent 时，测绘入口显示「不可用」，目标只能手工填写。

#### 8.16.6 阶段与来源

| 内容 | 阶段 | 来源 |
|---|---|---|
| 数据源配置、语句查询、候选列表、授权与临时放行、在线测试（单个和多个目标）、请求测试（D61）、批量任务取目标 | MVP | 需求（D17 原话「对接外部资产平台」，D55 确认进入 MVP 并支持在线测试） |
| 从测绘平台找样本（SM-07） | 阶段 2 | 需求（D17）；样本库本身在阶段 2 |
| 扩展数据源（netlas、criminalip、daydaymap 等）、查询结果缓存与去重、配额看板 | 阶段 2 | 增强 |

数据源已按 D68 确定（2.6 节）；接口、密钥形式、配额和返回字段的实测放在 V15（16.2 节），账号在 PoC 时由你在「测绘数据源」中配置。

---

## 9. 测试工作台（参考 GXX IDE）

### 9.1 导航结构

```
工作台
规则研发 ── POC 库 · 指纹库 · 编辑器 · 产品库
审核中心
测试验证 ── 请求测试 · 联动测试 · 样本与回归 · 批量验证任务 · 结果
执行节点 ── Agent · 网络区域 · OOB · 注册令牌
发布同步 ── 规则快照 · 上游同步（gxx）· 导入导出
系统管理 ── 用户与角色 · 目标范围 · 签名密钥 · lint 规则 · 审核策略 · AI 模型 · 系统设置 · 审计日志
```

- AI 助手不单独占一个菜单，入口在编辑器、问题面板和规则库中（9.6 节）。
- POC 编辑器和指纹编辑器是同一个「编辑器」页面，按引擎切换布局；CEL 调试在指纹编辑器的结果区中，因为它要用到调试产生的请求记录。
- 每个菜单下的功能清单（编号、阶段、细节）见 [03 功能设计](design/03-功能设计.md)。

### 9.2 POC 编辑器（nuclei）

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│ [新建][打开][从 POC 库打开][保存草稿 ⌘S][提交审核]  CVE-2026-xxxx.yaml ●   ⚠ 2 个警告   [▶ 运行] │
│ 执行节点 [区域: 生产内网A ▾][Agent: 自动 ▾]  目标 [https://10.1.2.3:8443      ] [测绘取目标]  │
│ 超时 [10]s  代理 [可选]  □验证证书  ☑ MatcherStatus  OOB: 区域 interactsh ✓                  │
├──────────────────────┬──────────────────────────────────┬───────────────────────────────┤
│ 模板大纲（可折叠）      │ YAML 编辑器（Monaco）               │ 运行结果                        │
│ ├ info                │  · nuclei JSON Schema 补全与校验    │ [结论][请求记录 12][变量][OOB][日志] │
│ │  id/name/severity   │  · DSL 函数补全、helpers 路径提示    │ ✔ 命中 matcher: version-check   │
│ │  tags/reference     │  · 诊断波浪线，点击跳转               │   提取: version = 9.1.2          │
│ ├ http[0] GET /login  │  · 版本对比（与已发布版本做 diff）    │ #1 GET  /login        200  35ms  │
│ │  matchers(2) and    │                                  │ #2 POST /api/x        500  41ms  │
│ │  extractors(1)      │                                  │ （点击打开请求/响应报文浮层，可复制）│
│ └ 签名: 未签名(草稿)    │                                  │                                │
├──────────────────────┴──────────────────────────────────┴───────────────────────────────┤
│ 诊断：✖ 0 错误  ⚠ 2 警告（lint: 弱匹配器 /  缺少 reference）           点击定位到行         │
└─────────────────────────────────────────────────────────────────────────────────────────┘
```

- **超时与并发**：目标栏中的「超时」是单个请求的超时（默认 10 秒，指纹编辑器相同）；每个目标另有总超时（默认 60 秒，上限 10 分钟），在系统设置中配置。多个目标按并发执行（手工目标默认 10 个并发，测绘目标默认 5 个），整批没有额外的总时长上限，可以随时取消；一次运行占用一个调试槽（02 E02）。
- **测绘取目标**（D55、D56，8.16 节）：点「测绘取目标」打开测绘面板——选数据源、用模板自带的测绘语句或手写语句查询、勾选候选目标、填写授权依据。授权时选公网区域（默认取目标栏当前选的公网区域）和有效期。授权后目标栏变成「测绘候选（已选 N 个）」，执行节点的区域固定为授权的区域，Agent 只列启用了 L4 的；运行时对每个目标分别执行，结果按目标分组。授权有效期和剩余时间显示在目标栏上。
- **多个目标**：目标框可以填多个（每行一个，最多 100 个）。运行结果区顶部列出每个目标的结论、是否能连通和耗时，选中一个目标再看它的请求记录、变量和 OOB；每个目标最多显示 200 条完整请求记录，其余只显示摘要行（4.5 节）。命中的目标可以展开命中证据（D63）。
- **语法着色与检查**：DSL、`{{…}}`、正则、raw 报文、JavaScript 等嵌入的语法分别着色，错误定位到字符（8.15 节）。
- **变量面板**：展示最后一次请求的 DSL 变量表（来自 `WriteFailure` 的 `InternalEvent`），作者能看到 `status_code`、`body`、`header`、提取值等可用变量，排查「为什么没命中」。
- **Matcher 离线复算**（阶段 3）：在记录下来的响应上重新执行修改后的 matcher/extractor，不重新发包（gxx 的 CEL 调试能力在 nuclei 侧的对应物，需要基于 nuclei 的 operators 包实现，待 PoC 验证）。
- **多版本运行**（阶段 3，依赖 P2 进程模型）：选择 nuclei 引擎版本运行，验证模板兼容性。

### 9.3 指纹编辑器（gxx，移植 GXX IDE 的指纹编辑页）

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│ [新建][打开][从指纹库打开][保存][另存为][提交审核] weaver-e-cology.yaml ● ✔ 符合标准 [▶ 运行指纹] │
│ 执行节点 [区域 ▾][Agent ▾] 目标 [https://oa.example.com][测绘取目标] 超时 [10] 代理 [ ] □验证证书 │
├──────────────────────┬───────────────────────────┬──────────────────────────────────────┤
│ 规则编辑器（表单）      │ YAML 编辑器（与表单双向同步） │ [子规则][请求记录 8][CEL 调试]              │
│ 基本信息 / info        │ [从剪贴板导入][复制][指纹库]   │ ✔ 命中  weaver-e-cology                  │
│ 产品声明 product       │  诊断波浪线标注在对应行        │ 产品：e-cology · 泛微网络  版本：10.0       │
│ 服务声明 services      │                            │ r0 ✔ 证据 response.body[1203,1230)        │
│ set 变量               │                            │ r1 ✖ 失败阶段：request（超时）              │
│ 子规则 r0/r1…          │                            │ CEL 调试：选一条请求记录 → 输入表达式 →     │
│  可视化匹配器 / 高级 CEL │                            │   返回值、类型、证据（Server 端执行，不发包）│
└──────────────────────┴───────────────────────────┴──────────────────────────────────────┘
```

与 GXX IDE 的区别：

| 方面 | GXX IDE | 平台 |
|---|---|---|
| 规则存储 | 本地目录 | 数据库（草稿 + 版本，原文按字节保存），自动保存草稿 |
| 表单写回 YAML | `formToYaml` 整体重新生成，已有文件的注释和写法会丢失 | 只改动对应的节点，没改的部分逐字节不变；引号按 8.6 节的规则选择 |
| 旧写法 | 导入时直接删除 | 原文保存为 v1；在导入结果页一键修正（浏览器执行），结果作为 v2 草稿，diff 可追溯（8.10 节） |
| 执行位置 | 本机 | 选定的 Agent（按区域和目标自动推荐） |
| 结果返回 | 运行结束后一次性返回 | 请求记录实时流式推送，可中途取消 |
| CEL 调试 | 本机 | Server 端执行（不发包，不占用 Agent） |
| 着色与语法检查 | CEL 语言定义与补全 | 沿用 GXX IDE 的 CEL 定义；另按 YAML 1.1 着色，CEL 中的正则按方言着色和检查，错误定位到字符（8.15 节） |
| 目标来源 | 手工填写 | 手工填写，或从测绘平台按语句拉取、勾选后在线测试（D55、D56，8.16 节） |
| 用户 | 单用户 | 多用户、RBAC、审计；规则有负责人和审核人 |
| 文件对话框 | Wails 系统对话框 | 浏览器上传/下载；「从指纹库打开」改为服务端搜索 |

### 9.4 请求测试、规则库页面

- **请求测试**：移植 GXX IDE 的 `/request` 页，后端是 Agent 上的 `sdk.SendRequest`。功能包括 URL / Raw 两种模式（Raw 模式按实际连接的地址和端口做范围检查，不看报文里的 `Host` 头）；响应头按服务器顺序展示；正文 UTF-8 / Hex / Base64 切换；证书、标题、Server、favicon 哈希；「一键生成指纹规则骨架」（用响应里的特征预填表单）。
- **指纹库**：移植 GXX IDE 的 `/library`：10 个分类维度、统计卡片（文件数、厂商数、产品数，以及符合标准、提示、错误的数量）、跨文件问题、详情抽屉、`MissingMetadata` 待补充项。
- **POC 库**：表格加多维筛选（危害等级、协议、标签、CVE 年份、厂商/产品、来源、状态、签名、质量），详情抽屉里有版本历史、diff、关联样本、关联产品（D66）、最近命中，以及「导出」（单个导出，D69）；模板自带测绘语句时，旁边有「用这条语句找目标」，直接进入测绘面板（8.16 节）。
- **产品库**：在产品声明之外，每个产品有「关联 POC」页：产品级和厂商级的关联、每条的依据（哪个字段、哪个词），可以排除或补充；关联词（拼音、简称等）也在这里维护（D66、D67，第 10 章）。
- **联动测试**（D65）：填一个或多个目标（或选已授权的测绘目标），先识别指纹、再跑命中产品关联的 POC；结果按目标列出识别出的产品、跑过的 POC 和命中情况，命中项可以展开命中证据。指纹编辑器的调试结果中，命中的目标旁有「跑关联 POC」，直接对这些目标发起联动测试（10.5 节）。
- **检索**：关键字同时匹配路径、ID、名称、作者、产品（ID、名称、厂商、别名）、标签和 CVE，多个词之间是「且」的关系（与 GXX IDE 的指纹库相同）。另有原文全文检索（D54，MVP，增强）：按原文内容搜索（子串，不区分大小写；也可以用正则），结果列出规则和命中的行；只搜索当前发布版本和当前草稿，超过 1 MiB 的规则不参与；结果按保密分级过滤。

### 9.5 前端实现要点

| 要点 | 方案 |
|---|---|
| 组件库 | Ant Design Vue 4.2.6（按你的指定；上游停更的风险见 R7）。4.x 没有分割面板组件，沿用 GXX IDE 的 `useHorizontalSplit` 自定义拖拽 |
| 编辑器 | `monaco-editor` + `monaco-yaml`（加载 `nuclei-jsonschema.json`）；CEL 语言定义和补全移植自 GXX IDE 的 `utils/monaco.ts`；Monaco 懒加载、单独分包。YAML 语法定义的修正、嵌入语法的着色、诊断标记和可视化细节见 8.15 节。保持原文的换行符、BOM 和缩进，关闭一切隐式格式化；混合换行的文件默认只读打开（8.6 节） |
| YAML 处理 | `yaml` 包：表单写回用 CST 接口做最小修改（`CST.setScalarValue` / `CST.stringify`）；gxx 文件用 `version: '1.1'` 解析，使编辑器对 `on`、`yes` 这类值的理解与 gxx 一致。编辑器的解析只用于预览，以执行器的结果为准 |
| 代码复用 | GXX IDE 前端是 MIT 协议。纯逻辑模块（`fingerForm.ts` 的表单模型与匹配器还原、`ruleCatalog.ts` 分组筛选统计、`diagnostics.ts`、`exchange.ts`、`fingerHints.ts`、`httpLanguage.ts`）可以直接复用，只重写 UI 外壳；`fingerForm.ts` 中写回 YAML 的部分改为最小修改。**建议把它们抽成 gxx 仓库里的共享包**，IDE 和平台共同维护 |
| 实时 | fetch 流式读取 SSE（携带 Authorization 头）；请求记录列表用虚拟滚动 |
| 请求取消 | 与 GXX IDE 一致：每个视图持有 `AbortController`，新请求发出前取消旧请求，过期响应不覆盖新结果 |
| 状态 | Pinia：目标配置栏、最近使用的 Agent/区域持久化到 localStorage；有未保存的修改时每 10 秒自动保存到服务端；网络中断时暂存到 IndexedDB，恢复后重试 |
| 类型 | 由后端 OpenAPI 生成 TS 类型，保证前后端模型一致 |

### 9.6 AI 助手面板

| 位置 | 入口 | 交互 |
|---|---|---|
| 规则库、编辑器工具栏 | 「AI 生成 POC」「AI 生成指纹」 | 弹出输入框：漏洞描述、CVE 编号、公告链接，或从请求测试 / 调试记录中选一组请求响应；可以临时关闭联网；可以指定测试用的 Agent（或区域）和目标，目标支持从测绘平台拉取（D57、D55）。右侧面板流式显示进度（检索资料 → 生成 → 第 N 轮校验 → 第 N 次在线测试 → 完成）、工具调用、每次测试的目标与结论，以及已用 token 和耗时，随时可以取消，也可以中途只关掉自动测试（不设上限，D45）；完成后把结果作为新草稿打开，并列出测试记录 |
| 编辑器工具栏 | 「AI 检查」 | 先运行引擎校验和 lint，再让模型做语义检查；建议以 `AI01…` 编号显示在问题面板的「AI 建议」分组中，不影响提交 |
| 问题面板 | 每条诊断旁的「AI 修复」 | 模型返回结构化修改（与 lint 自动修复同一格式），浏览器用 CST 执行，先展示 diff，用户确认后写入草稿 |
| 确认框 | 涉及保密规则时 | 写明服务商、模型、是否联网，可以在这里关闭本次联网；每次都要确认（D33） |
| 确认框 | 高危版本测试前（D57） | 写明目标、Agent 和这一版含的高危特征（javascript、`unsafe: true`、`intrusive` / `dos`）；5 分钟内不确认视为拒绝，这一版不测，结果告诉模型 |

AI 生成或修改的版本在版本历史、diff 和审核视图中带「AI 生成」「AI 修改」标签。完整设计见 8.14 节。

---

## 10. 产品 ↔ POC 关联与指纹联动

> **D65–D67 已确认（2026-12-07）**：POC 和指纹各按自己的格式写，通过厂商、产品等关联词模糊关联。指纹识别出产品后，自动跑这个产品关联的全部 POC，任务和在线测试都能用（D65，推翻 D20 中「联动执行不排期」）。关联能精确到产品就关联到产品，只能认出厂商的关联到该厂商的全部产品（D66）；关联自动计算、立即生效，可以人工排除或补充（D67）。你的原话：「识别是致远 OA，那么就调用致远 OA 的所有 POC 测试」。

### 10.1 为什么要模糊关联

- 指纹产品库 2,190 个产品中 1,091 个写了厂商、只有 3 个写了 CPE（gxx《指纹数据与验证》），按 CPE 精确匹配几乎用不上。
- 官方 POC 中写了 `metadata.vendor` / `product` 的约 46%，国内产品更少：致远的 15 个模板中 14 个没写，靠 `seeyon`、`zhiyuan`（拼音）、`seeyon-oa` 这些标签区分；唯一写了的是 Log4j 漏洞模板，写的是漏洞组件 `apache` / `log4j`，不是致远 OA 本身。
- 所以关联以标签、名称、ID 和目录上的关联词匹配为主，CPE 和元数据只是其中两个字段。自研 POC 按编写规范放在 `custom/<厂商>/<产品>/` 下（D64），能直接精确关联。

### 10.2 关联词

每个产品有一组关联词，用来在 POC 的各个字段里找它：

| 来源 | 例子（产品 `seeyon.oa`） | 用途 |
|---|---|---|
| 产品键的厂商段 | `seeyon` | 厂商词 |
| 产品声明的厂商名 | `致远互联` | 厂商词 |
| 产品键的产品段、产品名、别名 | `oa`、`致远OA`、`Seeyon OA`、`A8` | 产品词；厂商词和产品段连写（`seeyon-oa`）也算产品词 |
| 手工补充 | `zhiyuan`、`致远` | 拼音、简称等，按厂商或按产品补充 |

- 归一化：转小写，空格、下划线、连字符视为相同。
- **通用词不能单独关联**：`oa`、`cms`、`erp`、`admin`、`login`、`panel`、`portal`、`api` 等（系统设置中的「通用词表」，可以增删）。通用词只在和厂商词同时出现时，用来区分同一厂商的不同产品。
- gxx 的 `<厂商>.vendor-mark`（只认出厂商的页面）和 `generic.*`（无品牌的通用特征）不生成关联词。

### 10.3 关联计算（D66）

POC 一侧参与匹配的字段：`metadata.vendor`、`metadata.product`、`classification.cpe`、`tags`、`id`、`name`，以及自研模板的目录。

| 情况 | 关联到 | 例子 |
|---|---|---|
| 自研模板的目录或 `metadata.vendor` / `product` 等于产品键 | 这个产品 | `custom/seeyon/oa/…` → `seeyon.oa` |
| 有厂商词，也有这个厂商某个产品的产品词 | 这个产品 | 标签 `seeyon,oa,sqli` → `seeyon.oa`；`weaver,e-office` → `weaver.e-office` |
| CPE 的 vendor:product 与产品的 CPE 一致 | 这个产品 | — |
| 有厂商词，但对不上该厂商的任何产品 | 该厂商的全部产品（厂商级） | 标签 `cnvd,zhiyuan,rce` → 致远的全部产品 |
| 只有通用词，或什么都对不上 | 不关联 | 标签 `oa,sqli` |

- 一个 POC 可以关联多个产品。写的是漏洞组件的（如 `apache` / `log4j`，标签里又有 `seeyon-oa`）：组件和宿主产品都关联，识别出任何一个都会跑。
- **重算时机**：规则发布、产品库变化、关联词或通用词表变化时，后台增量重算受影响的 POC 和产品。

### 10.4 人工调整（D67）

- 自动算出的关联**立即生效**，不需要逐条确认。
- 产品页的「关联 POC」列出产品级和厂商级的关联，每条标出依据（哪个字段、哪个词）；可以排除某个 POC，或手工补上漏掉的。人工调整优先于自动结果，重算时保留，记审计。
- 关联词在产品页（产品词）和厂商视图（厂商词）中增删；保存前显示受影响的 POC 数。
- POC 详情页列出它关联的产品，也就是「这个 POC 会在识别出哪些产品后联动运行」。

### 10.5 指纹联动 POC（D65）

每个目标先用指纹快照识别，得到命中的产品，再在同一个目标上跑这些产品关联的 POC：

| 指纹命中 | 跑哪些 POC |
|---|---|
| `identity: product` 的产品，或 `signal` 中的具体组件（如编辑器、框架） | 这个产品的产品级关联 + 所属厂商的厂商级关联 |
| `<厂商>.vendor-mark`（只认出厂商） | 这个厂商全部产品的关联 POC |
| `generic.*` | 不联动 |
| 什么都没识别出 | 不跑联动 POC，只保留指纹结果 |

- **合并与去重**：一个目标命中多个产品时取并集，同一个 POC 只跑一次；结果记下由哪个产品触发（`findings.trigger`）。
- **固定 POC 集**（可选）：任务或联动测试还可以另选一组 POC（按标签、危害等级、ID），对全部目标都跑，与联动的 POC 合并。
- **过滤**：只取当前 POC 快照中、发起人看得到的 POC（D26）；`intrusive` / `dos` 默认不跑，发起时可以勾选（测绘目标始终不跑，D56）；不能执行的模板（file、self-contained、阶段 2 才开放的协议）不跑。
- **上限**：单个目标的联动 POC 默认最多 500 个，超出时按危害等级从高到低取，结果中标出被略过的数量（系统设置）。
- **版本**：gxx 能给出产品版本（`ProductMatch.Version`），但 POC 没有机器可读的影响版本范围，联动不按版本过滤；版本作为线索显示在结果里。

**在任务中**（03 TK-09）：新建任务时类型选「指纹联动 POC」（`linkage_scan`）。目标按区域分片，每个作业在一个 Agent 上分两阶段执行（6.4 节）：

1. 第一阶段：gxx 执行器用批量指纹引擎识别分片内的目标（5.5 节），结果照常写入 `finger_results`。
2. 第二阶段：Agent 按作业载荷中的关联表为每个目标选出 POC；POC 集合相同的目标合成一组，每组执行一次 nuclei，结果写入 `findings`。
3. 任务进度分两段显示；第一阶段没识别出产品、也没有固定 POC 集的目标，到这里就完成了。

**在线测试**（03 RQ-06）：「联动测试」页填一个或多个目标（手工填写，或选已授权的测绘目标，D56），先识别、再跑关联 POC，结果按目标列出识别出的产品、跑过的 POC 和命中情况。指纹编辑器的调试结果中，命中的目标旁有「跑关联 POC」，直接对这些目标发起联动测试。联动测试是一个调试批次（02 E18），占一个调试槽，一次最多 100 个目标，每个目标默认最长 5 分钟；请求记录受每个目标 200 条、每个批次 64 MiB 的上限约束（4.5 节），命中的 POC 另存命中证据（D63）。

**结果**：`finger_results` 记录识别出的产品和版本；`findings.trigger` 记录触发的产品键或厂商段。结果页可以按触发产品筛选，看某个产品的 POC 在哪些目标上命中。

### 10.6 用途汇总

- 产品详情页列出关联的 POC（按危害等级分组），POC 详情页列出关联的产品。
- 覆盖度统计：每个产品有多少已发布、未弃用的 POC，各危害等级多少个；指纹库中有、但没有关联 POC 的产品单独列出，作为规则研发的待办参考。
- 任务选择器可以按产品选 POC（「这个产品的全部 POC」），这是创建任务时的静态选择。
- 指纹联动 POC（10.5 节）。

### 10.7 阶段与来源

| 内容 | 阶段 | 来源 |
|---|---|---|
| 产品 ↔ POC 关联：关联计算、人工调整、详情页展示（D66、D67） | MVP | 需求（你要求 POC 和 gxx 指纹按厂商等关联） |
| 关联词与通用词表 | MVP | 支撑 |
| 指纹联动 POC：任务（D65） | MVP | 需求 |
| 指纹联动 POC：联动测试与「跑关联 POC」（D65） | MVP | 需求 |
| 覆盖度统计 | MVP | 增强（随关联一起提供，可以裁剪） |
| 按识别出的版本过滤 POC | 不做 | — |

---

## 11. OOB（反连）设计

### 11.1 nuclei：每个区域自建 interactsh-server

| 要点 | 说明 |
|---|---|
| 部署 | 每个网络区域一台 interactsh-server（官方 v1.4.1），开启令牌认证 |
| DNS | 多数 OOB 模板用 `{{interactsh-url}}` 生成随机子域名，**目标必须能解析这个子域名**。内网需要在内部 DNS 上把子域（如 `oast.corp.example`）委派给 interactsh-server，或配置泛解析。只有 HTTP 回连、没有 DNS 的部署只能覆盖一部分模板 |
| 可达性 | 目标 → interactsh-server（回连）；Agent → interactsh-server（轮询）。两条路径都要通 |
| 配置下发 | 区域的 `ServerURL` 和 `Token` 经 `Welcome` / `UpdateConfig` 下发，Agent 构造引擎时传入 `WithInteractshOptions` |
| 无 OOB 的区域 | `NoInteractsh=true`；依赖 OOB 的模板在结果中标记为「无法验证（无 OOB）」，不算作「未命中」，避免假阴性 |
| 管理 | OOB 配置在 MVP 提供；健康检查（Agent 定期做一次自回连测试，状态显示在区域页）在阶段 2 提供 |

### 11.2 gxx：反连受限（X1）

gxx 的 Ceye 查询地址写死为 `api.ceye.io`，内网不可用；JNDI 反连的地址和端口可配置（`WithReverseConfig`），需要自建 JNDI 监听服务。指纹识别本身极少需要反连，因此：

- **默认**：`RulePolicy{AllowReverse: false}`，含反连的指纹在校验阶段就被拒绝。
- D9 已确认保持禁用，区域配置中因此没有 JNDI 相关项。以后确有需要，再按 D9 的选项 ②、③ 重新评估。

---

## 12. 安全设计

### 12.1 威胁与对策

| 威胁 | 场景 | 对策 |
|---|---|---|
| 恶意或错误的模板 | code 模板在 Agent 主机上执行命令；file 模板读取 Agent 本地文件；javascript 模板发起任意网络连接；DoS 类模板打挂目标 | Agent 只执行快照清单中列出的模板，清单由平台签名（D7）；高危协议按 Agent 授权（D8），file、DAST、self-contained 不开放（D22）；lint 拦截危险特征；`intrusive`/`dos` 标签的模板需要任务显式勾选 |
| 0day POC 泄露 | 公网 Agent 被入侵，规则快照被窃取 | D23 取消了区域信任等级，所有 Agent 都持有包括保密规则在内的完整快照。对策：公网 Agent 强制 L4（D21），被入侵后也难以把数据发往白名单以外的地址（D41 的例外：Windows 上做不到 L4 时，公网 Windows Agent 没有这道防线，节点页标「无 L4」）；快照目录只对 Agent 服务账号可读；Agent 证书可以随时吊销，吊销后立即断开。残余风险：主机被完全控制时，攻击者能读到本地快照。对特别敏感的 POC，用户可以只选内网 Agent 测试 |
| Agent 身份被冒用 | 证书被盗后伪造结果或拉取规则 | mTLS + 证书与 Agent ID 绑定；吊销后立即断开；结果按 Agent 归属；可选：异常检测（上报量突增、从陌生 IP 登录） |
| 链路被篡改 | 经 Relay 或企业代理转发 | mTLS 端到端（Relay 不终止 TLS）；作业信封用 Ed25519 签名，带有效期和 nonce，防重放 |
| 越权扫描 | 用户扫描未授权的目标 | 区域 scope 上限 + 用户/角色的 scope，超出范围一律拒绝；任务填写授权依据（授权书编号或工单号，默认必填，可在设置中关闭）；全量审计 |
| 供应链 | 上游模板库被投毒 | nuclei 模板不同步上游，只按需导入，导入后与自研规则走同一审核策略（需要测试通过）；gxx 上游更新进入差异审核（D6），涉及高危特征的变更人工审核；导入的官方模板显示 PD 签名状态 |
| Server 被攻陷 | 攻击者向全部 Agent 推送任意模板 | 密钥分离；含高危特征的变更集默认人工审核（D38），code 模板发布必须人工审核（D40）；签名密钥可以放到外部 KMS；可选：审计日志外发到 SIEM |
| 敏感数据泄露 | 证据中包含凭据或个人信息 | 统一脱敏；证据字段按权限可见；保留期限；导出操作审计 |
| 保密规则在平台内泄露 | 无权查看的用户通过列表、搜索、diff、结果证据、导出或 AI 工具看到保密规则 | 可见性在查询层统一过滤（D26，12.2 节）；公开的 workflow 不能引用保密模板（L5 错误） |
| 校验时执行模板代码 | nuclei 默认信任内置的 PD 证书，签名有效的 javascript 模板在加载时就执行 `init`。Server 校验按需导入的模板时，会在 Server 上执行这段代码 | Server 侧执行器启动时清空默认验签列表，校验时 `init` 只编译、不执行；签名状态单独验证，不编译模板（8.15.4） |
| AI 提示注入 | 导入的 YAML、目标响应、网页中夹带指令，诱导模型生成恶意规则或泄露内容；D57 之后，被诱导的版本还会被自动测试 | 模型的工具不能选目标、发包、保存或发布；自动测试只用用户预先指定的目标和 Agent，走与手工调试相同的范围检查（L1–L4），含 javascript、`unsafe: true`、`intrusive` / `dos` 的版本每次测试前都要用户确认（D57）；AI 的结果只是草稿，必须经过引擎校验、lint、测试和审核策略；AI 检查结果不作为审核条件；不可信内容用数据块隔离；保密内容逐次确认（8.14 节） |

### 12.2 认证与授权

- **认证**：本地账号（argon2id 哈希，可选 TOTP 二次认证），后续扩展 LDAP / OIDC（D13）；会话使用短期 access token + httpOnly 的 refresh cookie；API Token 带作用域和有效期，由用户自己创建，权限不超过本人。
- **授权（RBAC）**：按 D10 的决定，不设租户、不分项目，所有权限都是全局的，只由角色决定。权限模型为「角色 × 资源 × 动作」。系统内置「管理员」「普通用户」两个角色，另外预置「审核员」「只读」两个角色模板（可以修改或删除）；管理员可以在界面上新建自定义角色，不需要改代码。

| 权限 | 管理员 | 普通用户 | 审核员（预置） |
|---|:---:|:---:|:---:|
| 查看规则、产品、任务、结果 | ✓ | ✓ | ✓ |
| 查看保密规则（D26、D36） | ✓ | 只能看自己提交或负责的 | ✓ |
| 编辑草稿、提交变更集（含产品库修改、导入） | ✓ | ✓ | ✓ |
| 调整产品 ↔ POC 关联和关联词（D67） | ✓ | ✓ | ✓ |
| 远端调试、请求测试、联动测试（D65） | ✓ | ✓ | ✓ |
| 查询测绘平台（会消耗配额） | ✓ | ✓ | ✓ |
| 测试测绘目标：授权、在线测试、请求测试、建任务（D56、D61） | ✓ | 需单独授予 | 需单独授予 |
| 使用 AI 助手 | ✓ | ✓ | ✓ |
| 调试高危协议的模板（javascript 在 MVP；code、headless 在阶段 2） | ✓ | 需单独授予 | 需单独授予 |
| 审核变更集 | ✓ | | ✓ |
| 修改规则的保密分级 | ✓ | 只能改自己提交的规则 | 只能改自己提交的规则 |
| 修改规则的负责人 | ✓ | 只能改自己提交或负责的规则 | 只能改自己提交或负责的规则 |
| 手动生成、回滚快照（发布后会自动生成，D25）；gxx 上游同步 | ✓ | | ✓ |
| 创建任务（含指纹联动 POC，D65） | ✓ | ✓（目标必须落在该用户被授予的范围内） | ✓ |
| 结果研判、导出结果 | ✓ | ✓ | ✓ |
| 导出规则：单个下载或打包（只含自己可见的规则；导出保密规则或草稿时记审计，D69） | ✓ | ✓ | ✓ |
| Agent、网络区域、OOB、注册令牌 | ✓ | | |
| 测绘数据源与密钥（D55） | ✓ | | |
| 用户、角色、目标范围、签名密钥、lint 规则、审核策略、AI 模型、系统设置 | ✓ | | |
| 查看审计日志 | ✓ | | |

- 「需单独授予」指管理员把这项权限加到某个用户或自定义角色上。完整的权限点见 [03 功能设计](design/03-功能设计.md) 第 14 节。
- 审核规则：人工审核时，作者不能审核自己的变更集。含 code 模板的变更集（阶段 2）不能自动通过，需要一名作者以外的审核人通过（D40）；含其他高危特征的变更集默认也转人工（D38）。其余满足条件的变更集可以自动通过（8.8 节）。
- 测绘目标（D56）：「测试测绘目标」默认只有管理员有。有这项权限的人勾选候选目标、填写授权依据后，才能对这些目标在线测试或建任务；放行按 `host:port` 逐个生效，有有效期，只能用公网区域、启用了 L4 的 Agent（D59），并且不允许运行 `intrusive` / `dos` 和 `unsafe: true` 的规则（8.16.4 节）。请求测试不受这一条限制，可以对授权的目标发任意报文（D61），所以这项权限只应授予确实需要的人。
- 负责人新建时默认为提交人；提交人、当前负责人和管理员可以修改。把保密规则交给新负责人等于让对方能看到它，所以修改负责人记审计。
- 保密规则的可见性（D26）在查询层统一判断，覆盖规则列表、搜索、版本与 diff、变更集、调试记录、结果证据、导出和 AI 工具。没有「查看保密规则」权限的审核人看不到含保密规则的变更集，也就不能审核它们。保密改为公开要二次确认。
- 目标范围仍然按用户或角色设置（12.5 节 L1 中的「用户 scope」）：管理员为每个用户或角色指定允许扫描的 CIDR / 域名范围。
- 以后如果需要按业务方隔离数据，可以再引入「项目」：给任务、结果、样本等表增加归属字段，并迁移历史数据。

### 12.3 作业信封

```
envelope = {job_id, agent_id, snapshot_id, payload_sha256, scope_digest, not_before, expires_at, nonce}
signature = Ed25519(清单签名密钥, canonical(envelope))
```

Agent 验签后检查：`agent_id` 是否为自己、是否在有效期内、nonce 是否重复（本地缓存最近 24 小时）、负载摘要是否一致。任一项不通过就拒绝执行并告警。

### 12.4 模板执行安全

| 协议 / 特性 | 默认 | 开放条件 |
|---|---|---|
| http、dns、network、ssl、websocket、whois | 开 | — |
| headless | 关 | 阶段 2：Agent 声明已安装 Chromium，且该 Agent 被授权；并发和内存单独限额 |
| javascript | 关 | MVP 开放（D27）：Agent 被授权；Agent 已启用 L4 并自检通过（D21；Windows 上做不到 L4 时的例外见 12.5 节，D41）；模板必须有有效签名（PD 或平台签名），调试草稿用调试签名密钥临时签名（8.12 节）。它能向任意地址建立连接，所以 L4 是开放的前提 |
| code | 关 | Agent 被授权（建议放在专用容器 Agent 上）；模板必须有有效签名（官方模板为 PD 签名，自研或修改过的由平台签名）；发布必须人工审核，一名审核人（D40）；必须启用 L4（D21；D41 的 Windows 例外不适用于 code，D46）。阶段 2 开放 |
| file | 不开放 | 读取的是 Agent 本机文件，与目标无关 |
| DAST（`dast/` 目录） | 不开放 | 不做 DAST（1.4 节）；其中 194 个是 headless 模板 |
| self-contained | 不开放（D22：只管理、不执行） | 请求不使用输入的目标：923 个是 code 协议（审计 Agent 本机或云账号），其余主要是访问第三方公网服务的 OSINT、token 验证模板 |
| gxx raw / 反连 / sleep | 关 | `RulePolicy` 按区域放开（反连按 D9 禁用） |

官方库 v10.5.3 按上表归类（每个模板只计一次）：普通协议 11,699 个，可以直接执行；需授权的 216 个（code 38、javascript 149、headless 29）；self-contained 1,870 个；不开放的 699 个（file 448、DAST 251）。详见 [03 功能设计](design/03-功能设计.md) 3.4 节。

### 12.5 目标范围（scope）的四层强制

| 层 | 位置 | 机制 | 强度 |
|---|---|---|---|
| L1 | Server | 任务和调试的目标必须落在「区域 scope ∩ 用户 scope」内，否则拒绝；测绘目标另有一条：命中发起人名下未过期的测绘授权（`recon_grant`）时放行，只对授权列出的 `host:port` 生效（D56，8.16.4 节） | 强（入口） |
| L2 | Agent | 收到作业后再校验一次，丢弃范围外的目标并上报 | 强（防 Server 侧缺陷） |
| L3 | 引擎 | gxx：`NetworkPolicy.Dial` 按**解析后的 IP** 校验，`Redirect` 阻止跳出范围，覆盖 HTTP/TCP/UDP/图标/附属资源/JARM 全部出站。nuclei：输入预过滤，加上按 ExecutionId 隔离的拒绝列表（固定拒绝云元数据地址 `169.254.169.254` 和管理网段）。nuclei 的跳转、OOB、javascript 协议**无法在引擎层做白名单** | gxx 强 / nuclei 部分 |
| L4 | 操作系统 | 执行器子进程的出站白名单。公网区域的 Agent、被授权 javascript 或 code 的 Agent 必须启用（D21），要求见下方；Windows 的例外见 D41 | 强（兜底） |

**L4 出站控制**（D21）：

- **强制对象**：公网区域的 Agent；被授权 javascript 或 code 的 Agent。其余 Agent 可选。Windows 的例外见下方（D41）。
- **作用范围**：只限制执行器子进程。Agent 主进程不受限，因为它要连接 Server。
- **白名单**：区域范围中的 CIDR；区域范围中的域名解析出的 IP（Agent 按 DNS 的 TTL 刷新，最短 60 秒）；区域的 OOB 服务器；Agent 使用的 DNS 服务器；配置的代理。由 Server 按区域生成，经 `Welcome` / `UpdateConfig` 下发，带版本号。
- **测绘目标的临时条目**（D56）：授权生效时，Server 把这些目标的 IP 作为带到期时间的临时条目追加到该区域的白名单并下发；到期或撤销后自动移除，Agent 侧也按 grant 做 L2 校验。Agent 重连或新上线时，`Welcome` 带上当前有效的临时条目和授权条目。临时条目与常规白名单分开展示，便于核对。做不到 L4 的 Windows Agent（D41）收不到这类条目，也不接受测绘目标（D59）。
- **实现**：Linux 上执行器以独立 UID 运行，用 nftables / iptables 的 owner 匹配放行白名单、拒绝其他出站；或者运行在有出站网络策略的容器里。Windows 上用按程序路径的出站防火墙规则，V8 验证，是 MVP 的前置条件。平台提供安装脚本，Agent 以管理员权限安装时写入规则。
- **自检**：Agent 启动时、白名单更新后，以及每小时一次，由执行器向白名单外的探测地址发起连接，连接必须失败。探测地址默认是 Server 的接入地址：Agent 主进程能连通，执行器不应能连通。Server 地址落在区域范围内，或者使用模式 B 时，改用管理员配置的探测地址。结果随心跳上报，显示在节点页。
- **门禁**：需要 L4 的 Agent 在自检通过之前，不派发作业、不接受调试，也不能被授权 javascript / code（授权页显示原因）。自检失败时立即停止派发并告警。D41 例外的 Windows Agent 不受这条门禁约束。
- **Windows 例外**（D41）：如果 V8 实测 Windows 上做不到 L4，Windows Agent 上报 L4 状态为「不支持」。这样的 Agent 可以加入公网区域、被授权 javascript，不做自检。节点页、授权页和调试时的 Agent 选择框中标「无 L4」；授权 javascript 时提示风险并要求确认，授权记审计（带「无 L4」标记）。code（阶段 2）不适用这个例外，仍然必须启用 L4（D46）。V8 实测通过时，Windows Agent 与 Linux 一样必须启用。
- **局限**：按 IP 放行，同一 IP 上的其他站点也能访问；域名解析结果变化有时间窗口；OOB 服务器和 DNS 服务器必须放行，经它们外带数据无法靠 L4 阻断。

### 12.6 数据保护

- 密钥类数据（OOB 令牌、代理凭据、签名私钥、AI 模型的 API 密钥）用主密钥做 AES-GCM 加密后存储；主密钥来自环境变量或外部 KMS，不落库。
- 证据统一脱敏（默认键与 nuclei 官方一致：Authorization、Proxy-Authorization、Cookie、Set-Cookie、X-Api-Key，可扩展），按角色控制请求/响应字段的可见性。
- 链路全程 TLS；数据库和对象存储的静态加密依赖磁盘或存储层。

### 12.7 审计

审计范围：登录、所有写操作、IDE 调试（含目标与规则摘要）、任务创建与取消、结果导出、密钥操作、Agent 注册与吊销、自动审核通过（含条件记录）、保密分级与负责人修改、调试的反例标记、审核时移出成员、快照自动生成的暂停与恢复、模板签名密钥的轮换与重签、AI 请求与保密内容发送、AI 自动测试前对高危内容的确认（D57）、测绘查询与测绘目标的授权、撤销和借道查询（D56），以及测绘目标上的请求测试（带授权 ID 和完整 URL，Raw 模式记请求行，D61），产品 ↔ POC 关联和关联词的人工调整（D67），导出保密规则或草稿（D69）。联动任务和联动测试分别按任务和调试记审计（D65）。审计日志只追加；外发到 SIEM（syslog 或 webhook）为可选项。完整的审计事件见 [03 功能设计](design/03-功能设计.md) 第 16 节。

---

## 13. 可观测性与运维

| 方面 | 设计 |
|---|---|
| 指标 | Server：API 延迟、作业各状态数量、队列积压、在线 Agent 数、结果入库速率、PG/Redis 健康。Agent：CPU/内存、在途作业、每秒请求数、按类型统计的错误、引擎重启次数。AI：请求数、token 用量、缓存命中、拒答次数。均为 Prometheus 格式（可选） |
| 日志 | slog JSON；Agent 日志默认留在本地，排障时由 Server 下发「拉取日志」指令按时间段回传（节省带宽） |
| 追踪 | 可选 OpenTelemetry：任务 → 作业 → Agent 执行 |
| 告警 | Agent 离线、队列积压、OOB 不健康、证书即将到期、测绘数据源连不通或配额将尽（D55）、快照生成或同步失败、快照自动生成已暂停（回滚后，D51）、回归失败、磁盘暂存将满、L4 自检失败、AI 模型服务不可用 |
| 备份 | PG 物理备份 + WAL 归档；密钥另外加密备份；Redis 不需要备份 |
| 升级 | Server 先执行迁移（goose），协议兼容上一个版本；Agent 自升级在阶段 2，按区域滚动升级，可选先升金丝雀 |
| 健康检查 | `/healthz`（存活）、`/readyz`（PG、Redis 均可用） |

---

## 14. 工程结构与技术栈

### 14.1 仓库结构（monorepo，多个 Go module）

```
nuclei-manager/
├── go.work                    # 只包含 proto、shared、server、agent、relay；不包含 runners/*（原因见下）
├── proto/                     # module：AgentService、Runner 协议（buf 生成 Go 与 TS 代码）
├── shared/                    # module：快照清单、签名、scope 匹配器、Engine 接口、通用模型（不依赖任何引擎 SDK）
├── server/                    # module：rf-server
├── agent/                     # module：rf-agent（连接、调度、缓存、守卫、暂存、升级）
├── runners/
│   ├── nuclei/                # module：rf-runner-nuclei（独立 go.mod，只依赖 nuclei SDK + proto/shared）
│   └── gxx/                   # module：rf-runner-gxx（独立 go.mod，只依赖 gxx SDK + proto/shared）
├── relay/                     # module：rf-relay（模式 C，按需）
├── web/                       # Vue 3 + Ant Design Vue + Monaco
├── deploy/                    # docker-compose、Helm、systemd、Windows 服务、离线打包脚本
└── docs/
```

**模块边界的规则**（直接源于 2.5 节的实测结论）：

- **go.work 不能同时包含两个执行器模块**。工作区模式下，Go 会对工作区内所有模块的依赖统一做一次 MVS，两个 SDK 的冲突会原样重现。执行器的 go.mod 用 `replace ../../proto`、`replace ../../shared` 引用本地模块，构建时设置 `GOWORK=off`。
- **server 和 agent 不 import 任何执行器模块**，只通过 proto 中定义的 Runner 协议与执行器通信。
- **proto 和 shared 保持依赖精简**（只有 protobuf/grpc 和标准库级别的依赖）。它们的依赖会参与每个执行器的 MVS，依赖越少，抬高 SDK 依赖版本的风险越小。
- CI 为每个执行器单独执行 `go build`、`go test`，并检查执行器的 go.sum 中 SDK 关键依赖的版本是否与上游发布时一致（例如 nuclei 执行器中 tlsx、zcrypto、rawhttp 的版本）。
### 14.2 技术栈清单

| 层 | 选型 | 版本 |
|---|---|---|
| 语言 | Go | 1.27.x（本机已验证 go1.27.4） |
| 漏洞引擎 | nuclei SDK | v3.11.1 |
| 指纹引擎 | gxx SDK | v1.8.3 |
| 数据库 | PostgreSQL | 16 及以上（需要 `pg_trgm` 扩展） |
| 缓存/队列 | Redis | 7.2 及以上（也可以用兼容的 Valkey） |
| 对象存储（可选） | MinIO / S3 | — |
| OOB | interactsh-server | v1.4.1 |
| 前端 | Vue / Ant Design Vue / Monaco / monaco-yaml / Pinia / Vue Router / Vite / TypeScript | 3.5.x / 4.2.6 / 0.57.x / 5.5.x / — |
| 后端库 | Gin、GORM（pgx v5 驱动）、go-redis v9、grpc-go、yamux、asynq、goose、koanf、swaggo、bbolt（Agent） | 以实现时的最新稳定版为准 |
| AI 模型接入 | Anthropic 官方 Go SDK `github.com/anthropics/anthropic-sdk-go/v2`；两种 OpenAI 协议用 OpenAI 官方 Go SDK 或直接 HTTP 实现（实现时按官方文档核对） | 以实现时的最新稳定版为准 |

### 14.3 构建与交付

- **Agent**：目标是 `CGO_ENABLED=0` 静态编译，覆盖 linux/windows × amd64/arm64（D16；待 PoC 确认 nuclei 全部依赖可以纯 Go 编译）；headless 能力需要另外安装 Chromium，单独提供带浏览器的镜像。
- **Server**：前端构建产物用 `go:embed` 嵌入，单二进制即可提供 Web 服务；也可以交给 nginx 托管。
- **离线包**：镜像 tar、二进制、迁移脚本、初始规则包（gxx 内置库；nuclei 模板按需导入，D29）、Agent 安装包、校验和文件及其签名。

### 14.4 测试策略

| 层 | 内容 |
|---|---|
| 单元测试 | 业务逻辑、scope 匹配器、清单与签名、状态机 |
| 集成测试 | testcontainers 启动 PG 与 Redis；引擎适配器的契约测试，用本地 httptest 靶标（与 nuclei、gxx 自身测试的做法一致） |
| 端到端 | docker-compose 启动 Server、模式 A 和模式 B 的 Agent、本地漏洞靶场，覆盖远端调试、批量任务、快照同步、断线续传 |
| 引擎升级回归 | 新版 SDK 先跑全量样本，与基线对比 |
| 压测 | 结果入库吞吐、调度吞吐、单个 Agent 的扫描吞吐 |
| 测试样例 | [05 nuclei 测试样例](design/05-nuclei测试样例.md) 中的模板作为导入、校验、签名、调试和自动审核的回归集 |
| 语法检查与着色 | 语法检查器和位置映射对两个规则库全量运行（V14）；每条 SX 规则都有正例和反例；Monarch 语法和语义着色用「输入片段 → 期望的 token 序列」的单元测试固定，覆盖 8.15.5 表中的每个问题 |
| AI 助手 | 用录制的模型响应回放测试工具循环、拒答、超时、断线中断和结构化输出解析，不调用真实模型；另设少量真实调用的冒烟测试 |

---

## 15. 性能与容量

> 以下为初始建议，PoC 阶段压测（V10）后修正。

| 项 | 建议 |
|---|---|
| gxx 默认并发 | URL 并发 5、规则并发 200（上限 5000）。内置规则大多只匹配入口页，每个目标只有少量请求。资源受限时可以从 gxx 文档给出的「URL 2、规则 32、缓存 16 MiB」起步 |
| nuclei 并发 | 每个任务显式设置 `WithConcurrency`、`WithGlobalRateLimitCtx`，不依赖默认值。请求量约为「目标数 × 所选模板的请求数之和」 |
| 即时调用 | IDE 调试和请求测试走独立的并发槽（默认每个 Agent 2 个），不在批量作业后面排队 |
| 调试批次 | 一个批次一个调试执行器进程，nuclei 每个目标一个引擎实例（5.4 节）；2 个调试槽 × 批内并发 10，一台 Agent 最多同时运行 20 个引擎实例，Agent 规格按 V10 实测再定 |
| 结果入库 | Agent 端每批 500 条或每 2 秒上报一次；Server 端用 `COPY`（经 GORM 底层的 pgx 连接）或 `CreateInBatches` 批量写入；热分区上只保留必要索引 |
| 证据存储估算 | 每日命中数 × 平均证据大小（库内截断后，单条请求加响应不超过 128 KiB）× 保留天数 |
| Agent 规格（初始） | 以指纹为主：2C4G；nuclei 全量扫描：4C8G；开启 headless 时，每个浏览器并发再加约 1–2 GB |
| Server 规格（初始） | 单机：4C8G（PG、Redis 同机）可支撑数十个 Agent；规模更大时先把 PG 拆到独立主机，多副本不排期（6.5 节） |

---

## 16. 实施路线图

### 16.1 阶段划分

| 阶段 | 目标 | 主要内容 | 退出标准 |
|---|---|---|---|
| **阶段 0：PoC 验证** | 落实设计中「待 PoC 验证」的假设，确认第一批决策 | V1–V15（16.2 节）；搭出最小链路：Server ↔ Agent（模式 A）↔ 两个执行器 | V1–V9、V11–V15 通过，或已有确认可行的退路；第一批决策（18.1 节，含 D18、D19）已定 |
| **阶段 1：MVP** | 打通「编写（含 AI 一键生成并自动测试到命中）→ 在线调试（目标可从测绘平台取）→ 自动或人工审核 → 发布 → 批量扫描 → 结果」闭环，并能在不出网的环境交付 | 见 16.3 节 | 在一套不出网的 Server 环境中，一条指纹规则和一条 POC 能走完整个闭环；AI 生成的规则能自动测试到命中；离线安装包可用 |
| **阶段 2：完善** | 覆盖其余网络场景，建成规则质量体系 | 样本回归（L6）、录制回放与 RuleAssessments 回灌（8.11 节）；三方合并界面（并发编辑、gxx fork 同步）；Git 只读镜像（D18 ①）；gxx 上游自动同步与借道 Agent；OOB 健康检查；code、headless 授权；AI 批量检查、变更集说明（D34；调试结果分析已按 D57 提前到 MVP）；模式 C（按实际网络需要；模式 D 已取消，D58）；对象存储（D5）；LDAP/OIDC（D13）；Agent 自升级；测绘数据源扩展与配额看板、从测绘平台找样本（SM-07）；结果 Webhook 推送（D14） | 各网络场景在端到端环境中验证通过；回归覆盖全部已发布规则 |
| **阶段 3：增强** | 提升规则研发效率和平台规模 | 多版本 nuclei 执行器 A/B 对比；Matcher 离线复算；报表与规则覆盖度分析 | 按需求优先级逐项交付 |

### 16.2 PoC 验证项

| # | 验证内容 | 关联 | 不通过时的退路 |
|---|---|---|---|
| V1 | 进程模型（P2）：执行器的启动、池化、崩溃后拉起、并发作业；Server 端调用同一套执行器完成校验和签名；`go:embed` 内嵌执行器、首次启动释放的单文件分发 | D1、5.1 | 执行器通信从 stdio 改为本地 socket，或直接采用 hashicorp/go-plugin |
| V2 | nuclei 的快照布局与附属文件沙箱。源码已确认：workflow 路径解析和附属文件沙箱依赖全局模板目录和工作目录；附属文件不能是硬链接（N2）。PoC 实测：① `SetTemplatesDir(快照根目录)` 后，279 个引用 helpers 的模板和 207 个 workflow 全部能加载；② 硬链接的附属文件确实被拒绝；③ Windows 上行为相同 | N2、5.4、5.6 | 实现自定义 Catalog，或把快照目录完全按官方模板库的布局复制 |
| V3 | 自定义 Writer + `StoreResponse` 采集逐请求报文，并解析成 IDE「请求记录」面板需要的结构；确认报文足以构造录制回放样本（8.11 节）。v1.2 增加：同一个调试执行器进程中多个引擎实例并发运行时，各实例的请求记录不串、实例级限速各自生效；`PerHostRateLimit` 经 `WithOptions` 设置后对 HTTP 按主机限速 | 2.2.2、第 9 章、8.11 | 降级为只展示 `ResultEvent` 中的 Request/Response（需开启 MatcherStatus 才能覆盖未命中）；nuclei 规则只用在线样本 |
| V4 | code / javascript 模板签名：平台用 `SignTemplate` 签名自研或修改过的这两类模板（修改过的官方模板先去掉原签名行）；Agent 注入平台证书后，平台签名和 PD 签名的模板都能加载，未签名或签名无效的被跳过 | D7、N6 | 只允许使用官方原版（PD 签名）的 code / javascript 模板 |
| V5 | 不出网环境：nuclei 初始化时的版本检查请求能快速失败，不拖慢启动；`DisableUpdateCheck` 下没有其他外连（抓包确认） | N1、N3 | DNS 黑洞 + 启动预热；必要时在执行器层面做网络隔离 |
| V6 | 通信：模式 A、B 下 mTLS + yamux + gRPC 全链路打通；经 HTTP CONNECT 代理、WSS 封装、企业 TLS 解密代理时，内层 mTLS 仍然端到端。v1.1 增加：经代理和 NAT 空闲 10 分钟后连接仍在；拔网线后两侧在 40 秒内发现并重连；100 个目标的调试同时进行时，心跳和取消的时延不受影响；4.5 节的时延目标 | D2、D3、4.2 | 调整封装层 |
| V7 | gxx：`DebugRule` + `ScanObserver` 采集证据并流式回传；`NetworkPolicy` 能拦截范围外的目标和跳转（按 DNS 解析后的 IP 判断） | 2.3、12.5 | — |
| V8 | nuclei 的范围控制：输入预过滤 + 按执行隔离的拒绝列表，对跳转和解析后的 IP 是否生效；确认哪些出站只能靠 L4 兜底。L4 实测（MVP 前置，D21）：Linux 独立 UID + nftables owner 匹配、Windows 按程序路径的出站防火墙规则，都能拦住白名单外的连接，自检能发现规则失效 | 12.5、D21 | Windows 上做不到时按 D41 处理：Windows Agent 不启用 L4 也可以放在公网区域、授权 javascript，节点页标「无 L4」，授权记审计；code 仍然必须启用 L4（D46） |
| V9 | 自建 interactsh-server：按区域下发配置；内网 DNS 委派的最小可行配置；没有 OOB 时「无法验证」标记正确 | 第 11 章 | 只支持 HTTP 回连的模板子集 |
| V10 | 压测：单 Agent 扫描吞吐、结果入库吞吐、调度吞吐、IDE 调试延迟 | 第 15 章 | 调整并发参数、批量大小、分区策略 |
| V11 | YAML 往返保真：对官方库 14,484 个模板和 gxx 内置库 2,348 条规则做三项测试。① 用 `yaml` 包的 CST 解析后不做修改直接输出，必须逐字节一致。② 对每个文件抽取若干标量做表单式修改，确认只有目标节点的字节变化、语义树只有目标路径变化。③ 修改后的文件能被对应的执行器加载。同时核对编辑器（`yaml` 包）与两个引擎对重复键、隐式类型的判断差异，作为 YC02、YC04 的依据 | 8.6、8.7 | 表单只用于新建规则；已有文件只能在文本视图中编辑 |
| V12 | 调试签名隔离：① 调试执行器注入调试证书后，能加载用调试密钥签名的 code / javascript 草稿；② 批量执行器不注入调试证书，会跳过这些模板；③ Server 侧 nuclei 执行器能用调试密钥签名 | D7、8.12、E14 | 只允许调试已发布、已签名的 code / javascript 模板 |
| V13 | AI 助手：三种协议在目标模型服务上的流式输出、工具调用和结构化输出；Claude 的拒答回退与联网工具；内网兼容服务对工具调用和 JSON Schema 的支持程度；用 05 测试样例的漏洞描述生成模板，统计校验一次通过的比例、平均修复轮数，以及**各类请求的拒答率**（按漏洞类型分组：命令执行 / 文件上传 / 反序列化 / 注入 / 版本识别，用来确定哪些场景需要换模型或改提示，8.14.2）；给了测试目标时，统计自动测试循环到命中的次数和耗时（D57） | 8.14、D32、D57 | 不支持工具调用的服务只用于 AI 检查；不支持结构化输出的改为提示约束加平台校验 |
| V14 | 语法检查与位置映射（8.15 节）：① 对官方库 14,484 个模板和 gxx 内置库 2,348 条规则运行语法检查器，统计引擎能加载、检查器却报错的规则，逐条确认不是误报；② 自实现的标量解码与 YAML 库的解析结果逐字一致，覆盖全部写法（8.15.3 的统计）；③ 清空默认验签列表后，带 PD 签名的 javascript 模板的 `init` 在校验时不执行（用一个会写文件的 `init` 测试）；④ nuclei 内置变量清单完整 | 8.15 | 有误报的检查降为警告；位置映射不可靠的写法只标到整个字段；③ 不通过时，Server 侧不编译 javascript 模板，只做 YAML 层检查 |
| V15 | 测绘平台接入（8.16 节，D55）：① 七个适配器（fofa、hunter、quake、zoomeye 国内站与国际站、shodan、censys，D68）的密钥形式、查询接口、分页、配额返回字段和错误码，按 uncover v1.2.1 的实现核对，zoomeye 国内站按它的官方文档核对；② 官方模板自带的测绘语句能否原样提交（各平台语法不同，统计能直接用的比例；`censys-query` 是旧版语法，确认新平台接口能否接受）；③ 候选目标的规范化结果能否直接作为调试目标（host / IP / 端口 / 协议齐全）；④ 临时放行在 L1、L2、L4 三层都生效，到期自动失效（D56）；⑤ Server 不出网时借道 Agent 的查询链路 | 8.16、D55、D56、D68 | 只接入能跑通的数据源；语句不通用时要求用户手写；借道链路不通时测绘只在 Server 出网的部署中可用 |

### 16.3 MVP 范围

| 模块 | 包含 | 不包含（后续阶段） |
|---|---|---|
| 账号与权限 | 本地账号；角色（内置管理员、普通用户，支持自定义角色）；按用户或角色设置目标范围；API Token；审计 | LDAP / OIDC |
| 规则库 | 原文按字节保存；分层校验 L0–L5（含 lint 目录和库级检查）与统一诊断；文本 / 结构 / 风险三种 diff；变更集（含 gxx 产品声明的原子修改）；引用关系与影响分析；嵌入语法检查（SX 组，8.15 节）；保存冲突检测（`base_sha256`）；导入（引擎识别、nuclei 按需导入与依赖闭包、危害等级和旧写法的 v1 / v2 修正）与导出（单个下载与按引擎全量导出，D69；`checksums.txt`、`.gitattributes`）；危害等级四级（NL15、NL16）；保密分级与可见性过滤；审核策略与自动审核，人工审核时可以移出成员（D52）；弃用与恢复（D49）；原文全文检索（D54）；javascript 模板的发布签名；快照清单签名（发布后自动生成，回滚后暂停，D51）；编写规范检查 NS01–NS13（D64）；产品 ↔ POC 关联与关联词（D66、D67） | 样本回归（L6）与录制回放、规则质量评分、三方合并界面、Git 只读镜像 |
| 测试工作台 | 语法着色与编辑中的语法检查（8.15 节）；POC 编辑器（Monaco + JSON Schema + 远端调试 + 请求记录）；指纹编辑器（移植 GXX IDE：表单 ↔ YAML、子规则证据、请求记录、CEL 调试）；请求测试；AI 助手入口（9.6 节）；测绘取目标与多目标在线测试（8.16 节，D55、D56）；联动测试（D65） | Matcher 离线复算、多版本对比 |
| 任务 | 目标手工导入，或使用已授权的测绘目标（D55、D56）；指纹扫描、POC 扫描（按标签 / 危害等级 / 产品 / ID 选模板）、指纹联动 POC（D65）、预估请求量确认、进度、取消 | 定时任务 |
| Agent | 注册；模式 A 和 B（D3；双向实时长连接，D58）；快照差量同步；两个执行器；范围控制 L1–L3；结果暂存与补传；区域 OOB 配置；javascript 授权与调试签名（D27）；L4 出站控制与自检（公网与 javascript Agent，D21；Windows 例外，D41） | code、headless 授权；OOB 健康检查、自升级、模式 C（模式 D 已取消，D58） |
| 测绘目标 | 六个数据源（fofa、hunter、quake、zoomeye 国内站与国际站、shodan、censys，2.6 节，D68）；按模板自带语句或手写语句查询；候选列表；授权与临时放行（D56）；多目标在线测试；批量任务取目标；Server 不出网时借道 Agent 查询 | 扩展数据源、配额看板、从测绘平台找样本（SM-07） |
| 结果 | 列表、筛选、证据查看、误报标记、导出 | 漏洞生命周期 |
| 上游同步 | gxx 内置库：首次导入基线（D24）、离线包、Server 出网时在线拉取；nuclei 模板按需导入（D29） | 借道 Agent 做 gxx 同步、自动发布（借道查询测绘在 MVP，8.16.5 节） |
| AI 助手 | 三种协议接入（D32）；一键生成 POC / 指纹、生成后自动在线测试并修正到命中（D57）、调试结果分析、AI 检查、诊断修复；默认联网；保密内容逐次确认与审计（D33）；使用记录（不设配额和单次上限，D42、D45、D47）；断线 10 分钟未重连即中断（D48） | 批量检查、变更集说明（D34） |
| 交付 | docker-compose 单机部署；离线安装包；Agent 安装包（操作系统按 D16） | Helm；高可用不排期 |

---

## 17. 风险清单

| # | 风险 | 可能性 | 影响 | 对策 | 关联 |
|---|---|:---:|:---:|---|---|
| R1 | nuclei 与 gxx 依赖冲突；升级任一 SDK 都可能带来编译错误，或者更隐蔽的行为差异 | **已发生** | 高 | P2 执行器隔离；执行器独立 go.mod、不进同一个 go.work；CI 检查关键依赖版本；升级前跑回归 | 2.5、D1、14.1 |
| R2 | SDK 的 API 出现不兼容变更（nuclei README 明确提示 API 仍会变化；gxx 也在持续迭代） | 高 | 中 | SDK 调用全部收敛在执行器适配层；锁定版本；升级先跑回归 | N7 |
| R3 | nuclei SDK 有进程级全局状态和隐式外连：全局配置、读写 `~/.config/nuclei`、初始化时访问 `api.pdtm.sh` | 高 | 中 | 执行器进程使用独立的 HOME / XDG 目录；一个执行器进程只绑定一个快照，附属文件复制而不是硬链接（N2）；不出网环境做 DNS 黑洞；启动预热；V2、V5 实测确认 | N1、N2、N3 |
| R4 | 恶意或有缺陷的模板危害 Agent 主机或扫描目标 | 中 | 高 | 快照清单签名、code / javascript 模板签名、协议门禁、lint、含高危特征的变更集默认人工审核（D38）、L4 出站控制 | 第 12 章、D7、D8 |
| R5 | 扫描越出授权范围（nuclei 在引擎层无法约束跳转、OOB、javascript 协议的全部出站） | 中 | 高 | 四层范围控制；公网与 javascript / code Agent 强制 L4（D21）；授权依据（默认必填）并审计 | 12.5、D21 |
| R6 | 内网 OOB 不可用，依赖反连的 POC 出现假阴性 | 高 | 中 | 每个区域自建 interactsh-server 并做 DNS 委派；没有 OOB 时标记「无法验证」而不是「未命中」 | 第 11 章 |
| R7 | ant-design-vue 4.2.6 发布于 2024-11-11，此后两年 npm 上没有新版本，存在上游停止维护的风险（对后续 Vue 版本的兼容、安全修复） | 中 | 中 | 锁定版本；业务代码通过一层薄封装使用 antdv，减少直接耦合；Monaco 等核心交互不依赖 antdv；将来如需更换，再评估当时仍在维护的 Vue 3 组件库。技术栈按你的指定执行，因此不单列为决策项 | 2.1、9.5 |
| R8 | 企业网络环境复杂：只放行 HTTP(S)、强制走代理，TLS 解密代理会破坏直接建立的 mTLS | 中 | 中 | 支持 HTTP CONNECT / SOCKS5；WSS 封装（代理只能解密外层 TLS，内层 mTLS 仍然端到端）；模式 C 兜底（模式 D 已取消，D58） | 4.2、V6 |
| R9 | 规则快照体积大（导入的模板可能带 helpers 字典），弱网或大量 Agent 同时同步时带宽紧张 | 中 | 低 | 内容寻址差量同步、压缩、断点续传 | 5.6 |
| R10 | 结果和证据数据膨胀 | 中 | 中 | 库内截断、对象存储（D5）、按月分区、保留期 | 第 7 章 |
| R11 | 平台 CA 或签名私钥泄露；证书过期导致 Agent 集体掉线 | 低 | 高 | 加密存储、可接 KMS、到期告警、自动续期、定期做轮换演练 | 8.12、12.6 |
| R12 | gxx 自身的限制：Ceye 查询地址写死（X1）；同一产品的声明在全库必须一致，否则加载失败（X2） | 中 | 低 | D9；保存规则时做全库一致性检查 | 2.3.2 |
| R13 | 合规风险：越权扫描；证据中含敏感数据 | 低 | 高 | 超出范围一律拒绝；授权依据（默认必填）；统一脱敏；审计（外发可选） | 第 12 章 |
| R14 | 测绘平台的数据可能过期或不准（资产已下线、端口已关闭、归属错误）；API 配额有限 | 中 | 低 | 测绘结果只作候选目标，不进资产台账；候选列表标出查询时间；单次查询设上限并记录配额；测试结论区分「未命中」和「连不上」 | D17、D55 |
| R21 | 测绘目标是第三方公网主机：授权依据填得不实，或临时放行范围过大，会造成越权测试；请求测试对测绘目标不限报文（D61），有权限的人可以向第三方主机发出有副作用的请求；Server 不出网时借道 Agent 发查询，该 Agent 能看到测绘平台的凭据 | 低 | 高 | 「测试测绘目标」单独授权，默认只有管理员有；放行按 `host:port` 逐个生效、有有效期、只用公网 Agent；禁止 `intrusive` / `dos` 和 `unsafe: true`；单独限速；授权依据必填、凭据保留 3 年、全程审计（D56，8.16.4 节）。请求测试的审计带授权 ID 和完整 URL（D61）。借道只发给管理员标记为「可借道」的 Agent，调用用完即弃并记审计（8.16.5 节） | D56、8.16、12.5 |
| R15 | 表单最小修改在某些 YAML 写法上改动了无关字节，导致签名或样本记录意外失效 | 中 | 中 | V11 全库测试；每次表单编辑后比对语义树和字节范围，不符合就退回 diff 确认；保存前展示「仅格式变化」等标记 | 8.6、V11 |
| R16 | 引擎升级改变规则语义（例如 gxx 1.8.1 改了 `request.headers` 键的大小写处理），同一条规则在新旧版本上结果不同 | 中 | 中 | 诊断和样本结果绑定引擎版本；升级前用新执行器对全库重跑 L1–L5 并做 A/B 回归；差异清零或逐条确认后再放量 | 8.9、8.11 |
| R17 | 自动审核放行了有缺陷或恶意的规则（测试只证明「能命中」，不证明「不误报、无害」） | 中 | 中 | 条件只认引擎校验、lint 和绑定当前内容的测试；含高危特征的变更集默认转人工（D38），code 模板必须人工审核（D40）；可打开反例测试和其余风险项；自动通过的条件留档并审计；可随时切回全部人工 | 8.8、D28 |
| R18 | AI 生成的规则质量不稳定；模型拒答（`cyber` 分类器）；外部模型服务不可用或数据外发 | 中 | 中 | AI 结果只是草稿，必须经过校验、测试和审核；Claude 拒答回退；可切换模型或改用内网模型；保密内容逐次确认；不设配额和单次上限（D42、D45、D47），费用只能按使用记录事后统计，面板显示每次请求的用量，用户可以随时取消；无人值守的请求在断线 10 分钟后中断（D48）；自动测试只看命中（D62），被放宽的匹配条件由弱匹配器警告和人工审核拦住（D37） | 8.14、D32、D33、D45 |
| R19 | 取消区域信任等级后，被攻破的公网 Agent 能读到保密 POC。D41 允许 Windows 在做不到 L4 时不启用，这类公网 Windows Agent 被攻破后，数据外发不受 L4 限制 | 低（无 L4 的公网 Windows Agent：中） | 高 | L4 强制（D41 例外除外）、快照目录权限、证书吊销；敏感 POC 只选内网 Agent 测试，或只选有 L4 的 Agent；无 L4 的 Agent 在选择框中标出 | 12.1、12.5、D23、D41 |
| R20 | 语法检查器与引擎不一致：检查器报错而引擎能正常运行（误报），或者放过了引擎运行时才失败的问题（漏报）；位置映射算错，诊断标错位置 | 中 | 中 | 检查器调用引擎使用的同一个库和版本；引擎升级时全库重跑（8.9 节）；V14 全量核对；不确定的检查只给警告或提示 | 8.15、V14 |
| R22 | 产品 ↔ POC 模糊关联不准：把不相关的 POC 关联进来，联动时多发请求，甚至在目标上跑了不该跑的 POC；或者漏掉该关联的 POC，联动时漏测。D64 不额外规定匹配条件，联动时一个产品的 POC 全部会跑，弱匹配器的误报也随之放大 | 中 | 中 | 通用词不能单独关联；每条关联都标出依据，可以人工排除或补充（D67）；`intrusive` / `dos` 默认不跑，测绘目标始终不跑；单个目标的联动 POC 有上限；弱匹配器由 NL06 警告、转人工审核拦；覆盖度统计列出没有关联 POC 的产品 | 第 10 章、D64–D67 |

---

## 18. 待决策事项

> 共 70 项，每项都给出了选项和推荐（标 ✅ 的为推荐），已全部确认。
>
> **进展（2026-12-05）**：最初的 17 项已全部确认，结果记在「你的选择」列，相关章节已同步修改。与推荐不同的有 4 项：D7、D10、D11、D17。
>
> **v0.4 新增**：重写第 8 章时新增 D18、D19（18.5 节）。两项都影响存储模型，属于第一批（进入 PoC 前确定）。**已于 2026-12-05 确认，均采用推荐方案。**
>
> **v0.5 新增**：设计核对时新增 D20、D21、D22（18.6 节），已于 2026-12-06 确认。依据见 [04 设计核对报告](design/04-设计核对报告.md)。
>
> **v0.6 新增**：D23–D34（18.7 节），已于 2026-12-06 确认。其中 D23、D24、D26、D28、D32 是你在选项之外给出的定义或细化，D21、D31、D33 与推荐不同。
>
> **v0.7 新增**：D35–D42（18.8 节），已于 2026-12-06 确认。D35–D37 采用推荐，D38–D41 与推荐不同；D42 中你取消了 AI 配额，并补充了语法检查与高亮的要求（8.15 节）。
>
> **v0.8 新增**：D43–D48（18.9 节），已于 2026-12-06 确认。D45 与推荐不同（去掉 AI 单次请求上限），其余采用推荐。
>
> **v0.9 新增**：D49–D54（18.10 节），已于 2026-12-06 确认，全部采用推荐。它们来自第四轮细节核对（[04 设计核对报告](design/04-设计核对报告.md) 第 14 节）。

### 18.1 汇总

| 编号 | 事项 | 选项 | 推荐 | 批次 | 你的选择 |
|---|---|---|:---:|:---:|:---:|
| D1 | Agent 进程模型 | ① P1 单进程内嵌 ② P2 主进程 + 执行器子进程 ③ P3 指纹 / POC 两种 Agent | ② | 一 | **② 已确认** |
| D2 | Agent 通信协议 | ① mTLS + yamux + gRPC（可选 WSS 封装）② 标准 gRPC（HTTP/2）③ WebSocket + 自定义 JSON ④ HTTP 轮询 | ① | 一 | **① 已确认** |
| D3 | 首期连接模式 | ① 仅 A ② A + B ③ A + B + C ④ A + B + C + D | ② | 一 | **② 已确认**；D58 取消模式 D，只保留 A、B（MVP）和 C（按需） |
| D7 | 模板签名策略 | ① 只信任平台签名 ② 平台签名 + PD 官方签名 ③ 不强制模板签名 | ① | 一 | **③ 已确认** |
| D8 | 高危协议策略 | ① 全部禁用 ② 默认关闭、按 Agent 授权 ③ 内网区域默认开放 javascript / headless | ② | 一 | **② 已确认** |
| D10 | 租户模型 | ① 单租户 ② 单租户 + 项目 ③ 多租户 | ② | 一 | **① 已确认**：不设租户、不分项目，按全局角色授权 |
| D18 | 规则原文的可信来源 | ① PostgreSQL（可选只读 Git 镜像）② 平台内置 Git ③ 外部 Git 托管 | ① | 一 | **① 已确认** |
| D19 | gxx 产品声明的维护方式 | ① 产品库为编辑入口，原子改写全部相关规则 ② `WithProductCatalog` 覆盖，不改规则文件 ③ 只校验，不维护产品库 | ① | 一 | **① 已确认** |
| D4 | Server 部署形态 | ① 模块化单体（按角色启动）② 微服务 | ① | 二 | **① 已确认** |
| D5 | 证据存储 | ① 全部存 PG ② PG 存截断版 + 可选对象存储 ③ 只存截断版 | ② | 二 | **② 已确认** |
| D11 | 数据访问层 | ① pgx v5 + sqlc ② GORM ③ ent | ① | 二 | **② GORM 已确认** |
| D12 | HTTP 框架 | ① Gin ② Echo ③ Hertz | ① | 二 | **① 已确认** |
| D13 | 认证方式 | ① 本地账号，LDAP / OIDC 放阶段 2 ② MVP 即接 LDAP / AD ③ MVP 即接 OIDC / SSO | ① | 二 | **① 已确认** |
| D15 | POC 机密分级 | ① 不分级 ② 两级 + 区域信任等级 ③ 规则 × 区域 / Agent 细粒度授权 | ② | 二 | **② 已确认**；v0.6 调整：取消区域信任等级（D23），分级改为平台内的查看权限（D26） |
| D16 | Agent 操作系统 | ① 仅 Linux ② Linux + Windows ③ Linux + Windows + macOS | ② | 二 | **② 已确认** |
| D6 | 上游规则发布策略 | ① 全部人工审核 ② 低风险变更自动发布，其余人工审核 ③ 全自动 | ② | 三 | **② 已确认** |
| D9 | gxx 反连 | ① 保持禁用 ② 只用自建 JNDI ③ 推动 gxx 支持自定义查询地址 | ① | 三 | **① 已确认** |
| D14 | 结果 / 漏洞管理边界 | ① 结果研判 + 导出 / Webhook ② 完整漏洞生命周期 ③ 只推送外部系统 | ① | 三 | **① 已确认** |
| D17 | 资产发现（端口扫描） | ① 不做，目标由导入 ② Agent 集成端口扫描执行器 ③ 对接外部资产平台 | ①，后续加 ③ | 三 | **③ 已确认**：对接网络空间测绘平台；D55 把它提前到 MVP 并支持在线测试 |
| D20 | 联动执行（指纹命中 → 自动选 POC） | ① 阶段 2 实现 ② 只保留产品 ↔ POC 关联，联动执行不排期 ③ 都不做 | ② | 二 | **② 已确认**；v1.3 由 D65 改为 MVP 实现联动 |
| D21 | L4 出站控制的强制范围 | ① 公网 Agent 和开放 javascript / code 的 Agent ② 只对开放 code 的 Agent ③ 全部可选 | ② | 三 | **① 已确认**（与推荐不同） |
| D22 | self-contained 模板 | ① 只管理、不执行 ② 按 Agent 授权执行 ③ 与普通模板相同 | ① | 二 | **① 已确认** |
| D23 | 保密 POC 的调试与区域限制 | ① 禁止在不可信区域调试 ② 允许，二次确认并审计 ③ 不限制（补充问题：保留区域限制 / 取消区域限制 / 调试也限制区域） | ① | 一 | **取消区域限制已确认**：测试必须在 Agent 上运行，所有 Agent 都能调试和执行保密规则 |
| D24 | 官方库首次导入 | ① 作为基线一次确认 ② 导入后按需发布 ③ 逐条审核 | ① | 一 | **gxx 内置库按 ① 直接导入**；nuclei 官方库不整库导入（D29） |
| D25 | 快照生成方式 | ① 发布后自动生成 ② 手动生成 ③ 定时生成 | ① | 二 | **① 已确认** |
| D26 | 默认分级与分级含义 | ① nuclei 自研默认内部 ② 全部默认公开 ③ 自研规则都默认内部 | ① | 二 | **你的定义**：默认公开，由用户选择保密；保密规则只有提交人、管理员和有「查看保密规则」权限的角色能看到 |
| D27 | 高危协议授权的阶段 | ① MVP 先开放 javascript ② 全部留阶段 2 ③ MVP 全部开放 | ① | 二 | **① 已确认** |
| D28 | 自研规则的审核方式 | ① 按风险审核 ② 全部人工审核 ③ 不审核 | ① | 二 | **① 已确认并细化**：检查没有问题、测试通过即自动通过，管理员可配置 |
| D29 | 官方 nuclei 库 | ① 不同步，按需导入 ② 按需订阅 ③ 整库同步 | ① | 一 | **① 已确认** |
| D30 | POC 的 YAML 格式 | ① nuclei 格式，自己编写 ② nuclei 格式 + 平台编写规范 ③ 自定义 POC 格式 | — | 一 | **② 已确认**；编写规范的内容由 D64 确定 |
| D31 | 危害等级与 info | ① 检测类保留 info ② 只允许四级 ③ info 归入低危 | ① | 二 | **② 已确认**（与推荐不同） |
| D32 | AI 模型 | ① Claude 与私有模型都支持，按环境配置 ② 只用外部 Claude ③ 只用私有部署模型 | ① | 二 | **你的定义**：支持 OpenAI 和 Claude 共三种协议，默认联网 |
| D33 | 保密内容能否发给外部模型 | ① 保密内容只用私有模型 ② 允许，逐次确认并审计 ③ 不区分 | ① | 二 | **② 已确认**（与推荐不同） |
| D34 | AI 助手的阶段 | ① MVP 做核心功能 ② 全部放阶段 2 ③ 全部放 MVP | ① | 二 | **① 已确认** |
| D35 | 「三种协议」的含义（D32 补充） | ① Anthropic Messages + OpenAI Responses + OpenAI Chat Completions ② Anthropic Messages + OpenAI Chat Completions + OpenAI 兼容接口 ③ Anthropic 官方 API + 云厂商接入的 Claude + OpenAI Chat Completions | ① | 二 | **① 已确认** |
| D36 | 规则负责人能否看到保密规则（D26 补充） | ① 负责人也能看到 ② 严格按你的定义 | ① | 二 | **① 已确认** |
| D37 | 自动审核遇到警告 | ① 警告也转人工 ② 只拦错误 | ① | 二 | **① 已确认** |
| D38 | 含高危特征或 AI 生成的规则能否自动通过 | ① 都自动通过 ② 高危特征转人工 ③ 高危和 AI 生成都转人工 | ① | 二 | **② 已确认**（与推荐不同） |
| D39 | 测试有效期 | ① 7 天 ② 30 天 ③ 不限制 | ① | 二 | **② 已确认**（与推荐不同） |
| D40 | code 模板的审核人数 | ① 双人人工审核 ② 单人人工审核 | ① | 三 | **② 已确认**（与推荐不同） |
| D41 | Windows 上做不到 L4 时 | ① 只放内网、不授权 javascript ② 允许，接受风险 | ① | 二 | **② 已确认**（与推荐不同） |
| D42 | 设计补充项的去留（多选） | 保留：CVSS 一致性检查、请求量二次确认、AI 配额、AI 阶段 2 三项 | 全部保留 | 二 | **你的选择**：保留 CVSS 一致性检查、请求量二次确认、AI 阶段 2 三项；AI 配额取消；并补充「语法都需要检测，yaml 高亮等等细节问题」 |
| D43 | SX12：gxx 正则可能灾难性回溯（04 C-24） | ① 保留为警告 ② 保留，只做提示 ③ 去掉 | ① | 二 | **① 已确认** |
| D44 | SX11：变量或载荷标记找不到定义（04 C-25） | ① 保留为提示 ② 升为警告 ③ 去掉 | ① | 二 | **① 已确认** |
| D45 | AI 每次请求的轮数、token、时长上限 | ① 保留，设置中可调 ② 去掉 | ① | 二 | **② 已确认**（与推荐不同） |
| D46 | code 是否适用 D41 的 Windows 例外 | ① code 不例外 ② code 也例外 | ① | 三 | **① 已确认** |
| D47 | AI 每次请求的联网次数上限 | ① 去掉 ② 保留，管理员可调 | ① | 二 | **① 已确认** |
| D48 | 浏览器断开后进行中的 AI 请求 | ① 10 分钟未重连就中断 ② 继续运行到结束 | ① | 二 | **① 已确认** |
| D49 | 弃用的规则会怎样 | ① 不再执行：从快照移除，新任务选不到 ② 只做标记：留在快照中 | ① | 二 | **① 已确认** |
| D50 | 发布过的规则能否删除 | ① 只能弃用 ② 没有引用和结果时可以删除 | ① | 二 | **① 已确认** |
| D51 | 快照回滚后的自动生成 | ① 暂停，管理员恢复后再生成 ② 照常生成，回滚随之失效 | ① | 二 | **① 已确认** |
| D52 | 人工审核时个别成员有问题 | ① 审核人可以移出成员 ② 只能整体通过或驳回 | ① | 二 | **① 已确认** |
| D53 | 模板签名密钥轮换后，旧密钥签过的模板 | ① 自动重签 ② 旧证书一直信任 ③ MVP 不支持轮换 | ① | 二 | **① 已确认** |
| D54 | 规则原文全文检索 | ① MVP 增加 ② 阶段 2 ③ 不做 | ① | 二 | **① 已确认** |
| D55 | 测绘平台的阶段与用途 | ① MVP，并接入在线测试 ② MVP，只用于批量任务 ③ 保持阶段 2 | ① | 二 | **① 已确认** |
| D56 | 测绘目标的范围控制 | ① 单独授权 + 临时放行 ② 必须在授权范围内 ③ 管理员确认后放行 | ① | 二 | **① 已确认** |
| D57 | AI 生成后是否自动测试 | ① 自动测试并修正到命中 ② 自动测一次，不修正 ③ 保持现状，手工测试 | ① | 二 | **① 已确认** |
| D58 | 离线摆渡（模式 D） | ① 取消 ② 保留为例外（只能跑批量任务） | ① | 二 | **① 已确认** |
| D59 | 做不到 L4 的 Windows Agent 能否测试测绘目标 | ① 不能 ② 可以，标「无 L4」 | ① | 二 | **① 已确认** |
| D60 | AI 生成指纹时测试通过的标准 | ① 按命中比例（默认 80%），POC 仍任一命中 ② 都按任一命中 ③ 指纹要求全部命中 | ① | 二 | **① 已确认** |
| D61 | 请求测试能否用测绘目标 | ① 可以，只允许 URL 模式的 GET / HEAD ② 不可以 ③ 可以，不限模式和方法 | ① | 二 | **③ 已确认**（与推荐不同） |
| D62 | AI 自动测试的「通过」是否要求没有弱匹配器警告 | ① 要求 ② 不要求，只看命中 | ① | 二 | **② 已确认**（与推荐不同） |
| D63 | 命中的调试是否保存命中的请求和响应 | ① 保存命中的那一条 ② 不保存 ③ 全部请求记录保存 30 天 | ① | 二 | **① 已确认** |
| D64 | POC 编写规范的内容（D30 的规范） | 逐项选择，共 11 项（18.14 节） | 见 18.14 节 | 二 | **已确认**：8 项采用推荐；目录、匹配条件、作者 3 项与推荐不同 |
| D65 | 指纹联动 POC | ① MVP，只在任务中联动 ② MVP，任务和在线测试都能联动 ③ 阶段 2 | ① | 二 | **② 已确认**（与推荐不同） |
| D66 | 产品 ↔ POC 的关联方式 | ① 能到产品就到产品，否则到厂商 ② 一律按厂商 ③ 只按产品 | ① | 二 | **① 已确认** |
| D67 | 自动算出的关联是否要人工确认 | ① 自动生效，可以人工调整 ② 模糊匹配的要人工确认 | ① | 二 | **① 已确认** |
| D68 | MVP 接入的测绘数据源 | 国内：fofa、hunter、quake、zoomeye 国内站；国际：shodan、zoomeye 国际站；海外另选：censys、netlas、criminalip、其余 uncover 数据源 | censys | 二 | **已确认**：国内四个全接；国际接 shodan、zoomeye 国际站和 censys |
| D69 | 规则导出 | ① 单个直接下载、可选版本，按引擎全量导出 ② 同 ①，但只能导出已发布版本 | ① | 二 | **① 已确认** |
| D70 | 项目名与组件前缀 | 项目名：① RuleForge ② FingerPoc ③ Lingxi（灵犀）；组件前缀：① 随项目名改 ② 保持 `nm-` | ①；① | 二 | **①；① 已确认**：RuleForge，组件和 Redis 键前缀改为 `rf` |

批次含义：**一** = 进入 PoC 之前必须确定（影响底层结构）；**二** = MVP 开发之前确定；**三** = 阶段 2 之前确定。

### 18.2 第一批（进入 PoC 前）

#### D1 Agent 进程模型

> **已确认（2026-12-05）：② P2 主进程 + 执行器子进程。**

背景：两个 SDK 直接合并编译失败（2.5 节，已实测）。

| 选项 | 说明 | 适合 |
|---|---|---|
| ① P1 单进程内嵌 | rf-agent 直接 import 两个 SDK，用 W2（replace 回退 zcrypto）解决编译 | 极度看重部署简单，并且接受每次升级 SDK 都要处理依赖、跑全量回归 |
| **② P2 主进程 + 执行器子进程** ✅ | rf-agent + rf-runner-nuclei + rf-runner-gxx，各自独立 go.mod，本地 RPC 通信，执行器常驻池化；Server 复用同样的执行器 | 默认推荐：依赖彻底隔离、崩溃隔离、多版本并存、出站控制更精确 |
| ③ P3 两种 Agent | 指纹 Agent 和 POC Agent 分开部署 | 两类扫描由不同团队、不同网络负责时 |

理由详见 5.1 节。

#### D2 Agent 通信协议

> **已确认（2026-12-05）：① mTLS + yamux + gRPC，可选 WSS 封装。**

| 选项 | 优点 | 缺点 |
|---|---|---|
| **① mTLS + yamux + gRPC，可选 WSS 封装** ✅ | 模式 A / B / C 共用一套业务协议，只有拿到连接的方式不同；双向流、背压、强类型；内层 mTLS 能穿过 TLS 解密代理 | 实现上多一层 yamux，需要在 PoC 中打通（V6） |
| ② 标准 gRPC（HTTP/2，Agent 只做客户端） | 最常见、生态最好 | 模式 B（Server 拨入）要反转角色，形成两套代码路径；只放行 HTTP/1.1 的代理过不去 |
| ③ WebSocket + 自定义 JSON 消息 | 穿透性好，调试直观 | 请求应答、流控、超时、版本兼容都要自己实现 |
| ④ HTTP 轮询（REST） | 最简单，几乎能过任何代理 | 实时性差，IDE 调试时请求记录无法流畅地流式回传 |

#### D3 首期支持的连接模式

> **已确认（2026-12-05）：② A + B。** C（中继）按实际网络需要在阶段 2 加入；D（离线摆渡）由 D58 取消（v1.0）。

| 选项 | 覆盖的场景 | 额外成本 |
|---|---|---|
| ① 仅 A（Agent 拨出） | Agent 能连到 Server | 最低 |
| **② A + B** ✅ | 再加上「Server 能连 Agent、Agent 连不到 Server」（例如 Server 在内网，Agent 在公网） | 低：与 A 只差拨号方向，上层完全相同 |
| ③ A + B + C | 再加上「双方都无法直连」（Relay 部署在 DMZ） | 中：新组件 rf-relay、会合协议、部署运维 |
| ④ A + B + C + D | 再加上物理隔离网络（离线摆渡） | 高：一套独立的离线任务包和结果包流程；离线 Agent 无法使用 IDE 调试 |

说明：**「Server 不出网」不等于「Server 不能被访问」**。如果能在 DMZ 为 Server 做一条 TCP 端口映射或透传，公网 Agent 用模式 A 就能接入；只有入站也被禁止时才需要 C 或 D。如果你确定首期就存在物理隔离网络，或者「Server 不出网且禁止入站 + 公网 Agent」的场景，请选 ③ 或 ④。

#### D7 模板签名策略

> **已确认（2026-12-05）：③ 不强制模板签名。**
>
> - Agent 不启用 `SignedTemplatesOnly`；规则完整性由平台签名的快照清单和逐文件 sha256 保证。
> - code 和 javascript 模板仍按 nuclei 的强制要求签名：官方模板保留 PD 签名，自研或修改过的由平台签名。（javascript 也必须签名，是第 8 章按 v3.11.1 源码核对时确认的，不改变本决策。）

| 选项 | 说明 |
|---|---|
| **① 只信任平台签名** ✅ | 所有模板（包括官方模板）经审核后由平台用自己的密钥重签；Agent 只认平台签名。信任根唯一，「审核过才能执行」可以由密码学保证。依赖 V4 验证通过 |
| ② 平台签名 + PD 官方签名都信任 | 官方模板保留原签名，自研模板由平台签名。实现更简单；但 Agent 能执行任何 PD 签过名的模板，完整性只能靠快照清单签名保证 |
| ③ 不强制模板签名 | 只靠快照清单签名保证完整性（code 和 javascript 模板仍然必须签名，这是 nuclei 的强制要求）。最简单，防护最弱 |

#### D8 高危协议策略

> **已确认（2026-12-05）：② 默认关闭，按 Agent 逐项授权**（12.4 节）。

| 选项 | 说明 |
|---|---|
| ① 全部禁用 code / file / headless / javascript | 最安全；但会损失官方模板库中 javascript 协议的模板（网络服务检测、默认口令等）和 headless 类模板 |
| **② 默认关闭，按 Agent 逐项授权** ✅ | 即 12.4 节的设计：headless 需要 Agent 安装 Chromium 并被授权；javascript 需要授权并配合 L4 出站控制；code 只在专用 Agent 上开放，模板需人工审核（一名审核人，D40）；file 始终关闭。建议在内网 Agent 上尽早授权 javascript，以覆盖网络服务类模板 |
| ③ 内网区域默认开放 javascript 和 headless | 覆盖面最好、配置最少；code 仍需授权，file 关闭。代价是内网 Agent 的出站管控必须到位 |

#### D10 租户模型

> **已确认（2026-12-05）：不设租户、不分项目，权限只按全局角色控制**（内置管理员、普通用户，可自定义角色，见 12.2 节）。相当于选项 ①。

| 选项 | 说明 |
|---|---|
| ① 单租户，不分项目 | 最简单；所有人看到所有任务和结果 |
| **② 单租户 + 项目** ✅ | 规则库全局共享；任务、结果、样本、目标范围归属项目，权限可以按项目限定（12.2 节）。适合一个安全团队服务多个业务方 |
| ③ 多租户 | 所有数据按租户隔离，规则库也按租户独立。适合对外提供服务（SaaS 化）；复杂度明显上升 |

这项决定几乎影响每张表的外键和索引，越早确定越好。

### 18.3 第二批（MVP 开发前）

| 编号 | 推荐 | 理由 / 何时选其他项 | 你的选择 |
|---|---|---|---|
| D4 Server 部署形态 | ① 模块化单体，单个二进制按 `--role` 启动 api / gateway / scheduler / worker | 部署和运维最简单；按角色拆分已经为水平扩展留好了路。只有在多个团队独立开发、独立发布各个模块时，才值得拆成微服务 | **① 已确认** |
| D5 证据存储 | ② PG 存截断版（请求、响应各 64 KiB），完整证据放可选的对象存储；不部署对象存储时自动退化为 ③ | 全部存 PG 会让数据库膨胀、备份变慢；只存截断版会丢掉大响应中的关键证据 | **② 已确认** |
| D11 数据访问层 | ① pgx v5 + sqlc | 分区表、`COPY`、`SKIP LOCKED`、GIN 索引用得多，显式 SQL 更可控。团队强烈偏好 ORM 时选 GORM | **② GORM 已确认**（使用约定见 6.1 节） |
| D12 HTTP 框架 | ① Gin | 与 GXX IDE 一致，可以复用其分层和中间件 | **① 已确认** |
| D13 认证方式 | ① MVP 用本地账号（可选 TOTP），LDAP / OIDC 放到阶段 2 | 如果公司已有统一身份认证、并要求所有内部系统接入，选 ②（LDAP / AD）或 ③（OIDC / SSO） | **① 已确认** |
| D15 POC 机密分级 | ② 两级（公开 / 内部）+ 区域信任等级：标记为「内部」的 POC 只下发到可信区域 | 公网 Agent 被攻破时不会泄露 0day POC。代价是快照要按区域分别生成 | **② 已确认**；v0.6 由 D23、D26 调整：取消区域信任等级，分级改为平台内的查看权限 |
| D16 Agent 操作系统 | ② Linux + Windows（amd64 / arm64）；headless、code 等能力优先保证 Linux | 内网常有只能部署 Windows 的环境。只有 Linux 主机时选 ①，可以减少测试工作量 | **② 已确认** |

### 18.4 第三批（阶段 2 前）

| 编号 | 推荐 | 理由 / 何时选其他项 | 你的选择 |
|---|---|---|---|
| D6 上游规则发布策略 | ② 通过校验、并且不涉及高危特征（高危协议、`intrusive` / `dos` 标签、弱匹配器）的变更自动发布，其余进入人工审核 | 兼顾时效性和安全。监管或审计要求严格时选 ①（全部人工审核） | **② 已确认** |
| D9 gxx 反连 | ① 首期保持禁用 | 指纹识别很少需要反连。确实需要时：只用自建 JNDI 选 ②；需要 DNS 类反连则选 ③（需要 gxx 上游支持自定义查询地址） | **① 已确认** |
| D14 结果 / 漏洞管理边界 | ① 只做结果研判（确认 / 误报，并回灌规则质量），提供导出和 Webhook | 平台的核心是规则研发和验证。如果公司没有漏洞管理系统、又希望在这里闭环，选 ② | **① 已确认** |
| D17 资产发现 | ① 首期不做，目标由用户导入；阶段 2 视需要加 ③ 对接外部资产平台 | 端口扫描是独立的能力域。P2 架构下，以后新增一个端口扫描执行器（②）不会影响现有部分 | **③ 已确认**：平台不做端口扫描；对接网络空间测绘平台（FOFA、Hunter、Quake、Shodan 等）。原定阶段 2、MVP 只支持手工导入；v1.0 由 D55 提前到 MVP，并接入编辑器的在线测试（18.11 节） |

### 18.5 第 8 章新增（进入 PoC 前）

#### D18 规则原文的可信来源

> **已确认（2026-12-05）：① PostgreSQL 为准，可选只读 Git 镜像。**

背景：规则原文必须按字节保存（8.1 节 Y1），并且与审核状态、变更集、元数据保持一致（8.5、8.8 节）。问题是原文以哪里为准。

| 选项 | 说明 | 代价 |
|---|---|---|
| **① PostgreSQL 为准，可选只读 Git 镜像** ✅ | 原文存 `rule_versions.content`（bytea），与元数据、审核、变更集在同一个事务中更新。每次发布快照时，可以把内容推送到一个只读 Git 仓库（一次提交加一个标签），方便用 Git 工具浏览历史、做 diff 和备份 | 习惯在本地用 Git 改规则的人，要通过导入导出或 Web 编辑器工作；镜像只读，不能反向推送 |
| ② 平台内置 Git 为准 | 每次保存是一次提交，草稿是分支，审核是合并；数据库只存索引和管理信息 | 两份状态（Git 和数据库）要保持一致；推送时要用钩子强制执行 L0–L5 校验和权限；并发、回滚、变更集都要映射到 Git 操作，复杂度明显更高 |
| ③ 外部 Git 托管为准（GitLab / Gitea 等） | 平台从外部仓库同步；在平台中修改会生成合并请求，审核在外部系统完成 | 审核流程分散在两个系统；Server 必须能访问该 Git 服务；平台的变更集、高危审核难以完整映射到合并请求 |

推荐 ①：一致性最容易保证，部署最简单，也符合「Server 可能不出网」的约束。团队已有成熟的规则 Git 仓库和评审流程时，可以考虑 ③。

#### D19 gxx 产品声明的维护方式

> **已确认（2026-12-05）：① 产品库为编辑入口，原子改写全部相关规则。**

背景：同一个产品 ID 在所有规则中的 `info.product` 必须逐字段完全相同，列表顺序也要相同；否则整个规则集加载失败（8.3 节）。内置库有 137 个产品由多条规则共用，最多一个产品有 5 条规则。

| 选项 | 说明 | 代价 |
|---|---|---|
| **① 产品库为编辑入口，原子改写全部相关规则** ✅ | `products` 表保存规范声明。编辑产品时，平台生成一个变更集，用最小修改改写该产品全部规则文件中的 `info.product` 段，一起审核、一起发布（8.8 节）。导出的 YAML 自成一体，原生 gxx 直接可用 | 每次修改产品，相关规则的 sha256 都会变：gxx 样本记录失效，这些规则要重跑样本（变更集的 checking 阶段自动完成） |
| ② 用 `WithProductCatalog` 覆盖，不改规则文件 | 规则文件保持原样；执行时由平台把产品库传给引擎，按规则 ID 覆盖声明（必须列出该产品的全部规则，否则加载报 `ProductConflictError`） | 文件中的声明与实际生效的声明不一致，阅读规则时容易误解；导出的文件交给原生 gxx 时，产品信息与平台不同；每个执行器都要带上完整的产品库 |
| ③ 只校验，不维护产品库 | 用户直接改规则文件；平台只在 L5 检查一致性，不一致时阻止发布，并提供「同步到同产品其他规则」的辅助操作 | 最简单；但修改共用产品时容易漏改，产品维度的检索和统计没有权威数据 |

推荐 ①：规则文件始终是完整、可移植的真实内容，与 gxx 上游的维护方式一致；重跑样本的成本由自动回归承担。

### 18.6 v0.5 核对新增（已确认）

三项都来自设计核对（[04 设计核对报告](design/04-设计核对报告.md) 第 6 节）。

#### D20 联动执行（指纹命中 → 自动选 POC）

> **已确认（2026-12-06）：② 只保留产品 ↔ POC 关联，联动执行不排期。** 第 10 章、6.4 节、7.2 节已按此修改，去掉了 `linkage_scan` 和 `jobs.stage`。
>
> **v1.3 更新（2026-12-07）**：你要求「识别是致远 OA，那么就调用致远 OA 的所有 POC 测试」，联动执行改为 MVP 实现，任务和在线测试都能联动（D65，18.14 节）；关联方式见 D66、D67，设计见第 10 章。联动任务的类型重新叫 `linkage_scan`；两个阶段在同一个作业内完成，不需要 `jobs.stage`。

背景：第 10 章把联动扫描作为阶段 2 的功能，但需求只要求 Agent「用于测试指纹和 POC」，没有提出联动。

| 选项 | 说明 |
|---|---|
| ① 保留，阶段 2 实现 | 两阶段流水线任务（gxx → nuclei）、`product_rule_links` 自动计算加人工确认、`jobs.stage` |
| **② 只保留产品 ↔ POC 关联，联动执行列为扩展，不排期** ✅ | 关联用于检索、展示和覆盖度统计（阶段 2），例如「这个产品有哪些 POC」；去掉 `linkage_scan` 任务类型 |
| ③ 都不做 | 删除第 10 章和 `product_rule_links` |

推荐 ②：关联本身属于规则管理，成本低；联动执行涉及两阶段调度、兜底策略和按目标定制模板列表，复杂度高，而且偏向扫描平台。

#### D21 L4 出站控制的强制范围

> **已确认（2026-12-06）：① 公网 Agent 和开放 javascript / code 的 Agent 都强制**（与推荐不同）。具体要求见 12.5 节。D23 取消区域信任等级后，L4 也是公网 Agent 上保密 POC 的主要防线。

背景：12.5 节原来要求公网 Agent，以及开放 javascript 或 code 的 Agent，必须启用 L4（执行器以独立 UID 运行并配合 nftables 出站白名单，或者运行在有出站网络策略的容器中）。

| 选项 | 说明 |
|---|---|
| ① 维持原设计 | 公网 Agent、开放 javascript 或 code 的 Agent 都必须启用 |
| **② 只对开放 code 的 Agent 强制，其余作为可选加固** ✅ | 平台提供脚本和文档；Agent 上报是否启用了 L4，显示在节点页 |
| ③ 全部可选 | 只提供脚本和文档 |

推荐 ②：http 类模板的出站，L1–L3 已能覆盖大部分；javascript 模板中，官方的都有 PD 签名，自研的要审核后由平台签名；code 模板能在 Agent 主机上执行任意命令，必须有系统层兜底。Windows 上要改用按程序路径的出站防火墙规则，待 V8 验证。

#### D22 self-contained 模板如何处理

> **已确认（2026-12-06）：① 只管理、不执行。**

背景：官方库有 1,870 个 self-contained 模板，它们的请求不使用输入的目标：923 个是 code 协议（审计 Agent 本机或云账号），943 个含 http 请求（OSINT 用户名枚举 679 个、token 验证 247 个等，访问第三方公网服务）。

| 选项 | 说明 |
|---|---|
| **① 只管理、不执行（与 file、DAST 相同）** ✅ | 照常同步、编辑、审核、导出；任务和调试中不可选 |
| ② 按 Agent 授权执行 | 任务和调试中必须显式勾选；预检时从模板中静态提取请求地址做范围检查，提取不到的要求逐个确认；code 类的本机审计仍不执行 |
| ③ 与普通模板相同 | 不推荐：会向范围外的第三方服务发请求，或在 Agent 本机执行审计命令 |

推荐 ①：这类模板与「用规则测试目标」无关。选 ① 可以省掉请求地址的静态提取和一项授权；以后需要时改成 ②，不涉及架构变化。

### 18.7 v0.6 新增（已确认）

12 项都在 2026-12-06 确认，选项见 18.1 节，核对依据见 [04 设计核对报告](design/04-设计核对报告.md) 第 6、10 节。

#### D23 保密 POC 的调试与区域限制

> **已确认：测试必须在 Agent 上运行，并取消区域限制。** 推荐是「禁止在不可信区域调试」；补充问题的推荐是「保留区域限制、调试放开」。

- 所有 Agent 都能调试和执行保密规则；快照每个引擎一份（5.6 节）。删除 `PurgeSnapshots`、换区域清除、快照的信任等级维度和 workflow 的分级传递。
- 区域的「信任等级」改为「网络位置」（内网 / 公网），只决定 L4 是否强制（4.7 节）。
- 代价：被攻破的公网 Agent 能读到本地快照中的保密 POC。对策是 L4 强制（D21）、快照目录权限、证书吊销；对特别敏感的 POC，由用户只选内网 Agent 测试（12.1 节）。

#### D24 官方库首次导入

> **已确认：gxx 内置库直接导入，由管理员确认一次，作为基线发布。** nuclei 官方库不整库导入，见 D29、D30。

#### D25 快照生成方式

> **已确认：① 发布后自动生成。** 默认合并 1 分钟内的多次发布；生成失败时保留旧快照并通知管理员；可以回滚（5.6 节）。

#### D26 保密分级

> **已确认（你的定义）：默认公开，由用户选择保密；保密规则只有提交人、管理员和有「查看保密规则」权限的角色能看到。**

- 分级从「下发范围」改为「平台内的查看权限」。`classification` 取值改为 `public` / `confidential`，默认 `public`（7.2 节）。
- 可见性在查询层统一过滤：规则、版本与 diff、变更集、调试记录、结果证据、导出、AI 工具（12.2 节）。
- 在你的定义上补充了一条：负责人（与提交人不同时）也能看到，否则负责人无法维护自己负责的规则。D36 已确认保留。
- 公开的 workflow 不能引用保密模板（L5 错误），否则无权查看的用户能从 workflow 看到保密模板的路径。只被保密规则引用的附属文件也按保密处理。
- 提交人和管理员可以修改分级；改为公开要二次确认并记审计。预置的「审核员」角色带「查看保密规则」权限。

#### D27 高危协议授权的阶段

> **已确认：① MVP 先开放 javascript。** MVP 提供按 Agent 授权（只含 javascript）、调试签名密钥（V12 提前到 PoC 阶段验证）和「调试高危协议」权限；code、headless 留在阶段 2。javascript 草稿调试时可以连接任意地址，所以授权 javascript 的 Agent 必须启用 L4（D21）。

#### D28 审核方式

> **已确认：① 按风险审核，随后细化为可配置的自动审核：测试通过、检查没有问题就直接通过。**

- 条件、测试证据、流程和配置项见 8.8 节。必选条件是「检查没有问题」和「测试通过」两项。风险项中「含高危特征」默认打开（D38），弱匹配器、AI 生成默认关闭；警告也转人工（D37）；测试有效期 30 天（D39）。
- code 模板（阶段 2）必须人工审核，一名审核人（D40）。
- gxx 上游变更仍按 D6 处理。

#### D29 官方 nuclei 库

> **已确认：① 不同步，按需导入。**

- 删除：nuclei 首次整库导入、`templates-checksum.txt` 差异比对、`.nuclei-ignore` 默认排除标记、`.new-additions` 视图、`official` 命名空间、「官方模板在根目录、自研在 `custom/`」的布局。三方合并只用于 gxx。
- 保留：执行器隔离 HOME 中的空 ignore 文件（5.4 节）。第 8 章中官方库的统计数据也保留，作为格式和引擎行为的依据。
- 按需导入的模板保持原相对路径，导入时带上依赖闭包（8.10 节）。

#### D30 POC 的 YAML 格式

> **已确认：② nuclei 格式 + 平台编写规范。** 规范的内容由 D64 逐项确定（18.14 节）。用于格式测试的官方模板见 [05 nuclei 测试样例](design/05-nuclei测试样例.md)，其中也列出了规范建议覆盖的条目。规范落实为 NS01–NS13（8.7 节），并放进 AI 助手的系统提示（8.14.7 节）。

#### D31 危害等级

> **已确认：② 只允许四级（超危、高危、中危、低危）。** 推荐的是「检测类保留 info」。

- NL15（错误，级别固定）和 NL16（CVSS 一致性，警告）见 8.7、8.13 节。
- 影响：官方库 38.3% 的模板（`info` 和 `unknown`）导入时必须改等级或跳过；官方 207 个 workflow 中有 199 个引用了 `info` / `unknown` 模板，不能原样导入；检测需求改用 gxx 指纹。

#### D32 AI 模型

> **已确认（你的定义）：支持 OpenAI 和 Claude 共三种协议，默认联网。** 三种协议是 Anthropic Messages、OpenAI Chat Completions、OpenAI Responses，由 D35 确认（8.14.2 节）。

#### D33 保密内容能否发给外部模型

> **已确认：② 允许，逐次确认并审计。** 推荐的是「保密内容只用私有模型」。请求记录一律先脱敏再发送（8.14.6 节）。

#### D34 AI 助手的阶段

> **已确认：① MVP 做核心功能。** MVP 包括一键生成 POC 和指纹、AI 检查、诊断修复；调试结果分析、批量检查、变更集说明生成放在阶段 2。

### 18.8 v0.7 新增（已确认）

8 项都在 2026-12-06 确认，选项见 18.1 节。它们来自第二轮核对中待你确认的事项（[04 设计核对报告](design/04-设计核对报告.md) 10.4、10.5 节），核对依据见 04 第 12 节。

#### D35 「三种协议」的含义

> **已确认：① Anthropic Messages + OpenAI Responses + OpenAI Chat Completions。** 与 8.14.2 节的设计一致。Chat Completions 也用来接国产和私有部署的兼容模型。

#### D36 负责人能否看到保密规则

> **已确认：① 负责人也能看到。** 规则交接给别人负责后，新负责人不用额外授权就能维护这条保密规则（12.2 节）。

#### D37 自动审核遇到警告

> **已确认：① 警告也转人工。** 只有警告、没有错误的变更集也转人工审核。不想拦的某条警告，可以在 lint 设置中降为「提示」（8.7、8.8 节）。

#### D38 含高危特征或 AI 生成的规则

> **已确认：② 高危特征转人工。** 推荐的是「都自动通过」。

- 审核策略中「含高危特征」这一风险项默认打开：成员的新版本含 javascript、headless、code 协议，`unsafe: true`，或 `intrusive` / `dos` 标签时，变更集转人工审核。按内容判断，只改 `info` 段也算（8.8 节）。
- AI 生成或修改的版本照常自动通过；「含 AI 生成」和「含弱匹配器」两项仍然默认关闭。
- 影响：MVP 中 javascript 模板的修改都要人工审核（javascript 是高危协议）；05 测试样例中 #1、#2、#13、#14 的变更默认转人工。

#### D39 测试有效期

> **已确认：② 30 天。** 推荐的是 7 天。早于 30 天的测试不算，需要重新测试后才能自动通过（8.8 节）。

#### D40 code 模板的审核人数

> **已确认：② 单人人工审核。** 推荐的是双人。

- code 模板（阶段 2）不能自动通过，需要一名作者以外的审核人通过；删除原设计中「两名审核人」「团队至少 3 名审核人」的要求（12.2 节）。
- code 模板发布仍然需要有效签名、Agent 授权和 L4（12.4 节）。

#### D41 Windows 上做不到 L4 时

> **已确认：② 允许，接受风险。** 推荐的是「只放内网、不授权 javascript」。

- 只在 V8 实测 Windows 上做不到 L4 时生效。这时 Windows Agent 上报 L4 状态「不支持」，可以加入公网区域、被授权 javascript，不做自检；节点页、授权页和 Agent 选择框中标「无 L4」；授权 javascript 时提示风险并要求确认，授权记审计（12.5 节）。
- code（阶段 2）不适用这个例外（v0.8 确认，D46）。
- 代价：这类公网 Windows Agent 被攻破后，快照中的保密 POC 和执行器的出站都不受 L4 约束（R19）。对敏感 POC，测试时只选有 L4 的 Agent。

#### D42 设计补充项的去留

> **已确认（你的选择）：保留 CVSS 一致性检查（NL16）、请求量二次确认（10 万次）、AI 阶段 2 的三项；取消 AI 配额。** 你同时补充：「这里 ai 配额无上限，语法都需要检测，yaml 高亮等等细节问题」。

- AI 不设配额：不限制每个用户的 token 用量和同时进行的请求数，使用记录照常保存（8.14.6）。每次请求的轮数、token 和时长上限当时保留，v0.8 已按 D45 去掉。
- 「语法都需要检测，yaml 高亮等细节」的设计见 8.15 节：每一种嵌入语法的检查（SX 组）、定位到字符、Server 校验时不执行模板代码、三层着色和编辑器的可视化细节。设计中超出你原话的两项（SX11 未定义变量、SX12 回溯风险）列为 04 C-24、C-25，v0.8 已确认保留（D43、D44）。

### 18.9 v0.8 新增（已确认）

6 项都在 2026-12-06 确认，选项见 18.1 节。D43–D45 来自第三轮核对中可以去掉的设计补充和待定事项（[04 设计核对报告](design/04-设计核对报告.md) C-24、C-25、12.6 节第 5 项）；D46 是 D41 的适用范围；D47、D48 是去掉单次上限后随之要定的两项。核对记录见 04 的 12.7 节。

#### D43 SX12：gxx 正则可能灾难性回溯

> **已确认：① 保留为警告。** gxx 的 `bmatches`、`submatch`、`bsubmatch` 回溯超过 250 毫秒按「未命中」处理，规则静默失效；检查器发现嵌套量词这类写法时给警告。按 D37，警告会让变更集转人工；gxx 内置库只有 9 处用到这类函数（8.15.2）。

#### D44 SX11：变量或载荷标记找不到定义

> **已确认：① 保留为提示。** 只标出，不影响自动审核。nuclei 有前序请求、`flow`、javascript 中动态设置的变量，静态分析找不全，所以不用更高的级别（8.15.2）。

#### D45 AI 每次请求的上限

> **已确认：② 去掉。** 推荐的是保留（默认 5 轮、20 万 token、5 分钟，可以在设置中调整）。

- 循环持续到没有错误、模型给出最终结果，或者用户取消；面板实时显示轮数、已用 token 和耗时（8.14.3、9.6 节）。
- 对话超出模型的上下文窗口时结束，返回最后一版和剩余问题，这是模型本身的限制。
- 单次调用的最大输出 token 是 Anthropic Messages 要求填写的参数，默认取模型允许的最大值；超时只用来判断流式响应是否中断，不限制总时长（8.14.2）。
- 代价：没有配额，也没有单次上限，费用只能按使用记录事后统计（R18）。

#### D46 code 是否适用 D41 的 Windows 例外

> **已确认：① code 不例外。** 被授权 code 的 Agent 必须启用 L4；Windows 上做不到时，code 模板只能在 Linux Agent 上运行（12.4、12.5 节）。

#### D47 AI 每次请求的联网次数

> **已确认：① 去掉。** 模型按需联网，实际次数记入使用记录。域名白名单和黑名单、防 SSRF、把网页内容当作不可信数据，这些安全措施不变（8.14.5）。Claude 的服务端搜索除 token 外还按搜索次数计费，费用同样事后统计。

#### D48 浏览器断开后进行中的 AI 请求

> **已确认：① 10 分钟未重连就中断。** 页面开着时 SSE 断线会自动重连、从断点续读；编辑器把进行中的会话 ID 存在浏览器本地，页面关闭后 10 分钟内重新打开可以接着看。超过 10 分钟没有重连，Server 中断请求，已消耗的 token 照常记录（8.14.8，02 E16）。

### 18.10 v0.9 新增（已确认）

6 项都在 2026-12-06 确认，全部采用推荐，选项见 18.1 节。它们来自第四轮细节核对（[04 设计核对报告](design/04-设计核对报告.md) 第 14 节）：D49–D53 是文档没有定义或前后矛盾的规则，D54 是检索的增强项。

#### D49 弃用的含义

> **已确认：① 不再执行。** 弃用的规则从下一个快照中移除，新任务选不到；历史版本、结果、调试记录和别名照常保留，恢复后重新进入快照（8.8 节）。

- 被已发布的 workflow 引用的模板，弃用时要在同一个变更集中修改这些 workflow，否则 L5 报 NL09（8.9 节）。
- gxx 上游删除的规则按弃用处理，所以不再运行（8.10 节）。

#### D50 发布过的规则能否删除

> **已确认：① 只能弃用。** 发布过的规则不能删除，保证历史版本、任务结果、调试记录和别名都能追溯。从未发布过的规则，放弃草稿时连同规则一起删除（记审计）。变更集的成员类型中去掉「删除」（8.8 节，03 PL-07）。

#### D51 快照回滚后的自动生成

> **已确认：① 暂停。** 回滚后暂停自动生成，页面顶部提示；规则照常可以发布，新任务按当前快照中的版本执行；管理员修好问题后手动恢复，恢复时按全部当前发布版本生成新快照（8.8 节，02 E06）。

#### D52 人工审核时个别成员有问题

> **已确认：① 审核人可以移出成员。** 移出必须填写原因；移出的规则版本回到草稿，由作者另行处理；必须一起发布的成员只能一起移出；其余成员重新做 L5 后继续审核和发布（8.8 节，02 E05）。

#### D53 模板签名密钥轮换后，旧密钥签过的模板

> **已确认：① 自动重签。** 平台用新密钥为全部平台签名的模板重签，生成 `resign` 类型的系统变更集：只改签名行（`body_sha256` 不变），不需要测试，也不因风险项转人工；管理员确认一次后发布。全部 Agent 同步到包含重签结果的快照后，才吊销旧密钥（8.12 节，02 E14）。

#### D54 规则原文全文检索

> **已确认：① MVP 增加。** 属于增强项，需求原话没有。规则库和 AI 的 `search_rules` 工具都支持按原文内容搜索（子串或正则，`pg_trgm` 索引）；只搜索当前发布版本和当前草稿，超过 1 MiB 的规则不参与，结果按保密分级过滤（9.4 节，03 PL-12）。

### 18.11 v1.0 新增（已确认）

4 项都在 2026-12-06 确认，全部采用推荐，选项见 18.1 节。它们来自你对核心定位的重新校准：「当时是 POC、指纹管理系统，系统提供 AI 一键生成，在线调试测试，对接测绘平台拉取测试在线测试，agent 和 server 需要双向实时通信」。前三项把这几条主线从「次要功能」或「阶段 2」提到 MVP 的核心位置，第四项去掉与「双向实时通信」矛盾的设计。

#### D55 测绘平台的阶段与用途

> **已确认：① MVP，并接入在线测试。** 测绘平台从阶段 2 提前到 MVP，而且不只是给批量任务导目标：编辑器的目标栏可以按测绘语句（模板自带的 `fofa-query`、`shodan-query` 等，或手写）查候选目标，勾选后直接对草稿做多目标在线测试（8.16 节）。

- MVP 接入 fofa、hunter、quake、zoomeye、shodan 五个数据源，沿用 nuclei / uncover 的引擎名和语句写法（2.6 节）。v1.3 由 D68 调整为 6 个数据源、7 个适配器：增加 censys 和 zoomeye 国内站（18.14 节）。
- 不使用 nuclei 内置的取目标通路（N9）：它在引擎进程内直接拉取并立即扫描，绕过候选确认和授权，还要求 Agent 出网并持有密钥。
- 候选目标只用于找测试目标，不做资产台账（1.4 节）。从测绘平台找样本（SM-07）仍在阶段 2，因为样本库本身在阶段 2。

#### D56 测绘目标的范围控制

> **已确认：① 单独授权 + 临时放行。** 新增「测试测绘目标」权限（默认只有管理员有）；勾选目标并填写授权依据后生成带有效期的临时放行，按 `host:port` 逐个生效，只能用公网区域的 Agent；禁止对测绘目标运行 `intrusive` / `dos` 和 `unsafe: true` 的规则；单独限速；全程审计（8.16.4 节，12.2、12.5 节）。

- 不放宽常规的「区域范围 ∩ 用户范围」：常规范围仍然是自有资产的边界，测绘目标走单独这一条，便于区分和审计。
- 临时放行同时作用于 L1（Server 入口）、L2（Agent 复核）和 L4（操作系统出站白名单的临时条目），到期自动失效。
- 残余风险（授权依据填得不实、借道 Agent 能看到测绘凭据）记为 R21。

#### D57 AI 生成后是否自动测试

> **已确认：① 自动测试并修正到命中。** 发起生成时指定测试用的 Agent（或区域）和目标；校验通过后平台自动在线测试，把脱敏后的结论和请求记录交给模型；没命中就继续改、重新校验、重新测试，直到命中、模型给出最终结果或用户取消（8.14.3 节）。

- 模型只能请求「用当前这版再测一次」（`request_test`），**不能指定或修改目标、Agent 和发包内容**，也不能看到授权依据。
- 含 javascript、`unsafe: true`、`intrusive` / `dos` 的版本，每次测试前都要用户确认并记审计。
- 没指定测试目标时退化为原来的行为（只做生成和校验）。
- 调试结果分析（AI-09）从阶段 2 提前到 MVP：自动测试循环内部用的就是这套「为什么没命中」的分析。
- 每次测试都生成 `debug_runs` 记录，满足条件的可以直接作为自动审核的测试证据（8.8 节），所以 AI 生成的规则提交时通常已经带着「命中」的正例测试。

#### D58 离线摆渡（模式 D）

> **已确认：① 取消。** 平台要求 Agent 与 Server 保持双向实时长连接，只保留 A（Agent 拨出）、B（Server 拨入）两种在线模式（MVP）和 C（中继，按需）。

- 理由：模式 D 靠介质摆渡任务包和结果包，Agent 收不到调试请求和取消指令，在线调试、AI 自动测试、测绘目标测试都用不了，节点页也显示不出在线状态——与这一版确认的三条主线都矛盾。
- 物理隔离、完全没有网络连接的环境，改为在隔离区内单独部署一套平台（1.4 节、4.1 节）。
- 「双向实时」写入非功能需求（1.2 节）：Server 随时下发作业、调试、取消和配置，Agent 随时上报心跳、事件和请求记录，三种模式共用同一条 gRPC 双向流，没有轮询（4.2 节）。

### 18.12 v1.1 新增（已确认）

2 项都在 2026-12-06 确认，都采用推荐，选项见 18.1 节。它们来自按四条主线核对 v1.0 细节时发现的问题（[04 设计核对报告](design/04-设计核对报告.md) 第 18 节）。

#### D59 做不到 L4 的 Windows Agent 能否测试测绘目标

> **已确认：① 不能。** 测绘目标只派给启用了 L4 并自检通过的公网 Agent；做不到 L4 的 Windows Agent（D41）在选择框中置灰并说明原因（8.16.4 节）。

- 理由：D56 对测绘目标的控制有一层是 L4 临时放行，这类 Agent 没有 L4，这层控制就不存在；测绘目标又多是第三方公网主机。
- D41 的例外仍然适用于 javascript：这类 Agent 可以放在公网区域、被授权 javascript，只是不接受测绘目标。

#### D60 AI 生成指纹时测试通过的标准

> **已确认：① 按命中比例。** POC 仍是任一目标命中即通过；指纹要求能连通的目标中至少 80% 命中，比例可以在生成时调整（8.14.3 节）。

- 理由：一台命中足以证明 POC 能用，其他目标可能已经修补；指纹要覆盖这个产品的多数实例，只命中一两台说明规则太窄。
- 不要求全部命中：测绘数据里常混有不是这个产品的主机，要求全中会让循环停不下来。
- 「能连通」指拿到了响应的目标；连不上、被拦截的不计入分母。

### 18.13 v1.2 新增（已确认）

3 项都在 2026-12-06 确认，选项见 18.1 节。它们来自深入核对四条主线时发现的空白（[04 设计核对报告](design/04-设计核对报告.md) 第 20 节）。D63 采用推荐，D61、D62 与推荐不同。

#### D61 请求测试能否用测绘目标

> **已确认：③ 可以，不限模式和方法**（推荐是 ① 只允许 URL 模式的 GET / HEAD）。

- 典型用法：测绘查到某个产品的主机 → 在请求测试页发请求看响应 → 一键生成指纹骨架（03 RQ-05）。
- 仍然需要：「测试测绘目标」权限、未过期的授权（目标必须在授权列表中，Raw 模式按实际连接的地址和端口判断）、启用了 L4 的公网 Agent（D59）；L1、L2、L4 照常生效。
- 与推荐的差别：D56 的「只允许无害探测」对请求测试不再成立，有权限的人可以向第三方主机发 POST、Raw 等任意报文。对策是这项权限默认只有管理员有，审计记授权 ID 和完整 URL（Raw 模式记请求行），残余风险记入 R21。

#### D62 AI 自动测试的「通过」是否要求没有弱匹配器警告

> **已确认：② 不要求，只看命中**（推荐是 ① 要求）。

- 通过标准保持 D57、D60：POC 任一目标命中，指纹按命中比例。
- 风险：模型为了命中可能把匹配条件放宽到「只看状态码」这类弱匹配器，测试命中但实际会误报。拦截点在后面：lint 的弱匹配器警告（NL06、GL11）出现在结果的剩余问题和问题面板中；警告默认让变更集转人工审核（D37），审核策略也可以打开「含 AI 生成或修改的版本」风险项（8.8 节）。

#### D63 命中的调试是否保存命中的请求和响应

> **已确认：① 保存命中的那一条。**

- nuclei 取命中事件（`ResultEvent`）中的请求和响应；gxx 取命中证据所在的那条 `Exchange`，多个子规则命中时每个子规则一条。各截断到 64 KiB，与批量结果的证据相同，脱敏规则相同（12.6 节）。
- 存在 `debug_runs` 中，随调试摘要保留 30 天；被用作测试证据的不清理（8.8 节）。
- 用处：审核人在测试证据旁能看到「到底命中了什么」；请求记录过期后，AI 的调试分析和 `get_debug_record` 仍能用它（8.14.3 节）。没有命中的调试仍然只保存摘要。

### 18.14 v1.3 新增（已确认）

7 项都在 2026-12-07 确认，选项见 18.1 节。你要求「需要我决策的地方给我选项让我完成决策」，于是把此前「待你提供」的 POC 编写规范（D30）和测绘数据源（V15）拆成选项；你同时提出 POC 与指纹联动、规则导出和 gxx 新版本适配（[04 设计核对报告](design/04-设计核对报告.md) 第 22 节）。

#### D64 POC 编写规范的内容

> **已确认（逐项）**：11 项中 8 项采用推荐，目录、匹配条件、作者 3 项与推荐不同。落实为 NS01–NS13（8.7 节），完整条文见 05 第 5 节。

| # | 条目 | 你的选择 | 推荐 |
|---:|---|---|---|
| 1 | 目录 | 按厂商 / 产品分目录（与推荐不同） | 与官方库一致：按协议 / 类别 / 年份 |
| 2 | 厂商目录放在哪一层 | 统一放在 `custom/` 下；不针对具体产品的放 `custom/generic/<漏洞类型>/` | 同左 |
| 3 | 厂商、产品的命名 | 与产品库的产品键一致 | 同左 |
| 4 | 必填字段 | `name`、`author`、`severity`、`description`；CVE 另需 `reference` 和 `cve-id`、`cwe-id`、`cvss-metrics`、`cvss-score`；CNVD 等另需 `reference` | 同左 |
| 5 | 描述语言 | 中文 | 同左 |
| 6 | 测绘语句与厂商、产品 | 针对具体产品的模板必须写 `vendor`、`product` 和至少一条测绘语句 | 同左 |
| 7 | 标签 | 按类别必带；词表外的只提示 | 同左 |
| 8 | 匹配条件 | 不额外规定，沿用 NL06（与推荐不同） | 至少两层：产品特征加漏洞证明，状态码不算一层 |
| 9 | 副作用 | 允许，但必须带 `intrusive` / `dos` | 同左 |
| 10 | 检查级别与范围 | 自研和 AI 生成的：结构类报错、内容类警告；导入的只提示 | 同左 |
| 11 | 作者 | 写团队名；改写他人模板时保留原作者（与推荐不同） | 写个人账号 |

与推荐不同的影响：

- 按厂商 / 产品分目录后，自研模板和导入的官方模板（按协议 / 类别）是两种布局；放在 `custom/` 下避开了 nuclei 的保留目录，也让自研 POC 能按目录直接关联到产品（第 10 章）。
- 匹配条件不额外规定，弱匹配只靠 NL06 警告和人工审核（D37）拦。D62（AI 自动测试只看命中）和 D65（联动时一个产品的 POC 全部会跑）都会放大弱匹配器的误报，风险记入 R18、R22。
- 作者写团队名后，YAML 里看不出个人；个人归属看平台的提交和审核记录。

#### D65 指纹联动 POC

> **已确认：② MVP，任务和在线测试都能联动**（推荐 ① 只在任务中联动）。推翻 D20 中「联动执行不排期」。

- 你的要求：「这里的 POC 需要和 gxx 的指纹做关联……例如识别是致远 OA，那么就调用致远 OA 的所有 POC 测试」。
- 设计见第 10 章：任务中一个作业分两阶段执行（6.4 节）；在线的「联动测试」是一个调试批次（02 E18）。
- 与推荐的差别：在线测试也要同时调度两个执行器、按目标展示两段结果，比只在任务中联动多一个页面和一条调试流程。

#### D66 产品 ↔ POC 的关联方式

> **已确认：① 能到产品就到产品，否则到厂商。**

- 依据：官方库 15 个致远 POC 中 14 个没写 `metadata.vendor` / `product`，只能靠 `seeyon`、`zhiyuan`、`seeyon-oa` 等标签对上；指纹产品库 2,190 个产品中只有 3 个写了 CPE。只做精确匹配，导入的 POC 几乎都关联不上。
- 规则见 10.2、10.3 节；`<厂商>.vendor-mark` 跑该厂商的全部 POC，`generic.*` 不联动。

#### D67 关联是否要人工确认

> **已确认：① 自动生效，可以人工调整。**

- 自动算出的关联立即参与联动；人工排除和补充优先于自动结果，重算时保留（10.4 节）。
- 替代了原第 10 章「元数据匹配建议人工确认、标签匹配必须人工确认」的设计。

#### D68 MVP 接入的测绘数据源

> **已确认**：国内 fofa、hunter、quake、zoomeye 国内站；国际 shodan、zoomeye 国际站；你补充「国外知名的也需要适配」，海外再加 censys（推荐）。

- 共 7 个适配器（zoomeye 国内站和国际站分开）。接口以 uncover v1.2.1 为准；zoomeye 国内站不在 uncover 中，按它的官方文档实现；censys 用 Censys 新平台接口（组织 ID 加访问令牌），模板中 25 条 `censys-query` 是旧版语法，能否原样使用待 V15（2.6 节）。
- 选的都是你手上有账号的数据源，PoC 时在「测绘数据源」中配置；其余 uncover 支持的海外源（netlas、criminalip、onyphe 等）按需增加。

#### D69 规则导出

> **已确认：① 单个直接下载、可选版本；按引擎全量导出。**

- 你的要求：「平台需要支持导出全量 POC，指纹也支持单个导出」。两种规则都能单个导出和全量导出（8.10 节）。
- 单个导出：YAML 原文直接下载（nuclei 有附属文件时打成 zip），默认导出已发布版本，也可以选历史版本或草稿；导出保密规则或草稿记审计。
- 全量导出：当前快照中全部已发布、未弃用的规则，带清单和签名。

#### D70 项目名与组件前缀

> **已确认：① RuleForge；组件和 Redis 键前缀随项目名改。** 两项都是推荐。

- 你要求给项目起名、创建目录、完成 git 初始化，并把设计文档同步过去。RuleForge 取「规则锻造台」之意：平台的核心是 POC 和指纹两类 YAML 规则的研发。
- 仓库目录 `ruleforge/`，默认分支 `main`，设计文档在 `docs/` 下。根目录的 `.gitattributes` 让文本文件统一用 LF，YAML 文件不做换行转换（与 8.1 节 Y1、8.10 节导出包的约定一致）。
- 改名：`nm-server` → `rf-server`、`nm-agent` → `rf-agent`、`nm-runner-*` → `rf-runner-*`、`nm-relay` → `rf-relay`；Redis 键前缀 `nm:` → `rf:`；Agent 协议的包名 `nm.agent.v1` → `rf.agent.v1`。文档中共改 105 处，历史章节一并改，便于检索。

---

## 附录

### 附录 A：调研来源

| 对象 | 来源 | 读过的内容 |
|---|---|---|
| nuclei | GitHub `projectdiscovery/nuclei`，tag v3.11.1（GitHub MCP） | `lib/sdk.go`、`lib/multi.go`、`lib/config.go`、`lib/sdk_private.go`、`lib/helper.go`、`lib/README.md`、`pkg/output/output.go`、`pkg/installer/versioncheck.go`、`pkg/catalog/catalog.go`、`pkg/catalog/loader/loader.go`、`pkg/templates/signer/*`、`pkg/types/types.go`、`pkg/protocols/common/protocolstate/state.go`、`pkg/protocols/common/interactsh/options.go`、`nuclei-jsonschema.json`、`go.mod`；PR #7587（并发安全引擎的单次结果回调） |
| nuclei（第 8 章补充） | 本机 Go 模块缓存中的 nuclei v3.11.1 源码 | `pkg/model/model.go`、`pkg/model/types/stringslice/*`、`pkg/templates/{parser,compile,templates,templates_utils}.go`（严格模式、导入文件、签名要求）、`pkg/templates/signer/tmpl_signer.go`（签名范围、换行统一、重新签名限制）、`pkg/utils/yaml/{yaml_decode_wrapper,preprocess}.go`（yaml.v3 包装、重复键、`# !include:`） |
| nuclei-templates、interactsh | GitHub Release | 版本与发布时间（v10.5.3、v1.4.1） |
| nuclei-templates（第 8 章统计） | v10.5.3 发布包全量（14,484 个模板） | 全库字段与写法统计；`.yamllint`、`.pre-commit-config.yml`、`.nuclei-ignore`、`.new-additions`、`templates-checksum.txt`、`TEMPLATE-CREATION-GUIDE.md` |
| nuclei（v0.5 核对补充） | 本机 Go 模块缓存中的 nuclei v3.11.1 源码 | `pkg/catalog/disk/path.go`（路径解析顺序）、`pkg/types/types.go`（附属文件沙箱）、`pkg/utils/filepath/*`（硬链接检查）、`pkg/protocols/common/protocolstate/file.go`、`pkg/catalog/config/nucleiconfig.go`（`SetTemplatesDir`、ignore 文件位置）、`pkg/templates/templates.go`（`ImportFileRefs`） |
| nuclei-templates（v0.5 核对统计） | v10.5.3 发布包 | 按可执行性归类（12.4 节）；self-contained 模板的构成；workflow 引用路径的前缀；`intrusive` 标签 706 个 |
| gxx（v0.5 核对补充） | gxx main 分支源码（同上方 gxx 行） | `pkg/runner/fingerprint.go`（规则目录递归加载）、`sdk/options.go`（`ReverseConfig` 中的 JNDI 配置） |
| gxx | GitHub `cyberspacesec/gxx`，main 分支，2026-12-04（v1.8.1；经 codeload 下载 zip） | `README.md`、`sdk/sdk.md`、`sdk/*.go`、`GXX-IDE.md`、`pkg/cel/celprogram.go`、`go.mod`；GXX IDE 前端的 `fingerForm.ts`、`ruleCatalog.ts`、`diagnostics.ts`、`exchange.ts`、`fingerHints.ts`、`monaco.ts`、`httpLanguage.ts` |
| gxx（第 8 章补充） | 同上 | `pkg/finger/{yaml,validate,product}.go`、`sdk/options.go`（`WithProductCatalog`）、`docs/指纹规则格式说明.md`、`docs/指纹数据与验证.md`、指纹核对表与标识对照表；内置库 `fingerYaml/` 全量统计（2,348 条规则） |
| nuclei（v0.6 核对补充） | 本机 Go 模块缓存中的 nuclei v3.11.1 源码 | `pkg/model/types/severity/severity.go`（取值、归一化、错误信息）、`pkg/templates/compile.go`（缺失 severity 的处理） |
| nuclei-templates（v0.6 统计） | v10.5.3 发布包 | 危害等级分布；CVSS 分数与等级的一致性；workflow 引用 `info` 模板的数量；测试样例的大小、摘要和换行（05 文档） |
| gxx（v0.6 核对补充） | gxx main 分支源码 | `pkg/finger/validate.go`（`Severity` 只用于诊断级别） |
| nuclei（v0.7 核对补充） | 本机 Go 模块缓存中的 nuclei v3.11.1 源码 | `pkg/protocols/common/expressions/{expressions,variables}.go`（`{{…}}` 的识别、编译和未解析变量）；`pkg/js/compiler/{compiler,pool}.go`（`SourceAutoMode`、`Export` / `ExportAs` 时的包装）；`pkg/protocols/javascript/js.go`（`init` 在签名有效时执行）；`pkg/tmplexec/exec.go`（`flow` 的编译）；`pkg/templates/compile.go`、`pkg/templates/signer/default.go`（默认验签列表总是包含 PD 证书）；`pkg/protocols/http/build_request.go`（`raw.Parse` 在运行时调用） |
| 依赖库（v0.7 核对） | 本机 Go 模块缓存 | gojq v0.12.17（`ParseError.Offset`）；projectdiscovery/goja（列按字节计）；dlclark/regexp2 v1.12.0（RE2 兼容模式不去掉任何特性）；go-yaml v2.4.5 与 yaml.v3 v3.0.1 的转义集合 |
| gxx（v0.7 核对补充） | gxx main 分支源码 | `pkg/finger/validate.go`（`expression-compile` 只定位到字段）、`pkg/finger/eval.go`（`{{变量}}` 直接替换） |
| cel-go | GitHub `google/cel-go`（GitHub MCP） | `common/error.go`：错误文本中的行列格式，列按字符计 |
| Monaco、monaco-yaml | GitHub `microsoft/monaco-editor`、`microsoft/vscode`、`remcohaszing/monaco-yaml`（GitHub MCP）；Context7 | YAML 的 Monarch 语法（`src/languages/definitions/yaml/yaml.ts`）；diff 编辑器的默认选项（`ignoreTrimWhitespace: true`）；`monaco.editor.tokenize`；`MarkerTag`；`maxTokenizationLineLength` 默认值；语义着色默认关闭；monaco-yaml 只为 `yaml` 语言注册 |
| nuclei-templates、gxx 内置库（v0.7 统计） | v10.5.3 发布包；gxx main 分支 `fingerYaml/` | 嵌入语法的字段、数量和 YAML 写法（自写的 Go 统计工具，用 yaml.v3 读取节点和写法）；code 模板的解释器分布；gxx 正则函数的使用次数 |
| Claude API | Claude API 参考资料（claude-api 技能，2026-12） | Go SDK `anthropic-sdk-go/v2`；Opus 5.5 的自适应思考、`effort`、强制 `tool_choice` 返回 400、thinking 块原样回传；拒答 `stop_reason: "refusal"` 与 `fallbacks: "default"`（beta `server-side-fallback-2026-07-01`）；联网工具 `web_search_20260209` / `web_fetch_20260209`；结构化输出；提示缓存；`eager_input_streaming` |
| OpenAI API | 未逐项核对 | Chat Completions、Responses 的工具调用、结构化输出和 `web_search`，实现前按官方文档核对 |
| `yaml`（npm，eemeli/yaml） | 官方文档（Context7） | CST 接口：`Parser`、`CST.visit`、`CST.setScalarValue`、`CST.stringify` |
| 前端依赖 | npm registry | vue 3.5.47、ant-design-vue 4.2.6（2024-11-11）、monaco-yaml 5.5.1 |
| gxx（v1.3 复核） | GitHub `cyberspacesec/gxx`，tag v1.8.3（2026-12-07 经 codeload 下载）；GitHub API 的发布记录 | 与 v1.8.1 逐文件比对（引擎、SDK、内置库、文档）；`sdk/sdk.md`、`sdk/metadata.go`（`ProductMatch`）、`docs/资产与跳转.md`、`docs/网络策略.md`、`docs/TLS信息与指纹.md`、`docs/附属资源.md`、`docs/网站元数据识别.md`、`docs/资源读取与实例隔离.md`、`docs/指纹数据与验证.md`；`pkg/runner/navigate.go`（JARM 开关）；`fingerYaml/` 中的 `vendor-mark`、`generic.*` 和 `signal` 产品 |
| nuclei、uncover（v1.3 核对） | 本机 Go 模块缓存 | nuclei `pkg/templates/parser_validate.go`（引擎只要求 `id`、`name`、`author`，ID 的正则）、`pkg/catalog/config/{nucleiconfig,template}.go`（`github/`、`gitlab/`、`s3/`、`azure/` 保留目录，建索引时跳过）、`lib/sdk.go`（`LoadTargets` 的协议探测）；uncover v1.2.1 `sources/agent/*`（各海外数据源的接口；censys 通过 `censys-sdk-go`） |
| nuclei-templates（v1.3 统计） | v10.5.3 发布包 | `TEMPLATE-CREATION-GUIDE.md`；致远等国内产品模板的 `metadata` 与标签写法；`http/cnvd/` 的目录与 ID；漏洞类型标签的数量 |
| 依赖兼容性 | 本机实测（附录 B） | go1.27.4 windows/amd64 |

### 附录 B：依赖兼容性实测（可复现）

探针程序（`main.go`）同时引用两个 SDK：gxx 在内存规则上做校验并创建引擎；nuclei 引用并发安全引擎的构造函数和若干选项。这样两边的核心包都会进入编译。

```go
package main

import (
	"context"
	"fmt"
	"testing/fstest"

	gxx "github.com/cyberspacesec/gxx/sdk"
	nuclei "github.com/projectdiscovery/nuclei/v3/lib"
	"github.com/projectdiscovery/nuclei/v3/pkg/output"
)

const fingerRule = `id: compat-probe
info:
  name: compat probe
  author: probe
rules:
  r0:
    request:
      method: GET
      path: /
    expression: response.status == 200
expression: r0()
`

func main() {
	ctx := context.Background()
	diags := gxx.ValidateRule([]byte(fingerRule), gxx.ValidateOptions{})
	fmt.Println("gxx diagnostics:", len(diags))
	ge, err := gxx.NewEngine(ctx, gxx.WithRuleFS(fstest.MapFS{"r.yaml": {Data: []byte(fingerRule)}}, "."))
	if err != nil {
		fmt.Println("gxx engine error:", err)
	} else {
		fmt.Println("gxx fingers:", ge.FingerCount())
		_ = ge.Close()
	}
	var _ func(context.Context, ...nuclei.NucleiSDKOptions) (*nuclei.ThreadSafeNucleiEngine, error) = nuclei.NewThreadSafeNucleiEngineCtx
	_ = nuclei.WithResultCallback(func(*output.ResultEvent) {})
	_ = nuclei.DisableUpdateCheck()
	fmt.Println("nuclei symbols linked")
}
```

```bash
go mod init compatcheck
go get github.com/projectdiscovery/nuclei/v3@v3.11.1 github.com/cyberspacesec/gxx@v1.8.1
go mod tidy
go build .     # 失败：tlsx v1.2.2 ja3.go — NextProtoNeg undefined（2.5 节）

# W1：升级 tlsx（在原 go.mod 的副本上执行）
go get github.com/projectdiscovery/tlsx@v1.5.1 && go build .     # 成功，连带升级 14 个依赖

# W2：回退 zcrypto（在原 go.mod 的副本上执行）
go mod edit -replace=github.com/zmap/zcrypto=github.com/zmap/zcrypto@v0.0.0-20240803002437-3a861682ac77
go build .     # 成功
```

查看依赖来源：`go mod graph | grep " github.com/zmap/zcrypto@"`。结果显示 rawhttp v0.3.0、fastdialer v0.5.26、utils v0.11.10 都要求 zcrypto 2026-09-06，nuclei v3.11.1 要求 2024-08-03，tlsx v1.2.2 要求 2023-11-06。

**分开构建（对应 P2）**：只含 nuclei 的探针解析出的 tlsx v1.2.2、rawhttp v0.1.91、fastdialer v0.5.14、zcrypto 2024-08-03，与 nuclei v3.11.1 的 go.mod 完全一致；只含 gxx 的探针使用 rawhttp v0.3.0。两者都编译成功。

**二进制体积**（windows/amd64，go1.27.4；「裁剪」指 `-ldflags "-s -w"`）：

| 构建 | 未裁剪 | 裁剪后 |
|---|---:|---:|
| 只含 nuclei SDK | 135.7 MiB | 104.2 MiB |
| 只含 gxx SDK | 26.3 MiB | 19.2 MiB |
| 两者合并（W2） | 150.7 MiB | 115.5 MiB |

P2 下两个执行器裁剪后合计约 123 MiB，比合并构建多约 8 MiB（约 7%），此外还要加上 rf-agent 主程序本身（未测）。

### 附录 C：术语

| 术语 | 含义 |
|---|---|
| Agent（rf-agent） | 部署在各网络中、实际对目标发包的执行节点 |
| 执行器（Runner） | Agent 或 Server 上承载某个引擎 SDK 的子进程，例如 rf-runner-nuclei、rf-runner-gxx（P2） |
| 快照（Snapshot） | 一次发布的规则全集清单：内容按 sha256 寻址，清单由平台签名，Agent 差量同步、原子切换 |
| 网络区域（Zone） | 描述网络可达性的一等概念：范围上限、网络位置（内网 / 公网）、OOB 配置、出网能力、默认策略 |
| 保密规则 | 分级为 `confidential` 的规则：只有提交人、负责人、管理员和有「查看保密规则」权限的角色能看到（D26）；不影响下发 |
| 危害等级 | POC 的 `info.severity`，只允许超危、高危、中危、低危四级（D31，8.13 节） |
| 自动审核 | 检查没有问题、测试通过的变更集自动通过并发布（D28，8.8 节） |
| AI 助手 | Server 上的生成、检查、修复和调试结果分析功能；模型只产出草稿和建议，生成后的在线测试由平台在用户指定的目标上执行（8.14 节，D57） |
| 模式 A / B / C | Agent 拨出 / Server 拨入 / Relay 会合（4.1 节）；三种都是双向实时连接。原模式 D（离线摆渡）已取消（D58） |
| 测绘目标 | 按测绘语句从网络空间测绘平台查到的候选目标，只用于给规则做在线测试，不做资产台账（8.16 节，D55） |
| 测绘授权（临时放行） | 对勾选的测绘目标按 `host:port` 生成的带有效期的放行，需要「测试测绘目标」权限和授权依据，作用于 L1、L2、L4（D56，8.16.4 节） |
| 自动测试（AI） | AI 生成规则后，平台在用户预先指定的 Agent 和目标上在线测试，并让模型按结果修正到命中（D57，8.14.3 节） |
| 调试批次 | 一次运行对多个目标执行同一条草稿：一个批次一个 `batchId`、占一个调试槽，每个目标一条 `debug_runs`（`runId`）（02 E02） |
| 能连通 | 调试时这个目标至少返回了一个响应（HTTP 任意状态码，或 TCP / TLS 连接建立并收到数据）；「连不上」「被策略拦截」的目标不算，D60 的命中比例只在能连通的目标中计算 |
| 指纹联动 | 指纹识别出产品后，自动对同一个目标跑这个产品关联的 POC；任务和在线测试都能用（D65，10.5 节） |
| 关联词 | 用来在 POC 的标签、名称、元数据和目录中认出某个产品或厂商的词：产品键的两段、产品名、厂商名、别名，以及手工补充的拼音、简称（D66，10.2 节） |
| 厂商级关联 | POC 只能认出厂商、认不出具体产品时，关联到该厂商的全部产品（D66） |
| OOB | 带外交互（反连）检测，nuclei 依赖 interactsh |
| MVS | Go 模块的最小版本选择算法：一次构建中每个模块只保留一个版本，取各依赖方要求的最高版本 |
| L1–L4 | 目标范围控制的四层：Server 入口、Agent 复核、引擎策略、操作系统防火墙（12.5 节） |
| 嵌入语法 | YAML 字段的值本身是另一种语言：nuclei 的 DSL、`{{…}}` 表达式、正则、jq、XPath、原始 HTTP 报文、JavaScript，gxx 的 CEL 等（8.15 节） |
| 位置映射 | 标量解码后的每个字符在原文中的位置，用来把引擎给出的位置换算成文件中的行列（8.15.3） |
| 语义着色 | 编辑器在词法着色之上，按解析结果给代码着色；平台用它给嵌入语法着色（8.15.5） |
