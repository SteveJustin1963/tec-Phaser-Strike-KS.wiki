Here you go — I pulled the code out and gave you the short, plain-English rundown.

Download the files

* Raw text dump (all pages): [LHUNT99\_assembly\_raw.txt](sandbox:/mnt/data/[LHUNT99_assembly_raw.txt](sandbox:/mnt/data/LHUNT99_assembly_raw.txt))
* Cleaned Z80 source (label / mnemonic / operand best-effort): [LHUNT99\_extracted.asm](sandbox:/mnt/data/[LHUNT99_extracted.asm](sandbox:/mnt/data/LHUNT99_extracted.asm))

What the program is (definition folded in)
It is Z80 ROM firmware for a laser-tag style game module (“Laser Hunt ’99”): it multiplexes two 7-segment displays and status LEDs, plays sounds, reads DIP-switch config, handles trigger/shoot signalling, counts ammo and magazines, tracks hits (by shooter ID), runs a game timer on NMI, and shows end-of-game tallies.

Main pieces and ports

* 7-seg/LED display driver
  • Variables: LEFT (08DC), RIGHT (08DD), LEDS (08DE), STATUS (08DF)
  • Routines: DISP/DISDLY/DISPMP, B7SC (7-seg lookup), DISSET
  • Port 0 = “status/cathode/speaker” latch (digit select + speaker bit).
  • Port 2 = segment data latch.
* Audio
  • PUSND = power-up chirp, DTHSND = death sound, ENDSND = end-game tone.
  • Audio uses Port 0 bit-toggling inside timing loops.
* Game config via DIP switches
  • P5DATA (08E5) from IN (5): sets team colour LED, magazines, shells per mag, shield enabled.
  • P6DATA (08E6) from IN (6): sets player ID bits and options.
  • CODE (08E9): fire code byte assembled from DIP settings.
* Core state
  • MAGS (08E0), SHEL (08E1), SHDLFT (08EB), RUNING (08EC), THITS (08EE), TABLE (08F0..08FF per-player hit tallies), TIME (08E4).
* Startup/ID display
  • RESET→START clears RAM, reads DIP switches, sets MAGS/SHEL/ID/CODE/time, waits until RUNING set, shows ID and mags, counts 9→1, then enters MAINLP.
* Timer (NMI at 0066)
  • TIMER decrements TIME if RUNING=1; when TIME hits 0 → END: lock game, clear display/speaker, play end tones, show THITS and then REPORT through TABLE.
* “Hit” interrupt (IM1 at 0038)
  • DEATH: on INT, captures Port 4 into READ, if RUNING=0 it just starts the game; otherwise decodes shooter ID from READ, increments TABLE\[ID] and THITS, plays death sound, flashes who hit you and your total, then restores STATUS. Caps out at 9 hits unless an option bit says otherwise.
* Firing/controls (main loop)
  • MAINLP polls Port 4; if its bit shows “trigger” → GUNSHT.
  • GUNSHT: if shells left, sends CODE out Port 7 (the TX/IR line), decrements SHEL unless unlimited, optionally plays a firing tone (FSLOOP).
  • RLSHL: on a reload/“shield” key (Port 1 bit 6), either enters SHIELD (counts down SHDLFT while held) or, if out of shells, decrements MAGS and refills SHEL to 6 or 30 depending on DIP, with display updates.
  • Display of SHEL/MAGS is refreshed in CALDIS/CDIS/CDIS2.

Two short examples

* When you’re hit: the INT routine DEATH reads Port 4, extracts the attacker’s low-nibble ID, increments TABLE\[ID] and THITS, plays DTHSND, shows that ID and your total on the 7-seg, then returns to the game.
* When you fire: GUNSHT outputs your CODE on Port 7, decrements SHEL (unless unlimited), drives a brief tone via FSLOOP, and refreshes the display; if SHEL reaches zero it forces a reload path via RLSHL/NOSHEL.

If you want, I can further tidy the .asm (align labels, add consistent comments, and split routines into sections) or produce a quick memory-map and port-bit map for wiring/tests.