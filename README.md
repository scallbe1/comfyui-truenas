# ComfyUI for TrueNAS

A containerized ComfyUI environment for TrueNAS SCALE, built for the
persistent-dataset deployment described below. The dependency set covers the
custom-node collection actually installed on the server: current MiniMax H3
video workflows, local-LLM inference through llama-cpp-python, and the
face/segmentation support those workflows use.

## Major Priorities

Ten priorities describe what this environment is built to do and how it is
kept dependable. The activities under each are the real workloads the server
runs today.

1. **Long-form video rendering.** The primary workload is full-length videos:
   a song or script is broken into many 12-second segments, rendered
   sequentially, and stitched into one file without a mid-run human step.
   ComfyUI-H3-Continuum is patched at build time to accept up to 256 chunks
   per run (the upstream limit of 16 covers only short clips), and chunk
   state is stored per run so a completed pass can be resumed or re-cut
   without re-rendering finished segments.
2. **Music-driven character video.** Outfit- and dance-sequence videos are
   driven by an audio track: segment count and timing come from the song, and
   each segment is conditioned on its own outfit/reference stills. The
   Ref2VA + LightX2V 8-step path in the image exists for this activity —
   reference-guided generation at eight sampler steps per segment keeps a
   multi-segment video inside an overnight window on one RTX 3090.
3. **Character and scene consistency.** The same performer across dozens of
   segments relies on reference-image conditioning, face analysis/blending
   (InsightFace and the ReActor-family nodes), and background/scene locks.
   OpenCV, insightface, segment-anything/SAM2, and rembg are in the image for
   this activity and the face/segmentation steps inside the video graphs.
4. **Local-LLM orchestration inside workflows.** Graphs call a local LLM for
   scene planning, prompt authoring, and per-segment direction instead of a
   cloud API: llama-cpp-python compiled with CUDA 13/GPU offload is baked
   into the image, and long prompt caches stay warm for repeated planner
   calls. LLM endpoints are pinned per workflow family so an inference server
   move only requires editing the server once.
5. **Full-run automation without babysitting.** A run is launched headlessly
   (saved workflow, queued through the HTTP API), monitored through the
   queue/history endpoints and output-tree watchers, and fails loudly: every
   run writes to a stamped, dated output folder, and the container supervises
   ComfyUI so the Manager's restart button does not touch the TrueNAS app.
6. **Deployment pinned and boot-independent.** The app runs an immutable
   image tag with `pull_policy: missing`; a boot never depends on the
   registry or DNS. See *Updating the Container*.
7. **Everything mutable lives on datasets.** Models, custom nodes, inputs,
   outputs, user configuration, and the Hugging Face cache are bind-mounted,
   so container replacement loses nothing; image-owned node packs
   (ComfyUI-H3-Continuum) are restored by the entrypoint at every start.
8. **Verified GPU correctness.** CUDA builds are compiled in-image for the
   target SM level and verified at runtime (`llama_cpp` GPU offload true;
   SageAttention kernels for SM 8.6), including after Manager reinstalls a
   node package.
9. **Reproducible builds.** ComfyUI is pinned to an official release tag, the
   exact ComfyUI and H3 commits are recorded under `/opt/`, and CI pushes the
   immutable SHA tag for every Dockerfile change.
10. **Single-edit adoption and rollback.** A new build is adopted by changing
    one image tag in the custom app; rolling back is the same edit in reverse,
    because older immutable tags remain pullable.

## Included Platform

- ComfyUI v0.45.0 with the integrated ComfyUI Manager
- Python 3.12 on Ubuntu 24.04, CUDA 13.0.3 with cuDNN
- PyTorch 2.13.0, Torchvision 0.28.0, Torchaudio 2.11.0 (CUDA 13 builds)
- SageAttention 2.2.0 for SM 8.6
- ONNX Runtime GPU 1.30.0 (GPU distribution only)
- llama-cpp-python 0.3.49 (JamePeng fork), built from source against CUDA 13
  with GPU offload, compiled for SM 8.6
- FFmpeg
- OpenCV (headless), insightface, segment-anything / SAM2, rembg, and the
  Python dependencies of the installed custom nodes
- ComfyUI-H3-Continuum — image-owned, patched at build time for 256-chunk
  long runs

The compute stack supports SM 8.6 (RTX 3090), SM 8.9 (RTX 4090), and
SM 12.0 (RTX 5090-class) GPUs. The reference deployment host is an RTX 3090
on NVIDIA driver 580.173.02. llama-cpp-python is compiled for SM 8.6 only;
change `CMAKE_CUDA_ARCHITECTURES` in its build block for other hardware.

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

`ComfyUI-H3-Continuum` is the exception to dataset-resident nodes: the image
keeps its own patched checkout under `/opt/ComfyUI-H3-Continuum` and exposes
it into `custom_nodes` as a symlink at container start (the build records its
commit in `/opt/h3-continuum-git-commit.txt`). If a real directory of that
name exists in the mounted dataset, the entrypoint moves it to
`/app/ComfyUI/user/custom-node-backups/` and creates the symlink. A warning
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

## Local LLM (llama-cpp-python)

The build uses the JamePeng fork at commit
`34c1bfbce3ad485d31e67039fa9200e6ab49882e`, compiled with:

```text
GGML_CUDA=ON
GGML_BACKEND_DL=OFF
CMAKE_CUDA_ARCHITECTURES=86
```

Expected runtime result, verified from a neutral directory inside the
container:

```text
llama_cpp: 0.3.49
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

    image: ghcr.io/scallbe1/comfyui-truenas:ecefe1e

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

## Accessing ComfyUI

After deployment, open `http://<truenas-ip>:8188`.

## Updating the Container

The deployment pins an **immutable image tag** and uses
`pull_policy: missing`, so a boot never depends on reaching ghcr.io:

- Every CI build pushes `latest` **and** an immutable tag equal to the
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
