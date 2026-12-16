# 스피넬 LMO: 3차원 통로로 빠르지만 망간 용출이 약점

🧪 배터리 › 소재 · 2026-12-16 · 중급

> 💡 LiMn₂O₄는 리튬이 3차원 통로로 움직여 출력이 좋고 값이 싸지만, 고온에서 망간이 녹아 나와 수명이 짧아지기 쉽다.

## 구조

LMO는 입방정 스피넬 구조(Fd-3m)다. 망간은 팔면체 자리(16d), 리튬은 사면체 자리(8a)에 있고, 리튬이 지나는 통로가 3차원으로 연결되어 있다. 그래서 층상 구조보다 리튬 확산 경로가 다양하고 율속 특성이 좋다.

## 전압과 용량

약 4 V 부근에서 Mn³⁺/Mn⁴⁺ 반응으로 리튬이 빠지고 들어가며, 이론 용량은 약 148 mAh/g다. 리튬을 더 넣어 3 V 영역까지 쓰면 Mn³⁺가 많아지면서 얀-텔러 왜곡이 일어나 입방정이 정방정으로 바뀌고 구조가 크게 손상된다.

## 망간 용출

전해질의 LiPF₆가 수분과 반응해 생긴 HF가 표면을 공격하면, 2Mn³⁺ → Mn⁴⁺ + Mn²⁺ 불균등화 반응으로 생긴 Mn²⁺가 전해질에 녹는다. 녹은 망간은 음극으로 가서 SEI를 망가뜨려 용량 감소를 가속한다. 고온일수록 심하다. 일부 망간을 다른 원소로 치환하거나 표면을 코팅해 이를 줄인다.

## 🧮 핵심 수식·원리

```
LiMn2O4 ⇌ Mn2O4(λ-MnO2) + Li⁺ + e⁻
불균등화: 2Mn³⁺ → Mn⁴⁺ + Mn²⁺(용해)
```

## 🔍 예시·적용

초기 전기차 일부는 LMO와 NCM을 섞은 양극을 썼다. LMO의 출력과 낮은 가격, NCM의 용량을 함께 얻기 위해서였다. 고전압 변형인 LiNi0.5Mn1.5O4(LNMO)는 약 4.7 V에서 작동하지만 이 전압을 견딜 전해질이 과제다.

## ⚠️ 흔한 오해

얀-텔러 왜곡은 망간이 있다고 항상 일어나는 것이 아니라, Mn³⁺ 비율이 높아질 때(평균 산화수가 3.5 이하로 내려갈 때) 두드러진다. 그래서 4 V 영역만 쓰면 비교적 안정하다.

## 🔗 배터리 × AI

전이금속 용출과 같은 열화는 사이클 데이터만 보고 원인을 구분하기 어렵다. 전압 곡선 특징을 추출해 열화 모드를 분류하는 머신러닝 연구가 활발하다.

## ❓ 퀴즈

LMO에서 3 V 영역까지 방전하면 구조가 크게 손상되는 원인은?

- A. 산소 방출
- B. Mn³⁺의 얀-텔러 왜곡
- C. 리튬 덴드라이트
- D. SEI 두께 증가

<details><summary>정답 보기</summary>

**B** — Mn³⁺가 많아지면 얀-텔러 효과로 입방정이 정방정으로 바뀌며 큰 부피 변화와 균열이 생긴다.

</details>

## 🏷 키워드

스피넬 (spinel) · 얀-텔러 효과 (Jahn–Teller effect) · 망간 용출 (manganese dissolution)

## ➡️ 다음에 공부할 것

- 전이금속 용출과 크로스토크
- 양극 표면 코팅(Al2O3, LiNbO3 등)

## 📚 참고 문헌

- M. M. Thackeray et al., Lithium insertion into manganese spinels, Materials Research Bulletin, 1983

## 🔗 더 읽어보기

- [📖 위키백과](https://en.wikipedia.org/w/index.php?search=Lithium+manganese+oxide+spinel)
- [🎓 Google Scholar](https://scholar.google.com/scholar?q=Lithium+manganese+oxide+spinel)
- [📺 YouTube](https://www.youtube.com/results?search_query=Lithium+manganese+oxide+spinel)
