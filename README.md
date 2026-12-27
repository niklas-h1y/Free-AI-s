# Free-AI-s

A lightweight, single-page chat app for running open-source ONNX models locally in your browser with [Transformers.js](https://huggingface.co/docs/transformers.js).

## Run locally

Serve this folder from a local HTTP server (ES modules and `fetch()` do not work reliably from `file://`):

```bash
python -m http.server 8000
```

Open `http://localhost:8000`.

## Publish with GitHub Pages

1. Open this repository on GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch **main** and folder **/(root)**, then click **Save**.
5. Wait for the Pages deployment to finish. Your site will be available at the Pages URL shown in that settings panel.

No build step or package installation is required. The app imports `@huggingface/transformers@4.3.2` from jsDelivr and fetches `models.txt` relative to the deployed page.

## Models

The root `models.txt` file is the model catalog. Each non-comment line uses:

```text
task | model_id | display_label
```

- Lines beginning with `#` and blank lines are ignored.
- Supported tasks in the UI are `text-generation` and `image-text-to-text`.
- Add a model only when its Hugging Face repository contains compatible ONNX weights and supports Transformers.js 4.3.2.
- Use the **Search available models** field to filter the model library, select a result, and press **Download** to fetch it. Selecting a model does not download it automatically.\n- You can also enter any compatible Hugging Face model ID in the **Custom HF model ID** field and press **Download**. Custom IDs default to `text-generation`.

The app prefers WebGPU when available and falls back to WASM. Model files are downloaded from Hugging Face on first use and cached by the browser; storage limits and cache eviction depend on the browser/device. The first download can be large.

## Notes

- Inference runs on the user's device; prompts and attached images are not sent to an application backend by this page.
- A compatible browser, network access for the initial model download, and enough device memory are required.
- Some model repositories have license or access restrictions. Review each model card before use.
