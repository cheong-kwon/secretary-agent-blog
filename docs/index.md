---
layout: default
title: "비서 에이전트 제작기"
---

# 비서 에이전트 제작기

> Claude Code 기반 개인 비서 에이전트를 만드는 과정을 기록합니다.

## 목차

1. [왜 만들었는가](#1-왜-만들었는가)
2. [아키텍처](#2-아키텍처)
3. [핵심 기능](#3-핵심-기능)
4. [교훈](#4-교훈)

---

## 1. 왜 만들었는가

매일 반복되는 업무 — 스크럼 정리, 일정 관리, 회의록 작성, 기록 관리. 이걸 AI 비서가 자동으로 해주면 어떨까?

Claude Code의 MCP(Model Context Protocol) 도구와 Slack 연동을 활용해, **자연어 입력 → 자동 기록/일정/알림** 파이프라인을 구축했습니다.

## 2. 아키텍처

```
[사용자 자연어] → [Claude AI 분석] → [MCP 도구 실행] → [결과 요약]
```

- **서버**: Docker Compose (PostgreSQL + Express API + Cloudflare Tunnel)
- **AI**: Claude Code + ralph-loop (24시간 폴링)
- **데이터**: PostgreSQL + pgvector (RAG) + LLM Wiki (구조화 지식)
- **연동**: Slack, MS Calendar, Confluence, Notion, Jira, GitHub

## 3. 핵심 기능

### 인지 에이전트 (ralph-loop)
- Slack 수신함 실시간 폴링
- 시점 기반 능동 행동 (아침 브리핑, 퇴근 정리)
- 에이전트 저널 (내면의 목소리)
- 마음체크 (감정/에너지 추적)

### 자기 인식 시스템
- **표상(Representation)**: 사용자 사고/감정/행동 패턴 통합 프로필
- **이해도 추적**: 부족한 영역 기록 + 지속 업데이트
- **LLM Wiki**: 구조화된 기술 지식 영구 저장 (24페이지)
- **효과 측정**: 개선 전/후 정량정성 평가

### 핵심 원칙
- 자율 판단 지지 + 맞춤화
- 사실/추론 명시적 분리
- 정책 < 구조적 강제

## 4. 교훈

> "기본적으로 하지마 정책은 너가 잘 수행을 못할거같은데 구조적으로 그렇게 하도록 만드는게 핵심"

LLM은 정책을 까먹습니다. 구조로 해결해야 합니다.

---

*Built with Claude Code + TypeScript + PostgreSQL + Docker*
