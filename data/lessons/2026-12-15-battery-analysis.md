# EIS: 주파수를 바꿔 가며 저항을 분해한다

🔬 배터리 › 분석법 · 2026-12-15 · 중급

> 💡 EIS는 작은 교류 신호를 여러 주파수로 가해 응답을 재고, 시간 상수가 다른 과정(옴 저항, 계면 반응, 확산)을 나이퀴스트 그래프 위에서 분리해 보여 준다.

## 원리

평형 근처에서 수 mV의 작은 사인파 전압(또는 전류)을 가하고 전류(또는 전압)의 진폭과 위상차를 잰다. 주파수를 보통 수 MHz~수 mHz 범위에서 바꾸며 측정한다. 빠른 과정은 높은 주파수에, 느린 과정은 낮은 주파수에 반응하므로 주파수별 응답이 과정별 정보를 담는다.

## 나이퀴스트 그래프

가로축 Z′(실수부), 세로축 −Z″(허수부)로 그린다. 고주파에서 실수축과 만나는 점이 옴 저항이고, 이어지는 반원(들)은 SEI와 전하전달처럼 저항과 정전용량이 병렬인 과정, 저주파의 45° 직선은 확산(바르부르크 임피던스)이다. 반원 지름이 해당 저항 크기다.

## 등가회로 피팅

측정 데이터를 R, C, CPE(일정 위상 요소), 바르부르크 요소로 만든 회로에 맞춰 각 값을 구한다. 대표적인 것은 R_s − (R_ct ∥ CPE) − W 구조의 랜들스 회로다. 다만 서로 다른 회로가 같은 데이터에 똑같이 잘 맞을 수 있어, 회로 선택은 물리적 근거와 함께 해야 한다. 측정 전 크라머스-크로니히 검사로 데이터 신뢰성을 확인한다.

## 🧮 핵심 수식·원리

```
Z(ω) = V(ω)/I(ω),  RC 병렬: Z = R / (1 + jωRC)
바르부르크: Z_W = σ·ω^(−1/2)·(1 − j)
반원 정점 주파수: f = 1 / (2πRC)
```

## 🔍 예시·적용

사이클 전후 EIS를 비교하면 옴 저항은 거의 그대로인데 중간 주파수 반원이 커지는 경우가 많다. 이는 전해질보다 계면(SEI·CEI, 전하전달) 저항이 늘었다는 신호다.

## ⚠️ 흔한 오해

등가회로 피팅 오차가 작다고 그 회로가 맞다는 뜻은 아니다. 소자 수를 늘리면 어떤 데이터도 잘 맞출 수 있으므로, 단순하고 해석 가능한 회로를 고르고 다른 측정으로 확인해야 한다.

## 🔗 배터리 × AI

EIS 스펙트럼은 SOH 추정용 머신러닝의 대표 입력이다. 스펙트럼 전체를 특징으로 써서 가우시안 프로세스로 남은 수명을 예측한 연구가 잘 알려져 있다.

## ❓ 퀴즈

나이퀴스트 그래프에서 고주파 쪽이 실수축과 만나는 값은?

- A. 전하전달 저항
- B. 옴(직렬) 저항
- C. 바르부르크 계수
- D. 이중층 정전용량

<details><summary>정답 보기</summary>

**B** — 고주파에서는 축전기가 단락처럼 행동해 직렬 옴 저항(전해질·접촉 등)만 남는다.

</details>

## 🏷 키워드

전기화학 임피던스 (electrochemical impedance) · 등가회로 (equivalent circuit) · 바르부르크 임피던스 (Warburg impedance)

## ➡️ 다음에 공부할 것

- DRT(완화 시간 분포) 분석
- 계면 저항의 분리와 해석

## 📚 참고 문헌

- M. E. Orazem, B. Tribollet, Electrochemical Impedance Spectroscopy, 2nd ed., 2017
- Y. Zhang et al., Identifying degradation patterns of lithium ion batteries from impedance spectroscopy using machine learning, Nature Communications, 2020

## 🔗 더 읽어보기

- [📖 위키백과](https://en.wikipedia.org/w/index.php?search=Electrochemical+impedance+spectroscopy)
- [🎓 Google Scholar](https://scholar.google.com/scholar?q=Electrochemical+impedance+spectroscopy)
- [📺 YouTube](https://www.youtube.com/results?search_query=Electrochemical+impedance+spectroscopy)
