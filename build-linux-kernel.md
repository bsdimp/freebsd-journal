# Building the Linux Kernel in FreeBSD

## Intro

Even though my main focus has been on FreeBSD, from time to time I need to build
the Linux kernel for testing purposes, or to upgrade a machine with improved
hardware support out of cycle for the rest of the distro. If it's an arm64
kernel, one can do that natively on FreeBSD. The resulting kernel boots, and is
the same as you'd build with the same toolchain on a Linux VM. The x86_64
kernel, however, cannot be build on FreeBSD. The Linux kernel has a number of
annotations that wind up in the object files. These are post-processed using a
custom program using libelf. Linux's libelf has divered from FreeBSD's libelf,
so this program doesn't build on FreeBSD.

In the past, I'd use bhyve-vm to create a Linux VM to do the building. This
works fairly well and is definitely the path of least resistance. Building a
kernel this way works reliably, and runs at full speed. The only problem is
trying to integrate the resulting kernel into an auotmated workflow. Mounting
with NFS does work, but it's a hard setup to replicate to other developers.
This leads one to having to package the build in various ways using a FreeBSD
port or other wrapper around the artifacts produced.

However, when I was working on LinuxBoot, I needed a reproducible work flow. One
that I could use, but also one that my corworkers and/or the CI process could
integrate. Here, having a special VM that had to be always running would not
meet the requirements of the environment. I also needed a faster iteration time
than the VM could offer, as well as using all the cores of the host.

Support for FreeBSD OCI containers had been recently added. These containers
leverage FreeBSD's jails for isolation, ZFS for snapshots and copy on write
needed for running container, FreeBSD's Linux ABI support and did it in a
simple, easy to consume manner. This article represents the results of those
labors. It integrates a Linux environment with FreeBSD, callable as a simple
shell script. It eliminates the need to keep a VM running and allows for easy
replication across different build machines and build environments.

## The Setup

### Prerequisites

To implement the techniques in this article, you need the following
prerequisites:

- **Host OS**: FreeBSD 14 or 15 or current
  - FreeBSD 14 support was preliminary and may have more rough ediges
- **Linux Emulation**: Since we're building the Linux kernel with Linux binaries, we need Linux emulation enabled.
- **Firewall for Networking**: The method we're using pulls pre-built packages in from the internet.
- **Container Management**: We'll be using podman to manage the container.
- **Linux Kernel**: You need the sources to the Linux kernel, and a defconfig file
- **Object Tree**: We'll be building to a separate object tree to allow a readonly kernel source tree.

In large part, the setup drives everything else. The right setup makes the
examples seem almost trivial, so this article will spend most of its time on
understanding how to craft the right environment.

### Podman tutorials

The FreeBSD handbook chapter on containers
https://docs.freebsd.org/en/books/handbook/containers/ contains good background
material for containers. It's a good reference for the full power of containers
and has a number of links to the podman manual pages.

FreeBSD Foundation Blog entry on containers
https://freebsdfoundation.org/blog/oci-containers-on-freebsd/ This is a great
introduction to running all kinds of containers on FreeBSD. It is somewhat
simplified from the handbook, but shows the simplest cases and how approachable
they are. There's also a video walkthrough.

These tutorials also handle setting up Linux emulation, pf and its configuration
as well as creating the container backing store in ZFS.

While the tutorials explain things in detail, highlighting a few terms now will
aid understanding. Images are immutable collections of files. Images are
generally what is cached and published. Images are produced with `podman
build`. We download an alipine image to create our container. The container
starts with an image, but as it runs, the image can change as files are written
to it. With each `podman run` a new container is created which is retained
unless --rm removes it once the process exits. Containers run inside of jails
with the assistance of ocijail. A pod is a collection of containers running
inside the same jail. For this article, we will use images and containers, but
not pods.

### Quick summary

While a full tutorial is beyond the scope of this article, these are the steps
in the above tutorials you should pay close attention to:

1. Install podman
2. Create the containers
3. Setup pf
4. Setup linuxulator
5. Fetch an apline container and test the setup

The above steps are approximately the following commands. If you want to live
dangerously, and you have not installed the podman suite of packages on your
system, you can setup the system to use containers with the following commands.

```sh
# pkg install -y podman-suite
# zfs create -o mountpoint=/var/db/containers zroot/containers
# cp /usr/local/etc/containers/pf.conf.sample /etc/pf.conf
# <edit pf.conf for right interfaces>
# sysctl net.pf.filter_local=1
# service pf enable
# service pf start
# service linux enable
# service linux start
# podman podman run --rm --os=linux docker.io/alpine cat /etc/os-release
```

The tutorials and handbook cover what each command is doing, the configuration
choices that need to be made, and a longer explanation of the theory of
operations.

### Creating the directory structure

XXX This needs a rewrite

The enviroment inside a container is under out complete control. A primary
reason to build in a container is to constrain what processes running inside the
container can do with OS level guardrails, while still allowing it to complete
its tasks. Rather than allow generic access to the host, our examples will
provide very limited access to the host, just enough to get the job done. Other
uses of containers might require something more generic, but this doesn't.

We will be using the following structure inside the container for the examples
and scripts. The `/data//obj` directory will contain the artifacts we're
creating. We'll build linux into `/data/obj/arm64` and `/data/obj/x86_64` to
keep the linux source tree read-only. We'll extract the kernel(s) we want into
`/data/artifacts` so that `/data/obj` is ephemeral and can be deleted when we're
done. The helper shell scripts to build the kernel live in `/data/scripts`.
Finally the linux kernel sources will be in `/data/linux`.

```
/
├── data/
│   ├── artifacts/
│   ├── obj/
│   │   ├── arm64
│   │   └── x86_64
│   ├── scripts/
│   │   └── make-kernel-container
│   └── linux/
```

The host will also have this structure under `~/data` if you follow the examples.
`podman` gives one the tools to gather different directories into these specific
spots. Doing that is left as an excersize for the reader, but should be simple
since we mount each of these directories at `/` inside the container. That's
done because the default permissions with `podman` make mounting as
subdirectories tricky for some use cases and mount at root avoid the problem, or
a need to adjust the configuration files.

### Initial setup

First, we need to create the top level directory, and a directory for the
scripts. While one can do these builds by hand, it's easy to get wrong and the
error messages and failure modes make it hard to diagnose and document. The
scripts will ensure all the details are correct. They should be cut and pasted
from the article after executing the following:

```shell
mkdir ~/data ~/data/scripts
```

### Getting Linux

This article will work with any Linux kernel from the last decade that you need
to build. To make the article concrete, we'll be building the latest long term
support branch (LTS) of the kernel as of the time of the article (6.18). You can
use any paths you like, but for simplicity, we'll place them in the home
directory under 'pod'. Having all the files in one subtree simplifies podman
invocations, but if necessary you can have these files in multiple
subdirectories.

#### ~/data/scripts/make-kernel-setup
```
% mkdir -p ~/pod ~/pod/obj ~/pod/scripts ~/pod/artifacts
% mkdir -p ~/pod/obj/aarch64  ~/pod/obj/x86 ~/pod/obj/kernels
% cd ~/pod
% git clone --depth 1 -b v6.18 https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git
```

## The Container Environment

Apline is a small, self-contained Linux distribution that's popular in the
container world due to its reduced size. This technique also works with Debian
or Ubuntu images as well, though the package names have some variation from what
I'll present here, and the packaging tooling differs. We'll start by installing
in place to test the package lists, and then refine by creating a container to
use for future builds.

### Image vs Container

At this point, it's worth saying a few words about images and containers. An
image is an immutable file created by podman build. A container is the
copy-on-write image created for a podman run.

Another gotcha is that podman build -t foo doesn't overwrite the old image.
It just creates a new one and moves the `foo` label to it, leaving behind
an orphaned image (unless some container still refers to it).

Furthermore, if you use podman run without --rm, then you'll create a series of
containers that are basically orphaned as well.

After development, you can clean up this mess with podman system prune -f. That
will cleanup the ophaned containers and images. While writing this article, I
accumulated about 75GB of space. After I pruned, I was down to 5GB. podman
system df will report the sizes, though some of that was because my early
experiments were during the release rollout of 15.1 so I had 3 different beta
versions of 15.1 as well as the 15.1 release.

#### data/scripts/make-kernel-image

```
sudo podman build --os linux --format oci -f Containerfile.alpine-kernel -t alpine-builder
```

Where this is the containerfile. I've hard-coded 3.24 since that's the current
sweet spot and :latest isn't good for this. This container is a generic one that
lets me build aarch64 and x86 kernels. Also, this is the current list that's
known to work with Linux kernels from 5.10 to 7.3 (well, the LTS branches before
6.18).

```
FROM docker.io/alpine:3.24
RUN echo "https://mirror.postmarketos.org/postmarketos/master" | tee -a /etc/apk/repositories && \
	apk add -u --allow-untrusted postmarketos-keys && \
	apk update && \
	apk upgrade && \
	apk add \
	    bash \
	    binutils-aarch64 \
	    bison \
	    build-base \
	    diffutils \
	    elfutils-dev \
	    findutils \
	    flex \
	    gawk \
	    gcc \
	    gcc-aarch64 \
	    linux-headers \
	    openssl \
	    openssl-dev \
	    perl

RUN addgroup -g 730 imps
RUN adduser -D -u 730 -G imps -h /kernel -s /bin/bash -g "Warner Losh" imp

```

### Building

While one can build the kernel by hand, I've created scripts so that it's easier
to do the building. After all this leadup, it's almost anti-climatic:

#### data/scripts/make-kernel-host

```
#!/bin/sh

sudo podman run -v $HOME/pod:/pod --rm --os=linux --user imp \
	localhost/alpine-builder \
	/data/scripts/make-kernel-container $1
```

Which just runs our builder script in the container. We could do the individual
comands, but they get complex for cross building, so it's easier to throw them
into a script.

#### data/scripts/make-kernel-container

```
#!/bin/sh -e

cd /data/linux
case $1 in
aarch64)
    args="ARCH=arm64 CROSS_COMPILE=${a}-alpine-linux-musl- O=/data/obj/$a"
    make ${args} defconfig && make ${args} -j$(nproc) &&
	cp /data/obj/$a/arch/arm64/boot/Image.gz /data/artifacts/linux.${a} &&
	exit 0
    ;;
x86|x86_64|amd64)
    args="O=/data/obj/x86"
    make ${args} x86_64_defconfig && make ${args} -j$(nproc) &&
	cp /data/obj/x86/arch/x86/boot/bzImage /data/artifacts/linux.${a}.efi &&
	exit 0
    ;;
esac

echo unknown arch $1
exit 1
```

This configures the kernel, builds it and then copies the arch-specific artifact
to the artifacts directory.

## Cleanup

## Conclusion
