[English](README.md) · 한국어

# midopa-dept

정보보안 실무자, 교육자이자 독립 연구자입니다. 로컬 모델을 위한 에이전트 실행기와 검증 하네스를 만들고, 공개 교재와 재현 가능한 측정 기록을 나눕니다.

- 블로그: [좁은 여백 (midopa-dept.github.io)](https://midopa-dept.github.io) *(한계 속에서 만들고 측정한 기록)*
  - 12GB 그래픽카드에서 뜯어본 Qwen4-35B, `Qwen4 해부` 1–6편: [1](https://midopa-dept.github.io/posts/qwen4-35b-40-layer-train/) · [2](https://midopa-dept.github.io/posts/qwen4-35b-3bit-xray/) · [3](https://midopa-dept.github.io/posts/qwen4-35b-routing-kmmlu-trap/) · [4](https://midopa-dept.github.io/posts/qwen4-35b-3bit-repair-loop/) · [5](https://midopa-dept.github.io/posts/qwen4-35b-prefix-logit-bias/) · [6](https://midopa-dept.github.io/posts/qwen4-35b-ad-q4-output-layer/). 2편이 [3비트 양자화 X-ray](https://midopa-dept.github.io/posts/qwen4-35b-3bit-xray/)입니다.
  - [보정 언어 함정](https://midopa-dept.github.io/posts/calibration-language-trap-moe-imatrix/): MoE 프루닝 후보 선정에서 영어 단독 보정과 균형 보정(35B), 3비트 `imatrix` 에서 영어 보정과 한국어 보정(4B)을 비교한 기록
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

- **[pan-and-scan](https://github.com/midopa-dept/pan-and-scan)**: 양자화, 보정 언어, 답 형식이 로컬 LLM 측정 결과를 어떻게 바꾸는지 잰 연구 기록. 4비트 Qwen4-35B-A3B 는 첫 자리에 답 숫자를 강제하면 KMMLU 1,026문항 중 789문항에서 3번을 골랐고, 5토큰짜리 답 표지를 앞에 두면 367문항에서 골랐습니다. MoE 라우팅, Qwen3.5-4B `imatrix` 보정, 4비트 두 판의 짝 비교도 있습니다.
- **[mlx-lm-ossia](https://github.com/midopa-dept/mlx-lm-ossia)**: 16 GiB Apple Silicon 용 QLoRA 사후학습(DPO, SimPO, 검증기를 붙이는 GRPO)을 더한 `ml-explore/mlx-lm` 의 MIT 커뮤니티 포크. 오프라인 단위 시험이 있습니다. `grad_checkpoint` 수정(이중 감싸기 방지, KV 캐시를 넘길 때 건너뛰기)은 업스트림에 [ml-explore/mlx-lm#2225](https://github.com/ml-explore/mlx-lm/pull/2225) 로 제출했습니다(2026-12-29 기준 open).
- **[day-for-night](https://github.com/midopa-dept/day-for-night)**: 로컬 GPU 추론 정확도 통제 측정(KL 발산 잡음 바닥, 탐욕 디코딩 재현율, 추측 생성 대조)과 명시적 한계 기록.
- **[rotoscope-llm](https://github.com/midopa-dept/rotoscope-llm)**: LLM 이 작동하는 원리를 기초부터 최신 구조까지 직접 공부하며 남기는 기록.

## 3. 오픈 AI · 보안 교육

- **[local-ai-textbook](https://github.com/midopa-dept/local-ai-textbook)** *(한국어, 161쪽 완성 PDF, MIT)*: 인터넷 없는 PC 에서 작은 로컬 모델로 실습하며 AI 의 답을 원본 자료와 대조하는 법을 배우는 교과서와 실습 도구(`LOCAL_CODING_AGENT_v2` 포함).
- **[education-harness](https://github.com/midopa-dept/education-harness)** *(MIT)*: 코딩 에이전트와 교과서·교육자료를 만들며 정립한 공통 규칙과 검증 절차.
- **[ai-knowledge-atlas](https://github.com/midopa-dept/ai-knowledge-atlas)**: 한국어 비선형 AI 교재의 지식 그래프(개념 504개, 학습목표 817개)와 검증기, 첫 장 검토 후보.

## 4. 리걸 AI · 방어 보안 AI

### oyer: 한국 법령과 판례의 인용을 원문과 대조하는 로컬 도구

로컬 언어 모델이 법률 답변에 붙인 인용문을 법령과 판결 원문에서 찾아 대조합니다. 원문에 없는 인용은 확인되지 않았다고 표시합니다.

- **[oyer-harness](https://github.com/midopa-dept/oyer-harness)**: 로컬 웹 화면, MCP 서버, 평가 도구
- **[oyer-lex](https://github.com/midopa-dept/oyer-lex)**: 모델 없이 쓰는 조문과 판례 검색
- **[oyer-bench](https://github.com/midopa-dept/oyer-bench)**: 출처를 표시한 법률 문항 4,749개
- Hugging Face 자료: [oyer-lex-db](https://huggingface.co/datasets/midopa-dept/oyer-lex-db)(법령과 판례를 담은 SQLite 파일) · [oyer-bench](https://huggingface.co/datasets/midopa-dept/oyer-bench)(같은 문항의 데이터셋)

인용이 원문에 있어도 결론까지 맞다는 뜻은 아닙니다. 결론은 사람이 확인해야 합니다.
[설계와 측정의 한계](https://github.com/midopa-dept/oyer-harness/blob/main/docs/ARCHITECTURE.md)

### 그 밖에

- **[arguendo](https://github.com/midopa-dept/arguendo)** *(한국어, 글 CC BY 4.0 · 코드 MIT)*: 로스쿨 구술 면접을 Claude 와 문답으로 혼자 준비하는 방법과 도구. Claude 가 교수 역할을 맡는 진행 지침, 새로 지은 연습 문제 세 세트, 녹음을 받아쓰고 속도와 멈춘 자리를 재는 로컬 스크립트가 있습니다.

공개 예정(아직 비공개이며, 독립 검증을 마치면 여기에 연결합니다):
- **방어 보안 AI**: 로컬 모델로 하는 방어 보안 업무용 도구와 측정.

## 최근 관심사

- 작은·로컬 모델을 위한 실행기 설계: 모델이 약한 곳을 하네스 쪽 검증·격리 장치로 받치기
- 재현 가능한 평가: 사전 등록 계획, 기준선, 같은 모델 나란히 재기, 한계 명시
- 장벽 없는 공개 기술 교육과 검증 가능한 도구 만들기

*이 계정의 공개 저장소들은 영문 `README.md` 를 기본으로 두고 맨 첫 줄에 한국어 `README.ko.md` 링크를 제공하는 표준으로 순차 전환 중입니다(세부 교과서·연구 문서 일부는 한국어로 작성되었습니다). 이 프로필 문서의 글은 CC BY 4.0 으로 제공되며, 각 연결 저장소는 해당 저장소의 라이선스를 따릅니다.*
