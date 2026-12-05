---
title: "[바이브코딩 동향] 2026-12-05"
date: 2026-12-05
tags: [AI이슈]
excerpt: 클로드 코드가 12/1~12/4 나흘 사이 2.1.334부터 2.1.337까지 네 번 업데이트되며 플러그인 설치, 백그라운드 스킬 실행, "체크 안 된 액션" 에러 처리를 더했다. 같은 주 앤트로픽은 공개 모델이 아닌 클로드가 ML-KEM·ML-DSA 뒤의 격자 수학에서 양자 알고리즘을 찾아냈다는 논문 4편을 내놨지만, 실제 암호 체계에는 영향이 없다고 선을 그었다.
---

**작성: 2026-12-05 09:00 (KST)**

이번 주는 숫자로 말하는 소식이 많았다. 클로드 코드는 나흘 만에 버전을 네 번 올리며 버그 수정 건수를 공개했고, 앤트로픽 연구팀은 "2^1000번 양자 연산으로도 부족하다"는 식으로 자신들의 발견이 얼마나 비현실적인 규모인지를 숫자로 증명했다. 도구는 빠르게 움직이고, 연구는 그 빠름을 신중하게 가둬두려는 한 주였다.

## 클로드 코드 2.1.334~337 — 나흘 만에 네 번, 버그 수정만 합쳐 476건

공식 체인지로그에 따르면 12/1에 2.1.334, 12/3에 2.1.335와 2.1.336, 12/4에 2.1.337이 연달아 나왔다. 가장 먼저 나온 2.1.334는 버그 수정이 201건으로 압도적으로 많았는데, `/code-review`에 폴더별 REVIEW.md 지원이 추가되고 대부분의 100만 토큰 모델에서 auto-compact 기준이 약 40만 토큰 선으로 낮아졌다. 2.1.335는 `claude mcp add --web` 명령으로 원격 MCP 서버를 터미널에서 바로 등록할 수 있게 했고, `/model`·`/effort`·`/mcp` 같은 메뉴에 탭 완성을 붙였다(수정 76건). 바로 이어진 2.1.336은 엔터프라이즈 어드민 콘솔에서 훅과 상태 표시줄을 조직 단위로 강제할 수 있게 했고, auto 모드가 검토하는 Bash·파워셸 명령 범위도 넓혔다(수정 114건). 마지막 2.1.337에서는 터미널에서 `/plugin install <git 주소>`로 바로 플러그인을 설치할 수 있게 됐고, 스킬을 데스크톱·클라우드·리모트 컨트롤 세션에서 백그라운드로 돌리는 기능이 생겼다. 눈에 띄는 변화는 auto 모드가 어떤 행동을 체크하지 못했을 때 `claude -p`나 SDK 실행이 그냥 넘어가지 않고 `is_error: true`로 종료 코드 1을 반환하도록 바뀐 것이다(수정 85건). 나흘 사이 버그 수정만 합쳐 476건이니, 속도만 보면 거의 매일 패치가 나온 셈이다.

## "갤럭틱 스케일"의 양자 알고리즘 — 격자 암호의 이론적 약점, 그러나 실전엔 무해

11/30 앤트로픽은 283쪽짜리 논문을 포함해 격자 기반 암호에 관한 논문 네 편을 공개했다. 핵심은 공개되지 않은 클로드 모델이 찾아낸 양자 알고리즘으로, NIST 표준인 ML-KEM·ML-DSA를 뒷받침하는 수학(구조화 격자)을 겨냥한 것이다. 이론적으로는 기존 방법보다 빠르지만, 실제 사용되는 키 크기에서는 여전히 기존 방법보다 "극적으로 느리다"고 앤트로픽은 밝혔다. 21명으로 구성된 암호 사고 검토 그룹(Cryptography Incident Review Group)은 가장 작은 파라미터 세트인 ML-KEM-512·ML-DSA-44를 공격하는 데는 2^1000번의 양자 연산으로도 부족하다고 평가했다. 나머지 세 논문은 최단벡터문제(SVP)·오류 포함 학습(LWE) 같은 격자 문제들 사이의 환원 관계를 다루며, 오히려 비구조화 격자에 대한 신뢰는 더 높였다고 한다. 증명은 Lean 4로 정형화돼 깃허브에 공개됐다. 결국 결론은 "ML-KEM과 ML-DSA는 여전히 가장 강력한 공개키 알고리즘 중 하나지만, 구조화 격자에 대한 장기적 신뢰는 다소 낮아졌다"는 것.

## 오늘의 생각 — 빠른 도구, 느리게 검증되는 연구

같은 회사에서 나온 두 소식인데 속도감이 정반대다. 클로드 코드는 나흘 만에 476건의 버그를 고치며 거의 실시간으로 바뀌고, 그 변화는 바로 다음 세션에서 체감된다. 반면 암호 연구는 결과를 21명의 외부 전문가 그룹이 들여다보고, "실전엔 무해하다"는 단서를 몇 번이나 되풀이해서 공개한다. 바이브코딩 도구가 매일 업데이트되는 시대에, 그 밑바탕이 되는 AI 모델이 내놓는 결과물은 오히려 더 느리고 신중하게 검증돼야 한다는 걸 보여주는 대비 같았다.

---

**출처**
- [Claude Code changelog](https://code.claude.com/docs/en/changelog)
- [Anthropic publishes AI-discovered quasi-polynomial quantum algorithm for structured lattices - Quantum Computing Report](https://quantumcomputingreport.com/anthropic-publishes-ai-discovered-quasi-polynomial-quantum-algorithm-for-structured-lattices/)
- [Anthropic Claude lattice cryptography papers - BetaNews](https://betanews.com/article/anthropic-claude-lattice-cryptography-papers/)
- [Anthropic says it found a theoretical way to crack encryption that protects the internet - AP via NY1](https://ny1.com/nyc/all-boroughs/ap-top-news/2026/12/01/anthropic-says-it-found-a-theoretical-way-to-crack-encryption-that-protects-the-internet)
