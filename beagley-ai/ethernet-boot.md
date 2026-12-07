# Ethernet boot for the BeagleY-AI

**Last update**: 2026-12-07

The BeagleY-AI board natively supports Ethernet boot at hardware level and resorts to it if an SD
card is not present (after ~10 seconds).

## U-Boot support

A [patch set](https://lore.kernel.org/u-boot/20261123-am67a-ethernet-boot-v1-0-94520ed74c90@valla.it/)
has been sent to support Ethernet boot for the BeagleY-AI and is waiting for review.

## Host PC setup

The simplest (in the Author's view) setup for Ethernet boot is obtained with a container supplying
everything that is needed:

  - a DHCP server that suggest the right file names to the ROM code and U-boot stages;
  - a TFTP server able to serve the boot files;
  - a NFS server to host the root filsystem.

The only requirement is to have the static IP `10.0.0.1` assigned to the Ethernet interface that
will be used to interface with the BeagleY-AI.

### Building the container image

The container image can be built starting from [these sources](am67a-ethboot.zip) with:

```sh
podman build -t ethboot:am67a -f Containerfile.ethboot .
```

### Running the container image

The following instructions assume that rootless `podman` is used to create a container with
the build image. Since DHCP and TFTP servers run on privileged (< 1024) network ports, their usage
shall be allowed:

```sh
echo 67 | sudo tee /proc/sys/net/ipv4/ip_unprivileged_port_start
```

> This will allow unprvileged bind to *all* ports >= 67 !

The container shall be started in the directory that contains all the boot files
(`tiboot3.bin`, `tispl.bin`, `u-boot.img` and kernel artifacts); for a typical Yocto build, the
deploy directory can be used. For NFS rootfs support, a root filesystem shall be extracted in
a `rootfs` directory in the same folder:

```sh
podman unshare mkdir -p rootfs
podman unshare tar -xvf core-image-minimal-beagley-ai-ti.rootfs.tar.xz -C rootfs/
```

> The usage of `podman unshare` is mandatory to maintain proper file ownership at device side
  while remaining rootless at host side.

The start command for the container is the following:

```sh
podman run --rm -it -v $(pwd):/data:Z --network host ethboot:am67a
```

The container image also support PXE boot from U-Boot proper by placing the following file in the
same directory containing the other boot artifacts (as `pxelinux.cfg/default`):

```
default initramfs+nfs
timeout 30

label initramfs+nfs
    menu label Boot kernel+DTB+initramfs over TFTP and mount NFS root
    kernel Image
    fdt k3-am67a-beagley-ai.dtb
    initrd core-image-initramfs-boot-beagley-ai-ti.cpio.gz
    append earlycon=ns16550a,mmio32,0x02800000 console=ttyS2,115200n8 ip=dhcp root=/dev/nfs nfsroot=10.0.0.1:/data/rootfs,vers=3,tcp,nolock,port=2049,mountport=2049 init_fatal_sh=true
```
