# 전이금속 용출: 양극에서 녹아 음극을 망가뜨린다

🧱 배터리 › 계면 · 2026-12-17 · 심화

> 💡 양극에서 녹아 나온 Mn·Ni·Co 이온은 전해질을 지나 음극에 쌓여 SEI를 망가뜨리는데, 이렇게 한 전극의 반응이 다른 전극에 영향을 주는 것을 크로스토크라 한다.

## 용출 원인

LiPF₆ 분해로 생긴 HF가 양극 표면을 공격하거나, 높은 전위와 고온에서 표면 구조가 불안정해지면 전이금속 이온이 전해질로 녹아 나온다. LMO에서는 Mn³⁺의 불균등화가, 고니켈 소재에서는 표면 상전이와 산소 손실이 용출을 키운다. 온도가 높을수록 훨씬 심해진다.

## 음극에서 벌어지는 일

녹은 금속 이온은 음극 쪽으로 이동해 낮은 전위에서 환원되어 SEI 안이나 위에 쌓인다. 이 금속이나 금속 화합물은 전해질 환원을 촉진하는 촉매처럼 작용해 SEI가 계속 두꺼워지고 리튬이 소모된다. 그래서 양극에서 녹은 양은 적어도 음극 쪽 열화가 크게 나타날 수 있다.

## 그 밖의 크로스토크

양극에서 생긴 산화 생성물이나 가스가 음극으로 가서 반응하거나, 음극에서 생긴 환원 생성물이 양극으로 가서 산화되는 왕복 반응도 크로스토크다. 전극 하나만 분석하면 원인을 놓치기 쉬워, 대칭 셀이나 분리한 전극으로 다시 조립한 셀을 써서 원인을 나눈다.

## 🧮 핵심 수식·원리

```
HF 공격(예): LiMn2O4 + HF → MnF2(용해), H2O ...
음극 쪽: Mn²⁺ + 2e⁻ → Mn⁰ (SEI 내 석출, 전해질 환원 촉진)
```

## 🔍 예시·적용

고온 사이클 후 음극을 ICP로 분석하면 사이클 수에 따라 음극의 망간·니켈 양이 늘어나는 것을 확인할 수 있고, 이 양과 용량 손실이 상관관계를 보이는 경우가 많다.

## ⚠️ 흔한 오해

양극에서 일어난 열화는 양극만 분석하면 된다고 생각하기 쉽지만, 용출된 금속의 피해는 주로 음극에서 나타난다. 크로스토크는 전지를 하나의 시스템으로 봐야 하는 이유다.

## 🔗 배터리 × AI

양극·음극을 각각 분석한 데이터와 셀 전체 데이터를 함께 쓰는 멀티모달 학습으로 열화 원인을 분리하려는 시도가 있다.

## ❓ 퀴즈

양극에서 녹은 전이금속이 주로 피해를 주는 곳은?

- A. 알루미늄 집전체
- B. 음극 SEI
- C. 분리막 셧다운층
- D. 셀 케이스

<details><summary>정답 보기</summary>

**B** — 용출된 금속 이온은 음극에서 환원되어 SEI에 쌓이고, 전해질 환원을 촉진해 리튬 소모를 늘린다.

</details>

## 🏷 키워드

전이금속 용출 (transition metal dissolution) · 크로스토크 (crosstalk) · 촉매적 SEI 성장 (catalytic SEI growth)

## ➡️ 다음에 공부할 것

- 스피넬 LMO 양극재
- 양극 표면 코팅(Al2O3, LiNbO3 등)

## 📚 참고 문헌

- C. Zhan, T. Wu, J. Lu, K. Amine, Dissolution, migration, and deposition of transition metal ions in Li-ion batteries exemplified by Mn-based cathodes – a critical review, Energy & Environmental Science, 2018

## 🔗 더 읽어보기

- [📖 위키백과](https://en.wikipedia.org/w/index.php?search=Transition+metal+dissolution+cathode)
- [🎓 Google Scholar](https://scholar.google.com/scholar?q=Transition+metal+dissolution+cathode)
- [📺 YouTube](https://www.youtube.com/results?search_query=Transition+metal+dissolution+cathode)
