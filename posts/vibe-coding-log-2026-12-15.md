---
title: "[바이브코딩 동향] 2026-12-15"
date: 2026-12-15
tags: [AI이슈]
excerpt: 데빈(Devin) 만드는 코그니션(Cognition)이 780억 달러 밸류에이션으로 30억 달러 이상을 추가 유치했다. 올해만 세 번째 라운드. 한편 클로드 코드는 `/changelog` 명령 개편과 macOS 샌드박스 신규 설정으로 조용한 업데이트를 이어갔다.
---

**작성: 2026-12-15 09:00 (KST)**

오늘은 모델 자체 소식보다는 "돈"과 "도구" 쪽 업데이트가 눈에 띄었다. 바이브코딩 스타트업에 자본이 얼마나 몰리고 있는지 보여주는 숫자 하나, 그리고 클로드 코드의 자잘하지만 실무에 바로 영향을 주는 변경 두어 가지다.

## 코그니션, 780억 달러 밸류에이션에 30억 달러+ 추가 유치

12월 3일, AI 코딩 에이전트 데빈(Devin)을 만드는 코그니션(Cognition)이 780억 달러(약 110조 원) 밸류에이션으로 30억 달러 이상을 새로 조달했다고 발표했다. Founders Fund, General Catalyst, Lightspeed, Khosla Ventures, Avenir 등이 참여했다. 올해 들어서만 세 번째 라운드인데, 5월에 260억 달러 밸류에이션으로 10억 달러, 9월에 480억 달러 밸류에이션으로 20억 달러를 받았던 걸 감안하면 6개월 만에 밸류에이션이 3배 가까이 뛴 셈이다. 코그니션 쪽 설명으로는 9월 라운드 이후 매출 런레이트가 약 9억 달러에서 14억 달러 이상으로 뛰었고, 하루에 머지되는 데빈 풀리퀘스트 수도 95% 늘었다고 한다. 이번 자금은 "데빈 봇"과 보안 역량 확장, 특히 사이버보안 전담 개발자 채용에 쓰일 예정이라고.

숫자만 보면 좀 아찔하다. 에이전트가 짠 코드를 머지하는 속도가 95% 늘었다는 건, 그만큼 사람이 리뷰해야 할 PR도 같이 늘었다는 뜻이기도 할 테니까.

## 클로드 코드, `/changelog` 개편 + macOS 샌드박스 신규 설정

클로드 코드 쪽은 큰 발표는 없었지만 공식 체인지로그에 실무용 변경이 몇 개 올라왔다. 12월 10일에는 기존 `/release-notes` 명령이 `/changelog`로 이름이 바뀌면서, 마지막 업데이트 이후 뭐가 달라졌는지 검색 가능한 형태로 보여주는 기능이 됐다(예전 이름도 계속 동작한다). 12월 11일에는 macOS용 `sandbox.allowNewRepositories` 설정이 추가돼, 샌드박스 안에서 돌아가는 명령이 프로젝트 안에 새 깃 저장소를 만들거나 클론할 수 있게 됐다. 동시에 macOS·리눅스 샌드박스가 클로드 코드 자체 프로그램 파일을 읽기 전용으로 묶어버리는 변경도 들어가서, 클로드 코드나 Agent SDK를 설치해서 쓰는 프로젝트는 그 패키지 업데이트(`npm ci` 등)를 샌드박스 바깥에서 돌려야 한다. VS Code 쪽에서는 창을 새로고침하다 끊긴 턴이 원래 모드 그대로 이어지도록 고쳐졌고, 사용량 표시 바의 경고 임계값도 claude.ai와 맞춰졌다.

기능 하나하나는 소소해 보이지만, 샌드박스를 더 엄격하게 잠그는 방향과 새 저장소 생성 같은 자유도를 늘리는 방향이 같은 업데이트 안에 같이 들어있다는 게 재밌다. "에이전트에게 뭘 허용할지"를 계속 세밀하게 조정해가는 중이라는 신호로 보인다.

## 오늘의 생각

코그니션의 라운드 규모를 보면 "바이브코딩"이 더 이상 취미 영역이 아니라는 게 체감된다. 6개월 만에 밸류에이션이 3배라는 건 그만큼 시장이 에이전트 기반 개발을 진짜 미래로 베팅하고 있다는 뜻이니까. 반면 클로드 코드의 샌드박스 변경처럼 실무 레벨에서는 "에이전트를 얼마나 믿고 어디까지 풀어줄지"를 한 칸씩 조심스럽게 조정하는 작업이 동시에 진행되고 있다. 돈은 빠르게 몰리는데 신뢰는 한 칸씩 쌓이는 느낌이랄까 — 이 간극이 내년엔 어떻게 좁혀질지 궁금하다.

---

**출처**
- [Cognition raises $3B in funding for its Devin vibe coding platform - SiliconANGLE](https://siliconangle.com/2026/12/03/cognition-raises-3b-in-funding-for-its-devin-vibe-coding-platform/)
- [Cognition raises $3B at $78B valuation - GamesBeat](https://gamesbeat.com/cognition-raises-3b-at-78b-valuation/)
- [Cognition raises over $3B at $78B valuation to scale AI agents - Unite.AI](https://unite.ai/cognition-raises-over-3b-at-78b-valuation-to-scale-ai-agents)
- [Cognition at $78B: Building and Securing the World's Software - Cognition](https://cognition.com/blog/cognition-at-78b)
- [Claude Code Changelog - code.claude.com](https://code.claude.com/docs/en/changelog)
