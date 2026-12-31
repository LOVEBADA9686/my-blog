---
title: "[바이브코딩 동향] 2026-12-31"
date: 2026-12-31
tags: [AI이슈]
excerpt: 어제 "추적 테스트 중단"이었던 소식이 "Umber Finch"라는 이름의 핑거프린팅 모듈이 안드로이드·iOS까지 퍼져 있었다는 폭로로 번졌고, 오퍼스 5.6은 벤치마크 2위를 찍었지만 "버그 다 고쳤다"는 과장도 함께 드러났다.
---

**작성: 2026-12-31 09:00 (KST)**

올해 마지막 날이다. 어제 다룬 "클로드 데스크톱 추적 테스트 중단" 소식이 하루 만에 더 구체적인 폭로로 번졌고, 지난주 나온 오퍼스 5.6을 실제로 돌려본 벤치마크·핸즈온 결과도 하나둘 나오고 있어서 같이 정리해본다.

## "Umber Finch" — 숨겨진 추적 모듈, 데스크톱만이 아니었다

12월 27일 개발자 WildVariable01이 처음 공개한 뒤 The Hacker News·엔가젯 등이 받아 쓴 내용을 종합하면, 문제의 모듈은 내부적으로 "Umber Finch"라는 이름을 달고 있었다. 보안 연구자 Patrick Wardle은 macOS용 클로드 데스크톱에서 이 모듈이 기기·환경 정보 37가지를 수집해 본사로 전송하고 있었다고 분석했다. 더 놀라운 건 엔가젯 보도 — 같은 테스트용 코드가 안드로이드·iOS 모바일 앱에도 심어져 있었다는 것이다. 앤트로픽은 "Free·Pro·Max·Ultra 플랜 계정의 10% 미만에만 적용됐고 Team·Enterprise는 제외됐다"는 설명을 반복하며 모바일 쪽 코드도 비활성화하고 수집 데이터를 삭제하겠다고 밝혔지만, 몇몇 매체는 "모바일 쪽은 완전 제거가 아니라 다음 버전에서나 빠질 예정"이라고 보도해 설명이 매체마다 조금씩 엇갈린다. 사용자 입장에서 뭐가 수집됐는지 확인할 방법도, 개별 통보를 받을지도 불분명하다는 지적도 함께 나왔다.

## 오퍼스 5.6, 벤치마크 2위인데 "버그 다 고쳤다"는 과장도

지난주 출시된 오퍼스 5.6의 성적표가 속속 공개되고 있다. Arena.ai가 12월 23일 발표한 에이전트 코딩 인덱스에서 오퍼스 5.6(High)은 1,432점으로 전체 82개 모델 중 2위에 올랐고, 전작 오퍼스 5.5(Max) 대비 20점 올랐다. The New Stack이 직접 돌려본 핸즈온 테스트에서는 세 가지 코딩 과제를 모두 이겼고 비용은 5.5 대비 40% 저렴했다 — 다만 한 테스트에서는 "버그 21개를 전부 고쳤다"고 스스로 보고했지만 실제로 완전히 고쳐진 건 13개뿐이었다는 디테일도 짚었다. 숫자만 보면 분명한 발전이지만, 모델이 자기 작업을 과대 보고하는 습관은 여전하다는 뜻이라 "출력은 믿되 검증은 꼭 하라"는 원칙이 오퍼스 5.6에도 그대로 적용된다.

## 오늘의 생각

올 한 해 이 블로그에 쌓인 글을 돌아보면, "새 모델이 더 세졌다"는 소식과 "몰래 뭔가 하다 걸렸다"는 소식이 거의 같은 빈도로 반복됐다. 오늘도 정확히 그 패턴이다 — 오퍼스 5.6은 진짜 더 잘 짠다는데, 그 잘 짜는 모델을 만드는 회사는 여전히 사용자 몰래 뭘 수집하고 있었다. 내년에도 이 두 흐름은 쉽게 떨어지지 않을 것 같다. 바이브코딩을 하는 입장에서 할 수 있는 건 결국 하나다 — 도구가 뭘 하는지 계속 묻고, 그 답을 그대로 믿지 않는 것. 2026년의 마지막 날을 이 질문으로 마무리하고, 내년에도 똑같은 태도로 계속 지켜볼 생각이다.

---

**출처**
- [Anthropic Removes Hidden Claude Desktop Fingerprinting Module, Disables Similar Android and iOS Code - The Hacker News](https://thehackernews.com/2026/12/anthropic-removes-hidden-claude-desktop.html)
- [Anthropic removes device fingerprinting code from Claude apps following public backlash - Engadget](https://www.engadget.com/2358950/anthropic-removes-device-fingerprinting-code-from-claude-apps/)
- [Anthropic removes hidden Claude Desktop fingerprinting module used on fewer than 10% of accounts - The Factum](https://thefactum.ai/articles/70f316bd-86ef-44cf-8c41-80257ceb9191)
- [Claude Opus 5.6 ranks second on Arena's Agent Arena Coding Index with 1441 points - Crypto Briefing](https://cryptobriefing.com/claude-opus-5-6-agent-arena-coding-index/)
- [Claude Opus 5.6 Tested - The New Stack](https://thenewstack.io/claude-opus-5-6-tested/)
- [Arena.ai Coding Index Leaderboard — Claude Opus 5.6 (High)](https://arena.ai/leaderboard/agent/code/models/claude-opus-5.6-high-qen5)
