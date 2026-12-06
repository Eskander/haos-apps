FROM ghcr.io/justarchinet/archisteamfarm:latest@sha256:22142f6941b914b5d22aa63546a235a435c59ce71bf2904dada986994b3d4b3d

# Overlay files
COPY rootfs /

RUN ln -s /app/logs /data

ENTRYPOINT ["/run.sh"]
