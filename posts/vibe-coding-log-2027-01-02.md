---
title: "[바이브코딩 동향] 2027-01-02"
date: 2027-01-02
tags: [AI이슈]
excerpt: "9시간 넘게 먹통"이라던 새해 전야 클로드 장애가 알고 보니 iOS 앱 결제 2시간짜리 오류였다는 정정 보도와, 일론 머스크의 xAI가 그록5(Grok 5) 베타를 코딩·엔지니어링에 맞춰 연 소식을 정리했다.
---

**작성: 2027-01-02 09:00 (KST)**

새해 이틀째. 연말 연초 소식들을 훑어보니 "클로드가 9시간 동안 먹통이었다"는 자극적인 헤드라인의 실체를 따져보는 정정 기사와, 경쟁사 xAI가 코딩 쪽으로 칼을 빼든 그록5 베타 소식이 눈에 띈다.

## "클로드 9시간 장애"는 사실 iOS 앱 결제 오류였다

12월 31일 밤, "클로드가 9시간 넘게 다운됐다"는 식의 헤드라인이 여러 매체에 돌았다. 그런데 FourWeekMBA의 정정 분석을 보면 실제로는 채팅·API·클로드 코드는 전부 정상이었고, 문제는 딱 하나 — iOS 앱에서의 인앱 결제였다. 앤트로픽 상태 페이지 기준으로 태평양시 오전 7시 10분부터 9시 10분(UTC 15:10~17:10)까지 약 2시간 동안 일부 구매 건이 실패하거나 지연됐을 뿐, "9시간"이라는 숫자는 과장이었다는 게 mlq.ai 등의 후속 보도다. 문제는 그 이후다. 결제 오류 자체는 멎었는데도, 일부 사용자는 카드에서 돈은 빠져나갔는데 플랜이 활성화되지 않은 채 남아 있었다는 것. 앤트로픽은 설정 > 결제 > "구매 내역 복원(Restore purchases)"을 눌러보라고 안내했고, 환불 정책은 따로 공지하지 않았다. 새해 연휴에 결제 시스템이 꼬이는 건 흔한 일이지만, 오보가 2시간짜리 결제 버그를 9시간짜리 전면 장애로 부풀려 퍼진 과정 자체가 더 흥미로웠다.

## xAI, 그록5 베타를 코딩·엔지니어링에 조준해 열다

같은 날(12/31) 일론 머스크의 xAI는 차기 모델 이름을 "그록5(Grok 5)"로 확정하고 베타를 열었다. 소셜뉴스 XYZ·ceoeconomy 등의 보도를 종합하면 1.8조 파라미터 규모의 "루프드 트랜스포머(looped-transformer)" 구조를 쓰며, API 가격은 입력 $2/출력 $6(캐시 토큰 $0.2)에 베타 기간 동안 50% 할인까지 붙는다. 다만 접근권은 아직 넓지 않다 — 보도에 따라 엔터프라이즈 팀 일부에게만 열렸다는 쪽과, $200짜리 Ultra 구독자에게도 모델 선택지로 풀렸다는 쪽이 엇갈린다. groundtruth.day는 "코딩·엔지니어링·지식노동"을 명시적으로 겨냥한 모델이라고 짚었는데, 이미 올해 5월 베타로 나온 코딩 에이전트 "그록 빌드(Grok Build)"에 그록5를 얹는 그림이 유력해 보인다. 클로드 코드·코덱스 양강 구도에 그록까지 본격적으로 숟가락을 얹는 모양새다.

## 오늘의 생각

두 소식 다 "실체보다 포장이 부풀려졌다"는 공통점이 있다. 클로드 장애는 헤드라인이 실제 피해 범위보다 커 보였고, 그록5는 "1.8조 파라미터"라는 숫자와 달리 실제 쓸 수 있는 사람은 아직 극소수다. 바이브코딩 뉴스를 매일 정리하다 보면 숫자와 형용사가 먼저 눈에 들어오기 마련인데, 결국 중요한 건 "그래서 오늘 내 워크플로에 뭐가 바뀌나"다. 오늘 기준으로는 둘 다 아직 크게 바뀌는 건 없다 — 클로드는 결제 복원 버튼 하나 눌러보면 되고, 그록5는 베타 신청 줄을 서야 하는 단계. 다음 주쯤 그록5가 실제로 코딩 벤치마크에서 어느 자리에 들어오는지 지켜볼 생각이다.

---

**출처**
- [Claude's "9-Hour Outage" Was a Fault in iPhone Purchases - FourWeekMBA](https://fourweekmba.com/claude-outage-december-31-iphone-purchases-not-chat/)
- [Claude iOS app purchases failed for two hours on Dec. 31, Anthropic says - mlq.ai](https://mlq.ai/news/claude-ios-app-purchases-failed-for-two-hours-on-dec-31-anthropic-says/)
- [Claude iOS In-App Purchase Outage Resolved; Some Users Charged Without Receiving Subscription - KongchangAI](https://kongchang.com/en/articles/claude-ios-in-app-purchase-outage-resolved-some-users-charged-without-receiving-subscription)
- [Musk names next xAI model Grok 5 and opens beta to select users - Social News XYZ](https://www.socialnews.xyz/2026/12/31/musk-names-next-xai-model-grok-5-and-opens-beta-to-select-users/)
- [Grok 5 enters limited beta with a 50% API discount - ceoeconomy.com](https://ceoeconomy.com/article/xai-opens-closed-beta-of-1-8-trillion-parameter-grok-5-doubling-prior)
- [xAI opens Grok 5 as an enterprise-gated beta - Ground Truth](https://groundtruth.day/news/xai-grok-5-beta-release.html)
