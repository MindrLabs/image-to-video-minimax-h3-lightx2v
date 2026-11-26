[English](README.md) · [한국어](README.ko.md) · [中文](README.zh.md)

# image-to-video-minimax-h3-lightx2v

This service takes a portrait photo and a prompt and returns a video file with sound, made by MiniMaxAI/MiniMax-H3 with the lightx2v/Minimax-h3-Turbo LoRA loaded on top.

![The first-frame photo of a pool-hall scene and a prompt are uploaded in the web UI, the run uses the lightx2v/Minimax-h3-Turbo LoRA workflow, and a video with sound plays of the woman at the pool table moving](docs/images/demo.gif)

## Quick Start

It needs [model-compose](https://github.com/hanyeol/model-compose) 0.4.127 or later.

Install with [uv](https://docs.astral.sh/uv/):

```bash
uv pip install model-compose
```

Or with pip:

```bash
pip install model-compose
```

Clone this repository:

```bash
git clone https://github.com/MindrLabs/image-to-video-minimax-h3-lightx2v
cd image-to-video-minimax-h3-lightx2v
```

Run it:

```bash
model-compose up
```

The API listens on http://localhost:8080/api and the Gradio UI opens at http://localhost:8081.

## Summary

On the H200, the bf16 workflow with the lightx2v/Minimax-h3-Turbo LoRA took a median of 233 seconds per video, shorter than the 449 seconds of the bf16 workflow without the LoRA.

| Machine | Status | Settings | RTF | Peak memory (MiB) |
| :---: | --- | --- | --- | --- |
| H100 | Measured | Turbo LoRA, bf16 | 46.3 | 78446 (VRAM) |
| H200 | Measured | Turbo LoRA, bf16 | 45.1 | 142606 (VRAM) |
| RTX PRO 6000 | Measured | Turbo LoRA, bf16 | 48.9 | 84224 (VRAM) |
| DGX Spark | Measured | Turbo LoRA, int8 | 117 | 88339 (VRAM) |

## Setup

Measured with model-compose 0.4.127. Statistics use 95% intervals, and speed differences under 1.05× are not called.

| Settings | Inputs | Weights | Claim rules |
| :---: | --- | --- | --- |
| Base, bf16 | 3 inputs × 1 repeat | [MiniMaxAI/MiniMax-H3](https://huggingface.co/MiniMaxAI/MiniMax-H3/tree/12253298adb81e36757eabebb81d2ba1c0cc70cc) | — |
| Turbo LoRA, bf16 | 3 inputs × 1 repeat | [MiniMaxAI/MiniMax-H3](https://huggingface.co/MiniMaxAI/MiniMax-H3/tree/12253298adb81e36757eabebb81d2ba1c0cc70cc) + `minimax_h3_fl2v_turbo_8step_v1.0_768p_bf16.safetensors` from [lightx2v/Minimax-h3-Turbo](https://huggingface.co/lightx2v/Minimax-h3-Turbo) | pixels = 768p; fps = 24; duration_sec ≤ 15; duration_sec ≥ 4 |
| Base, int8 | 3 inputs × 1 repeat | [MiniMaxAI/MiniMax-H3](https://huggingface.co/MiniMaxAI/MiniMax-H3/tree/12253298adb81e36757eabebb81d2ba1c0cc70cc) | — |
| Turbo LoRA, int8 | 3 inputs × 1 repeat | [MiniMaxAI/MiniMax-H3](https://huggingface.co/MiniMaxAI/MiniMax-H3/tree/12253298adb81e36757eabebb81d2ba1c0cc70cc) + `minimax_h3_fl2v_turbo_8step_v1.0_768p_bf16.safetensors` from [lightx2v/Minimax-h3-Turbo](https://huggingface.co/lightx2v/Minimax-h3-Turbo) | pixels = 768p; fps = 24; duration_sec ≤ 15; duration_sec ≥ 4 |

## Results

- On the RTX PRO 6000 the bf16 workflow with the LoRA took a median of 253 seconds against 800 seconds for bf16 without it, and on the H100 it took 239 seconds against 522 seconds for bf16 without it.
- On the DGX Spark the int8 workflow with the LoRA took a median of 605 seconds, shorter than the 2773 seconds of int8 without it.
- On the H100 the bf16 workflow with the LoRA took 388 seconds on the pool-hall input alone, longer than the 239 seconds of the shopping-cart input and the 233 seconds of the restroom-mirror input.

### Photo to Video with Sound

Given a portrait photo and a prompt describing motion, camera and sound, the workflows with and without the lightx2v/Minimax-h3-Turbo LoRA each make a short video with sound that starts from that photo as its first frame.

| Claim | Check | Machine | Pass |
| :---: | --- | --- | --- |
| H3-Base produces results at 768p resolution. | Checked by rule | DGX Spark | ✓ |
| H3-Base produces results at 768p resolution. | Checked by rule | H100 | ✓ |
| H3-Base produces results at 768p resolution. | Checked by rule | H200 | ✓ |
| H3-Base produces results at 768p resolution. | Checked by rule | RTX PRO 6000 | ✓ |
| With one input image, the model generates a video that starts from that image as its first frame. | Judged by a person | — | ✓ |
| The output frame rate is 24 FPS. | Checked by rule | DGX Spark | ✓ |
| The output frame rate is 24 FPS. | Checked by rule | H100 | ✓ |
| The output frame rate is 24 FPS. | Checked by rule | H200 | ✓ |
| The output frame rate is 24 FPS. | Checked by rule | RTX PRO 6000 | ✓ |
| Generated video lasts up to 15 seconds. | Checked by rule | DGX Spark | ✓ |
| Generated video lasts up to 15 seconds. | Checked by rule | H100 | ✓ |
| Generated video lasts up to 15 seconds. | Checked by rule | H200 | ✓ |
| Generated video lasts up to 15 seconds. | Checked by rule | RTX PRO 6000 | ✓ |
| Generated video lasts at least 4 seconds. | Checked by rule | DGX Spark | ✓ |
| Generated video lasts at least 4 seconds. | Checked by rule | H100 | ✓ |
| Generated video lasts at least 4 seconds. | Checked by rule | H200 | ✓ |
| Generated video lasts at least 4 seconds. | Checked by rule | RTX PRO 6000 | ✓ |
| The video comes with native stereo audio that belongs to the scene. | Judged by a person | — | ✓ |
| The Turbo LoRA generates video with audio from an input image. | Judged by a person | — | ✓ |

We measured on H100, H200, RTX PRO 6000, DGX Spark. RTF is the processing time divided by the length of the audio or video, so lower is faster. RTF and seconds per call are medians that leave out any call made during other GPU work, quality metrics are means, and peak memory is the highest any call reached.

| Settings | Machine | RTF | Seconds per call | Peak memory (MiB) | aspect_ratio_error | duration_sec | fps | height | pixels | width |
| :---: | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Base, bf16 | H100 | 101 | 522 | 75204 (VRAM) | 0.0156 | 5.17 | 24 | 768 | 1032192 | 1344 |
| Base, bf16 | H200 | 86.8 | 449 | 139858 (VRAM) | 0.0156 | 5.17 | 24 | 768 | 1032192 | 1344 |
| Base, bf16 | RTX PRO 6000 | 155 | 800 | 82652 (VRAM) | 0.0156 | 5.17 | 24 | 768 | 1032192 | 1344 |
| Turbo LoRA, bf16 | H100 | 46.3 | 239 | 78446 (VRAM) | 0.0156 | 5.17 | 24 | 768 | 1032192 | 1344 |
| Turbo LoRA, bf16 | H200 | 45.1 | 233 | 142606 (VRAM) | 0.0156 | 5.17 | 24 | 768 | 1032192 | 1344 |
| Turbo LoRA, bf16 | RTX PRO 6000 | 48.9 | 253 | 84224 (VRAM) | 0.0156 | 5.17 | 24 | 768 | 1032192 | 1344 |
| Base, int8 | DGX Spark | 537 | 2773 | 85071 (VRAM) | 0.0156 | 5.17 | 24 | 768 | 1032192 | 1344 |
| Turbo LoRA, int8 | DGX Spark | 117 | 605 | 88339 (VRAM) | 0.0156 | 5.17 | 24 | 768 | 1032192 | 1344 |

| Metric | Meaning | Better |
| :---: | --- | --- |
| aspect_ratio_error | Relative difference between the output and input aspect ratios | Lower |
| duration_sec | Output video length in seconds | Neither |
| fps | Output video frames per second | Neither |
| height | Output video height in pixels | Neither |
| pixels | Output video width times height | Neither |
| width | Output video width in pixels | Neither |

![Photo to Video with Sound](docs/images/first-frame-to-video-cart.gif)

> Sitting in a shopping cart in a supermarket parking lot under an overcast sky, she sips milk through a straw while her feet in platform Mary Jane shoes and lace socks sway over the edge of the cart. The camera starts at a low angle on her legs and slowly cranes up past her knees, ending at a high angle on her face as she keeps sipping and glances off to the side. Sound: wind gusting across the open lot and a car door shutting in the distance.

![Photo to Video with Sound](docs/images/first-frame-to-video-mirror.gif)

> Standing at a sink in a pink-tiled restroom, she shifts her weight from one platform Mary Jane shoe to the other and taps a heel on the tiles, then lifts one hand to tuck her long black hair behind her ear. The camera starts low on her shoes and slowly tilts up past her black skirt and white shirt, ending on her face reflected in the mirror above the sink. Sound: a slow dripping faucet and the hollow echo of heels clicking on tile.

![Photo to Video with Sound](docs/images/first-frame-to-video-pool.gif)

> Leaning over a pool table in a dim billiard hall, she steadies the cue on her bridged hand, draws it back twice, then strikes the cue ball, which rolls forward and clacks into the other balls. The camera slowly dollies in along the cue from a slightly high angle, then pans with the rolling cue ball. Sound: a sharp clack of colliding balls rolling across the felt, then a ball dropping into a pocket.

## Recommendations

- On the H200, bf16 with the LoRA reaches a peak memory of 142606 MiB, so it is better not to share that GPU with other work.
- To cut waiting time, pick the workflow with the lightx2v/Minimax-h3-Turbo LoRA over the one without it on the same machine, and judge picture quality by looking at the outputs yourself.

## Limitations and What We Did Not Measure

- The time gap between the workflows with and without the LoRA comes from setting medians over 3 inputs side by side, and no statistical test of the speed difference between the two setups was run.
- No checklist item a person judged compares the picture quality of the lightx2v/Minimax-h3-Turbo outputs side by side with outputs made without the LoRA.
- The int8 workflows were measured only on the DGX Spark and the bf16 workflows only on the H200, H100 and RTX PRO 6000, so there is no comparison of bf16 and int8 on the same machine.
- Each input was run 1 time, so the tables do not show how much the time varies when the same input is run again.

### Measurement Conditions

| Item | Detail |
| :---: | --- |
| Constraint | The bf16 workflows were measured with cpu_offload: true, which keeps idle weights in CPU memory between stages; bf16 runs without offload were not measured. |
| Constraint | On the DGX Spark (GB10, 128 GB unified memory), loading the int8 pipeline ran out of memory at pipeline.to() in 7 of 12 attempts, so every load there ran with a loop that dropped the page cache every 0.5-2 seconds, and a successful load took 278-321 s. |
| Constraint | On the H100 80 GB, the bf16 pipeline found no combination of models that fit on the GPU together, so it moved every model to the CPU between stages. |
| Claim rules | Claims with a rule were checked on each machine against the number their source gives. |

### Not Measured

| Subject | Item | Reason |
| :---: | --- | --- |
| H100 vs H200 | RTF | Only 3 inputs were measured on both machines without other GPU work; at least 20 are needed. |
| H100 vs RTX PRO 6000 | RTF | Only 3 inputs were measured on both machines without other GPU work; at least 20 are needed. |
| H200 vs RTX PRO 6000 | RTF | Only 3 inputs were measured on both machines without other GPU work; at least 20 are needed. |
| H100 vs H200 | aspect_ratio_error | Only 3 inputs were scored on both machines; at least 20 are needed. |
| H100 vs RTX PRO 6000 | aspect_ratio_error | Only 3 inputs were scored on both machines; at least 20 are needed. |
| H200 vs RTX PRO 6000 | aspect_ratio_error | Only 3 inputs were scored on both machines; at least 20 are needed. |

### Unchecked Model Card Claims

- The output audio is 32 kHz stereo.
- H3-Context-IR is not included in the open-source release.
- H3-Context-IR is critical to the quality of the final output.
- Dialogue is stable in 11 languages.
- The open-source release runs inference with full attention only.
- H3-Regenerate-2K regenerates a 768p result at 2K resolution.
- The authors plan to improve the visual quality and consistency of FL2VA Turbo.
- Output supports aspect ratios including 21:9, 16:9, 4:3, 1:1, 3:4 and 9:16.

## License

| Covers | License | Commercial use |
| :---: | --- | --- |
| This service | [`LICENSE`](LICENSE) | ✓ |
| MiniMaxAI/MiniMax-H3 weights | [`MODEL_LICENSE`](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE) | ✓ (not in the EU, the UK, South Korea or the US, a separate approval above 20 million US dollars of yearly revenue, and MiniMax H3 shown in the UI) |
| lightx2v/Minimax-h3-Turbo LoRA weights | [`MODEL_LICENSE`](https://huggingface.co/lightx2v/Minimax-h3-Turbo/blob/main/LICENSE) | ✓ (not in the EU, the UK, South Korea or the US, a separate approval above 20 million US dollars of yearly revenue, and MiniMax H3 shown in the UI) |
