FROM --platform=linux/amd64 golang:1.26
LABEL os=linux
LABEL arch=i386

ENV GOOS=linux
ENV GOARCH=386
ENV CGO_ENABLED=1
ENV CC="gcc -m32"
ENV PATH="/go/bin/${GOOS}_${GOARCH}:${PATH}"

RUN apt-get update \
 && apt-get install -y --no-install-recommends \
        gcc-multilib \
        libc6-dev-i386 \
        pkg-config \
 && rm -rf /var/lib/apt/lists/*
