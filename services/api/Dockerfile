# syntax=docker/dockerfile:1

# ---------------------------------------------------------------------------
# Build stage — dev variant includes apk and runs as root
# Digest pinned for reproducibility; update via:
#   docker buildx imagetools inspect dhi.io/alpine-base:3.23-dev \
#     --format '{{json .Manifest}}' | jq -r '.digest'
# ---------------------------------------------------------------------------
FROM dhi.io/alpine-base:3.23-dev@sha256:f7b74374e3e07e765ff2dabec26e636b55cb222b4e905b9251405ef47637f9af AS build

RUN apk add --no-cache go=1.23* git

WORKDIR /app

COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -trimpath -o /out/api ./cmd/api

# ---------------------------------------------------------------------------
# Runtime stage — minimal image, no apk, runs as nonroot (UID 65532)
# ---------------------------------------------------------------------------
FROM dhi.io/alpine-base:3.23@sha256:27d91b0ae2dbb1bbf89398f4ee4564a0c7a14a82c34c8cffd3b2687033a9d97a

COPY --from=build /out/api /usr/local/bin/api

USER nonroot
EXPOSE 8080
ENTRYPOINT ["/usr/local/bin/api"]
