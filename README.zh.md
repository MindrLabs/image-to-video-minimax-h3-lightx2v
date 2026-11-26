[English](README.md) · [한국어](README.ko.md) · [中文](README.zh.md)

# image-to-video-minimax-h3-lightx2v

本服务接收一张人物照片和提示词，在 MiniMaxAI/MiniMax-H3 上加载 lightx2v/Minimax-h3-Turbo LoRA，生成带声音的视频文件。

![在网页界面上传台球厅场景的首帧照片并填入提示词，用 lightx2v/Minimax-h3-Turbo LoRA 工作流运行后，播放一段台球桌前女子动起来的有声视频](docs/images/demo.gif)

## 快速开始

需要 [model-compose](https://github.com/hanyeol/model-compose) 0.4.127 或更高版本。

使用 [uv](https://docs.astral.sh/uv/) 安装：

```bash
uv pip install model-compose
```

或使用 pip 安装：

```bash
pip install model-compose
```

克隆此仓库：

```bash
git clone https://github.com/MindrLabs/image-to-video-minimax-h3-lightx2v
cd image-to-video-minimax-h3-lightx2v
```

运行：

```bash
model-compose up
```

API 地址为 http://localhost:8080/api ，Gradio 界面地址为 http://localhost:8081 。

## 摘要

在 H200 上，加载 lightx2v/Minimax-h3-Turbo LoRA 的 bf16 工作流生成一个视频的中位数耗时 233 秒，短于不加载 LoRA 的 bf16 工作流的 449 秒。

| 设备 | 状态 | 设置 | RTF | 峰值内存（MiB） |
| :---: | --- | --- | --- | --- |
| H100 | 已测量 | Turbo LoRA, bf16 | 46.3 | 78446（VRAM） |
| H200 | 已测量 | Turbo LoRA, bf16 | 45.1 | 142606（VRAM） |
| RTX PRO 6000 | 已测量 | Turbo LoRA, bf16 | 48.9 | 84224（VRAM） |
| DGX Spark | 已测量 | Turbo LoRA, int8 | 117 | 88339（VRAM） |

## 测量环境

使用 model-compose 0.4.127 测量。统计使用 95% 置信区间，低于 1.05× 的速度差异不作判定。

| 设置 | 输入 | 权重 | 声明判定规则 |
| :---: | --- | --- | --- |
| 基础模型, bf16 | 3 个输入 × 1 次重复 | [MiniMaxAI/MiniMax-H3](https://huggingface.co/MiniMaxAI/MiniMax-H3/tree/12253298adb81e36757eabebb81d2ba1c0cc70cc) | — |
| Turbo LoRA, bf16 | 3 个输入 × 1 次重复 | [MiniMaxAI/MiniMax-H3](https://huggingface.co/MiniMaxAI/MiniMax-H3/tree/12253298adb81e36757eabebb81d2ba1c0cc70cc) + 来自 [lightx2v/Minimax-h3-Turbo](https://huggingface.co/lightx2v/Minimax-h3-Turbo) 的 `minimax_h3_fl2v_turbo_8step_v1.0_768p_bf16.safetensors` | pixels = 768p; fps = 24; duration_sec ≤ 15; duration_sec ≥ 4 |
| 基础模型, int8 | 3 个输入 × 1 次重复 | [MiniMaxAI/MiniMax-H3](https://huggingface.co/MiniMaxAI/MiniMax-H3/tree/12253298adb81e36757eabebb81d2ba1c0cc70cc) | — |
| Turbo LoRA, int8 | 3 个输入 × 1 次重复 | [MiniMaxAI/MiniMax-H3](https://huggingface.co/MiniMaxAI/MiniMax-H3/tree/12253298adb81e36757eabebb81d2ba1c0cc70cc) + 来自 [lightx2v/Minimax-h3-Turbo](https://huggingface.co/lightx2v/Minimax-h3-Turbo) 的 `minimax_h3_fl2v_turbo_8step_v1.0_768p_bf16.safetensors` | pixels = 768p; fps = 24; duration_sec ≤ 15; duration_sec ≥ 4 |

## 结果

- 在 RTX PRO 6000 上，加载 LoRA 的 bf16 工作流中位数耗时 253 秒，短于不加载 LoRA 的 bf16 的 800 秒；在 H100 上也耗时 239 秒，短于不加载 LoRA 的 bf16 的 522 秒。
- 在 DGX Spark 上，加载 LoRA 的 int8 工作流中位数耗时 605 秒，短于不加载 LoRA 的 int8 的 2773 秒。
- 在 H100 上，加载 LoRA 的 bf16 工作流只有台球厅输入耗时 388 秒，长于购物车输入的 239 秒和洗手间镜子输入的 233 秒。

### 单张照片生成有声视频

输入一张人物照片和描述动作、镜头与声音的提示词后，加载与不加载 lightx2v/Minimax-h3-Turbo LoRA 的工作流都会以该照片为首帧生成一段带声音的短视频。

| 声明 | 核对方式 | 设备 | 通过 |
| :---: | --- | --- | --- |
| H3-Base 以 768p 分辨率生成结果。 | 规则判定 | DGX Spark | ✓ |
| H3-Base 以 768p 分辨率生成结果。 | 规则判定 | H100 | ✓ |
| H3-Base 以 768p 分辨率生成结果。 | 规则判定 | H200 | ✓ |
| H3-Base 以 768p 分辨率生成结果。 | 规则判定 | RTX PRO 6000 | ✓ |
| 输入一张图像时，模型生成以该图像为首帧的视频。 | 人工判定 | — | ✓ |
| 输出帧率为 24 FPS。 | 规则判定 | DGX Spark | ✓ |
| 输出帧率为 24 FPS。 | 规则判定 | H100 | ✓ |
| 输出帧率为 24 FPS。 | 规则判定 | H200 | ✓ |
| 输出帧率为 24 FPS。 | 规则判定 | RTX PRO 6000 | ✓ |
| 生成的视频最长 15 秒。 | 规则判定 | DGX Spark | ✓ |
| 生成的视频最长 15 秒。 | 规则判定 | H100 | ✓ |
| 生成的视频最长 15 秒。 | 规则判定 | H200 | ✓ |
| 生成的视频最长 15 秒。 | 规则判定 | RTX PRO 6000 | ✓ |
| 生成的视频最短 4 秒。 | 规则判定 | DGX Spark | ✓ |
| 生成的视频最短 4 秒。 | 规则判定 | H100 | ✓ |
| 生成的视频最短 4 秒。 | 规则判定 | H200 | ✓ |
| 生成的视频最短 4 秒。 | 规则判定 | RTX PRO 6000 | ✓ |
| 视频自带与场景相符的原生立体声。 | 人工判定 | — | ✓ |
| Turbo LoRA 根据输入图像生成带音频的视频。 | 人工判定 | — | ✓ |

在 H100、H200、RTX PRO 6000、DGX Spark 上进行了测量。RTF 是处理耗时除以音频或视频时长，越低越快。RTF 和每次调用秒数为不计入其他 GPU 任务期间调用的中位数，质量指标为平均值，峰值内存为各调用中的最高值。

| 设置 | 设备 | RTF | 每次调用秒数 | 峰值内存（MiB） | aspect_ratio_error | duration_sec | fps | height | pixels | width |
| :---: | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 基础模型, bf16 | H100 | 101 | 522 | 75204（VRAM） | 0.0156 | 5.17 | 24 | 768 | 1032192 | 1344 |
| 基础模型, bf16 | H200 | 86.8 | 449 | 139858（VRAM） | 0.0156 | 5.17 | 24 | 768 | 1032192 | 1344 |
| 基础模型, bf16 | RTX PRO 6000 | 155 | 800 | 82652（VRAM） | 0.0156 | 5.17 | 24 | 768 | 1032192 | 1344 |
| Turbo LoRA, bf16 | H100 | 46.3 | 239 | 78446（VRAM） | 0.0156 | 5.17 | 24 | 768 | 1032192 | 1344 |
| Turbo LoRA, bf16 | H200 | 45.1 | 233 | 142606（VRAM） | 0.0156 | 5.17 | 24 | 768 | 1032192 | 1344 |
| Turbo LoRA, bf16 | RTX PRO 6000 | 48.9 | 253 | 84224（VRAM） | 0.0156 | 5.17 | 24 | 768 | 1032192 | 1344 |
| 基础模型, int8 | DGX Spark | 537 | 2773 | 85071（VRAM） | 0.0156 | 5.17 | 24 | 768 | 1032192 | 1344 |
| Turbo LoRA, int8 | DGX Spark | 117 | 605 | 88339（VRAM） | 0.0156 | 5.17 | 24 | 768 | 1032192 | 1344 |

| 指标 | 含义 | 更好的方向 |
| :---: | --- | --- |
| aspect_ratio_error | 输出与输入宽高比的相对差 | 越低 |
| duration_sec | 输出视频时长（秒） | 无 |
| fps | 输出视频每秒帧数 | 无 |
| height | 输出视频高度（像素） | 无 |
| pixels | 输出视频宽乘高（像素） | 无 |
| width | 输出视频宽度（像素） | 无 |

![单张照片生成有声视频](docs/images/first-frame-to-video-cart.gif)

> Sitting in a shopping cart in a supermarket parking lot under an overcast sky, she sips milk through a straw while her feet in platform Mary Jane shoes and lace socks sway over the edge of the cart. The camera starts at a low angle on her legs and slowly cranes up past her knees, ending at a high angle on her face as she keeps sipping and glances off to the side. Sound: wind gusting across the open lot and a car door shutting in the distance.

![单张照片生成有声视频](docs/images/first-frame-to-video-mirror.gif)

> Standing at a sink in a pink-tiled restroom, she shifts her weight from one platform Mary Jane shoe to the other and taps a heel on the tiles, then lifts one hand to tuck her long black hair behind her ear. The camera starts low on her shoes and slowly tilts up past her black skirt and white shirt, ending on her face reflected in the mirror above the sink. Sound: a slow dripping faucet and the hollow echo of heels clicking on tile.

![单张照片生成有声视频](docs/images/first-frame-to-video-pool.gif)

> Leaning over a pool table in a dim billiard hall, she steadies the cue on her bridged hand, draws it back twice, then strikes the cue ball, which rolls forward and clacks into the other balls. The camera slowly dollies in along the cue from a slightly high angle, then pans with the rolling cue ball. Sound: a sharp clack of colliding balls rolling across the felt, then a ball dropping into a pocket.

## 建议

- 在 H200 上，加载 LoRA 的 bf16 峰值内存达到 142606 MiB，最好不要让其他任务共用这块 GPU。
- 想缩短等待时间，可在同一台机器上选择加载 lightx2v/Minimax-h3-Turbo LoRA 的工作流而不是不加载的工作流，画质则请自己查看输出后判断。

## 局限与未测量的内容

- 加载与不加载 LoRA 的工作流之间的耗时差距来自并排列出 3 个输入的中位数，没有对两种设置的速度差异做统计判定。
- 人工判定的检查项中，没有一项把 lightx2v/Minimax-h3-Turbo 输出的画质与不加载 LoRA 的输出并排比较。
- int8 工作流只在 DGX Spark 上测量，bf16 工作流只在 H200、H100、RTX PRO 6000 上测量，因此没有在同一台机器上比较 bf16 与 int8 的结果。
- 每个输入只运行了 1 次，因此表中没有显示同一输入再次运行时耗时的波动。

### 测量条件

| 项目 | 内容 |
| :---: | --- |
| 限制 | bf16 工作流在 cpu_offload: true 下测量，各阶段之间空闲的权重留在 CPU 内存中；未测量不卸载的 bf16 运行。 |
| 限制 | 在 DGX Spark（GB10, 128 GB 统一内存）上加载 int8 流水线时，12 次中有 7 次在 pipeline.to() 处内存不足，因此那里的每次加载都同时运行一个每 0.5-2 秒清空一次页缓存的循环，成功加载一次耗时 278-321 s。 |
| 限制 | 在 H100 80 GB 上，bf16 流水线找不到能同时放进 GPU 的模型组合，因此在各阶段之间把所有模型都移到 CPU。 |
| 声明判定规则 | 带规则的声明已在每台设备上与来源给出的数字对照判定。 |

### 未能测量的内容

| 对象 | 项目 | 原因 |
| :---: | --- | --- |
| H100 与 H200 | RTF | 两台机器在没有其他 GPU 任务时都测过的输入只有 3 个，至少需要 20 个。 |
| H100 与 RTX PRO 6000 | RTF | 两台机器在没有其他 GPU 任务时都测过的输入只有 3 个，至少需要 20 个。 |
| H200 与 RTX PRO 6000 | RTF | 两台机器在没有其他 GPU 任务时都测过的输入只有 3 个，至少需要 20 个。 |
| H100 与 H200 | aspect_ratio_error | 两台机器都评分过的输入只有 3 个，至少需要 20 个。 |
| H100 与 RTX PRO 6000 | aspect_ratio_error | 两台机器都评分过的输入只有 3 个，至少需要 20 个。 |
| H200 与 RTX PRO 6000 | aspect_ratio_error | 两台机器都评分过的输入只有 3 个，至少需要 20 个。 |

### 未核实的模型卡声明

- 输出音频为 32 kHz 立体声。
- H3-Context-IR 不包含在开源版本中。
- H3-Context-IR 对最终输出质量至关重要。
- 对白在 11 种语言中保持稳定。
- 开源版本只用 full attention 进行推理。
- H3-Regenerate-2K 将 768p 结果以 2K 分辨率重新生成。
- 作者计划改进 FL2VA Turbo 的画质和一致性。
- 输出支持 21:9、16:9、4:3、1:1、3:4、9:16 等画面比例。

## 许可证

| 适用对象 | 许可证 | 商业使用 |
| :---: | --- | --- |
| 本服务 | [`LICENSE`](LICENSE) | ✓ |
| MiniMaxAI/MiniMax-H3 权重 | [`MODEL_LICENSE`](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE) | ✓（欧盟、英国、韩国和美国除外，年收入超过 2000 万美元须另获授权，界面须标注 MiniMax H3） |
| lightx2v/Minimax-h3-Turbo LoRA 权重 | [`MODEL_LICENSE`](https://huggingface.co/lightx2v/Minimax-h3-Turbo/blob/main/LICENSE) | ✓（欧盟、英国、韩国和美国除外，年收入超过 2000 万美元须另获授权，界面须标注 MiniMax H3） |
