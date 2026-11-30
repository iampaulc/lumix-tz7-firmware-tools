# Session Handoff — Panasonic Lumix DMC-TZ7 / DMC-ZS3

Point any AI agent or developer to `HANDOFF.md` + `TZ7_MODDING_BLUEPRINT.md`.

## Verified State
- **Bit-for-Bit Decryption & Re-signing**: Verified via `lumix_fw_tool.mjs` (SHA-256: `afbd41642d49238649b94ea111441a9feaea852cbfd25fd7b058ed9531084f31`).
- **Extracted Partitions**: All **13 partitions** in `decrypted_partitions/`.
- **Full C Decompilation**: **9 503 functions** (99.75% clean, 406 931 lines) in `decompiled/tz7_program_all.c` + `decompiled/functions_index.txt` (base VMA `0x77900000`).

## Quick Commands
```bash
node lumix_fw_tool.mjs info TZ7__130.bin
node lumix_fw_tool.mjs decrypt TZ7__130.bin TZ7__130_DECRYPTED.bin
node lumix_fw_tool.mjs scan TZ7__130_DECRYPTED.bin
node lumix_fw_tool.mjs unpack TZ7__130_DECRYPTED.bin decrypted_partitions
node lumix_fw_tool.mjs repack TZ7__130_DECRYPTED.bin decrypted_partitions TZ7_MOD_DEC.bin
node lumix_fw_tool.mjs encrypt TZ7_MOD_DEC.bin TZ7_CUSTOM.bin --version 9.99
node lumix_fw_tool.mjs wrap-elf decrypted_partitions/01_program.bin tz7_program.elf auto
```
