# syntax=docker/dockerfile:1

# ---------------------------------------------------------------------------
# Build stage — dev variant includes apk and runs as root
# Digest pinned for reproducibility; update via:
#   docker buildx imagetools inspect dhi.io/alpine-base:3.23-dev \
#     --format '{{json .Manifest}}' | jq -r '.digest'
# ---------------------------------------------------------------------------
FROM dhi.io/alpine-base:3.24-dev@sha256:954a01eddda3aefb289de167b406d5542b8da4b9ae2d7216d67ab68486480284 AS build

RUN apk add --no-cache go=1.23* git

WORKDIR /app

COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -trimpath -o /out/api ./cmd/api

# ---------------------------------------------------------------------------
# Runtime stage — minimal image, no apk, runs as nonroot (UID 65532)
# ---------------------------------------------------------------------------
FROM dhi.io/alpine-base:3.24@sha256:e6195005f66e675a2f532d7041acb85991b485aebced08a9268661957574bc68

COPY --from=build /out/api /usr/local/bin/api

USER nonroot
EXPOSE 8080
ENTRYPOINT ["/usr/local/bin/api"]
