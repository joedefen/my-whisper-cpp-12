# Whisper.cpp CUDA Dockerized

A reproducible Docker image for [whisper.cpp](https://github.com/ggml-org/whisper.cpp) with NVIDIA CUDA 12, optimized for RTX 30/40/50-series GPUs. Pinned to upstream **v1.9.6** (commit `96ec4d9`); release and Docker tags use the upstream version.

## Performance

On an RTX 3060 Ti, a 54-minute episode at level 2 (`base.en`) takes about 90 seconds with CUDA and about 15 minutes on CPU. An RTX 5060 takes about 53 seconds; RTX 50-series cards need the image's `sm_120` kernels and NVIDIA driver 570 or later.

## Prerequisites

The host needs NVIDIA driver 570 or later, Docker, and the NVIDIA Container Toolkit. Verify GPU passthrough with:

```bash
nvidia-smi
docker run --rm --gpus all nvidia/cuda:12.8.1-base-ubuntu22.04 nvidia-smi
```

The driver lives on the host; updating it needs no image rebuild. Driver 550 prints `forward compatibility was attempted on non supported HW` and falls back to CPU.

## Usage

Pull the image:

```bash
docker pull joedefen/whisper-cuda-12:latest
```

Download a GGML model. Use `ggml-base.en.bin` for English-only, `ggml-large-v3-turbo.bin` for the best accuracy, or see [the model list](https://github.com/ggml-org/whisper.cpp/tree/master/models) for all options:

```bash
mkdir -p my_audio/models
wget -P my_audio/models https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-base.bin
```

Run transcription with the GPU; the `.srt` output is written next to the input audio:

```bash
docker run --gpus all -v $(pwd)/my_audio:/data joedefen/whisper-cuda-12:latest \
  -m /data/models/ggml-base.bin \
  -f /data/audio_sample.wav \
  --output-srt
```

Omit `--gpus all` for CPU-only operation. The image always includes the CPU backend, so it runs on machines without an NVIDIA GPU.

## Verify a published image

`test.sh` smoke-tests the CUDA path (backend loaded and inference on `CUDA0`) and the CPU fallback (no CUDA backend when `--gpus` is omitted). Set `PULL=1` to test the published image rather than a local copy; replace `<tag>` with the release version:

```bash
IMAGE=joedefen/whisper-cuda-12:<tag> PULL=1 ./test.sh
```

`test.sh` prints the image index digest. To compare it with the per-platform manifest digest reported by Docker Hub:

```bash
docker buildx imagetools inspect joedefen/whisper-cuda-12:<tag>
```

## Build locally

```bash
git clone https://github.com/joedefen/my-whisper-cpp-12.git
cd my-whisper-cpp-12
PUSH=0 GIT_TAG=0 ./build.sh
```

`build.sh` reads `WHISPER_VERSION` and `WHISPER_COMMIT` from the `Dockerfile`, builds kernels for Ampere (`sm_86`), Ada (`sm_89`), and Blackwell (`sm_120`), pushes Docker tags, and creates and pushes the matching git tag. Use `PUSH=0 GIT_TAG=0` for a local-only build, `PUSH=0 GIT_PUSH=0` to create the tag locally for review, or `TAG_NAME=vX.Y.Z-cuda12.8` to give a rebuild without a version bump its own git tag.

## Releasing and tagging

The `ARG WHISPER_VERSION` and `ARG WHISPER_COMMIT` lines in the `Dockerfile` are the single source of truth. `./build.sh` creates:

| Kind | Name | Notes |
| --- | --- | --- |
| Git tag | `<version>` | Annotated tag at the built commit |
| Docker | `joedefen/whisper-cuda-12:<version>` | Release tag |
| Docker | `joedefen/whisper-cuda-12:<version>-<short-commit>` | Version plus upstream commit |
| Docker | `joedefen/whisper-cuda-12:latest` | Most recent release |

The image also sets OCI labels (`org.opencontainers.image.version`, `org.opencontainers.image.revision`, `com.joedefen.whisper.version`, `com.joedefen.whisper.commit`); inspect them with:

```bash
docker inspect --format '{{json .Config.Labels}}' joedefen/whisper-cuda-12:latest
```

The git tag is created only after the image builds and pushes successfully. `build.sh` refuses to tag a dirty tree (`ALLOW_DIRTY=1` overrides), aborts if the tag already exists at another commit (use a new `WHISPER_VERSION`, another `TAG_NAME`, or `FORCE_TAG=1`), and skips re-creating a tag that already points at HEAD. Other overrides: `PUSH=0`, `GIT_TAG=0`, `GIT_PUSH=0`, `IMAGE=...`.

## Updating the pinned whisper.cpp version

1. Find the new stable release and its **peeled** commit SHA (whisper.cpp tags are annotated; use the `^{}` line, not the tag object):
```bash
git ls-remote https://github.com/ggml-org/whisper.cpp.git 'refs/tags/vX.Y.Z*'
```
2. Update both `ARG WHISPER_VERSION` and `ARG WHISPER_COMMIT` in the `Dockerfile`.
3. Build and test locally, then publish:
```bash
PUSH=0 GIT_TAG=0 ./build.sh
./test.sh
./build.sh
```

When testing a candidate build under a different image name, override `IMAGE` without a `:tag` suffix; `build.sh` appends the version tag:

```bash
PUSH=0 GIT_TAG=0 IMAGE=joedefen/whisper-cuda-12-candidate ./build.sh
IMAGE=joedefen/whisper-cuda-12-candidate ./test.sh
```

## Configuration

* Base image: `nvidia/cuda:12.8.1-devel-ubuntu22.04` (runtime: `nvidia/cuda:12.8.1-runtime-ubuntu22.04`)
* CUDA architectures: `86;89;120`
* Build: `GGML_CUDA=ON`, `GGML_BACKEND_DL=ON`; tests disabled
* Runtime: `whisper-cli` entrypoint, plus `ffmpeg` and `wget`
* The Dockerfile copies `whisper-cli` and the shared libraries/plugins from `build/bin`; update the `COPY` steps if upstream relocates them

## License

This project inherits the MIT License from whisper.cpp.
