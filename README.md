# image-build-action-beta
GitHub Action for building semantically tagged docker images from your
repository events (raised PR's and releases) within HDRA Build Kit logic.

## Quickstart
```
name: HDRA CI Build Image Action

on:
  release:
    types:
    - published


permissions:
  contents: read
  packages: write # Required when using ghcr.io

jobs:
  hdra-ci:
    runs-on: ubuntu-latest
    steps:
    - uses: hdraio/image-build-action-beta@v0.1.0
      id: image-build
      with:
        flavour: alpine
        package: test
        context: /src
        docker_root: ./test
```

The action is based on hdra build kit project structure: 
* `docker/test.alpine/` directory with a `Dockerfile` is present in your repository
* specified `Dockerfile` is exepecting context from `./src`
* refer to [example.yml](./test/example.yml)

Full size [quickstart](./quickstart.md) guide is available!

## Useful Commands
Check built image labels directly form registry: 
```
docker buildx imagetools inspect {account_id}.dkr.ecr.{region}.amazonaws.com/{image_name}:{image_tag} \
  --format '{{json .Image.Config.Labels}}'
```

Pull image SLSA Attestation (must be enabled via flag): 
```
docker buildx imagetools inspect {account_id}.dkr.ecr.{region}.amazonaws.com/{image_name}:{image_tag} \
  --format "{{ json .Provenance.SLSA }}"
```

Verify image Cosign signature: 
```
          cosign verify \
            --certificate-identity-regexp "https://github.com/{github_org}/{repository}/.github/workflows/{your_caller_workflow}@{specific_ref or matching regex}$" \
            --certificate-oidc-issuer https://token.actions.githubusercontent.com \
            "{account_id}.dkr.ecr.{region}.amazonaws.com/{image_name}:{image_tag}" 
```

## Test Locally with ACT 
```

act workflow_dispatch -W test/example.yml -s GITHUB_TOKEN="$(gh auth token)" -e event.json \ 
    --env GITHUB_REPOSITORY_OWNER=hdraio \
    --env GITHUB_REPOSITORY=hdraio/image-build-action-beta
```
    
### License

```
Copyright (c) 2025 Oleh B. (hdra.io). All rights reserved.

This project is licensed under the [Business Source License 1.1](./LICENSE).
Free for individuals, non-profits, education and small organizations
(< 25 people and < USD 1M annual revenue). **Any other production use,
including enterprise use, requires a commercial license** — contact
[info@hdra.io](mailto:info@hdra.io).

Each version converts to the Apache License 2.0 four years after its release.

See [quickstart.md](./quickstart.md) for setup and usage.
