# RuleForge

POC & 指纹管理平台。平台的核心资产是 nuclei POC 模板和 gxx 指纹规则这两类 YAML 规则，围绕它们提供：

- AI 一键生成规则，生成后自动在线测试并修正到命中；
- 在线调试测试（单个或多个目标）；
- 从网络空间测绘平台取目标做在线测试；
- 指纹联动 POC：识别出产品后，自动跑这个产品关联的 POC；
- Agent 与 Server 双向实时通信，Agent 部署在内网或公网，负责对目标执行规则。

## 当前状态

设计完成（设计文档 v1.3，决策 D1–D70 已全部确认），下一步是 PoC 验证（V1–V15）。

## 目录

| 路径 | 内容 |
|---|---|
| [docs/](docs/README.md) | 设计文档：架构设计方案、总体架构、执行逻辑、功能设计、设计核对报告、nuclei 测试样例 |

## 技术栈

Go 1.27 · PostgreSQL · Redis · Vue 3 + Ant Design Vue · nuclei v3.11.1 SDK · gxx v1.8.3 SDK

## 组件

| 组件 | 说明 |
|---|---|
| `rf-server` | 管理面：API、调度、校验、快照、AI 助手、测绘对接 |
| `rf-agent` | 执行节点：在内网或公网对目标运行规则 |
| `rf-runner-nuclei`、`rf-runner-gxx` | 两个引擎各自的执行器子进程（两个 SDK 不能编译进同一个 Go 模块） |
| `rf-relay` | 中继（模式 C），按需部署 |
