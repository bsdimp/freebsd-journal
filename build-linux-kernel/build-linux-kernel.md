# Building the Linux Kernel in FreeBSD

For decades, FreeBSD had all the ingredients to build a fully-featured, high-performance application sandbox. Jails provided process isolation. The Linuxulator ran Linux binaries. VNET and pf provided network stack virtualization. Yet, until recently, FreeBSD lacked an integrated framework like containers to combine these features with ease.

Only Linux can build the Linux kernel. Building it on FreeBSD, until recently, required creating a virtual machine (VM) to run Linux. This setup was inefficient and difficult to use. When I first started my LinuxBoot work, this inefficient integration slowed down my development work.

Recently, Doug Rabson ported `podman` to FreeBSD, bringing containers to FreeBSD. Now, anyone familiar with Docker or podman can deploy containers on FreeBSD. Doug codified his work in the Open Container Initiative’s (OCI) version 1.3 in November 2025\. FreeBSD containers are now first class citizens. His `podman-suite` package makes container workflows easy.

Doug’s work created the technology I needed to fix my inefficient VM setup, and speed up my LinuxBoot development.

## What’s the Problem?

Building a Linux kernel on FreeBSD can be hard. It involves a subset of a larger problem where a complicated application requires a specific set of tools to build successfully. While the Linux kernel is quite flexible in what can build it, its dependencies can only be completely satisfied in a Linux environment. Some more complicated software projects publish bespoke containers as their only supported build environments.

Here we will focus on the simpler problem of building a Linux kernel on FreeBSD. It's simple enough to understand and implement, but also shows how the recent container work makes life so much simpler. With the right design and the right mental model, this task becomes simple and easy.

Building the Linux kernel on a non-Linux host like FreeBSD is not supported. While the arm64 kernel can be built on FreeBSD with the in-tree clang, x86\_64 kernels cannot. The Linux kernel annotates its sources and uses the `objtool` program to ensure generated code conforms to the specialized constraints of the kernel's execution environment. It enables more robust correctness checks before the kernel is linked, and provides its own alternative to libunwind or dtrace-derived ctf for robust stack traces. The kernel build environment compiles this tool in the host environment. The tool depends heavily on Linux-specific `libelf` extensions that conflict with FreeBSD's similar `libelf` implementation. These extensions are difficult to provide via a package as well since they depend on system header files that cannot easily be made compatible.

The workaround is to pay the overhead of a virtual machine. I'd install either Ubuntu or Alpine using `vm-bhyve`, check out the kernel sources, apply patches, and copy the resulting artifacts to the host system. Builds in this setup are relatively fast because bhyve runs such VMs at near-native speeds. However, the manual process breaks easily and makes collaboration with others more difficult.

When working on LinuxBoot, I needed a reproducible workflow that I could run locally, but one that worked for coworkers on different machines or in our CI pipeline.  A persistent, dedicated build VM simply couldn't meet the ephemeral requirements of that environment. The custom kernel package was too fragile. And none of the ad-hoc methods with `bhyve` could meet the fast turnarounds I needed, nor could they fully utilize  all the cores on my box.

## Prerequisites

To implement the techniques discussed in this article, you need the following prerequisites:

- **Host OS**: FreeBSD 15.1-Release or newer (FreeBSD 14 has the necessary support, but less complete integration)  
- **Linux Emulation:** Required to run the Linux toolchain on the FreeBSD host  
- **Firewall for Networking**: A working firewall (like pf) for the container to fetch packages  
- **Container Management**: The `podman-suite` package provides all container management functions.  
- **Linux Kernel**: A local copy of the Linux kernel and the defconfig file you wish to build if not using the default  
- **Object Tree**: A separate tree containing all the intermediate binaries from the build  
- **Artifact Tree**: Cached copies of the built kernels  
- **git**: Copies of the scripts are hosted on GitHub, so you need the git package.  
- **sudo**: Many commands need root privileges to execute, so you also need `sudo` or `doas`.  
- **amd64 build host**: The commands and configuration files are targeted at an x86\_64 / amd64 machine as the host.

In large part, the setup drives everything else. The right setup makes the examples seem almost trivial, so we will focus on understanding how to craft the right environment.

**Note:** A cached copy of all these scripts and configuration files can be found at [https\://github.com/bsdimp/freebsd-journal.git](https://github.com/bsdimp/freebsd-journal.git) in the build-linux-kernel sub-directory.

## A Crash Course on Containers

No, I’m not talking about shipping containers crashing or falling into the sea. While the ["Friendly Floatees"](https://en.wikipedia.org/wiki/Friendly_Floatees_spill) spill of almost 29,000 rubber ducks into the Northern Pacific Ocean has revolutionized our understanding of worldwide ocean currents, I am talking about the details of FreeBSD's Docker-like container implementation. Where appropriate, I will provide links to more detailed explanations than this article will permit.

Containers on FreeBSD use the host’s native infrastructure: `jails` for process isolation, ZFS for instantaneous copy-on-write image layering, the Linuxulator for executing Linux binaries, and `VNET` combined with `pf` for network isolation. Together, the suite of `podman`, `buildah`, and `ocijail` makes running containers, both FreeBSD native and Linux ones, on FreeBSD seamless, convenient, and reproducible.

The container supplies the Linux user land, including the compiler and other dependencies. Its processes execute Linux machine code directly, while FreeBSD’s Linuxulator implements the Linux system call interface they require. Jails provide isolation, and Podman manages the image and container lifecycle. The Linux kernel being compiled is only an output file and does not replace the FreeBSD kernel.

This article explores how to harness these technologies to cleanly integrate Linux workflows directly onto a native FreeBSD host. Because `podman` provides the most accessible interface to this underlying plumbing, our examples will focus primarily on it while touching on the lower-level tools only in passing. The solution provides a complete integration to almost any environment with the convenience of shell script integration.

## Podman Tutorials

People learn in different ways. If you like to read the specifications, with light examples, then the FreeBSD handbook chapter on containers ([https\://docs.freebsd.org/en/books/handbook/containers/](https://docs.freebsd.org/en/books/handbook/containers/)) provides good background material. A good reference for the full power of containers, it includes links to the podman manual pages. You can follow it up with the podman ([https\://docs.podman.io/en/latest/](https://docs.podman.io/en/latest/)) and buildah ([https\://manpages.debian.org/experimental/buildah/buildah.1.en.html](https://manpages.debian.org/experimental/buildah/buildah.1.en.html)) documentation.

For a more hands-on approach, start with the FreeBSD Foundation Blog entry on containers ([https\://freebsdfoundation.org/blog/oci-containers-on-freebsd/](https://freebsdfoundation.org/blog/oci-containers-on-freebsd/)), a great introduction to running all kinds of containers on FreeBSD. Somewhat simplified from the handbook, it shows the simplest, most approachable cases and includes a video walkthrough.

These tutorials also handle setting up Linux emulation, configuring pf, and creating the container backing store in ZFS.

In addition to those in-depth tutorials, definitions of these core terms will aid your understanding:

* **Images:** Immutable, read-only collections of files that are cached and published. We download an Alpine image to seed our environment. Images are also created via `podman build`.  
* **Containers:** Extracted runtime instances of an image. The container stores the files that applications modify. Each invocation of `podman run` instantiates a brand new container, which is retained after execution unless the `--rm` flag is used. Persistent containers are not used for this workflow.  
* **Jails:** FreeBSD's native isolation technology. With the assistance of `ocijail`, containers execute within a jail.  
* **Pods:** A logical collection of multiple containers sharing boundaries inside the exact same jail. Since multiple containers are not needed for this workflow, I mention it only for completeness.

The Linuxulator executes Linux binaries directly, while jails provide isolation, all without the overhead of a virtual machine. Docker Desktop on macOS or Windows runs Linux binaries inside a virtual machine, with more overhead and reduced host integration. The FreeBSD Linuxulator executes Linux binaries at native speeds. Sharing a host directory with a Linux VM requires an additional mechanism, such as NFS or p9fs. Instead, the container directly mounts the host directory, avoiding the filesystem-sharing protocol layers.

## Quick Summary

Pay close attention to these steps in the above-listed tutorials:

1. Install `podman-suite` package  
2. Setup ZFS backing store for images and containers  
3. Mount required pseudo filesystems.  
4. Setup pf  
5. Setup Linuxulator  
6. Fetch an Alpine container and test the setup

The following commands accomplish those steps on a typical system. ***Be careful not to overwrite an existing pf configuration or to double mount fdescfs.*** 

In this article, all commands are assumed to be run by an unprivileged user. Commands requiring root are preceded by `sudo`, which assumes this user is allowed to run these commands as root.

```sh
# Install podman and related programs
sudo pkg install -y podman-suite

# Setup container backing store
sudo zfs create -o mountpoint=/var/db/containers zroot/containers

# If necessary, make sure fdescfs is available (skip if already present)
sudo mount -t fdescfs fdesc /dev/fd
sudo sh -c 'echo "fdescfs /dev/fd fdescfs rw 0 0" >> /etc/fstab'

# Set up pf, if necessary
sudo cp /usr/local/etc/containers/pf.conf.sample /etc/pf.conf
<edit pf.conf for right interfaces as root>
sudo kldload pf
sudo sysctl net.pf.filter_local=1
sudo service pf enable
sudo service pf start

# Enable Linuxulator, if necessary
sudo service linux enable
sudo service linux start

# Pre-seed alpine image (see below for version wiring reasons)
sudo podman run --rm --os=linux docker.io/alpine:3.24 cat /etc/os-release
```

The tutorials and handbook cover each command’s purpose, the necessary configuration choices, and a longer explanation of the theory of operations.

## Problem-specific Setup

Creating a good hierarchy of data and files makes building the Linux kernel simpler and solves many reproducibility problems. The build will execute inside a container, which is just a FreeBSD jail with the ability to mount host directories. We leverage that model by creating a directory tree on the host which will be mounted as `/data`. We will create a user inside the jail with the same uid/gid as the user running the scripts with a home directory of `/data`. Since we only need to build the kernel, and nothing else, in this environment, the hierarchy can be clean.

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
| :---- | :---- |
| `/data/` | Top level for hierarchy |
| `/data/artifacts` | Stores built kernels |
| `/data/obj/arm64` | Stores the out-of-tree intermediate files plus any non-standard defconfig file for building an arm64 / aarch64 Linux kernel |
| `/data/obj/x86_64` | Stores the out-of-tree intermediate files plus any non-standard defconfig file for building an x86\_64 / amd64 Linux kernel |
| `/data/scripts` | Helper scripts executed within the container to build the kernel and capture the results |
| `/data/linux` | Holds the local copy of the Linux kernel sources |

## Initial Setup

The initial setup needs to replicate the above structure and grab Linux. These instructions will work with any Linux kernel version from approximately the last decade. To make the instructions concrete, we will be building the latest long-term support (LTS) branch of the kernel as of the time of writing (version 6.18). We will also use the paths shown above (`~/data/linux`) for simplicity.

#### `make-kernel-setup`

```
#!/bin/sh

# One-time setup to build the Linux kernel on FreeBSD. This creates the /data
# tree we will use inside the container.

mkdir -p ~/data/artifacts ~/data/obj
mkdir ~/data/scripts
cp make-kernel-container ~/data/scripts
chmod +x ~/data/scripts/make-kernel-container
cd ~/data
git clone --depth 1 -b v6.18 https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git
```

## The Container Environment

We will  be using Alpine, a small, self-contained Linux distribution popular in the container world due to its reduced size. This technique also works with Debian or Ubuntu images, though the package names may vary from what I will present here since the packaging tooling differs.

#### `make-kernel-image`

```
#!/bin/sh -e

# Build an image whose build user matches the host user's numeric IDs.
sudo podman build --os linux --format oci \
    --build-arg HOST_UID="$(id -u)" \
    --build-arg HOST_GID="$(id -g)" \
    -f Containerfile.alpine-kernel \
    -t localhost/alpine-builder
```

In the containerfile, I have hard-coded 3.24 since that is the best current version and :latest may not work for this. This container is a generic one that lets me build aarch64 and x86 kernels. Also, this is the current list known to work with Linux kernels from 5.10 to 7.3 (well, the LTS branches before 6.18). One word of caution: Adding PostMarketOS and running `apk upgrade` means the environment is not 100% reproducible. But it is reproducible enough for this article. PostmarketOS provides the aarch64 cross compiler. Upgrading will apply security and bug fixes.

#### `Containerfile.alpine-kernel`

```
# Build with: sh make-kernel-image
# Wired to 3.24 since that works and :latest is not good for production.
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

## Scripts to Build the Kernel

While one can build the kernel by hand, I have created scripts to make the building easier. After all this lead up, the actual building process is almost anticlimactic:

#### `make-kernel-host`

```
#!/bin/sh

# Sudo is needed for podman to setup the jail, but the --user arg
# runs as current user
sudo podman run -v $HOME/data:/data --rm --os=linux --user mdyson \
	localhost/alpine-builder \
	/data/scripts/make-kernel-container amd64
```

This runs the builder script in the container. Adding `--rm` to `podman run` removes the container after the script runs, while the sources, objects, and copied kernels remain in the \~/data directory and the cloneable builder image remains in the ZFS dataset. The container itself is no longer needed after the run.

This example just builds the amd64 kernel, but you can build the arm64 one by changing the last argument to `arm64`.

#### `make-kernel-container`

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

This configures the kernel, builds it, and then copies the arch-specific artifact to `data/artifacts`. For a custom configuration, copy it to `$o/.config` and replace the `defconfig` or `x86_64_defconfig` target with `olddefconfig`, depending on the architecture.

## Building the Kernel

Now that we have all the pieces in place, we can build the kernel. You can download all the scripts and files from the git repo:

```
git clone https://github.com/bsdimp/freebsd-journal.git
cd freebsd-journal/build-linux-kernel
```

Or you can cut and paste all the files from this article into a single directory. Now run the following as your normal user:

```sh
sh make-kernel-setup
sh make-kernel-image
sh make-kernel-host
```

Run the `make-kernel-setup` command only once. It creates the `~/data` directory tree and downloads Linux from `kernel.org`.

Next `make-kernel-image` will create the image that we use for running the container to build the kernel. It will encode your numeric UID and GID into that image so you own the files created by the kernel build process. Since it uses `sudo` internally at the appropriate places, do not run `make-kernel-image` using sudo since that makes the UID and GID values wrong.

Finally `make-kernel-host` will configure and build the kernel. You can run this many times, especially if you've modified it as described in the prior section for a custom config you are still tweaking. It also uses `sudo` internally, so you should not run it with `sudo` since that will affect the home directory, so it will look for files in root's home directory, not yours.

## Cleanup

If you typed everything perfectly above, there is little to clean up. However, when doing actual development, you can wind up with a bit of a mess. Every `podman build -t foo` creates a new image and moves the `foo` label to it, leaving behind a potentially orphaned image. This behavior exists so that old containers can refer to old images.

Furthermore, if you execute `podman run` without `--rm`, that will leave behind orphaned containers. You can audit the space consumed with `sudo podman system df`. You can get the details with `sudo podman system ps -a`.

After development completes, you can clean up this mess with the following command:

```sh
sudo podman system prune -f
```

This command finds and removes all dangling images, stopped containers, and orphaned build caches.  This may include images, containers, and build caches left over from prior projects as well. All these can add up quickly. As I developed this article, for instance, I accumulated about 75GB of space. After I pruned, I was down to 5GB.

## Limitations

FreeBSD's Linuxulator implements a large subset of the Linux system calls. Most workloads will work, especially the ephemeral ones. However, some features of the Linux kernel are unavailable, so not every workload will function correctly. See the *FreeBSD Handbook* chapter on Linux compatibility ([https\://docs.freebsd.org/en/books/handbook/linuxemu/](https://docs.freebsd.org/en/books/handbook/linuxemu/)) for details.

## Conclusion

While Doug Rabson’s work focused on FreeBSD’s inclusion in OCI v1.3 and making FreeBSD native containers first-class citizens, this work made Linux containers fully functional as well. We can spin up Linux containers for our short-lived tasks as easily as FreeBSD containers for short-lived workloads.

FreeBSD's jails are finally living up to their early promise. Linux took years to integrate the same functionality into its kernel, but found a simple paradigm to use the features to ease application deployment. For this Linux kernel build workflow, FreeBSD now offers seamless integration of mature features: familiar OCI tooling, Linux compatibility, and jail isolation without a guest VM. Kernel sources and built kernels remain directly accessible on the host, while each build runs in a disposable container. In practice, this simpler workflow solved my problem by helping me complete more development iterations each day.