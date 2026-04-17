# syntax=docker/dockerfile:1

# ---------------------------------------------------------------------------
# Build stage — dev variant includes apk and runs as root
# Digest pinned for reproducibility; update via:
#   docker buildx imagetools inspect dhi.io/alpine-base:3.23-dev \
#     --format '{{json .Manifest}}' | jq -r '.digest'
# ---------------------------------------------------------------------------
FROM dhi.io/alpine-base:3.23-dev@sha256:e35752a81a73f4fd664b7217969635e53afb263da7dad4252a37cf220a4b10c4 AS build

RUN apk add --no-cache go=1.23* git

WORKDIR /app

COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -trimpath -o /out/api ./cmd/api

# ---------------------------------------------------------------------------
# Runtime stage — minimal image, no apk, runs as nonroot (UID 65532)
# ---------------------------------------------------------------------------
FROM dhi.io/alpine-base:3.23@sha256:e20d44909ce0684a7b064bf4038dcd83f6dd27c27de7668e144f0ecd17e3e6a5

COPY --from=build /out/api /usr/local/bin/api

USER nonroot
EXPOSE 8080
ENTRYPOINT ["/usr/local/bin/api"]
