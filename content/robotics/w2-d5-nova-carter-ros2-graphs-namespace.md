---
title: "2주차 · 5일차 · Nova Carter ROS 2 그래프: RTX 라이다·Twist 구동·네임스페이스로 로봇 두 대"
date: 2026-12-04
description: "Nova Carter에 RTX 라이다 그래프(/point_cloud)와 /cmd_vel 구독 차동 구동 그래프를 달고, isaac:namespace로 창고에 로봇 두 대(carter1·carter2)를 따로 움직이며, 같은 그래프를 og.Controller.edit Python으로도 만드는 날."
tags:
  - "OmniGraph"
  - "센서"
  - "ROS-2"
  - "ROS-2-+-Isaac-ROS"
notion_id: 43747b7c-c0d4-81b8-b76f-c912bf4aacb0
---

> 5일차 · Scalable Multi-Robot Scene Workflows Using ROS Simulation Interfaces Standard in Isaac Sim (S-OV-39) M1~M3

> [!note] 📄 이 날은 강의에 참석하지 못해 강의자료로 정리했다. 실습 결과와 수치는 자료에 나온 값이다.

DLI 4의 첫날이다. 2주차 1일차에 노드를 하나씩 끌어 놓아 만들던 ROS 2 그래프를, 오늘은 Tools > Robotics의 단축 도구로 만들고 읽는다. Nova Carter에 3D 라이다 점구름(`/point_cloud`) 발행과 속도 명령(`/cmd_vel`) 구독을 달고, `isaac:namespace`로 토픽에 이름표를 붙여 창고에 로봇 두 대를 따로 움직인다. 마지막으로 같은 그래프를 Python(`og.Controller.edit`)으로도 만든다.

### 학습 목표

공식 과정 S-OV-39 M1~M3 (같은 내용의 공개 랩인 ROSCon 2025 다중 로봇 랩을 따름)

| 절 | 공식 모듈 | 만드는 것 |
| --- | --- | --- |
| 1 | M2 | RTX 라이다 그래프 → `/point_cloud` |
| 2 | M2 | Twist 구독 + 차동 구동 그래프 ← `/cmd_vel`, teleop·RViz로 확인 |
| 3 | M3 | 네임스페이스(`xt_32`, `carter1`·`carter2`), 창고에 로봇 두 대 |
| 4 | (추가) | 같은 그래프를 Python `og.Controller.edit`로 |

이어지는 내용: 2주차 · 4일차 · Kit App Streaming / 그래프를 손으로 엮었던 날: 2주차 · 1일차 · SIL·HIL 개념, OmniGraph로 Nova Carter 구동, Python 스크립팅

### 핵심 개념

#### 지금까지와 어떻게 이어지나

| 날 | 한 것 | 오늘과 이어지는 점 |
| --- | --- | --- |
| 2주차 1일차 | ROS 2 Bridge, Action Graph로 토픽 주고받기 | 오늘도 Action Graph로 토픽을 만듦 |
| 2주차 2일차 | Isaac ROS 4.0 컨테이너, NITROS·TensorRT로 UNet 인식(SIL) | 시뮬레이터 = 센서, ROS 2 = 로봇 소프트웨어 |
| 2주차 3일차 | HIL(다른 장치에서 인식), SDG | 같은 토픽을 어느 장치가 받든 구조는 같음 |

- 핵심 생각은 그대로다: Isaac Sim이 로봇과 센서를 흉내 내고, 진짜 로봇에 올릴 ROS 2 소프트웨어를 그대로 붙여 시험 = SIL. SIL은 Isaac Sim + Isaac ROS를 같은 PC에서, HIL은 Isaac ROS만 Jetson 실기에서 돌리는 것이고, 둘 사이의 경계는 언제나 ROS 2 토픽이다.
- **DLI 4 일정**: 오늘은 Nova Carter에 ROS 2 그래프를 달고 로봇 두 대를 나눔. 다음은 그 두 대를 Simulation Interfaces와 Nav2로 움직이며 자동 시험.

#### Simulation Interfaces (미리 보기)

- ROS 2에서 시뮬레이터에 "물체 소환 · 상태 읽기 · 몇 단계 진행"을 시키는 표준 서비스 약속(`/get_entities`, `/spawn_entity`, `/step_simulation` 등).
- Isaac Sim을 `--/isaac/startup/ros_sim_control_extension=True`로 띄우면 이 서비스가 켜진다. 오늘은 연결 확인에만 쓰고 본격적인 사용은 다음 강의.

#### RTX 라이다 vs PhysX 라이다

|   | PhysX 라이다 (1주차 3·4일차) | RTX 라이다 (오늘) |
| --- | --- | --- |
| 계산 | 물리 엔진으로 광선을 쏨 | RTX 렌더러가 카메라처럼 렌더링해서 계산 |
| 보는 것 | 충돌 모양만 | 보이는 물체, 재질·반사까지 반영 → 실제 센서에 가까움 |
| 오늘 센서 | — | Hesai PandarXT-32 (10 Hz, 32줄) |

#### Action Graph 단축 도구

- Tools > Robotics > ROS 2 OmniGraphs: RTX Lidar · Camera · TF Publisher · Odometry Publisher · Joint States · Clock. 자주 쓰는 ROS 2 그래프를 대화상자 하나로 만든다.
- Tools > Robotics > OmniGraph Controllers > Differential Controller: 차동 구동 기본 그래프.
- 단축 도구 한 번 = 노드 여러 개 + 연결. 만들어진 것을 반드시 Open Graph로 읽고 값을 확인한다(바퀴 순서 문제).

#### 오늘 나오는 토픽

| 토픽 | 형식 | 만드는 그래프 |
| --- | --- | --- |
| `/point_cloud` | sensor_msgs/PointCloud2 | ROS_LidarRTX (오늘 만듦) |
| `/cmd_vel` (구독) | geometry_msgs/Twist | differential_controller (오늘 만듦) |
| `/odom`  • TF odom → base_link | nav_msgs/Odometry | ROS_Odometry (이미 있음) |
| `/joint_states` | sensor_msgs/JointState | ROS_JointStates (이미 있음) |
| `/clock` | rosgraph_msgs/Clock | ROS_Clock (창고 장면에 있음, 네임스페이스 없음) |

![](../attachments/notion/43747b7cc0d481fabef3d624ffb060b4.png)

그림 — 오늘 완성한 로봇의 ROS 2 입출력

> **읽는 법:** 가운데가 Isaac Sim 속 로봇, 왼쪽 주황이 받는 토픽 하나, 오른쪽 파랑이 내보내는 토픽 셋이다. 각 칸 아래 글은 오늘 만든 것인지, 처음부터 있던 것인지다.
> **알 수 있는 것:** 보기(점구름) · 움직이기(/cmd_vel) · 내 상태(/odom·TF·/joint_states)가 모두 표준 토픽으로 나온다. 자율주행 소프트웨어를 붙일 준비가 끝난 셈이다.

#### 네임스페이스 (isaac:namespace)

- 같은 로봇 USD를 두 번 넣으면 둘 다 `/cmd_vel`을 듣고 `/odom`을 보낸다 → 한 명령에 둘 다 움직이고 오도메트리가 섞인다.
- ROS 2의 해법 = 토픽 이름 앞에 `/carter1/…` · `/carter2/…`를 붙여 나눔.
- Isaac Sim은 prim에 문자열 속성 `isaac:namespace`를 붙이면 그 아래 모든 ROS 2 노드의 토픽에 자동으로 붙여 준다. 겹치면 이어 붙는다: 로봇의 `carter1` + 라이다의 `xt_32` → `/carter1/xt_32/point_cloud`.

![](../attachments/notion/43747b7cc0d4813996a7f37bbffcdb59.png)

그림 — 네임스페이스가 이어 붙는 방식

> **읽는 법:** 위에서 아래로 Stage 계층이다. 로봇 prim과 라이다 prim에 각각 namespace가 있고, 맨 아래 그래프 노드에는 짧은 토픽 이름만 있다. 노드에서 위로 올라가며 namespace를 모아 앞에 붙인 결과가 맨 아래 초록 칸이다.
> **알 수 있는 것:** 어느 로봇·어느 센서인지는 prim 위치가 정한다. 그래서 라이다 그래프를 **라이다 prim 아래**에 만드는 것이 중요하다(공식 자료도 "경로가 중요하다"고 강조).

#### 차동 구동과 바퀴 순서

- Twist에서 쓰는 값은 `linear.x`(v)와 `angular.z`(ω). Nova Carter: 바퀴 반지름 0.14 m, 바퀴 사이 거리 0.413 m.
- Differential Controller의 출력 velocityCommand는 **[왼쪽, 오른쪽]** 순서다(소스: `[0] = (2v − ωb)/2r`, `[1] = (2v + ωb)/2r`).
- 그런데 5.1 대화상자는 Make Array에 [오른쪽, 왼쪽]으로 넣는다 → 앞뒤는 같지만 회전이 반대. 공식 완성본도 input0 = `joint_wheel_left`, input1 = `joint_wheel_right`. 1주차 3·4일차에 만났던 그 문제다.

![](../attachments/notion/43747b7cc0d481a4b52af0db7a2af017.png)

그림 — 바퀴 이름 순서가 회전 방향을 바꾸는 이유

> **읽는 법:** 제자리에서 왼쪽으로 돌라는 명령(v = 0, ω = +0.5 rad/s)에 대해 위 식으로 계산한 두 바퀴 속도다. 막대 값(−0.74, +0.74)은 두 그래프가 같고, 그 값을 받는 관절 이름만 다르다.
> **알 수 있는 것:** 계산은 맞아도 이름 배열이 뒤바뀌면 왼쪽 바퀴가 앞으로, 오른쪽 바퀴가 뒤로 돌아 반대로 돈다. 직진만 시험하면 이 버그는 보이지 않는다.

### 실습 / 코드

#### 0. 준비 — 에셋 받기와 Isaac Sim 실행

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 오늘과 다음 강의에서 쓸 로봇·창고 에셋을 받고, Isaac Sim을 ROS 2 Bridge + Simulation Control을 켠 상태로 띄운다.
> - **실제로는:** 시뮬레이터(Python 3.11)와 시스템 ROS 2(Python 3.12)를 같은 터미널에서 섞지 않고 토픽·서비스로만 만나게 하는 것이 안정적인 구성이다. 강의장처럼 PC가 여러 대면 ROS_DOMAIN_ID로 서로를 나눈다. (보충)
> - **확인할 것:** 터미널 2에서 `/get_entities`·`/spawn_entity`·`/step_simulation` 서비스가 보이면 Isaac Sim과 ROS 2가 연결된 것.

- 공식 과정의 에셋 zip 두 개(sim_interfaces_assets · sim_interfaces_example, 약 0.7 GB)를 받아 푼다. `Starting_Point/`에 시작 파일(로봇 `nova_carter.usd`, 창고 `warehouse_test_scene.usd`), `Backup/`에 완성본이 있다.

```bash
# 터미널 1: Isaac Sim (시스템 ROS 2를 source하지 않음!)
cd ~/nvidia_dli/isaacsim
export ROS_DISTRO=jazzy RMW_IMPLEMENTATION=rmw_fastrtps_cpp ROS_DOMAIN_ID=13
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$HOME/nvidia_dli/isaacsim/exts/isaacsim.ros2.bridge/jazzy/lib
./isaac-sim.sh --/isaac/startup/ros_sim_control_extension=True

# 터미널 2 (이후 모든 ROS 2 터미널은 이 두 줄로 시작)
source /opt/ros/jazzy/setup.bash
export ROS_DOMAIN_ID=13
ros2 service list | grep -v parameter   # /get_entities · /spawn_entity · /step_simulation …
```

#### 1. RTX 라이다 그래프

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 실제 센서에 가까운 RTX 3D 라이다의 점구름을 ROS 2 표준 메시지(PointCloud2)로 내보낸다. 단축 도구로 만들고, 무엇이 만들어졌는지 읽는 연습을 한다.
> - **실제로는:** 실제 Nova Carter의 XT-32 드라이버도 같은 형식의 점구름 토픽을 낸다. 그래서 장애물 감지·Nav2 costmap 같은 소프트웨어를 시뮬레이터에서 그대로 시험할 수 있다. (보충)
> - **확인할 것:** frame_id = front_3d_lidar, stamp = 시뮬레이션 시각. Reset Time On Stop은 다음 강의에서 시험을 여러 번 되풀이할 때 매번 같은 시각(0)에서 시작하기 위한 설정이다.

1. File > Open → `Starting_Point/nova_carter.usd`. 분홍 상자(KLT 통)가 있는 쪽이 로봇 앞. Stage에 ROS_Odometry·ROS_JointStates는 이미 있고 라이다·속도 명령 그래프는 없다.
1. Tools > Robotics > ROS 2 OmniGraphs > RTX Lidar:

| 칸 | 값 | 뜻 |
| --- | --- | --- |
| Graph Path | `/nova_carter/chassis_link/sensors/XT_32/ROS_LidarRTX` | 그래프를 라이다 prim 아래에 (네임스페이스가 자동으로 붙게) |
| Lidar Prim | `/nova_carter/chassis_link/sensors/XT_32/PandarXT_32_10hz` | 점구름을 만들 RTX 라이다 |
| Frame ID | `front_3d_lidar` | 메시지 헤더의 좌표계 이름 |
| Laser Scan | 끄기 | 2D 스캔은 안 씀 |
| Point Cloud | 켜기 · `/point_cloud` | 3D 점구름 |

1. ROS_LidarRTX 우클릭 > Open Graph로 만들어진 노드 읽기:

| 노드 | 하는 일 |
| --- | --- |
| On Playback Tick | Play 중 매 프레임 신호 |
| Isaac Run One Simulation Frame | 아래 노드를 처음 한 번만 실행 (Render Product는 한 번 만들면 됨) |
| Isaac Create Render Product | 라이다 prim으로 렌더 결과를 만듦 (RTX 라이다는 카메라처럼 렌더링으로 점을 계산) |
| ROS2 Context | ROS 2 연결 정보 (Domain ID 등) |
| ROS2 RTX Lidar Helper | render product를 받아 `/point_cloud`로 내보내는 일을 뒤에서 설정 |

1. RTX Lidar Helper 노드 선택 → **Reset Time On Stop** 체크.
1. File > Save As → `Starting_Point/nova_carter_ROS.usd`.

```bash
# Play 후 터미널 2
ros2 topic echo --once /point_cloud --field header      # frame_id: front_3d_lidar
rviz2 -d nova_carter_sensors.rviz                       # Fixed Frame = front_3d_lidar, PointCloud2 = /point_cloud
```

- RViz2에서는 32줄 중 아래를 향한 줄이 바닥에 닿아 동심원이 생기고, 상자·원뿔이 점으로 보인다.
- Global Status의 빨간 표시는 TF에 front_3d_lidar가 없다는 경고(Odometry 그래프는 odom → base_link만 보냄). 점구름은 Fixed Frame과 같은 좌표계라 그대로 보인다. 로봇 몸체–센서 TF는 다음 강의에서 URDF로 채운다.
- `ros2 topic hz /point_cloud`는 약 65 Hz: 라이다는 10 Hz로 돌지만 Helper가 프레임마다 그 사이 훑은 부분만 보내기 때문(그래서 원이 일부만 그려진다). 한 바퀴를 모아 보내려면 Helper의 Publish Full Scan을 켠다.

#### 2. Twist 구독 · 차동 구동

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 단축 도구가 만든 차동 구동 기본 그래프에 ROS 2 구독 노드를 직접 붙여, `/cmd_vel`로 운전되는 로봇을 완성한다. 2주차 1일차에 11개 노드를 손으로 엮었던 것을 '도구 + 추가 노드'로 더 빨리 만드는 방법이다.
> - **실제로는:** Nav2는 `/cmd_vel`을 보내고 `/odom`·TF·`/joint_states`를 받는다. 오늘 이 네 가지가 모두 갖춰져서 다음 강의에 Nav2를 그대로 붙일 수 있다. (보충)
> - **확인할 것:** j(왼쪽 회전)를 누르면 정말 왼쪽으로 도는지. 반대면 Make Array 바퀴 순서가 틀린 것이다 — 도구가 만든 값도 믿지 말고 확인한다.

1. `nova_carter_ROS.usd`가 열린 상태에서 Tools > Robotics > OmniGraph Controllers > Differential Controller:

| 칸 | 값 |
| --- | --- |
| graph path | `/nova_carter/differential_controller` |
| Robot Prim | `/nova_carter` |
| wheel radius | 0.14 |
| distance between wheels | 0.413 |
| Right Joint Name | `joint_wheel_right` |
| Left Joint Name | `joint_wheel_left` |
| Use Keyboard Control (WASD) | 끔 (ROS 2에서 명령을 받을 것) |

1. differential_controller 우클릭 > Open Graph → 노드 네 개(Tick → Differential Controller → Articulation Controller, Make Array). 아직 v·ω를 넣어 주는 곳이 없다.
1. 노드 목록 검색칸에서 찾아 끌어 놓기: ROS2 Context, ROS2 Subscribe Twist, Break 3-Vector × 2(linear용·angular용).
1. 연결 (출력 점 → 입력 점):

| 출력 (어디서) | 입력 (어디로) |
| --- | --- |
| On Playback Tick · Tick | ROS2 Subscribe Twist · Exec In |
| ROS2 Context · Context | ROS2 Subscribe Twist · Context |
| Subscribe Twist · Linear Velocity | Break 3-Vector ① · Tuple |
| Subscribe Twist · Angular Velocity | Break 3-Vector ② · Tuple |
| Break 3-Vector ① · X | Differential Controller · Desired Linear Velocity |
| Break 3-Vector ② · Z | Differential Controller · Desired Angular Velocity |
| On Playback Tick · Delta Seconds | Differential Controller · Dt |

- Subscribe Twist의 topicName 기본값이 `cmd_vel`이라 바꾸지 않는다(네임스페이스가 붙으면 `/carter1/cmd_vel`처럼 바뀜).
- Delta Seconds를 Dt에 넣는 이유: 가속·감속 제한(maxAcceleration 등, 기본 0 = 제한 없음)이 이 시간으로 계산된다.

1. **Make Array 확인**: Stage에서 differential_controller > ArrayNames 선택 → input0 = `joint_wheel_left`, input1 = `joint_wheel_right`로 고침 → File > Save.
1. 이미 있던 그래프 읽기:
   - ROS_Odometry: Isaac Compute Odometry(chassis_link의 위치·속도) → ROS2 Publish Odometry(`/odom`) + ROS2 Publish Raw Transform Tree(TF odom → base_link). Isaac Read Simulation Time이 시각을 채움(Reset On Stop 켜짐 → 라이다와 같은 시계).
   - ROS_JointStates: ROS2 Publish Joint State가 모든 관절 위치·속도를 `/joint_states`로. RViz의 로봇 모델·Nav2가 씀.

```bash
# Play 후
ros2 topic info /cmd_vel          # Subscription count: 1 = Isaac Sim이 듣고 있음

# 터미널 3: teleop (이 창에 포커스를 두고 키 입력)
ros2 run teleop_twist_keyboard teleop_twist_keyboard
# i = 앞으로 0.5 m/s, j = 제자리 왼쪽 회전, k = 멈춤 (k를 누를 때까지 마지막 명령으로 계속 움직임)

ros2 topic echo --once /odom --field pose.pose      # Play 순간 자리 = (0, 0) 기준
```

- RViz의 Fixed Frame이 로봇에 붙은 라이다라서, 로봇이 움직이면 주변 점이 반대로 움직여 보인다.

#### 3. 네임스페이스 — 창고에 로봇 두 대

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 같은 로봇 파일을 두 번 쓰면서도 토픽이 섞이지 않게, prim 속성 하나(`isaac:namespace`)로 로봇·센서마다 이름표를 붙인다. 그래프는 하나도 고치지 않는다.
> - **실제로는:** 창고에서 여러 대의 AMR을 동시에 운영할 때도 로봇마다 ROS 2 네임스페이스를 나눠 같은 소프트웨어를 여러 벌 띄운다. 참조로 넣었기 때문에 로봇 파일 하나를 고치면 모든 로봇에 반영된다. (보충)
> - **확인할 것:** `/carter2/cmd_vel`에만 명령하면 carter2만 움직이고, 두 로봇의 오도메트리는 각자 출발점 기준(0, 0)이다. `/clock`만은 네임스페이스 없이 하나다(시계는 하나).

1. `nova_carter_ROS.usd`에서 `/nova_carter/chassis_link/sensors/XT_32` 우클릭 > Add > Isaac > Namespace → Namespace = `xt_32` (소문자, ROS 토픽 관례) → File > Save. 이제 `/xt_32/point_cloud`.
1. `Starting_Point/warehouse_test_scene.usd` 열기 (ROS_Clock 그래프와 데모 테이블이 이미 있음).
1. Stage에서 World 선택 → File > Add Reference → `nova_carter_ROS.usd` → 이름 `nova_carter_ROS_1`, 위치 (−4, −4, 0), Z 회전 90° (공식 완성본과 같은 자리 — 다음 강의의 지도·Nav2 설정이 이 자리를 기준으로 함).
1. nova_carter_ROS_1 우클릭 > Add > Isaac > Namespace → `carter1`.
1. 우클릭 > Duplicate → 이름을 `nova_carter_ROS_2`로, 위치 (7, −1, 0), **Namespace를 carter2로 바꿈**(복제본에 carter1이 그대로 복사됨) → File > Save.

![](../attachments/notion/43747b7cc0d48138a585cf4c835ac57d.png)

그림 — 창고 장면 위에서 본 두 로봇의 배치

> **읽는 법:** 창고 바닥을 위에서 본 좌표(m)다. 주황이 carter1, 파랑이 carter2이고 화살표가 로봇 앞 방향이다. 회색 네모는 다음 강의에서 물체를 소환할 데모 테이블, 왼쪽 위 상자는 Play 후 나오는 토픽 이름이다.
> **알 수 있는 것:** 같은 로봇 파일을 참조로 두 번 넣었지만 namespace만 달라 서로 다른 로봇으로 동작한다. 이 출발 자리가 다음 강의 Nav2의 기준이 된다.

```bash
# Play 후
ros2 topic list
# /carter1/cmd_vel · /carter1/odom · /carter1/joint_states · /carter1/tf · /carter1/xt_32/point_cloud
# /carter2/... 같은 목록 · /clock

ros2 topic pub --times 40 --rate 10 /carter2/cmd_vel geometry_msgs/msg/Twist \
  '{linear: {x: 0.6}, angular: {z: 0.3}}'                # 0.1초마다 40번(4초) 보내고 끝

ros2 topic echo --once /carter2/odom --field pose.pose.position
ros2 topic echo --once /carter1/odom --field pose.pose.position   # 수 cm는 Play 직후 바퀴가 자리 잡으며 생긴 값
```

- 로봇마다 토픽이 완전히 나뉘고 라이다 토픽에는 두 겹 네임스페이스가 붙는다. TF도 `/carter1/tf`·`/carter2/tf`로 나뉜다. 다음 강의의 Nav2는 로봇마다 자기 TF를 쓰도록 remap한다.
- 창고 장면의 ROS_Clock: ROS2 Publish Clock이 시뮬레이션 시각을 `/clock`으로. ROS 2 노드에 `use_sim_time:=true`를 주면 이 시계를 씀.

#### 4. 같은 그래프를 Python으로 — og.Controller.edit

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** GUI로 누른 순서(노드 놓기 → 잇기 → 값 넣기)를 코드로 적어, 같은 로봇 파일을 언제든 실수 없이 다시 만들 수 있게 한다. 대화상자들도 속으로는 이 API를 부른다.
> - **실제로는:** 로봇 10대, 센서 설정 여러 가지처럼 규모가 커지면 GUI 반복은 실수의 원인이 된다. 다음 강의의 자동 시험도 이런 스크립트 위에서 돈다. (보충)
> - **확인할 것:** 만든 파일을 열어 Play하고 angular.z를 음수로 주면 시계 방향(오른쪽)으로 도는지. 바퀴 순서를 처음부터 [왼쪽, 오른쪽]으로 넣었기 때문에 맞게 돌아야 한다.

![](../attachments/notion/43747b7cc0d481eb971df134e54174a6.png)

그림 — GUI 동작과 og.Controller.edit 키의 대응

> **읽는 법:** 왼쪽 회색이 GUI에서 손으로 한 일, 오른쪽 파랑이 같은 일을 하는 코드 부분이다. 위에서 아래로 그래프를 만드는 순서와 같다.
> **알 수 있는 것:** 앞의 연결표 한 줄이 코드의 CONNECT 한 줄이 된다. 표로 정리해 둔 실습 기록이 그대로 스크립트의 설계도가 된다.

```python
og.Controller.edit(
    {"graph_path": XT32 + "/ROS_LidarRTX", "evaluator_name": "execution"},
    {keys.CREATE_NODES: [("OnPlaybackTick", "omni.graph.action.OnPlaybackTick"),
                         ("PointCloudPublish", "isaacsim.ros2.bridge.ROS2RtxLidarHelper"), ...],
     keys.CONNECT: [("RenderProduct.outputs:renderProductPath", "PointCloudPublish.inputs:renderProductPath"), ...],
     keys.SET_VALUES: [("PointCloudPublish.inputs:topicName", "point_cloud"),
                       ("PointCloudPublish.inputs:frameId", "front_3d_lidar"), ...]})
og.Controller.attribute(ROBOT + "/differential_controller/ArrayNames.inputs:input0").set("joint_wheel_left")
stage.GetPrimAtPath(XT32).CreateAttribute("isaac:namespace", Sdf.ValueTypeNames.String).Set("xt_32")
```

- 노드 종류 이름은 GUI로 만든 노드를 골라 Property 맨 아래 Raw USD Properties의 `node:type`에서 볼 수 있다.

```bash
# 터미널 1 (Isaac Sim 쪽 환경 — ROS 2 Bridge 확장이 켜져야 ROS 2 노드 종류를 앎)
SP=~/nvidia_dli/sim_interfaces_assets/Starting_Point
~/nvidia_dli/isaacsim/python.sh build_carter_ros_graphs.py --usd $SP/nova_carter.usd --out $SP/nova_carter_ROS_py.usd

# Isaac Sim에서 nova_carter_ROS_py.usd 열고 Play → 터미널 2
ros2 topic pub --times 30 --rate 10 /cmd_vel geometry_msgs/msg/Twist '{linear: {x: 0.5}, angular: {z: -0.4}}'
# angular.z 음수 = 시계 방향(오른쪽) 회전
```

### 환경 메모

| 항목 | 공식 과정 (공개 랩 원문) | 이 과정 |
| --- | --- | --- |
| 랩 환경 | NVIDIA 클라우드 랩 | 수강생 PC (공개된 ROSCon 2025 다중 로봇 랩, Isaac Sim 5.1) |
| ROS 2 | Humble (`/opt/ros/humble`) | Jazzy (`/opt/ros/jazzy`, Isaac Sim 내장 Jazzy 라이브러리) |
| 로봇을 장면에 넣기 | Content 창에서 끌어다 놓기 | File > Add Reference (결과 같음) |
| Make Array 확인 | "그림과 비교" | 5.1 대화상자가 [오른쪽, 왼쪽]으로 넣는 것을 [왼쪽, 오른쪽]으로 고침 |
| 네임스페이스 칸 | Raw USD Properties의 `isaac:namespace` | 5.1 Property의 Namespace 묶음 (같은 속성) |
| 추가 | — | Python `og.Controller.edit` |

### 이날 배운 것의 의미

- **로봇 하나에서 로봇 여러 대로:** 지금까지는 장면에 로봇이 한 대였다. 네임스페이스 하나로 같은 로봇·같은 소프트웨어를 여러 벌 띄울 수 있게 되면서, 창고 플릿 같은 다중 로봇 시나리오를 시험할 준비가 됐다.
- **Nav2를 붙일 수 있는 로봇 완성:** 점구름(보기) + `/cmd_vel`(움직이기) + `/odom`·TF·`/joint_states`(내 상태) + `/clock`(시간)이 모두 표준 ROS 2 토픽으로 나온다. 자율주행 소프트웨어가 요구하는 입출력이 다 갖춰진 셈이다. (보충)
- **도구를 쓰되 읽고 확인한다:** 단축 도구는 빠르지만 바퀴 순서처럼 틀린 값을 넣을 수 있다. 1주차부터 세 번째 만나는 문제라, '명령하고 결과를 확인한다'는 습관이 시뮬레이터 작업의 기본임을 다시 보여 준다.
- **자동화로 가는 다리:** 그래프·네임스페이스를 Python으로 만들 수 있게 되면서, 다음 강의의 'Simulation Interfaces로 장면을 조작하고 Nav2 결과를 자동 판정하는 SIL 시험'으로 바로 이어진다. SIL이 수동 시험에서 반복 가능한 자동 시험으로 바뀌는 지점이다.

---

이 글은 NVIDIA DLI · PinkLAB 수업에서 배운 내용을 내 말로 정리한 학습 기록이다. 그림은 모두 직접 그린 개념도이고, 수치는 수업에서 실행한 결과를 옮겨 적었다.
