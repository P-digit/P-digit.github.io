---
title: "3주차 · 1일차 · 창고 지도·로봇 두 대 Nav2·Simulation Interfaces·SIL 자동 시험"
date: 2026-12-07
description: "Isaac Sim Occupancy Map으로 창고 지도를 만들고, 네임스페이스로 나눈 두 Nova Carter에 Nav2를 한 벌씩 띄워 자율주행했으며, Simulation Interfaces 표준 서비스로 시뮬레이터를 조종하고, 둘을 Python으로 묶어 '큐브를 싣고 목적지까지' SIL 자동 시험으로 통과율을 냈다."
tags:
  - "ROS-2"
  - "ROS-2-+-Isaac-ROS"
notion_id: 43747b7c-c0d4-812d-bc1e-ef50b2a0e153
---

> 1일차 · Scalable Multi-Robot Scene Workflows Using ROS Simulation Interfaces Standard in Isaac Sim (S-OV-39) M5~M8 · Challenge

지난 강의(2주차 5일차)에 만든 창고 장면(로봇 두 대, carter1·carter2)을 실제로 달리게 했다. Isaac Sim이 장면의 충돌체로 Nav2용 지도를 바로 계산하고, 로봇마다 Nav2를 한 벌씩 띄워 동시에 자율주행했다. 이어서 ROS 2 표준 서비스(Simulation Interfaces)로 시뮬레이터를 조종(세계 불러오기·물체 소환·위치 읽기/쓰기·단계 진행)하고, 둘을 Python 스크립트로 묶어 사람이 손대지 않는 SIL 자동 시험으로 통과율을 냈다.

### 학습 목표

공식 과정 S-OV-39 (공개 ROSCon 2025 다중 로봇 랩을 Jazzy로)

| 절 | 공식 모듈 | 하는 일 |
| --- | --- | --- |
| 1 | M5 | Occupancy Map으로 창고 지도 만들기 |
| 2 | M7~M8 | 로봇 두 대 Nav2 자율주행 |
| 3 | M6 | Simulation Interfaces로 시뮬레이터 조종 |
| 4 | M7 | SIL 자동 시험 — 큐브를 싣고 목적지까지 |

이어지는 내용: 2주차 · 5일차 · Nova Carter ROS 2 그래프: RTX 라이다·Twist 구동·네임스페이스로 로봇 두 대

### 핵심 개념

#### Occupancy Map (점유 격자 지도)

- Nav2가 쓰는 2D 지도. 원래는 로봇을 몰며 SLAM으로 만들지만, 시뮬레이터는 장면의 모든 충돌체를 알고 있어 계산으로 바로 만든다.
- 칸 색: 검정 = 막힘(벽·선반·상자), 흰색 = 비어 있음, 회색 = 모름(지도 바깥).
- 지도는 움직이지 않는 것(벽·선반)만으로 만든다. 로봇이 서 있던 자리가 지도에서 막혀 있으면 출발하자마자 "장애물 안에 있다"가 된다.

![](../attachments/notion/43747b7cc0d4819fae0dc1f6434e742d.png)

그림 — 높이 구간으로 장애물을 고르는 방식

> **읽는 법:** 창고 물체들을 옆에서 본 그림이다. 주황 띠(0.1~0.6 m)에 걸리는 물체만 지도에서 '막힘'이 된다. 회색은 고정된 물체, 파랑은 나중에 움직일 물체다.
> **알 수 있는 것:** 바닥(0 m)과 바닥에 그린 선은 띠 아래라 빠지고, 로봇 몸통·라이다가 보는 높이의 물체만 남는다. 파란 물체는 높이가 맞아도 지도를 만들 때 잠시 꺼야 한다.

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

![](../attachments/notion/43747b7cc0d481f6b1dcedb3a1c5f94c.png)

그림 — 로봇 한 대분 Nav2의 흐름

> **읽는 법:** 왼쪽 초록이 Isaac Sim이 내보내는 토픽이고, 오른쪽으로 갈수록 스캔 만들기 → 위치 추정 → 전역 계획 → 지역 계획 순서다. 아래 주황 선이 다시 Isaac Sim으로 돌아가는 cmd_vel이고, 가운데 회색 bt_navigator가 목표를 받아 전체를 관리한다.
> **알 수 있는 것:** 시뮬레이터 쪽은 센서를 내고 명령을 받기만 하고 판단은 모두 Nav2가 한다. 이 한 묶음이 로봇마다 네임스페이스 안에 한 벌씩 뜬다.

#### Simulation Interfaces

- ROS 2에서 시뮬레이터를 다루는 표준 서비스·액션 모음(`simulation_interfaces` 패키지, ROS 2 커뮤니티 표준). 시뮬레이터 종류와 상관없이 같은 메시지 → 같은 시험 코드를 Gazebo 등에도 쓸 수 있음(이식성).
- Isaac Sim은 Sim Control 확장(`isaacsim.ros2.sim_control`)이 구현. `--/isaac/startup/ros_sim_control_extension=True`로 켠다.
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

![](../attachments/notion/43747b7cc0d4813ebd61e4f184f917c5.png)

그림 — 서비스를 쓰임새별로 묶어 보기

> **읽는 법:** 표의 서비스들을 세계 · 재생 상태 · 물체 · 시간 네 묶음으로 나눴다. 아래 빨간 칸은 오늘 실제로 문제가 된 한 가지다.
> **알 수 있는 것:** 사람이 GUI로 하던 일(장면 열기·물체 넣기·옮기기·재생)이 모두 프로그램이 부를 수 있는 호출이 됐다. 다만 리셋이 시계까지 되돌린다는 점은 시험을 설계할 때 따로 챙겨야 한다.

- 모든 응답에 `result`(1 = OK)가 있다. 스크립트에서 항상 확인한다.

#### SIL 자동 시험의 뼈대

처음 상태로 → 조건 만들기(소환·위치, 랜덤화) → 실행(Nav2) → 상태를 읽어 판정 → 되풀이해 통과율. '처음 상태'에는 시뮬레이터뿐 아니라 시험 대상 소프트웨어(Nav2)의 상태도 들어간다.

![](../attachments/notion/43747b7cc0d48117ab29c1fa9d9d9c3c.png)

그림 — SIL 시험 한 번의 고리

> **읽는 법:** 맨 위 ①부터 시계 방향으로 한 바퀴가 시험 한 번이다. 초록은 시뮬레이터에 하는 호출(Simulation Interfaces), 보라는 시험 대상 Nav2에 하는 호출이다.
> **알 수 있는 것:** ②가 따로 있는 것이 핵심이다. 시뮬레이터에서 로봇을 옮겨도 Nav2는 그걸 모르므로, 새 위치를 알려 주고 지난 장애물 흔적을 지워야 다음 시험이 공정하다.

### 실습 / 코드

#### 1. 창고 지도 만들기 — Occupancy Map

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** Nav2가 어디로 다닐 수 있는지 알려면 지도가 필요하다. 시뮬레이터는 충돌체를 모두 알기 때문에 SLAM으로 돌아다니지 않고 버튼 하나로 정확한 지도를 만든다.
> - **실제로는:** 실제 창고에서는 로봇을 몰며 SLAM으로 지도를 만들고, 지도가 현실과 다르면 위치추정이 흔들린다. 디지털 트윈이 정확하면 현장에 가기 전에 지도와 Nav2 설정을 미리 준비할 수 있다. (보충)
> - **확인한 것:** 로봇·테이블까지 찍히면 안 되므로 Deactivate하고 다시 계산했다. 그 결과 공식 지도와 1.3 %만 다르고, YAML 숫자는 같았다 — 공식 지도도 이 도구로 만든 것.

1. Isaac Sim을 Sim Control을 켜고 실행해 `warehouse_test_scene.usd`(로봇 두 대가 들어 있는 것)를 연다.
1. Tools > Robotics > Occupancy Map → 아래쪽에 Occupancy Map 탭.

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

![](../attachments/notion/43747b7cc0d4817a9258c921447a30a5.png)

그림 — 움직이는 물체를 끄기 전과 후의 지도

> **읽는 법:** 원리를 보이려 단순하게 그린 창고 지도다. 왼쪽은 장면 그대로 계산해 로봇(빨간 원)과 테이블 다리(작은 점)까지 찍힌 지도, 오른쪽은 그것들을 끄고 계산한 지도다.
> **알 수 있는 것:** 왼쪽 지도를 쓰면 로봇이 자기 자리에서 '장애물 안'으로 시작한다. 실제로 오른쪽 방식으로 만든 지도는 공식 지도와 1.3 %만 달랐다.

```bash
# 실습은 공식 지도를 쓰지만, 직접 만든 지도로 바꿔도 됨
ros2 launch multi_carter_nav2.launch.py map:=$HOME/nvidia_dli/work/day14/map/warehouse_map_clean.yaml
```

#### 2. 로봇 두 대 Nav2 자율주행

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 지난 시간에 네임스페이스로 나눈 두 로봇에 실제 자율주행 소프트웨어(Nav2)를 한 벌씩 붙여, 동시에 각자 목적지로 보낸다. 1주차 1일차에 구경만 했던 Nav2 데모를 이번엔 내가 만든 로봇·장면에서 띄운다.
> - **실제로는:** 창고의 여러 AMR도 로봇마다 네임스페이스를 나눈 Nav2를 띄운다. 같은 파라미터 틀에 로봇 이름만 바꿔 쓰는 방식이 로봇 수가 늘어도 관리를 쉽게 한다. (보충)
> - **확인한 것:** 두 로봇이 동시에 각자 Nav2로 움직이고, 남은 거리 0.24 m(허용 오차 0.25 m 안)에서 도착으로 판정된다.

```bash
# 터미널 1: Isaac Sim — warehouse_test_scene.usd 열고 Play
export FASTRTPS_DEFAULT_PROFILES_FILE=~/nvidia_dli/day14/labs/fastdds.xml   # (+ Bridge 환경 변수)
./isaac-sim.sh --/isaac/startup/ros_sim_control_extension=True

# 터미널 2: Nav2 두 세트 ("Managed nodes are active" 4번 = carter1·carter2 × localization·navigation, RViz 두 창)
source /opt/ros/jazzy/setup.bash
export FASTRTPS_DEFAULT_PROFILES_FILE=~/nvidia_dli/day14/labs/fastdds.xml
cd ~/nvidia_dli/day14/labs
ros2 launch multi_carter_nav2.launch.py
```

- 각 RViz에서 Nav2 Goal 도구 → 목적지를 누르고(자리) 끌어서(도착 방향) → 전역 경로가 그려지고 출발. carter1은 (−4, 8), carter2는 (7, 10)으로. 로봇 둘레의 색 띠가 코스트맵(장애물에서 멀수록 옅음)이다.
- 도착 확인: `Feedback: reached`, Distance remaining 0.24 m.
- Isaac Sim에서 로봇의 `third_person_view_cam`으로 따라가 볼 수 있다.

#### 3. Simulation Interfaces — ROS 2로 시뮬레이터 조종

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 사람이 GUI로 하던 일(장면 열기·물체 넣기·옮기기·재생/정지)을 ROS 2 서비스 호출로 바꾼다. 그래야 프로그램이 시뮬레이터를 마음대로 조작하는 자동 시험을 만들 수 있다.
> - **실제로는:** 표준 인터페이스라 같은 시험 코드를 Isaac Sim·Gazebo 등 다른 시뮬레이터에도 쓸 수 있다. CI에서 코드가 바뀔 때마다 시뮬레이션 시험을 돌리는 판의 바탕이다. (보충)
> - **확인한 것:** 소환에는 네임스페이스도 줄 수 있고(limo1), 관절 로봇이 아닌 물체는 상태 쓰기로 위치와 속도를 바로 바꿀 수 있다. 리셋은 시계를 0으로 되돌린다 — 다음 실습에서 문제가 되는 점. 일시정지 후 N 프레임 진행은 시험을 결정적으로 만드는 도구다.

```bash
# 세계 불러오기 (먼저 정지) → 재생
ros2 service call /set_simulation_state simulation_interfaces/srv/SetSimulationState "{state: {state: 0}}"
ros2 service call /load_world simulation_interfaces/srv/LoadWorld \
  "{uri: '${ROSCON25_ASSET_PATH}Starting_Point/Empty_Warehouse_Scene.usd'}"
ros2 service call /set_simulation_state simulation_interfaces/srv/SetSimulationState "{state: {state: 1}}"

# 큐브 소환
ros2 service call /spawn_entity simulation_interfaces/srv/SpawnEntity "{name: '/my_nvidia_cube', allow_renaming: true, \
  uri: '${ROSCON25_ASSET_PATH}nvidia_cube/nvidia_cube.usd', \
  initial_pose: {pose: {position: {x: 3.0, y: 2.0, z: 2.0}, orientation: {w: 1.0}}}}"
```

```bash
# 네임스페이스가 적용된 limo 로봇 소환 → 운전
ros2 service call /spawn_entity simulation_interfaces/srv/SpawnEntity "{name: 'my_cute_limo', entity_namespace: 'limo1', \
  allow_renaming: true, uri: '${ROSCON25_ASSET_PATH}limo/limo_ROS.usd', \
  initial_pose: {pose: {position: {x: 0.0, y: 1.0, z: 0.0}, orientation: {w: 1.0}}}}"
ros2 topic pub --times 30 --rate 10 /limo1/cmd_vel geometry_msgs/msg/Twist '{linear: {x: 0.3}}'

# 상태 읽기 · 쓰기 — 큐브를 옮기고 밀기
ros2 service call /get_entity_state simulation_interfaces/srv/GetEntityState "{entity: '/my_nvidia_cube'}"
ros2 service call /set_entity_state simulation_interfaces/srv/SetEntityState "{entity: '/my_nvidia_cube', state: { \
  header: {frame_id: 'world'}, pose: {position: {x: 4.0, y: 2.0, z: 2.0}, orientation: {w: 1.0}}, \
  twist: {linear: {x: 1.0}, angular: {z: 1.5}}}}"
```

```bash
# 리셋 (Simulation Interfaces로 소환한 것만 지움, GUI로 넣은 물체는 남음, 시계 0으로)
ros2 service call /reset_simulation simulation_interfaces/srv/ResetSimulation

# 일시정지 → 120 프레임만 진행 (일시정지 상태에서만. 끝나면 다시 일시정지)
ros2 service call /set_simulation_state simulation_interfaces/srv/SetSimulationState "{state: {state: 2}}"
ros2 action send_goal /simulate_steps simulation_interfaces/action/SimulateSteps "{steps: 120}" --feedback
```

- GUI를 쓰지 않고 빈 창고를 열고 큐브와 limo 로봇을 넣었다. 장면 구성이 명령으로 되므로, 같은 장면을 언제든 똑같이 다시 만들 수 있다.
- `/get_entities`의 filter는 정규식이고, 엔티티 = prim이라 큐브 안의 재질 prim까지 목록에 나온다.

#### 4. SIL 자동 시험 — 큐브를 싣고 목적지까지

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** Nav2와 Simulation Interfaces를 스크립트 하나로 묶어, 사람이 손대지 않고 같은 시험을 여러 번 돌려 통과율을 낸다. SIL이 '한 번 해 보기'에서 '숫자로 판정하는 시험'이 되는 단계다.
> - **실제로는:** 로봇 회사는 파라미터나 코드를 바꿀 때마다 이런 회귀 시험을 수백 번 돌려 통과율이 떨어지지 않았는지 확인한다. 현장에서 처음 발견하면 비싼 문제를 책상에서 잡는 방법이다. (보충)
> - **확인한 것:** 큐브는 세 번 모두 상자 안에 남았고, 실패는 주행 쪽이었다. (4, 12)로 가는 좁은 통로에서 DWB가 궤적을 못 찾았다 — RViz로 한두 번 해 보면 지나칠 '가끔 실패하는 길'을 반복 시험이 숫자로 드러냈다.

시험 내용: carter1의 앞 상자에 큐브를 싣고 → Nav2로 목적지까지 → 큐브가 상자 안에 남아 있고 도착했으면 PASS.

|   | 공식 랩 (M7 · Challenge) | 이 과정 |
| --- | --- | --- |
| 스크립트 | `workshop_learning_script.py` (약 900줄, 주석을 풀어 가며 완성) | `sil_delivery_test.py` (약 180줄, 같은 생각으로 새로 씀) |
| 시나리오 | carter1이 테이블로 → limo가 큐브를 밀어 carter 상자에 떨어뜨림 → 내려놓는 곳으로 | 큐브를 상자에 바로 소환 → 목적지로 → 큐브 확인 |
| 판정 | 큐브 위치 감시 | 큐브–상자 거리 < 0.25 m, 높이 확인 + Nav2 성공 |

```python
# 응답 확인 — RESULT_OK가 아니면 바로 멈춤 (조용히 실패한 채 넘어가면 판정이 엉터리)
res = fut.result()
if res is None or res.result.result != Result.RESULT_OK:
    raise RuntimeError(f"/{name} 실패: ...")

# ① 처음 상태로: 큐브 지우고 로봇을 출발점으로 순간이동 (맨 위 Xform이 아니라 chassis_link!)
req = SetEntityState.Request(entity=ROBOTS[self.robot]["prim"] + "/chassis_link")
# … (이하 생략: 출발점 자세 채우기, twist는 0 → 멈춘 채로)
```

```python
# ② Nav2 맞추기: AMCL에 새 위치를 알리고, 지난 시험의 코스트맵 흔적 지우기
self.set_initial_pose()      # /carter1/initialpose ← 출발점 (-4, -4, 90°)
self.clear_costmaps()        # local·global clear_entirely
# ③ 조건: 상자(small_KLT) 위치를 읽고 25 cm 위에서 큐브를 떨어뜨림 (--offset만큼 랜덤화)
# ④ 실행 · ⑤ 판정
ok_nav, why, dt = self.navigate(*goal)       # status 4 = SUCCEEDED
in_bin = math.hypot(cx - bx, cy - by) < 0.25 and cz > bz - 0.15
r["pass"] = ok_nav and in_bin
```

```bash
# 준비: Isaac Sim(창고 장면 Play) + Nav2 (RViz 없이)
ros2 launch multi_carter_nav2.launch.py use_rviz:=false

# 터미널 3: 시험 (목적지는 시험마다 다음 것: (-4, 8) · (-1.5, -8) · (4, 12))
python3 ~/nvidia_dli/day14/labs/sil_delivery_test.py --robot carter1 --trials 3
```

| 시험 | 목적지 | Nav2 | 시간 | 큐브–상자 | 판정 |
| --- | --- | --- | --- | --- | --- |
| 1 | (−4, 8) | 성공 (4) | 19.6 s | 0.04 m | PASS |
| 2 | (−1.5, −8) | 성공 (4) | 13.8 s | 0.03 m | PASS |
| 3 | (4, 12) | 중단 (6) | 39.5 s | 0.01 m | FAIL |

![](../attachments/notion/43747b7cc0d481aa9b4df8a92939a49f.png)

그림 — 시험 결과와 되돌리는 방법에 따른 차이

> **읽는 법:** 왼쪽은 시험 세 번의 걸린 시간(초록 = PASS, 빨강 = FAIL)과 큐브–상자 거리다. 오른쪽은 시험 사이에 장면을 되돌리는 방법별 통과 수다(회색 = 리셋 방식으로 네 번 돌린 것, 파랑 = 순간이동 방식).
> **알 수 있는 것:** 큐브는 세 번 다 상자 안이었으니 실패는 주행 쪽이다. 리셋 방식은 처음엔 잘 되다가 갑자기 1/3로 떨어졌는데, 아래에 그 이유를 적었다.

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
| 범위 (S-OV-39 M4~M10) | DLI 판: Franka 설정 · 지도 · 환경 · ROS ws · Nav2 · MoveIt2 · Challenge | 공개 ROSCon 2025 랩: 지도(Occupancy Map로 재현) · Nav2 · Simulation Interfaces · SIL 시험 · Challenge |
| ROS 2 | Humble | Jazzy |
| 로봇 설명 | `ros-humble-nova-carter-description` | 없음 → 정적 TF (base_link → front_3d_lidar) |
| 워크스페이스 | colcon 빌드 | 빌드 없음 — launch 파일 하나 + 파라미터 |
| Nav2 launch · 파라미터 | 로봇별 파라미터 두 개(Humble 형식) | `multi_carter_nav2.launch.py`  • 틀 `carter_nav2_params.yaml` 하나(Jazzy 형식, `@ROBOT@`만 바꿔 씀) |
| 시험 스크립트 | `workshop_learning_script.py` (limo가 큐브를 밀어 넣음) | `sil_delivery_test.py` (큐브를 상자에 소환, 로봇 순간이동으로 되돌림) |
| RViz | ThirdPersonFollower 시점 | TopDownOrtho(위에서), RobotModel 끔 |

### 이날 배운 것의 의미

- **다중 로봇 자율주행을 시뮬레이터에서 완성:** 지도 + 네임스페이스로 나눈 Nav2 두 벌로, 1주차 1일차에 구경만 했던 자율주행을 내가 조립한 로봇·장면으로 돌렸다. 센싱(점구름) → 위치추정(AMCL) → 계획(planner) → 제어(controller)까지 자율화 5단계가 한 번에 돈다.
- **시뮬레이터를 프로그램이 조종한다:** Simulation Interfaces로 장면·물체·시간을 코드가 다루게 되면서, 시뮬레이터가 '사람이 만지는 도구'에서 '시험 자동화의 부품'이 되었다.
- **SIL의 완성형 = 반복 시험과 통계:** 한 번 성공은 증거가 아니다. 같은 시험을 되풀이하자 (4, 12)처럼 가끔 실패하는 길이 드러났고, 파라미터를 바꾼 효과도 통과율로 비교할 수 있게 되었다.
- **'처음 상태'는 시스템 전체의 상태다:** 리셋으로 시계가 되돌아가자 Nav2가 흔들린 일은, 시뮬레이터와 소프트웨어가 같은 시계·같은 믿음(위치·코스트맵)을 공유해야 한다는 것을 보여 준다. 2주차 2일차의 sim time 문제와 같은 맥락이다. (보충)
- **DLI 4의 다음 단계:** 이동로봇 시험 체계를 갖춘 뒤, 다음 강의는 로봇팔(cuMotion · Pick and Place)을 GPU 가속 ROS 2로 다룬다.

---

이 글은 NVIDIA DLI · PinkLAB 수업에서 배운 내용을 내 말로 정리한 학습 기록이다. 그림은 모두 직접 그린 개념도이고, 수치는 수업에서 실행한 결과를 옮겨 적었다.
