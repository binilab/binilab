# 김원빈

명지대학교에서 데이터사이언스를 전공하고 있고, DALI Lab에서 학부연구생으로 있습니다. 요즘은 한국어 문서 검색과 LLM 평가를 공부하고 있습니다.

메일: rladnjsqls94@gmail.com

## 대표 프로젝트

### [SupportOps AI](https://github.com/binilab/SupportOps-ai) · [공개 데모](https://supportops-ai-demo-e00z.onrender.com)

쇼핑몰 상담원이 배송비나 환불 조건을 물으면 관련 정책 조항을 근거로 답합니다. 주문번호를 입력하면 주문 상태를 조회해 취소 가능 여부를 판단합니다.

사용 기술 · Python, FastAPI, PostgreSQL, pgvector, OpenAI API, Langfuse, MCP

### [환불·취소 승인 흐름](https://github.com/binilab/refund-approval-graph)

LLM이 작성한 환불·취소 답변을 상담원이 검토하고 승인해야 고객에게 전달되도록 LangGraph로 구현했습니다.

## 오픈소스 기여

LLM 평가 도구에서 한글이 `\uXXXX`로 바뀐 채 모델에 들어가는 버그를 고쳤습니다.

- Haystack [#13957](https://github.com/deepset-ai/haystack/pull/13957), [#14219](https://github.com/deepset-ai/haystack/pull/14219)
- DeepEval [#3788](https://github.com/confident-ai/deepeval/pull/3788)

## 보조 프로젝트

**LLM**

- [한국어 배달 리뷰 분석](https://github.com/binilab/korean-review-agent) (개발 중) · 별점은 높지만 배달 지연을 언급한 리뷰 찾기
- [국가장학금 문의 답변](https://github.com/binilab/scholarship-answer-review), [명지대 공지 도우미](https://github.com/binilab/mju-notice-helper): 공지에서 답을 찾아 원문과 같이 보여주는 도구
- [영화 리뷰 감성 분류](https://github.com/binilab/korean-sentiment-finetune): KoELECTRA 파인튜닝

**데이터 분석**

- [세종시 아동·육아 인프라 분석](https://github.com/binilab/sejong-child-infra-analysis): 3인 팀, 세종시 데이터·AI 활용 경진대회 본선 진출
- [따릉이 이용 패턴 분석](https://github.com/binilab/bigdata-seoul-bike-analysis): Hive, Spark
- [기자들의 AI 활용과 피로도 분석](https://github.com/binilab/journalist-ai-stress): 언론인 조사 데이터

**앱·웹**

- App Store에 올린 앱: [참았다](https://apps.apple.com/kr/app/id6807487290), [너차례](https://apps.apple.com/kr/app/id6808867640), [모각동](https://apps.apple.com/kr/app/id6850272695)
- [도트집](https://dotzip.app): 픽셀 캐릭터로 한 교실에 모이는 졸업 기념 웹 서비스 (Next.js)
- [OurTime](https://github.com/binilab/team-scheduling): 팀플 시간 맞추기 (Next.js)
- [왔어](https://github.com/binilab/watseo-app): 집에 도착하면 QR로 알려주는 앱 (React Native)
