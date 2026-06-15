# syntax=docker/dockerfile:1

# ---------------------------------------------------------------------------
# Build stage
# ---------------------------------------------------------------------------
FROM dhi.io/alpine-base:3.24-dev@sha256:954a01eddda3aefb289de167b406d5542b8da4b9ae2d7216d67ab68486480284 AS build

RUN apk add --no-cache go=1.23* git

WORKDIR /app

COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -trimpath -o /out/worker ./cmd/worker

# ---------------------------------------------------------------------------
# Runtime stage
# ---------------------------------------------------------------------------
FROM dhi.io/alpine-base:3.24@sha256:e6195005f66e675a2f532d7041acb85991b485aebced08a9268661957574bc68

COPY --from=build /out/worker /usr/local/bin/worker

USER nonroot
ENTRYPOINT ["/usr/local/bin/worker"]
