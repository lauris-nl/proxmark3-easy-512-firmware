# Reproducing the firmware build

The release firmware is RRG/Iceman Proxmark3 at one exact commit, built with
the target configuration and local recovery-image patch in this repository.
No private source tree or host `proxmark3` executable is required.

## Hardware target

Do not build or install these images until the physical reader is identified
independently. The tested target is:

```text
Platform:  PM3GENERIC
MCU:       AT91SAM7S512 Rev A
Flash:     512 KB internal
SRAM:      64 KB internal
LED order: PM3EASY
FPGA:      classic XC2S30 / 2s30vq100
```

It is not an RDV4 or PM5 configuration. External SPI flash was not proven on
the tested reader and is disabled. No standalone mode is included.

## Obtain the corresponding source

```bash
git clone https://github.com/RfidResearchGroup/proxmark3.git
cd proxmark3
git checkout c5ffec1305675a7f8a4fea1c0187c1e5770a9b77
```

Verify the checkout before modifying it:

```bash
git rev-parse HEAD
git status --short
```

The first command must print
`c5ffec1305675a7f8a4fea1c0187c1e5770a9b77`, and the second should initially
print nothing.

## Apply this repository's build inputs

From the RRG source root, copy this repository's exact platform file into
place and apply the local recovery patch:

```bash
cp /path/to/proxmark3-easy-512-firmware/Makefile.platform ./Makefile.platform
git apply /path/to/proxmark3-easy-512-firmware/recovery-makefile.patch
sed -n '1,80p' Makefile.platform
git diff -- recovery/Makefile
```

`PLATFORM=PM3GENERIC` selects classic SAM7 hardware. `PLATFORM_SIZE=512`
selects the 512 KB linker layout, and `LED_ORDER=PM3EASY` selects the verified
LED mapping. An empty `STANDALONE` explicitly disables standalone mode.
`PLATFORM_EXTRAS` is not set, so this PM3GENERIC build does not add
`WITH_FLASH`; external SPI flash support remains disabled.

The patch makes the checkout intentionally dirty. Consequently the exact ELF
files contain the version string
`Iceman/master/v4.21611-917-gc5ffec130-dirty`, while the upstream source
identity is `Iceman/master/v4.21611-917-gc5ffec130`. The patch affects only
construction of the recovery image; see [docs/recovery.md](docs/recovery.md).

## Toolchain used for the tested artifacts

The successful build recorded:

- `arm-none-eabi-gcc` 16.2.0
- host GCC 16.2.1
- GNU binutils 2.47.20260726
- GNU Make 4.4.1
- CMake 4.4.2

These versions document the environment that produced the published files.
They are not claimed to be the only versions capable of building this RRG
commit. Install the ARM embedded toolchain and the host dependencies described
by the upstream RRG project for your operating system.

## Build

From the configured RRG source root:

```bash
make clean
make -j"$(nproc)" bootrom fullimage recovery
```

The relevant results are:

```text
bootrom/obj/bootrom.elf
armsrc/obj/fullimage.elf
recovery/recovery.bin
```

The release artifacts were validated as follows:

- AT91 flash window: `0x00100000..0x00180000` (512 KB)
- bootrom window: `0x00100000..0x00102000` (8 KB)
- bootrom entry point: `0x00100000`
- fullimage entry point: `0x00102001`
- fullimage load data begins at `0x00102000` and ends below `0x00180000`
- recovery size: 386,884 bytes
- fullimage begins at byte offset `0x2000` in `recovery.bin`

Inspect a new build rather than trusting filenames alone:

```bash
arm-none-eabi-readelf -h -l bootrom/obj/bootrom.elf
arm-none-eabi-readelf -h -l armsrc/obj/fullimage.elf
wc -c recovery/recovery.bin
```

Copy the three outputs to an empty verification directory and compare their
hashes with [SHA256SUMS.release](SHA256SUMS.release). The published hashes
identify the physically tested artifacts. Build timestamps and differing
toolchains can prevent a later source build from being byte-for-byte identical;
the source commit, configuration, local patch, memory layout, and embedded
version must still match.

## Before any device operation

Read [docs/recovery.md](docs/recovery.md), identify the MCU/flash/FPGA and board
layout, verify all downloaded hashes, and confirm that button-held bootloader
recovery is available. This repository deliberately does not turn those safety
checks into a blind flash command.
