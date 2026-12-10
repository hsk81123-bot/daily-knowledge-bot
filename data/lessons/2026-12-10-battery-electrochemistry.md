# DFN 모델: 다공성 전극을 1차원 + 입자로 나눠 보기

⚡ 배터리 › 전기화학 · 2026-12-10 · 심화

> 💡 DFN(P2D) 모델은 전극을 두께 방향 1차원 다공성 매질로 보고, 각 지점에 구형 입자를 붙여 전해질 이동, 고체 확산, 계면 반응을 함께 푸는 물리 기반 전지 모델이다.

## 구조: 의사 2차원

x축은 음극-분리막-양극을 지나는 두께 방향이고, 각 x 위치마다 반지름 방향 r축을 가진 대표 구형 입자가 있다. 그래서 의사 2차원(P2D) 모델이라 부른다. 다공성 전극 이론으로 고체와 전해질이 같은 공간을 나눠 쓴다고 보고 평균화한 식을 쓴다.

## 푸는 식들

(1) 입자 안 리튬 확산(Fick), (2) 전해질 속 리튬 농도 보존(확산 + 이동, 전이수 포함), (3) 고체 전위의 옴 법칙, (4) 전해질 전위(농도 효과 포함한 옴 법칙), (5) 입자 표면의 버틀러-볼머 반응. 이 다섯 묶음이 서로 연결된 비선형 편미분 방정식이 된다.

## 주요 가정과 단순화

입자는 같은 크기의 구, 전극은 두께 방향으로만 변하고, 전해질은 묽은(또는 농도 보정한) 이원 전해질로 본다. 온도는 보통 일정하다고 두거나 열 모델과 따로 연결한다. 더 빠르게 계산하려고 전해질 변화를 무시하면 단일 입자 모델(SPM)이 된다. 파라미터가 수십 개라 측정과 추정이 큰 과제다.

## 🧮 핵심 수식·원리

```
고체: ∂c_s/∂t = (D_s/r²)·∂/∂r(r²·∂c_s/∂r)
전해질: ε·∂c_e/∂t = ∂/∂x(D_eff·∂c_e/∂x) + (1−t₊)·a·j
계면: j = (i₀/F)·[exp(α_aFη/RT) − exp(−α_cFη/RT)]
```

## 🔍 예시·적용

오픈소스 PyBaMM을 쓰면 DFN·SPM 모델을 몇 줄 코드로 만들고, 파라미터 세트를 바꿔 방전 곡선과 전해질 농도 분포를 그려 볼 수 있다.

## ⚠️ 흔한 오해

DFN 모델이 정확하다고 해서 모든 열화를 설명하는 것은 아니다. 기본 모델에는 SEI 성장, 리튬 도금, 입자 균열이 없고, 이를 추가 하위 모델로 붙여야 한다.

## 🔗 배터리 × AI

DFN은 계산이 무거워 BMS에서 실시간으로 쓰기 어렵다. 그래서 DFN 시뮬레이션 데이터로 학습한 신경망 대리 모델이나 PINN이 빠른 대안으로 연구된다.

## ❓ 퀴즈

DFN 모델에서 전해질 변화를 무시하고 전극마다 입자 하나로 단순화한 모델은?

- A. 등가회로 모델
- B. 단일 입자 모델(SPM)
- C. 위상장 모델
- D. 분자동역학

<details><summary>정답 보기</summary>

**B** — 전해질 농도·전위 변화를 무시하고 전극당 대표 입자 하나만 푸는 것이 단일 입자 모델이다.

</details>

## 🏷 키워드

의사 2차원 모델 (pseudo-two-dimensional model) · 다공성 전극 이론 (porous electrode theory) · 단일 입자 모델 (single particle model)

## ➡️ 다음에 공부할 것

- 물리 정보 신경망(PINN)
- Fick 확산과 고체 내 확산 계수
- 버틀러-볼머 식과 교환 전류 밀도

## 📚 참고 문헌

- M. Doyle, T. F. Fuller, J. Newman, Modeling of galvanostatic charge and discharge of the lithium/polymer/insertion cell, J. Electrochem. Soc., 1993

## 🔗 더 읽어보기

- [📖 위키백과](https://en.wikipedia.org/w/index.php?search=Doyle%E2%80%93Fuller%E2%80%93Newman+model)
- [🎓 Google Scholar](https://scholar.google.com/scholar?q=Doyle%E2%80%93Fuller%E2%80%93Newman+model)
- [📺 YouTube](https://www.youtube.com/results?search_query=Doyle%E2%80%93Fuller%E2%80%93Newman+model)
