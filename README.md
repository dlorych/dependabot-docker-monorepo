# docker-monorepo

Dependabot showcase: multiple services sharing the same hardened base image with tag + digest pinning.

## Structure

```
services/
  api/       # REST API — Go static binary
  worker/    # Background processor — Go static binary
  migrate/   # DB migrations — Go static binary
.github/
  dependabot.yml
```

## Base image

All services use [dhi.io/alpine-base](https://hub.docker.com/hardened-images/catalog/dhi/alpine-base/guides):

| Stage   | Image ref                       | User     |
|---------|---------------------------------|----------|
| build   | `dhi.io/alpine-base:3.23-dev`   | root     |
| runtime | `dhi.io/alpine-base:3.23`       | nonroot  |

## Pinning digests

Both tag and digest are pinned in every `FROM` line for fully reproducible builds:

```dockerfile
FROM dhi.io/alpine-base:3.23-dev@sha256:<digest> AS build
FROM dhi.io/alpine-base:3.23@sha256:<digest>
```

To get the current digest for each variant:

```bash
# dev (build stage)
docker buildx imagetools inspect dhi.io/alpine-base:3.23-dev \
  --format '{{json .Manifest}}' | jq -r '.digest'

# runtime (final stage)
docker buildx imagetools inspect dhi.io/alpine-base:3.23 \
  --format '{{json .Manifest}}' | jq -r '.digest'
```

Replace the `sha256:aaa...` and `sha256:bbb...` placeholders in all three Dockerfiles with the values above before committing.

## Dependabot behaviour

`dependabot.yml` uses:

- **`directories`** — points at all three service paths in a single update block; no need for a separate block per service.
- **`groups`** with pattern `dhi.io/alpine-base` — collapses every matching update (across all three directories) into **one PR** instead of three. Both the tag bump and the digest update are included in that single PR.

When Alpine 3.24 ships, Dependabot will open exactly one PR that updates all six `FROM` lines simultaneously.
