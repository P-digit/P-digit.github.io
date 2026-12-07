---
title: "2주차 · 1일차 · SIL·HIL 개념, OmniGraph로 Nova Carter 구동, Python 스크립팅"
date: 2026-11-30
description: "SIL·HIL 개념과 Jetson을 배우고, Action Graph를 노드부터 직접 엮어 /cmd_vel로 Nova Carter를 teleop 운전했으며, Script Editor에서 USD API와 Core API로 같은 장면을 만들어 비교했다."
tags:
  - "OmniGraph"
  - "ROS-2"
  - "OpenUSD"
  - "Isaac-Sim"
notion_id: 42947b7c-c0d4-81a5-b902-e5eeb5b1bcc7
---

> 1일차 · Developing Robots With SIL in Isaac Sim (S-OV-31) L1~L4 · Leveraging ROS 2 and HIL in Isaac Sim (S-OV-32) L1~L2

DLI 2(Getting Started With Isaac Sim)의 첫날이다. 오전에는 SIL(가상 로봇으로 소프트웨어 시험)과 HIL(실제 로봇 컴퓨터에서 시험), Jetson 모듈을 개념으로 배웠다. 오후에는 1주차에 도구가 자동으로 만들어 주던 Differential Controller 그래프를 노드 11개로 직접 엮어 ROS 2 `/cmd_vel`로 Nova Carter를 운전했고, Script Editor에서 USD API와 Core API로 "바닥 + 떨어지는 상자"를 만들어 추상화 수준 차이를 비교했다.

### 학습 목표

- SIL 과정(S-OV-31) L1~L4: 지능형 로봇, SIL 개념, OmniGraph로 로봇 구동, Python 스크립팅
- HIL 과정(S-OV-32) L1~L2: HIL 개념, NVIDIA Jetson
- 일정: 영상 분할(SIL L5~L7)은 다음 날, Jetson 실습(HIL L3~L4)은 그다음 날

이어지는 내용: [1주차 · 5일차 · DLI 1 통합 실습: 에셋 구조·UR10e+그리퍼·창고 장면 IK](https://app.notion.com/p/42547b7cc0d481ef8453fa6cd4e490d7)

### 핵심 개념

#### 오늘 필요한 ROS 2

| 용어 | 뜻 | 오늘 쓰는 예 |
| --- | --- | --- |
| 노드 | 일 하나를 맡은 프로그램 | teleop_twist_keyboard(키보드 → 속도 명령), Isaac Sim 안의 ROS 2 브리지 |
| 토픽 | 노드끼리 메시지를 주고받는 이름 붙은 통로 | `/cmd_vel` |
| 메시지 | 토픽으로 오가는 데이터 형식 | `geometry_msgs/Twist` (선속도·각속도) |
| 발행 / 구독 | 보내는 쪽 / 받는 쪽 | teleop이 발행, Isaac Sim 그래프가 구독 |

- **Twist**: 차동 구동 로봇은 `linear.x`(앞뒤)와 `angular.z`(제자리 회전)만 쓴다. ROS 약속: x = 앞, y = 왼쪽, z = 위. `angular.z`가 +면 위에서 볼 때 반시계(왼쪽). 단위 m/s · rad/s (1 rad ≈ 57°).
- **시뮬레이션 시간**: Isaac Sim은 실제 시계와 다른 시계를 가진다(느린 PC에서는 시뮬 1초가 실제 2초). 함께 도는 노드는 `/clock`을 따르게(`use_sim_time:=true`) 한다. 오늘 teleop은 시간에 민감하지 않아 설정하지 않는다.

#### 지능형 로봇과 SIL

|   | 전통적인 로봇 | 지능형 로봇 |
| --- | --- | --- |
| 일하는 곳 | 정해진 환경(조립 라인·공장) | 바뀌는 환경(창고·거리·집) |
| 하는 일 | 정해진 동작 반복 | 상황을 보고 판단·적응 |
| 사람·물체 | 거의 만나지 않음 | 여러 물체·사람과 함께 일함 |

- 지능형 로봇의 어려움: 환경(배경·조명·물체 위치·사람)이 매번 다르고, 모든 경우를 실물로 시험하기엔 비용·시간·위험이 크다.
- **SIL (Software-in-the-Loop)**: 실제 하드웨어 없이 가상 환경의 가상 로봇으로 소프트웨어를 시험한다. 내 ROS 2 노드는 그대로 두고 센서 데이터와 로봇 몸만 시뮬레이터가 대신한다.
- **왜 시뮬레이션인가**: AI 모델은 본 적 있는 상황 안에선 잘하지만(보간) 처음 보는 상황엔 약하다(외삽). 시뮬레이션에선 어두운 조명·미끄러운 바닥·튀어나오는 사람 같은 극단 상황을 마음대로 만들고, 비용·안전·반복 개선에서 유리하다.

| Isaac Sim으로 SIL 하는 방법 | 설명 | 이 과정에서 |
| --- | --- | --- |
| OmniGraph (Action Graph) | 노드를 끌어다 잇는 시각적 프로그래밍. 코드 없이 ROS 2와 연결 | 1주차 3일차 센서 발행, 오늘 실습 1 |
| Python API | Script Editor·독립 실행 스크립트로 장면·로봇 제어 | 오늘 실습 2, 이후 Isaac Lab |
| ROS 패키지 직접 실행 | Nav2·MoveIt·Isaac ROS 같은 기존 패키지를 Isaac Sim과 함께 실행 | 1주차 1일차 Nav2 데모, 다음 날 Isaac ROS |

**오늘 실습의 SIL 구조:** teleop_twist_keyboard(실제 로봇에서도 그대로 쓰는 ROS 2 노드) → `/cmd_vel` → Isaac Sim의 Nova Carter. 나중에 실제 Nova Carter로 바꿔도 teleop 노드는 한 줄도 고치지 않는다. 이것이 SIL의 핵심이다.

#### HIL과 Jetson

- **HIL (Hardware-in-the-Loop)**: 환경은 시뮬레이션, 소프트웨어는 실제 로봇 컴퓨터(Jetson 등)에서. 시뮬레이터가 만든 센서 데이터를 로봇 컴퓨터로 보내고, 그 결과(분할 마스크·속도 명령)를 다시 돌려받는다.

|   | SIL | HIL |
| --- | --- | --- |
| 환경 | 시뮬레이션 | 시뮬레이션 |
| 소프트웨어가 도는 곳 | 개발 PC (시뮬레이터와 같은 PC도 가능) | 실제 로봇 컴퓨터 (Jetson 등) |
| 확인하는 것 | 알고리즘·논리가 맞는가 | 실제 하드웨어에서도 도는가 (속도·메모리·전력·통신) |
| 순서 | 먼저 | 다음 |

- HIL에서만 보이는 문제: 메모리 부족, 처리 속도가 카메라 속도(예: 30 FPS)를 못 따라감, 네트워크 영상 전송 지연.
- 이점: 비용·시간(시제품을 덜 만들고 문제를 일찍 찾음), 안전(악천후·고장 같은 위험 상황 시험), 성능(여러 조건에서 다듬기). 쓰임: 산업 자동화, 자동차 ECU, 항공 우주.
- 설계 순서: 가상으로 먼저 → 부품 통합(연산·메모리 충분한지) → 현장 시험 전까지 반복.
- **Jetson**: 로봇·드론·카메라에 넣는 작은 GPU 컴퓨터. 클라우드로 보내지 않고 로봇 안(엣지)에서 AI를 돌려 지연을 줄인다.

| 모듈 | AI 성능 | GPU | 메모리 | 쓰임 |
| --- | --- | --- | --- | --- |
| Jetson Orin Nano 4GB | 34 TOPS | Ampere 512코어 · Tensor 16 | 4GB | 영상 분할 같은 입문용 |
| Jetson Orin Nano 8GB | 67 TOPS | Ampere 1024코어 · Tensor 32 | 8GB | 메모리가 더 필요한 가벼운 로봇 |
| Jetson Orin NX 8GB | 최대 117 TOPS | Ampere 1024코어 · Tensor 32 | 8GB | 실시간 처리 로봇 |
| Jetson Orin NX 16GB | 최대 157 TOPS | Ampere 1024코어 · Tensor 32 | 16GB | 실시간 처리 로봇 |
| Jetson AGX Orin 32GB | 최대 200 TOPS | Ampere 1792코어 · Tensor 56 | 32GB | 자율 주행·여러 센서 융합 |
| Jetson AGX Orin 64GB | 최대 275 TOPS | Ampere 2048코어 · Tensor 64 | 64GB | 자율 주행·여러 센서 융합 |
| Jetson AGX Thor | 2070 FP4 TFLOPS | Blackwell 2560코어 · 5세대 Tensor 96 | 128GB | 피지컬 AI·휴머노이드 |

- TOPS = 1초에 몇 조 번 연산하는가(AI 처리량의 대략적 척도). Tensor 코어 = 딥러닝 행렬 곱 전용 코어.
- 고르는 기준: 할 일(영상 분할 하나면 Orin Nano, 여러 센서 융합이면 AGX Orin), 전력·크기, 소프트웨어 지원. 실제 Nova Carter는 Jetson AGX Orin을 쓴다.
- 강의장에는 Jetson이 없어 HIL 실습은 PC 두 대로 재현한다: PC A = Isaac Sim, PC B = 로봇 컴퓨터 역할(Isaac ROS 영상 분할), 유선 LAN의 ROS 2 토픽으로 연결.

#### USD API vs Core API

|   | USD API (`pxr`) | Core API (`isaacsim.core.api`) |
| --- | --- | --- |
| 수준 | 낮음 — USD를 직접 다룸 | 높음 — 로봇 시뮬레이션에 자주 쓰는 일을 묶음 |
| 코드 길이 | 길다 (물리 장면·충돌·강체를 하나하나 설정) | 짧다 (기본값을 알아서 채움) |
| 언제 | 세밀하게 제어해야 할 때 | 빨리 만들어 볼 때, Isaac Lab의 바탕 |

- Script Editor의 탭이 여러 개여도 Python 환경은 하나다. 한 탭에서 만든 변수·import를 다른 탭에서 그대로 쓴다. 실행 중인 Isaac Sim 상태 그대로 코드가 돈다.

### 실습 / 코드

#### 1. OmniGraph로 Nova Carter 구동

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 1주차에 도구가 자동으로 만들어 주던 제어 그래프를 노드부터 직접 엮어, `/cmd_vel` 메시지가 바퀴 속도가 되기까지의 경로를 눈으로 따라간다. 그리고 실제 로봇에서 쓰는 teleop 노드로 시뮬레이터 로봇을 모는 SIL의 가장 단순한 형태를 만든다.
> - **실제로는:** 실제 Nova Carter에서도 모터 드라이버 노드가 같은 `/cmd_vel`을 구독한다. teleop 자리에 Nav2를 넣으면 자율주행이 되고, 시뮬레이터·실물 어느 쪽이든 위쪽 소프트웨어는 그대로다. (보충)
> - **확인한 것:** 0.2 m/s × 5초 ≈ 0.84 m, +0.5 rad/s에 반시계 회전으로 명령대로 움직인다. 그래프는 바퀴 치수·관절 이름만 바꾸면 어떤 차동 구동 로봇에도 쓸 수 있다.

```bash
# 터미널 1
source /opt/ros/jazzy/setup.bash
echo $ROS_DOMAIN_ID          # 내 좌석 번호 확인
~/nvidia_dli/isaacsim/isaac-sim.sh
```

1. File > New → Create > Environments > Simple Room (바닥 z = −0.77 m, 탁자 윗면 z ≈ 0).
1. Create > Robots > Nova Carter with Sensors → `/Nova_Carter`(World 아래가 아님)가 탁자 위에 생김 → Translate (0, −2, −0.6) → Play 2초: 바닥으로 떨어져 바퀴로 서면 물리 확인 → Stop.
1. Nova_Carter 우클릭 > Create > Visual Scripting > Action Graph → 노드 11개를 끌어다 놓기.

| 노드 | 하는 일 |
| --- | --- |
| On Playback Tick | Play 동안 매 프레임 실행 신호 (그래프의 시작점) |
| ROS2 Context | ROS 2 연결 설정(ROS_DOMAIN_ID 등) |
| ROS2 Subscribe Twist | `/cmd_vel`의 Twist를 받아 선속도·각속도 출력 (topicName = cmd_vel 기본값) |
| Scale To/From Stage Units | ROS(m)와 장면 단위를 맞춤 (오늘은 m라 값 그대로) |
| Break 3-Vector × 2 | (x, y, z)를 나눔. 선속도에서 x, 각속도에서 z |
| Differential Controller | 선속도·각속도 → 왼·오 바퀴 속도 |
| Constant Token × 2 | 바퀴 관절 이름 (joint_wheel_left / joint_wheel_right) |
| Make Array | 관절 이름 2개를 배열로 (+ 로 input1 추가, arraySize = 2) |
| Articulation Controller | 관절에 속도 명령 (targetPrim = /Nova_Carter/chassis_link) |

연결:

| 보내는 쪽 (출력) | 받는 쪽 (입력) | 의미 |
| --- | --- | --- |
| On Playback Tick · Tick | ROS2 Subscribe Twist · Exec In | 매 프레임 메시지 확인 |
| On Playback Tick · Tick | Articulation Controller · Exec In | 매 프레임 바퀴에 명령 |
| ROS2 Context · Context | ROS2 Subscribe Twist · Context | ROS 2 연결 설정 |
| ROS2 Subscribe Twist · Exec Out | Differential Controller · Exec In | 메시지가 오면 계산 |
| ROS2 Subscribe Twist · Linear Velocity | Scale To/From Stage Units · Value | 선속도 단위 맞춤 |
| Scale To/From Stage Units · Result | Break 3-Vector (위) · Vector | 선속도 나누기 |
| ROS2 Subscribe Twist · Angular Velocity | Break 3-Vector (아래) · Vector | 각속도 나누기 |
| Break 3-Vector (위) · X | Differential Controller · Desired Linear Velocity | 앞뒤 속도 |
| Break 3-Vector (아래) · Z | Differential Controller · Desired Angular Velocity | 회전 속도 |
| Differential Controller · Velocity Command | Articulation Controller · Velocity Command | 두 바퀴 속도 |
| Constant Token (위) · Value | Make Array · Input0 | 왼쪽 바퀴 이름 |
| Constant Token (아래) · Value | Make Array · Input1 | 오른쪽 바퀴 이름 |
| Make Array · Array | Articulation Controller · Joint Names | 바퀴 이름 배열 |

Differential Controller 값: maxLinearSpeed 2.0, maxAngularSpeed 3.0, wheelDistance 0.413 m, wheelRadius 0.14 m (1주차 1일차 Python 실습의 r·L과 같은 값). 저장: `~/nvidia_dli/work/day05/nova_carter_ros.usd`.

```bash
# 터미널 2: Play 후
source /opt/ros/jazzy/setup.bash
ros2 topic list                      # /cmd_vel 이 보이면 Isaac Sim이 구독 중

# 천천히 앞으로 0.2 m/s
ros2 topic pub /cmd_vel geometry_msgs/Twist "{'linear': {'x': 0.2, 'y': 0.0, 'z': 0.0}, 'angular': {'x': 0.0, 'y': 0.0, 'z': 0.0}}"
# 멈추기: 0을 한 번 보냄 (Ctrl+C로 pub을 멈춰도 로봇은 마지막 명령으로 계속 감)
ros2 topic pub --once /cmd_vel geometry_msgs/Twist "{'linear': {'x': 0.0, 'y': 0.0, 'z': 0.0}, 'angular': {'x': 0.0, 'y': 0.0, 'z': 0.0}}"

# 키보드 운전 (이 터미널을 클릭한 채 키 입력)
ros2 run teleop_twist_keyboard teleop_twist_keyboard
# i 앞 / , 뒤 / j·l 제자리 회전 / u·o 앞으로 가며 회전 / k 멈춤 / q·z 속도 ±10%
```

| 측정 (강사 PC) | 결과 |
| --- | --- |
| 0.2 m/s, 5초 | 0.84 m |
| angular.z = +0.5, 4초 | 위에서 볼 때 반시계로 75° |

- 이 그래프는 Nova Carter 전용이 아니다. 바퀴 반지름·간격·관절 이름만 바꾸면 어떤 차동 구동 로봇에도 쓸 수 있다(예: URDF Carter는 left_wheel·right_wheel, 간격 0.62).

#### 2. Python 스크립팅 (Script Editor)

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 지금까지 마우스로 하던 일(물리 장면·바닥·강체)을 코드로 해 본다. 같은 일을 낮은 수준(USD API)과 높은 수준(Core API)으로 두 번 해서 추상화 차이를 몸으로 느낀다.
> - **실제로는:** 반복 실험, 대량 데이터 생성(SDG), 강화학습은 모두 스크립트로 장면을 만들고 바꾼다. GUI는 한 번 확인용이고, 자동화·재현은 코드가 맡는다. Isaac Lab은 Core API 계열 위에 있다. (보충)
> - **확인한 것:** USD API 약 20줄이 Core API 4줄이 되고 결과는 같다(상자 z 1.0 → 0.25). Script Editor는 실행 중인 Isaac Sim 상태에 바로 코드를 돌린다.

Window > Script Editor (Run = Ctrl+Enter, 일부만은 Run Selected). 빈 장면에서 **한 번만** 실행한다.

USD API로 바닥 + 떨어지는 상자:

```python
from pxr import UsdPhysics, PhysxSchema, Gf, PhysicsSchemaTools, UsdGeom
import omni

stage = omni.usd.get_context().get_stage()

# ① 중력이 있는 물리 장면
gravity = 9.8
scene = UsdPhysics.Scene.Define(stage, "/World/physics")
scene.CreateGravityDirectionAttr().Set(Gf.Vec3f(0.0, 0.0, -1.0))
scene.CreateGravityMagnitudeAttr().Set(gravity)
PhysxSchema.PhysxSceneAPI.Apply(stage.GetPrimAtPath("/World/physics"))
physxSceneAPI = PhysxSchema.PhysxSceneAPI.Get(stage, "/World/physics")
physxSceneAPI.CreateEnableCCDAttr(True)
physxSceneAPI.CreateEnableStabilizationAttr(True)
physxSceneAPI.CreateEnableGPUDynamicsAttr(False)
physxSceneAPI.CreateBroadphaseTypeAttr("MBP")
physxSceneAPI.CreateSolverTypeAttr("TGS")

# ② 바닥
PhysicsSchemaTools.addGroundPlane(stage, "/World/groundPlane", "Z", 15, Gf.Vec3f(0, 0, 0), Gf.Vec3f(0.7))

# ③ 0.5 m 상자를 (0.5, 0.2, 1.0)에
path = "/World/Cube"
cubeGeom = UsdGeom.Cube.Define(stage, path)
cubePrim = stage.GetPrimAtPath(path)
cubeGeom.CreateSizeAttr(0.5)
cubeGeom.AddTranslateOp().Set(Gf.Vec3f(0.5, 0.2, 1.0))

# ④ 강체 + 충돌 (GUI의 Rigid Body with Colliders Preset)
rigid_api = UsdPhysics.RigidBodyAPI.Apply(cubePrim)
rigid_api.CreateRigidBodyEnabledAttr(True)
UsdPhysics.CollisionAPI.Apply(cubePrim)
```

Core API로 같은 일 (새 장면에서):

```python
import numpy as np
from isaacsim.core.api.objects import DynamicCuboid
from isaacsim.core.api.objects.ground_plane import GroundPlane
from isaacsim.core.api.physics_context import PhysicsContext

PhysicsContext()
GroundPlane(prim_path="/World/groundPlane", size=10, color=np.array([0.5, 0.5, 0.5]))
DynamicCuboid(prim_path="/World/cube",
              position=np.array([-.5, -.2, 1.0]),
              scale=np.array([.5, .5, .5]),
              color=np.array([.2, .3, 0.]))   # 강체·충돌은 알아서 붙음
```

- 둘 다 Play하면 상자 중심이 z = 1.0 → 0.25(상자 반 높이)로 내려옴.
- USD API의 약 20줄이 Core API 4줄이 된다.

### 환경 메모

| 항목 | 공식 과정 (4.5 · Humble · 22.04) | 이 과정 (5.1 · Jazzy · 24.04) |
| --- | --- | --- |
| 방·로봇 넣기 | 에셋 경로를 찾아 넣음 | Create 메뉴로 바로 (같은 파일: simple_room.usd, nova_carter.usd) |
| Make Array 왼·오 순서 | — | 노드를 직접 잇을 땐 input0 = left, input1 = right 그대로. 1주차의 Differential Controller **도구 창**만 칸을 바꿔 넣어야 했음 |
| 빈 장면 | File > New From Stage Template > Empty | File > New (5.1의 Empty는 조명이 없어 상자가 까맣게 보임) |
| Core API import | `omni.isaac.core.*` (4.2) | `isaacsim.core.api.*` (옛 이름은 deprecated 경고, 6.0에서 삭제) |
| teleop 패키지 | ros-humble-teleop-twist-keyboard | ros-jazzy-teleop-twist-keyboard (desktop 설치에 포함) |

### 문제 해결

| 증상 | 원인 | 해결 |
| --- | --- | --- |
| `shape mismatch: value array of shape (1,2) could not be broadcast ... (1,1)`, 로봇 안 움직임 | Make Array 입력이 input0 하나뿐 | Property의 +로 input1 추가, arraySize = 2 확인 |
| 노드가 겹쳐 보임 | Action Graph 창이 작음 | 창 탭을 떼어 내거나 크게 |
| Ctrl+C로 pub을 멈췄는데 로봇이 계속 감 | 마지막 명령을 기억 | 0을 `--once`로 보냄 |
| teleop 키가 안 먹음 | Isaac Sim 창에 포커스 | teleop 터미널을 클릭한 채 키 입력 |
| `/cmd_vel`이 안 보임 | Play 안 함, ROS_DOMAIN_ID 다름 | Play 후 두 터미널의 `echo $ROS_DOMAIN_ID` 비교 |
| Script Editor 두 번 실행 후 오류·물체 중복 | 같은 물체·물리 장면을 두 번 만듦 | File > New로 새 장면에서 다시 |
| 상자가 까맣게 보임 | Empty 템플릿에 조명 없음 | File > New 사용 |

### 복습 질문

> [!question]- Q1. SIL과 HIL의 차이는? 어느 것을 먼저 하나?
> 둘 다 환경은 시뮬레이션이다. SIL은 소프트웨어를 개발 PC에서 돌려 알고리즘·논리를 확인하고, HIL은 실제 로봇 컴퓨터(Jetson)에서 돌려 속도·메모리·전력·통신까지 확인한다. SIL을 먼저 한다.

> [!question]- Q2. 오늘 실습에서 "SIL의 핵심"은 무엇인가?
> teleop_twist_keyboard 같은 ROS 2 노드는 실제 로봇에서도 그대로 쓰고, 로봇 몸과 센서만 시뮬레이터가 대신한다. 실제 Nova Carter로 바꿔도 노드는 한 줄도 고치지 않는다.

> [!question]- Q3. 차동 구동 로봇에게 보내는 Twist에서 쓰는 값 두 개는? angular.z가 +이면 어느 쪽으로 도나?
> linear.x(앞뒤)와 angular.z(제자리 회전). +면 위에서 볼 때 반시계, 즉 왼쪽으로 돈다.

> [!question]- Q4. Make Array에 input1을 추가하지 않으면 어떻게 되나?
> 관절 이름 배열이 1개라서 바퀴 속도 2개와 크기가 맞지 않아 shape mismatch 경고가 나고 로봇이 움직이지 않는다.

> [!question]- Q5. ros2 topic pub을 Ctrl+C로 멈췄는데 로봇이 계속 가는 이유와 멈추는 법은?
> 로봇이 마지막으로 받은 명령을 기억하기 때문이다. 모든 값이 0인 Twist를 `--once`로 보낸다.

> [!question]- Q6. USD API와 Core API 중 언제 무엇을 쓰나?
> 세밀하게 제어해야 하면 USD API(pxr, 물리 장면·강체·충돌을 직접 설정), 빨리 만들거나 Isaac Lab으로 이어질 때는 Core API(isaacsim.core.api, 기본값 자동).

> [!question]- Q7. HIL에서만 드러나는 문제의 예는?
> 로봇 컴퓨터의 메모리 부족, 처리 속도가 카메라 속도(30 FPS)를 못 따라감, 네트워크로 영상을 주고받는 지연.

### 다음에 할 것

- [ ] 구글 클래스룸 퀴즈 DAY-05-1 ~ DAY-05-4
- [ ] 같은 그래프를 URDF Carter에 적용해 보기 (관절 left_wheel·right_wheel, 반지름 0.24, 간격 0.62)
- [ ] 해 볼 것: 상자 두 개 쌓기(`/World/cube2`), DynamicSphere로 공 떨어뜨리기, gravity를 1.6(달)으로 바꿔 보기
- [ ] 다음 날 예습: 영상 분할(SIL L5~L7), Isaac ROS
- [ ] 그다음 날 예습: HIL 실습(PC 두 대 + Isaac ROS 영상 분할)

### 이날 배운 것의 의미

- **'로봇을 만드는 단계'에서 '로봇 소프트웨어를 검증하는 단계'로:** DLI 1이 로봇과 장면을 시뮬레이터에 넣는 법이었다면, DLI 2는 그 시뮬레이터를 소프트웨어 시험장으로 쓰는 법이다. 오늘은 그 출발점으로 SIL → HIL → 현장 시험의 순서를 잡았다.
- **SIL의 핵심을 직접 만듦:** teleop 노드는 한 줄도 바꾸지 않고 상대(로봇 몸·센서)만 시뮬레이터가 대신했다. 이 '같은 토픽이면 같은 소프트웨어가 돈다'는 구조가 다음 날 영상 분할 SIL, 그다음 날 HIL의 바탕이다.
- **실물 하드웨어의 현실:** Jetson 표는 '로봇 컴퓨터는 개발 PC보다 작고 제약이 많다'는 사실을 보여 준다. 알고리즘이 맞는 것(SIL)과 그 장치에서 도는 것(HIL)은 다른 문제다.
- **GUI에서 코드로:** Python 스크립팅은 SDG(3일차)와 Isaac Lab 강화학습(DLI 3)로 가는 입구다. 낮은 수준 API와 높은 수준 API의 관계를 알면 나중에 문제가 생겨도 한 단계 아래로 내려가 고칠 수 있다. (보충)
