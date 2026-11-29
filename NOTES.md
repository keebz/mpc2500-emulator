# MPC2500 Emulator - engineering notes

A short, public summary of how the emulator is built and what has been verified. It deliberately holds no firmware content and no third-party material.

## Architecture
- `emu/sh3.c`, `emu/dsp.c`: SH7727 CPU (SH-3 integer set plus the SH3-DSP unit: X/Y memory, modulo addressing, hardware repeat loops).
- `emu/soc.c`, `emu/board.c`: on-chip peripherals (interrupt controller, TMU, DMAC, SCIF, SIOF, A/D converter, ports, bus state controller) and the board (SDRAM/SODIMM with SPD, flash, CompactFlash, LCD, front panel).
- `emu/flash.c`: one 8 MiB AM29LV641DL-style device with real command sequences (unlock, program, sector erase, autoselect, CFI).
- `emu/ata.c`: CompactFlash card (FAT16 image) with CHS/LBA addressing.
- `emu/audio.c`: decodes the SIOF stream (left group then right group, 20-bit samples in 16-bit slots) to stereo.
- `emu/ui_sdl.c`, `emu/launcher.c`, `emu/app.c`: the window, the firmware/card chooser, the start-up notice, the user folder and the virtual unit (`unit.flash`).
- `emu/fwload.c`: recognises firmware files (full builds, run-in-place images, OS-only payloads, whole-flash dumps).
- `emu/script.c`: scripted control for tests (`--exp`): key taps, pad hits, LCD dumps, audio capture, flash save, memory watchpoints.

## Tests
- `tests/cpu_diff.py`, `tests/dsp_diff.py`: the CPU and DSP against independent Python models written from the Renesas manuals (no firmware needed).
- `tests/golden.py`: regression suite (screens, LEDs, audio hashes) over real firmware boots and key sequences; goldens in `tests/golden.json`.
- `tests/mix_check.py`: multi-voice audio mixing check.
- `tests/install_chain.py`: the install chain through the firmware's own installers, compared byte for byte.
- Sanitiser build: `make -C emu asan`.

## Findings that shaped the design
- **DSP repeat loops:** loops of 1-3 instructions arm at the last instruction, longer ones one instruction earlier, and must re-arm after every pass. Getting this wrong produced a loud buzz when several voices played.
- **Audio path:** the OS feeds the SIOF in 8-word frames; the live window resamples with a wide rate band and a start-up cushion so brief scheduling stalls do not mute playback.
- **Q-Links:** each of the four analogue mux lines carries one control on A/D channel AN2; the 32-bit ADDR read lays out the converted values as [H,L,L,H].
- **LEDs:** the firmware writes the LED row data to a port before it strobes a column; the column latches the data while strobed. The mapping from firmware LED bits to keys is `led_map.txt` (tracked at the repository root and copied into the skin).
- **Flash:** the decoder must not treat an F0 data word in a program cycle as the reset command; this stalled every OS update until fixed.
- **Install paths:** the boot block and the stock OS updater only erase and write the OS area (`0x010000`-`0x0EFFFF`, 917,488 bytes usable). An OS larger than that has to come in through an OS with its own installer and overwrites the settings sector and then the start of the internal memory (see the Quick Start).
- **Memory:** the unit starts with the stock 16 MB; 128 MB is the optional expansion. The card image size is unrelated.
- **Virtual unit:** the whole flash chip is kept in `unit.flash` (saved atomically at exit, before restarts and a few seconds after the flash last changed).

## Known limitations
See the README. In short: instruction timing is an average, not cycle accurate; MIDI, USB, audio inputs and the analogue knobs are not emulated; the macOS app is built by CI and not notarised; nothing here replaces testing on real hardware.

## Known issue: pad lag in recording mode
While the unit is recording (and, to a lesser degree, while several voices play), pad hits in the live window land noticeably late relative to what you hear. The firmware's busy phases cost more instructions per second than the interpreter currently delivers in real time, so the emulated machine falls behind the wall clock; the live loop then drops the backlog (about 100 ms) and the machine runs slightly slow instead. This is a host-side throughput limit, not a firmware property: a desktop CPU has far more headroom than this needs, so the work is to make the interpreter and the live loop faster (profile first, then optimise), not to accept the lag. Status: open. Clean measurements (script verbs `stamp`, `mix`, `hprof`; one run, same firmware, kit loaded, grid open): idle runs at about 84M instr/s, recording starts at about 78M/s and settles at about 62M/s against the 66M/s the live window needs. The cause is the instruction mix, not the recording code itself: while voices play, 32% of executed instructions are SH3-DSP instructions (6.5% idle), and about 28% of all instructions are one 13-word DSP routine in the OS's sample-mixing loop (SRAM near `a5008d30`). A tight ALU loop runs at about 200M instr/s in this interpreter (a 5 ns floor), real firmware at 12 ns, and DSP-heavy code at about 16 ns. Tried without measurable gain: ending interrupt-blocked batches early, trimming the run loop, table-driven DSP register access, forced inlining, LTO, running delay slots through the main decoder (all opcode tests passed; reverted). Kept: the repeat-loop check only when it can act, and fetching the DSP ALU word through the fetch path (about +4%). Tried: a decoded-block engine (branch `experiment/block-engine`, `ENGINE=fast`): bit-exact against the reference over 4.1G instructions (TRACE_HASH files identical, 42,429 checkpoints with RAM and X/Y memory) but slower, 51M against 60M instr/s, because blocks average only 3.7 instructions in this branchy firmware and the decode it saves is not where the time goes (a tight ALU loop already runs at 5 ns per instruction, real firmware at 12 ns, so the rest is memory access, branches and DSP work). Not merged. Correction (later the same day): that conclusion was too strong. Host-instruction counting under gdb shows the interpreter spends about 50 host instructions and ~17 cycles on a plain ALU instruction and 100-200 cycles on a DSP one, which is far above what a good interpreter needs, so large gains from ordinary interpreter work remain. First fix, kept: operand fields (n, m, d, i) are macros instead of locals, so the compiler no longer decodes and spills all four before the jump table (boot benchmark 88M -> 102M instr/s; recording unchanged at ~62M/s because it is bound by the DSP path and by dispatch mispredictions, not by decode). In recording, exec takes 30% of host time but only 21% of host instructions (poor IPC, consistent with indirect-branch mispredictions), the DSP unit (dsp_exec_parallel, ppi, rd40, wr40, arith_commit, dsr_set) is ~24% of time, and audio/peripherals are negligible. Hardware counters (perf) are blocked by perf_event_paranoid=4. A translator is no longer the only option. `tests/cpu_diff.py`, `dsp_diff.py`, `golden.py` and the TRACE_HASH comparison are the safety net. Rollback point for the interpreter work: git tag `rollback/pre-fast-interpreter`. Engine verification: run the same script with `TRACE_HASH=a.txt TRACE_RAM=1` under each engine and compare the files.

## Debug hooks
Environment variables used by the tests: `LIVE_EVENTS`, `LIVE_FRAMES`, `LIVE_QSET`, `LIVE_WHEEL`, `LIVE_DROP`, `AUDIO_DUMP`, `AUDIO_DEBUG`, `LED_TRACE`, `FLASH_LOG`, `FLASH_PLOG`, `ATA_LOG`, `LAUNCHER_ACTIONS`, `LAUNCHER_SHOT`, `DISCLAIMER_TEST`, `FAULT_STRICT`, `SODIMM_MB`, `CARD`.
