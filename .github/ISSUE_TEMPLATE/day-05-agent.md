---
name: "Day 5 - Agent Orchestration"
about: "LLM Function Calling과 Agent Orchestrator 구현"
title: "[Day 5] Agent Orchestrator 및 Function Calling 구현"
labels: ["day-5", "agent"]
---

## 목표
사용자 요청을 분석하고 필요한 Tool을 선택·실행하는 Agent Orchestrator를 구현한다.

## 작업 내용

### Agent 구조 이해
- [ ] Agent와 일반 LLM 호출의 차이 이해
- [ ] Agent Orchestrator 역할 이해
- [ ] Function Calling 흐름 이해
- [ ] MCP Client와 Agent 연결 구조 이해

### Function Calling
- [ ] Tool Schema 정의
- [ ] Tool 설명 및 입력 파라미터 정의
- [ ] LLM에 Tool 목록 전달
- [ ] LLM의 Tool 호출 요청 확인
- [ ] Tool 이름 및 인자 추출
- [ ] MCP Client를 통해 Tool 실행
- [ ] 실행 결과를 LLM에 전달
- [ ] 최종 응답 생성

### Agent Orchestrator
- [ ] 사용자 요청 수신
- [ ] 요청 유형 분석
- [ ] 적절한 Tool 선택
- [ ] Tool 실행 관리
- [ ] 실행 결과 전달
- [ ] 최종 응답 반환

### Agent 요청 유형
- [ ] 게시글 검색
- [ ] 게시글 요약
- [ ] 게시글 작성 지원
- [ ] 게시글 태그 추천

## 완료 조건
- [ ] 사용자 요청에 따라 Tool을 선택한다.
- [ ] LLM이 Function Calling 요청을 생성한다.
- [ ] Agent가 MCP Tool 실행을 관리한다.
- [ ] 실행 결과를 LLM에 전달한다.
- [ ] 최종 답변을 사용자에게 반환한다.

## 검증
- 요청 유형별 Tool 선택 확인
- Tool 실행 및 결과 전달 확인
- 잘못된 Tool 인자에 대한 예외 처리 확인

## 학습 기록
- 새롭게 이해한 개념:
- 어려웠던 부분:
- 해결 방법:
