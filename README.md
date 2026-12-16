# Miningpool Observer for Umbrel

This repository builds and publishes the [container image](https://github.com/dennysubke/miningpool-observer-umbrel/pkgs/container/miningpool-observer) for [0xB10C’s Miningpool Observer](https://github.com/0xB10C/miningpool-observer). Each version supports Linux on AMD64 and ARM64. The same image provides the observer daemon and the web dashboard.

For installation and Bitcoin node requirements, see the [Umbrel app](https://github.com/dennysubke/dennys-umbrel-app-store/tree/master/denny-miningpool-observer).

## Verify a build

```sh
docker buildx imagetools inspect ghcr.io/dennysubke/miningpool-observer:$(cat VERSION)
```

The [Dockerfile](Dockerfile) checks the source archive for [upstream commit 56c21194](https://github.com/0xB10C/miningpool-observer/tree/56c211944278d14ef41ab7ce2dd8aebb0c77bae2) against its SHA-256 digest. It builds and tests the Rust workspace with the upstream lockfile. The [patch](first-run.patch) handles a pending UTXO scan on a fresh install and supports isolated regtest comparisons. Mainnet retains its hash validation and address scans.

The [build workflow](.github/workflows/image.yml) runs on native hosts, checks the image metadata, binaries and shared libraries, and publishes one multi-platform index. The OCI source and revision identify this repository and the exact build commit. The upstream revision is stored in `io.github.0xb10c.miningpool-observer.revision`.

## Updating the container

1. Update the source revision, archive checksum and patch as needed. Check the build locally with `docker build -t miningpool-observer:local .`.
2. Commit a new tag in [VERSION](VERSION) with the eight-character upstream revision and an increasing packaging number. A change to this file on `main` starts the build. The workflow can also be started manually on `main`.
3. Check both platforms and the published index digest, then update the consuming app’s image pins and run its Umbrel installation tests. Keep previous versions available for installed clients.

The container includes the upstream [MIT license](LICENSE).
