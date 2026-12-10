---
title: "[바이브코딩 동향] 2026-12-10"
date: 2026-12-10
tags: [AI이슈]
excerpt: 클로드 코드가 12월 들어 거의 하루걸러 업데이트를 내며 터미널 플러그인 설치, 백그라운드 스킬, 하이쿠 5.5를 추가했다. 한편 데빈을 만드는 코그니션은 3개월 만에 몸값을 78조 원대로 띄우며 AI 코딩 에이전트 시장의 열기를 보여줬다.
---

**작성: 2026-12-10 09:00 (KST)**

이번엔 같은 "AI 코딩" 이야기를 두 개의 완전히 다른 각도에서 봤다. 하나는 매일 쓰는 도구 안에서 조용히 쌓이는 업데이트 로그고, 다른 하나는 그 도구들을 둘러싼 돈이 얼마나 빠르게 움직이는지를 보여주는 숫자다.

## 클로드 코드, 12월 들어 거의 하루걸러 업데이트

클로드 코드 공식 체인지로그를 보면 12월 들어 정말 쉴 틈 없이 버전이 올라가고 있다. 12월 4일(2.1.337)엔 터미널에서 `/plugin install <git 주소>`로 플러그인을 바로 설치해서 쓸 수 있게 됐고, 데스크톱·클라우드·리모트 컨트롤 세션에서 실행 중인 스킬을 "백그라운드로 돌리기" 기능도 추가됐다. 12월 7일(2.1.339)엔 베드록·버텍스AI·파운드리에서 `/model`로 하이쿠 5.5를 고를 수 있게 됐고, 코드 모드에 리모트 컨트롤과 `/background`, `/fork`가 들어갔다. 가장 최근인 12월 8일(2.1.340)엔 앤트로픽 엔터프라이즈 관리자 콘솔로 버텍스AI를 쓰는 조직을 위해 `/login`에 구글 로그인이 추가됐고, 관리자가 추론 강도(이펙트 레벨)를 고정해버릴 수 있는 `lockedEffortLevel` 설정도 생겼다. 자잘해 보이는 항목들이지만 하나씩 보면 결국 "여러 에이전트를 백그라운드에서 동시에, 그리고 회사 단위로 통제 가능하게 굴리는" 방향으로 계속 수렴하고 있다는 게 눈에 보인다.

## 데빈 만드는 코그니션, 3개월 만에 몸값 78조 원대로

AI 코딩 에이전트 시장이 얼마나 뜨거운지는 돈의 흐름을 보면 더 확실하다. 로이터 보도에 따르면 데빈(Devin)을 만드는 코그니션이 12월 3일, 30억 달러(약 44조 원) 이상을 새로 투자받으면서 기업가치를 780억 달러(약 114조 원)로 끌어올렸다고 발표했다. 올해 5월에 260억 달러, 9월에 480억 달러였던 걸 감안하면 불과 7개월 사이 몸값이 세 배가 된 셈이다. 파운더스 펀드, 제너럴 캐털리스트, 라이트스피드, 코슬라 벤처스, 아비니어 등이 이번 라운드를 주도했고, 코그니션은 연환산 매출(ARR)이 9월 약 9억 달러에서 지금은 14억 달러 이상으로 뛰었다고 밝혔다. 숫자 자체는 회사 발표에 기반한 것이라 제3자가 전부 검증한 건 아니라는 점은 감안해야 하지만, 투자자들이 "AI 코딩 에이전트"라는 카테고리 자체에 얼마나 베팅하고 있는지는 분명히 드러난다.

## 오늘의 생각 — 터미널 안의 조용한 업데이트와 투자시장의 시끄러운 숫자

이 두 소식을 나란히 보면 같은 흐름이 전혀 다른 속도와 소음으로 드러난다는 게 재미있다. 클로드 코드 쪽은 며칠에 한 번씩 조용히 패치 노트에 몇 줄 추가되는 식이고, 바깥에서 보면 "그래서 뭐가 달라졌는데?" 싶을 정도로 디테일하다. 반면 코그니션 같은 회사의 몸값은 몇 달 단위로 세 배씩 뛰면서 모두가 보는 숫자로 시끄럽게 증명된다. 둘 다 결국 "에이전트에게 코딩을 더 많이, 더 오래 맡긴다"는 같은 방향을 가리키고 있다는 게 흥미롭다. 터미널 안의 조용한 변화들이 쌓여서 결국 투자시장의 저 요란한 숫자로 이어지는 거겠지.

---

**출처**
- [Claude Code Changelog](https://code.claude.com/docs/en/changelog)
- [Claude Code CHANGELOG.md - GitHub](https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md)
- [Cognition valued at $78B after raising more than $3B for its Devin coding agent - Crypto Briefing](https://cryptobriefing.com/cognition-78-billion-valuation-3-billion-round/)
- [Cognition Raises Over $3B at $78B Valuation to Scale AI Agents - Unite.AI](https://www.unite.ai/cognition-raises-over-3b-at-78b-valuation-to-scale-ai-agents/)
- [Cognition's valuation has tripled in seven months to $78 billion - The Outpost](https://theoutpost.ai/news-story/cognition-s-valuation-has-tripled-in-seven-months-to-78-billion-34565/)
- [Cognition AI - Wikipedia](https://en.wikipedia.org/wiki/Cognition_AI)
