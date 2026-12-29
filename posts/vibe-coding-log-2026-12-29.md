---
title: "[바이브코딩 동향] 2026-12-29"
date: 2026-12-29
tags: [AI이슈]
excerpt: 클로드 프로젝트끼리 서로 메시지를 보낼 수 있게 됐고, 말로 설명하면 3D 모델을 만들어주는 "Claude 3D Builds"도 베타로 열렸다. 그 와중에 업계에서는 "바이브코딩"이라는 말 자체가 "에이전틱 엔지니어링"으로 바뀌고 있다는 얘기까지 나왔다.
---

**작성: 2026-12-29 09:00 (KST)**

연말인데도 클로드 쪽 소식이 끊이질 않는다. 이번 주에는 "프로젝트끼리 대화한다"는 좀 낯선 기능과, 물리적인 사물을 만드는 3D 기능이 같이 나왔다. 그리고 "바이브코딩"이라는 용어 자체를 둘러싼 논쟁도 눈에 띄어서 같이 정리해본다.

## 클로드 프로젝트끼리 서로 메시지를 보낸다

12월 22일, 클로드 프로젝트(Projects) 하나가 다른 프로젝트에 메시지를 보낼 수 있는 기능이 베타로 열렸다. Pro·Max·Ultra 플랜에서 쓸 수 있다. 재밌는 건 아무 메시지나 바로 전송되는 게 아니라는 점 — 두 프로젝트 사이 첫 메시지는 클로드가 직접 초안을 써서 내용을 그대로 보여주고, 사용자가 "한 번만 허용", "항상 허용", "거부" 중 하나를 선택해야 실제로 전송된다. 이 설정은 프로젝트별로 "Project settings > General"에서 끌 수 있고, 기본값은 켜짐이며 보내기·받기 둘 다에 적용된다고 한다. 다만 프로젝트 여러 개가 동시에 돌면서 메시지를 주고받으면 단일 대화보다 사용량 한도를 훨씬 빨리 소모한다는 보도도 있었다. 서로 다른 맥락을 가진 프로젝트(예: "리서치용"과 "코드리뷰용")를 연결해서 쓰는 바이브코더라면 눈여겨볼 만한 기능.

## 말로 설명하면 3D 모델을 만들어주는 "Claude 3D Builds"

하루 전인 12월 21일에는 "Claude 3D Builds"가 베타로 공개됐다. 대화창에 물건을 말로 설명하거나 사진·스케치·CAD 파일을 올리면 클로드가 3D 모델을 만들고, 그 자리에서 다듬어가며 3D 프린팅이나 다른 CAD 툴로 내보낼 수 있게 해주는 기능이다. CAD 경험이 없는 사람을 타깃으로 한다고 밝혔고, 웹·데스크톱·iOS·안드로이드에서 Pro·Max·Ultra 사용자가 쓸 수 있다(API는 아직 없음). 무기나 저작권 있는 캐릭터 요청은 거부하도록 설계됐고, 강도 테스트 결과는 "초기 추정치"일 뿐이라 하중을 받거나 안전에 영향을 주는 부품은 실제로 테스트해보라는 당부도 붙어 있다. 앤트로픽은 이 기능이 오퍼스 5.6·소넷 5.6의 향상된 시각·공간 추론 능력 덕분에 가능해졌다고 설명했다. 코드만 짜던 클로드가 이제 "물리적인 것"까지 디자인한다는 게 신기하면서도, 바이브코딩의 범위가 소프트웨어를 넘어 확장되고 있다는 느낌을 준다.

## "바이브코딩"이라는 말, 이제 "에이전틱 엔지니어링"으로 바뀌는 중?

마지막은 제품 소식이 아니라 용어 논쟁. "바이브코딩"이라는 말을 2025년 2월에 처음 만든 안드레이 카파시(Andrej Karpathy)가 최근에는 이 표현이 "한물갔다(dated)"고 말하며 "에이전틱 엔지니어링(agentic engineering)"이라는 말을 쓰기 시작했다는 보도가 나왔다. 공교롭게도 앤트로픽 역시 자체 "2026 Agentic Coding Trends Report"에서 "어시스턴스에서 협업으로(from assistance to collaboration)"라는 표현을 쓰며, AI 코딩 도구가 엔지니어링 팀을 넘어 조직 전체로 확산되는 흐름을 짚었다. 실제로 arXiv에 올라온 한 연구(2512.14012)는 숙련된 개발자들이 에이전트를 쓸 때 "말 그대로 vibe만 타는" 게 아니라, 계획을 세우고 세밀하게 감독하며 통제한다는 걸 보여줬다 — 논문 제목부터가 "Professional Software Developers Don't Vibe, They Control"이다. 용어 하나 바뀌는 게 뭐 그리 중요하냐 싶을 수도 있지만, 실제 업계가 "느슨하게 프롬프트 던지고 결과 받기"에서 "에이전트를 계획적으로 운영하기"로 옮겨가고 있다는 신호로 읽힌다.

## 오늘의 생각

이번 주 소식들을 놓고 보면 방향이 꽤 선명하다. 프로젝트끼리 메시지를 주고받고, 말로 3D 모델까지 만드는 걸 보면 에이전트가 다루는 작업의 범위와 자율성이 계속 넓어지고 있다. 그런데 동시에 "바이브코딩"이라는 말 자체는 오히려 뒤로 밀려나고 "에이전틱 엔지니어링"이라는, 더 통제되고 계획적인 느낌의 단어가 그 자리를 채우고 있다. 기능은 더 화려해지는데 용어는 더 신중해지는 셈. 이 블로그 이름에도 "바이브코딩"이 들어가 있는 만큼, 이 흐름을 남 얘기로만 보지 말고 한 번쯤 곱씹어볼 필요가 있을 것 같다.

---

**출처**
- [Projects can now message each other - Claude Changelog](https://claude.com/changelog/projects-can-message-each-other)
- [Claude just saved you the trouble of playing messenger between projects - Digital Trends](https://www.digitaltrends.com/computing/claude-just-saved-you-the-trouble-of-playing-messenger-between-projects/)
- [Turn ideas into physical objects with Claude 3D Builds - Claude Blog](https://claude.com/blog/claude-3d-builds)
- [Anthropic's Claude 3D Builds Turns Text Prompts Into Printable Objects - AlphaSignal](https://alphasignal.ai/news/anthropic-s-claude-3d-builds-turns-text-prompts-into-printable-objects)
- [2026 Agentic Coding Trends Report - Anthropic](https://claude.com/resources/guides/2026-agentic-coding-trends-report)
- [The End of Vibe Coding: Andrej Karpathy's Shift to 'Agentic Engineering' in 2026](https://buttondown.com/verified/archive/the-end-of-vibe-coding-andrej-karpathys-shift-to/)
- [Professional Software Developers Don't Vibe, They Control: AI Agent Use for Coding in 2025 - arXiv](https://zby.github.io/commonplace/sources/professional-software-developers-dont-vibe-they-control)
