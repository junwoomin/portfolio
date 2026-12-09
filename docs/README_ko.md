자율주행·로보틱스 포트폴리오

[English](../README.md)

전우민의 실차 통합, 인지, CARLA 주행 연구, 로봇 및 드론 시뮬레이션 작업을 정리한 포트폴리오입니다.

## 프로젝트와 데모

| 프로젝트 | 연도 | 작업 및 역할 | 데모 |
| --- | --- | --- | --- |
| ERP42 차선 유지 | 2023 | 차량 하드웨어·소프트웨어 통합, RS232 통신, ROS 제어, 카메라 기반 차선 인식 및 실차 테스트 | [주행 영상](https://youtu.be/_pjnSMG2kxE) |
| Multi-task 인지와 3D SLAM | 2023 | Multi-task 모델 개발 및 실차 탑재, 3D SLAM 파이프라인과 캘리브레이션 | [실차 영상](https://youtu.be/ng5Ybwfu_Hg) |
| Depth map to 3D point cloud | 2023 | 깊이 맵을 3D 포인트 클라우드로 변환 | [예시](projects.md#depth-to-point-cloud) |
| GPS·3D SLAM 캘리브레이션 | 2023 | 학교의 실제 GPS 위치와 Velodyne 32채널 라이다로 구축한 지도 비교 | [예시](projects.md#gps-and-slam-calibration) |
| BEV 로컬 경로 계획 | 2024 | BEV에서 자차가 이동할 수 있는 로컬 경로 생성 및 시각화 | [데모](https://youtu.be/XU9eV1rfoUM) |
| CARLA에서 ST-P3 구동 | 2024 | End-to-end 모델을 시뮬레이션에서 실행하고 BEV 관측 및 제어 값 시각화 | [예시](projects.md#st-p3-in-carla) |
| MM-LLM과 주행 강화학습 | 2024 | 멀티모달 LLM을 활용한 end-to-end 강화학습 연구 | [데모](https://youtu.be/raNKD-_KNF0) |
| QT128 라이다와 무한궤도 로봇 | 2024 | 라이다 포인트 클라우드 시각화 및 무한궤도 차량 사용 | [사진](projects.md#lidar-and-tracked-robot) |
| 초기 CARLA 강화학습 연구 | 2025 | 차량과 교통 신호를 고려한 모델 방향 및 보상 함수 설계 | [주행 데모](https://youtu.be/x9dXy39g8uU) |
| Isaac Sim과 장갑 연동 | 2025 | 장갑 인터페이스와 시뮬레이션 연동 및 강화학습 탐색 | [데모](https://youtu.be/wOnYERak4DE) |
| AirSim 다중 드론 제어 | 2025 | Python으로 여러 드론 제어 | [데모](https://youtu.be/yvPjAFwAV1I) |
| AirSim·PX4·QGroundControl | 2025 | 드론 경로 계획 및 루트 이동 실험 | [데모](https://youtu.be/-G0ETnGmNgc) |

## 전문학사 학력

**동서울대학교 전자공학과 · 공업전문학사**

- 복수전공 · 자율주행 모빌리티 융합전공 (SPC: 인지 판단 제어 코스)
- 추가 이수 과정 · 인공지능/빅데이터 창의 융·복합 트랙

## 경진대회 수상

**제1회 생성형 AI 기술 학습법 경진대회 동상**  
2024년 10월 30일 · 동서울대학교 · GAN을 활용한 스타일 전이로 개인 수상. [대학 공식 결과](https://ctl.du.ac.kr/ko/community/review/view/196)

<a href="../assets/generative-ai-learning-bronze-2024.webp"><img src="../assets/generative-ai-learning-bronze-2024.webp" alt="2024년 생성형 AI 기술 학습법 경진대회 공식 결과표의 GAN 스타일 전이 개인 동상 기록" width="360"></a>

**커넥티드 모빌리티 자율주행 경진대회 특별상**  
2023년 12월 1일 · 동서울대학교 로버팀 · 팀 상금 20만 원.

![시상식에서 ‘특별상 · 위고로보틱스상’ 표지판을 든 로버팀](../assets/connected-mobility-special-award.webp)

**동서울대학교 자율주행 경진대회 금상**  
2022년 11월 24일 · 신산업분야 특화 선도전문대학 지원사업.

<a href="../assets/autonomous-driving-gold-2022.webp"><img src="../assets/autonomous-driving-gold-2022.webp" alt="2022년 동서울대학교 자율주행 경진대회 금상 시상식" width="480"></a>

## 연구 글

[출판 논문 전체 목록과 저자 순서](https://github.com/junwoomin/junwoomin/blob/main/docs/publications.md)

IEEE ICCE 발표 9건 중 전우민이 BEV 변환 연구를 포함해 6건을 직접 구두 발표했습니다(2025년 3건, 2024년 3건). 전체 발표 중 논문집 게재가 확인된 논문은 8편입니다. [ICCE 발표 목록과 논문집 게재 현황](https://github.com/junwoomin/junwoomin/blob/main/docs/publications.md#icce-presentations)

- **자율주행 자동차를 위한 종단간 학습 기술 중심의 기술 동향**: 제3저자(3/4), 2024년 11월, 제49권 제11호. [DOI](https://doi.org/10.7840/kics.2024.49.11.1614)
- **CARLA 시뮬레이터에서 자율주행을 위한 심층강화학습 성능 비교**: DDPG, SAC, TD3, PPO, TQC 비교 연구 원고.

[프로젝트 상세 및 이미지](projects.md)에서 전체 시각 자료를 볼 수 있습니다.

## 프로젝트별 저장소

| 프로젝트 | 저장소 |
| --- | --- |
| BEV 라벨 정합성 | [HBLR](https://github.com/junwoomin/HBLR) |
| 이웃 차량 BEV 특징 융합 | [FusionFormer](https://github.com/junwoomin/fusionformer) |
| Low Resource Simulation | [LRS](https://github.com/junwoomin/LRS) |
| Fleet occupancy mapping 및 멀티 에이전트 매핑 데모 | [CoReM](https://github.com/junwoomin/CoReM) |
| BEV 주차 | [BEV-Parking](https://github.com/junwoomin/BEV-Parking) |
| SDV UI 및 FMTC 라이다 4개 융합 데모 | [SDV](https://github.com/junwoomin/SDV) |
| BEVFormer·신호등 인지 및 현재 주행 정책 학습 | [AGILEQ-Training](https://github.com/SungjinDavidLee/AGILEQ-Training) |
| 주행 정책 평가 | [AGILEQ-Evaluation](https://github.com/SungjinDavidLee/AGILEQ-Evaluation) |
| Tenstorrent 가속기 작업 | [P100a project](https://github.com/junwoomin/tenstorrent_p100a_project) |
