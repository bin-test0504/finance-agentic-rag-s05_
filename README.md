# 찾은 약관으로 고객에게 답하기

지난 시간에 찾은 조항을 읽고 고객 질문에 답할 근거가 충분한지 판정합니다. 수업 중에는 두 함수를 직접 작성합니다. 강사와 함께 공통 질문의 답과 같은 열 문항의 재검색 결과를 읽고, 수업 후에는 자기 질문으로 확인합니다.

1. [설치 안내](docs/install.md)를 따라 지난 수업 데이터와 모델을 준비합니다.
2. [발표자료](강의자료.pdf)를 열고 [개인 실습과 운영체제별 명령](docs/session5/lab.md)을 따라갑니다.
3. 학생이 작성하는 곳은 `src/finrag/agent/nodes.py`의 `grade`와 `route_after_grade`입니다. 필터 추출과 계산 함수는 제공됩니다.
4. 전체 평가를 시작하고 [수업 후 과제](docs/session5/homework.md)에서 결과와 정책 문서를 확인합니다.

## 이전 실습 복습

[3회차 노트북](notebooks/s03_ingestion.ipynb)에서 라우터를 다시 실행하고, [4회차 노트북](notebooks/s04_retrieval.ipynb)에서 같은 근거의 검색 순위를 비교할 수 있습니다.

| 회차 | 이 저장소에 들어 있는 완성 함수 |
|---|---|
| 2 | `normalize_article`, `judge_page`, `split_articles` |
| 3 | `gate`, `build_ingest_graph`, 복습 노트북 5번 셀의 `route_after_grade` |
| 4 | `tokenize`, `rrf`, `search` |

3회차 노트북의 라우터는 두 갈래 장난감 예제입니다. 5회차의 `src/finrag/agent/nodes.py`에 있는 `route_after_grade`와 `grade`는 이번 시간에 직접 작성합니다.

## 원본 문서가 레포지토리에 없는 이유

약관과 상품설명서는 각 금융회사의 저작물이라 다시 나눠 줄 수 없습니다. 레포지토리에는 "무엇을 어디서 받는지"만 있고, 각자 원 출처에서 받거나 4회차 폴더에서 복사합니다. 자세한 것은 [data/README.md](data/README.md) 에 있습니다. 같은 이유로 문서 본문이 들어 있는 `data/chunks/`, `data/ocr_cache/`, `data/bm25_cache/` 도 레포지토리에 올리지 않습니다.

