---
title: "[바이브코딩 동향] 2026-12-20"
date: 2026-12-20
tags: [AI이슈]
excerpt: 클로드 코드 v2.1.353이 MCP 서버 기반 스킬을 정식 출시하고 옵서스 4.1 은퇴 경고를 추가했다. 한편 깃허브 코파일럿은 "프로그래매틱 도구 호출" 프리뷰와 GPT-6.3 아스트라 정식 출시를 연달아 내놓으며 에이전트 속도 경쟁에 가세했다.
---

**작성: 2026-12-20 09:00 (KST)**

어제 v2.1.352를 다뤘는데, 하루 만에 v2.1.353이 또 나왔다. 이번엔 클로드 코드 쪽 변화와 함께, 클로드와 직접 관련은 없지만 바이브코딩 생태계 전체를 보는 데 의미가 있는 깃허브 코파일럿 소식도 같이 정리해본다.

## 클로드 코드 v2.1.353 — MCP 스킬 정식 출시, 옵서스 4.1 은퇴 경고

12월 18일 나온 v2.1.353에서 가장 눈에 띄는 변화는 MCP 서버가 제공하는 스킬 기능이 정식(GA) 출시됐다는 점이다. 그동안 베타였던 기능이라 써봤던 입장에서는 반가운 소식. 동시에 `claude -p --output-format json` 출력에 `earlier_results` 필드가 추가돼서, 백그라운드 작업이 다른 턴을 시작할 때 이전 턴의 답변을 함께 받아볼 수 있게 됐다. 자잘하지만 유용한 변화로는 차단된 사이트/명령을 바로 거부하고 다음 프롬프트로 넘어가는 `ctrl+x d` 단축키, Ghostty/kitty 터미널의 풀스크린 모드에서 이미지 썸네일과 링크 툴팁을 보여주는 기능 등이 있다.

권한·운영 쪽에서도 변화가 있었다. 옵서스(Opus) 4.1 모델이 Bedrock에서 2027년 1월 8일 은퇴 예정이라는 경고가 추가됐고(Vertex에서는 이미 9월에 은퇴), `claude doctor`가 조직 정책으로 Claude in Chrome이 꺼져 있는지, macOS/Linux에서 Windows 스타일 샌드박스 경로를 잘못 쓰고 있는지 체크해주는 기능도 생겼다. 그리고 오토 모드가 이제 `permissions.deny` 같은 차단 규칙을 클로드에게 직접 보여줘서, 막힐 걸 알면서 시도했다가 거부당하는 일이 줄어들 것 같다. 셀프호스팅 러너 쪽은 워크스페이스 신뢰 없이 git을 읽을 때 split index가 있으면 실패하도록 바뀐 깨지는 변경이 있으니, 관련 환경을 쓰는 팀은 체크해두는 게 좋겠다.

## 깃허브 코파일럿 — "프로그래매틱 도구 호출" 프리뷰 + GPT-6.3 아스트라 정식 출시

클로드 밖으로 눈을 돌리면, 깃허브 코파일럿도 최근 열흘 사이 꽤 묵직한 변화를 두 개 내놨다. 12월 10일에는 "프로그래매틱 도구 호출(programmatic tool calling)"이 옵트인 퍼블릭 프리뷰로 나왔는데, 모델이 여러 도구 호출을 한 번에 엮은 짧은 프로그램(예: 자바스크립트)을 작성해서 실행하게 하는 방식이다. 멀티스텝 작업에서 모델을 왔다갔다 호출하는 라운드트립을 줄이는 게 목적이고, 코파일럿 앱·CLI·VS Code·Copilot SDK에서 다 쓸 수 있다. 다만 문서에 따르면 이 기능을 켜면 `run_program` 도구가 쓰든 안 쓰든 매 요청에 포함된다고 하니, 득을 잘 못 보는 워크로드라면 꺼두는 게 나을 수도 있겠다.

바로 다음날인 12월 11일에는 OpenAI의 GPT-6.3 아스트라가 코파일럿에 정식 출시됐다. Pro+/Max/Business/Enterprise 사용자 대상으로 단계적으로 열리는 중이고, 에이전트형 코딩과 장시간 작업, 터미널 작업에 초점을 맞췄다고 한다. 깃허브 쪽 자체 테스트로는 터미널 작업에서 토큰과 스텝 수를 크게 줄이면서도 GPT-6.2 아스트라와 비슷하거나 더 나은 성능을 냈고, 코드 리뷰에서는 GPT-6.1 솔 대비 실제 이슈를 거의 두 배 더 잡아냈다고 밝혔다 — 다만 이건 자체 발표 수치라 외부 검증은 아직인 걸 감안해야 한다.

## 오늘의 생각

이틀 사이 클로드 코드와 깃허브 코파일럿 양쪽에서 비슷한 방향의 움직임이 보인다는 게 흥미롭다. 클로드 코드는 MCP 스킬을 정식화하고 오토 모드가 자기 규칙을 더 투명하게 보여주게 바꿨고, 코파일럿은 도구 호출을 프로그램으로 묶어서 왕복을 줄이는 쪽으로 갔다. 둘 다 "에이전트가 한 번에 더 많은 일을 스스로 처리하게 하되, 그 과정을 사람이 더 잘 들여다볼 수 있게" 만드는 쪽을 향하고 있는 느낌이다. 모델 자체의 성능 경쟁(GPT-6.3 아스트라 같은)도 계속되지만, 요즘은 그보다 "에이전트를 둘러싼 운영 경험"을 다듬는 쪽에 경쟁의 무게가 더 실리는 것 같다는 생각이 든다.

---

**출처**
- [Claude Code changelog - 공식 문서](https://code.claude.com/docs/en/changelog)
- [Claude Code CHANGELOG.md - GitHub (anthropics/claude-code)](https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md)
- [GitHub Copilot: programmatic tool calling 공식 문서](https://docs.github.com/en/copilot/concepts/prompting-and-context/programmatic-tool-calling)
- [GitHub Copilot adds opt-in programmatic tool calling in public preview - Let's Data Science](https://letsdatascience.com/news/github-copilot-adds-opt-in-programmatic-tool-calling-in-publ-6080d949)
- [GitHub Makes OpenAI's GPT-6.3 Astra Generally Available in Copilot - Let's Data Science](https://letsdatascience.com/news/github-makes-openais-gpt-63-astra-generally-available-in-cop-842f0dfe)
