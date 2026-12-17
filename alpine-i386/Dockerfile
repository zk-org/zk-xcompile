FROM --platform=linux/amd64 golang:1.26-alpine
LABEL os=linux
LABEL arch=386

ENV GOOS=linux
ENV GOARCH=386
ENV CGO_ENABLED=1
ENV CC="clang --target=i586-alpine-linux-musl --sysroot=/opt/x86 -fuse-ld=lld -fno-pie -no-pie -Qunused-arguments"
ENV PATH="/go/bin/${GOOS}_${GOARCH}:${PATH}"

RUN apk add --no-cache git bash make clang lld \
 && mkdir -p /opt/x86/etc/apk/keys /opt/x86/lib/apk/db \
 && cp /etc/apk/keys/*.pub /opt/x86/etc/apk/keys/ \
 && cp /usr/share/apk/keys/x86/*.pub /opt/x86/etc/apk/keys/ \
 && cp /etc/apk/repositories /opt/x86/etc/apk/ \
 && apk --arch x86 --root /opt/x86 --initdb add musl musl-dev libgcc gcc \
 && rm -rf /opt/x86/var/cache/apk
