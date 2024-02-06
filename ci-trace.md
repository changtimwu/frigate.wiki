under https://github.com/changtimwu/frigate/blob/dev/.github/workflows/ci.yml

```yaml
jobs:
  amd64_build:
    runs-on: ubuntu-latest
    name: AMD64 Build
    steps:
      - name: Check out code
        uses: actions/checkout@v4
      - name: Set up QEMU and Buildx
        id: setup
        uses: ./.github/actions/setup
        with:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
      - name: Build and push amd64 standard build
```

## Inside jobs
### Job `arm64_build`
there are 4 steps.
* Check out code
* Set up QEMU and Buildx
* Build and push amd64 standard build
* Build and push TensorRT (x86 GPU)
the main execution of the step `Build and push amd64 standard build`
```yaml
      - name: Build and push amd64 standard build
        uses: docker/build-push-action@v5
        with:
          context: .
          file: docker/main/Dockerfile
          push: true
          platforms: linux/amd64
          target: frigate
          tags: ${{ steps.setup.outputs.image-name }}-amd64
          cache-from: type=registry,ref=${{ steps.setup.outputs.cache-name }}-amd64
```

### Job `assemble_default_build`
* [this job](https://github.com/changtimwu/frigate/blob/dev/.github/workflows/ci.yml#L145) mainly pushes to ghcr.


### actions references
* action log: https://github.com/changtimwu/frigate/actions/runs/7796887193
* package: https://github.com/changtimwu/frigate/pkgs/container/frigate/175325157?tag=ovedge-76237da-amd64
* package: the latest openvino 2023.3 package
```
docker pull ghcr.io/changtimwu/frigate:ovedge-587ec79
```


### OpenVINO related in CI
* [installing openvino](https://github.com/changtimwu/frigate/actions/runs/7796887193/job/21262397796#step:4:1755) according to [requirements-ov.txt]





