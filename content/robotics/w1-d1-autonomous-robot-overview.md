---
title: "1주차 · 1일차 · 자율로봇 개요와 실습 환경 구축"
date: 2026-11-23
description: "자율로봇의 구조(센싱→인지→위치추정→계획→제어)를 Python 실습으로 익히고, Ubuntu 24.04에 Isaac Sim 5.1·ROS 2 Jazzy·Nav2 환경을 구축해 창고 Nav2 데모까지 확인했다."
tags:
  - "ROS-2"
  - "기초"
notion_id: 43747b7c-c0d4-81c1-9d09-ecd4ef6980c2
---

> 1일차 · A Beginner's Guide to Autonomous Robots · An Introduction to AI-Based Robot Development With Isaac ROS (S-OV-34)

30일 과정의 오리엔테이션을 듣고 Ubuntu 24.04에 실습 환경(Isaac Sim 5.1, ROS 2 Jazzy, Nav2, Python venv)을 구축했다. 자율로봇이 센싱 → 인지 → 위치추정·지도 → 계획 → 제어를 반복한다는 큰 그림을 배우고, 차동구동·PID·A* 세 가지를 Python으로 직접 돌려 봤다. 마지막으로 Isaac Sim 창고 장면을 띄우고 ROS 2 토픽과 Nav2 주행 데모로 "시뮬레이터가 실제 로봇처럼 ROS 2로 말한다"는 것을 확인했다.

### 학습 목표

- 자율로봇의 구성요소와 종류를 알고, Embodied AI의 기본 원리를 설명할 수 있다 (S-OV-35)
- NVIDIA Isaac의 목적, Isaac ROS와 구성요소를 설명한다 (S-OV-34)
- ROS 생태계(패키지·도구·운영 구조)를 알고, Isaac 안에서 ROS 2와 NITROS의 역할을 이해한다
- 개발자 자료를 찾아 쓴다

### 과정 개요 (오리엔테이션)

- 기간: 2026-11-23 ~ 2027-01-05, 하루 8시간, 총 30 훈련일 (12/25 · 1/1 휴일)
- 흐름: 시뮬레이터에 넣고(DLI 1) → 검증하고(DLI 2) → 학습시키고(DLI 3) → ROS 2로 가속하고(DLI 4) → 디지털트윈으로 묶고(DLI 5·6) → 종합·인증(DLI 7·8)
- 평가: 데일리 퀴즈, 모듈별 통합 미션(4·8·12·16·19·23일차), NVIDIA DLI 수료증(IL 워크숍), OpenUSD 자격시험(NCP-OUSD, 12월 말~1월 초)

| 일차 | 공식 과정 | 하는 일 |
| --- | --- | --- |
| 1 | A Beginner's Guide to Autonomous Robots · Intro to Isaac ROS | 자율로봇 전체 그림, 실습 환경 점검 |
| 2 | Simulating Your First Robot in Isaac Sim | 2륜 로봇을 직접 조립하고 움직이기 |
| 3 | Ingesting Robot Assets | URDF · 3D 모델을 Isaac Sim 에셋으로 |
| 4 | (통합 실습) | 로봇 + 물체 + 카메라 씬 조립 미션 |

**실습 규칙:** 강의에서 설치한 pip·apt·드라이버 버전은 임의로 올리거나 지우지 않는다. Isaac Sim은 한 번에 하나만 띄운다(VRAM 부족). 내 작업은 `~/nvidia_dli/work/`, 강사 배포 파일은 `~/nvidia_dli/dayNN/labs/`.

### 핵심 개념

#### 자율로봇과 Embodied AI

- **자율로봇**: 사람이 하나하나 조종하지 않아도 스스로 느끼고(Sense), 판단하고(Plan), 움직이는(Act) 로봇. 원격 조종 → 반자율(목표만 줌) → 자율로 갈수록 로봇의 몫이 커진다.
- **Embodied AI**: 센서·모터라는 몸으로 물리 세계와 주고받으며 배우고 행동하는 AI. 챗봇과 달리 실시간으로 답해야 하고, 틀린 답이 곧 충돌·파손이라 시뮬레이터에서 먼저 시험한다.
- **HRI**: 사람 옆에서 일하는 로봇은 안전(속도·힘 제한, 사람 감지 시 감속·정지), 의도 전달(조명·화면·소리), 지시 이해(말·몸짓, 최근엔 언어 모델)가 필요하다.
- **로봇 통합**: 하드웨어·소프트웨어·환경을 한 시스템으로 맞추는 일. 흔한 문제는 센서 시간 동기화, 좌표계(TF) 불일치, 통신 지연이다. 상자(모듈) 사이 통신은 보통 ROS 2가 맡는다.

#### 자율화 기술 5단계

| 단계 | 하는 일 | 1일차에서 기억할 점 |
| --- | --- | --- |
| 센싱 | 카메라·라이다·IMU·휠 엔코더로 측정 | 센서 하나로는 부족해 서로 약점을 메운다(센서 융합). Nova Carter는 스테레오 카메라 여러 대·3D 라이다·IMU·엔코더를 가진다 |
| 인지 | 센서값의 의미 파악 | 검출(종류+상자), 분할(픽셀별), 깊이·3D 점구름, 6D 자세 추정. 대부분 딥러닝, 학습 데이터는 시뮬레이터로 만들 수 있다 |
| 위치추정·지도 | 나는 어디에 있나 | 바퀴 회전량만 쓰는 오도메트리는 오차가 쌓인다 → 지도와 맞춰 보정. 지도 없이 지도와 위치를 같이 만드는 것이 SLAM |
| 경로계획 | 목표까지 길 찾기 | 전역 계획(A*·Dijkstra) + 지역 계획(새 장애물 회피). 로봇팔은 관절 공간 궤적을 계획(MoveIt·cuMotion) |
| 제어 | 매 순간 모터에 "얼마나 세게" | 가장 많이 쓰는 건 PID. 학습 기반 제어(강화학습)는 DLI 3 |

![](../attachments/notion/43747b7cc0d481128406f809a5c81a29.png)

그림 — 자율로봇이 매 순간 도는 고리

> **읽는 법:** 위 줄 다섯 상자가 자율화 5단계이고, 제어의 결과로 실제 세계가 바뀌면 다시 센싱으로 돌아간다. 위 메모 두 개는 단계마다 도는 속도와 ROS 2에서의 모습이다.
> **알 수 있는 것:** 위 표의 다섯 단계는 한 번 지나가는 줄이 아니라 계속 도는 고리다. 단계마다 도는 속도가 달라서, 느린 인지가 빠른 제어를 막지 않게 따로 돌린다.

![](../attachments/notion/43747b7cc0d48199a266f841afb2b879.png)

그림 — 센서마다 잘하는 것과 약한 것

> **읽는 법:** 카드 하나가 센서 하나다. 위 칸은 잘하는 것, 아래 칸은 약한 것.
> **알 수 있는 것:** 한 센서의 약점(카메라는 거리를 모름)을 다른 센서의 강점(라이다는 거리가 정확함)이 메운다. 그래서 로봇에는 여러 센서를 함께 단다(센서 융합). 엔코더의 '미끄러지면 틀림'은 실습 ①에서 직접 확인한다.

#### 최근 흐름: 파운데이션 모델 · Physical AI · Cosmos

- **파운데이션 모델**: 많은 데이터로 크게 한 번 학습하고 여러 과제에 조금만 고쳐(파인튜닝) 쓰는 모델. 로봇에서는 보고(Vision)·이해하고(Language)·움직이는(Action) 모델로 넓어지는 중. 그래도 PID·A* 같은 고전 방법은 로봇 안쪽에서 계속 돈다.
- **왜 시뮬레이션인가**: 로봇이 배울 물리 세계 데이터는 인터넷 글처럼 많지 않고, 실물로 모으면 느리고 비싸고 위험하다 → 시뮬레이터에서 정답(라벨)이 붙은 데이터를 대량으로 만든다.

![](../attachments/notion/43747b7cc0d481d6b641ef737f96baf1.png)

그림 — Physical AI 개발 흐름

> **읽는 법:** 왼쪽에서 오른쪽으로 시뮬레이션 → 합성 데이터 → 학습 → 검증 → 배포. 아래 점선은 실제 로봇에서 얻은 데이터로 시뮬레이터를 다시 고치는 길이다.
> **알 수 있는 것:** 이 과정의 30일이 이 다섯 칸을 차례로 다룬다. 한 번 가고 끝나는 줄이 아니라, 배포에서 얻은 데이터로 시뮬레이터를 고치는 고리다.

- **Cosmos (월드 파운데이션 모델)**: "이렇게 하면 다음에 어떻게 될까"를 영상으로 예측·생성. Transfer(시뮬 영상을 실사처럼 바꿔 데이터 다양화), Predict(실행 전 결과 상상), Reason(물리 상식으로 판단).
- **Mobility 모델**: 이동로봇의 "보고 → 갈 길 정하기"를 학습된 모델 하나로(X-Mobility, COMPASS). 이 과정에서는 개념만, 실습은 Nav2 + Isaac ROS.
- **LLM·VLM·RAG·VLA**: LLM은 말을 이해해 작업을 단계로 나누고, VLM은 영상까지 이해, RAG는 현장 정보(매뉴얼·지도)를 찾아 붙이고, VLA는 영상+말에서 관절 명령까지 바로 낸다(GR00T N 계열).

#### NVIDIA Isaac · ROS · Isaac ROS · NITROS

- **NVIDIA Isaac**: CUDA 가속 라이브러리·프레임워크·AI 모델 묶음. Three Computer Solution에서 이 과정 실습 PC(RTX)는 ②번(시뮬레이션) 자리이고, ①은 클라우드 API로 일부 체험(18·24일차), ③ Jetson은 PC 두 대로 흉내 낸다(7일차 HIL).
- **ROS**: 운영체제가 아니라 로봇 앱용 미들웨어. 생태계에 MoveIt(로봇팔), Nav2(이동로봇)가 있다. 이 과정은 ROS 2 Jazzy.
- **Isaac ROS**: ROS 2 위에 얹는 CUDA 가속 패키지와 AI 모델. 기존 ROS 2 앱에 그대로 넣을 수 있고, 참조 워크플로로 Isaac Manipulator(로봇팔)·Isaac Perceptor(이동로봇)가 있다. 이 과정은 Isaac ROS 4.0(Jazzy). 5.0은 Lyrical 전용이라 쓰지 않는다.
- **NITROS**: GPU 처리 데이터를 노드 사이에서 CPU로 복사하지 않고 넘긴다. ROS 2 Humble에서 들어온 Type adaptation(가속기 형식으로 주고받기)과 Type negotiation(노드들이 지원 형식을 알리고 최적 형식 선택)을 쓴다. RViz처럼 NITROS를 모르는 노드가 구독하면 일반 ROS 메시지로 자동 변환한다.

| 관련 기술 | 내용 |
| --- | --- |
| CUDA with NITROS | 내 노드에서 GPU 버퍼를 주고받기 |
| NITROS Bridge | 프로세스 사이 전달(CUDA IPC). 처음엔 ROS 1 사용자용 |
| PyNITROS | Python 노드의 PyTorch 버퍼를 복사 없이 C++ 노드로 |

### 실습 / 코드

#### 1. Ubuntu 24.04 기본 세팅

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** Isaac Sim·ROS 2 Jazzy·Isaac ROS 4.0이 모두 Ubuntu 24.04를 기준으로 만들어져 있어, 30일 실습 전체의 바닥이 되는 OS를 맞춘다.
> - **실제로는:** 로봇 소프트웨어 개발은 대부분 Linux에서 한다. 실제 로봇 컴퓨터(Jetson 등)도 Ubuntu 계열이라 여기서 익힌 터미널·apt 습관이 그대로 쓰인다. (보충)
> - **확인한 것:** 한글 입력·터미널·편집기까지 매일 쓸 작업 환경이 갖춰졌다.

- 배포받은 부팅 USB로 Windows와 멀티부팅 설치. PC 이름·사용자 이름은 공백 없는 짧은 영문
- 그래픽 드라이버 업데이트, Terminator 설치(Infinite Scrollback 켜기), 한글 입력(Korean (Hangul), 한/영 키 등록, Shift+Space 삭제)
- Chrome(.deb), VSCode(.deb + Python 확장) 설치. 파일·폴더 이름은 반드시 영문
- `sudo apt update` / `sudo apt upgrade`는 매일 아침

#### 2. 강의 환경 설정

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 시뮬레이터(Isaac Sim), 로봇 미들웨어(ROS 2), 이동 소프트웨어(Nav2), 일반 Python 도구(venv)를 섞이지 않게 따로 깔아 두는 단계다. 폴더 구조와 '어느 터미널에서 무엇을 source하나'를 처음에 정해 두면 이후 30일 동안 환경 문제를 줄인다.
> - **실제로는:** 팀 개발에서도 드라이버·ROS 배포판·Python 버전을 고정하고 문서화하는 것이 첫 작업이다. 버전이 하나만 어긋나도 재현이 안 되기 때문이다. (보충)
> - **확인한 것:** 최종 확인 목록(드라이버 580 이상, talker/listener, Isaac Sim 격자, 워크스페이스 빌드)을 통과하면 이후 실습이 막힐 원인이 환경이 아니라는 것을 보장할 수 있다.

작업 폴더 구조:

```
~/nvidia_dli/
├── downloads/                받은 zip 보관
├── venv/                     Python 가상환경
├── isaacsim/                 Isaac Sim 5.1
├── IsaacSim-ros_workspaces/  ROS 2 예제 워크스페이스 (1·4·14일차)
├── day01/labs/               강사 배포 실습 파일 (일차마다 dayNN/labs)
├── carter/                   3일차 로봇 URDF
├── LOUSD_RBP/                4일차 강의 자산
├── LOUSD_RBP_example/        4일차 예제 스크립트
└── work/                     내 결과물 (API 키 포함)
```

기본 도구와 드라이버 확인:

```bash
sudo apt update
sudo apt install -y git curl wget unzip python3-venv python3-pip python3-tk build-essential
nvidia-smi   # Driver Version 580 이상이면 통과
# 낮으면 강사와 함께: sudo apt install -y nvidia-driver-580-open  (RTX 50 시리즈는 -open 필수) 후 재부팅
```

Python 가상환경 (Isaac Sim·ROS 2 터미널에서는 켜지 않는다):

```bash
cd ~/nvidia_dli
python3 -m venv venv
source venv/bin/activate          # 프롬프트 앞에 (venv)
pip install numpy matplotlib pillow
deactivate
```

Isaac Sim 5.1 설치 (zip 약 8.8 GB, 풀면 약 17 GB):

```bash
mkdir -p ~/nvidia_dli/isaacsim
unzip -q ~/nvidia_dli/downloads/isaac-sim-standalone-5.1.0-linux-x86_64.zip -d ~/nvidia_dli/isaacsim
cat ~/nvidia_dli/isaacsim/VERSION      # 5.1.0 으로 시작하면 OK
cd ~/nvidia_dli/isaacsim
./post_install.sh                      # 예제 링크·바탕화면 아이콘
./isaac-sim.compatibility_check.sh     # PASSED 확인 (약 3분)
./isaac-sim.sh                         # 첫 실행은 셰이더 캐시로 4~5분
```

ROS 2 Jazzy · Nav2 설치:

```bash
sudo apt install -y software-properties-common curl
sudo add-apt-repository -y universe
# ros2-apt-source .deb 로 ROS 2 저장소 등록 (강의자료 명령 그대로)
sudo apt update
sudo apt install -y ros-jazzy-desktop ros-dev-tools ros-jazzy-navigation2 ros-jazzy-nav2-bringup
sudo rosdep init && rosdep update
echo 'export ROS_DOMAIN_ID=<개인번호>' >> ~/.bashrc   # 강의장에서 옆 PC 메시지와 섞이지 않게
```

- `source /opt/ros/jazzy/setup.bash`는 `.bashrc`에 넣지 않고 ROS 2가 필요한 터미널에서만 한다. Isaac Sim은 내장 ROS 2 라이브러리를 쓰는데, 시스템 ROS 2가 섞이면 안 되는 경우(4일차 4-3)가 있기 때문.
- 동작 확인: 한 터미널에서 `ros2 run demo_nodes_cpp talker`, 다른 터미널에서 `ros2 run demo_nodes_py listener` → `I heard: [Hello World: N]`

ROS 2 예제 워크스페이스:

```bash
cd ~/nvidia_dli
git clone -b IsaacSim-5.1.0 --depth 1 https://github.com/isaac-sim/IsaacSim-ros_workspaces.git
cd ~/nvidia_dli/IsaacSim-ros_workspaces/jazzy_ws
source /opt/ros/jazzy/setup.bash
rosdep install -i --from-path src/navigation --rosdistro jazzy -y
colcon build --symlink-install --packages-select carter_navigation
```

- 전체를 `colcon build`하면 MoveIt 예제 의존성(topic_based_ros2_control)을 못 찾아 실패한다. 1일차엔 carter_navigation만, 14일차에 더 빌드.
- 3일차 `carter.zip`(URDF), 4일차 LOUSD_RBP 자산·예제, UR 패키지(`Universal_Robots_ROS2_Description`, jazzy 브랜치 → `ur_description` 빌드)도 미리 받아 둔다.

최종 확인 목록:

| 항목 | 명령 | 통과 기준 |
| --- | --- | --- |
| 작업 폴더 | `ls ~/nvidia_dli` | downloads · venv · isaacsim · IsaacSim-ros_workspaces · day01 · carter · LOUSD_RBP · LOUSD_RBP_example · work |
| 드라이버 | `nvidia-smi` | 580 이상 |
| venv | `python -c "import numpy, matplotlib"` | 오류 없음 |
| Isaac Sim | `~/nvidia_dli/isaacsim/isaac-sim.sh` | 뷰포트에 격자 |
| ROS 2 | talker / listener | I heard 출력 |
| 워크스페이스 | `ls .../jazzy_ws/install` | carter_navigation · ur_description |
| 디스크 | `df -h ~` | 여유 150 GB 이상 |

#### 3. Python 실습: 자율화 기술 맛보기

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 자율화 5단계 중 위치추정(①)·제어(②)·경로계획(③)을 시뮬레이터 없이 수십 줄 코드로 먼저 돌려 본다. 나중에 Nav2·Isaac Sim이 내부에서 하는 일을 '블랙박스'가 아니라 원리로 이해하기 위해서다.
> - **실제로는:** Nav2 안에는 A*류 전역 계획기, 장애물을 부풀린 Costmap, PID에 가까운 경로 추종 제어기, AMCL 위치추정이 그대로 들어 있다. 오늘 만든 장난감 코드가 실제 패키지의 축소판이다. (보충)
> - **확인한 것:** 엔코더만으로는 위치가 틀어지고(①), 제어 게인에 따라 빠르기와 넘침이 trade-off이며(②), 휴리스틱 하나로 탐색량이 1/3로 준다(③).

```bash
source ~/nvidia_dli/venv/bin/activate
cd ~/nvidia_dli/day01/labs
pip install koreanize_matplotlib setuptools packaging   # 그래프 한글 폰트
```

**실습 ① 차동구동 기구학과 오도메트리** (`python3 diff_drive.py`)

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 로봇에 '앞으로 0.5 m/s, 0.5 rad/s로 돌아'(`/cmd_vel`)를 주면 바퀴 속도로 어떻게 바뀌는지, 반대로 바퀴 회전으로 위치를 어떻게 추정하는지 익힌다.
> - **실제로는:** Isaac Sim의 Differential Controller 노드(2일차)와 실제 로봇의 모터 드라이버가 하는 계산이 이 식이다. 오도메트리는 `/odom` 토픽으로 나온다. (보충)
> - **확인한 것:** 미끄러짐 3 %·마모 1 %만으로 72초 뒤 약 1 m가 어긋난다 → 센서로 지도와 맞춰 고치는 위치추정이 왜 필요한지.

```python
v = r * (wR + wL) / 2        # 정기구학: 바퀴 → 로봇
w = r * (wR - wL) / L
wR = (v + w * L / 2) / r     # 역기구학: 로봇 → 바퀴
wL = (v - w * L / 2) / r
# r = 0.14 m (바퀴 반지름), L = 0.413 m (바퀴 간격) — Nova Carter 크기 가정
```

- 원(v=0.5, ω=0.5)을 그리려면 오른쪽 바퀴가 더 빨라야 한다(4.31 > 2.83 rad/s). 제자리 회전은 두 바퀴가 같은 크기·반대 방향.
- 3% 무작위 미끄러짐 + 오른쪽 바퀴 1% 마모를 넣으면, 엔코더 추정 경로는 늘 같은 사각형인데 실제 경로는 72초(사각형 3바퀴) 뒤 약 1 m 어긋난다 → 위치추정이 필요한 이유.

![](../attachments/notion/43747b7cc0d4817480aed99a4481df27.png)

그림 — 오도메트리가 틀어지는 모습 (같은 조건을 직접 시뮬레이션한 예)

> **읽는 법:** 왼쪽의 검은 점선은 엔코더가 믿는 경로(한 변 2 m 사각형), 색 선은 미끄러짐 3 %와 한쪽 바퀴 마모 1 %를 넣은 실제 경로 5번이다. 오른쪽은 시간에 따른 둘의 차이다.
> **알 수 있는 것:** 로봇은 같은 사각형을 돌았다고 믿지만 실제 경로는 조금씩 돌아가고, 오차는 1분 넘어 1 m 가까이까지 쌓인다. 라이다·카메라로 지도와 맞춰 고치는 위치추정이 필요한 이유다.

**실습 ② PID로 90° 제자리 회전** (`python3 pid.py`)

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 목표(90°)와 현재값의 차이로 모터 명령을 정하는 피드백 제어의 기본을, 게인을 바꿔 가며 몸으로 익힌다.
> - **실제로는:** 바퀴 속도, 로봇팔 관절, 드론 자세 등 로봇 안쪽 제어의 대부분이 PID다. 학습 기반 제어가 나와도 가장 아래층은 여전히 PID인 경우가 많다. (보충)
> - **확인한 것:** P는 빠르지만 넘치고, D는 미리 브레이크를 걸어 넘침을 줄이고, I는 마찰 같은 상시 오차를 없앤다. 출력 한계에서 적분을 멈추는 anti-windup도 필요하다.

```python
class PID:
    def __call__(self, error, dt=DT):
        deriv = 0.0 if self.prev is None else (error - self.prev) / dt
        self.prev = error
        u = self.kp * error + self.ki * (self.integral + error * dt) + self.kd * deriv
        if abs(u) < self.limit:   # 출력이 한계에 걸린 동안은 적분하지 않음 (anti-windup)
            self.integral += error * dt
        return float(np.clip(u, -self.limit, self.limit))
```

- 조건: 모터 시정수 0.25 s, 최대 2 rad/s.
- Kp=1: 넘치지 않지만 느림(2.9 s). Kp=6·20: 빨라지지만 오버슈트 약 10%.
- PD: 오버슈트 2.9%, 정착 1.3 s로 가장 빠름. D는 오차가 줄어드는 속도를 보고 미리 브레이크.
- 마찰 같은 상시 손실이 있으면 P만으로는 2.9° 오차가 남고, PI는 0.1°까지 줄인다.
- Go to Goal(전진 0.5 m/s, 방향만 P 제어): Kp 0.5는 목표 주변을 맴돌아 20초 안에 도착 못 함, 1.5·5.0은 6.3~6.4초에 도착.

![](../attachments/notion/43747b7cc0d481709fa8c65da400a5b9.png)

그림 — PID로 제자리 90° 돌기 (간단한 모터 모델로 직접 시뮬레이션한 예)

> **읽는 법:** 회색 점선이 목표 90°다. 왼쪽은 마찰이 없을 때 P 두 가지와 PD를, 오른쪽은 마찰이 있을 때 P와 PI를 견주었다.
> **알 수 있는 것:** P를 키우면 빨라지지만 넘친다. D를 더하면 미리 브레이크를 걸어 넘침이 줄고, 마찰처럼 계속 있는 방해가 있으면 P만으로는 오차가 남지만 I가 그것을 쌓아 없앤다.

**실습 ③ 창고 지도에서 경로계획** (`python3 astar.py`)

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 실제 Nav2가 쓰는 창고 지도로 '어디로 갈지'를 계산해 본다. 장애물을 로봇 반지름만큼 부풀려 로봇을 점으로 취급하는 요령도 함께 배운다.
> - **실제로는:** 실습 ④ RViz의 하늘색·분홍 띠(inflated costmap)가 바로 이 부풀림이고, Nav2의 전역 계획기(NavFn·Smac)가 Dijkstra/A* 계열이다. (보충)
> - **확인한 것:** 같은 최단 경로(29.2 m)를 A*는 Dijkstra의 1/3 칸만 보고 찾는다 → 큰 지도에서 실시간 계획이 가능한 이유.

- 지도: `maps/carter_warehouse_navigation.png` (1픽셀 = 5 cm, 480×776). 장애물을 로봇 반지름 0.35 m만큼 부풀려 로봇을 점으로 보고 계획(Nav2 Costmap과 같은 원리).
- 두 방법 모두 최단 경로 29.2 m를 찾는다. Dijkstra는 거의 지도 전체(20만 칸)를 보고, A*는 목표까지 직선거리를 더해 1/3(7만 칸)만 본다.

#### 4. 실습 환경 점검: Isaac Sim + ROS 2 + Nav2

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 설치한 세 가지(Isaac Sim, ROS 2, Nav2)가 서로 말이 통하는지 한 번에 확인한다. 시뮬레이터는 센서 토픽을 내보내고 `/cmd_vel`을 받으며, Nav2는 그 토픽만 보고 로봇을 움직인다.
> - **실제로는:** Nav2는 상대가 시뮬레이터인지 실제 Nova Carter인지 모른다. 같은 토픽 이름이면 같은 소프트웨어가 그대로 돈다 — 이것이 DLI 2의 SIL·HIL로 이어지는 출발점이다. (보충)
> - **확인한 것:** 13.1 m를 22초에 recovery 없이 도착했고, AMCL 파티클이 실습 ①의 드리프트를 실제로 고치는 모습을 봤다.

```bash
# 터미널 1: 창고 장면 열고 재생 (ROS 2를 Isaac Sim보다 먼저 source)
source /opt/ros/jazzy/setup.bash
~/nvidia_dli/isaacsim/python.sh ~/nvidia_dli/day01/labs/open_carter_warehouse.py
# "Stage loaded and simulation is playing." 확인

# 터미널 2: 토픽 확인
source /opt/ros/jazzy/setup.bash
ros2 topic list
ros2 topic hz /clock      # 약 39 Hz (시뮬 한 스텝마다 1번)

# 터미널 3: Nav2 (강사 시연)
source /opt/ros/jazzy/setup.bash
source ~/nvidia_dli/IsaacSim-ros_workspaces/jazzy_ws/install/setup.bash
ros2 launch carter_navigation carter_navigation.launch.py
# "Managed nodes are active" 2번 → RViz 뜸

# 목표를 터미널로 보내기
ros2 action send_goal /navigate_to_pose nav2_msgs/action/NavigateToPose \
  "{pose: {header: {frame_id: map}, pose: {position: {x: 6.0, y: -6.0}, orientation: {w: 1.0}}}}" --feedback
```

- Isaac Sim이 내보내는 토픽: 카메라(`/front_stereo_camera/...`), 3D 라이다(`/front_3d_lidar/lidar_points`), IMU, 오도메트리(`/chassis/odom`), `/tf`, `/clock`. 반대로 `/cmd_vel`은 Isaac Sim이 구독해서 로봇을 움직인다.
- RViz 색: 진한 보라 = 지도 장애물, 하늘색·분홍 띠 = 부풀린 코스트맵(실습 ③의 주황 영역), 빨간 호 = 라이다가 지금 보는 벽.
- 결과: (−6, −1) → (6, −6), 계획 경로 13.1 m를 22초에 도착, recovery 0회. 로봇 주변 화살표 무리는 AMCL 파티클 = 라이다와 지도를 맞춰 실습 ①의 드리프트를 고치는 위치추정.
- NVIDIA 개발자 계정으로 [build.nvidia.com](https://build.nvidia.com/)에서 API 키를 발급해 `~/nvidia_dli/work/nvidia_api_key.txt`에 저장(18일차 이미지 생성, 24일차 Cosmos에서 사용, 공유 금지).

### 환경 메모

- 강의 환경이 내 기준 환경과 같다: Ubuntu 24.04, Isaac Sim 5.1, Isaac Lab 2.3.2, ROS 2 Jazzy, Isaac ROS 4.0(Docker). 따로 바꿀 명령은 없다.
- 실습 장비 기준: RTX 5070 이상 + 드라이버 580 이상(RTX 50 시리즈는 `nvidia-driver-580-open`), RAM 32 GB 이상, SSD 여유 200 GB 이상.

### 이날 배운 것의 의미

- **큰 그림을 먼저 잡은 날:** 자율로봇은 센싱 → 인지 → 위치추정 → 계획 → 제어를 반복한다. 앞으로 30일 동안 배우는 기술(센서 시뮬레이션, SDG, 강화학습, Isaac ROS 가속 등)은 모두 이 5단계 중 어디에 꽂히는지로 정리할 수 있다.
- **원리와 도구를 연결:** Python 실습 세 개(오도메트리·PID·A*)가 Nav2 데모 안에서 그대로 돌고 있는 것을 확인했다. 이후 패키지를 쓸 때 '안에서 무슨 일이 일어나는지' 감을 갖고 쓸 수 있다.
- **'시뮬레이터가 로봇 역할을 한다'는 핵심 구조:** Isaac Sim이 ROS 2 토픽으로 센서를 내보내고 명령을 받는다. 그래서 같은 소프트웨어를 시뮬레이터에서 먼저 시험하고 실제 로봇으로 옮길 수 있다 — 과정 전체(SIL·HIL·Sim-to-Real)를 관통하는 생각이다.
- **환경을 고정하는 습관:** 버전·폴더·source 규칙을 첫날 정한 것 자체가 로봇 개발에서 가장 흔한 시간 낭비(환경 충돌)를 막는 방법이다. (보충)

---

이 글은 NVIDIA DLI · PinkLAB 수업에서 배운 내용을 내 말로 정리한 학습 기록이다. 그림은 모두 직접 그린 개념도이고, 수치는 수업에서 실행한 결과를 옮겨 적었다.
