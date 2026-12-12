# Cross-compiling [`zk`](https://github.com/zk-org/zk) with Docker

Largely inspired by
[dh1tw](https://dh1tw.de/2019/12/cross-compiling-golang-cgo-projects/) and
[remoteAudio-xcompile](https://github.com/dh1tw/remoteAudio-xcompile).

Images are published to ghcr.io when changes are pushed or merged to main.

## How to invoke?

You can compile the `zk` source code directly from the source code directory. As
example, for compiling the binary for linux/arm64 you have to execute the
following command:

```sh
docker run --rm -v "$PWD":/usr/src/zk -w /usr/src/zk ghcr.io/zk-org/zk-xcompile:linux-arm64 /bin/bash -c 'make'
```

This call is already set in `zk` `Makefile`, e.g. `make dist-linux-amd64`.

More detail is documented here on
[Golang's docker hub](https://hub.docker.com/_/golang).

The images are hosted with
[ghcr within zk-org](https://github.com/orgs/zk-org/packages/container/zk-xcompile/versions).

## i386 images

The `linux-i386` and `alpine-i386` images are **cross-compile** images: they
run a native 64-bit (amd64) Go toolchain and emit 32-bit i386 binaries via
`GOARCH=386` (`gcc -m32` on glibc; `clang` against a 32-bit musl sysroot on
musl, since Alpine's gcc has no -m32 multilib support).
This avoids running 32-bit binaries under QEMU, which is slow and unreliable
on CI runners.

Because of this, these images have an **amd64** platform manifest — do not pass
`--platform linux/386` when pulling or running them. The `arch=i386` label
refers to the compile target, not the image platform.

## Releasing changes

Clone this repo, make necessary changes, submit a PR.

### Manual building

```sh
docker buildx build -t ghcr.io/zk-org/zk-xcompile:linux-amd64 ./linux-amd64
```
