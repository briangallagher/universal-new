IMAGE_REPO ?= quay.io/bgallagher/universal-image
PREP_IMAGE_REPO ?= quay.io/bgallagher/universal-image-prep
PLATFORMS ?= linux/amd64
PREP_TAG ?= v0.3.0-prep
FINAL_TAG ?= v0.3.0
BUILDER ?= universal-builder
PUSH ?= true

ROOT := $(abspath $(dir $(lastword $(MAKEFILE_LIST)))/..)
CTX  := $(ROOT)

.PHONY: builder ensure-builder
builder: ensure-builder

ensure-builder:
	@if ! docker buildx ls | grep -q "$(BUILDER)"; then \
	  echo "[buildx] creating builder $(BUILDER)"; \
	  docker buildx create --use --name $(BUILDER) >/dev/null 2>&1 || docker buildx use $(BUILDER); \
	else \
	  docker buildx use $(BUILDER); \
	fi

.PHONY: build-prep push-prep
build-prep: builder
	@echo "[prep] Building $(PREP_IMAGE_REPO):$(PREP_TAG) from $(CTX)"; \
	if [ "$(PUSH)" = "true" ]; then \
	  docker buildx build \
	    --platform $(PLATFORMS) \
	    -t $(PREP_IMAGE_REPO):$(PREP_TAG) \
	    -f $(ROOT)/2-parts/Dockerfile.prep \
	    --provenance=true --sbom=true \
	    --push \
	    $(CTX); \
	else \
	  docker buildx build \
	    --platform $(PLATFORMS) \
	    -t $(PREP_IMAGE_REPO):$(PREP_TAG) \
	    -f $(ROOT)/2-parts/Dockerfile.prep \
	    --output=type=docker,dest=- \
	    $(CTX) | docker load; \
	fi

.PHONY: build-final push-final
build-final: builder
	@echo "[final] Building $(IMAGE_REPO):$(FINAL_TAG) FROM $(PREP_IMAGE_REPO):$(PREP_TAG)"; \
	if [ "$(PUSH)" = "true" ]; then \
	  docker buildx build \
	    --platform $(PLATFORMS) \
	    -t $(IMAGE_REPO):$(FINAL_TAG) \
	    -f $(ROOT)/2-parts/Dockerfile.mamba-dev \
	    --build-arg PREP_IMAGE=$(PREP_IMAGE_REPO):$(PREP_TAG) \
	    --provenance=true --sbom=true \
	    --push \
	    $(CTX); \
	else \
	  docker buildx build \
	    --platform $(PLATFORMS) \
	    -t $(IMAGE_REPO):$(FINAL_TAG) \
	    -f $(ROOT)/2-parts/Dockerfile.mamba-dev \
	    --build-arg PREP_IMAGE=$(PREP_IMAGE_REPO):$(PREP_TAG) \
	    --output=type=docker,dest=- \
	    $(CTX) | docker load; \
	fi

.PHONY: build-all
build-all: build-prep build-final

.PHONY: local-prep local-final
local-prep:
	@$(MAKE) build-prep PUSH=false

local-final:
	@$(MAKE) build-final PUSH=false

.PHONY: clean
clean:
	@echo "[clean] nothing to do (images live in your docker registry/cache)"


