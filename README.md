# 김원빈

명지대학교 DALI Lab 학부연구생입니다. 연구실에서는 자연어 처리와 컴퓨터 비전 논문을 읽고 있습니다.

## 한글 표기가 바뀌면 AI 판정도 달라질까?

JSON 파서는 `"배달"`과 `"\ubc30\ub2ec"`을 같은 문자열로 읽습니다. 배달 불만을 찾는 모델은 두 표기에 다르게 답했습니다.

[배달 리뷰](https://github.com/binilab/korean-review-agent) 24건을 Qwen2.5 3B에 두 표기로 각각 보냈습니다. 한글 원문에서는 불만 9건 중 **8건**을 찾았습니다. 한글을 이스케이프했을 때는 24건 모두 ‘불만 없음’으로 답했습니다. 원문 앞에 하이픈 줄을 붙여 토큰 수를 맞추자 7건을 찾았습니다. [실패 사례와 실행 방법](https://github.com/binilab/korean-review-agent#한글-표기만-바꿔-모델-판정-비교)

Haystack과 DeepEval에서 심사 모델에 한글을 원문 그대로 보내도록 코드를 고치고 회귀 테스트를 추가했습니다. 세 PR 모두 병합됐습니다.

[Haystack #13957](https://github.com/deepset-ai/haystack/pull/13957) · [Haystack #14219](https://github.com/deepset-ai/haystack/pull/14219) · [DeepEval #3788](https://github.com/confident-ai/deepeval/pull/3788)

## 프로젝트

- [SupportOps AI](https://github.com/binilab/SupportOps-ai)에서 모델이 교환 정책을 맞게 인용하고도 ‘동일 옵션의 재고가 있어야 한다’는 조건을 빠뜨렸습니다. 지금은 답변에 그 조건이 있는지 코드로 확인합니다.
- [명지대 공지 도우미](https://github.com/binilab/mju-notice-helper)는 학교 공지를 찾아 학생 질문에 답합니다. 캠퍼스에 따라 답이 달라질 때는 어느 캠퍼스인지 먼저 묻습니다.
- [세종시 아동·육아 인프라 접근성 분석](https://github.com/binilab/sejong-child-infra-analysis)은 3인 팀으로 진행했습니다. 저는 아동 수요에 비해 교육·놀이 시설이 부족한 지역을 찾는 일을 맡았습니다. 세종시 데이터·AI 활용 경진대회 본선에 진출했습니다. [제가 맡은 분석](https://github.com/binilab/sejong-child-infra-analysis/blob/main/docs/individual-report.md)

<details>
<summary>리뷰 검수와 오픈소스 기여 과정</summary>

라벨링 가이드를 쓰고 별점과 자동 판정을 가린 배달 리뷰 72건을 검수했습니다. 배달비만 불만인 리뷰는 배송 과정 불만에서 빼고, 4점을 줬어도 기다림에 불만을 적은 경우는 따로 확인했습니다. 그중 24건을 위 비교 실험에 썼습니다.

Haystack `LLMEvaluator`와 DeepEval `ArenaGEval`에서 한국어 예시·심사 입력을 `\uXXXX`로 바꿔 보내는 문제를 이슈로 보고했습니다. 두 곳 모두 `ensure_ascii=False`로 수정했습니다. Haystack 수정은 v3.6.0-rc1에 포함됐습니다. PR 리뷰에서 `StructuredOutputHook`이 형식이 틀린 답을 다시 요청할 때도 같은 문제가 있다는 의견을 받아 후속 PR로 고쳤습니다.

</details>

<details>
<summary>프로젝트별 평가 기록과 그 밖의 작업</summary>

- **SupportOps AI**는 BM25와 임베딩 검색을 RRF로 묶고 모델이 인용한 문서 ID를 코드로 검증합니다. 같은 도구를 읽기 전용 MCP 서버로도 제공합니다. 미리 고정한 40문항 평가셋에서 정책 검색 Recall@5는 0.973이었습니다. 답하면 안 되는 질문 15건은 모두 보류했습니다.
- **명지대 공지 도우미**는 답변 기능을 만들기 전에 최종 평가 질문 30개를 먼저 커밋해 두고 한 번만 채점했습니다. 기대한 동작과 일치한 문항은 26개였고 정답 사실을 모두 보여준 답은 19개 중 11개였습니다. 답하면 안 되는데 답한 경우도 2건 있었습니다.

- **[국가장학금 문의 답변 검토 도구](https://github.com/binilab/scholarship-answer-review)** “신청이랑 서류 제출은 각각 언제까지예요?”라는 질문에 두 날짜와 근거가 된 공지 문단을 보여줍니다. 공지에서 쓰는 말과 질문에 쓰는 말이 다를 때 어떤 문단을 찾는지도 [따로 비교했습니다](https://github.com/binilab/scholarship-answer-review#논문-읽고-확인한-검색-실험).
- **[한국어 영화 리뷰 감성 분류 파인튜닝](https://github.com/binilab/korean-sentiment-finetune)** KoELECTRA-small을 NSMC 3만 6천 문장으로 파인튜닝해 테스트 정확도 86.7%가 나왔습니다. 같은 데이터의 TF-IDF 기준선(85.0%)보다는 높았지만, 기준선에 전체 데이터를 주면 86.8%로 거의 같아서 그 결과도 같이 정리했습니다.
- [환불·취소 승인 흐름](https://github.com/binilab/refund-approval-graph) · LangGraph로 LLM 초안 검사와 상담원 승인 대기·재개
- [따릉이 이용 패턴](https://github.com/binilab/bigdata-seoul-bike-analysis) · Hadoop·Hive·Spark로 2017년과 2025년 기록 비교
- [언론인 AI 활용·전환 스트레스](https://github.com/binilab/journalist-ai-stress) · 2023년과 2025년 조사 비교
- **App Store** · [참았다](https://apps.apple.com/kr/app/id6807487290) · [너차례](https://apps.apple.com/kr/app/id6808867640)
- **웹·모바일** · [OurTime](https://github.com/binilab/team-scheduling) · [왔어](https://github.com/binilab/watseo-app)

2026년 11월 연구 동향 세미나에서 「From RAG to Agentic Search」를 발표했습니다.

</details>

[이메일](mailto:rladnjsqls94@gmail.com)
