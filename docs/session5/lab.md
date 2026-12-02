# 5회차 개인 실습

학생이 수업 중 직접 작성할 두 함수는 `src/finrag/agent/nodes.py`에 있습니다. 아래에서 개인 코딩은 발표자료 8·9쪽에 해당합니다. 다른 명령은 강사와 함께 본 예시를 수업 후 자기 환경에서 재현할 때 사용합니다.

| 순서 | macOS | Windows PowerShell |
|---|---|---|
| 전체 테스트 | `make test` | `.\.venv\Scripts\python.exe -m pytest -q` |
| 그래프 보기 | `make graph` | `.\.venv\Scripts\python.exe scripts/agent_graph.py` |
| 개인 질문 | `make ask Q="내 질문"` | `.\.venv\Scripts\python.exe scripts/ask.py "내 질문"` |
| 열 문항 두 번 실행 | `make retry-compare` | `.\.venv\Scripts\python.exe scripts/compare_retries.py` |
| 두 결과 확인 | `make review-retries` | `.\.venv\Scripts\python.exe scripts/review_s05.py results/cap0.json results/cap2.json` |
| 전체 40문항 | `make agentic` | `.\.venv\Scripts\python.exe pipelines/agentic.py --verbose` |
| 전체 결과 확인 | `make review-full` | `.\.venv\Scripts\python.exe scripts/review_s05.py results/agentic.json` |
| 곤란한 요청 5건 | `make adversarial` | `.\.venv\Scripts\python.exe scripts/adversarial_run.py` |
| 제출 확인 | `make check-s05` | `.\.venv\Scripts\python.exe scripts/check_session.py 5` |

## 근거 판정과 경로

1. `grade`에 빈 근거, 연습용 모델, 실제 모델, 호출 실패의 경우를 작성합니다. 이번 단계의 이름을 `trace`에 남깁니다.
2. `route_after_grade`는 판정과 재검색 횟수를 읽고 다음 행동을 돌려줍니다. 횟수는 `bump_retry`가 올립니다.
3. 각 단계 뒤 같은 전체 테스트를 반복합니다. 준비된 환경의 통과 수는 시작 93개, 판정 작성 후 97개, 두 함수 완성 후 102개입니다.

## 수업 후 · 개인 질문과 상한 비교

지난 회차 질문 파일에서 원문 한 줄을 표시하고, 고객에게 할 말을 먼저 씁니다. 개인 질문 명령의 따옴표 안을 내 질문으로 바꿔 실행합니다. 판정·재검색 횟수·근거·답변을 읽고 처음 쓴 문장을 고칩니다.

비교 명령 한 번이 같은 열 문항을 상한 0회와 2회로 차례로 풀어 `results/cap0.json`과 `results/cap2.json`을 만듭니다. 재실행 전 보관할 결과가 있으면 별도 이름으로 복사합니다. 두 결과 확인 명령으로 같은 실행인지와 오류 수를 먼저 확인하세요. 두 번째 실행에는 모델·검색 캐시가 이미 준비되어 있을 수 있으므로 평균 시간은 관찰한 값으로 기록합니다. 연습용 모델은 고객 답변 품질과 오거절을 평가할 수 없습니다.

## 전체 평가 다시 실행하기

비교를 마친 뒤 전체 평가를 시작합니다. 기본 상한은 2입니다. 이전에 환경변수를 변경했다면 macOS에서 `export MAX_RETRIES=2`, PowerShell에서 `$env:MAX_RETRIES='2'`를 사용합니다. 검색 저장소를 쓰는 명령은 한 번에 하나씩 실행합니다. 수업에서는 강사가 전체 평가를 실행하는 동안 발표자료에서 판본과 수수료 사례를 함께 읽습니다. 개인 실행을 마치면 전체 결과를 확인합니다.
