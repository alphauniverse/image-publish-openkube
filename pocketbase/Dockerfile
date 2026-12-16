FROM alpine:latest

ARG PB_VERSION=0.43.1
ARG TARGETARCH

RUN apk add --no-cache \
    unzip \
    ca-certificates

ADD https://ganigeorgiev.com/meta/pocketbase/pocketbase/download/v${PB_VERSION}/pocketbase_${PB_VERSION}_linux_${TARGETARCH}.zip /tmp/pb.zip

RUN set -eux; \
    case "$TARGETARCH" in \
        amd64|arm64) ;; \
        *) echo "Unsupported architecture: $TARGETARCH"; exit 1 ;; \
    esac; \
    unzip /tmp/pb.zip -d /pb/; \
    rm /tmp/pb.zip; \
    addgroup -S pocketbase; \
    adduser -S -D -H -G pocketbase pocketbase; \
    mkdir -p /pb/pb_data; \
    chown -R pocketbase:pocketbase /pb/pb_data

WORKDIR /pb
VOLUME ["/pb/pb_data"]
EXPOSE 8080
USER pocketbase

CMD ["/pb/pocketbase", "serve", "--http=0.0.0.0:8080"]
