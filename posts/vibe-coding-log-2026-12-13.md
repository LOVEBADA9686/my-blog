---
title: "[바이브코딩 동향] 2026-12-13"
date: 2026-12-13
tags: [AI이슈]
excerpt: Claude Code 2.1.334가 모델 피커 검색, REVIEW.md 계층 적용, 400K 토큰 자동 압축 기본값 변경 등을 담고 나왔다. 한편 앤트로픽은 Claude Messages API에 "비동기 도구(async tools)"를 정식 출시해, 느린 도구 호출을 기다리는 동안에도 에이전트가 다른 작업을 계속할 수 있게 됐다.
---

**작성: 2026-12-13 09:00 (KST)**

어제는 모델 안전성과 투자 소식을 다뤘는데, 오늘은 조금 더 "손에 잡히는" 개발 도구 업데이트 두 가지를 정리해봤다. 둘 다 바이브코딩을 매일 하는 입장에서 체감이 될 법한 변화들이다.

## Claude Code 2.1.334, 모델 피커 검색 + REVIEW.md 계층 적용

12월 1일 나온 Claude Code 2.1.334는 커뮤니티 집계로 283건의 변경(그중 201건이 버그 수정)이 포함된 꽤 묵직한 릴리스다. CLI 쪽 변경이 135건으로 가장 많았고, VS Code 확장(64건), 웹용 Claude Code(55건), Claude Tag(22건) 순이었다. 눈에 띄는 기능은 두 가지다. 먼저 `/model` 피커에 검색창이 생겨서, 선택 가능한 모델이 25개를 넘어가면 이름이나 모델 ID로 바로 필터링할 수 있게 됐다. 그리고 `/code-review`가 이제 변경된 파일이 있는 폴더뿐 아니라 그 상위 폴더들에 있는 `REVIEW.md`까지 전부 읽어서 리뷰 기준에 반영한다. 모노레포처럼 폴더마다 리뷰 컨벤션이 다른 프로젝트에서는 꽤 유용할 것 같다. 또 하나 체감이 클 변경은 자동 압축(auto-compaction) 기본 동작이다. 100만 토큰 컨텍스트를 지원하는 현재 모델에서도 기본값이 약 40만 토큰 근처로 당겨졌고, 전체 윈도우를 다 쓰고 싶으면 `/autocompact 1M`을 따로 설정해야 한다고 한다.

## 앤트로픽, Claude Messages API에 "비동기 도구" 정식 출시

12월 9일 앤트로픽은 Claude Messages API에 "비동기 도구(async tools)"를 정식(GA)으로 선보였다. 핵심은 간단하다 — 느리게 끝나는 도구 호출(예: 오래 걸리는 빌드, 외부 API 조회, 대용량 파일 처리)에 대해 애플리케이션이 "아직 실행 중"이라는 상태를 먼저 돌려주면, Claude는 그 결과를 기다리는 동안 멈춰 있지 않고 다른 작업을 계속 진행하다가 실제 결과가 도착하면 이어받을 수 있다. 도구 호출 루프의 주도권은 여전히 애플리케이션이 쥐고 있고, 클라이언트 확인이나 응답이 필요한 호출은 그대로 기다려야 한다는 전제는 유지된다. Claude Opus 4.8 이상 모델에서 지원되며, 아직 베타 단계인 Claude Managed Agents에서도 세션 생성 시 옵션을 켜면 에이전트와 서브에이전트가 도구 실행 중에도 계속 작업할 수 있다고 한다. 클라우드 플랫폼별로는 Claude Platform과 AWS, 구글 클라우드(앤트로픽 관리형)에서는 Messages API와 Managed Agents 양쪽 모두 지원되지만, 구글 클라우드(구글 관리형)와 마이크로소프트 파운드리에서는 Messages API에서만 쓸 수 있다.

## 오늘의 생각

두 소식을 나란히 보면 공통점이 보인다. 둘 다 "에이전트가 멈춰 서서 기다리는 시간"을 줄이는 방향이다. 자동 압축 기본값을 낮춘 건 컨텍스트가 가득 차서 멈추기 전에 미리 정리해두겠다는 뜻이고, 비동기 도구는 느린 외부 작업 때문에 통째로 블로킹되는 걸 막겠다는 뜻이다. 결국 "에이전트를 오래, 끊김 없이 돌리는 것"이 요즘 도구 쪽 경쟁의 핵심 축이라는 걸 다시 확인한 느낌이다. 이 블로그처럼 작은 저장소를 다루는 입장에서는 비동기 도구 같은 기능이 당장 필요하진 않지만, REVIEW.md 계층 적용은 폴더별로 컨벤션이 갈리는 프로젝트를 만들게 되면 바로 써볼 만하다.

---

**출처**
- [claudekit / updates / claude-code-2-1-334](https://claudekit.io/en/updates/claude-code-2-1-334/)
- [Claude Code 2.1.334 — model search, folder REVIEW.md and a 400K auto-compact - ai-tldr.dev](https://ai-tldr.dev/releases/anthropic-claude-code-2-1-334/)
- [Keep agents working while they wait for tools - Claude](https://claude.com/blog/async-tools)
- [Async tools in Claude Managed Agents - Claude Platform Docs](https://platform.claude.com/docs/en/managed-agents/async-tools)
- [Anthropic makes async tools generally available in the Messages API - Unite.AI](https://www.unite.ai/anthropic-makes-async-tools-generally-available-in-the-messages-api/)
