---
title: "4주차 · 1일차 · 정책을 ONNX로 내보내고, PL-2M 팔 학습 준비: TF·URDF → Isaac Sim → drive 값 → Reach task 학습"
date: 2026-12-14
description: "STEP 3을 ONNX 파일 하나(정규화 포함)로 마무리해 '실물'에서 20번 모두 세웠고, STEP 4에서는 PL-2M의 설계 파일(URDF)을 좌표계 tree로 이해해 Isaac Sim에 들인 뒤 모터 값(강성 500·감쇠 35 + 중력 보상)을 정하고, OpenArm Reach task를 항 목록으로 읽어 학습했다 — 방향 보상을 빼면 자리는 0.3 cm로 더 맞지만 방향은 63.6°까지 틀어졌다."
tags:
  - "강화학습"
  - "ROS-2"
  - "OpenUSD"
  - "Isaac-Lab"
notion_id: 43747b7c-c0d4-81c2-ad84-fa467dc0fabc
---

> 1일차 · STEP 3 (3-8~3-9) · STEP 4 (4-1~4-6) — ONNX 내보내기 · ANYmal-C 사례 · PL-2M 준비 · TF와 URDF · Isaac Sim 가져오기 · drive 값 · Reach task(Manager-Based) · 학습

STEP 3(진자 Sim-to-Real)를 마무리하고 STEP 4(관절 7개짜리 팔 학습)를 시작한 날이다. 오전에는 고른 정책을 **ONNX 파일 하나**로 내보내 '실물'에서도 똑같이 20번 서는 것을 확인했고(3-8), 실제 로봇 ANYmal-C의 과제 코드에서 STEP 3에서 직접 만든 장치들을 다시 찾아 읽었다(3-9). 이어서 STEP 4에서는 핑크랩의 양팔 로봇 **PL-2M**을 시뮬레이터에 들여와 움직일 준비를 하고(4-1~4-4), Isaac Lab에 들어 있는 **OpenArm Reach** 과제를 항 목록으로 읽은 뒤 학습시켜, 보상 한 줄을 빼면 정책이 어떻게 달라지는지 숫자로 견줬다(4-5·4-6).

> [!note] 🧭 **오늘의 흐름 한눈에 — 이 페이지는 이 질문 사슬을 따라 읽는다**
> 1. **학습한 정책을 로봇에 어떻게 넘기지?** → 신경망 + 관측 정규화를 파일 하나(ONNX)로 묶는다 (3-8)
> 1. **실제 로봇 과제에도 STEP 3의 장치가 있나?** → ANYmal-C에 액추에이터 네트워크·랜덤화·잡음·벌점이 다 있다 (3-9)
> 1. **이제 진자(관절 1개) 대신 진짜 로봇 팔을 학습시키려면?** → 먼저 로봇의 설계 파일(URDF)이 필요하다 (4-1)
> 1. **그 설계 파일에는 뭐가 적혀 있지?** → 좌표계들의 부모-자식 관계(TF tree) + 질량·관절 한계 (4-2)
> 1. **그 파일을 시뮬레이터에 들이면?** → 강체 33개·관절 32개짜리 로봇이 바닥에 선다. 그런데 모터 세기는 임시값이다 (4-3)
> 1. **모터 세기는 어떻게 정하지?** → 강성(용수철)·감쇠(댐퍼) 두 값 + 팔 무게를 미리 받쳐 주는 중력 보상 (4-4)
> 1. **로봇이 준비됐으면 "무엇을 배울지"는 어떻게 적지?** → Manager-Based: 목표·행동·관측·보상·끝·리셋·단계를 **항 목록**으로 적는다 (4-5)
> 1. **돌려 보면?** → 4분 반 만에 손이 1 cm 안으로 간다. 방향 보상을 빼면 방향은 버린다 = 보상이 곧 목표 (4-6)
>
> → 3~6은 **로봇 준비**, 7~8은 **강화학습**. 다음 시간(4-7)에 이 둘을 합쳐 Reach task의 로봇을 PL-2M으로 바꾼다.

![](../attachments/notion/43747b7cc0d481e4b9e6fb66d5c5a814.png)

그림 — 오늘의 지도

> **읽는 법:** 위 줄은 STEP 3을 마무리한 두 절, 아래 줄은 STEP 4의 여섯 절이다. 파란 상자는 로봇을 시뮬레이터 안에서 움직일 수 있게 만드는 일, 초록 상자는 그 로봇에게 무엇을 할지 가르치는 일이다.
> **알 수 있는 것:** 오늘 배운 것은 크게 '정책을 로봇에 넘기기'와 '새 로봇 팔을 학습시킬 준비'로 나뉜다. 4-2~4-4에서 로봇을 준비하는 데 시간이 많이 드는 이유는, 정책이 내는 것은 목표뿐이고 움직임은 로봇 설정이 만들기 때문이다.

### 먼저 알아 둘 말

STEP 4가 어렵게 느껴지는 가장 큰 이유는 새 낱말이 한꺼번에 쏟아지기 때문이다. 아래 표를 먼저 훑고, 본문에서 막히면 여기로 돌아온다.

| 낱말 | 한 줄 뜻 | 비유 (보충) | 처음 나오는 곳 |
| --- | --- | --- | --- |
| 좌표계 (frame) | 원점 하나 + X·Y·Z 세 축. 로봇에는 부품마다 하나씩 있다 | 부품마다 붙은 '내 기준 방향표' | 4-2 |
| TF | 두 좌표계(부모·자식) 사이의 관계 = 이동 (x, y, z) + 회전 | "어깨에서 팔꿈치는 앞으로 15 cm, 이만큼 돌아가 있음" | 4-2 |
| TF tree | TF를 부모-자식으로 이어 붙인 나무. 좌표계마다 부모는 하나 | 가계도. 길만 이어지면 누구와 누구 사이든 계산할 수 있다 | 4-2 |
| URDF | 로봇의 TF tree + 모양 + 질량·관성 + 관절 한계를 적은 XML 파일 | 로봇의 설계도 | 4-1·4-2 |
| xacro | URDF를 만드는 매크로 파일(include·arg) | 설계도 조각을 조립해 한 장으로 펴는 틀 | 4-2 |
| robot_state_publisher | URDF + 관절 각도(/joint_states) → 모든 좌표계의 TF를 내 주는 ROS 2 노드 | 설계도와 '지금 각도'로 각 부품 위치를 계산해 방송 | 4-2 |
| Importer | URDF를 Isaac Sim의 USD(강체·관절)로 바꿔 주는 도구 | 설계도를 보고 시뮬레이터 안에 실물 모형을 조립 | 4-3 |
| Articulation | 관절로 이어진 강체 묶음(로봇 하나). 뿌리는 base_footprint | 줄로 이어진 인형 한 벌 | 4-3 |
| drive / actuator | 목표 각도(또는 속도)를 받아 토크를 만드는 모터 모델 | 목표와 물리 사이의 '근육' | 4-3·4-4 |
| 강성 (stiffness, kp) | 목표에서 벗어난 각도만큼 당기는 세기 | 용수철의 세기 | 4-4 |
| 감쇠 (damping, kv) | 속도 차이만큼 붙잡는 세기 | 문의 댐퍼(쾅 닫히지 않게) | 4-4 |
| 중력 보상 | 자세마다 팔 무게를 버티는 데 필요한 토크를 미리 더함 | 팔 밑을 손으로 받쳐 줌 | 4-4 |
| Reach | 손(end-effector)을 목표 자리·방향으로 보내는 과제 | "저기 공중에 떠 있는 화살표에 손을 맞춰" | 4-5 |
| Manager-Based | 과제를 함수가 아니라 **항 목록(Cfg)**으로 적고, 계산은 매니저가 하는 방식 | 주문서에 항목만 적으면 주방(매니저)이 요리 | 4-5 |
| MISSING | 부모 Cfg가 비워 둔 칸. 로봇마다 채워야 task가 된다 | 빈칸 있는 양식 | 4-5 |
| Curriculum | 학습 도중에 보상의 가중치 등을 바꿈 | 처음엔 너그럽게, 익숙해지면 엄격하게 | 4-5 |
| Hydra 재정의 | 명령줄 끝에 `env.…=값`을 붙여 Cfg 값을 바꿈 | 파일을 고치지 않고 주문서 한 칸만 덧씀 | 4-6 |
| ONNX | 신경망을 프레임워크 없이 계산할 수 있게 담은 파일 형식 | 요리법을 어느 주방에서나 쓸 수 있게 표준 카드로 | 3-8 |

### 학습 목표

| 절 | 내용 |
| --- | --- |
| 3-8 | [실습] 정책 내보내기: ONNX |
| 3-9 | 실제 로봇의 사례 · STEP 3 정리와 퀴즈 |
| 4-1 | PL-2M 과 준비 (수업 묶음 · URDF 받기) |
| 4-2 | TF 와 URDF: 좌표계에서 로봇 설계 파일까지 |
| 4-3 | [실습] PL-2M 을 Isaac Sim 으로 |
| 4-4 | drive 값: 강성 · 감쇠 · 중력 |
| 4-5 | Reach task 읽기 (Manager-Based) |
| 4-6 | [실습] 학습 · 방향 보상을 빼면 |

이어지는 내용: 3주차 · 5일차 · 정책 고르기와 실물 진자, Reality Gap을 재서 줄이기

### Part 1. STEP 3 마무리 — 정책을 로봇에 넘기기

#### 1. 정책을 파일 하나로: ONNX (3-8)

> [!note] 🔗 **앞에서:** 3-7에서 범위 + 센서로 학습한 `model_1999.pt`가 '실물' 진자에서 20번 모두 섰다.
> **지금 왜:** `.pt` 파일은 Isaac Lab·rsl_rl·PPO 설정이 있어야 열린다. 실제 로봇의 제어기에는 그런 것이 없다.
> **이 절이 끝나면:** 제어기가 읽을 파일 `policy.onnx`(19 KB) 하나가 생기고, 그 파일로도 똑같이 20번 선다.

**쉽게 말하면:** 학습 결과(`.pt`)는 '요리사 + 주방 + 레시피 노트'가 다 있어야 쓸 수 있는 메모다. ONNX는 그 레시피를 표준 카드 한 장으로 옮겨 적은 것이라, `onnxruntime`이라는 작은 계산기만 있으면 어디서든 같은 계산을 한다.

![](../attachments/notion/43747b7cc0d481c8a1a1ea182af68949.png)

그림 — policy.onnx 안에서 일어나는 계산

> **읽는 법:** 점선 상자 안이 파일 한 개에 담긴 계산이다. 왼쪽에서 관측 6개가 들어가 정규화 → 신경망 → 자르기를 거쳐 행동 1개가 나온다. 아래 줄은 매달린 진자의 cos 값이 실제로 어떤 숫자가 되는지 계산한 예다.
> **알 수 있는 것:** 센서가 준 −1이 신경망에는 −2.29로 들어간다. 정규화를 파일 안에 넣어 두면 제어기는 평균·표준편차를 따로 챙길 필요 없이 관측만 넣으면 된다.

- 파일 안에 들어가는 계산(왼쪽 → 오른쪽): 관측 6개 → **정규화** (관측 − 평균) ÷ (표준편차 + 0.01) → 신경망 6 → 64 → 64 → 1 (ELU) → −1 ~ +1로 자름 → 행동 1개.
- 관측 6개의 순서: ① 팔 각도(rad) ② sin(진자 각도) ③ cos(진자 각도) ④ 팔 속도(rad/s) ⑤ 진자 속도(rad/s) ⑥ 직전 행동. 제어기는 **이 순서·이 단위**로 관측을 만들어 넣어야 한다.

**숫자로 보는 정규화 (3-8의 예):** 내보낼 때 찍힌 평균은 [0.018, −0.001, 0.543, −0.003, 0.043, 0.018], 표준편차는 [0.791, 0.515, 0.663, 3.313, 9.539, 0.557]. 진자가 매달려 있으면 cos = −1 → (−1 − 0.543) ÷ (0.663 + 0.01) ≈ **−2.29**가 신경망에 들어간다. 진자 속도의 표준편차(9.539)는 sin(0.515)의 약 19배 — 정규화가 없으면 속도 하나가 입력을 휩쓸어 버린다.

```bash
cd ~/nvidia_dli/IsaacLab
./isaaclab.sh -p -m pip install onnxruntime        # 한 번만: ONNX 파일을 읽어 계산하는 프로그램
./isaaclab.sh -p ~/Downloads/seongsu_step3/pendulum/export_onnx.py \
  --checkpoint ~/Downloads/seongsu_step3/pendulum/logs/2026-12-08_22-57-21_final/model_1999.pt   # 폴더 이름은 내 것
# → 평균·표준편차, "매달려 멈춘 관측에 대한 행동 +0.508", 저장: …/policy.onnx (19 KB)
./isaaclab.sh -p ~/Downloads/seongsu_step3/real/run_on_real.py --headless --tries 20 --seconds 8 \
  --onnx ~/Downloads/seongsu_step3/pendulum/logs/2026-12-08_22-57-21_final/policy.onnx      # --checkpoint 자리에 --onnx
```

```python
# export_onnx.py — 내보낸 뒤 확인 (47~52줄 일부)
hanging = torch.tensor([[0.0, 0.0, -1.0, 0.0, 0.0, 0.0]])   # '매달려 멈춘' 진자의 관측: 팔 0, sin 0, cos -1, 속도 0, 직전 행동 0
print(f"매달려 멈춘 관측에 대한 행동: {float(policy(hanging)):+.3f}")   # +0.508

# run_on_real.py — --onnx 갈래
session = onnxruntime.InferenceSession(args.onnx, providers=["CPUExecutionProvider"])   # CPU에서 계산
action = session.run(["action"], {"obs": observation["policy"].cpu().numpy()})[0]      # 정규화하는 줄이 없음 = 파일 안에서 함
```

- 결과: ONNX로도 **20번 중 20번**, 서는 시간 평균 1.73초 — `.pt`와 선 횟수·끝날 때·서는 시간이 모두 같고, 팔 최대 각도만 100° vs 101°로 1° 달랐다.
- 사슬 정리: 학습 → `model_1999.pt` → 내보내기 → `policy.onnx` → 제어기.

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 학습 환경 밖에서 정책을 돌리려면 학습 도구에 묶이지 않은 파일이 필요하다. 그리고 '학습 때와 똑같은 입력'이 되도록 정규화까지 함께 넣는 것이 핵심이다.
> - **실제로는:** 로봇 제어기(임베디드 PC·Jetson 등)는 학습 프레임워크 없이 ONNX·TensorRT 같은 추론 엔진으로 정책을 돌린다. 이 정도 크기의 신경망은 CPU만으로도 충분히 빠르다. (보충)
> - **확인한 것:** 파일만 바꿔 같은 평가를 했을 때 결과가 같았다 = 내보내기가 정책을 바꾸지 않았다.

#### 2. 실제 로봇의 과제에서는: ANYmal-C (3-9)

> [!note] 🔗 **앞에서:** 진자에서 Reality Gap을 줄이는 장치를 하나씩 손으로 만들었다(지연·가속·마찰·센서·범위).
> **지금 왜:** 그것이 장난감 문제에만 쓰이는 게 아니라는 것을, 실물 배치를 전제로 만든 Isaac Lab 과제(`Isaac-Velocity-Flat-Anymal-C-v0`, 1-6에서 학습해 봄)에서 확인한다.
> **이 절이 끝나면:** 3-1의 '세 갈래'가 실제 코드의 어느 줄인지 짝지을 수 있다.

| 장치 | ANYmal-C (Isaac Lab 코드) | 진자에서의 짝 |
| --- | --- | --- |
| 액추에이터 모델 | `ActuatorNetLSTMCfg`: 다리 관절 12개의 토크를 실제 ANYdrive 모터 데이터로 학습한 LSTM이 계산 | 지연 · 가속 배율을 재서 맞춤 (3-5·3-6) |
| 물리 값 랜덤화 | `randomize_rigid_body_mass`: 처음 한 번(startup) 몸통 질량에 −5 ~ +5 kg | 값의 범위 (min, max)를 리셋 때 진자마다 뽑음 (3-7) |
| 밀기 | `push_by_setting_velocity`: 10~15초마다 몸통 속도에 ±0.5 m/s | 없음(시작 자세·속도만 무작위) |
| 관측 잡음 | `Unoise`: 관절 각도 ±0.01, 관절 속도 ±1.5 (속도는 미분이라 잡음이 큼) | 눈금·잡음이 든 각도 → 그 차이로 속도 (3-7) |
| 벌점 | 토크 · 관절 가속도 · 행동 변화율 · 허벅지 접촉 | `arm_speed_weight` · `action_rate_weight` (2-2) |
| 관측 정규화 | **꺼 둠** (`actor_obs_normalization=False`) | 켜 둠 → 그래서 3-8에서 평균·표준편차를 함께 내보냄 |
| 특권 정보 | 이 과제는 정책·Critic이 같은 관측. 예시는 기어 조립 과제: Critic만 기어 위치·방향을 잡음 없이 봄 | 없음 (같은 관측 6개) |

- **PD 대신 신경망:** 탄성이 있는 액추에이터는 식(토크 = kp·Δ각도 + kv·Δ속도)으로 정확히 적기 어렵다 → 실제 모터의 입력·출력 기록으로 신경망을 학습해 그 신경망이 토크를 낸다. 정책 학습 중에는 이 신경망을 고정해 둔다.
- **비대칭 Actor-Critic:** Actor(정책)는 실물에서도 얻을 수 있는 관측만, Critic은 학습 때만 쓰이므로 시뮬레이터의 참값(특권 정보)까지 본다. Teacher-Student는 특권 정보를 보는 선생 정책을 먼저 학습하고, 학생 정책이 실물 관측만으로 따라 하게 증류한다(`anymal_d/agents/rsl_rl_distillation_cfg.py`).

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 진자에서 손으로 만든 장치가 실제 로봇 과제의 어느 줄에 해당하는지 짝지어, 남의 과제 코드를 읽을 때 '이건 Reality Gap을 위한 줄'이라고 알아볼 수 있게 한다.
> - **실제로는:** 실물 배치용 과제는 거의 늘 액추에이터 모델 + 랜덤화 + 잡음 + 벌점을 함께 쓴다. 한 가지만으로는 부족하다는 것을 STEP 3 사다리(0 → 0 → 18 → 20)가 보여 줬다. (보충)
> - **확인한 것:** ANYmal-C는 진자와 달리 관측 정규화를 끄고, PD 식 대신 학습된 LSTM으로 토크를 낸다. 장치의 이름은 같아도 쓰는 방식은 과제마다 다르다.

### Part 2. STEP 4 — 로봇 팔 하나를 학습시키기까지

> [!note] 🗺️ **STEP 4 전체 줄거리 (4-1의 '세 가지 목표')**
> - 진자는 관절 둘(팔·진자) → 이번에는 **관절 7개짜리 팔**. task는 Reach: 손을 목표 자리·방향으로 보낸다. 1-7에서 예고한 **Manager-Based** 방식을 실제로 쓴다.
> - 목표 ① **로봇 설정**: 모델 파일 · 시작 자세 · actuator의 강성과 감쇠 → 4-1~4-4
> - 목표 ② **task**: 여섯 가지 항 목록으로 Reach를 적음 → 4-5
> - 목표 ③ **보상을 바꾸면 정책이 어떻게 달라지는지** 숫자로 견줌 → 4-6
> - 순서의 요령: Isaac Lab 2.3.2에 이미 **OpenArm 한 팔짜리 Reach task**가 있다. 그 task로 먼저 학습하고(오늘), 다음에 로봇만 PL-2M으로 바꾼다(4-7). NVIDIA 공식 과정에서는 UR10으로 하는 내용이다.

#### 3. PL-2M 과 준비 (4-1)

> [!note] 🔗 **앞에서:** STEP 3까지는 수업이 만들어 준 진자 하나만 다뤘다.
> **지금 왜:** 진짜 로봇을 시뮬레이터에 들이려면 그 로봇의 **설계 파일(URDF)**이 먼저 있어야 한다. PL-2M의 URDF는 수업 묶음에 없고 공개 저장소에서 받아 만들어야 한다.
> **이 절이 끝나면:** `work/pl2m/pl2m.urdf`(링크 47개 · 관절 46개) 한 파일이 생긴다. STEP 4~6이 계속 이 파일을 쓴다.

**PL-2M은 어떤 로봇인가:** 핑크랩의 이동형 양팔 로봇. 크기 0.66 × 0.50 × 1.11 m, 질량 90.2 kg(URDF 기준). **움직이는 관절 20개 = 바퀴 2 + 팔 14(7 × 2) + 손가락 4(2 × 2)**. 설계는 '로보월드 2026 핑크랩 부스'를 옮긴 저장소 `github.com/PinkWink/pinklab_robotworld2026`에 있고, 패키지 셋으로 나뉜다: `vicpinky_description`(바퀴 달린 베이스) · `openarm_description`(팔) · `mobile_openarm_description`(둘을 합친 것).

```bash
# 터미널 1: 수업 묶음 (한 번만)
cd ~/Downloads
unzip seongsu_pinklab.zip
ln -s ~/Downloads/seongsu_pinklab ~/nvidia-dli-lecture     # 푼 폴더에 짧은 이름을 하나 더 붙임 → STEP 4~6이 모두 여기서 시작
# 터미널 2: 도구가 없을 때만 (없으면 prepare_pl2m.sh가 이 명령을 알려 주고 멈춤)
sudo apt install -y git python3-colcon-common-extensions
sudo apt install -y ros-jazzy-xacro
# 터미널 3: URDF 준비
cd ~/nvidia-dli-lecture
bash 37_pl2m_import/prepare_pl2m.sh
```

`prepare_pl2m.sh`가 하는 일 — 출력의 [1/3]·[2/3]·[3/3]이 곧 파일의 세 단계다:

1. **[1/3] 저장소 받기**: `~/pinklab_robotworld2026`에 `.git`이 있으면 `pull`, 없으면 최신 것만 얕게 `clone`.
1. **[2/3] 설계 패키지 빌드**: `colcon build --packages-select`로 패키지 셋만 빌드하고 `install/setup.bash`를 source → 이제 xacro가 패키지 위치를 안다.
1. **[3/3] xacro → URDF**: `ros2_control:=false`(실물 모터 제어 설정은 빼고 모양과 관절만)로 펼친 뒤, `sed`로 `package://이름/` 경로를 실제 폴더 경로로 바꿔 적는다(패키지가 셋이라 다른 프로그램이 위치를 못 찾을 수 있어서).

- 출력: `링크 47개, 관절 46개` → `준비 완료: ~/nvidia-dli-lecture/work/pl2m/pl2m.urdf`. 다시 실행하면 새로 받지 않고 바뀐 것만 가져온다.
- 묶음의 폴더 번호는 묶음 안의 차례일 뿐(쪽 번호와 다름). `37_pl2m_import`(4-1·4-3) · `38_pl2m_booth` · `39_pl2m_drive` · `40_pl2m_gravity`(4-4) · `52_openarm_reach`(이 STEP의 중심). 결과는 모두 `work/` 아래에 생긴다.
- 스크립트의 작은 요령: `WORK`는 스크립트의 자리에서 계산 → 어느 폴더에서 실행해도 같은 곳. `set -u`(빈 변수 = 오류)는 ROS의 `setup.bash`를 source하는 앞뒤로만 끈다.

➡️ **다음으로:** 이 `pl2m.urdf`에 정확히 무엇이 적혀 있는지 알아야 시뮬레이터로 옮길 때 무슨 일이 일어나는지 이해할 수 있다 → 4-2.

#### 4. TF 와 URDF: 좌표계에서 로봇 설계 파일까지 (4-2)

> [!note] 🔗 **앞에서:** 4-1에서 1073줄짜리 `pl2m.urdf`가 생겼다.
> **지금 왜:** URDF의 정체는 '**좌표계 47개의 부모-자식 관계(TF tree)**'다. 이걸 모르면 URDF·Isaac Sim의 관절·Reach의 '손의 자리'가 다 막연하다.
> **이 절의 방법:** 코드는 짜지 않는다. 좌표계를 손으로 하나씩 만들어 보고(2·3절) → 47개면 파일로 적는다는 것(URDF, 4절) → 그 파일로 PL-2M을 RViz2에 띄워 본다(5절).

**쉽게 말하면:** 로봇의 부품(몸통·어깨·팔꿈치·손목·카메라…)마다 '자기 기준 방향표(좌표계)'가 붙어 있다. TF는 "부모 방향표에서 보면 자식 방향표는 어디에, 얼마나 돌아가 있나"를 적은 쪽지 한 장이다. 어깨를 돌리면 팔꿈치·손목·손이 함께 움직이는 것처럼, **자식은 부모를 따라간다**. 로봇팔의 관절 하나 = TF 하나다.

![](../attachments/notion/43747b7cc0d481708189ea779044cb91.png)

그림 — TF tree를 따라 이어서 계산하기

> **읽는 법:** 왼쪽은 위에서 내려다본 바닥(한 칸 = 1 m)이다. 빨간 화살표 = 앞(X), 초록 화살표 = 왼쪽(Y). 실선 화살표 둘은 직접 낸 TF, 보라 점선은 tf2가 이어서 계산한 값이다. 오른쪽은 같은 관계를 tree로 그린 것이다.
> **알 수 있는 것:** world에서 tool_frame까지는 아무도 직접 알려 주지 않았지만, 부모가 하나뿐이라 길이 하나로 정해져 (3, 0, 0.5)로 계산된다. 부모가 돌면 자식도 같이 돈다. 로봇의 '몸에서 본 손 위치'도 똑같이 계산된다.

**① 좌표계 하나를 내 본다 (2절)**

```bash
# 모든 터미널에서 먼저 (새로 열 때마다)
source /opt/ros/jazzy/setup.bash
export ROS_AUTOMATIC_DISCOVERY_RANGE=LOCALHOST     # 내 PC 안에서만 주고받음 → 옆자리의 좌표계와 섞이지 않음

ros2 run tf2_ros static_transform_publisher --x 2 --y 0 --z 0 --frame-id world --child-frame-id child_frame   # 터미널 1 (끄지 않음)
rviz2                                               # 터미널 2: Fixed Frame을 map → world로, Add → TF
ros2 topic echo /tf_static --once                   # 터미널 3: 메시지 한 개 = 터미널 1에 준 옵션이 그대로 칸이 됨
ros2 run tf2_ros tf2_echo world child_frame         # 부모에서 본 자식: 이동 (2, 0, 0)
```

- RViz2 읽는 법: 빨강 = X(앞) · 초록 = Y(왼쪽) · 파랑 = Z(위). 격자 한 칸 = 1 m → child_frame이 두 칸 앞. 화살표는 자식에서 부모 쪽을 가리킨다.

**② 좌표계를 하나 더 붙이면 tree가 된다 (3절)**

```bash
ros2 run tf2_ros static_transform_publisher --x 1 --y 0 --z 0.5 --frame-id child_frame --child-frame-id tool_frame   # 터미널 4: 부모가 child_frame
ros2 run tf2_ros tf2_echo world tool_frame          # 아무도 낸 적 없는 TF인데 → (3, 0, 0.5)
# 터미널 1을 Ctrl+C 하고 --yaw 1.5708 (= 90°, Z축 둘레 회전, 단위 rad)을 더해 다시 실행 → tool_frame이 따라 돎
ros2 run tf2_tools view_frames                      # 5초 듣고 frames_날짜.pdf로 tree 그림
```

**③ 좌표계가 47개라면: URDF (4절)** — 명령을 47번 칠 수 없으니 tree를 파일 하나에 적는다.

```xml
<!-- 고정 관절 = 값이 정해진 TF (work/pl2m/pl2m.urdf 230~234줄) -->
<joint name="lidar_mount_fixed_joint" type="fixed">
  <parent link="base_link"/>              <!-- = --frame-id -->
  <child link="lidar_mount"/>             <!-- = --child-frame-id -->
  <origin rpy="0 0 0" xyz="0.185 0.0 0.12"/>   <!-- = --x --y --z / --roll --pitch --yaw : 라이다 받침은 몸에서 앞 18.5 cm · 위 12 cm -->
</joint>

<!-- 움직이는 관절 = 각도에 따라 바뀌는 TF (422~428줄, 왼팔 팔꿈치) -->
<!-- … (이하 생략) -->
```

- 핵심: URDF에는 **지금 각도가 없다**. 지금 각도는 실행 중에 `/joint_states` 토픽으로 따로 들어온다. 그것을 받아 TF로 바꿔 주는 것이 `robot_state_publisher`다.

**④ PL-2M을 RViz2로 본다 (5절)**

```bash
sudo apt install -y ros-jazzy-joint-state-publisher-gui     # 터미널 1: 슬라이더 도구 (한 번)
source ~/pinklab_robotworld2026/install/setup.bash           # 4-1에서 빌드한 설계 패키지 셋
ros2 launch mobile_openarm_description display.launch.py    # 슬라이더 창 + robot_state_publisher + RViz2
ros2 node list                                               # 터미널 2
ros2 topic echo /tf_static --once | grep -c child_frame_id  # → 26
ros2 topic echo /tf --once | grep -c child_frame_id         # → 20
ros2 run tf2_ros tf2_echo base_link openarm_left_link7      # 슬라이더 옮기기 전·후에 한 번씩
```

- **46 = 26 + 20**: 고정 관절 26개는 값이 변하지 않으니 `/tf_static`으로 한 번, 움직이는 관절 20개(바퀴 2 + 팔 14 + 손가락 4)는 각도가 바뀌니 `/tf`로 계속 낸다. 좌표계 47개 − 뿌리 1개 = 관절 46개.
- 몸에서 본 왼손목 끝: 옮기기 전 (0, 0.153, 0.392) → 슬라이더를 옮긴 뒤 (0.384, 0.153, 0.671). 2·3절의 world → tool_frame처럼 길을 따라 이어서 계산한 값이다.
- 이름이 겹쳐 안 보이면 RViz2 왼쪽 Displays의 **TF → Show Names**를 끈다.
- URDF에는 좌표계 말고도 `visual`(보이는 모양) · `collision`(부딪힘 모양) · `inertial`(질량·관성, 예: link4 0.63 kg) · `limit`(각도·힘·속도 한계)이 있다. **RViz2는 질량을 쓰지 않지만 Isaac Sim은 이 값으로 물리를 계산한다** → 4-3으로 이어짐.
- xacro: `mobile_openarm.urdf.xacro`가 베이스 파일과 팔 파일을 `include`로 불러와 고정 관절 하나(`base_to_openarm_mount`, `mount_z` 기본 0.13)로 잇는다. `arg`는 밖에서 바꿀 수 있는 칸. 4-1의 xacro 명령이 이것을 펼쳐 1073줄 URDF로 만든 것.

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** URDF·Isaac Sim의 관절·Reach의 '손 좌표'·MoveIt까지, 로봇 소프트웨어의 거의 모든 것이 좌표계 tree 위에 서 있다. 명령 몇 줄로 TF를 직접 만들어 보면 47개짜리 파일도 '같은 것이 많을 뿐'으로 읽힌다.
> - **실제로는:** 실물 로봇에서 "카메라가 본 물체를 팔 기준 좌표로 바꾸기" 같은 일은 전부 tf2의 `lookup_transform`이 한다(STEP 6 코드에 나옴). 좌표가 이상하면 제일 먼저 `view_frames`와 `tf2_echo`로 tree를 확인한다. (보충)
> - **확인한 것:** 아무도 내지 않은 world → tool_frame이 (3, 0, 0.5)로 계산됐고, PL-2M은 /tf_static 26 + /tf 20 = 46개 관계로 그려졌으며, 슬라이더로 관절을 움직이면 손목 끝의 숫자가 바뀌었다.

➡️ **다음으로:** 같은 `pl2m.urdf`를 이번에는 RViz2(그림만)가 아니라 Isaac Sim(물리)으로 가져간다 → 4-3.

#### 5. PL-2M 을 Isaac Sim 으로 (4-3)

> [!note] 🔗 **앞에서:** URDF = 좌표계 tree + 질량 + 관절 한계라는 것을 알았다. RViz2는 그림만 그렸다.
> **지금 왜:** 학습하려면 로봇이 **물리 세계**(중력·충돌·모터)에 있어야 한다. Isaac Sim의 URDF Importer가 URDF를 USD의 강체·관절로 바꿔 준다.
> **이 절이 끝나면:** PL-2M이 바닥에 서고 팔꿈치를 90° 굽힌다. 다만 관절의 모터 세기(Stiffness)는 Importer가 **임시로 정한 값**이라는 숙제가 남는다.

**순서:** ① URDF를 표로 읽어 보기 → ② 창(GUI)으로 가져오기 → ③ 바닥에 세우기 → ④ 같은 일을 코드로 → ⑤ 팔꿈치 굽혀 보기.

```bash
cd ~/nvidia-dli-lecture
~/nvidia_dli/isaacsim/python.sh 37_pl2m_import/import_pl2m.py --read-only   # 터미널 1: Isaac Sim을 켜지 않고 URDF만 읽어 표로
cd ~/nvidia_dli/isaacsim && ./isaac-sim.sh                                   # 터미널 2: 창으로 가져오기
```

**창으로 가져오기 (2·3절):**

- File → Import로 `pl2m.urdf`를 고른다(경로의 `~`는 `/home/내이름/…`으로).
- **Links: Moveable Base** — 바퀴로 다니는 로봇이라 바닥에 고정하지 않는다.
- 관절 drive: **바퀴 둘만 Velocity**, 팔과 손가락은 Position 그대로.
- 결과: Stage에 `/World/mobile_openarm`이 생긴다. Flat Grid를 깔고(조명이 들어 있어 기본 조명은 끔), 로봇의 Translate Z에 0.05(5 cm 위)를 넣고 Play → 바닥에 내려앉아 서 있으면 성공.

**같은 일을 코드로 (4절):**

```bash
~/nvidia_dli/isaacsim/python.sh 37_pl2m_import/import_pl2m.py                       # 터미널 3: 가져오기 + 결과 세기 (로봇 이름 /World/pl2m)
~/nvidia_dli/isaacsim/python.sh 37_pl2m_import/import_pl2m.py --elbow 90 --seconds 6   # 터미널 4: 왼팔 팔꿈치 목표 90°   (--gui 붙이면 창)
```

- 결과 줄: `강체 링크 33개 (질량 합 90.2 kg), 강체가 되지 않은 빈 링크 10개` · `관절 32개 = 움직이는 관절 20개 + 고정 관절 12개, Articulation Root = base_footprint`.
- 팔꿈치 시험: 6초 동안 몸은 0.1 mm만 움직이고 회전 0°, 왼팔 팔꿈치 90.0° → 로봇이 넘어지지도 밀리지도 않고 명령대로 굽었다.

**왜 링크 47개가 강체 33개가 되나:** Importer 옵션 `merge_fixed_joints = True`가 고정 관절로 붙어 있기만 한 링크를 부모 강체에 합친다(질량 합은 90.2 kg 그대로). 질량이 없는 빈 링크 10개(센서 자리 등)는 강체가 아니라 부모 아래의 `Xform`(좌표계 표시)으로 남는다. 움직이는 관절 20개는 하나도 사라지지 않는다. 물리 엔진이 계산할 덩어리가 줄어 빠르고 안정해진다. (보충)

```python
# import_pl2m.py — Importer 설정 (112~121줄)
_, config = omni.kit.commands.execute("URDFCreateImportConfig")
config.fix_base = False            # 창의 Links: Moveable Base
config.merge_fixed_joints = True   # 고정 관절로 붙은 링크를 합침 (빈 링크는 Xform으로)
# 관절마다 drive 값 (123~134줄 일부)
drive.set_drive_type(_urdf.UrdfJointDriveType.JOINT_DRIVE_FORCE)
drive.strength = interface.compute_natural_stiffness(robot, name, drive.natural_frequency)   # 이 줄을 빠뜨리면 모든 관절이 625
# 가져오기: URDFImportRobot이 Stage에 로봇을 만듦 → /World/pl2m으로 옮기고 Z를 5 cm 올림
# … (이하 생략)
```

- 파일 구조의 이유: `if __name__ == "__main__":` 구역이 둘로 나뉜 것은, Isaac Sim의 모듈이 `SimulationApp`을 만든 **뒤에만** import되기 때문이다. `--read-only`는 96줄에서 끝나 Isaac Sim을 켜지 않는다.

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 학습할 로봇은 물리 세계에 있어야 한다. 설계 파일 → 시뮬레이터 모델로 옮기는 과정에서 무엇이 그대로 오고(질량·관절·한계) 무엇이 바뀌고(링크 합치기) 무엇이 비어 있는지(drive 세기)를 아는 것이 목적이다.
> - **실제로는:** 로봇 회사가 준 URDF를 Isaac Sim에 넣는 것은 거의 모든 프로젝트의 첫 단계다. 그리고 가져온 직후의 모델은 '모양만 같은 로봇'이라, 모터 값·마찰·관성을 실물에 맞추는 단계가 반드시 뒤따른다(STEP 3의 Real-to-Sim과 같은 이야기). (보충)
> - **확인한 것:** 링크 47 → 강체 33(+ 빈 링크 10), 관절 46 → 32(움직이는 20 + 고정 12), 질량 90.2 kg 그대로. 팔꿈치 90°는 잘 따라갔지만 Stiffness는 Importer의 임시값이었다.

➡️ **다음으로:** 팔의 움직임을 정하는 두 값(Stiffness · Damping)을 원본 설정의 값으로 바꾸고, 바뀐 것을 재 본다 → 4-4.

#### 6. drive 값: 강성 · 감쇠 · 중력 (4-4)

> [!note] 🔗 **앞에서:** 로봇은 섰지만 모터 세기는 Importer가 관성으로 어림한 임시값이었다.
> **지금 왜:** 강화학습의 정책은 **토크가 아니라 목표 각도**를 낸다(4-5). 그 목표를 실제 토크로 바꾸는 것이 actuator이므로, actuator 값이 다르면 **같은 행동에도 팔이 다르게 움직인다**. 그래서 학습 전에 로봇 설정부터 정한다.
> **이 절이 끝나면:** 팔 kp 500 · kv 35, 손가락 1800 · 15, 바퀴 velocity drive(감쇠 100) + 팔 중력 보상 — 4-7의 학습으로 가져갈 값이 정해진다.

**쉽게 말하면:** 관절마다 **용수철과 댐퍼**가 달려 있다고 생각한다. 정책이 "팔꿈치를 30°로" 하고 목표를 정하면, 용수철(강성)이 지금 각도와 목표의 차이만큼 당기고, 댐퍼(감쇠)가 너무 빨리 움직이지 않게 붙잡는다. 용수철이 약하면 늦게 가고 무게에 처지고, 댐퍼가 약하면 출렁이며 지나친다.

![](../attachments/notion/43747b7cc0d48156a8b2d70daa8ead1b.png)

그림 — 관절 모터를 용수철과 댐퍼로 보기, 그리고 팔이 처지는 정도

> **읽는 법:** 왼쪽은 관절 모터 하나를 벽(목표)에 매단 용수철(강성)과 댐퍼(감쇠)로 그린 것이다. 오른쪽 막대는 팔을 앞으로 뻗었을 때 손이 목표보다 내려간 거리다.
> **알 수 있는 것:** 용수철은 늘어나야 힘을 내므로 무게를 버티려면 조금은 처져 있어야 한다. 강성을 4배로 해도 처짐은 남고(4.7 mm), 무게만큼 토크를 미리 더해 주는 중력 보상을 쓰면 거의 사라진다.

**① 팔: 원본 값 kp 500 · kv 35 (2절)** — 팔을 내린 자세에서 운반 자세(어깨·팔꿈치를 136° 돌리는 큰 동작)로 목표를 한 번에 바꾸고 2초 동안 본다(계단 응답).

```bash
cd ~/nvidia-dli-lecture
~/nvidia_dli/isaacsim/python.sh 39_pl2m_drive/pl2m_drive.py --test arms --out work/pl2m/arms_step.json
```

| 설정 | 0.25초 | 0.5초 | 1초 | 2초 | 베이스가 밀린 거리 |
| --- | --- | --- | --- | --- | --- |
| Importer 기본값 | 115.0° | 76.1° | 0.3° | 0.3° | 6.7 mm |
| **원본 값 (kp 500 · kv 35)** | 110.2° | **32.7°** | 0.8° | 0.8° | 0.2 mm |
| 원본 값 + 팔 중력 끔 | 110.6° | 34.8° | 0.3° | 0.3° | 3.9 mm |

- 숫자 = 그 순간 팔 관절 14개 중 **가장 큰 오차**. 원본 값은 0.5초에 32.7°까지 따라가 기본값(76.1°)보다 훨씬 빠르다.
- 그런데 원본 값만 쓰면 끝에 **0.8°가 남는다** = 팔의 무게로 처진 것. 중력을 끄면 0.3°(이것은 6번 관절 한계 −45° 때문, 목표가 −45.3°).
- **단위 함정:** USD의 회전 관절 값은 **도(°) 기준**이라 Isaac Sim에 직접 넣을 때는 × π/180 → Stiffness 8.73 · Damping 0.61. Isaac Lab의 actuator Cfg(4-7)에는 라디안 기준 그대로 `stiffness=500.0, damping=35.0`. 같은 세기인데 적는 숫자가 다르다. 손가락은 직선 관절(미터 기준)이라 곱하지 않는다.

```python
# pl2m_drive.py — tune_arms()의 가운데 (Property 창의 Drive > Stiffness · Damping을 고치는 것과 같음)
ARM_KP, ARM_KV = 500.0, 35.0          # [N·m/rad], [N·m·s/rad]
PER_DEGREE = math.pi / 180.0          # 라디안 기준 값 → 도 기준 값
for name in ARM_JOINTS:
    drive(stage, name).GetStiffnessAttr().Set(ARM_KP * PER_DEGREE)
    drive(stage, name).GetDampingAttr().Set(ARM_KV * PER_DEGREE)
```

**② 그리퍼와 바퀴 (3절)**

- 그리퍼: kp 1800 · kv 15로 0.25초 안에 목표에 도달.
- 바퀴: 가져온 그대로는 3초 동안 **0.00 m**(캐스터가 고정된 공이라 바닥에 끌림). 하나씩 고치며 재서 네 가지를 넣어야 갔다: ① 캐스터 마찰 0.002 → 0.61 m ② 바퀴 관절 관성 0.05 → 0.89 m ③ 바퀴 충돌 폭 1 cm → 회전 118.3° ④ 모터 값(속도 게인 100 · 최대 18 N·m) · 바퀴 마찰 1.2 → 직진 0.89 m · 회전 119.4°(기대 0.90 m · 120.3°). 속도 게인은 원본의 10이 아니라 100 — 10은 회전이 5% 느렸다.
- 값을 옮길 때는 **하나씩 재 본다** — 4-8의 학습에서도 같은 태도.

**③ 부스 시연 (4절)** — 로보월드 2026 핑크랩 부스(KINTEX 3홀 A03, 9 × 6 m, 실제 설계 데이터) 안에서 고친 값으로 주행 · 팔 · 그리퍼를 차례로 움직인다.

```bash
sudo apt install -y fonts-nanum                                                  # 부스 벽의 한글 (한 번)
~/nvidia_dli/isaacsim/python.sh 38_pl2m_booth/make_booth.py --gui --no-photo    # 부스만 (Alt+왼쪽 끌기 = 돌리기)
~/nvidia_dli/isaacsim/python.sh 39_pl2m_drive/pl2m_drive.py --booth --gui       # 부스 안에서 시연 (--booth를 빼면 빈 바닥)
```

- 시연 여섯 동작: 팔 주행 자세 → 직진 0.25 m/s × 4초(= 1 m) → 왼쪽 회전 0.5 rad/s × π초(= 90°) → 멈추고 운반 자세 → 그리퍼 열기 → 닫기.
- `set_arm_pose()`는 목표를 한 번에 바꿈(시험용 계단 입력), `move_arms()`는 정해진 시간 동안 처음과 끝이 느린 곡선(`s·s·(3−2s)`)으로 조금씩 옮김(시연용) → 팔이 베이스를 덜 찬다.

**④ 중력: 팔을 뻗으면 처진다 (6절)** — 이 부분이 4-4의 핵심이다.

- 용수철은 **늘어나야(오차가 있어야) 힘을 낸다**. 팔을 앞으로 뻗으면 1번 관절에 11.08 N·m의 중력 토크가 걸리고, 이를 버티려면 오차 × 500 = 11.08 → 오차 = 0.022 rad ≈ 1.27°(실측 1.66°, 손이 15.4 mm 낮음).
- 강성을 키우면 덜 처지지만 0이 되지는 않는다: 처짐 = 중력 토크 ÷ kp. 앞으로 뻗은 자세에서 kp를 4배로 해도 4.7 mm가 남았고, 중력 보상을 쓰면 0~0.1 mm였다.

세 가지 처리:

| 방법 | 어떻게 | 결과 |
| --- | --- | --- |
| drive만 | 팔이 처져야 drive가 힘을 냄 | 처짐이 남음 |
| **drive + 중력 보상** | 자세마다 필요한 토크를 물리 스텝마다 다시 읽어 미리 더함 | 처지지 않음 · 무게는 베이스에 그대로 실림 ← **원본 설정의 방법** |
| 팔 링크의 중력 끔 | 팔의 무게 자체를 없앰 | 처지지 않지만 바닥이 받치는 힘이 894 N → 776 N (보상이 아니라 다른 로봇이 됨) |

```bash
~/nvidia_dli/isaacsim/python.sh 40_pl2m_gravity/pl2m_gravity.py --gui   # 약한 팔 시연: 게인을 kp 50 · kv 11로 낮추고 왼팔에만 보상
```

- 결과: 같은 자세로 움직였을 때 보상한 왼팔의 오차 0.36° vs 보상 안 한 오른팔 13.54°. 게인이 약할수록 보상의 효과가 극적으로 보인다.

```python
# pl2m_gravity.py — 물리 스텝마다 힘을 더함 (109~117줄)
def _on_step(self, dt):
    efforts = np.zeros((self.robot.count, self.robot.max_dofs), dtype=np.float32)
    if self.enabled:
        needed = self.robot.get_gravity_compensation_forces()   # 지금 자세에서 무게를 버티는 데 필요한 힘
        # (coriolis=True면 움직일 때 생기는 코리올리·원심력까지 더함)
        # needed의 앞 6칸은 root(바닥에 고정되지 않은 몸통)의 힘 3 + 모멘트 3 → 관절 칸은 그 뒤 (self.shift = 6)
    # position drive(kp · kv)는 그대로 일하고, 이 힘은 거기에 '더해짐'
```

- **칸 번호 함정:** PL-2M은 바닥에 고정되지 않아 값의 앞에 root 6칸이 붙는다. 6칸을 건너뛰지 않으면 엉뚱한 관절에 힘이 들어간다.

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 정책이 내는 것은 목표 각도뿐이고, 그 목표가 실제로 어떤 움직임이 되는지는 actuator가 정한다. 학습 전에 actuator를 실물(원본 설정)에 맞추지 않으면, 정책은 '다른 팔'을 다루는 법을 배운다 — STEP 3의 Reality Gap과 같은 이야기다.
> - **실제로는:** 실제 로봇팔 제어기도 대부분 PD + 중력 보상(동역학 모델로 계산한 토크를 피드포워드로 더함)을 쓴다. 게인만 키우면 처짐은 줄지만 작은 오차·잡음에도 큰 토크가 나와 떨리거나 불안정해지기 쉽다. (보충)
> - **확인한 것:** 원본 값으로 0.5초 오차가 76.1° → 32.7°로 줄었고, 남은 처짐(0.8°, 뻗으면 15.8 mm)은 kp를 4배로 해도 남았지만 중력 보상으로 0.1 mm 이하가 됐다. 4-7로 가져가는 값: 팔 500 / 35 · 손가락 1800 / 15 · 바퀴 0 / 100 (velocity) · 중력 보상 켬.

➡️ **다음으로:** 로봇(누가 할지)은 준비됐다. 이제 "무엇을 할지"(task)가 Isaac Lab에서 어떻게 적혀 있는지 읽는다 → 4-5.

#### 7. Reach task 읽기: Manager-Based (4-5)

> [!note] 🔗 **앞에서:** 진자 과제(STEP 2)는 Direct 방식 — 관측·보상을 함수 안에 식으로 직접 적었다(`torch.stack([...])`, `upright_score` 등).
> **지금 왜:** 관절이 7개이고 목표가 계속 바뀌는 Reach는 항이 많다. Manager-Based는 **항을 나열만 하고 계산은 매니저가 한다**. 이 형식을 읽을 줄 알아야 4-7에서 로봇만 PL-2M으로 바꿀 수 있다.
> **이 절이 끝나면:** "task 이름 하나 → 파일 일곱 개"의 길과, Cfg 여덟 개(scene · observations · actions · commands · rewards · terminations · events · curriculum)가 각각 무엇을 정하는지 말할 수 있다.

**쉽게 말하면:** Reach는 "공중에 떠 있는 색 화살표(목표 자세)에 손을 맞추기"다. 진자는 목표가 늘 같았지만(세우기) Reach는 **목표가 4초마다 바뀐다** → 그래서 관측에 목표가 들어가고, 정책은 "어디로"를 읽고 움직인다. Manager-Based는 **주문서**와 같다: 주문서(Cfg)에 "관측은 이것·이것, 보상은 이것 × 가중치…"라고 항목만 적으면, 주방(매니저)이 4096대 분량을 한꺼번에 계산한다.

```bash
cd ~/nvidia_dli/IsaacLab/source/isaaclab_tasks/isaaclab_tasks/manager_based/manipulation/reach
code config/openarm/unimanual/reach_openarm_uni_env_cfg.py mdp/rewards.py
```

**① 파일 일곱 개와 부르는 길**

|   | Direct (진자, 2-2) | Manager-Based (Reach) |
| --- | --- | --- |
| 적는 방식 | 함수 안에 식을 직접 | 항을 나열, 계산은 매니저 |
| 관측 | `torch.stack([...])` | `ObsTerm(func=…)`을 적힌 순서대로 이어 붙임 |
| 보상 | 식을 직접 더함 | `RewTerm(func, weight, params)` |
| 진자에 없던 것 | — | **Commands**(바뀌는 목표) · **Curriculum**(단계) |
| 장점 | 자유롭고 짧다 | 항별 값이 학습 출력에 따로 찍힘 · 가중치를 명령줄로 바꿈 · 로봇만 갈아 끼움 |

```python
# reach_openarm_uni_env_cfg.py — task 전체가 Cfg 여덟 개의 묶음 (식은 한 줄도 없음)
@configclass
class ReachEnvCfg(ManagerBasedRLEnvCfg):
    scene: ReachSceneCfg = ReachSceneCfg(num_envs=4096, env_spacing=2.5)   # 로봇 4096대, 2.5 m 간격
    observations: ObservationsCfg = ObservationsCfg()   # ObservationManager가 맡음
    actions: ActionsCfg = ActionsCfg()
    commands: CommandsCfg = CommandsCfg()
    rewards: RewardsCfg = RewardsCfg()                  # RewardManager가 맡음
# … (이하 생략)
```

**② 시간 단위** — 숫자가 헷갈릴 때 여기로 돌아온다.

| 단위 | 값 | 진자(STEP 2)와 견주면 |
| --- | --- | --- |
| 물리 한 번 | `sim.dt` = 1/60초 | 1/700초 |
| 정책 한 스텝 | `decimation` = 2 → 물리 2번 = 1/30초 | 12/700초 |
| 목표 하나 | 4초 = 120스텝, 그 뒤 새 목표 | (목표가 늘 같음) |
| 에피소드 | 12초 = 360스텝 = **목표 세 개** | 8초 |

**③ Commands: 목표 (3절)**

- 목표 자리는 로봇 앞의 상자 안에서 뽑는다: 앞 x 0.25~0.35 m · 좌우 y ±0.2 m · 높이 z 0.3~0.4 m. 방향은 손이 앞을 보는 자세(pitch 90°)를 기준으로 roll ±30° · yaw ±20° 안에서 흔든다.
- 목표 = 자리 3 + 방향 4(쿼터니언) = 숫자 7개. 둘 다 **로봇 기준 좌표**로 준다(4-2의 TF). 이 상자를 PL-2M 팔 앞 어디에 둘지가 4-8의 주제다.

```python
ee_pose = mdp.UniformPoseCommandCfg(
    body_name=MISSING,                    # 로봇마다 채울 칸: 손의 이름 (OpenArm은 openarm_hand)
    resampling_time_range=(4.0, 4.0),     # 4초마다 새 목표
    debug_vis=True,                       # 목표를 색 화살표로 그려 줌 (4-1의 움직이는 그림)
    ranges=mdp.UniformPoseCommandCfg.Ranges(pos_x=(0.25, 0.35), pos_y=(-0.2, 0.2), pos_z=(0.3, 0.4),
                                            roll=(-math.pi / 6, math.pi / 6), ...))
```

**④ Actions: 행동 (4절)** — 여기가 4-4와 이어지는 다리다.

```python
# joint_pos_env_cfg.py — OpenArmReachEnvCfg.__post_init__()
self.actions.arm_action = mdp.JointPositionActionCfg(
    asset_name="robot",
    joint_names=["openarm_joint.*"],   # 정규식 → openarm_joint1 ~ 7 (손가락은 없음: Reach는 쥐지 않음)
    scale=0.5,
    use_default_offset=True,           # 시작 자세를 기준(0)으로
)
```

- **숫자 예 (보충):** 팔꿈치의 시작 자세가 0.5 rad이고 정책이 0.4를 내면 목표 = 0.5 + 0.5 × 0.4 = 0.7 rad. 정책이 −1을 내면 0.5 − 0.5 = 0 rad.

**⑤ Observations: 관측 28개 (5절)**

- 관측 = `joint_pos` 7(시작 자세에서 벗어난 각도) + `joint_vel` 7(관절 속도) + `pose_command` 7(목표: 자리 3 + 방향 4) + `actions` 7(직전에 낸 행동) = **28개**. 적힌 순서대로 이어 붙인다.
- **손의 자리는 관측에 없다.** 팔에 대해서는 관절 값만 주고, 손이 어디 있는지는 정책이 관절 값으로 알아내야 한다.
- 관절 각도·속도에는 학습할 때만 작은 잡음(±0.01)을 넣고, 재생할 때는 끈다. 진자는 관측이 6개였다.

**⑥ Rewards: 보상 다섯 항 (6절)**

| 항 | 가중치 | 뜻 |
| --- | --- | --- |
| 손 자리 거리 | −0.2 | 목표와의 거리에 비례한 벌점 |
| 손 자리 가까이 (tanh) | +0.1 | 10 cm 안쪽에서 가파르게 오르는 점수 |
| 손 방향 | −0.1 | 목표 방향과 틀어진 정도의 벌점 |
| 행동 변화 | −0.0001 | 행동이 갑자기 바뀌면 벌점 |
| 관절 속도 | −0.0001 | 관절이 빨리 돌면 벌점 |

- 위 셋이 과제, 아래 둘이 부드러움의 벌점이다. 값이 클수록 나쁜 항은 가중치가 음수다.

**왜 거리 항이 둘인가:** `position_command_error`(가중치 −0.2)는 거리에 비례해 벌점을 줘서 멀든 가깝든 기울기가 같다. `position_command_error_tanh`(+0.1, std 0.1)는 `1 − tanh(거리 ÷ 0.1)`이라 10 cm 안쪽에서 점수가 가파르게 오른다 → "**마지막 몇 cm**"를 더 맞추게 만든다.

```python
# mdp/rewards.py — position_command_error_tanh() (일부)
command = env.command_manager.get_command(command_name)
des_pos_b = command[:, :3]                                   # 목표 자리 (로봇 기준)
des_pos_w, _ = combine_frame_transforms(asset.data.root_pos_w, asset.data.root_quat_w, des_pos_b)   # 월드 좌표로 (= TF 이어 계산)
curr_pos_w = asset.data.body_pos_w[:, asset_cfg.body_ids[0]]  # 손의 지금 자리
distance = torch.norm(curr_pos_w - des_pos_w, dim=1)         # 4096대를 한 번에
return 1 - torch.tanh(distance / std)
```

- `mdp/__init__.py`가 `from isaaclab.envs.mdp import *`와 `from .rewards import *`로 공통 함수 + Reach 보상 함수를 `mdp` 이름 하나로 모은다 → `mdp.joint_pos_rel`도 `mdp.position_command_error`도 된다.
- 항을 빼려면 파일을 고칠 필요 없이 **가중치를 0으로** → 4-6.

**⑦ Curriculum · Terminations · Events (6·7절)**

- **Curriculum:** 처음엔 벌점이 거의 없어 마음껏 움직이며 **가는 법부터** 배우고, 4,500스텝 뒤 행동 변화 벌점은 −0.0001 → −0.005(50배), 관절 속도 벌점은 −0.0001 → −0.001(10배)로 커져 **부드럽게 가는 법**을 배운다. 학습 한 번(iteration) = 24스텝이라 4,500 ÷ 24 ≈ 188번째 반복부터다.
- **Terminations:** `time_out` 하나 — 12초가 지나면 끝. 넘어짐 같은 실패 조건은 없다.
- **Events:** 정해진 때에 일어나는 일. 여기서는 리셋 때 관절 각도를 시작 자세의 0.5~1.5배로 흔들어 시작 자세를 다양하게 한다. Manager-Based에서는 도메인 랜덤화도 여기에 항으로 적는다(3-9 ANYmal-C의 질량·밀기가 그 예).

**⑧ 로봇 설정과 task 이름 (8·9절)**

- `joint_pos_env_cfg.py`가 부모의 MISSING 칸을 `__post_init__()`에서 채운다: `robot` = `OPENARM_UNI_CFG`, 손 이름 `openarm_hand`(보상 세 항과 목표에 똑같이), 행동(위 ④).
- 로봇 설정 `OPENARM_UNI_CFG`(`isaaclab_assets/robots/openarm.py`)의 세 부분: `spawn`(USD 파일) · `init_state`(시작 자세) · `actuators`(`ImplicitActuatorCfg` = 4-4의 position drive). 이 task의 팔은 **강성 80 · 감쇠 4**(손가락 2000 / 100) — PL-2M 원본 값(500 / 35)과 다르다. **로봇을 바꾼다 = 이 세 부분을 바꿔 적는다**(4-7).

```python
# reach/config/openarm/unimanual/__init__.py
gym.register(
    id="Isaac-Reach-OpenArm-v0",
    entry_point="isaaclab.envs:ManagerBasedRLEnv",          # 환경 클래스는 Isaac Lab 그대로
    kwargs={
        "env_cfg_entry_point": f"{__name__}.joint_pos_env_cfg:OpenArmReachEnvCfg",            # 글자(모듈:클래스)로만 적어 둠 → 부를 때 읽힘
        "rsl_rl_cfg_entry_point": f"{agents.__name__}.rsl_rl_ppo_cfg:OpenArmReachPPORunnerCfg",
        ...
# … (이하 생략)
```

> [!note] 🧩 **한 장으로 다시 보기: 정책의 숫자 7개가 팔을 움직이고 학습되기까지 (4-4 + 4-5 합치기)**
> 1. **Commands** — 4초마다 상자 안에서 목표(자리 3 + 방향 4)를 뽑는다.
> 1. **Observations** — 관절 각도 7 + 관절 속도 7 + 목표 7 + 직전 행동 7 = 28개를 정책에 넣는다.
> 1. **정책** — 신경망(64 → 64, ELU)이 숫자 7개를 낸다.
> 1. **Actions** — 목표 각도 = 시작 자세 + 0.5 × 행동.
> 1. **actuator (4-4)** — 토크 = 강성 × (목표 − 지금 각도) + 감쇠 × (0 − 지금 속도). (보충: position drive의 목표 속도는 0)
> 1. **물리** — 1/60초짜리 물리를 2번 돌린다 = 정책 한 스텝(1/30초).
> 1. **Rewards** — 다섯 항을 계산해 더한다. 12초가 지나면 끝(Terminations), 리셋 때 관절을 흔든다(Events).
> 1. **PPO** — 4096대 × 24스텝이 모이면 정책을 한 번 고친다(iteration). 4,500스텝(≈188번째) 뒤 penalty가 커진다(Curriculum).
> 1. 1,000번 고치면 끝. 정책 파일은 50번마다 저장된다.
>
> 이 고리에서 **로봇에 속한 것**(4: 어느 관절 · 5: 강성·감쇠 · 시작 자세)과 **task에 속한 것**(1 · 2 · 7 · 8)이 나뉘어 있다는 것이 Manager-Based의 요점이다. (보충)

![](../attachments/notion/43747b7cc0d481d59fade0e0dd4f71a6.png)

그림 — Reach 학습의 한 바퀴

> **읽는 법:** ①부터 시계 방향으로 한 바퀴가 정책이 한 번 움직이고 평가받는 과정이다. 초록은 과제가 정하는 것, 파랑은 로봇 설정이 정하는 것, 보라는 학습하는 쪽이다.
> **알 수 있는 것:** 정책은 숫자 7개만 낸다. 그것이 목표 각도가 되고, 토크를 만드는 것은 로봇 설정(강성·감쇠)이다. Manager-Based에서는 과제(초록)와 로봇(파랑)이 따로 적혀 있어서 로봇만 바꿔 끼울 수 있다.

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 남이 만든 Manager-Based task를 '항 목록'으로 읽을 수 있으면, 로봇을 바꾸거나(4-7) 항 하나를 바꾸는(4-6) 일이 파일 한두 곳 고치기로 줄어든다.
> - **실제로는:** Isaac Lab의 manipulation·locomotion 예제 대부분이 이 구조다. 새 로봇으로 과제를 만들 때도 보통 처음부터 짜지 않고, 가까운 예제의 Cfg를 상속해 로봇 설정과 MISSING 칸만 채운다. (보충)
> - **확인한 것:** task 전체가 Cfg 여덟 개의 묶음이었고, 정책은 관측 28개를 받아 목표 각도 7개를 낸다. 손의 자리는 관측에 없고, penalty는 Curriculum으로 188번째 반복쯤부터 커진다.

➡️ **다음으로:** 이 task를 고치지 않고 그대로 학습시킨 뒤, 보상 한 줄만 꺼서 다시 학습해 견준다 → 4-6.

#### 8. 학습 · 방향 보상을 빼면 (4-6)

> [!note] 🔗 **앞에서:** Reach task의 보상이 다섯 항이라는 것을 읽었다.
> **지금 왜:** 목표 ③ "보상을 바꾸면 정책이 어떻게 달라지는가"를 숫자로 보기 위해, 방향 항 하나만 0으로 만들어 견준다.
> **이 절이 끝나면:** "보상에서 뺀 것은 정책이 맞추려 하지 않는다"를 숫자(63.6°)로 확인하고, 명령줄에서 Cfg 값을 바꾸는 길(Hydra)을 안다.

```bash
cd ~/nvidia_dli/IsaacLab
./isaaclab.sh -p scripts/reinforcement_learning/rsl_rl/train.py --task Isaac-Reach-OpenArm-v0 --headless   # 터미널 1: 그대로
./isaaclab.sh -p scripts/reinforcement_learning/rsl_rl/train.py --task Isaac-Reach-OpenArm-v0 --headless \
    env.rewards.end_effector_orientation_tracking.weight=0.0                                                # 터미널 2: 방향 항만 끔
```

- 1-7에서는 skrl, 이번에는 rsl_rl — task는 같고 학습 도구만 다르다. 로봇 4,096대로 정책을 1,000번 고침: **4분 27초**(271초), 초당 약 37만 스텝.
- PPO 설정(`rsl_rl_ppo_cfg.py`): `num_steps_per_env = 24` · `max_iterations = 1000` · `save_interval = 50` · actor·critic 모두 [64, 64], ELU. → 총 스텝 1000 × 24 × 4096 = **98,304,000**.

**마지막 반복의 출력 읽기 (기본 학습)**

| 줄 | 값 | 뜻 |
| --- | --- | --- |
| Mean reward | 0.58 | 스텝당 보상 평균 |
| Mean episode length | 360.00 | 모든 판이 12초(360스텝)를 채움 |
| Episode_Reward/…position_tracking | −0.0040 | 거리 벌점 (작을수록 가까움) |
| Episode_Reward/…fine_grained | +0.0843 | '가까이' 점수 |
| Episode_Reward/…orientation_tracking | −0.0272 | 방향 벌점 |
| Curriculum/action_rate · joint_vel | −0.0050 · −0.0010 | 커진 뒤의 penalty 가중치 |
| Metrics/ee_pose/position_error | 0.0107 | 손과 목표의 거리 = **1.07 cm** |
| Metrics/ee_pose/orientation_error | 0.2536 | 방향이 틀어진 각 = 0.2536 rad = **14.5°** |
| Episode_Termination/time_out | 1.0000 | 모든 판이 시간으로 끝남 |

- 항별 값이 따로 찍히는 것이 Manager-Based의 장점(1-7).
- **주의:** 이 오차는 **모든 스텝의 평균**이라, 목표가 막 바뀐 순간의 큰 오차도 들어 있다. 목표에 닿은 뒤의 오차만 재려면 따로 평가해야 한다(4-8). 한 번만 학습한 값이라 다시 돌리면 조금 달라진다.

**명령줄 한 줄이 Cfg에 닿는 길 (Hydra)**

1. `train.py`가 아는 옵션(`--task` · `--headless`)과 모르는 옵션(`env.…weight=0.0`)을 가른다.
1. 모르는 것만 남겨 Hydra에게 넘긴다.
1. 등록된 Cfg 둘(task Cfg · PPO 설정)을 `{"env": …, "agent": …}` 모양의 dict로 바꿔 Hydra에 맡긴다.
1. Hydra가 dict에서 `env → rewards → end_effector_orientation_tracking → weight`를 찾아 0.0으로 바꾼다.
1. 바뀐 dict를 다시 Cfg에 부어 학습을 시작한다.

→ 4-5에서 읽은 Cfg의 이름이 그대로 경로가 된다. `agent.`로 시작하면 PPO 설정이 바뀐다. 파일을 고치지 않아도 된다.

- **보상을 고치는 고리:** 학습 → 결과(숫자·움직임)를 봄 → 원하지 않는 행동의 원인이 된 보상 항을 찾음 → **한 번에 하나만** 바꿔 다시 학습. 둘을 바꾸면 무엇 때문인지 알 수 없다(STEP 3의 '하나씩 재기'와 같은 태도).

![](../attachments/notion/43747b7cc0d4811bac54c9a98aab7bc7.png)

그림 — 방향 보상을 뺐을 때 바뀐 두 오차

> **읽는 법:** 왼쪽은 손 자리의 오차(cm), 오른쪽은 손 방향의 오차(°)다. 파랑 = 기본 학습, 주황 = 방향 보상 가중치를 0으로 한 학습.
> **알 수 있는 것:** 방향을 빼자 자리는 1.1 → 0.3 cm로 더 잘 맞췄지만 방향은 14.7 → 63.6°로 크게 틀어졌다. 정책은 보상에 적힌 것만 맞추려 한다.

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 강화학습에서 사람이 적는 것은 '무엇을'(보상)뿐이다. 항 하나를 빼고 숫자로 견주면, 정책이 보상에 적힌 것만 정확히 따른다는 것을 체감한다.
> - **실제로는:** 실물 작업에서는 방향이 틀리면 물체를 잡을 수 없다. 보상 설계는 "무엇을 빠뜨리면 어떤 엉뚱한 행동이 나오나"를 하나씩 확인하며 다듬는 반복 작업이고, 이때 Hydra로 파일을 고치지 않고 실험을 여러 개 돌리는 것이 편하다. (보충)
> - **확인한 것:** 기본 학습은 4분 27초에 자리 1.07 cm · 방향 14.5°. 방향 항을 0으로 하자 자리 0.3 cm · 방향 63.6°.

### 환경 메모

- 이 과정 기준 환경과 같다(Ubuntu 24.04 + ROS 2 Jazzy, Isaac Sim 5.1 + Isaac Lab 2.3.2). STEP 4부터 수업 묶음은 `~/nvidia-dli-lecture`(= `seongsu_pinklab`의 링크), PL-2M 설계 저장소는 `~/pinklab_robotworld2026`, 결과는 `~/nvidia-dli-lecture/work/`.
- Isaac Sim 스크립트(4-3·4-4)는 `~/nvidia_dli/isaacsim/python.sh`로, Isaac Lab 학습(4-6)은 `~/nvidia_dli/IsaacLab/isaaclab.sh -p`로 실행한다.
- 4-2의 ROS 2 터미널은 새로 열 때마다 `source /opt/ros/jazzy/setup.bash` + `export ROS_AUTOMATIC_DISCOVERY_RANGE=LOCALHOST`.

### 이날 배운 것의 의미

- **학습과 배치는 파일 하나로 이어진다:** 정책은 학습 도구 밖에서 쓰여야 의미가 있다. ONNX에 정규화까지 묶어 '학습 때와 똑같은 계산'을 제어기로 옮기는 것이 Sim-to-Real의 마지막 단계였다.
- **로봇 소프트웨어의 바닥은 좌표계 tree다:** URDF도, Isaac Sim의 관절도, Reach의 '손 좌표'도, 보상 함수의 `combine_frame_transforms`도 모두 부모-자식 좌표계를 이어 계산하는 일이다. TF를 손으로 만들어 보니 47개짜리 로봇도 같은 것의 반복으로 읽혔다.
- **정책은 목표만 내고, 움직임은 actuator가 만든다:** 같은 행동도 강성·감쇠·중력 보상에 따라 다른 움직임이 된다. 그래서 학습 전에 로봇 설정(모터 값)을 실물에 맞추는 것이 먼저다 — STEP 3의 Reality Gap이 로봇팔에서는 '모터 값'의 모습으로 나타난다. (보충)
- **Manager-Based는 '누가'와 '무엇을'을 나눈다:** 로봇 설정(spawn · init_state · actuators)과 task(목표 · 관측 · 보상 · 단계)가 따로 적혀 있어서, 로봇만 갈아 끼우거나 항 하나만 바꾸는 실험이 쉬워진다.
- **보상이 곧 과제의 정의다:** 방향 항 하나를 빼자 정책은 방향을 버리고 자리에만 집중했다. 원하는 행동은 보상에 적힌 만큼만 나온다.

---

이 글은 NVIDIA DLI · PinkLAB 수업에서 배운 내용을 내 말로 정리한 학습 기록이다. 그림은 모두 직접 그린 개념도이고, 수치는 수업에서 실행한 결과를 옮겨 적었다.
