---
title: "2주차 · 3일차 · HIL(PC 두 대로 인식·자원 확인)과 SDG로 팔레트잭 탐지 모델 학습"
date: 2026-12-02
description: "오전엔 PC 두 대로 HIL을 꾸며 인식을 로봇 컴퓨터 GPU로 옮기고 /diagnostics로 자원을 확인했고(CPU 0.5코어로도 처리 속도 유지 → 병목은 GPU), 오후엔 Replicator로 팔레트잭 합성 데이터 600장을 만들어 YOLO11n을 미세조정하고 실제 창고 사진(LOCO)으로 검증했다."
tags:
  - "SDG"
  - "ROS-2"
  - "센서"
  - "Isaac-Sim"
notion_id: 43747b7c-c0d4-814f-8c3a-c75dfb6febc9
---

> 3일차 · Leveraging ROS 2 and HIL (S-OV-32) L3~L4 · Synthetic Data Generation for Perception Model Training L1~L5

어제 SIL에서 내 PC 하나로 돌린 영상 분할을 오늘은 '로봇 컴퓨터' 역할의 두 번째 PC로 옮겨 HIL로 시험했다. 영상은 네트워크로 건너가고, 인식은 다른 컴퓨터의 GPU에서 돌고, 그 컴퓨터의 자원 상태를 `/diagnostics`로 받아 봤다. 오후에는 인식 모델을 학습시킬 데이터를 Isaac Sim으로 직접 만드는 합성 데이터 생성(SDG)을 배워, 팔레트잭 탐지 모델을 합성 그림만으로 학습하고 실제 창고 사진에서 확인했다.

### 학습 목표

- 오전 HIL(S-OV-32) L3~L4: 두 PC 연결, 로봇 컴퓨터에서 인식 실행, 자원·처리 속도 확인
- 오후 SDG L1~L5: 인식 모델과 데이터의 한계, 합성 데이터와 도메인 랜덤화, Replicator로 데이터셋 만들기, 미세조정과 실제 사진 검증

이어지는 내용: 2주차 · 2일차 · Isaac ROS 영상 분할: rosbag → Isaac Sim 카메라(SIL)

### 핵심 개념

#### HIL 다시 보기

- SIL: 소프트웨어가 개발 PC에서 돈다.
- HIL: 소프트웨어가 실제 로봇 컴퓨터(Jetson 등)에서 돌고, 센서 입력은 여전히 시뮬레이터가 만든다.
- HIL에서 처음 드러나는 문제: 메모리 부족, 처리 속도가 카메라를 못 따라감, 네트워크 전송 지연.

| 구성 | 공식 과정 (S-OV-32) | 이 과정 |
| --- | --- | --- |
| 시뮬레이터 PC | Ubuntu 22.04 · Isaac Sim | PC A: Ubuntu 24.04 · Isaac Sim 5.1 |
| 로봇 컴퓨터 | Jetson Orin Nano (JetPack 6.1) | PC B: 두 번째 실습 PC의 Isaac ROS 4.0 컨테이너 |
| 자원 보기 | jtop(jetson-stats) · Isaac ROS Jetson Stats | `gpu_diag_node.py`(pynvml) → `/diagnostics` |
| ROS | Humble · Isaac ROS 3.2 | Jazzy · Isaac ROS 4.0 |
| 연결 | 공유기 · 유선 LAN | 같음 (2인 1조) |

![](../attachments/notion/43747b7cc0d48191a784ff9804261679.png)

그림 — PC 두 대로 꾸민 HIL 구성

> **읽는 법:** 왼쪽 초록이 시뮬레이터 PC, 오른쪽 주황이 로봇 컴퓨터 역할 PC다. 빨간 화살표는 카메라 영상(A → B), 파란 화살표는 분할 마스크와 자원 상태(B → A).
> **알 수 있는 것:** 센서는 시뮬레이터가, 인식은 다른 장치가 맡고 그 사이는 ROS 2 토픽뿐이다. 공식 과정의 Jetson 자리를 PC로 바꿔도 구조는 같다.

- 강의장에 Jetson이 없어 PC 두 대로 같은 구조를 만든다. HIL의 핵심(연산 분리 · 네트워크 · 자원 확인)은 그대로다.
- 다른 점: PC B의 GPU가 Jetson보다 훨씬 강해 '저사양에서 버티나'는 그대로 재현되지 않는다 → `docker update --cpus`로 일부 흉내.
- 유선 연결 필수: 주고받는 데이터가 크고, 신호 안정성과 실시간성 때문.

#### 진단 메시지 /diagnostics

- 표준 메시지 `diagnostic_msgs/DiagnosticArray`: 이름 · 상태(level) · 메시지 · 키-값 목록. ROS 2의 진단 도구가 모두 이 형식을 읽는다.
- `gpu_diag_node.py`는 NVIDIA 드라이버의 NVML 라이브러리(pynvml)로 GPU 사용률·온도 등을 읽어 1초마다 보낸다. GPU 사용률 90 % 초과면 level WARN(`"\x01"`).
- 공식 과정의 jtop + `isaac_ros_jetson_stats` 자리다.

#### 인식 모델과 데이터의 한계 (SDG L1)

- 인식(perception) 모델 = 센서 데이터에서 의미를 뽑는 신경망: 물체 탐지(어디에 무엇이), 분할(어느 픽셀이 무엇), 자세 추정. 어제의 PeopleSemSegNet도 인식 모델.
- 오늘 만드는 것: 창고의 팔레트잭(손수레형 지게차)을 찾는 물체 탐지 모델.
- 처음부터 학습하지 않고 이미 학습된 모델을 내 과제에 맞게 **미세조정(fine-tuning)** 한다 → 데이터·시간이 훨씬 적게 든다.
- 그래도 레이블 붙은 그림 수천 장이 필요하다. 실제로 찍고 사람이 상자를 그리면 비싸고 느리고, 어두운 조명·가려진 물체 같은 드문 상황은 모으기 어렵다.

#### 합성 데이터 생성 SDG (L2)와 도메인 랜덤화 (L3)

| 개념 | 뜻 |
| --- | --- |
| SDG | 시뮬레이터로 장면을 만들고 렌더링해 학습용 그림을 만든다. 물체 위치를 시뮬레이터가 이미 알아 레이블(2D/3D 상자, 분할 마스크, 깊이 …)이 자동으로, 정확하게 나온다 |
| SimReady 에셋 | 물리 · 재질 · 의미 정보가 붙은 USD. Isaac Sim은 RTX 렌더링 + SimReady로 사실적인 그림을 만든다 |
| 도메인 랜덤화 | 장면 조건을 계속 바꿔 모델이 본질적인 특징만 배우게 함(특정 배경·색에 과적합 방지). 공식 과정의 네 가지: 물체(자세·크기·질감·색), 조명(세기·시간대·채도), 배경, 질감과 색 |
| 도메인 차이 (domain gap) | 합성 데이터로 배운 모델이 실제 사진에서 성능이 떨어지는 것. 외관 차이는 더 사실적인 렌더링으로, 내용 차이는 더 다양한 장면으로 줄이고, 도메인 랜덤화는 둘 다 줄인다 |

- SDG의 장점: 비용·시간 절약, 원하는 만큼·원하는 상황을, 사람 실수 없는 레이블, 위험하거나 드문 장면도.
- Sim-to-Real의 도메인 랜덤화와 같은 생각이다. 거기서는 물리 값(질량)을, 여기서는 보이는 것을 바꾼다.

![](../attachments/notion/43747b7cc0d481379127cef29c457428.png)

그림 — SDG로 탐지 모델을 만드는 다섯 단계

> **읽는 법:** 초록 점선 안의 ①~③이 Isaac Sim 안에서 하는 일(장면 → 랜덤화 → 그림과 레이블 기록), ④·⑤는 밖에서 하는 학습과 검증이다. 빨간 점선은 결과가 나쁠 때 되돌아가는 길이다.
> **알 수 있는 것:** 사람이 하는 일은 장면과 랜덤화 범위를 정하는 것뿐이다. 모델이 약하면 데이터를 다시 '만들면' 된다는 것이 실제 사진을 모을 때와 가장 다른 점이다.

![](../attachments/notion/43747b7cc0d481219c3dd787cd634353.png)

그림 — 도메인 차이 두 가지와 도메인 랜덤화

> **읽는 법:** 위 두 칸이 합성과 실제가 다른 두 방식(보이는 모습 vs 장면 구성)과 각각의 해결 방향이고, 아래 초록 칸이 둘 다에 듣는 도메인 랜덤화다.
> **알 수 있는 것:** 문제의 종류에 따라 해결책이 다르다. 오늘 본 오탐(짐 더미를 팔레트잭으로)은 내용 차이라서, 렌더링을 바꾸는 대신 그런 물체를 장면에 넣어야 한다.

#### Replicator

- Isaac Sim의 합성 데이터 생성 전용 확장. Python에서 `omni.replicator.core`(보통 `rep`)를 불러 쓴다.
- 흐름: 장면과 물체 만들기 → 프레임마다 도메인 랜덤화 → 렌더링해 그림과 정답 뽑기 → KITTI·COCO 같은 학습용 형식으로 저장.

#### 탐지 성능 지표

| 지표 | 뜻 |
| --- | --- |
| 정밀도 P | 찾았다고 한 것 중 맞은 비율 (오탐이 적을수록 높음) |
| 재현율 R | 실제 물체 중 찾아낸 비율 (놓친 게 적을수록 높음) |
| mAP50 | 예측 상자와 정답 상자가 50 % 이상 겹치면 맞은 것으로 칠 때의 평균 정밀도 |
| mAP50-95 | 겹침 기준을 50 %~95 %로 올려 가며 낸 평균 (더 엄격) |

### 실습 / 코드

#### 1. 두 PC 연결 (2인 1조)

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 시뮬레이터 PC와 로봇 컴퓨터가 네트워크로 말이 통하도록 물리 연결(유선)·주소(고정 IP)·ROS 2 설정(ROS_DOMAIN_ID)을 맞춘다. HIL의 '배선' 단계다.
> - **실제로는:** 실제 로봇도 개발 PC에서 SSH로 접속해 다루고, 같은 네트워크·같은 도메인이어야 RViz 등으로 로봇 토픽을 볼 수 있다. 통신이 안 되는 문제는 현장에서 가장 흔한 고장 중 하나다. (보충)
> - **확인한 것:** ping 0 % loss → SSH 접속 → 같은 ROS_DOMAIN_ID면 컨테이너(`--network host`)도 추가 설정 없이 다른 PC와 통신한다.

- 두 PC를 같은 공유기(또는 스위치)에 LAN선으로 연결.
- 각 PC: Network → Wired → IPv4 → 고정 주소 (Address `192.168.50.x`, Netmask `255.255.255.0`).

```bash
ping -c 4 <상대 PC IP>                 # 0% packet loss면 OK. 안 되면 랜선·같은 공유기·방화벽(sudo ufw status)

# PC B(로봇 컴퓨터): 원격 접속 받기
sudo apt install -y openssh-server

# PC A(시뮬레이터)에서 PC B로 접속 (공식 과정은 Jetson을 SSH로만 다룸)
ssh <PC B 사용자>@<PC B IP>

# 두 PC 모두 같은 번호로
export ROS_DOMAIN_ID=<시뮬레이터 PC의 ROS_DOMAIN_ID>
```

#### 2. PC B(로봇 컴퓨터) 준비

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 어제 내 PC에서 돌린 인식 소프트웨어를 '다른 장치'에 옮겨 설치한다. 자원 상태를 보낼 진단 노드도 함께 준비한다.
> - **실제로는:** Jetson에 Isaac ROS를 올리는 것과 같은 작업이다. 컨테이너로 만들어 두었기 때문에 명령이 어제와 거의 같다. (보충)
> - **확인한 것:** PC에는 jtop이 없어 NVML(pynvml)로 같은 일을 하는 노드를 대신 쓴다.

```bash
# [Host] 컨테이너로
source /opt/ros/jazzy/setup.bash
isaac-ros activate

# [Container] UNet과 보기 도구 (--rm이라 들어올 때마다)
sudo apt update
sudo apt-get install -y ros-jazzy-isaac-ros-unet ros-jazzy-rqt-runtime-monitor
```

#### 3. HIL 실행 순서

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 센서는 PC A(시뮬레이터)가 만들고, 인식은 PC B(로봇 컴퓨터)가 하고, 결과와 자원 상태가 다시 돌아오는 HIL 구조를 완성한다.
> - **실제로는:** `/diagnostics`는 ROS 2 표준이라 실제 로봇의 배터리·모터·온도 상태도 같은 형식으로 모아 본다. 로봇을 운영하면 '동작하는가'만큼 '건강한가'를 보는 것이 중요하다. (보충)
> - **확인한 것:** 한 PC에서는 Isaac Sim과 UNet이 GPU를 나눠 98 %까지 올랐다. 두 PC로 나누면 PC B의 GPU 사용률이 UNet만큼만 오른다.

| 단계 | 어디서 | 무엇을 |
| --- | --- | --- |
| ① | PC A | Isaac Sim 5.1 → Sample Scene → Play |
| ② | PC B | `isaac-ros activate` → 토픽 확인 → UNet 실행 |
| ③ | PC B | `gpu_diag_node.py` 실행 |
| ④ | PC A 또는 B | rqt Runtime Monitor · Image View로 결과·자원 보기 |
| ⑤ | PC B | 처리 속도 재기, 자원을 줄여 다시 재기 |

```bash
# ② PC B 컨테이너: Play 후 카메라 토픽이 보여야 함
ros2 topic list | grep -E 'front_stereo_camera|unet|diagnostics'
ros2 launch isaac_ros_unet isaac_ros_unet_tensor_rt_isaac_sim.launch.py \
  engine_file_path:=${ISAAC_ROS_WS}/isaac_ros_assets/models/peoplesemsegnet/deployable_quantized_vanilla_unet_onnx_v2.0/1/model.plan \
  input_binding_names:=['input_1:0']

# ③ 새 터미널 → 컨테이너
python3 gpu_diag_node.py                  # source: pynvml 이면 드라이버에서 직접 읽는 것
ros2 topic echo --once /diagnostics       # 무엇을 보내는지 확인

# ④ 보기 (공식의 rqt > Plugins > Robot Tools > Diagnostics Viewer 자리)
ros2 run rqt_runtime_monitor rqt_runtime_monitor
```

- Runtime Monitor에서 `gpu_diag: NVIDIA GeForce RTX 5060 Ti` 아래 GPU·CPU 값이 1초마다 바뀐다. 메시지의 키-값에는 GPU 사용률, 메모리, 온도, 전력, CPU 사용률, source(pynvml)가 들어 있다.
- 한 PC로 하면 GPU 98 % · 67 °C로 WARN이 뜬다(Isaac Sim과 UNet이 GPU 하나를 나눠 씀). 이때 CPU는 3 %뿐이다. 두 PC로 하면 PC B의 GPU 사용률이 UNet만큼만 오른다.
- Isaac Sim에서 Worker를 옮기면 마스크가 따라 바뀌고, Stop하면 새 데이터가 멈춘다.

#### 4. 처리 속도 · 자원 줄여 보기

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** PC B가 Jetson보다 훨씬 강하므로, CPU를 일부러 줄여 저사양 로봇 컴퓨터를 흉내 내고 '어느 자원이 병목인가'를 실험으로 찾는다.
> - **실제로는:** 로봇 컴퓨터를 고를 때(Orin Nano인가 AGX Orin인가) 바로 이런 측정이 근거가 된다. 병목이 GPU라면 CPU가 좋은 장치를 고를 이유가 없다. (보충)
> - **확인한 것:** 0.5코어까지 줄여도 약 10 Hz를 유지하고 0.25코어에서야 무너졌다 → Isaac ROS는 NITROS·TensorRT 덕에 GPU 위주다. 재는 도구(`ros2 topic hz`)도 같은 제한을 받는다는 점도 주의할 것.

```bash
# PC B 컨테이너: 처리 속도
timeout 15 ros2 topic hz /unet/colored_segmentation_mask

# PC B 호스트(ssh): 떠 있는 컨테이너 CPU를 0.5코어로
docker update --cpus 0.5 isaac_ros_dev_container
# 되돌리기 (--cpus 0 은 제한을 풀지 못함)
docker update --cpus 16 isaac_ros_dev_container
```

| 컨테이너 CPU | UNet 출력 | 진단 노드 CPU 사용률 |
| --- | --- | --- |
| 제한 없음 (16코어) | 10.5~13.3 Hz | 3 % |
| 2코어 | 10.8 Hz | 26 % |
| 1코어 | 10.6 Hz | 52 % |
| 0.5코어 | 9.2~11.8 Hz | 89~101 % |
| 0.25코어 | 약 2 Hz | 100 % |

![](../attachments/notion/43747b7cc0d481b0a5efe7a751225fcc.png)

그림 — CPU를 줄여 가며 잰 처리 속도

> **읽는 법:** 파란 막대가 UNet 마스크 출력 속도(왼쪽 축, 오차 막대는 측정마다 흔들린 범위), 주황 선이 그때 CPU 사용률(오른쪽 축)이다. 오른쪽으로 갈수록 컨테이너에 준 CPU가 적다.
> **알 수 있는 것:** CPU 사용률은 100 % 가까이 올라가는데 처리 속도는 0.5코어까지 그대로다. CPU가 바쁜 것과 CPU가 병목인 것은 다르다 — 무너지는 건 0.25코어부터다.

- Isaac ROS는 영상을 GPU 메모리에 둔 채(NITROS) GPU에서 계산(TensorRT)해 CPU를 거의 안 쓴다. 진짜 병목은 GPU다. 그래서 HIL은 인식을 다른 장치의 GPU로 옮겨 '그 장치에서 몇 Hz 나오나'를 잰다.
- `ros2 topic hz`도 컨테이너 안에서 돌면 같은 CPU 제한을 받는다(재는 도구도 느려짐). 숫자는 ±2 Hz 정도 흔들린다.

#### 5. Replicator로 팔레트잭 데이터셋 (sdg_[palletjack.py](http://palletjack.py/))

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 사람이 상자를 그리지 않고 시뮬레이터가 그림과 정답(레이블)을 함께 만들게 한다. 장면·랜덤화·기록 세 블록으로 된 Replicator 스크립트 구조를 익힌다.
> - **실제로는:** 실제 창고에서 수천 장을 찍고 레이블을 붙이는 데 드는 비용·시간을 크게 줄이고, 드문 상황(어두운 조명·가려짐)을 원하는 만큼 만들 수 있다. 랜덤화 범위(조명 세기 등)를 결과 그림을 보며 조정하는 것도 실무에서 그대로 하는 일이다. (보충)
> - **확인한 것:** 2분 만에 600장·상자 1774개가 나왔고, 가려져 일부만 보이는 팔레트잭에도 정확한 상자가 있다.

![](../attachments/notion/43747b7cc0d4810ca133c692fcc226ad.png)

그림 — Replicator 스크립트의 세 블록

> **읽는 법:** 왼쪽부터 스크립트에 쓰인 순서다. ① 무엇을 놓을지(레이블을 붙일 것과 붙이지 않을 것), ② 매 프레임 무엇을 바꿀지, ③ 무엇을 어떤 형식으로 저장할지.
> **알 수 있는 것:** 레이블 없는 방해물이 '팔레트잭이 아닌 것'을 가르치고, ②의 범위가 데이터의 다양성을 정한다. 결과가 마음에 안 들면 주로 ②를 고친다.

① 장면과 물체

```python
omni.usd.get_context().open_stage(ROOT + "/Isaac/Environments/Simple_Warehouse/warehouse.usd")
jacks = rep.create.group([rep.create.from_usd(p, semantics=[("class", "palletjack")], count=2) for p in PALLETJACKS])
props = rep.create.group([rep.create.from_usd(p, count=2) for p in DISTRACTORS]) if a.distractors == "warehouse" else None
cam = rep.create.camera(clipping_range=(0.1, 1000000))
```

- SimReady 팔레트잭 3종 × 2대. `semantics=[("class", "palletjack")]`가 의미 레이블 → 상자가 이 이름으로 나온다.
- 방해물(distractor): 콘·젖은 바닥 표지·통·상자·손수레 등 10종 × 2개. 레이블이 없어 '팔레트잭이 아닌 것'을 배우게 한다.

② 프레임마다 랜덤화 (일부)

```python
with rep.trigger.on_frame(num_frames=a.num_frames):
    with cam:    # 카메라 위치(창고 안), 창고 가운데를 봄
        rep.modify.pose(position=rep.distribution.uniform((-9.0, -11.0, 0.5), (7.0, 15.0, 4.0)), look_at=(0, 0, 0))
    with rep.get.prims(path_pattern="RectLight"):    # 천장 조명 색·세기·켜짐
        rep.modify.attribute("intensity", rep.distribution.uniform(3000.0, 25000.0))
        rep.modify.visibility(rep.distribution.choice([True, True, False]))
    # … (이하 생략: 팔레트잭 위치·방향·몸통 색, 방해물 위치, 조명 색)
```

- `on_frame` 블록 안의 값이 매 프레임 새로 뽑힌다.
- 조명 값은 결과 그림을 보며 정한다: 세기 20000~200000으로 대부분 켰더니 그림이 하얗게 날아갔다. 3000~25000, 3개 중 2개 켜기로 바꿔 밝은·어두운·색 조명 장면이 고루 나오게 했다(공식은 7개 중 1개꼴로 켬).

③ 기록

```python
writer = rep.WriterRegistry.get("KittiWriter")
writer.initialize(output_dir=a.out, omit_semantic_type=True)
writer.attach(rep.create.render_product(cam, (a.width, a.height)))   # 960 × 544
rep.orchestrator.run_until_complete(num_frames=a.num_frames)
```

실행

```bash
cd ~/nvidia_dli/day07/labs
# 방해물 있는 창고 500장
~/nvidia_dli/isaacsim/python.sh sdg_palletjack.py --num_frames 500 --distractors warehouse \
  --out ~/nvidia_dli/work/day07/sdg/v2_warehouse
# 방해물 없는 창고 100장 (비교용)
~/nvidia_dli/isaacsim/python.sh sdg_palletjack.py --num_frames 100 --distractors none --seed 1 \
  --out ~/nvidia_dli/work/day07/sdg/v2_no_distractors
```

- 500장 71초, 100장 28초(Isaac Sim 시작 포함). 처음엔 에셋을 받느라 더 걸리고, "Force Quit / Wait" 창이 뜨면 Wait.
- 결과 폴더에는 `rgb/N.png`(학습 그림), `object_detection/N.txt`(KITTI 레이블)와 함께 분할·깊이도 저장된다.

```
palletjack 0.00 0 0.00 776 325 959 396 0.00 0.00 0.00 0.00 0.00 0.00 0.00
# 클래스 잘림 가림 각도 x1 y1 x2 y2 (3D 값들) → 오늘은 클래스와 상자(왼쪽 위·오른쪽 아래 픽셀)만 씀
```

- 같은 창고라도 카메라 위치·조명(밝음·어두움·색 조명)·팔레트잭 색·방해물이 그림마다 다르다. 화면 가장자리에 잘리거나 가려진 팔레트잭에도 상자가 있고, 방해물에는 상자가 없다.
- 창고 에셋에 원래 붙은 레이블(floor·wall·pillar …)도 나온다 → 변환 스크립트가 palletjack만 남긴다.
- 600장에 팔레트잭 상자 1774개, 팔레트잭 없는 그림 38장.

#### 6. YOLO 미세조정과 검증

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 합성 데이터만으로 학습한 모델이 실제 사진에서도 통하는지 확인한다. 방해물 없는 100장 vs 전체 600장을 비교해 '데이터의 다양성'이 성능을 얼마나 바꾸는지 본다.
> - **실제로는:** 현업에서도 '합성 데이터 대량 + 실제 사진 조금'으로 학습하고, 실제 데이터로 평가하며 생성 → 학습 → 평가를 반복한다. 학습한 모델은 ONNX → TensorRT로 바꿔 어제의 Isaac ROS 파이프라인에 넣을 수 있다. (보충)
> - **확인한 것:** 600장 모델은 mAP50 0.93으로 실제 팔레트잭을 찾았지만, 합성 장면에 없던 짐 더미·선반을 오탐했다. 점수가 높아도 실제 환경에서의 한계(내용 차이)는 눈으로 확인해야 한다.

```bash
# 준비 (한 번): Isaac Sim Python과 섞지 않게 따로
python3 -m venv ~/nvidia_dli/venv_yolo && source ~/nvidia_dli/venv_yolo/bin/activate
pip install ultralytics

# KITTI → YOLO 형식 (palletjack만 클래스 0, 10 %는 검증용)
cd ~/nvidia_dli/work/day07
python ~/nvidia_dli/day07/labs/kitti_to_yolo.py sdg/v2_warehouse sdg/v2_no_distractors --out yolo_all

# 학습 (project는 절대 경로로) → 검증 → 실제 창고 사진(LOCO 42장) 시험
yolo detect train model=yolo11n.pt data=yolo_all/data.yaml epochs=40 imgsz=640 batch=16 project=$PWD/runs name=all
yolo detect val model=runs/all/weights/best.pt data=yolo_all/data.yaml
yolo detect predict model=runs/all/weights/best.pt source=<LOCO 팔레트잭 사진 폴더> conf=0.4 project=$PWD/runs name=loco_all
```

- YOLO 레이블 한 줄 = `클래스번호 x중심 y중심 너비 높이`(그림 크기로 나눈 0~1). KITTI의 x1 y1 x2 y2 픽셀값을 바꿔 적는다.
- `yolo11n.pt` = COCO(80종)로 미리 학습된 가장 작은 YOLO(약 5 MB). 이걸 팔레트잭 한 종으로 미세조정한다.
- 600장 86초, 100장 28초. 방해물 없는 100장만으로도 같은 방법으로 따로 학습해 비교했다(검증셋은 둘 다 yolo_all).

| 학습 데이터 | P | R | mAP50 | mAP50-95 | LOCO 42장 중 무언가 찾은 사진 | 찾은 상자 |
| --- | --- | --- | --- | --- | --- | --- |
| 방해물 없는 100장 | 0.75 | 0.54 | 0.66 | 0.48 | 19장 | 33개 |
| 전체 600장 | 0.92 | 0.86 | 0.93 | 0.83 | 42장 | 111개 |

![](../attachments/notion/43747b7cc0d48188a50adb90386670ce.png)

그림 — 두 모델의 비교

> **읽는 법:** 왼쪽은 같은 합성 검증셋(60장)에서의 네 지표(회색 = 100장 모델, 파랑 = 600장 모델), 오른쪽은 실제 창고 사진 42장 중 무언가를 찾아낸 사진 수다.
> **알 수 있는 것:** 가장 크게 벌어진 것은 재현율 R이다 — 방해물을 본 적 없는 모델은 섞인 장면에서 팔레트잭을 많이 놓친다. 같은 검증셋으로 비교했기 때문에 차이를 데이터 탓으로 볼 수 있다. 단, 오른쪽 숫자는 '맞게 찾았다'가 아니라 '무언가 찾았다'라서 오탐도 섞여 있다.

- 600장 모델은 실제 사진을 한 장도 안 보고도 실제 팔레트잭을 찾는다. 하지만 랩으로 싼 짐 더미·선반을 팔레트잭으로 잡는 오탐이 있다 → 합성 장면에 그런 물체가 없었기 때문(내용 차이). '상자를 많이 찾았다 = 좋다'가 아니다.
- LOCO 사진엔 정답 상자가 없어 mAP를 못 낸다 → 눈으로 확인(공식 과정도 동일). 공식 과정 예시 모델은 mAP 78 %.

### 환경 메모

| 항목 | 공식 과정 | 이 과정 |
| --- | --- | --- |
| HIL 장치 | Jetson Orin Nano · JetPack 6.1 | 두 번째 PC의 Isaac ROS 4.0 컨테이너 |
| 자원 확인 | jtop · Isaac ROS Jetson Stats · Diagnostics Viewer | `gpu_diag_node.py`(pynvml) + rqt Runtime Monitor |
| 저사양 흉내 | (Jetson 자체가 저사양) | `docker update --cpus` |
| SDG 스크립트 | 공식 저장소 `standalone_palletjack_sdg.py` (Isaac Sim 4.x 이름) | `sdg_palletjack.py` (5.1용으로 다시 씀) |
| 데이터 양 | 5000장 (A6000 약 1시간) | 600장 (약 2분) |
| 학습 | TAO Toolkit DetectNet_v2 (ResNet18, Docker · TensorFlow 1), KITTI → TFRecords | Ultralytics YOLO11n (PyTorch), KITTI → YOLO txt, 86초 |
| 비교 실험 | — | 방해물 없는 100장 vs 전체 600장 |

- 공식 SDG 스크립트를 5.1에서 그대로 안 쓰는 이유: `omni.isaac.kit`·`omni.isaac.core.utils.*` 같은 4.x 이름이 5.1에선 `isaacsim`·`isaacsim.core.utils.*`·`isaacsim.storage.native`로 바뀜. 또 `--headless`가 `type=bool`이라 `--headless False`를 줘도 켜지는 버그가 있다.
- TAO 컨테이너는 크고 RTX 50 시리즈 지원이 확인되지 않아 YOLO로 바꿨다. 미세조정 → mAP 검증 → 실제 사진 시험 흐름은 같다.

### 이날 배운 것의 의미

- **SIL → HIL로 검증 단계를 한 칸 올린 날:** 같은 인식 소프트웨어를 '다른 장치'에서 돌리고 네트워크·자원까지 확인했다. 알고리즘이 맞는지(SIL)와 그 장치에서 버티는지(HIL)는 다른 질문이라는 것을 직접 측정으로 확인했다.
- **병목을 측정으로 찾는다:** CPU를 줄여도 속도가 그대로인 결과로 'Isaac ROS는 GPU 위주'라는 설명이 수치로 증명됐다. 하드웨어 선택이나 최적화는 감이 아니라 이런 실험으로 결정한다.
- **시뮬레이터의 두 번째 역할 — 데이터 공장:** 지금까지 시뮬레이터는 '시험장'이었는데, SDG로 '학습 데이터를 만드는 곳'이 되었다. 정답이 공짜로 정확하게 나온다는 점이 핵심이다.
- **도메인 차이는 사라지지 않는다:** 다양성(방해물·랜덤화)을 넣으면 실제 사진 성능이 크게 오르지만, 합성 장면에 없던 물체는 여전히 헷갈린다. 다음 DLI 3·Sim-to-Real에서 다룰 '시뮬레이션과 현실의 차이'를 인지 쪽에서 먼저 경험했다.
- **한 줄로 이어지는 흐름:** Isaac Sim으로 데이터 생성 → 모델 학습 → TensorRT 엔진 → Isaac ROS로 로봇 컴퓨터에서 실행(HIL)까지, 오늘과 어제 실습이 하나의 개발 파이프라인을 이룬다. (보충)

---

이 글은 NVIDIA DLI · PinkLAB 수업에서 배운 내용을 내 말로 정리한 학습 기록이다. 그림은 모두 직접 그린 개념도이고, 수치는 수업에서 실행한 결과를 옮겨 적었다.
