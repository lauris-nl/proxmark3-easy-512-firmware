# Proxmark3 Easy 512 firmware build

Tested [RFID Research Group / Iceman Proxmark3](https://github.com/RfidResearchGroup/proxmark3)
firmware build for one specific class of classic Proxmark3 Easy-compatible
hardware:

- Atmel AT91SAM7S512 Rev A MCU
- 512 KB internal flash and 64 KB internal SRAM
- `PM3GENERIC` platform
- `PM3EASY` LED order
- classic Xilinx Spartan-II XC2S30 (`2s30vq100`) FPGA
- external SPI flash support disabled because that hardware was not proven
- standalone mode disabled

The build is based on upstream RRG/Iceman commit
[`c5ffec1305675a7f8a4fea1c0187c1e5770a9b77`](https://github.com/RfidResearchGroup/proxmark3/commit/c5ffec1305675a7f8a4fea1c0187c1e5770a9b77).
Its upstream version identity is `Iceman/master/v4.21611-917-gc5ffec130`.
The ELF files embed a `-dirty` suffix because the documented local recovery
Makefile patch was present in the source tree when this exact build was made;
that patch and no private source change is supplied in this repository.

> **Do not flash this firmware merely because your reader was sold as
> “Proxmark3 Easy”, “512K”, or came from AliExpress. Clone hardware varies.
> Confirm MCU, flash size, FPGA, board layout, and recovery access first.**

This target is specifically **not** for RDV4, PM5, a 256 KB SAM7 board, or an
unknown generic clone or FPGA/layout variant.

## What this repository is

This is not an independently developed firmware and it is not a fork claiming
authorship of the RRG code. The firmware source and implementation are the work
of the RFID Research Group/Iceman Proxmark3 contributors. This repository
contains only:

- the target configuration used for the tested build;
- a local recovery-image construction patch;
- reproducible build and recovery documentation; and
- hashes for the tested binaries published as GitHub Release assets.

Complete corresponding source is available from the
[RRG Proxmark3 repository](https://github.com/RfidResearchGroup/proxmark3) at
the exact commit above. See [BUILD.md](BUILD.md) for reproduction instructions.

## Physical verification

This exact build was flashed to and exercised on one user-owned
AliExpress-sourced Proxmark3-compatible board whose hardware was identified
before migration. After migration, USB enumerated as `9ac4:4b8f` and the
device reported characteristics equivalent to:

```text
Firmware: PM3 GENERIC
MCU: AT91SAM7S512 Rev A
Internal SRAM: 64K
Embedded flash: 512K
```

Verification completed on that board:

- the matching modern RRG client communicated successfully;
- `hw version`, `hw status`, and `hw tune` passed;
- both LF and HF antenna diagnostics passed;
- LF T55x7/EM4100 reading and writing worked;
- HF MIFARE Classic-compatible detection worked; and
- [Phosphor Linux](https://github.com/lauris-nl/phosphor-linux) connected
  successfully.

These results establish one tested configuration, not compatibility with every
board sold under a similar name. No real RFID identifier, tag dump, or saved
credential is included here.

## Release files

The prerelease provides four assets:

- `bootrom.elf` — bootloader image for the exact target;
- `fullimage.elf` — normal runtime firmware for the exact target;
- `recovery.bin` — recovery-only concatenated image, not a normal update; and
- `SHA256SUMS` — hashes for those three binaries.

Verify the downloads with `sha256sum -c SHA256SUMS` before considering any
device operation. Hardware identification and a recovery plan must come first;
this project intentionally does not present a blind one-line flashing command.
Read [BUILD.md](BUILD.md) and [docs/recovery.md](docs/recovery.md).

## License and attribution

RRG Proxmark3 is licensed under the GNU General Public License, version 3 or
later. The upstream GPLv3 license text is preserved as [LICENSE](LICENSE).
Individual contributions remain copyrighted by their respective upstream
authors. The target configuration, local patch, and documentation here are
provided under the same GPLv3-or-later terms without warranty.

Project contact: [proxmark3-easy-512-firmware@lauris.nl](mailto:proxmark3-easy-512-firmware@lauris.nl)

