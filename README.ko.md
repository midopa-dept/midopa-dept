[English](README.md) · 한국어

# midopa-dept

정보보안 실무자, 교육자이자 독립 연구자입니다. 로컬 모델을 위한 에이전트 실행기와 검증 하네스를 만들고, 공개 교재와 재현 가능한 측정 기록을 나눕니다.

- 블로그: [좁은 여백 (midopa-dept.github.io)](https://midopa-dept.github.io) *(한계 속에서 만들고 측정한 기록)*
- 유튜브: [반마디 (@banmadi-dev)](https://www.youtube.com/@banmadi-dev) *(AI 에이전트·검증·로컬 LLM 실측 해설)*

## 1. 에이전트 실행기 · 작업공간 보안 하네스

### [stewart](https://github.com/midopa-dept/stewart)
**직접 띄운 모델에게 작업 폴더를 맡기는 작은 에이전트 실행기**

[![stewart 허브: 결제 금액 버그를 재현하고 고치는 대화](https://github.com/midopa-dept/stewart/raw/main/docs/images/hero.png)](https://github.com/midopa-dept/stewart/blob/main/docs/demo.md)

- 어떤 OpenAI 호환 서버(`llama.cpp`, `vLLM`)나 Anthropic Messages API 에도 붙습니다.
- 브라우저 허브(여러 대화·갈래·작업자)와 터미널(`stewart chat`)로 씁니다.
- 바깥 API 로 도는 허브는 이름별 인스턴스로 따로 띄워 설정·상태·기억을 가르고, macOS 샌드박스 안에서 돌립니다.
- 작업 폴더 경계와 승인, 기억과 스킬, 두 단계 문맥 압축(오래된 도구 결과 가리기, 그다음 요약)이 있습니다.
- 같은 Claude 모델로 자체 과제 16개를 풀 때 Claude Code 보다 회당 비용 0.69–0.77배, 걸린 시간 0.72–0.80배를 썼고 성공률은 가를 만한 차이가 없었습니다(탐색 측정이며 일반 성능 주장이 아닙니다).

[README](https://github.com/midopa-dept/stewart#readme) · [데모 화면](https://github.com/midopa-dept/stewart/blob/main/docs/demo.md) · [참고 연구 노트](https://github.com/midopa-dept/stewart/blob/main/docs/research-notes.md)

- **[stewart-cloud](https://github.com/midopa-dept/stewart-cloud)** (`v0.2.1`): 임대한 GPU 에 vLLM 으로 열린 모델을 띄우고, 내 Tailscale 망에서만 닿게 해 `stewart` 에 붙입니다.
- **[stewart-tune](https://github.com/midopa-dept/stewart-tune)**: 실행 기록을 거르고 판정해 사후학습 자료로 묶는 실험 파이프라인.
- **[cairn-harness](https://github.com/midopa-dept/cairn-harness)**: LLM 에이전트가 오래 코드를 바꾸는 프로젝트를 위한 소형 선언형 계약(권한, 작업 상태, 확인과 수락, 근거, 중단 뒤 복구).
- **[agent-workspace-hardening](https://github.com/midopa-dept/agent-workspace-hardening)**: 개인 Mac 에서 코딩 에이전트가 닿는 범위를 줄이는 관리 설정과 `git-guard` 훅, 권한 규칙 시험 기록.

### `stewart` 와 함께 만든 보안 도구 *(인가된 환경 전용)*
본인이 소유했거나 명시적인 서면 허가를 받은 시스템에서 보안 연구·방어 훈련·교육 목적으로만 씁니다. 허가 없는 대상에 사용하는 것을 금지합니다.
- **[cassandra](https://github.com/midopa-dept/cassandra)**: 작은 LLM(27B 급)으로 인가된 대상의 웹 취약점을 스캔하고 PoC 를 초안 작성하는 연구용 도구.
- **[nightjar](https://github.com/midopa-dept/nightjar)**: 피싱 대응 훈련·방어 교육을 위한 Windows 10 C2 실습 환경(통제된 교육 환경 전용).

## 2. 로컬 LLM 추론 · 검증 · 사후학습

- **[mlx-lm-ossia](https://github.com/midopa-dept/mlx-lm-ossia)**: Apple Silicon(`ml-explore/mlx-lm`) 사후학습 결함(어댑터 저장, 긴 쌍 불일치, GRPO 비유한 보상 가드)을 오프라인 단위 시험과 함께 고친 MIT 커뮤니티 포크.
- **[day-for-night](https://github.com/midopa-dept/day-for-night)**: 로컬 GPU 추론 정확도 통제 측정(KL 발산 잡음 바닥, 탐욕 디코딩 재현율, 추측 생성 대조)과 명시적 한계 기록.
- **[rotoscope-llm](https://github.com/midopa-dept/rotoscope-llm)**: LLM 이 작동하는 원리를 기초부터 최신 구조까지 직접 공부하며 남기는 기록.

## 3. 오픈 AI · 보안 교육

- **[local-ai-textbook](https://github.com/midopa-dept/local-ai-textbook)** *(한국어, 161쪽 완성 PDF, MIT)*: 인터넷 없는 PC 에서 작은 로컬 모델로 실습하며 AI 의 답을 원본 자료와 대조하는 법을 배우는 교과서와 실습 도구(`LOCAL_CODING_AGENT_v2` 포함).
- **[education-harness](https://github.com/midopa-dept/education-harness)** *(MIT)*: 코딩 에이전트와 교과서·교육자료를 만들며 정립한 공통 규칙과 검증 절차.
- **[ai-knowledge-atlas](https://github.com/midopa-dept/ai-knowledge-atlas)**: 한국어 비선형 AI 교재의 지식 그래프(개념 504개, 학습목표 817개)와 검증기, 첫 장 검토 후보.

## 4. 법학 × 형식검증 · 리걸테크 *(공개 준비 중)*

- 법령 추론·반례 검증 하네스와 구술면접 자가 훈련 도구를 개발하고 있으며, 독립 검증을 마친 저장소부터 순차적으로 연결할 예정입니다.

## 최근 관심사

- 작은·로컬 모델을 위한 실행기 설계: 모델이 약한 곳을 하네스 쪽 검증·격리 장치로 받치기
- 재현 가능한 평가: 사전 등록 계획, 기준선, 같은 모델 나란히 재기, 한계 명시
- 장벽 없는 공개 기술 교육과 검증 가능한 도구 만들기

*이 계정의 공개 저장소들은 영문 `README.md` 를 기본으로 두고 맨 첫 줄에 한국어 `README.ko.md` 링크를 제공하는 표준으로 순차 전환 중입니다(세부 교과서·연구 문서 일부는 한국어로 작성되었습니다). 이 프로필 문서의 글은 CC BY 4.0 으로 제공되며, 각 연결 저장소는 해당 저장소의 라이선스를 따릅니다.*
