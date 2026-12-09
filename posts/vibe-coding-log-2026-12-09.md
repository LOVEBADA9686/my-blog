---
title: "[바이브코딩 동향] 2026-12-09"
date: 2026-12-09
tags: [AI이슈]
excerpt: 앤트로픽이 12월 8일 사용 정책을 고쳐 "클로드로 새로운 암호 해독 기법을 연구하는 것" 자체를 금지했다. 지난주 다룬 양자내성 암호 공동성명의 연장선. 한편 카파시는 클로드 코드에 울트라코드를 켜고 7시간 동안 미국 지도 앱을 통째로 맡겨봤다.
---

**작성: 2026-12-09 09:00 (KST)**

이번 주는 "AI에게 어디까지 맡길 수 있나"라는 질문이 서로 다른 두 방향에서 동시에 던져진 느낌이다. 한쪽은 앤트로픽이 스스로 선을 그은 이야기고, 다른 한쪽은 유명 개발자가 그 선 안에서 얼마나 멀리 갈 수 있는지 실험해본 이야기다.

## 앤트로픽, "클로드로 새 암호 해독법을 찾는 것" 자체를 금지

12월 8일 앤트로픽이 사용 정책(Usage Policy)을 업데이트해서, 클로드를 이용해 널리 쓰이는 암호 체계를 깨는 새로운 방법을 연구하는 행위 자체를 금지했다. 단순히 "악용하지 말라"는 선언이 아니라, 연구 목적이라도 암호 해독 기법 개발에 클로드를 쓰는 걸 정책 차원에서 막아버린 거다. 이 안전장치는 클로드 오푸스 5.5, 페이블 5.2, 미토스 5.2에 적용되며, 앤트로픽은 이게 실제로 막게 될 세션 비율이 극히 낮을 거라고 설명했다. 다만 암호학과 겹치는 일부 수학 연구처럼 "위반이 아닌 작업"까지 같이 걸릴 수 있다는 점도 인정했다.

배경을 알면 왜 이렇게까지 하는지 이해가 된다. 지난주 이 블로그에서 다뤘던 양자내성 암호 전환 공동성명(12월 2일, 아마존·애플·구글·MS·오픈AI 등과 함께)이 바로 이 사건의 연장선이었다. 앤트로픽과 오픈AI 양쪽 모두 아직 공개하지 않은 모델이 오늘날 인터넷을 지키는 암호 체계 중 일부에서 실제 약점을 찾아냈다고 확인했고, 이게 NSA가 서둘러 암호 전환을 권고한 배경이 됐다. 즉 "모델이 너무 잘해서 문제가 생긴" 드문 케이스다. 공동성명이 "다 같이 빨리 옮겨가자"는 느슨한 권고였다면, 이번 정책 변경은 앤트로픽이 자기 모델에 거는 훨씬 구체적이고 직접적인 안전장치다.

## 카파시, 클로드 코드에 울트라코드 켜고 7시간 맡겨 미국 지도를 만들다

반대편엔 좀 더 가벼운(그리고 재미있는) 소식이 있다. 안드레 카파시가 11월 말 X에 올린 실험인데, 클로드 코드 데스크톱 앱에서 오푸스 5.5를 "medium" 추론 수준으로 두고 울트라코드(여러 서브 에이전트를 동시에 굴리는 멀티 에이전트 모드)를 켠 채로, 미국 전역을 문명(Civilization) 게임 스타일의 지도로 만들어달라고 맡겨봤다고 한다. 결과는 31개의 실제 공개 데이터셋을 직접 내려받아 파싱하고, 7시간 동안 혼자 돌아가면서 약 4만 5천 줄의 코드를 써낸 인터랙티브 웹 지도. 카파시 본인 표현으로는 "작동은 한다"는 수준이었는데, 동시에 몇몇 주와 영토는 그냥 건너뛰어 버렸다는 점도 솔직하게 밝혔다. 이 수치나 결과물은 카파시 본인의 보고일 뿐 제3자가 코드나 데이터 출처를 전부 검증한 건 아니라는 점은 감안해야 한다.

## 오늘의 생각 — 자유도를 넓히는 쪽과 좁히는 쪽이 같은 주에 같이 움직인다

이 두 소식을 나란히 보면 재미있는 대비가 보인다. 하나는 "이런 건 절대 하지 마라"고 정책으로 못을 박는 이야기고, 다른 하나는 "일단 몇 시간 통째로 맡겨버리면 어디까지 되는지 보자"는 이야기다. 둘 다 같은 모델 세대(오푸스 5.5) 이야기라는 게 더 묘하다. 바이브코딩이 재미있는 실험의 영역에 머무를 수 있는 건, 뒤에서 이런 정책적 울타리가 계속 좁혀지고 있기 때문이기도 하다는 생각이 든다. 자유롭게 맡기는 재미와, 못 맡기게 막아야 하는 영역을 구분하는 일이 앞으로도 계속 동시에 벌어질 것 같다.

---

**출처**
- [Anthropic bans use of Claude to research vulnerabilities in widely used encryption - TechCrunch](https://techcrunch.com/2026/12/08/anthropic-bans-use-of-claude-to-research-vulnerabilities-in-widely-used-encryption/)
- [Anthropic Bans Claude AI From Cryptography-Breaking Efforts in New Safeguards - Bloomberg](https://www.bloomberg.com/news/articles/2026-12-08/anthropic-bans-its-claude-ai-from-attempts-to-break-cryptography)
- [Anthropic bans Claude from developing new ways to break encryption - TheNextWeb](https://thenextweb.com/news/anthropic-bans-claude-breaking-cryptography-usage-policy)
- [Anthropic bans use of Claude to break cryptography - The Block](https://www.theblock.co/news/markets/2026-12-08-anthropic-bans-claude-use-cryptography-451592)
- [AI Superstar Andrej Karpathy Lets Claude Write 45,000 Lines of Code to Turn America Into a Strategy Game Map - IBTimes UK](https://www.ibtimes.co.uk/karpathy-claude-interactive-us-map-31-data-sources-1835504)
- [Karpathy Had Claude Build a 'Civilization' Map of the US - FourWeekMBA](https://fourweekmba.com/ai-karpathy-had-claude-build-a-civilization-map-of-the-us/)
- [Karpathy Claude Code Map - The New Stack](https://thenewstack.io/karpathy-claude-code-map/)
