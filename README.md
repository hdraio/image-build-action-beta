# image-build-action-beta
Image-build composite beta


### Test Locally: 
```

act workflow_dispatch -W  test.yml -s GITHUB_TOKEN="$(gh auth token)" -e event.json \ 
    --env GITHUB_REPOSITORY_OWNER=hdraio \
    --env GITHUB_REPOSITORY=hdraio/image-build-action-beta
