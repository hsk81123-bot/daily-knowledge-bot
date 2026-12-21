# LLM × 지식 그래프: 유창함과 정확한 구조를 함께

🕸️ AI › 온톨로지 · 2026-12-22 · 심화

> 💡 LLM은 자연어에 강하지만 사실이 불안정하고, 지식 그래프는 구조와 출처가 명확하지만 다루기 어렵다. 둘을 결합하면 LLM이 그래프를 만들고, 그래프가 LLM의 답을 근거 있게 만든다.

## LLM이 그래프를 돕는다

LLM으로 문헌·보고서에서 개체와 관계를 추출해 지식 그래프를 만들고, 개체 이름을 정규화하며, 온톨로지 정렬 후보를 제안한다. 또 사용자의 자연어 질문을 SPARQL·Cypher 질의로 바꿔(text-to-query) 전문 지식 없이도 그래프를 검색하게 한다. 이때 온톨로지 스키마를 프롬프트에 넣으면 정확도가 오른다.

## 그래프가 LLM을 돕는다

질문과 관련된 개체와 그 이웃 관계를 그래프에서 찾아 프롬프트에 넣으면, LLM이 확인된 사실과 출처를 근거로 답한다. 여러 단계 관계를 따라가야 하는 질문(A를 쓴 셀 중 B 조건에서 시험된 것의 결과)에는 문서 조각 검색보다 그래프 탐색이 강하다.

## GraphRAG

GraphRAG는 문서 모음에서 LLM으로 개체·관계 그래프를 만들고, 그래프를 공동체(군집)로 나눠 각 군집의 요약을 미리 만들어 둔 뒤, 질문에 따라 관련 요약과 하위 그래프를 검색해 답하는 방식이다. '이 문서들 전체의 주요 주제는?' 같은 전역 질문에 일반 RAG보다 강하다고 보고되었다. 대신 그래프를 만드는 데 LLM 호출 비용이 많이 들고, 추출 오류가 그래프에 쌓일 수 있다.

## 🧮 핵심 수식·원리

```
답 = LLM(질문, Subgraph(질문), 요약(군집))
text-to-SPARQL: 질의 = LLM(질문, 온톨로지 스키마)
```

## 🔍 예시·적용

연구실의 수년간 실험 보고서로 GraphRAG를 만들면 '고온 수명이 나빴던 실험들에서 공통적으로 나타난 조건은?' 같은 전체를 아우르는 질문에 보고서 여러 개를 연결해 답하게 할 수 있다.

## ⚠️ 흔한 오해

LLM이 만든 그래프는 사람이 만든 지식 그래프만큼 정확하다고 생각하기 쉽지만, 추출 오류와 중복이 많을 수 있다. 중요한 관계는 출처를 남기고 검증해야 한다.

## 🔗 배터리 × AI

배터리 연구에서 온톨로지(BattINFO)로 스키마를 정하고, LLM으로 문헌·실험 기록을 그 스키마에 맞춰 그래프로 만들고, 다시 그 그래프로 LLM 질의응답을 하는 순환 구조가 현실적인 연구 지원 도구로 연구되고 있다.

## ❓ 퀴즈

GraphRAG가 일반 RAG보다 특히 강하다고 보고된 질문 유형은?

- A. 단어 하나 번역
- B. 문서 모음 전체의 주제를 묻는 전역 질문
- C. 계산 문제
- D. 이미지 분류

<details><summary>정답 보기</summary>

**B** — 군집별 요약을 미리 만들어 두므로 여러 문서를 아우르는 전역적 질문에 일반 조각 검색 RAG보다 유리하다.

</details>

## 🏷 키워드

그래프 RAG (GraphRAG) · 질의 생성 (text-to-query) · 정보 추출 (information extraction)

## ➡️ 다음에 공부할 것

- RAG(검색 증강 생성)
- 지식 그래프
- SPARQL 질의

## 📚 참고 문헌

- D. Edge et al., From local to global: a graph RAG approach to query-focused summarization, arXiv:2404.16130, 2024
- S. Pan et al., Unifying large language models and knowledge graphs: a roadmap, IEEE TKDE, 2024

## 🔗 더 읽어보기

- [📖 위키백과](https://en.wikipedia.org/w/index.php?search=Knowledge+graph+large+language+model)
- [🎓 Google Scholar](https://scholar.google.com/scholar?q=Knowledge+graph+large+language+model)
- [📄 arXiv](https://arxiv.org/search/?query=Knowledge+graph+large+language+model&searchtype=all)
