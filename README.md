# Imagine Images
Independent static image generation studio. No iframe or hosted inference API. Uses ONNX Runtime Web and the same MiniT2I INT8 model as cfahlgren1/imagine, with a custom UI and compatible tokenizer, seeded noise and image conversion.

## Run
Enable GitHub Pages: Settings > Pages > Deploy from branch > main > root. Use Chrome or Edge with WebGPU and enough memory. Click Load AI model, then enter a prompt and Generate images. First run downloads approximately 313 MB; Cache Storage is used when permitted. Runtime dependencies are loaded from jsDelivr and model weights from Hugging Face. No prompt is sent to those services by the application.

## Features
Prompt, style suffixes, seed, random seed, optional live generation, sequential batches, session gallery, PNG downloads and fullscreen. Native output is 512 x 512. No claimed support for other resolutions or CPU fallback. Browser inference has not yet been hardware-tested in this environment.

## Credits
Model: https://huggingface.co/cfahlgren1/MiniT2I-B-16-MF-compact-webgpu-int8
Original MIT-licensed Imagine engine and tokenizer design: https://huggingface.co/spaces/cfahlgren1/imagine
Upstream model and runtime retain their respective licenses.
