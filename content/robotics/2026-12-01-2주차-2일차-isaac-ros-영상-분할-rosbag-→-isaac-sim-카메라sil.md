---
title: "2주차 · 2일차 · Isaac ROS 영상 분할: rosbag → Isaac Sim 카메라(SIL)"
date: 2026-12-01
description: "Isaac ROS 4.0 개발 컨테이너를 준비하고 PeopleSemSegNet으로 사람 영상 분할을 rosbag에서 먼저 검증한 뒤 Isaac Sim Nova Carter 카메라로 입력만 바꿔 SIL로 시험했고, mask_counter.py로 사람 비율과 지연(sim time)을 재 봤다."
tags:
  - "ROS-2"
  - "센서"
  - "ROS-2-+-Isaac-ROS"
notion_id: 42947b7c-c0d4-81f3-a453-c55b21dbacbe
---

> 2일차 · Developing Robots With SIL in Isaac Sim (S-OV-31) L5~L8

어제는 ROS 2로 로봇에 `/cmd_vel` 명령을 보냈고, 오늘은 반대로 로봇 카메라 영상을 받아 AI로 사람을 찾았다. Docker와 Isaac ROS CLI로 개발 컨테이너를 만들고, PeopleSemSegNet 모델을 TensorRT 엔진으로 바꾼 뒤 ① 녹화 영상(rosbag)으로 소프트웨어만 먼저 검증하고 ② 입력만 Isaac Sim Nova Carter 카메라로 바꿔 SIL로 시험했다. 마지막으로 Python 노드로 분할 결과를 숫자(사람 비율·지연)로 바꾸고, 시뮬레이션 시간으로 재야 하는 이유를 확인했다.

### 학습 목표

- SIL 과정(S-OV-31) L5~L8: 영상 분할, rosbag으로 먼저 시험, Isaac Sim 카메라로 SIL, 정리
- 다음: HIL 과정(S-OV-32) L3~L4 — PC 두 대로 HIL 구조 만들기

이어지는 내용: [2주차 · 1일차 · SIL·HIL 개념, OmniGraph로 Nova Carter 구동, Python 스크립팅](https://app.notion.com/p/42947b7cc0d481a5b902e5eeb5b1bcc7)

### 핵심 개념

#### 영상 분할

|   | 분류 (classification) | 검출 (detection) | 분할 (segmentation) |
| --- | --- | --- | --- |
| 답 | 사진 한 장에 이름 하나 ("사람 있음") | 물체마다 네모 상자 | 픽셀마다 이름 |
| 알 수 있는 것 | 무엇이 있나 | 무엇이 · 대략 어디 | 무엇이 · 정확히 어느 픽셀 |

- **PeopleSemSegNet**: NVIDIA가 미리 학습한 모델. 픽셀마다 사람(1) / 배경(0)을 정한다(의미 분할). 쓰임: 사람 가까이서 감속, 사람 있는 곳을 지도에서 빼기, 사람과 함께 일하기.
- 영상 분할도 ROS 2 노드 여러 개로 나뉜다: 영상 받기 → 전처리(인코더) → 추론 → 후처리(디코더). 오늘 패키지는 `isaac_ros_unet`.

#### Isaac ROS의 가속: NITROS와 TensorRT

- **NITROS**: 보통 ROS 2는 메시지를 CPU 메모리로 복사해 넘긴다. Isaac ROS 노드끼리는 GPU 메모리의 데이터를 그대로 넘긴다(인코더 → 추론 → 디코더). rqt_image_view나 내가 짠 Python 노드와는 보통 ROS 2 메시지로 주고받는다.
- **TensorRT**: 받은 모델(ONNX, `model.onnx`)을 이 PC의 GPU에 맞춘 엔진(`model.plan`)으로 바꾼다. 엔진은 GPU 종류·TensorRT 버전에 묶이므로 다른 PC의 `model.plan`을 복사해 쓰지 않고 각자 만든다.

#### 왜 녹화 데이터(rosbag)로 먼저 시험하나

- **rosbag** = ROS 2 토픽을 녹화한 파일. 다시 재생하면 그때 그 메시지가 똑같이 나온다.
- 같은 입력으로 몇 번이고 소프트웨어만 검증할 수 있어, 시뮬레이션·실제 로봇 문제와 섞이지 않는다.
- 그다음 입력만 Isaac Sim 카메라로 바꾸면 사람 위치·조명·로봇 움직임을 마음대로 바꿔 가며 시험할 수 있다.

#### Isaac ROS 개발 컨테이너

- Isaac ROS 4.0은 CUDA 13 · TensorRT 10을 쓴다. Isaac Lab(PyTorch) 등과 섞이지 않게 Docker 컨테이너 안에서 쓴다(공식 권장).
- `isaac-ros activate`: 컨테이너를 만들고 그 안의 터미널로 들어간다. 새 터미널에서 또 치면 같은 컨테이너에 붙는다("Attaching to running container").

| 특징 | 뜻 |
| --- | --- |
| 폴더 공유 | 컨테이너의 `/workspaces/isaac_ros-dev` = 호스트의 `~/nvidia_dli/isaac_ros-dev`. 모델·rosbag은 여기에 두면 남는다 |
| `--rm` | 첫 터미널을 닫으면 컨테이너가 지워지고, 안에서 apt로 설치한 패키지도 사라진다 → 들어올 때마다 apt 설치 |
| `--network host` | 호스트와 네트워크를 같이 써서 호스트 Isaac Sim이 낸 ROS 2 토픽이 컨테이너 안에서 그대로 보인다 |
| ROS_DOMAIN_ID | `isaac-ros activate`가 호스트 값을 컨테이너로 넘긴다 |

#### sim time — 어느 시계로 재나

| 입력 | 메시지 시각 (header.stamp) | 노드의 시계 | 지연 계산 |
| --- | --- | --- | --- |
| Isaac Sim | 시뮬레이션 시각 (`/clock`과 같은 시계) | `use_sim_time:=true` → `/clock`을 따름 | 의미 있음 (67 ms) |
| rosbag | 녹화하던 날의 실제 시각 | 지금의 실제 시각 | 녹화 후 지난 시간이 섞여 엉뚱함 (예: 137160335408 ms) |

- Isaac Sim은 실제와 다른 시뮬레이션 시계로 돈다. 함께 도는 노드는 `use_sim_time:=true`로 `/clock`을 따라야 시각이 맞는다.
- rosbag으로 지연을 재려면 `ros2 bag play --clock`으로 녹화 시각을 `/clock`으로 내보내고 노드도 `use_sim_time:=true`로 실행한다.
- 지연 67 ms에는 카메라 렌더링 후 ROS 2 전송 · 컨테이너 전달 · 전처리 · TensorRT 추론 · 후처리가 모두 들어 있다. HIL에서는 네트워크 전송이 더해진다.

### 실습 / 코드

#### 1. Isaac ROS 개발 환경 준비

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** GPU 가속 ROS 2 패키지(Isaac ROS)를 호스트와 섞이지 않게 Docker 컨테이너 안에 깔고, 모델을 이 PC의 GPU에 맞는 TensorRT 엔진으로 바꾼다. '로봇 컴퓨터에 들어갈 소프트웨어 묶음'을 준비하는 단계다.
> - **실제로는:** 실제 Jetson 로봇도 Isaac ROS를 컨테이너로 돌리는 경우가 많다. 컨테이너로 구성해 두면 개발 PC·다른 PC·로봇에서 같은 환경을 재현할 수 있고, 다음 날 HIL에서 그대로 쓴다. (보충)
> - **확인한 것:** `--rm`이라 apt 패키지는 들어올 때마다 다시 깔아야 하고, 모델·엔진은 공유 폴더에 남는다. 엔진은 GPU·TensorRT 버전에 묶여 PC마다 만든다.

```bash
# Docker (마지막 줄: sudo 없이 docker 쓰기, 재부팅 후 적용)
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo usermod -aG docker $USER

# NVIDIA Container Toolkit (컨테이너 안에서 GPU 사용)
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --batch --yes --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg
curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list \
  | sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' \
  | sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
sudo apt-get update
sudo apt-get install -y nvidia-container-toolkit
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker

sudo reboot
docker run --rm --gpus all ubuntu nvidia-smi     # GPU 표가 나오면 통과
```

```bash
# 작업 폴더와 ISAAC_ROS_WS (컨테이너 안에서는 이 줄을 건너뜀)
mkdir -p ~/nvidia_dli/isaac_ros-dev/src
echo '[ -f /.dockerenv ] || export ISAAC_ROS_WS="${HOME}/nvidia_dli/isaac_ros-dev/"' >> ~/.bashrc
source ~/.bashrc

# Isaac ROS CLI (release-4.0 저장소)
k="/usr/share/keyrings/nvidia-isaac-ros.gpg"
curl -fsSL https://isaac.download.nvidia.com/isaac-ros/repos.key | sudo gpg --batch --yes --dearmor -o $k
f="/etc/apt/sources.list.d/nvidia-isaac-ros.list"
s="deb [signed-by=$k] https://isaac.download.nvidia.com/isaac-ros/release-4.0 noble main"
sudo touch $f && (grep -qxF "$s" $f || echo "$s" | sudo tee -a $f)
sudo apt-get update
pip install termcolor --break-system-packages
sudo apt-get install -y isaac-ros-cli
sudo isaac-ros init docker

# 컨테이너 들어가기 (첫 실행 시 이미지 24.2 GB)
isaac-ros activate        # 프롬프트가 admin@...:/workspaces/isaac_ros-dev$ 로 바뀌면 컨테이너 안
```

```bash
# [컨테이너 밖] 실습 파일을 작업 폴더로
cp ~/nvidia_dli/day06/labs/download_unet_assets.sh ~/nvidia_dli/day06/labs/mask_counter.py ~/nvidia_dli/isaac_ros-dev/

# [컨테이너 안] 퀵스타트 자료 (quickstart.bag = 거리를 걷는 사람들, 3.5 MB)
bash download_unet_assets.sh

# [컨테이너 안, 들어올 때마다] 패키지 설치
sudo apt-get update
sudo apt-get install -y ros-jazzy-isaac-ros-unet ros-jazzy-isaac-ros-peoplesemseg-models-install \
  ros-jazzy-isaac-ros-examples ros-jazzy-rqt-image-view

# [컨테이너 안, 처음 한 번] 모델 받기 + TensorRT 엔진 만들기 (약관 y, &&&& PASSED 확인)
ros2 run isaac_ros_peoplesemseg_models_install install_peoplesemsegnet_vanilla.sh --eula
ros2 run isaac_ros_peoplesemseg_models_install install_peoplesemsegnet_shuffleseg.sh --eula
ls isaac_ros_assets/models/peoplesemsegnet/
# deployable_quantized_vanilla_unet_onnx_v2.0  optimized_deployable_shuffleseg_unet_amr_v1.0
```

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
- 멀리 있는 작은 사람·겹쳐 걷는 사람까지 분할되고, 들고 있는 쇼핑백은 대부분 칠해지지 않는다.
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

- 처음엔 두 작업자가 겹쳐 한 덩어리로 보인다. Stage에서 Worker 클릭 → 뷰포트에서 W(이동 도구) → 초록(Y) 화살표를 끌어 약 1.2 m 옆으로 → 마스크가 두 사람으로 나뉘다. Worker는 위치를 4×4 행렬로 가져 Property에 Translate 칸이 없다.
- Play 중에 옮겨도 마스크가 곧바로 따라온다. 사람이 아닌 것(지게차·상자)은 칠해지지 않는다. Stop하면 카메라 토픽이 멈춰 마스크도 멈춘다.
- **이것이 SIL**: 분할 노드·엔진 파일은 그대로이고 입력 토픽만 바뀌었다. 실제 Nova Carter에서도 같은 토픽 이름의 카메라 영상을 받으면 그대로 돈다.

#### 4. 마스크 세기 노드 (mask_[counter.py](http://counter.py/))

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 분할 결과를 '보기 좋은 그림'에서 '로봇이 판단에 쓸 숫자'(사람 비율·지연)로 바꾼다. 그리고 지연을 재려면 시뮬레이션 시간과 실제 시간을 구분해야 한다는 것을 배운다.
> - **실제로는:** 인식 결과는 결국 '사람이 가까우면 감속' 같은 행동 판단으로 이어진다(해 볼 것의 `/speed_hint`). 지연은 안전과 직결돼 실제 로봇 성능 지표로 반드시 잰다. (보충)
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

| 측정 (강사 PC) | 결과 |
| --- | --- |
| Isaac Sim 장면 마스크 | 약 17~20 Hz, 지연 67 ms (시뮬레이션 시간) |
| 같은 노드를 rosbag에 | delay = 137160335408 ms (시계가 섞임) |
| 모델 비교 (같은 rosbag) | 사람 비율 vanilla 22.3 % · shuffleseg 21.0 %, 둘 다 재생 속도(약 7 Hz) 따라감 |
| 두 모델 엔진 빌드 (RTX 5060 Ti) | 1분 36초 (공식 과정 약 5분) |

- 강사 PC 숫자는 화면 캡처와 함께 돌린 값이다. 큰 영상은 `ros2 topic hz` 자체가 따라가지 못해 낮게 나오기도 하므로 각자 PC에서 직접 재 본다.

### 환경 메모

| 항목 | 공식 과정 (Isaac ROS 3.1 · Humble · Isaac Sim 4.2) | 이 과정 (Isaac ROS 4.0 · Jazzy · Isaac Sim 5.1) |
| --- | --- | --- |
| 컨테이너 | isaac_ros_common을 받아 `run_dev.sh` | Isaac ROS CLI `isaac-ros activate` |
| 패키지 | 소스 빌드 | apt로 바로 설치 (`ros-jazzy-isaac-ros-unet` 등) |
| Isaac Sim 실행 | 4.2 경로와 `omni.isaac.ros2_bridge/humble/lib` 직접 지정 | 시스템 Jazzy를 source하고 `isaac-sim.sh` |
| 예제 장면 메뉴 | Isaac Examples > ROS2 > Isaac ROS > Sample Scene | Window > Examples > Robotics Examples 창 |
| 모델 폴더 | deployable_quantized_vanilla_unet_v2.0 | deployable_quantized_vanilla_unet_onnx_v2.0 |

### 문제 해결

| 증상 | 원인 | 해결 |
| --- | --- | --- |
| `cp: cannot create ...`, `udev: unrecognized service` | 컨테이너 시작 시 나오는 메시지 | 무시 (강사 PC도 동일) |
| 다시 들어오니 패키지가 없음 | `--rm`으로 컨테이너가 지워짐 | apt 설치 단계를 다시 (모델은 남아 있음) |
| 다른 PC의 model.plan이 안 됨 | 엔진은 GPU 종류·TensorRT 버전에 묶임 | 각자 PC에서 다시 만듦 |
| 노드 이름이 둘씩 보임 | 강제로 끈 뒤 `component_container_mt`가 남음 | `ps -ef \| grep component_container`로 찾아 kill, 또는 컨테이너 터미널을 모두 닫고 새로 |
| mask_counter 지연이 엉뚱함 | rosbag 시각(녹화한 날)과 노드 시계(지금)가 다름 | `ros2 bag play --clock`  • `use_sim_time:=true` |
| Isaac Sim용 launch에서 overlay 영상이 안 나옴 | overlay는 isaac_ros_examples launch에서만 나옴 | 마스크와 입력을 따로 봄 |
| Worker에 Translate 칸이 없음 | 위치를 4×4 행렬로 가진 캐릭터 | 뷰포트에서 이동 도구(W)로 끌기 |

### 내 메모 (RemNote)

[RemNote 12월 1일 데일리 문서](https://www.remnote.com/w/6ad729eabbafaa9b9157b9c2/December-1st-2026-CMbSiuhs6tJ2SvnGk)에 적어 둔 메모를 옮기고, 틀린 부분은 고쳤다(아래 '고친 내용' 참고).

**영상 분할 · 모델**

- image segmentation : 픽셀 하나하나에 레이블을 부여한다
- TensorRT : 모델을 실행할 그 PC의 GPU에 맞게 최적화한 추론 엔진(model.plan)으로 바꿈
- ONNX(Open Neural Network Exchange) : 서로 다른 머신러닝 프레임워크와 개발환경 간에 교환 및 호환이 가능하도록 만든 개방형 표준 형식
- rosbag : ROS 2 토픽을 녹화해 두었다가 재생하면 그때의 상황을 그대로 재현할 수 있음 (실제 로봇·카메라 데이터도 녹화 가능. 오늘 quickstart.bag은 거리를 걷는 사람을 찍은 실제 영상) ⇒ 알고리즘 A, 알고리즘 B를 비교할 때 동일한 데이터를 이용해 성능을 비교해야 하므로 이런 상황일 때 주로 사용한다.

**Docker · 도구**

- Docker : 개발환경 분리 가능. 호스트의 커널은 같이 쓰고, 그 위의 라이브러리·패키지(사용자 공간)를 따로 둔다 (예: 호스트는 Ubuntu 24.04인데 컨테이너 안은 다른 배포판 패키지도 가능)
- 분리된 독립의 공간 : 컨테이너
- 이미 구축된 개발환경의 이미지를 가져와 내 Docker에 바로 이식 가능하다 (오늘 Isaac ROS 이미지 24.2 GB)
- 로컬 환경의 일부 workspace를 Docker 컨테이너에 공유할 수 있다 (볼륨 마운트: `~/nvidia_dli/isaac_ros-dev` = 컨테이너의 `/workspaces/isaac_ros-dev`, 한쪽에서 바꾸면 다른 쪽에도 바로 보임)
- 여러 터미널에서 `isaac-ros activate`로 같은 컨테이너에 붙었을 때, 첫 번째 터미널(컨테이너를 만든 쪽)을 종료하면 컨테이너가 지워져(`--rm`) 나머지 터미널도 끊긴다.
- Qt : GUI(화면 창·버튼) 프레임워크
- rqt : Qt로 만든 ROS용 GUI 도구 모음 (rqt_image_view, rqt_graph 등)

**고친 내용**

| 원래 메모 | 고친 것 | 이유 |
| --- | --- | --- |
| qt : 데이터 가시화 라이브러리 | GUI 프레임워크 | Qt는 창·버튼 같은 화면을 만드는 도구. 데이터를 보여 주는 건 그 위에 만든 rqt |
| rosbag : 시뮬레이션 당시 얻은 데이터 | ROS 2 토픽을 녹화 | 시뮬레이션뿐 아니라 실제 로봇 데이터도 녹화. 오늘 쓴 bag도 실제 거리 영상 |
| Docker : OS레벨에서도 가능 | 커널은 공유, 사용자 공간을 분리 | 컨테이너는 가상 머신과 달리 OS 커널을 따로 두지 않음 |
| TensorRT : 개발환경의 GPU | 실행할 PC의 GPU | 엔진은 그 GPU·TensorRT 버전에 묶여 다른 PC에서 못 씀 |
| 미러링, 첫 docker 종료 | 볼륨 마운트, `--rm` 설명 보충 | 틀린 건 아니지만 정확한 용어와 이유를 덧붙임 |

### 복습 질문

> [!question]- Q1. 분류·검출·분할의 차이는? PeopleSemSegNet은 어느 것인가?
> 분류는 사진 한 장에 이름 하나, 검출은 물체마다 네모 상자, 분할은 픽셀마다 이름. PeopleSemSegNet은 픽셀마다 사람(1)/배경(0)을 정하는 의미 분할 모델이다.

> [!question]- Q2. 다른 PC에서 만든 model.plan을 복사해 쓰면 안 되는 이유는?
> TensorRT 엔진은 만든 PC의 GPU 종류와 TensorRT 버전에 묶인다. 각자 ONNX에서 다시 만든다.

> [!question]- Q3. Isaac Sim으로 바로 가지 않고 rosbag으로 먼저 시험하는 이유는?
> 같은 입력으로 몇 번이고 소프트웨어만 검증할 수 있어 시뮬레이션·실제 로봇 문제와 섞이지 않는다. 그다음 입력만 Isaac Sim 카메라로 바꾼다.

> [!question]- Q4. 컨테이너를 다시 들어왔을 때 다시 해야 하는 것과 안 해도 되는 것은?
> `--rm`으로 컨테이너가 지워지므로 apt로 설치한 패키지는 다시 설치한다. 모델·엔진·rosbag은 호스트와 공유하는 `isaac_ros-dev` 폴더에 있어 남는다.

> [!question]- Q5. 컨테이너 안에서 호스트 Isaac Sim의 ROS 2 토픽이 보이는 이유는?
> 컨테이너가 `--network host`로 호스트 네트워크를 같이 쓰고, `isaac-ros activate`가 호스트의 ROS_DOMAIN_ID를 넘겨주기 때문이다.

> [!question]- Q6. 같은 mask_[counter.py](http://counter.py/)가 Isaac Sim에서는 67 ms, rosbag에서는 엉뚱한 지연을 내는 이유는?
> Isaac Sim 메시지는 시뮬레이션 시각이고 노드도 `use_sim_time`으로 `/clock`을 따라 같은 시계다. rosbag 메시지는 녹화한 날의 시각이라 지금 시각과 빼면 녹화 후 지난 시간이 섞인다. `ros2 bag play --clock` + `use_sim_time:=true`로 맞춘다.

> [!question]- Q7. 오늘 실습에서 "이것이 SIL"이라고 한 부분은?
> 분할 노드·엔진은 그대로 두고 입력 토픽만 rosbag에서 Isaac Sim 카메라로 바꿨다. 사람 수·위치·조명을 마음대로 바꿔 시험할 수 있고, 실제 로봇에서도 같은 토픽이면 그대로 돈다.

### 다음에 할 것

- [ ] 해 볼 것: mask_[counter.py](http://counter.py/)가 person 5 % 초과면 "SLOW", 아니면 "GO"를 `/speed_hint`(std_msgs/String)로 발행하도록 고치고, Worker를 로봇 앞으로 옮겨 확인
- [ ] 해 볼 것: shuffleseg 엔진으로 바꿔 rosbag 실습 다시 (`input_binding_names:=['input_2'] use_planar_input:=False`), Isaac Sim 장면에서도 마스크 경계 비교
- [ ] 해 볼 것: `ros2 bag play --clock` + `use_sim_time:=true`로 rosbag 지연 재 보기
- [ ] 다음 날 준비 (HIL): 2인 1조, PC 두 대를 같은 유선 LAN에, 두 PC의 ROS_DOMAIN_ID를 같은 번호로. 로봇 컴퓨터 역할 PC는 오늘 컨테이너·모델 그대로(apt 설치만 다시)

### 이날 배운 것의 의미

- **처음으로 '로봇의 인지'를 다룬 날:** 1주차가 로봇 몸과 센서였다면, 오늘은 센서 데이터에서 의미(사람이 어디 있나)를 뽑는 인지 단계를 실제 AI 모델로 돌렸다. 자율화 5단계 중 두 번째 칸이 채워졌다.
- **SIL의 정석적인 순서:** 녹화 데이터로 소프트웨어만 먼저 검증 → 입력만 시뮬레이터로 바꿔 다양한 상황 시험. '한 번에 하나만 바꾼다'는 원칙이 디버깅과 검증의 기본이라는 것을 실습 흐름 자체로 익혔다.
- **GPU 가속 파이프라인의 구조:** NITROS(GPU 메모리로 전달) + TensorRT(GPU 맞춤 엔진)가 실시간 인지를 가능하게 한다. 다음 날 HIL에서 'CPU를 줄여도 속도가 그대로'인 이유가 바로 이 구조다.
- **시간의 함정:** 시뮬레이션 시간과 녹화 시간을 구분하지 않으면 성능 수치가 엉터리가 된다. 이후 Nav2·Isaac Lab·실제 로봇 어디서든 `use_sim_time`은 반복해서 나오는 주제다. (보충)
