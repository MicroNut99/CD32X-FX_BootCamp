# 16 - Memory the SH2s can write, through the cart (often overlooked)

The 32X has 256 KB of SDRAM for both SH2s, and that is where a port runs out first. The cart beside it has 16 MB
of PSRAM and, on the Mega EverDrive PRO, 512 KB of SRAM - and **the SH2s cannot write the cart**
([docs/06](06_HARDWARE_RULES.md) rule 9). So a port tends to treat the cart as ROM and fight over SDRAM.
There are three ways to get writable memory out of the cart. A new port should pick one **before** it starts
trimming the game. (The owner, 28 Dec 2026: "It needs to be added to part of the bootcamp docs because its often
overlooked.")

## 1. What there is

| Memory | Size | Who can write it | Who can read it |
|---|---|---|---|
| 32X SDRAM | 256 KB | both SH2s | both SH2s |
| 32X frame buffer | 2 x 128 KB | the SH2s (when they have the VDP) | the SH2s |
| Genesis work RAM | 64 KB | the 68000 | the 68000 |
| Cart PSRAM, banks 0-27 | 14 MB (banks 28-31 are never used: [docs/11](11_ARES_16MB_RAM_CART.md)) | the 68000 with RV = 1; the EverDrive's MCU (an SD-card copy) | the SH2s like ROM, 4 MB at a time through the eight 512 KB windows |
| Cart SRAM (EverDrive PRO) | 512 KB; krikzz's `map_ssf` never uses it | **the FPGA** | the SH2s, where a core maps it into the cart's window |

The cart is 14 MB, not 4: the 4 MB is what the 32X sees at one moment. Data a core in the FPGA reads for itself
(pictures it draws from, sound it plays) need not be in the SH2s' window at all - the core reads the PSRAM by its
full address.

## 2. The three ways

**A. The 68000 writes it (any RAM cart).** CMD 46 (a chunk from the disc into the cart), CMD 61 (a save piece),
CMD 101 (the 32X frame buffer into the cart, `FBCART=1`): the SH2 hands the 68000 the job, the 68000 writes with
RV = 1, the SH2s' cart reads wait meanwhile, the caches are cleared after ([docs/02](02_PORTING_YOUR_GAME.md) rule
11, [docs/03](03_COMMANDS.md)). Good for blocks that change rarely (a level's data, a save). Slow and coarse: a
command a block, both SH2s parked in SDRAM while it runs.

**B. The game's working memory lives in the cart, loaded once.** Rayman 32X
([MicroNut99/Rayman_32X_RAM](https://github.com/MicroNut99/Rayman_32X_RAM), HANDOFF.md): the game's ~2.9 MB of
arenas are in the cart, read at `0x02000000` / `0x22000000`; what the game must change goes through way A or stays
in SDRAM. This is "the game runs from the RAM cart" ([docs/07](07_METHODS_COMPARED.md)).

**C. The SH2 writes through the FPGA: a byte as the address of a read (EverDrive PRO with a core).** A cart read is
the one thing an SH2 can do to the cart, and a read carries its address. Rayman 32X's engine takes every command
word that way ("every command word is sent as the address of a 16-bit read"); so do the cartfx compositor
([`cartfx/`](../cartfx/README.md)) and the Diablo port's renderer, sound and lights' cores. The same road
carries plain data: a small core takes bytes from read addresses and writes them into the cart's SRAM; the console
reads them back through a window like ROM. **This gives the SH2s writable memory with no 68000 in the path, no
RV, no parked CPUs** - up to the SRAM's 512 KB, less what the game's other cores use of it.

## 3. Way C as built: the Diablo port's store (`dvst_core.sv`, 28 Dec 2026)

Status: **in simulation only. Not fitted, not on the console.** Until it has run there, treat every figure below
as the design's.

| | |
|---|---|
| The memory | SRAM 0x40000-0x7FFFF, 256 KB (the renderer's two pictures and cursor buffers are below it) |
| Commands | reads of cart `0x3DC400 + 2b`, the byte b in address bits 8-1 |
| `A0 lo mid hi` | the pointer: a byte address in the store |
| `A1 nlo nhi d...` | n bytes written from the pointer on |
| `A2 p` | the window shows page p (0-7) |
| The window | cart `0x3D4000-0x3DBFFF`, 32 KB, read like ROM |
| Status | reads of `0x3DC600 + 2k`: an ID, the kit, {busy, overflow, bytes waiting}, counters |
| Cost in the FPGA | one M9K (a queue of 256 bytes) and a few hundred logic elements - not known until fitted |

How it sits beside a renderer that uses the same SRAM: the store's bytes are written by the SRAM channel when the
renderer's own write queue is empty, with the channel's own write timing; the console's reads keep the first
place. In Verilator, with the renderer drawing and the console reading at the same time (`fpga/sim`, `STORE=k`,
with bus glitches, extra console reads and SD-card copies): 391,000 bytes written, 102,000 read back through the
window, 0 unlike; every picture as the model's.

## 4. Rules for way C (from the cores that are on the console)

1. **A read counts once, and only when it is steady**: three samples in a row the same command read (cartfx v3's
   rule, [`cartfx/README.md`](../cartfx/README.md) - one sample let a flicker on an address line through).
2. **Read the data back through the cache-through mirror** (`0x22000000`), or purge the cache line: the SH2's cache
   does not know the cart changed.
3. **A write is not there at once.** The bytes wait in a queue: before reading back, poll "busy"; while writing a
   block, poll "bytes waiting" every few dozen bytes.
4. **Use it for what is written rarely and read often** (tables a screen builds once, state kept between levels).
   A write costs one cart read a byte (about 8 SH2 clocks on the console, [`cartfx/README.md`](../cartfx/README.md));
   a read costs what any cart read costs.
5. **The game's code must go through calls**: the memory is not behind a pointer the game can store through. A
   record moved there needs a `put` where the game assigned.
6. **The emulator needs the same model** (ares knows a core by its `.rbf`'s hash, [docs/13](13_ARES_FOR_AI.md)); a
   green ares run is never a console pass.

## 5. Which way

| The need | Way |
|---|---|
| A level's or a screen's data, read-only once loaded | A, or the MCU's SD-card copy ([docs/15](15_READING_THE_SD_CARD.md)) |
| More data than fits the 4 MB window | the other banks: paged in (CMD 68), or left out of the window for a core to read |
| A few KB to a few hundred KB the game itself must write, EverDrive PRO | **C** |
| The same on a plain RAM cart (no FPGA) | A, in blocks, or stay in SDRAM |
