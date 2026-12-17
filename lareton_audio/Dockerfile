ARG BUILD_FROM
FROM ${BUILD_FROM}

# Our own provider keys (Spotify, Last.fm, fanart.tv ...) are a BUILD SECRET:
#   docker build --secret id=lareton_audio_app_vars,src=app_vars.json ...
# They land in the image as /etc/lareton-audio/app_vars.json and never in git.
# Upstream's credential bundle (helpers/app_secrets.json) is licensed to
# upstream's builds only and is never added here.
RUN --mount=type=secret,id=lareton_audio_app_vars,required=false \
    mkdir -p /etc/lareton-audio \
    && if [ -s /run/secrets/lareton_audio_app_vars ]; then \
        install -m 0644 /run/secrets/lareton_audio_app_vars /etc/lareton-audio/app_vars.json; \
    fi \
    && test ! -e /app/venv/lib/python3.14/site-packages/music_assistant/helpers/app_secrets.json

COPY rootfs /

ARG BUILD_ARCH
ARG BUILD_VERSION
LABEL \
    io.lareton.type="addon" \
    io.lareton.name="Lareton Audio" \
    io.lareton.version="${BUILD_VERSION}" \
    io.lareton.arch="${BUILD_ARCH}" \
    org.opencontainers.image.title="Lareton Audio" \
    org.opencontainers.image.source="https://github.com/laretontechnologies/addons" \
    org.opencontainers.image.licenses="Apache-2.0"

ENTRYPOINT ["/usr/bin/tini", "-s", "--", "/usr/local/bin/lareton-audio-run"]
