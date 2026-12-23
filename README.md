# cloud-backports

cloud-backports publishes container images of older cloud-infrastructure releases that upstream
never published, or no longer publishes. The images are kept runnable for testing against
platforms that still run them.

- **arm64 backports.** These are images that upstream never published for linux/arm64. They are
  built from the exact upstream release source with pinned inputs, so old platform versions run
  natively on Apple Silicon and arm64 CI. Each is published under one multi-arch tag. The arm64
  image is built here. The amd64 image is upstream's official image, carried over by digest and
  not rebuilt.
- **Archives (published).** These are upstream images that have disappeared from their
  registries, preserved unmodified. They are five Spinnaker 1.25.4 service images and the echo
  that the old capture run used (`spinnaker-<service>`, linux/amd64), with the source of their
  GPL/LGPL packages. See [Spinnaker 1.25.4 archive](#spinnaker-1254-archive).

This is a set of reproducible rebuilds of unmodified upstream release source, verified
against pinned hashes, with the upstream licences inside the image.
It is not an official release of any upstream project, a fork, or a patched
version. The upstream projects do not endorse anything here. The images have no new features and
no security fixes. They are old versions, kept runnable for testing against platforms that still
run them.

The first consumer is Mockyard's legacy lane (Kubernetes
1.21, Istio 1.10.6, Argo Rollouts 1.4.1), which used to compile the pilot itself.

## Images

The registry namespace is one variable, `IMAGE_NAMESPACE` in [`registry.env`](registry.env).
Its default is `ghcr.io/aluminous/cloud-backports`. The workflow also honours a repository
variable of the same name.

| Image | Upstream | linux/arm64 | linux/amd64 | Differences from upstream |
|---|---|---|---|---|
| `istio-pilot:1.10.6` | `docker.io/istio/pilot:1.10.6`, Istio 1.10.6, revision `fd053c6165d21105d66dac6e3d0649db2dde5b86` | built here from the release source with Go 1.16.9 and the release ldflags; binary sha256 `b851b0b5af62ea9b57f2ef51b5c7ee31e624d6e4c1f06a3892c5acb778973c44` | upstream image `sha256:689e4fcd118e281ad793c39326562bef63d5a2301dbe0281625a6e64022e19eb`, byte for byte | arm64 only: base `gcr.io/distroless/static-debian12:nonroot` (pinned) instead of Istio's Ubuntu base (no shell, no apt); licences of Istio and of every linked Go module in `/usr/share/doc/istio-pilot/`; OCI labels. Same path (`/usr/local/bin/pilot-discovery`), entrypoint (no `Cmd`), user `1337:1337`, working directory `/`, no exposed ports and no volumes, as upstream, which is what the 1.10 istiod chart relies on. The chart mounts only Secret/emptyDir/token volumes under `/var/run/secrets/` and `/etc/cacerts`. Environment variables: upstream sets `DEBIAN_FRONTEND=noninteractive`, this image sets `SSL_CERT_FILE=/etc/ssl/certs/ca-certificates.crt` (from the base); both have the same `PATH`. Upstream has `/bin/sh` and Ubuntu tools for `kubectl exec` debugging; this image has no shell. |

Other legacy images that upstream has for amd64 only, and their status:

| Upstream image | Status |
|---|---|
| `docker.io/istio/proxyv2:1.10.6` (sidecar and ingress gateway) | **not provided.** It needs an arm64 Envoy 1.18 as well as `pilot-agent`; see [ROADMAP.md](ROADMAP.md). Mockyard runs a selector-compatible placeholder pod, from an image it already has, for the 1.10 ingress gateway on arm64. A placeholder image here would therefore not remove anything the harness builds, so none is published. |
| `docker.io/istio/pilot:1.10.6` | this repository (above) |

`kindest/node:v1.21.14` and `quay.io/argoproj/argo-rollouts:v1.4.1` are not needed here, because
they are already published for arm64.

The published digests of every release are in the `published.yaml` file attached to that
GitHub release.

## Spinnaker 1.25.4 archive

The archive is published as the public GHCR packages
`ghcr.io/aluminous/cloud-backports/spinnaker-<service>` and as the assets of the GitHub release
[`spinnaker-1.25.4`](https://github.com/aluminous/cloud-backports/releases/tag/spinnaker-1.25.4).
The assets are the five archives, the source bundle and `published.yaml`. The checklist in
[BUILDING.md](BUILDING.md#spinnaker-1254-archive-publishing) describes the publishing steps. The
images are upstream's own, saved from `us-docker.pkg.dev/spinnaker-community/docker/` before the
tags were removed. On 2026-11-14 the tags no longer resolved there or at
`gcr.io/spinnaker-marketplace` ([BUILDING.md](BUILDING.md#upstream-check)). Nothing is rebuilt or
modified. Each image keeps its original configuration (its image ID) and every layer byte for
byte. All are linux/amd64 images from a `docker-archive` format source, with an Alpine Linux base
and Alpine's OpenJDK 11.

| Image | Original reference | Archive | Image ID (config digest) | Layers | Base | JVM |
|---|---|---|---|---|---|---|
| `spinnaker-clouddriver:7.3.3-20210322155326` | `us-docker.pkg.dev/spinnaker-community/docker/clouddriver:7.3.3-20210322155326` | 1,598,071,296 bytes, sha256 `39914318…f0ea` | `sha256:48a25fb6fb34…c3b8` | 14 | Alpine 3.12.4 | OpenJDK 11.0.9 |
| `spinnaker-front50:0.26.2-20210216140019` | `…/front50:0.26.2-20210216140019` | 313,381,888 bytes, sha256 `654972c7…2950` | `sha256:7c65eaab9171…001b` | 6 | Alpine 3.11.7 | OpenJDK 11.0.5 |
| `spinnaker-gate:1.21.0-20210215200018` | `…/gate:1.21.0-20210215200018` | 297,417,216 bytes, sha256 `8054ea1a…5825` | `sha256:7c2e8142a3c3…5c00` | 6 | Alpine 3.11.7 | OpenJDK 11.0.5 |
| `spinnaker-orca:2.19.0-20210209140018` | `…/orca:2.19.0-20210209140018` | 323,428,352 bytes, sha256 `0ba1e1a8…1ff7` | `sha256:13efa8585e46…e1b2` | 6 | Alpine 3.11.7 | OpenJDK 11.0.5 |
| `spinnaker-rosco:0.24.0-20210210110018` | `…/rosco:0.24.0-20210210110018` | 568,989,696 bytes, sha256 `3f51c52e…ea09` | `sha256:f12a552b5f96…841c` | 12 | Alpine 3.12.3 | OpenJDK 11.0.9 |

The full values (file sha256, image ID, manifest digest) are pinned in
[`images/spinnaker/1.25.4/inputs.env`](images/spinnaker/1.25.4/inputs.env). The licence and
source facts are in [`images/spinnaker/1.25.4/NOTICE`](images/spinnaker/1.25.4/NOTICE). The
archive does not include deck, fiat, igor, kayenta or the monitoring services of release 1.25.4,
nor the release's own echo, because they are not in the local archives. No registry serves that
echo, 2.16.0-20210208200018.

**Echo is not the release's echo.** `spinnaker-echo:2.15.0-20201009170017` is the echo that
the old real-Spinnaker capture run used, not the one named by the 1.25.4 bill of materials.
Upstream still serves it at `gcr.io/spinnaker-marketplace/echo`, so it is copied from there by
digest with upstream's manifest byte for byte. You can therefore check its digest against gcr.io
for as long as gcr.io serves it. The manifest is
`sha256:6765ce1cdaf16733cf61550d0f7067fb6bc2830e56c6decd90f6499a7f19bdcd` and the image ID is
`sha256:c6ca278c9cc43aa76775110707d75c032261227ecb11f844d6659e0d0a490758`. The image is based on
Debian 10.6 and has gzip layers.

**Source bundle.** The images contain GPL and LGPL packages (Alpine's busybox, bash, OpenJDK
with the Classpath exception; Debian's glibc, gcc, coreutils and more in echo). The
corresponding source is released as `spinnaker-1.25.4-sources.tar` (668 MB, sha256 pinned in
`inputs.env`) next to the images. It covers every package whose licence field names the GPL or
LGPL, and the Debian packages in echo whose licence could not be classified. That is 132 source
packages. [`images/spinnaker/1.25.4/NOTICE`](images/spinnaker/1.25.4/NOTICE) says
what is in the bundle and how it was checked.

For the five archive images the pushed manifest is an OCI manifest over the original,
uncompressed layers. Its digest depends only on the archive and is pinned too.
**Pin by digest.** These are the six references, as in the release's `published.yaml`:

```
ghcr.io/aluminous/cloud-backports/spinnaker-clouddriver:7.3.3-20210322155326@sha256:33f0c306ce74ab06c1e61b2b6d37d494e53d737c7597ddc66adf8a6b28435bd5
ghcr.io/aluminous/cloud-backports/spinnaker-front50:0.26.2-20210216140019@sha256:232ceccad4d556151749e48985ef549d782c1a1ade5081e547a8cc88db99425e
ghcr.io/aluminous/cloud-backports/spinnaker-gate:1.21.0-20210215200018@sha256:a4f9ebe8234e23035e59305edb05f3447aa705dc590834ebd947428261b9e5da
ghcr.io/aluminous/cloud-backports/spinnaker-orca:2.19.0-20210209140018@sha256:a0aecabff105be04d9cd3344dc1b8ea018728c5151483810cff634448da92491
ghcr.io/aluminous/cloud-backports/spinnaker-rosco:0.24.0-20210210110018@sha256:e0c6fc6b5016e7f2c2b60ad1a0e2cf0dc7f44101a15cc2371696d8ed0d466802
ghcr.io/aluminous/cloud-backports/spinnaker-echo:2.15.0-20201009170017@sha256:6765ce1cdaf16733cf61550d0f7067fb6bc2830e56c6decd90f6499a7f19bdcd
```

The packages are public, so you can check them against the pins anonymously:

```bash
scripts/verify-spinnaker.py                    # manifest, config and diff_ids from the registry
scripts/verify-spinnaker.py --blobs            # also download and hash every layer (3.8 GB)
```

The five archives are assets of the GitHub release. The workflow
`.github/workflows/spinnaker-archive.yml` pushed them with the job's own token. Pulling
with Docker Engine, containerd or Kind nodes, and running the containers, has not been tested.
The registry side has been tested with anonymous manifest, config and layer checks. These are
2021 images with unmaintained components. Use them for tests only.

## Pull

```bash
NS=ghcr.io/aluminous/cloud-backports
docker pull $NS/istio-pilot:1.10.6                  # the right architecture for this machine
podman pull --platform linux/arm64 $NS/istio-pilot:1.10.6
```

**Pin by digest, never by tag.** Take `pinned` from the release's `published.yaml`, for example
`ghcr.io/aluminous/cloud-backports/istio-pilot:1.10.6@sha256:<index digest>`, or a single
platform's digest from its `platforms` map. The tag may be re-pointed if the image is rebuilt,
for example after a base image update. A digest never changes. For Helm with the 1.10
chart, use `--set pilot.image=<pinned reference>`. The chart uses a value containing `/` as is.
Leave `global.hub` and `global.tag` alone so sidecar injection keeps the official proxy image.

## Mirror into another registry

All of these copy the whole index (both platforms) and keep the digests:

```bash
SRC=ghcr.io/aluminous/cloud-backports/istio-pilot@sha256:<index digest>
DST=registry.corp.example/mirror/istio-pilot:1.10.6
skopeo copy --all docker://$SRC docker://$DST
crane copy $SRC $DST
docker buildx imagetools create --tag $DST $SRC
regctl image copy $SRC $DST
```

`docker pull` followed by `docker push` copies one platform only. Avoid it for mirroring.

**Across an air gap.** These commands carry the image as one file and preserve the digests:

```bash
skopeo copy --all docker://$SRC oci-archive:istio-pilot-1.10.6.oci.tar   # online side
sha256sum istio-pilot-1.10.6.oci.tar > istio-pilot-1.10.6.oci.tar.sha256
skopeo copy --all oci-archive:istio-pilot-1.10.6.oci.tar docker://$DST    # offline side
# or: crane pull --format=oci $SRC dir/ ; crane push dir/ $DST
```

Mockyard users can also carry it inside a Mockyard bundle (`mockyard bundle export`), which
pins and verifies it like every other image.

## Verify an image against the pinned inputs

```bash
scripts/verify-image.sh --pull ghcr.io/aluminous/cloud-backports/istio-pilot@sha256:<arm64 digest>
```

The script checks the image config (user, entrypoint, working directory). It checks that the
binary's sha256 is `BINARY_SHA256_ARM64` from
[`images/istio-pilot/1.10.6/inputs.env`](images/istio-pilot/1.10.6/inputs.env),
and that `pilot-discovery version` reports 1.10.6, the upstream revision, `Clean` and
`go1.16.9`. The binary is reproducible. Rebuild it yourself ([BUILDING.md](BUILDING.md)) and
compare. Each published image (the index and the arm64 image) carries a GitHub build-provenance
attestation, signed by the CI run that built it. Verify it with
`gh attestation verify oci://ghcr.io/aluminous/cloud-backports/istio-pilot@sha256:<digest> --owner aluminous`.
The workflow skips the attestation steps only while the repository is private, because GitHub
does not offer them there. The amd64 image is upstream's own manifest, with no attestation here.
Compare its digest with `docker.io/istio/pilot:1.10.6` (`crane digest
--platform linux/amd64 docker.io/istio/pilot:1.10.6`).

## Repository layout

```
registry.env                         IMAGE_NAMESPACE: the one place to change the registry
images/istio-pilot/1.10.6/
  inputs.env                         every pin: source, revision, Go builder, base, outputs
  Containerfile                      packaging of the verified binary
  NOTICE                             shipped in the image next to Istio's LICENSE
scripts/
  build-istio-pilot.sh               compile in the pinned Go container, verify, stage context
  image-build.sh                     build the arm64 image from that context
  verify-image.sh                    check an image against the pins
  assemble-index.sh                  publish the multi-arch tag (arm64 here + amd64 upstream)
  write-published.py                 write published.yaml, the digests attached to a release
  push-spinnaker.py                  verify the Spinnaker archives against the pins, push them
  verify-spinnaker.py                check pushed Spinnaker images against the pins (registry API)
  write-published-spinnaker.py       add the Spinnaker images to published.yaml
  inventory-spinnaker.py             read facts (config, OS, JVM, packages) out of the archives
  spinnaker_archive.py               shared code: archive reader, registry client, copy by digest
  build-spinnaker-sources.py         build the source bundle of the GPL/LGPL packages
  create-spinnaker-release.sh        check the files against the pins, create the draft release
  measure-spinnaker-compression.py   what gzip/zstd would save on the layers
  module_tar.py                      save the Go module set as a deterministic tar
images/spinnaker/1.25.4/
  inputs.env                         pins: archive sha256, image ID, manifest digest per service
  packages.tsv                       every apk/dpkg package of the six images, licence class
  NOTICE                             provenance, licence and source facts
.github/workflows/spinnaker-archive.yml  CI: download release assets, push, copy echo, verify, record
.github/workflows/istio-pilot.yml    CI: build on arm64, verify, push, index, attest, record
```

## CI

`.github/workflows/istio-pilot.yml` builds on a native arm64 runner (`ubuntu-24.04-arm`) and
runs the verification. Only on a tag `istio-pilot-1.10.6*` or a manual run does it also push
`istio-pilot:1.10.6-arm64`, assemble `istio-pilot:1.10.6`, attest provenance for both (public
repository only), and attach `published.yaml`, the digests of what was published, to the
release. Pull requests build and verify but never push. Token permissions are per job and minimal.
Actions are pinned by commit SHA.

`.github/workflows/spinnaker-archive.yml` runs only on a tag `spinnaker-1.25.4*` or by hand,
never for a pull request. It downloads the archives and the source bundle from the
release, checks them against the pins and pushes the images to GHCR with the job's own
`GITHUB_TOKEN`. It copies echo from gcr.io by digest, verifies every layer against the pins and
attaches `published.yaml` to the release. It has run on GitHub, where it pushed and verified the
release `spinnaker-1.25.4`.

## Licences

The scripts and docs of this repository are under the MIT licence ([LICENSE](LICENSE)). The images
contain upstream software under its own licences. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
