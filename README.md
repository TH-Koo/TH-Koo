# 구태환 · Taehwan Koo

**한국어** · [English](./README_EN.md)

충북대학교 소프트웨어학부에서 인공지능을 전공하고 있습니다. 공개 자료로 상품 광고를 검토하는 서비스부터 수학 학습 게임과 자율주행 모형차까지, 문제에 맞는 모델을 설계하고 실제로 동작하는 시스템에 연결해 왔습니다.

[전체 포트폴리오](https://poised-knight-3e3.notion.site/42a62c370d0a817b8537ccad95717b30)

## 사용하는 언어와 기술

- **프로그래밍 언어** · Python, C
- **AI·컴퓨터비전** · PyTorch, scikit-learn, TensorFlow·Keras, OpenCV, YOLOv8
- **서비스·게임 개발** · FastAPI, Selenium, Unity, Firebase
- **임베디드** · Arduino, Raspberry Pi, GPIO·PWM 모터 제어

## 주요 프로젝트

### Fides · AI 광고 근거 검토 서비스

**팀장 · PM · AI 평가 로직 개발**  
상품의 AI 광고 문구를 특허·인증·공시 자료와 대조해 기능별 근거를 보여주는 웹 서비스입니다. 상품군과 근거 품질에 따라 평가 가중치를 조정하는 CEN 모델과 Random Forest 보정 로직을 개발했습니다. 3개 클래스 개발 교차검증에서 **정확도 85.50%, Macro-F1 0.6628**을 기록했습니다.

[GitHub 저장소](https://github.com/TH-Koo/EASy_ML) · [모델과 성능 비교](https://poised-knight-3e3.notion.site/Fides-42f62c370d0a8147b1cee19f09518fef)

### MathDino · 수학 학습 게임

**팀장 · 게임 시스템 설계 및 개발**  
4개 대학 연합팀에서 Unity·C#으로 달리기 퀴즈, 공룡 보스전, 오답 복습을 연결한 기능성 게임을 개발했습니다. Firebase로 로그인과 결과 저장을 지원하고 Gemini를 피드백 생성에 연동했습니다. **EKC 2025에서 영어로 발표**했습니다.

[GitHub 저장소](https://github.com/TH-Koo/ICCAS2025-MathDino) · [게임 플레이 영상](https://www.youtube.com/watch?v=sjU8qrGcGCc)

### Raspberry Pi Lane Keeping · 차선 유지 모형차

2024년 여름에 라즈베리파이 RC카를 만들었습니다. 수동 주행에서 영상과 조향 라벨을 수집하고, OpenCV로 처리한 영상에서 Keras CNN이 예측한 조향각을 GPIO·PWM 모터 제어에 연결했습니다.

[GitHub 저장소](https://github.com/TH-Koo/pi-lane-keeping) · [모형 트랙 주행 영상](https://github.com/TH-Koo/pi-lane-keeping/blob/main/docs/demo/track-run.mp4)

### YOLOv8 · 도로 객체 탐지와 추적

BDD100K 이미지로 YOLOv8s를 전이학습해 보행자·차량·도로 표지판을 탐지하고, BoT-SORT로 도로 영상 속 객체를 추적했습니다.

[GitHub 저장소](https://github.com/TH-Koo/2026_2_ML_YOLOv8_Road_Object_Detection_Tracking)

## 학력 및 경력

- **충북대학교 소프트웨어학부 인공지능전공**
- **2026.08 · 실리콘밸리 프로그램 수료** sanjose state university · 다국적 팀의 리더·PM으로 유휴 공간 검색·예약 서비스 Sukima를 기획하고 영어로 피치 [Sukima 상세](https://poised-knight-3e3.notion.site/Sukima-42f62c370d0a8199b140e92fe749cfbc)
- **2025.04–07 · 현대자동차 H-모빌리티 클래스** · 자율주행 트랙 인지·판단·제어·통신 및 네트워크 과정을 수료하고, 매치업 지능형자동차 판단(기초) 직무능력 인증
- **2023.12–2024.01 · 오송첨단의료산업진흥재단(KBIOHealth)** · 정밀의료·의료기기 인재양성수업 현장실습 수료

## 수상 내역

- **2026.11 · 우수상(국회의원상)** · 첨단산업 PRIDE 공유대학 실무역량 경진대회 AI자유과제 부문 · Fides
- **2026.08 · Grand Prize** · 실리콘밸리 프로그램 프로젝트 경진대회 · Sukima
- **2025.11 · 대상(한국소비자원장상)** · 충북지역 대학생 인공지능 활용 아이디어 공모전 · AI-FACT
- **2025.08 · Grand Prize** · ICCAS 2025 · MathDino

## 어학 및 국제 활동

- **OPIc IH · TOEIC 880점** · 2026.11
- **EKC 2025** · EKC 2025 국제학회 참가 및 발표 진행 · MathDino
- **EKC 2025 Science School** · 아동 대상 AI 노래 만들기 체험에 재능기부로 참여

## 추가 연구

- **한국수어 실시간 번역 연구** 팀장으로 손·몸 동작과 얼굴 표정을 함께 입력받는 모델 구조를 제안하고 영상 데이터 처리 시스템을 개발. 대규모 학습은 시스템 자원 제약으로 일시 중단 [연구 상세](https://poised-knight-3e3.notion.site/42f62c370d0a81c6af8ccba2090a366f) · [GitHub 코드](https://github.com/TH-Koo/ksl-translation)
- **AI 노출도와 고용 분석** 미국의 직종별 AI 노출도, 임금, 고용 데이터를 결합해 지표 간 관계를 분석 [분석 상세](https://poised-knight-3e3.notion.site/AI-42f62c370d0a81139bd3e2124a0f2163)
