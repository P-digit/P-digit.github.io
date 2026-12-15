---
title: "3주차 · 4일차 · Direct vs Manager-Based, 핑크랩 진자, 보상 직접 채우기(세운 정도·에너지)"
date: 2026-12-10
description: "같은 Cartpole을 Direct·Manager-Based 두 방식으로 비교하고, 핑크랩 로터리 역진자를 Isaac Sim에서 만난 뒤, 진자 과제의 보상 빈칸 두 개를 직접 채웠다 — '세운 정도'만으로는 256대 중 0대가 섰고, '에너지' 항을 더하자 256대가 모두 흔들어 올려 섰다."
tags:
  - "강화학습"
  - "Isaac-Lab"
notion_id: 43747b7c-c0d4-81ba-9817-febe5a538d38
---

> 4일차 · STEP 1 (1-7~1-9) · STEP 2 (2-1~2-5) — 과제를 짜는 두 방식 · 핑크랩 진자 · 진자로 첫 학습

STEP 1을 마무리하고 STEP 2(진자로 첫 학습)를 시작한 날이다. 같은 Cartpole이 Direct와 Manager-Based 두 방식으로 어떻게 적히는지 비교하고, STEP 2·3의 주인공인 핑크랩 로터리 역진자를 Isaac Sim에서 흔들어 보았다. 그다음 강화학습의 구성 요소(관측·행동·보상·에피소드·정책)를 정리하고 진자 과제 파일을 읽은 뒤, 보상의 빈칸 두 개를 직접 채워 학습했다. '세운 정도'만 주자 한 대도 못 섰고, '에너지' 항을 더하자 256대가 모두 흔들어 올려 섰다 — 바꾼 것은 보상 식 하나다.

### 학습 목표

| 절 | 내용 |
| --- | --- |
| 1-7 | 과제를 짜는 두 방식 (Direct · Manager-Based) |
| 1-8 | [실습] 핑크랩 진자 만나기 |
| 1-9 | STEP 1 정리 · Sim-to-Real 미리 보기 |
| 2-1 | 강화학습의 구성 요소 |
| 2-2 | 진자 과제 읽기 (`pendulum_env.py`) |
| 2-3 | [실습] 빈칸 ① 세운 정도 → 첫 학습·평가 |
| 2-4 | [실습] 학습 과정 보기 (TensorBoard) |
| 2-5 | [실습] 빈칸 ② 에너지 → 다시 학습·평가 |

이어지는 내용: 3주차 · 3일차 · 피지컬AI와 Isaac Lab: 설치·둘러보기·ANYmal-C 보행 강화학습

### 핵심 개념

#### 과제를 짜는 두 방식

- **Direct**: 클래스 하나에 함수로 직접 적음(`_get_observations` · `_get_rewards` · `_get_dones` · `_reset_idx`). 가중치는 Cfg에.
- **Manager-Based**: 항(term) 목록을 설정(Cfg)으로 쓰고 매니저가 계산(`RewardsCfg` · `ObservationsCfg` · `TerminationsCfg` · `EventCfg`). `mdp/` 폴더에 Isaac Lab이 미리 만든 함수(`mdp.is_alive` 등)가 있다.
- 같은 Cartpole이 두 방식으로 모두 들어 있다: `direct/cartpole/cartpole_env.py` ↔ `manager_based/classic/cartpole/cartpole_env_cfg.py`.

|   | Direct | Manager-Based |
| --- | --- | --- |
| 코드 | 클래스 하나, 계산 순서를 내가 직접 | 설정(Cfg) 여러 개, 계산은 매니저가 |
| 장점 | 빠름(JIT · 한 번에 계산) · 자유로움, 다른 프레임워크에서 옮기기 쉬움 | 항을 끼우고 빼기 쉬움, 재사용 · 항별 기록 |
| 단점 | 항 하나를 바꿔도 코드를 고쳐야 함 | 매니저 구조를 알아야 하고 특이한 계산은 어려움 |
| 추천 | 성능이 중요하거나 복잡한 과제 | 처음 배울 때 · 실험할 때 (NVIDIA 공식 과정의 권장) |

![](../attachments/notion/43747b7cc0d481bca50dc0899883ee8e.png)

그림 — 두 방식이 줄마다 짝을 이루는 모습

> **읽는 법:** 왼쪽 파랑이 Direct에서 내가 쓰는 함수, 오른쪽 초록이 Manager-Based에서 내가 쓰는 설정이다. 가운데 회색 알약이 그 줄이 맡는 결정이다.
> **알 수 있는 것:** 과제를 이루는 다섯 결정(관측·행동·보상·끝·리셋)은 같고 '누가 계산하느냐'만 다르다. 한 방식의 예제를 읽으면 다른 방식의 어느 자리에 해당하는지 찾아갈 수 있다.

#### STEP 1 정리와 Sim-to-Real 미리 보기

- 개념: 왜 강화학습이 지금 실물에서 되는가. Isaac Lab: Isaac Sim = 물리 · Isaac Lab = 과제 · 라이브러리 = 학습. 결과물 = 정책(.pt · .onnx) + 환경 설정.
- 실물 로봇에서 정책을 돌리는 고리: 로봇·센서(라이다·카메라·엔코더) → 상태 추정(SLAM·자세 추정기, Isaac Perceptor 등) → 관측 만들기(학습 때와 똑같은 순서·단위·크기로) → 정책 추론(ONNX Runtime·TensorRT) → 저수준 제어(관절 목표 → 모터 명령, PD·PWM) → 다시 센서로. 시뮬레이터가 하던 일을 실물에서는 칸마다 직접 채워야 한다.

| 칸 | 알아 둘 것 |
| --- | --- |
| ① Isaac Lab이 주는 것 | 학습된 정책 + 환경 설정(관측·행동의 정의). 실물용 스크립트는 따로 주지 않음 — 나머지는 직접 짠다 |
| ② 상태 추정 | ANYmal·Spot은 자체 추정기를 씀. 직접 만든 로봇은 Isaac Perceptor(Visual SLAM) 같은 Isaac ROS 패키지 |
| ③ 관측 만들기가 가장 중요 | 학습 때와 순서·단위·크기가 하나라도 다르면 정책이 엉뚱하게 움직임 |
| ④ 추론 | ONNX Runtime·TensorRT로 빠르게. 정책의 출력(관절 목표)은 저수준 제어기가 모터 명령으로 바꿈 |

#### 강화학습의 구성 요소 (진자에 놓으면)

- 고리: 환경이 관측을 주면 → 정책이 행동을 내고 → 환경이 보상과 다음 관측을 돌려줌. 진자 과제는 1초에 58.33번. 학습 = 보상의 합이 커지도록 정책을 고치는 일. 관측 6 → 정책 → 행동 1.

![](../attachments/notion/43747b7cc0d481538f90c07cb8cb1dfc.png)

그림 — 로터리 역진자와 강화학습 한 스텝

> **읽는 법:** 왼쪽은 진자의 구조다: 몸체 안의 스텝모터가 파란 팔을 수평으로 돌리고, 팔 끝의 분홍 진자는 모터 없이 자유롭게 돈다. 오른쪽은 정책과 환경이 주고받는 숫자다.
> **알 수 있는 것:** 움직일 수 있는 것은 팔 하나뿐이고 진자는 팔의 움직임으로만 힘을 받는다(구동기보다 자유도가 많은 저구동 시스템). 환경은 '어떻게 움직여라'는 정답 없이 결과의 점수만 주므로, 사람이 설계하는 것은 무엇을 보여 주고 무엇을 하게 하고 무엇에 점수를 줄지다.

| 요소 | 진자에서 |
| --- | --- |
| 관측 | 두 관절의 각도·속도 + 직전 행동 (6개). 마찰·관성 같은 값은 들어 있지 않음 |
| 행동 | 숫자 하나 — 팔을 어느 쪽으로 얼마나 세게 가속할지. 진자에는 모터가 없어 움직일 수 있는 것은 팔뿐 |
| 보상 | 스텝마다 숫자 하나. 어떻게 움직이라고는 알려 주지 않고 결과의 점수만 줌 |
| 에피소드 · 리셋 | ANYmal은 몸통이 땅에 닿으면 끝났지만 진자는 시간으로만 끝남 |
| 정책 | 신경망. 학습 전은 아무렇게나 움직이고, 끝나면 가중치가 `model_N.pt`로 남음 |

- **PPO**: 정책을 어떻게 고칠지를 맡는 알고리즘. '모으고 고치기'를 되풀이 — 한 번 고칠 때마다 4096대가 0.55초씩 움직인 경험을 씀.
- 사람은 '무엇을', 학습은 '어떻게': 팔을 흔드는 박자를 사람이 정해 주지 않는다. 보상을 어떻게 적느냐에 따라 배우는 행동이 달라진다.
- **보상의 빈틈**: 정책은 보상을 받는 가장 쉬운 길을 찾는다 → 보상은 여러 항의 합으로 적고, 학습 결과를 눈으로 보고 고친다.
- 평가 기준: 매달린 진자가 ±10° 안에 1초 동안 머물면 '섰다'.

#### 진자 과제 (pendulum_[env.py](http://env.py/))

| 항목 | 값 |
| --- | --- |
| 물리 · 정책 주기 | 물리 700 Hz, decimation 12 → 정책 58.33 Hz (물리 12번 동안 같은 행동) |
| 에피소드 | 8초 = 정책의 결정 약 467번 |
| 환경 수 | 4096대, 0.5 m 간격 |
| 팔 구동기 | 속도를 그대로 따라가는 구동기(스텝모터 흉내). damping 16414, 힘 한계 0.14(모터 유지 토크) |
| 진자 | 구동 없음. 마찰은 행동 적용 단계에서 토크로 (점성 0.60 · 쿨롱 2.50 × 진자 관성) |
| 행동 | [−1, 1] × 150 rad/s² = 팔 각가속도. 팔 속도 한계 5 rad/s, 팔이 ±125°를 넘으면 행동 대신 브레이크 |
| 관측 (6) | 팔 각도 · sinθ · cosθ · 팔 속도 · 진자 속도 · 직전 행동 |
| 끝 | 시간이 다 될 때만 (실패 조건 없음 — 팔 한계는 브레이크가 막음) |
| 리셋 | 학습: 진자는 한 바퀴 어디서든, 팔은 ±57° 안. 평가: 매달린 자세에서 |

![](../attachments/notion/43747b7cc0d48163a03beded3c06b9b8.png)

그림 — 행동이 팔에 닿는 길과 팔의 한계

> **읽는 법:** 위 줄은 행동 숫자 하나가 팔 모터의 속도 명령이 되기까지의 단계다. 아래 원은 위에서 본 팔이 움직일 수 있는 범위다: 파란 부분은 정책 마음대로, 빨간 부분(±125° 밖)에서는 브레이크가 걸린다.
> **알 수 있는 것:** 정책은 속도가 아니라 가속을 정하므로 행동이 0이어도 팔은 멈추지 않는다. 한계 브레이크가 환경 쪽에 있어서 '실패로 끝내기' 없이도 팔이 말려 감기는 일을 막는다 — 실물에서는 이런 한계 검사가 안전 장치 역할을 한다. (보충)

- **왜 sin·cos인가**: 진자는 몇 바퀴든 돈다. 각도를 그대로 주면 ±180°에서 값이 튀지만 sin·cos 두 값으로 주면 한 바퀴를 돌아도 값이 이어진다. 기준도 바꾼다: 관절 값은 매달림 = 0이지만 정책이 보는 각도는 선 자세 = 0, 매달림 = ±π(atan2로 −π~π에 되돌림).

![](../attachments/notion/43747b7cc0d481a2b4b3dd67e31c21a9.png)

그림 — 각도를 그대로 줄 때와 sin·cos로 줄 때

> **읽는 법:** 진자가 한쪽으로 계속 돌 때 정책에 넘기는 값을 시간에 따라 그렸다. 위는 각도를 그대로 준 경우, 아래는 sin·cos 두 값으로 준 경우다.
> **알 수 있는 것:** 물리적으로는 거의 같은 자세(+179°와 −179°)가 위 방식에서는 가장 멀리 떨어진 숫자가 되어 신경망이 헷갈린다. sin·cos 쌍은 비슷한 자세를 비슷한 숫자로 주므로 학습이 쉬워진다 — 회전 관절을 관측에 넣을 때 흔히 쓰는 방법이다. (보충)

| 보상 항 | 뜻 | 가중치 이름 |
| --- | --- | --- |
|   • upright_score(θ) — 빈칸 ① | 진자가 선 정도. 섰으면 1, 매달렸으면 0 | 가중치 없음 |
| − 0.5 × \|energy(θ, 진자 속도)\| — 빈칸 ② | 에너지가 '서서 멈춘 상태'와 다른 만큼 (최대 2로 자름) | energy_weight |
| − 0.02 × 팔 각도² | 팔이 가운데에서 벗어난 만큼 | arm_center_weight |
| − 0.001 × 팔 속도² | 팔이 빠른 만큼 | arm_speed_weight |
| − 0.01 × (행동 − 앞 스텝의 행동)² | 행동이 급하게 바뀐 만큼 | action_rate_weight |

- 더하는 항 하나 · 빼는 항 넷. 아래 세 항 = 팔은 가운데 근처에서 · 천천히 · 부드럽게.

### 실습 / 코드

#### 1. 같은 Cartpole, 두 방식으로 학습

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 보상 다섯 항·가중치 다섯 개가 똑같은 과제를 두 코드 모양으로 나란히 보고, 오늘 STEP 2(Direct)와 나중 STEP 4(Manager-Based)에서 코드를 어디에 어떻게 적을지 미리 익힌다.
> - **실제로는:** 새 과제를 만들 때 보통 비슷한 기존 과제를 복사해 시작한다. 두 방식을 모두 읽을 줄 알아야 Isaac Lab의 많은 예제를 가져다 쓸 수 있다. (보충)
> - **확인한 것:** 둘 다 300 스텝(5초) 가까이 버티지만, 관측·끝·리셋이 완전히 같지는 않아 학습 길이·속도가 다르다. 다른 과제의 보상 합은 그대로 비교하지 않고 에피소드 길이·성공률로 견준다.

```python
# Direct — compute_rewards() (가중치는 CartpoleEnvCfg에)
rew_alive = rew_scale_alive * (1.0 - reset_terminated.float())
rew_termination = rew_scale_terminated * reset_terminated.float()
rew_pole_pos = rew_scale_pole_pos * torch.sum(torch.square(pole_pos).unsqueeze(dim=1), dim=-1)
# … (이하 생략: cart_vel · pole_vel 항)
total_reward = rew_alive + rew_termination + rew_pole_pos + rew_cart_vel + rew_pole_vel
```

```python
# Manager-Based — RewardsCfg (항을 빼려면 그 줄만 지움)
@configclass
class RewardsCfg:
    alive = RewTerm(func=mdp.is_alive, weight=1.0)
    terminating = RewTerm(func=mdp.is_terminated, weight=-2.0)
    pole_pos = RewTerm(func=mdp.joint_pos_target_l2, weight=-1.0,
        params={"asset_cfg": SceneEntityCfg("robot", joint_names=["cart_to_pole"]), "target": 0.0})
    # cart_vel · pole_vel 도 같은 모양 (joint_vel_l1 · -0.01 · -0.005)
```

|   | Direct | Manager-Based |
| --- | --- | --- |
| 관측 (숫자 4개) | `torch.cat`으로 직접 이어 붙임 | 항 두 개: joint_pos_rel · joint_vel_rel |
| 끝 | 시간 초과 · 카트가 ±3 m 밖 · **막대가 90° 넘게 기울면** | 시간 초과 · 카트가 ±3 m 밖 (막대 각도로는 끝내지 않음) |
| 리셋 | 막대 각도 ±0.25π 무작위, 카트는 그대로 | 카트 위치 ±1 m · 막대 ±0.25π, **두 관절의 속도까지** 무작위 |

```bash
cd ~/nvidia_dli/IsaacLab
./isaaclab.sh -p scripts/reinforcement_learning/skrl/train.py --task Isaac-Cartpole-v0 --headless          # Manager-Based
./isaaclab.sh -p scripts/reinforcement_learning/skrl/train.py --task Isaac-Cartpole-Direct-v0 --headless   # Direct
```

| (RTX 5060 Ti 16 GB) | Direct | Manager-Based |
| --- | --- | --- |
| 학습 길이 | 4800 timestep | 2400 timestep |
| 학습 시간 | 31.96 초 | 22.81 초 |
| 초당 반복 | 약 150 it/s | 약 105 it/s |
| 끝의 길이 | 298.6 스텝 | 298.6 스텝 |

- 에피소드 길이 곡선은 두 방식 모두 700~800 timestep 무렵 300에 닿고, 그 뒤에도 가끔 떨어졌다 돌아온다(학습이 계속 정책을 고치므로). Direct가 더 일찍 배운 것은 속도만이 아니라 과제 정의(끝·리셋)도 달라서다.

#### 2. 핑크랩 진자 만나기

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** STEP 2·3의 주인공인 로터리 역진자를 학습 전에 손으로 만져 본다. 정해 둔 박자로 흔들기만 해서는 서지 않는다는 것을 확인해, '지금 각도와 속도를 보고 팔을 움직이는 규칙 = 정책'이 왜 필요한지 느낀다.
> - **실제로는:** 진자는 관절 두 개·행동 하나라 학습이 빠르면서도 모터·마찰·지연·센서가 모두 있어 실물과의 차이가 그대로 드러난다. 제어 수업의 대표 교재이기도 하다. (보충)
> - **확인한 것:** 2.8 Hz로 흔들면 진자가 120° 가까이 흔들리지만 서지는 않고, 1.5 Hz로 흔들면 4° 밖에 안 흔들린다 — 진자가 크게 흔들리는 빠르기(공진)가 따로 있다.

```bash
./isaaclab.sh -p pendulum/meet_pendulum.py --mode still            # 가만히
./isaaclab.sh -p pendulum/meet_pendulum.py --mode swing            # 팔을 좌우로 (기본 2.8 Hz)
./isaaclab.sh -p pendulum/meet_pendulum.py --mode swing --hz 1.5   # 느리게
./isaaclab.sh -p pendulum/meet_pendulum.py --mode random --num 16  # 학습하지 않은 정책 16대
```

- 관절 두 개: `base_to_arm` = 팔(모터가 수평으로 돌림), `arm_to_pendulum` = 진자(모터 없음, 자유롭게 돎). 진자 각도 0° = 아래로 매달림, 180° = 똑바로 섬. 물리 700 Hz, 명령 58.33 Hz.

| 흔들기 (팔 진폭) | 1초마다 진자가 가장 크게 흔들린 각도 |
| --- | --- |
| 2.8 Hz (팔 23.5°) | 92° → 120° → 97° → 101° → 95° → … → 93° (올랐다 떨어졌다 반복) |
| 1.5 Hz (팔 17.3°) | 11.6° → 4.0° → 3.9° … (거의 안 흔들림) |

#### 3. 진자 과제 읽기

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 보상을 채우기 전에 과제의 나머지(설정 → 구동기 → 행동 → 관측 → 보상 → 끝 → 리셋)를 순서대로 읽어, 정책이 무엇을 보고 무엇을 내며 어떤 물리 안에서 움직이는지 알고 시작한다.
> - **실제로는:** 팔 구동기를 실물의 스텝모터처럼(속도 추종·유지 토크 한계) 만들고 진자 마찰을 넣은 것은 STEP 3에서 실물로 옮기기 위한 준비다. 3일차의 'Gap을 줄이는 모델링'이 진자 크기로 들어 있다. (보충)
> - **확인한 것:** 정책은 팔 각가속도를 내고, 진자 각도는 sin·cos로 넘기며, 실패로 끝나는 조건 없이 시간으로만 끝난다. 빈칸은 보상의 두 식뿐이다. 고치는 파일은 `my_reward.py` 하나다.

```python
# pendulum_env.py — 설정
class PendulumEnvCfg(DirectRLEnvCfg):
    sim: SimulationCfg = SimulationCfg(dt=1.0 / 700.0, render_interval=12)
    decimation = 12                 # 700 / 12 = 58.33 Hz
    episode_length_s = 8.0
    action_space = 1
    observation_space = 6
```

```python
# 행동 → 팔 (물리 한 번 = 1/700초마다)
accel = self.action * MAX_ACCEL                     # 150 rad/s²
accel = torch.where(arm_angle >= ARM_RAIL, torch.full_like(accel, -MAX_ACCEL), accel)   # ±125° 밖 = 브레이크
self.arm_speed_command = (self.arm_speed_command + accel * self.physics_dt).clamp(-MAX_ARM_SPEED, MAX_ARM_SPEED)
self.robot.set_joint_velocity_target(self.arm_speed_command.unsqueeze(-1), joint_ids=[self.arm])
friction = -VISCOUS * speed - COULOMB * torch.tanh(speed / 0.05)     # 진자 마찰: 속도 비례 + 방향만
# … (이하 생략: 마찰을 진자 관절에 토크로 적용)
```

```python
# 보상 — 빈칸 두 개를 my_reward.py에서 불러 합침
upright = my_reward.upright_score(theta)      # 빈칸 ①
energy = my_reward.energy(theta, speed)       # 빈칸 ②
return (upright
        - self.cfg.energy_weight * energy.abs().clamp(max=2.0)
        - self.cfg.arm_center_weight * arm_angle ** 2
        - self.cfg.arm_speed_weight * arm_speed ** 2
        - self.cfg.action_rate_weight * (self.action - self.previous_action) ** 2)
```

#### 4. 빈칸 ① 세운 정도 → 첫 학습

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 가장 자연스러운 보상('얼마나 섰나')부터 적어 보고, 그것만으로는 왜 학습이 안 되는지 결과로 확인한다. 학습 결과를 평가 숫자·곡선·창으로 읽는 법도 익힌다.
> - **실제로는:** 보상 설계에서 가장 흔한 실패가 '목표만 적고 가는 길에는 점수를 안 주는 것'(sparse reward)이다. 보상 곡선이 올라도 과제 지표는 그대로일 수 있다는 것은 현업에서도 자주 겪는 함정이다. (보충)
> - **확인한 것:** 매달린 자세에서 256대 중 선 진자 0대. 30°까지 흔들어도 세운 정도는 0.07이라 올라가는 길에 점수 차이가 거의 없다. 보상은 221 → 230으로 올랐지만 세운 정도는 0.5 그대로였다.

```python
# my_reward.py — 빈칸 ① (똑바로 서면 1, 매달리면 0, 옆으로 누우면 0.5)
def upright_score(theta: torch.Tensor) -> torch.Tensor:
    return (1.0 + torch.cos(theta)) / 2.0
```

- 손으로 먼저 확인: θ = 0 → cos 1 → 1, θ = ±π/2 → cos 0 → 0.5, θ = ±π → cos −1 → 0. 진자 4096대의 각도가 한꺼번에 들어와 식 한 줄로 모두 계산된다.

```bash
./isaaclab.sh -p pendulum/check_reward.py          # 시뮬레이터 없이 세 자세 값만 확인
./isaaclab.sh -p pendulum/train.py --headless --max_iterations 300
# 준비 약 4분 + 학습 약 4분(RTX 5060 Ti 237~246초). Mean episode upright 0.5096 (seed 1로 고정)
./isaaclab.sh -p pendulum/play.py --headless --num_envs 256 --seconds 8   # 매달린 자세에서 평가
./isaaclab.sh -p -m tensorboard.main --logdir pendulum/logs               # localhost:6006
```

| 평가 (256대, 매달린 자세에서 8초) | 결과 |
| --- | --- |
| 선 진자 (±10° 안 1초) | 0대 (0%) |
| 끝날 때 서 있는 진자 | 3대 (1초를 채우지 못해 '섰다'에는 들지 않음) |
| 팔이 가장 멀리 간 각도 | 평균 63° · 최대 64° |

- TensorBoard `Episode/upright`: 10번째쯤 0.5에 닿은 뒤 300번까지 0.50~0.51 (세로축 눈금을 먼저 읽을 것). 0.5는 무작위 시작 자세에서의 평균에 가까워 '더 배운 것이 없다'는 뜻으로 읽는다. `Train/mean_reward`는 처음 14번은 에피소드가 짧아 작고, 그 뒤 221 → 230 — 정책은 벌점을 줄이는 쪽으로만 나아졌다.

#### 5. 빈칸 ② 에너지 → 다시 학습

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 매달린 자리에서 선 자세까지 '올라가는 길'에 계단처럼 점수를 깔아 주는 항(에너지)을 더해, 같은 목표를 학습 가능한 모양으로 바꾼다. 보상 설계가 결과를 얼마나 바꾸는지 직접 확인한다.
> - **실제로는:** 목표는 그대로 두고 중간 단계에 점수를 주는 것을 reward shaping이라 한다. 물리(에너지)처럼 의미 있는 양으로 적으면 정책이 엉뚱한 허점을 파고들 여지가 줄고, 고전 제어의 에너지 기반 swing-up과도 같은 생각이다. (보충)
> - **확인한 것:** 256대가 모두 섰다(빈칸 ①만일 때는 0대). upright 0.5096 → 0.9495, energy_error 0.0279. 처음 1.2초는 행동이 +1과 −1을 오가며 흔들어 올리고, 2초 뒤에는 작은 행동(±0.1)으로 버틴다. 바꾼 것은 보상의 식 하나다.

![](../attachments/notion/43747b7cc0d481b885d0d42ca6354f36.png)

그림 — 세운 정도와 에너지, 두 점수의 모양

> **읽는 법:** 두 그래프 모두 가로축은 매달린 자리(0°)에서 얼마나 올라왔는지다. 왼쪽은 빈칸 ①(세운 정도), 오른쪽은 빈칸 ②(그 높이까지 흔들리는 진자의 에너지)다. 보상 식으로 직접 계산해 그렸다.
> **알 수 있는 것:** 왼쪽은 매달린 근처(분홍 구간)에서 거의 평평해 조금 흔들어도 점수가 그대로인데, 그동안 팔 벌점만 쌓인다 — 그래서 '흔들지 않는 것'이 더 나은 선택이 되었다. 오른쪽은 흔들림이 커질수록 −1에서 0까지 한 칸씩 올라, 올라가는 길에 계단을 깔아 준다.

- 매달려 멈춘 진자는 에너지가 가장 낮고 서서 멈춘 진자는 높다. 조금 흔들기만 해도 값이 오르므로 올라가는 길에 점수가 생긴다. 보상에는 − 0.5 × |에너지|로 들어가 0에 가까울수록 좋다.

```python
# my_reward.py — 빈칸 ② (서서 멈춘 상태 0, 매달려 멈춘 상태 -1)
def energy(theta: torch.Tensor, speed: torch.Tensor) -> torch.Tensor:
    kinetic = 0.5 * PENDULUM_INERTIA * speed ** 2                 # 운동 에너지
    potential = GRAVITY_TORQUE * (torch.cos(theta) - 1.0)         # 위치 에너지 (섬 0, 매달림 -2·GRAVITY_TORQUE)
    return (kinetic + potential) / (2.0 * GRAVITY_TORQUE)          # → 섬 0, 매달림 -1
```

```bash
./isaaclab.sh -p pendulum/check_reward.py      # 두 빈칸 모두 맞음 (기대값과 0.001 안)
./isaaclab.sh -p pendulum/train.py --headless  # 기본 600번, 에너지 가중치 0.5. 준비 약 4분 + 학습 474초
./isaaclab.sh -p pendulum/play.py --headless --num_envs 256 --seconds 8 --trace trace_sim.csv   # 0번 진자 기록
```

|   | 빈칸 ①만 |   • 에너지 |
| --- | --- | --- |
| 학습 | 300번 | 600번 |
| Mean episode upright | 0.5096 | 0.9495 |
| energy_error | (늘 0) | 0.0279 |
| 선 진자 (256대 중) | 0대 | 256대 |

![](../attachments/notion/43747b7cc0d4817997f6ded19480005d.png)

그림 — 보상 식 하나를 바꾼 결과

> **읽는 법:** 왼쪽은 매달린 자세에서 평가했을 때 '선' 진자 수(256대 중), 오른쪽은 학습이 끝날 때의 세운 정도 평균이다. 빨강이 빈칸 ①만, 파랑이 에너지 항을 더한 것이다.
> **알 수 있는 것:** 나머지 설정은 모두 같고 보상 항 하나만 더했는데 0대가 256대가 되었다. 목표만 적으면 안 되고, 목표로 가는 길에 점수가 있어야 한다.

- 곡선: 빈칸 ①만은 0.5에서 멈춤. 에너지를 더하면 20번 무렵부터 오르기 시작해 145번에 0.9를 넘고, 534번 무렵 0.84로 잠시 내려갔다 돌아와 마지막 0.95. 학습 중에는 성능이 잠깐 나빠질 수 있어, 마지막 값 하나보다 흐름을 보고 저장된 정책을 평가해 고른다.
- 한 대의 8초 기록(trace): 0~1.2초에는 행동이 +1과 −1을 오가며 진자를 두 번 크게 흔들어 1.2초에 선 자리에 도착 → 2초 뒤에는 진자가 0°에서 2° 안, 행동은 ±0.1 안 → 팔은 가운데 근처 −2°~13°에서 천천히 출렁인다. 사람이 '흔들기 → 버티기' 두 단계를 따로 알려 주지 않았는데 하나의 정책이 상태에 따라 두 행동을 스스로 나눠 쓴다. 이 기록이 다음 날 실물 기록과 겹쳐 볼 기준이 된다.

### 환경 메모

- 기준 환경과 같다(Isaac Sim 5.1 + Isaac Lab 2.3.2, skrl 1.4.3).
- 진자 학습은 수업 묶음의 자체 `train.py`·`play.py`를 쓴다(Isaac Lab의 skrl·rsl_rl 스크립트가 아님). 결과는 `pendulum/logs/`.

### 이날 배운 것의 의미

- **'돌려 보는 사람'에서 '과제를 쓰는 사람'으로:** STEP 1은 만들어진 과제를 돌려만 봤다면, 오늘은 과제 파일을 처음부터 읽고 보상 식을 직접 썼다. 강화학습에서 사람이 하는 일은 '어떻게'가 아니라 '무엇을'(관측·행동·보상·끝·리셋)을 정하는 것이라는 걸 몸으로 확인했다.
- **보상 식 하나가 결과를 가른다:** 나머지는 모두 같고 보상 항 하나(에너지)를 더했을 뿐인데 0대 → 256대가 되었다. 목표만 적으면 안 되고 '목표로 가는 길'에 점수가 있어야 한다는 것, 그리고 물리적으로 의미 있는 양이 좋은 길잡이가 된다는 것이 핵심이다.
- **학습 결과는 과제의 숫자로 판단:** 보상 합이 올라도 진자는 서지 않았다. 보상은 내가 적은 식의 값일 뿐이고, '섰나(±10° 안 1초)'처럼 과제의 기준으로 평가해야 한다 — 3주차 1일차 SIL 시험의 통과율과 같은 생각이다. (보충)
- **Sim-to-Real을 위한 준비가 이미 과제에:** 팔 구동기를 스텝모터처럼, 진자에 마찰을, 평가는 매달린 자세에서 시작하게 했다. '실물 고리'(상태 추정 → 관측 → 추론 → 저수준 제어)와 함께, 이 정책을 실제 진자에 올릴 때 무엇을 맞춰야 하는지의 목록이 된다.
- **Direct와 Manager-Based는 같은 내용의 두 표기:** 두 방식을 모두 읽을 수 있어야 Isaac Lab의 수많은 예제를 내 로봇(STEP 4 PL-2M 팔)으로 가져올 수 있다. (보충)

---

이 글은 NVIDIA DLI · PinkLAB 수업에서 배운 내용을 내 말로 정리한 학습 기록이다. 그림은 모두 직접 그린 개념도이고, 수치는 수업에서 실행한 결과를 옮겨 적었다.
