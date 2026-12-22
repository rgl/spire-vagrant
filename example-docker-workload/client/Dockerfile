# syntax=docker/dockerfile:1.29

FROM golang:1.27.5-trixie AS build
WORKDIR /build
COPY go.* ./
RUN go mod download
COPY *.go ./
RUN CGO_ENABLED=0 go build -ldflags="-s"

FROM debian:trixie-slim
RUN <<EOF
#!/bin/bash
set -euxo pipefail
apt-get update
apt-get install -y --no-install-recommends \
    openssl
rm -rf /var/lib/apt/lists/*
EOF
COPY --from=build /build/client /app/
ENTRYPOINT ["/app/client"]
