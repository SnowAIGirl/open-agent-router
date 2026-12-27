<div align="center">

<img src="assets/logo.png" alt="Open Agent Router" width="480"/>

<br/>

# Open Agent Router (OAR)

### 一套本地控制面，统一驾驭你电脑里的所有 AI 编程 Agent

**智能模型路由与 429 自动容灾、跨协议转换、多 Agent 统一会话工作台、Git Diff 审阅、可视化 DAG 工作流与微信/API 远程编排 — 全部本地运行在单个端口（`:26969`）。**

<br/>

[![Version](https://img.shields.io/github/v/release/SnowAIGirl/open-agent-router?color=blue&label=version)](https://github.com/SnowAIGirl/open-agent-router/releases)
[![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Linux%20%7C%20Windows-lightgrey)](https://github.com/SnowAIGirl/open-agent-router/releases)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Website](https://img.shields.io/badge/Website-open--agent--router.com-blue)](https://www.open-agent-router.com)

<br/>

[English](./README.md) · **简体中文** · [한국어](./README.ko.md) · [官网](https://www.open-agent-router.com/zh-CN/)

</div>

---

## ⚡ 为什么选择 Open Agent Router？

| 核心能力 | 原生 CLI 各自为战 | 纯配置切换工具 | **Open Agent Router** |
| :--- | :---: | :---: | :---: |
| 多账号 Key 池与 429 限流自动故障转移 | ❌ | ⚠️ 需手动切换 | ✅ 权重轮询 + 冷却自动切换 |
| 跨协议自动转换（OpenAI ↔ Anthropic ↔ Gemini） | ❌ | ⚠️ 部分支持 | ✅ 零配置自动适配 |
| 多 Agent 统一会话与历史接管工作台 | ❌ | ❌ | ✅ 实时流式输出 + `⌘K` 命令面板 |
| 可视化 DAG 工作流 + 人工审批门禁 | ❌ | ❌ | ✅ 多 Agent + Shell + 条件分支 |
| 跨会话记忆蒸馏与团队黑板 | ❌ | ❌ | ✅ 质量门控 + ACL 权限治理 |
| 外部远程编排（HTTP API / `oar mcp` / 微信） | ❌ | ❌ | ✅ 原生内置，手机/外部系统直连 |
| 国内网络友好（自动镜像回退 / 无 Node 兜底） | ❌ | ⚠️ | ✅ 双源竞速检查 + `npmmirror` 自动重试 |

---

## 📸 v1.0.0 新版工作台实机预览

<p align="center">
  <img src="assets/screenshot-workbench.png" alt="OAR v1.0.0 Bento 指标指挥中心" width="760"/>
</p>

| Agent 路由管理卡片 | 3 数据源模型能力库（识图 / 上下文 / 推理档位） |
| :---: | :---: |
| <img src="assets/screenshot-agents.png" alt="OAR Agent 接入与路由管理" width="380"/> | <img src="assets/screenshot-models.png" alt="OAR 模型目录与能力标签" width="380"/> |

<p align="center">
  <img src="assets/screenshot-logs.png" alt="OAR 代理请求与结构化模块日志" width="760"/>
</p>

---

## 📥 下载安装

| 平台 | CLI 二进制 | 桌面端安装包 |
| --- | --- | --- |
| macOS ARM64 | [oar-darwin-arm64](https://github.com/SnowAIGirl/open-agent-router/releases/latest) | [.dmg](https://github.com/SnowAIGirl/open-agent-router/releases/latest) |
| macOS x64 | [oar-darwin-x64](https://github.com/SnowAIGirl/open-agent-router/releases/latest) | — |
| Linux x64 | [oar-linux-x64](https://github.com/SnowAIGirl/open-agent-router/releases/latest) | [.deb](https://github.com/SnowAIGirl/open-agent-router/releases/latest) |
| Windows x64 | [oar-win-x64.exe](https://github.com/SnowAIGirl/open-agent-router/releases/latest) | [.msi](https://github.com/SnowAIGirl/open-agent-router/releases/latest) |

### 一行命令极速安装 CLI

```bash
bash <(curl -fsSL https://oar-down.snow-agent.com/install.sh)
```

> 已安装的用户可直接运行 `oar update` 升级，或在桌面端点击热更新。

---

## ✨ 核心特性

- **100% 本地优先，零云端锁定**：单二进制 + 本地 SQLite 存储，API Key 永远留在你自己机器上。
- **cc-switch 风格 Agent 路由管理**：按「分组 / 账号 / 单模型 / 官方直连」秒切路由，支持一键写入或还原 Agent 原生配置；自动扫描 `nvm` / `fnm` / `volta` / `bun` / `cargo` 等多版本环境。
- **次时代 React 工作台（`/workbench`）**：
  - 全局 `⌘K / Ctrl+K` 命令面板秒切会话、项目与管理页。
  - 统一接管 **Claude Code、Codex、Antigravity、Hermes、DeepSeek Harness (`dsh`)、Kimi Code、OpenClaw** 会话，实时状态同步、Git Diff 审查、服务状态栏与 Bento 指标指挥中心。
- **智能容灾与跨协议路由**：把 DeepSeek、OpenAI、Anthropic、Gemini、中转站混编进同一个分组；遇到 429 或超时自动切换备用节点，协议差异自动转换。
- **可视化 DAG 工作流与后台任务**：把多个 Agent、Shell 脚本、条件分支与人工审批门禁串成自动化流水线，支持步骤详情展开与直接跳转到对应会话。
- **结构化可观测日志**：代理请求日志与模块运行日志（外部 API、会话导入、记忆蒸馏）全链路结构化记录，地址栏参数实时同步，刷新不丢当前页签。
- **微信远程桥接**：扫码绑定个人微信后，可用自然语言或 `/agent`、`/model`、`/reasoning`、`@agy` 等快捷指令远程驱动本地 Agent，支持双向图片/文件/压缩包收发。

---

## 🤖 已支持 Agent 矩阵

| Agent | 协议 | 默认路由入口 |
| :--- | :--- | :--- |
| **Claude Code** | Anthropic Messages | `/agent/claude/v1/messages` |
| **Claude Desktop** | Anthropic Messages | `/agent/claude-desktop/v1/messages` |
| **OpenAI Codex** | Codex Responses | `/group/coding/v1/completions` |
| **Hermes** | OpenAI Chat Completions | `/project/xxx/v1/chat/completions` |
| **DeepSeek Harness (`dsh`)** | Anthropic / OpenAI / Responses | `/agent/dsh` |
| **Antigravity CLI (`agy`)** | Gemini API | `/agent/antigravity` |
| **Gemini CLI** | Google AI | `/project/xxx/v1/models` |
| **OpenCode / Kimi Code / Qwen Code / Copilot CLI / OpenClaw** | OpenAI Chat Completions | `/project/xxx/v1/chat/completions` |

---

## 🚀 常用 CLI 命令

```bash
# 服务管理
oar start / stop / restart / status

# 账号与模型同步
oar account create --name my-deepseek --platform deepseek --base-url https://api.deepseek.com --key sk-xxx
oar account sync my-deepseek

# Agent 与项目绑定
oar agent list
oar project create
oar open --agent codex

# 启动跨 Agent 协作 MCP 服务
oar mcp
```

> 任意命令追加 `--json` 即可输出结构化 JSON，方便脚本自动化集成。

---

## 🙏 致谢与社区

- 灵感参考：[sub2api](https://github.com/Wei-Shaw/sub2api) · [cc-switch](https://github.com/farion1231/cc-switch)
- 官网：[open-agent-router.com](https://www.open-agent-router.com)
- 问题反馈：[GitHub Issues](https://github.com/SnowAIGirl/open-agent-router/issues) · [GitHub Discussions](https://github.com/SnowAIGirl/open-agent-router/discussions)
- 开源协议：MIT
