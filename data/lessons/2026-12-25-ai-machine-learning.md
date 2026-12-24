# PCA: 데이터가 가장 많이 퍼진 방향 찾기

📊 AI › 머신러닝 · 2026-12-25 · 입문

> 💡 PCA는 서로 상관된 많은 변수를 분산이 큰 순서의 서로 직교하는 새 축(주성분)으로 바꿔, 정보 손실을 최소로 하면서 차원을 줄인다.

## 원리

데이터를 평균이 0이 되게 맞춘 뒤 공분산 행렬을 구한다. 공분산 행렬의 고유벡터가 주성분 방향이고, 고유값이 그 방향의 분산이다. 고유값이 큰 순서대로 몇 개의 축만 남기면 데이터를 적은 수의 좌표로 요약할 수 있다. 실제 계산은 보통 특잇값 분해(SVD)로 한다.

## 몇 개를 남기나

누적 설명 분산 비율이 예를 들어 90~95%가 되는 지점이나, 고유값 그래프가 꺾이는 지점(scree plot의 팔꿈치)을 보고 정한다. 남긴 주성분으로 데이터를 다시 만들어 재구성 오차를 확인하기도 한다.

## 주의할 점

PCA는 선형 변환이라 곡선 구조는 잘 잡지 못한다. 변수의 단위가 다르면 큰 값을 가진 변수가 주성분을 지배하므로 보통 표준화한 뒤 쓴다. 분산이 큰 방향이 꼭 예측에 중요한 방향은 아니라는 점도 기억해야 한다. 비선형 차원 축소에는 커널 PCA, t-SNE, UMAP, 오토인코더가 쓰인다.

## 🧮 핵심 수식·원리

```
공분산: Σ = (1/n) XᵀX  (X: 평균 중심화)
Σ v_k = λ_k v_k,  설명 분산 비율 = λ_k / Σλ
```

## 🔍 예시·적용

수백 개 전압 점으로 된 방전 곡선 데이터에 PCA를 적용하면 처음 2~3개 주성분만으로 대부분의 변화를 설명할 수 있고, 주성분 점수 그래프에서 열화된 셀이 한쪽으로 모이는 것을 볼 수 있다.

## ⚠️ 흔한 오해

주성분 하나가 특정 물리 원인 하나에 대응한다고 해석하기 쉽지만, 주성분은 수학적으로 직교하도록 만든 축이라 여러 원인이 섞여 있을 수 있다.

## 🔗 배터리 × AI

XPS·ToF-SIMS·operando XRD처럼 채널이 많은 분석 데이터를 정리하는 첫 단계로 PCA가 널리 쓰인다. 음수가 없는 스펙트럼에는 NMF가 더 해석하기 쉬운 성분을 주기도 한다.

## ❓ 퀴즈

PCA의 첫 번째 주성분 방향은?

- A. 분산이 가장 작은 방향
- B. 분산이 가장 큰 방향
- C. 정답 y와 가장 상관이 큰 방향
- D. 무작위 방향

<details><summary>정답 보기</summary>

**B** — 첫 주성분은 데이터가 가장 넓게 퍼진(분산이 최대인) 방향, 즉 공분산 행렬의 최대 고유값 고유벡터다.

</details>

## 🏷 키워드

주성분 분석 (principal component analysis) · 고유값 분해 (eigendecomposition) · 차원 축소 (dimensionality reduction)

## ➡️ 다음에 공부할 것

- k-means와 군집 평가
- 오토인코더와 VAE
- ToF-SIMS 깊이 분석

## 📚 참고 문헌

- I. T. Jolliffe, J. Cadima, Principal component analysis: a review and recent developments, Phil. Trans. R. Soc. A, 2016

## 🔗 더 읽어보기

- [📖 위키백과](https://en.wikipedia.org/w/index.php?search=Principal+component+analysis)
- [🎓 Google Scholar](https://scholar.google.com/scholar?q=Principal+component+analysis)
- [📄 arXiv](https://arxiv.org/search/?query=Principal+component+analysis&searchtype=all)
