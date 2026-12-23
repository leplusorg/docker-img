FROM alpine:3.25.1@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e

HEALTHCHECK NONE

ENTRYPOINT []

ARG USER_NAME=default
ARG USER_HOME=/home/default
ARG USER_ID=1000
ARG USER_GECOS=Default

SHELL ["/bin/ash", "-euo", "pipefail", "-c"]

RUN apk upgrade --no-cache \
    # FIXME @TL workaround for amd64 vs arm64 versions: the Alpine aarch64
    # index lags behind x86_64, so the two architectures need different
    # versions. Each pin is kept as a literal package=version so that the
    # version check still sees it. Collapse back to a single pin in the list
    # below once imagemagick 7.1.2.38-r0 is available for aarch64 too.
    && if [ "$(\uname -m)" = 'aarch64' ]; then \
      apk add --no-cache imagemagick=7.1.2.37-r0 ; \
    else \
      apk add --no-cache imagemagick=7.1.2.38-r0 ; \
    fi \
    && apk add --no-cache \
    coreutils=9.11-r3 \
    curl=8.24.0-r0 \
    exiftool=13.68-r0 \
    git=2.56.1-r0 \
    optipng=7.9.1-r1 \
    py3-pip=26.2.1-r1 \
    python3=3.14.11-r0 \
    && apk cache --no-cache clean \
    && rm -rf /var/cache/apk/*

RUN adduser \
  --home "${USER_HOME}" \
  --uid "${USER_ID}" \
  --gecos "${USER_GECOS}" \
  --disabled-password \
  "${USER_NAME}"

USER "${USER_NAME}"

ENV HOME="${USER_HOME}"

WORKDIR "${HOME}"
