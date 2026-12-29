# 특성 공학과 SHAP: 좋은 입력을 만들고, 모델의 판단을 나눠 보기

📊 AI › 머신러닝 · 2026-12-29 · 중급

> 💡 특성 공학은 도메인 지식으로 원시 데이터를 모델이 쓰기 좋은 입력으로 바꾸는 일이고, SHAP은 게임 이론의 섀플리 값으로 각 예측을 특성별 기여로 공정하게 나눠 보여 준다.

## 특성 공학

원시 신호(전압 곡선 수천 점)를 그대로 쓰기보다 물리적 의미가 있는 값(dQ/dV 피크 위치, 사이클 간 방전 곡선 차이의 분산, 내부 저항)으로 요약하면 적은 데이터로도 잘 학습된다. 좋은 특성은 대개 모델 종류를 바꾸는 것보다 성능을 더 크게 올린다. 반대로 정답 정보를 몰래 담은 특성은 누수를 일으킨다.

## SHAP

섀플리 값은 협력 게임에서 각 참여자의 공헌을 모든 참여 순서에 대해 평균한 값이다. SHAP은 특성을 참여자로, 예측값을 보상으로 보고 각 특성의 기여를 계산한다. 모든 특성의 SHAP 값을 더하면 (예측 − 평균 예측)이 정확히 된다. 나무 모델에는 빠른 TreeSHAP이 있다.

## 해석의 한계

SHAP은 '모델이 어떻게 판단했는가'를 보여 줄 뿐 인과관계를 보여 주지 않는다. 특성끼리 상관이 크면 기여가 엉뚱하게 나뉠 수 있다. 전역 중요도(평균 |SHAP|)와 개별 예측 설명을 구분해 써야 한다.

## 🧮 핵심 수식·원리

```
φ_i = Σ_{S⊆F\{i}} [|S|!(|F|−|S|−1)! / |F|!] · [f(S∪{i}) − f(S)]
f(x) = φ_0 + Σ φ_i  (φ_0: 평균 예측)
```

## 🔍 예시·적용

초기 100사이클 데이터로 수명을 예측한 대표 연구에서는 10번째와 100번째 사이클의 방전 곡선 차이 ΔQ(V)의 분산이라는 특성 하나가 수명과 매우 강한 상관을 보였다. 도메인 지식에서 나온 특성의 힘을 보여 준 예다.

## ⚠️ 흔한 오해

SHAP 값이 큰 특성을 바꾸면 결과도 그만큼 바뀐다고 해석하기 쉽지만, 이는 모델 안에서의 기여일 뿐 실제 물리 시스템에서 그 변수를 조작한 효과와는 다르다.

## 🔗 배터리 × AI

공정·조성 변수에 대한 SHAP 분석은 실험 연구자에게 '어떤 변수부터 조사할지' 가설을 주는 도구로 쓰인다. 다만 확인은 통제 실험으로 해야 한다.

## ❓ 퀴즈

어떤 표본의 모든 특성 SHAP 값을 더하면?

- A. 항상 0
- B. 그 표본의 예측값 − 평균 예측값
- C. 정답 y
- D. 특성 개수

<details><summary>정답 보기</summary>

**B** — SHAP은 가산성을 만족해 φ_0(평균 예측)에 모든 φ_i를 더하면 그 표본의 예측값이 된다.

</details>

## 🏷 키워드

특성 공학 (feature engineering) · 섀플리 값 (Shapley value) · 설명 가능한 AI (explainable AI)

## ➡️ 다음에 공부할 것

- 그래디언트 부스팅(XGBoost, LightGBM)
- dQ/dV 미분 용량 분석

## 📚 참고 문헌

- S. M. Lundberg, S.-I. Lee, A unified approach to interpreting model predictions, NeurIPS, 2017
- K. A. Severson et al., Data-driven prediction of battery cycle life before capacity degradation, Nature Energy, 2019

## 🔗 더 읽어보기

- [📖 위키백과](https://en.wikipedia.org/w/index.php?search=Shapley+value+machine+learning)
- [🎓 Google Scholar](https://scholar.google.com/scholar?q=Shapley+value+machine+learning)
- [📄 arXiv](https://arxiv.org/search/?query=Shapley+value+machine+learning&searchtype=all)
