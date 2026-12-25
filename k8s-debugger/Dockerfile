# syntax=docker/dockerfile:1

FROM alpine:latest AS extra
RUN apk add -U curl gcc musl-dev
WORKDIR /work
RUN curl -sSLf -o swuser.c https://raw.githubusercontent.com/win-t/switch-user/refs/heads/master/main.c \
 && mkdir output \
 && gcc -Wall -Wextra -Wpedantic -o output/swuser      swuser.c

FROM alpine:latest
RUN --mount=type=bind,from=extra,source=/work/output,dst=/extra \
    --mount=type=bind,from=wint/pid1,source=/,dst=/pid1-build,rw \
    <<'EOR' /bin/sh
set -eux

cp /extra/* /usr/local/bin
chmod u+s /usr/local/bin/swuser
cp /pid1-build/docker_pid1 /usr/local/bin

apk -U add \
  bash \
  bind-tools \
  busybox-static \
  curl \
  findmnt \
  iproute2 \
  iputils \
  jq \
  procps-ng \
  socat \
  sysstat \
  tmux \
  traceroute \
  util-linux-misc

mkdir /tmp/grpcurl
cd /tmp/grpcurl
curl -L https://github.com/fullstorydev/grpcurl/releases/download/v1.9.4/grpcurl_1.9.4_linux_x86_64.tar.gz | tar xz
ls -lha
mv grpcurl /usr/local/bin
cd /
rm -rf /tmp/grpcurl
EOR

ENTRYPOINT [ "docker_pid1" ]
