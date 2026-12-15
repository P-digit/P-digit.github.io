---
title: "1주차 · 5일차 · DLI 1 통합 실습: 에셋 구조·UR10e+그리퍼·창고 장면 IK"
date: 2026-11-27
description: "로봇 에셋을 층으로 나눠 다루는 법을 배우고, 그리퍼 메시를 합친 뒤 ROS 2 robot_description에서 UR10e를 가져와 Robot Assembler로 그리퍼를 붙이고(Variant), 창고 장면에 배치해 IK로 움직였다."
tags:
  - "OpenUSD"
  - "ROS-2"
  - "Isaac-Sim"
notion_id: 43747b7c-c0d4-8124-9be6-d3abbc441b82
---

> 5일차 · DLI 1 통합 실습 · Best Practices for Robotics and OpenUSD

새 공식 과정 없이 DLI 1에서 배운 것(화면·물리·관절·URDF 가져오기)을 로봇팔 + 그리퍼 + 학습 장면으로 묶은 날이다. 로봇 에셋을 기능별 층(base·physics·robot·sensor)으로 나누는 구조를 보고, 그리퍼 손가락 메시를 Mesh Merge Tool로 합쳤다. ROS 2 robot_state_publisher에서 UR10e를 가져와 Robot Assembler로 그리퍼를 붙이고 Variant로 만든 뒤, 창고 장면에 배치해 Physics Inspector와 IK 예제로 움직였다.

### 학습 목표

새 공식 과정은 없는 DLI 1 통합 실습. 공식 자료: Best Practices for Robotics and OpenUSD.

- 로봇 에셋의 층 구조를 이해하고 메시·충돌체를 최적화한다
- ROS 2 로봇 설명(robot_description)에서 로봇팔을 가져온다
- 그리퍼를 붙여 Variant로 만든다
- 창고 학습 장면을 조립하고 IK로 움직인다

이어지는 내용: 1주차 · 4일차 · URDF로 Carter 가져오기·센서 달기·Nova Carter

### 핵심 개념

#### 관절 종류

| 관절 | 뜻 | 예 |
| --- | --- | --- |
| continuous | 한계 없이 끝없이 도는 회전 | Carter 바퀴 (4일차) |
| revolute | 각도 한계가 있는 회전 | UR10e 팔 관절 6개 |
| mimic | 다른 관절을 따라 움직임 | 그리퍼 손가락 (finger_joint 하나로 4개가 함께 닫힘) |

- URDF와 USD의 관절 종류는 1:1로 맞지 않는다. URDF continuous는 USD에서 '한계 없는 Revolute'가 되고, mimic은 관절 종류가 아니라 속성(Mimic)으로, floating은 관절 없이 들어온다. D6·Spherical처럼 USD에만 있는 것, planar처럼 URDF에만 있는 것도 있다.
- URDF에 있는 것(링크·관절·질량·관성·모양·센서 위치)은 USD에서 Prim·Geometry·Rigid Body·Collider·Articulation·Joint·Material·층(Layer)·참조(Reference)·덮어쓰기(Override)로 표현된다.

#### 에셋의 기능별 분리 (층 구조)

- 한 로봇을 base(메시)·physics(충돌체·물리)·robot·sensor 층 파일로 나누고, 맨 위 인터페이스 층(예: `robotiq_2f_140.usd`) 하나만 열면 렌더링·물리·학습이 모두 같은 파일에서 시작한다.
- 4일차 URDF Importer가 만든 `carter/configuration/`의 base·physics·robot·sensor 파일이 바로 이 구조다.
- 메시는 base 층에서, 충돌체는 physics 층에서 고친다.

![](../attachments/notion/43747b7cc0d4811e9c20cd397a149e80.png)

그림 — 그리퍼 에셋의 층 파일

> **읽는 법:** 맨 위 파란 칸이 열 때 쓰는 인터페이스 층이고, 아래 네 칸이 configuration/ 폴더의 층 파일이다. 알약은 그 층에서 하는 작업(메시는 base, 충돌체는 physics)이다.
> **알 수 있는 것:** 고칠 내용마다 들어갈 파일이 정해져 있다. 그래서 아래 실습 2에서 base와 physics를 따로 열어 고친다.

- Variant: 한 USD에 여러 구성을 넣어 두고 고르는 기능. 그리퍼 에셋은 Physics(None/PhysX)·Robot(None/Robot)·Sensor(None/Sensors) Variant를 가진다.

#### 메시 최적화 (Mesh Merge Tool)

- CAD에서 가져온 로봇은 강체 하나에 메시가 수십 개인 경우가 많아 렌더링·충돌 계산이 늘어난다. 한 강체의 메시를 하나로 합치고, 같은 모양은 인스턴스(instanceable)로 재사용한다. 공식 예에서는 Jetbot이 최적화 후 40 → 64 FPS로 빨라졌다.
- 합친 메시는 새 Prim이라 충돌체가 없다 → physics 층에서 Colliders Preset + Approximation = Convex Hull을 주어야 한다.

![](../attachments/notion/43747b7cc0d481f9a523d2df5fd66d52.png)

그림 — 손가락 메시를 합치는 네 단계

> **읽는 법:** 왼쪽부터 순서대로다. 메시 2개를 MERGE로 하나로 만들고, 원래 자리로 옮긴 뒤(여기까지 base 층), 마지막 주황 칸에서 physics 층을 열어 합친 메시에 충돌체를 준다.
> **알 수 있는 것:** 합치기는 두 층을 건드리는 일이다. 마지막 칸을 빼먹으면 보기엔 멀쩡해도 물리가 빈다.

- 결과: base 층 메시 28 → 23, 그리퍼 전체 메시 22 → 18 (NVIDIA 완성본과 같음).

#### ROS 2 robot_description에서 가져오기

- 로봇 회사는 URDF를 ROS 패키지(xacro)로 배포한다. ROS 2로 띄우면 robot_state_publisher가 완성된 URDF를 `/robot_description`으로 들고 있고, Isaac Sim이 그것을 받아 가져온다.
- 로봇팔은 Static Base + Position, 관절 6개 Natural Frequency = 300. 같은 Natural Frequency를 줘도 Stiffness는 관절이 움직이는 질량·관성에 맞춰 관절마다 다르게 계산된다(shoulder_pan 17,249 · elbow 556,712 · wrist_3 690).

![](../attachments/notion/43747b7cc0d4816fbe6cea9b013de7ec.png)

그림 — ROS 2 노드에서 Isaac Sim으로

> **읽는 법:** 보라색 두 칸이 ROS 2 쪽(UR 패키지를 띄우면 robot_state_publisher가 URDF를 들고 있음), 파란 칸이 Isaac Sim의 가져오기 메뉴, 초록 칸이 결과 파일이다. 아래 노란 칸이 이 실습에서 환경을 다르게 잡는 이유다.
> **알 수 있는 것:** Isaac Sim이 ROS 2 서비스로 URDF 텍스트를 직접 받으므로 xacro를 손으로 풀 필요가 없다. 대신 이 연결 때문에 시스템 Jazzy가 아닌 Isaac Sim 내장 Jazzy를 쓴다.

![](../attachments/notion/43747b7cc0d481c0baf3c4e03ef91f18.png)

그림 — 관절마다 다르게 계산된 Stiffness

> **읽는 법:** 세 관절에 똑같이 Natural Frequency 300을 줬을 때 Importer가 계산한 Stiffness다. 세로축은 로그 눈금이라 한 칸이 10배다.
> **알 수 있는 것:** Natural Frequency는 '얼마나 빨리 반응할지'를 정하는 값이고, Stiffness는 그 반응을 내려고 필요한 힘이다. 무거운 팔뚝을 움직이는 elbow는 손목 끝 wrist_3보다 약 800배 큰 값이 필요하다.

#### Reference vs Payload, IK

- 장면에 에셋을 복사해 넣지 않고 참조한다. 로봇처럼 큰 에셋은 Payload(필요할 때만 불러오기)로 넣는다.
- IK(역기구학): 손끝(끝 작용점)이 가야 할 위치·방향을 주면 관절 각도를 계산한다. **IK는 장애물을 모르고** 관절 각도만 계산하므로, 받침대·공구함에 막히면 물리 때문에 거기서 멈춘다.
- Physics Inspector: 관절마다 Drive Target·Joint State 슬라이더로 로봇을 직접 움직여 물리 설정을 확인한다. 물리가 맞으면 이 장면을 그대로 Isaac Lab 학습·시험 환경으로 쓴다.

![](../attachments/notion/43747b7cc0d48161aa17e6d907640dbc.png)

그림 — 창고 장면 조립과 IK 결과

> **읽는 법:** 왼쪽은 장면 파일 하나가 네 에셋을 가리키는 구조(주황 = Payload, 회색 = Reference)다. 오른쪽 위는 IK 예제의 흐름, 그 아래 막대는 손끝이 목표에서 얼마나 떨어져 멈췄는지다.
> **알 수 있는 것:** 빈 공간 목표에는 1 cm 안쪽으로 닿지만, 공구함 바로 위는 34 cm 앞에서 막혔다. IK 계산은 언제나 되지만 실제로 갈 수 있는지는 물리가 정한다.

### 실습 / 코드

#### 1. 그리퍼 열어 보기

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 완성된 로봇 에셋이 어떻게 생겼는지(Variant, 충돌 모양, 메시 구성)를 먼저 뜯어본다. 고칠 대상을 알아야 최적화할 수 있다.
> - **실제로는:** CAD에서 넘어온 로봇은 보통 부품 하나가 메시 여러 개로 쪼개져 있다. 시뮬레이션·학습용으로 쓰기 전에 이런 구조를 점검하는 것이 에셋 작업의 시작이다. (보충)
> - **확인한 것:** 안쪽 손가락 하나가 메시 2개로 되어 있고, 그리퍼에는 Physics·Robot·Sensor Variant가 있다.

1. File > Open → `LOUSD_RBP/starting_point/robotiq_2f_140_final/robotiq_2f_140.usd`.
1. robotiq_arg2f_140_model(defaultPrim) 선택 → Property의 Variants 확인.
1. 눈 아이콘 > Show By Type > Physics > Colliders > All로 충돌 모양(초록 선) 보기.
1. right_inner_finger를 펼치면 안쪽 손가락 하나가 메시 2개(Fingertip_02·Finger4_02)로 되어 있음.

#### 2. Mesh Merge Tool

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 강체 하나의 메시를 하나로 합쳐 렌더링·충돌 계산량을 줄인다. 메시는 base 층에서, 충돌체는 physics 층에서 고치는 '층별 편집'도 함께 익힌다.
> - **실제로는:** 강화학습(DLI 3)은 같은 로봇을 수천 개 동시에 돌린다. 메시·충돌체가 가벼울수록 한 번에 더 많이, 더 빨리 학습할 수 있어 이 최적화가 실제 학습 시간으로 이어진다. (보충)
> - **확인한 것:** 메시 22 → 18로 줄고, 합친 메시는 새 Prim이라 충돌체(Convex Hull)를 다시 줘야 한다. finger_joint 하나로 손가락 4개가 닫히는 Mimic 관절도 확인했다.

1. configuration의 `robotiq_2f_140_base.usd` 열기 → Tools > Robotics > Asset Editors > Mesh Merge Tool.
1. right_inner_finger > visuals > robotiq_arg2f_140_inner_finger(회색 글씨) 선택 → Input: Submeshes 2 · Geometry Subsets 5 · Materials 4.
1. Combine Materials 체크, 경로 `/robotiq_arg2f_140_model/Looks` → MERGE → `/Merged/robotiq_arg2f_140_inner_finger` 생성(점 1647개).
1. 합친 메시를 meshes > robotiq_arg2f_140_inner_finger 위로 끌어 놓기 → 떠 보이면 Translate·Orient의 파란 네모를 눌러 0으로.
1. Fingertip_02·Finger4_02와 빈 Merged 삭제 → Ctrl+S.
1. `robotiq_2f_140_physics.usd` 열기 → colliders > left_inner_finger > … > robotiq_arg2f_140_inner_finger → + Add > Physics > Colliders Preset → Approximation = Convex Hull → Ctrl+S.
1. 인터페이스 층을 다시 열어 충돌체 보기를 켜면 합친 손가락까지 초록 선으로 둘러싸인다. Play → joints > finger_joint의 Target Position = 35 → 손가락 4개가 함께 닫히면 Mimic 관절 동작.

#### 3. UR10e 가져오기 (ROS 2 robot_description)

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** URDF 파일을 직접 열지 않고, 로봇 회사가 배포하는 ROS 2 패키지를 띄워 `/robot_description`에서 로봇팔을 가져온다. 로봇팔에 맞는 옵션(Static Base, Position)도 쓴다.
> - **실제로는:** UR·Franka 등 대부분의 로봇팔은 xacro 형태의 ROS 패키지로 배포된다. 실제 로봇과 똑같은 설명을 시뮬레이터가 쓰므로 두 환경의 모델이 어긋나지 않는다. (보충)
> - **확인한 것:** 같은 Natural Frequency라도 관절이 움직이는 질량에 따라 Stiffness가 다르게 계산된다. Isaac Sim(Python 3.11)과 시스템 Jazzy(Python 3.12)의 충돌 때문에 이 메뉴만은 내장 Jazzy를 써야 한다.

```bash
# 터미널 2: UR 패키지 빌드·실행
cd ~/nvidia_dli/IsaacSim-ros_workspaces/jazzy_ws/src
git clone -b jazzy https://github.com/UniversalRobots/Universal_Robots_ROS2_Description.git
cd .. && source /opt/ros/jazzy/setup.bash
colcon build --packages-select ur_description
source install/setup.bash
ros2 launch ur_description view_ur.launch.py ur_type:=ur10e
```

```bash
# 터미널 1 (새로 열기): 시스템 ROS를 source하지 않고 Isaac Sim 내장 Jazzy 사용
export ROS_DISTRO=jazzy
export RMW_IMPLEMENTATION=rmw_fastrtps_cpp
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:~/nvidia_dli/isaacsim/exts/isaacsim.ros2.bridge/jazzy/lib
export AMENT_PREFIX_PATH=~/nvidia_dli/IsaacSim-ros_workspaces/jazzy_ws/install/ur_description   # package:// 메시 경로 해석용
~/nvidia_dli/isaacsim/isaac-sim.sh
```

1. Window > Extensions에서 `isaacsim.ros2.urdf`(ROS2 Robot Description URDF Importer) 켜고 AUTOLOAD.
1. File > Import from ROS2 URDF Node → Node 칸에 `robot_state_publisher` → Enter (관절 표가 안 나오면 Refresh).
1. USD Output은 폴더 아이콘으로 저장 폴더 선택.
1. Static Base, Natural Frequency, 관절 6개(shoulder_pan·shoulder_lift·elbow·wrist_1·wrist_2·wrist_3) Natural Frequency = 300 → IMPORT.
1. `/World/ur` 생성. 모든 관절이 0°라 팔을 옆으로 곧게 뻗은 자세로 들어온다(URDF의 0 자세). 메시가 보이면 package:// 경로가 제대로 풀린 것이다. 결과: `ur/ur.usd` + `configuration/`.

#### 4. Robot Assembler로 그리퍼 붙이기

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 따로 만들어진 두 로봇(팔 + 그리퍼)을 하나의 Articulation으로 합치고, 그리퍼 유무를 Variant로 고를 수 있게 한다.
> - **실제로는:** 같은 팔에 작업마다 다른 공구(그리퍼·흡착기·용접기)를 단다. Variant로 구성을 바꾸면 파일을 복사하지 않고 여러 설정을 한 에셋에서 관리할 수 있다. (보충)
> - **확인한 것:** wrist_3_link(플랜지)에 그리퍼를 붙여 Play해도 떨어지지 않고, ee_link Variant로 None / robotiq_2f_140을 바꿀 수 있다.

1. `ur/ur.usd` 열기 → Stage의 ur 선택 → File > Add Reference → `robotiq_2f_140_final/robotiq_2f_140.usd`.
1. Tools > Robotics > Asset Editors > Robot Assembler: Base Robot `/ur` · wrist_3_link, Attach Robot `/ur/robotiq_2f_140` · robotiq_arg2f_base_link, Assembly Namespace `ee_link`.
1. Begin Assembling Process(그리퍼가 손목 끝으로 옮겨짐) → Z +90으로 방향 맞추기 → Assemble and Simulate(그리퍼가 손목에 붙어 있으면 두 Articulation이 물리적으로 하나로 묶인 것) → End Simulation And Finish → Ctrl+S.
1. ur 선택 → Variants > ee_link를 None / robotiq_2f_140으로 바꿔 보기. 결과는 `ur/configuration/ur_ee_link_robotiq_2f_140.usd` 층으로 저장.

#### 5. 창고 장면 조립

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 로봇·받침대·공구함·창고를 복사하지 않고 참조(Reference/Payload)로 조립해 '로봇이 일할 장면'을 만든다.
> - **실제로는:** 디지털 트윈·학습 환경은 수십~수백 개 에셋을 참조로 묶어 만든다. 원본 에셋을 고치면 모든 장면에 반영되고, Payload는 큰 장면을 빨리 열게 해 준다. (보충)
> - **확인한 것:** Physics Inspector로 관절을 직접 움직여 물리 설정이 맞는지 확인했다. 물리가 맞으면 이 장면을 그대로 Isaac Lab 학습 환경으로 쓸 수 있다.

| 에셋 | 넣는 방법 | Translate |
| --- | --- | --- |
| small_warehouse_digital_twin.usd | Add Reference (새 장면) | — |
| sortbot_housing/sortbot_housing.usd | World 선택 후 Add Reference | (−4, −5, 0) |
| ur.usd (이름 robot) | World 선택 후 **Add Payload** | (−3.98, −4.715, 1.175) |
| Collected_tooblox/tooblox.usd | World 선택 후 Add Reference | (−4, −5.2, 0.66) |

- 로봇 Translate가 받침대 윗면에 맞아야 떠 있거나 박히지 않는다.
- File > Save As → `warehouse_scene.usd`.
- robot 선택 → Tools > Physics > Physics Inspector(비어 있으면 ↻)로 관절을 움직여 보기.

#### 6. IK로 움직이기

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 관절 각도를 하나씩 주는 대신 '손끝을 여기로'라고 명령하는 역기구학으로 로봇팔을 움직여, 조립한 장면이 실제로 작업 가능한지 확인한다.
> - **실제로는:** 실제 로봇팔도 IK로 목표 자세를 관절 각도로 바꾼다. 다만 IK는 장애물을 모르므로, 충돌을 피하는 경로는 모션 플래너(MoveIt·cuMotion)가 따로 맡는다. (보충)
> - **확인한 것:** 빈 공간에서는 손끝 오차 1 cm 안팎이지만, 공구함 바로 위는 34 cm 앞에서 물리적으로 막혔다. 시뮬레이터가 '닿을 수 있는가'를 미리 알려 준 것이다.

```bash
# Isaac Sim을 닫고 (예제가 직접 띄움)
# tasks/follow_target.py의 asset_path를 내 장면 경로로 바꾼 뒤
cd ~/nvidia_dli/LOUSD_RBP_example
~/nvidia_dli/isaacsim/python.sh follow_target_example.py
```

- 예제는 TargetCube → Lula IK(ur10e.urdf + robot_descriptor.yaml로 손끝 목표를 관절 6개 각도로) → Articulation Controller 순서로 움직인다.
- 끝 작용점 경로 `/World/robot/robotiq_2f_140/robotiq_arg2f_base_link`가 내 장면과 같은지 확인.
- `/World/TargetCube`를 이동·회전 도구로 끌면 손끝이 따라감. N 키 = 그리퍼 열기/닫기.
- 강사 PC: 빈 공간의 두 목표는 손끝 오차 0.8 cm · 0.9 cm. 공구함 바로 위(−4, −5.2, 0.95)는 34 cm 떨어진 곳에서 멈춤. 닿을 수 없는 자리면 콘솔에 IK 경고.

### 환경 메모

| 단계 | 공식 본문 | 이 과정 (5.1 · Jazzy) |
| --- | --- | --- |
| 메시 합치기 선택 대상 | /meshes/... 또는 right_inner_finger/right_inner_finger | right_inner_finger/visuals/robotiq_arg2f_140_inner_finger (/meshes 아래는 숨겨진 원본이라 Submeshes 0) |
| 충돌체 적용 | left · right 두 경로 | left 하나 (right가 같은 원본을 씀) |
| Colliders Preset의 Approximation | Convex Hull | 5.1은 비워 둠(none) → 목록에서 Convex Hull 선택 |
| ROS 2 노드에서 가져오기 | Humble을 Python 3.11로 다시 빌드 | Isaac Sim 내장 Jazzy (시스템 ROS source 안 함) |
| Robot Assembler 그리퍼 | 직접 최적화한 파일 | 체크포인트 robotiq_2f_140_final (IsaacRobotAPI 스키마 필요) |
| robot 위치 | (0.02, 0.285, 1.175) — 받침대 기준 상대값 | (−3.98, −4.715, 1.175) |

- **왜 이 실습만 시스템 ROS를 source하지 않나:** ROS 2 노드에서 가져오기는 Isaac Sim 안에서 Python rclpy로 서비스를 부른다. Isaac Sim 5.1은 Python 3.11, Ubuntu 24.04의 시스템 Jazzy는 Python 3.12라 시스템 rclpy를 쓸 수 없다. 다른 날처럼 source해도 ROS 2 브리지(토픽)는 동작하지만 이 메뉴는 동작하지 않는다.

### 이날 배운 것의 의미

- **DLI 1(시뮬레이터에 넣기)의 마무리:** 화면·물리·관절(2일차) → 제어·센서·ROS 2(3일차) → URDF 가져오기(4일차)를 로봇팔 + 그리퍼 + 작업 장면으로 묶었다. 이제 '실제 로봇과 환경을 시뮬레이터에 옮겨 놓는 일' 전체를 한 번 해 본 셈이다.
- **에셋은 '구조'로 다룬다:** 층(base·physics·robot·sensor), Variant, Reference/Payload는 OpenUSD의 핵심 기능이고, 여러 사람이 한 로봇·장면을 나눠 고치고 재사용하게 해 준다.
- **더 가벼운 에셋 = 더 빠른 학습:** 메시·충돌체 최적화는 보기 좋은 정리가 아니라, 수천 개 환경을 동시에 돌리는 강화학습(DLI 3)의 속도와 직결된다. (보충)
- **시뮬레이터는 검증 도구다:** IK가 공구함에 막힌 것처럼, 실제로 로봇을 움직이기 전에 장면 배치·작업 범위의 문제를 찾을 수 있다. 다음 주 DLI 2(SIL·HIL)는 이 생각을 소프트웨어 검증으로 넓힌다.

---

이 글은 NVIDIA DLI · PinkLAB 수업에서 배운 내용을 내 말로 정리한 학습 기록이다. 그림은 모두 직접 그린 개념도이고, 수치는 수업에서 실행한 결과를 옮겨 적었다.
