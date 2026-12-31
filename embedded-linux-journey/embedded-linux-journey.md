# An embedded Linux journey

> **WARNING**: this is a Work In Progress! The content is subject to change with no notice.

**Last update**: 2026-12-31

## Introduction

This work will detail the integration activities performed on an embedded Linux running on a chosen
hardware platform for a specific use case, with a particular focus on boot-time optimization.
All the steps will be documented, including mistakes, dead ends and wrong choices, in the hope they
can serve as a guide for whoever will be doing the same job.

During the journey, any component or optimization that will be deemed useful for the open source
community will be sent as a patch for upstream inclusion.

### Disclaimer

No AI has been - and will be - used for this work; not because the Author distrusts or despises it,
but because he enjoys writing [^0]; any error can thus be abscribed directly to him.

Except when stated differently, the Author is not affiliated with any of the companies or
organizations mentioned or linked in this work.

All trademarks belong to their owners, including (but not limiting to):

- [Linux](http://kernel.org/) which is a trademark of Linux Torvalds
- [Yocto Project](https://www.yoctoproject.org/) which is a trademark of The Linux Foundation

## Acronyms

| Acronym | Meaning                 |
| ------- | ----------------------- |
| CI      | Continuous Integration  |
| OPT     | One-Time Programmable   |
| SoC     | System on Chip          |
| CAN     | Controller Area Network |

## Scope of the work

### Hardware

The work will focus on the i.MX93 FRDM board, which is widely available at a low cost from the
major distributors worldwide. This board is based on a i.MX93 SoC from NXP and features a rich set
of periphrals, including Ethernet, CAN, Bluetooth/Wifi, RTC and so on; it is also well equipped for
development, as it sports e.g. an on-board USB-serial converter as well as an SD-card for quick
BSP testing.

Detailed specifications can be found on the
[official product page](https://www.nxp.com/design/design-center/development-boards-and-designs/FRDM-IMX93).

A key point of both the chosen board and SoC, which will be fundamental for the work presented below,
is that most of the documentation for them is public, including the
[Technical Reference Manual](#referenced-documents) and the [board schematics](#referenced-documents).

> NOTE: the [Beagleplay](https://www.beagleboard.org/boards/beagleplay) platform from the homonym
> foundation was chosen initially for this work, it being of more widespread usage and covered by a
> number of high-quality courses; however, the Author believes that the i.MX93 FRDM has more
> learning opportunities and can be brought to more aggressive boot times (having e.g. an on-board
> eMMC flash device).

### Software

The software will be based on a GNU/Linux stack. The Yocto project will be used as build system,
with custom components developed at need. While most of the techniques presented are portable to any
build system, the Author believe to be fluent in Yocto and for this reason this framework has
been chosen.

Systemd will be used as init system, as it provides a set of functionalities any sufficiently
complex embedded product would probably need.

If possibile, upstream versions of BSP components (such as the Linux kernel, the bootloader, TF-A
and OP-TEE) will be used.

### Use case

By definition, an embedded system cannot cover all use cases. This work will thus focus on one,
arbitrally defined by the Author (hoping the various techniques can be easily(-_ish_) ported to
others). The following requirements will be considered:

- The system shall be able to communicate its identity through CAN bus in under 1000ms
- The system shall display a static splash screen in under 2000ms
- The system shall perform a DHCP request for a IPv4 address over Ethernet in under 25000ms
- The system shall be able to connect to WiFi networks
- The system shall support Bluetooth Low Energy (exact use cases TBD)
- The system shall work as as USB device, offering both the CDC-ACM and storage profiles
- The system shall perform a secure boot

Given this description, features will be tagged as being part of three categories:

- critical (to be brought up as soon as possible): CAN communication
- important (to be brought up early): Ethernet communication, display
- deferrable: Bluetooth/WiFi communication

As for the secure boot point, a full chain-of-trust will be designed, with the implementation
ending whenever blocked by closed tools or destructive actions (such as OTP burning).

## Required materials

- A i.MX93 FRDM board
- One USB cable, with one type-C connector at one end, to supply power to the board
- Another USB cable, with one type-C connector at one end, to connect to the on-board USB-serial
  converter
- A good quality USB power supply, capable of at least 2A of current (cheap power supplies might be
  able to supply sufficient power while not having a suitable inrush current capability)

### A note on brand new i.MX93 FRDM boards

Brand new i.MX93 FRDM boards include a full featured OS on the internal eMMC card. For this reason,
the boot from the microSD card that will be initially used in this article has to be forced.
This can be done modifying the on-board DIP switches before applying power to the device.

## The journey

### Planning

The work will logically follow four different phases, depicted above; in practice, some
back-and-forth will probably take place:

1. Setup of development environment
2. Initial assessment of functionalities and overall performances (including boot time)
3. Customization of the default configuration to implement the [use case](#use-case)
4. Optimizations

The "optimizations" stages will be further divided in sub-steps:

- Kernel optimizations
- Userspace optimizations
- Bootloader optimizations

### Setup of development environment

#### Build host

To build the system images using the Yocto project a container image coming from
[the CROPS project](https://github.com/crops/poky-container) will be used.
This approach, successfully leveraged by the Author during the last few years, allows to maintain a
controlled and fully reproducible build environment, that can be moved from one machine to another
with virtually zero effort. Moreover, it is CI-friendly and has few (if any) disadvantages.

Given a target location on the (real) host machine of `${HOME}/YOCTO`, the following command is used
to start the development container using the `Docker` containerization technology:

```sh
docker run --rm -i -t --name playgrond_${USER} --network="host" -v ${HOME}/YOCTO:${HOME}/YOCTO --workdir=${HOME}/YOCTO crops/poky:ubuntu-22.04
```

Let's analyze the different parameters supplied to `docker run`:

- `--rm`: the container image is removed at exit; this is definitely wanted, as it discourages any
  runtime customization to the image and helps in maintaining a reproducible environment;
- `-i`: keep STDIN open even if not attached;
- `-t`: allocate a pseudo-TTY (allows for a console to be run inside the container);
- `--name playgrond_${USER}`: give the `playgrond_${USER}` name to the container, allowing an
  easier re-attach after a detach (which can be used in case of long running builds, especially if
  performed on a remote machine); the `${USER}` suffix further helps in a multi-user environment
  (such as a build server);
- `--network="host"`: use the network interface(s) from the host instead of allocating a dedicated
  NAT'ed one; can simplify operations behind corporate firewalls and proxies and helps debugging
  fetching failures;
- `-v ${HOME}/YOCTO:${HOME}/YOCTO`: mount the `${HOME}/YOCTO` directory of the host (real) machine
  into the container under the same; this provides persistence of the build artifacts (and it's the
  reason `--rm` can be used); the same path is used to be able to access and use git repositories
  from outside the conatiner;
- `--workdir=${HOME}/YOCTO`: automatically move to `${HOME}/YOCTO` once the container is started;
- `crops/poky:ubuntu-22.04`: image to be used for the container.

It should be noted that under some circumstances, such as sources hosted on private servers,
additional configurations might be required:

- `-v ${HOME}/.ssh:/etc/skel/.ssh:ro`: mount the user's `.ssh` directory under `/etc/skel/.ssh` in
  read-only mode; at container startup, the user created inside the container will have this copied
  into its home directory. **THIS MAY LEAD TO THE LEAK GIT SSH CREDENTIALS AND KEYS** in a
  multi-user environment (as other users may be able to attach to the container and exfiltrate them).
- `-v ~/.gitconfig:/etc/skel/.gitconfig:ro`:  mount the user's `.gitconfig` file under
  `/etc/skel/.gitconfig` in read-only mode; at container startup, the user created inside the
   container will have this copied into its home directory.
   **THIS MAY LEAD TO THE LEAK OF GIT CREDENTIALS** in a multi-user environment (as other users may
   be able to attach to the container and exfiltrate them).

Once attached with the command above, the user can detach from the running container using the
`CTL-p` `CTL-q` escape sequence, then re-attach with:

```sh
docker attach playground_${USER}
```

#### Clone of meta layers

Here are the Yocto meta layers, along with the chosen git hash, that will be used as a basis.
The `master` (or equivalent) branch will be used for layers that provide it, with frequent updates
during the journey, to be able to back-feed contributions without any overhead.

| Layer                                                                  | Used sub-layers                  | Branch | Here because...                                          |
| ---------------------------------------------------------------------- | -------------------------------- | ------ | -------------------------------------------------------- |
| [openembedded-core](https://git.yoctoproject.org/openembedded-core)    | `meta`                           | master | Basic layer                                              |
| [meta-yocto](https://git.openembedded.org/meta-yocto)                  | `meta-poky`                      | master | Provider of the `poky` distro                            |
| [meta-openembedded](https://git.openembedded.org/meta-openembedded)    | `meta-oe`                        | master | Dependency of meta-ti                                    |
| [meta-arm](https://git.yoctoproject.org/meta-arm)                      | `meta-arm`, `meta-arm-toolchain` | master | Dependency of `meta-freescale` and provider op `OP-TEE`  |
| [meta-freescale](https://github.com/Freescale/meta-freescale)          | No sublayers                     | master | Contains NXP-specific components                         |

It is important to note that not all of the sub-layers contained inside the cloned meta layers are
used; this is the case for example of `meta-yocto/meta-yocto-bsp`, which contains machine
configurations for the Yocto reference machines and has thus no use in the target configuration.

Meta layers can be cloned directly inside the [running build container](#build-host); once this is
done, the [build directory](#setup-of-the-build-directory) shall be created.

For sake of order and clarity, the layers should be cloned in a dedicated directory such as `layers`
and not straight into the work directory.

#### Setup of the build directory

Once the [meta layers](#clone-of-meta-layers) have been cloned, the build directory can be created
using:

```sh
source layers/openembedded-core/oe-init-build-env build.imx9
```

This will initialize the build environment will all the required variables and will make `bitbake`
accessible to the user. The first time it is launched, it will also create the `build.imx9`
directory and copy a skeleton configuration under it `conf/` subdirectory, where it can be
customized.

##### `bblayers.conf`

The `bblayers.conf` file contains the list of meta layers used by the project; according to what has
been defined [before](#clone-of-meta-layers), it has to be modified to look more or less like this:

```
POKY_BBLAYERS_CONF_VERSION = "2"

BBPATH = "${TOPDIR}"
BBFILES ?= ""

LAYERDIR ?= "/home/user/YOCTO/layers"

BBLAYERS ?= " \
  ${LAYERDIR}/openembedded-core/meta \
  ${LAYERDIR}/meta-yocto/meta-poky \
  ${LAYERDIR}/meta-openembedded/meta-oe \
  ${LAYERDIR}/meta-freescale \
  ${LAYERDIR}/meta-arm/meta-arm-toolchain \
  ${LAYERDIR}/meta-arm/meta-arm \
"
```

##### `local.conf`

The `local.conf` file holds the build-specific configurations. The explanation of all the different
key-value pairs would add no value to the current work, and will thus be left to more autoritative
sources, such as the [official Yocto documentation](https://docs.yoctoproject.org/).

To obtain the initial build, the following values shall however be added at the bottom of this file:

```
# Target machine is the i.MX93 FRDM, which is not existent: for the time being, fall back to i.MX93 EVK
MACHINE = "imx93-11x11-lpddr4x-evk"

# The Poky reference distro will be used
DISTRO = "poky"

# Allow empty passwords, even for the root user, and allow root to login.
# These are development configuration and _shall_ be removed on a production system!

EXTRA_IMAGE_FEATURES = "allow-empty-password empty-root-password allow-root-login"

# Use systemd as init manager
INIT_MANAGER = "systemd"
```

If the host machine has limited storage, the following configuration can be added to remove all the
intermediate files that are generated during the build of the software components:

```
INHERIT += "rm_work"
```

This will somewhat increase the build time, since multiple files will be deleted after each build,
but dramatically decrease the storage space required for a fill build.

#### Image build

Once all the configurations have been performed, it is possible to build a complete image for the
system. The `core-image-full-cmdline` will be used at first, as it provides a sufficient complete
system without introducing too much overhead.

```sh
bitbake core-image-full-cmdline
```

Depending on the speed of the Internet connection and the capabilities of the host machine, this
will take an amount of time that can vary from a few minutes to several hours [^1].

#### Image flashing

Once built, the gzip'ed image can be found under
`build.imx9/tmp/deploy/images/${MACHINE}/core-image-full-cmdline-${MACHINE}.rootfs.wic.gz`.
Such image can be written to a microSD card using a number of tools; all of them have to be used on
the (real) host machine, since the container has no access to it.

##### Flash using `Balena Etcher`

The `Balena Etcher` graphical application from [balena.io](https://etcher.balena.io/) can be used
to flash the built image to a microSD. Since the Author has no real experience using it, its usage
will no be treated here.

#### Flash using `bmaptool`

The `bmaptool` Python application can be used to flash the built image to a microSD:

```sh
sudo bmaptool copy ${HOME}/YOCTO/build.imx9/tmp/deploy/images/${MACHINE}/core-image-full-cmdline-${MACHINE}.rootfs.wic.gz /dev/mmcblk0
```

> Here the microSD is assumed to be accessible through `/dev/mmcblk0`; this might need to be
> adapted to the system at hand.

The `bmaptool` application is available for most GNU/Linux distributions under the `bmap-tools`
package. Along with the `.wic.gz` image file, it uses the accompanying `.bmap` file to write to the
target microSD only the blocks that are really needed (i.e., skipping the empty ones).

#### Flash using `bmap-writer`

The `bmap-writer` application can be used to flash the built image to a microSD:

```sh
sudo bmap-writer ${HOME}/YOCTO/build.imx9/tmp/deploy/images/${MACHINE}/core-image-full-cmdline-${MACHINE}.rootfs.wic.gz /dev/mmcblk0
```

> Here the microSD is assumed to be accessible through `/dev/mmcblk0`; this might need to be
> adapted to the system at hand.

The `bmap-writer` application would probably need to be compiled from scratch following instructions
from [its git repository](https://github.com/embetrix/bmap-writer). Along with the `.wic.gz` image
file, it uses the accompanying `.bmap` file to write to the target microSD only the blocks that are
really needed (i.e., skipping the empty ones).

### Day 1: Assessment of the situation

**TL;DR**: the initial assessment of the `meta-freescale` layer showed that support for the i.MX93
FRDM is absent; before adding it, solving a build issue was deemed necessary.
In the end, a pull request towards `meta-freescale` was opened with the fix.

A first assessment shows that the i.MX93 FRDM board is not yet supported by the `meta-freescale`
layer, while being present both in mainline Linux kernel and U-Boot (with the Author being one of
the reviewer for their inclusion). This support can eventually be included, but it's wise to start
with a supported target to understand if the build system is set up correclty.

One of the i.MX93 EVKs is the obvious choice, so let's use it inside `local.conf`:

```
MACHINE = "imx93-11x11-lpddr4x-evk"
```

A build can now be performed:

```sh
bitbake core-image-full-cmdline
```

...with the first error of the journey!

```sh
| make -f /home/francesco/YOCTO/build.imx9/tmp/work/imx93_11x11_lpddr4x_evk-poky-linux/u-boot-imx/2025.04/sources/u-boot-imx-2025.04/scripts/Makefile.build obj=dts/upstream/src/arm64 dtbs
|   aarch64-poky-linux-objdump -t u-boot > u-boot.sym
|   cert-to-efi-sig-list /home/francesco/YOCTO/build.imx9/tmp/work/imx93_11x11_lpddr4x_evk-poky-linux/u-boot-imx/2025.04/sources/u-boot-imx-2025.04/CRT.crt dts/upstream/src/arm64/capsule_esl_file
| /bin/sh: line 1: cert-to-efi-sig-list: command not found
|   tools/relocate-rela
| make[3]: *** [scripts/Makefile.lib:392: dts/upstream/src/arm64/capsule_esl_file] Error 127
| make[2]: *** [/home/francesco/YOCTO/build.imx9/tmp/work/imx93_11x11_lpddr4x_evk-poky-linux/u-boot-imx/2025.04/sources/u-boot-imx-2025.04/dts/Makefile:60: arch-dtbs] Error 2
| make[1]: *** [/home/francesco/YOCTO/build.imx9/tmp/work/imx93_11x11_lpddr4x_evk-poky-linux/u-boot-imx/2025.04/sources/u-boot-imx-2025.04/Makefile:1169: dts/dt.dtb] Error 2
| make[1]: *** Waiting for unfinished jobs....
| make[1]: Leaving directory '/home/francesco/YOCTO/build.imx9/tmp/work/imx93_11x11_lpddr4x_evk-poky-linux/u-boot-imx/2025.04/build/imx93_11x11_evk_defconfig-sd'
| make: Leaving directory '/home/francesco/YOCTO/build.imx9/tmp/work/imx93_11x11_lpddr4x_evk-poky-linux/u-boot-imx/2025.04/sources/u-boot-imx-2025.04'
| make: *** [Makefile:177: sub-make] Error 2
| ERROR: oe_runmake failed
| WARNING: /home/francesco/YOCTO/build.imx9/tmp/work/imx93_11x11_lpddr4x_evk-poky-linux/u-boot-imx/2025.04/temp/run.do_compile.2050364:303 exit 1 from 'exit 1'
| WARNING: Backtrace (BB generated script):
|       #1: bbfatal_log, /home/francesco/YOCTO/build.imx9/tmp/work/imx93_11x11_lpddr4x_evk-poky-linux/u-boot-imx/2025.04/temp/run.do_compile.2050364, line 303
|       #2: die, /home/francesco/YOCTO/build.imx9/tmp/work/imx93_11x11_lpddr4x_evk-poky-linux/u-boot-imx/2025.04/temp/run.do_compile.2050364, line 287
|       #3: oe_runmake, /home/francesco/YOCTO/build.imx9/tmp/work/imx93_11x11_lpddr4x_evk-poky-linux/u-boot-imx/2025.04/temp/run.do_compile.2050364, line 243
|       #4: uboot_compile_config, /home/francesco/YOCTO/build.imx9/tmp/work/imx93_11x11_lpddr4x_evk-poky-linux/u-boot-imx/2025.04/temp/run.do_compile.2050364, line 226
|       #5: do_compile, /home/francesco/YOCTO/build.imx9/tmp/work/imx93_11x11_lpddr4x_evk-poky-linux/u-boot-imx/2025.04/temp/run.do_compile.2050364, line 180
|       #6: main, /home/francesco/YOCTO/build.imx9/tmp/work/imx93_11x11_lpddr4x_evk-poky-linux/u-boot-imx/2025.04/temp/run.do_compile.2050364, line 316
ERROR: Task (/home/francesco/YOCTO/layers/meta-freescale/recipes-bsp/u-boot/u-boot-imx_2025.04.bb:do_compile) failed with exit code '1'
```

The `cert-to-efi-sig-list` tool should be provided by the `efitools` package, a collection of tools
used for manipulation of EFI artifact. Despite the fact that it is quite old (at the time of
writing, the last commit on the [official repository](https://git.kernel.org/pub/scm/linux/kernel/git/jejb/efitools.git)
is ~5 years old), there is no sign of a recipe neither in `openembedded-core` nor in
`meta-openembedded`, meaning that it's probably not much used in a typical build flow.

The [OpenEmbedded Layer Index](https://layers.openembedded.org/layerindex/) shows that an `efitools`
recipe is provided by the [`meta-efi-secure-boot`](https://layers.openembedded.org/layerindex/branch/master/layer/meta-efi-secure-boot/)
layer; further researches lead to the conclusion that the same recipe has also been imported into
`meta-imx`, a layer from NXP which provides further support (and dependencies, and bloat) for the
i.MX family of processors.

However, the recipe being present elsewhere does not change the fact that the i.MX93 EVK machine is
unbuildable; let's fix that first, importing only the relevant part of the `efitools` recipe inside
`meta-freescale` and proposing it for inclusion into mainline.
According to the README file of the layer, contributions shall be made through Github pull requests,
hence that flow will be followed.

With the fixes contained into the [pull request](https://github.com/Freescale/meta-freescale/pull/2485),
the build can now be completed successfully.

Time to start working on proper support for the real target (i.e., the i.MX93 FRDM).

### Day 2: Adding support for the i.MX93 FRDM

**TL;DR**: support for the i.MX93 FRDM device is added to `meta-freescale`; this leads to a complete
boot of the board.

While not (yet?) supported by `meta-freescale`, the i.MX93 FRDM board is not really different from
the EVK based on the same SoC; a basic machine file can be derived quite easily:

```
require include/imx93-evk.inc

IMX_DEFAULT_BOOTLOADER:imx-nxp-bsp = "u-boot-imx"
IMX_DEFAULT_KERNEL:imx-nxp-bsp = "linux-imx"

KERNEL_DEVICETREE_BASENAME = "imx93-11x11-frdm"

UBOOT_CONFIG_BASENAME = "imx93_11x11_frdm"

DDR_FIRMWARE_NAME = " \
    lpddr4_dmem_1d_v202201.bin \
    lpddr4_dmem_2d_v202201.bin \
    lpddr4_imem_1d_v202201.bin \
    lpddr4_imem_2d_v202201.bin \
"
```

Here it should be noted that the `-imx` variants have been selected both for the Linux kernel and
the U-Boot bootloader; the community-maintained `-fslc` variants are in fact (at the time of
writing) based on too-old versions and lack support for the FRDM board. Also considering that the
goal is to rely on upstream components for both the U-Boot and the kernel, this "limitation" can
be accepted for the time being.

Once an image compiled for this machine (that will be called `imx93-11x11-frdm`) has been compiled
and flashed to an SD card, a first boot is obtained. Four main stages can be observed from the
output of the USB-to-serial adapter (at `/dev/ttyACM0` on the Author's machine):

1. U-Boot SPL

```
U-Boot SPL 2025.04-g4ddbad60eff3 (Nov 19 2025 - 07:56:58 +0000)
PMIC: PCA9451A
PMIC: Over Drive Voltage Mode
DDR: 3733MTS
DDR: 3733MTS
found DRAM 2GB DRAM matched
M33 prepare ok
Normal Boot
Trying to boot from BOOTROM
Boot Stage: Primary boot
image offset 0x8000, pagesize 0x200, ivt offset 0x0
Load image from 0x57800 by ROM_API
```

2. TF-A (that is, Trusted Firmware for A processors)

```
NOTICE:  TRDC init done
NOTICE:  BL31: v2.12.0(release):lf-6.18.2-1.0.0-dirty
NOTICE:  BL31: Built : 07:53:18, Feb 10 2026
INFO:    GICv3 without legacy support detected.
INFO:    ARM GICv3 driver initialized in EL3
INFO:    Maximum SPI INTID supported: 991
INFO:    BL31: Initializing runtime services
INFO:    BL31: Initializing BL32
INFO:    BL31: Preparing for EL3 exit to normal world
INFO:    Entry point address = 0x80200000
INFO:    SPSR = 0x3c9
```

3. U-Boot full (full output omitted for brevity)

```
U-Boot 2025.04-g4ddbad60eff3 (Nov 19 2025 - 07:56:58 +0000)

Reset Status: POR

CPU:   NXP i.MX93(52) Rev1.1 A55 at 1700 MHz
CPU:   Industrial temperature grade  (-40C to 105C) at 27C
Model: NXP FRDM-IMX93
DRAM:  2 GiB
BOARD: V1.0(ADC2:689,ADC3:358)
TCPC:  Vendor ID [0x1fc9], Product ID [0x5110], Addr [I2C2 0x52]
SNK.Default on CC2
tcpc_pd_receive_message: Polling ALERT register, TCPC_ALERT_RX_STATUS bit failed, ret = -62
TCPC:  Vendor ID [0x1fc9], Product ID [0x5110], Addr [I2C2 0x50]
Core:  229 devices, 32 uclasses, devicetree: separate
MMC:   FSL_SDHC: 0, FSL_SDHC: 1

<snip>

Booting from mmc ...
61368 bytes read in 3 ms (19.5 MiB/s)
## Flattened Device Tree blob at 83000000
   Booting using the fdt blob at 0x83000000
Working FDT set to 83000000
   Using Device Tree in place at 0000000083000000, end 0000000083011fb7
Working FDT set to 83000000

Starting kernel ...
```

4. Linux kernel (again, full output omitted)

```
[    0.000000] Booting Linux on physical CPU 0x0000000000 [0x412fd050]
[    0.000000] Linux version 6.18.2-1.0.0-gf49f45233f7b (oe-user@oe-host) (aarch64-poky-linux-gcc (GCC) 15.2.0, GNU ld (GNU Binutils) 2.46) #1 SMP PREEMPT Wed Feb 11 18:37:47 UTC 2026
[    0.000000] KASLR disabled due to lack of seed
[    0.000000] Machine model: NXP FRDM-IMX93

<snip>

[    3.764456] Freeing unused kernel memory: 2112K
[    3.769088] Run /sbin/init as init process
```

5. systemd init system (again, full output omitted)

```
Welcome to Poky (Yocto Project Reference Distro) 5.3.99+snapshot-fff0a8fb3ee6925883b8e662ee2ca6ea33990c10 (wrynose)!

[  OK  ] Created slice Slice /system/getty.
[  OK  ] Created slice Slice /system/modprobe.
[  OK  ] Created slice Slice /system/serial-getty.
[  OK  ] Created slice User and Session Slice.
[  OK  ] Started Dispatch Password Requests to Console Directory Watch.
[  OK  ] Started Forward Password Requests to Wall Directory Watch.
         Expecting device /dev/ttyLP0...
[  OK  ] Reached target NFS client services.
[  OK  ] Reached target Path Units.
[  OK  ] Reached target Preparation for Remote File Systems.
[  OK  ] Reached target Remote File Systems.
[  OK  ] Reached target Slice Units.
[  OK  ] Reached target Swaps.
[  OK  ] Listening on RPCbind Server Activation Socket.
[  OK  ] Reached target RPC Port Mapper.
[  OK  ] Listening on Syslog Socket.

<snip>

         Starting Network Management...
[  OK  ] Started Network Management.
[  OK  ] Reached target Multi-User System.
[  OK  ] Reached target Network.
         Starting Enable Persistent Storage in systemd-networkd...
         Starting Wait for Network to be Online...
[  OK  ] Finished Enable Persistent Storage in systemd-networkd.
[  OK  ] Reached target Hardware activated USB gadget.
         Starting Virtual Console Setup...
[  OK  ] Finished Virtual Console Setup.
```

6. The login prompt

```
Poky (Yocto Project Reference Distro) 5.3.99+snapshot-fff0a8fb3ee6925883b8e662ee2ca6ea33990c10 imx93-11x11-frdm ttyLP0

imx93-11x11-frdm login:
```

While not printing on its own, traces of the Op-TEE also being present can be found inside the
Linux kernel message buffer (a.k.a. dmesg):

```
[    1.644824] optee: probing for conduit method.
[    1.649327] optee: revision 4.8 (e7ed997213779e3d)
[    1.649762] optee: dynamic shared memory is enabled
[    1.659822] optee: initialized driver
```

The very basic machine file, coupled with the support already present inside the various software
components, did its magic and brought the system to a complete boot. Something is still missing
(e.g., kernel modules, for which the directive `IMAGE_INSTALL:append = " kernel-modules" can be
added to the `local.conf` as a quick-and-dirty solution), but it's satisfying to reach the login
prompt without fighting with the hardware debugger, for once.

Shall the machine file be contributed to `meta-freescale`? Maybe, but let's wait for the first PR to
be accepted before rushing to it (or the support wouldn't even be functional).

### Day 3: Boot time measurement

**TL;DR**: boot time of the booting system is measured as 22 seconds, of which ~7 spent in the
bootloading phase.

Now that the device is booting, it's time to measure the value of the boot time to use as a
starting point for future optimizations.

Among all the methods that can be used to measure the boot time, the "external" one based on
`grabserial` is probably the simplest - even if not the most accurate - one. It is based on output
on a serial line and in particular on the time difference between two chosen prints; it is thus
clear that everything that is not printed cannot be measured. Its major selling point is that no
instrumentation is required on a system that already prints to a serial line its boot trace, and is
thus perfect for the device under analysis.

Starting `grabserial` as:

```sh
grabserial --device=/dev/ttyACM0 --baudrate=115200 --time
```

it can be observed that the total time between the first print and the latest (that is, the login
prompt) reaches almost 23 seconds:

```
[0.000001 0.000001]
[0.000114 0.000113] U-Boot SPL 2025.04-g4ddbad60eff3 (Nov 19 2025 - 07:56:58 +0000)
[0.011566 0.011452] PMIC: PCA9451A
[0.011966 0.000400] PMIC: Over Drive Voltage Mode

<snip>

[22.842030 2.022011] Poky (Yocto Project Reference Distro) 5.3.99+snapshot-fff0a8fb3ee6925883b8e662ee2ca6ea33990c10 imx93-11x11-frdm ttyLP0
[22.843699 0.001669]
[22.843709 0.000010] Type 'root' to login with superuser privileges (no password will be asked).
[22.852661 0.008952]
[22.852698 0.000037] imx93-11x11-frdm login:
```

This is more or less expected, since the system is printing a lot (and printing to a serial line is
usually an expensive operation!) and moreover some delay waiting for user input is still present in
U-Boot.

Speaking of U-Boot, it can be observed that 1/4 of the total time is spent in thebootloading phase,
while 3/4 is Linux kernel and userspace:

```
[6.167836 0.000458] Running BSP bootcmd ...
[6.292699 0.124863] switch to partitions #0, OK
[6.293553 0.000854] mmc1 is current device
[6.417961 0.124408] ** No boot file defined **
[6.802913 0.384952] 36211200 bytes read in 379 ms (91.1 MiB/s)
[6.803877 0.000964] Booting from mmc ...
[6.817215 0.013338] 61368 bytes read in 2 ms (29.3 MiB/s)
[6.818098 0.000883] ## Flattened Device Tree blob at 83000000
[6.818721 0.000623]    Booting using the fdt blob at 0x83000000
[6.819060 0.000339] Working FDT set to 83000000
[6.839662 0.020602]    Using Device Tree in place at 0000000083000000, end 0000000083011fb7
[6.840230 0.000568] Working FDT set to 83000000
[6.856365 0.016135]
[6.856410 0.000046] Starting kernel ...
[6.856706 0.000296]
[6.875977 0.019271] [    0.000000] Booting Linux on physical CPU 0x0000000000 [0x412fd050]
```

and in particular, jump to userspace is around the 11 seconds mark:

```
[11.303824 0.009562] [    3.780903] Freeing unused kernel memory: 2112K
[11.304881 0.001057] [    3.785588] Run /sbin/init as init process
```

To summarize, a verbose boot from SD card can roughly be divided in:

| Stage        | Start time (s) | Duration (s) |
| ------------ | -------------- | ------------ |
| U-Boot SPL   |  0             |  0.43        |
| TF-A         |  0.43          |  0.63        |
| U-Boot full  |  1.06          |  5.85        |
| Linux kernel |  6.91          |  4.50        |
| Userspace    | 11.40          | 11.45        |

The full boot captured with `grabserial` can be found [here](files/grabserial_imx_bsp.txt).

### Day 4: Back to theory

**TL;DR**: some theory on the boot flow for the i.MX93 SoC is presented, highlighting that most of
the components are contained inside SoC-specific structures called _boot containers_.

Before starting to customize the system to reach the final goal, it's worth stopping for a while to
understand the platform-specific details of it, with a primary focus on the boot sequence.

From the information present on the [Technical Reference Manual](#referenced-documents), the i.MX93
seems a pretty standard "low-end" ARM64 system, with the "low-" in this denomination coming from the
fact that no [System Control Processor (SCP)](https://developer.arm.com/documentation/dui0922/g/introduction/the-system-control-processor?lang=en)
is present; other SoCs from NXP belonging to the same generation (such as the i.MX95) instead
include one. A Cortex-M33 is indeed present inside the package, but it's meant to be used as an
auxiliary processor for low-power and/or real-time tasks rather than a SCP.

A part from the main Cortex-A55 cluster and the aforementioned Cortex-M33, a processor dedicated
to security functionalities called ELE (EdgeLock Enclave) is present. The firmare for this processor
is loaded as part of the processor boot sequence.

#### Image containers and authenticated boot

During the boot, the ROM code loads firware images from one or more "image containers", a structure
defined by NXP and containing both data and associated metadata; the images are authenticated before
the processor they are meant for is started.

Boot authentication is performed by the firmware running on the ELE, using one or more public keys
written in a OTP (One-Time Programmable) area of the processor. The ELE firmware itself is
authenticated using a key written by NXP, while other firmwares can be tied to keys written by the
user.

A image container is composed by a header with some metadata plus one or more data blocks; each of
the latter is associated with a load address and an entry point, plus some flags. A signature block
is part of the header and can be used to authenticate the whole container.

During the initial boot phases, the ROM code loads firmware components from either one or two boot
containers, depending on what it finds on the chosen boot medium; if present, the first one is
signed by NXP and contains the ELE firmware, while the second is mandatory and contains other
firmware components. A third container can be also be appended for further loading by firmware
components (more on this later).

Details on the image containers can be found on the [Technical Reference Manual](#referenced-documents).

#### Boot modes

The startup the ROM code can be configured in two different ways:

- Single Boot: the Cortex-A55 ROM code loads and starts all firmware components, including the
  Cortex-M33 (if present inside the image container);
- Low Power Boot: the Cortex-M33 ROM code loads and starts the ELE firmare and the firmware for the
  Cortex-M33 itself.

The subsequent analysis will focus on the Single Boot mode only.

#### Boot stages

From a firmware/software point-of-view, the following boot flow can be identified:

```mermaid

flowchart TD
  rom["ROM Code"]
  ele["ELE firmware"]
  spl["U-Boot SPL"]
  m33["Cortex-M33 FW"]
  tfa["Trusted Firmware A"]
  optee["OP-TEE"]
  uboot["U-Boot full"]
  kernel["Linux kernel"]
  userspace["systemd/Linux userspace"]

  rom-->ele
  rom-.->m33
  rom-->spl
  spl-->tfa
  tfa-->optee
  tfa-->uboot
  uboot-.->m33
  uboot-->kernel
  kernel-.->m33
  kernel-->userspace
```

> The ELE firmware is optional, unless a OTP fuse making it mandatory has been burned.

> The Cortex-M33 firmware can be started by one among the ROM code, U-Boot full or the Linux kernel,
  depending on the usecase.

While the graph above is an acceptable representation of the _logical_ boot flow, it does not show
who does what in term of actual loading from nonvolatile memory and subsequent authentication.
In fact, the Trusted Firmware A, the OP-TEE and the U-Boot are all loaded by the SPL from a
[image container](#image-containers-and-authenticated-boot) (separated from the one containing ELE,
SPL and CM33 firmwares) through ROM code facilities; an excerpt from `u-boot-imx` (`lf_v2025.04`)
showing the load function follows (taken from `arch/arm/mach-imx/romapi.c`):

```c
u32 rom_api_download_image(u8 *dest, u32 offset, u32 size)
{
	u32 xor = (uintptr_t)dest ^ offset ^ size;
	volatile gd_t *sgd = gd;
	u32 ret;

	ret = g_rom_api->download_image(dest, offset, size, xor);
	set_gd(sgd);

	return ret;
}
```

 Moreover,
all firmwares loaded from [image containers](#image-containers-and-authenticated-boot) are
(or, better, can be) authenticated by the ELE firmware after a request to do so by the SPL.

Finally, it shall be noted that not all stages run on the Cortex-A55 at the same level of privilege:

| Stage               | Execution step  | Exception level |
| ------------------- | --------------- | --------------- |
| ROM Code            | BL1             | EL3             |
| U-Boot SPL          | BL2             | EL3             |
| Trusted Firmware A  | BL31            | EL3             |
| OP-TEE              | BL32            | Secure EL1      |
| U-Boot full         | BL33            | Non Secure EL1  |
| Linux kernel        | BL33            | Non Secure EL1  |
| Userspace           | BL33            | EL0             |

More details on the execution steps can be found inside the
[Trusted Firmware documentation](#referenced-documents).

#### Some considerations

From the theoretical analysis presented above, it can be concluded (or at least this is the Author's
idea) that the boot flow proposed by NXP is heavily platform-dependent and for the loading part
resolves to calling APIs exposed by the ROM code. While this is not inherently bad, it prevents an
easy porting of a boot solution from one platform to a different one. Moreover, complex boot schemes
(e.g.: lower-level bootloader on a boot medium and subsequent stages on another) cannot be obtained
with these facilities only.

On the authentication part, all components are assumed as being signed by the same key(s) used by
the initial bootloader (i.e., SPL); again, this is not a limitation _per se_, but can lead to the
same private key being shared among very different entities.

On the build system side, the image containers are assembled by the `imx-mkimage` tool, which (as
the name implies) is limited to i.MX processors only; some support exists in mainline U-Boot, at
the cost of non-trivial build-time dependencies.

The next steps of the journey will necessarily need to take into consideration some of these
observations.

### Day 5: Some more theory, this time with numbers

Given the list of components that are loaded at boot time seen previously, it's now time to
understand what is loaded where, that is, how the various firmware are placed in memory.
While the Reference Manual can be of help to determine what are the base addresses of the various
memories present on the system, it's no good at indicating what the implementor decided to load
there.

The source of knoweledge in this case shall then be:
  * the source code for `imx-mkimage`, that is, the tool used to assemble the
    [image containers](#image-containers-and-authenticated-boot)
  * the devicetree for the i.MX93 FRDM
  * the configuration and/or source code for `u-boot-imx`

However, knowing the base addresses of the various memories _is_ useful, so here they are:

| Memory type     | Base address | Size                |
| --------------- | ------------ | ------------------- |
| On-chip SRAM    |  0x20480000  | 0x000A0000 (640KiB) |
| Cortex-M33 TCM  |  0x201E0000  | 0x00040000 (256KiB) |
| DDR             |  0x80000000  | 0x80000000   (2GiB) |

#### U-Boot

##### SPL

The U-Boot SPL is loaded at `0x2049A000` (and thus in OCRAM) by the ROM code, as this is both the
address set by the the SPL configuration itself (through the `CONFIG_SPL_TEXT_BASE`) and inside the
`soc.mak` Makefile for `imx-mkimage`:

```makefile
SPL_LOAD_ADDR ?= 0x2049A000
```

Additional memory allocations in OCRAM for the U-Boot SPL are the stack (with `CONFIG_SPL_STACK`
set to `0x20519dd0`) and the BSS (with `CONFIG_SPL_BSS_START_ADDR` set to `0x2051a000` and its
maximum size limited to `0x2000` through `CONFIG_SPL_BSS_MAX_SIZE`); the heap is instead placed in
DDR memory at `0x83200000` for a maximum size of `0x80000` (set respectively through
`CONFIG_SPL_CUSTOM_SYS_MALLOC_ADDR` and `CONFIG_SPL_SYS_MALLOC_SIZE`).

It is worth noting that no self relocation is performed by the U-Boot SPL.

##### U-Boot full

The U-Boot "full" environemnt is loaded by the SPL at `0x80200000`, following the instructions
found inside the image container:

```makefile
UBOOT_LOAD_ADDR ?= 0x80200000
```

The same address is used inside the configuration:

```
CONFIG_TEXT_BASE=0x80200000
```

#### Trusted Firmware A

The Trusted Firmware A is loaded to - and executes from - the OCRAM area; its loading address of
`0x204E0000` is declared inside the `soc.mak` Makefile for `imx-mkimage` as:

```makefile
ATF_LOAD_ADDR ?= 0x204E0000
```

#### OP-TEE

The OP-TEE is loaded to - and executes from - a dedicated DDR portion; its loading address of
`0x96000000` is declared inside the `soc.mak` Makefile for `imx-mkimage` as:

```makefile
TEE_LOAD_ADDR ?= 0x96000000
```

Interestingly enough, no mention of this address is present inside the Linux kernel devicetree nor
the equivalent devicetree for U-Boot; the latter only has a `/firmware/optee` node:

```dts
firmware {
	optee {
		compatible = "linaro,optee-tz";
		method = "smc";
	};
};
```

Since a carveout region for this memory is indeed required
(or the executing U-Boot / Linux system would overwrite OP-TEE data, or worse accessing it), the
start and size of this region is passed by the TF-A to the U-Boot:

```makefile
BL32_BASE               ?=      0x96000000
BL32_SIZE               ?=      0x02000000
```

```c
void bl31_early_platform_setup2(u_register_t arg0, u_register_t arg1,
		u_register_t arg2, u_register_t arg3)
{

	<...>

	/* Pass TEE base and size to bl33 */
	bl33_image_ep_info.args.arg1 = BL32_BASE;
	bl33_image_ep_info.args.arg2 = BL32_SIZE;

	<...>
}
```

for a subsequent modification of the Linux kernel devicetree, done by U-Boot full with its
`optee_copy_fdt_nodes()` function.

#### Cortex-M33 firmware

If included into the image container, the firmware for the Cortex-M33 is loaded at the start of its
TCM area, i.e., at `0x201E0000`.

> NOTE: the same TCM area has a different base address, equal to `0x0FFE0000`, when accessed by the
  Cortex-M33.

#### Linux kernel

loadfdt=fatload mmc ${mmcdev}:${mmcpart} ${fdt_addr_r} ${fdtfile}
The Linux kernel image is loaded by U-Boot full at `0x80400000` (U-Boot's `CONFIG_SYS_LOAD_ADDR`),
while its FDT binary at `0x83000000` (no confgig option here, but rather the `fdt_addr_r` U-Boot
environment variable):

```
fdt_addr_r=0x83000000

loadimage=fatload mmc ${mmcdev}:${mmcpart} ${loadaddr} ${image}
loadfdt=fatload mmc ${mmcdev}:${mmcpart} ${fdt_addr_r} ${fdtfile}
```

If booting a signed "OS container" (that the Author has no knoweledge of), this is loaded instead
at `0x98000000`:

```
cntr_addr=0x98000000

cntr_file=os_cntr_signed.bin
loadcntr=fatload mmc ${mmcdev}:${mmcpart} ${cntr_addr} ${cntr_file}
```

#### Other

##### Inter-Processor communication

Inter-Processor Communication between the Cortex-A55 cluster and the Cortex-M33 happens through
several shared memory areas:

- two pairs of VirtIO vrings on DDR, covering an area from `0xa4000000` to `0xa4020000`
- a buffer, also in DDR, from `0xa4020000` to `0xa4120000`
- the area in which the resource table is stored, from `0x2021e000` to `0x2021f000` (and thus
  located inside the Cortex-M33 TCM)

These areas are defined inside the Linux kernel's devicetree:

```dts
vdev0vring0: vdev0vring0@a4000000 {
	reg = <0 0xa4000000 0 0x8000>;
	no-map;
};

vdev0vring1: vdev0vring1@a4008000 {
	reg = <0 0xa4008000 0 0x8000>;
	no-map;
};

vdev1vring0: vdev1vring0@a4010000 {
	reg = <0 0xa4010000 0 0x8000>;
	no-map;
};

vdev1vring1: vdev1vring1@a4018000 {
	reg = <0 0xa4018000 0 0x8000>;
	no-map;
};

rsc_table: rsc-table@2021e000 {
	reg = <0 0x2021e000 0 0x1000>;
	no-map;
};

vdevbuffer: vdevbuffer@a4020000 {
	compatible = "shared-dma-pool";
	reg = <0 0xa4020000 0 0x100000>;
	no-map;
};
```

##### DRAM timings stash area

During suspend-to-RAM, the DDR timings are saved into the last portion of the OCRAM at `0x2051c000`.

#### Summary

Summarizing the data seen above, the following table can be derived:

| Component / function  | Start address   | End address   | Memory type | Notes             |
| --------------------- | --------------- | ------------- | ----------- | ----------------- |
| Cortex-M33 firmware   | 0x201E0000      | 0x2021E000    | CM33 TCM    | -                 |
| Cortex-M33 rsc table  | 0x2021E000      | 0x2021F000    | CM33 TCM    | -                 |
| ROM code reserved mem | 0x2021F000      | 0x20220000    | CM33 TCM    | -                 |
| U-Boot SPL            | 0x2049A000      | 0x204E0000    | OCRAM       | Startup only      |
| TF-A                  | 0x204E0000      | N/A           | OCRAM       | -                 |
| DRAM stash area       | 0x2051c000      | 0x20520000    | OCRAM       | -                 |
| U-Boot full           | 0x80200000      | N/A           | DDR         | Startup only      |
| Linux kernel image    | 0x80400000      | N/A           | DDR         | -                 |
| Linux kernel FDT      | 0x83000000      | N/A           | DDR         | -                 |
| OP-TEE                | 0x96000000      | 0x98000000    | DDR         | -                 |
| Cortex-M33 IPC vrings | 0xa4000000      | 0xa4020000    | DDR         | -                 |
| Cortex-M33 buffer     | 0xa4020000      | 0xa4120000    | DDR         | -                 |

### Day 6: linux-mainline

**TL;DR**: the mainline Linux kernel is used with the help of the `meta-linux-mainline` layer.

Now that the system is booting as expected, it's time to start pursuing the initial goals, one of
them being the usage of the upstream (i.e.: mainline) Linux kernel.

The [`meta-linux-mainline`](https://github.com/betafive/meta-linux-mainline) Yocto layer provides a
ready-to-use integration of all the "interesting" kernel versions, that is, all LTSs, latest stable
and latest mainline (tracking directly the latest tag on Linus' `master` branch); to use it, it's
sufficient to clone it and add it to `conf/bblayers.conf`:

```
BBLAYERS:append = " ${LAYERDIR}/meta-linux-mainline"
```

Then, the right kernel provider shall be set inside `local.conf` (the `:forcevariable` is needed to
overwrite all the `:use-<whatever>-bsp` logic provided by `meta-freescale`):

```
PREFERRED_PROVIDER_virtual/kernel:forcevariable = "linux-mainline"
```

The `virtual/kernel` package alias should now already be configuring the build as required; let's
see:

```sh
bitbake virtual/kernel

<...>

0: linux-mainline-7.0-r0 do_fetch - 38s (pid 13144)  25% |#######                      | 4.62 MiB/s
```

Once the build is complete and the image flashed to the device, it's easy to verify the kernel
version with the `uname` command:

```
root@imx93-11x11-frdm:~# uname -a
Linux imx93-11x11-frdm 7.0.0 #1 SMP PREEMPT Sun Apr 12 20:48:06 UTC 2026 aarch64 GNU/Linux
```

The time to jump in userspace it's comparable with the one obtained previously with `linux-imx`;
this was expected, since most of this time is spent before the Linux kernel is even started:

```
[10.595476 0.009626] [    2.131674] Freeing unused kernel memory: 3328K
[10.596664 0.001188] [    2.136353] Run /sbin/init as init process
```

Feature-wise, however, the mainline kernel is not yet complete for the i.MX93 platform; as of
version 7.0, support for e.g. the video output is still missing, with just
[tiny bits](https://lore.kernel.org/all/20251215-v6-18-topic-imx93-blkctrl-v3-0-51dbd1333938@pengutronix.de/)
that still haven't reach mainline. Since version 7.1 should owever be in much better shape, the
cherry-picking activity will be postponed for a bit.

### Day 7: Mainline U-Boot

**TL;DR**: the U-Boot used on the system is moved to the tip of the `master` branch after some
minor struggle.

While a specific Yocto layer exists for the mainline version of the Linux kernel, this is not the
case for U-Boot. This is not a bad thing, though, since `openembedded-core` tracks closely the
latest release version of this bootloader.

By default, the `meta-freescale` layer sets `u-boot-imx` as the preferred provider for U-Boot, but
this can easily be changed through the `local.conf` configuration file:

```
PREFERRED_PROVIDER_virtual/bootloader:forcevariable = "u-boot"
UBOOT_CONFIG_BASENAME:forcevariable = "imx93_frdm"
UBOOT_PROVIDES_BOOT_CONTAINER:forcevariable = "1"
```

Unfortunately, the defconfig for the i.MX93 FRDM platform has a different name, so the
`UBOOT_CONFIG_BASENAME` has to be set alongside `PREFERRED_PROVIDER_virtual/bootloader`; moreover,
U-Boot can be used to replace `imx-mkimage` to supply the platformspecific boot file format (i.e.,
`imx-boot`) and this ability can be exploited setting `UBOOT_PROVIDES_BOOT_CONTAINER` to `1`.

Unfortunately, the first build with this configuration fails during the compilation step:

```
| WARNING '/home/francesco/YOCTO/build.imx9/tmp/work/imx93_11x11_frdm-poky-linux/u-boot/2026.01/sources/u-boot-2026.01/bl31.bin' not found, resulting binary may be not-functional
| WARNING '/home/francesco/YOCTO/build.imx9/tmp/work/imx93_11x11_frdm-poky-linux/u-boot/2026.01/sources/u-boot-2026.01/mx93a1-ahab-container.img' not found, resulting binary may be not-functional
|   /home/francesco/YOCTO/build.imx9/tmp/work/imx93_11x11_frdm-poky-linux/u-boot/2026.01/sources/u-boot-2026.01/tools/binman/binman   --toolpath ./tools  build -u -d ./u-boot.dtb -O . -m --allow-missing --fake-ext-blobs  -I . -I /home/francesco/YOCTO/build.imx9/tmp/work/imx93_11x11_frdm-poky-linux/u-boot/2026.01/sources/u-boot-2026.01 -I /home/francesco/YOCTO/build.imx9/tmp/work/imx93_11x11_frdm-poky-linux/u-boot/2026.01/sources/u-boot-2026.01/board/freescale/imx93_frdm -I arch/arm/dts -a of-list="imx93-11x11-frdm"  -a atf-bl1-path= -a atf-bl31-path= -a tee-os-path= -a ti-dm-path= -a opensbi-path= -a default-dt="imx93-11x11-frdm" -a scp-path= -a rockchip-tpl-path= -a spl-bss-pad= -a tpl-bss-pad=1 -a vpl-bss-pad=1 -a spl-dtb=y -a tpl-dtb= -a vpl-dtb= -a pre-load-key-path= -a of-spl-remove-props="interrupt-parent interrupts"
| Image 'u-boot-spl-ddr' is missing external blobs and is non-functional: ddr-1d-imem-fw ddr-1d-dmem-fw ddr-2d-imem-fw ddr-2d-dmem-fw
|
| /binman/u-boot-spl-ddr/ddr-1d-imem-fw (lpddr4_imem_1d_v202201.bin):
|    Missing blob
|
| /binman/u-boot-spl-ddr/ddr-1d-dmem-fw (lpddr4_dmem_1d_v202201.bin):
|    Missing blob
|
| /binman/u-boot-spl-ddr/ddr-2d-imem-fw (lpddr4_imem_2d_v202201.bin):
|    Missing blob
|
| /binman/u-boot-spl-ddr/ddr-2d-dmem-fw (lpddr4_dmem_2d_v202201.bin):
|    Missing blob
|
| Image 'u-boot-spl-ddr' has faked external blobs and is non-functional: lpddr4_imem_1d_v202201.bin lpddr4_dmem_1d_v202201.bin lpddr4_imem_2d_v202201.bin lpddr4_dmem_2d_v202201.bin

<...>

ERROR: Task (/home/francesco/SRC/YOCTO2/layers/openembedded-core/meta/recipes-bsp/u-boot/u-boot_2026.01.bb:do_compile) failed with exit code '1'
```

This is not really unexpected, given the number of artifacts that are required for a complete build
of the aforementioned `u-boot-imx` boot image. Digging through the `meta-freescale` recipes, it
seems that a dedicated `imx-boot-container.bbclass` is there to help with this kind of dependency,
along with another (`uuu_bootloader_tag.bbclass`) for "proper" SD card support.

Let's try to add these classes through a `.bbappend` file right inside `meta-freescale`, under
`recipes-bsp/u-boot/u-boot_%.bbappend`:

```
inherit imx-boot-container
inherit uuu_bootloader_tag
```

...just to fall into another error condition:

```
ERROR: u-boot-1_2026.01-r0 do_deploy_setscene: Recipe u-boot is trying to install files into a shared area when those files already exist. The files and the manifests listing them are:
  /home/francesco/SRC/YOCTO/build.imx9/tmp/deploy/images/imx93-11x11-frdm/imx-boot
    (matched in manifest-imx93_11x11_frdm-imx-boot.deploy
manifest-imx93_11x11_frdm-imx-atf.deploy)
  /home/francesco/SRC/YOCTO/build.imx9/tmp/deploy/images/imx93-11x11-frdm/imx-boot.tagged
    (matched in manifest-imx93_11x11_frdm-imx-boot.deploy)
Please adjust the recipes so only one recipe provides a given file.
```

This is again not really unexpected: now both the `imx-boot` and `u-boot` recipes are providing the
boot files, and Bitbake is sufficiently advanced to notice this and complain about it. A proper
solution could probably be crafted through a `PREFERRED_PROVIDER` definition, but let's just solve
the issue for the time being:

```
bitbake -c cleanall imx-boot
bitbake core-image-full-cmdline
```

After flashing the freshly built `core-image-full-cmdline` to the SD card, is time to turn on the
device and boot:

```
U-Boot SPL 2026.01 (Jan 05 2026 - 20:49:22 +0000)
PMIC: Over Drive Voltage Mode
DDR: 3733MTS
DDR: 3733MTS
found DRAM 2GB DRAM matched
M33 prepare ok
Normal Boot
Trying to boot from BOOTROM
Boot Stage: Primary boot
image offset 0x8000, pagesize 0x200, ivt offset 0x0
Load image from 0x51800 by ROM_API
NOTICE:  TRDC init done
NOTICE:  BL31: v2.12.0(release):lf-6.18.2-1.0.0
NOTICE:  BL31: Built : 07:53:18, Feb 10 2026
```

And that's all. SPL clearly starts, as well as the TF-A firmware, but then nothing.

#### A tale of two U-Boot flavours

After a short but painful debug session, the reason behind the boot hang reveals itself: the
mainline U-Boot version does not support the loading of OP-TEE, and thus the TF-A hangs when
trying to start it; the U-Boot flavour shipped with `u-boot-imx`, as well as the boot files
produced by `imx-boot`, are instead including it, and this explains why the mix-up is not working.

Let's put OP-TEE aside for the moment, as it would require another entire journey to be explored,
and just go without it; this can be obtained simply removing it from the `MACHINE_FEATURES`, another
task that can be delegated to the `local.conf`:

```
MACHINE_FEATURES:remove = "optee"
```

A compilation round later, the device is now booting:

```
U-Boot 2026.01 (Apr 26 2026 - 13:46:01 +0000)

Reset Status: POR

CPU:   NXP i.MX93(52) Rev1.1 A55 at 1700 MHz
CPU:   Industrial temperature grade (-40C to 105C) at 31C
Model: NXP i.MX93 11X11 FRDM board
DRAM:  2 GiB
Core:  197 devices, 23 uclasses, devicetree: separate
WDT:   Started wdog@42490000 with servicing every 1000ms (40s timeout)
MMC:   FSL_SDHC: 0, FSL_SDHC: 1
Loading Environment from MMC... Reading from MMC(1)... *** Warning - bad CRC, using default environment

In:    serial@44380000
Out:   serial@44380000
Err:   serial@44380000
switch to partitions #0, OK
mmc1 is current device
Net:   No ethernet found.
Hit any key to stop autoboot: 0
Scanning for bootflows in all bootdevs
Seq  Method       State   Uclass    Part  Name                      Filename
---  -----------  ------  --------  ----  ------------------------  ----------------
Scanning global bootmeth 'efi_mgr':
Cannot persist EFI variables without system partition
  0  efi_mgr      ready   (none)       0  <NULL>
** Booting bootflow '<NULL>' with efi_mgr
Loading Boot0000 'mmc 1' failed
Loading Boot0001 'mmc 0' failed
EFI boot manager: Cannot load any image
Boot failed (err=-14)
Scanning bootdev 'mmc@42850000.bootdev':
Scanning bootdev 'mmc@42860000.bootdev':
No more bootdevs
---  -----------  ------  --------  ----  ------------------------  ----------------
(1 bootflow, 1 valid)
Running BSP bootcmd ...
switch to partitions #0, OK
mmc1 is current device
41773568 bytes read in 1749 ms (22.8 MiB/s)
37214 bytes read in 4 ms (8.9 MiB/s)
## Flattened Device Tree blob at 83000000
   Booting using the fdt blob at 0x83000000
Working FDT set to 83000000
   Loading Device Tree to 000000008fff3000, end 000000008ffff15d ... OK
Working FDT set to 8fff3000

Starting kernel ...
```

The output of `grabserial` shows that slightly less than 3 seconds have also been removed from the
boot time - but the lack of OP-TEE shall be considered:

```
[7.658198 0.000961] [    2.576516] Run /sbin/init as init process
```

#### Moving to "real" upstream U-Boot

The U-Boot version supplied by `openembedded-core` at the time of writing is the `v2026.01` tag;
while more recent than the one supplied by `u-boot-imx` (`v2025.04`), it does not satisfy the
Author's definition of "upstream". Let's then move to the tip of the `master` branch, again with
the help of `local.conf`:

```
# Use tip of master branch for U-Boot
SRC_URI:pn-u-boot = "git://source.denx.de/u-boot/u-boot.git;protocol=https;branch=master"
SRCREV:pn-u-boot = "${AUTOREV}"
```

> NOTE: this is NOT suitable for a production environment, as (among other things) forces Bitbake
  to contact the remote repository at each recipe parsing.

Yet another build error related to the `mkeficapsule` tool leads to the discovery of
[a patch](https://lore.kernel.org/all/20260408130553.819420-1-fra.schnyder@gmail.com/)
still not merged to `openembedded-core` thougth for this very error on U-Boot versions greater
than `v2026.04`; since this is the case, a fixup can be applied again inside the `local.conf`:

```
# Add P11 support to GnuTLS for mainline U-Boot
PACKAGECONFIG:append:pn-gnutls-native = " p11-kit"
```

Another round of compilation + flashing leads then to a successful boot:

```
U-Boot SPL 2026.04 (Apr 24 2026 - 18:49:27 +0000)
```

Strangely enough, another second or so of boot time was shaved - this will need to be investigated
thoroughly, sooner or later:

```
[6.377049 0.009204] [    2.248497] Freeing unused kernel memory: 3328K
[6.378045 0.000997] [    2.253164] Run /sbin/init as init process
```

### Day 8: the Falconer

**TL;DR**: U-Boot's Falcon boot mode is briefly analyzed, then implemeted using Yocto-provided FIT
as boot image.

Now that the upstream u-boot is booting, it's time to move from a regular, U-Boot-proper based boot
to the so-called Falcon boot, in which is the SPL that acts as the sole bootloader.

> NOTE: most boot time optimization guides suggest to start optimizing from the end of the boot
  sequence (i.e.: the userspace application) and then proceed backwards, with the bootloader being
  the latest component to trim down. While agreeing in principle, the Author decided to start from
  the U-Boot, hoping that more control on the first boot elements would simplify the entire
  optimization task.

#### Some theoretical background

The Falcon boot is a mode of operation in which the SPL does not load the U-Boot proper image, but
instead the Linux kernel. The goal is to reduce the amount of code executed during the very first
stages, at the expense of less flexibility (as the U-Boot console is not there) and more custom code
(since most Falcon boot implementations require some arch- or board-specific logic).

Just like a regular boot, the Falcon boot can load and start the Linux kernel in a number of way,
including raw images (i.e., Image + DTB), a FIT image (more on that later) or the plethora of
platform-specific boot image formats.

More details can be found in [the U-Boot documentation about Falcon Mode](#referenced-documents)

#### What about the i.MX93?

On the i.MX93, enabling the Falcon boot would mean to have the TF-A start the Linux kernel instead
of the U-Boot binary:

| Before (regular boot)                             | After (Falcon boot)                     |
| ------------------------------------------------- | --------------------------------------- |
| SPL -> TF-A -> (OP-TEE) -> U-Boot -> Linux kernel | SPL -> TF-A -> (OP-TEE) -> Linux kernel |

Turns out that, while not included in the sourfce code from NXP by default, an
[application note](https://docs.nxp.com/bundle/AN14093/page/topics/bootloader_optimizations.html)
and an associated [Yocto layer](https://github.com/nxp-imx-support/meta-imx-fastboot) exists to
enable Falcon boot for the i.MX93. Unfortunately, the approach proposed there has at least three
limitations:
  - it is based on an outdated U-Boot version (at the time of writing, `v2025.04`);
  - it exploits a lot of platform-specific components, including `imx-mkimage` for the i.MX boot
    image format (i.e., `imx-boot`);
  - secure boot is supported only partially, with a far-from-clear status.

After some consideration, the Author decided to opt for a more generic approach based on FIT images.
A part from the points above, this solution would also bring much more separation of concerns
between the bootloader (SPL) and the other application-specific components (from the TF-A onward),
being them physically separated in memory instead of crammed inside the same boot image.

#### What's a FIT, anyway?

FIT is the acronym for Flattened Image Tree and indicates a binary file format used to store boot
files and associated configuration; different types of binaries, each one with its associated
metadata, are grouped in ore or more configurations for the bootloader to load.
The [FIT specifications](#referenced-documents), once part of the U-Boot tree, are now maintained
by the Open Source Firmware Foundation; version 1.0 was released mid-April of 2026 [^2], but the
original draft dates way back.

A FIT image can be generated starting from a devicetree source file (`.its`), where a specific
format is used to specify what binaries shall be included and where they shall be loaded by the
bootloader loading the FIT itself. Integrity and authenticity can be verified through a per-node or
per-configuration hash and associated signature.

It's the Author's opinion that FIT images should be preferred to plain "raw" images for a number of
reasons, including:
  - a FIT image can be engineered to contain all artifacts needed for a system, reducing the risk of
    misalignment among them;
  - there is native support for integrity and authenticity verification;
  - the format can easily be inspected using widely available tools (i.e., the devicetree compiler).

The Yocto project had supported FIT image creation since a long time.
[Quite recently](https://lists.openembedded.org/g/openembedded-core/message/217774), the support in
`openembedded-core` has been overhauled and made more flexible, and is now based on a
[`kernel-fit-image` class](https://docs.yoctoproject.org/ref-manual/classes.html#ref-classes-kernel-fit-image)
that can be inherited to create custom FIT images, with the `linux-yocto-fitimage` being a
general-purpose implementation. The Author himself contributed a
[small enhancement](https://lists.openembedded.org/g/openembedded-core/message/232145) to this class
meant to support the inclusion of arbitary loadables in a FIT image.

Another [alternative FIT image generation class](https://github.com/openembedded/meta-openembedded/blob/master/meta-oe/classes/fitimage.bbclass)
exists in `meta-oe`, with slightly different capabilities.

#### Changes to U-Boot

A number of tweaks are required in U-Boot to support the complex boot flow required for the i.MX93:
  - the bootloader shall be configured to boot from a FIT image, loading from it the Linux kernel,
    its devicetree blob and the TF-A binary (and maybe more, since OP-TEE support is in scope);
  - the kernel devicetree will need to be modified by the SPL just as the U-Boot proper does (e.g.,
    marking selected memory areas as reserved);
  - a dynamic kernel command line will need to be injected in the kernel devicetree.

The `SPL_OS_BOOT` configuration has to be enabled, but it won't be sufficient; the "simple" FIT
loading logic selcted by `CONFIG_SPL_LOAD_FIT` is not sufficient, as it does not load additional
firmware besides the kernela and the devicetree, and thus the "full" logic has to be selected
through `CONFIG_SPL_LOAD_FIT_FULL`. Since modifications of the loaded devicetree are foreseen,
`CONFIG_SPL_OF_LIBFDT` shall be selected as well.

After some preliminary code inspection and some trial-and-error (here omitted for brevity) a number
of small issues has been identified in the "full" FIT loading logic logic, and corresponding patches
has been sent to the U-Boot mailing list:

1. [boot: fit: fix FIT verification in SPL](https://lore.kernel.org/u-boot/20260428-spl_fit_full-v1-0-dde63beeaab1@valla.it/T/#me8cae4005b62a58a89d95cdfe4b6bf797a13110e)
2. [boot: fit: decompress kernel when in SPL](https://lore.kernel.org/u-boot/20260428-spl_fit_full-v1-0-dde63beeaab1@valla.it/T/#m958cda83d348bde00a0f7c3830f4f12205453f2d)
3. [boot: fit: enable FIT image post-processing in SPL](https://lore.kernel.org/u-boot/20260428-spl_fit_full-v1-0-dde63beeaab1@valla.it/T/#m3d6b80b7bfd760675c8b66c865619458056f271c)
4. [spl: call ft_board_setup() and ft_system_setup() if enabled](https://lore.kernel.org/u-boot/20260428-spl_fit_full-v1-0-dde63beeaab1@valla.it/T/#m1964025df056e81cb0eaaa32512b55a9bd1657eb)
5. [spl: fit: add ramdisk load](https://lore.kernel.org/u-boot/20260428-spl_fit_full-v1-0-dde63beeaab1@valla.it/T/#me5715db4e824f7db2c1a497af4faa609717bc4e8)

Additional changes has to be performed at arch- and board-level:

* `arch/arm/mach-imx/imx9/soc.c`: a combination of arch fixup and FIT post-process is used to
  select the TF-A as the image to start after the SPL:

```c
/* If booting from a FIT image, try to extract the TF-A load address and use
 * it as entrypoint instead of the kernel one. */

static ulong tfa_load_address = 0UL;

void board_fit_image_post_process(const void *fit, int node, void **p_image,
				  size_t *p_size)
{
	const char *value;
	u32 addr;
	int len;

	value = fdt_getprop(fit, node, "os", &len);
	if (!value)
		return;

	switch (genimg_get_os_id(value)) {
	case IH_OS_ARM_TRUSTED_FIRMWARE:
		addr = fdt_getprop_u32_default_node(fit, node, 0, "load", 0);
		if (addr != 0) {
			tfa_load_address = (ulong)addr;
			debug("%s: TF-A load address is %08lX\n", __func__,
			      tfa_load_address);
		} else {
			printf("%s: failed to get TF-A load address\n", __func__);
		}
		return;
	default:
		break;
	}
}

void spl_perform_arch_fixups(struct spl_image_info *spl_image)
{
	/* Jump to Linux through the TF-A */
	if (spl_image->os == IH_OS_LINUX && tfa_load_address != 0) {
		spl_image->os = IH_OS_ARM_TRUSTED_FIRMWARE;
		spl_image->entry_point = tfa_load_address;
	}
}
```

* `board/nxp/imx93_frdm/spl.c`: the boot device has to be selected correctly (default implementation
   uses the ROM-loaded binaries):

```c
int spl_board_boot_device(enum boot_device boot_dev_spl)
{
	switch (boot_dev_spl) {
	case SD1_BOOT:
	case MMC1_BOOT:
		return BOOT_DEVICE_MMC1;
	case SD2_BOOT:
	case MMC2_BOOT:
		return BOOT_DEVICE_MMC2;
	default:
		return BOOT_DEVICE_BOOTROM;
	}
}

void board_boot_order(u32 *spl_boot_list)
{
	spl_boot_list[0] = spl_boot_device();
	spl_boot_list[1] = BOOT_DEVICE_BOOTROM;
}
```

* `board/nxp/imx93_frdm/spl.c`: the correct root device has to be injected into the Linux kernel
  devicetree (this is typically done by U-Boot proper reading the `bootargs` environment variable):

```c
#if IS_ENABLED(CONFIG_OF_BOARD_SETUP) && CONFIG_IS_ENABLED(OF_LIBFDT)
const char *board_fdt_chosen_bootargs(const struct fdt_property *fdt_ba)
{
	char bootargs[256] = "console=ttyLP0,115200";

	const char *rootarg;

	switch (spl_boot_device()) {
	case BOOT_DEVICE_MMC1:
		rootarg = " root=/dev/mmcblk0p2 rootwait";
		break;
	case BOOT_DEVICE_MMC2:
	case BOOT_DEVICE_MMC2_2:
	default:
		rootarg = " root=/dev/mmcblk1p2 rootwait";
		break;
	}

	return strncat(bootargs, rootarg, sizeof(bootargs) - strlen(bootargs) - 1);
}

int ft_board_setup(void *blob, struct bd_info *bd)
{
	return fdt_chosen(blob);
}
#endif
```

* caches have to be enabled, or the access to DRAM will take ages;
* misc fixups have to be applied for the system to work correctly.

A patch with all the required changes follows:

1. [i.MX93 FRDM Falcon boot](files/0001-i.MX93-FRDM-Falcon-boot.patch)

> NOTE: this patch is not suitable for upstream submission, both because of its
  shape (it would need to be divided into atomic chunks) and its contents (that
  would have to be refined). Its submission will thus be postponed.

In addition to code changes, various configuration options have to be set for the Falcon boot to
work; they are presented below:

```
# Bump maximum size for SPL to the available space
CONFIG_SPL_MAX_SIZE=0x46000

# Enable Falcon mode
CONFIG_SPL_OS_BOOT=y
CONFIG_SPL_OS_BOOT_SECURE=y
# CONFIG_SPL_OS_BOOT_ARGS is not set

# Support loading of FIT image from FAT-partitioned MMC/SD device
CONFIG_SPL_MMC=y
# CONFIG_SPL_MMC_TINY is not set
# CONFIG_SPL_MMC_WRITE is not set
CONFIG_MMC_BROKEN_CD=y
CONFIG_SPL_FS_FAT=y
CONFIG_SPL_FS_FAT_DMA_ALIGN=y
CONFIG_SPL_FS_LOAD_PAYLOAD_NAME="u-boot-atf-container.img"
CONFIG_SPL_FS_LOAD_KERNEL_NAME="fitImage"
# CONFIG_SPL_FALCON_BOOT_MMCSD is not set
CONFIG_SYS_MMCSD_FS_BOOT=y
CONFIG_SYS_MMCSD_FS_BOOT_PARTITION=1

# FIT image load address
CONFIG_SYS_LOAD_ADDR=0x90000000

# Devicetree load address
CONFIG_SPL_PAYLOAD_ARGS_ADDR=0x83000000

# SPL FIT "full" support
CONFIG_FIT=y
CONFIG_FIT_FULL_CHECK=y
CONFIG_SPL_FIT=y
CONFIG_SPL_FIT_IMAGE_POST_PROCESS=y
CONFIG_SPL_FIT_PRINT=y
CONFIG_SPL_FIT_SIGNATURE=y
# CONFIG_SPL_FIT_IMAGE_TINY is not set
CONFIG_SPL_LOAD_FIT=y
CONFIG_SPL_LOAD_FIT_FULL=y

# FIT integrity and authenticity
CONFIG_SHA512=y
CONFIG_SPL_SHA512=y
CONFIG_SPL_RSA=y
CONFIG_SPL_RSA_VERIFY=y

# Devicetree post processing
CONFIG_SPL_OF_LIBFDT=y
CONFIG_OF_LIBFDT_OVERLAY=y

# Board-level support for Falcon boot
CONFIG_OF_BOARD_SETUP=y

# Support for TF-A
CONFIG_SPL_ATF=y

# Support for LZO-compressed kernel
CONFIG_SPL_LZO=y
```

It is useful to explain some of them (in the hope comments above are enough for the others):

* `CONFIG_SPL_MAX_SIZE=0x46000`: In the standard i.MX93 configuration the SPL size is capped at
  `0x26000` (152KiB); this is probably a leftover from the i.MX8 family, since the size of the
  on-chip SRAM is way bigger, also considering the space reserved for the ROM code.
  Bump it to 280KiB, to occupy all the space between it load address and the TF-A one (see the
  [previous explanation](#summary) on load addresses for details); the FIT "full" loading logic
  needs in fact much more space.
* `CONFIG_SPL_OS_BOOT=y` and `CONFIG_SPL_OS_BOOT_SECURE=y`: Enable secure Falcon boot.
* `CONFIG_SPL_FS_LOAD_KERNEL_NAME=fitImage`: Load a file named `fitImage` as the "kernel" payload.
* `CONFIG_SPL_FS_LOAD_PAYLOAD_NAME="u-boot-atf-container.img"`: Load a file named
  `u-boot-atf-container.img` in case the "kernel" payload is not found (and thus U-Boot proper
  needs to be loaded instead).
* `CONFIG_SYS_LOAD_ADDR=0x90000000`: Load the "kernel" payload at `0x90000000`; this is an arbitrary
  address chosen to be away from the real load addresses for kernel, devicetree and so on, since
  the SPL will need to load somewhere the FIT image before being able to copy images to their
  proper address.
* `# CONFIG_SPL_FALCON_BOOT_MMCSD is not set`: Loading of boot image from "raw" MMCSD (i.e., without
  the use of partitions) is not required.

#### Changes to TF-A

The TF-A needs a small - albeit fundamental - change, due to the way the Linux kernel boots on an
ARM64 processor. The devicetree address is in fact expected as `arg0`, but the TF-A does not pass
it by default; a small patch is thus neded:

1. [feat(imx93): pass FDT address to BL33 as arg0](files/0001-feat-imx93-pass-FDT-address-to-BL33-as-arg0.patch)

#### Yocto configuration

The Yocto build system can be configured to produce a FIT image as part of the build artifacts. The
basic configuration includes the actual FIT enablement, its inclusion in the boot files, the
selection of algorithms for node hashing and signing and for Linux kernel compression.

> NOTE: for the time being, node signing is disabled (but Yocto supports it).

```
# Enable FIT image
KERNEL_CLASSES += "kernel-fit-extra-artifacts"

# Add the FIT image to the boot file for WIC inclusion
IMAGE_BOOT_FILES:append = " fitImage"
WKS_FILE_DEPENDS:append = " linux-yocto-fitimage"

# Kernel fitImage Hash Algo
FIT_HASH_ALG = "sha512"

# Kernel fitImage Signature Algo
FIT_SIGN_ALG = "rsa4096"
FIT_SIGN_NUMBITS = "4096"

# Kernel compression
FIT_KERNEL_COMP_ALG = "lzo"
FIT_KERNEL_COMP_ALG_EXTENSION = ".lzo"
DEPENDS:append:pn-linux-mainline = " lzop-native"
```

In addition to these configurations, which are pretty much portable to any platform, the loading
addresses for the main components (kernel, devicetree and ramdisk) shall be specified, according
to [what is expected](#summary) by the specific platform:

```
UBOOT_ENTRYPOINT:forcevariable = "0x80200000"
UBOOT_DTB_LOADADDRESS:forcevariable = "0x83000000"
UBOOT_DTBO_LOADADDRESS:forcevariable = "0x83100000"
UBOOT_RD_LOADADDRESS:forcevariable = "0x84000000"
UBOOT_RD_ENTRYPOINT:forcevariable = "0x84000000"
```

| Variable                  | Address       | FIT image meaning               |
| ------------------------- | ------------- | ------------------------------- |
| `UBOOT_ENTRYPOINT`        | `0x80200000`  | Kernel load address             |
| `UBOOT_DTB_LOADADDRESS`   | `0x83000000`  | Devicetree load address         |
| `UBOOT_DTBO_LOADADDRESS`  | `0x83100000`  | Devicetree overlay load address |
| `UBOOT_RD_LOADADDRESS`    | `0x84000000`  | Initramfs load address          |
| `UBOOT_RD_ENTRYPOINT`     | `0x84000000`  | Initramfs entry point           |

Finally, the TF-A binary shall be included into the FIT image, with a load
address of `0x204E0000`:

```
# Kernel fitImage content
FIT_LOADABLES = "atf"
DEPENDS:append:pn-linux-yocto-fitimage = " imx-atf"

## FIT loadable: TF-A
FIT_LOADABLE_FILENAME[atf] = "bl31-imx93.bin"
FIT_LOADABLE_DESCRIPTION[atf] = "TF-A Firmware"
FIT_LOADABLE_TYPE[atf] = "tfa-bl31"
FIT_LOADABLE_OS[atf] = "arm-trusted-firmware"
FIT_LOADABLE_LOADADDRESS[atf] = "0x204E0000"
```

#### Let's release the Falcon

After yet another `bitbake` run and a flashing of the resulting
`core-image-full-cmdline`, the i.MX93 FRDM is... booting!

```
U-Boot SPL 2026.07-rc1 (May 02 2026 - 08:18:16 +0000)
PMIC: Over Drive Voltage Mode
DDR: 3733MTS
DDR: 3733MTS
found DRAM 2GB DRAM matched
M33 prepare ok
Normal Boot
Trying to boot from MMC2
## Loading standalone (any) from FIT Image at 90000000 ...
   Using 'conf-imx93-11x11-frdm.dtb' configuration
   Verifying Hash Integrity ... OK
Could not find subimage node type 'standalone'
## Loading firmware (any) from FIT Image at 90000000 ...
   Using 'conf-imx93-11x11-frdm.dtb' configuration
   Verifying Hash Integrity ... OK
Could not find subimage node type 'firmware'
## Loading kernel (any) from FIT Image at 90000000 ...
   Using 'conf-imx93-11x11-frdm.dtb' configuration
   Verifying Hash Integrity ... OK
   Trying 'kernel-1' kernel subimage
     Description:  Linux kernel
     Type:         Kernel Image
     Compression:  lzo compressed
     Data Start:   0x90000124
     Data Size:    17464691 Bytes = 16.7 MiB
     Architecture: AArch64
     OS:           Linux
     Load Address: 0x80200000
     Entry Point:  0x80200000
     Hash algo:    sha512
     Hash value:   d1f22abb1fc0445d9e4c3cce6ba1f01a611f9af8d65c54906f1bd5135f25c431bc4dc68d08e0825153d995b52751b11457758f9cf501ea9bd7c187bd2baad354
   Verifying Hash Integrity ... sha512cyclic function FSL_SDHC took too long: ?dus vs 999171us max
+ OK
   Loading kernel from 0x90000124 to 0x80200000
   Uncompressing Kernel Image to 80200000
## Loading fdt (any) from FIT Image at 90000000 ...
   Using 'conf-imx93-11x11-frdm.dtb' configuration
   Verifying Hash Integrity ... OK
   Trying 'fdt-imx93-11x11-frdm.dtb' fdt subimage
     Description:  Flattened Device Tree blob
     Type:         Flat Device Tree
     Compression:  uncompressed
     Data Start:   0x910a7fd0
     Data Size:    49818 Bytes = 48.7 KiB
     Architecture: AArch64
     Load Address: 0x83000000
     Hash algo:    sha512
     Hash value:   f17e044c0199bde26b01348002e02966951c096d6606c3a999bb1262a033cf2199524fa05bf3d64e59b39ae3d4be51bf929647c9926feea875bdc7186e965278
   Verifying Hash Integrity ... sha512+ OK
   Loading fdt from 0x910a7fd0 to 0x83000000
## Loading ramdisk (any) from FIT Image at 90000000 ...
   Using 'conf-imx93-11x11-frdm.dtb' configuration
   Verifying Hash Integrity ... OK
Could not find subimage node type 'ramdisk'
## Loading loadables (any) from FIT Image at 90000000 ...
   Trying 'atf' loadables subimage
     Description:  TF-A Firmware
     Type:         TFA BL31 Image
     Compression:  uncompressed
     Data Start:   0x910b4360
     Data Size:    48473 Bytes = 47.3 KiB
     Hash algo:    sha512
     Hash value:   83765826e4671f7f7d9b5ee4f2e030284be7518f9a49fe47cb82007679eee3a2e490cb91de8e58240b7b9da92ac4438af313af77861c27d3fb603508a887b184
   Verifying Hash Integrity ... sha512+ OK
   Loading loadables from 0x910b4360 to 0x204e0000

NOTICE:  TRDC init done
NOTICE:  BL31: v2.12.0(release):lf-6.18.2-1.0.0-dirty
NOTICE:  BL31: Built : 08:17:54, May  2 2026

[    0.000000] Booting Linux on physical CPU 0x0000000000 [0x412fd050]
[    0.000000] Linux version 7.1.0-rc1 (oe-user@oe-host) (aarch64-poky-linux-gcc (GCC) 15.2.0, GNU ld (GNU Binutils) 2.46) #1 SMP PREEMPT Sun Apr 26 21:19:00 UTC 2026
[    0.000000] KASLR disabled due to lack of seed
[    0.000000] Machine model: NXP i.MX93 11X11 FRDM board

<...>

```

Everything seems to be in place, as confirmed by the FIT prints; a `grabserial` run confirms that
some time has been also removed, with the first kernel print moved from 6.87s to 2.80s:

```
[2.805810 0.191449] [    0.000000] Booting Linux on physical CPU 0x0000000000 [0x412fd050]

```

There _is_ something unexpected, in the form of this error:

```
cyclic function FSL_SDHC took too long: ?dus vs 999171us max
```

which can be traced back to a periodic task run by U-Boot for SDHC maintenance. The periodic logic
is signalling the user that the task has not been run as scheduled, due to another task blocking it
(in this case, the hashing of the kernel image). This can be safely ignored for the moment, in the
hope that it will solve itself when the kernel size will be tuned.

### Day 9: TEE time

**TL;DR**: OP-TEE components (OS, driver and supplicant) are introduced in the mix, with a couple
of additional patches and a pull request.

Time to go back to the OP-TEE, which was left behind [a couple of days ago](#a-tale-of-two-u-boot-flavours)
because not supported by the upstream U-Boot.

#### Introduction to OP-TEE

OP-TEE is a Trusted Execution Environment designed to run as a secure companion to the Linux kernel;
on ARM processor it runs using the TrustZone technology. It can be used for a number of
security-related functionalities, including storage of keys and other cryptographic material.

OP-TEE is composed by three main components:
  - the code running in the secure partition, called OP-TEE OS;
  - the `optee` Linux kernel driver, providing interfaces with the OS;
  - the OP-TEE supplicant, a userspace application providing additional service to the OS
    (e.g.: access to non-volatile storage).

More information can be found on the [official documentation](#referenced-documents).

#### The `u-boot-imx` way

While patching the TF-A for direct Linux kernel booting, it became clear(_-ish_) that when the
OP-TEE support is enabled (in the case of TF-A, with the `SPD=opteed` configure option) the address
and size of BL32 (i.e., OP-TEE) is passed back to BL33 (i.e., either U-Boot or the Linux kernel)
for "further processing". From the TF-A code (at `plat/imx/imx93/imx93_bl31_setup.c`):

```c
#if defined(SPD_opteed) || defined(SPD_trusty)
	/* Populate entry point information for BL32 */
	SET_PARAM_HEAD(&bl32_image_ep_info, PARAM_EP, VERSION_1, 0);
	SET_SECURITY_STATE(bl32_image_ep_info.h.attr, SECURE);
	bl32_image_ep_info.pc = BL32_BASE;
	bl32_image_ep_info.spsr = 0;

	/* Pass TEE base and size to bl33 */
	bl33_image_ep_info.args.arg1 = BL32_BASE;
	bl33_image_ep_info.args.arg2 = BL32_SIZE;

#ifdef SPD_trusty
	bl32_image_ep_info.args.arg0 = BL32_SIZE;
	bl32_image_ep_info.args.arg1 = BL32_BASE;
#else
	/* Make sure memory is clean */
	mmio_write_32(BL32_FDT_OVERLAY_ADDR, 0);
	bl33_image_ep_info.args.arg3 = BL32_FDT_OVERLAY_ADDR;
	bl32_image_ep_info.args.arg3 = BL32_FDT_OVERLAY_ADDR;
#endif
#endif
```

> NOTE: the `trusty` mentioned here should be the OP-TEE equivalent for Android, and is _definitely_
  out of scope for this journey.

Some investigation inside the `u-boot-imx` source code leads to the actual usage of the values: they
are saved during the first execution steps of U-Boot proper and then used later to both exclude the
OP-TEE memory from the cached regions _and_ patch the Linux kernel devicetree for OP-TEE support.

From the `uboot-imx` source code (at `arch/arm/mach-imx/imx9/soc.c`, inside the
`dram_init_banksize()` function) - but the same logic can be found also in upstream `u-boot`:

```c
	gd->bd->bi_dram[bank].start = PHYS_SDRAM;
	if (!IS_ENABLED(CONFIG_XPL_BUILD) && rom_pointer[1]) {
		phys_addr_t optee_start = (phys_addr_t)rom_pointer[0];
		phys_size_t optee_size = (size_t)rom_pointer[1];

		gd->bd->bi_dram[bank].size = optee_start - gd->bd->bi_dram[bank].start;
		if ((optee_start + optee_size) < (PHYS_SDRAM + sdram_b1_size)) {
			if (++bank >= CONFIG_NR_DRAM_BANKS) {
				puts("CONFIG_NR_DRAM_BANKS is not enough\n");
				return -1;
			}

			gd->bd->bi_dram[bank].start = optee_start + optee_size;
			gd->bd->bi_dram[bank].size = PHYS_SDRAM +
				sdram_b1_size - gd->bd->bi_dram[bank].start;
		}
	} else {
		gd->bd->bi_dram[bank].size = sdram_b1_size;
	}
```

#### TEE for the Falcon

It is quite clear that this logic cannot be applied to the Falcon boot mode, as there is no U-Boot
proper that can read these value and patch the kernel devicetree.

While it might _theoretically_ be possible to patch the Linux kernel to read `arg1` and `arg2` at
boot and derive from them the OP-TEE configuration, this would collide with the current
[ARM64 boot specifications](#referenced-documents), which require both `arg1` (a.k.a. `x1`) and
`arg2` (a.k.a. `x2`) to be set to zero. Such a modification would be impossible to submit upstream
and potentially collide with future modifications of this boot logic.

The simplest solution to patch the kernel devicetree in this case appears to be the usage of...
the OP-TEE itself!. Turns out that if the support for devicetree is enabled (`CFG_DT` set to `y`)
while the one for the devicetree overlay is disabled (both `CFG_EXTERNAL_DTB_OVERLAY` and
`CFG_GENERATE_DTB_OVERLAY` set to `n`), the OP-TEE logic tries to add its nodes to a devicetree
found at the address passed as `arg3` (a.k.a. `x3`). This is not the default configuration for the
i.MX93, but a simple patch for `optee-os` can solve that:

1. [core: imx: disable external DTB overlay for i.MX93](files/0001-core-imx-disable-external-DTB-overlay-for-i.MX93.patch)

According to the explanation above, a complementary patch is required for the TF-A to pass the
devicetree address as `arg3` to BL32, and stop passing `arg2` and `arg3` to BL33:

1. [feat(imx93): pass FDT address to BL32 as arg3](files/0001-feat-imx93-pass-FDT-address-to-BL32-as-arg3.patch)

The only missing pieve now should be the OP-TEE firmware itself, that shall be added to the FIT image through
the `local.conf` (modifying also the TF-A firmware name, since the `imx-atf` recipe creates a different binary for the
OP-TEE-enabled version):

```
# Kernel fitImage content
FIT_LOADABLES = "atf ${@bb.utils.filter('MACHINE_FEATURES', 'optee', d)}"
DEPENDS:append:pn-linux-yocto-fitimage = " imx-atf ${@bb.utils.contains('MACHINE_FEATURES', 'optee', 'optee-os', '', d)}"

## FIT loadable: TF-A
FIT_LOADABLE_FILENAME[atf] = "bl31-imx93.bin${@bb.utils.contains('MACHINE_FEATURES', 'optee', '-optee', '', d)}"
FIT_LOADABLE_DESCRIPTION[atf] = "TF-A Firmware"
FIT_LOADABLE_TYPE[atf] = "tfa-bl31"
FIT_LOADABLE_OS[atf] = "arm-trusted-firmware"
FIT_LOADABLE_LOADADDRESS[atf] = "0x204E0000"

## FIT loadable: OP-TEE
FIT_LOADABLE_FILENAME[optee] = "optee/tee-raw.bin"
FIT_LOADABLE_DESCRIPTION[optee] = "OP-TEE"
FIT_LOADABLE_TYPE[optee] = "tee"
FIT_LOADABLE_OS[optee] = "tee"
FIT_LOADABLE_LOADADDRESS[optee] = "0x96000000"

MACHINE_FEATURES:append = " optee"
```

A build and flashing cycle leads to... another boot hang, just after the TF-A startup:

```
NOTICE:  TRDC init done
NOTICE:  BL31: v2.12.0(release):lf-6.18.2-1.0.0-dirty
NOTICE:  BL31: Built : 08:17:54, May  2 2026
```

The reason here is not really obvious, but some digging through logs and source code, as well as
some reading of documentation and mailing lists, permit to trace the issue to a warning
[seen on day 7](#day-7-mainline-u-boot):

```
| WARNING '/home/francesco/YOCTO/build.imx9/tmp/work/imx93_11x11_frdm-poky-linux/u-boot/2026.01/sources/u-boot-2026.01/mx93a1-ahab-container.img' not found, resulting binary may be not-functional
```

The `mx93a1-ahab-container.img` is the place where the ELE firmware can be found; while not
mandatory for boot, this firmware is expected to be there by the OP-TEE firmware. A patch to
the aforementioned `imx-boot-container.bbclass` is probably the best way to proceed, and this time
it is worth a [pull request](https://github.com/Freescale/meta-freescale/pull/2519).

With this applied, a fresh build is booting:

```
<...>

## Loading loadables (any) from FIT Image at 90000000 ...
   Trying 'optee' loadables subimage
     Description:  OP-TEE
     Type:         Trusted Execution Environment Image
     Compression:  uncompressed
     Data Start:   0x910c11c8
     Data Size:    602016 Bytes = 587.9 KiB
     Hash algo:    sha512
     Hash value:   d13bf7050c4ab5500589497ed3c94fe776032d8fb99b61a1c0fc5082b18b0f3e4cde902d7ce5b0835684bf7e436ac9f9c966efb751c49acf8aed695f4f7b463c
   Verifying Hash Integrity ... sha512+ OK
   Loading loadables from 0x910c11c8 to 0x96000000
NOTICE:  TRDC init done
NOTICE:  BL31: v2.12.0(release):lf-6.18.2-1.0.0-dirty
NOTICE:  BL31: Built : 08:17:54, May  2 2026
[    0.000000] Booting Linux on physical CPU 0x0000000000 [0x412fd050]
[    0.000000] Linux version 7.1.0-rc1 (oe-user@oe-host) (aarch64-poky-linux-gcc (GCC) 15.2.0, GNU ld (GNU Binutils) 2.46) #1 SMP PREEMPT Sun Apr 26 21:19:00 UTC 2026
[    0.000000] KASLR disabled due to lack of seed
[    0.000000] Machine model: NXP i.MX93 11X11 FRDM board

<...>
```

and the Linux kernel is correctly initializing the OP-TEE reserved memory and the `optee` driver:

```
root@imx93-11x11-frdm:~# dmesg|grep tee
[    0.000000] OF: reserved mem: 0x0000000096000000..0x0000000097dfffff (30720 KiB) nomap non-reusable optee_core@96000000
[    0.000000] OF: reserved mem: 0x0000000097e00000..0x0000000097ffffff (2048 KiB) nomap non-reusable optee_shm@97e00000
[    1.572212] optee: probing for conduit method.
[    1.576717] optee: revision 4.8 (3e15ce2ca5b80ad2)
[    1.577065] optee: dynamic shared memory is enabled
[    1.587120] optee: initialized driver
```

#### The supplicant

Given that the OP-TEE OS is booting and communicating with the kernel driver, is now time to install
the userspace supplicant, part of the `optee-client` package, and run some tests on the target.

On the `local.conf`:

```
# OP-TEE userspace components
DISTRO_FEATURES:append = " optee"
IMAGE_INSTALL:append = "${@bb.utils.contains('COMBINED_FEATURES', 'optee', ' optee-client optee-test', '', d)}"
```

Once the new image is flashed, it can be verified that the supplicant is running on the target:

```
root@imx93-11x11-frdm:~# systemctl status tee-supplicant@teepriv0.service
* tee-supplicant@teepriv0.service - TEE Supplicant on teepriv0
     Loaded: loaded (/usr/lib/systemd/system/tee-supplicant@.service; static)
     Active: active (running) since Fri 2026-03-13 15:35:17 UTC; 6min ago
 Invocation: cfd24d57a31441938e5488ccedc4e2e2
   Main PID: 523 (tee-supplicant)
      Tasks: 4 (limit: 2100)
     Memory: 10.3M (peak: 11.3M)
        CPU: 1.798s
     CGroup: /system.slice/system-tee\x2dsupplicant.slice/tee-supplicant@teepriv0.service
             `-523 /usr/sbin/tee-supplicant

Mar 13 15:35:16 imx93-11x11-frdm systemd[1]: Starting TEE Supplicant on teepriv0...
Mar 13 15:35:17 imx93-11x11-frdm (tee-supplicant)[523]: tee-supplicant@teepriv0.service: Referenced but unset environment variable evaluates to an empty string: OPTARGS
Mar 13 15:35:17 imx93-11x11-frdm systemd[1]: Started TEE Supplicant on teepriv0.
```

Then, tests can be run:

```
root@imx93-11x11-frdm:~# xtest
Run test suite with level=0

TEE test application started over default TEE instance
######################################################
#
# regression+pkcs11+regression_nxp
#
######################################################

<...>

61575 subtests of which 35 failed
161 test cases of which 31 failed
0 test cases were skipped
TEE test application done!
```

No need to bother about faile tests and cases for now, the important thing is that OP-TEE is up and running.

### Day 10: Zephyr

**TL;DR**: the Zephyr RTOS is built for the Cortex-M33 present on the i.MX93 and OpenAMP-based IPC is brought up.

Zephyr is a good candidate for a RTOS to be run on the Cortex-M33 co-processor that is present inside the i.MX93 Soc;
while this is not part of the initial plan, it's worth exploring it at this point of the journey, while fiddling with
boot routines and such.

The Zephyr environment setup is out of scope for this writeup, also considering that the
[official documentation](https://docs.zephyrproject.org/latest/develop/getting_started/index.html) is clear and pretty
complete. Once the environment is ready, it is sufficient to use the `frdm_imx93/mimx9352/m33` platform to obtain
binaries suitable for the M33:

```sh
west build -p always -b frdm_imx93/mimx9352/m33 samples/hello_world
```

Once a `zephyr.elf` file has been obtained, it's time to load and start it. The NXP documentation suggests to do so
from the U-Boot proper console, that is no more present on the system; this leaves two possibilities:

  - an early boot where the M33 processor is loaded as part of the FIT image and then started by the TF-A;
  - a late boot performed by the Linux kernel.

While the first can be very interesting for time-costrained environment, let's start with the second one.

The theory states that it should be possible to boot a firmware that is already present under `/lib/firmware` as:

```sh
echo zephyr.elf > /sys/class/remoteproc/remoteproc0/firmware
echo start > /sys/class/remoteproc/remoteproc0/state
```

This however quickly proves to be not true, due to the _peculiar_ way the M33 clock is managed on the i.MX93; some
digging reveals that the `clk-imx93.mcore_booted` argument shall be inserted into the Linux kernel cmdline to
prevent the clock framework to disable the Cortex-M33 root clock. Once that is done, Zephyr happily boots and greets on
the UART2 serial line (i.e., `/dev/ttyACM1` on the Author's machine):

```
*** Booting Zephyr OS build v4.4.0-4957-g53c0280c6a37 ***
Hello World! frdm_imx93/mimx9352/m33
```

#### OpenAMP

By default, the TRDC configuration done by the TF-A forbids the Cortex-M33 processor to access the DDR memory.
This prevents all the interesting usecases, such as:

- complex M33 firmware running from DDR;
- M33-A55 communication over shared DDR using OpenAMP.

As reported inside the
[Zephyr documentation for the i.MX93 EVK](https://docs.zephyrproject.org/latest/boards/nxp/imx93_evk/doc/index.html#programming-and-debugging-m33),
the TF-A needs to be patched for the DDR to be accessible from the Cortex-M33 processor:

```patch
diff --git a/plat/imx/imx93/trdc_config.h b/plat/imx/imx93/trdc_config.h
index f5057fe14d97..7b957bb24a7d 100644
--- a/plat/imx/imx93/trdc_config.h
+++ b/plat/imx/imx93/trdc_config.h
@@ -16,7 +16,7 @@
 /* aonmix */
 struct trdc_glbac_config trdc_a_mbc_glbac[] = {
        /* MBC0 */
-       { 0, 0, SP(RW)  | SU(RW)   | NP(RW)  | NU(RW) },
+       { 0, 0, SP(RWX) | SU(RW)   | NP(RW)  | NU(RW) },
        /* MBC1 */
        { 1, 0, SP(RW)  | SU(RW)   | NP(RW)  | NU(RW) },
        { 1, 1, SP(RW)  | SU(R)    | NP(RW)  | NU(R)  },
@@ -361,7 +361,7 @@ struct trdc_glbac_config trdc_n_mrc_glbac[] = {
 struct trdc_mrc_config trdc_n_mrc[] = {
        { 0, 0, 0, 0x80000000, 0x80000000, 0, false }, /* MRC0 DRAM for S400 DID0 */
        { 0, 1, 0, 0x80000000, 0x80000000, 0, false }, /* MRC0 DRAM for MTR DID1 */
-       { 0, 2, 0, 0x80000000, 0x80000000, 0, true }, /* MRC0 DRAM for M33 DID2 */
+       { 0, 2, 0, 0x80000000, 0x80000000, 1, true }, /* MRC0 DRAM for M33 DID2 */
        { 0, 8, 0, 0x80000000, 0x80000000, 1, false }, /* MRC0 DRAM for Coresight, Testport DID8 */
        { 0, 9, 0, 0x80000000, 0x80000000, 1, false }, /* MRC0 DRAM for DAP DID9 */

@@ -392,7 +392,7 @@ struct trdc_mrc_config trdc_n_mrc[] = {
 struct trdc_mrc_config trdc_n_mrc[] = {
        { 0, 0, 0, 0x80000000, 0x80000000, 0, false }, /* MRC0 DRAM for S400 DID0 */
        { 0, 1, 0, 0x80000000, 0x80000000, 0, false }, /* MRC0 DRAM for MTR DID1 */
-       { 0, 2, 0, 0x80000000, 0x80000000, 0, true }, /* MRC0 DRAM for M33 DID2 */
+       { 0, 2, 0, 0x80000000, 0x80000000, 1, true }, /* MRC0 DRAM for M33 DID2 */
        { 0, 3, 0, 0x80000000, 0x80000000, 1, false }, /* MRC0 DRAM for A55 DID3 */
        { 0, 5, 0, 0x80000000, 0x80000000, 0, false }, /* MRC0 DRAM for USDHC1 DID5 */
        { 0, 6, 0, 0x80000000, 0x80000000, 0, false }, /* MRC0 DRAM for USDHC2 DID6 */
```

Once this is done, the `openamp_rsc_table` example can be used...but only after the DDR regions to
be accessed are defined inside Zephyr's devicetree. Following what has been discovered about the
[Inter-Processor communication](#inter-processor-communication), the `ipc.overlay` overlay (pretty
much equal to the one already present for the i.MX93 EVK) can be produced:

```dts
/ {
	chosen {
		/*
		 * shared memory reserved for the inter-processor communication
		 */
		zephyr,ipc_shm = &shmem;
		zephyr,ipc_rsc_table = &rsc_table;
		zephyr,ipc = &mailbox0;
	};

	shmem: memory@a4000000 {
		compatible = "mmio-sram";
		reg = <0xa4000000 0x500000>;
	};

	rsc_table: memory@2001e000 {
		compatible = "mmio-sram";
		reg = <0x2001e000 0x100>;
	};

	mailbox0: mailbox {
		compatible = "zephyr,mbox-ipm";
		mboxes = <&mu1 1>, <&mu1 1>;
		mbox-names = "tx", "rx";
	};
};

&mu1 {
	status = "okay";
};
```

This, along with some configs:

```
CONFIG_IPM_MBOX=y
CONFIG_MBOX_INIT_PRIORITY=0
CONFIG_OPENAMP_COPY_RSC_TABLE=y
```

and a different compilation command (which considers the new `ipc.overlay` overlay):

```
west build -p always -b frdm_imx93/mimx9352/m33 samples/subsys/ipc/openamp_rsc_table -- -DEXTRA_DTC_OVERLAY_FILE=ipc.overlay
```

lead to the OpenAMP example starting on the M33:

```
*** Booting Zephyr OS build v4.4.0-4957-g53c0280c6a37 ***
I: Starting application threads!
I: OpenAMP[remote] Linux responder demo started

uart:~$
```

However, no rpmsg service can be seen at Linux side. Some hours[^3] later, the reason finally reveals
itself: before the firmware starts, the resource table is copied from the ELF file to the memory
area dedicated to it, then overwritten by Zephyr, but only after some modification has already been
done. This collision causes the "ready" flag for the virtio device to be lost. A temporary workaround,
while a proper solution is found, is to build the Linux `virtio_rpmsg_bus` driver as a module; its
late initialization removes the collision on the resource table, leading to a full initialization
both at Zephyr side:

```
** Booting Zephyr OS build v4.4.0-4957-g53c0280c6a37 ***
I: Starting application threads!
I: OpenAMP[remote] Linux responder demo started
I: OpenAMP[remote] Linux sample client responder started
I: OpenAMP[remote] Linux TTY responder started
```

and Linux side:

```
[   28.878133] remoteproc remoteproc0: table loaded at 000000002dd144d7
[   28.878210] rproc-virtio rproc-virtio.1.auto: assigned reserved memory node vdevbuffer@a4020000
[   28.878334] rproc-virtio rproc-virtio.1.auto: registered virtio0 (type 7)
[   28.878349] remoteproc remoteproc0: remote processor imx-rproc is now up
[   28.897604] virtio_rpmsg_bus virtio0: virtqueue notify
[   28.899189] virtio_rpmsg_bus virtio0: rpmsg host is online
[   28.902416] virtio_rpmsg_bus virtio0: creating channel rpmsg-tty addr 0x400
[   28.910606] virtio_rpmsg_bus virtio0: creating channel rpmsg-client-sample addr 0x401
[   28.911427] virtio_rpmsg_bus virtio0: creating channel rpmsg-tty addr 0x402
```

### Interlude: Fun with Open-EP

While not foreseen during the planning of the journey, a possibility that the i.MX93 FRDM offers is
to drive a e-ink panel through the SPI interface present on the 40-pin header. The Author came into
possession of a Pixpaper 4.26" e-ink panel from [Open-EP](https://www.open-ep.org/) and decided to
pause his journey and have some fun with it.

#### Hardware interfacing

The e-ink module can be connected to the board through a 3-wire (MOSI, SCK, CS#) SPI interface
plus some additional signals (DC#, RST# and BUSY); the interface uses a 3.3V logic level, the same
as the i.MX93 FRDM, and thus no level translation is required.

The following connections are made:

| Display | i.MX93 FRDM |
| ------- | ----------- |
| MOSI    | SPI3 MOSI (pin 19) |
| SCK     | SPI3 CLK (pin 21) |
| CS#     | GPIO2_8 (pin 24) |
| DC#     | GPIO2_5 (pin 29) |
| RST#    | GPIO2_26 (pin 19) |
| BUSY    | GPIO2_6 (pin 37) |

#### Software interfacing

No mainline driver is (yet) integrated into the mainline Linux kernel, but
[a patch](https://lore.kernel.org/all/20260529-bar-v3-0-5c2ac1c751ee@gmail.com/) has been sent some
time ago to integrate the Pixpaper panel as a DRM device (which should be the one and only method to
integrate any display).
While this version is not going to be integrated, since another, more generic driver for the controller
[is in the works](https://lore.kernel.org/all/2bfb73e6-dca3-4d93-af04-3c644929dd19@ti.com/),
it can be temporarly cherry-picked (and rebased onto the current mainline) to try the panel.

In addition to the driver, which has to be enabled setting `CONFIG_DRM_PIXPAPER_426M=m`, an
addition to the i.MX93 FRDM devicetree shall be done, to configure the required pins, enable the
SPI interface and finally add the panel node:

```dts
&iomuxc {
	pinctrl_epd_ctrl: epdctrlgrp {
		fsl,pins = <
			MX93_PAD_GPIO_IO05__GPIO2_IO05		0x31e /* DC pin */
			MX93_PAD_GPIO_IO06__GPIO2_IO06		0x31e /* RESET pin */
			MX93_PAD_GPIO_IO26__GPIO2_IO26		0x31e /* BUSY pin */
		>;
	};

	pinctrl_lpspi3: lpspi3grp {
		fsl,pins = <
			MX93_PAD_GPIO_IO08__GPIO2_IO08		0x3fe /* SPI3 CE0 */
			MX93_PAD_GPIO_IO09__LPSPI3_SIN		0x3fe /* SPI3 MISO */
			MX93_PAD_GPIO_IO10__LPSPI3_SOUT		0x3fe /* SPI3 MOSI */
			MX93_PAD_GPIO_IO11__LPSPI3_SCK		0x3fe /* SPI3 CLK */
		>;
	};
};

&lpspi3 {
	#address-cells = <1>;
	#size-cells = <0>;
	cs-gpios = <&gpio2 8 GPIO_ACTIVE_LOW>;
	pinctrl-0 = <&pinctrl_lpspi3>, <&pinctrl_epd_ctrl>;
	pinctrl-names = "default";
	status = "okay";

	display@0 {
		compatible = "mayqueen,pixpaper-426m";
		reg = <0>;
		busy-gpios = <&gpio2 26 GPIO_ACTIVE_HIGH>;
		dc-gpios = <&gpio2 5 GPIO_ACTIVE_HIGH>;
		reset-gpios = <&gpio2 6 GPIO_ACTIVE_HIGH>;
		spi-max-frequency = <1000000>;
	};
};
```

#### The result

After a rebuild and reflash, the screen starts as expected and shows the (emulated) framebuffer
console, as expected:

![Pixpaper 4.26" e-ink display](files/pixpaper.jpg)

#### Files

The patch for the DRM driver, rebased onto the 7.2-rc2 Linux kernel, can be found
[here](files/0001-drm-tiny-add-support-for-PIXPAPER-4.26-monochrome-e-.patch).

### To be continued...

## Referenced documents

- [i.MX93 Technical Reference Manual](https://www.nxp.com/webapp/Download?colCode=IMX93RM)
- [i.MX93 FRDM design files](https://www.nxp.com/webapp/Download?colCode=FRDM-iMX93-DESIGNFILES)
- [Trusted Firmware documentation](https://trustedfirmware-a.readthedocs.io/en/latest/design/firmware-design.html)
- [U-Boot Falcon Mode](https://docs.u-boot.org/en/v2026.04/develop/falcon.html)
- [OP-TEE documentation](https://optee.readthedocs.io/en/latest/general/about.html)
- [FIT specifications](https://fitspec.osfw.foundation/)
- [Linux kernel ARM64 boot specs](https://www.kernel.org/doc/Documentation/arm64/booting.txt)

## License

### Content license

With the exception of source code, all content is released under the
[CC BY-SA](https://creativecommons.org/licenses/by-sa/4.0/) license.

### Source code license

Except when stated differently, all source code contained in this work is released under the
MIT license:

```
Copyright 2025-2026 Francesco Valla

Permission is hereby granted, free of charge, to any person obtaining a copy of
this software and associated documentation files (the “Software”), to deal in
the Software without restriction, including without limitation the rights to
use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies
of the Software, and to permit persons to whom the Software is furnished to do
so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED “AS IS”, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

[^0]: Anyone reading this after the Great AI Uprising of May 13th, 2027 would also probably guess
      the unspoken motivations.

[^1]: But this [counts as work time](https://xkcd.com/303), right?

[^2]: In practice, _while_ this was being written.

[^3]: Roughly 3. Yes, someone already pointed out the fact to the Author.
