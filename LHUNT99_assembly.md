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

# ////
Here’s a compact ASCII flow chart of the LHUNT99 Z80 firmware. It shows the three big paths: **startup/main loop**, **INT hit handler**, and **NMI timer**.

```
RESET (0000) 
   |
   v
+-----------------------------+
| START                      |
| - DI, set SP               |
| - Clear RAM (08D0..32h)    |
| - Read DIPs: P5DATA,P6DATA |
| - Set MAGS,SHEL,ID,CODE    |
| - Set TIME (per DIPs)      |
| - IM 1, EI                 |
+-----------------------------+
   |
   v
+-----------------------------+
| Wait for RUNING==1          |
| (set on first INT)          |
+-----------------------------+
   |
   v
+-----------------------------+
| Intro display/sounds        |
| - PUSND                     |
| - Show ID (IDDIs)           |
| - Show MAGS (MAGDIS)        |
| - Countdown 9..1            |
+-----------------------------+
   |
   v
+=============================+
||          MAINLP           ||
+=============================+
   |   poll IN(4) trigger bit
   |------------------------------ yes ------------------------------.
   |                                                                  |
  no                                                                  v
   |                                                      +--------------------+
   |                                                      | GUNSHT             |
   |                                                      | - SHEL==0? -> SHTRTN
   |                                                      | - OUT(7), CODE     |
   |                                                      | - Dec SHEL unless  |
   |                                                      |   unlimited (0xE6) |
   |                                                      | - DISSET/DISP      |
   |                                                      | - Firing tone      |
   |                                                      +--------------------+
   |                                                                  |
   |                                                                  v
   |                                                       back to MAINLP
   |
   |  poll IN(1) bit6  (reload/shield button)
   |-------------- pressed --------------------.
   |                                            v
   |                                +----------------------+
   |                                | RLSHL                |
   |                                | - SHEL>0  -> SHIELD  |
   |                                | - SHEL==0 -> reload  |
   |                                |   • dec MAGS (unless |
   |                                |     unlimited 0xE6)  |
   |                                |   • refill SHEL (6 or|
   |                                |     30 per DIP)      |
   |                                +----------------------+
   |                                            |
   |                                            v
   |                                  +------------------+
   |                                  | SHIELD (hold)    |
   |                                  | - While held:    |
   |                                  |   dec SHDLFT     |
   |                                  |   tone feedback  |
   |                                  +------------------+
   |                                            |
   |                                            v
   '------------------------------------ back to MAINLP

   (Display refresh runs inside calls: CALDIS/CDIS/DISPMP etc.)

```

**INT (0038) — hit detection / start-on-first-int**

```
INT ->
+-----------------------------+
| DEATH                       |
+-----------------------------+
   |
   | Read Port 4 -> READ
   |  |
   |  +-- RUNING==0 ? ---- yes ---> set RUNING=1, RETI
   |  |
  no  v
+-----------------------------+
| Decode attacker ID (READ)   |
| THITS++ (cap if DIP says)   |
| TABLE[ID]++                 |
| DTHSND (death sound)        |
| Save STATUS -> STATBU       |
| Flash: attacker ID, THITS   |
| Restore STATUS              |
| Show SHEL count             |
+-----------------------------+
   |
   v
RETI
```

**NMI (0066) — game timer**

```
NMI ->
+-----------------------------+
| TIMER                       |
+-----------------------------+
   |
   +-- RUNING==1 ? -- yes --> TIME--
   |                             |
   |                             +-- TIME==0 ? -- yes --> END
   |                                               |
   |                                               v
   |                                   +-------------------------+
   |                                   | END                     |
   |                                   | - DI, stop updates      |
   |                                   | - Clear display/speaker |
   |                                   | - ENDSND x6             |
   |                                   | - Show THITS            |
   |                                   | - REPORT TABLE per-ID   |
   |                                   |   (IDDIs/HITDIS)        |
   |                                   +-------------------------+
   |                                               |
   |                                               v
   |                                           RST 00 (reset flow)
   |
  no / after TIME--:
   v
RETN
```

**Display & sound helpers (called from above)**

```
DISP / DISDLY / DISPMP  -> multiplex LEFT/RIGHT/LEDS via OUT(2) and STATUS bits on OUT(0)
B7SC / SEGDAT           -> 7-seg font lookup
DISSET                  -> A -> decimal -> LEFT/RIGHT digits
PUSND / DTHSND / ENDSND -> tones via OUT(0) timing loops
REPORT                  -> walk TABLE[ID], show ID then its count
```

Plain description folded in: this is a small real-time game controller that scans inputs (trigger/reload), transmits a fire code, counts ammo/magazines, handles shield/reload, processes hit interrupts to tally attacker IDs, runs a match timer on NMI, and multiplexes a two-digit 7-segment plus LEDs with tones.

Two small instances

* Press trigger with shells left → `GUNSHT` sends `CODE` on Port 7, decrements `SHEL`, beeps, refreshes digits, returns to `MAINLP`.
* Opponent hits you → `DEATH` (INT) decodes their ID from Port 4, increments `TABLE[ID]` and `THITS`, plays death tone, flashes their ID and your total, then resumes.

