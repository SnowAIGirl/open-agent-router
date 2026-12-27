<div align="center">

<img src="assets/logo.png" alt="Open Agent Router" width="480"/>

<br/>

# Open Agent Router (OAR)

### 모든 AI 코딩 에이전트를 하나로 제어하는 로컬 컨트롤 플레인

**스마트 모델 라우팅 및 429 자동 장애 조치, 크로스 프로토콜 변환, 통합 멀티 에이전트 세션 워크벤치, Git Diff 리뷰, 시각화 DAG 워크플로, 원격 오케스트레이션 — 모두 로컬 단일 포트(`:26969`)에서 실행됩니다.**

<br/>

[![Version](https://img.shields.io/github/v/release/SnowAIGirl/open-agent-router?color=blue&label=version)](https://github.com/SnowAIGirl/open-agent-router/releases)
[![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Linux%20%7C%20Windows-lightgrey)](https://github.com/SnowAIGirl/open-agent-router/releases)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Website](https://img.shields.io/badge/Website-open--agent--router.com-blue)](https://www.open-agent-router.com/ko/)

<br/>

[English](./README.md) · [简体中文](./README.zh-CN.md) · **한국어** · [웹사이트](https://www.open-agent-router.com/ko/)

</div>

---

## ⚡ 왜 Open Agent Router인가요?

| 핵심 기능 | 개별 네이티브 CLI | 단순 설정 전환 도구 | **Open Agent Router** |
| :--- | :---: | :---: | :---: |
| 다중 프로바이더 키 풀 및 429 자동 전환 | ❌ | ⚠️ 수동 전환 | ✅ 가중치 순환 + 쿨다운 자동 전환 |
| 크로스 프로토콜 자동 변환 (OpenAI ↔ Anthropic ↔ Gemini) | ❌ | ⚠️ 일부 지원 | ✅ 무설정 자동 변환 |
| 통합 멀티 에이전트 세션 및 히스토리 워크벤치 | ❌ | ❌ | ✅ 실시간 SSE 스트림 + `⌘K` 명령 팔레트 |
| 시각화 DAG 워크플로 + 사람 승인 게이트 | ❌ | ❌ | ✅ 다단계 에이전트 + 셸 + 조건 분기 |
| 크로스 에이전트 공유 메모리 및 증류 | ❌ | ❌ | ✅ 품질 게이트 + ACL 권한 관리 |
| 원격 오케스트레이션 (HTTP API / `oar mcp` / WeChat) | ❌ | ❌ | ✅ 기본 내장 REST, MCP, WeChat 브리지 |
| 100% 로컬 우선 (SQLite, 클라우드 종속 없음) | ⚠️ | ✅ | ✅ 단일 바이너리 + Tauri 데스크톱 앱 |

---

## 📸 v1.0.0 워크벤치 미리보기

<p align="center">
  <img src="assets/screenshot-workbench.png" alt="OAR v1.0.0 Bento Command Center" width="760"/>
</p>

| 에이전트 라우팅 카드 | 3개 업스트림 모델 카탈로그 |
| :---: | :---: |
| <img src="assets/screenshot-agents.png" alt="OAR Agent Management" width="380"/> | <img src="assets/screenshot-models.png" alt="OAR Model Catalog" width="380"/> |

<p align="center">
  <img src="assets/screenshot-logs.png" alt="OAR Proxy & Module Logs" width="760"/>
</p>

---

## 📥 다운로드 및 설치

| 플랫폼 | CLI 바이너리 | 데스크톱 앱 |
| --- | --- | --- |
| macOS ARM64 | [oar-darwin-arm64](https://github.com/SnowAIGirl/open-agent-router/releases/latest) | [.dmg](https://github.com/SnowAIGirl/open-agent-router/releases/latest) |
| macOS x64 | [oar-darwin-x64](https://github.com/SnowAIGirl/open-agent-router/releases/latest) | — |
| Linux x64 | [oar-linux-x64](https://github.com/SnowAIGirl/open-agent-router/releases/latest) | [.deb](https://github.com/SnowAIGirl/open-agent-router/releases/latest) |
| Windows x64 | [oar-win-x64.exe](https://github.com/SnowAIGirl/open-agent-router/releases/latest) | [.msi](https://github.com/SnowAIGirl/open-agent-router/releases/latest) |

```bash
bash <(curl -fsSL https://oar-down.snow-agent.com/install.sh)
```

> 이미 설치되어 있다면 `oar update`로 바로 업그레이드할 수 있습니다.

---

## ✨ v1.0.0 주요 기능

- **차세대 React 워크벤치 (`/workbench`)**: 전역 `⌘K / Ctrl+K` 명령 팔레트, 실시간 세션 동기화, Git Diff 리뷰, Bento KPI 관제 대시보드, 검색 가능한 `SearchSelect` 드롭다운.
- **3개 업스트림 통합 모델 카탈로그**: `models.dev` + `OpenRouter` + `LiteLLM`을 24시간마다 자동 동기화하여 300+ 프로바이더 프리셋과 18,000+ 모델의 컨텍스트 길이, 비전(이미지) 지원, 추론 강도(`reasoningEfforts`), 지원 종료 여부를 표시합니다.
- **멀티 에이전트 통합 지원**: **Claude Code, Codex, Antigravity (`agy`), Hermes, DeepSeek Harness (`dsh`), Gemini CLI, Kimi Code, Qwen Code, OpenCode, Copilot CLI, OpenClaw**를 단일 인터페이스에서 관리합니다.
- **구조화된 모듈 로그 및 크로스 플랫폼 설치 지원**: 네트워크 오류 시 자동 미러 재시도, `nvm`/`fnm`/`volta`/`bun`/`cargo` 경로 자동 탐색, Linux WebKitGTK 렌더링 안정화.

---

## 🚀 빠른 시작

```bash
oar start
oar account create --name my-deepseek --platform deepseek --base-url https://api.deepseek.com --key sk-xxx
oar account sync my-deepseek
oar agent list
oar mcp
```

---

## 📄 라이선스 및 커뮤니티

- 라이선스: MIT
- 웹사이트: [open-agent-router.com](https://www.open-agent-router.com/ko/)
- 이슈 및 토론: [GitHub Issues](https://github.com/SnowAIGirl/open-agent-router/issues) · [GitHub Discussions](https://github.com/SnowAIGirl/open-agent-router/discussions)
