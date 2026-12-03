# C-rate: 1시간에 다 쓰는 전류가 1C

⚡ 배터리 › 전기화학 · 2026-12-04 · 입문

> 💡 C-rate는 셀 용량을 기준으로 전류 크기를 나타내는 단위로, 1C는 정격 용량을 1시간에 충전 또는 방전하는 전류다.

## 정의

용량 3 Ah 셀에서 1C는 3 A, 2C는 6 A, C/10(0.1C)은 0.3 A다. 이론적으로 1C로 방전하면 1시간, 2C면 30분, C/10이면 10시간이 걸린다. 크기가 다른 셀이나 소재를 같은 조건으로 비교하기 위해 쓴다. 소재 연구에서는 '1C = 특정 mA/g'처럼 기준 용량을 따로 정해 쓰기도 한다.

## 율속 특성

C-rate를 높이면 과전압이 커져 전압이 차단 전압에 일찍 도달하므로 꺼낼 수 있는 용량이 줄어든다. 여러 C-rate에서 얻는 용량을 비교한 것이 율속 특성(rate capability)이다. 저항, 확산, 전해질 농도 분극 중 무엇이 병목인지에 따라 줄어드는 양상이 다르다.

## 전극 설계와의 관계

에너지 밀도를 높이려고 전극을 두껍게 만들면 이온이 이동할 거리가 길어져 율속 특성이 나빠진다. 그래서 에너지형 셀과 출력형 셀은 같은 소재라도 전극 두께, 기공률, 입자 크기가 다르다. 실제 활용에서는 충전 C-rate가 리튬 도금 위험과 직결된다.

## 🧮 핵심 수식·원리

```
I [A] = C-rate × Q_nominal [Ah]
방전 시간(이상적) ≈ 1 / C-rate [h]
```

## 🔍 예시·적용

율속 시험에서는 보통 C/10, C/5, C/2, 1C, 2C, 5C 순서로 몇 사이클씩 돌린 뒤 다시 C/10으로 돌아와, 용량이 회복되는지로 고율 시험 중 손상이 생겼는지 확인한다.

## ⚠️ 흔한 오해

1C 방전이 정확히 1시간 걸리는 것은 아니다. 과전압 때문에 용량을 다 못 꺼내서 대개 1시간보다 짧다.

## 🔗 배터리 × AI

충전 C-rate를 SOC에 따라 바꾸는 다단계 충전 프로토콜의 최적 조합을 베이지안 최적화와 수명 예측 모델로 찾은 연구가 잘 알려져 있다.

## ❓ 퀴즈

용량 5 Ah 셀을 0.5C로 충전하는 전류는?

- A. 0.5 A
- B. 2.5 A
- C. 5 A
- D. 10 A

<details><summary>정답 보기</summary>

**B** — I = 0.5 × 5 Ah = 2.5 A이며, 이상적으로 약 2시간이 걸린다.

</details>

## 🏷 키워드

C-rate · 율속 특성 (rate capability) · 후막 전극 (thick electrode)

## ➡️ 다음에 공부할 것

- Fick 확산과 고체 내 확산 계수
- 리튬 도금(lithium plating)

## 📚 참고 문헌

- P. M. Attia et al., Closed-loop optimization of fast-charging protocols for batteries with machine learning, Nature, 2020

## 🔗 더 읽어보기

- [📖 위키백과](https://en.wikipedia.org/w/index.php?search=C-rate+battery)
- [🎓 Google Scholar](https://scholar.google.com/scholar?q=C-rate+battery)
- [📺 YouTube](https://www.youtube.com/results?search_query=C-rate+battery)
