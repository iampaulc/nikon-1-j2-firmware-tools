# Nikon 1 J2 — Firmware Reverse Engineering & Ghidra 12.2 Decompilation

Complete Nikon 1 container decryption (`0x20` plaintext spaces + 3-table XOR with 512-entry `T3`), module + package CRC-16 (`0x1021`) verification, bit-for-bit repacking, and **Ghidra 12.2 C decompilation (13197 functions)** for the **Nikon 1 J2** (`J2_0120.bin`) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

## Highlights

- **Support Status**: **CFW-FULL** — bit-for-bit verified `unpack` / `repack` with module + package CRC-16 regeneration
- **Processor**: `ARM:LE:32:v7`
- **Firmware Tested**: `J2_0120.bin` (13.91 MB)
- **SHA-256**: `61e70c130380119daeff6c54ca4245ed3b144d2b7e559e4870049d8b1403f952`
- **Modules**: `ax103012004.bin`, `bx103012000.bin`
- **Ghidra 12.2 Decompilation**: **13197 functions** exported (`decompiled/ax103012004.c.gz`).

## Quick Usage

```bash
node open-camera-firmware.mjs info J2_0120.bin
node open-camera-firmware.mjs unpack J2_0120.bin unpacked/
node open-camera-firmware.mjs --brand nikon repack unpacked/ J2_0120_custom.bin
```
