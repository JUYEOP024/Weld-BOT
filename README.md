# WELD-BOT — RAG 기반 로봇 용접 AI 진단 서비스

> SK Networks Family AI Camp 23기 팀 프로젝트 (2026.2.27 ~ 3.25, 5인) · 기여도 80%
> 역할: 3차 AI/RAG 설계·풀스택 통합 / 4차 PM·작업자 화면(FE)
> 코드: [3rd-rag-chatbot/](3rd-rag-chatbot) (원본 [SKN23-3rd-2TEAM](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN23-3rd-2TEAM)) · [4th-hmi-service/](4th-hmi-service) (원본 [SKN23-4th-2TEAM](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN23-4th-2TEAM)) — 팀 저장소를 커밋 기록째 옮겨 왔습니다

## 문제
로봇 용접 에러가 나면 작업자가 방대한 매뉴얼을 직접 찾아야 해서 초기 대응이 늦어지고, 설비가 멈추는 시간이 길어진다. 로봇 용접·티칭을 2년 하면서 직접 겪은 문제다.

## 한 일
- **RAG 검색 품질**: PDF 매뉴얼을 Markdown으로 변환, 헤더 기반 청킹 → pgvector 적재. Dense·BM25·리랭커 조합과 k·threshold 튜닝으로 모델명·에러코드 정확 매칭
- **허위 응답 방지**: 질문 재작성 → 도메인 분류 → 답변 생성 → 답변 검증 → 재검색·Fallback 흐름(LangGraph). 미지원 브랜드·하위 에러코드에도 답하는 위험을 방어/함정 평가셋으로 측정
- **서비스화(PM)**: Streamlit 챗봇을 React 작업자 HMI + FastAPI Worker API로 확장, JSON API 스펙과 일정 조율
- **현장 경험 반영**: 에러 코드 대응·안전 기준·엔지니어 호출 조건을 요구사항과 진단 시나리오에 반영

## 결과
| 평가 | 결과 |
|---|---|
| 3차 RAG 챗봇, 100개 산업 시나리오 | 정답률 95%, 근거 충실도 86.9%, 방어/함정 94% |
| 4차 HMI 서비스, 150건(작업자 100·관리자 50) | 매뉴얼 근거 포함률 99%, 검색 적합도 0.990 |

## Stack
Python · FastAPI · LangChain · LangGraph · LangSmith · PostgreSQL/pgvector · BM25 · bge-reranker-v2-m3 · React · AWS · Docker
