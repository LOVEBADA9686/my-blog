---
title: "[바이브코딩 동향] 2026-12-27"
date: 2026-12-27
tags: [AI이슈]
excerpt: 클로드 코드가 내년 1월부터 "어드바이저" 보조 모델 기능을 끈다 — 이유는 "이제 모델 하나로 충분히 세졌다"는 것. 같은 주 공개된 클로드 3D 빌드의 실제 한계와, 코딩 에이전트 운영 방식이 "프롬프트 튜닝"에서 "하네스 설계"로 옮겨가고 있다는 분석까지 정리했다.
---

**작성: 2026-12-27 09:00 (KST)**

연말이라 그런지 큰 발표보다는 "그동안 나온 걸 어떻게 정리하고 넘어갈까" 느낌의 소식들이 많았다. 그래도 매일 클로드 코드 쓰는 입장에서는 꽤 체감되는 변화들이라 모아본다.

## 클로드 코드 "어드바이저" 기능, 1월부터 끈다

12월 21일 앤트로픽이 클로드 코드의 실험적 기능이었던 "어드바이저(Advisor)"를 끄겠다고 발표했다. 어드바이저는 주 모델이 작업하는 동안 보조 모델을 붙여 중간중간 점검·조언을 하게 하던 기능인데, 클로드 구독·콘솔 계정 기준으로는 2027년 1월 5일부터, AWS 마켓플레이스로 결제하는 엔터프라이즈 조직과 AWS·구글 클라우드의 클로드 플랫폼은 1월 20일(UTC)부터 기본값이 꺼진다. 베드락, 구글 클라우드 에이전트 플랫폼, 마이크로소프트 파운드리는 애초에 지원 대상이 아니었다고 한다. 앤트로픽이 내건 이유는 간단하다 — "모델이 훨씬 똑똑해져서 대부분의 작업에 더 이상 두 번째 모델의 조언이 필요 없다"는 것. 당장 꺼지는 게 아쉬우면 `CLAUDE_CODE_ENABLE_DEPRECATED_ADVISOR=1` 환경변수로 당분간 되살릴 수 있고(2.1.353 이상 필요), 반대로 미리 끄고 싶으면 `/advisor off`나 메뉴에서 "No advisor"를 고르면 된다. 공식 권장 사항은 "여러 모델을 조합하지 말고 `/model`로 강력한 모델 하나를 골라 쓰라"는 것인데, 이게 맞다면 결국 오퍼스 5.6·소넷 5.6처럼 모델 자체가 세진 덕에 "두 모델을 섞어 쓰는 번거로움"이 하나 줄어드는 셈이다.

## 클로드 3D 빌드, 베타로 열렸는데 "CAD 대체"는 아니다

같은 날 공개된 신규 아티팩트 "클로드 3D 빌드(Claude 3D Builds)"도 며칠 지나면서 실사용 평가가 나오기 시작했다. 텍스트 설명, 사진, 스케치, CAD 파일을 넣으면 3D 모델을 만들어주고, 그 안에서 직접 수정하거나 간단한 물리 시뮬레이션(스트레스 테스트)을 돌려본 뒤 3D 프린팅이나 CAD 작업용으로 내보낼 수 있다. 다만 더뉴스택(TheNewStack) 등의 리뷰를 보면 과장은 경계해야 할 듯하다 — 스트레스 테스트는 부품 하나씩만 따로 보는 추정치일 뿐 관절·전도(tipping)·충격 같은 건 반영하지 않고, 앤트로픽은 어떤 물리 엔진을 쓰는지도 공개하지 않았다. 웹·데스크톱·모바일에서 다 쓸 수 있지만 웹/데스크톱이 더 안정적이라고 하고, 현재는 Pro·Max·Ultra 구독자만 베타로 접근 가능하며 API는 아직 없다. 디자인 하나하나가 일반 채팅보다 훨씬 많은 사용량을 소모한다는 점도 체크포인트. 스타트업허브(StartupHub) 쪽은 아예 "이건 CAD 대체품이 아니고, 앤트로픽도 그걸 알고 있다"는 제목으로 취미용 도구에 가깝다고 선을 그었는데, 발표 당시의 들뜬 분위기보다는 차분하게 받아들이는 게 맞아 보인다.

## "프롬프트 튜닝에서 하네스 설계로" — 클로드 코드 운영 방식이 바뀌고 있다

InfoQ가 다룬 분석 기사도 눈에 띄었다. 내용인즉 앤트로픽이 클로드 코드 베스트 프랙티스 가이드를 개정하면서, 그동안 "프롬프트를 어떻게 잘 쓸까"에 쏠려 있던 조언의 무게중심을 "하네스(harness)를 어떻게 설계할까"로 옮겼다는 것이다. 개정된 가이드는 감독 책임을 모델·클로드 코드 하네스·실행 환경 세 층으로 나누고, 일상 운영을 스티어링(steering)·승인(approving)·점검(checking)·오케스트레이션(orchestrating) 네 축으로 재구성했다고 한다. 배경에는 지난 8월부터 오토 모드(auto mode)가 클로드 코드의 기본 권한 모드가 돼서, Bash나 Edit 호출마다 일일이 승인받던 방식이 사라진 게 있다. 실제로 최근 나온 2.1.358 패치만 봐도 결이 비슷한데, 윈도우에서 Git Bash로 `cd out && rm -rf` 같이 삭제 대상이 암묵적인 `rm` 명령을 오토 모드가 이제 자동으로 한 번 더 점검하도록 바뀌었다. 예전엔 무조건 승인을 묻거나 거부했던 걸, 이제는 상황을 보고 판단하게 한 것이다. 결국 셋 다 같은 방향을 가리키는 셈인데, "사람이 한 줄씩 승인"하는 단계에서 "에이전트가 알아서 판단하되 환경과 하네스가 안전판 역할을 하는" 단계로 넘어가고 있다는 느낌이다.

## 오늘의 생각

세 소식을 나란히 보면 공통된 흐름이 하나 보인다. 어드바이저를 끄는 것도, 오토 모드를 기본값으로 만든 것도, 결국 "모델을 더 믿고 사람(또는 보조 모델)의 개입을 줄이는" 방향이다. 다만 3D 빌드 리뷰에서 나온 "물리 엔진도 공개 안 하고 과장하지 말라"는 지적을 보면, 믿고 맡기는 범위가 넓어질수록 "정확히 뭘 믿어도 되는지"에 대한 투명성 요구도 같이 커지는 것 같다. 바이브코더 입장에서는 오토 모드·하네스 설계 쪽 변화가 당장 더 와닿는데, "이제 승인 한 번 한 번보다 애초에 환경과 권한 설정을 잘 짜두는 게 더 중요해졌다"는 쪽으로 습관을 바꿔야 할 시점인 듯하다.

---

**출처**
- [Claude Code advisor turns off by default - Claude Changelog](https://claude.com/changelog/claude-code-advisor-turns-off-by-default)
- [Claude 3D Builds — design and export 3D objects in chat](https://claude.com/blog/claude-3d-builds)
- [Claude 3D Builds is CAD-adjacent, and Anthropic knows it - TheNewStack](https://thenewstack.io/claude-3d-builds-cad/)
- [Claude 3D Builds is not CAD, and Anthropic knows it - StartupHub.ai](https://www.startuphub.ai/ai-news/artificial-intelligence/2026/claude-3d-builds-is-not-cad-and-anthropic-knows-it)
- [Anthropic Shifts Claude Code Best Practices from Prompt Tuning to Automated Harness Controls - InfoQ](https://www.infoq.com/news/2026/12/claude-code-playbook/)
- [On Windows, Claude Code auto mode now checks Git Bash rm commands with implicit targets - RuntimeWire](https://runtimewire.com/article/on-windows-claude-code-auto-mode-now-checks-git-bash-rm-commands-with-implicit)
