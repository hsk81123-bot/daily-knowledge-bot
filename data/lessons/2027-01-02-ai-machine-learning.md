# 정밀도·재현율·ROC-AUC: 정확도만 보면 속는다

📊 AI › 머신러닝 · 2027-01-02 · 입문

> 💡 분류 모델은 혼동 행렬에서 계산한 정밀도(맞다고 한 것 중 실제로 맞은 비율)와 재현율(실제 맞는 것 중 찾아낸 비율), 임계값 전체를 보는 ROC-AUC로 평가한다.

## 혼동 행렬

양성을 양성으로 맞힌 TP, 음성을 양성으로 틀린 FP, 양성을 음성으로 놓친 FN, 음성을 음성으로 맞힌 TN으로 나눈다. 정확도는 (TP+TN)/전체인데, 불량이 1%인 데이터에서 모두 정상이라고 하면 정확도 99%가 나온다. 그래서 정확도만으로는 부족하다.

## 정밀도와 재현율

정밀도 = TP/(TP+FP)는 '불량이라고 경고한 것 중 진짜 불량 비율', 재현율 = TP/(TP+FN)은 '진짜 불량 중 잡아낸 비율'이다. 임계값을 낮추면 재현율은 오르고 정밀도는 내려간다. 둘의 조화 평균이 F1 점수다. 무엇을 우선할지는 오경보와 놓침의 비용으로 정한다.

## ROC와 PR 곡선

ROC 곡선은 임계값을 바꾸며 FPR(가로)과 TPR=재현율(세로)을 그린 것이고, 그 아래 넓이 AUC는 무작위 양성 하나가 무작위 음성 하나보다 높은 점수를 받을 확률이다(0.5는 무작위, 1은 완벽). 양성이 매우 드물면 ROC-AUC가 좋아 보여도 실제 정밀도는 낮을 수 있어, 정밀도-재현율(PR) 곡선을 함께 본다.

## 🧮 핵심 수식·원리

```
Precision = TP / (TP + FP),  Recall = TP / (TP + FN)
F1 = 2·P·R / (P + R),  FPR = FP / (FP + TN)
```

## 🔍 예시·적용

생산 라인에서 내부 단락 위험 셀을 찾는 모델이라면, 위험 셀을 놓치는 비용이 매우 크므로 재현율을 높게 유지하는 임계값을 고르고, 늘어난 오경보는 추가 검사로 거른다.

## ⚠️ 흔한 오해

AUC가 높으면 어떤 임계값에서도 잘 작동한다고 생각하기 쉽지만, 실제 운영에서는 정해진 하나의 임계값에서의 정밀도·재현율이 중요하다.

## 🔗 배터리 × AI

배터리 불량·이상 탐지 데이터는 양성이 매우 드물어, PR 곡선과 재현율 기준 평가가 특히 중요하다.

## ❓ 퀴즈

불량이 매우 드문 데이터에서 '모두 정상'이라고 예측하는 모델의 재현율은?

- A. 100%
- B. 0%
- C. 50%
- D. 정확도와 같다

<details><summary>정답 보기</summary>

**B** — 불량을 하나도 양성으로 예측하지 않으므로 TP=0, 재현율 = 0이다. 정확도는 높게 나와도 쓸모가 없다.

</details>

## 🏷 키워드

정밀도 (precision) · 재현율 (recall) · ROC 곡선 (ROC curve)

## ➡️ 다음에 공부할 것

- 불균형 데이터 다루기
- 교차검증과 데이터 누수

## 📚 참고 문헌

- T. Saito, M. Rehmsmeier, The precision-recall plot is more informative than the ROC plot when evaluating binary classifiers on imbalanced datasets, PLOS ONE, 2015

## 🔗 더 읽어보기

- [📖 위키백과](https://en.wikipedia.org/w/index.php?search=Precision+and+recall)
- [🎓 Google Scholar](https://scholar.google.com/scholar?q=Precision+and+recall)
- [📄 arXiv](https://arxiv.org/search/?query=Precision+and+recall&searchtype=all)
