# ComfyUI Model Finder — Temporary Colab

Run **ComfyUI** in Google Colab with beginner-friendly model search and downloads.

This notebook helps you search models from **CivitAI** and **Hugging Face**, download them into the correct ComfyUI folders, and open ComfyUI through a temporary public link.

> This notebook is temporary-storage based. It does **not** mount Google Drive by default. When the Colab runtime disconnects or resets, downloaded models are deleted.

---

## Features

- Search and pick models from **CivitAI**
- Search and pick repos/files from **Hugging Face**
- CivitAI version picker, so you can choose the exact version
- Hugging Face full-repo download support
- Hugging Face single-file picker support
- Optional manual model lines for advanced users
- Temporary-only Colab storage
- `--lowvram` option for free Colab T4
- Optional custom nodes:
  - ComfyUI Manager
  - Impact Pack
  - Ultimate SD Upscale
  - GGUF node
- Cloudflare temporary public link for ComfyUI

---

## Notebook

Main notebook:

```text
ComfyUI_Model_Finder_Temporary_Colab.ipynb
```

Recommended repo layout:

```text
.
├── ComfyUI_Model_Finder_Temporary_Colab.ipynb
├── README.md
└── LICENSE
```

Optional Colab badge after uploading to GitHub:

```markdown
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](YOUR_COLAB_LINK_HERE)
```

Replace `YOUR_COLAB_LINK_HERE` with your notebook’s Colab URL.

---

## Quick start

1. Open the notebook in Google Colab.
2. Go to:

   ```text
   Runtime → Change runtime type → Hardware accelerator → T4 GPU → Save
   ```

3. Run the notebook from top to bottom.
4. In **Step 1**, search for a CivitAI or Hugging Face model.
5. Pick the correct model, version, folder, and download mode.
6. Add it to the model list.
7. Run the link-check step.
8. Add tokens only if needed.
9. Download models.
10. Start ComfyUI.
11. Open the generated public link.

If the public ComfyUI link does not load correctly in Firefox, try **Chrome** or another Chromium-based browser.

---

## How to use the model search

### CivitAI

Use CivitAI search when you want checkpoints, LoRAs, VAEs, ControlNet files, or other CivitAI-hosted model files.

You can search by name:

```text
nova anime xl
```

You can also paste a CivitAI model page:

```text
https://civitai.com/models/376130/nova-anime-xl
```

Or paste only the model ID:

```text
376130
```

After searching:

1. Pick the correct model from the dropdown.
2. Pick the correct version.
3. Pick the ComfyUI folder.
4. Click **Add selected model to MODELS**.

The notebook will create a line like:

```text
checkpoints | https://civitai.com/api/download/models/123456 | Model Name — Version Name
```

### Hugging Face

Use Hugging Face search when you want to download either a full repo or a single file.

You can search by name:

```text
z image turbo
```

You can paste a repo URL:

```text
https://huggingface.co/Tongyi-MAI/Z-Image-Turbo
```

Or paste only the repo ID:

```text
Tongyi-MAI/Z-Image-Turbo
```

Then choose one of the Hugging Face modes:

| Mode | Use when | Output format |
|---|---|---|
| Full repo | The model has many folders/files, usually Diffusers-style models | `repo | diffusers | owner/repo | name` |
| Single file | You only need one `.safetensors`, `.gguf`, `.ckpt`, etc. file | `folder | https://huggingface.co/.../resolve/main/file.safetensors | name` |

---

## Advanced manual model lines

Most users should use the search picker.

Advanced users can manually add model lines in the optional manual section.

### Single file format

```text
folder | link | optional name
```

Examples:

```text
checkpoints | https://civitai.com/api/download/models/123456 | My Checkpoint
loras | https://civitai.com/models/599757/example-lora | My LoRA
vae | https://huggingface.co/user/model/resolve/main/vae.safetensors | My VAE
```

### Hugging Face full repo format

```text
repo | folder | owner/repo | optional name
```

Example:

```text
repo | diffusers | Tongyi-MAI/Z-Image-Turbo | Z-Image-Turbo
```

---

## Folder guide

Use the correct folder so ComfyUI can find your models.

| Model type | Folder |
|---|---|
| Full SDXL / Pony / SD1.5 checkpoint | `checkpoints` |
| LoRA / style LoRA / character LoRA | `loras` |
| VAE | `vae` |
| ControlNet | `controlnet` |
| Upscaler | `upscale_models` |
| FLUX / transformer model file | `diffusion_models` |
| Text encoder / CLIP | `text_encoders` |
| GGUF or custom model file | depends on workflow; often `unet`, `diffusion_models`, or custom-node docs |
| Full Diffusers-style Hugging Face repo | `diffusers` |

---

## Tokens

Tokens are optional.

Use a token only when:

- CivitAI blocks the download
- the model requires login
- Hugging Face repo/file is gated or private
- Hugging Face returns an access denied error

Tokens are typed at runtime and are not stored in the notebook by default.

Before publishing this notebook, make sure no personal API keys or tokens are saved in any code cell or output.

---

## Temporary storage warning

This notebook downloads models to Colab’s temporary storage, usually inside:

```text
/content/ComfyUI/models/
```

This means:

- models are deleted when the runtime resets
- models are deleted when the session disconnects for too long
- nothing is saved to Google Drive by default
- large models may fail if Colab does not have enough free disk space

This is intentional for public use.

---

## Browser note

The final ComfyUI link is a temporary browser link.

If it opens but ComfyUI does not fully load, or if the UI gets stuck:

- try **Chrome** or another Chromium-based browser
- disable strict tracking/ad-blocking for the temporary link
- refresh once after ComfyUI is fully started
- restart the ComfyUI step if needed

Some browser/network setups can interfere with real-time web connections used by apps like ComfyUI.

---

## Troubleshooting

### “No GPU found”

Go to:

```text
Runtime → Change runtime type → Hardware accelerator → T4 GPU → Save
```

Then run the GPU check step again.

### Hugging Face repo page error

Do not paste only a repo page as a single file link:

```text
https://huggingface.co/owner/repo
```

For full repos, use repo mode:

```text
repo | diffusers | owner/repo | Model Name
```

For single files, use a file URL containing `/resolve/` or `/blob/`:

```text
vae | https://huggingface.co/owner/repo/resolve/main/file.safetensors | File Name
```

### Model downloads but does not show in ComfyUI

Try:

1. Refresh the ComfyUI model dropdown.
2. Restart ComfyUI from the notebook.
3. Check that you used the correct folder.
4. Check that your workflow supports that model type.

For example, a normal SDXL checkpoint goes in:

```text
models/checkpoints/
```

A full Diffusers-style Hugging Face repo may require a workflow or custom node that knows how to load it.

### Download failed

Common causes:

- wrong link
- gated/private model
- missing token
- not enough disk space
- CivitAI/Hugging Face temporary server issue
- model requires a different workflow or node

Fix the link/token, then run the download step again.

---

## Notes for repo maintainers

Before pushing to GitHub:

- clear all notebook outputs
- remove all personal tokens
- do not include downloaded model files
- do not include generated images unless intended
- add `.ipynb_checkpoints/` to `.gitignore`
- consider adding a license
- test the notebook once in a fresh Colab runtime

Suggested `.gitignore`:

```gitignore
.ipynb_checkpoints/
__pycache__/
*.pyc
.env
*.safetensors
*.ckpt
*.pt
*.pth
*.bin
*.gguf
outputs/
models/
```

---

## Useful links

- ComfyUI: https://github.com/comfyanonymous/ComfyUI
- CivitAI: https://civitai.com/
- Hugging Face Hub docs: https://huggingface.co/docs/huggingface_hub/
- Google Colab: https://colab.research.google.com/

---

## Disclaimer

This project is only a helper notebook for launching ComfyUI and downloading user-selected models.

You are responsible for following the licenses, usage rules, and terms of the models you download from CivitAI, Hugging Face, or any other source.
