---
title: "2주차 · 5일차 · Nova Carter ROS 2 그래프: RTX 라이다·Twist 구동·네임스페이스로 로봇 두 대"
date: 2026-12-04
description: "(휴가로 불참, 자료로 자습) Nova Carter에 RTX 라이다 그래프(/point_cloud)와 /cmd_vel 구독 차동 구동 그래프를 달고, isaac:namespace로 창고에 로봇 두 대(carter1·carter2)를 따로 움직이며, 같은 그래프를 og.Controller.edit Python으로도 만드는 날."
tags:
  - "OmniGraph"
  - "센서"
  - "ROS-2"
  - "ROS-2-+-Isaac-ROS"
notion_id: 42f47b7c-c0d4-8196-8106-d7d602de9a4b
---

> 5일차 · Scalable Multi-Robot Scene Workflows Using ROS Simulation Interfaces Standard in Isaac Sim (S-OV-39) M1~M3

> [!note] 🏖️ **휴가로 강의에 참여하지 못한 날**
> - 강의자료(13-1~13-6)만으로 정리했다. 실습은 아직 직접 해 보지 않았으므로 상태는 '진행 중'.
> - 실습은 앞 단계 파일을 고쳐 가며 이어진다(13-2 → 13-3 → 13-4). 막히면 `Backup/`의 완성본으로 다음 단계로 넘어갈 수 있다.
> - 다음 강의(강사 14일차)가 오늘 만든 창고 장면(로봇 두 대)을 그대로 쓰므로, 최소한 13-2~13-4는 그 전에 끝내 두어야 한다. 시간이 없으면 Backup의 `warehouse_test_scene.usd`를 쓸 수 있다.

DLI 4의 첫날이다. 2주차 1일차에 노드를 하나씩 끌어 놓아 만들던 ROS 2 그래프를, 오늘은 Tools > Robotics의 단축 도구로 만들고 읽는다. Nova Carter에 3D 라이다 점구름(`/point_cloud`) 발행과 속도 명령(`/cmd_vel`) 구독을 달고, `isaac:namespace`로 토픽에 이름표를 붙여 창고에 로봇 두 대를 따로 움직인다. 마지막으로 같은 그래프를 Python(`og.Controller.edit`)으로도 만든다.

### 학습 목표

공식 과정 S-OV-39 M1~M3 (본문 비공개 → 같은 내용의 공개 랩 ROSCon 2025 다중 로봇 랩을 따름)

| 절 | 공식 모듈 | 만드는 것 |
| --- | --- | --- |
| 13-2 | M2 | RTX 라이다 그래프 → `/point_cloud` |
| 13-3 | M2 | Twist 구독 + 차동 구동 그래프 ← `/cmd_vel`, teleop·RViz로 확인 |
| 13-4 | M3 | 네임스페이스(`xt_32`, `carter1`·`carter2`), 창고에 로봇 두 대 |
| 13-5 | (추가) | 같은 그래프를 Python `og.Controller.edit`로 |

이어지는 내용: [2주차 · 4일차 · Kit App Streaming: USD Viewer 앱을 브라우저로, 웹↔Kit 메시지, 컨테이너 패키징](https://app.notion.com/p/42b47b7cc0d481718196ff8811ac8a5d) / 그래프를 손으로 엮었던 날: [2주차 · 1일차 · SIL·HIL 개념, OmniGraph로 Nova Carter 구동, Python 스크립팅](https://app.notion.com/p/42947b7cc0d481a5b902e5eeb5b1bcc7)

### 핵심 개념

#### 지금까지와 어떻게 이어지나

강의자료의 일차 번호 기준(내 기록 번호는 괄호).

| 강사 일차 | 한 것 | 오늘과 이어지는 점 |
| --- | --- | --- |
| 5 (2주차 1일차) | ROS 2 Bridge, Action Graph로 토픽 주고받기 | 오늘도 Action Graph로 토픽을 만듦 |
| 6 (2주차 2일차) | Isaac ROS 4.0 컨테이너, NITROS·TensorRT로 UNet 인식(SIL) | 시뮬레이터 = 센서, ROS 2 = 로봇 소프트웨어 |
| 7 (2주차 3일차) | HIL(다른 장치에서 인식), SDG | 같은 토픽을 어느 장치가 받든 구조는 같음 |

- 핵심 생각은 그대로다: Isaac Sim이 로봇과 센서를 흉내 내고, 진짜 로봇에 올릴 ROS 2 소프트웨어를 그대로 붙여 시험 = SIL.
- **DLI 4 일정**: 오늘(강사 13일차)은 Nova Carter에 ROS 2 그래프를 달고 로봇 두 대를 나눔. 다음(강사 14일차)은 그 두 대를 Simulation Interfaces와 Nav2로 움직이며 자동 시험.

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

#### 네임스페이스 (isaac:namespace)

- 같은 로봇 USD를 두 번 넣으면 둘 다 `/cmd_vel`을 듣고 `/odom`을 보낸다 → 한 명령에 둘 다 움직이고 오도메트리가 섞인다.
- ROS 2의 해법 = 토픽 이름 앞에 `/carter1/…` · `/carter2/…`를 붙여 나눔.
- Isaac Sim은 prim에 문자열 속성 `isaac:namespace`를 붙이면 그 아래 모든 ROS 2 노드의 토픽에 자동으로 붙여 준다. 겹치면 이어 붙는다: 로봇의 `carter1` + 라이다의 `xt_32` → `/carter1/xt_32/point_cloud`.
- 그래서 라이다 그래프를 **라이다 prim 아래**에 만드는 것이 중요하다(공식: "The paths are important here").

#### 차동 구동과 바퀴 순서

- Twist에서 쓰는 값은 `linear.x`(v)와 `angular.z`(ω). Nova Carter: 바퀴 반지름 0.14 m, 바퀴 사이 거리 0.413 m.
- Differential Controller의 출력 velocityCommand는 **[왼쪽, 오른쪽]** 순서다(소스: `[0] = (2v − ωb)/2r`, `[1] = (2v + ωb)/2r`).
- 그런데 5.1 대화상자는 Make Array에 [오른쪽, 왼쪽]으로 넣는다 → 앞뒤는 같지만 회전이 반대. 공식 완성본도 input0 = `joint_wheel_left`, input1 = `joint_wheel_right`. 1주차 3·4일차에 만났던 그 문제다.

#### 오늘 나오는 토픽

| 토픽 | 형식 | 만드는 그래프 |
| --- | --- | --- |
| `/point_cloud` | sensor_msgs/PointCloud2 | ROS_LidarRTX (오늘 만듦) |
| `/cmd_vel` (구독) | geometry_msgs/Twist | differential_controller (오늘 만듦) |
| `/odom`  • TF odom → base_link | nav_msgs/Odometry | ROS_Odometry (이미 있음) |
| `/joint_states` | sensor_msgs/JointState | ROS_JointStates (이미 있음) |
| `/clock` | rosgraph_msgs/Clock | ROS_Clock (창고 장면에 있음, 네임스페이스 없음) |

### 실습 / 코드

#### 0. 준비 — 에셋 받기와 Isaac Sim 실행 (13-1)

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 오늘과 다음 강의에서 쓸 로봇·창고 에셋을 받고, Isaac Sim을 ROS 2 Bridge + Simulation Control을 켠 상태로 띄운다.
> - **실제로는:** 시뮬레이터(Python 3.11)와 시스템 ROS 2(Python 3.12)를 같은 터미널에서 섞지 않고 토픽·서비스로만 만나게 하는 것이 안정적인 구성이다. 강의장처럼 PC가 여러 대면 ROS_DOMAIN_ID로 서로를 나눈다. (보충)
> - **확인할 것:** 터미널 2에서 `/get_entities`·`/spawn_entity`·`/step_simulation` 서비스가 보이면 Isaac Sim과 ROS 2가 연결된 것.

```bash
# 에셋 (한 번, 약 0.7 GB → 풀면 1.1 GB)
mkdir -p ~/nvidia_dli/downloads && cd ~/nvidia_dli/downloads
wget https://developer.nvidia.com/downloads/Omniverse/learning/Courses/GoingFurtherWithRobotics/sim_interfaces_assets.zip
wget https://developer.nvidia.com/downloads/Omniverse/learning/Courses/GoingFurtherWithRobotics/sim_interfaces_example.zip
cd ~/nvidia_dli
unzip downloads/sim_interfaces_assets.zip                    # → ~/nvidia_dli/sim_interfaces_assets/
unzip downloads/sim_interfaces_example.zip -d downloads/     # 다음 강의에서 씀 (Nav2 워크스페이스·예제)
```

| 파일 (`~/nvidia_dli/sim_interfaces_assets/`) | 내용 |
| --- | --- |
| `Starting_Point/nova_carter.usd` | 오늘 시작할 로봇. Odometry·JointStates 그래프는 이미 들어 있음 |
| `Starting_Point/warehouse_test_scene.usd` | 창고 장면 (13-4에서 로봇 두 대를 넣음) |
| `Backup/` | 완성본 (`nova_carter_ROS.usd`, `warehouse_test_scene.usd`) — 막히면 이것으로 다음 단계 |

- Starting_Point 파일은 오늘 고쳐서 덮어쓴다. 처음부터 다시 하려면 zip을 다시 푼다.

```bash
# 터미널 1: Isaac Sim (시스템 ROS 2를 source하지 않음!)
cd ~/nvidia_dli/isaacsim
export ROS_DISTRO=jazzy RMW_IMPLEMENTATION=rmw_fastrtps_cpp ROS_DOMAIN_ID=13
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$HOME/nvidia_dli/isaacsim/exts/isaacsim.ros2.bridge/jazzy/lib
./isaac-sim.sh --/isaac/startup/ros_sim_control_extension=True

# 터미널 2 (이후 모든 ROS 2 터미널은 이 두 줄로 시작)
source /opt/ros/jazzy/setup.bash
export ROS_DOMAIN_ID=13
echo $ROS_DISTRO $ROS_DOMAIN_ID         # jazzy 13
ros2 service list | grep -v parameter   # /get_entities · /spawn_entity · /step_simulation …
```

- ROS_DOMAIN_ID는 강의장에서는 조 번호. 모든 터미널에 같은 값을 준다.

#### 1. RTX 라이다 그래프 (13-2)

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 실제 센서에 가까운 RTX 3D 라이다의 점구름을 ROS 2 표준 메시지(PointCloud2)로 내보낸다. 단축 도구로 만들고, 무엇이 만들어졌는지 읽는 연습을 한다.
> - **실제로는:** 실제 Nova Carter의 XT-32 드라이버도 같은 형식의 점구름 토픽을 낸다. 그래서 장애물 감지·Nav2 costmap 같은 소프트웨어를 시뮬레이터에서 그대로 시험할 수 있다. (보충)
> - **확인할 것:** frame_id = front_3d_lidar, stamp = 시뮬레이션 시각. Reset Time On Stop은 다음 강의에서 시험을 여러 번 되풀이할 때 매번 같은 시각(0)에서 시작하기 위한 설정이다.

1. File > Open → 경로 칸에 `~/nvidia_dli/sim_interfaces_assets/Starting_Point/` → `nova_carter.usd`. 분홍 상자(KLT 통)가 있는 쪽이 로봇 앞. Stage에 ROS_Odometry·ROS_JointStates는 이미 있고 라이다·속도 명령 그래프는 없다.
1. Tools > Robotics > ROS 2 OmniGraphs > RTX Lidar:

| 칸 | 값 | 뜻 |
| --- | --- | --- |
| Graph Path | `/nova_carter/chassis_link/sensors/XT_32/ROS_LidarRTX` | 그래프를 라이다 prim 아래에 (네임스페이스가 자동으로 붙게) |
| Lidar Prim | `/nova_carter/chassis_link/sensors/XT_32/PandarXT_32_10hz` | 점구름을 만들 RTX 라이다 |
| Frame ID | `front_3d_lidar` | 메시지 헤더의 좌표계 이름 |
| Laser Scan | 끄기 | 2D 스캔은 안 씀 |
| Point Cloud | 켜기 · `/point_cloud` | 3D 점구름 |

1. ROS_LidarRTX 우클릭 > Open Graph로 만들어진 노드 읽기 (창을 떼어 크게, 캔버스 클릭 후 F = 전체 보기):

| 노드 | 하는 일 |
| --- | --- |
| On Playback Tick | Play 중 매 프레임 신호 |
| Isaac Run One Simulation Frame | 아래 노드를 처음 한 번만 실행 (Render Product는 한 번 만들면 됨) |
| Isaac Create Render Product | 라이다 prim으로 렌더 결과를 만듦 (RTX 라이다는 카메라처럼 렌더링으로 점을 계산) |
| ROS2 Context | ROS 2 연결 정보 (Domain ID 등) |
| ROS2 RTX Lidar Helper | render product를 받아 `/point_cloud`로 내보내는 일을 뒤에서 설정 |

1. RTX Lidar Helper 노드(Stage에서는 ROS_LidarRTX 아래 PointCloudPublish) 선택 → **Reset Time On Stop** 체크.
1. File > Save As → `Starting_Point/nova_carter_ROS.usd` (오늘의 작업 파일. 원본 nova_carter.usd는 13-5에서 다시 씀).

```bash
# Play 후 터미널 2
ros2 topic list
ros2 topic echo --once /point_cloud --field header      # frame_id: front_3d_lidar
cd ~/nvidia_dli/day13/labs
rviz2 -d nova_carter_sensors.rviz                       # Fixed Frame = front_3d_lidar, PointCloud2 = /point_cloud
```

- 바닥의 동심원 = 32줄 중 아래를 향한 줄이 바닥에 닿은 자리. 상자·원뿔이 점으로 보인다.
- Global Status의 빨간 표시는 TF에 front_3d_lidar가 없다는 경고(Odometry 그래프는 odom → base_link만 보냄). 점구름은 Fixed Frame과 같은 좌표계라 그대로 보인다. 로봇 몸체–센서 TF는 다음 강의에서 URDF로 채운다.
- `ros2 topic hz /point_cloud`는 강사 PC에서 약 65 Hz: 라이다는 10 Hz로 돌지만 Helper가 프레임마다 그 사이 훑은 부분만 보내기 때문. 한 바퀴를 모아 보내려면 Helper의 Publish Full Scan을 켬다.

#### 2. Twist 구독 · 차동 구동 (13-3)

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

1. **Make Array 확인**: Stage에서 differential_controller > ArrayNames 선택 → Property의 Inputs에서 input0 = `joint_wheel_left`, input1 = `joint_wheel_right`로 고침 → File > Save.
1. 이미 있던 그래프 읽기:
   - ROS_Odometry: Isaac Compute Odometry(chassis_link의 위치·속도) → ROS2 Publish Odometry(`/odom`) + ROS2 Publish Raw Transform Tree(TF odom → base_link). Isaac Read Simulation Time이 시각을 채움(Reset On Stop 켜짐 → 라이다와 같은 시계).
   - ROS_JointStates: ROS2 Publish Joint State가 모든 관절 위치·속도를 `/joint_states`로. RViz의 로봇 모델·Nav2가 씀.

```bash
# Play 후
ros2 topic list
ros2 topic info /cmd_vel          # Subscription count: 1 = Isaac Sim이 듣고 있음

# 터미널 3: teleop (이 창에 포커스를 두고 키 입력)
source /opt/ros/jazzy/setup.bash
export ROS_DOMAIN_ID=13
ros2 run teleop_twist_keyboard teleop_twist_keyboard
# i = 앞으로 0.5 m/s, j = 제자리 왼쪽 회전, k = 멈춤 (k를 누를 때까지 마지막 명령으로 계속 움직임)

ros2 topic echo --once /odom --field pose.pose      # Play 순간 자리 = (0, 0) 기준
ros2 topic echo --once /joint_states | head -24      # 바퀴 + 캐스터 관절
```

- RViz의 Fixed Frame이 로봇에 붙은 라이다라서, 로봇이 움직이면 주변 점이 반대로 움직여 보인다.

#### 3. 네임스페이스 — 창고에 로봇 두 대 (13-4)

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 같은 로봇 파일을 두 번 쓰면서도 토픽이 섞이지 않게, prim 속성 하나(`isaac:namespace`)로 로봇·센서마다 이름표를 붙인다. 그래프는 하나도 고치지 않는다.
> - **실제로는:** 창고에서 여러 대의 AMR을 동시에 운영할 때도 로봇마다 ROS 2 네임스페이스를 나눠 같은 소프트웨어를 여러 벌 띄운다. 참조로 넣었기 때문에 로봇 파일 하나를 고치면 모든 로봇에 반영된다. (보충)
> - **확인할 것:** `/carter2/cmd_vel`에만 명령하면 carter2만 움직이고, 두 로봇의 오도메트리는 각자 출발점 기준(0, 0)이다. `/clock`만은 네임스페이스 없이 하나다(시계는 하나).

1. `nova_carter_ROS.usd`에서 `/nova_carter/chassis_link/sensors/XT_32` 우클릭 > Add > Isaac > Namespace → Namespace = `xt_32` (소문자, ROS 토픽 관례) → File > Save. 이제 `/xt_32/point_cloud`.
1. `Starting_Point/warehouse_test_scene.usd` 열기 (ROS_Clock 그래프와 데모 테이블이 이미 있음).
1. Stage에서 World 선택 → File > Add Reference → `nova_carter_ROS.usd` → 이름 `nova_carter_ROS_1`, 위치 (−4, −4, 0), Z 회전 90° (공식 완성본과 같은 자리 — 다음 강의의 지도·Nav2 설정이 이 자리를 기준으로 함).
1. nova_carter_ROS_1 우클릭 > Add > Isaac > Namespace → `carter1`.
1. 우클릭 > Duplicate → 이름을 `nova_carter_ROS_02`에서 `nova_carter_ROS_2`로, 위치 (7, −1, 0), **Namespace를 carter2로 바꿈**(복제본에 carter1이 그대로 복사됨) → File > Save.

```bash
# Play 후
ros2 topic list
# /carter1/cmd_vel · /carter1/odom · /carter1/joint_states · /carter1/tf · /carter1/xt_32/point_cloud
# /carter2/... 같은 목록 · /clock

ros2 topic info /carter2/cmd_vel
ros2 topic pub --times 40 --rate 10 /carter2/cmd_vel geometry_msgs/msg/Twist \
  '{linear: {x: 0.6}, angular: {z: 0.3}}'                # 0.1초마다 40번(4초) 보내고 끝

ros2 topic echo --once /carter2/odom --field pose.pose.position
ros2 topic echo --once /carter1/odom --field pose.pose.position   # 수 cm는 Play 직후 바퀴가 자리 잡으며 생긴 값
```

- TF도 `/carter1/tf`·`/carter2/tf`로 나뉜다. 다음 강의의 Nav2는 로봇마다 자기 TF를 쓰도록 remap한다.
- 창고 장면의 ROS_Clock: ROS2 Publish Clock이 시뮬레이션 시각을 `/clock`으로. ROS 2 노드에 `use_sim_time:=true`를 주면 이 시계를 씀.
- 데모 테이블 자리 기억: `/World/Demo_table_1` (−4.72, 0.69, 1.19), `Demo_table_2` (7, 4, 1.19). 다음 강의에서 Simulation Interfaces로 이 근처에 물체를 소환한다.

#### 4. 같은 그래프를 Python으로 — og.Controller.edit (13-5)

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** GUI로 누른 순서(노드 놓기 → 잇기 → 값 넣기)를 코드로 적어, 같은 로봇 파일을 언제든 실수 없이 다시 만들 수 있게 한다. 대화상자들도 속으로는 이 API를 부른다.
> - **실제로는:** 로봇 10대, 센서 설정 여러 가지처럼 규모가 커지면 GUI 반복은 실수의 원인이 된다. 다음 강의의 자동 시험도 이런 스크립트 위에서 돈다. 2주차 1일차의 'GUI → 코드' 흐름을 그래프에도 적용한 것이다. (보충)
> - **확인할 것:** 만든 파일을 열어 Play하고 angular.z를 음수로 주면 시계 방향(오른쪽)으로 도는지. 바퀴 순서를 처음부터 [왼쪽, 오른쪽]으로 넣었기 때문에 맞게 돌아야 한다.

스크립트: `~/nvidia_dli/day13/labs/build_carter_ros_graphs.py` (실습 zip) — 원본 `nova_carter.usd`를 열고 그래프 두 개 + 네임스페이스를 넣어 다른 이름으로 저장.

```python
# ① 라이다 그래프 (13-2와 같은 노드)
og.Controller.edit(
    {"graph_path": XT32 + "/ROS_LidarRTX", "evaluator_name": "execution"},
    {
        keys.CREATE_NODES: [
            ("OnPlaybackTick", "omni.graph.action.OnPlaybackTick"),
            ("RunOnce", "isaacsim.core.nodes.OgnIsaacRunOneSimulationFrame"),
            ("RenderProduct", "isaacsim.core.nodes.IsaacCreateRenderProduct"),
            ("Context", "isaacsim.ros2.bridge.ROS2Context"),
            ("PointCloudPublish", "isaacsim.ros2.bridge.ROS2RtxLidarHelper"),
        ],
        keys.CONNECT: [
            ("OnPlaybackTick.outputs:tick", "RunOnce.inputs:execIn"),
            ("RunOnce.outputs:step", "RenderProduct.inputs:execIn"),
            ("RenderProduct.outputs:execOut", "PointCloudPublish.inputs:execIn"),
            ("RenderProduct.outputs:renderProductPath", "PointCloudPublish.inputs:renderProductPath"),
            ("Context.outputs:context", "PointCloudPublish.inputs:context"),
        ],
        keys.SET_VALUES: [
            ("RenderProduct.inputs:cameraPrim", [Sdf.Path(LIDAR)]),
            ("PointCloudPublish.inputs:type", "point_cloud"),
            ("PointCloudPublish.inputs:topicName", "point_cloud"),
            ("PointCloudPublish.inputs:frameId", "front_3d_lidar"),
            ("PointCloudPublish.inputs:resetSimulationTimeOnStop", True),
        ],
    },
)

# ② Twist → 차동 구동 (13-3의 연결표가 그대로 CONNECT 줄이 됨)
keys.CONNECT: [
    ("OnPlaybackTick.outputs:tick", "SubscribeTwist.inputs:execIn"),
    ("Context.outputs:context", "SubscribeTwist.inputs:context"),
    ("SubscribeTwist.outputs:linearVelocity", "BreakLinear.inputs:tuple"),
    ("SubscribeTwist.outputs:angularVelocity", "BreakAngular.inputs:tuple"),
    ("BreakLinear.outputs:x", "DifferentialController.inputs:linearVelocity"),
    ("BreakAngular.outputs:z", "DifferentialController.inputs:angularVelocity"),
    ...
],
og.Controller.attribute(ROBOT + "/differential_controller/ArrayNames.inputs:input0").set("joint_wheel_left")
og.Controller.attribute(ROBOT + "/differential_controller/ArrayNames.inputs:input1").set("joint_wheel_right")

# ③ 네임스페이스 = 문자열 속성 하나 (--robot_ns carter1 을 주면 로봇 맨 위 prim에도)
stage.GetPrimAtPath(XT32).CreateAttribute("isaac:namespace", Sdf.ValueTypeNames.String).Set("xt_32")
```

| 키 | GUI에서 한 일 |
| --- | --- |
| graph_path · evaluator_name: "execution" | Graph Path 칸 · Action Graph 만들기 |
| CREATE_NODES (이름, 노드 종류) | 노드를 캔버스로 끌어 놓기 |
| CONNECT (출력, 입력) | 출력 점 → 입력 점 끌어 잇기 |
| SET_VALUES (속성, 값) | Property 칸에 값 넣기 · 체크 |

- 노드 종류 이름은 GUI로 만든 노드를 골라 Property 맨 아래 Raw USD Properties의 `node:type`에서 볼 수 있다.

```bash
# 터미널 1 (Isaac Sim 쪽 환경 — ROS 2 Bridge 확장이 켜져야 ROS 2 노드 종류를 앎)
cd ~/nvidia_dli/day13/labs
export ROS_DISTRO=jazzy RMW_IMPLEMENTATION=rmw_fastrtps_cpp
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$HOME/nvidia_dli/isaacsim/exts/isaacsim.ros2.bridge/jazzy/lib
SP=~/nvidia_dli/sim_interfaces_assets/Starting_Point
~/nvidia_dli/isaacsim/python.sh build_carter_ros_graphs.py --usd $SP/nova_carter.usd --out $SP/nova_carter_ROS_py.usd
# 화면 없이(headless) 돌고 끝남

# Isaac Sim에서 nova_carter_ROS_py.usd 열고 Play → 터미널 2
ros2 topic list
ros2 topic pub --times 30 --rate 10 /cmd_vel geometry_msgs/msg/Twist '{linear: {x: 0.5}, angular: {z: -0.4}}'
# angular.z 음수 = 시계 방향(오른쪽) 회전
```

### 환경 메모

| 항목 | 공식 과정 (공개 랩 원문) | 이 과정 |
| --- | --- | --- |
| 랩 환경 | NVIDIA 클라우드 랩 (비공개 본문) | 수강생 PC (공개된 ROSCon 2025 다중 로봇 랩, Isaac Sim 5.1) |
| ROS 2 | Humble (`/opt/ros/humble`) | Jazzy (`/opt/ros/jazzy`, Isaac Sim 내장 Jazzy 라이브러리) |
| 로봇을 장면에 넣기 | Content 창에서 끌어다 놓기 | File > Add Reference (결과 같음) |
| Make Array 확인 | "그림과 비교" | 5.1 대화상자가 [오른쪽, 왼쪽]으로 넣는 것을 [왼쪽, 오른쪽]으로 고침 |
| 네임스페이스 칸 | Raw USD Properties의 `isaac:namespace` | 5.1 Property의 Namespace 묶음 (같은 속성) |
| RViz 설정 | `visualize_sensors.rviz` | `nova_carter_sensors.rviz` (같은 Fixed Frame, 점구름만) |
| 추가 | — | 13-5 Python `og.Controller.edit` |

- 실습 파일(day13_[labs.zip](http://labs.zip/)): `nova_carter_sensors.rviz`(13-2·13-3), `build_carter_ros_graphs.py`(13-5). 에셋 zip은 공식 주소에서 받는다.

### 문제 해결

강의자료에 나온 주의점을 미리 모아 둔다(아직 직접 겪지는 않음).

| 증상 | 원인 | 해결 |
| --- | --- | --- |
| ROS 2 Bridge가 깨짐 | Isaac Sim 터미널에서 `/opt/ros/jazzy`를 source해 Python 3.11과 3.12가 섞임 | Isaac Sim 터미널은 Bridge 환경 변수만, ROS 2는 다른 터미널 |
| 서비스·토픽이 안 보임 | ROS_DOMAIN_ID가 터미널마다 다름, Play 안 함 | 모든 터미널에 같은 값, Play 후 확인 |
| j를 누르면 오른쪽으로 돎 | 5.1 대화상자가 Make Array에 [오른쪽, 왼쪽]으로 넣음 | input0 = joint_wheel_left, input1 = joint_wheel_right |
| teleop 키를 떼도 로봇이 계속 감 | 그래프가 마지막 명령을 계속 씀 | k(멈춤) |
| 한 명령에 두 로봇이 같이 움직임 | 복제본에 Namespace carter1이 그대로 복사됨 | 두 번째 로봇을 carter2로 |
| RViz Global Status가 빨강 | TF에 front_3d_lidar 좌표계가 없음 | 오늘은 무시 (점구름은 Fixed Frame과 같아 보임). 다음 강의에서 URDF로 |
| 점구름 원이 끊겨 보이고 hz가 약 65 | Helper가 프레임마다 부분만 보냄 | RTX Lidar Helper의 Publish Full Scan |
| 처음부터 다시 하고 싶음 | Starting_Point 파일을 덮어썼음 | zip을 다시 풀기, 또는 Backup 완성본 |

### 내 메모 (RemNote)

휴가로 불참한 날이라 12월 4일 RemNote 데일리 문서가 없다. 자습하면서 적은 메모가 있으면 나중에 여기에 더한다.

### 복습 질문

> [!question]- Q1. RTX 라이다는 PhysX 라이다와 무엇이 다른가?
> PhysX 라이다는 물리 엔진으로 광선을 쏴 충돌 모양만 보고, RTX 라이다는 RTX 렌더러가 카메라처럼 렌더링해 재질·반사까지 반영한다. 그래서 그래프에 Create Render Product 노드가 들어간다.

> [!question]- Q2. 라이다 그래프를 굳이 라이다 prim(XT_32) 아래에 만드는 이유는?
> XT_32에 붙일 네임스페이스(xt_32)가 그 아래 모든 ROS 2 노드의 토픽에 자동으로 붙기 때문이다. 그래서 로봇 네임스페이스와 이어 붙어 `/carter1/xt_32/point_cloud`가 된다.

> [!question]- Q3. Reset Time On Stop을 켜는 이유는?
> Stop할 때마다 시뮬레이션 시각을 0으로 되돌려, 시험을 여러 번 되풀이할 때 매번 같은 시각에서 시작해 결과를 비교할 수 있게 한다.

> [!question]- Q4. 5.1의 Differential Controller 대화상자로 만든 뒤 Make Array를 고쳐야 하는 이유는?
> 노드의 velocityCommand는 [왼쪽, 오른쪽] 순서인데 대화상자는 Make Array에 [오른쪽, 왼쪽]으로 넣는다. 앞뒤는 같지만 회전이 반대가 되므로 input0 = joint_wheel_left, input1 = joint_wheel_right로 고친다.

> [!question]- Q5. Twist에서 Break 3-Vector를 두 개 쓰는 이유와, 각각에서 어느 값을 쓰나?
> linear와 angular가 각각 (x, y, z) 벡터라서 따로 나눠야 한다. 차동 구동은 linear에서 x(앞뒤), angular에서 z(제자리 회전)만 쓴다.

> [!question]- Q6. 같은 로봇을 두 대 넣을 때 네임스페이스가 없으면 어떻게 되고, Duplicate 후 꼭 해야 할 일은?
> 둘 다 `/cmd_vel`을 듣고 `/odom`을 보내 한 명령에 둘 다 움직이고 오도메트리가 섞인다. 복제본에는 carter1이 그대로 복사되므로 carter2로 바꿔야 한다.

> [!question]- Q7. og.Controller.edit의 세 가지 키는 GUI의 어떤 동작과 대응하나?
> CREATE_NODES = 노드 끌어 놓기, CONNECT = 출력 점에서 입력 점으로 잇기, SET_VALUES = Property 칸에 값 넣기. graph_path와 evaluator_name "execution"은 Action Graph를 그 경로에 만드는 것.

### 다음에 할 것

- [ ] 자습: 에셋 zip 두 개 받기 · 풀기, Isaac Sim을 Bridge + Sim Control로 띄우고 서비스 목록 확인 (13-1)
- [ ] 자습: RTX 라이다 그래프 → `nova_carter_ROS.usd` 저장, RViz로 점구름 확인 (13-2)
- [ ] 자습: Twist 구동 그래프 + Make Array 순서 고치기, teleop으로 i·j 확인 (13-3)
- [ ] 자습: 네임스페이스 + 창고에 로봇 두 대, carter2에만 명령 (13-4) — **다음 강의 전 필수** (안 되면 Backup/warehouse_test_scene.usd)
- [ ] 자습: `build_carter_ros_graphs.py` 실행 (13-5)
- [ ] 해 볼 것: `--robot_ns carter1`을 주고 만든 파일의 토픽이 모두 `/carter1/…`인지
- [ ] 해 볼 것: SET_VALUES에 `PointCloudPublish.inputs:fullScan = True`를 넣고 `ros2 topic hz /xt_32/point_cloud`가 약 10 Hz로 바뀌는지
- [ ] 해 볼 것: Odometry Publisher·Joint States 대화상자가 만드는 그래프를 og.Controller.edit로 적어 원본의 ROS_Odometry와 비교
- [ ] 퀴즈 (13-6)
- [ ] 다음 강의(강사 14일차): 오늘의 창고 장면을 Simulation Interfaces 서비스로 불러오고 · 물체 소환 · 단계별 진행, Nav2로 두 로봇 자율주행해 시험을 자동 판정

### 이날 배운 것의 의미

- **로봇 하나에서 로봇 여러 대로:** 지금까지는 장면에 로봇이 한 대였다. 네임스페이스 하나로 같은 로봇·같은 소프트웨어를 여러 벌 띄울 수 있게 되면서, 창고 플릿 같은 다중 로봇 시나리오를 시험할 준비가 됐다.
- **Nav2를 붙일 수 있는 로봇 완성:** 점구름(보기) + `/cmd_vel`(움직이기) + `/odom`·TF·`/joint_states`(내 상태) + `/clock`(시간)이 모두 표준 ROS 2 토픽으로 나온다. 자율주행 소프트웨어가 요구하는 입출력이 다 갖춰진 셈이다. (보충)
- **도구를 쓰되 읽고 확인한다:** 단축 도구는 빠르지만 바퀴 순서처럼 틀린 값을 넣을 수 있다. 1주차부터 세 번째 만나는 문제라, '명령하고 결과를 확인한다'는 습관이 시뮬레이터 작업의 기본임을 다시 보여 준다.
- **자동화로 가는 다리:** 그래프·네임스페이스를 Python으로 만들 수 있게 되면서, 다음 강의의 'Simulation Interfaces로 장면을 조작하고 Nav2 결과를 자동 판정하는 SIL 시험'으로 바로 이어진다. SIL이 수동 시험에서 반복 가능한 자동 시험으로 바뀌는 지점이다.
