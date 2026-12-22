# RNN과 LSTM: 순서가 있는 데이터를 기억하며 읽는다

🧠 AI › 딥러닝 · 2026-12-23 · 중급

> 💡 RNN은 이전 단계의 은닉 상태를 다음 단계로 넘기며 시계열을 처리하고, LSTM은 게이트로 정보를 선택적으로 저장·삭제해 긴 시간 의존성을 학습한다.

## RNN

각 시점의 입력과 이전 은닉 상태를 같은 가중치로 결합해 새 은닉 상태를 만든다. 시간에 따라 같은 계산을 반복하므로 길이가 다른 시퀀스를 다룰 수 있다. 하지만 시간을 거슬러 역전파할 때 같은 가중치가 반복해 곱해져 기울기가 소실되거나 폭발하기 쉬워, 먼 과거 정보를 학습하기 어렵다.

## LSTM

LSTM은 셀 상태라는 별도의 기억 통로를 두고, 망각 게이트(무엇을 지울지), 입력 게이트(무엇을 쓸지), 출력 게이트(무엇을 내보낼지)로 정보를 조절한다. 셀 상태는 덧셈으로 갱신되어 기울기가 오래 유지된다. GRU는 게이트를 두 개로 줄인 간단한 변형이다.

## 지금의 위치

긴 시퀀스와 대규모 데이터에서는 병렬 계산이 가능한 트랜스포머가 RNN을 많이 대체했다. 하지만 입력이 한 단계씩 들어오는 실시간 추정(BMS), 작은 데이터, 계산 자원이 제한된 장치에서는 LSTM·GRU가 여전히 실용적이다. 최근에는 상태 공간 모델(SSM)처럼 RNN의 효율과 긴 기억을 함께 노리는 구조도 연구된다.

## 🧮 핵심 수식·원리

```
RNN: h_t = tanh(W_x x_t + W_h h_{t−1} + b)
LSTM: f_t = σ(·), i_t = σ(·), o_t = σ(·)
      c_t = f_t ⊙ c_{t−1} + i_t ⊙ tanh(·),  h_t = o_t ⊙ tanh(c_t)
```

## 🔍 예시·적용

차량 주행 중 전류·전압·온도를 1초 간격으로 넣어 SOC를 추정하는 LSTM은, 이전 시점까지의 정보를 은닉 상태에 담아 매 시점 바로 출력을 낼 수 있어 실시간 추정에 적합하다.

## ⚠️ 흔한 오해

LSTM은 무한히 긴 과거를 기억한다고 생각하기 쉽지만, 실제로는 수백 단계 이상의 의존성은 여전히 학습이 어렵다.

## 🔗 배터리 × AI

SOC·SOH 추정, 남은 수명 예측 등 배터리 시계열 문제에서 LSTM은 가장 많이 연구된 딥러닝 구조 중 하나다. 물리 모델(등가회로)과 결합한 하이브리드 형태도 많다.

## ❓ 퀴즈

LSTM에서 이전 셀 상태 중 무엇을 지울지 정하는 게이트는?

- A. 입력 게이트
- B. 망각 게이트
- C. 출력 게이트
- D. 리셋 게이트

<details><summary>정답 보기</summary>

**B** — 망각 게이트 f_t가 이전 셀 상태 c_{t−1}에 곱해져 얼마나 유지·삭제할지 정한다.

</details>

## 🏷 키워드

순환 신경망 (recurrent neural network) · 장단기 메모리 (long short-term memory) · 시간 역전파 (backpropagation through time)

## ➡️ 다음에 공부할 것

- 어텐션 메커니즘
- 올리빈 구조 LFP 양극재

## 📚 참고 문헌

- S. Hochreiter, J. Schmidhuber, Long short-term memory, Neural Computation, 1997

## 🔗 더 읽어보기

- [📖 위키백과](https://en.wikipedia.org/w/index.php?search=Long+short-term+memory)
- [🎓 Google Scholar](https://scholar.google.com/scholar?q=Long+short-term+memory)
- [📄 arXiv](https://arxiv.org/search/?query=Long+short-term+memory&searchtype=all)
