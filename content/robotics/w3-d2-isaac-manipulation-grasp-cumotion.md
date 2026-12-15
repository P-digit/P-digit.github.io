---
title: "3주차 · 2일차 · Isaac for Manipulation: Grasp Editor·RT-DETR 검출·cuMotion Pick and Place"
date: 2026-12-08
description: "Grasp Editor로 Mac & Cheese 상자 잡기 자세 3개를 만들고, UR10e 장면 카메라로 RT-DETR 검출(GPU가 CPU보다 약 7배)을 돌린 뒤, FoundationPose 대신 시뮬레이터 정답 자세 + 내 grasp 파일 + cuMotion 경로 계획으로 Pick and Place를 성공했다."
tags:
  - "ROS-2"
  - "센서"
  - "ROS-2-+-Isaac-ROS"
notion_id: 43747b7c-c0d4-8171-988a-ebae7e1b580d
---

> 2일차 · Isaac for Manipulation (S-OV-41) M1~M2 — Grasp Editor · RT-DETR · cuMotion Pick and Place

지난 강의가 이동로봇(Nav2)이었다면 오늘은 로봇팔이다. Isaac ROS의 로봇팔 패키지(Isaac for Manipulation)로 'Pick and Place = ① 물체 검출 → ② 6D 자세 → ③ 잡기 자세 → ④ 경로 계획·실행'의 네 단계를 다룬다. GPU 12 GB 한 장에 다 올릴 수 없어 ①③④은 직접 실행하고 ②(FoundationPose)는 시뮬레이터의 정답 자세로 대신했다. Grasp Editor로 만든 내 잡기 파일로 UR10e가 상자를 집어 옮겼다.

### 학습 목표

공식 과정 S-OV-41 (GTC 2025) M1~M2

| 공식 M2 단계 | 오늘 | 절 |
| --- | --- | --- |
| ① 검출 (RT-DETR) | 직접 실행 (따로) | 실습 2 |
| ② 6D 자세 (FoundationPose) | Isaac Sim 정답 자세(TF)로 대신 | 실습 3 |
| ③ 잡기 자세 (Grasp Editor) | 직접 만듦 | 실습 1 → 3 |
| ④ 경로 (cuMotion + MoveIt) | 직접 실행 | 실습 3 |

이어지는 내용: 3주차 · 1일차 · 창고 지도·로봇 두 대 Nav2·Simulation Interfaces·SIL 자동 시험

### 핵심 개념

#### Pick and Place 파이프라인

| 단계 | 하는 일 | 출력 |
| --- | --- | --- |
| ① RT-DETR | 트랜스포머 기반 실시간 물체 검출. 오늘 모델 = SyntheticaDETR(합성 데이터로만 학습, sdetr_grasp) | 물체마다 2D 상자 + class_id + score |
| ② FoundationPose | 2D 검출 결과와 물체 모델로 6D 자세(위치 + 방향) 추정 | T(카메라/로봇 → 물체) |
| ③ grasp 파일 | 물체 기준 그리퍼 자세 + 손가락 닫는 정도 | T(물체 → 그리퍼) |
| ④ cuMotion + MoveIt | cuMotion이 GPU로 충돌 없는 경로를 계획, MoveIt이 그 경로를 팔로 실행 | 관절 궤적 |

![](../attachments/notion/43747b7cc0d4813f9120ecdddf05153d.png)

그림 — Pick and Place 네 단계와 오늘 바꿔 끼운 칸

> **읽는 법:** 왼쪽부터 검출 → 6D 자세 → 잡기 자세 → 경로 순서다. 회색 ②는 오늘 실행하지 않고, 아래 초록 칸(시뮬레이터가 아는 정답 자세)을 대신 끼웠다.
> **알 수 있는 것:** 단계마다 출력이 다음 단계의 입력이라 한 칸을 바꿔도 나머지는 그대로 돈다. 아래 노란 칸의 곱셈이 ②와 ③을 잇는 자리다.

- 핵심 식: **그리퍼 목표 = 물체 자세 × grasp 자세** — `T(base_link → gripper_frame) = T(base_link → 상자) @ T(상자 → gripper_frame)`. 공식 `GraspReader.get_pose_for_pick_task()`와 같은 식.

#### 왜 GPU인가, 왜 나눠서 하나

- 같은 모델 한 장: CPU 약 91 ms, GPU 약 13 ms(약 7배). CPU는 코어를 다 쓰고도 30 fps 카메라를 못 따라간다.
- 공식 과정은 클라우드 GPU 두 대(① Isaac Sim UR10e 장면, ② Isaac ROS 검출·자세·cuMotion)를 ROS 2로 잇는다. 이 과정은 수강생 PC 한 대(호스트 Isaac Sim 5.1 + 전용 컨테이너).

| GPU 메모리 (RTX 5070 Ti Laptop 12 GB) | 사용량 |
| --- | --- |
| 검출 장면 + 검출 | 7.6 GB (Isaac Sim 5.2 + RT-DETR 0.9 + 기타 1.4) |
| Pick and Place 장면 + cuMotion | 최대 약 10 GB |
| 참고: 공식 권장 | Isaac Sim 쪽만 25 GB 이상 |

![](../attachments/notion/43747b7cc0d4811bbc2fc988e0f6c5b1.png)

그림 — 속도와 메모리, 두 가지 제약

> **읽는 법:** 왼쪽은 같은 RT-DETR 모델로 영상 한 장을 처리하는 시간이고, 주황 점선이 30 fps 카메라가 요구하는 한 장 33 ms다. 오른쪽은 GPU 메모리 사용량이고, 빨간 선이 내 GPU 12 GB다.
> **알 수 있는 것:** CPU는 점선을 크게 넘어 카메라를 못 따라가고, GPU는 남는 시간에 다음 단계까지 돌릴 수 있다. 하지만 메모리 쪽에서는 Pick and Place 하나가 12 GB의 대부분을 써서, 검출이나 FoundationPose를 함께 올릴 수 없다. 속도뿐 아니라 메모리도 시스템 설계의 제약이다.

| 결정 | 이유 |
| --- | --- |
| FoundationPose 대신 정답 자세 | Pick and Place만으로 12 GB 중 약 10 GB |
| 검출을 따로 실행 | 검출 + Pick and Place를 한 GPU에 같이 못 올림 |
| 전용 컨테이너 | 공용 이미지에 설치하면 MoveIt 버전이 섞여 실행 안 됨 |

#### 잡기 자세(grasp)와 프레임

- 잡기 자세 = 물체 기준 그리퍼의 위치·방향 + 손가락을 닫는 정도. Grasp Editor로 손가락을 닫아 보고 잡히면 저장한다.
- Rigid Body Frame = 상자 원점(나중에 상자 위치를 알려 주는 기준점), Gripper Frame = 그리퍼 바닥 `robotiq_base_link`(cuMotion이 팔 끝을 보내는 목표점). grasp_frame은 그보다 0.2 m 앞(손가락 끝 쪽) → grasp 파일의 거리가 약 0.2 m인 이유.
- 판정: 손가락이 0.79 전에 멈추면(상자에 막힘) 통과, 0.79까지 닫히면 실패. **끝까지 닫힘 = 놓침.**
- 시험이 확인하지 않는 것: 중력이 꺼져 있어 '막히는가'만 본다(무게를 버티는지는 아님). 상자는 고정이 아니라 손가락에 밀리면 움직이고 기울어진다. 힘을 보려면 Add External Rigid Body Forces.

![](../attachments/notion/43747b7cc0d481db839ad8a60c628d2d.png)

그림 — grasp 파일의 숫자가 가리키는 것

> **읽는 법:** 왼쪽은 옆에서 본 잡기 하나다. 주황 점이 그리퍼 바닥(gripper_frame), 파란 점이 상자 원점(object_frame)이고, 둘 사이 거리가 파일의 position(약 0.2 m)이다. 오른쪽은 손가락 관절 각도 눈금이다.
> **알 수 있는 것:** 0.2 m는 그리퍼 바닥을 기준으로 재기 때문에 생기는 거리다. 손가락이 0.60쯤에서 멈추면 상자에 막힌 것(통과), 0.79까지 가면 아무것도 못 잡은 것(실패)이다.

### 실습 / 코드

#### 1. Grasp Editor — 잡기 자세 만들기

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** '물체를 어디를, 어떤 방향으로, 얼마나 쥐면 잡히는가'를 시뮬레이터에서 시험해 파일로 남긴다. 이 파일이 실습 3에서 로봇이 실제로 집을 때 그대로 쓰인다.
> - **실제로는:** 물류 현장의 물건마다 잡기 후보를 미리 만들어 두고, 로봇은 그중 팔이 닿고 충돌이 없는 것을 고른다. 시뮬레이터로 만들면 실물로 수백 번 잡아 보는 시행착오를 줄인다. (보충)
> - **확인한 것:** Z 0.70·0.72·0.74는 통과(손가락 약 0.6에서 멈춤), 0.80은 끝까지 닫히며 상자를 쳐 내 실패. 저장되는 것은 '지금 놓인 상대 위치'라 상자를 그리퍼 아래로 옮겨야 한다.

```bash
# 장면 열기 (상자를 2F-140 아래로 옮기고 수프 캔은 옆으로) — "box moved under 2F-140"이면 다음
~/nvidia_dli/isaacsim/isaac-sim.sh --exec ~/nvidia_dli/day15/labs/grasp_authoring_scene.py
```

- 원래 장면은 2F-140 그리퍼 아래에 수프 캔이, 2F-85 아래에 Mac & Cheese 상자가 있다. Grasp Editor는 '지금 놓인 그리퍼와 물체의 상대 위치'를 그대로 저장하므로, 안 옮기면 수프 캔 자리의 자세가 저장돼 나중에 허공을 집는다.

1. Tools > Robotics > Grasp Editor (오른쪽 아래 Property 옆).
1. 입력:

```
Select Gripper    : /Robotiq_2F_140_physics_edit
Select Rigid Body : /Assets/mac_n_cheese_centered        # Stage 우클릭 → Copy Prim Path
Export File Path  : /home/<사용자>/nvidia_dli/work/day15/grasps_mac_and_cheese.yaml   # ~ 쓰면 저장 실패
```

1. READY → 상자가 충돌하는 물리 물체가 되고, 중력이 꺼지고(시험 중 안 떨어지게), 자동 Play, 버튼은 START OVER로.
1. 기준 프레임: Rigid Body Frame = 상자 원점, Gripper Frame = 그리퍼 바닥 → 관절 설정.
1. Author Grasp의 SIMULATE → Status: Closing Gripper... → Passed Grasp Testing → EXPORT → RESET.
1. 두 번 더: Stage에서 Robotiq_2F_140_physics_edit의 Translate Z = 0.72 → SIMULATE → EXPORT → RESET, Z 0.74로 한 번 더.

```yaml
# grasps_mac_and_cheese.yaml (일부)
grasps:
  "grasp_0":
    confidence: 1.0                                   # 우선순위
    position: [-0.0019, 0.1994, 0.0096]                # 상자 원점 → 그리퍼 바닥, 약 0.20 m
    orientation: {w: -0.0072, xyz: [-0.0129, 0.7252, -0.6883]}   # 그리퍼가 상자 쪽(아래)을 향함
    cspace_position: {finger_joint: 0.5984}           # 잡았을 때 손가락 (막혀 멈춘 각도)
    pregrasp_cspace_position: {finger_joint: 0.0335}  # 다가갈 때 손가락 (열림)
```

```
$ python3 ~/nvidia_dli/day15/labs/check_grasps.py
이름     거리 [m]  손가락  confidence  판정
grasp_0  0.199     0.599   1.0         정상
grasp_1  0.218     0.606   1.0         정상
grasp_2  0.233     0.621   1.0         정상
```

![](../attachments/notion/43747b7cc0d4810ea07ed44dc7dd3fe6.png)

그림 — 그리퍼 높이별 시험 결과

> **읽는 법:** 가로축은 그리퍼를 놓은 높이, 세로축은 SIMULATE 뒤 손가락이 멈춘 각도다. 위쪽 빨간 띠가 '끝까지 닫힘' 구간이다.
> **알 수 있는 것:** 0.70~0.74에서는 손가락이 상자 옆면에 막혀 0.6 근처에서 멈춘다. 0.80은 그리퍼가 너무 높아 손가락 끝이 상자 윗부분만 스치고 끝까지 닫혔고, 상자는 밀려 나갔다.

- 확인 기준: 거리 약 0.2 m(0.5 m 이상이면 장면 열기부터 다시), 손가락 약 0.6(0.79 근처면 그 잡기 빼고 다시). 실습 3의 `gripper_closed_position 0.6`이 이 cspace_position에 맞춘 값.

#### 2. RT-DETR — 장면 카메라로 물체 검출, CPU vs GPU

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** Pick and Place의 첫 단계인 '무엇이 어디 있나'를 직접 돌리고, 같은 모델을 CPU와 GPU로 재서 GPU 가속이 왜 필요한지 숫자로 확인한다.
> - **실제로는:** 로봇 인식은 카메라 속도(30 fps 이상)를 따라가야 하고 그 뒤에 자세 추정·경로 계획까지 돈다. 검출 하나에 90 ms를 쓰면 나머지 단계를 돌릴 시간이 없다. 합성 데이터만으로 학습한 모델(SyntheticaDETR)이 실제로 쓰이는 사례이기도 하다(2주차 3일차 SDG). (보충)
> - **확인한 것:** 상자 score 0.95, 검출 속도는 카메라 속도 그대로(약 10.6 Hz). GPU가 CPU보다 약 7배 빠르다. 작은 수프 캔(약 18×32 픽셀)은 점수가 기준에 못 미쳐 안 잡혔다.

```bash
# 터미널 2 (호스트): 전용 컨테이너 — 공용 Isaac ROS 이미지 위에 이 날 층만 더함
docker build -t isaac_ros_day15:latest ~/nvidia_dli/day15/docker      # 한 번 (1~2분, 약 2.2 GB)
~/nvidia_dli/day15/docker/day15_container.sh                         # 터미널마다: 컨테이너로

# 터미널 1 (호스트): UR10e 장면 (카메라 1920×1200 약 10 Hz)
~/nvidia_dli/isaacsim/python.sh sim_pick_and_place.py --object mac_n_cheese

# 터미널 2 (컨테이너): 공식 launch + rqt Image View, 터미널 3: 속도 재기
ros2 launch /workspaces/day15/labs/rtdetr_ur10e.launch.py
timeout 12 ros2 topic hz /detections_output
```

- 화면에서 Mac & Cheese 상자에 class_id 22, score 0.95의 상자가 그려진다. 같은 화면의 수프 캔은 상자가 없다. 검출이 주는 것은 2D 상자뿐이라, 집으려면 다음 단계에서 3D 위치·방향을 구해야 한다.
- 토픽 이름 맞추기: 공식 launch 입력은 `image_rect_color`, 장면 카메라는 `image_raw` → relay로 이름만 넘겨 공식 launch를 그대로 씀.
- 수프 캔이 안 잡히는 이유: 점수 약 0.57(직접 실행) → TensorRT에서는 0.5 미만, 화면에서 약 18×32 픽셀로 작음, 장면·거리·크기에 따른 내용 차이(2주차 3일차).

```bash
# CPU vs GPU (장면·검출을 끄고 컨테이너에서, 같은 모델로 640×640 한 장)
python3 /workspaces/day15/labs/rtdetr_cpu_vs_gpu.py
# [CPU] onnxruntime (32 스레드): 90.6 ms / 장 → 11.0 장/초
# [GPU] TensorRT 엔진: 13.36 ms / 장 → 75 장/초   → 약 7배
```

#### 3. 저사양 Pick and Place — 정답 자세 + cuMotion

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 장면 → 팔 드라이버 → 경로 계획 → 잡을 자세 → Pick and Place를 한 단계씩 쌓아, 어느 단계에서 문제가 생겨도 어디인지 알 수 있게 한다. 자세 추정은 정답으로 대신해 '잡기 + 경로'만 정확히 시험한다.
> - **실제로는:** 정답 자세(TF) 자리에 FoundationPose 출력만 넣으면 실제 파이프라인이 된다. 인식을 다른 것으로 바꿔도 뒷단(cuMotion·MoveIt)은 그대로라는 것이 단계를 나눈 구조의 장점이다. (보충)
> - **확인한 것:** 네 번 모두 SUCCEEDED, 상자 0.32~0.44 m 이동. 잡기 계획 2초·놓기 계획 11~12초, GPU 메모리 최대 약 10 GB. 닿을 수 없는 목표는 cuMotion이 실패(error_code −31)로 알려 준다.

![](../attachments/notion/43747b7cc0d48149b990ec48c523c408.png)

그림 — 아래에서 위로 쌓은 다섯 단계

> **읽는 법:** 맨 아래 2단계(장면)부터 위로 하나씩 얹었다. 각 칸 오른쪽 글은 그 단계를 통과했다고 판단한 확인 결과다.
> **알 수 있는 것:** 위 단계는 아래 단계를 모두 포함한다. 그래서 6단계가 실패하면 어느 층에서 깨졌는지 아래 확인 결과로 바로 좁힐 수 있다.

**2단계 — 장면**: `sim_pick_and_place.py`가 장면을 열고 Play(관절 상태·TF를 ROS로), 상자를 TF 대상에 추가(FoundationPose 결과 자리에 들어갈 정답 자세), 로봇 아래 받침대(베이스가 탁자에서 0.12 m 떠 있어서)를 놓고, 상자 위치를 계속 출력한다.

```bash
ros2 topic hz /isaac_joint_states                          # average rate: 25.8
ros2 run tf2_ros tf2_echo base_link mac_n_cheese_centered  # Translation: [-0.645, -0.233, -0.027]
```

**3단계 — 팔 드라이버**

| arm_driver 노드 | 하는 일 |
| --- | --- |
| isaac_sim_joint_parser | Isaac Sim 관절 ↔ ROS 관절 토픽 |
| robot_state_publisher | URDF + 관절 → TF |
| ros2_control | 팔·그리퍼 액션 |
| move_group (MoveIt) | 4단계의 경로를 실행 |

```bash
ros2 launch /workspaces/day15/labs/arm_driver.launch.py     # 터미널 2
python3 /workspaces/day15/labs/arm_check.py                # 터미널 3 → 팔·그리퍼 액션 4개 모두 성공
```

**4단계 — cuMotion GPU 경로 계획**

```bash
ros2 launch /workspaces/day15/labs/cumotion_planner.launch.py   # "cuMotion is ready for planning queries!"
python3 /workspaces/day15/labs/move_to_pose.py --xyz -0.25 -0.35 0.50        # 놓을 자리(보라색 KLT) 위
python3 /workspaces/day15/labs/move_to_pose.py --xyz 1.5 0 0.5 --plan-only   # 닿을 수 없는 자세
```

| 목표 (base_link) | 결과 |
| --- | --- |
| (−0.25, +0.20, +0.40) | 계획 성공 0.92 s, 경로점 32개, 실행 2.5 s |
| (−0.25, −0.35, +0.50) | 계획 성공 2.73 s, 경로점 32개, 실행 1.6 s |
| (+1.50, 0, +0.50) | 계획 실패 2.18 s, error_code = −31 (닿을 수 없거나 충돌) |

- 흐름: cuMotion이 GPU로 충돌 없는 경로 계획(`get_plan_pose()`) → MoveIt이 그 경로를 팔로 실행(`execute_plan()`). 목표 프레임은 `robotiq_base_link`.

**5단계 — 잡을 자세 계산**

```bash
python3 /workspaces/day15/labs/grasp_pose.py --plan \
  --grasp-file /workspaces/work/day15/grasps_mac_and_cheese.yaml --object-frame mac_n_cheese_centered
# 물체 (base_link 기준): (-0.645, -0.233, -0.027)
# grasp_frame_0: xyz=(-0.647, -0.244, +0.172)  … _1: (+0.189)  … _2: (+0.197)
# cuMotion 계획 성공 (0.42 s)   → 세 잡기 모두 상자 바로 위 0.2 m = 실습 1 파일이 제대로 만들어짐
```

**6단계 — Pick and Place** (4·5단계에서 팔을 움직였으므로 장면을 끄고 다시 실행)

```bash
ros2 launch /workspaces/day15/labs/pick_and_place.launch.py \
  object_frame:=mac_n_cheese_centered grasps_file:=/workspaces/work/day15/grasps_mac_and_cheese.yaml

ros2 action send_goal --feedback /pick_and_place isaac_manipulator_interfaces/action/PickAndPlace \
  '{class_id: "mac_n_cheese", gripper_closed_position: 0.6,
    place_pose: {position: {x: -0.25, y: -0.35, z: 0.50},
                 orientation: {w: 0.017994, x: -0.677772, y: 0.734752, z: 0.020993}}}'
```

```
Goal finished with status: SUCCEEDED
[pick_and_place_orchestrator]: Planning time for pick phase: 1.99 seconds
[pick_and_place_orchestrator]: Fallback object attached
[pick_and_place_orchestrator]: Planning time for place phase: 12.03 seconds
[day15] mac_n_cheese world xyz = (-0.544, -0.352, +0.092) 시작점에서 0.437 m
```

| 오케스트레이터 순서 | 쓰는 것 |
| --- | --- |
| 1. grasp 자세 → 접근·잡기·들기 경로 | 정답 TF + 실습 1 파일, cuMotion |
| 2. 실행 → 그리퍼 닫기 | 3단계의 두 액션 |
| 3. 상자를 그리퍼에 붙이기 | 깊이 영상 없음 → 구로 대신 (Fallback) |
| 4. 놓을 자리로 → 그리퍼 열기 | cuMotion |

- 화면에서는 시작 → 접근 → 잡기 → 들어올리기 → 놓을 자리 위로 → 보라색 KLT 상자 안에 놓기 순서로 움직인다. 접근·잡기·들기는 grasp 파일에서 온 목표(상자 위 0.2 m)로 가는 단계(계획 약 2초), 나머지는 place_pose로 가는 단계(계획 약 12초)다. 놓기 계획이 길었던 것은 상자를 든 채(충돌 모양이 커짐) 더 먼 거리를 가야 했기 때문으로 보인다. (보충)

### 환경 메모

| 항목 | 공식 과정 (S-OV-41) | 이 과정 |
| --- | --- | --- |
| 버전 | Humble · Isaac Sim 4.x · Isaac ROS 3.2 | Jazzy · Isaac Sim 5.1 · Isaac ROS 4.0 |
| 환경 | 클라우드 GPU 두 대, 설치된 랩 이미지(브라우저 접속) | 수강생 PC 한 대, 공용 Isaac ROS 이미지 + 이 날 층 |
| Grasp Editor 장면 | 그리퍼가 상자 위에 미리 놓임, 파일을 눈으로 확인 | 상자를 스크립트로 옮겨 엶, `check_grasps.py`로 확인 |
| 검출 | Pick and Place 안에서 | 검출만 따로 (공식 launch + relay), CPU vs GPU 비교 추가 |
| 물체 자세 | RT-DETR + FoundationPose | Isaac Sim 정답 TF |
| Pick and Place 실행 | launch 하나 + behavior tree | 2단계~6단계로 쌓음(오케스트레이터만) |

### 이날 배운 것의 의미

- **로봇팔의 자율 작업 파이프라인을 한 번에:** 이동로봇이 '지도 → 위치추정 → 계획 → 제어'라면, 로봇팔은 '검출 → 6D 자세 → 잡기 → 경로 계획·실행'이다. 자율화 5단계가 로봇팔에서는 이렇게 바뀐다는 것을 단계별로 쌓아 확인했다.
- **'어디로'와 '어떻게'는 다른 문제다:** 그리퍼 목표 = 물체 자세 × grasp 자세(어디로), 그 목표까지 충돌 없는 길 = cuMotion(어떻게). 좌표계 변환(TF)을 곱해 가는 것이 로봇팔 작업의 뼈대다.
- **GPU 가속의 이유와 한계를 숫자로:** 같은 모델이 GPU에서 7배 빨랐지만, 모델을 다 올리면 12 GB GPU 한 장에 들어가지 않았다. 실제 시스템 설계에서 연산 속도뿐 아니라 GPU 메모리 예산도 제약이라는 것을 보여 준다. (보충)
- **시뮬레이터의 정답으로 단계를 나눠 시험:** 인식(②)을 정답으로 대신하면 잡기·경로가 맞는지만 따로 검증할 수 있다. 나중에 실패하면 인식 문제인지 계획 문제인지 가르는 기준이 된다 — 2주차 2일차 'rosbag으로 먼저 시험'과 같은 원칙이다.
- **합성 데이터의 실전 사례:** 오늘 검출 모델(SyntheticaDETR)은 합성 데이터만으로 학습한 것이다. 2주차 3일차에 직접 해 본 SDG가 제품 수준 모델로 이어지는 모습이다. 다만 작은 수프 캔처럼 내용 차이는 여전히 남는다.

---

이 글은 NVIDIA DLI · PinkLAB 수업에서 배운 내용을 내 말로 정리한 학습 기록이다. 그림은 모두 직접 그린 개념도이고, 수치는 수업에서 실행한 결과를 옮겨 적었다.
