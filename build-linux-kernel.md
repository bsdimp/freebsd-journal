# Building the Linux Kernel in FreeBSD

## Intro

From time to time, I've needed to build a Linux kernel on FreeBSD. While one can
build a bootable aarch64 linux kernel with the right tools and some careful
planning, x86 kernels won't even build. The FreeBSD libelf and the Linux libelf
have diverged, and the Linux kernel build process includes many annotations to
various symbols that are then post-processed after the .o is generated to ensure
certain preconditions are met at runtime, and other features.

In the past, I've used a dedicated Linux machine, or a VM running in bhyve to
build the kernel. This was adequate for my needs since I didn't need a Linux
kernel that often. However, as I was working on the LinuxBoot loader.kboot, I
found that it became too heavy-weight. I needed a faster, more efficient way to
iterate on the linux kernel I was embedding. As part of that effort, I started
compiling the kernels in a FreeBSD container. This made my job easier since the
iteration time was nearly instantaneous, and the integration with the host
filesystems was faster and more complete than a VM, yet also more controlled and
limited to just the slices of the host's filesystem necessary to build the Linux
kernel. By leveraging ZFS snapshots and jails, podman solved the fast iteration
problem for me.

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

These tutorials also handle setting up Linux emulation, pf and its configuration as well as creating the container backing store in ZFS.

### Quick summary

While a full tutorial is beyond the scope of this article, these are the steps in the above tutorials you should pay close attention to:

1. Install podman
2. Create the containers
3. Setup pf
4. Setup linuxulator
5. Fetch an apline container and test the setup

And if you really wnat to live dangerously, because who wouldn't blindly trust random commands in a FreeBSD Journal article, to the following as root:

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

If you have any problems with the above commands, or don't understand them, the
referenced FreeBSD Foundation tutorial provides an approachable video that
explains them all, along with a written version so you don't have to pause the
video to get the 

### Creating the directory structure

The enviroment inside a container is under out complete control. A primary
reason to build in a container is to constrain what processes running inside the
container can do with OS level guardrails, while still allowing it to complete
its tasks. Rather than allow generic access to the host, our examples will
provide very limited access to the host, just enough to get the job done. Other
uses of containers might require something more generic, but this doesn't.

We will be using the following structure inside the container for the examples
and scripts. The `/obj` directory will contain the artifacts we're
creating. We'll build linux into `/obj/linux` to keep the linux source tree
read-only. We'll extract the kernel(s) we want into `/artifacts` so that `/obj`
can be considered emphemeral and deleteable.  We'll copy the in-pod scripts to
do the bilding into `/scripts` and execute from there. And finally the linux
kernel sources will be in `/linux`. This is maybe a little more complex than
strictly necessary for this example, buf if one wanted to build, for example, an
EDK-2 image and put the linux kernel into that for a LinuxBoot deployment, this
structure could expand to do that.

```
/
├── artifacts/
├── obj/
│   ├── linux/
│   └── xxxx
├── scripts/
│   ├── index.js
│   └── utils.js
└── linux/
```

The host will also have this structure under `~/pod` if you follow the examples.
`podman` gives one the tools to gather different directories into these specific
spots. Doing that is left as an excersize for the reader, but should be simple
since we mount each of these directories at `/` inside the container. That's
done because the default permissions with `podman` make mounting as
subdirectories tricky for some use cases and mount at root avoid the problem, or
a need to adjust the configuration files.

### Getting Linux

This article will work with any Linux kernel from the last decade that you need
to build. To make the article concrete, we'll be building the latest long term
support branch (LTS) of the kernel as of the time of the article (6.18). You can
use any paths you like, but for simplicity, we'll place them in the home
directory under 'pod'. Having all the files in one subtree simplifies podman
invocations, but if necessary you can have these files in multiple
subdirectories. In the 'Next Steps' section, we'll outline how to do this and
other useful advanced features.

```
% mkdir -p ~/pod ~/pod/obj ~/pod/scripts ~/pod/artifacts
% cd ~/pod
% git clone --depth 1 -b v6.18 https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git
```

## The Container Environment

Apline is a small, self-contained Linux distribution that's popular in the
container world due to its reduced size. This technique also works with Debian
or Ubuntu images as well, though the package names have some variation from what
I'll present here, and the packaging tooling differs. The examples here also
install the packages in place for simplicity. See 'Next Steps' section for
creating custom containers.



## Next Steps

In the interests of simplicity, many useful refinements were omitted in the
tutorial so far. This section provides useful refinements to the techniques.

### Custom Alpine Container

In the interest of simplicity, this tutorial installs all the required packages
each run. This is sufficient for most needs since the packages are cached
locally, but for more complex setups you'll want to create a custom image to
execute.

XXX FILL THIS IS ON HOW TO DO THAT

### Importing multiple directories

Sometimes the constraints of your build environment require multiple directories
to be used. You may be building the Linux kernel out of a monorepo that's
run-time read-only into a staging area that's not.

XXX Fill in how to modify the above commands

### Debian Modifications

### Ubuntu Modifications
