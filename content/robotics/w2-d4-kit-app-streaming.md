---
title: "2주차 · 4일차 · Kit App Streaming: USD Viewer 앱을 브라우저로, 웹↔Kit 메시지, 컨테이너 패키징"
date: 2026-12-03
description: "kit-app-template으로 USD Viewer 앱을 만들어 web-viewer-sample로 브라우저에 스트리밍하고, setPrimColor 커스텀 메시지와 브라우저 센서 시뮬레이터로 웹에서 3D 물체 색을 바꿨으며, 앱을 Docker 이미지로 패키징하고 OKAS(Kubernetes) 배포 구조를 읽었다."
tags:
  - "OpenUSD"
  - "Isaac-Sim"
notion_id: 43747b7c-c0d4-8157-aa8f-da3ee70c13ee
---

> 4일차 · Kit App Streaming (S-OV-43) · DLI 2 리뷰

디지털 트윈·Isaac Sim 같은 Omniverse 앱은 RTX GPU가 있어야 돌지만, 그걸 보는 사람의 노트북·태블릿에는 그런 GPU가 없다. 오늘은 앱을 GPU 서버에서 돌리고 화면만 웹 브라우저로 보내는 Kit App Streaming을 배웠다. 템플릿으로 USD Viewer 앱을 만들어 브라우저에 스트리밍하고, 웹과 앱이 주고받는 메시지를 직접 만들어 웹 버튼·가짜 센서 값으로 3D 물체 색을 바꿨다. 끝으로 앱을 컨테이너 이미지로 묶고 Kubernetes(OKAS) 배포 구조를 읽고, DLI 2를 정리했다.

### 학습 목표

- 공식 목표 1·2: 스트리밍 기초, USD Viewer 앱 생성·배포
- 공식 목표 3: 컨테이너화·Kubernetes 등록 (컨테이너는 실습·Kubernetes는 읽기)
- 공식 목표 4: 웹 클라이언트 ↔ Kit 앱 커스텀 메시지
- DLI 2 리뷰

이어지는 내용: 2주차 · 3일차 · HIL(PC 두 대로 인식·자원 확인)과 SDG로 팔레트잭 탐지 모델 학습

### 핵심 개념

#### 왜 스트리밍인가

- **Kit App Streaming**: 앱은 GPU 서버에서 돌리고 화면만 영상으로 브라우저에 보낸다. 마우스·키보드 입력은 거꾸로 서버로 간다. 설치 없이 링크 하나로 본다.
- 웹 페이지와 앱은 **메시지(JSON)**로 이야기한다("이 USD를 열어", "이 물체를 빨갛게", "선택이 바뀌었어"). 그래서 웹 쪽 버튼·차트·외부 데이터가 3D 장면을 움직일 수 있다.

#### 구성 요소

| 조각 | 무엇 |
| --- | --- |
| Kit 앱 | Omniverse Kit SDK로 만든 앱. `.kit` 파일 = 어떤 확장을 켤지·설정을 적은 목록 |
| USD Viewer 템플릿 | 뷰포트만 있는 앱. 스트리밍용으로 가장 가벼운 시작점 |
| streaming 레이어 | `omni.kit.livestream.webrtc`를 켠 `{앱}_streaming.kit` (WebRTC 서버, 신호 포트 49100) |
| messaging 확장 | 웹 ↔ 앱 메시지를 받는 쪽 (템플릿이 같이 만듦) |
| web-viewer-sample | NVIDIA의 React 예제 클라이언트 (`AppStreamer`로 연결·메시지) |

![](../attachments/notion/43747b7cc0d481eeb94acadafe7e067e.png)

그림 — GPU 서버와 웹 브라우저 사이의 세 갈래 연결

> **읽는 법:** 왼쪽 초록이 GPU 서버의 Kit 앱과 그 안의 두 확장, 오른쪽 파랑이 브라우저 쪽이다. 빨강은 영상(서버 → 브라우저), 파랑은 입력(브라우저 → 서버), 초록은 양방향 메시지다.
> **알 수 있는 것:** 화면(영상)과 데이터(메시지)는 다른 길로 오간다. 브라우저 스트리밍 실습은 빨강·파랑 길을 여는 일이고, 커스텀 메시지 실습은 초록 길에 내 메시지를 하나 더 얹는 일이다.

#### 배포 방식

| 방식 | 어디서 앱이 도나 | 이 과정 |
| --- | --- | --- |
| 로컬 스트리밍 | 내 PC (`./repo.sh launch -- --no-window`) | 실습 |
| 컨테이너 | Docker (`./repo.sh package --container`) | 실습 |
| OKAS (Omniverse Kit App Streaming) | Kubernetes 클러스터가 요청마다 컨테이너를 띄움 | 구조만 읽기 |
| Omniverse Cloud · GDN | NVIDIA 관리형 | 소개만 |

#### 메시지 흐름

- 모든 메시지는 `event_type` + `payload`를 가진 JSON 문자열이다. Kit 안에서는 이것이 **메시지 버스 이벤트**로 바뀌어, 같은 이름을 구독한 확장이 받는다.
- Kit 쪽 규칙: 받을 이름은 버스에서 구독, 보낼 이름은 `register_event_type_to_send`로 등록한 뒤 dispatch. 템플릿의 `stage_loading.py`가 `openStageRequest`를 받는 방식과 같다.
- 기본으로 오가는 메시지: `openStageRequest`(장면 열기), `getChildrenRequest`(prim 목록), `selectPrimsRequest` · `stageSelectionChanged`(선택 동기화).

| 방향 | event_type | 처리하는 곳 |
| --- | --- | --- |
| 웹 → Kit | `setPrimColor` | Kit messaging 확장의 `color_control.py` (새로 만듦) |
| Kit → 웹 | `setPrimColorResult` | 웹 `Window.tsx`의 `_handleCustomEvent` |

![](../attachments/notion/43747b7cc0d4815a8f2be3c965bdaf13.png)

그림 — setPrimColor 메시지의 왕복

> **읽는 법:** 윗줄이 웹 → Kit 방향이다: 웹이 JSON을 만들어 보내면 Kit 메시지 버스가 같은 이름을 구독한 ColorManager에게 넘긴다. 아랫줄 주황 화살표가 Kit → 웹 답장이다.
> **알 수 있는 것:** 메시지 이름 하나를 정하면 양쪽 코드가 그 이름으로만 연결된다. 그래서 웹 없이 Kit 메시지 버스에 같은 이벤트를 직접 넣어 Kit 쪽만 먼저 시험할 수 있다.

#### 왜 컨테이너인가

- 스트리밍 서버마다 Kit SDK와 확장을 깔지 않도록 앱과 필요한 것을 이미지 하나로 묶는다.
- OKAS·Omniverse Cloud는 Linux 컨테이너 이미지를 받아 실행한다(스트리밍 배포는 반드시 Linux에서 컨테이너화).
- OKAS: Kubernetes 클러스터에 설치되는 서비스. 브라우저가 요청할 때마다 컨테이너를 GPU 노드에 띄워 연결하고, 끝나면 정리한다.

### 실습 / 코드

#### 0. 준비물 (한 번)

| 무엇 | 확인 | 수업 PC |
| --- | --- | --- |
| Git · Git LFS | `git lfs --version` | 설치됨 |
| Node.js · npm (Node 18 이상) | `node -v` · `npm -v` | v24.15.0 · 11.12.1 |
| Chromium 계열 브라우저 | Chrome · Edge | Google Chrome |
| Docker + NVIDIA Container Toolkit | `docker run --gpus all ...` | 이전 날 설치 |
| 디스크 | Kit SDK · 확장 캐시(`~/.cache/packman`) | 약 19 GB |

```bash
cd ~/nvidia_dli
git clone -b 107.3 https://github.com/NVIDIA-Omniverse/kit-app-template.git
git clone -b 1.5.2 https://github.com/NVIDIA-Omniverse/web-viewer-sample.git
# 둘 다 버전 브랜치 고정: Kit 107.3.1 이상은 web-viewer-sample 1.5.2 (main은 호환 안 될 수 있음)
```

#### 1. USD Viewer 앱 만들기 · 빌드 · 실행

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** Isaac Sim처럼 다 만들어진 앱을 쓰는 것이 아니라, Omniverse Kit SDK로 내 앱을 직접 만든다. 템플릿 → 빌드 → 실행의 기본 흐름과, 앱이 '확장 목록(.kit)'으로 이루어진다는 구조를 익힌다.
> - **실제로는:** Isaac Sim 자체도 Kit 앱이다. 현장에서는 작업자·고객에게 필요한 기능만 남긴 가벼운 디지털 트윈 뷰어를 이렇게 따로 만든다. (보충)
> - **확인한 것:** 스트리밍은 같은 앱에 `_streaming.kit`를 하나 더 둔 것뿐이다. 첫 실행은 RTX 셰이더 컴파일로 수 분 걸리고, USD Viewer는 열 파일을 받기 전까지 빈 화면이 정상이다.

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
| `source/extensions/my_company.my_usd_viewer_messaging_extension` | 웹 메시지 처리 (뒤에서 고침) |
| `source/extensions/my_company.my_usd_viewer_setup_extension` | 시작 설정 · 레이아웃 |

```bash
time ./repo.sh build     # 첫 빌드는 Kit SDK·확장 다운로드(3분 31초), 다음부터 몇 초
# 결과: _build/linux-x86_64/release/ 에 앱마다 xyz.dt_viewer.kit.sh

# 데스크톱 창으로 실행 (-- 뒤는 Kit에 그대로 넘기는 옵션)
./repo.sh launch -- --/app/auto_load_usd='${omni.usd_viewer.samples}/samples_data/stage01.usd'
```

- `/app/auto_load_usd` = 시작하면서 열 USD. 그냥 `./repo.sh launch`로 띄우면 빈 뷰포트가 정상이다 — USD Viewer는 웹 클라이언트가 "이 파일 열어"를 보내 주길 기다리는 앱.
- 첫 실행은 RTX 셰이더 컴파일 때문에 오래 걸린다: 창이 뜨기까지 약 7분(`app ready` 449초). 다시 띄우면 10초 안팎. 스트리밍 앱도 처음 한 번 124초.

#### 2. 브라우저로 스트리밍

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
- 브라우저(Chrome·Edge)에서 [localhost:5173](http://localhost:5173/) → "UI for default streaming USD Viewer app" 선택. 연결되면 클라이언트가 `openStageRequest`로 stage01.usd를 열고, `getChildrenRequest`로 받은 prim(Cone·Cube·Sphere)을 오른쪽에 보여 준다. 이 목록은 영상이 아니라 응답으로 웹이 직접 만든 HTML이다.

| 동작 | 뷰포트에서 |
| --- | --- |
| 클릭 | 포커스 · 물체 선택 (오른쪽 목록도 같이 선택) |
| Alt + 왼쪽 끌기 | 카메라 돌기 |
| Alt + 오른쪽 끌기 | 확대·축소 |
| 가운데 버튼 끌기 | 이동 |
| 오른쪽 버튼 + W A S D Q E | 날아다니기 |

- 끝낼 때: 브라우저 탭 닫기 → 터미널 2 → 터미널 1 순서로 Ctrl+C.

#### 3. 웹 ↔ Kit 커스텀 메시지

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 보기만 하는 뷰어를 '외부 데이터가 3D 장면을 바꾸는' 디지털 트윈으로 만든다. 웹 → Kit 메시지 하나를 설계하고, 양쪽(파이썬 확장·React)을 고친다.
> - **실제로는:** 센서 시뮬레이터 자리에 MQTT·REST·WebSocket으로 받은 실제 설비 값(온도·가동 상태)이 들어가면 운영용 디지털 트윈이 된다. 로봇 상태를 칠해 보여 주는 대시보드도 같은 구조다. (보충)
> - **확인한 것:** 웹 없이 `--exec test_color.py`로 Kit 쪽만 먼저 시험하는 것이 디버깅을 나눠 주고, "success" 응답이 눈에 보이는 결과를 보장하지 않았다(텍스처·금속 재질은 `diffuse_tint`까지).

메시지 형식

```json
{"event_type": "setPrimColor", "payload": {"prim_path": "/World/Sphere", "color": [0.9, 0.1, 0.1]}}
```

Kit 쪽: messaging 확장에 핸들러 추가 (`color_control.py`, 앞부분)

```python
class ColorManager:
    def __init__(self):
        messaging.register_event_type_to_send("setPrimColorResult")       # 1. 답장 이름 미리 등록
        bus = omni.kit.app.get_app().get_message_bus_event_stream()       # 2. Kit 메시지 버스
        self._subscriptions.append(bus.create_subscription_to_pop_by_type(
            carb.events.type_from_string("setPrimColor"), self._on_set_color))  # 3. 받을 이름 구독
# … (이하 생략: 물체에 묶인 재질을 찾아 diffuse_color_constant / diffuse_tint 입력에 색 쓰기)
```

- 물체에 묶인 재질(OmniPBR 등 MDL 셰이더)의 기본 색을 바꾼다. 재질이 없으면 메시의 `displayColor`.
- `extension.py`에서 `from .color_control import ColorManager` 후 `self._color_manager = ColorManager()`.

웹 없이 먼저 시험

```bash
cd ~/nvidia_dli/kit-app-template
./repo.sh build            # 바뀐 파이썬 코드를 빌드 폴더에 반영 (3초)
_build/linux-x86_64/release/xyz.dt_viewer.kit.sh \
  --/app/auto_load_usd='${omni.usd_viewer.samples}/samples_data/stage01.usd' \
  --exec ~/nvidia_dli/day08/labs/test_color.py
```

- `test_color.py`는 장면이 열리면 메시지 버스에 `setPrimColor`를 세 번 dispatch하고 `setPrimColorResult`를 출력한다 = 웹 클라이언트가 보낸 것과 같은 이벤트. 원래 흰 상자·노란 공·은색 원뿔이 파랑 상자·빨강 공·초록 원뿔로 바뀌면 Kit 쪽은 통과다. 이후 문제가 생기면 웹 쪽만 보면 된다.

![](../attachments/notion/43747b7cc0d4812c9014f345d13c6d32.png)

그림 — 응답은 success인데 공만 바뀐 이유

> **읽는 법:** 세 물체에 묶인 재질과, 색을 받으려면 바꿔야 하는 입력을 나란히 놓았다. 초록 알약은 기본 입력만으로 되는 경우, 주황 알약은 한 단계 더 필요한 경우다.
> **알 수 있는 것:** 핸들러가 오류 없이 끝나도 화면은 그대로일 수 있다. 결과는 눈으로 확인하고, 안 바뀌면 그 물체의 재질 종류부터 본다.

웹 쪽: `Window.tsx`에 패널 추가

```typescript
private _sendColor (paths: string[], hex: string): void {
    const rgb = [1, 3, 5].map(i => parseInt(hex.substring(i, i + 2), 16) / 255);
    paths.forEach(path => {
        const message = { event_type: "setPrimColor", payload: { prim_path: path, color: rgb } };
        AppStream.sendMessage(JSON.stringify(message));
    });
}
// … (이하 생략: 센서 시뮬레이터 — 1초마다 온도를 만들어 색으로 바꾼 뒤 _sendColor)
```

| 고친 곳 | 내용 |
| --- | --- |
| state | `color` · `colorStatus` · `simulating` |
| `_sendColor` · `_selectedPaths` | 선택한 prim들(없으면 `/World/Sphere`)에 메시지 |
| `_toggleSimulator` | `setInterval` 1초 |
| `_handleCustomEvent` | `setPrimColorResult`를 받아 상태 글에 표시 |
| render | 왼쪽 아래 패널: 색 고르기 · 버튼 두 개 · 상태 글 |

![](../attachments/notion/43747b7cc0d48196a60ddc52aa8546be.png)

그림 — 센서 시뮬레이터가 보내는 색

> **읽는 법:** 가로축은 시간(초), 세로축은 시뮬레이터가 만든 가짜 온도다. 점의 색이 그 순간 공에 보낸 색이다(20 °C 쪽 파랑 ~ 40 °C 쪽 빨강). 수업 코드와 같은 식(30 + 10·sin(t/3) + 잡음)을 직접 돌려 그렸다.
> **알 수 있는 것:** 사람이 누르지 않아도 1초마다 데이터가 장면을 바꾼다. 이 자리에 실제 설비 값이 들어오면 디지털 트윈이 된다.

- 브라우저에서 상자를 고르고 "선택한 prim 색 바꾸기" → 색이 바뀜. 선택 동기화(`stageSelectionChanged`)로 얻은 경로를 payload에 넣어 보낸다.
- 센서 시뮬레이터를 켜면 1초마다 공 색이 따라 바뀌고, 상태 글에 "센서 20.6 °C → #0733f8"처럼 표시된다.
- 실제 서비스라면 `setInterval` 자리에 MQTT · REST · WebSocket으로 받은 센서 값이 들어간다(공식 과정은 Azure IoT · Power BI).

#### 4. 컨테이너로 패키징 · 실행

> [!note] 💡 **이 실습의 의미**
> - **왜 하나:** 내 PC에서만 도는 앱을, Kit SDK·확장까지 다 담은 이미지 하나로 묶어 어느 GPU 서버에서나 띄울 수 있게 한다.
> - **실제로는:** 클라우드·사내 서버 배포는 거의 항상 컨테이너 단위다. Isaac ROS 컨테이너와 같은 생각을 이번엔 '배포하는 쪽'에서 해 본 것이다. (보충)
> - **확인한 것:** 5.67 GB 이미지가 만들어지고 컨테이너 안 Kit이 42초에 준비됐다. 다만 브라우저 연결은 수업에서도 미해결이라, '이미지가 뜨는 것'과 '스트리밍이 되는 것'은 따로 확인해야 한다.

```bash
cd ~/nvidia_dli/kit-app-template
time ./repo.sh package --container --name xyz-dt-viewer
# 컨테이너가 띄울 앱은 반드시 xyz.dt_viewer_streaming.kit 선택
./repo.sh launch --container
```

| 항목 | 수업 PC |
| --- | --- |
| 걸린 시간 | 1분 45초 (빌드 후, 바탕 이미지 받아 둔 상태) |
| 바탕 이미지 | `nvcr.io/nvidia/omniverse/ov-base-ubuntu-22:2025.2.0` |
| 결과 | `xyz-dt-viewer:latest` 5.67 GB (압축 1.86 GB) |

- 출력의 대부분은 Dockerfile 14단계와 레이어 내보내기(60초)다. 앱 코드는 작아도 Kit SDK·확장이 든 이미지는 수 GB — 그래서 서버마다 직접 설치하지 않고 레지스트리에서 받아 쓴다.
- 이미지 안에서 하는 일(`tools/containers/Dockerfile.j2`): 앱 패키지를 `/app`에 복사, ubuntu 사용자, entrypoint = `/app/kit/kit /app/apps/xyz.dt_viewer_streaming.kit --no-window ...`.
- `launch --container`는 내부적으로 `docker run --gpus all --network=host ...` + 셰이더 캐시를 docker 볼륨에 둔다. 컨테이너 안 Kit이 42초에 app ready, 호스트 49100 포트 열림.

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

![](../attachments/notion/43747b7cc0d481e6b7c7f9d6e38d5900.png)

그림 — 배포 단계와 OKAS 세션 생명주기

> **읽는 법:** 윗줄은 같은 앱을 내 PC → 컨테이너 → Kubernetes로 옮기는 단계, 아랫줄은 OKAS에서 사용자 한 명이 접속해서 나갈 때까지의 다섯 단계다.
> **알 수 있는 것:** 사용자 입장에서는 링크를 누르고 기다리는 것뿐이지만, 뒤에서는 접속마다 컨테이너가 하나씩 GPU 노드에 떴다가 정리된다. 이미지가 그 단위다.

- `stream.config.json`을 `"source": "stream"`으로 바꾸면 OKAS용 화면(App Server · Stream Server 주소 입력)이 나온다.
- 운영자는 이미지를 레지스트리(예: NGC private registry)에 올리고 OKAS에 "앱 · 버전 · 프로필"로 등록한다. 클러스터 구성(Helm 차트 · GPU Operator)은 과정 범위 밖.
- 처음 접속은 셰이더 캐시 때문에 오래 걸려 재연결 시도 횟수를 늘려야 할 수 있다.

#### 6. DLI 2 리뷰

| 날 | 핵심 | 기억할 것 |
| --- | --- | --- |
| 2주차 1일차 | ROS 2 Bridge, Action Graph로 /cmd_vel 구동 | 같은 토픽이면 같은 소프트웨어가 돈다 |
| 2주차 2일차 | Isaac ROS 4.0 컨테이너, NITROS · TensorRT, SIL | 시뮬레이터 = 센서, 같은 ROS 2 소프트웨어를 그대로 시험 |
| 2주차 3일차 | HIL(인식을 다른 장치로), SDG · 도메인 랜덤화 · YOLO | 병목은 GPU, 합성 데이터의 내용 차이 |
| 2주차 4일차 | Kit App Streaming, 커스텀 메시지, 컨테이너 | 앱은 GPU 서버, 화면은 브라우저, 데이터는 메시지 |

### 환경 메모

| 항목 | 공식 과정 (S-OV-43, 1.5H) | 이 과정 |
| --- | --- | --- |
| 환경 | Azure 외부 클라우드 랩 | 강사·수강생 PC |
| 버전 | — | kit-app-template 107.3 (Isaac Sim 5.1과 같은 Kit 세대) · web-viewer-sample 1.5.2 |
| 외부 데이터 | Power BI · Azure IoT | 브라우저 안 센서 시뮬레이터(`setInterval`) |
| 메시지 | (비공개) | `setPrimColor` / `setPrimColorResult` 직접 설계 |
| Kubernetes | 등록 실습 | 구조 읽기 (클러스터 없음) |
| 컨테이너 스트리밍 | 클라우드에서 동작 | 이미지 · 실행 · 포트까지. 브라우저 연결은 미해결 |

### 이날 배운 것의 의미

- **시뮬레이션을 '보여 주는' 기술:** 지금까지는 시뮬레이터를 내 PC에서 개발·검증·데이터 생성에 썼다. 오늘은 그 결과를 GPU 없는 사람에게 링크 하나로 전달하는 방법을 배웠다. 디지털 트윈이 개발 도구에서 운영 도구로 넘어가는 지점이다.
- **데이터가 3D 장면을 움직인다:** 웹 ↔ Kit 메시지로 외부 값(센서 시뮬레이터)이 물체 색을 바꿨다. 실제 설비·로봇 데이터를 연결하면 '현실을 그대로 비추는 트윈'이 된다. (보충)
- **컨테이너는 과정 전체의 공통 언어:** Isaac ROS·HIL·Kit 앱 모두 컨테이너로 옮겨 다녔다. '어디서나 같은 환경'을 만드는 방법이 로봇·AI 배포의 기본이라는 것을 반복해서 확인했다.
- **DLI 2 정리:** 시뮬레이터 = 센서(SIL) → 인식을 다른 장치로(HIL) → 시뮬레이터 = 데이터 공장(SDG) → 시뮬레이터 = 공유 화면(스트리밍). 한 도구의 역할이 네 가지로 넓어졌고, 다음 DLI 3에서는 시뮬레이터가 로봇을 '학습시키는' 곳이 된다.

---

이 글은 NVIDIA DLI · PinkLAB 수업에서 배운 내용을 내 말로 정리한 학습 기록이다. 그림은 모두 직접 그린 개념도이고, 수치는 수업에서 실행한 결과를 옮겨 적었다.
