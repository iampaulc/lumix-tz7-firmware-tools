# Panasonic Lumix DMC-TZ7 / DMC-ZS3 — Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering, decryption, re-signing, and full **Ghidra MN103S C decompilation (9 503 functions / 406 931 lines of C)** for the **Panasonic Lumix DMC-TZ7 / DMC-ZS3** (Venus Engine HD (MN103S / AM33), µITRON RTOS) — powered by our universal **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`lumix_fw_tool.mjs`).

## Highlights

- **UPD Mode 2 Encryption Verified Bit-for-Bit**:
  - Stream cipher: **MT19937** + plaintext bit-parity index skip (same master key as DMC-TZ6 & DMC-FZ45).
  - MD5 verified (`@0x040`): `2a90a030cee0d0ba59ca8fbb6f17fcf2`.
  - Roundtrip verified: `SHA-256 = afbd41642d49238649b94ea111441a9feaea852cbfd25fd7b058ed9531084f31`.
- **Full C Decompilation Included (`decompiled/tz7_program_all.c`)**:
  - `01_program.bin` mapped at exact SDRAM base **`0x77900000`** (`mn10300:LE:32:default`).
  - **9 503 functions** decompiled (**99.75% clean**, **406 931 lines of C**, ~9.86 MB) + searchable index (`decompiled/functions_index.txt`).
- **All 13 Partitions Extracted (`decrypted_partitions/`)**.

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `lumix_fw_tool.mjs` | Universal zero-dependency CLI ([open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)) |
| `decompiled/tz7_program_all.c` | Full Ghidra 12.2 C decompilation of `01_program.bin` (`@0x77900000`) |
| `decompiled/functions_index.txt` | Address, size, and name index of all functions |
| `decrypted_partitions/` | All 13 extracted partitions + `partitions.json` |
| `TZ7__130.bin` / `TZ7__130_DECRYPTED.bin` | Official & decrypted v1.30 firmware images |
| `TZ7_MODDING_BLUEPRINT.md` | Partition table, SDRAM base, service files, RAW/AVCHD & OSD targets |
| `HANDOFF.md` | Quick-start guide to resume modding on any PC |
| `ghidra_scripts/ExportAllC.java` | Headless Ghidra 12.x C export script |

---

## Quick Usage

```bash
node lumix_fw_tool.mjs info TZ7__130.bin
node lumix_fw_tool.mjs decrypt TZ7__130.bin TZ7__130_DECRYPTED.bin
node lumix_fw_tool.mjs scan TZ7__130_DECRYPTED.bin
node lumix_fw_tool.mjs unpack TZ7__130_DECRYPTED.bin decrypted_partitions
```
