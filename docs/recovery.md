# Recovery for the tested SAM7/PM3GENERIC target

Recovery planning is a prerequisite, not an optional step after a failed
flash. These notes apply only to the identified classic target documented in
this repository:

```text
PM3GENERIC / AT91SAM7S512 / 512 KB / PM3EASY / classic XC2S30
```

They do not establish pin compatibility or firmware compatibility for another
board that happens to share a product name.

## Normal bootloader recovery

The first recovery method is the Proxmark3 bootloader over USB CDC:

1. Disconnect USB.
2. Hold the board's physical Proxmark3 button while reconnecting USB.
3. Keep the button held until bootloader enumeration is established.
4. Identify the newly enumerated USB serial device again. Do not assume its
   `/dev/ttyACM*` number or persistent `/dev/serial/by-id/` name is unchanged.
5. Use the modern RRG flasher built from the corresponding source commit to
   inspect bootloader connectivity before requesting any write.

On the tested board, both the old and migrated bootloaders enumerated as USB
CDC and accepted normal host communication in button-held mode. The USB
identity after the completed migration was `9ac4:4b8f`.

If the current bootloader is responsive, recover normal firmware using the
hardware-matched `bootrom.elf` and `fullimage.elf` release assets with the
matching RRG flasher. Follow the upstream flashing documentation, confirm the
reported MCU capacity and every address range, and stop if the flasher reports
anything other than SAM7/PM3GENERIC with 512 KB flash. Bootloader and runtime
images are separate operations; verify re-enumeration and bootloader response
before proceeding from one to the other.

This repository intentionally avoids a copy-and-paste blind flash command.
The correct serial path, bootloader state, flasher syntax, and authorization
must be established at the time of recovery.

## What `recovery.bin` is

`recovery.bin` is a last-resort, flat recovery image composed of the bootrom
and fullimage. It is **not** the normal update image and should not be supplied
to the ordinary USB firmware-update flow.

For this classic SAM7 layout:

- the bootrom occupies `0x00100000..0x00102000`;
- the fullimage begins at `0x00102000`;
- the bootrom therefore occupies the first `0x2000` bytes of `recovery.bin`;
- the complete recovery image is intended to begin at `0x00100000`; and
- the published recovery image is 386,884 bytes, within the 512 KB flash
  window ending at `0x00180000`.

The generated image was byte-validated: the first 8,192 bytes correspond to
the padded bootrom, and the remainder was compared with the generated
fullimage binary.

## Local recovery-image build patch

[recovery-makefile.patch](../recovery-makefile.patch) changes the non-PM5
padding boundary used while converting `bootrom.elf` to the flat bootrom
component:

```diff
- --pad-to 0x00104000
+ --pad-to 0x00102000
```

This is the **local recovery image build patch used for this tested
SAM7/PM3GENERIC migration**. It is not represented as an accepted upstream
RRG fix. The reason is specific and measurable: the classic SAM7 bootrom
occupies `0x00100000..0x00102000`, and the fullimage begins at `0x00102000`.
Padding the bootrom component through `0x00104000` would place the concatenated
fullimage at the wrong offset.

The patch affects construction of `recovery.bin`; it is not a normal runtime
firmware change. Because it modifies a tracked Makefile before the build, the
ELF version metadata records the source tree as dirty.

## Last-resort recovery: JTAG/OpenOCD

If the SAM7 bootloader no longer enumerates or cannot be reached through
button-held USB recovery, the final recovery route is an
AT91SAM7S512-compatible JTAG adapter and OpenOCD. In that situation the flat
`recovery.bin` is the relevant image, with its base at `0x00100000`.

This repository does **not** know or publish the exact JTAG header wiring for
the tested clone. Do not infer pin order from another Easy/RDV board. Before
connecting a debugger, establish from the actual PCB:

- target voltage and reference ground;
- TCK, TMS, TDI, TDO, and reset signals;
- connector orientation and whether buffers or test pads intervene; and
- an OpenOCD interface/target configuration appropriate for AT91SAM7S512.

Incorrect wiring or voltage can damage the reader or debugger. If the board
layout cannot be positively traced, stop and obtain board-specific assistance
rather than guessing.

## Recovery asset verification

Before using any release asset, download all four release files into an empty
directory and run:

```bash
sha256sum -c SHA256SUMS
```

Any mismatch is a hard stop. The expected `recovery.bin` SHA-256 is:

```text
0a3b1109003ff0a9b1fbfe9f699460db71787942437720dfa6493189d52b3e24
```

