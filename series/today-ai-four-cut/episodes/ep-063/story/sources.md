# 출처 기록

- 조사 시각: 2026-12-03 09:05 KST
- 선정 제목: AI가 양자내성 암호의 약점을 찾았다
- 사건일: 2026-11-30
- 선정 이유: 최근 48시간의 보도와 공식 후속 평가를 검색해 연구 원문, 21명 암호학자 패널의 독립 평가, 영국 NCSC의 공식 성명을 모두 열었다. AI가 수학 연구에 기여한 구체적 결과와 현재 표준이 깨진 것은 아니라는 핵심 한계를 한 회차에서 함께 설명할 수 있어 선정했다.

## 1차 출처

- URL: https://github.com/anthropics/formal-math/tree/main/lattices
- 제목: Four papers on lattices: a Lean 4 formalization
- 게시자: Anthropic formal-math
- 게시일: 2026-11-30
- 확인 내용: 네 편의 격자 암호 논문과 Lean 4 형식화가 공개됐다. 저장소는 결과를 미공개 Claude 연구 모델이 발견했고 형식화도 AI 모델이 작성했다고 밝힌다. 핵심 결과는 점근적이며 현재 ML-KEM·ML-DSA 매개변수에 실용적이지 않다고 명시한다.

## 독립 확인 1

- URL: https://cirg.org/statements/1/
- 제목: Initial Assessment of Anthropic’s Findings on Lattice Cryptography
- 게시자: Cryptography Incident Review Group
- 게시일: 2026-11-30
- 확인 내용: 21명의 암호학자 패널은 일부 구조화 격자 문제에 대한 양자 준다항시간 알고리즘이라는 주장을 검토했다. 현재 NIST 표준에 적용하면 기존 공격보다도 훨씬 많은 계산이 필요하고 대규모 양자컴퓨터가 필요해 실전 공격과 거리가 멀다고 평가했다.

## 독립 확인 2

- URL: https://www.ncsc.gov.uk/news/ncsc-statement-on-recent-post-quantum-cryptography-research
- 제목: NCSC statement on recent post-quantum cryptography research
- 게시자: UK National Cyber Security Centre
- 게시일: 2026-12-01
- 확인 내용: 연구가 현재 표준화·배포된 ML-KEM·ML-DSA에 위협이 아니며, 실전 공격으로 만들기 위한 자원이 현실적인 미래 컴퓨터의 능력을 훨씬 넘는다고 설명한다. 양자내성 암호 전환은 계속하고 암호 교체 유연성을 준비하라고 권고한다.

## 회차에 사용한 원자 주장

- C1 — Anthropic은 미공개 Claude 연구 모델이 발견한 격자 암호 연구 네 편을 공개했다. [연구 원문]
- C2 — 가장 두드러진 결과는 일부 구조화 격자 문제를 이론상 더 빠르게 공격하는 양자 알고리즘이다. [연구 원문, CIRG]
- C3 — 연구 원문은 결과가 점근적이며 현재 ML-KEM·ML-DSA 매개변수에는 실용적이지 않다고 명시한다. [연구 원문]
- C4 — CIRG는 이 결과가 현재 NIST의 ML-KEM·ML-DSA 표준을 깨지 못한다고 평가했다. [CIRG]
- C5 — 현재 표준을 공격하려면 기존 최선의 공격보다도 훨씬 큰 계산량과 대규모 양자컴퓨터가 필요하다. [CIRG, NCSC]
- C6 — 정부 기관은 양자내성 암호 전환을 계속하되 알고리즘 교체가 쉬운 설계를 준비하라고 권고한다. [NCSC]

## 불확실성 잠금

새 알고리즘의 점근적 의미는 확인됐지만 현재 배포된 암호 체계를 깨거나 NIST 표준을 실전에서 공격하는 결과가 아니다. 필요한 양자컴퓨터와 계산량은 현실과 매우 멀며, 앞으로의 개선 가능성은 사실처럼 단정하지 않는다.

## 출처 지문과 중복 확인

- 출처 지문: `https://github.com/anthropics/formal-math/tree/main/lattices|2026-11-30`
- 원장 비교: ep-001부터 ep-062까지의 지문과 달라 중복 없음.

## 검토 후 제외한 후보

- 2026-12-02 Gemini 4 Live·Live Translate: 최근성은 가장 높았지만 회사 자체 품질 수치 중심의 제품 발표여서 독립적인 실제 사용 검증이 아직 제한적이었다.
- 2026-12-01 Amazon Ergo: 공개 가중치와 코딩 성능은 의미가 있지만 출시 직후라 독립 평가가 충분히 축적되지 않았다.
- 2026-12-01 OpenAI·AWS 협력 확대: 기업용 보안·생산 지원 계획은 확인했지만 구체적으로 검증된 단일 기술 변화보다 홍보성 협력 발표의 비중이 컸다.
