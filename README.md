# ComfyUI for TrueNAS

A containerized ComfyUI environment for TrueNAS SCALE, built for the
persistent-dataset deployment described below. The dependency set covers the
custom-node collection actually installed on the server: current MiniMax H3
video workflows, local-LLM inference through llama-cpp-python, and the
face/segmentation support those workflows use.

## Included Platform

- ComfyUI v0.48.0 with integrated ComfyUI Manager 4.6
- Python 3.12 on Ubuntu 24.04, CUDA 13.0.3 with cuDNN
- PyTorch 2.14.1, Torchvision 0.29.1, Torchaudio 2.11.0 (CUDA 13 builds)
- SageAttention 2.2.0 for SM 8.6
- ONNX Runtime GPU 1.30.0 (GPU distribution only)
- llama-cpp-python 0.4.12 (JamePeng fork), built from source against CUDA 13
  with GPU offload, compiled for SM 8.6
- FFmpeg
- OpenCV (headless), insightface, segment-anything / SAM2, rembg, and the
  Python dependencies of the installed custom nodes
- ComfyUI-H3-Continuum v4.0.1 — image-owned, patched at build time for 256-chunk
  long runs

This build targets Linux SM 8.6 (RTX 3090), CUDA 13.0 and the existing
TrueNAS NVIDIA driver baseline (580.173.02). The Spark, SageAttention and
llama-cpp-python components are architecture-specific; other GPUs require
matching packages or a separate build.

## Architecture

Persistent state lives on TrueNAS datasets bind-mounted into the container:

| Dataset | Container path |
| --- | --- |
| `comfyui-models` | `/app/ComfyUI/models` |
| `comfyui-customnodes` | `/app/ComfyUI/custom_nodes` |
| `comfyui-input` | `/app/ComfyUI/input` |
| `comfyui-output` | `/app/ComfyUI/output` |
| `comfyui-user` | `/app/ComfyUI/user` |
| `comfyui-huggingface` | `/opt/huggingface` |

The datasets must be writable by UID/GID 1000. Custom nodes installed through
the Manager live on the mounted dataset and survive container replacement. The
Hugging Face cache mount overrides any cache baked into the image, so
downloads persist across replacements.

`ComfyUI-H3-Continuum` and `ComfyUI-Spark-H3` are exceptions to dataset-resident nodes.
For Continuum, the image
keeps its own patched checkout under `/opt/ComfyUI-H3-Continuum` and exposes
it into `custom_nodes` as a symlink at container start (the build records its
commit in `/opt/h3-continuum-git-commit.txt`). If a real directory of that
name exists in the mounted dataset, the entrypoint moves it to
`/app/ComfyUI/user/custom-node-backups/` and creates the symlink. Spark-H3 is likewise linked from the matching
image-owned installation, backing up a previous checkout in the same folder.
A warning
is printed for any old standalone `ComfyUI-Manager` clone left in the dataset;
this build uses ComfyUI's integrated Manager.

The container supervises the ComfyUI process so the Manager's restart button
restarts ComfyUI without stopping the TrueNAS application.

## MiniMax H3

The image supports workflows combining Ref2VA character/reference images,
H3 image/keyframe guides, previous-video continuation context, MiniMax H3
video and audio latents, reference-aware guide merging, and LightX2V 8-step
Ref2V acceleration. It works with the current versions of:

- ComfyUI-H3-Motion-Context-MultiRef
- ComfyUI-H3-Continuum
- ComfyUI-Spark-H3

Spark-H3 v0.2.1 uses the separate `spark-h3-kitchen` 0.2.37
SM86/CUDA 13 wheel and matching standalone node code, both baked into the
image. It coexists with the official `comfy-kitchen` pinned by ComfyUI.
ComfyUI v0.48.0 is the newest release in the standalone node's documented
compatibility range. Spark-H3 v0.2.2 does not ship a Linux SM86 archive.

### Compatibility decisions (2027-01-01)

- ComfyUI 0.50.0 is available, but the standalone Spark node supports through
  0.48.x; retain its existing workflow node interface until tested.
- PyTorch 2.14.1 is the latest CUDA 13.0 release line; newer releases require
  CUDA 13.2 or later. TorchAudio 2.11.0 uses the stable PyTorch ABI.
- Keep CUDA 13.0.3, NumPy 1.26.4, rembg 2.0.67 and SageAttention 2.2.0
  for compatibility. Keep ONNX Runtime GPU 1.30.0 (the newer 1.32.0
  GPU wheel has a reported regression). Broad Python dependencies are
  resolved at build time under the compute and core constraints.
- H3 Continuum is pinned to v4.0.1 and SAM2 to its audited source commit.

The build requires successful pip dependency validation, required package
imports, CUDA backend metadata checks and a CPU-only ComfyUI HTTP startup
test. This is not a GPU integration test: before switching TrueNAS to a new
image, check NVIDIA GPU access, ONNX CUDA execution, mounted custom-node
imports, and a short representative generation. The previous immutable
image tag remains the rollback target. Other mounted custom nodes are not
changed by this image build.

## Local LLM (llama-cpp-python)

The build uses the JamePeng fork at commit
`d37be540b713f863e6cba1a4c6ff5e8f934379d0`, compiled with:

```text
GGML_CUDA=ON
GGML_BACKEND_DL=OFF
CMAKE_CUDA_ARCHITECTURES=86
```

Expected runtime result (GPU offload must be confirmed on the deployment host):

```text
llama_cpp: 0.4.12
GPU offload: True
```

The compiled backend lives in the image, so recreating the application always
restores the known-good CUDA 13 build — including after the Manager reinstalls
the node package.

## TrueNAS Custom App YAML

Replace `<your-huggingface-token>` if authenticated Hugging Face access is
required. Adjust host paths to your storage layout; keep the container paths.

```yaml
services:
  comfyui:
    deploy:
      resources:
        reservations:
          devices:
            - capabilities:
                - gpu
              count: all
              driver: nvidia

    environment:
      - UID=1000
      - GID=1000
      - PORT=8188
      - HF_TOKEN=<your-huggingface-token>
      - HF_HOME=/opt/huggingface
      - HF_HUB_CACHE=/opt/huggingface/hub
      - HF_HUB_DOWNLOAD_TIMEOUT=600

    image: ghcr.io/scallbe1/comfyui-truenas:619cedf

    ports:
      - "8188:8188"

    privileged: true
    pull_policy: missing

    volumes:
      - /mnt/pool1/comfyui-models:/app/ComfyUI/models
      - /mnt/pool1/comfyui-customnodes:/app/ComfyUI/custom_nodes
      - /mnt/pool1/comfyui-input:/app/ComfyUI/input
      - /mnt/pool1/comfyui-output:/app/ComfyUI/output
      - /mnt/pool1/comfyui-user:/app/ComfyUI/user
      - /mnt/pool1/comfyui-huggingface:/opt/huggingface
```

The example above intentionally retains the previously deployed image tag
until a newer candidate passes validation on the host.

## Accessing ComfyUI

After deployment, open `http://<truenas-ip>:8188`.

## Updating the Container

The deployment pins an **immutable image tag** and uses
`pull_policy: missing`, so a boot never depends on reaching ghcr.io:

- Every successful main-branch CI build pushes `latest` **and** an immutable tag equal to the
  7-character commit SHA (e.g. `fc1b2d7`). Optionally, a
  `workflow_dispatch` run with the `version` input set also publishes a
  readable release tag (e.g. `v1.1`).
- The TrueNAS custom app references the immutable tag. With
  `pull_policy: missing`, docker pulls only when that exact tag is absent
  locally, so the one-time adoption pull happens right when you bump the
  tag — not at an arbitrary boot where DNS or the registry may be
  unreachable.

**To adopt a new build:** change the image line in the custom app's YAML
from the old tag to the new one (`latest` → `fc1b2d7`, `fc1b2d7` → `v1.2`,
...) and save/restart the application. ComfyUI then pulls that tag once and
runs it. Models, custom nodes, input/output, user configuration, and the
Hugging Face cache persist on the datasets across replacement.

Do not point the app at `latest` again: with `pull_policy: missing` a
reused `latest` tag would silently keep running the old image.

The build records the exact ComfyUI Git commit in
`/opt/comfyui-git-commit.txt`. Verify the running version with:

```bash
docker exec -it <container> \
  python3 -c 'from comfyui_version import __version__; print(__version__)'
```
