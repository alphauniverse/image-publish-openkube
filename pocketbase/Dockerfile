# syntax=docker/dockerfile:1

FROM alpine:3.24@sha256:f59abe656b692d901e184be3445e084786602108599d2a51d229c0f5a48c71bf

ARG PB_VERSION=0.43.1
ARG TARGETARCH
ARG RELEASE_BASE_URL=https://ganigeorgiev.com/meta/pocketbase/pocketbase/download

RUN apk add --no-cache \
    ca-certificates \
    curl \
    unzip

RUN set -eux; \
    case "$TARGETARCH" in \
        amd64|arm64) ;; \
        *) echo "Unsupported architecture: $TARGETARCH"; exit 1 ;; \
    esac; \
    case "$PB_VERSION" in \
        ""|*[!0-9A-Za-z.-]*) echo "Invalid PocketBase version: $PB_VERSION"; exit 1 ;; \
    esac; \
    ARCHIVE="pocketbase_${PB_VERSION}_linux_${TARGETARCH}.zip"; \
    RELEASE_URL="${RELEASE_BASE_URL}/v${PB_VERSION}"; \
    curl --fail --location --silent --show-error --retry 3 --retry-all-errors \
      --connect-timeout 10 --max-time 300 \
      "$RELEASE_URL/$ARCHIVE" --output /tmp/pb.zip; \
    curl --fail --location --silent --show-error --retry 3 --retry-all-errors \
      --connect-timeout 10 --max-time 60 \
      "$RELEASE_URL/checksums.txt" --output /tmp/checksums.txt; \
    EXPECTED="$(awk -v archive="$ARCHIVE" '$2 == archive {print $1}' /tmp/checksums.txt)"; \
    if [ -z "$EXPECTED" ]; then \
        echo "Checksum not found for $ARCHIVE"; exit 1; \
    fi; \
    printf '%s  %s\n' "$EXPECTED" /tmp/pb.zip > /tmp/pb.sha256; \
    sha256sum -c /tmp/pb.sha256; \
    unzip /tmp/pb.zip -d /pb/; \
    rm /tmp/pb.zip /tmp/checksums.txt /tmp/pb.sha256; \
    addgroup -S pocketbase; \
    adduser -S -D -H -G pocketbase pocketbase; \
    mkdir -p /pb/pb_data; \
    chown -R pocketbase:pocketbase /pb/pb_data

WORKDIR /pb
VOLUME ["/pb/pb_data"]
EXPOSE 8080
USER pocketbase

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD wget -q -O /dev/null http://127.0.0.1:8080/api/health || exit 1

CMD ["/pb/pocketbase", "serve", "--http=0.0.0.0:8080"]
