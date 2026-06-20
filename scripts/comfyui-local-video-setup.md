# ComfyUI Local Video Setup

This project uses a low-VRAM ComfyUI setup for local AI video tests.

## Hardware

- GPU: NVIDIA RTX 4060 Laptop GPU, 8GB VRAM
- Recommended mode: low VRAM with CPU VAE

## Installed Components

- ComfyUI Manager
- AnimateDiff Evolved
- Stable Diffusion 1.5 checkpoint
- AnimateDiff SD1.5 motion module
- LTX Video 0.9.5 checkpoint

## Model Files

Stable Diffusion 1.5:

```text
F:\AI\ComfyUI_windows_portable_nvidia_cu128\ComfyUI_windows_portable\ComfyUI\models\checkpoints\v1-5-pruned-emaonly-fp16.safetensors
```

AnimateDiff motion module:

```text
F:\AI\ComfyUI_windows_portable_nvidia_cu128\ComfyUI_windows_portable\ComfyUI\models\animatediff_models\mm_sd15_v2.safetensors
```

LTX Video:

```text
F:\AI\ComfyUI_windows_portable_nvidia_cu128\ComfyUI_windows_portable\ComfyUI\models\checkpoints\ltx-video-2b-v0.9.5.safetensors
```

## Startup Mode

The NVIDIA startup script was changed to:

```text
.\python_embeded\python.exe -s ComfyUI\main.py --force-fp16 --lowvram --cpu-vae --windows-standalone-build
```

This lets system memory help with model loading, but it does not turn system memory into real VRAM. Keep test generations small.

## Recommended Test Settings

- Resolution: 320 x 512 for first tests
- Frames: 16
- FPS: 8
- Steps: 8-12
- Batch size: 16 frames
- Sampler: euler
- Scheduler: simple

## Safe Style Prompt

```text
cinematic luxury perfume bottle beside a tall city window at night, neon city lights reflecting on glass, black satin fabric, soft mist, mysterious premium atmosphere, elegant fragrance commercial, slow camera push in, high detail
```

## Negative Prompt

```text
low quality, blurry, bad anatomy, deformed, watermark, logo, text, nude, explicit, flicker, distorted
```

## Output

The first successful local test generated:

```text
midnight_allure_animatediff_test_00001_.mp4
```

