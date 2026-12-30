# Evolution5 - what was learned from 1 Nov to 29 Dec 2026

Evolution1 to 4 are full readings of the kit. This one is not: it is the record of what two months of building and console
tests added since Evolution4 (the owner, 29 Dec 2026: "explain all of the newest additions that you've learned"). Evolution1-4
still hold, except where section 13 says otherwise. Nothing under `stack/` was touched.

How sure each thing is: **[C]** seen on the owner's console, with the run's number where there is one. **[A]** in the ares
emulator only. **[S]** read in krikzz's or our own source. An [A] is never a pass for the console.

The measurements and the programs that made them are in
[MicroNut99/SDCard-DeepStorage](https://github.com/MicroNut99/SDCard-DeepStorage) ("DeepStorage" below): `medpro/` (the PRO),
`xseries/` (X7, X5), `writeprobe/` (writing, loading while the game runs), `rbf/` and `doom32xsd/` (the sound core).

## 1. The short version

1. **A 32X game can live on the flash cart's SD card, with no Sega CD.** On the Mega EverDrive PRO the cart's MCU
   copies 5 MB a second: a 1.5 MB level in 0.3 s. DOOM and Tomb Raider run that way on the console, saves included. [C]
2. **The PRO's cart memory is three separate chips, and a copy from the card only takes the one it writes to.** So a game can run
   on from one while another is filled: a level, or music, loads in the background. [C 5E32, 5E40]
3. **Streamed music can cost next to nothing**: 1 ms a second in place of 33, and it plays on through a level load. [C 5E40]
4. **The PRO's FPGA gives a game sound without a Sega CD**: six effect voices and streamed stereo music from one `mega-pro.rbf`
   any 32X game can use. [C]
5. **The X7 and the X5 can do the SD card too** (about 935 KB/s), but the game must do everything itself, and there is no FPGA
   sound. The X3 does it as well (944 KB/s in the same test, a save kept in its file; a Genesis game, not run with a 32X yet). A cheap EverDrive-MD V3 clone cannot. [C]
6. **MD+ and the SD card's file commands exclude each other.** A game picks one. [C]

## 2. The PRO's memory, and who may touch it when

| Chip | Banks / the MCU's address | What it is for |
|---|---|---|
| PSRAM 1, 8 MB | banks 0-15, `0x000000` | the program and what the SH2s read |
| PSRAM 2, 8 MB | banks 16-31, `0x800000` (games use 16-27) | more data, or an FPGA core's own |
| SRAM, 512 KB | not in krikzz's mapper; the MCU's `0x1000000` | an FPGA core's: DOOM and Tomb Raider keep the music's ring here |

While the cart's MCU copies a file from the SD card:

| The copy goes into | An SH2 reads PSRAM 1 | |
|---|---|---|
| PSRAM 1 | **every word wrong** (134,557 of 134,560) | [C 5E32] |
| PSRAM 2 | right (0 wrong of 140,352; again 7.5 million) | [C 5E32, 5E40] |
| SRAM | right (0 wrong of 25 million, both SH2s) | [C 5E40] |

This is separate from RV. **While the 68000 holds RV = 1, no SH2 may read the cart at all**, whichever chip: the PRO, the X7 and
the X5 all answer with garbage at once [C]. (Sega's manual says a 32X makes the SH2 wait; a flash cart does not.)

### Loading in the background, step by step

1. Both SH2s off the cart: in SDRAM code, interrupts masked. In Tomb Raider the 68000 raises the 32X command interrupt and
   each SH2 answers in COMM14.
2. The 68000, running from work RAM, interrupts off: RV = 1, seek if needed (0xCF), then `FRD_MEM` (0xCB, address, length),
   SYSSTAT = 2, a 0 byte. The MCU starts copying.
3. **RV = 0 and the SH2s go at once**: about 0.2-0.4 ms after step 1.
4. Before anything else is asked of the MCU: steps 1-2 again, and wait for SYSSTAT `55A8`, then `55A0`, with bit 1 clear.

A working copy: OpenLara CD32X-REV, branch `sdcard`, `OpenLaraCD32X/sd/ol_sd.c` (`m_piece`, `ed_done`), and DeepStorage's
`writeprobe/src-md/ed.c`.

## 3. The PRO's SD card: commands and speeds

docs/15 has the protocol. New since it was written, all [C]:

| | |
|---|---|
| Card -> PSRAM by the MCU | 5,000-5,100 KB/s; 14 MB in 2.8 s |
| Card -> 68000 RAM | **350 KB/s with 16 `move.b` in a row**; the 157 in docs/15 was a plain loop |
| 68000 RAM -> card (0xCC; an answer comes before each 1 KB) | 420-467 KB/s the same way, 163-170 with a plain loop |
| Cart memory -> card (0xCD) | 1,260-1,306 KB/s |
| A save of 8 KB: open, write, close | 24-32 ms |
| A new file, writing at a file's end, a new folder | all work (open modes 0x0A and 0x32, command 0xD2) |
| A checksum of cart memory (0x1D), of a file (0xD1) | both answer, and agree: the way to check memory the CPUs cannot see |
| `CMD_ROM_PATH` (0x31), `CMD_STATUS2` (0x40) | **no answer** on the owner's PRO: its internal firmware is `0112` of 15 Feb 2024, krikzz's comments ask for v24. Keep a fixed folder name |

- The MCU has **one file open at a time**. Opening costs 5-6 ms: keep the music's file open between pieces, and do not swap
  files for every 32 KB of a load.
- The first `CMD_STATUS` after a start may be the menu's last result, or not come at all: try up to four times. Every wait has a limit.
- **The ROM's header matters**: a ROM that declared save RAM (`RA`, with `J6CM` in the I/O field) got no answer from the MCU;
  `J6` and no save RAM did. Which of the two it was is not known.
- Newer firmware (v26.1206, December 2026) has not been tested with any of our games.

## 4. MD+ or the SD card, not both

With a `.cue` of the ROM's name beside it, the EverDrive turns MD+ on, and its MCU then never reads the file commands; setting the
MD+ bit from the game does not get round it [C, DeepStorage `medpro/` 4b]. So:

- **MD+** (docs/14): the music costs the SH2s nothing; no files. Saves go to bank 31. OutRun CD32X does this.
- **The SD card's files**: levels, movies, saves in a file; the music through our own core (section 5). DOOM and Tomb Raider.
- Put no `.cue` beside a game of the second kind.
- A game of the second kind can still play a disc: with its music disc in a Sega CD, DOOM [C] and Tomb Raider (V12) [A] use the CD's audio, and the
  SD card's without it. Know the disc by its number of tracks, or the wrong game's disc plays.

## 5. The sound core: `mega-pro.rbf`, kit 7

krikzz's SSF mapper unchanged, with a sound player beside it: six effect voices (volume left and right, pitch, a low-pass, an echo) and
one music voice, out of the cart's own sound output at 44,100 Hz. DeepStorage `rbf/` has it built, and how to make music files.

- **An SH2 commands it by reading**: a read of cart `0x3FFC00 + 2 x byte` sends that byte; its status is at `0x3FFE00`. Nothing of the
  game may be loaded there. No 68000, no RV.
- **Music**: stereo, 44,100 Hz, 8 bits a sample: 88 KB a second. The MCU copies it into the SRAM ring; the core plays from
  there through a queue of 256 words, which lasts 5.8 ms while the MCU has the chip. A 16 KB piece takes less than that.
- **What it costs the game** [C 5E40]: 33 ms a second when both SH2s wait for each 8 KB copy (every version so far), **4** when they
  run on, **1** with 16 KB pieces. Samples held for an empty queue: 0 in all three.
- **During a level load**: fill the ring first (5 seconds of music), then load. 2 MB took 0.49 s and 442 KB were still ahead.
- **With this core the CPUs cannot read or write banks 16-31**: that chip's pins belong to the core. The MCU still writes it.
- **Loudness**: a voice and the music at full scale each fill the output, so six voices on a track clip. DOOM sends everything at half;
  Tomb Raider's effects are at 24 of 127 and its music at 80.
- Offering low / medium / high music needs no new core: the same tracks at half and a quarter of the data, chosen by the game.

## 6. Building a core: what the console taught

- The rules in ares_android's `README-FPGA-FINDINGS.md` stand. Two new ones:
- **Never write a register array in two halves.** OutRun's kit 15 wrote an address in two goes. Verilator was right; Quartus took the array
  for a RAM and lost the upper bits, and the effects played graphics as noise [C]. Write whole elements, add
  `ramstyle = "logic"`, clear by reset, and search Quartus' log for `uninferred`. Kit 16 did that and is right [C].
- **Decide "read again or done" from synchronised signals only.** The console's and the MCU's strobes come at any moment; a check that
  read them raw gave wrong words and a core that stopped. With synchronised ones: 0 of 161 pictures wrong, copies running [C].
- krikzz's `everdrive.sv` sends MD+'s sound alone to the output. A core that adds its own beside MD+ needs that one line
  changed in its own copy (OutRun, `mapper/everdrive.sv`) [C].
- Block RAM runs out first: 512 words of queue did not fit beside DOOM's effects, 128 in registers did.

## 7. The X7 and the X5

No MCU for games, no FPGA core. The card is an SPI port, and the game does the SD commands and FAT32 itself. The same registers on both,
only with `SEGA SSF` in the header and RV = 1 [C]:

| Register | |
|---|---|
| `0xA130E0` | the card's data |
| `0xA130E4` | tells the carts apart: `400D` an X7, `4069` an X5 (one of each seen) |
| `0xA130E6` | bit 0: card not selected; bits 1 + 2: 16-bit reads, the next one fetched by itself (the first is a dummy) |
| `0xA130F0` | `0xC000` normal, `0xE000` to write the cart's memory |

| [C] | X7 | X5 |
|---|---|---|
| Read, 16 moves in a row | 939 KB/s | 932 KB/s |
| Write, a command a sector / one for many | 254-275 / 594-639 KB/s | 196 / 694 KB/s |
| A save of 8 KB | 32-33 ms, or 17 | 41 ms, or 12 |
| Memory a game can fill past its 4 MB | banks 8-27 | banks 8-13 only |

- Read speed is all in the loop: the same port gave 176 KB/s a byte at a time and 218 with a plain 16-bit loop.
- **Saves**: write your own file's sectors in place, never the FAT. The X7 lost its save bank (31) at every power-off seen; the X5 kept
  it. A player of an ordinary game on an X3 must press the cart's reset button and wait for the menu before switching off.
- Music and sampled effects need a Sega CD. DOOM ran on the X7 this way [C]; DOOM on the X5 and Tomb Raider on either are [A].
- **The EverDrive-MD V3 clone** reads its card in its own menu only. Once a game starts the port is gone [C]: no use here.

## 8. Three ways to keep a save without a Sega CD

| Way | Cart | |
|---|---|---|
| A file on the card, rewritten in place (Tomb Raider: `OPENLARA.SAV`) | PRO | safe at once; no `.cue`. [C] |
| Bank 31, which the EverDrive's menu writes to the card (commands 74 / 75 or 76 / 77, `sdcard/`) | PRO | the way with MD+; the header declares the save RAM. OutRun: written [C], the reading back in [A] only |
| The file's own sectors by SPI | X7, X5 | a sector write is right on both [C]; the games' saves [A] |

Ship the save file at its full size, so nothing is created or grown. An empty one copied over a player's
wipes it: the readme of an update must say to leave it out.

## 9. RV = 1: the faults that cost the most time

1. **A 68000 read of the cart (`0x880000` on) with RV = 1 never ends** [C, X7]: a black screen and no message. Each time it was one string or
   table the compiler had left in the ROM. Check the *linked* program (`rvlint.py` in DeepStorage), not the source.
2. Clear RV with `move.b #0,0xA15107`. gcc's `clr.b` reads the register first.
3. The EverDrive's registers answer **only** with RV = 1, reads too.
4. SH2 code that runs meanwhile must be in SDRAM with everything it touches: interrupt handlers, constants, division helpers.
5. The PWM sound can go on through such a stop if the slave's waiting loop, in SDRAM, starts the next block itself (Tomb Raider's
   `sdParkSlave`).

## 10. A Sega CD used only for its sound

- **Do not send "stop the music" while the drive is starting**: it cancels the BIOS's reading of the disc's table, and the music comes
  late or never. Stop only what was started, and play only once the drive says it is ready. [A]
- With no disc in it, any command that makes its CPU read a file never comes back. Read from the SD card into Word RAM instead. [A]
- With MD+ there, do not start the Sega CD at all (docs/14). [C]

## 11. Two consoles: the link cable

D32XR's system link cable (port 2: D0-D3 straight, TR to the other's TH). OutRun CD32X V39 exchanges 16 bytes each way a tick with
command 106 (ledger 41), only in the 68000 program of the launcher without a Sega CD. OutRun does not run in lockstep: each console runs its own
game and sends its car, so a lost packet does no harm. DOOM's co-op uses D32XR's own lockstep. **Both [A] only: no real cable yet.**

## 12. ares: more like the console, and where it had been wrong

[ares_android](https://github.com/MicroNut99/ares_android) now has the PRO's file commands, the X7's card, kits 3 to 7 of the sound core,
OutRun's kits 15 and 16, and the link cable between two processes or two computers. On branch `sdwrite`, not in `main` yet: writing files,
the checksums, and the two rules below.

- It had said the SH2s read garbage during *any* copy. Right: only from the chip the copy goes into (section 2).
- It had let the CPUs read banks 16-31 under the sound core. On the console they cannot (section 5).
- Its guess of the music's cost was close: 38 ms a second against 37.7 and 36.8 on the console, 32 against 33.
- Its SD card speeds are not measurements: the PRO's copy runs at a set 5 MB/s, the X series' card answers at once.

## 13. What in this kit's documents has changed

| Where | |
|---|---|
| docs/15 section 2, FIFO 157 KB/s | with a plain loop. 350 with 16 moves in a row |
| docs/15 section 5, "not measured yet" | writing, a game's own core, running on during a copy and the X series are all measured now (corrected there) |
| Evolution3 and `manuals/MegaEverDrivePro_SDCARD.md`, the preload design | games now load from the card as they go, without the Sega CD: DOOM, Tomb Raider |
| Anything that says both SH2s must stop for a whole copy | only for a copy into the chip they read |
| `docs/14_Saving to the Mega EverDrive PRO's SD card.txt` | it describes bank 31. A file on the card is the other way (section 8) |

New in the kit since Evolution4: docs/14 (MD+, no Sega CD) with `mdplus/`, docs/15 with `edsd/`, docs/16 (memory the SH2s can write),
`cartfx/`; in the ledger, sections 22 to 41 (commands 79, 81, 82, 91, 99 to 106).

## 14. How to test, learned the hard way

- **A test can be wrong.** `TRMUSIC1` said NO to "does music play on while levels load". The music had played on; the test then checked
  memory the CPUs cannot read under that core. Before a console run, ask of every check: can it come out right at all?
- **Run it against a wrong answer first.** The same test, run in ares while ares still gave the SH2s garbage, showed 454,000 bad words: so
  a 0 from the console means something.
- **Listen to the recording.** The five plays of the tune in the console's video were compared window by window; that is what
  showed there was no click.
- One console run should answer several questions, end on a DONE screen, and need no choices from the person running it.
- **Play from one level into the next.** Tomb Raider's V10 had no music in three levels when they were reached from the
  level before [A], and by the code every version since V4. Nobody had seen it: the tests started a level from the menu.
- ffmpeg 4.4.2 writes a RoQ movie's sound at twice its level, clipped. 6.1.1 does not. Compare a converted file with its source.

## 15. Still open

- Tomb Raider V12, the first game with the music in the background: on the console. DOOM is to follow.
- The same games on firmware v26.1206.
- A level loaded into PSRAM 2 while the game plays on: measured, in no game yet. It needs a core that leaves that chip to the CPUs.
- DOOM on the X5, Tomb Raider on the X5 and X7, both link cable games on a real cable, an X3 with a 32X.
- From Evolution4: its item 7 (how a Word RAM DMA to the VDP must end), and `hello/` in ares with the owner's BIOS and disc.
