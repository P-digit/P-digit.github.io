---
title: "1주차 · 4일차 · URDF로 Carter 가져오기·센서 달기·Nova Carter"
date: 2026-11-26
description: "carter.urdf를 읽고 URDF Importer로 가져와 차동 제어기·속도 제한으로 조종하고, chassis_link에 카메라·2D 라이다를 단 뒤 센서가 이미 달린 Nova Carter와 비교했다."
tags:
  - "OmniGraph"
  - "센서"
  - "OpenUSD"
  - "Isaac-Sim"
notion_id: 43747b7c-c0d4-81dc-ab3d-f9e8fa9367c6
---

> 4일차 · Ingesting Robot Assets and Simulating Your Robot in Isaac Sim (S-OV-29)

지금까지 손으로 하던 로봇 만들기를 URDF로 대신했다. carter.urdf의 링크·관절 구조를 읽고 URDF Importer로 가져오자, 2·3일차에 손으로 한 강체·충돌체·관절·드라이브·Articulation Root가 자동으로 들어갔다. 바닥에 내려놓고 관절을 확인한 뒤 차동 제어기를 달고, 너무 빠른 속도를 0.5로 제한했다. URDF에는 없는 카메라·2D 라이다를 chassis_link에 직접 달고, 마지막으로 모든 게 이미 들어 있는 Nova Carter 에셋과 비교했다.

### 학습 목표

공식 과정 S-OV-29 (Getting Started With Isaac Sim → Ingesting Robot Assets)

- URDF 구조(링크·관절)를 읽는다
- URDF Importer로 로봇을 가져와 시뮬레이션한다
- 차동 제어기와 키보드로 조종한다
- 과속 같은 물리 문제를 찾아 고친다
- 센서와 장애물이 있는 환경을 만든다

이어지는 내용: 1주차 · 3일차 · 로봇 조종·센서 달기·ROS 2로 데이터 보내기

### 핵심 개념

#### URDF (Unified Robot Description Format)

- 로봇의 몸 구조를 적은 XML 파일. ROS에서 표준으로 쓰는 로봇 설계도.
- 들어 있는 것: 링크(단단한 부품), 관절(링크를 잇는 방식), 모양(visual·collision), 질량·관성.
- 보통 없는 것: 센서, 재질의 물리 성질, 제어기 → Isaac Sim에서 더한다.
- `<link>` 안: `<visual>` = 보이는 모양(메시, 자세히), `<collision>` = 부딪히는 모양(단순히, 예: 반지름 0.24 m 원기둥), `<inertial>` = 질량·관성. 부딪히는 모양을 단순하게 해야 시뮬레이션이 빨라진다.
- `<joint>`는 링크 안이 아니라 `<robot>` 바로 아래에 나란히 있고, 부모·자식은 `<parent>`·`<child>`로 정한다.

```xml
<joint name="left_wheel" type="continuous">   <!-- 끝없이 도는 회전 관절 -->
  <parent link="chassis_link"/>
  <child link="left_wheel_link"/>
  <origin xyz="0 0.31420517 0"/>               <!-- 몸체 중심에서 왼쪽 0.314 m -->
  <axis xyz="0 1 0"/>                           <!-- Y축 회전 -->
</joint>
```

![](../attachments/notion/43747b7cc0d4812c8263e34e72ea7cb0.png)

그림 — URDF 태그가 Isaac Sim(USD)에서 되는 것

> **읽는 법:** 왼쪽 보라색이 URDF 태그, 가운데 파랑이 가져온 뒤 Isaac Sim에 생기는 것, 오른쪽 점선 칸이 2·3일차에 같은 일을 손으로 했던 방법이다.
> **알 수 있는 것:** 오른쪽 칸을 모두 Importer가 대신한다. 그래도 맨 아래 노란 칸(센서·재질·제어기)은 여전히 사람이 더해야 한다.

#### carter.urdf의 링크·관절 나무

| 관절 | 종류 | 축 | 부모 → 자식 | 역할 | Importer Target |
| --- | --- | --- | --- | --- | --- |
| left_wheel · right_wheel | 회전(continuous) | Y | chassis_link → 바퀴 링크 | 구동 바퀴 | Velocity (Damping 약 308) |
| rear_pivot | 회전 | Z | chassis_link → rear_pivot_link | 캐스터 방향 바꾸기 | None (Damping 0) |
| rear_axle | 회전 | Y | rear_pivot_link → rear_wheel_link | 캐스터 구르기 | None (Damping 0) |
| com_joint · imu_joint | 고정 | — | chassis_link → com_offset · imu | 고정 링크 | — |

![](../attachments/notion/43747b7cc0d4816eb3e7dfa53247a823.png)

그림 — carter.urdf의 링크·관절 나무

> **읽는 법:** 맨 위 chassis_link가 뿌리이고, 색 있는 칸이 관절, 그 아래 파란 칸이 자식 링크다. 빨강 = 구동 바퀴, 주황 = 캐스터, 회색 = 고정 관절. 가운데 줄만 rear_axle → rear_wheel_link로 한 단 더 내려간다.
> **알 수 있는 것:** 링크 7개 · 관절 6개. Y축 관절은 구르고, Z축 관절은 방향을 바꾼다. 그래서 캐스터 하나가 관절 두 개로 되어 있다.

- 루트 링크는 chassis_link. 캐스터 = 쇼핑 카트 바퀴처럼 모터 없이 로봇이 움직이는 방향으로 저절로 도는 수동 관절.
- 차동 제어기 값: 바퀴 반지름 0.24 m(`<cylinder radius="0.240">`, Play 후 몸체 높이 z = 0.24와도 같음), 바퀴 간격 0.314 × 2 = 0.628 m(공식 과정 값 0.62 사용).

#### URDF Importer 옵션

| 옵션 | 이동로봇 (오늘) | 로봇팔 (다음) |
| --- | --- | --- |
| Links | Moveable Base (바닥에 고정 안 함) | Static Base |
| 구동 관절 Target | Velocity | Position |
| 수동 관절 Target | None | — |
| Joint Configuration | Natural Frequency (기본값) |   |

![](../attachments/notion/43747b7cc0d4816880e4fe66f655263f.png)

그림 — 관절 Target 세 가지

> **읽는 법:** 세 카드가 Target 종류다. 카드 아래쪽에 그 종류가 만드는 드라이브 값(Stiffness·Damping)이, 그 밑 알약에 Carter에서 어느 관절에 쓰는지가 있다. 맨 위 식이 드라이브가 내는 힘이다.
> **알 수 있는 것:** Target 종류가 곧 Stiffness·Damping을 정한다. Velocity는 Stiffness가 0이라 위치를 잡지 않고 속도만 따라가고, None은 둘 다 0이라 밀리는 대로 자유롭게 돈다.

- Import하면 URDF 옆에 `carter/carter.usd`와 `configuration/` 폴더(base · physics · robot · sensor 네 층)가 생기고, 장면의 `/World/carter`는 로봇을 복사하지 않고 그 파일을 참조한다.
- Stage에는 링크마다 Xform(chassis_link, left_wheel_link …)과 joints 폴더(관절 6개)가 생긴다. Articulation Root는 chassis_link에 붙는다.

#### 과속 문제와 속도 제한

- 키보드 W 하나 = 선속도 5 m/s → 바퀴 5 ÷ 0.24 = 20.8 rad/s. 이 로봇에게 너무 빨라 3초에 3.3 m를 휘청이며 가다 방향이 157°·176° 틀어졌다.
- DifferentialController 노드의 maxLinearSpeed = 0.5, maxAngularSpeed = 0.5로 제한하자 3초에 1.43 m(약 0.48 m/s) 똑바로 갔다.
- 공식 확인 방법: 주행 중 chassis_link의 Rigid Body 속도가 0.5 m/s를 넘지 않는지 본다.

![](../attachments/notion/43747b7cc0d48182bbc6fe2fc9ecff9b.png)

그림 — 속도 제한 전후 비교

> **읽는 법:** 왼쪽은 W를 3초 눌렀을 때 간 거리, 오른쪽은 직진 명령인데도 방향이 틀어진 정도다. 빨강이 제한 없음, 초록이 0.5 m/s 제한.
> **알 수 있는 것:** 제한 없이는 멀리 가지만 방향을 거의 반대로 잃었다. 시뮬레이션이 이상하게 움직이면 먼저 '물리적으로 말이 되는 입력인가'를 본다.

#### 센서는 링크 아래에

- URDF에는 센서가 없으므로 Isaac Sim에서 붙인다. 3일차처럼 Xform + Fixed Joint를 따로 만들지 않고 **몸체 링크 chassis_link의 자식으로 바로** 넣어야 함께 움직인다.
- 카메라 = 무엇이 있는지, 라이다 = 얼마나 먼지.
- PhysX 라이다: 회색 선 = 아무것도 안 맞음, 빨간 선 = 물체에 맞음. 충돌체가 없는 장애물은 통과한다.

#### Nova Carter (준비된 로봇)

- 센서·재질·물리 값이 이미 들어 있는 에셋. 실제 로봇 플랫폼(Jetson AGX Orin 기반 자율이동로봇)을 옮긴 참조 로봇이고, Isaac ROS·Nav2 예제가 이 로봇을 쓴다.
- 라이다는 PhysX가 아닌 **RTX 라이다(OmniLidar)**: 빛을 렌더링해서 재므로 물리 충돌체가 없는 물체도 본다.

| 위치 (chassis_link/sensors/) | 종류 | 개수 |
| --- | --- | --- |
| front_hawk · left_hawk · right_hawk · back_hawk | 스테레오 카메라(좌·우) + IMU | 4쌍 |
| front_owl · left_owl · right_owl · back_owl | 어안 카메라 | 4 |
| front_RPLidar · rear_RPLidar | 2D 라이다 (RTX) | 2 |
| XT_32 | 3D 라이다 (RTX) | 1 |
| chassis_imu | IMU | 1 |

![](../attachments/notion/43747b7cc0d4811a882bfb2b8420f9ef.png)

그림 — Carter와 Nova Carter 비교

> **읽는 법:** 왼쪽이 오늘 URDF로 가져온 Carter, 오른쪽이 Isaac Sim에 준비된 Nova Carter다. 구동·센서·물리 값·쓰임을 같은 줄에 놓았다.
> **알 수 있는 것:** Carter는 '가져오기 연습용 뼈대', Nova Carter는 '실제 로봇을 옮긴 기준 로봇'이다. 이후 Isaac ROS·Nav2·SIL·HIL 실습이 Nova Carter를 쓰는 이유다.

### 실습 / 코드

#### 1. URDF Importer로 가져오기

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 2·3일차에 손으로 만든 강체·충돌체·관절·드라이브·Articulation Root를 로봇 설계도(URDF) 하나로 한 번에 만든다. 이동로봇에 맞는 옵션(Moveable Base, 구동 Velocity / 수동 None)을 고르는 것이 핵심이다.
> - **실제로는:** 로봇 회사는 보통 URDF를 함께 제공한다. 그래서 새 로봇을 시뮬레이터에 올리는 첫 작업이 거의 항상 'URDF 가져오기 → 관절·드라이브 점검'이다. (보충)
> - **확인한 것:** URDF 링크는 Stage의 Xform으로, 관절은 joints 폴더로, 루트 링크에 Articulation Root가 붙는다. 손으로 하던 일과 1:1로 대응한다.

```bash
source /opt/ros/jazzy/setup.bash
~/nvidia_dli/isaacsim/isaac-sim.sh
```

1. File > New (Don't Save) → File > Import → 경로 칸에 `~/nvidia_dli/carter/urdf/` → carter.urdf 클릭.
1. Links: Moveable Base, Joint Configuration: Natural Frequency, 관절 Target: left_wheel·right_wheel = Velocity, rear_axle·rear_pivot = None.
1. Import → 저장 위치 확인 창 Yes.

#### 2. 바닥·관절·주행 시험

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 제어기를 달기 전에 가져온 로봇이 바닥에 제대로 서고, 관절이 설계대로 도는지 하나씩 확인한다.
> - **실제로는:** URDF의 축 방향·부모·자식이 틀려 있는 경우가 적지 않다. 관절을 하나씩 직접 돌려 보는 스모크 테스트가 나중의 디버깅 시간을 크게 줄인다. (보충)
> - **확인한 것:** 몸체 높이 z = 0.24(바퀴 반지름), 직진 거리도 계산과 비슷하고, 한쪽 바퀴를 멈추면 캐스터가 저절로 돌며 따라온다.

1. Create > Environments > Flat Grid (바닥 + 조명), Stage의 Environment 눈 아이콘 끄기.
1. carter Translate Z = 0.3 → Play 2초: 몸체 높이 z = 0.24 m로 바닥에 섬.
1. joints에서 left_wheel·rear_pivot 등을 클릭해 Axis·Damping·Body 0/1 확인.
1. left_wheel + Ctrl + right_wheel 선택 → Drive > Angular의 Target Velocity = 20 → Play 4초.
1. Play 중 left_wheel만 Target Velocity = 0 → 왼쪽으로 돌고 캐스터가 저절로 방향을 바꿈. 끝나면 두 값 0으로.

#### 3. 차동 제어기와 속도 제한

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 같은 제어기라도 로봇 크기에 맞는 값(바퀴 반지름·간격)과 속도 한계를 줘야 한다. 과속으로 휘청이는 문제를 직접 보고 고친다.
> - **실제로는:** 실제 로봇도 모터·안전 규정에 맞춘 최대 속도·가속도 제한이 기본이다. Nav2에도 같은 성격의 velocity smoother가 있다. (보충)
> - **확인한 것:** 제한 없이는 3초에 3.3 m를 휘청이며 방향이 크게 틀어지고, 0.5로 제한하자 1.43 m를 똑바로 갔다. 시뮬레이션이 이상할 때 물리적으로 말이 되는 입력인지 먼저 본다.

Tools > Robotics > OmniGraph Controllers > Differential Controller:

| 칸 | 값 |
| --- | --- |
| Robot Prim | /World/carter |
| wheel radius | 0.24 |
| distance between wheels | 0.62 |
| Right Joint Name | **left_wheel** (5.1: 서로 바꿔 넣음) |
| Left Joint Name | **right_wheel** |
| Use Keyboard Control (WASD) | 체크 |

- 만들어지는 그래프는 3일차와 같은 구성(키보드 노드 → 속도 계산 → DifferentialController → Articulation Controller)이고 로봇만 바뀌었다.
- 그다음 Stage의 Graphs > differential_controller > DifferentialController를 골라 maxLinearSpeed = 0.5, maxAngularSpeed = 0.5 → Ctrl+S.

#### 4. 카메라·라이다·장애물

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** URDF에는 없는 센서를 가져온 로봇에 더한다. 링크(chassis_link)의 자식으로 넣어야 함께 움직인다는 것을 배운다.
> - **실제로는:** 여러 회사 센서를 조합해 로봇을 만들 때도 '어느 링크에, 어느 위치·방향으로'를 정해야 TF가 맞고 데이터를 합칠 수 있다. (보충)
> - **확인한 것:** 카메라는 '무엇이', 라이다는 '얼마나 멀리'를 알려 주고, PhysX 라이다는 충돌체 없는 물체를 못 본다.

1. chassis_link 우클릭 > Create > Camera → 이름 RGB_Sensor, Translate (0.1, 0, 0.33), Orient (90, −90, 0)(2·3일차와 같은 값, 앞 +X를 봄).
1. Stage 빈 곳 클릭 후 장애물: Cube (2, 0.6, 0.5), Cylinder (2.5, −1, 0.5), Cone (−1.5, 1.5, 0.5), Cube (0.5, −2.2, 0.5).
1. Perspective > Cameras > RGB_Sensor / Window > Viewports > Viewport 2로 두 화면. 로봇 앞의 상자·원기둥이 크게 보이고, 링크의 자식이라 로봇이 움직이면 시점도 따라간다.
1. chassis_link 선택 → Create > Sensors > PhysX Lidar > Rotating → Translate (−0.05, 0, 0.42)(위 원기둥 자리) → Raw USD Properties에서 drawLines 체크.
1. 장애물 4개에 Rigid Body with Colliders Preset → Play, WASD로 몰며 Viewport 2와 라이다 선 확인 → Ctrl+S. 충돌체를 준 뒤에야 장애물에 맞은 선이 빨강으로 바뀐다.

#### 5. Nova Carter

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 오늘 손으로 더한 것(센서·재질·물리 값)이 모두 들어 있는 '완성형' 에셋과 비교해, 실제 제품 수준 로봇 모델이 어떤 모습인지 본다.
> - **실제로는:** Nova Carter는 실제 하드웨어를 옮긴 참조 로봇이라 Isaac ROS·Nav2 예제가 이 로봇을 기준으로 한다. 이후 SIL·HIL 실습도 이 로봇으로 한다.
> - **확인한 것:** 스테레오 4쌍·어안 4·2D 라이다 2·3D 라이다 1·IMU가 달려 있고, 라이다는 충돌체 없이도 보는 RTX 방식이다.

File > New → Flat Grid → Environment 눈 끄기 → Create > Robots > Nova Carter with Sensors (처음엔 에셋 다운로드로 몇 분).

#### 측정 결과

| 실험 | 결과 | 계산 / 해석 |
| --- | --- | --- |
| 양쪽 바퀴 20 °/s, 4초 | 0.36 m 전진 | 0.349 rad/s × 0.24 m × 4 s = 0.335 m (캡처 중에도 시뮬이 돌아 조금 더 재짐) |
| 왼쪽 바퀴만 0, 4초 | 왼쪽 26.7° | 캐스터가 저절로 방향을 바꿈 |
| ω = +0.5 rad/s, 3초 | 칸 이름대로 −89.2° / 바꿔 넣음 +88.3° | 5.1 관절 칸 문제 (3일차와 같음) |
| W 3초, 제한 없음 | 3.3 m, 방향 157°·176° 틀어짐 | 5 m/s는 과속 |
| W 3초, maxLinearSpeed 0.5 | 1.43 m 직진 (약 0.48 m/s) | 제한 후 안정 |

### 환경 메모

| 단계 | 공식 본문 | 5.1 |
| --- | --- | --- |
| 차동 제어기 관절 칸 | Right = right_wheel, Left = left_wheel | 서로 바꿔 넣기 |
| 속도 제한 | 0.5 (4.2) · 0.2 (4.5)로 엇갈림 | 0.5로 통일 |
| Articulation Root | 4.2: carter Xform으로 옮기기 | chassis_link에 그대로 두어도 동작 (제어기가 Robot Prim 아래에서 찾음) |

### 이날 배운 것의 의미

- **손으로 만들던 로봇에서 '설계도로 가져오는' 로봇으로:** URDF 하나가 지금까지의 수작업을 대신한다는 것을 확인했다. 앞으로 어떤 로봇이든 시뮬레이터에 올리는 표준 경로다.
- **가져온 뒤에도 사람이 할 일이 남는다:** URDF에는 센서·제어기·속도 한계가 없다. 점검(관절·바닥) → 제어기 → 제한 → 센서 순서로 더해 가는 것이 로봇 에셋을 '쓸 수 있게' 만드는 과정이다.
- **완성형 로봇의 기준점:** Nova Carter를 보며 실제 로봇에는 여러 종류의 센서가 여러 개 달린다는 것(센서 융합)과, 라이다에도 PhysX·RTX처럼 시뮬레이션 방식이 다르다는 것을 알았다. 이후 실습의 기준 로봇이다.
- **로봇팔로 가는 다리:** 이동로봇(오늘)과 로봇팔(다음)은 Importer 옵션만 다르고 흐름은 같다. 로봇 종류가 바뀌어도 같은 절차를 쓴다는 것이 오늘의 핵심이다.

---

이 글은 NVIDIA DLI · PinkLAB 수업에서 배운 내용을 내 말로 정리한 학습 기록이다. 그림은 모두 직접 그린 개념도이고, 수치는 수업에서 실행한 결과를 옮겨 적었다.
