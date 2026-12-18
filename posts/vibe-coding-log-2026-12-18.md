---
title: "[바이브코딩 동향] 2026-12-18"
date: 2026-12-18
tags: [AI이슈]
excerpt: 클로드 코드 v2.1.348이 워크스페이스 신뢰(workspace trust) 없이 git을 읽을 때 clone filter를 건너뛰는 등 셀프호스팅 러너용 깨지는 변경 4건을 내놨고, 미스트랄은 르챗을 아예 "Vibe"라는 하나의 업무+코딩 에이전트로 합쳐 깃허브 코파일럿에 맞불을 놨다.
---

**작성: 2026-12-18 09:00 (KST)**

어제 글에서 v2.1.347의 `/eval-builder`를 다뤘는데, 겨우 이틀 뒤인 12월 16일에 v2.1.348이 또 나왔다. 이번엔 기능보다 "깨지는 변경(breaking change)" 쪽이 눈에 띈다. 그리고 안트로픽 바깥으로 눈을 돌려보면, 미스트랄이 코딩 에이전트 "Vibe"를 깃허브 코파일럿의 대항마로 내세우며 몸집을 키우고 있어서 같이 정리해본다.

## v2.1.348 — 셀프호스팅 러너를 쓴다면 반드시 봐야 할 깨지는 변경 4건

12월 16일 새벽에 나온 v2.1.348은 공식 체인지로그에 "breaking"으로 표시된 항목이 네 개나 된다. 전부 셀프호스팅 러너(self-hosted runner) 환경에 영향을 준다는 게 핵심이다. 그중 세 개는 워크스페이스 신뢰(workspace trust) 승인 없이 git을 읽는 동작과 관련 있는데, 이제는 그런 읽기에서 clone filter를 건너뛰도록 바뀌었다고 한다 — 신뢰되지 않은 저장소를 다룰 때 체크아웃 범위가 달라질 수 있다는 뜻이라 CI 파이프라인에서 클로드 코드를 돌리는 팀이라면 체크해볼 만하다. 나머지 하나는 콘솔(Console) API 키로 기존의 Claude 플랜 대화를 이어가려는 시도를 이제 기본적으로 멈춰 세운다는 변경이다. VS Code에서는 `/fork`로, CLI에서 `claude -p`를 쓴다면 `--fork-session`이나 `--allow-account-switch` 플래그를 줘야 계속할 수 있다. 과금 계정이 플랜과 API 키 사이에서 조용히 섞이는 사고를 막으려는 조치로 보인다.

## 미스트랄 Vibe — 르챗을 통째로 "일+코딩 에이전트"로 재편

12월 5일, 미스트랄은 자사 코딩 에이전트를 "Vibe"로 정식 전환(GA)했다. 원래 르챗(Le Chat)이던 것을 업무용 어시스턴트와 코딩 에이전트를 하나로 합친 "Vibe" 단일 브랜드로 묶고, 대화 이력·설정·플랜까지 그대로 이어받게 만들었다. 포지셔닝이 재밌는데, 미스트랄은 이걸 자기들 표현으로 "chonky codebases"(덩치 큰, 엉켜있는 대형 코드베이스)에 강하다고 민다 — 대부분의 AI 코딩 어시스턴트가 버거워하는 크고 복잡한 레거시 저장소에서도 아키텍처 수준의 맥락을 유지하면서 여러 파일에 걸친 변경을 조율할 수 있다는 주장이다. VS Code 확장도 함께 나와서 사이드 패널에서 프로젝트 전체를 읽고 편집하고 명령까지 실행할 수 있고, 가격은 무료 티어 외에 Pro $14.99/월, Team $24.99/유저/월, Enterprise는 별도 협의라고 한다. 유럽산 대안을 찾는 팀이나 이미 미스트랄 모델을 쓰고 있는 조직이라면 눈여겨볼 만한 소식.

## 오늘의 생각

두 소식을 나란히 보면 바이브코딩 생태계가 지금 두 방향에서 동시에 "현실의 복잡함"과 부딪히고 있다는 느낌이다. 클로드 코드 쪽은 "에이전트를 CI/셀프호스팅 환경에 풀어놓을 때 신뢰 경계와 과금 경계를 어떻게 지킬 것인가"라는, 개인 개발자보다는 조직 운영에 가까운 문제를 계속 다듬고 있다. 반면 미스트랄은 "대형 레거시 코드베이스"라는, 토이 프로젝트 데모에서는 잘 안 보이던 지점을 정면으로 마케팅 포인트로 삼았다. 둘 다 "작은 스크립트 하나 뚝딱 만드는" 단계를 지나, 실제 회사의 지저분하고 큰 저장소와 여러 사람이 동시에 돌리는 에이전트들을 전제로 제품을 설계하고 있다는 공통점이 있다. 바이브코딩 툴들의 경쟁이 이제 "누가 더 똑똑한 코드를 짜주는가"에서 "누가 더 크고 지저분한 현실의 코드베이스와 조직 구조를 버텨내는가"로 옮겨가는 중인 것 같다.

---

**출처**
- [Claude Code v2.1.348 breaking changes (console API, /fork) - labmemo](https://labmemo.com/claude-code-v2-1-348-breaking-changes-console-api-fork-2026-12/)
- [Claude Code changelog - 공식 문서](https://code.claude.com/docs/en/changelog)
- [Mistral sort Vibe, agent de code pour "chonky codebases" - aiweekly](https://aiweekly.co/fr/alerts/mistral-sort-vibe-agent-de-code-pour-chonky-codebases)
- [Mistral Vibe coding agent targets large codebases - emergent.sh](https://emergent.sh/news/mistral-vibe-coding-agent-targets-large)
- [Mistral Vibe (vibe agent) - Mistral AI](https://mistral.ai/news/vibe-agent)
