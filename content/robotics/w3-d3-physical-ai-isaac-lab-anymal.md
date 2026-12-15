---
title: "3주차 · 3일차 · 피지컬AI와 Isaac Lab: 설치·둘러보기·ANYmal-C 보행 강화학습"
date: 2026-12-09
description: "피지컬AI가 지금 되는 이유(QDD·액추에이터 모델·Domain Randomization·GPU 병렬)와 강화학습·모방학습의 자리를 배우고, Isaac Lab 2.3.2를 설치해 환경·로봇·센서를 둘러본 뒤, ANYmal-C 평지 보행을 rsl_rl로 4096대 동시 300회 학습(174초)하고 재생했다."
tags:
  - "강화학습"
  - "모방학습"
  - "센서"
  - "Isaac-Lab"
notion_id: 43747b7c-c0d4-819e-a169-c8ffca7f1b1b
---

> 3일차 · STEP 1 (1-1~1-6) — 피지컬AI · Isaac Lab · 설치 · 둘러보기 · 다리 로봇 학습

DLI 3(로봇 학습과 Isaac Lab)의 첫날이다. 오전에는 '피지컬AI'라는 말의 범위와, 몇 년 전까지 안 되던 로봇 강화학습이 지금은 왜 되는지(모터·시뮬레이션·학습법), 강화학습과 모방학습이 각각 어디에 쓰이는지를 배웠다. 오후에는 Isaac Lab 2.3.2를 설치하고 등록된 환경·로봇·센서를 둘러본 뒤, 4족 로봇 ANYmal-C가 속도 명령을 따라 걷도록 4096대를 동시에 학습시켜 재생했다. 코드는 고치지 않고 돌려 보고 읽기만 했다.

### 학습 목표

| 절 | 내용 |
| --- | --- |
| 1-1 | 피지컬AI · 왜 지금은 되는가 · 강화학습과 모방학습 |
| 1-2 | Isaac Lab — Isaac Sim과의 관계, 학습 다섯 단계 |
| 1-3 | [실습] 설치와 확인 |
| 1-4 | [실습] 둘러보기 ① 환경 목록과 로봇 |
| 1-5 | [실습] 둘러보기 ② 센서 |
| 1-6 | [실습] 다리 로봇 학습 (ANYmal-C 평지 보행) |

이어지는 내용: 3주차 · 2일차 · Isaac for Manipulation: Grasp Editor·RT-DETR 검출·cuMotion Pick and Place

### 핵심 개념

#### 피지컬AI의 범위

- 피지컬AI는 특정 기술의 이름이 아니라 **범위**를 가리키는 말: 물리 세계에서 인지 → 판단 → 행동하는 AI. 화면 안의 AI(생성형·언어모델)와 대비된다. 핵심어는 '행동'.
- 강화학습·모방학습은 지금 주목받는 두 학습 방식일 뿐, 피지컬AI의 정의가 아니라 **정책을 얻는 방법**이다. 같은 범위 안에 인지·상태추정(SLAM)·계획·제어·시뮬레이션·하드웨어도 있다.
- 피지컬AI라는 말 이전에도 KIVA(창고 로봇)·BigDog 같은 로봇이 현장에서 움직였다 — 학습이 아닌 고전 제어로.

![](../attachments/notion/43747b7cc0d481348d60e74917957efc.png)

그림 — 피지컬AI의 범위와 Reality Gap

> **읽는 법:** 왼쪽 파란 점선 상자가 피지컬AI라는 범위이고, 그 안에 두 학습법과 다른 기술들이 함께 있다. 오른쪽은 시뮬레이션에서 배운 정책이 실물로 넘어갈 때 끊기는 지점(Reality Gap)과 그 원인이다.
> **알 수 있는 것:** 이번 주부터는 이 범위 안의 '학습으로 정책 얻기'를 다룬다. 시뮬레이션은 무한히 시행할 수 있지만 실물과 다르고, 실물은 정확하지만 시행이 비싸다 — 이 둘 사이를 잇는 것이 오늘 이야기의 중심이다.

#### Reality Gap과 실물 학습의 비용

시뮬레이션(이상적 물리·시행 무제한)에서 배운 정책이 실물(접촉·마찰·지연이 실재)에서 깨지는 것 = 몇 년 전까지 강화학습의 한계.

| Reality Gap의 원인 | 내용 |
| --- | --- |
| ① 접촉·마찰 모델링 | 강체 접촉은 불연속·고강성 → 솔버마다 결과가 갈림. 마찰계수·반발계수 동정이 잘 안 됨 |
| ② 구동기 동역학 (실은 이쪽이 더 컸음) | 감속기 마찰·백래시·전류 제한·통신 지연. 시뮬레이터는 대개 이상적인 토크 소스만 둠 |
| ③ RL이 시뮬의 오차를 적극적으로 착취 (결정적) | 보상 최대화 과정에서 물리엔진의 허점을 찾아냄 → '시뮬에서만 되는' 정책 |

- 그렇다고 실물에서 학습하면 '정책 실행 → 구동 → 보상 측정 → 초기 상태 리셋' 루프를 10⁵~10⁷번(50 Hz 기준 수 일~수 개월 연속 가동) 돌려야 한다.
- 비용의 실체: 샘플 수, **리셋(돈보다 큰 병목 — 결국 사람이 해야 함)**, 안전·파손(탐색 = 무작위 토크 → 학습보다 하드웨어가 먼저 망가짐), 계측·드리프트(마모·온도에 따라 동역학이 변함).

#### 모터가 달라져야 했다: QDD

- 관절 모터에 필요한 두 가지: ① 순간적으로 아주 큰 토크(넘어지려는 순간 버티기), ② 그러면서도 힘으로 버티지 않고 순응(발이 지면에 닿는 충격을 받아들임). 전통 구동 방식으로는 둘을 함께 못 채움.
- **QDD (Quasi-Direct Drive)** = 큰 BLDC/PMSM 모터 + 낮은 감속비(1:6~1:15). 전통 서보는 1:100 감속기를 거친다.
- 전통 서보의 왜곡 요인(정책 명령과 실제 관절 토크 사이): 기어 마찰, 백래시, stiction(정지 마찰), 감속기 탄성, 전류 제한, 속도에 따른 토크 감소, 제어 지연, 온도 특성 변화, 내부 위치제어기의 비선형성.
- RL 관점의 장점: `J_ref ∝ N²·J_m`(감속비 N이 작을수록 관절이 덜 딱딱함), `τ ≈ Kt·Iq`(FOC 기준, 전류 명령으로 관절 토크를 예측). 명령한 토크가 관절 토크로 거의 그대로 전달된다.
- 정확히 말하면: QDD가 시뮬레이션 모터처럼 동작한다는 뜻이 아니라, **모델링이 쉬워져 Sim-to-Real gap을 줄이기 유리**하다는 뜻.

#### 왜 지금은 되는가

| Gap을 대하는 방법 | 무엇으로 |
| --- | --- |
| Gap 자체를 줄임 | QDD / 저감속 액추에이터 |
| 남은 Gap을 정책이 견디게 | Actuator modeling + Domain Randomization + GPU 병렬 시뮬레이션 |

![](../attachments/notion/43747b7cc0d481bb836ac49b061a4b8a.png)

그림 — Gap을 줄이는 것과 견디게 하는 것

> **읽는 법:** 위 두 칸이 두 가지 접근이다. 아래 줄은 그중 Actuator Model이 학습 흐름에서 어디에 놓이는지를 보인다: 정책의 행동과 물리 시뮬레이션 사이.
> **알 수 있는 것:** 정책의 행동은 바로 토크가 되지 않고, 실물 모터처럼 '늦고 모자라고 제한된' 토크로 바뀐 뒤 물리에 들어간다. 시뮬레이션 모터를 실물에 맞추는 칸이다.

- **Actuator Model**: 실측 기반 system ID(실제 액추에이터에 입력을 주고 출력을 재서 마찰·관성·지연을 추정)로 실제 특성을 반영 (예: ANYmal-C 설정의 `ANYDRIVE_3_LSTM_ACTUATOR_CFG`).
- **Domain Randomization**: 학습 중 물리 파라미터를 계속 흔듦 → 동역학이 달라져도 걷는 robust policy.
- **GPU 병렬 시뮬레이션**: 수천 개 환경(Robot 0 … 4095)이 GPU 한 장에서 같은 정책으로 동시에 움직이며 각자 다른 경험을 모은다. 실물이면 로봇 한 대로 수일~수개월 걸릴 경험을 한 번에 모으고, 리셋도 사람 없이 즉시 된다.
- 휴머노이드 RL에 미친 영향(강의자료 별점): QDD·GPU 병렬·DR·Actuator modeling ★★★★★, PPO 등 RL 알고리즘·IMU/Encoder 상태추정·Contact physics ★★★★, 고성능 onboard GPU ★★★.

#### 강화학습과 모방학습

- 같은 로봇, 두 가지 정책: ① 안정화 정책 — 보상으로 목표를 적음(관측: 내 상태 78차원), ② 모방 정책 — 사람 데이터가 정답지(관측에 정답 안내 25가 붙고, 보상이 '추종'으로 바뀜). 행동(23관절 목표 위치 → PD 제어)은 둘이 같고, 바뀐 것은 정답을 어디서 가져오는가뿐.
- 대표적인 모방학습 방식: BC(Behavior Cloning) = 시연의 '관측 → 행동'을 지도학습으로 그대로 따라 함, IRL(역강화학습) = 시연에서 보상 함수를 거꾸로 추정한 뒤 그 보상으로 강화학습.

![](../attachments/notion/43747b7cc0d481a3adbbf77b131ae116.png)

그림 — 하체 = 강화학습, 상체 = 모방학습

> **읽는 법:** 허리(점선)를 기준으로 파란 다리가 강화학습, 보라 상체가 모방학습 쪽이다. 오른쪽 두 칸이 각각 그렇게 나뉘는 이유다.
> **알 수 있는 것:** 나누는 기준은 '보상을 수식으로 적을 수 있는가'와 '시뮬레이션이 잘 맞는가'다. 오후에 학습한 ANYmal-C 보행은 아래 칸(강화학습) 쪽 예다.

- 모방학습을 쓰려는 자리: 룰 베이스로 만들기 어려운 작업(예: Mobile ALOHA). CLASSIC = 단계마다 규칙 설계·파라미터 튜닝, IMITATION = 데이터에서 한 번에 학습.
- 대가는 데이터: 사람이 VR·컨트롤러로 하루 종일 로봇을 조종해 시연 데이터를 만든다. 모든 작업장에 그대로 쓰이는 범용 로봇은 아직 어렵고, 데이터 취득·학습도 아직은 현장의 몫.

#### 피지컬AI에 대한 오해 — 지금의 한계와 낙관하는 이유

| 한계 | 지금 | 그래도 |
| --- | --- | --- |
| ① 아직은 연구 진행형 | 잘 된 데모는 대개 통제된 환경 | 3년 전엔 데모조차 없었음 — 진행 속도가 빠름 |
| ② 효율만 놓고 보면 아직 짐 | 정해진 작업은 전용 자동화가 더 빠르고 쌈 | 다품종·비정형 작업엔 전용 설비가 없음 |
| ③ 데이터를 인터넷에서 못 구함 | 시연 데이터는 사람이 직접 조종해 만들어야 함 | 데이터를 가진 현장이 그대로 경쟁력 |
| ④ 배운 적 없는 상황에 약함 | 시연 분포를 벗어나면 행동이 불안정 | 작업을 좁게 잡으면 지금 기술로도 충분 |
| ⑤ 성공률을 아직 보장하기 어려움 | 데모 성공률과 현장 요구 신뢰도는 자릿수가 다름 | 사람이 보조하는 공정부터 넣으면 바로 쓸 수 있음 |
| ⑥ 몸이 먼저 지침 | 배터리·관절 마모·손과 촉각이 남은 숙제 | 부품·단가는 양이 붙으면 가장 빨리 떨어짐 |

- '안 된다'가 아니라 '아직'이다. 지금 되는 자리부터 먼저 시작하면 된다.

#### Isaac Lab

- 흐름: Isaac Gym(단독, GPU 전용 물리·학습) → Isaac Sim(Omniverse 기반, 강체·변형체·RTX·ROS) → **Isaac Lab**(OIGE + Orbit를 하나로 합친 로봇 학습 플랫폼, NVIDIA의 로봇 학습 표준).
- Isaac Lab은 Isaac Sim 위에서 돈다: Isaac Sim = 물리·렌더링(데이터 생성), Isaac Lab = 과제·환경(관측·행동·보상·끝·리셋을 Python으로 정의), RL 라이브러리(skrl·rsl_rl 등) = 정책 학습. 실행은 `./isaaclab.sh -p 스크립트.py`(Isaac Sim의 Python 사용).
- Isaac Lab이 덜어 주는 일: 미리 만든 로봇·환경이 많음, 수천 환경을 한 GPU에서 동시에, 학습 과정을 보는 도구(TensorBoard), Sim-to-Real을 돕는 기능(잡음·무작위화).

![](../attachments/notion/43747b7cc0d481138752dc06f9d5800f.png)

그림 — Isaac Lab 한 스텝의 흐름

> **읽는 법:** 색이 담당 프로그램이다: 파랑 = Isaac Sim, 노랑 = Isaac Lab, 초록 = RL 라이브러리. 빨간 선이 정책의 행동이 다시 물리로 돌아가는 길이다.
> **알 수 있는 것:** 물리를 바꾸려면 Isaac Sim(에셋·물리 설정), 관측·보상·잡음을 바꾸려면 Isaac Lab(과제 코드), 학습 방법을 바꾸려면 RL 라이브러리 설정을 고친다. ③ '잡음 더하기'가 Isaac Lab 쪽에 따로 있는 것이 Sim-to-Real을 위한 설계다.

| Isaac Lab 학습 다섯 단계 | 하는 일 |
| --- | --- |
| ① 입력(에셋) | 로봇과 물체를 USD로 준비 (URDF·MJCF는 importer로) |
| ② 설정(Cfg) | 에셋의 물리 속성·초기 자세·액추에이터를 Cfg로 씀. 장면 = 로봇 + 지형 + 조명 + 센서 |
| ③ 과제 정의 | 관측·행동·보상·끝을 정하고 Gymnasium 이름으로 등록 (예: Isaac-Cartpole-v0) |
| ④ 래퍼 | 환경은 그대로 두고 RL 라이브러리 입출력 형식·영상 녹화·커리큘럼 등을 덧붙임 |
| ⑤ 학습·재생 | 한 GPU·여러 GPU·클라우드에서 학습 ([train.py](http://train.py/) · [play.py](http://play.py/) → .pt · onnx · jit) |

- 오늘 1-6은 ③까지 만들어진 과제를 이름으로 불러 ⑤만 해 봤다.

```python
# anymal.py (일부) — ② 설정(Cfg)의 실제 모습
ANYMAL_C_CFG = ArticulationCfg(
    spawn=sim_utils.UsdFileCfg(usd_path=f"{ISAACLAB_NUCLEUS_DIR}/Robots/ANYbotics/ANYmal-C/anymal_c.usd", ...),
    init_state=ArticulationCfg.InitialStateCfg(pos=(0.0, 0.0, 0.6),
        joint_pos={".*HAA": 0.0, ".*F_HFE": 0.4, ".*H_HFE": -0.4, ".*F_KFE": -0.8, ".*H_KFE": 0.8}),
    actuators={"legs": ANYDRIVE_3_LSTM_ACTUATOR_CFG},     # 실측 기반 액추에이터 모델
    soft_joint_pos_limit_factor=0.95,
)
```

#### Isaac Lab의 센서

| 센서 | 쓰임 |
| --- | --- |
| RGB · Tiled 카메라 | 영상으로 배우는 강화학습(Visual RL) |
| 깊이 카메라 | 거리 영상 |
| Ray caster | 라이다 흉내 · 높이 스캐너 (4족이 계단을 내려갈 때) |
| 접촉 센서 | 발이 땅에 닿았나 · 물건을 잡았나 |

- Ray caster는 물리 충돌이 아니라 메시와의 교차 계산이라 빠르다.
- **Tiled Rendering**: 모든 환경의 카메라 영상을 이어 붙인 큰 이미지 한 장으로 렌더링 → 수천 대의 카메라로도 학습할 수 있다.
- `{ENV_REGEX_NS}`는 환경마다의 경로로 바뀌어 센서가 환경마다 하나씩 생긴다.

### 실습 / 코드

#### 1. Isaac Lab 설치와 확인

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** Isaac Lab은 따로 도는 프로그램이 아니라 이미 설치된 Isaac Sim 5.1의 Python 위에 연결되는 학습 플랫폼이다. 판을 고정(v2.3.2, PyTorch 2.7.0, skrl 1.4.3)해 앞으로 모든 학습 실습이 같은 환경에서 돌게 한다.
> - **실제로는:** 로봇 학습은 라이브러리 버전이 하나만 달라도 결과를 재현하지 못하는 경우가 많다. 1주차 1일차의 '환경 고정' 원칙을 학습 환경에도 그대로 적용한 것이다. (보충)
> - **확인한 것:** 본체(isaaclab 0.54.2)가 요구하는 flatdict는 빌드가 필요해 먼저 깔아야 한다. 안 그러면 본체만 빠지고 나머지는 설치돼 지나치기 쉽다.

```bash
cd ~/nvidia_dli
git clone -b v2.3.2 https://github.com/isaac-sim/IsaacLab.git
cd ~/nvidia_dli/IsaacLab
ln -s ~/nvidia_dli/isaacsim _isaac_sim                      # Isaac Sim과 연결 (바로 가기 링크)

./isaaclab.sh -p -m pip install --no-build-isolation flatdict==4.0.1   # 먼저 (소스 묶음만 있어 빌드함)
./isaaclab.sh --install none        # 본체 (none = RL 라이브러리는 아직. --install만 쓰면 수 GB)
./isaaclab.sh -p -m pip list | grep -i 'isaaclab\|flatdict'   # isaaclab 0.54.2 줄이 있어야 함

./isaaclab.sh -p -m pip install -e "source/isaaclab_rl[skrl,rsl-rl]"
./isaaclab.sh -p -m pip install "skrl==1.4.3"                  # 빠뜨리면 정책 재생에서 멈춤
./isaaclab.sh -p -c "import torch, skrl; print(torch.__version__, skrl.__version__)"   # 2.7.0+cu128 1.4.3
```

- `./isaaclab.sh -p` = Isaac Sim의 Python으로 실행 — 앞으로 모든 실습의 실행 방법. apt 설치가 404로 멈추면 `sudo apt update`부터.

#### 2. 둘러보기 ① — 환경 목록과 로봇

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** Isaac Lab에 이미 만들어져 있는 과제(168개)와 로봇을 훑어, 내 문제를 처음부터 만들기 전에 비슷한 것을 찾아 쓰는 법을 익힌다. 과제 이름 규칙을 읽을 수 있어야 학습·재생 명령을 만들 수 있다.
> - **실제로는:** 새 로봇을 학습시킬 때도 보통 비슷한 로봇의 기존 과제(예: 다른 4족의 Velocity)를 복사해 로봇 설정만 바꾸는 것에서 시작한다. 목록에 없는 로봇은 URDF·MJCF를 가져온다. (보충)
> - **확인한 것:** 가장 많은 과제는 다리 로봇의 보행 속도 추종(Velocity)이고, 로봇팔·다리·손·휴머노이드·드론이 모두 들어 있다.

```bash
./isaaclab.sh -p scripts/environments/list_envs.py                      # 등록된 환경 168개
./isaaclab.sh -p scripts/environments/list_envs.py --keyword Cartpole   # 이름에 Cartpole이 들어간 32개
./isaaclab.sh -p scripts/demos/arms.py         # 로봇팔 여섯 대
./isaaclab.sh -p scripts/demos/quadrupeds.py   # 4족 로봇 일곱 대
./isaaclab.sh -p scripts/demos/hands.py        # 손 두 종류
./isaaclab.sh -p scripts/demos/bipeds.py       # 2족 로봇 세 대
./isaaclab.sh -p scripts/demos/quadcopter.py   # 드론
```

- 이름 규칙: `Isaac-&lt;과제&gt;-&lt;로봇·변형&gt;-v0`. Direct가 붙으면 Direct 방식, 없으면 Manager-Based. `-Play-`가 붙으면 학습한 정책을 재생할 때 쓰는 환경.
- Isaac Lab 스크립트는 Isaac Sim 창을 그대로 띄움(첫 실행 1~2분). Simulation Settings 창은 X로 닫고, 끝낼 때는 Ctrl+C 또는 창 닫기.

#### 3. 둘러보기 ② — 센서

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 정책이 보는 '관측'은 결국 센서 값이다. Ray caster·접촉·카메라 센서가 무엇을 어떤 모양(환경 수 × …)으로 돌려주는지 보고, Isaac Lab 스크립트의 공통 뼈대(AppLauncher 먼저 → 설정 클래스 → InteractiveScene → 반복)를 익힌다.
> - **실제로는:** 학습에 쓸 센서는 실물 로봇에 실제로 달린 센서와 맞아야 Sim-to-Real이 된다. 가벼운 Ray caster와 Tiled Rendering이 있기에 수천 환경에서도 센서를 쓸 수 있다. (보충)
> - **확인한 것:** 로봇 한 대에 광선 18,100개, 발이 상자를 누르는 힘 약 107 N, 카메라 세 종류의 깊이 영상이 거의 같다. 접촉 센서는 1-6 보상의 '발이 떠 있던 시간'에 쓰인다.

```bash
./isaaclab.sh -p scripts/demos/sensors/raycaster_sensor.py
./isaaclab.sh -p scripts/demos/sensors/contact_sensor.py
./isaaclab.sh -p scripts/demos/sensors/cameras.py --enable_cameras   # 카메라는 --enable_cameras 필수 (없으면 오류로 멈춤)
```

공통 뼈대 — 시뮬레이터를 먼저 띄운다 (이 줄이 맨 먼저, `import isaaclab.sim` 등은 그 뒤):

```python
parser = argparse.ArgumentParser(description="Example on using the raycaster sensor.")
parser.add_argument("--num_envs", type=int, default=1, help="Number of environments to spawn.")
AppLauncher.add_app_launcher_args(parser)      # --headless · --device 같은 공통 옵션
args_cli = parser.parse_args()
app_launcher = AppLauncher(args_cli)           # Isaac Sim을 띄움
simulation_app = app_launcher.app
```

Ray caster 설정 (일부):

```python
ray_caster = RayCasterCfg(
    prim_path="{ENV_REGEX_NS}/Robot/base/lidar_cage",
    offset=RayCasterCfg.OffsetCfg(pos=(0, 0, 0.5)),        # 몸통 0.5 m 위
    mesh_prim_paths=["/World/Ground"],                     # 광선이 닿는 대상은 바닥 메시 하나
    pattern_cfg=patterns.LidarPatternCfg(
        channels=100, vertical_fov_range=[-90, 90], horizontal_fov_range=[-90, 90], horizontal_res=1.0),
)   # … (이하 생략: update_period · ray_alignment · debug_vis)
# scene["ray_caster"].data.ray_hits_w → (환경 수, 18100, 3) 월드 좌표
```

- 광선 수 = 위아래 100채널 × 좌우 −90°~+90°를 1° 간격 181방향 = 18,100개. 앞쪽 반원만 쏘고, 위로 간 광선은 닿을 곳이 없다. 4족 로봇이 계단·지형을 볼 때 쓰는 height scanner가 같은 원리다.
- main: `SimulationCfg(dt=0.005)`(물리 한 스텝 0.005초), 설정 클래스에 환경 수·간격(2 m) → `InteractiveScene` → `sim.reset()` → 반복.
- 접촉 센서: 발 하나(`LF_FOOT`) 또는 정규식(`.*H_FOOT` = 뒷발 둘)에 달고, `net_forces_w`는 그 발이 받는 모든 접촉 힘의 합, `force_matrix_w`는 필터에 적은 상대(상자)와의 힘만 준다.

카메라 세 종류 (자리·크기·초점 거리를 맞춰 두어 깊이 영상을 바로 견줄 수 있음):

| 카메라 | 설정 | 특징 |
| --- | --- | --- |
| 보통 카메라 | `CameraCfg`, 핀홀 카메라를 새로 만듦, rgb + distance_to_image_plane, 0.1초마다 | 환경마다 따로 렌더링 |
| Tiled 카메라 | `TiledCameraCfg`, `spawn=None`(위 카메라 재사용) | 모든 환경을 큰 이미지 한 장으로 렌더링 |
| Ray caster 카메라 | `RayCasterCameraCfg`, 화소마다 광선 하나를 지형 메시에 | 렌더링 없이 가장 가벼움, 색 없이 깊이·normals만, 지형만 보임 |

- 핀홀 카메라 = 렌즈 없이 바늘구멍 하나로 빛이 모인다고 보는 가장 단순한 카메라 모델(렌즈 왜곡 없음).

#### 4. 다리 로봇 학습 — ANYmal-C 평지 보행

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 오전에 배운 'GPU 병렬 + 잡음(DR) + 보상 설계'를 실제 학습으로 확인한다. 정책이 보는 관측 48개와 내는 행동 12개, 보상 11항을 읽고, 학습 곡선으로 학습이 잘 되는지 판단하는 법을 배운다.
> - **실제로는:** ANYmal·Unitree 같은 상용 4족 로봇의 보행 제어기도 이런 구조(속도 명령 추종 + 많은 패널티 항)로 학습된다. 사람이 걸음새를 설계하지 않고 '무엇을 원하는가'만 보상으로 적는다. (보충)
> - **확인한 것:** 4096대 × 300회를 174초에 학습(1초에 173,860 스텝, 총 29,491,200 스텝 = 로봇 한 대라면 약 6.8일). 마지막엔 거의 넘어지지 않고 20초를 버티며, 재생에서 명령 속도와 실제 속도가 거의 겹쳤다.

```bash
cd ~/nvidia_dli/IsaacLab
./isaaclab.sh -p scripts/reinforcement_learning/rsl_rl/train.py --task Isaac-Velocity-Flat-Anymal-C-v0 --headless
# rsl_rl = ETH Zürich Robotic Systems Lab(ANYmal을 만든 곳)의 RL 라이브러리, --headless = 창 없이 계산만
# 300회 되풀이하고 끝. 마지막: Mean reward 21.24, Mean episode length 982.10 (최대 1000)
# 결과 폴더: logs/rsl_rl/anymal_c_flat/<날짜_시각>/
```

- 과제의 모양: 속도 명령(앞뒤·좌우·회전 속도, −1~1 m/s에서 10초마다 바뀜) → 정책(0.02초마다 행동) → 다리 관절 12개의 목표 각도. 에피소드는 20초 = 1000스텝, 몸통이 땅에 닿으면 끝.
- 정책은 '어디로 가라'가 아니라 '이 속도로 가라'를 배운다 — 경로는 상위 계획기(Nav2 같은 것)가 정하고, 이 정책은 그 속도를 다리 움직임으로 바꾼다. 행동이 토크가 아니라 목표 각도라서, 그 아래에 저수준 제어(PD·액추에이터 모델)가 한 층 더 있다. (보충)

**관측 48개 · 행동 12개**

| 관측 항 (크기 · 잡음) | 실물 로봇에서는 | 종류 |
| --- | --- | --- |
| base_lin_vel (3 · ±0.1) | 몸통 속도 — 직접 재는 센서가 없음, 상태 추정기가 IMU와 다리 엔코더로 계산 | 추정값 |
| base_ang_vel (3 · ±0.2) | IMU의 자이로 — 몸통이 도는 속도 | 센서로 잼 |
| projected_gravity (3 · ±0.05) | IMU의 자세 추정 — 몸통에서 본 중력 방향 = 몸이 기운 정도 | 센서로 잼 |
| velocity_commands (3 · 없음) | 조종기·상위 계획기가 주는 값(가라는 속도) | 센서가 아님 |
| joint_pos · joint_vel (12+12 · ±0.01 · ±1.5) | 관절 12개의 엔코더 | 센서로 잼 |
| actions (12 · 없음) | 정책이 바로 앞 스텝에 낸 출력 (기억해 둔 값) | 센서가 아님 |
| height_scan (평지에선 뺌) | 라이다·깊이 카메라 (1-5의 Ray caster) | 평지 과제에는 없음 |

![](../attachments/notion/43747b7cc0d4811f84b6c8643935b389.png)

그림 — 정책이 보는 관측 48개의 구성

> **읽는 법:** 막대 전체가 관측 48칸이고, 칸 너비가 각 항의 크기다. 파랑은 실물 센서로 바로 재는 값, 주황은 상태 추정기가 계산하는 값, 회색은 센서가 아닌 값(명령·직전 행동)이다.
> **알 수 있는 것:** 절반 이상이 관절 엔코더 값이다. 이 정책을 실제 로봇에 올리려면 파랑뿐 아니라 주황(몸통 속도 추정기)과 회색(명령을 주는 쪽, 직전 행동 기억)까지 같은 형식으로 준비해야 한다.

- 시뮬레이션은 참값을 알고 있어 잡음을 더해 실물처럼 만든다(`noise=Unoise(...)` = Domain Randomization과 같은 생각). 재생 환경은 `enable_corruption = False`로 잡음을 끈다.

```python
# velocity_env_cfg.py — 관측 항과 잡음 (일부)
base_lin_vel = ObsTerm(func=mdp.base_lin_vel, noise=Unoise(n_min=-0.1, n_max=0.1))
base_ang_vel = ObsTerm(func=mdp.base_ang_vel, noise=Unoise(n_min=-0.2, n_max=0.2))
projected_gravity = ObsTerm(func=mdp.projected_gravity, noise=Unoise(n_min=-0.05, n_max=0.05))
joint_vel = ObsTerm(func=mdp.joint_vel_rel, noise=Unoise(n_min=-1.5, n_max=1.5))
actions = ObsTerm(func=mdp.last_action)
```

**보상 11항 — 로봇에게 바라는 것 다섯 가지**

| 바라는 것 | 항 (가중치) | 무엇을 보는가 |
| --- | --- | --- |
| 명령대로 걷기 | track_lin_vel_xy_exp (+1.0) · track_ang_vel_z_exp (+0.5) | 앞뒤·좌우 속도 / 도는 속도가 명령에 가까울수록 큼 |
| 발을 들어 걷기 | feet_air_time (+0.5) | 발이 0.5초보다 오래 떠 있다 디디면 받음 |
| 몸통을 흔들지 않기 | lin_vel_z_l2 (−2.0) · ang_vel_xy_l2 (−0.05) · flat_orientation_l2 (−5.0) | 위아래 출렁임 / 앞뒤·좌우 뒹굴림 / 기울어짐 |
| 힘을 아끼고 부드럽게 | dof_torques_l2 (−2.5e-05) · dof_acc_l2 (−2.5e-07) · action_rate_l2 (−0.01) | 큰 토크 / 급한 관절 속도 변화 / 행동이 앞 스텝과 달라짐 |
| 부딪히지 않기 | undesired_contacts (−1.0) · dof_pos_limits (0.0) | 허벅지(THIGH)가 무언가에 닿음 / 관절 한계 (가중치 0이라 계산 안 함) |

![](../attachments/notion/43747b7cc0d481069183fdf6c319e056.png)

그림 — 받는 점수와 깎이는 점수의 모양

> **읽는 법:** 왼쪽은 속도 명령 추종 항(오차가 0이면 1, 0.5 m/s면 0.37, 1 m/s면 0.02), 오른쪽은 몸통 출렁임 항(위아래 속도의 제곱에 −2.0)이다. 설정 파일의 식으로 직접 계산해 그렸다.
> **알 수 있는 것:** 받는 점수는 상한이 1이고 목표 근처에서 가파르게 오르므로 '가까이 갈수록' 크게 보상한다. 깎이는 점수는 제곱이라 작은 흔들림은 거의 봐주고 큰 흔들림을 강하게 깎는다. 이 두 모양을 가중치로 섞어 '명령대로, 얌전하게'를 만든다.

- 받는 점수만 있으면 큰 토크·급한 움직임·출렁임을 막을 항이 없다 → 깎이는 점수를 함께 두어 '걷되 얌전하게' 걷게 한다.
- 종료 조건: time_out(20초), base_contact(몸통이 땅에 닿으면 에피소드 끝).
- feet_air_time: 발이 땅에 닿는 순간에만 계산, 떠 있던 시간에서 0.5초를 빼고 네 발을 더함(접촉 센서의 track_air_time).
- 한 스텝의 보상 = 모든 항의 (함수 값 × 가중치 × dt) 합, dt = 0.02초(물리 0.005 × 4). 가중치 0인 항은 건너뛴다.
- 보상 설계가 잘못되면 보상 합은 최대인데 원하는 동작을 못 하는 일(reward hacking)이 생긴다 — Reality Gap ③과 같은 맥락.

**학습 곡선 읽기**

```bash
./isaaclab.sh -p -m tensorboard.main --logdir logs/rsl_rl/anymal_c_flat
# "TensorBoard … at http://localhost:6006/" → 브라우저에서 localhost:6006
```

| 그림 | 좋은 방향 |
| --- | --- |
| 보상 합 | 클수록 좋음 (받은 보상 − 깎인 값) |
| 에피소드 길이 | 길수록 좋음 (최대 1000 = 20초 버팀) |
| 속도 명령과의 차이 | 작을수록 좋음 |
| 넘어진 비율 | 작을수록 좋음 (1 = 모두, 0 = 아무도) |

- 가로축 = 반복(정책을 한 번 고칠 때마다 1), 세로축 = 그 반복에서 4096대의 평균. 네 그림을 함께 봐야 한다 — 보상이 올라도 넘어진 비율이 높으면 아직 못 걷는 것.
- 세 구간: 60회 무렵까지는 거의 모두 넘어지고 보상이 음수(넘어지지 않는 법부터 배움). 이때 속도 차이가 잠깐 줄었다 다시 커지는데, 넘어지기 전 짧은 시간만 재기 때문이다(보충). 100회 무렵 길이가 900을 넘고 넘어짐이 급격히 줄며, 그 뒤 속도 차이가 천천히 줄고 보상이 오른다. 150회 이후 넘어짐 7% 아래, 200회 뒤로는 네 곡선이 평평해져 더 돌려도 조금만 나아진다.
- 마지막 정책이 꼭 가장 좋은 것은 아니다. 50회마다 저장되는 체크포인트(`model_*.pt`)를 재생해 비교할 수 있다.

[**train.py**](http://train.py/) **읽기**

- 구조: 옵션 받기 → `AppLauncher`로 Isaac Sim을 먼저 띄움 → 그 뒤 import(`import isaaclab_tasks`를 해야 과제 이름이 등록됨) → `@hydra_task_config`가 등록된 설정 두 개를 main에 넣음 → 옵션으로 덮어쓰기 → `gym.make` → `RslRlVecEnvWrapper` → `OnPolicyRunner` → `runner.learn()`.

```python
# anymal_c/__init__.py — 과제 이름 하나에 환경 클래스 · 환경 설정 · 학습 설정이 묶임
gym.register(
    id="Isaac-Velocity-Flat-Anymal-C-v0",
    entry_point="isaaclab.envs:ManagerBasedRLEnv",
    kwargs={"env_cfg_entry_point": f"{__name__}.flat_env_cfg:AnymalCFlatEnvCfg",
            "rsl_rl_cfg_entry_point": f"{agents.__name__}.rsl_rl_ppo_cfg:AnymalCFlatPPORunnerCfg"},
)
# rsl_rl_ppo_cfg.py: num_steps_per_env = 24 (반복 한 번 = 4096대 × 24 스텝을 모은 뒤 정책을 고침),
#                    save_interval = 50, 평지는 max_iterations = 300
```

**재생**

```bash
ls logs/rsl_rl/anymal_c_flat/
./isaaclab.sh -p scripts/reinforcement_learning/rsl_rl/play.py --task Isaac-Velocity-Flat-Anymal-C-Play-v0 \
  --num_envs 32 --load_run <내 폴더 이름>
# 학습 도중의 정책: --checkpoint logs/rsl_rl/anymal_c_flat/<내 폴더>/model_50.pt
```

- 로봇 위의 초록 화살표 = 내린 명령 속도, 파란 화살표 = 실제 몸통 속도. 방향·길이가 거의 겹치면 명령대로 걷는 것이다. 곡선 숫자로는 보이지 않는 걸음새(다리를 끌거나 이상하게 뛰는지)도 재생으로 확인한다.
- `-Play-` 환경 = 관측 잡음과 밀기를 끔. `-Play-` 없이 재생하면 4096대·잡음·밀기가 그대로.
- [play.py](http://play.py/)는 정책을 고치지 않고 불러와 쓰기만 한다: 재생하면 그 옆 `exported/`에 `policy.pt`·`policy.onnx`가 생긴다(나중에 Sim-to-Real에서 씀).

```python
# play.py — 재생 반복: 관측 → policy(obs) → 행동 → env.step(actions)
while simulation_app.is_running():
    with torch.inference_mode():            # 기울기 계산 끔, 보상은 버림
        actions = policy(obs)
        obs, _, dones, _ = env.step(actions)
        policy_nn.reset(dones)
```

### 환경 메모

- 기준 환경: Isaac Sim 5.1 + Isaac Lab 2.3.2(`v2.3.2` 태그, isaaclab 0.54.2), PyTorch 2.7.0+cu128, skrl 1.4.3, rsl_rl.
- Isaac Lab 위치: `~/nvidia_dli/IsaacLab`, Isaac Sim은 `_isaac_sim` 링크로 연결.
- `--install` 대신 `--install none` + 필요한 RL 라이브러리 두 개만(skrl · rsl_rl).

### 이날 배운 것의 의미

- **시뮬레이터가 '로봇을 가르치는 곳'이 된 날:** DLI 1에서는 로봇을 넣고, DLI 2·4에서는 소프트웨어를 검증했다면, DLI 3부터는 시뮬레이터 안에서 제어 정책 자체를 학습시킨다. 사람이 PID·걸음새를 설계하던 자리(1주차 1일차)를 보상 설계와 학습이 대신한다.
- **'왜 지금인가'의 답은 하드웨어와 소프트웨어가 함께:** 학습 알고리즘만의 진보가 아니라, QDD로 Gap 자체를 줄이고 액추에이터 모델·DR·GPU 병렬로 남은 Gap을 견디게 한 것이 휴머노이드 RL을 가능하게 했다. 오후 실습의 4096대 동시 학습·관측 잡음·LSTM 액추에이터 설정이 바로 그 도구들이다.
- **보상 = '무엇을 원하는가'를 적는 언어:** 11개 항의 받는 점수와 깎는 점수가 합쳐져 하나의 걸음이 나온다. 보상을 잘못 적으면 RL은 그 허점을 정확히 파고든다(reward hacking, Reality Gap ③) — 다음 단계에서 보상을 직접 짜게 되는 이유다.
- **학습 결과를 판단하는 눈:** 마지막 숫자 하나가 아니라 네 개의 곡선과 재생 영상으로 판단한다. 3주차 1일차 SIL 시험에서 '한 번 성공은 증거가 아니다'라고 배운 것과 같은 태도다. (보충)
- **정책 + 환경 정의 = 실물로 가는 짐:** 관측 48개 중 무엇이 실제 센서이고 무엇이 추정값인지를 따져 본 것은, 나중에 `policy.onnx`를 실제 로봇에 올릴 때(Sim-to-Real) 무엇을 준비해야 하는지의 목록이 된다.

---

이 글은 NVIDIA DLI · PinkLAB 수업에서 배운 내용을 내 말로 정리한 학습 기록이다. 그림은 모두 직접 그린 개념도이고, 수치는 수업에서 실행한 결과를 옮겨 적었다.
