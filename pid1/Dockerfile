# syntax=docker/dockerfile:1

FROM alpine AS builder
WORKDIR /data
RUN <<'EOR' /bin/sh
set -eux
apk -U add gcc musl-dev make git
git clone --depth 1 https://github.com/win-t/docker_pid1.git
cd docker_pid1
make EXTRA_CFLAGS='-Os -Werror -fdata-sections -ffunction-sections -Wl,--gc-sections -static' docker_pid1
strip -s docker_pid1
mv docker_pid1 /data/docker_pid1
EOR

FROM busybox:musl
COPY --from=builder /data/docker_pid1 /docker_pid1
ENTRYPOINT ["/docker_pid1"]
