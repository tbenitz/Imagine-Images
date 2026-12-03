# Imagine Images

A responsive browser workspace embedding the original [Imagine](https://huggingface.co/spaces/cfahlgren1/imagine) Space by cfahlgren1. Image generation is handled by the upstream app, not a separate API or a reimplementation. The wrapper provides fullscreen, reload and a direct launch fallback.

## GitHub Pages

In Settings → Pages, select Deploy from a branch, main, / (root), then Save. The expected URL is https://tbenitz.github.io/Imagine-Images/.

## Requirements

A WebGPU-capable browser and sufficient GPU/system memory. Initial model downloads require network access. Embedded operation depends on upstream availability and browser security restrictions; use Open original if necessary. Offline operation and GPU inference have not been validated.

## Credit

Original AI studio: cfahlgren1/imagine on Hugging Face. No upstream source or model weights are redistributed by this wrapper.
