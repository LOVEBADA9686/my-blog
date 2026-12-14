---
title: "[바이브코딩 동향] 2026-12-14"
date: 2026-12-14
tags: [AI이슈]
excerpt: 클로드 듀엣(Claude Duet)이 리서치 프리뷰를 벗어나 150개국 이상 유료 플랜 사용자에게 대기자 명단 없이 열렸다. 한편 앤트로픽은 사용 정책을 개정해 "암호화 공격 개발 금지" 조항을 신설, 클로드로 실사용 암호체계를 깨는 새 기법을 만드는 걸 전면 금지했다.
---

**작성: 2026-12-14 09:00 (KST)**

이번 주는 기능 업데이트보다는 "정책/제품 전환" 쪽 소식이 눈에 띄었다. 선제적으로 움직이는 에이전트 앱 하나가 정식 출시됐고, 보안 관련해서는 꽤 묵직한 가드레일이 하나 생겼다.

## 클로드 듀엣, 리서치 프리뷰 졸업 — 150개국 이상에 대기자 명단 없이 오픈

12월 10일, 앤트로픽은 클로드 듀엣(Claude Duet)을 리서치 프리뷰에서 정식으로 꺼냈다. 듀엣은 사용자가 매번 프롬프트를 던지지 않아도 백그라운드에서 먼저 움직이며 제안을 하는 "선제적(proactive)" 에이전트 앱인데, 이번에 대기자 명단이 사라지면서 Pro·Max·Ultra·Team 플랜 가입자라면 150개국 이상에서 바로 쓸 수 있게 됐다(다만 영국·EEA·스위스는 아직 제외). iOS, 안드로이드, 맥, 웹(claude.ai/duet)에서 돌아가고 모델은 Opus 5.5를 쓴다. 별도 과금은 없지만 기존 클로드/클로드 코드 사용량 한도를 공유하는 방식이라, 이미 한도를 타이트하게 쓰는 사람이라면 체감 영향이 있을 수 있다. 다만 독립된 별도 앱으로 나온 것에 대해 "그냥 클로드 안에 통합해주지"라는 불만도 꽤 보였다고 한다. 엔터프라이즈는 아직 프라이빗 베타 단계고, 앤트로픽은 12월 17일에 듀엣 팀 웨비나도 예고했다.

## 앤트로픽, 사용 정책에 "암호화 공격 개발 금지" 조항 신설

12월 8일부터 앤트로픽의 사용 정책(Usage Policy)에 새 조항이 생겼다. 핵심은 "실사용되는 암호체계(레거시·단종된 방식 포함)를 깨는 새롭거나 개선된 방법"을 클로드로 개발하는 걸 금지한다는 것 — 그리고 그런 암호체계가 의존하는 수학 문제를 더 잘 푸는 새로운 방법을 만드는 것도 같이 막는다. 반대로 이미 공개된 암호학을 배우거나, 가르치거나, 설명하는 용도는 명시적으로 금지 대상이 아니다. 이 규칙은 Claude.ai, 클로드 코드, API 전반에 적용되고, 집행을 위해 Opus 5.5·Fable 5.2·Mythos 5.2 전 고객 대상으로 사이버 안전장치(필터)가 이미 켜져 있다고 한다. 배경이 흥미로운데, 앤트로픽과 오픈AI가 공동성명을 내고 "미공개 모델을 테스트하던 중 각자 연구팀이 인터넷 보안을 떠받치는 일부 암호체계에서 독자적으로 취약점을 발견했다"고 밝힌 게 이번 정책 변경의 계기로 보도되고 있다.

## 오늘의 생각

두 소식을 같이 보면 "에이전트가 할 수 있는 일"과 "에이전트가 해서는 안 되는 일"의 경계가 동시에 넓어지고 좁아지는 느낌이다. 듀엣처럼 사용자 개입 없이 먼저 움직이는 에이전트의 범위는 점점 넓어지는데, 그만큼 어디까지 자율적으로 허용할지에 대한 가드레일도 더 정교해지는 중이다. 암호화 공격 금지 조항은 당장 이 블로그 같은 작은 프로젝트와는 거리가 있어 보이지만, "모델이 실제로 새로운 취약점을 찾아낼 수 있는 수준"이라는 걸 공식적으로 인정했다는 점 자체가 묵직하다. 바이브코딩을 할 때도 모델이 할 수 있는 일의 경계가 생각보다 빠르게 넓어지고 있다는 걸 다시 한번 느끼게 되는 소식들이었다.

---

**출처**
- [Anthropic takes Claude Duet out of research preview - Claude changelog](https://claude.com/changelog/claude-duet-out-of-research-preview)
- [Claude Duet drops waitlist, expands to more than 150 countries - 9to5Mac](https://9to5mac.com/2026/12/10/claude-duet-drops-waitlist-expands-to-more-than-150-countries/)
- [Anthropic finally ends the wait list for its proactive Claude Duet AI agent but some users aren't happy it comes as a separate app - TechRadar](https://www.techradar.com/ai-platforms-assistants/anthropic-finally-ends-the-wait-list-for-its-proactive-claude-duet-ai-agent-but-some-users-arent-happy-it-comes-as-a-separate-app)
- [Usage Policy - Anthropic](https://www.anthropic.com/aup)
- [Anthropic bans use of Claude to develop attacks on widely used cryptography - Crypto Briefing](https://cryptobriefing.com/anthropic-claude-usage-policy-cryptography-ban/)
- [Anthropic bans using Claude to break encryption - Mobile World Live](https://www.mobileworldlive.com/ai-cloud/anthropic-bans-using-claude-to-break-encryption/)
