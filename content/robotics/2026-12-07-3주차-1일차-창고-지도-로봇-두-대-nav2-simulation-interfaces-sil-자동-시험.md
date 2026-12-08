---
title: "3주차 · 1일차 · 창고 지도·로봇 두 대 Nav2·Simulation Interfaces·SIL 자동 시험"
date: 2026-12-07
description: "Isaac Sim Occupancy Map으로 창고 지도를 만들고, 네임스페이스로 나눈 두 Nova Carter에 Nav2를 한 벌씩 띄워 자율주행했으며, Simulation Interfaces 표준 서비스로 시뮬레이터를 조종하고, 둘을 Python으로 묶어 '큐브를 싣고 목적지까지' SIL 자동 시험으로 통과율을 냈다."
tags:
  - "ROS-2"
  - "ROS-2-+-Isaac-ROS"
notion_id: 42f47b7c-c0d4-81e4-a115-cbe753464f36
---

> 1일차 · Scalable Multi-Robot Scene Workflows Using ROS Simulation Interfaces Standard in Isaac Sim (S-OV-39) M5~M8 · Challenge

지난 강의(2주차 5일차)에 만든 창고 장면(로봇 두 대, carter1·carter2)을 실제로 달리게 했다. Isaac Sim이 장면의 충돌체로 Nav2용 지도를 바로 계산하고, 로봇마다 Nav2를 한 벌씩 띄워 동시에 자율주행했다. 이어서 ROS 2 표준 서비스(Simulation Interfaces)로 시뮬레이터를 조종(세계 불러오기·물체 소환·위치 읽기/쓰기·단계 진행)하고, 둘을 Python 스크립트로 묶어 사람이 손대지 않는 SIL 자동 시험으로 통과율을 냈다.

### 학습 목표

공식 과정 S-OV-39 (DLI 판 본문 비공개 → 공개 ROSCon 2025 다중 로봇 랩을 Jazzy로)

| 절 | 공식 모듈 | 하는 일 |
| --- | --- | --- |
| 14-1 | M5 | Occupancy Map으로 창고 지도 만들기 |
| 14-2 | M7~M8 | 로봇 두 대 Nav2 자율주행 |
| 14-3 | M6 | Simulation Interfaces로 시뮬레이터 조종 |
| 14-4 | M7 | SIL 자동 시험 — 큐브를 싣고 목적지까지 |
| 14-5 | Challenge | 챌린지 · 정리 |

이어지는 내용: [2주차 · 5일차 · Nova Carter ROS 2 그래프: RTX 라이다·Twist 구동·네임스페이스로 로봇 두 대](https://app.notion.com/p/42f47b7cc0d481968106d7d602de9a4b) (휴가로 불참 — 오늘 실습은 그날 만든 `warehouse_test_scene.usd`가 필요. 없으면 `Backup/` 완성본)

### 핵심 개념

#### Occupancy Map (점유 격자 지도)

- Nav2가 쓰는 2D 지도. 원래는 로봇을 몰며 SLAM으로 만들지만, 시뮬레이터는 장면의 모든 충돌체를 알고 있어 계산으로 바로 만든다.
- 칸 색: 검정 = 막힘(벽·선반·상자), 흰색 = 비어 있음, 회색 = 모름(지도 바깥).
- 지도는 움직이지 않는 것(벽·선반)만으로 만든다. 로봇이 서 있던 자리가 지도에서 막혀 있으면 출발하자마자 "장애물 안에 있다"가 된다.

#### 로봇마다 Nav2 한 벌

| 구성 요소 | 하는 일 |
| --- | --- |
| map_server | 지도(yaml + png)를 읽어 제공 |
| AMCL | 라이다 스캔을 지도와 맞춰 위치 추정 |
| planner | 전역 경로 계획 (출발 → 목표) |
| controller | 경로 따라가기 = 지역 계획 (DWB) |
| bt_navigator | 행동 트리로 전체 흐름 관리 |

- 로봇마다 같은 네임스페이스(`carter1`·`carter2`)로 띄운다. 토픽·TF가 나뉘어 있어 두 로봇이 동시에 각자의 Nav2로 움직인다.
- AMCL은 2D 스캔을 쓰므로 `pointcloud_to_laserscan`이 3D 점구름의 한 층(높이 −0.2 ~ 0.1 m)을 잘라 `/carterN/scan`으로 바꾼다.
- Jazzy용 Nova Carter 설명 패키지가 없어 라이다 정적 TF 하나(base_link → front_3d_lidar)로 대신한다.
- `fastdds.xml`(UDP만 사용)을 Isaac Sim·Nav2·시험 터미널 모두에 꼭 준다.

#### Simulation Interfaces

- ROS 2에서 시뮬레이터를 다루는 표준 서비스·액션 모음(`simulation_interfaces` 패키지, ROS 2 커뮤니티 표준). 시뮬레이터 종류와 상관없이 같은 메시지 → 같은 시험 코드를 Gazebo 등에도 쓸 수 있음(이식성).
- Isaac Sim은 Sim Control 확장(`isaacsim.ros2.sim_control`)이 구현. `--/isaac/startup/ros_sim_control_extension=True`로 켬다.
- world = USD 파일 하나로 정의된 전체 장면(한 번에 하나), entity = 세계 안의 개별 물체 = USD prim 하나.

| 서비스 · 액션 | 하는 일 |
| --- | --- |
| `/get_simulator_features` | 지원 기능 목록 (0 = SPAWNING, 1 = DELETING, 10 = ENTITY_STATE_GETTING, 11 = ENTITY_STATE_SETTING …) |
| `/load_world` · `/unload_world` · `/get_current_world` | 세계 불러오기 · 닫기 · 정보 |
| `/set_simulation_state` · `/get_simulation_state` | 0 정지 · 1 재생 · 2 일시정지 |
| `/spawn_entity` · `/delete_entity` | 물체 소환 · 지우기 |
| `/get_entities` · `/get_entity_state` · `/set_entity_state` | 목록 · 자세+속도 읽기 · 쓰기 |
| `/reset_simulation` | 처음 상태로 (소환한 물체는 지워짐, 시계도 0으로) |
| `/step_simulation` · `/simulate_steps`(액션) | 정한 프레임 수만큼만 진행 |

- 모든 응답에 `result`(1 = OK)가 있다. 스크립트에서 항상 확인한다.

#### SIL 자동 시험의 뼈대

처음 상태로 → 조건 만들기(소환·위치, 랜덤화) → 실행(Nav2) → 상태를 읽어 판정 → 되풀이해 통과율. '처음 상태'에는 시뮬레이터뿐 아니라 시험 대상 소프트웨어(Nav2)의 상태도 들어간다.

### 실습 / 코드

#### 1. 창고 지도 만들기 — Occupancy Map (14-1)

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** Nav2가 어디로 다닐 수 있는지 알려면 지도가 필요하다. 시뮬레이터는 충돌체를 모두 알기 때문에 SLAM으로 돌아다니지 않고 버튼 하나로 정확한 지도를 만든다.
> - **실제로는:** 실제 창고에서는 로봇을 몰며 SLAM으로 지도를 만들고, 지도가 현실과 다르면 위치추정이 흔들린다. 디지털 트윈이 정확하면 현장에 가기 전에 지도와 Nav2 설정을 미리 준비할 수 있다. (보충)
> - **확인한 것:** 로봇·테이블까지 찍히면 안 되므로 Deactivate하고 다시 계산했다. 그 결과 공식 지도와 1.3 %만 다르고, YAML 숫자는 같았다 — 공식 지도도 이 도구로 만든 것.

```bash
cd ~/nvidia_dli/isaacsim
export ROS_DISTRO=jazzy RMW_IMPLEMENTATION=rmw_fastrtps_cpp
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$HOME/nvidia_dli/isaacsim/exts/isaacsim.ros2.bridge/jazzy/lib
./isaac-sim.sh --/isaac/startup/ros_sim_control_extension=True
# Starting_Point/warehouse_test_scene.usd (로봇 두 대가 들어 있는 것) 열기
```

1. Tools > Robotics > Occupancy Map → 아래쪽에 Occupancy Map 탭.
1. 범위·칸 크기:

| 칸 | 값 | 뜻 |
| --- | --- | --- |
| Origin | (0, 0, 0) | 기준점 |
| Upper Bound | (12, 20.8, 0.6) | +x·+y 끝, 높이 위 끝 0.6 m |
| Lower Bound | (−12, −18, 0.1) | −x·−y 끝, 높이 아래 끝 0.1 m |
| Cell Size | 0.05 | 한 칸 = 5 cm |

- 높이 0.1 ~ 0.6 m만 장애물로 친다: 바닥(0 m)은 빼고 로봇 몸통·라이다가 보는 높이까지. 이 값으로 공식 지도와 같은 크기(479 × 776 칸)·같은 원점.
- Use PhysX Collision Geometry(기본 켜짐): 보이는 모양이 아니라 충돌체 모양으로 계산.

1. CALCULATE → VISUALIZE IMAGE → Coordinate Type = ROS Occupancy Map Parameters File (YAML), Rotate Image 180(기본 = ROS 방향) → YAML을 복사해 저장, Save Image.

```yaml
image: warehouse_test_scene.png       # 저장할 그림 이름으로
resolution: 0.05
origin: [-11.975, -17.975, 0.0000]   # 그림 왼쪽 아래 칸의 세계 좌표
negate: 0
occupied_thresh: 0.65
free_thresh: 0.196
```

1. **움직이는 물체는 빼고**: 로봇 두 대·테이블 선택 → 우클릭 > Deactivate(지우지 않고 잠시 끔) → 다시 CALCULATE → VISUALIZE IMAGE → `warehouse_map_clean.png`로 저장하고 YAML의 `image:`를 그 이름으로. 끝나면 Activate, 장면은 저장하지 않음.

```bash
# 실습은 공식 지도(warehouse_test_scene.yaml/png)를 쓰지만, 직접 만든 지도로 바꿔도 됨
ros2 launch multi_carter_nav2.launch.py map:=$HOME/nvidia_dli/work/day14/map/warehouse_map_clean.yaml
```

#### 2. 로봇 두 대 Nav2 자율주행 (14-2)

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 지난 시간에 네임스페이스로 나눈 두 로봇에 실제 자율주행 소프트웨어(Nav2)를 한 벌씩 붙여, 동시에 각자 목적지로 보낸다. 1주차 1일차에 구경만 했던 Nav2 데모를 이번엔 내가 만든 로봇·장면에서 띄운다.
> - **실제로는:** 창고의 여러 AMR도 로봇마다 네임스페이스를 나눌 Nav2를 띄운다. 같은 파라미터 틀에 로봇 이름만 바꿔 쓰는 방식이 로봇 수가 늘어도 관리를 쉽게 한다. (보충)
> - **확인한 것:** 두 로봇이 동시에 각자 Nav2로 움직이고, 남은 거리 0.24 m(허용 오차 0.25 m 안)에서 도착으로 판정된다.

```bash
# 터미널 1: Isaac Sim — warehouse_test_scene.usd 열고 Play
cd ~/nvidia_dli/isaacsim
export ROS_DISTRO=jazzy RMW_IMPLEMENTATION=rmw_fastrtps_cpp
export FASTRTPS_DEFAULT_PROFILES_FILE=~/nvidia_dli/day14/labs/fastdds.xml
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$HOME/nvidia_dli/isaacsim/exts/isaacsim.ros2.bridge/jazzy/lib
./isaac-sim.sh --/isaac/startup/ros_sim_control_extension=True

# 터미널 2: Nav2 두 세트 ("Managed nodes are active" 4번 = carter1·carter2 × localization·navigation, RViz 두 창)
source /opt/ros/jazzy/setup.bash
export FASTRTPS_DEFAULT_PROFILES_FILE=~/nvidia_dli/day14/labs/fastdds.xml
cd ~/nvidia_dli/day14/labs
ros2 launch multi_carter_nav2.launch.py
```

- 각 RViz에서 Nav2 Goal 도구 → 목적지를 누르고(자리) 끌어서(도착 방향) → 경로가 생기고 출발. carter2는 (7, 10)으로.
- 도착 확인: `Feedback: reached`, Distance remaining 0.24 m.
- Isaac Sim에서 로봇의 `third_person_view_cam`으로 따라가 볼 수 있다.
- 끝낼 때 터미널 2에서 Ctrl+C 한 번 (다음 절 전에 Nav2를 끔).

#### 3. Simulation Interfaces — ROS 2로 시뮬레이터 조종 (14-3)

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 사람이 GUI로 하던 일(장면 열기·물체 넣기·옮기기·재생/정지)을 ROS 2 서비스 호출로 바꾼다. 그래야 프로그램이 시뮬레이터를 마음대로 조작하는 자동 시험을 만들 수 있다.
> - **실제로는:** 표준 인터페이스라 같은 시험 코드를 Isaac Sim·Gazebo 등 다른 시뮬레이터에도 쓸 수 있다. CI에서 코드가 바뀔 때마다 시뮬레이션 시험을 돌리는 판의 바탕이다. (보충)
> - **확인한 것:** 소환에는 네임스페이스도 줄 수 있고(limo1), 관절 로봇이 아닌 물체는 상태 쓰기로 위치와 속도를 바로 바꿀 수 있다. 리셋은 시계를 0으로 되돌린다 — 다음 실습에서 문제가 되는 점. 일시정지 후 N 프레임 진행은 시험을 결정적으로 만드는 도구다.

```bash
# 터미널 (ROS 2). Isaac Sim은 Sim Control을 켜고 실행, 14-2의 Nav2는 끔
source /opt/ros/jazzy/setup.bash
export FASTRTPS_DEFAULT_PROFILES_FILE=~/nvidia_dli/day14/labs/fastdds.xml
export ROSCON25_ASSET_PATH=~/nvidia_dli/sim_interfaces_assets/      # 공식 랩 명령을 그대로 쓰려고 (끝에 /)

ros2 service call /get_simulator_features simulation_interfaces/srv/GetSimulatorFeatures
ros2 interface show simulation_interfaces/msg/SimulatorFeatures       # 숫자의 뜻

# 세계 불러오기 (먼저 정지)
ros2 service call /set_simulation_state simulation_interfaces/srv/SetSimulationState "{state: {state: 0}}"
ros2 service call /load_world simulation_interfaces/srv/LoadWorld \
  "{uri: '${ROSCON25_ASSET_PATH}Starting_Point/Empty_Warehouse_Scene.usd'}"
ros2 service call /get_current_world simulation_interfaces/srv/GetCurrentWorld

# 재생 → 큐브 소환 (3개까지 해 보기)
ros2 service call /set_simulation_state simulation_interfaces/srv/SetSimulationState "{state: {state: 1}}"
ros2 service call /spawn_entity simulation_interfaces/srv/SpawnEntity "{name: '/my_nvidia_cube', allow_renaming: true, \
  uri: '${ROSCON25_ASSET_PATH}nvidia_cube/nvidia_cube.usd', \
  initial_pose: {pose: {position: {x: 3.0, y: 2.0, z: 2.0}, orientation: {w: 1.0}}}}"

# 네임스페이스가 적용된 limo 로봇 소환
ros2 service call /spawn_entity simulation_interfaces/srv/SpawnEntity "{name: 'my_cute_limo', entity_namespace: 'limo1', \
  allow_renaming: true, uri: '${ROSCON25_ASSET_PATH}limo/limo_ROS.usd', \
  initial_pose: {pose: {position: {x: 0.0, y: 1.0, z: 0.0}, orientation: {w: 1.0}}}}"
ros2 topic list | grep limo

# 목록·상태 (filter는 정규식. 엔티티 = prim이라 큐브 안의 재질 prim까지 나옴)
ros2 service call /get_entities simulation_interfaces/srv/GetEntities "{filters: {filter: 'cube|limo'}}"
ros2 service call /get_entity_state simulation_interfaces/srv/GetEntityState "{entity: '/my_nvidia_cube'}"

# 상태 쓰기 — 큐브를 옮기고 밀기
ros2 service call /set_entity_state simulation_interfaces/srv/SetEntityState "{entity: '/my_nvidia_cube', state: { \
  header: {frame_id: 'world'}, pose: {position: {x: 4.0, y: 2.0, z: 2.0}, orientation: {w: 1.0}}, \
  twist: {linear: {x: 1.0}, angular: {z: 1.5}}}}"

# limo 운전
ros2 topic pub --times 30 --rate 10 /limo1/cmd_vel geometry_msgs/msg/Twist '{linear: {x: 0.3}}'

# 리셋 (Simulation Interfaces로 소환한 것만 지움, GUI로 넣은 물체는 남음, 시계 0으로)
ros2 service call /reset_simulation simulation_interfaces/srv/ResetSimulation

# 일시정지 → 120 프레임만 진행 (일시정지 상태에서만. 끝나면 다시 일시정지)
ros2 service call /set_simulation_state simulation_interfaces/srv/SetSimulationState "{state: {state: 2}}"
ros2 action send_goal /simulate_steps simulation_interfaces/action/SimulateSteps "{steps: 120}" --feedback

# 세계 닫기
ros2 service call /unload_world simulation_interfaces/srv/UnloadWorld
```

- 시험 스크립트가 할 일 = 이 서비스들을 순서대로 부르는 것: 세계 → 조건(소환·위치) → 실행 → 상태를 읽어 판정 → 처음으로.

#### 4. SIL 자동 시험 — 큐브를 싣고 목적지까지 (14-4)

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** Nav2(14-2)와 Simulation Interfaces(14-3)를 스크립트 하나로 묶어, 사람이 손대지 않고 같은 시험을 여러 번 돌려 통과율을 낸다. SIL이 '한 번 해 보기'에서 '숫자로 판정하는 시험'이 되는 단계다.
> - **실제로는:** 로봇 회사는 파라미터나 코드를 바꿀 때마다 이런 회귀 시험을 수백 번 돌려 통과율이 떨어지지 않았는지 확인한다. 현장에서 처음 발견하면 비싼 문제를 책상에서 잡는 방법이다. (보충)
> - **확인한 것:** 큐브는 세 번 모두 상자 안에 남았고, 실패는 주행 쪽이었다. (4, 12)로 가는 좁은 통로에서 DWB가 궁적을 못 찾았다 — RViz로 한두 번 해 보면 지나칠 '가끔 실패하는 길'을 반복 시험이 숫자로 드러냈다.

시험 내용: carter1의 앞 상자에 큐브를 싣고 → Nav2로 목적지까지 → 큐브가 상자 안에 남아 있고 도착했으면 PASS.

|   | 공식 랩 (M7 · Challenge) | 이 과정 |
| --- | --- | --- |
| 스크립트 | `workshop_learning_script.py` (약 900줄, 주석을 풀어 가며 완성) | `sil_delivery_test.py` (약 180줄, 같은 생각으로 새로 씀) |
| 시나리오 | carter1이 테이블로 → limo가 큐브를 밀어 carter 상자에 떨어뜨림 → 내려놓는 곳으로 | 큐브를 상자에 바로 소환 → 목적지로 → 큐브 확인 |
| 도우미 | `TestContext` 클래스 | `SilTest` 클래스 |
| 판정 | 큐브 위치 감시 | 큐브–상자 거리 < 0.25 m, 높이 확인 + Nav2 성공 |

```python
# 서비스·액션 클라이언트 (14-3에서 터미널로 부른 것을 Python으로)
self.cli = {n: self.create_client(t, n) for n, t in
            [("get_entity_state", GetEntityState), ("set_entity_state", SetEntityState),
             ("spawn_entity", SpawnEntity), ("delete_entity", DeleteEntity)]}
self.nav = ActionClient(self, NavigateToPose, f"/{robot}/navigate_to_pose")   # RViz의 Nav2 Goal과 같은 액션
self.init_pub = self.create_publisher(PoseWithCovarianceStamped, f"/{robot}/initialpose", 10)

# 응답 확인 — RESULT_OK가 아니면 바로 멈춤 (조용히 실패한 채 넘어가면 판정이 엉터리)
res = fut.result()
if res is None or res.result.result != Result.RESULT_OK:
    raise RuntimeError(f"/{name} 실패: ...")

# ① 처음 상태로: 큐브 지우고 로봇을 출발점으로 순간이동 (맨 위 Xform이 아니라 chassis_link!)
if self.cube:
    self.call("delete_entity", DeleteEntity.Request(entity=self.cube))
req = SetEntityState.Request(entity=ROBOTS[self.robot]["prim"] + "/chassis_link")
...
self.call("set_entity_state", req)          # twist는 0 → 멈춘 채로

# ② Nav2 맞추기: AMCL에 새 위치를 알리고, 지난 시험의 코스트맵 흔적 지우기
self.set_initial_pose()      # /carter1/initialpose ← 출발점 (-4, -4, 90°)
self.clear_costmaps()        # local·global clear_entirely

# ③ 조건: 상자(small_KLT) 위치를 읽고 25 cm 위에서 큐브를 떨어뜨림 (--offset만큼 랜덤화)
bx, by, bz = self.pose(ROBOTS[self.robot]["prim"] + "/small_KLT")
req = SpawnEntity.Request(name="/sil_cube", allow_renaming=True, uri=CUBE_USD)
req.initial_pose.pose.position.x = bx + rng.uniform(-offset, offset)
...
req.initial_pose.pose.position.z = bz + 0.25

# ④ 실행 · ⑤ 판정
ok_nav, why, dt = self.navigate(*goal)       # status 4 = SUCCEEDED
d = math.hypot(cx - bx, cy - by)
in_bin = d < 0.25 and cz > bz - 0.15
r["pass"] = ok_nav and in_bin
```

```bash
# 준비: 14-2와 같이 Isaac Sim(창고 장면 Play) + Nav2
ros2 launch multi_carter_nav2.launch.py use_rviz:=false

# 터미널 3: 시험 (목적지는 시험마다 GOALS의 다음 것: (-4, 8) · (-1.5, -8) · (4, 12))
source /opt/ros/jazzy/setup.bash
export FASTRTPS_DEFAULT_PROFILES_FILE=~/nvidia_dli/day14/labs/fastdds.xml
mkdir -p ~/nvidia_dli/work/day14 && cd ~/nvidia_dli/work/day14
python3 ~/nvidia_dli/day14/labs/sil_delivery_test.py --robot carter1 --trials 3
```

| 시험 (강사 PC) | 목적지 | Nav2 | 시간 | 큐브–상자 | 판정 |
| --- | --- | --- | --- | --- | --- |
| 1 | (−4, 8) | 성공 (4) | 19.6 s | 0.04 m | PASS |
| 2 | (−1.5, −8) | 성공 (4) | 13.8 s | 0.03 m | PASS |
| 3 | (4, 12) | 중단 (6) | 39.5 s | 0.01 m | FAIL |

- 실패 원인(Nav2 로그): `Controller patience exceeded` → `Resulting plan has 0 poses in it` → `Goal failed`. 가운데 상자 줄 옆 좁은 통로에서 로봇이 상자 쪽 비용 띠 안으로 들어가 지역 계획기(DWB)가 갈 수 있는 궤적을 못 찾음. 같은 시험 4번에서 (4, 12)는 1번 성공, 3번 실패.
- `--offset 0.25`(큐브를 최대 25 cm 흔들어 소환)로도 3/3 PASS(최대 0.12 m) — 상자 벽이 받아 줌.

**처음에** `/reset_simulation`**을 썼다가 바꾼 이유**

- 처음엔 ①을 `/reset_simulation` 한 번으로 했다. 처음 두 번은 3/3이었지만 이어서 두 번은 1/3 — 잘 되던 (−4, 8)까지 실패.
- 리셋은 시뮬레이션 시계를 0으로 되돌린다. 계속 떠 있는 Nav2는 시간이 거꾸로 가는 것을 겪는다: 리셋마다 `[tf2_buffer]: Detected jump back in time. Clearing TF buffer.`가 노드마다(네 번 실행에 240줄). 코스트맵을 비워도 나아지지 않음.
- 그래서 시계는 그대로 두고 로봇만 옮기고 물체만 지우는 방식으로 바꿈. 공식 랩 스크립트도 로봇을 리셋하지 않고 큐브만 `set_entity_state`로 옮긴다.
- 교훈: SIL 시험의 "처음 상태로"는 시뮬레이터만이 아니라 시험 대상 소프트웨어(Nav2)의 상태까지 맞춰야 한다.

### 환경 메모

| 항목 | 공식 과정 | 이 과정 |
| --- | --- | --- |
| 범위 (S-OV-39 M4~M10) | DLI 판: Franka 설정 · 지도 · 환경 · ROS ws · Nav2 · MoveIt2 · Challenge (본문 비공개) | 공개 ROSCon 2025 랩: 지도(Occupancy Map로 재현) · Nav2 · Simulation Interfaces · SIL 시험 · Challenge |
| ROS 2 | Humble | Jazzy |
| 로봇 설명 | `ros-humble-nova-carter-description` | 없음 → 정적 TF (base_link → front_3d_lidar) |
| 워크스페이스 | `sim_control_script_and_carter_ws/ros_ws` colcon 빌드 | 빌드 없음 — launch 파일 하나 + 파라미터 |
| Nav2 launch · 파라미터 | `multiple_robot_carter_navigation_warehouse.launch.py`, 파라미터 두 개(Humble 형식) | `multi_carter_nav2.launch.py`  • 틀 `carter_nav2_params.yaml` 하나(Jazzy 형식, `@ROBOT@`만 바꿔 씀) |
| 시험 스크립트 | `workshop_learning_script.py` (limo가 큐브를 밀어 넣음) | `sil_delivery_test.py` (큐브를 상자에 소환, 로봇 순간이동으로 되돌림) |
| RViz | ThirdPersonFollower 시점 | TopDownOrtho(위에서), RobotModel 끔 |

- DLI 판의 Franka·MoveIt2 모듈(M4·M9)은 본문이 공개되지 않아, 로봇팔 경로 계획은 다음 강의(cuMotion · Pick and Place)에서 다룬다.
- 실습 파일(day14_[labs.zip](http://labs.zip/)): `multi_carter_nav2.launch.py`, `carter_nav2_params.yaml`, `carter_navigation_namespaced.rviz`, `warehouse_test_scene.yaml`·`.png`(공식 지도), `fastdds.xml`, `sil_delivery_test.py`.

### 문제 해결

| 증상 | 원인 | 해결 |
| --- | --- | --- |
| 로봇이 출발하자마자 "장애물 안에 있음" | 지도에 로봇·테이블까지 찍힘 | 움직이는 물체를 Deactivate하고 지도 다시 계산 |
| Nav2·Isaac Sim 통신이 불안정 | DDS 설정 차이 | 모든 터미널에 `FASTRTPS_DEFAULT_PROFILES_FILE=.../fastdds.xml` (UDP만) |
| `Entity doesn't have rigid body API, only position and orientation were set.`, 로봇이 안 옮겨짐 | 관절 로봇의 맨 위 Xform(`/World/nova_carter_ROS_1`)에 상태를 줌 | 물리 몸통 `.../chassis_link`에 `set_entity_state` |
| 순간이동 후 Nav2가 엉뚱하게 주행 | Nav2(AMCL)는 로봇이 옮겨진 걸 모름, 코스트맵에 지난 흔적 | `/carterN/initialpose`  • local·global 코스트맵 비우기 |
| `Detected jump back in time. Clearing TF buffer.`, 시험 통과율 급락 | `/reset_simulation`이 시계를 0으로 되돌림 | 리셋 대신 로봇 순간이동 + 물체 삭제 |
| (4, 12) 목적지가 가끔 실패 (`Controller patience exceeded`) | 좁은 통로에서 비용 띠 안으로 들어가 DWB가 궤적을 못 찾음 | `inflation_radius`·`footprint_padding` 조정 후 다시 시험 (해 볼 것) |
| `/simulate_steps`가 안 됨 | 재생 중에 호출 | 먼저 `state: 2`(일시정지) |

### 내 메모 (RemNote)

[RemNote 12월 7일 데일리 문서](https://www.remnote.com/w/6ad729eabbafaa9b9157b9c2/December-7th-2026-C40yNyWCvs37JwYpp)에 적어 둔 메모를 옮기고, 틀린 부분은 고쳤다(아래 '고친 내용' 참고).

**자율주행**

- namespace : 토픽·TF 이름 앞에 `/carter1/`처럼 이름표를 붙여, 같은 로봇·같은 Nav2를 여러 벌 띄워도 섞이지 않게 나눔
- Local 경로, Global 경로 계산
  - Global 경로 : 지도(global costmap) 전체를 보고 출발점에서 목표까지 전체 길을 계획 (planner)
  - Local 경로 : 목표를 향해 이동할 때 계속해서 Local 경로를 구해 도중에 생긴 장애물 피함 (controller, 오늘은 DWB)
  - odom topic(바퀴 오도메트리)으로 짧은 시간의 움직임을 계속 추정하고, AMCL이 라이다 스캔을 지도와 맞춰 쌓인 오차를 보정함
- 평소에는 네비게이션 알고리즘으로 코스트맵을 이용해 주행 ⇒ 협로주행이나 도킹 상태로 돌입해야 한다 ⇒ 주행 알고리즘을 분기를 나누든지 해서 주행 방식을 바꿀 수 있다 (Nav2에서는 행동 트리(bt_navigator)가 이런 분기를 맡음)
- footprint : 로봇 몸체의 외곽 모양(크기). 코스트맵은 이 모양으로 충돌을 판단하고, 장애물과 더 떨어져 다니게 하는 여유 범위는 `footprint_padding`·`inflation_radius`로 준다

**고친 내용**

| 원래 메모 | 고친 것 | 이유 |
| --- | --- | --- |
| namespace : (비어 있음) | 뜻 채움 | 설명이 없었음 |
| Global 경로 (제목만) | 뜻 채움 | Local만 설명돼 있었음 |
| odom topic을 이용해 자기 위치 계속 추정 | 오도메트리 + AMCL 보정 | 오도메트리만으로는 오차가 쌓임(1주차 1일차 실습 ①). Nav2는 AMCL이 지도와 맞춰 고침 |
| footprint : 충돌을 피하기 위해 설정해둔 범위 | 로봇 몸체 외곽 모양 | 여유 범위는 footprint가 아니라 footprint_padding·inflation_radius(비용 띠) |
| 협로주행·도킹 분기 | Nav2의 해당 구성 보충 | 틀린 건 아니지만 어디서 하는지 덧붙임 |

### 복습 질문

> [!question]- Q1. Isaac Sim은 어떻게 SLAM 없이 지도를 만들고, 로봇·테이블을 빼고 만드는 이유는?
> 장면의 모든 충돌체를 알고 있어 정해진 높이(0.1~0.6 m) 안의 것을 계산으로 칸에 찍는다. 지도에 로봇이 있던 자리가 막혀 있으면 출발하자마자 장애물 안에 있는 것이 되고, 테이블은 나중에 옮길 물체라 뺀다.

> [!question]- Q2. AMCL이 쓰는 `/carterN/scan`은 어디서 오나?
> AMCL은 2D 스캔을 쓰므로 pointcloud_to_laserscan이 3D 점구름의 한 층(높이 −0.2 ~ 0.1 m)을 잘라 만든다.

> [!question]- Q3. Simulation Interfaces가 '표준'이라는 것의 장점은?
> 시뮬레이터 종류와 상관없이 같은 ROS 2 메시지로 세계·물체·재생을 다루므로, 같은 시험 코드를 Isaac Sim·Gazebo 등에 그대로 쓸 수 있다(이식성).

> [!question]- Q4. 로봇을 순간이동할 때 맨 위 Xform이 아니라 chassis_link에 set_entity_state를 주는 이유는?
> 관절 로봇은 물리 몸통(강체)이 chassis_link다. 맨 위 Xform에 주면 "rigid body API가 없다"며 로봇이 움직이지 않는다.

> [!question]- Q5. 시험 사이에 `/reset_simulation`을 쓰면 왜 통과율이 떨어졌나?
> 리셋이 시뮬레이션 시계를 0으로 되돌려, 계속 떠 있는 Nav2가 시간이 거꾸로 가는 것을 겪고 TF 버퍼를 비우기 때문이다. 시계는 두고 로봇만 옮기고 물체만 지우는 방식으로 바꿨다.

> [!question]- Q6. 로봇을 순간이동한 뒤 Nav2에 해 줘야 할 두 가지는?
> `/carterN/initialpose`로 AMCL에 새 위치를 알리고, local·global 코스트맵을 비워 지난 시험의 장애물 흔적을 지운다.

> [!question]- Q7. 오늘 SIL 시험에서 (4, 12) 목적지가 실패한 원인과, 이 시험이 보여 준 것은?
> 좁은 통로에서 로봇이 비용 띠 안으로 들어가 지역 계획기(DWB)가 궤적을 못 찾았다. RViz로 한두 번 해 보면 지나칠 '가끔 실패하는 길'을 반복 시험이 숫자로 드러냈다.

### 다음에 할 것

- [ ] 해 볼 것: RViz의 2D Pose Estimate로 일부러 틀린 자리를 주면 AMCL이 맞춰 가는지
- [ ] 해 볼 것: 한 로봇이 가는 길 위에 다른 로봇을 세워 두면 지역 코스트맵에 장애물로 잡히는지
- [ ] 해 볼 것: `carter_nav2_params.yaml`의 `inflation_radius`·`footprint_padding`을 바꾸고 `--trials 6` → (4, 12) 통과율 비교 (하나만 바꿔 JSON 비교)
- [ ] 해 볼 것: `--robot carter2`, 두 터미널에서 carter1·carter2 시험 동시에
- [ ] 챌린지 (결과는 `sil_result.json`처럼 남기고 통과율로 비교)
  - ① carter2 시험 고리 완성, 내려놓는 곳 (7.5, −1.0) · −90° (`GOALS["carter2"]`)
  - ② Demo_table_1·2를 다른 자리·방향으로 옮긴 뒤 시험 (`/set_entity_state`)
  - ③ 한 번에 큐브 두 개 (소환 두 번, 판정도 두 개)
  - ④ 두 로봇 모두 큐브 두 개 (터미널 두 개에서 동시에)
  - ⑤ 큐브 소환 → 일시정지 → 120 프레임 → 상태 확인 (`/simulate_steps`)
  - ⑥ 각 로봇을 상대 로봇의 테이블로 (테이블 좌표는 `/get_entity_state`로)
  - ⑦ (어려움) limo를 테이블 위에 소환해 큐브를 밀어 carter 상자에 떨어뜨리기 (`entity_namespace`, `/limoN/cmd_vel`, 큐브 z 감시)
- [ ] 다음 강의: GPU로 가속한 ROS 2 — Isaac ROS 로봇팔 패키지(Grasp 편집 · RT-DETR 물체 검출 · cuMotion 경로 계획)로 Pick and Place

### 이날 배운 것의 의미

- **다중 로봇 자율주행을 시뮬레이터에서 완성:** 지도(14-1) + 네임스페이스로 나눌 Nav2 두 벌(14-2)로, 1주차 1일차에 구경만 했던 자율주행을 내가 조립한 로봇·장면으로 돌렸다. 센싱(점구름) → 위치추정(AMCL) → 계획(planner) → 제어(controller)까지 자율화 5단계가 한 번에 돈다.
- **시뮬레이터를 프로그램이 조종한다:** Simulation Interfaces로 장면·물체·시간을 코드가 다루게 되면서, 시뮬레이터가 '사람이 만지는 도구'에서 '시험 자동화의 부품'이 되었다.
- **SIL의 완성형 = 반복 시험과 통계:** 한 번 성공은 증거가 아니다. 같은 시험을 되풀이하자 (4, 12)처럼 가끔 실패하는 길이 드러났고, 파라미터를 바꾼 효과도 통과율로 비교할 수 있게 되었다.
- **'처음 상태'는 시스템 전체의 상태다:** 리셋으로 시계가 되돌아가자 Nav2가 흔들린 일은, 시뮬레이터와 소프트웨어가 같은 시계·같은 믿음(위치·코스트맵)을 공유해야 한다는 것을 보여 준다. 2주차 2일차의 sim time 문제와 같은 맥락이다. (보충)
- **DLI 4의 다음 단계:** 이동로봇 시험 체계를 갖춘 뒤, 다음 강의는 로봇팔(cuMotion · Pick and Place)을 GPU 가속 ROS 2로 다룬다.
