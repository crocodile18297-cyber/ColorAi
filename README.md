# ColorAI
Mobile-first manga colorization web app. The model runs locally in the browser with ONNX Runtime Web; images are not uploaded to an inference server.

## Deploy
This repository is configured for GitHub Pages using Actions. In GitHub open Settings → Pages and set Source to **GitHub Actions**. The workflow publishes the root directory on every push to main.

## Model
ColorUNet-Manga-61M by PianoNic, MIT license. The ONNX model is fetched from Hugging Face on first use and cached by the browser where supported. The first download is large (roughly hundreds of MB depending on precision). Inference is performed on the user's device, so there is no server-side request quota; practical speed and capacity depend on the phone/browser.

## Limitations
Automatic colorization is an interpretation, not a reconstruction of official colors. Palette hints are supported; reference-cover conditioning is not yet implemented. WebGPU is preferred; WASM fallback may be slower on phones.
