# syntax=docker/dockerfile:1

ARG BASE_IMAGE=registry:3.1.4@sha256:41d26afe8fcc6a4207477775043700b6a3af939268b9d5b44b8af9bd6aeef2c0
FROM ${BASE_IMAGE}

LABEL maintainer="longshu"
LABEL description="Docker Hub proxy/cache registry"

COPY ./config.yml /etc/distribution/config.yml

EXPOSE 5000
VOLUME ["/var/lib/registry"]

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD wget -q -O /dev/null http://127.0.0.1:5000/v2/ || exit 1
