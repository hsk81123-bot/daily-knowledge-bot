# RDF 트리플: 모든 사실을 '주어-술어-목적어'로

🕸️ AI › 온톨로지 · 2026-12-13 · 입문

> 💡 RDF는 모든 정보를 주어-술어-목적어 세 쌍(트리플)으로 표현하는 데이터 모델이며, 각 요소를 전 세계에서 유일한 URI로 이름 붙여 서로 다른 출처의 데이터를 그대로 이어 붙일 수 있게 한다.

## 트리플

'셀A는 양극으로 NCM811을 가진다'는 (셀A, hasCathode, NCM811)이라는 트리플이다. 트리플이 모이면 주어와 목적어는 점, 술어는 화살표인 방향 그래프가 된다. 표처럼 열을 미리 정하지 않아도 새 종류의 정보를 트리플로 계속 추가할 수 있어 유연하다.

## URI와 리터럴

주어와 술어는 URI(IRI)로 쓴다. 예를 들어 http://example.org/cell/A 같은 주소다. 같은 URI는 어디서 쓰든 같은 것을 가리키므로, 두 데이터셋이 같은 URI를 쓰면 자동으로 연결된다. 목적어는 URI이거나 숫자·문자열 같은 리터럴일 수 있고, 리터럴에는 자료형(xsd:double 등)과 언어 태그를 붙일 수 있다.

## 직렬화 형식

RDF는 데이터 모델이고, 파일로 쓰는 방법은 여러 가지다. 사람이 읽기 쉬운 Turtle, 웹 개발에 친숙한 JSON-LD, 오래된 RDF/XML 등이 있다. 긴 URI는 접두사(prefix)로 줄여 쓴다. 단위가 있는 값은 QUDT 같은 단위 온톨로지로 숫자와 단위를 함께 표현하는 것이 좋다.

## 🧮 핵심 수식·원리

```
@prefix ex: <http://example.org/> .
ex:cellA  ex:hasCathode  ex:NCM811 .
ex:cellA  ex:nominalCapacity  "3.0"^^xsd:double .
```

## 🔍 예시·적용

시험 장비가 내보낸 결과를 JSON-LD로 저장하면, 일반 JSON처럼 읽히면서도 각 키가 온톨로지 URI에 연결되어 다른 연구실 데이터와 의미가 맞춰진다.

## ⚠️ 흔한 오해

URI가 웹 주소처럼 보이니 반드시 접속 가능한 페이지가 있어야 한다고 생각하기 쉽지만, URI는 이름(식별자)이 본질이다. 다만 접속하면 설명이 나오게 하는 것이 링크드 데이터의 좋은 관행이다.

## 🔗 배터리 × AI

셀 제조 이력, 시험 조건, 측정 결과를 트리플로 쌓아 두면 'NCM811 양극을 쓰고 45 °C에서 시험한 셀의 수명'처럼 여러 표를 가로지르는 질문에 바로 답할 수 있다.

## ❓ 퀴즈

RDF 트리플의 세 구성 요소는?

- A. 행-열-값
- B. 주어-술어-목적어
- C. 키-값-타입
- D. 노드-층-가중치

<details><summary>정답 보기</summary>

**B** — RDF는 모든 사실을 주어(subject)-술어(predicate)-목적어(object)의 트리플로 표현한다.

</details>

## 🏷 키워드

자원 기술 프레임워크 (Resource Description Framework) · 트리플 (triple) · 국제화 자원 식별자 (IRI)

## ➡️ 다음에 공부할 것

- RDFS와 OWL
- SPARQL 질의
- 지식 그래프

## 📚 참고 문헌

- W3C, RDF 1.1 Concepts and Abstract Syntax, W3C Recommendation, 2014

## 🔗 더 읽어보기

- [📖 위키백과](https://en.wikipedia.org/w/index.php?search=Resource+Description+Framework)
- [🎓 Google Scholar](https://scholar.google.com/scholar?q=Resource+Description+Framework)
- [📄 arXiv](https://arxiv.org/search/?query=Resource+Description+Framework&searchtype=all)
