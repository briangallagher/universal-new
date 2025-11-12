# Split build: prep (with causal-conv1d) and final (mamba-ssm)

This folder provides a two-step build to speed up iteration:
- Dockerfile.prep: Builds the full CUDA/PyTorch stack and compiles causal-conv1d. Push/tag this once.
- Dockerfile.mamba-dev: Starts FROM the prep image and builds the mamba-ssm wheel only.

Why split?
- causal-conv1d is known-good and expensive; keeping it in the base reduces rebuild time.
- mamba-ssm is under active iteration; the final image becomes quick to rebuild.

## Requirements
- Docker with Buildx (Docker Desktop on Mac includes it)
- Logged in to your registry (e.g., `docker login quay.io`)

## Defaults
- IMAGE_REPO: `quay.io/bgallagher/universal-image`
- PREP_TAG: `v0.3.0-prep`
- FINAL_TAG: `v0.3.0`
- PLATFORMS: `linux/amd64`

## Build (prep then final)

Prep (push to registry):

```bash
make -C /Users/briangallagher/dev/workspaces/universal-image/my-universal/2-parts build-prep \
  IMAGE_REPO=quay.io/bgallagher/universal-image PREP_TAG=v0.3.0-prep PLATFORMS=linux/amd64 PUSH=true
```

Final (FROM the prep image; push):

```bash
make -C /Users/briangallagher/dev/workspaces/universal-image/my-universal/2-parts build-final \
  IMAGE_REPO=quay.io/bgallagher/universal-image PREP_TAG=v0.3.0-prep FINAL_TAG=v0.3.0 PLATFORMS=linux/amd64 PUSH=true
```

Local (no push, load into local Docker):

```bash
make -C /Users/briangallagher/dev/workspaces/universal-image/my-universal/2-parts local-prep \
  IMAGE_REPO=quay.io/bgallagher/universal-image PREP_TAG=local-prep

make -C /Users/briangallagher/dev/workspaces/universal-image/my-universal/2-parts local-final \
  IMAGE_REPO=quay.io/bgallagher/universal-image PREP_TAG=local-prep FINAL_TAG=local
```

## Notes
- The prep Dockerfile includes CUDA repos, CUDA 12.8 toolchain, runtime stack, NVIDIA cu12 wheels, and builds `causal-conv1d==1.5.3.post1` from source.
- The final Dockerfile builds `mamba-ssm==2.2.6.post3` from source with `--no-deps`, assuming causal-conv1d and other prerequisites are already present.
- The main `my-universal/Dockerfile` remains as-is for single-file iteration if you prefer.

## Troubleshooting
- NVIDIA repo/network hiccups: We added retry loops and reduced parallel downloads for `dnf`, but transient failures can still occur. Simply re-run the make target; the next attempt should proceed thanks to retries and cache.
- Ensure the builder exists: If you see “Cannot connect to the Docker daemon” or missing builder errors, run:

```bash
docker buildx ls || true
make -C /Users/briangallagher/dev/workspaces/universal-image/my-universal/2-parts builder
```

If Docker Desktop on macOS isn’t running, start it first.


