---
title: "2주차 · 2일차 · Isaac ROS 영상 분할: rosbag → Isaac Sim 카메라(SIL)"
date: 2026-12-01
description: "Isaac ROS 4.0 개발 컨테이너를 준비하고 PeopleSemSegNet으로 사람 영상 분할을 rosbag에서 먼저 검증한 뒤 Isaac Sim Nova Carter 카메라로 입력만 바꿔 SIL로 시험했고, mask_counter.py로 사람 비율과 지연(sim time)을 재 봤다."
tags:
  - "ROS-2"
  - "센서"
  - "ROS-2-+-Isaac-ROS"
notion_id: 43747b7c-c0d4-8133-bd68-c0c373989460
---

> 2일차 · Developing Robots With SIL in Isaac Sim (S-OV-31) L5~L8

어제는 ROS 2로 로봇에 `/cmd_vel` 명령을 보냈고, 오늘은 반대로 로봇 카메라 영상을 받아 AI로 사람을 찾았다. Docker와 Isaac ROS CLI로 개발 컨테이너를 만들고, PeopleSemSegNet 모델을 TensorRT 엔진으로 바꾼 뒤 ① 녹화 영상(rosbag)으로 소프트웨어만 먼저 검증하고 ② 입력만 Isaac Sim Nova Carter 카메라로 바꿔 SIL로 시험했다. 마지막으로 Python 노드로 분할 결과를 숫자(사람 비율·지연)로 바꾸고, 시뮬레이션 시간으로 재야 하는 이유를 확인했다.

### 학습 목표

- SIL 과정(S-OV-31) L5~L8: 영상 분할, rosbag으로 먼저 시험, Isaac Sim 카메라로 SIL, 정리
- 다음: HIL 과정(S-OV-32) L3~L4 — PC 두 대로 HIL 구조 만들기

이어지는 내용: 2주차 · 1일차 · SIL·HIL 개념, OmniGraph로 Nova Carter 구동, Python 스크립팅

### 핵심 개념

#### 영상 분할

|   | 분류 (classification) | 검출 (detection) | 분할 (segmentation) |
| --- | --- | --- | --- |
| 답 | 사진 한 장에 이름 하나 ("사람 있음") | 물체마다 네모 상자 | 픽셀마다 이름 |
| 알 수 있는 것 | 무엇이 있나 | 무엇이 · 대략 어디 | 무엇이 · 정확히 어느 픽셀 |

![](../attachments/notion/43747b7cc0d481fea602c96623e5e2ae.png)

그림 — 같은 장면에 대한 세 가지 답

> **읽는 법:** 사람 두 명이 서 있는 작은 픽셀 그림에 세 가지 방식으로 답했다. 왼쪽은 장면 전체에 이름 하나, 가운데는 사람마다 상자, 오른쪽은 칸(픽셀) 하나하나에 사람(빨강)/배경(초록)을 칠했다.
> **알 수 있는 것:** 오른쪽으로 갈수록 '어디'가 정확해진다. 분할은 사람의 실제 모양을 알려 주므로 로봇이 사람과의 거리를 판단하는 데 쓰기 좋다.

- **PeopleSemSegNet**: NVIDIA가 미리 학습한 모델. 픽셀마다 사람(1) / 배경(0)을 정한다(의미 분할). 쓰임: 사람 가까이서 감속, 사람 있는 곳을 지도에서 빼기, 사람과 함께 일하기.
- 영상 분할도 ROS 2 노드 여러 개로 나뉜다: 영상 받기 → 전처리(인코더) → 추론 → 후처리(디코더). 오늘 패키지는 `isaac_ros_unet`.

#### Isaac ROS의 가속: NITROS와 TensorRT

- **NITROS**: 보통 ROS 2는 메시지를 CPU 메모리로 복사해 넘긴다. Isaac ROS 노드끼리는 GPU 메모리의 데이터를 그대로 넘긴다(인코더 → 추론 → 디코더). rqt_image_view나 내가 짠 Python 노드와는 보통 ROS 2 메시지로 주고받는다.
- **TensorRT**: 받은 모델(ONNX, `model.onnx`)을 이 PC의 GPU에 맞춘 엔진(`model.plan`)으로 바꾼다. 엔진은 GPU 종류·TensorRT 버전에 묶이므로 다른 PC의 `model.plan`을 복사해 쓰지 않고 각자 만든다.

![](../attachments/notion/43747b7cc0d4811395cbd7a4f9620fb1.png)

그림 — 영상 분할 파이프라인

> **읽는 법:** 왼쪽 카메라 영상이 인코더 → TensorRT 추론 → 디코더를 거쳐 오른쪽 결과 토픽이 된다. 보라 점선 안의 세 노드는 NITROS로 GPU 메모리를 그대로 주고받는다.
> **알 수 있는 것:** 입력 크기가 달라도 인코더가 모델 크기(960 × 544)로 맞춰 주므로, 입력만 rosbag에서 Isaac Sim으로 바꿔도 뒤쪽은 그대로 쓸 수 있다. 뒤에서 만든 마스크 세기 노드가 960 × 544를 받는 이유도 이것이다.

#### 왜 녹화 데이터(rosbag)로 먼저 시험하나

- **rosbag** = ROS 2 토픽을 녹화한 파일. 다시 재생하면 그때 그 메시지가 똑같이 나온다.
- 같은 입력으로 몇 번이고 소프트웨어만 검증할 수 있어, 시뮬레이션·실제 로봇 문제와 섞이지 않는다.
- 그다음 입력만 Isaac Sim 카메라로 바꾸면 사람 위치·조명·로봇 움직임을 마음대로 바꿔 가며 시험할 수 있다.

![](../attachments/notion/43747b7cc0d4816ea548db34e044b823.png)

그림 — 한 번에 하나만 바꾸는 시험 순서

> **읽는 법:** 위아래 두 줄의 가운데 보라 칸(분할 노드와 엔진)은 똑같다. 바뀌는 것은 왼쪽 입력뿐이다: 위는 녹화 영상, 아래는 Isaac Sim 카메라.
> **알 수 있는 것:** 문제가 생기면 무엇이 원인인지 바로 좁혀진다. 아래 줄로 넘어가면 장면을 마음대로 바꿔 시험할 수 있는데, 이것이 SIL의 가치다.

#### Isaac ROS 개발 컨테이너

- Isaac ROS 4.0은 CUDA 13 · TensorRT 10을 쓴다. Isaac Lab(PyTorch) 등과 섞이지 않게 Docker 컨테이너 안에서 쓴다(공식 권장).
- `isaac-ros activate`: 컨테이너를 만들고 그 안의 터미널로 들어간다. 새 터미널에서 또 치면 같은 컨테이너에 붙는다("Attaching to running container").

| 특징 | 뜻 |
| --- | --- |
| 폴더 공유 | 컨테이너의 `/workspaces/isaac_ros-dev` = 호스트의 `~/nvidia_dli/isaac_ros-dev`. 모델·rosbag은 여기에 두면 남는다 |
| `--rm` | 첫 터미널을 닫으면 컨테이너가 지워지고, 안에서 apt로 설치한 패키지도 사라진다 → 들어올 때마다 apt 설치 |
| `--network host` | 호스트와 네트워크를 같이 써서 호스트 Isaac Sim이 낸 ROS 2 토픽이 컨테이너 안에서 그대로 보인다 |
| ROS_DOMAIN_ID | `isaac-ros activate`가 호스트 값을 컨테이너로 넘긴다 |

![](../attachments/notion/43747b7cc0d481c7b7f3d21bc84cc967.png)

그림 — 호스트와 컨테이너의 관계

> **읽는 법:** 큰 회색 상자가 내 PC, 오른쪽 파란 상자가 그 안의 컨테이너다. 위 화살표는 ROS 2 토픽(호스트 네트워크를 같이 씀), 아래 노란 화살표는 양쪽에서 같은 폴더로 보이는 공유 폴더다. 빨간 칸은 컨테이너를 닫으면 사라지는 것.
> **알 수 있는 것:** 모델·엔진은 공유 폴더에 두니 남고, apt 패키지는 들어올 때마다 다시 깐다. Isaac Sim은 호스트에, 인식은 컨테이너에 — 다음 날 HIL에서는 이 컨테이너가 다른 PC로 옮겨간다.

#### sim time — 어느 시계로 재나

| 입력 | 메시지 시각 (header.stamp) | 노드의 시계 | 지연 계산 |
| --- | --- | --- | --- |
| Isaac Sim | 시뮬레이션 시각 (`/clock`과 같은 시계) | `use_sim_time:=true` → `/clock`을 따름 | 의미 있음 (67 ms) |
| rosbag | 녹화하던 날의 실제 시각 | 지금의 실제 시각 | 녹화 후 지난 시간이 섞여 엉뚱함 (예: 137160335408 ms) |

![](../attachments/notion/43747b7cc0d4816a9dc0cc08bab0a25d.png)

그림 — 같은 계산, 다른 시계

> **읽는 법:** 각 줄의 보라 점이 메시지에 찍힌 시각, 파란 점이 노드가 받은 순간의 시각이다. 두 점 사이가 지연으로 계산된다(눈금은 실제 비율이 아님).
> **알 수 있는 것:** Isaac Sim은 두 점이 같은 시뮬레이션 시계라 67 ms가 나오지만, rosbag은 녹화한 날과 오늘 사이 약 1587일이 통째로 들어간다. 시계가 필요한 값만 틀어진다.

- Isaac Sim은 실제와 다른 시뮬레이션 시계로 돈다. 함께 도는 노드는 `use_sim_time:=true`로 `/clock`을 따라야 시각이 맞는다.
- rosbag으로 지연을 재려면 `ros2 bag play --clock`으로 녹화 시각을 `/clock`으로 내보내고 노드도 `use_sim_time:=true`로 실행한다.
- 지연 67 ms에는 카메라 렌더링 후 ROS 2 전송 · 컨테이너 전달 · 전처리 · TensorRT 추론 · 후처리가 모두 들어 있다. HIL에서는 네트워크 전송이 더해진다.

### 실습 / 코드

#### 1. Isaac ROS 개발 환경 준비

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** GPU 가속 ROS 2 패키지(Isaac ROS)를 호스트와 섞이지 않게 Docker 컨테이너 안에 깔고, 모델을 이 PC의 GPU에 맞는 TensorRT 엔진으로 바꾼다. '로봇 컴퓨터에 들어갈 소프트웨어 묶음'을 준비하는 단계다.
> - **실제로는:** 실제 Jetson 로봇도 Isaac ROS를 컨테이너로 돌리는 경우가 많다. 컨테이너로 구성해 두면 개발 PC·다른 PC·로봇에서 같은 환경을 재현할 수 있고, 다음 날 HIL에서 그대로 쓴다. (보충)
> - **확인한 것:** `--rm`이라 apt 패키지는 들어올 때마다 다시 깔아야 하고, 모델·엔진은 공유 폴더에 남는다. 엔진은 GPU·TensorRT 버전에 묶여 PC마다 만든다.

1. Docker와 NVIDIA Container Toolkit 설치(Docker 공식 저장소 → docker-ce, NVIDIA 저장소 → nvidia-container-toolkit, `nvidia-ctk runtime configure`) 후 재부팅.

```bash
docker run --rm --gpus all ubuntu nvidia-smi     # GPU 표가 나오면 통과

# 작업 폴더와 ISAAC_ROS_WS (컨테이너 안에서는 이 줄을 건너뜀)
mkdir -p ~/nvidia_dli/isaac_ros-dev/src
echo '[ -f /.dockerenv ] || export ISAAC_ROS_WS="${HOME}/nvidia_dli/isaac_ros-dev/"' >> ~/.bashrc
source ~/.bashrc
# Isaac ROS CLI: release-4.0 apt 저장소 등록 후
sudo apt-get install -y isaac-ros-cli
sudo isaac-ros init docker
isaac-ros activate        # 프롬프트가 admin@...:/workspaces/isaac_ros-dev$ 로 바뀌면 컨테이너 안
```

```bash
# [컨테이너 안, 들어올 때마다] 패키지 설치
sudo apt-get update
sudo apt-get install -y ros-jazzy-isaac-ros-unet ros-jazzy-isaac-ros-peoplesemseg-models-install \
  ros-jazzy-isaac-ros-examples ros-jazzy-rqt-image-view

# [컨테이너 안, 처음 한 번] 모델 받기 + TensorRT 엔진 만들기 (약관 y, &&&& PASSED 확인)
ros2 run isaac_ros_peoplesemseg_models_install install_peoplesemsegnet_vanilla.sh --eula
ros2 run isaac_ros_peoplesemseg_models_install install_peoplesemsegnet_shuffleseg.sh --eula
ls isaac_ros_assets/models/peoplesemsegnet/
```

- 첫 실행 시 컨테이너 이미지는 24.2 GB다. 퀵스타트 자료(quickstart.bag = 거리를 걷는 사람들, 3.5 MB)는 내려받기 스크립트로 공유 폴더에 받는다.

#### 2. rosbag으로 영상 분할

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 입력을 녹화 영상으로 고정해 두고 분할 노드·엔진만 검증한다. 시뮬레이터 문제와 소프트웨어 문제가 섞이지 않게 하나씩 확인하는 순서다.
> - **실제로는:** 현장 로봇에서 생긴 문제를 rosbag으로 녹화해 와서 사무실에서 재현·디버깅하고, 알고리즘을 바꾼 뒤 같은 데이터로 회귀 시험을 한다. (보충)
> - **확인한 것:** 멀리 있는 작은 사람·겹친 사람까지 분할되고, 토픽 이름으로 파이프라인 순서(입력 → 전처리 → 추론 → 후처리)를 따라갈 수 있다.

| 터미널 | 할 일 | 들어가는 법 |
| --- | --- | --- |
| 1 | 영상 분할 노드 실행 | 위 컨테이너 터미널 그대로 |
| 2 | rosbag 재생 | 새 터미널 → `isaac-ros activate` |
| 3 | 결과 보기 | 새 터미널 → `isaac-ros activate` |

```bash
# 터미널 1 ("Node was started"가 여러 번 나오면 준비 끝)
ros2 launch isaac_ros_examples isaac_ros_examples.launch.py launch_fragments:=unet \
  interface_specs_file:=${ISAAC_ROS_WS}/isaac_ros_assets/isaac_ros_unet/quickstart_interface_specs.json \
  engine_file_path:=${ISAAC_ROS_WS}/isaac_ros_assets/models/peoplesemsegnet/deployable_quantized_vanilla_unet_onnx_v2.0/1/model.plan \
  input_binding_names:=['input_1:0']

# 터미널 2 (-l = 반복 재생)
ros2 bag play -l ${ISAAC_ROS_WS}/isaac_ros_assets/isaac_ros_unet/quickstart.bag

# 터미널 3 (왼쪽 위 칸에서 토픽 바꿔 보기)
ros2 run rqt_image_view rqt_image_view /unet/colored_segmentation_mask
```

- `interface_specs_file` = 입력 영상 크기(이 rosbag은 1200 × 632), `engine_file_path` = 위에서 만든 TensorRT 엔진.
- 볼 토픽: `/image_rect`(입력), `/unet/colored_segmentation_mask`(빨강 = 사람), `/segmentation_image_overlay`(원본 + 마스크).
- 걸어가는 사람 네다섯 명이 모두 칠해지고, 멀리 있는 작은 사람·겹쳐 걷는 사람까지 분할된다. 겹친 사람은 한 덩어리로 나오고, 들고 있는 쇼핑백은 대부분 칠해지지 않는다 — 모델이 '사람'만 배운 의미 분할이라는 뜻.
- `ros2 topic list | grep -E "image_rect|unet|overlay" | grep -v nitros`로 보면 `/image_rect` → `/unet_encoder/...`(전처리) → 추론 → `/unet/...` 순서가 보인다. `/nitros`가 붙은 짝 토픽은 NITROS용 통로.
- 끝낼 때는 터미널 3 → 2 → 1 순서로 Ctrl+C (터미널 1은 닫지 않음).

#### 3. Isaac Sim 카메라로 영상 분할 (SIL)

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 검증한 분할 노드는 그대로 두고 입력만 Isaac Sim Nova Carter 카메라로 바꾼다. 이제 사람·조명·로봇 위치를 마음대로 바꿔 가며 시험할 수 있다.
> - **실제로는:** 실제 로봇에서 만들기 어렵거나 위험한 장면(사람이 갑자기 앞에, 여러 명이 겹침)을 시뮬레이터에서 반복 시험하는 것이 SIL의 가치다. (보충)
> - **확인한 것:** Worker를 1.2 m 옮기자 한 덩어리였던 마스크가 두 사람으로 나뉘었다. 모델이 사람은 찾지만 '몇 명인지'는 구분하지 못하는 의미 분할의 한계도 드러났다.

```bash
# 호스트 터미널 4
source /opt/ros/jazzy/setup.bash
~/nvidia_dli/isaacsim/isaac-sim.sh
```

1. Window > Examples > Robotics Examples → ROS2 펼치기 → ISAAC ROS → Sample Scene → Load Sample Scene (창고·지게차·작업자 두 명 Worker·Worker_2·Nova_Carter_ROS).
1. 컨테이너 터미널 1에서 Play 전후로 `ros2 topic list` → Play하면 카메라·라이다·IMU·`/clock` 토픽이 나타남. 쓸 토픽은 `/front_stereo_camera/left/image_rect_color`(1920 × 1200).

```bash
# 컨테이너 터미널 1: Isaac Sim용 launch (입력 토픽이 이미 정해져 있음)
ros2 launch isaac_ros_unet isaac_ros_unet_tensor_rt_isaac_sim.launch.py \
  engine_file_path:=${ISAAC_ROS_WS}/isaac_ros_assets/models/peoplesemsegnet/deployable_quantized_vanilla_unet_onnx_v2.0/1/model.plan \
  input_binding_names:=['input_1:0']

# 컨테이너 터미널 3: 입력 보기 → 왼쪽 위 칸을 /unet/colored_segmentation_mask 로
ros2 run rqt_image_view rqt_image_view /front_stereo_camera/left/image_rect_color
```

- 처음엔 두 작업자가 겹쳐 마스크가 한 덩어리로 보인다. 지게차·상자는 칠해지지 않는다. 실제 거리 영상으로 배운 모델이 렌더링된 사람도 찾는다.
- Stage에서 Worker 클릭 → 뷰포트에서 W(이동 도구) → 초록(Y) 화살표를 끌어 약 1.2 m 옆으로 → 마스크가 두 사람으로 나뉜다. Worker는 위치를 4×4 행렬로 가져 Property에 Translate 칸이 없다.
- Play 중에 옮겨도 마스크가 곧바로 따라온다. Stop하면 카메라 토픽이 멈춰 마스크도 멈춘다.
- **이것이 SIL**: 분할 노드·엔진 파일은 그대로이고 입력 토픽만 바뀌었다. 실제 Nova Carter에서도 같은 토픽 이름의 카메라 영상을 받으면 그대로 돈다.

#### 4. 마스크 세기 노드 (mask_[counter.py](http://counter.py/))

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 분할 결과를 '보기 좋은 그림'에서 '로봇이 판단에 쓸 숫자'(사람 비율·지연)로 바꾼다. 그리고 지연을 재려면 시뮬레이션 시간과 실제 시간을 구분해야 한다는 것을 배운다.
> - **실제로는:** 인식 결과는 결국 '사람이 가까우면 감속' 같은 행동 판단으로 이어진다. 지연은 안전과 직결돼 실제 로봇 성능 지표로 반드시 잰다. (보충)
> - **확인한 것:** Isaac Sim에선 약 17~20 Hz·지연 67 ms로 의미 있는 값이 나오지만, 같은 노드를 rosbag에 쓰면 시계가 섞여 엉뚱한 값이 나온다 → `--clock` + `use_sim_time`.

```python
mask = np.frombuffer(msg.data, dtype=np.uint8).reshape(msg.height, msg.width)
person = np.count_nonzero(mask == 1) / mask.size                  # 클래스 1 = 사람
now = self.get_clock().now().nanoseconds                          # 노드의 시계
stamp = msg.header.stamp.sec * 10**9 + msg.header.stamp.nanosec   # 카메라가 찍은 때
delay_ms = (now - stamp) / 1e6
```

```bash
# Isaac Sim Play + Isaac Sim용 launch 상태에서 컨테이너 터미널 하나 더
isaac-ros activate
python3 mask_counter.py --ros-args -p use_sim_time:=true
```

- 받는 토픽은 `/unet/raw_segmentation_mask`(픽셀 값 = 클래스 번호, 960 × 544). colored는 보기 좋게 색을 칠한 것이라 계산엔 raw를 쓴다.
- 결과 예: `classes=[0, 1]`, `person=1.6%`.

| 측정 | 결과 |
| --- | --- |
| Isaac Sim 장면 마스크 | 약 17~20 Hz, 지연 67 ms (시뮬레이션 시간) |
| 같은 노드를 rosbag에 | delay = 137160335408 ms (시계가 섞임), person 22.3 %, 6.9 Hz |
| 모델 비교 (같은 rosbag) | 사람 비율 vanilla 22.3 % · shuffleseg 21.0 %, 둘 다 재생 속도(약 7 Hz) 따라감 |
| 두 모델 엔진 빌드 (RTX 5060 Ti) | 1분 36초 (공식 과정 약 5분) |

- 숫자는 화면 캡처와 함께 돌린 값이다. 큰 영상은 `ros2 topic hz` 자체가 따라가지 못해 낮게 나오기도 하므로 각자 PC에서 직접 재 본다.

### 환경 메모

| 항목 | 공식 과정 (Isaac ROS 3.1 · Humble · Isaac Sim 4.2) | 이 과정 (Isaac ROS 4.0 · Jazzy · Isaac Sim 5.1) |
| --- | --- | --- |
| 컨테이너 | isaac_ros_common을 받아 `run_dev.sh` | Isaac ROS CLI `isaac-ros activate` |
| 패키지 | 소스 빌드 | apt로 바로 설치 (`ros-jazzy-isaac-ros-unet` 등) |
| Isaac Sim 실행 | 4.2 경로와 `omni.isaac.ros2_bridge/humble/lib` 직접 지정 | 시스템 Jazzy를 source하고 `isaac-sim.sh` |
| 예제 장면 메뉴 | Isaac Examples > ROS2 > Isaac ROS > Sample Scene | Window > Examples > Robotics Examples 창 |
| 모델 폴더 | deployable_quantized_vanilla_unet_v2.0 | deployable_quantized_vanilla_unet_onnx_v2.0 |

### 이날 배운 것의 의미

- **처음으로 '로봇의 인지'를 다룬 날:** 1주차가 로봇 몸과 센서였다면, 오늘은 센서 데이터에서 의미(사람이 어디 있나)를 뽑는 인지 단계를 실제 AI 모델로 돌렸다. 자율화 5단계 중 두 번째 칸이 채워졌다.
- **SIL의 정석적인 순서:** 녹화 데이터로 소프트웨어만 먼저 검증 → 입력만 시뮬레이터로 바꿔 다양한 상황 시험. '한 번에 하나만 바꾼다'는 원칙이 디버깅과 검증의 기본이라는 것을 실습 흐름 자체로 익혔다.
- **GPU 가속 파이프라인의 구조:** NITROS(GPU 메모리로 전달) + TensorRT(GPU 맞춤 엔진)가 실시간 인지를 가능하게 한다. 다음 날 HIL에서 'CPU를 줄여도 속도가 그대로'인 이유가 바로 이 구조다.
- **시간의 함정:** 시뮬레이션 시간과 녹화 시간을 구분하지 않으면 성능 수치가 엉터리가 된다. 이후 Nav2·Isaac Lab·실제 로봇 어디서든 `use_sim_time`은 반복해서 나오는 주제다. (보충)

---

이 글은 NVIDIA DLI · PinkLAB 수업에서 배운 내용을 내 말로 정리한 학습 기록이다. 그림은 모두 직접 그린 개념도이고, 수치는 수업에서 실행한 결과를 옮겨 적었다.
