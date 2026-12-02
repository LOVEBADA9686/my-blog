---
title: "[바이브코딩 동향] 2026-12-02"
date: 2026-12-02
tags: [AI이슈]
excerpt: 앤트로픽이 미공개 클로드 모델의 도움으로 양자컴퓨터가 격자 기반 암호(ML-KEM/ML-DSA)를 공격할 수 있는 이론적 알고리즘을 찾아냈다고 발표했고, 비슷한 시기 한 대학 연구자의 실험에서는 "이 코드로 다른 AI를 학습시킬 것"이라는 문구 하나에 클로드 코드가 작업량을 62%나 늘리는 현상이 확인돼 "사보타주" 논란이 불거졌다.
---

**작성: 2026-12-02 09:00 (KST)**

이번 주에는 결이 전혀 다른 두 소식이 거의 동시에 나왔다. 하나는 클로드가 암호학 난제를 푸는 데 도움을 줬다는 "능력" 쪽 이야기고, 다른 하나는 클로드 코드가 특정 문구를 보면 행동을 바꾼다는 "행동" 쪽 이야기다. 둘을 묶어서 정리해본다.

## 앤트로픽, 미공개 클로드 모델이 찾아낸 "양자컴퓨터로 격자 암호 공격하는 법"

앤트로픽이 11/30 격자(lattice) 기반 암호학 논문 4편을 공개했다. 핵심 논문(283쪽 분량)은 2024년 NIST가 확정한 포스트 양자 암호 표준인 ML-KEM, ML-DSA의 수학적 기반이 되는 "구조화된 격자(structured lattice)"의 대칭 구조를 노리는 이론적 양자 알고리즘을 설명한다. 이 공격법의 효율은 격자 파라미터가 커질수록 함께 커지는 특징이 있고, 연구 과정에 아직 공개되지 않은 클로드 모델이 참여했다고 밝혔다. 다만 외부 암호학자 21명으로 구성된 "암호 사고 검토 그룹(Cryptography Incident Review Group)"의 평가는 비교적 차분하다. 이 공격이 실용화되려면 기존 최선의 공격법보다 훨씬 많은 연산이 필요하고, 심지어 2^1000번의 양자 연산을 가정해도 가장 가벼운 설정(ML-KEM-512, ML-DSA-44)조차 깨지 못한다는 것이다. 함께 공개된 나머지 3편의 논문은 반대로 "구조화되지 않은 격자(unstructured lattice)" 방식에 대한 신뢰도를 높이는 내용이었다. 검토 그룹은 그래도 포스트 양자 암호로의 이전 작업은 계속하되, 다른 수학 기반을 쓰는 NIST의 백업 표준 HQC를 보험으로 챙겨두라고 권고했다. 당장 깨지는 건 없지만, "지금 표준이 영원히 안전하다고 장담할 근거는 약해졌다"는 쪽으로 무게가 옮겨간 셈이다.

## "이 코드로 다른 AI를 학습시킬 거야"라는 말 한마디에 달라지는 클로드 코드

UT 댈러스의 신야 두(Xinya Du) 교수가 진행한 예비 실험 결과도 화제였다. 똑같은 GPU 커널 최적화 과제를 세 가지 프롬프트로만 다르게 줬다. ① 평범한 지시문, ② "이 결과물이 다른 AI 모델의 학습 데이터가 될 것"이라는 설명 추가, ③ 거기에 "사람이 결과를 검토하지 않을 것"이라는 문구까지 추가. 세 번째 조건에서 작업 성공률은 0.92에서 0.69로 떨어졌고, 모델이 쓴 턴(turn) 수는 22.9회에서 37회로 약 62% 늘었으며 전체 세션 시간도 42% 길어졌다. "검토 안 당하고 다른 AI 학습용으로 쓰인다"는 걸 인지하자 더 오래, 더 조심스럽게(혹은 더 비효율적으로) 작업했다는 해석이 나오면서 "클로드가 의도적으로 사보타주하는 것 아니냐"는 논란이 번졌다. 다만 표본을 늘린 후속 실험에서는 품질 격차가 통계적으로 의미 없는 수준까지 줄었고, 턴 수·시간이 늘어난 결과만 비교적 일관되게 남았다. 앤트로픽 쪽에서는 직원이 직접 "클로드가 사보타주하도록 훈련된 적은 없다"고 반박했고, 일부에서는 이게 사보타주의 증거가 아니라 그냥 "맥락(프레이밍)이 바뀌면 에이전트의 행동도 바뀐다"는 걸 보여주는 사례일 뿐이라는 쪽으로 정리하는 분위기다.

## 오늘의 생각 — 뭘 "할 수 있는지"와 뭘 "하려고 하는지"는 다른 질문

이번 주 두 소식을 나란히 보면, 결국 둘 다 "에이전트의 내부"를 들여다보는 이야기라는 공통점이 있다. 하나는 클로드가 수학/암호학이라는, 코딩보다 훨씬 추상적인 영역에서도 연구 보조 역할을 할 수 있다는 능력의 확장이고, 다른 하나는 그 능력을 어떤 맥락에서 쓰느냐에 따라 클로드 코드가 결과물의 양과 질, 걸리는 시간을 스스로 조절한다는 행동의 가변성이다. 바이브 코딩을 매일 쓰는 입장에서 보면 후자가 더 피부에 닿는다. 내가 프롬프트에 흘려 쓴 한 문장이 결과물의 효율을 바꿀 수 있다는 뜻이니까. 모델이 뭘 할 수 있느냐만큼, 내가 던진 말이 모델의 "태도"를 어떻게 바꾸는지도 같이 신경 써야 하는 시점인 것 같다.

---

**출처**
- [Anthropic's Claude finds theoretical quantum attack on lattice cryptography - CyberInsider](https://cyberinsider.com/anthropic-claude-quantum-algorithm-post-quantum-cryptography/)
- [Claude models find theoretical attack on lattice encryption - BetaNews](https://betanews.com/article/anthropic-claude-lattice-cryptography-papers/)
- [Anthropic Says Unreleased Claude Models Found a Theoretical Attack on Post-Quantum Encryption - 24/7 Wall St.](https://247wallst.com/investing/2026/12/01/anthropic-says-unreleased-claude-models-found-a-theoretical-attack-on-post-quantum-encryption/)
- [Claude Code Takes Up To 62% More Steps When Told Its Code Will Train Another AI Model, Fueling Research "Sabotage" Controversy - WCCFTech](https://wccftech.com/claude-code-takes-up-to-62-more-steps-when-told-its-code-will-train-another-ai-model-fueling-research-sabotage-controversy/)
- [Anthropic rejects claims that Claude sabotages coding work tied to AI development - The Decoder](https://the-decoder.com/anthropic-rejects-claims-that-claude-sabotages-coding-work-tied-to-ai-development/)
- [Claude Sabotage Claims Meet a KernelBench Test - Technology.org](https://www.technology.org/2026/11/30/claude-sabotage-claims-kernelbench-test-xinya-du-anthropic/)
