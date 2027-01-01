# Lumi

**A local-first Android AI client — keep your models on your phone.**

Lumi is a local-first Android AI app. It uses a WebView shell and loads chat models locally on the device. This release redesigns the interface around a pure black-and-white palette, grouped settings, a full-screen sidebar, and a flowing-glow composer.

- Version: v4.3.0
- Authors: LuminXeno and Mou Ren
- Package: `com.localai.glass` (cannot be installed alongside the original app)

## Features

- **On-device chat**: chat models are loaded and run locally on the phone.
- **Model management**: download, select, import, and remove local models inside the app.
- **Local image generation (Beta)**: built-in SD-Turbo ONNX pipeline that generates 512×512 images offline. The first run downloads about 2.5 GB of weights from ModelScope; the models are then cached for later use.
- **WebGPU acceleration**: uses WebGPU when available; falls back to CPU/WASM automatically. GPU acceleration requires WebGPU plus the `shader-f16` feature; the CPU fallback is noticeably slower.
- **Monochrome UI**: black-and-white design, local fonts, grouped settings pages, full-screen sidebar, flowing composer glow, and a custom white glass icon.

## Installation

- Download the APK from the Releases page.
- If a build signed with a different key is already installed, uninstall it first (app data will be removed).
- Before loading the local image model, the app unloads the current chat model to free memory. Keep the page in the foreground during the first model download (about 2.5 GB; Wi-Fi recommended).

## Current limitations

- Local image generation is experimental. Performance, memory use, and compatibility depend on the phone's Android WebView, GPU, and available RAM.
- The GPU path requires WebView support for WebGPU and `shader-f16`; otherwise the app falls back to CPU/WASM, which can be very slow.
- 8 GB+ RAM is recommended for image generation.

## Notes

- This release is based on the original LocalAI Glass v4.3.0 client; keep the original attribution and license when redistributing.
- Image model: `AI-ModelScope/sd-turbo-ort-web` (SD-Turbo), distributed under the Stability AI Non-Commercial Research Community License. Model weights are not bundled in the APK.
- Third-party components include wllama / llama.cpp, ONNX Runtime Web, web-txt2img, and the CLIP tokenizer.
