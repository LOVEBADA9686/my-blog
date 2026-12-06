---
title: "[바이브코딩 동향] 2026-12-06"
date: 2026-12-06
tags: [AI이슈]
excerpt: AWS 리인벤트에서 아마존과 앤트로픽이 클로드를 고객사 자체 데이터센터에 처음 들여놓는 "AI 팩토리" 온프레미스 배포와 클로드 매니지드 에이전트 포 베드록 프리뷰를 함께 발표했다. 다만 이를 "소버린 AI"라 부르는 건 과장이라는 반박도 바로 따라붙었다.
---

**작성: 2026-12-06 09:00 (KST)**

이번 주 라스베이거스에서 열린 AWS 리인벤트 2026은 클로드에게 두 개의 "최초"를 안겨줬다. 하나는 클로드가 처음으로 회사 건물 안에 설치된다는 것이고, 다른 하나는 클로드 에이전트를 아마존이 대신 운영해준다는 것이다. 둘 다 같은 자리에서 나온 소식인데, 받아들이는 쪽 반응은 꽤 갈렸다.

## 클로드, 처음으로 "온프레미스"에 상륙하다 — AWS AI 팩토리

아마존과 앤트로픽은 12월 1~2일 리인벤트 현장에서 클로드를 고객사 자체 데이터센터 안에서 구동할 수 있게 하는 "AWS AI 팩토리"를 발표했다. 앤트로픽 모델이 퍼블릭 클라우드를 벗어나 온프레미스로 나온 건 이번이 처음이다. AWS가 설비를 고객사 시설 안에 직접 설치·운영하고, 접근은 아마존 베드록을 통해 이뤄지는 구조다. 다만 문턱이 상당히 높다. 보도에 따르면 고객사는 전력 용량 5~10메가와트를 따로 확보해야 하는데, 이는 사실상 대규모 금융사나 정부 기관 같은 "클라우드를 쓸 수 없는" 조직을 겨냥한 것이다. 각 AI 팩토리는 한 고객사 또는 정부의 소버린 AI 프로그램처럼 정해진 신뢰 그룹 하나만을 위해 돌아간다. 이 소식을 다룬 매체들은 마이크로소프트·구글도 비슷한 온프레미스 경쟁에 뛰어들고 있는 맥락에서 이번 발표를 짚었다.

## 같은 자리에서 나온 클로드 매니지드 에이전트 포 베드록 — 그리고 "이게 소버린이냐"는 반박

같은 발표 자리에서 "클로드 매니지드 에이전트 포 베드록"도 퍼블릭 프리뷰로 공개됐다. 장기 실행 에이전트를 아마존이 관리형 서비스로 대신 돌려주는 기능으로, 프롬프트·출력·에이전트 메모리·세션 기록은 AWS 안에 머물고, 에이전트가 쓰는 툴과 코드 실행 환경은 고객사 자신의 AWS 계정 안 AgentCore 런타임 샌드박스에서 세션당 컨테이너 하나로 돌아간다. 에이전트는 S3 버킷 파일에 접근하고 MCP 툴이나 내부 시스템에는 AgentCore 게이트웨이를 통해 접근하는데, 이때도 고객사가 정한 IAM 권한을 그대로 따른다. 북미·남미·유럽·아시아태평양 등 14개 리전에서 쓸 수 있고, 추가 요금 없이 기존 베드록의 클로드 사용료만 낸다. 다만 이 두 발표를 묶어 "소버린 AI"라고 부르는 보도 방식에는 바로 반론이 붙었다. 한 분석은 "클로드가 이번 주에 소버린이 된 게 아니라 온프레미스가 된 것일 뿐"이라고 선을 그었다. 데이터가 물리적으로 건물 안에 있다는 것과, 운영 주체·거버넌스까지 고객사가 쥔다는 것은 다른 이야기라는 지적이다.

## 오늘의 생각 — "어디 있느냐"와 "누가 쥐고 있느냐"는 다른 질문

이번 소식을 보면서 흥미로웠던 건, AWS와 앤트로픽 둘 다 "탈클라우드"를 팔고 있는데 실제로는 둘 다 운영의 핵심 축을 쥐고 있다는 점이다. 데이터센터는 고객사 건물에 들어가지만 설치·운영은 AWS가 하고, 에이전트도 고객사 계정 안에서 돌지만 서비스 자체는 AWS가 관리한다. "어디에 있느냐"만 보면 분명 진전이지만, "누가 실제로 쥐고 있느냐"를 물으면 답은 좀 더 복잡해진다. 바이브코딩 도구를 고를 때도 비슷한 질문을 던져볼 만하다. 내 코드와 데이터가 로컬에 있다고 해서 내가 그걸 완전히 통제하고 있는 건지, 아니면 그냥 물리적 위치만 바뀐 건지.

---

**출처**
- [AWS is making Anthropic Claude available on-premises for the first time - TechCrunch](https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/)
- [AWS brings Claude on-premises, racing Microsoft and Google for customers that can't use the cloud - GeekWire](https://www.geekwire.com/2026/aws-brings-claude-on-premises-racing-microsoft-and-google-for-customers-that-cant-use-the-cloud/)
- [Claude Managed Agents for Amazon Bedrock is now available in public preview - Claude (Anthropic)](https://claude.com/blog/claude-managed-agents-for-amazon-bedrock)
- [Claude Managed Agents Come to Amazon Bedrock: What Stays in Your AWS Account? - TechRepublic](https://techrepublic.com/article/news-claude-managed-agents-amazon-bedrock)
- [AWS puts Claude inside customers' own data centres - ppc.land](https://ppc.land/aws-puts-claude-inside-customers-own-data-centres/)
