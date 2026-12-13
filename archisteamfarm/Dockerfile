FROM ghcr.io/justarchinet/archisteamfarm:latest@sha256:ce20357acd1f33b06ea80b17e980aa644e28ce4c7200b3067a6d62431a768306

# Overlay files
COPY rootfs /

RUN ln -s /app/logs /data

ENTRYPOINT ["/run.sh"]
