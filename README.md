# 김윤서 · Yoonseo Kim

**Machine Learning · AI Agents · Data Infrastructure**

이화여자대학교 컴퓨터공학전공 · 통계학 부전공

멀티모달 연합학습에서 통신량을 줄이는 방법을 연구하고 있습니다. 파일을 정리하는 에이전트와 응급의료 대시보드를 만들면서, 모델의 응답이나 수집한 데이터가 불완전할 때 어떤 작업을 멈추고 어디까지 계속할 수 있는지 고민했습니다.

## 대표 프로젝트

### MouseKeeper · 파일 관리 에이전트

`2026.07` · KAIST 몰입캠프 2인 팀 · TypeScript, NestJS, OpenAI Responses API

Windows에서 자연어로 파일을 찾고 모바일에서 변경 요청을 승인하는 서비스입니다. 챗봇의 명령 분류와 규칙 검증, 재시도 정책을 설계하고 구현했습니다.

- 대화, 파일 조회, 정리 규칙 생성을 구분하고 서버에서 대상 파일과 작업 조건을 검증한 뒤 변경안을 사용자에게 전달
- 파일명 접두사가 번역되는 오류를 수정하고 접두사와 확장자가 함께 유지되는지 회귀 테스트 추가
- 모델 출력이 중간에 끊기면 토큰 한도를 늘려 한 번만 재시도하고, 형식이 잘못된 요청은 재전송하지 않도록 처리

[팀 저장소](https://github.com/madcamp-official/26s-w2-c3-09) · [내 커밋](https://github.com/madcamp-official/26s-w2-c3-09/commits/main/?author=Westyoon) · [명령 검증 테스트](https://github.com/madcamp-official/26s-w2-c3-09/blob/main/apps/server/src/ai/openai-responses.provider.spec.ts)

### Emergency Medical Capacity

`2026.07 - 2026.09` · `3-person team` · `Data pipeline / analysis / deployment`

식별자와 갱신주기가 다른 5개 의료 데이터 원천을 결합해 지역별 응급의료 취약도를 분석하는 파이프라인과 대시보드입니다.

- 기관 1:1 매칭과 결측 원인·후속조치 관리
- 데이터 계약, staging 검증과 원자적 배포
- 회귀·VIF·K-Means 분석과 Python/Node 회귀 테스트

[Repository](https://github.com/Westyoon/embulance_score) · [Architecture](https://github.com/Westyoon/embulance_score/blob/main/ARCHITECTURE.md) · [Case study](https://github.com/Westyoon/data-analytics-portfolio/tree/main/projects/emergency-medical-capacity)

### Adaptive Modality Selection · 멀티모달 연합학습

기존 PyTorch 연구 코드로 FedAvg, FedProx, MFedMC 등의 비교 실험을 진행했습니다. 학습 범위와 클라이언트 선택 방식에 따라 모달리티별 정확도와 통신량이 어떻게 달라지는지 분석했습니다.

[비교 실험과 검증 방법](https://github.com/Westyoon/data-analytics-portfolio/tree/main/projects/adaptive-modality-selection)

### JARVIS · Gaze Tracking

`2026.07` · `3-person team` · `Gaze Tracking`

일반 RGB 웹캠으로 사용자의 시선 대상과 손동작을 결합하는 멀티모달 기기 제어 프로젝트입니다.

- 사용자별 기기 영역을 등록하고 시선이 불확실할 때는 기기 선택을 보류
- 눈 감김과 시선 재인식에 각각 450ms, 350ms의 유예시간을 적용해 일시적인 추적 손실에 대응
- 등록 영역과 현재 시선점을 보여주는 진단 UI

[Team repository](https://github.com/madcamp-official/26s-w3-c3-05) · [My commits](https://github.com/madcamp-official/26s-w3-c3-05/commits/main/?author=Westyoon) · [Case study](https://github.com/Westyoon/data-analytics-portfolio/tree/main/projects/gaze-tracking-qa)

## 다른 작업

- [우리아이만](https://github.com/Ewha-face-anonymizer/model) · 얼굴 이미지 전처리와 정렬, 입력 텐서 변환, ArcFace ONNX 임베딩 추출

- [Data Analytics Portfolio](https://github.com/Westyoon/data-analytics-portfolio) - 프로젝트별 분석 질문, 근거와 한계를 정리한 case-study index
- [DByte](https://github.com/Westyoon/DByte) - Java/JDBC 기반 역할별 의료 기록 조회와 SQL 집계


## 기술

- **Data & analysis:** Python, pandas, SQL, MySQL, scikit-learn, Jupyter
- **ML:** PyTorch, computer vision, experiment tracking, model evaluation
- **Delivery:** TypeScript, NestJS, Next.js, Node.js, Docker, GitHub Actions, Cloudflare, Railway

## 연락처

- GitHub: [@Westyoon](https://github.com/Westyoon)
