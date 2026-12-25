# Thin Home Assistant wrapper over the fork's bridge image.
ARG BUILD_FROM=ghcr.io/froodyhoop/ha-eufy-sdk-bridge:dev
FROM ${BUILD_FROM}
RUN apk add --no-cache curl jq
COPY run.sh /run.sh
RUN chmod +x /run.sh
LABEL \
    org.opencontainers.image.title="Home Assistant Add-on: eufy-sdk bridge (dev)" \
    org.opencontainers.image.description="Development build of the FroodyHoop ha-eufy-sdk bridge." \
    org.opencontainers.image.source="https://github.com/FroodyHoop/ha-eufy-sdk-addon" \
    org.opencontainers.image.licenses="MIT"
CMD [ "/run.sh" ]
