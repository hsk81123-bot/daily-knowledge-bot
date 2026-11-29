# SKOS: 엄격한 논리 없이 용어 체계를 웹에 올리기

🕸️ AI › 온톨로지 · 2026-11-30 · 입문

> 💡 SKOS는 분류표, 시소러스, 용어집 같은 지식 조직 체계를 RDF로 표현하는 W3C 표준으로, 개념의 대표 이름·동의어·상하위·연관 관계를 가볍게 기술한다.

## 무엇을 표현하나

skos:Concept로 개념을 만들고, skos:prefLabel(대표 이름, 언어별로 하나), skos:altLabel(동의어·약어), skos:definition(정의)을 붙인다. 개념 사이에는 skos:broader(더 넓은 개념), skos:narrower(더 좁은 개념), skos:related(연관 개념)를 쓴다. 개념들은 skos:ConceptScheme으로 묶는다.

## OWL과의 차이

SKOS의 broader는 OWL의 subClassOf처럼 엄격한 집합 포함을 뜻하지 않는다. '배터리 안전'이 '열폭주'보다 넓다는 느슨한 관계도 표현할 수 있다. 그래서 논리 추론은 약하지만 만들기 쉽고, 도서관 분류, 검색 태그, 다국어 용어집에 적합하다. 다른 체계의 개념과는 skos:exactMatch, closeMatch로 연결한다.

## 언제 쓰나

연구실이나 기관의 용어를 정리하고 동의어를 모아 검색을 개선하려 할 때, 완전한 온톨로지보다 SKOS로 시작하는 것이 현실적이다. 나중에 필요한 부분만 OWL 온톨로지로 발전시킬 수 있다.

## 🧮 핵심 수식·원리

```
ex:SEI a skos:Concept ;
  skos:prefLabel "고체 전해질 계면"@ko , "solid electrolyte interphase"@en ;
  skos:altLabel "SEI"@en ;
  skos:broader ex:ElectrodeInterface .
```

## 🔍 예시·적용

연구실 실험 노트 검색에서 'SEI', '고체 전해질 계면', 'solid electrolyte interphase'를 SKOS 동의어로 묶어 두면 어느 이름으로 검색해도 같은 기록이 나온다.

## ⚠️ 흔한 오해

SKOS의 broader를 OWL subClassOf처럼 '모든 A는 B다'로 해석하면 틀린 추론을 하게 된다. SKOS 관계는 의도적으로 느슨하다.

## 🔗 배터리 × AI

LLM 기반 문헌 정보 추출 결과를 SKOS 용어집의 대표 개념으로 정규화하면, 같은 소재가 여러 이름으로 흩어지는 문제를 줄일 수 있다.

## ❓ 퀴즈

SKOS에서 동의어나 약어를 기록하는 속성은?

- A. skos:prefLabel
- B. skos:altLabel
- C. skos:broader
- D. owl:sameAs

<details><summary>정답 보기</summary>

**B** — skos:altLabel은 대표 이름 외의 동의어·약어를 기록하며, 대표 이름은 언어별로 하나의 prefLabel을 쓴다.

</details>

## 🏷 키워드

단순 지식 조직 체계 (Simple Knowledge Organization System) · 시소러스 (thesaurus) · 대표 레이블 (preferred label)

## ➡️ 다음에 공부할 것

- RDFS와 OWL
- 온톨로지 정렬(alignment)

## 📚 참고 문헌

- W3C, SKOS Simple Knowledge Organization System Reference, W3C Recommendation, 2009

## 🔗 더 읽어보기

- [📖 위키백과](https://en.wikipedia.org/w/index.php?search=Simple+Knowledge+Organization+System)
- [🎓 Google Scholar](https://scholar.google.com/scholar?q=Simple+Knowledge+Organization+System)
- [📄 arXiv](https://arxiv.org/search/?query=Simple+Knowledge+Organization+System&searchtype=all)
