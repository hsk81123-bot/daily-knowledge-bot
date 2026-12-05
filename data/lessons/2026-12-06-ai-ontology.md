# 온톨로지: 한 분야의 개념과 관계를 컴퓨터가 읽게 정리한 것

🕸️ AI › 온톨로지 · 2026-12-06 · 입문

> 💡 정보과학에서 온톨로지는 한 분야에 어떤 종류의 것들이 있고 그것들이 어떻게 관계되는지를 명시적이고 형식적으로 정의한 공유 개념 모델이다.

## 정의

Gruber는 온톨로지를 '개념화의 명시적 명세(explicit specification of a conceptualization)'라고 했고, 이후 '공유된' 개념화의 '형식적' 명세로 다듬어졌다. 즉 사람들이 합의한 개념(클래스), 그 사이의 관계(속성), 지켜야 할 규칙(공리)을 컴퓨터가 처리할 수 있는 언어로 적은 것이다. 철학의 존재론(ontology)에서 이름을 빌려 왔다.

## 무엇이 들어가나

클래스(예: 전극, 양극, 전해질), 클래스 사이 계층(양극은 전극의 하위 클래스), 속성(전극은 활물질을 가진다), 제약(모든 셀은 정확히 하나의 양극을 가진다), 그리고 실제 개체(셀 A의 양극)가 들어간다. 단순한 용어집이나 분류표보다 관계와 규칙이 풍부하고, 논리적으로 추론할 수 있다는 점이 다르다.

## 왜 쓰나

같은 것을 연구실마다 다른 이름으로 부르면 데이터를 합치기 어렵다. 온톨로지는 용어의 뜻을 고정해 서로 다른 데이터베이스와 소프트웨어가 같은 의미로 데이터를 주고받게 한다(상호 운용성). 또 명시된 규칙으로 새로운 사실을 추론하고 모순을 찾을 수 있다. FAIR 데이터 원칙(찾을 수 있고, 접근 가능하고, 상호 운용되고, 재사용 가능한)을 실현하는 핵심 수단이다.

## 🧮 핵심 수식·원리

```
온톨로지 ≈ 클래스 + 속성(관계) + 공리(규칙) + (개체)
예) 양극 ⊑ 전극,  셀 ⊑ ∃hasPart.양극
```

## 🔍 예시·적용

한 연구실은 '용량 유지율', 다른 곳은 'capacity retention', 또 다른 곳은 'SOH'라고 기록한 열을 같은 온톨로지 개념에 연결해 두면, 세 데이터를 자동으로 합쳐 비교할 수 있다.

## ⚠️ 흔한 오해

온톨로지가 단순히 용어 목록이나 폴더 분류 체계라고 생각하기 쉽지만, 핵심은 관계와 논리 규칙을 명시해 컴퓨터가 추론할 수 있게 한다는 데 있다.

## 🔗 배터리 × AI

배터리 데이터는 소재·공정·셀·시험 조건이 얽혀 있어, 온톨로지로 의미를 맞춰 두어야 여러 출처의 데이터를 모아 머신러닝 학습 데이터로 쓸 수 있다.

## ❓ 퀴즈

온톨로지가 단순한 용어집과 다른 핵심은?

- A. 단어 수가 많다
- B. 개념 사이 관계와 논리 규칙을 형식적으로 정의한다
- C. 그림이 들어간다
- D. 영어로만 쓴다

<details><summary>정답 보기</summary>

**B** — 온톨로지는 관계와 공리를 형식 언어로 명시해 컴퓨터가 추론·검증할 수 있게 한다.

</details>

## 🏷 키워드

온톨로지 (ontology) · 개념화 (conceptualization) · 상호 운용성 (interoperability)

## ➡️ 다음에 공부할 것

- RDF 트리플과 URI
- 클래스·속성·개체(TBox와 ABox)
- 배터리 도메인 온톨로지(EMMO, BattINFO)

## 📚 참고 문헌

- T. R. Gruber, A translation approach to portable ontology specifications, Knowledge Acquisition, 1993
- M. D. Wilkinson et al., The FAIR Guiding Principles for scientific data management and stewardship, Scientific Data, 2016

## 🔗 더 읽어보기

- [📖 위키백과](https://en.wikipedia.org/w/index.php?search=Ontology+%28information+science%29)
- [🎓 Google Scholar](https://scholar.google.com/scholar?q=Ontology+%28information+science%29)
- [📄 arXiv](https://arxiv.org/search/?query=Ontology+%28information+science%29&searchtype=all)
