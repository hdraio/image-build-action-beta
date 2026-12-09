# syntax=docker/dockerfile:1

# ---------------------------------------------------------------------------
# build: assemble dummy.txt from context file + build args + build secrets
# ---------------------------------------------------------------------------
FROM alpine:3.23 AS build

# Base image is pinned (3.23); per-package apk pins break on branch updates.
# hadolint ignore=DL3018
RUN apk add --no-cache \
    bash \
    make

WORKDIR /app

COPY dummy.txt /app/

ARG arg_01
ARG arg_02

RUN echo "${arg_01}" >> dummy.txt && \
    echo "${arg_02}" >> dummy.txt

RUN --mount=type=secret,id=secret_01,env=SECRET_01 \
    --mount=type=secret,id=secret_02,env=SECRET_02 \
    echo "${SECRET_01}" >> dummy.txt && \
    echo "${SECRET_02}" >> dummy.txt


# compliance: verify exact dummy.txt contents produced from the values passed
#             by .github/workflows/test.yml (build_args / build_secrets)
FROM build AS compliance
WORKDIR /app

COPY --from=build /app/dummy.txt /app/
RUN cat dummy.txt

RUN printf '%s\n' \
        'Hello_World' \
        'arg_01_value' \
        'arg_02_value' \
        'secret_01_value' \
        'secret_02_value' \
        > /tmp/dummy.expected && \
    if diff -u /tmp/dummy.expected /app/dummy.txt; then \
        echo 'compliance: dummy.txt OK' > /tmp/compliance.ok; \
    else \
        echo 'compliance: dummy.txt content mismatch' >&2; \
        exit 1; \
    fi

# final: build final image with both files
# TODO: Add labels, verify after build step
FROM build 

COPY --from=compliance /tmp/compliance.ok /app/compliance.ok
COPY --from=build /app/dummy.txt /app/
COPY  /app/dummy.assert /app/

WORKDIR /usr/local/bin/
