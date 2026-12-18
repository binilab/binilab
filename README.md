# 김원빈

명지대학교 DALI Lab 학부연구생 · [이메일](mailto:rladnjsqls94@gmail.com)

한국어 문서 검색과 언어 모델 평가를 공부하고 있습니다.

## 기술 스택 및 도구

| 분야 | 사용 기술 |
| --- | --- |
| 언어 및 데이터 분석 | Python, SQL, pandas |
| 머신러닝 및 자연어 처리 | PyTorch, Transformers, scikit-learn, LangGraph |
| 백엔드 및 데이터베이스 | FastAPI, PostgreSQL, pgvector, SQLite |
| 개발 및 테스트 | Git, Docker, GitHub Actions, pytest, Ollama |

## 오픈소스 기여

- **Haystack** · 평가 예시와 출력 형식 교정 메시지에 한글이 그대로 전달되도록 수정하고 회귀 테스트를 추가했습니다. [#13957](https://github.com/deepset-ai/haystack/pull/13957) · [#14219](https://github.com/deepset-ai/haystack/pull/14219)
- **DeepEval** · `ArenaGEval`이 심사 모델에 보내는 프롬프트에서 한글 이스케이프 문제를 수정했습니다. [#3788](https://github.com/confident-ai/deepeval/pull/3788)

## 주요 프로젝트

### [SupportOps AI](https://github.com/binilab/SupportOps-ai)

쇼핑몰 상담원이 주문 상태와 환불·교환 정책을 함께 확인하는 도구입니다. BM25와 임베딩 검색 결과를 합쳐 관련 조항을 찾고, 답변에 인용한 조항의 필수 조건이 빠졌는지 코드로 검사합니다.

### [한국어 배달 리뷰 분석](https://github.com/binilab/korean-review-agent)

가게와 기간별로 배달 불만이 담긴 리뷰를 찾습니다. 별점은 높아도 배달이 늦었다고 쓴 사례를 포함해 규칙 기반 분류와 LLM 판정을 사람이 검수한 결과와 비교했습니다.

### [명지대 공지 도우미](https://github.com/binilab/mju-notice-helper)

학교 공지에서 질문과 관련된 문장을 찾아 원문 링크와 함께 보여줍니다. 띄어쓰기가 달라도 검색할 수 있도록 글자 두 개씩 묶어 BM25 점수를 계산하고, 캠퍼스에 따라 답이 다르면 먼저 되묻습니다.

## 보조 프로젝트

- **[세종시 아동·육아 인프라 접근성 분석](https://github.com/binilab/sejong-child-infra-analysis)** · 3인 팀에서 교육·놀이 시설의 지역별 부족도 분석 담당. 세종시 데이터·AI 활용 경진대회 본선 진출
- **[영화 리뷰 감성 분류](https://github.com/binilab/korean-sentiment-finetune)** · NSMC 데이터로 KoELECTRA를 파인튜닝하고 TF-IDF 기반 분류기와 비교
- **[환불·취소 승인 흐름](https://github.com/binilab/refund-approval-graph)** · LangGraph로 답변 초안 검토와 상담원 승인 후 재개 구현
- **[국가장학금 답변 검토](https://github.com/binilab/scholarship-answer-review)** · 신청 마감일과 서류 제출 마감일을 구분해 각각의 근거 문단 표시

**데이터 분석** · [따릉이 이용 패턴](https://github.com/binilab/bigdata-seoul-bike-analysis) · [언론인 AI 활용·전환 스트레스](https://github.com/binilab/journalist-ai-stress)

**앱·웹** · [참았다](https://apps.apple.com/kr/app/id6807487290) · [너차례](https://apps.apple.com/kr/app/id6808867640) · [OurTime](https://github.com/binilab/team-scheduling) · [왔어](https://github.com/binilab/watseo-app)
