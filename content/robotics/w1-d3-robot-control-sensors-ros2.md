---
title: "1주차 · 3일차 · 로봇 조종·센서 달기·ROS 2로 데이터 보내기"
date: 2026-11-25
description: "Articulation Root와 Differential Controller로 2일차 로봇을 키보드로 조종하고, 카메라·PhysX 2D 라이다를 달아 OmniGraph ROS 2 노드로 /scan_lidar·/rgb를 발행해 RViz2에서 확인했다."
tags:
  - "OmniGraph"
  - "센서"
  - "ROS-2"
  - "Isaac-Sim"
notion_id: 43747b7c-c0d4-8193-8941-d9b09fddfdd5
---

> 3일차 · Getting Started: Simulating Your First Robot in Isaac Sim (S-OV-27)

2일차에 만든 4륜 로봇에 Articulation Root를 달고 Differential Controller 그래프로 (v, ω) → 좌우 바퀴 속도를 만들어 키보드(WASD)로 조종했다. Fixed Joint로 몸체에 고정한 센서 자리에 RGB 카메라와 PhysX 2D 라이다를 달고, OmniGraph의 ROS 2 노드로 `/scan_lidar`·`/rgb` 토픽을 내보내 RViz2에서 확인했다. 이로써 S-OV-27(Simulating Your First Robot)을 끝냈다.

### 학습 목표

S-OV-27의 남은 목표(앞부분은 1주차 · 2일차 · Isaac Sim 화면·물리 기초와 4륜 로봇 만들기)

- OmniGraph로 조종한다
- RGB 카메라와 2D 라이다를 단다
- 센서 데이터를 ROS 2로 보내 RViz에서 본다

### 핵심 개념

#### Articulation Root

- 관절로 이어진 강체들을 "하나의 로봇"으로 묶어 물리 엔진이 한꺼번에 푼다. 관절이 덜 흔들리고, 제어기가 관절을 이름으로 찾을 수 있다.
- 제어기를 만들기 전에 먼저 붙인다: SimpleRobot 우클릭 > Add > Physics > Articulation Root.

#### Differential Controller 그래프

| 노드 | 하는 일 |
| --- | --- |
| On Playback Tick | 매 프레임 실행 신호 |
| Differential Controller | (v, ω) → 왼·오 바퀴 각속도 (1일차 역기구학) |
| Articulation Controller | 그 속도를 관절에 줌 |
| Make Array (ArrayNames) | 어느 관절인지 |
| W·A·S·D (Read Keyboard State) | 키가 눌렸는지 (True/False) |
| ToDouble · NegOne · Multiply · Add | W − S → 앞뒤, A − D → 좌우 |
| ScaleLinear (5) · ScaleAngular (6) | 키 하나가 주는 속도 5 m/s · 6 rad/s. 이 로봇에게 5 m/s는 빠름 |

![](../attachments/notion/43747b7cc0d481189a70c3adaf5a95e7.png)

그림 — 키보드 입력이 바퀴 속도가 되기까지

> **읽는 법:** 왼쪽 보라색 두 칸이 키보드 부분(키 상태 → 빼기·곱하기로 v, ω 만들기), 파란 두 칸이 제어 부분(v, ω → 왼·오 바퀴 각속도 → 관절에 적용), 주황 칸이 실제로 구동되는 뒷바퀴 2개다. 점선 상자는 나중에 키보드 대신 들어올 ROS 2 /cmd_vel.
> **알 수 있는 것:** (v, ω)가 어디서 오든(직접 입력·키보드·ROS 2) 파란 칸부터는 그대로다. 보라색 칸만 바꾸면 조종 방식이 바뀐다.

- Desired Linear/Angular Velocity를 직접 넣으면 그 속도로 움직인다. 각속도 +는 왼쪽으로 돌기.
- 바퀴가 덜컥거리는 느낌은 바퀴와 바닥이 같은 기본 물리 재질이라 미끄러지기 때문(NVIDIA 공식 튜토리얼도 같은 설명).

#### 센서 달기

- 센서는 Fixed Joint(움직임이 없는 관절)로 몸체에 고정한 Xform(Front_Sensor, Rigid Body) 아래에 둔다. 선택 순서는 바퀴 관절과 같이 Cube(Body 0) → Front_Sensor(Body 1).
- **PhysX 라이다는 물리 충돌 모양만 본다.** 보이는 모양만 있는 장애물은 선이 그냥 통과하고, Colliders를 주면 장애물에서 멈춘다.
- 라이다가 너무 낮으면 바퀴를 맞힌다(로봇 바로 옆에 동그랗게 점이 찍힘).
- 카메라는 '무엇이 있는지'는 보여 주지만 거리는 바로 알려 주지 않는다. 그래서 거리를 재는 라이다를 함께 단다.

![](../attachments/notion/43747b7cc0d48105b74fc938f83048f7.png)

그림 — 오늘까지 만든 SimpleRobot의 계층

> **읽는 법:** 왼쪽 나무가 로봇 안쪽이다. SimpleRobot(Articulation Root) 아래에 몸체·바퀴, 그리고 Fixed Joint로 몸체에 묶인 Front_Sensor가 있고, 그 아래에 Sensor_Mount → Robot_Camera와 Lidar가 있다. 오른쪽 회색 칸은 로봇 밖에 두는 것들(바닥·장애물·그래프).
> **알 수 있는 것:** 어느 부모 아래 두느냐가 '함께 움직이느냐'를 정한다. 센서는 로봇 안에, 그래프는 로봇 밖에 둔다.

#### ROS 2로 데이터 보내기

오늘 필요한 ROS 2 용어는 네 개다.

| 용어 | 뜻 | 오늘의 예 |
| --- | --- | --- |
| 노드 | 한 가지 일을 하는 프로그램 | Isaac Sim, RViz2 |
| 토픽 | 이름 붙은 메시지 통로 | `/scan_lidar`, `/rgb` |
| 메시지 | 토픽에 흐르는 데이터 형식 | `sensor_msgs/LaserScan`, `Image` |
| frame_id | 데이터가 어느 좌표계 기준인지 | `sim_lidar`, `sim_camera` |

- Isaac Sim은 ROS 2 Bridge 익스텐션(`isaacsim.ros2.bridge`, 5.1은 기본 ENABLED)으로 ROS 2 노드 역할을 한다. OmniGraph에 ROS 2 노드를 넣으면 토픽이 나간다.
- 토픽에는 시뮬레이션 시간(Isaac Read Simulation Time)을 Time Stamp로 넣는다.
- RViz2의 Fixed Frame은 메시지의 frame_id(`sim_lidar`)와 같아야 점이 보인다. Fixed Frame이 로봇에 붙어 있으므로 RViz에서는 로봇이 가만히 있고 주변이 움직이는 것처럼 보인다. 지도 기준 좌표는 TF와 함께 5일차.
- 강의장에서는 `ROS_DOMAIN_ID`를 좌석별로 나눠 다른 PC 토픽과 섞이지 않게 한다. Isaac Sim 터미널과 RViz 터미널의 값이 같아야 한다.

### 실습 / 코드

#### 1. Differential Controller로 조종

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 2일차에는 바퀴 속도를 손으로 넣었다. 오늘은 '앞으로 v, 회전 ω'라는 로봇 수준 명령을 바퀴 속도로 바꾸는 제어기를 달아, 로봇을 프로그램(키보드)으로 움직인다.
> - **실제로는:** Nav2나 텔레옵 노드가 보내는 `/cmd_vel`(v, ω)을 바퀴로 바꾸는 것이 바로 이 구조다. 키보드 자리에 ROS 2 구독 노드를 넣으면 외부 소프트웨어가 로봇을 모는 구조가 된다(5일차). (보충)
> - **확인한 것:** 도구가 만든 그래프도 그대로 믿으면 안 된다 — 5.1에서는 관절 칸을 바꿔 넣어야 회전 방향이 맞았다. 명령값과 실제 이동을 비교하는 습관이 이런 버그를 잡는다.

Tools > Robotics > OmniGraph Controllers > Differential Controller 창에 넣는 값:

| 칸 | 값 |
| --- | --- |
| graph path | /Graphs/differential_controller (기본값) |
| Robot Prim | /World/SimpleRobot |
| wheel radius | 0.375 (지름 0.75의 절반) |
| distance between wheels | 1.5 (좌우 바퀴 y = ±0.75) |
| Right Joint Name | **Rear_Left_Joint** (5.1 주의: 서로 바꿔 넣음) |
| Left Joint Name | **Rear_Right_Joint** |
| Use Keyboard Control (WASD) | 처음엔 끔, 키보드 단계에서 켬 |

1. OK → Stage의 Graphs > differential_controller 우클릭 > Open Graph로 노드 확인.
1. DifferentialController 노드 선택 → Desired Linear Velocity 1 → Play 3초.
1. Desired Angular Velocity 1 → Play 3초(왼쪽으로 도는지 확인).
1. 키보드: 그래프 삭제 → 같은 값 + Use Keyboard Control 체크로 다시 생성 → ScaleLinear Value를 1.5로 → Play 후 뷰포트를 한 번 클릭하고 WASD.

| 실험 | 결과 | 해석 |
| --- | --- | --- |
| v = 1 m/s, 3초 | 2.78 m 전진 | 계산 3 m |
| ω = +1 rad/s, 3초 | 왼쪽 13.2° | 4륜 스키드라 적게 돈다 |
| 관절 칸을 이름대로 넣고 ω = +1, 3초 | −10.7° (오른쪽) | 좌우가 뒤바뀜, 틀림 |
| 키보드 W 2초 (ScaleLinear 1.5) | 2.63 m 전진 | 1.5 × 2 = 3 m, 출발 가속만큼 덜 감 |
| 키보드 A 1.5초 | 왼쪽 32.8° | 관절 칸을 바꿔 넣어 방향이 맞음 |

![](../attachments/notion/43747b7cc0d481d78a7eeca51f1fbdfa.png)

그림 — 명령값과 측정값 비교

> **읽는 법:** 왼쪽은 1 m/s로 3초 직진했을 때 계산(회색)과 실제(파랑) 거리. 오른쪽은 왼쪽으로 돌라는 같은 명령(ω = +1 rad/s, 3초)을 관절 칸을 이름대로 넣었을 때(빨강)와 바꿔 넣었을 때(초록) 실제 회전 각도다. 위쪽(+)이 왼쪽 회전.
> **알 수 있는 것:** 직진은 출발 가속과 미끄러짐 때문에 계산보다 조금 덜 간다. 회전은 부호 자체가 반대로 나왔다 — 크기 차이는 물리 때문이지만, 부호가 틀리면 설정이 틀린 것이다.

#### 2. 센서 달기

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 자율화 5단계의 첫 단계인 '센싱'을 시뮬레이터 로봇에 붙인다. 센서를 몸체에 고정하는 방법(Fixed Joint)과 카메라·라이다가 무엇을 '보는'지를 배운다.
> - **실제로는:** 실제 로봇에서도 센서 장착 위치·각도가 틀리면 로봇 자기 몸(바퀴)을 장애물로 인식하는 문제가 생긴다. 시뮬레이터에서 장착 위치를 미리 정해 보는 것도 설계 작업이다. (보충)
> - **확인한 것:** PhysX 라이다는 충돌 모양만 본다 → 장면의 물체에 Collider가 없으면 센서 시뮬레이션 결과도 틀린다. 시뮬레이터의 센서 데이터는 장면을 얼마나 제대로 만들었느냐에 달려 있다.

1. SimpleRobot 우클릭 > Create > Xform → 이름 Front_Sensor, Translate (0.9, 0, 0.3)(몸체 위 앞쪽 끝) → Add > Physics > Rigid Body.
1. Cube 클릭 → Ctrl + Front_Sensor → Create > Physics > Joint > Fixed Joint (Body 0 = Cube, Body 1 = Front_Sensor 확인).
1. Front_Sensor 우클릭 > Create > Mesh > Cube → 이름 Sensor_Mount, Scale (0.1, 0.1, 0.1), **Colliders Preset만**.
1. Sensor_Mount 우클릭 > Create > Camera → 이름 Robot_Camera, Translate (0.5, 0, 0)(실제 5 cm, 큐브 앞면), Orient **(90, −90, 0)** → 로봇 앞(+X)을 본다.
1. World 바로 아래에 장애물 4개(Cube·Cone·Cylinder·Cube)를 로봇 앞(+X) 1~5 m에 놓기.
1. Perspective > Cameras > Robot_Camera로 로봇 시점 확인. Window > Viewports > Viewport 2로 두 화면(장면 전체 + 로봇 시점) 보기.
1. Front_Sensor 선택 → Create > Sensors > PhysX Lidar > Rotating → Lidar Translate Z = 0.1.
1. Lidar의 Raw USD Properties에서 `draw` 검색 → drawLines(·drawPoints) 체크 → Play: 선이 장애물을 통과.
1. 장애물 4개에 Rigid Body with Colliders Preset(또는 Colliders Preset만) → Play: 빨간 선이 상자·원뿔·원기둥 표면에서 멈춤.

#### 3. ROS 2로 데이터 보내기

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 시뮬레이터 안의 센서 값을 표준 ROS 2 메시지(`LaserScan`, `Image`)로 내보낸다. 이때부터 Isaac Sim 밖의 어떤 ROS 2 도구(RViz, 내가 짠 노드, Nav2)도 이 데이터를 쓸 수 있다.
> - **실제로는:** 실제 라이다·카메라 드라이버도 같은 형식의 토픽을 낸다. 그래서 데이터를 받는 쪽 소프트웨어는 시뮬레이터와 실제 로봇을 구분하지 않는다. Time Stamp·frame_id는 여러 센서를 시간·좌표로 맞추는 데 꼭 필요하다. (보충)
> - **확인한 것:** `/scan_lidar` 약 22~26 Hz, `/rgb` 640×480이 나가고, RViz의 Fixed Frame을 frame_id와 맞춰야 보인다. 지도 기준으로 보려면 TF가 더 필요하다는 것도 드러났다.

```bash
# 터미널 1: ROS 2를 source한 뒤 Isaac Sim 실행
source /opt/ros/jazzy/setup.bash
ros2 topic list                 # /parameter_events · /rosout 이 나오면 준비 완료
~/nvidia_dli/isaacsim/isaac-sim.sh
# File > Open Recent 로 simple_robot.usd 열기
echo $ROS_DOMAIN_ID             # 내 좌석번호 확인 (모든 터미널 동일)
```

![](../attachments/notion/43747b7cc0d48124ba3cf1b976fa370e.png)

그림 — 센서 데이터가 RViz2까지 가는 길

> **읽는 법:** 윗줄이 라이다(라이다 → 읽기 노드 → LaserScan 발행 노드 → DDS → RViz2), 아랫줄이 카메라(카메라 → Render Product → Camera Helper)다. 보라색 칸이 발행 노드에 시뮬레이션 시각을 넣는다.
> **알 수 있는 것:** 읽기(Read) → 보내기(Publish)의 두 단계다. 시뮬레이터 내부 데이터를 표준 메시지로 바꾸는 순간 Isaac Sim 밖 어떤 ROS 2 프로그램도 쓸 수 있다.

**라이다 → LaserScan (Action Graph** `ROS2_LidarStream`**)**: World 우클릭 > Create > Visual Scripting > Action Graph

| 노드 | 연결 / 설정 |
| --- | --- |
| On Playback Tick | Tick → Read Lidar Beams의 Exec In |
| Isaac Read Lidar Beams | Exec Out → Publish Laser Scan의 Exec In. Lidar Prim = World/SimpleRobot/Front_Sensor/Lidar. 출력(Azimuth Range·Depth Range·Horizontal Fov·Horizontal Resolution·Intensities Data·Linear Depth Data·Num Cols·Num Rows·Rotation Rate)을 같은 이름 입력에 |
| Isaac Read Simulation Time | Simulation Time → Publish Laser Scan의 Time Stamp |
| ROS2 Publish Laser Scan | Topic Name = `scan_lidar`, Frame Id = `sim_lidar`(기본값) |

**카메라 → Image (Action Graph** `ROS2_Camera`**)**

| 노드 | 연결 / 설정 |
| --- | --- |
| On Playback Tick | Tick → Create Render Product의 Exec In |
| Isaac Create Render Product | Camera Prim = Robot_Camera. Exec Out → Camera Helper Exec In, Render Product Path → Render Product Path |
| ROS2 Camera Helper | Type = rgb, Frame Id = `sim_camera`, Topic Name = `rgb` |

```bash
# 터미널 2: 확인 (Isaac Sim에서 Play 중이어야 함)
source /opt/ros/jazzy/setup.bash
ros2 topic list | grep -E 'scan_lidar|rgb'
ros2 topic hz /scan_lidar        # 약 22~26 Hz
ros2 topic echo /scan_lidar --once
rviz2
```

- `/scan_lidar`: frame_id sim_lidar, 360°(−π ~ π)를 0.4° 간격, 0.4 ~ 100 m. `/rgb`: 640 × 480 rgb8, 헤더에 frame_id sim_camera와 시뮬레이션 시각.
- 그래프에 넣은 값(토픽 이름·frame_id·시각)이 메시지에 그대로 들어 있다. RViz로 보기 전에 터미널에서 이것부터 확인하면 문제를 빨리 좁힐 수 있다.
- RViz2: Fixed Frame에 `sim_lidar` 직접 입력 → Add > By topic > /scan_lidar > LaserScan(Size 0.05 m 정도) → Add > By topic > /rgb > Image.
- RViz2에서 상자는 짧은 선 두 개, 원기둥은 작은 호로 찍힌다. 라이다는 물체의 앞면만 본다. (보충)
- Global Status가 빨간 것은 TF가 아직 없어서다. 오늘은 무시.

### 환경 메모

공식 본문(Isaac Sim 4.5, Ubuntu 22.04 · Humble)과 강의(5.1, 24.04 · Jazzy)에서 다르게 한 것:

| 단계 | 공식 본문 (4.5) | 5.1 |
| --- | --- | --- |
| 차동 제어기 관절 칸 | Right = Rear_Right, Left = Rear_Left | 서로 바꿔 넣기 (아니면 회전 반대) |
| Sensor_Mount | Rigid Body with Colliders | Colliders Preset만 (중첩 강체 오류) |
| Robot_Camera 회전 | Y = −90 | Orient (90, −90, 0) |
| Action Graph 창 | Window > Visual Scripting > Action Graph | Window > Graph Editors > Action Graph (또는 Stage에서 바로 생성) |
| ROS 2 | Humble | Jazzy (명령의 humble을 jazzy로) |

### 이날 배운 것의 의미

- **시뮬레이터 로봇이 '로봇다워진' 날:** 어제까지는 움직이는 물체였다면, 오늘 제어 입력(v, ω)과 센서 출력(라이다·카메라)을 갖춰 '명령을 받고 세상을 보는' 로봇이 되었다.
- **ROS 2가 시뮬레이터와 바깥 세상을 잇는다:** OmniGraph의 ROS 2 노드로 센서 데이터를 표준 토픽으로 내보내면, RViz·Nav2·내 노드 등 ROS 2 생태계 전체를 그대로 붙일 수 있다. 이것이 SIL(5일차 이후)의 기본 구조다.
- **사람의 눈 vs 로봇의 눈:** RViz만 보고 로봇을 모는 것은 로봇이 실제로 가진 정보만으로 판단하는 연습이다. 장애물을 어떻게 보는지, 무엇을 못 보는지를 느끼는 것이 인지·계획 알고리즘을 이해하는 출발점이다. (보충)
- **도구를 의심하는 습관:** 5.1의 관절 칸 문제처럼 버전마다 동작이 다를 수 있다. 명령값과 측정값을 비교하면 이런 문제를 빨리 잡는다.

---

이 글은 NVIDIA DLI · PinkLAB 수업에서 배운 내용을 내 말로 정리한 학습 기록이다. 그림은 모두 직접 그린 개념도이고, 수치는 수업에서 실행한 결과를 옮겨 적었다.
