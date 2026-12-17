# Dual-core ADC → RFFT pipeline on STM32H755 (ELE304 Lab 3)

On a NUCLEO-H755ZI-Q with FreeRTOS on both cores, the CM4 samples ADC1 with DMA into a 2 × 1024 circular buffer and copies each half into shared SRAM4. The CM7 moves each block to DTCM and runs a 1024-point `arm_rfft_fast_f32`. I measured where the time goes and what limits the sample rate, using a logic analyser on five debug pins.

With polling, the CM7's 1 ms RTOS tick caps the system at 1.85 MS/s. With HSEM notification it keeps up with the ADC's own maximum of 4.0 MS/s with 0 dropped blocks.

Status: Completed. All runs measured on the board in a Debug (`-O0`) build.

Full report with all captures and tables: [docs/report.md](docs/report.md)

<p align="center">
  <img src="docs/images/diagram_data_flow.png" width="640" alt="Data flow: CM4 ADC/DMA to SRAM4 to CM7 DTCM and RFFT">
</p>

## How it works

```
TIM3 -> ADC1 (16-bit) -> DMA1 circular, 2 x 1024 -> CM4 half/full callback
     -> memcpy into SRAM4 slot, ready[slot] = 1      (slot still owned by CM7 -> drop block, overrun++)
     -> CM7 notices: POLL on 1 ms tick, or HSEM interrupt
     -> SRAM4 -> DTCM (CPU loop or MDMA) -> uint16 -> float -> RFFT -> ready[slot] = 0
```

- SRAM4 is made non-cacheable with an MPU region before the CM7 D-cache is enabled.
- The CM4 never overwrites a slot the CM7 may be reading. It drops the block and counts it instead.
- All experiments are set in one header, `ele_304_lab4/Ipc_common/Inc/lab3modify.h` (copy mode, notify mode, caches, TIM3 PSC/ARR). The first UART line prints the active configuration.

## Results

CM7 time per 1024-sample block (Debug build `-O0`, medians over thousands of blocks from Logic 2 CSV exports, analysed with `tools/la_stats.py`):

| Run | Config | CM7 work | CM7 reaction latency | Max fs, 0 overruns | Limited by |
|---|---|---|---|---|---|
| 0 | CPU copy, poll, no cache | 514 µs | 0.2–994 µs | 1.006 MS/s | throughput: 2 blocks > 1 tick |
| 1 | CPU copy, poll, I-cache | 362 µs | 0.3–995 µs | 1.513 MS/s | tick latency + 184 µs slot release |
| 2a | MDMA, poll, no cache | 544 µs | 0.04–994 µs | 1.027 MS/s | throughput |
| 2b | MDMA, poll, I-cache | 380 µs | 0–995 µs | 1.835 MHz set | tick latency |
| 3 | MDMA, poll, I + D-cache | 165 µs | 0–994 µs | 1.846 MS/s | tick latency, CPU ~70 % idle |
| 4 | MDMA, HSEM, I + D-cache | 163 µs | 3.8–15 µs (median 4.2) | 4.024 MS/s | ADC conversion time |

What the runs showed:

- Under polling, more CPU speed did not help. The D-cache made CM7 2.3× faster (run 2b → 3), but the limit stayed at about 1.85 MS/s because the CPU just waited longer for the tick.
- Freeing the shared slot early mattered more than total work. MDMA (slot free after 18 µs) beat the CPU copy (184 µs) even though total CM7 work was slightly higher (380 vs 362 µs).
- MDMA alone (run 2a) changed nothing, because the expensive step was the `-O0` uint16 → float loop (184 µs), not the 2 KB move (18 µs).
- Above 4.0 MHz the ADC ignores triggers that arrive mid-conversion, so the real rate drops: 4.167 MHz set gives 2.52 MS/s, 4.878 MHz gives 2.44 MS/s. Usable maximum is ARR ≥ 49.
- RFFT check at 100 kHz: a 1 kHz sine peaks in bin 10 (97.66 Hz bins). The square wave shows odd harmonics at bins 10, 31, 51, and the square/sine fundamental ratio is 1.266 against 4/π = 1.273.

<p align="center">
  <img src="docs/media/board_setup.jpg" width="360" alt="Board with DAC looped to ADC and logic analyser wires">
  <br><sub>DAC output looped back to the ADC input, debug pins D0–D4 to the logic analyser. Demo video: <a href="docs/media/demo_run.mp4">docs/media/demo_run.mp4</a></sub>
</p>

## Problems and fixes

| Symptom | Cause | Fix |
|---|---|---|
| CM7 and CM4 printf output overlapped at `0x38000180` | Shared objects defined inside `#ifdef CORE_CMx`, so each core placed them differently | Define every shared object on both cores; checked the addresses in both `.map` files |
| CM4 printouts missing | `NOLOAD` shared section started with garbage | CM7 clears `cm4_myprintf_pool` before waking the CM4 |
| Stale shared data once the D-cache was enabled | SRAM4 was cacheable on CM7 | `MPU_Config_SRAM4_NonCacheable()` before enabling the D-cache |
| My predictions for run 0's limit and the MDMA gain were wrong | Guessed from single screenshots | Took decisions from CSV statistics over thousands of blocks |

## Limits of these measurements

- Debug build `-O0` only. With `-O2` the conversion loop would be much faster; the library RFFT would change little.
- The internal HSI oscillator runs about 0.65 % fast (100 kHz set, 100.65 kHz measured). Real fs is taken from pin D1, not from the configured value.
- The committed `lab3modify.h` is the last experiment (PSC 0, ARR 40, 4.878 MHz set, real 2.44 MS/s). For the nominal 100 kHz use PSC 199, ARR 9.

## Build and run

1. Open `ele_304_lab4/` in STM32CubeIDE, set the experiment in `Ipc_common/Inc/lab3modify.h`, rebuild both cores.
2. Flash CM7 and CM4, open the ST-LINK COM port at 115200 8N1.
3. Timing: export the Logic 2 capture as CSV and run `python tools/la_stats.py capture.csv` (pins in [docs/report.md](docs/report.md#3-build-switches-and-debug-pins)).

## Repository

```
ele_304_lab4/        STM32CubeIDE dual-core project
  Ipc_common/        shared SRAM4 structures, lab3modify.h
  printf_mine/       printf shared by both cores, one pool per core in SRAM4
  CM4/Core/Src/      ADC/DAC threads, copy to SRAM4, HSEM notify, TIM3
  CM7/Core/Src/      caches, MPU, control thread, transfer + RFFT thread, HSEM IRQ
tools/la_stats.py    pulse statistics from a Logic 2 CSV export
docs/                full report, captures, diagrams, demo video
```
