# LHUNT99 (Z80) — Firmware Overview

## What it is
Z80 ROM firmware for a laser‑tag style game module. It multiplexes two 7‑segment displays and status LEDs, drives tones, reads DIP switches, handles trigger/shield/reload logic, tracks ammo and magazines, counts hits per attacker ID via interrupts, and runs a game timer on NMI.

**Two short instances**
- Hit path: INT at 0x0038 → `DEATH` decodes shooter ID from Port 4, increments `THITS` and `TABLE[ID]`, plays death tone, flashes ID and total.
- Fire path: main loop sees trigger on Port 4 → `GUNSHT` outputs fire `CODE` on Port 7, decrements `SHEL` (unless unlimited), plays `FSLOOP` tone, refreshes display.

---

## Memory & I/O Summary
```text
RAM vars (08DCh..):
  LEFT  (08DC)  right digit data for 7‑seg
  RIGHT (08DD)  left digit data for 7‑seg
  LEDS  (08DE)  LED segment bits
  STATUS(08DF)  cathode select + speaker bit (+ team bit)
  MAGS  (08E0)  remaining magazines (incl. current)
  SHEL  (08E1)  shells left in magazine
  ID    (08E2)  player ID (from DIP)
  READ  (08E3)  last Port 4 read at INT (who hit you)
  TIME  (08E4)  game timer byte
  P5DATA(08E5)  DIP bank 1 snapshot (IN 5)
  P6DATA(08E6)  DIP bank 2 snapshot (IN 6)
  INTSCR(08E7)  INT scratch (attacker ID)
  STATBU(08E8)  STATUS backup during death flash
  CODE  (08E9)  fire code pattern (transmitted on Port 7)
  SHDLFT(08EB)  shield charge remaining
  RUNING(08EC)  1 = in play, 0 = idle
  THITS (08EE)  total hits this game
  TABLE (08F0..) per‑ID hit tally table
```

```text
Vectors / mode:
  RESET 0000: JP START
  INT   0038: JP DEATH     (IM 1)
  NMI   0066: JP TIMER
  IM    : set to 1 in START
```

```text
I/O ports (as used here):
  OUT (0)  : STATUS latch (cathode select, speaker, LEDs mux)
  OUT (2)  : 7‑segment segment data (LEFT/RIGHT/LEDS)
  OUT (7)  : fire CODE transmitter (IR/line driver)
  IN  (1)  : shield/reload button state (bit 6 used)
  IN  (4)  : trigger / hit sense (also latched at INT)
  IN  (5)  : DIP bank P5DATA (mags, shells, team, shield enable)
  IN  (6)  : DIP bank P6DATA (ID bits, options)
```

---

## Flow
```text
START → clear RAM → read P5/P6 (DIPs) → set MAGS/SHEL/ID/CODE/TIME
      → wait RUNING=1 (first INT) → show ID + mags → 9..1 countdown → MAINLP

MAINLP: poll trigger (IN 4) → if pressed → GUNSHT
        poll reload/shield (IN 1 bit 6) → RLSHL (reload) or SHIELD (hold to drain)
        continuously refresh display via CALDIS/CDIS

TIMER (NMI): if RUNING=1 then TIME-- ; when TIME==0 → END sequence → REPORT tallies

DEATH (INT): capture Port 4, decode attacker ID, increment TABLE[ID] and THITS,
             play death tone, show attacker ID and your total, restore STATUS.
```

---

## Key Routines
- `DISP`/`DISDLY`/`DISPMP` — 7‑segment/LED multiplex with brightness delay.
- `B7SC`/`SEGDAT` — 7‑segment lookup table for 0‑F and letters.
- `DISSET` — convert 0–99 to two digits and stage to LEFT/RIGHT.
- `PUSND`, `DTHSND`, `ENDSND` — power‑up, death, end‑game tones.
- `REPORT` — walk `TABLE` and display per‑ID hit counts at game end.
- `GUNSHT`/`FSLOOP` — transmit CODE on Port 7 and play firing tone.
- `RLSHL`/`NOSHEL`/`MAGDIS` — reload logic, magazine display.
- `SHIELD` — shield hold‑to‑drain with tone feedback.
- `TIMER`/`END` — NMI game timer and end‑of‑game sequence.

---

## Display Encoding (excerpt)
```asm
SEGDAT: DB 0EEH,028H,0CDH,06DH,02BH,067H,0E7H,02CH
        DB 0EFH,06FH,0AFH,0E3H,0C6H,0E9H,0C7H,087H  ; 0..F
```

---

## Build/Use Notes
- Interrupt mode 1; NMI used for the game clock; main INT used for “hit” events.
- Ports 0 & 2 implement display multiplex; keep delays (`DISDLY`) balanced for brightness.
- DIP combinations decide: magazines, shells per mag (6 or 30), team LED, ID bits, shield enable.
- Unlimited shells/mags paths use sentinel 0xE6 checks (see `GUNSHT`, `RLSHL`).

---

## Files
- Cleaned assembly listing: `LHUNT99_extracted.asm` (best‑effort parse from PDF)
- Raw text dump: `LHUNT99_assembly_raw.txt`

```

