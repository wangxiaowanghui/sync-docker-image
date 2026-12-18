FROM golang:1.26-bookworm AS builder

WORKDIR /src
RUN curl -fsSL https://github.com/AlexxIT/go2rtc/archive/refs/tags/v1.11.0.tar.gz -o /tmp/go2rtc.tar.gz \
    && tar -xzf /tmp/go2rtc.tar.gz --strip-components=1 -C /src \
    && rm -f /tmp/go2rtc.tar.gz

COPY xiaomi-ptz.patch /tmp/xiaomi-ptz.patch
RUN git apply --check /tmp/xiaomi-ptz.patch \
    && git apply /tmp/xiaomi-ptz.patch \
    && go test -v ./internal/streams/... ./internal/xiaomi/... ./pkg/xiaomi/... \
    && CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -ldflags="-s -w" -o /out/go2rtc .

FROM ghcr.io/alexxit/go2rtc:1.11.0-hardware@sha256:4722162eaa2a42cc5cb6ffd2f51ab21312ee12cf8c0cd385bfa1699ae0b04231
COPY --from=builder /out/go2rtc /usr/local/bin/go2rtc
