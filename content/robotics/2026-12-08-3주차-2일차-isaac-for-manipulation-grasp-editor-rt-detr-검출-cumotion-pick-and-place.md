---
title: "3주차 · 2일차 · Isaac for Manipulation: Grasp Editor·RT-DETR 검출·cuMotion Pick and Place"
date: 2026-12-08
description: "Grasp Editor로 Mac & Cheese 상자 잡기 자세 3개를 만들고, UR10e 장면 카메라로 RT-DETR 검출(GPU가 CPU보다 약 7배)을 돌린 뒤, FoundationPose 대신 시뮬레이터 정답 자세 + 내 grasp 파일 + cuMotion 경로 계획으로 Pick and Place를 성공했다."
tags:
  - "ROS-2"
  - "센서"
  - "ROS-2-+-Isaac-ROS"
notion_id: 43047b7c-c0d4-81fe-8d3f-e3198f3f6899
---

> 2일차 · Isaac for Manipulation (S-OV-41) M1~M2 — Grasp Editor · RT-DETR · cuMotion Pick and Place

지난 강의가 이동로봇(Nav2)이었다면 오늘은 로봇팔이다. Isaac ROS의 로봇팔 패키지(Isaac for Manipulation)로 'Pick and Place = ① 물체 검출 → ② 6D 자세 → ③ 잡기 자세 → ④ 경로 계획·실행'의 네 단계를 다룬다. GPU 12 GB 한 장에 다 올릴 수 없어 ①③④은 직접 실행하고 ②(FoundationPose)는 시뮬레이터의 정답 자세로 대신했다. Grasp Editor로 만든 내 잡기 파일로 UR10e가 상자를 집어 옮겼다.

### 학습 목표

공식 과정 S-OV-41 (GTC 2025) M1~M2

| 공식 M2 단계 | 오늘 | 절 |
| --- | --- | --- |
| ① 검출 (RT-DETR) | 직접 실행 (따로) | 15-3 |
| ② 6D 자세 (FoundationPose) | Isaac Sim 정답 자세(TF)로 대신 | 15-4 |
| ③ 잡기 자세 (Grasp Editor) | 직접 만듦 | 15-2 → 15-4 |
| ④ 경로 (cuMotion + MoveIt) | 직접 실행 | 15-4 |

이어지는 내용: [3주차 · 1일차 · 창고 지도·로봇 두 대 Nav2·Simulation Interfaces·SIL 자동 시험](https://app.notion.com/p/42f47b7cc0d481e4a115cbe753464f36)

### 핵심 개념

#### Pick and Place 파이프라인

| 단계 | 하는 일 | 출력 |
| --- | --- | --- |
| ① RT-DETR | 트랜스포머 기반 실시간 물체 검출. 오늘 모델 = SyntheticaDETR(합성 데이터로만 학습, sdetr_grasp) | 물체마다 2D 상자 + class_id + score |
| ② FoundationPose | 2D 검출 결과와 물체 모델로 6D 자세(위치 + 방향) 추정 | T(카메라/로봇 → 물체) |
| ③ grasp 파일 | 물체 기준 그리퍼 자세 + 손가락 닫는 정도 | T(물체 → 그리퍼) |
| ④ cuMotion + MoveIt | cuMotion이 GPU로 충돌 없는 경로를 계획, MoveIt이 그 경로를 팔로 실행 | 관절 궤적 |

- 핵심 식: **그리퍼 목표 = 물체 자세 × grasp 자세** — `T(base_link → gripper_frame) = T(base_link → 상자) @ T(상자 → gripper_frame)`. 공식 `GraspReader.get_pose_for_pick_task()`와 같은 식.

#### 왜 GPU인가, 왜 나눠서 하나

- 같은 모델 한 장: CPU 약 91 ms, GPU 약 13 ms(약 7배). CPU는 코어를 다 쓰고도 30 fps 카메라를 못 따라간다.
- 공식 과정은 클라우드 GPU 두 대(① Isaac Sim UR10e 장면, ② Isaac ROS 검출·자세·cuMotion)를 ROS 2로 잇는다. 이 과정은 수강생 PC 한 대(호스트 Isaac Sim 5.1 + Day 15 컨테이너).

| GPU 메모리 (RTX 5070 Ti Laptop 12 GB) | 사용량 |
| --- | --- |
| 15-3 장면 + 검출 | 7.6 GB (Isaac Sim 5.2 + RT-DETR 0.9 + 기타 1.4) |
| 15-4 장면 + cuMotion Pick and Place | 최대 약 10 GB |
| 참고: 공식 권장 | Isaac Sim 쪽만 25 GB 이상 |

| 결정 | 이유 |
| --- | --- |
| FoundationPose 대신 정답 자세 | Pick and Place만으로 12 GB 중 약 10 GB |
| 검출을 따로 실행 | 검출 + Pick and Place를 한 GPU에 같이 못 올림 |
| Day 15 전용 컨테이너 | 공용 이미지에 설치하면 MoveIt 버전이 섞여 실행 안 됨 |

#### 잡기 자세(grasp)와 프레임

- 잡기 자세 = 물체 기준 그리퍼의 위치·방향 + 손가락을 닫는 정도. Grasp Editor로 손가락을 닫아 보고 잡히면 저장한다.
- Rigid Body Frame = 상자 원점(15-4가 상자 위치를 알려 주는 기준점), Gripper Frame = 그리퍼 바닥 `robotiq_base_link`(cuMotion이 팔 끝을 보내는 목표점). grasp_frame은 그보다 0.2 m 앞(손가락 끝 쪽) → grasp 파일의 거리가 약 0.2 m인 이유.
- 판정: 손가락이 0.79 전에 멈추면(상자에 막힘) 통과, 0.79까지 닫히면 실패. **끝까지 닫힘 = 놓침.**
- 시험이 확인하지 않는 것: 중력이 꺼져 있어 '막히는가'만 본다(무게를 버티는지는 아님). 상자는 고정이 아니라 손가락에 밀리면 움직이고 기울어진다. 힘을 보려면 Add External Rigid Body Forces.

### 실습 / 코드

#### 1. Grasp Editor — 잡기 자세 만들기 (15-2)

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** '물체를 어디를, 어떤 방향으로, 얼마나 쥐면 잡히는가'를 시뮬레이터에서 시험해 파일로 남긴다. 이 파일이 15-4에서 로봇이 실제로 집을 때 그대로 쓰인다.
> - **실제로는:** 물류 현장의 물건마다 잡기 후보를 미리 만들어 두고, 로봇은 그중 팔이 닿고 충돌이 없는 것을 고른다. 시뮬레이터로 만들면 실물로 수백 번 잡아 보는 시행착오를 줄인다. (보충)
> - **확인한 것:** Z 0.70·0.72·0.74는 통과(손가락 약 0.6에서 멈춤), 0.80은 끝까지 닫히며 상자를 쳐 내 실패. 저장되는 것은 '지금 놓인 상대 위치'이라 상자를 그리퍼 아래로 옮겨야 한다.

```bash
# 장면 열기 (상자를 2F-140 아래로 옮기고 수프 캡은 옆으로) — "box moved under 2F-140"이면 다음
~/nvidia_dli/isaacsim/isaac-sim.sh --exec ~/nvidia_dli/day15/labs/grasp_authoring_scene.py
```

- 원래 장면은 2F-140 아래에 수프 캡이 있다. 안 옮기면 수프 캡을 잡은 자세가 저장돼 15-4에서 허공을 집는다.

1. Tools > Robotics > Grasp Editor (오른쪽 아래 Property 옆).
1. 입력:

```
Select Gripper    : /Robotiq_2F_140_physics_edit
Select Rigid Body : /Assets/mac_n_cheese_centered        # Stage 우클릭 → Copy Prim Path
Export File Path  : /home/<사용자>/nvidia_dli/work/day15/grasps_mac_and_cheese.yaml   # ~ 쓰면 저장 실패
```

1. READY → 상자가 충돌하는 물리 물체가 되고, 중력이 꺼지고(시험 중 안 떨어지게), 자동 Play, 버튼은 START OVER로. Console의 gear_large 빨간 줄은 무시.
1. 기준 프레임: Rigid Body Frame = 상자 원점, Gripper Frame = 그리퍼 바닥 → 관절 설정.
1. Author Grasp의 SIMULATE → Status: Closing Gripper... → Passed Grasp Testing → EXPORT → RESET.
1. 두 번 더: Stage에서 Robotiq_2F_140_physics_edit의 Translate Z = 0.72 → SIMULATE → EXPORT → RESET, Z 0.74로 한 번 더.

```yaml
# ~/nvidia_dli/work/day15/grasps_mac_and_cheese.yaml (일부)
object_frame: /Assets/mac_n_cheese_centered
gripper_frame: /Robotiq_2F_140_physics_edit/robotiq_base_link
grasps:
  "grasp_0":
    confidence: 1.0                                   # 우선순위
    position: [-0.0019, 0.1994, 0.0096]                # 상자 원점 → 그리퍼 바닥, 약 0.20 m
    orientation: {w: -0.0072, xyz: [-0.0129, 0.7252, -0.6883]}   # 그리퍼가 상자 쪽(아래)을 향함
    cspace_position:
      finger_joint: 0.5984                            # 잡았을 때 손가락 (막혀 멈춘 각도)
    pregrasp_cspace_position:
      finger_joint: 0.0335                            # 다가갈 때 손가락 (열림)
```

```
$ python3 ~/nvidia_dli/day15/labs/check_grasps.py
이름     거리 [m]  손가락  confidence  판정
grasp_0  0.199     0.599   1.0         정상
grasp_1  0.218     0.606   1.0         정상
grasp_2  0.233     0.621   1.0         정상
결과: 통과 — 15-4 에서 이 파일을 그대로 씁니다
```

- 확인 기준: 거리 약 0.2 m(0.5 m 이상이면 장면 열기부터 다시), 손가락 약 0.6(0.79 근처면 그 잡기 빼고 다시). 15-4의 `gripper_closed_position 0.6`이 이 cspace_position에 맞춘 값.
- 못 마쳤으면 15-4에서 `labs/grasps_mac_and_cheese_example.yaml`.

#### 2. RT-DETR — 장면 카메라로 물체 검출, CPU vs GPU (15-3)

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** Pick and Place의 첫 단계인 '무엇이 어디 있나'를 직접 돌리고, 같은 모델을 CPU와 GPU로 재서 GPU 가속이 왜 필요한지 숫자로 확인한다.
> - **실제로는:** 로봇 인식은 카메라 속도(30 fps 이상)를 따라가야 하고 그 뒤에 자세 추정·경로 계획까지 돈다. 검출 하나에 90 ms를 쓰면 나머지 단계를 돌릴 시간이 없다. 합성 데이터만으로 학습한 모델(SyntheticaDETR)이 실제로 쓰이는 사례이기도 하다(2주차 3일차 SDG). (보충)
> - **확인한 것:** 상자 score 0.95, 검출 속도는 카메라 속도 그대로(약 10.6 Hz). GPU가 CPU보다 약 7배 빠르다. 작은 수프 캡(약 18×32 픽셀)은 점수가 기준에 못 미쳐 안 잡혔다.

```bash
# 터미널 2 (호스트): Day 15 컨테이너 — 공용 Isaac ROS 이미지 위에 Day 15 층만 더함
docker build -t isaac_ros_day15:latest ~/nvidia_dli/day15/docker      # 한 번 (1~2분, 약 2.2 GB)
~/nvidia_dli/day15/docker/day15_container.sh                         # 터미널마다: 컨테이너로 (두 번째부터는 같은 컨테이너에 새 셸)

# 컨테이너 안: RT-DETR 에셋·모델 받기 (호스트에 남아 다시 안 받음)
bash /workspaces/day15/labs/install_rtdetr.sh

# 터미널 1 (호스트): UR10e 장면 (15-4와 같은 장면, 카메라 1920×1200 약 10 Hz)
cd ~/nvidia_dli/day15/labs
export ROS_DISTRO=jazzy RMW_IMPLEMENTATION=rmw_fastrtps_cpp
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$HOME/nvidia_dli/isaacsim/exts/isaacsim.ros2.bridge/jazzy/lib
~/nvidia_dli/isaacsim/python.sh sim_pick_and_place.py --object mac_n_cheese

# 터미널 2 (컨테이너): 공식 launch + rqt Image View
ros2 launch /workspaces/day15/labs/rtdetr_ur10e.launch.py

# 터미널 3 (컨테이너): 속도·GPU 재기
timeout 12 ros2 topic hz /detections_output
ros2 topic echo --once /detections_output | grep -E 'class_id|score'
nvidia-smi --query-gpu=utilization.gpu,memory.used,memory.total --format=csv
```

- 토픽 이름 맞추기: 공식 launch 입력은 `image_rect_color`, 장면 카메라는 `image_raw` → relay로 이름만 넘겨 공식 launch를 그대로 씀.
- 수프 캡이 안 잡히는 이유: 점수 약 0.57(직접 실행) → TensorRT에서는 0.5 미만, 화면에서 약 18×32 픽셀로 작음, 장면·거리·크기에 따른 내용 차이(2주차 3일차).

```bash
# CPU vs GPU (터미널 1·2를 끄고 컨테이너에서, 같은 모델로 640×640 한 장)
pip install --user --break-system-packages onnxruntime     # 컨테이너를 새로 띄우면 다시
python3 /workspaces/day15/labs/rtdetr_cpu_vs_gpu.py
# [CPU] onnxruntime (32 스레드): 90.6 ms / 장 → 11.0 장/초
# [GPU] TensorRT 엔진: 13.36 ms / 장 → 75 장/초   → 약 7배
```

#### 3. 저사양 Pick and Place — 정답 자세 + cuMotion (15-4)

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 장면 → 팔 드라이버 → 경로 계획 → 잡을 자세 → Pick and Place를 한 단계씩 쌓아, 어느 단계에서 문제가 생겨도 어디인지 알 수 있게 한다. 자세 추정은 정답으로 대신해 '잡기 + 경로'만 정확히 시험한다.
> - **실제로는:** 정답 자세(TF) 자리에 FoundationPose 출력만 넣으면 실제 파이프라인이 된다. 인식을 다른 것으로 바꿔도 뒷단(cuMotion·MoveIt)은 그대로라는 것이 단계를 나눈 구조의 장점이다. (보충)
> - **확인한 것:** 네 번 모두 SUCCEEDED, 상자 0.32~0.44 m 이동. 잡기 계획 2초·놓기 계획 11~12초, GPU 메모리 최대 약 10 GB. 닿을 수 없는 목표는 cuMotion이 실패(error_code −31)로 알려 준다.

| 터미널 | 어디서 |
| --- | --- |
| 1 | 호스트 — Isaac Sim (6단계까지 켜 둠) |
| 2 · 3 | 컨테이너 — `day15_container.sh`를 각각 (15-3 컨테이너 그대로, 추가 설치 없음) |

**2단계 — 장면** (터미널 1, 15-3과 같은 명령)

```
[day15] 로봇 베이스 xyz = (-0.218, -0.572, +0.130) ... → 베이스 아래 탁자까지 0.120 m 떠 있음
[day15] 받침대 추가: 높이 0.120 m (보이기만 함, 충돌 없음)
[day15] TF 대상 추가: /mac_n_cheese_centered → 프레임 이름 mac_n_cheese_centered
[day15] mac_n_cheese world xyz = (-0.452, +0.076, +0.088) 시작점에서 0.000 m
```

- `sim_pick_and_place.py`: 장면을 열고 Play(관절 상태·TF를 ROS로), 상자를 TF 대상에 추가(FoundationPose 결과 자리에 들어갈 정답 자세), 로봇 아래 받침대, 상자 위치를 계속 출력(6단계에서 옮겨졌는지 숫자로).

```bash
# 터미널 2 (컨테이너): ROS로 나오는지
ros2 topic hz /isaac_joint_states                          # average rate: 25.8
ros2 run tf2_ros tf2_echo base_link mac_n_cheese_centered  # Translation: [-0.645, -0.233, -0.027]
```

**3단계 — 팔 드라이버**

```bash
ros2 launch /workspaces/day15/labs/arm_driver.launch.py     # 터미널 2
python3 /workspaces/day15/labs/arm_check.py                # 터미널 3, 몇 초 뒤
# 팔 shoulder_pan +0.30 rad: 성공 / +0.00 rad: 성공 / 그리퍼 0.5: 성공 / 0.0: 성공 → 4단계로
```

| arm_driver 노드 | 하는 일 |
| --- | --- |
| isaac_sim_joint_parser | Isaac Sim 관절 ↔ ROS 관절 토픽 |
| robot_state_publisher | URDF + 관절 → TF |
| ros2_control | 팔·그리퍼 액션 |
| move_group (MoveIt) | 4단계의 경로를 실행 |

**4단계 — cuMotion GPU 경로 계획**

```bash
# 터미널 2 — 3단계를 끄고 이것만 (안에서 3단계를 include). "cuMotion is ready for planning queries!"를 기다림
ros2 launch /workspaces/day15/labs/cumotion_planner.launch.py

# 터미널 3
python3 /workspaces/day15/labs/move_to_pose.py                               # 홈 자세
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
# cuMotion 계획 성공 (0.42 s)   → 세 잡기 모두 상자 바로 위 0.2 m = 15-2 파일이 제대로 만들어짐
```

**6단계 — Pick and Place** (4·5단계에서 팔을 움직였으므로 터미널 1을 끄고 다시 실행)

```bash
# 터미널 2 — 4단계를 끄고 이것만 (안에서 4단계 → 3단계를 include)
ros2 launch /workspaces/day15/labs/pick_and_place.launch.py \
  object_frame:=mac_n_cheese_centered grasps_file:=/workspaces/work/day15/grasps_mac_and_cheese.yaml

# 터미널 3 — 집어서 place_pose(KLT 상자 위)로
ros2 action send_goal --feedback /pick_and_place isaac_manipulator_interfaces/action/PickAndPlace \
  '{class_id: "mac_n_cheese", gripper_closed_position: 0.6,
    place_pose: {position: {x: -0.25, y: -0.35, z: 0.50},
                 orientation: {w: 0.017994, x: -0.677772, y: 0.734752, z: 0.020993}}}'
```

```
Goal finished with status: SUCCEEDED
[pick_and_place_orchestrator]: Planning time for pick phase: 1.99 seconds
[object_attachment]: Could not find valid subscriber data to attach object   ← 5번 시도 후
[pick_and_place_orchestrator]: Fallback object attached
[pick_and_place_orchestrator]: Planning time for place phase: 12.03 seconds
[day15] mac_n_cheese world xyz = (-0.544, -0.352, +0.092) 시작점에서 0.437 m
```

| 오케스트레이터 순서 | 쓰는 것 |
| --- | --- |
| 1. grasp 자세 → 접근·잡기·들기 경로 | 정답 TF + 15-2 파일, cuMotion |
| 2. 실행 → 그리퍼 닫기 | 3단계의 두 액션 |
| 3. 상자를 그리퍼에 붙이기 | 깊이 영상 없음 → 구로 대신 (Fallback) |
| 4. 놓을 자리로 → 그리퍼 열기 | cuMotion |

### 환경 메모

| 항목 | 공식 과정 (S-OV-41) | 이 과정 |
| --- | --- | --- |
| 버전 | Humble · Isaac Sim 4.x · Isaac ROS 3.2 | Jazzy · Isaac Sim 5.1 · Isaac ROS 4.0 |
| 환경 | 클라우드 GPU 두 대, 설치된 랩 이미지(브라우저 접속) | 수강생 PC 한 대, 공용 Isaac ROS 이미지 + Day 15 층 |
| Grasp Editor 장면 | 그리퍼가 상자 위에 미리 놓임, 파일을 눈으로 확인 | 상자를 스크립트로 옮겨 염, `check_grasps.py`로 확인 |
| 검출 | Pick and Place 안에서 | 검출만 따로 (공식 launch + relay), CPU vs GPU 비교 추가 |
| 물체 자세 | RT-DETR + FoundationPose | Isaac Sim 정답 TF |
| Pick and Place 실행 | launch 하나 + behavior tree, `sim_launch_params.yaml` | 2단계~6단계로 쌓음(오케스트레이터만), `labs/pick_and_place_params.yaml` |

### 문제 해결

| 증상 | 원인 | 해결 |
| --- | --- | --- |
| 15-4에서 그리퍼가 허공을 집음 | 상자를 옮기지 않고 수프 캡을 잡은 자세를 저장 | `grasp_authoring_scene.py`로 장면 열기 |
| grasp 파일이 안 생김 | Export 경로에 `~` 사용 | `/home/&lt;사용자&gt;/...` 전체 경로 |
| Z 0.80에서 상자가 튕겨 나감 | 끝까지 닫히며 상자를 침(실패) | EXPORT 하지 말고 RESET |
| 상자가 사라짐 | 실패 시험 뒤 / 그리퍼를 옮기다 밀어 냄 / 눈 아이콘 꺼짐 | RESET / START OVER로 장면부터 / 눈 아이콘 켜기 |
| 수프 캡이 검출 안 됨 | score가 기준(0.5) 아래, 화면에서 작음 | 오늘은 상자만 검출·집음 |
| 검출 + Pick and Place 동시 실행 불가 | GPU 12 GB 부족 | 검출을 끄고 Pick and Place |
| `Could not find valid subscriber data to attach object` | 깊이 영상이 없음 | 정상 — 구로 대신 붙임(Fallback) |
| 계획 실패 error_code −31 | 닿을 수 없거나 충돌하는 자세 | 목표 자세 바꾸기 |
| Pick and Place 전 팔이 엉뚱한 자세 | 4·5단계에서 팔을 움직임 | 터미널 1(장면)을 끄고 다시 실행 |
| 공용 이미지에 설치했더니 실행 안 됨 | MoveIt 버전이 섞임 | Day 15 전용 컨테이너 |

### 내 메모 (RemNote)

[RemNote 12월 8일 데일리 문서](https://www.remnote.com/w/6ad729eabbafaa9b9157b9c2/December-8th-2026-LtWxPaRVgNNF5r0wG)에 적어 둔 메모를 옮기고, 틀린 부분은 고쳤다(아래 '고친 내용' 참고).

**Grasp Editor**

- 그리퍼의 손가락을 기준점으로 하면 안 된다 → Gripper Frame은 그리퍼 바닥(`robotiq_base_link`). cuMotion이 팔 끝을 보내는 목표점이기 때문
- confidence : 잡기 후보의 우선순위(오늘은 모두 1.0)
- cspace_position : 잡았을 때의 손가락 관절 각도 (상자에 막혀 멈춘 각도, 약 0.6)
- pregrasp_cspace_position : 잡기 전(다가갈 때) 손가락 각도 (열림, 약 0.03)
- confidence score 가 동일할 때에는 자세의 cost 중 가장 적은 것을 고른다

**Pick and Place**

- 카메라와 로봇 팔의 좌표계 변환이 필요함 ⇒ TF 변환
- 카메라에서의 물체의 좌표를 로봇 팔로 변환하는 행렬 M이 있다. 이 M(카메라 ↔ 로봇 사이의 위치·방향)을 구하는 과정이 hand-eye calibration
- rectified : 렌즈 왜곡을 펴서(스테레오면 두 영상의 행까지 맞춰) 보정한 영상. 공식 launch 입력 토픽 이름 `image_rect_color`의 rect
- camera calibration : 카메라의 내부 파라미터(초점거리·주점·왜곡 계수)를 구하는 것. rectify의 전제
- watch -n 1 (명령어) : 1초를 주기로 명령어 반복

**MoveIt, cuMotion**

- MoveIt Setup Assistant(wizard) : 내 로봇 전용 MoveIt 설정 패키지를 만듦
- TCP (Tool Center Point) : 공구(그리퍼)의 작업 기준점. 팔의 위치·자세를 맞추는 기준이며, 오늘의 grasp_frame(그리퍼 바닥에서 0.2 m 앞, 손가락 끝 쪽)이 이에 해당
- FoundationPose : 물체의 6D 자세(위치 + 방향)를 추정하는 모델
- RT-DETR : 물체 검출(종류 + 화면 속 2D 상자) ⇒ FoundationPose : 물체 6D pose 계산 ⇒ grasp 자세 : 물체 자세 × grasp 파일로 그리퍼 목표 자세 계산 ⇒ cuMotion : 목표까지 충돌 없는 경로 계획(GPU) ⇒ MoveIt : 그 경로를 따라 팔을 실제로 움직임

**고친 내용**

| 원래 메모 | 고친 것 | 이유 |
| --- | --- | --- |
| confidence score : 성공 통과 기준 | 잡기 후보의 우선순위 | 통과 기준은 '손가락이 0.79 전에 막혀 멈추는가'. confidence는 여러 후보 중 어느 것을 먼저 쓸지 |
| pregrasp_position | pregrasp_cspace_position, 손가락 각도 | 실제 키 이름. 팔 자세가 아니라 다가갈 때의 손가락 열림 정도 |
| grasp_pose : 그리퍼의 경로 탐색 (cuMotion) | grasp 자세 = 목표 자세 계산, 경로는 cuMotion | grasp는 '어디로' 갈지(목표), cuMotion은 '어떻게' 갈지(경로). 서로 다른 단계 |
| RT_DETR : 물체 위치 추정 | 물체 검출(2D 상자) | 3D 위치·방향은 FoundationPose가 구함. RT-DETR는 화면 속 상자와 종류만 |
| Foundation pose : 물체의 좌표 계산 알고리즘 | 6D 자세 추정 모델 | 위치뿐 아니라 방향까지, 딥러닝 모델 |
| rectified, camera calibration, TCP : (비어 있음) | 뜻 채움 | 설명이 없었음 |
| 손가락 기준점, hand-eye, Moveit wizard | 이유·정식 이름 보충 | 틀린 건 아니지만 뜻을 분명히 |

- 'confidence가 같으면 cost가 가장 적은 자세'는 강의자료에 없는 내용이라 확인하지 못해 그대로 두었다.

### 내 PC 측정값 (과제)

| 항목 | 강사 PC (RTX 5070 Ti Laptop 12 GB) | 내 PC |
| --- | --- | --- |
| GPU 이름 · 메모리 | RTX 5070 Ti Laptop · 12 GB |   |
| 검출 속도 · score | 10.6 Hz · 0.95 |   |
| 검출 중 GPU 메모리 · 사용률 | 7.6 GB · 90 % |   |
| 한 장 처리 CPU · GPU | 90.6 ms · 13.4 ms |   |
| 잡기 · 놓기 계획 시간 | 2.0 s · 12.0 s |   |
| Pick and Place GPU 메모리 최대 | 약 10 GB |   |
| 상자가 옮겨진 거리 | 0.44 m |   |

표를 보고 답하기:

1. 검출 속도를 정한 것은 모델인가, 카메라인가?
1. GPU가 CPU보다 몇 배 빨랐나? 30 fps를 CPU로 따라갈 수 있나?
1. Pick and Place GPU 메모리 최대에 FoundationPose를 더하면 내 GPU에 들어갈까?
1. 놓기 계획이 잡기 계획보다 오래 걸린 이유는?

### 복습 질문

> [!question]- Q1. Pick and Place의 네 단계와, 오늘 ②를 정답으로 대신한 이유는?
> ① RT-DETR 검출 → ② FoundationPose 6D 자세 → ③ grasp 자세 → ④ cuMotion 계획 + MoveIt 실행. Pick and Place만으로 GPU 12 GB 중 약 10 GB를 써서 FoundationPose를 같이 올릴 수 없었다.

> [!question]- Q2. Grasp Editor의 통과·실패 기준은? 이 시험이 확인하지 않는 것은?
> 손가락이 0.79 전에 상자에 막혀 멈추면 통과, 끝까지 닫히면 실패(놓침). 중력이 꺼져 있어 무게를 버티는지는 보지 않는다.

> [!question]- Q3. Grasp Editor를 열기 전에 상자를 2F-140 아래로 옮기는 이유는?
> 지금 놓인 상대 위치가 그대로 '상자 기준 그리퍼 자세'로 저장되기 때문이다. 안 옮기면 수프 캡을 잡은 자세가 저장돼 허공을 집는다.

> [!question]- Q4. 그리퍼 목표 자세는 어떻게 계산하나?
> `T(base_link → gripper_frame) = T(base_link → 상자) @ T(상자 → gripper_frame)`. 앞은 물체 자세(공식: FoundationPose, 오늘: 정답 TF), 뒤는 grasp 파일의 position·orientation.

> [!question]- Q5. grasp 파일의 거리가 약 0.2 m인 이유는?
> Gripper Frame이 그리퍼 바닥(robotiq_base_link)이고, 손가락 끝 쪽 grasp_frame은 그보다 0.2 m 앞이다. 상자를 손가락 사이에 두려면 그리퍼 바닥은 상자에서 약 0.2 m 떨어져 있어야 한다.

> [!question]- Q6. 검출 속도 10.6 Hz는 모델이 정한 것인가, 카메라가 정한 것인가?
> 카메라(약 10 Hz). GPU 엔진은 한 장에 13 ms(75장/초)라 더 빠르게 처리할 수 있다. CPU(90 ms, 11장/초)는 30 fps를 못 따라간다.

> [!question]- Q7. cuMotion과 MoveIt은 각각 무엇을 맡나?
> cuMotion은 GPU로 충돌 없는 경로를 계획하고(get_plan_pose), MoveIt은 그 경로를 ros2_control로 팔에 실행한다(execute_plan). 닿을 수 없는 목표면 cuMotion이 실패(error_code −31)를 알려 준다.

### 다음에 할 것

- [ ] 과제: 위 '내 PC 측정값' 표 채우고 질문 4개 답하기
- [ ] 미션: 내가 만든 grasp로 수프 캡 옮기 — 15-2 장면을 `--object soup_can`으로 열고 그리퍼 높이를 바꿔 grasp 3개 이상 → `check_grasps.py` → 15-4의 2·6단계를 수프 캡 대상으로(6단계에 내 grasp 파일). 약 0.7 m 옮겨지면 성공, 공식 grasp 파일 결과(0.72 m)와 비교. Passed여도 손가락 0.78 이상이면 다시 만들기
- [ ] 해 볼 것: 그리퍼를 Z축으로 90° 돌려 다른 면 잡기 / External Force 5 N을 넣고 같은 자세 다시 시험 / Import Grasps From File로 만든 잡기 다시 보기
- [ ] 해 볼 것: 검출 중·Pick and Place 중 각각 `nvidia-smi -l 1`로 GPU 사용률·메모리 비교 (cuMotion이 계획하는 순간)
- [ ] 해 볼 것: 수프 캡을 기본값으로 실행 (2단계 `--object` 빼기, 6단계 인자 없이 → 공식 수프 캡 grasp 파일·class_id "soup_can"·닫힘 0.5)

### 이날 배운 것의 의미

- **로봇팔의 자율 작업 파이프라인을 한 번에:** 이동로봇이 '지도 → 위치추정 → 계획 → 제어'라면, 로봇팔은 '검출 → 6D 자세 → 잡기 → 경로 계획·실행'이다. 자율화 5단계가 로봇팔에서는 이렇게 바뀐다는 것을 단계별로 쌓아 확인했다.
- **'어디로'와 '어떻게'는 다른 문제다:** 그리퍼 목표 = 물체 자세 × grasp 자세(어디로), 그 목표까지 충돌 없는 길 = cuMotion(어떻게). 좌표계 변환(TF)을 곱해 가는 것이 로봇팔 작업의 뼈대다.
- **GPU 가속의 이유와 한계를 숫자로:** 같은 모델이 GPU에서 7배 빨랐지만, 모델을 다 올리면 12 GB GPU 한 장에 들어가지 않았다. 실제 시스템 설계에서 연산 속도뿐 아니라 GPU 메모리 예산도 제약이라는 것을 보여 준다. 2주차 3일차 HIL의 'GPU가 병목'과 같은 맥락이다. (보충)
- **시뮬레이터의 정답으로 단계를 나눠 시험:** 인식(②)을 정답으로 대신하면 잡기·경로가 맞는지만 따로 검증할 수 있다. 나중에 실패하면 인식 문제인지 계획 문제인지 가르는 기준이 된다 — 2주차 2일차 'rosbag으로 먼저 시험'과 같은 원칙이다.
- **합성 데이터의 실전 사례:** 오늘 검출 모델(SyntheticaDETR)은 합성 데이터만으로 학습한 것이다. 2주차 3일차에 직접 해 본 SDG가 제품 수준 모델로 이어지는 모습이다. 다만 작은 수프 캡처럼 내용 차이는 여전히 남는다.
