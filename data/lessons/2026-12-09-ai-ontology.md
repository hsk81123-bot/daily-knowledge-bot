# SHACL: 그래프 데이터의 모양을 검사하는 규칙

🕸️ AI › 온톨로지 · 2026-12-09 · 중급

> 💡 SHACL은 RDF 데이터가 갖춰야 할 모양(필수 속성, 개수, 자료형, 값 범위)을 형태(shape)로 정의하고 위반을 보고하는 W3C 표준으로, OWL이 하지 않는 닫힌 세계식 데이터 검증을 맡는다.

## 형태와 대상

노드 형태(NodeShape)는 어떤 노드들을 검사할지(대상, 예: 모든 Cell 개체)와 그 노드가 지켜야 할 속성 형태(PropertyShape)들을 정한다. 속성 형태에는 sh:path(속성), sh:minCount·maxCount(개수), sh:datatype(자료형), sh:minInclusive(최솟값), sh:in(허용 값 목록), sh:pattern(정규식) 같은 제약을 둔다.

## OWL과의 역할 분담

OWL은 '셀은 양극을 가진다'에서 양극 기록이 없어도 '어딘가 있겠지'라고 본다(열린 세계). SHACL은 '이 데이터에 양극 기록이 없으면 위반'이라고 본다. 그래서 OWL은 의미와 추론에, SHACL은 데이터 입력 품질 검사에 쓴다. 둘은 함께 쓰는 것이 일반적이다.

## 검증 보고서

검증기를 돌리면 어떤 노드가 어떤 제약을 왜 위반했는지 RDF 형식의 보고서가 나온다. 이를 데이터 입력 화면이나 데이터 파이프라인에 연결하면 잘못된 데이터가 저장소에 들어가기 전에 막을 수 있다. SHACL 형태 자체가 데이터 형식 문서 역할도 한다.

## 🧮 핵심 수식·원리

```
ex:CellShape a sh:NodeShape ;
  sh:targetClass ex:Cell ;
  sh:property [ sh:path ex:hasCathode ; sh:minCount 1 ; sh:maxCount 1 ] ;
  sh:property [ sh:path ex:nominalCapacity ; sh:datatype xsd:double ; sh:minExclusive 0 ] .
```

## 🔍 예시·적용

사이클 시험 결과를 저장소에 올릴 때 SHACL로 '시험 온도, C-rate, 전압 범위가 반드시 있고 숫자여야 한다'를 검사하면, 조건이 빠진 데이터가 나중에 머신러닝 학습을 망치는 일을 막을 수 있다.

## ⚠️ 흔한 오해

SHACL을 쓰면 추론도 된다고 생각하기 쉽지만, SHACL은 기본적으로 검증 언어다. 일부 규칙 기능(SHACL-AF)이 있지만 OWL 추론을 대신하지는 않는다.

## 🔗 배터리 × AI

머신러닝 데이터 파이프라인의 '스키마 검증' 단계와 같은 역할을 한다. 배터리 데이터를 공유 저장소에 모을 때 SHACL 형태를 공개하면 여러 연구실이 같은 품질 기준으로 데이터를 낼 수 있다.

## ❓ 퀴즈

'모든 셀 데이터에는 공칭 용량이 반드시 있어야 한다'를 검사하기에 알맞은 것은?

- A. OWL 존재 제약
- B. SHACL sh:minCount 1
- C. SKOS broader
- D. SPARQL OPTIONAL

<details><summary>정답 보기</summary>

**B** — 누락 검사는 닫힌 세계식 검증이 필요하므로 SHACL의 sh:minCount 1로 표현한다.

</details>

## 🏷 키워드

형태 제약 언어 (Shapes Constraint Language) · 노드 형태 (node shape) · 검증 보고서 (validation report)

## ➡️ 다음에 공부할 것

- 추론기(reasoner)와 일관성 검사
- 교차검증과 데이터 누수

## 📚 참고 문헌

- W3C, Shapes Constraint Language (SHACL), W3C Recommendation, 2017

## 🔗 더 읽어보기

- [📖 위키백과](https://en.wikipedia.org/w/index.php?search=SHACL)
- [🎓 Google Scholar](https://scholar.google.com/scholar?q=SHACL)
- [📄 arXiv](https://arxiv.org/search/?query=SHACL&searchtype=all)
