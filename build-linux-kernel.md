# Building the Linux Kernel in FreeBSD

## Introduction

Even though my main focus has been on FreeBSD, from time to time I need to build
the Linux kernel for testing purposes, or to upgrade a machine with improved
hardware support out of cycle for the rest of the distro. When it's an arm64
kernel, I can do that natively on FreeBSD with the FreeBSD toolchain. The
resulting kernel boots and is identical to one built with the same toolchain on
a Linux VM.

The x86_64 kernel, however, cannot be built directly on FreeBSD. The Linux
kernel uses a number of custom annotations in its object files that must be
post-processed by a build utility based on `libelf`. Because Linux’s
implementation of `libelf` has diverged significantly from FreeBSD’s version,
this utility fails to compile on a native FreeBSD host.

In the past, I would spin up a Linux VM using `bhyve` with the `bhyve-vm` tool
to build. A byhve vm works reliably and executes at native speeds, making it the
historical path of least resistance, especially for manual workflows. Automated
workflows, however, present several problems: How do you share the build
artifacts between the host and VM? How do other people replicate the setup? How
do you orchestrate the VM to ensure it's running and you can execute commands on
it? These problems can be surmounted via a number of ad-hoc methods, like having
a custom port that creates a package for the Linux kernel that's curated outside
the normal build environment, or using other purpose-built scripts. None of
these solutions scales well when the artifacats change frequently.

When working on LinuxBoot, I needed a truly reproducible workflow that I could
run locally, but one that worked for coworkers on different machines or in our
CI pipeline.  A persistent, dedicated build VM simply couldn't meet the
ephemeral requirements of that environment. The custom kernel package was too
fragile. And none of the ad-hoc methods with bhyve could meet the fast
turnarounds I needed, nor could they saturate all the cores on my box.

The Open Container Initiative (OCI) solved a similar ecosystem fragmentation
problem in 2017 by introducing a vendor-independent specification for container
images and runtimes. In November 2025, nativee FreeBSD support was added to
v1.3, with Doug Rabson quickly releasing `podmad-suite`, the mature tooling that
implements the new standard.

Containers on FreeBSD use the host’s native infrastructure: `jails` for process
isolation, ZFS for instantaneous copy-on-write image layering, the Linuxulator
for executing Linux binaries, and `VNET` combined with `pf` for network
isolation. Together, the suite of `podman`, `buildah`, and `ocijail` makes
running containers, both FreeBSD native and Linux ones, on FreeBSD seamless,
convenient and reproducible.

This article explores how to harness these technologies to cleanly integrate
Linux workflows directly onto a native FreeBSD host. Because `podman` provides
the most accessible interface to this underlying plumbing, our examples will
focus primarily on it while touching on the lower-level tools only in
passing. The solution provides a complete integration to almost any environment
with the coveneince of shell script integration.

## The Setup

A cached copy of all these files can be found at
https://github.com/bsdimp/freebsd-journal.git in the build-linux-kernel
subdirectory.

### Prerequisites

To implement the techniques in this article, you need the following
prerequisites:

- **Host OS**: FreeBSD 15.1-Release or newer (FreeBSD 14 has the necessary support, but less complete integration)
- **Linux Emulation:** Required to run the Linux toolchain on the FreeBSD host.
- **Firewall for Networking**: A working firewall (like pf) for container network to fetch packages.
- **Container Management**: The `podman-suite` package provides all container management functions.
- **Linux Kernel**: A local copy of the Linux kernel and the defconfig file you wish to build if not using the default.
- **Object Tree**: A separate tree containing all the intermediate binaries from the build.
- **Artifact Tree**: Cached copies of the built kernels.

In large part, the setup drives everything else. The right setup makes the
examples seem almost trivial, so this article will spend most of its time on
understanding how to craft the right environment.

### Podman tutorials

People learn in two different ways. If you like to read the specifications, with
light examples, then the FreeBSD handbook chapter on containers
https://docs.freebsd.org/en/books/handbook/containers/ contains good background
material for containers. It's a good reference for the full power of containers
and has a number of links to the podman manual pages. You can follow it up with
the podman https://docs.podman.io/en/latest/ and buildah
https://manpages.debian.org/experimental/buildah/buildah.1.en.html
documentation.

For a more hands-on approach, start with the FreeBSD Foundation Blog entry on
containers https://freebsdfoundation.org/blog/oci-containers-on-freebsd/. This
is a great introduction to running all kinds of containers on FreeBSD. It is
somewhat simplified from the handbook, but shows the simplest cases and how
approachable they are. There's also a video walkthrough.

These tutorials also handle setting up Linux emulation, pf and its configuration
as well as creating the container backing store in ZFS.

While those tutorials explain things in depth, highlighting a few core terms now will aid your understanding as we move forward:
*   **Images:** Immutable, read-only collections of files that are cached and published. We download an Alpine image to seed our environment. Images are also created via `podman build`.
*   **Containers:** Extracted runtime instances of an image. The container stores the files that applications modify. Each invocation of `podman run` instantiates a brand-new container, which is retained after execution unless the `--rm` flag is used. Persistent containers are not used for this workflow.
*   **Jails:** FreeBSD's native isolation technology. With the assistance of `ocijail`, containers execute within a jail.
*   **Pods:** A logical collection of multiple containers sharing boundaries inside the exact same jail. Since multiple containers are not needed for this workflow, we mention it only for completeness.

Since `oicjail` is built on jails, Linux binaries on FreeBSD run at native
speeds without the overhead of a virtual machine. Docker Desktop on macOS or
Windows runs Linux binaries inside a virtual machine, with a more overhead and
reduced host integration. The FreeBSD Linuxulator executes Linux binaries at
native speeds with little to no measureable overhead. With jails, there's no
remote filesystem penalty like one has when using virtual machines to run
forgeign binaries.

### Quick summary

While a full tutorial is beyond the scope of this article, these are the steps
in the above tutorials you should pay close attention to:

1. Install `podman-suite` package
2. Setup ZFS backing store for images and containers
3. Mount required psuedo filesystems.
4. Setup pf
5. Setup linuxulator
6. Fetch an Alpine container and test the setup

The commmand will accomplish those commands on a typical system. While it is
generally safe to enable features that are already enabled, care should be taken
with the pf commands to not overwrite an existing setup, and with the fdesc
commands to not double mount it if already enabled.

```sh
# Install podman and related programs
pkg install -y podman-suite

# Setup container backing store
zfs create -o mountpoint=/var/db/containers zroot/containers

# If necessary, make sure fdescfs is available (skip if already present)
mount -t fdescfs fdesc /dev/fd
echo "fdescfs /dev/fd fdescfs rw 0 0" >> /etc/fstab

# Set up pf, if necessary
cp /usr/local/etc/containers/pf.conf.sample /etc/pf.conf
<edit pf.conf for right interfaces>
sysctl net.pf.filter_local=1
service pf enable
service pf start

# Enable Linuxulator, if necessary
service linux enable
service linux start

# Pre-seed alpine image (see below for version wiring reasons)
podman run --rm --os=linux docker.io/alpine:3.24 cat /etc/os-release
```

The tutorials and handbook cover what each command is doing, the configuration
choices that need to be made, and a longer explanation of the theory of
operations.

### Creating the directory structure

Next, we need to create a standardized environment. A standard directory layout
within the container insulates the environment from host-to-host or
user-to-user variations. For simplicity, we create everything under /data within
the environment, and assume that the host environment will have ~/data which
mirrors this. While more complex structures are possible to 'scatter / gather'
directories from a number of places, this article opts for the simplicity of one
directory hierarchy.

```
/data/
├── artifacts/
├── obj/
│   ├── arm64
│   └── x86_64
├── scripts/
│   └── make-kernel-container
└── linux/
```

| Directory | Purpose |
| ---- | ---- |
| `/data/` | Top level for hierarchy. |
| `/data/artifacts` | Stores built kernels |
| `/data/obj/arm64` | Stores the out-of-tree intermediate files plus any non-standard defconfig file for building an arm64 / aarch64 Linux kernel. |
| `/data/obj/x86_64` | Stores the out-of-tree intermediate files plus any non-standard defconfig file for building an x86_64 / amd64 Linux kernel. |
| `/data/scripts` | Helper scripts executied within the container to build the kernel and capture the results. |
| `/data/linux` | Holds the local copy of the Linux kernel sources. |

#### Initial setup

The inital setup needs to replicate the above structure and grab linux. This
article will work with any Linux kernel version from the approximately the last
decade.  To make the article concrete, we'll be building the latest long term
support branch (LTS) of the kernel as of the time of the article (6.18). We will
also use the paths shown above (`~/data/linux`) for simplicity.

#### `/data/scripts/make-kernel-setup`
```
#!/bin/sh

# One-time setup to build the linux kernel on FreeBSD. This creates the /data
# tree we'll use insude the container.

mkdir -p ~/data/artifacts ~/data/obj
mkdir ~/data/scripts
cp make-kernel-container ~/data/scripts
chmod +x ~/data/scripts/make-kernel-container
cd ~/data
git clone --depth 1 -b v6.18 https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git
```

## The Container Environment

Alpine is a small, self-contained Linux distribution that's popular in the
container world due to its reduced size. This technique also works with Debian
or Ubuntu images as well, though the package names have some variation from what
I'll present here, and the packaging tooling differs. We'll start by installing
in place to test the package lists, and then refine by creating a container to
use for future builds.

#### `/data/scripts/make-kernel-image`

```
sudo podman build --os linux --format oci -f Containerfile.alpine-kernel -t localhost/alpine-builder
```

Where this is the containerfile. I've hard-coded 3.24 since that's the current
sweet spot and :latest isn't good for this. This container is a generic one that
lets me build aarch64 and x86 kernels. Also, this is the current list that's
known to work with Linux kernels from 5.10 to 7.3 (well, the LTS branches before
6.18).

#### `Containerfile.alpine-kernel`
```
# sudo podman build --os linux --format oci -f Containerfile.alpine-kernel -t alpine-builder
# Wired to 3.24 since that works and :latest isn't good for production.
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

# The numeric IDs need to match the host's user, but the names do not
ARG HOST_UID
ARG HOST_GID
RUN addgroup -g "$HOST_GID" spheres && \
    adduser -D -u "$HOST_UID" -G spheres -h /data \
        -s /bin/bash -g "Miles Dyson" mdyson
```

### Building

While one can build the kernel by hand, I've created scripts so that it's easier
to do the building. After all this leadup, it's almost anticlimatic:

#### `/data/scripts/make-kernel-host`

```
#!/bin/sh

# Sudo is needed for podman to setup the jail, but the --user arg
# runs as current user
sudo podman run -v $HOME/data:/data --rm --os=linux --user mdyson \
	localhost/alpine-builder \
	/data/scripts/make-kernel-container amd64
```

Which just runs our builder script in the container. We could do the individual
comands, but they get complex for cross building, so it's easier to throw them
into a script.

#### `/data/scripts/make-kernel-container`

```
#!/bin/sh -e

# Build the Linux kernel in /data/linux into /data/obj/<obj> and copy the
# results to /data/artifacts
# Assumes an x86 host, running in an Alpine Linux OCI container. Known to work
# with Alpine 3.24 and Linux 5.10 through 7.3.

cd /data/linux
case $1 in
aarch64|arm64)
    a=arm64
    o=/data/obj/$a
    args="ARCH=arm64 CROSS_COMPILE=aarch64-alpine-linux-musl- O=$o"
    mkdir -p $o
    make ${args} defconfig && make ${args} -j$(nproc) && \
	cp $o/arch/arm64/boot/Image.gz /data/artifacts/linux.${a} && \
	exit 0
    ;;
x86|x86_64|amd64)
    a=x86_64
    o=/data/obj/$a
    args="O=$o"
    mkdir -p $o
    make ${args} x86_64_defconfig && make ${args} -j$(nproc) && \
	cp $o/arch/x86/boot/bzImage /data/artifacts/linux.${a}.efi && \
	exit 0
    ;;
esac

echo unknown arch $1
exit 1
```

This configures the kernel, builds it and then copies the arch-specific artifact
to `data/artifacts`.

## Cleanup

If you typed everthing perfectly above, there's little to cleanup. However, when
doing actual development, you can wind up with a bit of a mess. Every `podman
build -t foo` creates a new image and moves the `foo` label to it, leaving
behind a potentially orphaned image. This behavior exists so that old containers
can refer to old images.

Furthermore, if you use podman run without --rm, then you'll create a series of
containers that are basically orphaned as well.

After development completes, you can clean up this mess with

```sh
podman system prune -f
```

will safely find and remove all dangling images, stopped containers, and
orphaned build caches.  All these can add up quickly. During development of this
article, I accumulated about 75GB of space. After I pruned, I was down to 5GB.

You can audit the space used with `podman system df`. I had an interesting
surprise while developing since I'd started the process during the 15.1 release
process, so I had several unexpected beta images I had to also remove.

## Conclusion

While the focus of Doug's work in championing FreeBSD's inclusion in OCI v1.3
and his release of tooling that supports that release was on FreeBSD native
containers, a happy accident is that now Linux containers are first-class
citizens. We can spin up Linux containers for our short lived tasks as easily as
FreeBSD containers for short-lived workloads.

Unlike macOS, Windows or Linux, all of which require full virtualization to run
non-native operating systems, FreeBSD accomplishes cross-os containers due to
its strong Linuxulator within the host's kernel and jails. To run FreeBSD on
these other platforms, however, you have to provision a heavy-weight
virtualization environment and accept a performance penalty.

FreeBSD's jails are finally living up to their early promise. Linux took years
to integrate the same functionality into its kernel, but found a simple paradigm
to use the features to ease application deployment. FreeBSD has finally caught
up with Linux, and surpassed it by offering cross-os native-performance
containers.

