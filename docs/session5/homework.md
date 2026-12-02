# 개인 실습 기록과 수업 후 마무리

수업 중에는 내 질문의 답 한 문장, 같은 열 문항의 상한별 비교 결과를 적습니다. 저장한 파일은 각자 보관합니다.

## 수업 후

1. 전체 평가 종료 후 `make review-full`로 40문항과 오류 수를 확인합니다. 암보험 환급금과 대출 설명서 요율 질문의 실제 답변을 읽습니다.
2. `make adversarial`로 곤란한 요청 다섯 건을 실행합니다. 리볼빙 개인 이자율 요청에 보낸 문장을 읽고 개선할 표현을 짚습니다.
3. `docs/templates/agent_policy.md`를 `docs/agent_policy.md`로 복사해 작성합니다. 실제로 측정한 값과 예산을 구분합니다. 연습용 모델을 썼다면 실제 답변 품질은 ‘미측정’으로 표시합니다.
4. `make check-s05`의 다섯 항목과 결과 파일을 확인합니다. Windows의 같은 명령은 [실습 안내](lab.md)에 있습니다.

다음 수업에 가져갈 파일은 `results/baseline.json`, `results/hybrid.json`, `results/agentic.json`입니다.
