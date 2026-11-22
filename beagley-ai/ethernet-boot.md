# Ethernet boot for the BeagleY-AI

**Last update**: 2026-11-23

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

> NOTE: NFS support is still untested!

The only requirement is to have the static IP `10.0.0.1` assigned to the Ethernet interface that
will be used to interface with the BeagleY-AI.

The container image can be built starting from [these sources](am67a-ethboot.zip) with:

```sh
docker build -t ethboot:am67a -f Dockerfile.ethboot .
```

The container shall then be started in the directory that contains all the boot files
(`tiboot3.bin`, `tispl.bin`, `u-boot.img` and kernel artifacts); for a typical Yocto build, the
deploy directory can be used. The start command for the container is the following:

```
docker run --rm -it -v $(pwd):/data --network host --cap-add DAC_READ_SEARCH ethboot:am67a
```

The container image also support PXE boot from U-Boot proper by placing the following file in the
same directory containing the other boot artifacts (as `pxelinux.cfg/default`):

```
default parts-pxe
timeout 30

label parts-pxe
    menu label Boot kernel+DTB+initramfs over TFTP
    kernel Image
    fdt k3-am67a-beagley-ai.dtb
    initrd core-image-minimal-initramfs-beagley-ai-ti.cpio.gz
    append console=ttyS2,115200n8 earlycon=ns16550a,mmio32,0x02800000 debugshell=3
```
