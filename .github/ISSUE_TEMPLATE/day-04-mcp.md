---
name: "Day 4 - MCP Server 및 Client"
about: "게시판 기능을 MCP Tool로 제공"
title: "[Day 4] MCP Server 및 Client 구현"
labels: ["day-4", "mcp"]
---

## 목표
게시판 기능을 MCP Tool로 제공하고 MCP Client에서 해당 Tool을 호출한다.

## 작업 내용

### MCP 개념
- [ ] MCP 아키텍처 이해
- [ ] MCP Host, Client, Server 역할 구분
- [ ] Tool과 Resource 개념 이해
- [ ] MCP 통신 흐름 이해

### MCP Server
- [ ] MCP Server 구성
- [ ] MongoDB 게시글 데이터 연결
- [ ] 게시글 검색 Tool 구현
- [ ] 게시글 상세 조회 Tool 구현
- [ ] 게시글 요약 Tool 구현
- [ ] 태그 추천 Tool 구현
- [ ] 중복 게시글 탐지 Tool 구현

### MCP Client
- [ ] MCP Client 구성
- [ ] MCP Server 연결
- [ ] Tool 목록 조회
- [ ] Tool 실행 요청
- [ ] 실행 결과 수신

## 구현 대상 Tool
최소 3개 이상의 Tool 구현

- [ ] search_posts
- [ ] get_post
- [ ] summarize_thread
- [ ] suggest_tags
- [ ] detect_duplicate

## 완료 조건
- [ ] MCP Server가 정상적으로 실행된다.
- [ ] MCP Client가 Server에 연결된다.
- [ ] Tool 목록을 조회할 수 있다.
- [ ] 최소 3개 이상의 Tool을 실행할 수 있다.
- [ ] Tool 실행 결과를 확인할 수 있다.

## 검증
- 각 Tool 단독 실행
- 입력값 및 반환값 확인
- 잘못된 입력에 대한 예외 처리 확인

## 학습 기록
- 새롭게 이해한 개념:
- 어려웠던 부분:
- 해결 방법:
