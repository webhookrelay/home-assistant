# https://contributors.home-assistant.io/apps/guides/dockerfile/
ARG RELAYD_IMAGE=webhookrelay/webhookrelayd:1.40.0
ARG BUILD_FROM=alpine:3.21

FROM ${RELAYD_IMAGE} AS relayd

FROM ${BUILD_FROM}

RUN apk --no-cache add ca-certificates

COPY --from=relayd /relayd /usr/local/bin/relayd

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD pidof relayd >/dev/null || exit 1

ENTRYPOINT ["/usr/local/bin/relayd", "--mode", "home-assistant"]

LABEL \
    org.opencontainers.image.title="Home Assistant App: Webhook Relay" \
    org.opencontainers.image.description="Secure remote access and webhook forwarding without a public IP or port forwarding" \
    org.opencontainers.image.authors="Webhook Relay <support@webhookrelay.com>" \
    org.opencontainers.image.vendor="Webhook Relay" \
    org.opencontainers.image.url="https://webhookrelay.com/" \
    org.opencontainers.image.documentation="https://webhookrelay.com/docs/tutorials/edge/home-assistant/" \
    org.opencontainers.image.source="https://github.com/webhookrelay/home-assistant"
