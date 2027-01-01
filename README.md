# 김원빈

명지대학교에서 데이터사이언스를 전공하고 DALI Lab에서 학부연구생으로 활동하고 있습니다. LLM이 만든 답을 문서와 데이터로 검증하고, 평가 과정에서 놓친 오류까지 분석하는 AI 시스템을 만듭니다.

메일: rladnjsqls94@gmail.com

## 대표 프로젝트

### [SupportOps AI](https://github.com/binilab/SupportOps-ai) · [공개 데모](https://supportops-ai-demo-e00z.onrender.com)

쇼핑몰 상담원이 배송비나 환불 조건을 물으면 비정형 정책 문서에서 관련 조항을 하이브리드 검색으로 찾아 답변에 근거를 인용합니다. 주문 상태를 조회해 취소 가능 여부도 판단합니다.

- 정책 문서 RAG(자체 37문항 Recall@3 83.8% → 93.2%) · 주문 조회 · MCP · 자동화 테스트 163개
- 공정거래위원회가 공개한 소비자 상담 제목 4,725건으로 상품 문제 인식 규칙을 보강해 탐지율을 37.5%에서 58.3%로 높였습니다(LLM 결합 200건 기준 53% → 65%).
- 공개 데모는 5개 시나리오로 제한됩니다. 정책 답변은 미리 생성했고, 주문 조회와 취소 가능 여부 판단은 요청할 때 처리합니다.

### [Verified SQL Agent](https://github.com/binilab/verified-sql-agent)

자연어 질문을 정형 데이터베이스용 SQL로 변환합니다. SQLGlot으로 구문 트리(AST)를 분석해 안전성과 집계 오류를 검사하고, 읽기 전용으로 실행한 뒤 답변 속 숫자를 조회 결과와 대조합니다.

- 자체 제작 37문항을 집계 검사 ON/OFF로 총 74회 평가했습니다(ON 35/37 · OFF 34/37). 로컬에서는 데모 테스트를 포함해 245개가 통과했고, 원격 CI에서는 244개가 통과했습니다(데모 테스트 1개 스킵).
- 12월 29일 [평가 리포트](https://github.com/binilab/verified-sql-agent/blob/main/eval/reports/2026-12-29-openai.md)에서 확인한 오탐과 누락을 검증기 단독 평가로 수정했습니다. 로컬 모델 2종이 새 질문 40개로 쓴 SQL에서는 오답 69개 중 19개를 차단했고 정답 47개는 하나도 차단하지 않았습니다([수정 전후 비교](https://github.com/binilab/verified-sql-agent/blob/main/eval/reports/2027-01-01-guard-fix.md)).

## 오픈소스 기여

평가 프롬프트와 스키마 교정 메시지에서 한글 등 비ASCII 문자가 유니코드 이스케이프 형태로 전달되는 문제를 수정했습니다. 세 PR 모두 병합됐습니다.

- Haystack [#13957](https://github.com/deepset-ai/haystack/pull/13957) 평가 예시 · [#14219](https://github.com/deepset-ai/haystack/pull/14219) 스키마 교정 메시지
- DeepEval [#3788](https://github.com/confident-ai/deepeval/pull/3788) ArenaGEval 평가 프롬프트
- [배달 리뷰 한글 표기 비교 실험](https://github.com/binilab/korean-review-agent) · 위 수정의 실제 영향을 확인하려고 배달 리뷰 24건(불만 9건, Qwen2.5 3B)으로 비교했습니다. 한글 원문은 8/9건, 길이만 맞춘 입력은 7/9건을 찾았지만 `\uXXXX` 이스케이프 입력은 0/9건이었습니다.

## 보조 프로젝트

- [환불·취소 승인 흐름](https://github.com/binilab/refund-approval-graph) · LangGraph로 상담원이 LLM 답변을 검토하고 승인한 뒤 고객에게 전달하는 절차(HITL)를 구현했습니다.
- [한국어 영화 리뷰 감성 분류](https://github.com/binilab/korean-sentiment-finetune) · Hugging Face Trainer 없이 PyTorch 학습 루프로 KoELECTRA-small을 파인튜닝해 TF-IDF 기준선과 비교하고 NSMC 오답·노이즈 라벨을 분석했습니다.
- [세종시 아동·육아 인프라 분석](https://github.com/binilab/sejong-child-infra-analysis) · 3인 팀으로 세종시 데이터·AI 활용 경진대회 본선에 진출했습니다.
- [언론인 AI 도입·피로도 조사 분석](https://github.com/binilab/journalist-ai-stress) · 2023·2025년 언론인 조사(4,031명)로 AI 사용·디지털 피로 격차를 진단하고 맞춤 지원안을 제안했습니다.
- [국가장학금 공지 검색 실험](https://github.com/binilab/scholarship-answer-review) · Adaptive-RAG 아이디어를 적용해 키워드 결과가 부족할 때만 임베딩을 호출하는 검색 실험(임베딩 15회→11회, 근거 14/15 유지)을 진행했습니다.
