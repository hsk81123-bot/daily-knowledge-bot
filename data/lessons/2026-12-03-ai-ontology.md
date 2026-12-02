# 온톨로지 정렬: 서로 다른 개념 체계 사이에 다리 놓기

🕸️ AI › 온톨로지 · 2026-12-03 · 심화

> 💡 온톨로지 정렬은 서로 다른 온톨로지의 개념·속성 사이에 '같다', '더 넓다', '관련 있다' 같은 대응 관계를 찾아 연결해, 각자 만든 데이터를 함께 쓸 수 있게 하는 작업이다.

## 왜 필요한가

같은 분야라도 기관마다 다른 온톨로지를 쓴다. 한쪽은 'Cathode', 다른 쪽은 'PositiveElectrode'라고 부르고 계층 구조도 다르다. 데이터를 통합하려면 이 둘이 같은 개념이라는 대응(매핑)을 만들어야 한다. 이 대응을 모은 것을 정렬(alignment)이라 하고, 이를 이용해 데이터를 변환하거나 함께 질의한다.

## 찾는 방법

이름과 레이블 문자열 유사도, 동의어 사전, 정의문 임베딩 유사도, 계층 구조의 유사성(부모·자식이 대응하는가), 실제 개체 데이터의 겹침을 함께 쓴다. 최근에는 LLM으로 후보 대응을 제안하고 사람이 검토하는 방식이 늘었다. OAEI라는 국제 평가 대회가 정렬 시스템을 비교한다.

## 조심할 점

이름이 같아도 뜻이 다를 수 있다. 예를 들어 '용량'이 한 온톨로지에서는 측정값, 다른 곳에서는 설계 사양을 뜻할 수 있다. 무리하게 '같다(owl:equivalentClass)'로 연결하면 추론 결과가 오염되므로, 확신이 없으면 skos:closeMatch처럼 약한 관계를 쓴다. 정렬도 출처와 근거를 기록해 관리해야 한다.

## 🧮 핵심 수식·원리

```
대응 = (e1, e2, 관계, 신뢰도),  관계 ∈ {≡, ⊑, ⊒, related}
예) (onto1:Cathode, onto2:PositiveElectrode, ≡, 0.95)
```

## 🔍 예시·적용

BattINFO의 개념과 다른 기관의 배터리 시험 데이터 스키마 열 이름을 정렬해 두면, 기존 데이터 형식을 바꾸지 않고도 공통 온톨로지로 변환해 함께 분석할 수 있다.

## ⚠️ 흔한 오해

이름 문자열이 같거나 비슷하면 같은 개념이라고 판단하기 쉽지만, 정의와 맥락을 확인하지 않으면 잘못된 대응이 생긴다.

## 🔗 배터리 × AI

정렬 후보를 찾는 일은 임베딩 유사도, 분류 모델, LLM이 쓰이는 전형적인 머신러닝 문제다. 사람 검토를 능동 학습으로 효율화하는 방식도 연구된다.

## ❓ 퀴즈

확신이 낮은 개념 대응을 표현할 때 더 안전한 선택은?

- A. owl:equivalentClass
- B. skos:closeMatch
- C. owl:sameAs
- D. rdfs:subClassOf 남발

<details><summary>정답 보기</summary>

**B** — 강한 동치 관계는 추론에 큰 영향을 주므로, 불확실하면 skos:closeMatch 같은 약한 관계가 안전하다.

</details>

## 🏷 키워드

온톨로지 정렬 (ontology alignment) · 온톨로지 매칭 (ontology matching) · 매핑 (mapping)

## ➡️ 다음에 공부할 것

- SKOS와 용어 체계
- 임베딩과 의미 공간

## 📚 참고 문헌

- J. Euzenat, P. Shvaiko, Ontology Matching, 2nd ed., Springer, 2013

## 🔗 더 읽어보기

- [📖 위키백과](https://en.wikipedia.org/w/index.php?search=Ontology+alignment)
- [🎓 Google Scholar](https://scholar.google.com/scholar?q=Ontology+alignment)
- [📄 arXiv](https://arxiv.org/search/?query=Ontology+alignment&searchtype=all)
