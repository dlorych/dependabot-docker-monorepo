# syntax=docker/dockerfile:1

# ---------------------------------------------------------------------------
# Build stage — compile the migration binary with goose or similar
# ---------------------------------------------------------------------------
FROM dhi.io/alpine-base:3.23-dev@sha256:f7b74374e3e07e765ff2dabec26e636b55cb222b4e905b9251405ef47637f9af AS build

RUN apk add --no-cache go=1.23* git

WORKDIR /app

COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -trimpath -o /out/migrate ./cmd/migrate

# ---------------------------------------------------------------------------
# Runtime stage — runs as nonroot; migration files mounted at /migrations
# ---------------------------------------------------------------------------
FROM dhi.io/alpine-base:3.23@sha256:27d91b0ae2dbb1bbf89398f4ee4564a0c7a14a82c34c8cffd3b2687033a9d97a

COPY --from=build /out/migrate /usr/local/bin/migrate
COPY migrations/ /migrations/

USER nonroot
ENTRYPOINT ["/usr/local/bin/migrate"]
CMD ["--dir", "/migrations", "up"]
