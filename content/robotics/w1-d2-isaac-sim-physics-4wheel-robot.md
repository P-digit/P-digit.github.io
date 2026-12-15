---
title: "1주차 · 2일차 · Isaac Sim 화면·물리 기초와 4륜 로봇 만들기"
date: 2026-11-24
description: "Isaac Sim 5.1 화면과 물리(Physics Scene·Rigid Body·Collider·Ground Plane)를 익히고, 기본 도형으로 몸체·바퀴 4개·Revolute Joint·Angular Drive를 달아 직진·회전하는 로봇을 만들었다."
tags:
  - "OpenUSD"
  - "Isaac-Sim"
notion_id: 43747b7c-c0d4-8199-9443-e4e2d30f0b94
---

> 2일차 · Getting Started: Simulating Your First Robot in Isaac Sim (S-OV-27)

Isaac Sim 5.1을 켜고 화면 구성과 뷰포트 조작을 익힌 뒤, 큐브 떨어뜨리기로 물리가 동작하는 데 필요한 것(Physics Scene, Rigid Body + Collider, Ground Plane)을 하나씩 확인했다. 이어서 큐브 몸체와 원기둥 바퀴 4개를 SimpleRobot Xform으로 묶고, Revolute Joint로 연결한 다음 뒷바퀴에 Angular Drive를 달아 로봇을 직진·회전시켰다. 실제 이동 거리를 계산값과 비교해 1일차 기구학과 연결했다.

### 학습 목표

공식 과정 S-OV-27 (Getting Started With Isaac Sim → Building Your First Robot in Isaac Sim)

- Isaac Sim 화면을 익힌다
- 기본 도형으로 로봇(몸체·바퀴·관절)을 만든다
- 물리를 설정한다
- OmniGraph로 조종한다
- RGB 카메라와 2D 라이다를 단다
- 센서 데이터를 ROS 2로 보내 RViz에서 본다

오늘은 앞의 세 가지(화면, 로봇 만들기, 물리)를 다뤘고, 나머지(조종·센서·ROS 2)는 3일차에 이어진다. 같은 simple_robot.usd 파일을 단계마다 저장하며 키운다.

이어지는 내용: 1주차 · 1일차 · 자율로봇 개요와 실습 환경 구축

### 핵심 개념

#### Isaac Sim 화면과 OpenUSD 용어

| 영역 | 하는 일 |
| --- | --- |
| 위 메뉴 | File · Edit · Create(도형·물리·센서 추가) · Window · Tools |
| 가운데 Viewport | 3D 장면. 왼쪽 아래 축: 빨강 X · 초록 Y · 파랑 Z(위) |
| 왼쪽 도구 막대 | 선택·이동·회전·크기, 그 아래 ▶ Play / ■ Stop |
| 오른쪽 위 Stage | 장면의 모든 물체(Prim) 계층. 새 장면에는 World와 Environment(defaultLight) |
| 오른쪽 아래 Property | 선택한 Prim의 값(Transform·물리·재질) |
| 아래 Content | 에셋 브라우저(제공 로봇·환경) |

- 앞으로의 모든 실습은 'Stage에서 고르고 Property에서 바꾼다'의 반복이다.
- Isaac Sim의 장면은 OpenUSD 파일이다. **Stage** = 장면 전체, **Prim** = 장면 안의 물체 하나, **Xform** = 위치·회전·크기만 가진 빈 Prim(묶음용).
- 단위는 미터(m), 위쪽은 Z.
- 값은 항상 ■ Stop 상태에서 바꾼다. Stop을 누르면 Play 전 상태로 돌아간다.

| 뷰포트 동작 | 방법 |
| --- | --- |
| 앞뒤·좌우 / 위아래 이동 | 오른쪽 버튼 누른 채 W·A·S·D / Q·E |
| 둘러보기 | 오른쪽 버튼 누른 채 끌기 |
| 확대·축소 | 마우스 휠 (또는 Alt + 오른쪽 버튼 끌기) |
| 평행 이동 | 가운데 버튼 누른 채 끌기 |
| 선택한 물체로 | F |

#### 물리가 동작하려면 필요한 것

큐브 하나를 두고 단계별로 확인했다.

| 상태 | Play 결과 | 이유 |
| --- | --- | --- |
| Cube만 있음 | 아무 일도 없음 | 보이는 모양(visual mesh)일 뿐 |
|   • Physics Scene | 그대로 | 중력(기본 지구 중력, −Z)은 생겼지만 큐브가 아직 물리 물체가 아님 |
|   • Rigid Body with Colliders Preset | 끝없이 떨어짐 | 바닥이 없음. 1초에 z = −5.3 m (½ · 9.81 · 1² ≈ 4.9 m + α) |
|   • Ground Plane, Cube z = 1 | 바닥 위에 멈춤 | 충돌면(CollisionPlane)은 보이는 판(25 m)보다 무한히 넓다 |

![](../attachments/notion/43747b7cc0d48153a841c172c8c83efd.png)

그림 — 물체가 물리적으로 움직이려면 필요한 다섯 가지

> **읽는 법:** 왼쪽부터 하나씩 더해 가는 순서다. Mesh는 화면에 그리기만 하고, Physics Scene이 중력을 만들고, Rigid Body가 질량을 줘서 중력을 받게 하고, Collider가 부딪히게 하고, Ground Plane이 바닥이 된다.
> **알 수 있는 것:** 나중에 '물체가 안 떨어진다 / 바닥을 뚫고 떨어진다'가 생기면 이 줄에서 빠진 칸을 찾으면 된다.

- **Rigid Body** = 질량이 있어 힘과 중력을 받는 물체. **Collider** = 충돌 모양. 눈 아이콘 > Show By Type > Physics > Colliders > Selected로 충돌 모양을 초록 선으로 볼 수 있다.
- Colliders Preset만 주면 떨어지지 않지만 다른 물체가 부딪히는 "고정된 벽"이 된다.

#### 계층(부모-자식)과 회전 관절

- 부모를 옮기면 자식이 함께 움직인다. 로봇 전체를 SimpleRobot Xform 하나로 묶고, 자식(Cube)의 Translate는 (0, 0, 0) 그대로 둔다.
- 몸체와 바퀴를 Rigid Body로만 두면 Play 때 바퀴가 몸체에서 떨어져 따로 놓인다 → **Revolute Joint**로 연결해야 한다. Xform으로 묶는 것은 '같이 옮기기'일 뿐 물리적 연결이 아니다.
- 관절은 선택 순서가 중요하다: 먼저 고른 것이 Body 0(Cube), Ctrl로 추가한 것이 Body 1(바퀴).
- 만든 직후 기본값(Axis X, Local Rotation 0 = (90, 0, 0))은 틀린 값이다. 바퀴 축은 로봇의 왼쪽 방향(Y)이므로 Axis Y, Local Rotation 0 (0, 0, 0), Local Rotation 1 (−90, 0, 0)으로 고친다. 바퀴를 X로 90° 눕혔으니 Local Rotation 1로 되돌려, 두 몸체의 관절 좌표계가 같은 방향을 가리켜야 바퀴가 똑바로 돈다.
- Local Position 0 = (0.25, 0.75, 0)처럼 몸체 기준 좌표로 표시된다. 몸체가 X로 2배 늘어나 있어 실제로는 0.5 m 앞이다.

![](../attachments/notion/43747b7cc0d4811da45aeb3c86907a92.png)

그림 — SimpleRobot을 위에서 본 모습

> **읽는 법:** 파란 사각형이 몸체(2 × 1 m), 작은 사각형 넷이 바퀴다. 빨간 화살표가 앞(X), 초록 화살표가 왼쪽(Y). 주황 바퀴 둘(뒤쪽)에만 구동을 단다. 오른쪽 메모는 관절을 만들 때 틀리기 쉬운 점이다.
> **알 수 있는 것:** 바퀴는 X 방향으로 구르므로 관절 축은 Y다. 바퀴 좌표 (±0.5, ±0.75)는 몸체 안쪽 앞뒤, 몸체 바로 바깥 좌우다.

#### 구동: Angular Drive

- 뒷바퀴 관절에 Angular Drive를 달고 Damping을 크게(10000) 주면 "목표 속도를 강하게 따라가는" 속도 제어가 된다(1일차 PID의 D와 같은 생각).
- Stiffness 0 + Damping만 크게 = 위치는 잡지 않고 속도만 따라가는 '속도 드라이브'.
- Target Velocity의 단위는 °/s다. 50 °/s = 0.873 rad/s.
- 양쪽 +50이면 직진, 왼쪽 +50 · 오른쪽 −50이면 오른쪽(시계 방향)으로 돈다.
- 앞바퀴는 구동이 없어 옆으로 미끄러져야 돌 수 있으므로(4륜 스키드 조향) 생각보다 적게 돈다.

![](../attachments/notion/43747b7cc0d4819882d5f7c069065d31.png)

그림 — Angular Drive를 속도 드라이브로 쓰기

> **읽는 법:** 왼쪽 상자가 관절 드라이브가 힘을 만드는 식이고, 가운데·오른쪽 상자가 오늘 넣은 두 값이다.
> **알 수 있는 것:** 강성을 0으로 두면 식의 앞쪽(각도 항)이 사라지고 속도 항만 남는다. 그래서 감쇠가 '목표 속도로 끌고 가는 세기'가 되고, Target Velocity만 바꾸면 바퀴 속도가 바뀐다.

### 실습 / 코드

#### 1. Isaac Sim 실행

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 오늘 만든 장면을 USD 파일로 저장해 두고 다음 날(조종·센서)에 이어 쓴다. 로봇 모델 하나를 여러 날에 걸쳐 쌓아 가는 출발점이다.
> - **실제로는:** Isaac Sim의 장면·로봇은 모두 USD 파일이라, 팀에서는 이 파일을 버전 관리하고 다른 장면에 불러와 재사용한다. (보충)
> - **확인한 것:** ROS 2를 먼저 source하고 `isaac-sim.sh`로 바로 띄워도 5.1에서는 문제없다.

```bash
mkdir -p ~/nvidia_dli/work/day02        # 오늘 만든 장면을 저장할 폴더
source /opt/ros/jazzy/setup.bash        # 이후 ROS 2를 쓰므로 미리
~/nvidia_dli/isaacsim/isaac-sim.sh
```

- File > New → "Would you like to save this stage?"는 Don't Save.
- 저장: File > Save As → 경로 칸에 `~/nvidia_dli/work/day02/` 입력 후 Enter, 파일명 `simple_robot.usd`. 이후 단계마다 Ctrl+S.

#### 2. 큐브 떨어뜨리기 (물리 기초)

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 시뮬레이터 안의 물체는 '보이는 모양'과 '물리를 받는 몸'이 따로다. Physics Scene → Rigid Body → Collider → 바닥을 하나씩 더하며 각각이 무엇을 맡는지 눈으로 확인한다.
> - **실제로는:** 로봇이 바닥을 뚫고 떨어지거나 물체가 통과하는 문제는 대부분 이 네 가지 중 하나가 빠진 것이다. 이후 URDF를 가져올 때도 같은 점검 순서를 쓴다. (보충)
> - **확인한 것:** 중력은 Physics Scene이, 질량·낙하는 Rigid Body가, 부딪힘은 Collider가 만든다. Ground Plane의 충돌면은 보이는 판보다 넓다.

1. Create > Mesh > Cube (1 m 정육면체, 중심 기준 ±0.5 m)
1. Create > Physics > Physics Scene
1. Cube 선택 후 우클릭 > Add > Physics > Rigid Body with Colliders Preset
1. Create > Physics > Ground Plane, Cube Translate Z = 1 → Play 2초, 바닥 위에 멈춤

#### 3. 4륜 로봇 조립

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 로봇이란 결국 '강체(링크) + 관절(조인트) + 구동(드라이브)'의 묶음이다. 기본 도형으로 직접 조립하며 이 세 가지가 어떻게 연결되는지를 배운다.
> - **실제로는:** URDF의 `link`·`joint`가 오늘 손으로 만든 Rigid Body·Revolute Joint와 1:1로 대응한다. 관절의 축·Body 0/1 순서를 틀리면 실제 로봇 모델에서도 바퀴가 엉뚱하게 돈다. (보충)
> - **확인한 것:** 부모 Xform으로 묶어야 로봇 전체를 옮길 수 있고, 관절 축은 로봇 기준 Y여야 하며, Angular Drive의 Damping을 크게 주면 속도 제어가 된다.

1. **몸체**: Cube Translate (0, 0, 0), Scale (2, 1, 0.5) → 길이 2 m · 폭 1 m · 높이 0.5 m. World 우클릭 > Create > Xform → 이름 SimpleRobot, Cube를 끌어다 자식으로.
1. **바퀴**: SimpleRobot 우클릭 > Create > Mesh > Cylinder → Orient X = 90(눕히기), Scale (0.75, 0.75, 0.25)(지름 0.75 m · 폭 0.25 m), Translate (0.5, 0.75, 0), 이름 Front_Left_Wheel. Duplicate로 Front_Right (0.5, −0.75, 0), Rear_Left (−0.5, 0.75, 0), Rear_Right (−0.5, −0.75, 0).
1. 바퀴 4개를 Ctrl로 모두 선택 → 선택된 바퀴 위에서 바로 우클릭 > Add > Physics > Rigid Body with Colliders Preset.
1. **관절**: Cube 클릭 → Ctrl + 바퀴 클릭 → 바퀴 위 우클릭 > Create > Physics > Joint > Revolute Joint. 이름 Front_Left_Joint, Axis Y, Local Rotation 0 (0, 0, 0), Local Rotation 1 (−90, 0, 0). 나머지 세 바퀴도 같게.
1. SimpleRobot Translate Z = 0.4 (바퀴 반지름 0.375 m보다 조금 위).
1. **구동**: Rear_Left_Joint·Rear_Right_Joint 우클릭 > Add > Physics > Angular Drive → Damping 10000, Target Velocity 50.
1. 끝나면 ■ Stop, Target Velocity를 0으로 되돌리고 Ctrl+S (다음 단계에서 제어기가 이 값을 대신 줌).

최종 값 대조표:

| 항목 | 값 |
| --- | --- |
| Cube | Translate (0, 0, 0), Scale (2, 1, 0.5) |
| 바퀴 | Orient (90, 0, 0), Scale (0.75, 0.75, 0.25), Translate (±0.5, ±0.75, 0) |
| 관절 | Axis Y, Local Rotation 0 (0, 0, 0), Local Rotation 1 (−90, 0, 0) |
| 뒷바퀴 구동 | Angular Drive, Damping 10000, Target Velocity 50 |
| SimpleRobot | Translate (0, 0, 0.4) |

#### 4. 측정 결과

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 만든 로봇이 '맞게' 움직이는지 눈대중이 아니라 계산값과 비교한다. 1일차 기구학(v = rω)을 시뮬레이터에서 확인하는 단계다.
> - **실제로는:** 시뮬레이터 모델을 믿기 전에 '이론값 vs 측정값'을 대조하는 것이 기본 검증이다. 차이가 크면 치수·마찰·관절 설정을 의심한다. (보충)
> - **확인한 것:** 직진은 계산(1.31 m)에 가깝고(1.265 m), 회전이 작은 것은 구동 없는 앞바퀴가 옆으로 미끄러져야 하는 스키드 조향 때문이다.

| 실험 | 결과 | 계산 / 해석 |
| --- | --- | --- |
| 양쪽 +50 °/s, 4초 | x = 0 → 1.265 m | 0.873 rad/s × 0.375 m = 0.327 m/s × 4 s = 1.31 m. 미끄러짐만큼 덜 감 |
| 왼쪽 +50 · 오른쪽 −50, 4초 | 오른쪽으로 18.8° 회전 | 구동 없는 앞바퀴가 옆으로 미끄러져야 해서 적게 돈다(스키드 조향) |

![](../attachments/notion/43747b7cc0d48140be0cea959007e657.png)

그림 — 계산값과 측정값 견주기

> **읽는 법:** 왼쪽은 직진 거리(회색 = v = r × ω로 계산, 파랑 = 측정), 오른쪽은 회전 각도(회색 = 바퀴 간격 1.5 m인 2륜 차동 로봇이라고 보고 직접 계산한 값, 주황 = 측정).
> **알 수 있는 것:** 직진은 계산과 거의 같아 모델 치수가 맞다는 뜻이다. 회전은 계산의 5분의 1도 안 되는데, 구동 없는 앞바퀴가 옆으로 끌려야 돌 수 있어서다. 계산과 측정을 나란히 놓으면 이런 차이의 원인을 짚을 수 있다. (보충)

### 환경 메모

- 공식 본문은 Isaac Sim 4.5 · ROS 2 Humble 기준이고, 강의는 5.1 · Jazzy에서 직접 확인한 절차다. 5.1에서 다른 곳은 세 군데: 카메라 회전, 차동 제어기 관절 칸, 센서 마운트 강체.
- 공식 본문은 `isaac-sim.selector.sh`로 시작하고 ROS Bridge를 끄라고 하지만, 5.1에서는 ROS 2를 먼저 source하고 `isaac-sim.sh`로 바로 실행해도 된다.
- 5.1의 Property 패널은 회전을 **Orient**로 표시한다(공식 본문의 Rotate와 같은 칸). Transform 대신 Add Transforms 버튼이 보이면 먼저 눌러 칸을 만든다.

### 이날 배운 것의 의미

- **시뮬레이터의 물리를 이해한 날:** 보이는 것(visual)과 물리(Rigid Body·Collider)가 다르다는 것, 그리고 장면 전체 물리 설정(Physics Scene)이 따로 있다는 것을 익혔다. 이후 어떤 로봇·환경을 불러와도 이 구조로 문제를 짚을 수 있다.
- **로봇 = 링크 + 조인트 + 구동:** 도형으로 직접 조립해 보며 로봇 모델의 뼈대를 손으로 익혔다. URDF 가져오기와 이후 로봇팔·휴머노이드도 같은 구조다.
- **1일차 이론을 시뮬레이터로 검증:** 바퀴 각속도·반지름으로 계산한 거리와 실제 이동 거리를 비교해, 시뮬레이터가 물리 법칙대로 돈다는 것과 미끄러짐 같은 현실 요소까지 들어 있다는 것을 확인했다.
- **다음 단계의 준비:** 오늘은 Target Velocity를 손으로 넣었다. 3일차에는 이 값을 OmniGraph 제어기와 ROS 2가 대신 넣게 되고, 그때부터 로봇이 프로그램으로 움직이기 시작한다.

---

이 글은 NVIDIA DLI · PinkLAB 수업에서 배운 내용을 내 말로 정리한 학습 기록이다. 그림은 모두 직접 그린 개념도이고, 수치는 수업에서 실행한 결과를 옮겨 적었다.
