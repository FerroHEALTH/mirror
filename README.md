<!-- SPDX-FileCopyrightText: Cadasto B.V. -->
<!-- SPDX-License-Identifier: BUSL-1.1 -->

# FerroHEALTH mirror

This repository copies the Docker Hub images that the FerroHEALTH products
pull in their tests and CI to the GitHub Container Registry. Docker Hub
refuses anonymous pulls past its rate limit, and a shared CI runner meets
that limit, so a pull from Docker Hub fails a CI run that has nothing wrong
with it. A pull from `ghcr.io` does not meet that limit.

## What it mirrors

Each `images/<name>/Dockerfile` holds one line, `FROM <image>:<tag>@sha256:<digest>`,
naming a Docker Hub image. The workflow publishes it under the same Docker
Hub path, tag and digest:

| Source | Mirror |
|---|---|
| `postgres:19.0` | `ghcr.io/ferrohealth/mirror/postgres:19.0` |
| `postgres:18.7` | `ghcr.io/ferrohealth/mirror/postgres:18.7` |
| `ehrbase/ehrbase:2.40.0` | `ghcr.io/ferrohealth/mirror/ehrbase/ehrbase:2.40.0` |
| `ehrbase/ehrbase-v2-postgres:16.2` | `ghcr.io/ferrohealth/mirror/ehrbase/ehrbase-v2-postgres:16.2` |
| `versity/versitygw:v1.12.0` | `ghcr.io/ferrohealth/mirror/versity/versitygw:v1.12.0` |
| `rhysd/actionlint:1.7.12` | `ghcr.io/ferrohealth/mirror/rhysd/actionlint:1.7.12` |
| `moby/buildkit:v0.35.2` | `ghcr.io/ferrohealth/mirror/moby/buildkit:v0.35.2` |
| `hadolint/hadolint:v2.16.1` | `ghcr.io/ferrohealth/mirror/hadolint/hadolint:v2.16.1` |
| `nginx:1.30.9-alpine` | `ghcr.io/ferrohealth/mirror/nginx:1.30.9-alpine` |
| `caddy:2.11.9-alpine` | `ghcr.io/ferrohealth/mirror/caddy:2.11.9-alpine` |

`bash scripts/images.sh list` prints every source with its mirror reference.
A product pulls a mirror by tag and digest, so the image it runs is the one
the source names.

## How it works

`.github/workflows/mirror-images.yml` runs `scripts/images.sh copy` on a push
to `main` that changes a source, and on dispatch. The script copies every
platform of each image with `skopeo copy --all --preserve-digests`, then reads
the manifest back and fails when its digest differs from the source's. A pull
request runs the checks and copies nothing.

## Refreshing an image

1. Dependabot proposes a new tag and digest for a source each week. A
   PostgreSQL major version is never proposed: moving to it changes what a
   product tests against, so you edit the `FROM` line by hand.
2. Merge the bump. The workflow copies the new image to `ghcr.io`.
3. Move the product's pin to the new mirror reference in its own pull
   request.

To add an image, add `images/<name>/Dockerfile` with its pinned `FROM` line.
A new package starts private on `ghcr.io`: an organisation owner makes it
public once the first copy lands.

`bash scripts/images.sh --self-test` proves the script's refusals: a source
without a tag or digest, on another registry, with two `FROM` lines or a
flag, and two sources on one mirror tag.

## Licence

The repository's own files are under the Business Source License 1.1
(`LICENSE`, `NOTICE`), Licensor Cadasto B.V. The images it copies keep their
own projects' licences.
