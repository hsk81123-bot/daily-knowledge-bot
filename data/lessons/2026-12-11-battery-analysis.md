# XAS: 원소별 산화수와 주변 구조를 골라 본다

🔬 배터리 › 분석법 · 2026-12-11 · 심화

> 💡 XAS는 특정 원소의 흡수단 근처 X선 흡수를 측정해, XANES로 산화 상태를, EXAFS로 주변 원자까지의 거리와 개수를 원소별로 알려 준다.

## 원리

X선 에너지를 바꾸며 시료의 흡수를 재면 특정 원소의 내각 전자를 떼어낼 수 있는 에너지(흡수단)에서 흡수가 급격히 커진다. 흡수단 에너지는 원소마다 달라 Ni, Co, Mn을 하나씩 골라 볼 수 있다. 에너지를 연속으로 바꿔야 해서 주로 방사광 가속기에서 측정한다.

## XANES

흡수단 근처(대략 수십 eV 범위)의 모양과 위치를 본다. 산화수가 높을수록 흡수단이 높은 에너지 쪽으로 이동하므로, 기준 시료와 비교해 충방전 중 어떤 금속이 얼마나 산화·환원되는지 알 수 있다. 예를 들어 NCM에서 충전 중 Ni K-흡수단이 크게 이동하는 것은 니켈이 주된 산화환원 원소라는 증거다.

## EXAFS

흡수단 위 수백 eV에 나타나는 진동은 튀어나간 광전자파가 주변 원자에 산란되어 생긴다. 이를 푸리에 변환하고 피팅하면 중심 원자 주위 원자까지의 거리, 배위수, 무질서도를 얻는다. 결정성이 낮거나 비정질인 물질의 국소 구조도 볼 수 있어 XRD를 보완한다.

## 🧮 핵심 수식·원리

```
EXAFS 식(개략): χ(k) = Σ_j N_j·S0²·F_j(k)·e^(−2k²σ_j²)·e^(−2R_j/λ) / (k·R_j²) · sin(2kR_j + δ_j(k))
N: 배위수, R: 거리, σ²: 무질서도
```

## 🔍 예시·적용

operando XAS로 NCM 셀을 충전하면 처음에는 Ni 흡수단이 크게 이동하고, 높은 충전 상태에서는 이동이 둔해지며 산소의 기여(산소 산화환원)가 논의된다.

## ⚠️ 흔한 오해

투과 모드 XAS는 시료 전체의 평균을 보므로 표면 변화는 잘 드러나지 않는다. 표면을 보려면 전자 수율 모드나 연 X선(soft X-ray) 측정이 필요하다.

## 🔗 배터리 × AI

시뮬레이션한 XANES 스펙트럼으로 신경망을 학습시켜 실험 스펙트럼에서 산화수와 배위 구조를 바로 예측하는 연구가 활발하다.

## ❓ 퀴즈

XANES에서 흡수단이 높은 에너지 쪽으로 이동하면 보통 그 원소의 산화수는?

- A. 낮아졌다
- B. 높아졌다
- C. 변하지 않았다
- D. 0이 되었다

<details><summary>정답 보기</summary>

**B** — 산화수가 높을수록 내각 전자가 더 강하게 묶여 흡수단이 높은 에너지로 이동한다.

</details>

## 🏷 키워드

X선 흡수 분광법 (X-ray absorption spectroscopy) · 흡수단 (absorption edge) · 배위수 (coordination number)

## ➡️ 다음에 공부할 것

- XRD와 operando XRD
- 층상 양극재 NCM의 구조와 니켈 함량

## 🔗 더 읽어보기

- [📖 위키백과](https://en.wikipedia.org/w/index.php?search=X-ray+absorption+spectroscopy)
- [🎓 Google Scholar](https://scholar.google.com/scholar?q=X-ray+absorption+spectroscopy)
- [📺 YouTube](https://www.youtube.com/results?search_query=X-ray+absorption+spectroscopy)
