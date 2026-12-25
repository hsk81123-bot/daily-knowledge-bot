# RDFS와 OWL: 트리플에 의미 규칙을 더하는 언어

🕸️ AI › 온톨로지 · 2026-12-26 · 중급

> 💡 RDFS는 클래스·하위 클래스·속성의 정의역과 치역 같은 기본 어휘를 주고, OWL은 여기에 동치, 서로소, 개수 제약, 속성 특성 같은 풍부한 논리 표현을 더해 추론할 수 있는 온톨로지를 만든다.

## RDFS

RDF 스키마(RDFS)는 rdfs:Class, rdfs:subClassOf, rdfs:subPropertyOf, rdfs:domain, rdfs:range 같은 어휘를 제공한다. '양극은 전극의 하위 클래스'와 'hasCathode의 치역은 양극'을 선언하면, (셀A hasCathode X)에서 X가 양극이고 따라서 전극이라는 것을 추론할 수 있다. 표현력은 작지만 단순하고 가볍다.

## OWL

웹 온톨로지 언어(OWL 2)는 클래스 동치(equivalentClass), 서로소(disjointWith), 합집합·교집합·여집합, '적어도 하나의 양극을 가진다' 같은 존재 제약, 개수 제약(정확히 1개), 속성의 역관계·추이성·함수성 등을 표현한다. 이 표현은 기술 논리에 바탕을 두어 추론기가 자동으로 분류하고 모순을 찾을 수 있다.

## 열린 세계 가정

OWL은 '말하지 않은 것은 모른다'는 열린 세계 가정을 따른다. 셀에 양극이 기록되지 않았다고 '양극이 없다'고 결론 내리지 않는다. 이 때문에 데이터 검증(필수 값 누락 찾기)에는 맞지 않아 SHACL을 함께 쓴다. 또 OWL은 이름이 다르면 다른 개체라고 가정하지 않는다(고유 이름 가정 없음).

## 🧮 핵심 수식·원리

```
:Cathode rdfs:subClassOf :Electrode .
:hasCathode rdfs:range :Cathode .
:Cell rdfs:subClassOf [ a owl:Restriction ;
    owl:onProperty :hasCathode ; owl:cardinality 1 ] .
```

## 🔍 예시·적용

:Anode와 :Cathode를 owl:disjointWith로 선언해 두면, 데이터 실수로 어떤 전극이 양극이자 음극으로 기록되었을 때 추론기가 모순을 알려 준다.

## ⚠️ 흔한 오해

rdfs:range를 '이 속성에는 이 클래스 값만 넣어야 한다'는 검증 규칙으로 생각하기 쉽지만, 실제 의미는 '이 속성의 값은 그 클래스로 추론된다'이다. 잘못된 값을 넣으면 오류 대신 엉뚱한 추론이 생긴다.

## 🔗 배터리 × AI

배터리 온톨로지(EMMO 기반)는 OWL로 작성되어 있어, 전극·전해질·시험 방법 같은 개념의 계층과 관계를 추론기로 확인하며 확장할 수 있다.

## ❓ 퀴즈

OWL이 따르는 '기록되지 않은 사실은 거짓이 아니라 알 수 없다'는 가정은?

- A. 닫힌 세계 가정
- B. 열린 세계 가정
- C. 고유 이름 가정
- D. 독립 가정

<details><summary>정답 보기</summary>

**B** — OWL은 열린 세계 가정을 따라, 기록이 없다는 것만으로 부정하지 않는다.

</details>

## 🏷 키워드

RDF 스키마 (RDF Schema) · 웹 온톨로지 언어 (Web Ontology Language) · 열린 세계 가정 (open-world assumption)

## ➡️ 다음에 공부할 것

- 기술 논리(description logic)
- SHACL로 데이터 검증하기
- 추론기(reasoner)와 일관성 검사

## 📚 참고 문헌

- W3C, OWL 2 Web Ontology Language Document Overview (Second Edition), W3C Recommendation, 2012

## 🔗 더 읽어보기

- [📖 위키백과](https://en.wikipedia.org/w/index.php?search=Web+Ontology+Language)
- [🎓 Google Scholar](https://scholar.google.com/scholar?q=Web+Ontology+Language)
- [📄 arXiv](https://arxiv.org/search/?query=Web+Ontology+Language&searchtype=all)
