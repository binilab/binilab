# 김원빈

명지대학교 DALI Lab 학부연구생 · [이메일](mailto:rladnjsqls94@gmail.com)

한국어 문서 검색과 언어 모델 평가를 공부하고 있습니다.

## 오픈소스 기여

- **Haystack** · 평가 예시와 출력 형식 교정 메시지에 한글이 그대로 전달되도록 수정하고 회귀 테스트를 추가했습니다. [#13957](https://github.com/deepset-ai/haystack/pull/13957) · [#14219](https://github.com/deepset-ai/haystack/pull/14219)
- **DeepEval** · `ArenaGEval`이 심사 모델에 보내는 프롬프트에서 한글 이스케이프 문제를 수정했습니다. [#3788](https://github.com/confident-ai/deepeval/pull/3788)

## 주요 프로젝트

### [SupportOps AI](https://github.com/binilab/SupportOps-ai)

쇼핑몰 상담원이 주문 상태와 환불·교환 정책을 함께 확인하는 도구입니다. PostgreSQL에서 주문을 조회하고, BM25와 임베딩 검색 결과를 합쳐 관련 정책을 찾습니다. 교환 안내에서 동일 옵션의 재고 조건이 빠지면 코드로 보완합니다.

`FastAPI` `PostgreSQL` `Sentence Transformers` `Docker Compose` `GitHub Actions`

### [한국어 배달 리뷰 분석](https://github.com/binilab/korean-review-agent)

별점은 높지만 배달이 늦었다는 불만이 담긴 리뷰를 찾습니다. pandas로 리뷰를 정리해 SQLite에 저장했습니다. 규칙 기반 분류기와 Qwen이 각각 어떤 불만을 놓치는지 사람이 검수한 결과와 대조했습니다.

`Python` `pandas` `SQLite` `Ollama` `Qwen2.5`

### [명지대 공지 도우미](https://github.com/binilab/mju-notice-helper)

학교 공지에서 질문에 답하는 문장과 원문 링크를 찾아줍니다. Beautiful Soup으로 공지 본문을 추출한 뒤 글자를 두 개씩 묶어 BM25로 검색합니다. 캠퍼스에 따라 답이 다르면 먼저 어느 캠퍼스인지 묻습니다.

`Python` `Requests` `Beautiful Soup` `BM25` `pytest`

## 보조 프로젝트

- **[영화 리뷰 감성 분류](https://github.com/binilab/korean-sentiment-finetune)** · PyTorch와 Transformers로 KoELECTRA를 파인튜닝하고 scikit-learn의 TF-IDF 기반 분류기와 비교
- **[환불·취소 승인 흐름](https://github.com/binilab/refund-approval-graph)** · LangGraph로 상담원 승인을 기다리는 동안 SQLite에 진행 상태를 저장하고 승인 후 재개
- **[국가장학금 답변 검토](https://github.com/binilab/scholarship-answer-review)** · Streamlit에서 신청·서류 제출 마감일과 각각의 근거 문단을 함께 표시
- **[세종시 아동·육아 인프라 접근성 분석](https://github.com/binilab/sejong-child-infra-analysis)** · 3인 팀에서 pandas로 아동 수요 대비 교육·놀이 시설 부족도 분석. 세종시 데이터·AI 활용 경진대회 본선 진출

**데이터 분석** · [따릉이 이용 패턴](https://github.com/binilab/bigdata-seoul-bike-analysis) (Hive, Spark) · [언론인 AI 활용·전환 스트레스](https://github.com/binilab/journalist-ai-stress) (pandas, SciPy)

**웹·모바일** · [OurTime](https://github.com/binilab/team-scheduling) (Next.js, Supabase) · [왔어](https://github.com/binilab/watseo-app) (React Native, Expo)

**App Store** · [참았다](https://apps.apple.com/kr/app/id6807487290) · [너차례](https://apps.apple.com/kr/app/id6808867640)
