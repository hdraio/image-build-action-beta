# image-build-action-beta
Image-build composite beta


### Test Locally: 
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
