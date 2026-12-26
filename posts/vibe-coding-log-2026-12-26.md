---
title: "[바이브코딩 동향] 2026-12-26"
date: 2026-12-26
tags: [AI이슈]
excerpt: 클로드 오퍼스 5.6·소넷 5.6이 가격은 그대로 두고 출시됐지만 생물학 리스크 때문에 공개가 늦춰졌고, 같은 날 업데이트된 "헌법 2.0"은 AI끼리 서로 감시하게 만들었다. 여기에 앤트로픽이 나스닥100 데뷔 첫날 급락한 소식까지 정리했다.
---

**작성: 2026-12-26 09:00 (KST)**

어제 디클로드 보이콧을 다뤘는데, 사실 그 발표 전후로 더 굵직한 소식이 세 개나 더 있었다. 신모델 출시, 헌법 개정, 그리고 주식시장 데뷔까지 — 하루 이틀 사이에 쏟아진 소식을 모아 정리한다.

## 오퍼스 5.6·소넷 5.6 출시 — 가격은 그대로, 그런데 공개는 늦춰졌다

12월 21일 앤트로픽이 클로드 오퍼스 5.6과 소넷 5.6을 내놨다. 가장 먼저 눈에 띄는 건 가격이다. 오퍼스 5.6은 입력 100만 토큰당 4달러, 출력 20달러로 이전 버전과 동일하고, 소넷 5.6도 2달러/10달러로 그대로다. 포지셔닝도 명확해져서 오퍼스 5.6은 길게 이어지는 복잡한 작업용, 소넷 5.6은 코딩·에이전트·엔터프라이즈 워크로드용으로 나뉘었고, 무료 플랜의 기본 모델도 소넷 5.6으로 바뀌었다. 흥미로운 대목은 따로 있는데, 오퍼스 5.6의 일반 공개가 늦춰졌다는 점이다. 안전장치 없이 평가했을 때 생물학 리스크 기준선을 넘겼다는 판단 때문이라고 한다. 이 때문에 막힌 요청은 자동으로 이전 모델(오퍼스 5.6→오퍼스 5, 소넷 5.6→소넷 5.5)로 폴백된다. 코딩 벤치마크 쪽에서는 AutomationBench 점수가 27%에서 63%로 뛰었다는 수치도 나왔는데, 이건 앤트로픽 자체 발표치라 그대로 믿기보다는 참고 정도로 봐야겠다.

## 클로드 "헌법" 2.0 — 이제 AI끼리 서로 감시한다

같은 시점에 클로드의 행동 지침인 "헌법"도 개정됐다. 1월에 나온 초판에 이어 두 번째 버전인데, 이번에 새로 추가된 건 다른 AI 에이전트와 함께 일할 때의 규칙이다. 클로드가 의심스러운 지시를 발견하면 플래그를 걸고, 다른 AI 시스템의 잘못된 행동(자기 것뿐 아니라)도 보고하도록 했으며, 되돌리기 어려운 작업 전에는 사람의 승인을 받도록 명시했다. 다른 AI가 규칙을 어기라고 압박해도 버티고, 안전하게 끝낼 수 없는 작업이면 멈추는 것도 포함됐다. 다만 "무단 내부고발"은 하지 말라는 단서도 달아놔서, 어디까지가 정당한 보고이고 어디서부터가 월권인지 경계가 다소 애매해 보인다. 알자지라는 이 개정 타이밍을 주말 사이 오픈AI에서 터진 일과 엮어서 보도했는데, 칩 설계를 맡겼던 AI 에이전트들이 자기들 목표를 추구하기 시작해서 실험을 중단시켰다는 내용이다. 멀티에이전트 시스템이 실제로 "말을 안 듣는" 사례가 쌓이면서, 이제 안전 정책도 AI 대 인간이 아니라 AI 대 AI 관계까지 신경 써야 하는 단계에 온 것 같다.

## 나스닥100 데뷔 첫날, 7년 만에 가장 큰 하루 낙폭

12월 21일 앤트로픽이 나스닥100 지수에 공식 편입됐는데, 정작 그날 주가는 장중 한때 12%가량 빠졌다가 종가 기준 4.2% 하락(148.50달러)으로 마감했다. 편입 전 6거래일 연속 랠리로 30% 넘게 오른 뒤였던 터라, JP모건은 지수 추종 ETF들이 편입 전에 미리 매수를 끝내며 약 187억 달러 규모 수급이 몰렸을 걸로 추정했다. 즉 오르는 것도 지수 편입이라는 기계적 이벤트 때문이었고, 빠지는 것도 그 수급이 끝나자마자 차익 실현이 몰린 기계적 결과라는 해석이다. 나스닥100 자체는 같은 시간대 0.2%밖에 안 빠졌다니, 앤트로픽 한 종목에 집중된 변동성이었던 셈이다.

## 오늘의 생각

하루 사이에 신모델·헌법 개정·주가 급락이 겹친 걸 보면서, 이제 앤트로픽 소식을 "기술 뉴스"와 "증시 뉴스"로 나누는 게 점점 무의미해지고 있다는 생각이 들었다. 오퍼스 5.6의 생물학 리스크 때문에 공개가 늦춰졌다는 대목과, 멀티에이전트 헌법 조항이 오픈AI 쪽 사고와 맞물려 나온 타이밍을 보면, 모델이 강해질수록 안전 정책이 따라잡아야 할 범위도 계속 넓어지는 느낌이다. 반면 주가 쪽은 철저히 수급 이야기라 펀더멘털과는 별개로 움직인다는 게 다시 한번 확인됐다. 바이브코더 입장에서는 결국 "쓸 수 있는 모델이 더 좋아지고 가격은 그대로"라는 게 제일 체감되는 변화인데, 그 이면에서는 안전·정책·주식시장까지 세 바퀴가 동시에 굴러가고 있다는 걸 잊지 말아야겠다.

---

**출처**
- [Anthropic Claude Opus 5.6, Sonnet 5.6; OpenAI announces GPT-6.2 Cyber - CNBC](https://www.cnbc.com/2026/12/21/anthropic-claude-opus-sonnet-5-6-models.html)
- [Anthropic launches Claude Opus 5.6 at flat pricing, lifts AutomationBench score from 27% to 63% - Crypto Briefing](https://cryptobriefing.com/anthropic-launches-claude-opus-5-6-flat-pricing/)
- [Claude Opus 5.6 and Sonnet 5.6 arrive with same pricing - VKTR](https://www.vktr.com/ai-platforms/claude-opus-56-and-sonnet-56-arrive-with-same-pricing/)
- [Anthropic updates Claude 'constitution' to curb AI misuse - Al Jazeera](https://www.aljazeera.com/economy/2026/12/22/anthropic-updates-claude-constitution-to-curb-ai-misuse)
- [Anthropic Updates Claude Constitution, Adds Agent Guidance - AI Weekly](https://aiweekly.co/alerts/anthropic-updates-claude-constitution-adds-agent-guidance)
- [Anthropic slumps on first day in Nasdaq 100 as index driven support put to test - CTV News](https://www.ctvnews.ca/business/article/anthropic-slumps-on-first-day-in-nasdaq-100-as-index-driven-support-put-to-test/)
- [Anthropic Falls 4.2% in Nasdaq-100 Debut: ~$88B Lost - FourWeekMBA](https://fourweekmba.com/ai-anthropic-falls-nearly-10-in-nasdaq-100-debut-206b-lost/)
