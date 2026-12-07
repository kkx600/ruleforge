# 05 nuclei 测试样例

> 文档集：[README](../README.md) · [01 总体架构](01-总体架构.md) · [02 执行逻辑](02-执行逻辑.md) · [03 功能设计](03-功能设计.md) · [04 设计核对报告](04-设计核对报告.md) · **05 nuclei 测试样例**
>
> D24、D30 确认：POC 的 YAML 由平台自己设计（nuclei 格式 + 平台编写规范），从 nuclei 官方库挑几个模板作为格式测试。本文从 nuclei-templates v10.5.3（对应引擎 nuclei v3.11.1）中挑出 20 个模板和它们引用的 3 个附属文件，说明每个样例用来测试什么，并给出平台编写规范的定稿（第 5 节，D64）。版本：v1.3（2026-12-07）。

## 1. 选取原则

- **覆盖格式特征**：平台处理 nuclei YAML 时要关注的特征都至少有一个样例，包括各协议、`flow`、payloads 与 helpers、raw 请求、workflow 的目录引用、签名、CRLF 换行、self-contained、当前不能执行的协议，以及危害等级的反例。
- **体积小、结构清楚**：432–3,432 字节，便于人工核对。
- **危害等级**：除反例 #19（`info`）外，都在四级之内。#20 在四级之内，但与 CVSS 分数不一致，用来测试 NL16。
- **签名**：除 workflow（#6）外，全部带 ProjectDiscovery 的签名（PD 签名）。
- **有副作用的模板**：#2、#14 带 `intrusive` 标签，用来测试任务中的默认排除和二次确认。调试时只对授权范围内的靶标运行。

## 2. 样例清单

路径相对于官方库根目录。导入平台时保持这个相对路径（方案 8.10 节）。

| # | 路径 | 协议与特征 | 危害等级 | 字节 | sha256 前 12 位 | 用来测试 | 能否执行 |
|---:|---|---|---|---:|---|---|---|
| 1 | `http/cves/2014/CVE-2014-2323.yaml` | http raw；`unsafe: true`；分类信息完整（CVSS 3.1，9.8） | 超危 | 1,680 | `accaab538fb3` | 基本的导入与解析；`unsafe: true` 属于高危特征（NL07），自动审核默认转人工（D38） | MVP |
| 2 | `http/cves/2018/CVE-2018-16167.yaml` | http raw；`{{interactsh-url}}`；`intrusive` 标签 | 超危 | 1,713 | `ce0164ddc485` | 区域没有 OOB 时记为「无法验证（无 OOB）」；任务中默认不选，勾选时二次确认；巡检跳过；`intrusive` 属于高危特征，自动审核默认转人工（D38） | MVP（区域需要 OOB） |
| 3 | `http/default-logins/druid/druid-default-login.yaml` | http raw + `flow`；payloads（`attack`） | 高危 | 1,169 | `79a372a01d1e` | `flow` 的解析，以及调试时的请求记录 | MVP |
| 4 | `http/misconfiguration/gitlab/gitlab-api-user-enum.yaml` | payloads 引用 `helpers/wordlists/numbers.txt`；`stop-at-first-match`；`max-request: 100` | 中危 | 1,166 | `191c0c1b5257` | 附属文件的依赖闭包和复制物化；预估请求量 | MVP |
| 5 | `http/default-logins/ibm/ibm-mfp-default-login.yaml` | CRLF 换行（3.1 节）；extractors；payloads | 超危 | 2,278 | `d0406ad27ead` | 按字节保存；编辑器保持原换行；验签；`body_sha256` | MVP |
| 6 | `workflows/micro-focus-workflow.yaml` | workflow：引用一个目录和两个文件 | —（workflow 没有等级） | 336 | `3399fdf9609f` | 导入时的依赖闭包；L5 引用检查（NL09）；workflow 调试 | MVP |
| 7 | `http/default-logins/UCMDB/ucmdb-default-login.yaml` | #6 引用的目录中唯一的模板；payloads | 高危 | 1,276 | `dec71bdbb74f` | 同 #6 | MVP |
| 8 | `http/cves/2020/CVE-2020-11853.yaml` | 被 #6 引用；`path` 请求 | 高危 | 2,089 | `88f4d9ceeeb7` | 同 #6 | MVP |
| 9 | `http/cves/2020/CVE-2020-11854.yaml` | 被 #6 引用；`path` 请求 | 超危 | 2,159 | `442d389bc2ca` | 同 #6 | MVP |
| 10 | `network/cves/2020/CVE-2020-9365.yaml` | network（`tcp:`）；dsl、regex 提取器 | 中危 | 1,434 | `133107cc614d` | network 协议 | MVP |
| 11 | `dns/elasticbeanstalk-takeover.yaml` | dns；CVSS 3.0，7.2 | 高危 | 2,020 | `a97dfaf7d231` | dns 协议 | MVP |
| 12 | `ssl/expired-ssl.yaml` | ssl；dsl | 低危 | 858 | `23e2fa79491a` | ssl 协议 | MVP |
| 13 | `javascript/default-logins/mysql-default-login.yaml` | javascript；引用两个 helpers 字典 | 高危 | 1,101 | `0c41f1eb9101` | javascript 授权、L4 门禁、签名校验；附属文件；javascript 属于高危特征，自动审核默认转人工（D38） | MVP（Agent 被授权 javascript 且 L4 自检通过，或是 D41 例外的 Windows Agent） |
| 14 | `http/cves/2023/CVE-2023-6329.yaml` | http 与 javascript 混用，由 `flow` 编排；`variables`；`intrusive` 标签 | 超危 | 3,432 | `ef1d09905a3f` | 含 javascript 的多协议模板按 javascript 的条件派发；自动审核默认转人工（D38）；嵌入语法最多的样例（`variables` 和 `args` 中的 `{{…}}`、`flow`、javascript、原始 HTTP），用于语法检查与着色 | 同 #13 |
| 15 | `code/misconfiguration/dns-axfr-enabled.yaml` | code | 中危 | 1,007 | `aa8b0c7c4bcb` | 可执行性标记；签名状态；code 模板的人工审核（一名审核人，D40） | 阶段 2 |
| 16 | `headless/vulnerabilities/retool/retool-dom-xss.yaml` | headless | 高危 | 1,337 | `6d20825680ba` | 可执行性标记 | 阶段 2 |
| 17 | `http/credential-stuffing/cloud/gitea-login-check.yaml` | `self-contained: true`，请求发往第三方服务 | 超危 | 1,020 | `62db36cc2cb7` | 只管理、不执行（D22） | 不执行 |
| 18 | `file/keys/twilio-api.yaml` | file | 高危 | 432 | `ebba5f9fca2e` | 不开放的协议 | 不执行 |
| 19 | `dns/spf-record-detect.yaml` | `severity: info` | 反例 | 667 | `245fc43b144c` | NL15：导入时必须改级或跳过 | 改级后同 dns |
| 20 | `http/misconfiguration/redis-exporter-metrics.yaml` | 标为 `low`，CVSS 3.0 分数 5.3 | 低危 | 1,053 | `d70be228a7b2` | NL16 警告；自动审核默认转人工 | MVP |

附属文件：

| 路径 | 字节 | 行数 | sha256 前 12 位 | 被引用 |
|---|---:|---:|---|---|
| `helpers/wordlists/numbers.txt` | 292 | 100 | `93d4e5c77838` | #4 |
| `helpers/wordlists/mysql-users.txt` | 64 | 9 | `83d2b4913a0a` | #13 |
| `helpers/wordlists/mysql-passwords.txt` | 187 | 20 | `39a3afe6f90a` | #13 |

三个文件都是 LF 换行，末尾有换行。

## 3. 需要注意的细节

### 3.1 换行与签名（#5）

- `ibm-mfp-default-login.yaml` 共 72 行。第 1–70 行以 CRLF 结尾；第 71 行（签名行之前的最后一行）只以 LF 结尾；第 72 行是签名行 `# digest: …`（193 字节），文件末尾没有换行。也就是说，原文是 CRLF，签名行是用 LF 接上去的。
- 平台按字节保存和下发（Y1），编辑器保存时保持原来的换行（ED-01）。修改其中一行后，diff 只能显示这一行的变化，不能把整个文件变成 LF。
- nuclei 验签时取最后一个 `# digest:` 之前的内容作为正文，先去掉首尾空白，再把 CRLF 统一成 LF（方案 8.2 节）。所以这个文件的 PD 签名有效，导入预览中签名状态应为 `pd`。
- `body_sha256` 去掉签名行和首尾空白后计算，不统一换行。测试证据和审核都绑定它（8.8 节），所以发布时补签名不会让测试失效。

### 3.2 workflow 与依赖闭包（#6–#9）

- `micro-focus-workflow.yaml` 引用三处：`http/default-logins/UCMDB/`（目录，按路径前缀匹配，目前只有 #7 一个模板）、#8、#9。
- 导入预览中选中这个 workflow 时，自动带上它引用的模板（依赖闭包，方案 8.10 节）。只导入 workflow、不导入被引用的模板时，L5 报 NL09。
- 引用按模板根目录的相对路径解析（N2），所以导入后不能改路径。
- 被引用的三个模板分别是高危、高危、超危，所以这个 workflow 可以原样导入。作为对照，官方 207 个 workflow 中有 199 个引用了 `info` 或 `unknown` 模板，不能原样导入（方案 8.13 节）。

### 3.3 附属文件（#4、#13）

- 两个模板的 `payloads` 引用 helpers 字典。导入时依赖闭包带上这些字典；Agent 物化快照时，附属文件必须复制，不能硬链接（N2）。
- #13 是 javascript 模板，执行条件是：Agent 被授权 javascript、L4 自检通过、模板签名有效（方案 12.4 节）。
- #4 声明了 `max-request: 100`，预估请求量按它计算（[04 核对报告](04-设计核对报告.md) D-46）。

### 3.4 危害等级的反例（#19、#20）

- #19 `spf-record-detect.yaml` 写的是 `severity: info`。导入预览中报 NL15 错误，必须改成四级之一，或者跳过。改级会改变正文，PD 签名随之失效；dns 模板去掉签名行即可（D-38）。官方库中这类模板有 5,414 个，大多是检测和信息收集。
- #20 `redis-exporter-metrics.yaml` 标为 `low`，但 CVSS 3.0 分数 5.3 落在中危区间，NL16 报警告。审核策略默认不允许警告（D37），所以只提交这个模板时，变更集转人工审核。

### 3.5 当前不能执行的样例（#15–#18）

| # | 协议 | 原因 |
|---:|---|---|
| 15 | code | 阶段 2 开放；开放后要求 Agent 被授权、L4 自检通过（D41 的 Windows 例外不适用，D46）、签名有效，发布需要一名审核人人工审核（D40） |
| 16 | headless | 阶段 2 开放 |
| 17 | self-contained | 请求发往第三方服务（gitea.com），与输入的目标无关，只管理、不执行（D22） |
| 18 | file | 读取的是 Agent 本机的文件，不开放 |

这些模板照常导入、校验、审核和导出，但任务和调试中不可选，导入预览中标为不可执行。没有 Agent 能测试它们，所以包含它们的变更集不能自动通过，转人工审核（方案 8.8 节）。

## 4. 用法

| 用途 | 做法 | 期望结果 |
|---|---|---|
| 导入（E10） | 把 20 个模板和 3 个附属文件按原相对路径打成 tar.gz 上传 | 导入预览：#19 报 NL15 错误；#20 报 NL16 警告；#15、#16 标为阶段 2 才能执行，#17、#18 标为不执行；#2、#14 标为 `intrusive`；签名状态除 #6 外都是 `pd`；选中 #6 时自动带上 #7–#9，选中 #4、#13 时自动带上对应的字典 |
| 编辑与保存（E01） | 在编辑器中修改 #5 的一行并保存 | 只有这一行变化，其余行仍是 CRLF |
| 调试与测试证据（E02、E05） | 对能命中的靶标调试 #1、#3、#10–#12 等 | 调试记录带上 `body_sha256` 和引擎版本；之后只改 `info` 段时不需要重新测试；命中的调试保存命中的请求和响应，审核时可以查看（D63） |
| 自动审核（方案 8.8 节） | 分别提交：一个检查没有警告、有命中的正例测试、不含高危特征的普通协议样例；#20；#1 | 第一个自动通过；#20 因 NL16 警告转人工（D37）；#1 即使检查没有问题、测试通过，也因 `unsafe: true` 转人工（D38） |
| 语法检查与着色（方案 8.15 节） | 打开 #5、#10、#14 查看着色；再做三处修改：#14 的 `{{rand_base(8)}}` 改成 `{{rand_bse(8)}}`，#10 的正则改成 `Pure-FTPd ([0-9.]+`，删掉 #14 的 javascript 中的一个括号 | #14 的 `{{…}}`、`flow`、javascript 和原始 HTTP 报文分别着色，#10 的 hex 和 DSL 着色；停止输入 800 毫秒后出现 SX02（建议 `rand_base`；引擎对这种错误不报错，运行时以「未解析变量」跳过请求）、SX03、SX08，都定位到字符；#5 是 CRLF 文件，定位不偏移；改回后诊断消失 |
| AI 示例（方案 8.14.7 节） | 选 2–3 个结构清楚的样例，放进 AI 系统提示的示例 | 按 D64 改写这些示例：放到 `custom/<厂商>/<产品>/`，描述改为中文，`author` 改为团队名 |
| 回归集（方案 14.4 节） | 平台的导入、校验、签名、调试、自动审核的测试都使用这组样例 | — |

能命中这些模板的靶标环境不在本文范围内。

## 5. 编写规范（D30、D64）

规范的内容由 D64 逐项确定（2026-12-07，方案 18.14 节）。下表每一条列出规定、官方库 v10.5.3 的现状和检查方式，检查编号见方案 8.7 节。自研和 AI 生成的模板：结构类条款为错误（不能提交），内容类条款为警告（D37 下转人工审核）；按需导入的模板只提示，不影响自动审核。

| # | 条目 | 规定（D64） | 官方库的现状 | 检查 |
|---:|---|---|---|---|
| 1 | 目录 | 自研模板放在 `custom/<厂商>/<产品>/<ID>.yaml`，不针对具体产品的放在 `custom/generic/<漏洞类型>/<ID>.yaml`；厂商、产品取产品库的产品键（如 `seeyon.oa` → `custom/seeyon/oa/`）；导入的模板保持原路径 | CVE 模板 99.9% 放在 `<协议>/cves/<年份>/` 下。`github/`、`s3/`、`azure/`、`gitlab/` 是 nuclei 保留的目录名，不能作为顶层目录 | NS01（错误） |
| 2 | 文件名与 ID | 文件名等于 ID；CVE、CNVD 等编号类用大写编号（`CVE-2026-12345`），其余用小写字母、数字和连字符，写成「厂商-产品-漏洞类型」 | 96.3% 的文件名等于 ID；65.4% 的 ID 是小写字母、数字加连字符；CVE 模板的 ID 是大写的 `CVE-年份-编号` | NS02（错误）、NL01 |
| 3 | 必填字段 | `name`、`author`、`severity`、`description` 必填；`remediation`、`impact` 选填 | `description` 89.0%、`reference` 79.4%、`remediation` 41.1%、`impact` 39.9% | NS03（错误） |
| 4 | 分类信息 | CVE 模板必填 `reference` 和 `cve-id`、`cwe-id`、`cvss-metrics`、`cvss-score`；CNVD 等其他编号的必填 `reference`；`epss-score`、`cpe` 选填 | 4,875 个 CVE 模板中：`cve-id` 95.5%、`cwe-id` 91.9%、`cvss-score` 95.2%、`epss-score` 97.0%、`cpe` 68.3% | NS03（错误） |
| 5 | 危害等级 | 四级，按方案 8.13 节判定，可以结合实际影响调整 | 四级与 CVSS 区间的对应见方案 8.13 节；官方库有 134 个模板的等级与 CVSS 分数不一致 | NL15、NL16；判定细则放进 AI 检查 |
| 6 | metadata | 针对具体产品的模板必须写 `vendor`、`product`（与目录一致）和至少一条已接入数据源的测绘语句（`fofa-query`、`hunter-query`、`quake-query`、`zoomeye-query`、`shodan-query`、`censys-query`）；`max-request` 由平台计算；`verified` 不要求 | `max-request` 85.6%、`vendor` 和 `product` 约 46%、`verified` 53.9%、`fofa-query` 27.7%、`shodan-query` 44.2%（另有 `zoomeye-query` 63 个、`censys-query` 25 个、`hunter-query` 20 个，`quake-query` 没有） | NS07（警告）、NL05 |
| 7 | 标签 | CVE 带 `cve`、`cve<年份>`，CNVD 带 `cnvd`、`cnvd<年份>`；至少一个漏洞类型标签（如 `rce`、`sqli`、`lfi`、`xss`、`ssrf`、`unauth`、`default-login`）；带厂商、产品标签；有副作用的带 `intrusive`，可能让服务不可用的带 `dos`，用 OOB 的带 `oast`；词表外的标签只提示 | 99.4% 的 CVE 模板带 `cve` 和 `cve<年份>` | NS08（警告）、NS09（提示） |
| 8 | 请求 | 只用 `{{BaseURL}}`、`{{RootURL}}`、`{{Hostname}}` 等变量，不写死地址；多条路径的探测加 `stop-at-first-match: true`；`unsafe: true` 只在必须发送畸形报文时使用 | — | NS12（警告）；其余放进 AI 检查 |
| 9 | 匹配条件 | 不额外规定（D64 第 8 项，与推荐的「至少两层」不同） | NL06 已检查弱匹配器 | NL06（警告） |
| 10 | 安全 | 优先无害检测；需要写入、上传等副作用时允许，但必须带 `intrusive`（可能让服务不可用的带 `dos`）：按 D38 转人工审核，不能用于测绘目标，指纹联动时默认不跑；执行命令只用无害命令（如输出随机串）；上传的测试文件能删的要删 | 706 个模板带 `intrusive`，12 个带 `dos` | NS10（警告）、NL07；其余放进 AI 检查 |
| 11 | OOB | 只用 `{{interactsh-url}}`，并带 `oast` 标签 | — | NS11（警告） |
| 12 | 附属文件 | 自研的字典、载荷放在 `custom/helpers/<用途>/`；可以引用已导入的官方 helpers | — | NS05（错误） |
| 13 | 格式 | 两个空格缩进、LF 换行、UTF-8 不带 BOM、没有行尾空白 | 14,484 个 YAML 文件中有 35 个用 CRLF（如 #5），没有带 BOM 的 | NS04（错误）、YC01、NL10 |
| 14 | 签名 | 不手写 `# digest:` 行；javascript 和 code 模板由平台在发布时签名 | 除 workflow 外都有 PD 签名 | 发布流程已保证；NL11 |
| 15 | 作者与来源 | `author` 写团队名（系统设置中配置）；改写他人或官方模板时保留原作者、追加团队名 | 全部模板都有 `author` | NS13（警告） |
| 16 | 保密 | 0day、客户专用的规则标为保密（D26） | — | 只能人工判断；AI 检查时提醒 |
| 17 | 描述语言 | `name`、`description`、`impact`、`remediation` 用中文；`name` 写成「厂商 产品 - 漏洞类型」 | 官方库用英文；官方指南的 `name` 写法是「Vendor Product - Vulnerability Type」 | NS06（警告） |

按规范写的自研 POC（请求和匹配条件略）：

```yaml
# custom/seeyon/oa/seeyon-oa-fileupload-rce.yaml
id: seeyon-oa-fileupload-rce

info:
  name: 致远 OA - 任意文件上传
  author: xx-sec                    # 团队名，在系统设置中配置
  severity: critical
  description: 致远 OA 的上传接口没有校验文件类型，攻击者可以上传任意文件并执行代码。
  metadata:
    vendor: seeyon                  # 与目录、产品库的产品键 seeyon.oa 一致
    product: oa
    fofa-query: app="致远互联-OA"
    max-request: 2                  # 平台计算
  tags: seeyon,oa,fileupload,rce,intrusive
```

落实：

1. 能机器检查的条款写成 NS01–NS13（方案 8.7 节）。
2. 其余条款放进 AI 检查的系统提示（方案 8.14.7 节）。
3. 用本文的样例做回归：按规范改写后的样例（放到 `custom/<厂商>/<产品>/`、描述改为中文、`author` 改为团队名）应全部通过 NS 检查；原样导入时只有提示。
