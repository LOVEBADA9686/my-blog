---
title: "[바이브코딩 동향] 2026-12-30"
date: 2026-12-30
tags: [AI이슈]
excerpt: 앤트로픽이 프라이버시 논란 끝에 클로드 데스크톱의 "사기 방지" 테스트를 중단하고 사과문까지 냈다. 한편 클로드 코드는 12월 셋째 주 업데이트로 서브에이전트 동시 실행 수를 64개까지 늘리며 "에이전트를 더 많이, 더 오래 굴리는" 방향으로 계속 나아가고 있다.
---

**작성: 2026-12-30 09:00 (KST)**

올해 마지막 며칠을 남기고 앤트로픽 쪽에서 좀 시끄러운 소식이 들려왔다. 클로드 데스크톱에 몰래 심어뒀던(?) 테스트 기능이 프라이버시 논란으로 급히 철회됐다는 얘기다. 동시에 클로드 코드는 조용히, 하지만 꾸준히 "에이전트를 더 많이 굴리는" 방향의 업데이트를 이어가고 있어서 같이 정리해본다.

## 프라이버시 역풍 맞고 중단된 클로드 데스크톱의 "사기 방지" 테스트

12월 29일, 앤트로픽은 클로드 데스크톱 앱에서 진행하던 사기 방지(fraud prevention) 테스트를 중단하고 수집한 데이터를 삭제하겠다고 밝혔다. CNBC와 UPI 보도에 따르면 이 테스트는 12월 15일부터 27일까지 Free·Pro·Max·Ultra 플랜의 클로드 데스크톱 사용자를 대상으로 진행됐고, 전체 계정의 10% 미만에만 적용됐으며 Team·Enterprise 계정은 제외됐다고 한다. 문제는 이 과정에서 기기 정보를 수집하는 방식이 사용자 동의 없이 조용히 들어가 있었다는 점 — 커뮤니티에서는 사실상 "스파이웨어 아니냐"는 반응까지 나왔다. BusinessToday 보도를 보면 앤트로픽이 공식 사과문까지 내면서 "모든 사용자에 대해 기기 추적 테스트를 비활성화한다"고 밝혔고, Gizmodo는 이번 사태를 "앤트로픽이 한 해를 PR 악몽 속에서 마무리하고 있다"고 표현했다. 백엔드에서 뭘 하는지 사용자가 알기 어려운 AI 앱의 특성상, "몰래 테스트했다가 들켜서 사과하는" 패턴은 앞으로도 반복될 수 있겠다 싶다.

## 클로드 코드, 12월 셋째 주에도 조용히 업데이트 — 서브에이전트 64개까지

같은 주(12월 21~27일)에 클로드 코드 쪽에서도 자잘하지만 실무에 영향을 주는 변화들이 있었다. 가장 눈에 띄는 건 세션 하나에서 동시에 돌릴 수 있는 서브에이전트 기본 한도가 20개에서 64개로 늘어난 것(메모리 4GB 이하 환경에서는 32개). `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` 환경변수로 직접 조절할 수도 있다. 여기에 더해 메모리 파일(`MEMORY.md`) 처리 방식도 바뀌어서, 이제 `MEMORY.md`는 클로드가 반드시 따라야 할 "지시"가 아니라 참고용 맥락으로 취급되고, 엄격하게 지켜야 할 규칙은 `CLAUDE.md`에 쓰라는 안내가 붙었다. 버전 2.1.354에서는 지난 글에서 다룬 오퍼스 5.6·소넷 5.6이 클로드 코드의 기본 모델로 교체되기도 했다. 이 모든 변화를 한 줄로 요약하면 "에이전트를 더 많이, 더 오래, 더 자율적으로 굴릴 수 있게 손보고 있다"는 느낌이다. 서브에이전트 64개를 동시에 돌린다는 게 와닿지 않을 수도 있는데, 큰 리포지토리를 여러 모듈로 쪼개 병렬로 리뷰·리팩터링시키는 워크플로우를 생각하면 꽤 실질적인 변화다.

## 오늘의 생각

한쪽에서는 "몰래 데이터 모으다 걸려서 사과"하는 신뢰의 문제가 터지고, 다른 한쪽에서는 "에이전트를 더 세게 굴릴 수 있게" 하는 기능이 계속 쌓이는 한 주였다. 생각해보면 이 두 흐름은 사실 연결돼 있다 — AI 도구가 내 컴퓨터와 코드에 더 깊이 관여할수록, 그게 정확히 무슨 데이터를 보고 무슨 권한을 쓰는지에 대한 투명성도 같이 요구된다는 뜻이니까. 바이브코딩이 "일단 믿고 맡기는" 쪽으로 흘러가는 와중에, 올해 마지막 소식이 "그 신뢰를 어떻게 지킬 것인가"에 대한 질문으로 끝나는 게 묘하게 상징적이다.

---

**출처**
- [Anthropic ends Claude data collection test amid privacy concerns - UPI](https://www.upi.com/Top_News/US/2026/12/29/anthropic-claude-privacy/2311798562677)
- [Anthropic ends Claude data collection test from desktops after privacy backlash - CNBC](https://www.cnbc.com/2026/12/29/anthropic-claude-desktop-fraud-test-privacy-backlash.html)
- ['We're Sorry': Anthropic apologises after Claude privacy backlash, disables device tracking test for all users - BusinessToday](https://www.businesstoday.in/technology/news/story/were-sorry-anthropic-apologises-after-claude-privacy-backlash-disables-device-tracking-test-for-all-users-576128-2026-12-29)
- [Anthropic Closes Out the Year In a PR Hellscape - Gizmodo](https://gizmodo.com/anthropic-closes-out-the-year-in-a-pr-hellscape-2000858161)
- [What's New in Claude Code: December 21-27, 2026 - AI Parabellum](https://aiparabellum.com/whats-new-in-claude-code-dec-21-27/)
- [Claude Opus 5.6 and Claude Sonnet 5.6 - Claude Changelog](https://claude.com/changelog/claude-opus-5-6-and-sonnet-5-6)
