# 김동욱 · Dongwook Kim

금융 데이터와 LLM으로 매일 스스로 돌아가는 리서치 자동화를 만드는 개발자입니다.
Building research automation that runs every day on financial data and LLMs.

## 대표 프로젝트

### 오메가 시스템 (Omega System) · [omega-system.org](https://www.omega-system.org)
한국 주식시장의 뉴스·공시·수급·해외 실물 데이터를 매일 모아 4레이어 리서치 리포트를 자동으로 만들고 공개하는 서비스입니다. 혼자 개발하고 운영합니다.
- 수집 → 분석 → 리포트 생성 → 발행 전 규제 가드 → 오전 8시 웹 공개까지 GitHub Actions로 자동화
- 예측을 기록해 실제 가격으로 T+7·T+30에 자동 채점하고, 그 결과로 프롬프트를 고치는 피드백 루프
- 토스 정기결제, 사용량 제한, 운영자 대시보드를 갖춘 Next.js 웹

`Python` `Next.js` `Supabase` `Vercel` `Claude API` `GitHub Actions`

### 퀀트 랩 (quant-lab) · 개발 중
전략 백테스트와 포트폴리오 관리 엔진입니다. 이 엔진 위에서 투자 전략 오픈소스 시장과 상금 대회를 여는 웹 서비스 '전략 실험실'(가칭)을 기획하고 있습니다.
- 종가에 정한 비중은 다음 거래일 시가에 체결해 미래 데이터 엿보기를 막고, 이 규칙을 테스트로 고정
- 수수료·체결 차이·거래세(주식과 ETF 구분) 반영, 학습/검증 구간 분리로 과거에만 맞춘 전략 걸러내기
- 듀얼 모멘텀·변동성 역가중 포트폴리오, Streamlit 현황판(위험·리밸런싱·포지션 크기·배당·세금)
- 전략 실험실 기획: 기능 58개·화면 44개 정의서와 시안, 사이트·개발 검토를 맡는 Claude Code 분석 에이전트 8종

`Python` `pandas` `Streamlit` `pytest` `Claude Code`

### ACTNOTE · [저장소](https://github.com/yunay0/ACTNOTE) · 팀
회의 음성을 받아 STT·화자 분리·LLM 요약을 거쳐 결정 사항과 액션 아이템을 뽑고 Notion에 올려 주는 B2B 회의 분석 SaaS입니다.
- Modal 서버리스 GPU 파이프라인, Draft → Published 승인 흐름, 이전 회의 맥락 자동 주입(CRAG)

`Python` `Modal` `Next.js` `Supabase`

## 그 밖의 작업
- [movielens-recsys](https://github.com/ttojo6/movielens-recsys) — Two-Tower 후보 생성 + LightGBM 랭킹 + MMR 재순위의 2단계 추천. 인기순 대비 Recall@10 +67%
- [llm-finetune-lora](https://github.com/ttojo6/llm-finetune-lora) — distilgpt2를 LoRA로 파인튜닝(파라미터 0.18%만 학습), 자동 평가 정확도 0.81 → 1.00
- [qa-autopilot](https://github.com/ttojo6/qa-autopilot) — 테스트 실패 분류·노이즈 격리·사람 승인 게이트·수정 제안까지 자동화하는 QA 플랫폼
- [code-autopilot](https://github.com/ttojo6/code-autopilot) — 자체 GPU(vLLM)의 오픈소스 코딩 모델로 코드를 고치고 qa-autopilot에 넘기는 코딩 에이전트
- [Prompt Clinic](https://github.com/olb14913/prompt-clinic) · 팀 — 프롬프트를 진단하고 고쳐 주는 LangChain 앱, RAG와 자가개선 루프
- [Patent-GPT](https://github.com/PatentTRIZbasedAI20260226110030/Patent-GPT) · 팀 — TRIZ 40가지 발명원리로 특허 아이디어를 만들고 평가하는 엔진

## 기술 스택
- **언어** Python, TypeScript, SQL
- **웹·백엔드** Next.js, React, FastAPI, Supabase(PostgreSQL), Vercel, Modal
- **AI·데이터** Claude API, LangChain, PyTorch, Transformers·PEFT, LightGBM, FAISS, pandas
- **운영** GitHub Actions, pytest, Vitest
