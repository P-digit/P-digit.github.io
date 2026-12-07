---
title: "2주차 · 4일차 · Kit App Streaming: USD Viewer 앱을 브라우저로, 웹↔Kit 메시지, 컨테이너 패키징"
date: 2026-12-03
description: "kit-app-template으로 USD Viewer 앱을 만들어 web-viewer-sample로 브라우저에 스트리밍하고, setPrimColor 커스텀 메시지와 브라우저 센서 시뮬레이터로 웹에서 3D 물체 색을 바꿨으며, 앱을 Docker 이미지로 패키징하고 OKAS(Kubernetes) 배포 구조를 읽었다."
tags:
  - "OpenUSD"
  - "Isaac-Sim"
notion_id: 42b47b7c-c0d4-8171-8196-ff8811ac8a5d
---

> 4일차 · Kit App Streaming (S-OV-43) · DLI 2 리뷰

디지털 트윈·Isaac Sim 같은 Omniverse 앱은 RTX GPU가 있어야 돌지만, 그걸 보는 사람의 노트북·태블릿에는 그런 GPU가 없다. 오늘은 앱을 GPU 서버에서 돌리고 화면만 웹 브라우저로 보내는 Kit App Streaming을 배웠다. 템플릿으로 USD Viewer 앱을 만들어 브라우저에 스트리밍하고, 웹과 앱이 주고받는 메시지를 직접 만들어 웹 버튼·가짜 센서 값으로 3D 물체 색을 바꿨다. 끝으로 앱을 컨테이너 이미지로 묶고 Kubernetes(OKAS) 배포 구조를 읽고, DLI 2(5~8일차)를 정리했다.

### 학습 목표

- 공식 목표 1·2: 스트리밍 기초, USD Viewer 앱 생성·배포 (8-2·8-3)
- 공식 목표 3: 컨테이너화·Kubernetes 등록 (8-5, 컨테이너는 실습·Kubernetes는 읽기)
- 공식 목표 4: 웹 클라이언트 ↔ Kit 앱 커스텀 메시지 (8-4)
- DLI 2 리뷰와 미션 (8-6)

이어지는 내용: [2주차 · 3일차 · HIL(PC 두 대로 인식·자원 확인)과 SDG로 팔레트잭 탐지 모델 학습](https://app.notion.com/p/42b47b7cc0d481deac85ecdea6353398)

### 핵심 개념

#### 왜 스트리밍인가

- **Kit App Streaming**: 앱은 GPU 서버에서 돌리고 화면만 영상으로 브라우저에 보낸다. 마우스·키보드 입력은 거꾸로 서버로 간다. 설치 없이 링크 하나로 본다.
- 웹 페이지와 앱은 **메시지(JSON)**로 이야기한다("이 USD를 열어", "이 물체를 빨겛게", "선택이 바뀌었어"). 그래서 웹 쪽 버튼·차트·외부 데이터가 3D 장면을 움직일 수 있다.

#### 구성 요소

| 조각 | 무엇 |
| --- | --- |
| Kit 앱 | Omniverse Kit SDK로 만든 앱. `.kit` 파일 = 어떤 확장을 켤지·설정을 적은 목록 |
| USD Viewer 템플릿 | 뷰포트만 있는 앱. 스트리밍용으로 가장 가벼운 시작점 |
| streaming 레이어 | `omni.kit.livestream.webrtc`를 켠 `{앱}_streaming.kit` (WebRTC 서버, 신호 포트 49100) |
| messaging 확장 | 웹 ↔ 앱 메시지를 받는 쪽 (템플릿이 같이 만듦) |
| web-viewer-sample | NVIDIA의 React 예제 클라이언트 (`AppStreamer`로 연결·메시지) |

#### 배포 방식

| 방식 | 어디서 앱이 도나 | 이 과정 |
| --- | --- | --- |
| 로컬 스트리밍 | 내 PC (`./repo.sh launch -- --no-window`) | 8-3 실습 |
| 컨테이너 | Docker (`./repo.sh package --container`) | 8-5 실습 |
| OKAS (Omniverse Kit App Streaming) | Kubernetes 클러스터가 요청마다 컨테이너를 띄움 | 8-5에서 구조만 읽기 |
| Omniverse Cloud · GDN | NVIDIA 관리형 | 소개만 |

#### 메시지 흐름

- 모든 메시지는 `event_type` + `payload`를 가진 JSON 문자열이다. Kit 안에서는 이것이 **메시지 버스 이벤트**로 바뀌어, 같은 이름을 구독한 확장이 받는다.
- Kit 쪽 규칙: 받을 이름은 버스에서 구독, 보낼 이름은 `register_event_type_to_send`로 등록한 뒤 dispatch. 템플릿의 `stage_loading.py`가 `openStageRequest`를 받는 방식과 같다.
- 기본으로 오가는 메시지: `openStageRequest`(장면 열기), `getChildrenRequest`(prim 목록), `selectPrimsRequest` · `stageSelectionChanged`(선택 동기화).

| 방향 | event_type | 처리하는 곳 |
| --- | --- | --- |
| 웹 → Kit | `setPrimColor` | Kit messaging 확장의 `color_control.py` (새로 만듦) |
| Kit → 웹 | `setPrimColorResult` | 웹 `Window.tsx`의 `_handleCustomEvent` |

#### 왜 컨테이너인가

- 스트리밍 서버마다 Kit SDK와 확장을 깔지 않도록 앱과 필요한 것을 이미지 하나로 묶는다.
- OKAS·Omniverse Cloud는 Linux 컨테이너 이미지를 받아 실행한다(스트리밍 배포는 반드시 Linux에서 컨테이너화).
- OKAS: Kubernetes 클러스터에 설치되는 서비스. 브라우저가 요청할 때마다 컨테이너를 GPU 노드에 띄워 연결하고, 끝나면 정리한다.

### 실습 / 코드

#### 0. 준비물 (한 번)

| 무엇 | 확인 | 강사 PC |
| --- | --- | --- |
| Git · Git LFS | `git lfs --version` | 설치됨 |
| Node.js · npm (Node 18 이상) | `node -v` · `npm -v` | v24.15.0 · 11.12.1 |
| Chromium 계열 브라우저 | Chrome · Edge | Google Chrome |
| Docker + NVIDIA Container Toolkit | `docker run --gpus all ...` | 6일차에 설치 |
| 디스크 | Kit SDK · 확장 캐시(`~/.cache/packman`) | 약 19 GB |

```bash
cd ~/nvidia_dli
git clone -b 107.3 https://github.com/NVIDIA-Omniverse/kit-app-template.git
git clone -b 1.5.2 https://github.com/NVIDIA-Omniverse/web-viewer-sample.git
# 둘 다 버전 브랜치 고정: Kit 107.3.1 이상은 web-viewer-sample 1.5.2 (main은 호환 안 될 수 있음)
```

#### 1. USD Viewer 앱 만들기 · 빌드 · 실행 (8-2)

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** Isaac Sim처럼 다 만들어진 앱을 쓰는 것이 아니라, Omniverse Kit SDK로 내 앱을 직접 만든다. 템플릿 → 빌드 → 실행의 기본 흐름과, 앱이 '확장 목록(.kit)'으로 이루어진다는 구조를 익힌다.
> - **실제로는:** Isaac Sim 자체도 Kit 앱이다. 현장에서는 작업자·고객에게 필요한 기능만 남긴 가벼운 디지털 트윈 뷰어를 이렇게 따로 만든다. (보충)
> - **확인한 것:** 스트리밍은 같은 앱에 `_streaming.kit`를 하나 더 둔 것뿐이다. 첫 실행은 RTX 셸이더 컴파일로 수 분 걸리고, USD Viewer는 열 파일을 받기 전까지 빈 화면이 정상이다.

```bash
cd ~/nvidia_dli/kit-app-template
./repo.sh template new     # 화살표로 고르고 Enter
```

| 질문 | 고른 것 |
| --- | --- |
| 처음 한 번 | 라이선스 동의 |
| 종류 | Application |
| 템플릿 | USD Viewer (Kit Base Editor · USD Composer · USD Explorer · USD Viewer · Kit Service 중 가장 가벼움) |
| 앱 이름 | `.kit` 파일 이름은 소문자·점 구분(`회사.앱이름`, 예: `xyz.dt_viewer`), 표시 이름은 창 제목 |
| 함께 만들어지는 확장 두 개 | messaging(웹 ↔ 앱 메시지) · setup(레이아웃·설정), 모두 Enter(기본값) |
| 레이어 | Yes → Omniverse Kit App Streaming (Default) = 로컬·직접 운영용 |

| 만들어진 파일 | 무엇 |
| --- | --- |
| `source/apps/xyz.dt_viewer.kit` | 앱 본체 |
| `source/apps/xyz.dt_viewer_streaming.kit` | 본체 + `omni.kit.livestream.webrtc` (스트리밍) |
| `source/extensions/my_company.my_usd_viewer_messaging_extension` | 웹 메시지 처리 (8-4에서 고침) |
| `source/extensions/my_company.my_usd_viewer_setup_extension` | 시작 설정 · 레이아웃 |

```bash
time ./repo.sh build     # 첫 빌드는 Kit SDK·확장 다운로드(강사 PC 3분 31초), 다음부터 몇 초
# 결과: _build/linux-x86_64/release/ 에 앱마다 xyz.dt_viewer.kit.sh

# 데스크톱 창으로 실행 (-- 뒤는 Kit에 그대로 넘기는 옵션)
./repo.sh launch -- --/app/auto_load_usd='${omni.usd_viewer.samples}/samples_data/stage01.usd'
```

- `/app/auto_load_usd` = 시작하면서 열 USD. 그냥 `./repo.sh launch`로 띄우면 빈 뷰포트가 정상이다 — USD Viewer는 웹 클라이언트가 "이 파일 열어"를 보내 주길 기다리는 앱.
- 첫 실행은 RTX 셸이더 컴파일 때문에 오래 걸린다: 강사 PC 창이 뜨기까지 약 7분(`app ready` 449초, README 5~8분). 다시 띄우면 10초 안팎. 스트리밍 앱도 처음 한 번 124초.
- 기본 흐름 = `template new` → `build` → `launch`. 스트리밍은 같은 앱에 `_streaming.kit`를 하나 더 둔 것뿐.

#### 2. 브라우저로 스트리밍 (8-3)

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** GPU에서만 도는 3D 앱을 GPU 없는 기기의 브라우저로 보고 조작한다. 렌더링은 서버, 화면과 입력만 오가는 구조를 직접 띄운다.
> - **실제로는:** 공장 디지털 트윈을 현장 태블릿·관리자 노트북에서 설치 없이 열어 보게 하는 방식이다. 시뮬레이션 결과를 로봇 전문가가 아닌 사람에게 보여 줄 때도 쓴다. (보충)
> - **확인한 것:** 연결되면 웹이 `openStageRequest`로 장면을 열고, 선택은 `selectPrimsRequest`·`stageSelectionChanged`로 양쪽이 동기화된다. 화면 뒤에서 이미 메시지가 오가고 있다는 것이 다음 실습의 출발점이다.

```bash
# 터미널 1: 스트리밍 앱을 창 없이 (목록에서 xyz.dt_viewer_streaming.kit 선택)
cd ~/nvidia_dli/kit-app-template
./repo.sh launch -- --no-window
ss -ltnp | grep 49100      # app ready 후 kit 프로세스가 0.0.0.0:49100 LISTEN

# 터미널 2: 웹 클라이언트 (Vite 개발 서버, 켜 둠)
cd ~/nvidia_dli/web-viewer-sample
npm install                # 처음 한 번
npm run dev                # → http://localhost:5173/
```

- `--no-window` = 데스크톱 창 없이 GPU에서만 렌더링 (창과 스트리밍 클라이언트가 충돌하지 않게).
- `stream.config.json` 기본값: `"source": "local"`, server `127.0.0.1`, signalingPort `49100`. 다른 PC의 앱을 보려면 server를 그 PC의 IP로.
- 브라우저(Chrome·Edge)에서 [localhost:5173](http://localhost:5173/) → "UI for default streaming USD Viewer app" 선택. 연결되면 클라이언트가 `openStageRequest`로 stage01.usd를 열고, `getChildrenRequest`로 받은 prim(Cone·Cube·Sphere)을 오른쪽에 보여 준다.

| 동작 | 뷰포트에서 |
| --- | --- |
| 클릭 | 포커스 · 물체 선택 (오른쪽 목록도 같이 선택) |
| Alt + 왼쪽 끌기 | 카메라 돌기 |
| Alt + 오른쪽 끌기 | 확대·축소 |
| 가운데 버튼 끌기 | 이동 |
| 오른쪽 버튼 + W A S D Q E | 날아다니기 |

- 끝낼 때: 브라우저 탭 닫기 → 터미널 2 → 터미널 1 순서로 Ctrl+C.

#### 3. 웹 ↔ Kit 커스텀 메시지 (8-4)

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 보기만 하는 뷰어를 '외부 데이터가 3D 장면을 바꾸는' 디지털 트윈으로 만든다. 웹 → Kit 메시지 하나를 설계하고, 양쪽(파이썬 확장·React)을 고친다.
> - **실제로는:** 센서 시뮬레이터 자리에 MQTT·REST·WebSocket으로 받은 실제 설비 값(온도·가동 상태)이 들어가면 운영용 디지털 트윈이 된다. 로봇 상태를 칠해 보여 주는 대시보드도 같은 구조다. (보충)
> - **확인한 것:** 웹 없이 `--exec test_color.py`로 Kit 쪽만 먼저 시험하는 것이 디버깅을 나눠 주고, "success" 응답이 눈에 보이는 결과를 보장하지 않았다(텍스처·금속 재질은 `diffuse_tint`까지).

메시지 형식

```json
{"event_type": "setPrimColor", "payload": {"prim_path": "/World/Sphere", "color": [0.9, 0.1, 0.1]}}
```

Kit 쪽: messaging 확장에 핸들러 추가

```bash
E=~/nvidia_dli/kit-app-template/source/extensions/my_company.my_usd_viewer_messaging_extension/my_company/my_usd_viewer_messaging_extension
cp ~/nvidia_dli/day08/labs/color_control.py $E/
cp ~/nvidia_dli/day08/labs/extension.py $E/      # ColorManager를 만들고 on_shutdown에서 정리하도록 고친 파일
grep -rn "ColorManager" $E/extension.py
```

```python
# color_control.py
class ColorManager:
    def __init__(self):
        # 1. Kit → 웹으로 답장을 보낼 이벤트 이름을 미리 등록
        messaging.register_event_type_to_send("setPrimColorResult")
        # 2. Kit 내부 확장끼리 메시지를 주고받는 메시지 버스
        bus = omni.kit.app.get_app().get_message_bus_event_stream()
        # 3. "setPrimColor"가 오면 self._on_set_color 실행
        self._subscriptions.append(
            bus.create_subscription_to_pop_by_type(
                carb.events.type_from_string("setPrimColor"),   # 문자열 이름 → 내부 숫자 ID
                self._on_set_color
            )
        )

# 색을 어디에 쓰나 — 물체에 묶인 재질
mat, _ = UsdShade.MaterialBindingAPI(p).ComputeBoundMaterial()
...
inp = sh.GetInput("diffuse_color_constant") or sh.GetInput("diffuseColor")    # 단색 기본 색
...
sh.CreateInput("diffuse_tint", Sdf.ValueTypeNames.Color3f).Set(c)            # 텍스처에 곱해지는 색
```

- 물체에 묶인 재질(OmniPBR 등 MDL 셸이더)의 기본 색을 바꾼다. 재질이 없으면 메시의 `displayColor`.
- `extension.py`에서 `from .color_control import ColorManager` 후 `self._color_manager = ColorManager()`.

웹 없이 먼저 시험

```bash
cd ~/nvidia_dli/kit-app-template
./repo.sh build            # 바뀐 파이썬 코드를 빌드 폴더에 반영 (3초)
_build/linux-x86_64/release/xyz.dt_viewer.kit.sh \
  --/app/auto_load_usd='${omni.usd_viewer.samples}/samples_data/stage01.usd' \
  --exec ~/nvidia_dli/day08/labs/test_color.py
```

- `test_color.py`는 장면이 열리면 메시지 버스에 `setPrimColor`를 세 번 dispatch하고 `setPrimColorResult`를 출력한다 = 웹 클라이언트가 보낸 것과 같은 이벤트. 웹까지 엮기 전에 Kit 쪽만 따로 확인하는 방법.
- 확인 후 스트리밍 앱으로 다시: `./repo.sh launch -- --no-window`.

웹 쪽: `Window.tsx`에 패널 추가

```typescript
private _sendColor (paths: string[], hex: string): void {
    const rgb = [1, 3, 5].map(i => parseInt(hex.substring(i, i + 2), 16) / 255);
    paths.forEach(path => {
        const message = { event_type: "setPrimColor", payload: { prim_path: path, color: rgb } };
        AppStream.sendMessage(JSON.stringify(message));
    });
}

// 센서 시뮬레이터: 1초마다 20~40 °C → 파랑(낮음) ~ 빨강(높음)
const temp = 30 + 10 * Math.sin(t / 3) + (Math.random() - 0.5) * 2;
const k = Math.min(1, Math.max(0, (temp - 20) / 20));
const hex = "#" + [k, 0.2, 1 - k].map(v => Math.round(v * 255).toString(16).padStart(2, "0")).join("");
this._sendColor(["/World/Sphere"], hex);
```

| 고친 곳 | 내용 |
| --- | --- |
| state | `color` · `colorStatus` · `simulating` |
| `_sendColor` · `_selectedPaths` | 선택한 prim들(없으면 `/World/Sphere`)에 메시지 |
| `_toggleSimulator` | `setInterval` 1초 |
| `_handleCustomEvent` | `setPrimColorResult`를 받아 상태 글에 표시 |
| render | 왼쪽 아래 패널: 색 고르기 · 버튼 두 개 · 상태 글 |

```bash
cd ~/nvidia_dli/web-viewer-sample
patch -p0 src/Window.tsx < ~/nvidia_dli/day08/labs/Window_color_panel.diff
npm run dev      # 이미 켜져 있으면 저장만 해도 브라우저가 바로 바뀜(Vite)
```

- 브라우저에서 상자를 고르고 "선택한 prim 색 바꾸기" → 색이 바뀜. 센서 시뮬레이터를 켜면 1초마다 공 색이 따라 바뀐다.
- 실제 서비스라면 `setInterval` 자리에 MQTT · REST · WebSocket으로 받은 센서 값이 들어간다(공식 과정은 Azure IoT · Power BI).

#### 4. 컨테이너로 패키징 · 실행 (8-5)

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 내 PC에서만 도는 앱을, Kit SDK·확장까지 다 담은 이미지 하나로 묶어 어느 GPU 서버에서나 띄울 수 있게 한다.
> - **실제로는:** 클라우드·사내 서버 배포는 거의 항상 컨테이너 단위다. 6일차 Isaac ROS 컨테이너와 같은 생각을 이번엔 '배포하는 쪽'에서 해 본 것이다. (보충)
> - **확인한 것:** 5.67 GB 이미지가 만들어지고 컨테이너 안 Kit이 42초에 준비됐다. 다만 강사 PC에서도 브라우저 연결은 미해결이라, '이미지가 뜨는 것'과 '스트리밍이 되는 것'은 따로 확인해야 한다.

```bash
cd ~/nvidia_dli/kit-app-template
time ./repo.sh package --container --name xyz-dt-viewer
# 컨테이너가 띄울 앱은 반드시 xyz.dt_viewer_streaming.kit 선택
./repo.sh launch --container
```

| 항목 | 강사 PC |
| --- | --- |
| 걸린 시간 | 1분 45초 (빌드 후, 바탕 이미지 받아 둔 상태) |
| 바탕 이미지 | `nvcr.io/nvidia/omniverse/ov-base-ubuntu-22:2025.2.0` |
| 결과 | `xyz-dt-viewer:latest` 5.67 GB (압축 1.86 GB) |

- 이미지 안에서 하는 일(`tools/containers/Dockerfile.j2`): 앱 패키지를 `/app`에 복사, ubuntu 사용자, entrypoint = `/app/kit/kit /app/apps/xyz.dt_viewer_streaming.kit --no-window ...`.
- `launch --container`는 내부적으로 `docker run --gpus all --network=host ...` + 셸이더 캐시를 docker 볼륨에 둔다. 강사 PC: 컨테이너 안 Kit이 42초에 app ready, 호스트 49100 포트 열림.

| 명령 | 결과 |
| --- | --- |
| `./repo.sh package` | 데스크톱 배포용 묶음 (`_build/packages/`) |
| `./repo.sh package --container` | Docker 이미지 (스트리밍 배포용) |
| `./repo.sh launch --container` | 이미지를 GPU · 호스트 네트워크로 실행 |

#### 5. 읽기 — OKAS(Kubernetes)에서는 어떻게 도나

> [!note] 💡 **이 내용의 의미**
> - **왜 읽나:** 컨테이너 하나를 띄우는 것에서, 사용자가 접속할 때마다 컨테이너를 띄우고 정리하는 '서비스' 수준으로 시야를 넓힌다.
> - **실제로는:** 여러 사람이 동시에 디지털 트윈을 쓰려면 GPU 서버 여러 대를 Kubernetes로 묶어 관리해야 한다. 우리가 만든 이미지가 그 안에 들어갈 단위다. (보충)
> - **기억할 것:** 앱·버전·프로필 선택 → 세션 요청 → 준비 대기 → 연결 → 종료·정리의 생명주기.

`stream.config.json`을 `"source": "stream"`으로 바꾸면 OKAS용 화면이 나온다.

| 단계 | 클라이언트가 하는 일 |
| --- | --- |
| ① | App Server(앱 목록 API) · Stream Server 주소 입력 |
| ② | 앱 → 버전 → 프로필(GPU·설정 묶음) 고르기 (목록은 OKAS API에서) |
| ③ | 스트리밍 세션 요청 → 세션 id |
| ④ | 세션 상태를 폴링해 준비될 때까지 기다림 |
| ⑤ | 받은 연결 정보로 AppStreamer 연결 (8-3과 같은 화면) |
| ⑥ | End Stream → 세션 종료 요청 → 컨테이너 정리 |

- 운영자는 이미지를 레지스트리(예: NGC private registry)에 올리고 OKAS에 "앱 · 버전 · 프로필"로 등록한다(공식 목표 3). 클러스터 구성(Helm 차트 · GPU Operator)은 과정 범위 밖.
- 처음 접속은 셸이더 캐시 때문에 오래 걸려 재연결 시도 횟수를 늘려야 할 수 있다.

#### 6. DLI 2 (5~8일차) 리뷰

강의 자료의 일차 번호 기준이다(내 기록으로는 2주차 1~4일차).

| 일차 | 핵심 | 기억할 것 |
| --- | --- | --- |
| 5 (2주차 1일차) | ROS 2 Bridge, Action Graph로 센서 토픽 | Isaac Sim 터미널에는 ROS를 source하지 않음 |
| 6 (2주차 2일차) | Isaac ROS 4.0 컨테이너, NITROS · TensorRT, SIL | 시뮬레이터 = 센서, 같은 ROS 2 소프트웨어를 그대로 시험 |
| 7 (2주차 3일차) | HIL(인식을 다른 장치로), SDG · 도메인 랜덤화 · YOLO | 병목은 GPU, 합성 데이터의 내용 차이 |
| 8 (2주차 4일차) | Kit App Streaming, 커스텀 메시지, 컨테이너 | 앱은 GPU 서버, 화면은 브라우저, 데이터는 메시지 |

### 환경 메모

| 항목 | 공식 과정 (S-OV-43, 1.5H) | 이 과정 |
| --- | --- | --- |
| 환경 | Azure 외부 클라우드 랩 (본문 비공개, 2026-09 종료) | 강사·수강생 PC |
| 버전 | — | kit-app-template 107.3 (Isaac Sim 5.1과 같은 Kit 세대) · web-viewer-sample 1.5.2 |
| 외부 데이터 | Power BI · Azure IoT | 브라우저 안 센서 시뮬레이터(`setInterval`) |
| 메시지 | (비공개) | `setPrimColor` / `setPrimColorResult` 직접 설계 |
| Kubernetes | 등록 실습 | 구조 읽기 (클러스터 없음) |
| 컨테이너 스트리밍 | 클라우드에서 동작 | 이미지 · 실행 · 포트까지. 브라우저 연결은 강사 PC에서 미해결 |

- 실습 파일(day08_[labs.zip](http://labs.zip/)): `color_control.py`(setPrimColor 처리), `extension.py`(ColorManager 생성·정리), `test_color.py`(웹 없이 시험, `--exec`), `Window_color_panel.diff`(웹 패널 · 센서 시뮬레이터).

### 문제 해결

| 증상 | 원인 | 해결 |
| --- | --- | --- |
| 첫 실행에 창이 7분이나 안 뛸 | RTX 셸이더 컴파일 | 기다림 (다음부터 10초 안팎) |
| `./repo.sh launch`했는데 빈 뷰포트 | USD Viewer는 열 파일을 기다림 | 정상. `--/app/auto_load_usd=...`로 열거나 웹에서 열기 |
| 브라우저에 "Waiting for stream to begin"만 | Kit이 아직 app ready 전 | 첫 실행은 2분 가까이 기다림 |
| Kit을 꺼다 켠 뒤 연결 안 됨 | 브라우저 연결이 예전 세션 | 새로고침 후 Next 다시 |
| 창과 스트리밍이 충돌 | 데스크톱 창을 같이 띄움 | 스트리밍은 `--no-window` |
| `setPrimColor` 응답은 success인데 공만 빨개짐 | 상자는 콘크리트 텍스처(`Concrete_Rough.mdl`)가 기본 색을 덮고, 원뿔은 스테인리스(`Steel_Stainless.mdl`)라 그 입력이 없음 | 텍스처에 곱해지는 `diffuse_tint`까지 바꿈. "success"가 눈에 보이는 결과를 보장하지 않으니 재질 종류 확인 |
| 컨테이너 앱에 브라우저가 16초 만에 끊김 (`NVST_CCE_DISCONNECTED`) | 미해결 — 영상(미디어) 연결 단계에서 막히는 것으로 보임 | 수업에서는 이미지 만들기·실행·포트 확인까지만 (일반 실행은 잘 됨) |

### 내 메모 (RemNote)

[RemNote 12월 3일 데일리 문서](https://www.remnote.com/w/6ad729eabbafaa9b9157b9c2/December-3rd-2026-W9FQegJwnoBE4x6nX)를 확인했지만 비어 있어 옮길 메모가 없다.

### 복습 질문

> [!question]- Q1. Kit App Streaming은 어떤 문제를 푸는가?
> Omniverse 앱은 RTX GPU가 있어야 도는데 보는 사람의 기기에는 없다. 앱은 GPU 서버에서 돌리고 화면만 영상으로 브라우저에 보내, 설치 없이 링크 하나로 보게 한다.

> [!question]- Q2. `xyz.dt_viewer.kit`와 `xyz.dt_viewer_streaming.kit`의 차이는?
> 둘 다 같은 앱이고, `_streaming.kit`는 본체에 `omni.kit.livestream.webrtc`를 켠 것(WebRTC 서버, 신호 포트 49100). 브라우저 스트리밍과 컨테이너 entrypoint에는 `_streaming.kit`를 쓴다.

> [!question]- Q3. USD Viewer를 그냥 실행하면 빈 뷰포트가 나오는 이유는?
> USD Viewer는 웹 클라이언트가 `openStageRequest`로 "이 파일 열어"를 보내 주길 기다리는 앱이다. 데스크톱에서 보려면 `--/app/auto_load_usd=...`로 열 파일을 준다.

> [!question]- Q4. 웹에서 보낸 `setPrimColor`는 Kit 안에서 어떻게 처리되나?
> JSON 메시지가 Kit의 메시지 버스 이벤트로 바뀌고, messaging 확장의 `ColorManager`가 같은 이름을 구독하다가 재질 색을 바꾼다. 답장은 미리 등록해 둔 `setPrimColorResult`로 보내고, 웹의 `_handleCustomEvent`가 받는다.

> [!question]- Q5. 색 변경 응답이 success인데 상자·원뿔 색이 안 바뀐 이유는?
> 상자는 텍스처가 기본 색을 덮고, 원뿔은 금속 재질이라 `diffuse_color_constant` 입력이 없었다. 텍스처에 곱해지는 `diffuse_tint`까지 바꿔야 셋 다 바뀐다.

> [!question]- Q6. 웹까지 엮기 전에 Kit 쪽 핸들러만 시험하는 방법은?
> `--exec test_color.py`로 Kit을 띄우면 스크립트가 메시지 버스에 `setPrimColor`를 dispatch하고 결과를 출력한다. 웹이 보내는 것과 같은 이벤트다.

> [!question]- Q7. OKAS에서 브라우저가 스트리밍 화면을 받기까지의 흐름은?
> 앱 목록·Stream Server 주소 입력 → 앱·버전·프로필 선택 → 세션 요청(세션 id) → 준비될 때까지 상태 폴링 → 연결 정보로 AppStreamer 연결 → End Stream으로 세션 종료·컨테이너 정리. 요청마다 컨테이너가 GPU 노드에 뜬다.

### 다음에 할 것

- [ ] DLI 2 미션 하나 고르기
  - A. 상태 대시보드: 물체를 고르면 이름·위치·색을 Kit → 웹 메시지로 보내 표로 보여 주기 (결과물: Window.tsx · 확장 코드 · 화면 캡처)
  - B. 센서 → 트윈: Python이 만든 온도를 파일·REST로 받아 세 물체를 각각 칠하고, 임계값을 넘으면 깜빡이게 (데이터 생성 스크립트 · 웹 코드)
  - C. 장면 바꾸기: Isaac Sim으로 만든 창고 USD를 USD Viewer의 `usdAssets` 목록에 넣어 스트리밍으로 열기 (열린 화면 · 격은 문제)
- [ ] 해 볼 것: Kit → 웹 방향 — 물체를 고르면 현재 색을 웹의 색 고르기 칸에 맞추기 (`stageSelectionChanged` 참고)
- [ ] 해 볼 것: 센서 시뮬레이터 대신 Python이 만든 값을 `public/sensor.json`에 두고 웹이 1초마다 `fetch('/sensor.json')`로 읽기
- [ ] 다음 시간: DLI 3 — 로봇 학습과 Isaac Lab

### 이날 배운 것의 의미

- **시뮬레이션을 '보여 주는' 기술:** 지금까지는 시뮬레이터를 내 PC에서 개발·검증·데이터 생성에 썼다. 오늘은 그 결과를 GPU 없는 사람에게 링크 하나로 전달하는 방법을 배웠다. 디지털 트윈이 개발 도구에서 운영 도구로 넘어가는 지점이다.
- **데이터가 3D 장면을 움직인다:** 웹 ↔ Kit 메시지로 외부 값(센서 시뮬레이터)이 물체 색을 바꿨다. 실제 설비·로봇 데이터를 연결하면 '현실을 그대로 비추는 트윈'이 되고, DLI 5·6의 디지털 트윈 내용으로 이어진다. (보충)
- **컨테이너는 과정 전체의 공통 언어:** Isaac ROS(6일차)·HIL(7일차)·Kit 앱(오늘) 모두 컨테이너로 옮겨 다녔다. '어디서나 같은 환경'을 만드는 방법이 로봇·AI 배포의 기본이라는 것을 반복해서 확인했다.
- **DLI 2 정리:** 시뮬레이터 = 센서(SIL) → 인식을 다른 장치로(HIL) → 시뮬레이터 = 데이터 공장(SDG) → 시뮬레이터 = 공유 화면(스트리밍). 한 도구의 역할이 네 가지로 넓어졌고, 다음 DLI 3에서는 시뮬레이터가 로봇을 '학습시키는' 곳이 된다.
