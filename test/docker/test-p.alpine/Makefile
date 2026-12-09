# Local build for test-p.alpine — mirrors .github/workflows/test.yml inputs.
# Run from anywhere: make -C test/docker/test-p.alpine build

ROOT       := $(abspath $(CURDIR)/../../..)
DOCKERFILE := $(CURDIR)/Dockerfile
CONTEXT    := $(ROOT)/test/src
IMAGE      ?= test-p
TAG        ?= local

ARG_01    ?= arg_01_value
ARG_02    ?= arg_02_value
SECRET_01 ?= secret_01_value
SECRET_02 ?= secret_02_value

BUILD = SECRET_01='$(SECRET_01)' SECRET_02='$(SECRET_02)' \
		docker buildx build \
		--file $(DOCKERFILE) \
		--build-arg arg_01='$(ARG_01)' \
		--build-arg arg_02='$(ARG_02)' \
		--secret id=secret_01,env=SECRET_01 \
		--secret id=secret_02,env=SECRET_02 \
		--progress plain

.PHONY: build compliance lint

## Full build (final target, includes compliance stage)
build:
	$(BUILD) --load -t $(IMAGE):$(TAG) $(CONTEXT)

## Run only up to the compliance stage
compliance:
	$(BUILD) --target compliance $(CONTEXT)

lint:
	hadolint $(DOCKERFILE)
