[English](README.md) · [한국어](README.ko.md) · [中文](README.zh.md)

# image-to-video-minimax-h3-lightx2v

인물 사진 한 장과 프롬프트를 받아, MiniMaxAI/MiniMax-H3에 lightx2v/Minimax-h3-Turbo LoRA를 얹어 소리가 든 영상 파일을 만듭니다.

![웹 화면에 당구장 장면의 첫 장면 사진과 프롬프트를 올리고 lightx2v/Minimax-h3-Turbo LoRA 워크플로로 실행하면, 당구대 앞 인물이 움직이는 소리 있는 영상이 재생됩니다](docs/images/demo.gif)

## 빠른 시작

[model-compose](https://github.com/hanyeol/model-compose) 0.4.127 이상이 필요합니다.

[uv](https://docs.astral.sh/uv/)로 설치:

```bash
uv pip install model-compose
```

또는 pip로 설치:

```bash
pip install model-compose
```

이 저장소 클론:

```bash
git clone https://github.com/MindrLabs/image-to-video-minimax-h3-lightx2v
cd image-to-video-minimax-h3-lightx2v
```

실행:

```bash
model-compose up
```

API 주소는 http://localhost:8080/api, Gradio UI 주소는 http://localhost:8081 입니다.

## 요약

H200에서 lightx2v/Minimax-h3-Turbo LoRA를 얹은 bf16 워크플로는 영상 하나를 만드는 데 중앙값 233초 걸려, LoRA 없는 bf16 워크플로의 449초보다 짧았습니다.

| 기기 | 상태 | 설정 | RTF | 최대 메모리(MiB) |
| :---: | --- | --- | --- | --- |
| H100 | 측정 | Turbo LoRA, bf16 | 46.3 | 78446(VRAM) |
| H200 | 측정 | Turbo LoRA, bf16 | 45.1 | 142606(VRAM) |
| RTX PRO 6000 | 측정 | Turbo LoRA, bf16 | 48.9 | 84224(VRAM) |
| DGX Spark | 측정 | Turbo LoRA, int8 | 117 | 88339(VRAM) |

## 측정 환경

model-compose 0.4.127 버전으로 측정했습니다. 통계는 95% 구간을 쓰고 1.05배 미만 속도 차이는 판정하지 않습니다.

| 설정 | 입력 | 가중치 | 주장 판정 규칙 |
| :---: | --- | --- | --- |
| 베이스, bf16 | 입력 3개 × 반복 1회 | [MiniMaxAI/MiniMax-H3](https://huggingface.co/MiniMaxAI/MiniMax-H3/tree/12253298adb81e36757eabebb81d2ba1c0cc70cc) | — |
| Turbo LoRA, bf16 | 입력 3개 × 반복 1회 | [MiniMaxAI/MiniMax-H3](https://huggingface.co/MiniMaxAI/MiniMax-H3/tree/12253298adb81e36757eabebb81d2ba1c0cc70cc) + [lightx2v/Minimax-h3-Turbo](https://huggingface.co/lightx2v/Minimax-h3-Turbo) 저장소의 `minimax_h3_fl2v_turbo_8step_v1.0_768p_bf16.safetensors` | pixels = 768p; fps = 24; duration_sec ≤ 15; duration_sec ≥ 4 |
| 베이스, int8 | 입력 3개 × 반복 1회 | [MiniMaxAI/MiniMax-H3](https://huggingface.co/MiniMaxAI/MiniMax-H3/tree/12253298adb81e36757eabebb81d2ba1c0cc70cc) | — |
| Turbo LoRA, int8 | 입력 3개 × 반복 1회 | [MiniMaxAI/MiniMax-H3](https://huggingface.co/MiniMaxAI/MiniMax-H3/tree/12253298adb81e36757eabebb81d2ba1c0cc70cc) + [lightx2v/Minimax-h3-Turbo](https://huggingface.co/lightx2v/Minimax-h3-Turbo) 저장소의 `minimax_h3_fl2v_turbo_8step_v1.0_768p_bf16.safetensors` | pixels = 768p; fps = 24; duration_sec ≤ 15; duration_sec ≥ 4 |

## 결과

- RTX PRO 6000에서는 LoRA를 얹은 bf16 워크플로가 중앙값 253초 걸려 LoRA 없는 bf16의 800초보다 짧았고, H100에서도 239초 걸려 LoRA 없는 bf16의 522초보다 짧았습니다.
- DGX Spark에서 LoRA를 얹은 int8 워크플로는 중앙값 605초 걸려 LoRA 없는 int8의 2773초보다 짧았습니다.
- H100에서 LoRA를 얹은 bf16 워크플로는 당구장 입력만 388초 걸려 쇼핑 카트 입력의 239초, 화장실 거울 입력의 233초보다 길었습니다.

### 사진 한 장으로 소리 있는 영상

인물 사진 한 장과 동작·카메라·소리를 적은 프롬프트를 넣으면, lightx2v/Minimax-h3-Turbo LoRA를 얹은 워크플로와 LoRA 없는 워크플로가 각각 그 사진을 첫 장면으로 소리 있는 짧은 영상을 만듭니다.

| 주장 | 확인 방법 | 기기 | 통과 |
| :---: | --- | --- | --- |
| H3-Base는 768p 해상도로 결과를 만듭니다. | 규칙 판정 | DGX Spark | ✓ |
| H3-Base는 768p 해상도로 결과를 만듭니다. | 규칙 판정 | H100 | ✓ |
| H3-Base는 768p 해상도로 결과를 만듭니다. | 규칙 판정 | H200 | ✓ |
| H3-Base는 768p 해상도로 결과를 만듭니다. | 규칙 판정 | RTX PRO 6000 | ✓ |
| 입력 이미지 한 장을 넣으면 그 이미지를 첫 장면으로 시작하는 영상을 만듭니다. | 사람 판정 | — | ✓ |
| 출력 프레임 레이트는 24FPS입니다. | 규칙 판정 | DGX Spark | ✓ |
| 출력 프레임 레이트는 24FPS입니다. | 규칙 판정 | H100 | ✓ |
| 출력 프레임 레이트는 24FPS입니다. | 규칙 판정 | H200 | ✓ |
| 출력 프레임 레이트는 24FPS입니다. | 규칙 판정 | RTX PRO 6000 | ✓ |
| 만든 영상은 최대 15초입니다. | 규칙 판정 | DGX Spark | ✓ |
| 만든 영상은 최대 15초입니다. | 규칙 판정 | H100 | ✓ |
| 만든 영상은 최대 15초입니다. | 규칙 판정 | H200 | ✓ |
| 만든 영상은 최대 15초입니다. | 규칙 판정 | RTX PRO 6000 | ✓ |
| 만든 영상은 최소 4초입니다. | 규칙 판정 | DGX Spark | ✓ |
| 만든 영상은 최소 4초입니다. | 규칙 판정 | H100 | ✓ |
| 만든 영상은 최소 4초입니다. | 규칙 판정 | H200 | ✓ |
| 만든 영상은 최소 4초입니다. | 규칙 판정 | RTX PRO 6000 | ✓ |
| 영상에 장면에 맞는 스테레오 소리가 함께 나옵니다. | 사람 판정 | — | ✓ |
| Turbo LoRA는 입력 이미지로 소리가 든 영상을 만듭니다. | 사람 판정 | — | ✓ |

H100, H200, RTX PRO 6000, DGX Spark 기기에서 측정했습니다. RTF는 처리에 걸린 시간을 오디오나 영상 길이로 나눈 값이라 낮을수록 빠릅니다. RTF와 호출당 초는 다른 GPU 작업 중에 한 호출을 뺀 중앙값이고 품질 지표는 평균이며 최대 메모리는 호출 중 가장 높았던 값입니다.

| 설정 | 기기 | RTF | 호출당 초 | 최대 메모리(MiB) | aspect_ratio_error | duration_sec | fps | height | pixels | width |
| :---: | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 베이스, bf16 | H100 | 101 | 522 | 75204(VRAM) | 0.0156 | 5.17 | 24 | 768 | 1032192 | 1344 |
| 베이스, bf16 | H200 | 86.8 | 449 | 139858(VRAM) | 0.0156 | 5.17 | 24 | 768 | 1032192 | 1344 |
| 베이스, bf16 | RTX PRO 6000 | 155 | 800 | 82652(VRAM) | 0.0156 | 5.17 | 24 | 768 | 1032192 | 1344 |
| Turbo LoRA, bf16 | H100 | 46.3 | 239 | 78446(VRAM) | 0.0156 | 5.17 | 24 | 768 | 1032192 | 1344 |
| Turbo LoRA, bf16 | H200 | 45.1 | 233 | 142606(VRAM) | 0.0156 | 5.17 | 24 | 768 | 1032192 | 1344 |
| Turbo LoRA, bf16 | RTX PRO 6000 | 48.9 | 253 | 84224(VRAM) | 0.0156 | 5.17 | 24 | 768 | 1032192 | 1344 |
| 베이스, int8 | DGX Spark | 537 | 2773 | 85071(VRAM) | 0.0156 | 5.17 | 24 | 768 | 1032192 | 1344 |
| Turbo LoRA, int8 | DGX Spark | 117 | 605 | 88339(VRAM) | 0.0156 | 5.17 | 24 | 768 | 1032192 | 1344 |

| 지표 | 뜻 | 좋은 쪽 |
| :---: | --- | --- |
| aspect_ratio_error | 출력과 입력 화면비의 상대 차이 | 낮을수록 |
| duration_sec | 출력 영상 길이(초) | 중립 |
| fps | 출력 영상 초당 프레임 | 중립 |
| height | 출력 영상 세로 픽셀 | 중립 |
| pixels | 출력 영상 가로와 세로를 곱한 픽셀 수 | 중립 |
| width | 출력 영상 가로 픽셀 | 중립 |

![사진 한 장으로 소리 있는 영상](docs/images/first-frame-to-video-cart.gif)

> Sitting in a shopping cart in a supermarket parking lot under an overcast sky, she sips milk through a straw while her feet in platform Mary Jane shoes and lace socks sway over the edge of the cart. The camera starts at a low angle on her legs and slowly cranes up past her knees, ending at a high angle on her face as she keeps sipping and glances off to the side. Sound: wind gusting across the open lot and a car door shutting in the distance.

![사진 한 장으로 소리 있는 영상](docs/images/first-frame-to-video-mirror.gif)

> Standing at a sink in a pink-tiled restroom, she shifts her weight from one platform Mary Jane shoe to the other and taps a heel on the tiles, then lifts one hand to tuck her long black hair behind her ear. The camera starts low on her shoes and slowly tilts up past her black skirt and white shirt, ending on her face reflected in the mirror above the sink. Sound: a slow dripping faucet and the hollow echo of heels clicking on tile.

![사진 한 장으로 소리 있는 영상](docs/images/first-frame-to-video-pool.gif)

> Leaning over a pool table in a dim billiard hall, she steadies the cue on her bridged hand, draws it back twice, then strikes the cue ball, which rolls forward and clacks into the other balls. The camera slowly dollies in along the cue from a slightly high angle, then pans with the rolling cue ball. Sound: a sharp clack of colliding balls rolling across the felt, then a ball dropping into a pocket.

## 추천

- H200에서 LoRA를 얹은 bf16은 최대 메모리가 142606MiB까지 오르니 같은 GPU에 다른 작업을 함께 올리지 않는 편이 낫습니다.
- 기다리는 시간을 줄이려면 같은 기기에서 LoRA 없는 워크플로 대신 lightx2v/Minimax-h3-Turbo LoRA를 얹은 워크플로를 고르되, 화질은 직접 출력을 보고 판단하는 편이 낫습니다.

## 한계와 측정하지 않은 것

- LoRA를 얹은 워크플로와 LoRA 없는 워크플로의 시간 차이는 입력 3개의 중앙값을 나란히 놓은 것이고, 두 설정 사이의 속도 차이를 통계로 판정하지는 않았습니다.
- 사람이 판정한 체크리스트 항목 중에 lightx2v/Minimax-h3-Turbo 출력의 화질을 LoRA 없는 출력과 나란히 비교한 항목은 없습니다.
- int8 워크플로는 DGX Spark에서만, bf16 워크플로는 H200, H100, RTX PRO 6000에서만 쟀으니 같은 기기에서 bf16과 int8을 비교한 결과는 없습니다.
- 입력마다 1번씩만 쟀으니 같은 입력을 다시 돌렸을 때 시간이 얼마나 흔들리는지는 표에 담겨 있지 않습니다.

### 측정 조건

| 항목 | 내용 |
| :---: | --- |
| 제약 | bf16 워크플로는 단계 사이에 쉬는 가중치를 CPU 메모리에 두는 cpu_offload: true로 쟀고, 오프로드 없이 돌린 bf16은 재지 않았습니다. |
| 제약 | DGX Spark(GB10, 128GB 통합 메모리)에서 int8 파이프라인을 불러오다 12번 중 7번 pipeline.to()에서 메모리가 모자랐기 때문에, 그곳의 모든 로드는 0.5-2초마다 페이지 캐시를 비우는 루프를 함께 돌렸고 로드에 성공하는 데 278-321초 걸렸습니다. |
| 제약 | H100 80GB에서 bf16 파이프라인은 GPU에 함께 올릴 수 있는 모델 조합을 찾지 못해 단계 사이마다 모든 모델을 CPU로 옮겼습니다. |
| 주장 판정 규칙 | 규칙이 있는 주장은 기기마다 출처가 밝힌 숫자와 대조해 판정했습니다. |

### 측정하지 못한 것

| 대상 | 항목 | 이유 |
| :---: | --- | --- |
| H100 / H200 | RTF | 두 기기 모두 다른 GPU 작업 없이 잰 입력이 3개뿐이라 최소 20개가 필요합니다. |
| H100 / RTX PRO 6000 | RTF | 두 기기 모두 다른 GPU 작업 없이 잰 입력이 3개뿐이라 최소 20개가 필요합니다. |
| H200 / RTX PRO 6000 | RTF | 두 기기 모두 다른 GPU 작업 없이 잰 입력이 3개뿐이라 최소 20개가 필요합니다. |
| H100 / H200 | aspect_ratio_error | 두 기기 모두 채점한 입력이 3개뿐이라 최소 20개가 필요합니다. |
| H100 / RTX PRO 6000 | aspect_ratio_error | 두 기기 모두 채점한 입력이 3개뿐이라 최소 20개가 필요합니다. |
| H200 / RTX PRO 6000 | aspect_ratio_error | 두 기기 모두 채점한 입력이 3개뿐이라 최소 20개가 필요합니다. |

### 확인하지 않은 모델 카드 주장

- 출력 오디오는 32kHz 스테레오입니다.
- H3-Context-IR은 오픈소스 공개에 들어 있지 않습니다.
- H3-Context-IR이 최종 출력 품질에 결정적입니다.
- 11개 언어로 대사가 안정적입니다.
- 오픈소스 공개판은 full attention으로만 추론합니다.
- H3-Regenerate-2K는 768p 결과를 2K 해상도로 다시 만듭니다.
- 제작자는 FL2VA Turbo의 화질과 일관성을 개선할 계획입니다.
- 출력은 21:9, 16:9, 4:3, 1:1, 3:4, 9:16 등의 화면비를 지원합니다.

## 라이선스

| 대상 | 라이선스 | 상업적 이용 |
| :---: | --- | --- |
| 이 서비스 | [`LICENSE`](LICENSE) | ✓ |
| MiniMaxAI/MiniMax-H3 가중치 | [`MODEL_LICENSE`](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE) | ✓(EU·영국·한국·미국 제외, 연매출 2천만 달러 초과 시 별도 승인, UI에 MiniMax H3 표기) |
| lightx2v/Minimax-h3-Turbo LoRA 가중치 | [`MODEL_LICENSE`](https://huggingface.co/lightx2v/Minimax-h3-Turbo/blob/main/LICENSE) | ✓(EU·영국·한국·미국 제외, 연매출 2천만 달러 초과 시 별도 승인, UI에 MiniMax H3 표기) |
