# 기술 논리: OWL 뒤에 있는 수학

🕸️ AI › 온톨로지 · 2027-01-01 · 심화

> 💡 기술 논리는 개념(클래스)과 역할(관계)을 구성자로 조합해 표현하는 1차 논리의 결정 가능한 부분 집합으로, OWL의 의미와 추론이 이 위에서 정의된다.

## 기본 구성자

개념 이름(전극), 역할 이름(hasPart)에 교집합(⊓), 합집합(⊔), 부정(¬), 존재 제약(∃hasPart.양극: 적어도 하나의 양극을 부분으로 가진 것), 전칭 제약(∀hasPart.전극부품: 부분이 모두 전극부품인 것)을 조합한다. 기본 언어 ALC에 역역할, 개수 제약 등을 더한 것이 OWL 2 DL의 바탕인 SROIQ다.

## 의미와 추론 문제

각 개념은 해석 영역의 부분 집합으로, 역할은 원소 쌍의 집합으로 해석된다. 주요 추론 문제는 (1) 포함 관계 판정(A ⊑ B인가), (2) 만족 가능성(어떤 개념이 원소를 가질 수 있나), (3) 일관성(지식베이스에 모순이 없나), (4) 개체 판정(이 개체가 그 개념에 속하나)이다. 이 문제들이 항상 끝나는(결정 가능한) 알고리즘으로 풀린다는 것이 장점이다.

## 표현력과 계산의 균형

표현력을 늘리면 추론의 계산 복잡도가 급격히 커진다. 그래서 OWL 2에는 대규모 개념 계층에 맞는 EL, 데이터베이스 질의에 맞는 QL, 규칙 엔진에 맞는 RL 같은 가벼운 프로파일이 있다. 의료 온톨로지처럼 개념이 수십만 개인 경우 EL 프로파일로 빠르게 분류한다.

## 🧮 핵심 수식·원리

```
Cell ⊑ ∃hasPart.Cathode ⊓ ∃hasPart.Anode
FullCell ≡ Cell ⊓ ¬HalfCell
해석: (∃r.C)^I = { x | ∃y. (x, y) ∈ r^I ∧ y ∈ C^I }
```

## 🔍 예시·적용

'HalfCell ≡ Cell ⊓ ∃hasCounterElectrode.LithiumMetal'로 정의해 두면, 리튬 금속 상대 전극이 기록된 셀은 추론기가 자동으로 반쪽 셀로 분류한다.

## ⚠️ 흔한 오해

기술 논리가 일반 1차 논리만큼 무엇이든 표현할 수 있다고 생각하기 쉽지만, 결정 가능성을 지키기 위해 변수 사용 방식 등을 제한한 부분 집합이다. 일부 규칙은 표현할 수 없어 규칙 언어를 함께 쓴다.

## 🔗 배터리 × AI

기술 논리의 정의를 잘 쓰면 '어떤 측정이 어떤 시험 유형인가'를 사람이 일일이 태그하지 않아도 추론으로 분류할 수 있어, 대량의 배터리 시험 데이터 정리에 도움이 된다.

## ❓ 퀴즈

기술 논리에서 ∃hasPart.Cathode가 뜻하는 것은?

- A. 모든 부분이 양극인 것
- B. 적어도 하나의 양극을 부분으로 가진 것
- C. 양극이 아닌 것
- D. 양극의 개수가 0인 것

<details><summary>정답 보기</summary>

**B** — 존재 제약 ∃r.C는 r 관계로 C에 속하는 대상이 적어도 하나 있는 개체들의 집합이다.

</details>

## 🏷 키워드

기술 논리 (description logic) · 존재 제약 (existential restriction) · 결정 가능성 (decidability)

## ➡️ 다음에 공부할 것

- 추론기(reasoner)와 일관성 검사
- RDFS와 OWL

## 📚 참고 문헌

- F. Baader, I. Horrocks, C. Lutz, U. Sattler, An Introduction to Description Logic, Cambridge University Press, 2017

## 🔗 더 읽어보기

- [📖 위키백과](https://en.wikipedia.org/w/index.php?search=Description+logic)
- [🎓 Google Scholar](https://scholar.google.com/scholar?q=Description+logic)
- [📄 arXiv](https://arxiv.org/search/?query=Description+logic&searchtype=all)
