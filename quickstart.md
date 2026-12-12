# Getting Started — HDRA Build Kit (`image-build-action`)

A composite GitHub Action that builds a Docker image with **Buildx** and pushes it
to **GitHub Container Registry (GHCR)** or **Amazon ECR**. It also handles
image tagging, GHA layer caching, build args and BuildKit secrets.

> **License:** Business Source License 1.1. Free for individuals, non-profits,
> education and small organizations (< 25 people and < USD 1M annual revenue).
> Any other production use requires a commercial license — contact
> [info@hdra.io](mailto:info@hdra.io). See [LICENSE](./LICENSE).

---

## 1. Lay out your Dockerfiles

The action finds Dockerfiles by **package name** and **flavour**:

```
<docker_root>/docker/<package>.<flavour>/Dockerfile
```

Example repository:

```
my-service/
├── docker/
│   ├── my-service.alpine/
│   │   └── Dockerfile
│   └── my-service.debian/
│       └── Dockerfile
└── src/
    └── ...
```

| Input         | Default                        | Meaning                                   |
|---------------|--------------------------------|-------------------------------------------|
| `docker_root` | `.`                            | Directory that contains `docker/`         |
| `package`     | repository name                | `<package>` part of the folder name       |
| `flavour`     | `alpine`                       | `<flavour>` part of the folder name       |
| `context`     | `.`                            | Build context passed to `docker buildx`   |

---

## 2. Minimal workflow (GHCR)

Create `.github/workflows/build.yml`:

```yaml
name: Build Image

on:
  release:
    types: [published]
  pull_request:
  push:
    branches: [master]

permissions:
  contents: read
  packages: write       # push to ghcr.io
  id-token: write
  pull-requests: write  # PR build labels (see §6)

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
        with:
          fetch-depth: 0   # full history + tags, needed for automatic tags

      - uses: hdraio/image-build-action-beta@v0.1.0
        id: image
        with:
          checkout: false  # already checked out above with full history
          registry: ghcr
          flavour: alpine
          push: true
```

> **Checkout:** the action checks out the repository itself by default
> (`checkout: true`). That checkout is shallow and has no tags, so automatic
> tags for `pull_request` / `push` always start with `v0.0.0`. To get real
> version tags, check out with `fetch-depth: 0` yourself and set
> `checkout: false`, as above. If you set the `tag` input or only build on
> `release`, the built-in checkout is fine.

The image is published as:

```
ghcr.io/<repository_owner>/<package>:<tag>
```

Authentication uses the job's `GITHUB_TOKEN` automatically. Do not forget the
`packages: write` permission.

---

## 3. Pushing to Amazon ECR

ECR access uses GitHub OIDC, so no static AWS keys are stored in GitHub.

**One-time AWS setup**

1. Add the GitHub OIDC identity provider to your AWS account
   (`token.actions.githubusercontent.com`, audience `sts.amazonaws.com`).
2. Create an IAM role (default name: `github-actions-ecr-access`) that:
   - trusts the OIDC provider for your repository
     (`repo:<owner>/<repo>:*`), and
   - allows ECR push (e.g. `AmazonEC2ContainerRegistryPowerUser`, or a
     narrower policy for your repositories).
3. Create the ECR repository named after your `package`.

**Workflow**

```yaml
permissions:
  contents: read
  id-token: write      # required for OIDC

steps:
  - uses: actions/checkout@v6
    with:
      fetch-depth: 0
  - uses: hdraio/image-build-action-beta@v0.1.0
    with:
      checkout: false
      registry: ecr
      aws_account_id: '123456789012'
      aws_region: eu-central-1
      aws_role: github-actions-ecr-access   # optional, this is the default
      push: true
```

The image is published as:

```
<aws_account_id>.dkr.ecr.<aws_region>.amazonaws.com/<package>:<tag>
```

---

## 4. Image tags

If you do not set `tag`, the action picks one from the triggering event:

| Event            | Tag                                          | Example                        |
|------------------|----------------------------------------------|--------------------------------|
| `release`        | The release tag                              | `v1.4.0`                       |
| `pull_request`   | `<last tag on base>-<pr branch>.<short sha>` | `v1.4.0-feature-login.1a2b3c4d`|
| `push` (branch)  | `<last tag on branch>-<branch>.<short sha>`  | `v1.4.0-master.1a2b3c4d`       |
| `tag` input set  | Your value (overrides all of the above)      | `nightly`                      |

- The last tag is found with `git describe` on the base branch (PRs) or the
  pushed branch (push). This needs full history and tags, so check out with
  `fetch-depth: 0` and set `checkout: false`. Otherwise no tag is found.
- If no tag is found, `v0.0.0` is used and a warning is logged.
- Branch names are made Docker-safe: `/ _ + : . @ $` and spaces become `-`
  (e.g. `release/2.0` → `release-2-0`).

For any other event (`workflow_dispatch`, `schedule`, …), set `tag` explicitly:

```yaml
with:
  tag: ${{ github.sha }}
```

### Building on push

Use `push` to build images from branches that are not tagged yet, for example
every commit on `master` or on release branches before a PR exists:

```yaml
on:
  release:
    types: [published]
  pull_request:
    types: [labeled, unlabeled, synchronize, reopened]
  push:
    branches:
      - master       # image for every master commit, even if not tagged
      - release/*    # release branches, even before a PR is opened

concurrency:
  group: '${{ github.workflow }} @ ${{ github.head_ref || github.ref }}'
  cancel-in-progress: true

permissions:
  contents: read
  id-token: write
  packages: write
  pull-requests: write   # PR build labels

jobs:
  build:
    runs-on: ubuntu-latest
    if: |
      github.event_name == 'push' ||
      github.event_name == 'release' ||
      (github.event_name == 'pull_request' &&
       contains(github.event.pull_request.labels.*.name, 'build'))
    steps:
      - uses: actions/checkout@v6
        with:
          fetch-depth: 0

      - uses: hdraio/image-build-action-beta@v0.1.0
        id: image
        with:
          checkout: false
          registry: ghcr
          push: true
```

Example results for the last tag `v1.4.0`:

| Trigger                         | Image tag                          |
|---------------------------------|------------------------------------|
| push to `master`                | `v1.4.0-master.1a2b3c4d`           |
| push to `release/2.0`           | `v1.4.0-release-2-0.1a2b3c4d`      |
| PR `feature/login` → `master`   | `v1.4.0-feature-login.1a2b3c4d`    |
| release `v1.5.0` published      | `v1.5.0`                           |

Notes:

- **Filter by `branches:`.** Without a filter, pushing a git tag also
  triggers `push` and builds a tag like `v0.0.0-v1-5-0.<sha>`. Build
  tagged versions with the `release` event instead.
- **Avoid duplicate builds.** A commit on a branch that matches `push.branches`
  (e.g. `release/2.0`) and also has an open PR labeled `build` is built twice,
  once per event, with different tags.
- **`cancel-in-progress: true`** cancels an older `master` build when a newer
  commit arrives. Set it to `false` if every commit must get an image.

Every build also receives the build arg `IMAGE_REVISION` with the final tag, so you
can use it inside the Dockerfile:

```dockerfile
ARG IMAGE_REVISION
RUN echo "$IMAGE_REVISION" > /app/VERSION
```

To publish to a custom image name, set `image_name` (fully qualified, without
a tag), e.g. `image_name: ghcr.io/acme/custom-name`.

---

## 5. Image labels

The action adds these [OCI labels](https://github.com/opencontainers/image-spec/blob/main/annotations.md)
to every image:

| Label                                 | Value                         |
|---------------------------------------|-------------------------------|
| `org.opencontainers.image.vendor`     | Repository owner              |
| `org.opencontainers.image.source`     | `<owner>/<repo>`              |
| `org.opencontainers.image.version`    | Image tag (see §4)            |
| `org.opencontainers.image.revision`   | Short commit SHA (8 chars)    |

Add your own labels with `extra_image_labels`, one `KEY=VALUE` per line. A
label with the same key as a default label overrides it:

```yaml
with:
  extra_image_labels: |
    org.opencontainers.image.description=Main API image
    maintainer=team@example.com
```

Inspect the labels of a built image:

```bash
docker inspect --format '{{ json .Config.Labels }}' <image>:<tag>
```

---

## 6. PR build labels

On `pull_request` events, the action adds a label with the built tag to the PR,
so you can see which image belongs to the PR:

```
hdra:tag:v1.4.0-feature-login.1a2b3c4d
```

- Each new build replaces the previous label, so only the latest tag is shown.
- Labels are created in the repository if missing.
- Labels are limited to 50 characters. Longer tags are shortened, keeping the
  last 8 characters (the short SHA).
- Requires `pull-requests: write` in the workflow `permissions`.

Change the prefix, or turn the feature off with an empty value:

```yaml
with:
  pr_label_prefix: 'img'   # → img:v1.4.0-feature-login.1a2b3c4d
  # pr_label_prefix: ''    # disable PR labels
```

---

## 7. Build args and secrets

Both use newline-separated `KEY=VALUE` pairs.

```yaml
with:
  build_args: |
    NODE_ENV=production
    APP_VERSION=1.2.3
  build_secrets: |
    npm_token=${{ secrets.NPM_TOKEN }}
```

Use them in the Dockerfile:

```dockerfile
ARG NODE_ENV
ARG APP_VERSION

RUN --mount=type=secret,id=npm_token,env=NPM_TOKEN \
    npm ci
```

Secrets are mounted only for the `RUN` step that uses them. They are **not**
stored in image layers. Never pass credentials through `build_args`.

The action always provides one secret, `github_token`, for example to pull private
dependencies from GitHub:

```dockerfile
RUN --mount=type=secret,id=github_token,env=GITHUB_TOKEN \
    git config --global url."https://x-access-token:${GITHUB_TOKEN}@github.com/".insteadOf "https://github.com/"
```

---

## 8. Inputs reference

| Input            | Default                     | Description |
|------------------|-----------------------------|-------------|
| `registry`       | `ghcr`                      | `ghcr` or `ecr` |
| `package`        | repository name             | Package folder / image name |
| `flavour`        | `alpine`                    | Dockerfile flavour |
| `docker_root`    | `.`                         | Directory that contains `docker/` |
| `context`        | `.`                         | Docker build context |
| `tag`            | *(auto, see §4)*            | Explicit image tag |
| `image_name`     | *(derived from registry)*   | Fully-qualified image repository override |
| `push`           | `false`                     | Push the image after build |
| `load`           | `true`                      | Load the image into the runner's Docker |
| `extra_image_labels` | `''`                    | Extra image labels (`KEY=VALUE` per line, see §5) |
| `pr_label_prefix`| `hdra:tag`                  | PR build label prefix, `''` to disable (see §6) |
| `build_args`     | `''`                        | Extra build args (`KEY=VALUE` per line) |
| `build_secrets`  | `''`                        | Extra build secrets (`KEY=VALUE` per line) |
| `checkout`       | `true`                      | Check out `repository`@`ref` before building (shallow, no tags) |
| `repository`     | current repository          | Repository to check out when `checkout: true` |
| `ref`            | current ref                 | Ref to check out when `checkout: true` |
| `github_token`   | `github.token`              | Token for checkout and GHCR login |
| `aws_account_id` | `''`                        | AWS account id (ECR) |
| `aws_region`     | `''`                        | AWS region (ECR) |
| `aws_role`       | `github-actions-ecr-access` | IAM role name to assume (ECR) |

## 9. Outputs

| Output     | Description |
|------------|-------------|
| `image`    | Fully-qualified image repository (no tag) |
| `tag`      | Tag that was built |
| `size`     | Image size. Empty when `load: false` |
| `registry` | Registry that was used (`ghcr` / `ecr`) |

## 10. Permissions

| Permission             | Needed for |
|------------------------|------------|
| `contents: read`       | Checkout |
| `packages: write`      | Push to GHCR |
| `id-token: write`      | ECR login via OIDC |
| `pull-requests: write` | PR build labels (`pull_request` events, unless `pr_label_prefix: ''`) |
| `attestations: write`  | Only if your workflow writes build attestations |

---

## 11. Tips and troubleshooting

- **`Registry … NOT supported`**: `registry` must be exactly `ghcr` or `ecr`.
- **Dockerfile not found**: check the path
  `<docker_root>/docker/<package>.<flavour>/Dockerfile`.
- **`denied` when pushing to GHCR**: add `packages: write` to the workflow
  `permissions`.
- **ECR `Not authorized to perform sts:AssumeRoleWithWebIdentity`**: add
  `id-token: write` and check the role's trust policy for your repository.
- **Empty `size` output**: `load` is set to `false`. Remove it or set
  `load: true`.
- **`Resource not accessible by integration` on PRs**: the PR label step
  needs `pull-requests: write`. Add it, or set `pr_label_prefix: ''`.
- **Slow builds for large images**: `load: true` (the default) exports the
  image into the runner's Docker. Set `load: false` if you only push.
- **Caching**: layers are cached in the GitHub Actions cache per `package`.
  Builds of the same package share the cache automatically.
- **Tag starts with `v0.0.0`** even though the repo has tags: the built-in
  checkout is shallow. Check out with `fetch-depth: 0` and set
  `checkout: false` (see §2).
- **Empty or odd tag on `workflow_dispatch` / `schedule`**: these events
  are not tagged automatically. Set the `tag` input.
- **Build only on demand in PRs**: run the job only when a label is present,
  while still building every push and release:

  ```yaml
  if: github.event_name == 'push' ||
      github.event_name == 'release' ||
      contains(github.event.pull_request.labels.*.name, 'build')
  ```

## 12. Testing locally

You can run the workflow locally with [act](https://github.com/nektos/act):

```bash
act workflow_dispatch -W .github/workflows/test.yml \
  -s GITHUB_TOKEN="$(gh auth token)" -e event.json
```

You can also build the sample Dockerfile without GitHub Actions:

```bash
make -C test/docker/test-p.alpine build
```

---

## Commercial licensing & support

Companies outside the free-use grant need a commercial license. For licensing,
support or custom integrations, contact **[info@hdra.io](mailto:info@hdra.io)**.

Copyright (c) 2025 Oleh B. (hdra.io). All rights reserved.
