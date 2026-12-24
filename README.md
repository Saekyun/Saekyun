# 송하균 (Hakyun Song)

카메라 영상이 나빠지는 조건에서도 결과를 믿을 수 있게 만드는 비전 AI 엔지니어를 목표로 합니다.
고려대학교 세종캠퍼스 미래모빌리티학과 4학년, 2027년 2월 졸업 예정입니다.

## 대표 프로젝트

### [카메라 보호 커버 균열과 영상 복원](https://github.com/Saekyun/camera-crack-restoration)

카메라 커버에 균열이 생기면 객체 탐지가 얼마나 떨어지는지, 탐지 모델은 고정한 채 영상 복원만으로 얼마나 되찾는지 확인했습니다. High 단계 합성 균열에서 놓친 객체가 632개에서 421개로 줄었습니다(원본 영상 415개). 실제 파손 카메라 검증은 아직 하지 않았습니다.
KRoC 2027 논문 제출(심사 중), 교내 캡스톤디자인 경진대회 발표 우수상

### [Jetson Orin Nano 배포](https://github.com/Saekyun/jetson-crack-restoration)

같은 모델을 Jetson으로 옮겨 정확도와 속도를 쟀습니다. YOLOv8s 추론은 TensorRT FP16으로 21.2 ms에서 6.3 ms가 됐습니다. 복원까지 합치면 한 장에 223.4 ms이고, 그중 약 90%가 복원입니다.

### [ROS2 자율주행 배송 로봇 시뮬레이터](https://github.com/Saekyun/ros2-autonomous-delivery-robot)

Gazebo에서 지도 작성, 위치 추정, Nav2 주행, 배송 시나리오를 구성한 개인 프로젝트입니다. 배송지 3곳 연속 배송에서 12구간 중 11구간에 성공했습니다. 시뮬레이션에서만 진행했습니다.

그 밖에 [진단키트 사진 판독 AI](https://github.com/Saekyun/lfa-kit-reader)를 만들었습니다. 결과 창 전처리 코드와 연구 정리를 볼 수 있습니다.

## 기술

| 분야 | 사용한 것 |
|---|---|
| 언어 | Python, C++(기초) |
| 비전 AI | PyTorch, OpenCV, YOLOv5·v8, NAFNet, EfficientNet |
| 엣지 | Jetson Orin Nano, TensorRT |
| 로봇 | ROS 2 Jazzy, Nav2, Gazebo |

자격: 정보처리기사(2026)
